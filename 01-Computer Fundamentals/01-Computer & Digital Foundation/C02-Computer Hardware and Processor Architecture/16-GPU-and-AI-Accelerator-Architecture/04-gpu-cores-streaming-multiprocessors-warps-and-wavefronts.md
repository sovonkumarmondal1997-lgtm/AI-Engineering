# 04 — GPU Cores, Streaming Multiprocessors, Warps and Wavefronts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `04-gpu-cores-streaming-multiprocessors-warps-and-wavefronts.md`  
**Learning level:** Foundational computer architecture  
**Suggested study time:** 90–150 minutes, plus any necessary revision and independent practice.

## 1. Purpose, prerequisites and learning objectives

In lesson 01, you learned why GPUs favor throughput for suitable parallel workloads. Lesson 02 separated the physical memory pools of integrated and discrete processors. Lesson 03 introduced scalar instructions, vector operations, SIMD, SIMT, execution groups and active-lane masks. Now we investigate the hardware that makes those abstract groups possible.

A GPU is not a single giant arithmetic unit, nor is it simply a collection of thousands of miniature CPUs. It contains organized execution resources that share control, scheduling, storage and communication infrastructure. Thousands of logical threads can be in flight, while a finite set of physical resources performs their instructions over time.

The goal is to understand that organization well enough to interpret an accelerator architecture description, reason about scheduling and residency, and avoid misleading core-count and occupancy comparisons. This lesson does not require CUDA or HIP programming, formal linear algebra, a GPU, profiling software or paid compute.

### 1.1 Prerequisite recall

Recall CPU cores, hardware threads, instruction pipelines, registers and ALUs from `04-CPU-Organization-and-Instruction-Execution/` in the parent stage. Recall latency, throughput and parallelism from lesson 01, physical memory from lesson 02 and logical threads, lanes and divergence from lesson 03. Memory hierarchy knowledge from the earlier computer-systems curriculum is helpful; lesson 05 will establish the GPU-specific detail.

Before reading further, answer these questions in your own words:

| Readiness question | Self-check after answering |
|---|---|
| What does an ALU do? | Performs supported arithmetic and logical operations. |
| Can a logical thread be defined without assigning a dedicated physical core to it? | Yes. A logical thread describes work and execution state; hardware schedules it on finite resources. |
| What distinguishes latency from throughput? | Time to complete an operation or task versus completed work per unit time. |
| What is an active mask? | A description of which positions participate in a particular grouped operation. |
| Why might a processor wait for data? | An instruction can depend on a value not yet available, such as a memory load or an earlier result. |

Revisit the corresponding earlier topic if you cannot explain an answer. The readiness questions are lesson guidance, not an assertion about the exact mandatory parent-stage rules.

### 1.2 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish a CPU core, a GPU arithmetic execution lane, a logical thread and a hardware execution group.
- Draw a chip-level diagram with multiple NVIDIA Streaming Multiprocessors (SMs) or AMD Compute Units (CUs), schedulers, execution pipelines and local resources.
- Explain what CUDA warps and AMD wavefronts are, and why their sizes and implementation details must be architecture-specific.
- Calculate execution-group counts from a stated group width and block size, including partially filled groups.
- Explain how work is assigned, how groups become resident, how readiness changes and how schedulers hide some instruction and memory latency.
- Describe the effects of registers, group-scoped shared storage, block limits and group slots on concurrent residency.
- Distinguish theoretical occupancy, achieved occupancy, active-lane participation, device activity, throughput and end-to-end latency.
- Interpret product information and synthetic performance scenarios without treating core totals or warp counts as cross-vendor performance rankings.
- Complete a safe paper-based execution and resource audit, record evidence, and independently demonstrate mastery.

## 2. From logical work to physical execution resources

### 2.1 What a GPU executes

Imagine an application that wants to brighten 256 independent image pixels. For each pixel, it needs to add a value and produce an output. A useful programming abstraction is one logical thread per pixel. A logical thread has a particular index, its own logically private intermediate values and a sequence of instructions.

For illustration, suppose the first four inputs are `[10, 20, 30, 40]` and the operation is to add 5. The logical thread with index 0 produces 15; index 1 produces 25; index 2 produces 35; index 3 produces 45. All of these outputs can be determined independently.

The logical description does not say how many arithmetic circuits physically exist. An implementation may process different subsets of the 256 threads at different times. It may issue many instructions concurrently, or temporarily stop issuing instructions from a group that is waiting for data.

```text
Problem: transform 256 independent values
                 |
                 v
Logical work: 256 threads, each assigned an element
                 |
                 v
Organize threads into blocks / workgroups
                 |
                 v
Hardware groups: warps or wavefronts
                 |
                 v
Finite schedulers, registers and execution pipelines
                 |
                 v
Completed outputs (order need not match execution order)
```

This is a mapping of abstractions, not a literal physical layout. One block can contain many warps or wavefronts, and many blocks may be executed over the lifetime of a GPU operation.

### 2.2 Four terms that must not be confused

| Term | Meaning | What it is not |
|---|---|---|
| Logical thread | An individual computation context defined by the programming model | A dedicated physical CPU core |
| Execution lane | A position in a grouped data operation or a physical arithmetic path, depending on context | Necessarily a whole processor or an entire thread |
| Warp / wavefront | A hardware-oriented grouping of logical threads for execution | A count of physical cores or an independent process |
| SM / CU | An organized cluster of GPU execution and control resources | A single arithmetic lane or a fixed cross-vendor performance unit |

When you encounter the word *lane*, ask whether the explanation means a logical lane position in a group or an actual hardware data path. These are related but not always in one-to-one correspondence at a given time. In the diagrams below, a labeled logical position describes participation in the instruction; a physical arithmetic lane denotes a circuit path.

### 2.3 CPU core versus GPU execution lane

A CPU core commonly supports general-purpose instruction execution, control flow, architectural registers and caches. Modern CPU cores may contain multiple arithmetic pipelines and vector execution resources, and some support simultaneous hardware multithreading. A CPU core therefore does not execute only one scalar operation at a time.

GPU arithmetic units execute particular supported operations, such as floating-point addition or integer calculations, under a broader scheduling and resource-sharing system. A manufacturer's advertised shader-core or CUDA-core count is not a count of independently general-purpose CPU cores. These arithmetic paths are organized into larger structures, and different kinds of instructions may use different pipelines.

```text
CPU core (conceptual)             GPU compute cluster (conceptual)
+----------------------+         +-------------------------------+
| Instruction control  |         | Schedulers / instruction issue|
| Dependency tracking  |         | Group execution state         |
| Register resources   |         | Register file                 |
| Scalar/vector units  |         | Multiple arithmetic pipelines |
| Cache interfaces     |         | Specialized / memory units    |
+----------------------+         | Shared storage, cache access  |
                                 +-------------------------------+
```

Both designs use control and storage resources; their relative organization and scheduling priorities differ. Do not infer die area, execution width or transistor allocation from this sketch.

## 3. GPU chip organization: SMs and CUs

### 3.1 The whole GPU and its compute clusters

At chip or device level, a GPU combines compute clusters, shared infrastructure and memory interfaces. The exact hierarchy can include additional partitions, chiplets, caches, engines and interconnects. These are not identical between generations.

```text
+------------------------------------------------------------+
| GPU device                                                 |
|                                                            |
| Work dispatch and device-level coordination                |
|       |             |             |             |           |
|  +---------+   +---------+   +---------+   +---------+     |
|  |Cluster 0|   |Cluster 1|   |Cluster 2|   |Cluster 3| ... |
|  | SM / CU |   | SM / CU |   | SM / CU |   | SM / CU |     |
|  +---------+   +---------+   +---------+   +---------+     |
|       |             |             |             |           |
|       +-------------+-------------+-------------+           |
|                     |                                      |
|       Shared memory-system infrastructure / interfaces     |
+---------------------|--------------------------------------+
                      |
            Physical device memory or shared DRAM
```

The label SM / CU means an analogous category of execution cluster, not that a chip necessarily contains both types. The diagram omits many components and does not imply that every cache or memory controller is centralized.

Different clusters can process different parts of the same workload concurrently if sufficient work and resources are available. They may share bandwidth and other device-level resources. Doubling the number of clusters alone does not establish twice the application throughput.

### 3.2 NVIDIA Streaming Multiprocessor (SM)

An SM is a major unit of parallel execution in NVIDIA's CUDA model. A CUDA thread block is assigned to an SM for ordinary block execution. That SM manages the block's resident warps and shares its resources among admitted blocks. A single SM can host multiple blocks if their combined resource requirements and hardware limits permit it.

A conceptual SM contains:

| Component | Responsibility |
|---|---|
| Warp scheduler(s) and issue logic | Select ready work and dispatch supported instructions to execution resources. |
| Register file | Holds per-thread values and intermediate results for resident work, subject to finite capacity. |
| General arithmetic pipelines | Perform supported integer and floating-point arithmetic and logical operations. |
| Specialized matrix pipelines, where provided | Perform supported matrix-oriented computations; eligibility depends on architecture, instruction and format. |
| Load/store and other pipelines | Handle memory instructions and other supported instruction classes. |
| Shared memory and cache resources | Provide block-scoped explicit storage and automatically managed reuse; physical organization varies. |

```text
NVIDIA SM — conceptual, not an exact generation-specific layout
+----------------------------------------------------------------+
| Resident blocks: B0, B1, ...                                    |
| Resident warp contexts: W0 W1 W2 W3 W4 ...                      |
|                          |                                     |
|              Warp schedulers / issue logic                     |
|                 /            |             \                   |
|     General arithmetic    Matrix units    Load/store, others  |
|                 \            |             /                   |
|               Register resources / data paths                 |
|         Block-scoped shared memory and cache access           |
+----------------------------------------------------------------+
```

An SM is not the same as a single CUDA core. A core count may describe arithmetic execution resources within many SMs, while SM count describes the number of larger clusters. An SM's exact pipeline arrangement, warp limits, issue capabilities, cache arrangement and register allocation rules depend on the architecture.

### 3.3 AMD Compute Unit (CU)

In AMD's GPU architecture, a Compute Unit is a major computational resource containing arithmetic and scheduling structures. AMD GPU instructions can execute threads in wavefronts. HIP, a GPU programming interface, also uses the term *warp* for this innermost thread grouping; AMD architecture descriptions commonly call it a wavefront.

A high-level CU diagram is:

```text
AMD compute resources — conceptual, not a literal layout
+----------------------------------------------------------------+
| Resident workgroups and wavefront contexts                     |
|                          |                                     |
|             Wave scheduling / instruction issue                |
|                /             |              \                  |
|      Vector arithmetic   Scalar arithmetic   Matrix units*    |
|      (per-lane values)   (uniform work)      and other paths  |
|                \             |              /                  |
|               Vector/scalar registers and data paths           |
|               Local Data Share (LDS) and cache access          |
+----------------------------------------------------------------+
* Where supported by the selected architecture.
```

A vector arithmetic path can operate on different values belonging to logical threads. A scalar arithmetic path in AMD terminology can perform suitable operations on values that are uniform across a wavefront; this is not the same as executing the entire thread program on a CPU. Register resources include vector and scalar storage categories in the relevant architectures. LDS is on-chip, workgroup-scoped storage used for cooperating threads. It is not the shared system RAM discussed in lesson 02.

Some RDNA generations organize two CUs into a Work Group Processor (WGP). This illustrates why one must consult an architecture's exact description: even the organization above the basic CU, the division of SIMD resources and the scope of particular caches can vary. Avoid assuming the same block placement or allocation rules for every AMD family.

### 3.4 General arithmetic versus specialized matrix hardware

General arithmetic resources can perform supported calculations such as adding or multiplying values. Specialized matrix hardware is designed for particular matrix-oriented arithmetic, potentially computing many multiply-accumulate operations efficiently when the instruction format and operand layout are supported. NVIDIA uses the name Tensor Cores for certain matrix units; AMD uses architecture-specific matrix resources and instructions.

A GPU may execute some model operations on general arithmetic paths and others on specialized paths. Memory instructions still need appropriate memory resources. Merely counting general arithmetic units omits this difference.

At this stage, recognize the distinct responsibilities. Matrix multiplication is taught in lesson 08; specialized matrix units in lesson 09; numerical formats in lesson 10. Do not yet assume every neural network operation uses matrix hardware, or calculate a vendor's peak compute rate from its unit count alone.

### 3.5 Terminology comparison

| Concept | NVIDIA CUDA-oriented terminology | AMD HIP / architecture terminology |
|---|---|---|
| Larger compute organization | Streaming Multiprocessor (SM) | Compute Unit (CU); WGP organization on relevant RDNA devices |
| Cooperative logical grouping | Thread block | Workgroup / block |
| Hardware-oriented execution grouping | Warp | Wavefront (also called warp in HIP) |
| Grouping width | 32 logical threads in CUDA | Commonly 32 or 64 depending on architecture and execution mode |
| Group-scoped explicit storage | Shared memory | Local Data Share (LDS) |
| Arithmetic resources | CUDA cores and other instruction-specific units | Vector/scalar arithmetic and architecture-specific specialized units |
| Specialized matrix hardware | Tensor Cores where supported | Matrix hardware where supported |

These terms are analogies at the stated abstraction level, not hardware equivalences. Do not treat one SM as one CU in a performance equation.

## 4. Warps, wavefronts and logical grouping

### 4.1 Why group threads?

Lesson 03 used a four-position toy group to show how one operation can affect multiple logical threads. Real GPUs organize threads into larger hardware-oriented groups. Grouped instruction execution allows the hardware to share scheduling and control work across multiple positions while maintaining the thread-level behavior defined by the programming model.

This organization is useful when many threads execute similar instructions on different data. If each thread transforms a different pixel or array element, the same arithmetic instruction can serve many positions. If threads choose different control-flow paths, fewer positions may participate in an issued instruction.

### 4.2 A CUDA warp

A CUDA warp contains 32 logical threads. For a one-dimensional CUDA block of 128 threads with indices 0–127, consecutive indices are grouped as follows:

```text
Block B0: 128 logical threads

Warp 0: thread   0 ...  31    (32 positions)
Warp 1: thread  32 ...  63    (32 positions)
Warp 2: thread  64 ...  95    (32 positions)
Warp 3: thread  96 ... 127    (32 positions)
```

Logical thread 45 belongs to warp 1 and has position 13 in that warp, using zero-based numbering. A warp's position is not a persistent address of a dedicated physical CUDA core. The same hardware resources may serve instructions belonging to many different resident groups over time.

CUDA warps do not require all 32 logical threads to make progress in permanent lockstep for program correctness. Different thread paths, active masks and modern independent thread scheduling mean that assumptions about implicit communication and ordering are unsafe. Cooperating code must use appropriate synchronization. Detailed warp intrinsics and memory-ordering APIs are deferred.

### 4.3 An AMD wavefront

On an AMD wave64 configuration, a wavefront contains 64 logical thread positions. The same 128-thread one-dimensional workgroup can therefore be organized conceptually as:

```text
Workgroup B0: 128 logical threads

Wavefront 0: thread  0 ...  63    (64 positions)
Wavefront 1: thread 64 ... 127    (64 positions)
```

The AMD Instinct MI300X, based on CDNA 3, is a documented example with wavefront size 64 (SPEC). Relevant RDNA architectures support wave32 and wave64 modes; the actual mode depends on the device and compiled program. Do not apply the MI300X width to every AMD GPU. CUDA's 32-thread warp is also not a universal GPU width.

For the worked examples, the CUDA grouping rule is used for CUDA blocks and a simple consecutive-index grouping is assumed for the illustrative one-dimensional AMD wave64 workgroup. An architecture's actual mapping for more complicated workgroup shapes must be established from its programming model.

### 4.4 A wavefront width does not equal physical execution width

A logical group of 64 threads need not be serviced by 64 physical arithmetic lanes all in one cycle. Depending on architecture and instruction, its work may be issued or serviced across multiple hardware cycles or execution paths. Different pipelines may have different initiation rates and latencies. The execution resources may also be busy serving other instructions.

For example, a purely hypothetical vector pipeline with 16 arithmetic positions can process a 64-position group in four sets of 16 if all positions participate and the model allows one set per service step. That arithmetic relation does not establish four elapsed clock cycles on any actual AMD GPU. It ignores issue policy, pipeline overlap, masks, memory dependencies and completion latency.

Similarly, the fact that a CUDA warp has 32 positions does not imply a universal 32-operation-per-cycle issue rate for every instruction or every SM. Logical grouping width, physical pipeline width, instruction issue rate and instruction completion latency are different quantities.

### 4.5 Grouping and active masks

Consider an illustrative eight-position subset of a group, with logical input values `[2, 7, 4, 9, 6, 1, 8, 3]`. The rule is to double even values and add one to odd values. In the toy lane order from left to right:

| Logical position | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Input | 2 | 7 | 4 | 9 | 6 | 1 | 8 | 3 |
| Even-path participation | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| Odd-path participation | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| Final output | 4 | 8 | 8 | 10 | 12 | 2 | 16 | 4 |

If both arithmetic paths are issued separately in the simplified model, each has four useful positions. Eight useful arithmetic operations occupy 16 potential position-operation slots, giving a useful-slot fraction of `8/16 = 50%`. The masks describe active positions for particular instructions; the group can remain resident regardless of whether all positions participate. This is SIM, not measured warp efficiency, device activity or performance.

## 5. Numerical reasoning: grouping logical threads

All examples in this section are synthetic arithmetic (SIM) unless explicitly identified as documented hardware characteristics. Use paper or a calculator. A group-width calculation is not a launch configuration recommendation.

### 5.1 Group count for one block

Let `T` be the number of logical threads in one block, and `W` the width of the execution group. Assume positive integers, a valid block configuration and consecutive group formation.

```text
Groups per block G = ceiling(T / W)
Modeled group positions = G × W
Unused tail positions = G × W − T
```

Ceiling means round up to the smallest whole number at least as large as the result. For example, `ceiling(4.125) = 5`. A final group can have fewer valid thread positions than its full width.

### 5.2 Worked example — 128 logical threads

For CUDA, `W = 32`:

```text
G = ceiling(128 / 32) = 4 warps
Unused positions = 4 × 32 − 128 = 0
```

For the documented MI300X wave64 width, using the same synthetic workload:

```text
G = ceiling(128 / 64) = 2 wavefronts
Unused positions = 2 × 64 − 128 = 0
```

Neither result establishes relative speed or simultaneous cycles. A wavefront containing twice as many positions does not establish twice the instruction throughput.

### 5.3 Worked example — 130 logical threads

| Step | Width 32 | Width 64 |
|---|---:|---:|
| Unrounded division | 4.0625 | 2.03125 |
| Rounded-up group count | 5 | 3 |
| Total modeled group positions | 160 | 192 |
| Valid logical threads | 130 | 130 |
| Unused tail positions | 30 | 62 |
| Valid-position fraction | 130/160 = 81.25% | 130/192 ≈ 67.71% |

The final group contains two valid thread positions in both cases. With width 32, the first 128 threads fill four groups; with width 64, they fill two groups. This calculation models grouping only. A fraction of valid positions is not the fraction of time a physical execution unit is busy. It also does not measure divergence inside otherwise valid positions.

### 5.4 Group boundaries matter

Do not round the entire grid's thread count as if all threads belonged to a single block. Groups are formed within block/workgroup boundaries in this model.

Example: two blocks of 33 logical threads each, width 32.

```text
Per block: ceiling(33 / 32) = 2 groups
Two blocks: 2 × 2 = 4 groups
Valid threads: 2 × 33 = 66
Modeled group positions: 4 × 32 = 128
Unused positions: 128 − 66 = 62
```

Rounding `66/32` directly would give 3, which is incorrect for these two separate blocks. Each block has its own partially filled last group. In a real workload, blocks and valid data elements may also differ: a launched thread may exist but intentionally skip its data operation when its index is outside the input range. Detailed kernel and grid indexing follows in lesson 12.

### 5.5 Thread ID, group index and lane position

For consecutive zero-based indices inside one block, use integer quotient and remainder:

```text
Group index = floor(thread index / group width)
Position in group = thread index modulo group width
```

Floor rounds down, and modulo gives the remainder. With thread index 95 at width 32, `95 = 2 × 32 + 31`, so the group index is 2 and position is 31. At width 64, `95 = 1 × 64 + 31`, so the group index is 1 and position is 31. These are logical identities, not a promise about the physical arithmetic lane or execution time.

## 6. Work dispatch, residency and instruction scheduling

### 6.1 Two levels of scheduling

When an application submits a GPU operation, the programming environment describes its logical workload. Here, *kernel* means a device-side function executed by GPU threads, not the operating-system kernel. The detailed launch model belongs to lesson 12.

Two different decisions occur at a high level:

1. **Work placement:** assign blocks or workgroups to available compute resources, subject to the architecture and resource limits.
2. **Instruction issue:** select ready resident groups to send instructions to suitable execution pipelines.

These are not the same operation. A block may be assigned and resident while its threads are waiting for memory. A group may be ready but not selected because another group or a required pipeline is competing for issue capacity.

```text
Submitted logical workload
          |
          v
Blocks / workgroups awaiting admission
          |
          | available resources and placement constraints
          v
Admitted work on an SM / CU-related execution cluster
          |
          v
Resident warp / wavefront contexts
          |
          | readiness and issue constraints
          v
Selected instruction(s) -> appropriate execution pipelines
          |
          v
Results available -> further instructions -> completion
          |
          v
Resources become available for subsequent work
```

For ordinary CUDA block execution, a block is not subdivided across different SMs. Multiple blocks may reside on one SM. AMD workgroup placement should be interpreted in the context of the specific CU or WGP organization. This diagram does not guarantee ordering, particular placement or fairness between individual blocks. It is not an explanation of GPU preemption or multi-process scheduling.

### 6.2 Resident, eligible, issued and completed

A resident group has been admitted and its execution context is allocated on the relevant hardware. In GPU profiler terminology, allocated resident warps may also be called *active warps*. This meaning of active is different from an active lane or actively executing a computation.

| State or term | Meaning in this lesson | Example |
|---|---|---|
| Pending | Work not admitted to a compute cluster | A new block waits for register capacity. |
| Resident (active warp in relevant tool terminology) | Execution state and required resources allocated | A group has registers but is awaiting a load. |
| Eligible / ready | A resident group can issue its next instruction under the applicable scheduler conditions | Required operands and issue conditions are available. |
| Issued | A scheduler selected a group and dispatched an instruction | An add instruction is sent to an arithmetic pipeline. |
| In flight | An issued operation is still being processed or awaiting completion | A memory instruction has not returned its result. |
| Completed | The instruction or workload, as specifically stated, has finished | A block finishes; its remaining block allocations can be released. |

Resident, eligible and issued are related but not mutually exclusive permanent categories. A group that issues one instruction remains resident if further work remains. It can become ineligible while waiting for a dependency, then become eligible again. A resident group can have inactive positions. Issuing an instruction is not the same as completing it.

### 6.3 Why switching between groups can be efficient

GPUs keep the execution contexts of admitted groups in hardware resources. This includes the information needed to resume instruction execution and access per-thread values. Because multiple contexts are already available, the scheduler can select ready work without the kind of full operating-system context switch that would be required to replace an unrelated CPU process.

That does not make all GPU scheduling and switching overhead zero. The number of resident contexts, ready instructions, pipelines, dependencies and issue opportunities remains limited. Nor does selecting another group make a memory request itself return sooner.

### 6.4 Latency hiding: a simple scheduling trace

Suppose one fictional execution cluster has a single modeled issue opportunity per step. Group A issues a memory load at step 0. Its dependent arithmetic instruction cannot issue until step 4. Group B has three independent, ready arithmetic instructions. Assume the necessary pipelines can accept the selected instructions and that B's three instructions have no dependencies preventing this schedule. The following is a possible paper trace, not a hardware timing claim.

| Modeled step | Group A | Group B | Selected instruction |
|---:|---|---|---|
| 0 | Load is ready | Ready | A: load |
| 1 | Waiting for load | Ready | B: arithmetic 1 |
| 2 | Waiting for load | Ready | B: arithmetic 2 |
| 3 | Waiting for load | Ready | B: arithmetic 3 |
| 4 | Dependent arithmetic is ready | No further issue required | A: dependent arithmetic |

```text
Step                    0       1       2       3       4
A's load/dependency     LOAD    WAIT    WAIT    WAIT    ADD
B's independent work    ready   ADD1    ADD2    ADD3    done issuing
Modeled issue slot      A       B       B       B       A
```

Without group B, the three intermediate issue opportunities would be unused in this model. With B, the modeled scheduler finds work for all five opportunities. Both traces have the same A dependency availability at step 4; the scheduler has filled waiting time with other useful work, not reduced the load's inherent latency.

Do not conclude that the A result is completed at step 4. Step 4 only indicates issue of A's dependent arithmetic; completion can occur later. Do not compare the overall speed of the two traces as if their work were identical: the trace with B issues additional work. In real hardware, many other pipeline constraints apply.

### 6.5 Why latency cannot always be hidden

Suppose A and B are both waiting for dependent data at the same issue opportunity. If no other eligible work exists, the scheduler may have nothing to issue. More resident groups improve the *opportunity* to find independent work but not the guarantee.

Common reasons for insufficient progress include:

- Many groups waiting on memory or a shared bottleneck.
- Long dependency chains with little independent work.
- A barrier waiting for other participating threads.
- A required instruction pipeline already saturated or unavailable.
- Insufficient logical work or too few admitted groups.
- High register or shared-storage demands reducing residency.

A high number of resident groups can coexist with very few eligible groups. A scheduler can also have ready groups but issue only a subset because the available execution resources are finite. These distinctions matter when interpreting GPU performance problems.

## 7. Resource limits and occupancy awareness

### 7.1 Why residency is limited

An SM or CU cannot hold an unlimited number of logical threads. Each admitted group consumes hardware execution state, and each admitted block or workgroup may consume resources that are shared within that block.

| Resource | Why it can limit residency |
|---|---|
| Registers | Per-thread operands and temporary values occupy a finite register file. More registers required per thread can reduce the number of groups admitted. |
| Shared memory / LDS | A block's allocated group-scoped storage consumes finite on-chip capacity. More storage per block can leave less space for other blocks. |
| Warp / wavefront slots | The architecture limits how many group contexts can be resident. |
| Thread and block/workgroup limits | Hardware has limits on threads per block, resident blocks and other structural quantities. |
| Additional architectural constraints | Resource allocation granularity, partitions, instruction state, barriers or other limits can affect the actual admission decision. |

A *register* is a small fast storage location used for a thread's values; a register file is the hardware collection of those resources. A *register allocation* is not a count of physical CPU cores. Large thread counts may require more aggregate storage if each thread needs many registers.

A block that reserves group-scoped shared memory can retain that allocation even while it waits. This is why idle execution resources do not necessarily imply that more blocks can be admitted immediately. Lesson 05 explains storage scope, cache behavior, register spilling and locality in depth.

### 7.2 Occupancy: what the ratio means

Occupancy is a measure of concurrent group residency relative to the hardware's supported resident-group capacity. In a simplified NVIDIA-style per-SM description:

```text
Occupancy = resident warps / maximum supported resident warps
Occupancy (%) = that ratio × 100
```

Analogous wavefront occupancy concepts exist for AMD GPUs. Actual metrics may be defined per SIMD, CU, SM or another aggregation level, with a particular time window or set of active cycles. Use the exact device, scope, mode and metric definition before interpreting a reported percentage. Do not compare two devices using unmatched denominators.

Theoretical occupancy is the maximum residency ratio permitted by the stated resource constraints and launch configuration, under the relevant assumptions. Achieved occupancy describes residency actually obtained over the applicable execution interval and metric definition. It can be lower because of workload size, startup and tail effects, load imbalance or other runtime conditions.

For a hypothetical SM supporting 16 resident warps, if an assumed valid configuration allows 8 resident warps:

```text
Theoretical occupancy in the model = 8 / 16 × 100 = 50%
```

That means half of the modeled group capacity can be resident, not that half the arithmetic units are busy. It does not tell us how many lanes participate, which instructions issue, or how quickly the application finishes.

### 7.3 Worked resource reasoning — synthetic SM

This is a paper-based illustration of how constraints combine, not an actual hardware occupancy calculator. No listed capacity represents a particular device. Assume a fictional SM with width 32, maximum 16 resident warps, maximum 4 resident blocks, maximum 512 resident threads, 16,384 allocatable 32-bit registers and 32 KiB block-scoped shared storage. All capacities are assumed independently usable, and allocation rounding, architectural partitions and extra limits are ignored. There is ample pending work.

Each block has 128 threads (four full warps), needs 32 registers per thread and reserves 8 KiB shared storage.

| Constraint | Calculation | Maximum blocks under that constraint |
|---|---|---:|
| Block limit | Given | 4 |
| Warp slots | floor(16 / 4) | 4 |
| Resident threads | floor(512 / 128) | 4 |
| Registers | 128 × 32 = 4,096 registers/block; floor(16,384 / 4,096) | 4 |
| Shared storage | floor(32 KiB / 8 KiB) | 4 |

The modeled resources permit four blocks, hence 16 resident warps. The theoretical occupancy in the paper model is `16/16 = 100%`.

Now suppose another version of the same abstract operation uses 64 registers per thread, with the same other demands:

```text
Registers per block = 128 × 64 = 8,192
Register-limited blocks = floor(16,384 / 8,192) = 2
Other limits each allow 4 blocks
Modeled resident blocks = 2
Resident warps = 2 × 4 = 8
Modeled theoretical occupancy = 8 / 16 × 100 = 50%
```

A count of registers is not a count of bytes. If desired, the assumed 8,192 32-bit registers correspond to `8,192 × 4 = 32,768 bytes = 32 KiB` of logical register storage per block in this example. Actual register-file allocation can include hardware granularity and distinct register categories; this conversion does not describe VRAM usage.

Consider instead 32 registers per thread and 12 KiB shared storage per block. Three blocks would require 36 KiB, beyond 32 KiB. Only two blocks fit under the storage limit, so the modeled occupancy is again 50%. A version requiring more than the total available resource for even one block cannot be admitted under the stated assumptions. On actual devices, invalid resource requirements may prevent a launch; do not attempt to trigger a launch failure.

### 7.4 Higher occupancy is not a universal optimization target

The version with 64 registers per thread may keep more intermediate results in registers and avoid other data movement or repeated work. The version with greater shared-storage demand may reuse data more effectively. In either case, fewer resident groups can still provide enough ready instructions to keep the bottleneck pipeline busy.

Conversely, a lower-register version may admit more groups but perform additional instructions, suffer spills or contend for memory resources. More occupancy is valuable if it improves progress under the actual bottleneck, not merely because the number is larger. Choosing resource usage, tuning a real launch or investigating spills requires later GPU programming and profiling knowledge; do not change compiler flags or force occupancy targets here.

## 8. Interpreting performance and architecture specifications

### 8.1 Separate the metrics before comparing devices

| Quantity | Question answered | Does not establish |
|---|---|---|
| Group width | How many logical positions form a warp or wavefront in this mode? | Operations per clock cycle or overall speed. |
| Theoretical occupancy | What fraction of residency capacity can this configuration admit? | Actual achieved residency or throughput. |
| Achieved occupancy | What residency was observed under the tool's defined scope and interval? | Arithmetic-pipeline efficiency or request latency. |
| Eligible groups | How much resident work is ready for the next issue decision? | All ready groups will issue simultaneously. |
| Issue activity | How frequently or how many instructions are issued under a particular definition? | Every instruction has the same cost or useful work. |
| Active-lane participation | Which logical positions participate in a particular grouped instruction? | Whole-GPU occupancy or device activity. |
| GPU activity / utilization | How a particular tool reports activity for defined hardware and sampling conditions | A universal fraction of theoretical FLOP/s. |
| Achieved throughput | Completed work per unit time for a defined workload | Identical response latency or quality. |
| End-to-end latency | Elapsed time over a defined request or batch boundary | The individual device pipeline bottleneck. |

For the paper trace in section 6, the fraction of modeled issue opportunities used is `5/5 = 100%`. It is not occupancy, since no maximum resident-group capacity was specified in that trace. For the example in section 4.5, the 50% useful-slot fraction is not the same as 50% occupancy from section 7. The numbers happen to coincide, but they have different definitions and denominators.

### 8.2 Synthetic comparison: occupancy versus performance

Assume two alternative implementations of the same correct workload produce 1,200 identical results, with equal output quality. The following timings and occupancy values are invented for this teaching exercise; both elapsed times use the same end-to-end boundary. No real hardware test was performed.

| Implementation | Modeled achieved occupancy | End-to-end elapsed time | Computed throughput |
|---|---:|---:|---:|
| A | 75% | 30 ms | 40,000 results/s |
| B | 50% | 24 ms | 50,000 results/s |

```text
A: 1,200 / 0.030 = 40,000 results/s
B: 1,200 / 0.024 = 50,000 results/s
B speedup over A = 30 / 24 = 1.25×
B throughput increase = (50,000 − 40,000) / 40,000 × 100 = 25%
Elapsed time reduction = (30 − 24) / 30 × 100 = 20%
```

The hypothetical B finishes faster despite lower occupancy. Possible explanations include better reuse, fewer instructions or a more effective instruction mix. These are diagnostic hypotheses, not established causes. The example is SIM; it is not evidence of an actual occupancy/performance relationship on a particular device.

### 8.3 Why raw GPU core counts cannot rank accelerators

Two accelerators may use different definitions of a core, execution-unit counts, vector widths and organization of scheduling resources. Even two GPUs from the same vendor may differ in supported instructions, precision formats, matrix hardware, clocks, memory bandwidth, cache behavior and power limits. A workload can be limited by memory, dispatch overhead, synchronization, dependency chains or host-side work rather than general arithmetic throughput.

A useful comparison asks what problem needs solving and under what constraints:

- What operators and numerical formats are needed, and which execution resources support them?
- Is the workload large enough to keep the device supplied with ready work?
- What memory capacity and bandwidth are available, and how much traffic is required?
- Do the software stack, device architecture and libraries support the required implementation?
- Are the performance figures for the same quality target, workload, timing boundary and power conditions?
- Is the goal interactive latency, aggregate throughput, training time, energy efficiency or cost per successful result?

**Illustrative product-reading exercise (SPEC + SIM):** NVIDIA CUDA documents a warp width of 32, and AMD documents the MI300X wavefront width of 64. For the same logical 256-thread block, these widths imply eight CUDA warps or four MI300X-width wavefronts in the assumed grouping model. The widths are architectural specifications; the workload and derived group counts are a teaching exercise, not observed execution. No speed ranking follows from them. Do not claim either device is the newest model or infer application superiority.

### 8.4 Small and large workloads

Even if each compute cluster has room for many groups, a tiny workload may not supply enough blocks to occupy the entire device. A large workload may require many rounds of admission as completed work releases resources. Neither size alone proves efficiency.

Consider a synthetic device with four clusters, each supporting at most two resident blocks for a particular workload. It has eight modeled block slots across the device. A workload with three ordinary blocks can fill at most three of those eight slots. The simple device-wide block-slot fraction is `3/8 = 37.5%`. This is not an actual achieved warp occupancy metric; blocks could differ in group counts and the distribution over time is unknown. A workload with 20 blocks requires at least three admission batches if one additionally assumes synchronized equal-duration batches of eight slots. Real hardware need not operate in synchronized batches and can admit work as resources free up.

## 9. Industry applications, trade-offs and troubleshooting

### 9.1 Applications in AI and computing

| Application | Relevance of execution organization | Engineering question |
|---|---|---|
| Image preprocessing | Many independent pixel or element transformations can supply grouped work. | Is preprocessing or transfer dominating end-to-end time? |
| Deep learning dense layers | Matrix-oriented operators may use specialized execution units when eligible. | Do the model operators and numerical formats map to supported implementations? |
| Embedding lookup and sparse models | Irregular access patterns and variable work can reduce ready-group availability. | Is memory behavior rather than arithmetic the limiter? |
| LLM inference | Work can differ between request processing and token generation; batching and memory behavior affect readiness. | Is the required latency maintained while increasing throughput? |
| GPU-backed service | Requests, queues and CPU preprocessing influence the amount of ready GPU work. | Where is the end-to-end bottleneck? |
| Scientific computing | Repeated parallel operations can benefit from many resident groups. | Are dependencies, numerical requirements or resource limits preventing progress? |

These are general engineering connections, not claims about the kernel implementation of any named framework or model. Later modules develop the mathematical and software tools to evaluate such questions.

### 9.2 Engineering trade-offs

More resident groups may hide some waiting time, but their contexts require registers and block-scoped resources. More on-chip storage per block may improve reuse but reduce residency. A smaller block may allow finer work distribution, while a larger block may permit different cooperation patterns; no universal best size follows from a warp width. Group width also affects tail participation and branch behavior in the modeled examples, but instruction handling and physical architecture determine real performance.

Power, thermal limits, clocks and the type of supported instructions matter in practice. An advertised peak rate is a capacity under specified conditions, not a measured model throughput. Hardware choices also depend on runtime and software support. Evaluate cost per useful result and workload-specific performance, not merely advertised core counts. A higher-power or more expensive device is not automatically the better choice.

### 9.3 Evidence-based diagnostic reasoning

At this foundational stage, diagnose using supplied cases or existing authorized records. Do not run a profiler, deliberately cause a stall, force a high occupancy kernel, change clocks, allocate memory or install a toolkit just to collect data. Detailed GPU monitoring follows in lesson 16; system performance measurement is developed further in module 17.

| Synthetic observation (SIM) | Plausible explanations | Safe next evidence to seek |
|---|---|---|
| Low device activity, workload has very few blocks | Insufficient independent work; host delay or gaps between operations | Workload size, request timing and existing authorized application logs. |
| Many resident groups but few eligible groups | Data dependencies, memory waits, synchronization | Existing matched timing records and documented operator behavior; no intrusive execution required. |
| High occupancy, low end-to-end throughput | Memory or instruction bottleneck; host overhead; excess work | End-to-end stage timings, workload identity and metric definition. |
| Low occupancy, satisfactory throughput and latency | Enough ready work to keep the relevant pipeline busy; resource-intensive but efficient reuse | Check quality and service objectives; do not optimize occupancy for its own sake. |
| Two models of GPU show different core counts | Different naming and execution structures, supported operations and memory paths | Exact product variant, architecture and software support; matched workload evidence. |
| High reported device activity with slow requests | Queuing, memory traffic, inefficient work, or measurement-window effects | Request boundaries, queue times, workload and exact metric scope. |

Start with what is known. Form at least two plausible hypotheses if the symptom is ambiguous. Choose an observation that could distinguish them. Only call a cause verified when appropriate evidence supports it. Lack of a GPU is not a failure of the theoretical lesson.

## 10. Guided practical activity — Map logical work to GPU hardware

**Purpose:** Demonstrate chip-to-group hierarchy, thread grouping, resident versus ready work, resource limitations and evidence interpretation. This is a lesson-level activity, not the module's later guided laboratory or assessed project.

**Tools:** Paper, pencil, calculator or a trusted installed plain-text editor. Use a private learning workspace if saving notes. No hardware, GPU workload, shell command, driver installation, administrator access, cloud subscription or purchase is required. Use the supplied configurations only. Stop if a tool unexpectedly requests privileges, exposes unrelated records or requires spending.

### Step 1 — draw two conceptual accelerators

Draw a chip with four hypothetical NVIDIA SMs, then another diagram with four hypothetical AMD CUs. Add work-dispatch arrows, group schedulers, arithmetic paths, matrix hardware where supported, register resources, shared memory or LDS, and a device-level memory interface. Label each vendor's terms separately. Put the actual warp width 32 and the documented MI300X wavefront width 64 in separate annotations; the four-cluster drawings are fictional and do not represent either product's chip layout.

Expected outcome: your diagrams clearly separate logical group state from physical execution resources. SM and CU must not be shown as exact hardware equivalents. On-chip shared memory and LDS must not be labeled as shared system RAM.

### Step 2 — trace group assignments

Use one synthetic 128-thread block. Draw four CUDA warp rows (0–31, 32–63, 64–95, 96–127). Draw two wave64 rows (0–63, 64–127). Now repeat for 145 threads. Calculate full and partial groups at both widths.

Expected results: width 32 gives five groups, 160 positions and 15 unused positions; width 64 gives three groups, 192 positions and 47 unused positions. The final group contains 17 valid threads in each case. Explain why no timing or arithmetic-core count can be derived from these results.

### Step 3 — build a scheduling trace

Draw five columns for steps 0–4. Group A issues a load at step 0 and cannot issue its dependent instruction before step 4. Group B has three independent ready instructions. Fill steps 1–3 with B's instructions; place A's dependent issue at step 4. Mark A as resident but waiting between steps 1 and 3.

Next change the scenario: B can issue only one instruction at step 1 and then must wait until step 4, when its next instruction becomes eligible. Assume A is selected at step 4. Show steps 2 and 3 as unused. B remains eligible but unselected at step 4. Under the single-slot paper model, three of five issue opportunities are used (60%). No result is claimed about completion time or actual GPU utilization.

### Step 4 — model finite resources

Reuse the fictional SM in section 7.3 but choose a new block requirement: 128 threads, 48 registers per thread, 8 KiB shared storage. Compute the number of blocks allowed by the register count. Then identify the most restrictive modeled constraint and the theoretical occupancy.

Expected calculation: `128 × 48 = 6,144 registers/block`; `floor(16,384/6,144) = 2 blocks`. The other listed constraints permit four blocks. Thus two blocks, eight warps, 50% modeled theoretical occupancy. Explain why real hardware allocation granularity and other limits could change the result.

### Step 5 — interpret the result as an engineer

In two sentences, distinguish the following: (a) 50% modeled theoretical occupancy; (b) a measured device activity reading of 50% if a tool and sampling window were provided; (c) 50% useful-slot fraction in a divergence model. State why no actual measurements were made here. Identify two additional facts that would be required to compare real accelerator performance: for example, matched workload and timing boundary, or supported execution format and memory traffic.

### Step 6 — record evidence

Use the lesson 04 record in `learning-notes.md`. A suggested evidence entry is `L04-E01`.

| Field | Example of an appropriate entry |
|---|---|
| Evidence class | SIM for the drawn workload, scheduling and resource examples |
| Fixture | Lesson 04 guided activity, steps 1–4 |
| Input and method | State thread count, width, scheduling assumptions, resource capacities and calculations |
| Conclusion | A count or ratio within the specified paper model |
| Limitation | No live GPU execution, timing or profiling; actual device residency unknown |
| Correction | Record mistakes and show a new independent solution |

Document product-specific width facts separately as SPEC with exact architecture identity and verification metadata when using the learning journal. Never label hypothetical traces as OBS. Do not record serial numbers, device UUIDs, credentials, usernames or unrelated system information. If you cannot verify an optional real-device detail, mark it UNKNOWN and continue with the paper exercise.

## 11. Independent practice questions

Attempt these without reading section 12. Use explicit units, assumptions and definitions. Do not merely memorize numbers. All workloads and resource configurations below are synthetic.

1. Explain the difference between a CPU core, a GPU execution lane, a logical thread and a warp/wavefront.
2. Draw a GPU with multiple SMs. Label its schedulers, general arithmetic, matrix resources, registers and shared memory. Describe each component's responsibility.
3. Draw an analogous AMD CU-oriented diagram. Explain why a CU and SM are not identical accounting units and what LDS means.
4. For one block with 256 threads, calculate group counts at widths 32 and 64. What does this tell you about physical arithmetic unit count?
5. For one block with 192 threads, calculate group counts at widths 32 and 64 (the journal exercise). Calculate unused tail positions.
6. For one block with 193 threads at width 32, compute groups, total modeled positions and unused tail positions.
7. Repeat question 6 at width 64. Compare the valid-position fractions without ranking hardware speed.
8. Two blocks contain 65 threads each. Calculate total groups at width 32. Explain the error in rounding the total thread count directly.
9. For logical thread index 95 inside a block, find the group index and position at widths 32 and 64.
10. Why might a logical group of 64 positions not execute all its arithmetic in one physical cycle? Give two reasons.
11. A resident group waits for a load. A different resident group is ready but not selected because the scheduler issues a third group's instruction. Identify the state of each group and distinguish issue from completion.
12. In a one-slot model, step 0 issues a load, steps 1–2 have no eligible groups, step 3 issues another group's arithmetic and step 4 issues dependent arithmetic. What fraction of issue opportunities is used? Does it measure occupancy?
13. A synthetic cluster has capacity for 20 resident groups; a configuration admits 12. Calculate its modeled theoretical occupancy. If a hypothetical matched time-average residency is 10 groups, calculate the corresponding achieved ratio under that denominator.
14. Reuse the fictional SM in section 7.3. Each block contains 128 threads, uses 32 registers per thread and needs 16 KiB shared storage. Calculate the modeled limiting resource, resident blocks, resident warps and occupancy.
15. For question 14, halve shared storage to 8 KiB and leave other assumptions unchanged. What changes? Does the application necessarily run twice as fast?
16. A synthetic implementation completes 900 results in 18 ms at 50% modeled achieved occupancy; another completes the same 900 results in 30 ms at 75%. Compute both throughputs and the first implementation's speedup. Identify one plausible explanation and one missing piece of evidence.
17. Explain why CUDA warps and AMD wavefronts can use different widths. Identify a documented wave64 device and explain why an RDNA device cannot automatically be assumed to have wave64 execution for a given program.
18. An engineer reports, 'The GPU has twice the core count, so it will train my model twice as fast. Occupancy is 100%, so all cores must be fully productive.' Correct both claims and describe what a valid comparison would require.
19. A hypothetical service has high device activity but poor response latency. Give two plausible causes, a safe next check and an uncertainty that remains.
20. Classify each as SPEC, SIM, OBS or UNKNOWN: documented CUDA warp width; your paper scheduling trace; a real authorized observation with its tool and timestamp; the achieved throughput of a GPU you have not tested or obtained matching evidence for. Explain why the lesson does not require the third item.

## 12. Independent practice solutions

**1.** A CPU core is a general-purpose instruction-execution resource that may itself contain many pipelines. A GPU execution lane is an arithmetic/data path or a logical grouped position, depending on the term's use. A logical thread is a work and state abstraction, not a physical core. A warp/wavefront is a grouping of logical threads that can be handled through grouped issue. The hardware schedules many such logical contexts on finite resources.

**2.** Your diagram should place SMs beneath device-level dispatch and within the memory-system context. Each SM should show resident group contexts, scheduling/issue, arithmetic and supported specialized pipelines, register resources and block-scoped shared storage. No particular physical arrangement or count is implied.

**3.** Show CUs or the appropriate larger organization, resident wavefronts, scheduler, arithmetic paths and register resources, LDS and cache access. LDS means Local Data Share, group-scoped on-chip storage, not shared system memory. The internal organization, grouping width, pipeline resources and metric definitions differ from NVIDIA SMs.

**4.** `256/32 = 8`; `256/64 = 4`. Both fit exactly. The numbers describe logical group counts, not dedicated arithmetic units, physical execution width or elapsed cycles.

**5.** `192/32 = 6`; `192/64 = 3`. In both cases the modeled positions total 192, so the unused tail count is zero.

**6.** `ceiling(193/32) = 7`; `7×32 = 224`; `224−193 = 31` unused positions.

**7.** `ceiling(193/64) = 4`; `4×64 = 256`; `256−193 = 63` unused positions. Fractions: `193/224 ≈ 86.16%` and `193/256 ≈ 75.39%`. They model logical tail fill, not physical pipeline activity or performance.

**8.** Per block `ceiling(65/32) = 3`. Total `2×3 = 6`. Directly rounding `130/32` gives 5, which incorrectly merges partial groups across different blocks.

**9.** At width 32: group 2, position 31. At width 64: group 1, position 31. Use quotient and remainder within the block.

**10.** The execution pipeline may have fewer physical paths than group positions, or an instruction may require multiple service steps. Different issue rates, pipeline latency, masks, dependencies and instruction categories also matter. Logical width alone does not specify a cycle count.

**11.** The first group is resident but not eligible while its dependency is unresolved. The second is resident and eligible but not selected. The third is selected and issues an instruction. Issued work may remain in flight; issue does not establish completion of the instruction or group.

**12.** Three of five modeled issue opportunities are used, so `3/5 = 60%`. No occupancy result follows; resident-group counts and maximum capacity were not supplied.

**13.** Modeled theoretical occupancy is `12/20 = 60%`. The hypothetical achieved ratio is `10/20 = 50%` under the stated matched averaging definition. Neither is application throughput.

**14.** Four warps per block. Shared storage permits `floor(32/16)=2` blocks, while the other modeled limits permit four. Two blocks give eight warps, hence `8/16=50%` modeled occupancy.

**15.** Shared storage now permits four blocks, so the stated model permits four blocks and 16 warps, or 100% theoretical occupancy. This doubles modeled residency, not necessarily throughput. Instruction count, memory reuse, latency hiding, bottlenecks and actual scheduling remain unknown.

**16.** First throughput: `900/0.018 = 50,000 results/s`; second: `900/0.030 = 30,000 results/s`. Speedup of first over second: `30/18 ≈ 1.67×`. It could be due to better reuse or less work, but the cause requires matched instruction or traffic evidence and relevant timing information. The numbers are synthetic.

**17.** Architectures organize their instruction execution and vector resources differently. CUDA uses width 32; the CDNA 3 MI300X is documented with wavefront size 64. RDNA architectures can use wave32 and wave64 modes where supported. The actual compiled mode and device documentation establish the applicable width; vendor name alone is insufficient.

**18.** Core counts are not universal hardware performance units; different architectures have different instruction pipelines, matrix resources, clocks, memory and software support. Occupancy describes residency relative to capacity, not productive arithmetic in every lane. Compare an exact supported workload with matching accuracy, software, batch, timing and measurement boundaries, plus relevant resource and cost data.

**19.** Possibilities include queuing or host-side work, memory bottlenecks or additional unproductive computation. Review existing authorized request timing and metric definitions, including the sampling window, to test the hypotheses. High activity alone cannot identify a verified root cause.

**20.** Documented width is SPEC; paper trace is SIM; actual authorized direct observation is OBS; unestablished achieved throughput is UNKNOWN. The lesson tests architectural reasoning, not live device measurement, so the observation is optional.

## 13. Summary, formula reference and common mistakes

### 13.1 Core relationships

```text
Logical work (threads)
        -> grouped into blocks / workgroups
        -> organized into warps / wavefronts
        -> admitted as resident work on compute resources
        -> eligible work selected for instruction issue
        -> physical pipelines perform instructions
        -> completion frees resources for additional work
```

The GPU executes many logical threads using finite physical resources. A group can be resident without being ready, ready without being issued, and issued without being completed. A warp or wavefront width is not a physical arithmetic-unit count. NVIDIA SMs and AMD CUs are useful analogous concepts but cannot be substituted as equivalent performance units. Occupancy is residency relative to supported capacity, not a measure of useful arithmetic or guaranteed speed.

### 13.2 Formula reference

| Quantity | Expression | Boundary |
|---|---|---|
| Groups per block | ceiling(T/W) | Positive thread count T and width W, valid configuration. |
| Total groups, equal blocks | B × ceiling(T/W) | B separate blocks; do not combine tails across boundaries. |
| Modeled unused positions per block | ceiling(T/W)×W − T | Grouping only, not measured idle time. |
| Valid-position fraction | T / (ceiling(T/W)×W) | Not divergence or achieved occupancy. |
| Group index | floor(i/W) | Zero-based index i in the assumed consecutive grouping. |
| Lane position | i modulo W | Logical position, not permanent physical ownership. |
| Registers per block (toy) | threads × registers/thread | Ignores allocation granularity and extra resource categories. |
| Theoretical occupancy (toy) | allowed resident groups / maximum resident groups × 100% | Correct resource scope and width; not actual launch prediction. |
| Achieved occupancy concept | average resident groups / appropriate capacity × 100% | Match real metric definition, time and aggregation scope. |
| Toy issue-slot use | issued slots / total modeled slots × 100% | Single-slot paper model only. |
| Throughput | completed work / seconds | Match quality, workload and timing boundary. |
| Speedup | baseline elapsed time / new elapsed time | Matched work and measurement boundary. |

### 13.3 Common mistakes

| Incorrect statement | Correct interpretation |
|---|---|
| A GPU core is a CPU core. | GPU arithmetic resources are organized and shared differently; names and roles vary. |
| An SM is a single CUDA core. | An SM contains several categories of execution and control resources. |
| AMD CUs and NVIDIA SMs are interchangeable. | They are broadly analogous but not identical hardware accounting units. |
| Every GPU uses 32-thread groups. | Width is vendor-, architecture- and mode-dependent. |
| A wave64 always completes 64 operations per cycle. | Width does not establish physical service rate, issue or completion time. |
| A resident warp is necessarily issuing an instruction. | It may be waiting or eligible but not selected. |
| Latency hiding eliminates the original memory delay. | It can fill otherwise unproductive time with independent work. |
| The entire GPU can round up one global thread count. | Group boundaries matter; separate blocks can each contain a partial group. |
| LDS is ordinary shared system RAM. | It is group-scoped on-chip storage in the relevant AMD architectures. |
| More resident groups always improve speed. | More concurrency can help, but bottlenecks and resource trade-offs determine performance. |
| Occupancy, utilization and active-lane fraction mean the same thing. | Each has a distinct numerator, denominator and scope. |
| A paper resource calculation verifies a real launch. | It is SIM; actual allocation rules and support require device-specific evidence. |

## 14. Mastery verification and next lesson

### 14.1 Closed-book assessment

Complete the following independently before consulting the answer key.

1. Draw the chip-to-thread hierarchy for both a CUDA GPU and an AMD wave64 example. Explain the duties of the scheduler, register file, general arithmetic, matrix resources and group-scoped shared storage. Explicitly distinguish logical groups from physical lanes.
2. Calculate groups for 256 logical threads at widths 32 and 64. Explain why a logical thread does not require its own simultaneous physical execution unit. For 259 threads, repeat the calculations including modeled unused positions.
3. A fictional one-slot scheduler has three resident groups at step 0. A issues a load at step 0 and is not eligible until step 3. B issues at step 1 and has no more ready instructions through step 3. C is ready throughout steps 0–3 and is selected at step 2. At step 3 select A. Draw the trace; distinguish residency, eligibility and issue. Explain what latency hiding achieved and what it did not establish.
4. Use the fictional SM capacities from section 7.3. A new version has 64 threads per block, 64 registers per thread, 16 KiB shared storage per block and two warps per block. Assume ample work and the same simple allocation rules. Determine each constraint, the modeled number of resident blocks and theoretical occupancy. Explain why this ratio need not match measured utilization.
5. Describe a realistic AI workload in which increasing occupancy may not improve end-to-end throughput. State two missing facts needed to assess it and identify a safe next observation.
6. Explain why neither equal group widths nor equal advertised core counts establish comparable accelerator performance. State the evidence classes for your calculations and for a vendor-documented width.

### 14.2 Answer key and expected reasoning

1. The diagram should separate device dispatch, compute clusters, cooperative blocks/workgroups, resident groups and physical resources. It must use the correct terminology and note architectural variation. The scheduler selects ready work, the register file stores intermediate thread state, arithmetic units execute supported instructions, specialized units handle eligible matrix work, and group storage supports cooperating threads.
2. For 256: eight warps at width 32 and four wavefronts at width 64, zero tail positions. For 259: width 32 gives nine groups and `288−259=29` unused positions; width 64 gives five groups and `320−259=61` unused positions. These groupings do not determine physical lane count or clock cycles.
3. The selected instructions are A, B, C, A. A waits at steps 1 and 2; other groups fill both modeled issue opportunities. C is ready at earlier steps but not selected. This does not prove a reduction in A's memory latency or any actual device timing.
4. Two warps/block. Block limit 4; group limit `floor(16/2)=8`; thread limit `floor(512/64)=8`; registers/block `64×64=4,096`, register limit `floor(16,384/4,096)=4`; shared storage limit `floor(32/16)=2`. The minimum is two blocks. Four resident warps out of 16 give 25% modeled theoretical occupancy. Actual activity depends on ready work and execution constraints, and real residency rules may differ.
5. A plausible example is a memory-limited operation where extra resident groups do not increase available bandwidth; or a well-performing operation where sufficient groups already keep the bottleneck busy. Needed evidence might include matched workload timing and memory traffic or the applicable tool definition. No configuration change is needed to formulate a hypothesis.
6. Group widths and marketed core counts describe different architectural quantities, not comparable instruction throughput or workload behavior. Precision, operators, data movement, quality, software, device resource limits and measurement conditions matter. Paper examples are SIM, documented width is SPEC, and actual performance remains UNKNOWN without appropriate evidence.

### 14.3 Lesson readiness checklist

- [ ] I can explain the difference between a CPU core, an arithmetic lane and a logical thread.
- [ ] I can draw and label NVIDIA SM and AMD CU-oriented architectures without claiming they are identical.
- [ ] I can explain CUDA's 32-thread warp and give a documented AMD wave64 example, including RDNA mode variation.
- [ ] I can calculate group counts at widths 32 and 64, including partial groups and separate block boundaries.
- [ ] I can distinguish resident, eligible, issued and completed work and explain latency hiding.
- [ ] I can explain how finite registers, shared storage and group/block limits constrain residency.
- [ ] I can distinguish modeled theoretical occupancy, achieved occupancy, active-lane participation, device activity and throughput.
- [ ] I can explain why a higher core count or higher occupancy does not necessarily improve application performance.
- [ ] I can give two AI-related applications and a safe diagnostic approach.
- [ ] I have completed the independent journal exercise and recorded evidence, misconceptions and corrected attempts in `learning-notes.md`.

If a checkpoint fails, return to the relevant section and solve a different example before proceeding. For incorrect grouping calculations, revisit sections 4–5. For state or latency-hiding confusion, revisit section 6. For resource and occupancy mistakes, revisit sections 7–8. For unsupported performance claims, revisit sections 8–10 and evidence classification in the journal. This checklist is a lesson-level learning aid; it does not replace the module's project rubric, quiz or final mastery gate. Reading alone is not mastery, and this lesson does not demonstrate actual GPU administration or profiling skill.

### 14.4 Curriculum handoff

The next file is `05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md`. It will explain the storage resources mentioned here: registers, shared memory/LDS, hardware-managed caches and global memory. You will learn their scope, ownership, locality and reuse, and why pressure on these finite resources can constrain GPU execution. GDDR and HBM, host-device links, matrix multiplication, numerical precision, compute runtimes and kernel launch details remain in subsequent lessons.

Advance only after you can explain the hierarchy, solve the group counts, trace the scheduler, identify the limiting resource and interpret occupancy without mistaking synthetic evidence for measured performance.
