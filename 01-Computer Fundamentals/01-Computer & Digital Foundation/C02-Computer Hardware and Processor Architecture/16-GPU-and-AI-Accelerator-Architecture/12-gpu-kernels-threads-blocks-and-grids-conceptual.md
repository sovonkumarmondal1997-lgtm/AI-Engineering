# Lesson 12 — GPU Kernels, Threads, Blocks and Grids (Conceptual)

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `12-gpu-kernels-threads-blocks-and-grids-conceptual.md`

---

## 1. Purpose, prerequisites and learning outcomes

In lesson 11, you followed a mathematical request from an application through a framework, compute library, runtime and driver to the GPU. In this lesson, we examine how that request becomes a collection of logical workers. The central question is: **How can a GPU execute a problem containing millions of data elements when it has far fewer physical execution resources?**

The answer involves expressing a computation as a kernel, dividing its logical work into groups, assigning data to individual threads and allowing the device to schedule those groups. The launch geometry describes the work, not the physical arrangement of the chip. Understanding that distinction helps explain why tensor shape, batch size, memory access patterns, dependencies and synchronization affect AI application performance.

### 1.1 Prerequisite recall

| Prior knowledge | Connection to this lesson |
|---|---|
| Earlier module 04: CPU instructions and execution | A function ultimately executes instructions on a processor |
| Earlier module 02: arithmetic and units | Integer division, rounding upward, bytes and time conversions |
| Lesson 03: SIMD and SIMT | Logical threads can be grouped for instruction execution |
| Lesson 04: SMs, CUs, warps and wavefronts | Physical resources schedule and execute logical groups |
| Lesson 05: GPU memory hierarchy | Private values, block-local storage and global memory have different scopes |
| Lesson 07: host-device transfers | Input readiness and result availability are separate from launch submission |
| Lessons 08–10: matrices, matrix units and precision | Tensor operations can be decomposed into parallel work |
| Lesson 11: GPU software layers | Runtime, driver, library and hardware cooperate to launch work |
| Earlier module 12, if already studied | Program and runtime intuition; not a new programming prerequisite |

Quick recall: What is the difference between a logical thread and a physical arithmetic lane? What happens when device memory is not yet ready? What is the scope of ordinary block-local shared memory? If you cannot explain these, revisit lessons 03–05 and 07 before attempting the activity.

### 1.2 Learning outcomes

By the end, you should be able to:

1. Distinguish a GPU kernel from an operating-system kernel and explain how a host submits GPU work.
2. Draw the relationship between a grid, blocks or workgroups, execution groups and threads.
3. Calculate zero-based global indices and determine which logical positions correspond to real data.
4. Calculate a one-dimensional launch geometry using integer ceiling division, including a partially used last block.
5. Explain how finite GPU resources can execute a much larger logical workload over time, without assuming block order.
6. Explain the difference between block-local synchronization, cross-block dependencies and host-visible completion.
7. Trace an elementwise operation and a conceptual two-stage reduction without writing a GPU program.
8. Interpret simplified block-size, launch-overhead and resource trade-offs without claiming a universal optimum or measured performance.

### 1.3 Scope, safety and evidence

This is a foundational architecture lesson, not a CUDA or HIP programming tutorial. All activities can be completed on paper using simple arithmetic or an existing calculator. No GPU, code execution, compiler, new software, cloud account, paid resources, elevated permissions or system configuration changes are required. Do not allocate device memory, deliberately cause invalid accesses, launch kernels or run benchmarks for evidence. If saving notes, use only the previously authorized private workspace; otherwise use paper. Do not include identifiers, credentials, private data or unrelated system information.

Use the module's evidence labels consistently: **SPEC** means a documented specification or capability, **EST** a derived estimate with stated assumptions, **SIM** a synthetic example and its arithmetic consequences, **OBS** a direct authorized observation, and **UNKNOWN** information not established. All invented lists, launch geometries, hardware limits and timing records in this lesson are SIM. Their calculated results are not actual GPU measurements. A documented programming-model guarantee is not proof of an installed environment's capabilities.

We defer real CUDA/HIP syntax, kernel compilation, detailed race-condition analysis, atomics, warp primitives, stream/event APIs and profiler use to later study. An optional paper-only two-dimensional illustration extends the indexing idea; mastery in this lesson concentrates on one dimension.

---

## 2. What is a GPU kernel?

### 2.1 A unit of work expressed as a device program

A GPU kernel is a function intended to run on the device as a launched parallel computation. In the common CUDA/HIP model, launching a kernel creates a grid of logical threads that execute the kernel program. Each thread may use its identifiers to select different data and may follow a different control path. A device helper function called inside a kernel is not necessarily itself a separately launched kernel.

Imagine an application wants to double a list of eight prices. The mathematical rule is simply multiply each price by two. The prices are independent: the result for position 0 does not require the result for position 1. Instead of having a single worker walk through the entire list, the application can describe the rule once and arrange for several logical workers to apply it to different elements.

This does not mean the runtime invents a parallel algorithm from every arbitrary application function. An implementation must express a valid mapping from logical work to data. A library often supplies that mapping for you. The framework may choose an existing compiled implementation, combine operations or select a different backend according to shape, data type and supported capabilities.

### 2.2 GPU kernel versus OS kernel

The word *kernel* has two distinct meanings here.

| Question | Operating-system kernel | GPU compute kernel |
|---|---|---|
| What is it? | Privileged core of an operating system | Launched device computation |
| Why does it exist? | Manage processes, memory, devices and protection | Perform a particular computational operation |
| Where does it run? | In the operating system's privileged execution environment | On supported accelerator execution resources |
| Example | Managing access to a device | Doubling an array or calculating a matrix product |
| Lifetime | Normally persists while the OS is running | Normally completes after its dispatched work finishes |
| Permission implications | Controls protected system facilities | Runs under device and process access rules; does not grant OS administrator privilege |

The kernel-mode driver discussed in lesson 11 is part of the device-facing OS software. It is not the elementwise compute function. This distinction also matters when reading error messages: a device kernel launch failure is not automatically an OS kernel failure.

### 2.3 From request to completed result

```text
HOST APPLICATION
  Mathematical intention: double N values
           |
           v
  Framework / library selects a compatible implementation
           |
           v
  Runtime submits kernel + data references + launch geometry
           |
           v
  Driver / device command processing and scheduling
           |
           v
DEVICE: grid of blocks -> execution groups -> instructions
           |
           v
  Device output + completion / error status
           |
           v
  Ordered consumer or host-visible result after required
  synchronization and data transfer / visibility steps
```

The illustration is conceptual, not a mandatory sequence of separate physical components or software calls. Inputs must be accessible and ready before the kernel reads them; output allocations must be large enough and remain valid while work uses them. Host-device copies may be unnecessary on some memory architectures or when data already resides on the device. A launch can be submitted asynchronously, so the host can regain control before the calculation is complete. We return to this in section 8.

### 2.4 What a launch describes

A launch typically identifies the kernel implementation, input/output references and arguments, and an execution configuration that describes the grid and block dimensions. Other configuration details may include block-local memory requirements and ordering context. The application or library determines the logical decomposition; the runtime and GPU schedule it on available hardware. The kernel's device instructions and target architecture must be compatible with the environment from lesson 11.

There is no need to manually name the exact physical SM or CU that executes each ordinary block. This abstraction allows the same logical problem to be scheduled on devices with different resource counts, provided the chosen implementation and geometry are supported. Portability of the algorithm does not guarantee portability of compiled binaries, maximum launch sizes or performance.

---

## 3. The logical execution hierarchy

### 3.1 Thread, block and grid

A **thread** is a logical instance of the kernel program. It has identifiers and private computational state, and can read or write data according to the program and memory access rules. A thread is not necessarily a CPU process, OS thread or permanent physical core assignment.

A **block** (workgroup in common accelerator terminology) is a collection of threads that may cooperate through permitted shared storage and synchronization. The programmer or library selects its dimensions. Threads in different blocks have different block identities even when their local thread indices are the same.

A **grid** is the collection of blocks in one ordinary kernel launch. In this lesson a one-dimensional grid has `G` blocks, each with `B` logical threads. A dispatch is a submitted unit of device work; terminology and exact dispatch interfaces vary across APIs. A grid is not the number of physical cores or the number of concurrently resident threads.

```text
ONE LOGICAL GRID: G = 3 blocks, B = 4 threads per block
+-------------------------------------------------------+
| Block 0          Block 1          Block 2             |
| +------------+   +------------+   +------------+      |
| | local 0..3 |   | local 0..3 |   | local 0..3 |      |
| | global 0..3|   | global 4..7|   | global 8..11|      |
| +------------+   +------------+   +------------+      |
+-------------------------------------------------------+
    12 logical thread positions; no physical count implied
```

The four-thread block here is a teaching model. It is not a recommended launch configuration and does not establish a physical execution-group width.

### 3.2 The execution group inside a block

Recall that SIMT provides a logical thread model while hardware schedules groups of compatible instructions. NVIDIA CUDA calls a 32-thread execution group a warp. AMD hardware uses wavefronts; width depends on architecture and execution mode, with 32 and 64 common values. A block can contain several such groups, including a final group with fewer valid thread positions when its dimensions do not align with the group width.

```text
Example: B = 128 logical threads, assumed group width W = 32
Block (one workgroup)
  Group 0: local IDs   0..31
  Group 1: local IDs  32..63
  Group 2: local IDs  64..95
  Group 3: local IDs  96..127
```

Four warps are not four blocks. The block is the ordinary cooperation scope; an execution group is an instruction scheduling organization. Neither implies that all its logical positions execute one arithmetic instruction in one physical clock cycle. The scheduler may issue instructions from different resident groups as their operands become ready. Hardware may have inactive lanes because of a tail, control flow or other reasons. Never use an assumed permanent lockstep execution order as a synchronization mechanism.

| Logical or physical concept | Main responsibility | Common NVIDIA terminology | Common AMD terminology |
|---|---|---|---|
| Whole launch | Describe the complete logical workload | Grid | Grid |
| Cooperation group | Organize threads and block-local resources | Thread block | Block / workgroup |
| Instruction group | Group compatible thread instruction execution | Warp | Wavefront (HIP also uses warp terminology) |
| Logical worker | Execute a portion of the kernel program | Thread | Thread / work-item |
| Physical scheduling resource | Host resident execution contexts and issue work | Streaming Multiprocessor (SM) | Compute Unit (CU) |

The columns compare roles rather than asserting that SMs and CUs or their internal units are physically identical. GPU programming systems can also expose other execution models; the thread hierarchy here describes the CUDA/HIP-style model. Architecture-specific features may provide additional hierarchy or cooperation scopes. This lesson uses the ordinary block model, not those specialized extensions.

---

## 4. Assign data using indices

### 4.1 Start with zero-based indexing

An index is a position label in an ordered collection. With zero-based indexing, the first element is numbered 0 rather than 1. For a collection with N elements, the valid indices are 0 through N−1. If N is 5, the valid positions are 0, 1, 2, 3 and 4; index 5 is outside the collection.

```text
Index:   0    1    2    3    4
Input:  12    7    3    9    5
Output: 24   14    6   18   10
```

Each worker reads exactly its assigned input and writes its own output. The output for position 3 is 18 because the input at position 3 is 9. The position and the numerical value stored there are different things.

### 4.2 Local and global identities

Define:

- `B`: threads per block, a positive integer.
- `G`: number of blocks in the one-dimensional grid.
- `b`: zero-based block index, from 0 to G−1.
- `t`: zero-based local thread index, from 0 to B−1.
- `i`: global logical index for the mapping in this lesson.

\[
i=bB+t
\]

The product bB skips every full block preceding block b in the logical numbering. Adding t selects a position inside that block. This is an index calculation, not an execution order. CUDA/HIP expose block and thread identifiers and dimensions to support this calculation; we use mathematical notation rather than real API syntax.

For B = 4, block 2 and local thread 1:

\[
i=2\times4+1=9.
\]

The reverse mapping uses integer division and remainder. Divide i by B, keep the whole-number quotient as b, and the remainder as t:

\[
b=\left\lfloor\frac{i}{B}\right\rfloor,\qquad t=i-bB.
\]

For i = 9 and B = 4, 9 contains two complete groups of four and one leftover: b = 2, t = 1. These formulas are valid for a logical index inside the specified launch. A mathematically calculated index beyond GB−1 does not correspond to a thread in that grid.

### 4.3 A complete small execution trace (SIM)

Use N = 10, B = 4, G = 3. Let the input list be `[2, 5, 1, 7, 4, 9, 3, 8, 6, 10]`. The operation is output = input × 2.

| Block b | Local t | Global i | Input | Action / output |
|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 2 | Write 4 |
| 0 | 1 | 1 | 5 | Write 10 |
| 0 | 2 | 2 | 1 | Write 2 |
| 0 | 3 | 3 | 7 | Write 14 |
| 1 | 0 | 4 | 4 | Write 8 |
| 1 | 1 | 5 | 9 | Write 18 |
| 1 | 2 | 6 | 3 | Write 6 |
| 1 | 3 | 7 | 8 | Write 16 |
| 2 | 0 | 8 | 6 | Write 12 |
| 2 | 1 | 9 | 10 | Write 20 |
| 2 | 2 | 10 | None | Skip data access |
| 2 | 3 | 11 | None | Skip data access |

The final ordered output is `[4, 10, 2, 14, 8, 18, 6, 16, 12, 20]`. Suppose block 2 finishes first, followed by block 0 and block 1. The final result remains the same because every valid output has exactly one writer, input and output buffers do not overlap, and all reads use the unchanged input. The order of completing calculations is not necessarily the order of storing elements in the final list.

### 4.4 Why this is not the only possible mapping

The one-thread-per-element mapping is a useful beginner model. A different kernel could assign one thread several elements, several threads one output, or one group an entire tile of a matrix. Those mappings require their own coverage, dependency and safety reasoning. Do not apply `G = ceil(N/B)` automatically when each thread processes a different number of elements or when the grid has another meaning. The formulas in this lesson specify one particular mapping.

---

## 5. Grid sizing, partial blocks and bounds checks

### 5.1 Derive the grid size

For N > 0 independent elements and one logical thread per element, we need at least N logical positions. Each complete block supplies B positions. The minimum number of whole blocks is therefore the ceiling (round upward) of N divided by B:

\[
G=\left\lceil\frac{N}{B}\right\rceil.
\]

For nonnegative integer N and positive integer B, the same arithmetic can be written as integer division of N+B−1 by B, rounded down. This is mathematical notation; real implementations must avoid integer overflow and check launch limits. We do not launch an empty grid when N = 0: the simple application can skip the operation and return an empty result. Actual API rules must be checked later.

Let L be the total logical thread positions, U the positions beyond the input range, and V the fraction with valid data:

\[
L=GB,\qquad U=L-N,\qquad V=\frac{N}{L}\times100\%\quad (L>0).
\]

V is a **logical valid-position fraction**. It is not GPU utilization, occupancy, percentage of execution time spent doing useful work, or memory bandwidth efficiency. Tail threads still exist in the logical launch and may execute index and guard instructions. For an exactly divisible problem U = 0, but other reasons for inefficiency remain.

### 5.2 Required roadmap example: 1,000 elements (SIM)

Given N = 1,000 and B = 128:

- Seven blocks cover 7 × 128 = 896 positions, fewer than 1,000.
- Eight blocks cover 8 × 128 = 1,024 positions, enough for the problem.
- Therefore G = 8, L = 1,024 and U = 1,024 − 1,000 = 24.
- Valid-position fraction = 1,000 / 1,024 × 100% = 97.65625%, approximately 97.66%.

| Block | Global logical interval | Valid positions | Out-of-range positions |
|---:|---|---:|---:|
| 0 | 0–127 | 128 | 0 |
| 1 | 128–255 | 128 | 0 |
| 2 | 256–383 | 128 | 0 |
| 3 | 384–511 | 128 | 0 |
| 4 | 512–639 | 128 | 0 |
| 5 | 640–767 | 128 | 0 |
| 6 | 768–895 | 128 | 0 |
| 7 | 896–1023 | 104 | 24 |
| Total | 0–1023 | 1,000 | 24 |

The final block begins at bB = 7 × 128 = 896. It contains 104 valid positions, local IDs 0 through 103, corresponding to global indices 896 through 999. Local IDs 104 through 127 have global indices 1,000 through 1,023. They must not read or write an element of the N-element arrays.

```text
Grid: 8 blocks of 128 threads each
 B0     B1     B2     B3     B4     B5     B6     B7
[128]  [128]  [128]  [128]  [128]  [128]  [128]  [104|24]
 valid  valid  valid  valid  valid  valid  valid   valid ^ tail

Final block, B7 (logical local positions)
  local:   0 ................ 103 | 104 ........ 127
 global: 896 ................ 999 |1000 ........1023
 action:        access data       |    no data access
```

Not all positions in the last block need be physical lanes at the same instant. The drawing labels logical position intervals only.

### 5.3 Guard both input and output access

The following is **pseudocode for paper interpretation only**, not executable CUDA, HIP or Python:

```text
index = block_index × threads_per_block + local_thread_index
if index < N:
    output[index] = input[index] × 2
```

With a nonnegative index and both arrays containing N elements, the condition `index < N` guards the read and the write. When N = 1,000 and index = 999, the condition is true. When index = 1,000, it is false. The strict inequality matters; `index <= N` incorrectly allows the first out-of-bounds position.

Every logical thread in this guarded mapping conceptually tests the condition, not just the 24 excess positions. The excess positions must skip data accesses. A compiler may implement the condition with a branch or predication; the pseudocode does not establish exact instructions or timings. An index check is not a guarantee of memory safety if buffers are too small, pointers are wrong, index arithmetic overflows, or more complex addressing rules are incorrect.

Do not assume an invalid read simply returns zero or an invalid write is harmless. It may corrupt other data, cause a device error or have other undefined consequences. Never attempt to reproduce such behavior as a lesson activity.

### 5.4 Three useful boundary cases (SIM)

| N | B | G | L | U | Interpretation |
|---:|---:|---:|---:|---:|---|
| 256 | 128 | 2 | 256 | 0 | Exact fit |
| 1 | 128 | 1 | 128 | 127 | One valid position |
| 257 | 128 | 3 | 384 | 127 | One extra element requires another block |
| 0 | 128 | 0 (planned) | 0 | 0 | Skip work; fraction undefined |

A floor division mistake with N = 257 would launch two blocks and never assign element 256. A correct round-up without the guard would create 127 excessive data accesses in the simple mapping. Correctness requires coverage **and** a valid access rule.

### 5.5 Warp and wavefront positions versus the data tail

Two distinct kinds of unused position can arise. For a block of B threads and a fixed assumed width W, the group count per block is `ceil(B/W)`. Group positions beyond B are not launched logical threads. Separately, among the GB launched logical threads, some may be outside the data range N. Do not add or confuse these populations without stating the denominator.

Example: N = 65, B = 48, W = 32 (SIM). Two blocks contain 96 launched threads. There are two groups per block, so four groups provide 128 modeled group positions. Thirty-two positions are outside the block thread ranges (16 per block). Thirty-one launched logical threads are outside the data range. Sixty-five are data-valid. The check is 65 + 31 + 32 = 128. This describes geometry, not issue efficiency or achieved occupancy.

In the roadmap case B = 128 and W = 32, each block has four full logical warps, yielding 32 warps across the grid. In the last block, the first three warps have 32 data-valid threads each and the last has eight, with 24 guarded positions. If a hypothetical supported 64-wide wavefront is assumed instead, each block has two groups and the last contains 40 data-valid threads. These are separate illustrative device models, not a claim that switching an arbitrary GPU's width is possible.

---

## 6. Optional extension: from lists to rectangular data

A matrix from lesson 08 has rows and columns. One common mapping is one thread per output cell. A two-dimensional launch can use a local column and row coordinate and a block column and row coordinate. Let the block width be Bx and height By, and the matrix width be C columns and height R rows.

\[
G_x=\left\lceil C/B_x\right\rceil,\qquad G_y=\left\lceil R/B_y\right\rceil.
\]

\[
c=b_xB_x+t_x,\qquad r=b_yB_y+t_y.
\]

The thread may access the cell only when both `c < C` and `r < R`. For a contiguous row-major array, the linear element index of a valid cell is `r × C + c`. Actual tensor layouts may have strides, padding or noncontiguous views, and then a different addressing rule is required.

Example (SIM): R = 3, C = 5, Bx = 4, By = 2. The grid contains 2 × 2 = 4 blocks, each containing 8 threads, for 32 positions. Fifteen are valid and 17 are outside the rectangle. Block counts are rounded in both dimensions rather than just dividing 15 by 8.

```text
                  columns
              0 1 2 3 | 4 5 6 7
          0   V V V V | V - - -
rows      1   V V V V | V - - -
          ---------------------
          2   V V V V | V - - -
          3   - - - - | - - - -

V = valid cell; - = guarded logical position
```

For block (1, 1) and local thread (0, 0), c = 4 and r = 2. The valid row-major index is 2 × 5 + 4 = 14. For local thread (1, 0) in that block, c = 5 and r = 2, so the access must be skipped. Checking only that a computed flat index is below R×C can be wrong: an invalid column on a preceding row could alias a valid cell in the next row. Validate coordinate boundaries for this rectangular mapping.

The launch's dimensionality is a logical convenience, not a different type of processor. How it maps to linearized threads and data access can matter for locality and performance. The simple one-dimensional roadmap exercises remain the required foundation.

---

## 7. From logical blocks to physical GPU scheduling

### 7.1 Dispatch, residency and issue

Recall lesson 04: a GPU has finite execution resources, including SMs or CUs, registers, block-local memory and execution-group scheduling slots. When the runtime submits a grid, the GPU assigns eligible blocks to available execution resources. In the conventional CUDA model a block executes on one SM; the AMD workgroup model likewise places cooperating work on appropriate CU resources. Specific architectural scheduling, including extensions, can differ.

The scheduler must have sufficient capacity for a block's required resources. Multiple blocks may reside on one unit; others must wait. A resident block is not necessarily actively issuing an instruction at every instant. Some of its execution groups may wait for memory or a dependency while others issue instructions. When a block finishes, its resources can be reused by another block. The launch does not require reserving physical execution units for every thread in the grid simultaneously.

```text
Logical grid: B0 B1 B2 B3 B4 B5 B6 B7
                           |
                device scheduling / dispatch
                           |
                 +---------+---------+
                 v                   v
              Unit A              Unit B
             resident            resident
              blocks              blocks
                 |                   |
             groups issue       groups issue
                 |                   |
             completion          completion
                 +---------+---------+
                           |
                    more blocks admitted
```

This diagram illustrates the flow, not a mandatory round-robin assignment. Workgroup sizes, resource granularity, other queued work and hardware constraints can influence real schedules.

### 7.2 Two schedules of the same computation (SIM)

Imagine two execution units, each able to host one block at a time. Assume all blocks take exactly 5 synthetic time units, and there is no scheduling overhead or inter-block dependency. For eight blocks, one possible schedule is:

| Time interval | Unit A | Unit B |
|---|---|---|
| 0–5 | B0 | B1 |
| 5–10 | B2 | B3 |
| 10–15 | B4 | B5 |
| 15–20 | B6 | B7 |

A different permitted assignment under the same assumptions could be (B7, B3), then (B0, B6), then (B2, B5), then (B1, B4). It finishes in the same 20 units. These are conceptual schedules, not predictions of CUDA or HIP scheduling order. In a real device, blocks may complete at different times and be admitted as individual resources become available, without globally synchronized rounds.

Why is independence important? Imagine B0 refuses to complete until B7 has written a value. If both available slots are occupied by blocks waiting for B7, B7 might not be admitted. Such an assumption can prevent forward progress. Ordinary blocks must be designed without relying on another block running before them. Some specialized algorithms and supported cooperative mechanisms provide other guarantees; they are not assumed in this lesson.

### 7.3 A simplified resource-capacity model (SIM)

Consider a fictitious unit with capacity for 1,024 resident logical threads, 32 KiB block-local storage and at most 8 resident blocks. A kernel uses B = 128 threads and 8 KiB block-local storage per block. Assume register resources and all other constraints are nonlimiting, ignore hardware-specific rounding, and assume the block is otherwise supported.

| Constraint | Calculation | Block limit |
|---|---|---:|
| Thread slots | floor(1024 / 128) | 8 |
| Local storage | floor(32 / 8) | 4 |
| Maximum resident blocks | given | 8 |

The simplified residency limit is min(8, 4, 8) = 4 blocks per unit, not eight. If there are two identical units, at most eight blocks can be resident under this model. Assuming all eight slots can be used, a grid of 17 equal-duration blocks requires three batches in a strict equal-duration teaching schedule: 8 + 8 + 1. If each batch takes 5 units with no other overhead, total time is 15 units. This is not a hardware timing formula; real execution overlaps and resource constraints are more complicated.

If local storage increases to 16 KiB per block, the storage limit becomes two blocks per unit. The modeled resident capacity across two units becomes four blocks. Under the same deliberately artificial equal-duration assumption, 17 blocks require five batches (4 + 4 + 4 + 4 + 1). But increasing shared memory could also reduce actual per-block execution time through improved reuse. Less residency does not automatically imply a slower kernel. See lessons 04 and 05 for occupancy and reuse.

Registers, allocated warp/wave slots, per-block limits and allocation granularity can further limit real occupancy. The calculation above deliberately excludes these and is an upper bound under its assumptions, not a validated launch configuration. Check the exact device, runtime and kernel resource requirements before any future implementation.

---

## 8. Synchronization and completion boundaries

### 8.1 Why order matters within a block

Synchronization establishes a required relationship between participants' progress and, according to the specified memory semantics, the visibility of their data. An ordinary block barrier is a meeting point for participating threads of a block: they must satisfy the barrier's participation requirements before proceeding past it. It allows cooperating threads to see appropriate earlier writes in the specified memory scope. It is not a clock cycle and it is not an instruction that automatically waits for the entire GPU.

Consider four logical workers sharing four block-local slots. The task is to sum `[3, 1, 4, 2]`. Each writes its assigned value, then the cooperating block meets a barrier. Only after the barrier may the designated worker read all four slots and calculate 10. The designated worker's read must be correctly ordered after the writes. Without ordering, the read could see incomplete data. This lesson describes the dependency, not the low-level memory model.

```text
Thread 0: write slot 0 = 3 ------|
Thread 1: write slot 1 = 1 ------|
Thread 2: write slot 2 = 4 ------| BLOCK BARRIER
Thread 3: write slot 3 = 2 ------|
                                 v
                     designated worker reads slots
                     3 + 1 + 4 + 2 = 10
```

### 8.2 Boundary checks and cooperation are different responsibilities

In the simple elementwise doubling kernel, no thread reads another thread's output. With independent input and output buffers and appropriate completion ordering, a block-wide barrier is unnecessary. Adding one would impose coordination without a correctness benefit.

In a cooperative sum, the final block may contain out-of-range threads. Suppose a block of four has only two input values, 7 and 5. A safe conceptual reduction can arrange for the first two slots to receive 7 and 5, and the unused positions to contribute the neutral value zero to block-local storage. All required participants then reach the common barrier. The sum is 12. No invalid global data reads occur.

```text
Data-valid?         yes    yes    no     no
Block-local value:   7      5      0      0
                     |      |      |      |
                   common required barrier
                              |
                            sum 12
```

Do not blindly place a required block-wide barrier inside a condition that only valid data threads execute. A divergent participation pattern can violate synchronization requirements. The exact rules for exited threads and supported primitives depend on the programming model; use uniform required participation in this teaching example. A guard prevents an invalid access; a barrier establishes a coordination boundary. Neither substitutes for the other.

### 8.3 Ordinary blocks do not provide a grid-wide barrier

| Scope | What the boundary can establish | What it does not establish |
|---|---|---|
| Private thread state | Order of that thread's own computation subject to program semantics | Coordination with other workers |
| Ordinary block barrier | Required block participants have reached the point; specified writes are visible in that scope | All blocks have completed or host memory is ready |
| Properly ordered kernel completion boundary | Producer grid completes before dependent consumer work executes | Every unrelated device operation is finished |
| Host-visible completion and data availability | Required device work has completed successfully and data is accessible to the host consumer | Numerical correctness, all unrelated work or best performance |

Blocks may access permitted global allocations, but shared access to an address does not itself provide a synchronization guarantee. An ordinary block barrier cannot force another block to run or wait for every block in the grid. In later study, supported cooperative grid launches and thread-block clusters can supply wider synchronization or sharing scopes with additional requirements. These are not ordinary launch guarantees. Detailed atomics, fences, memory ordering and race conditions are deferred.

### 8.4 A two-stage reduction (SIM)

A reduction combines many values into fewer results, for example a sum. Suppose the input is `[2, 4, 6, 8, 10, 12]`, with blocks of four. Stage A assigns each block a disjoint input interval and computes one partial sum using properly coordinated local work.

| Block | Input positions | Values / neutral values | Partial result |
|---|---|---|---:|
| 0 | 0–3 | 2, 4, 6, 8 | 20 |
| 1 | 4–7 | 10, 12, 0, 0 | 22 |

Each block writes one unique global partial-result slot. Stage B, a separately ordered computation, reads the two partial sums after Stage A completes and produces 20 + 22 = 42. Block 1 can finish before block 0, and the result remains correct. The diagram is conceptual, not a prescription for a high-performance reduction algorithm.

```text
Kernel A (partial sums)         Completion         Kernel B
 B0 --> partial[0] = 20         boundary           read both
 B1 --> partial[1] = 22      ------------->         sum = 42
```

It is not enough to issue two operations without establishing the required ordering. A runtime or framework can arrange this dependency using its ordering facilities. The host does not necessarily need to wait between two correctly ordered device operations. If the host itself needs the result, the relevant completion and memory availability must be established before consumption. Floating-point sums can differ with reduction order due to rounding (lesson 10); the small integer examples here avoid that complication.

### 8.5 Host submission versus completion

An asynchronous interface can return control to the calling CPU thread before the GPU finishes the work. This permits the CPU to perform independent work or submit additional ordered operations, where supported. It does not guarantee overlap or immediate execution. Dependencies, device resources and runtime behavior determine what can actually overlap.

Example timing (SIM): host submits work from 0 to 2 ms; kernel executes from 2 to 12 ms; required output transfer occurs from 12 to 15 ms. The application receives usable host data at 15 ms under the stated assumptions. Host submission takes 2 ms; device computation takes 10 ms; elapsed result latency is 15 ms. Measuring only the time around the asynchronous submission would undercount result latency by 13 ms. A correct measurement must state boundaries and use completion-aware timing. Error reporting can also be deferred; submission success is not proof of successful computation.

On a shared-memory architecture, a separate copy may be unnecessary, but required ordering, visibility and lifetime rules still apply. Memory sharing is not automatic synchronization. Do not release or overwrite a buffer until all work using it is correctly ordered or complete.

---
## 9. Engineering trade-offs and AI applications

### 9.1 Choosing a block size is a constrained decision

A block size controls the grouping of logical threads. It can affect the number of available blocks, the packing of instruction groups, local resource allocation and how many blocks can reside on a unit. Larger blocks are not inherently faster, and smaller blocks are not inherently more efficient.

For the same 1,000-element problem, compare three synthetic configurations:

| Threads per block | Blocks | Logical threads | Data-tail positions | Valid-position fraction |
|---:|---:|---:|---:|---:|
| 64 | 16 | 1,024 | 24 | 97.66% |
| 128 | 8 | 1,024 | 24 | 97.66% |
| 256 | 4 | 1,024 | 24 | 97.66% |

All three describe the same number of logical threads, but the number and size of schedulable blocks differ. If a hypothetical GPU has eight otherwise idle execution units, four ordinary blocks can occupy at most four of those units at a time, whereas eight blocks might be distributed across eight units. That does not prove actual distribution, efficiency or performance. The number of warps available within each block, resource needs, memory access patterns and execution duration also matter.

For a cooperative kernel, a larger block could enable more reuse across its threads but require more registers or local storage. A smaller block may allow more blocks to reside simultaneously, but could reduce cooperation opportunities or increase repeated work. Hardware limits include maximum dimensions, total threads per block and required resource allocation. The exact limits depend on the hardware, software and kernel implementation. Do not infer a supported configuration from the synthetic tables.

A sensible future engineering workflow is: establish correctness and target support, compare candidate geometries with equivalent numerical work, then inspect representative completion-aware performance evidence. This lesson does not ask you to implement or benchmark any candidate.

### 9.2 Why many small kernels can be expensive

A kernel launch can involve host/runtime submission, dependency processing and device-side scheduling. The relative cost of this overhead is larger when the useful work is very small. The CPU may also become a bottleneck when issuing many operations.

Consider a deliberately serialized teaching model (SIM). Eight independent operations each incur 5 microseconds of launch overhead and 15 microseconds of device work. Assume there is no overlap, transfer or additional processing.

\[
T_{separate}=8(5+15)=160\ \mu s.
\]

Suppose a valid combined implementation executes all the same operations with one launch and 120 microseconds of device work. Assume identical results, unchanged total device work time and no additional costs:

\[
T_{combined}=5+120=125\ \mu s.
\]

The saved time is 35 microseconds; the reduction is 35/160 = 21.875%; the modeled speedup is 160/125 = 1.28×. This is a synthetic illustration of amortizing submission overhead, not a guarantee that any library will perform the combination. Launch and compute can overlap in real systems, and combining operations can change memory traffic, resource pressure and numerical behavior.

Kernel fusion means implementing multiple related operations within a combined device operation, where semantics and hardware allow it. For example, doubling each value and adding one can potentially use one device pass instead of storing and rereading an intermediate array. If separate stages require global coordination, ordinary blocks cannot simply bypass that dependency. Correctness comes before eliminating launches. Actual fusion mechanisms and compilation are deferred.

### 9.3 Batch size, throughput and latency

Consider 256 synthetic independent requests, with identical correctness and no queueing, network or transfer time. Assume each of four batches of 64 takes 1 ms of overhead and 3 ms of device work. The four batches execute serially: total = 4 × (1+3) = 16 ms, throughput = 256/0.016 = 16,000 requests/s. An alternative single batch of 256 takes 1 ms overhead and 10 ms device work: total = 11 ms, throughput ≈ 23,273 requests/s.

In this artificial example, first-batch results are available at 4 ms in the four-batch schedule, while the single batch returns all results at 11 ms. The throughput improvement does not mean that each request finishes sooner. If arriving requests must wait to form a larger batch, queueing latency also matters. A larger batch may require more device memory and may not fit the environment. Real AI requests can have variable input sizes and output lengths; this exercise does not represent a production inference benchmark.

### 9.4 Memory access and launch geometry

Recall lesson 05: consecutive logical indices often provide an opportunity for coalesced access to contiguous data, but an index pattern does not guarantee a particular transaction count. Layout, alignment, operand width, caching and instruction choice influence actual traffic.

For 1,000 four-byte input values and 1,000 four-byte output values, a single doubling pass has a logical data payload of 4,000 bytes read plus 4,000 bytes written = 8,000 bytes. If two separate passes each read and write all values, their logical traffic is 16,000 bytes, assuming the intermediate has the same representation. A correct fused pass can reduce the logical total to 8,000 bytes. Actual external DRAM traffic may differ because of cache reuse, alignment, allocation and implementation details. The calculation excludes index instructions, metadata, workspace and launch overhead.

If a pass has a nominal 1,000 floating-point multiplications, that is 1,000 FLOPs by the usual multiplication-count convention. The simple logical payload ratio is 1,000/8,000 = 0.125 FLOP/byte. This is not a measured hardware arithmetic intensity. It suggests why moving data may be important relative to arithmetic in an elementwise operation. Detailed performance modeling is deferred.

### 9.5 Applications in AI and data processing

| Workload | Conceptual kernel mapping | Important engineering constraint |
|---|---|---|
| Elementwise activation or scaling | One or more tensor elements per logical thread | Bounds, data layout and memory traffic |
| Matrix multiplication | Threads and groups cooperate on output tiles | Input reuse, precision and specialized instruction eligibility |
| Reduction such as sum | Block-local partial results followed by ordered combination | Synchronization and numerical accumulation |
| Data normalization | Reductions followed by elementwise transformations | Dependencies between statistics and transformation |
| Inference service | Many operators and batches submit device work | Queueing, launch overhead, transfer and resource headroom |
| Training workload | Forward, gradient and update computations using multiple kernels | State, memory lifetime and ordered dependencies |

These are architectural mappings, not fixed implementations. A framework can use different kernels for the same mathematical operation. Some workloads are CPU-bound, some transfer-bound, some limited by device memory or computation, and some combine several constraints. Identifying the bottleneck requires evidence rather than a guess from a GPU model name.

### 9.6 Cost and resource awareness

If an already allocated accelerator hypothetically costs 120 currency units per hour and processes 30 identical jobs in 60 minutes, its accelerator-only allocation cost per job is 120/30 = 4 currency units. If a validated change processes 40 identical jobs in the same allocated hour at the same quality, the cost per job becomes 120/40 = 3, a 25% reduction. These are invented planning inputs, not real prices or measured results. A faster individual kernel reduces actual billing only when it improves a relevant paid-time or capacity outcome; fixed billing periods, idle resources, CPU/network costs and service quality may change the decision.

No purchase, subscription, deployment or paid-time experiment is required. Use Path B to reason from the supplied scenario. Path A, if you have authorized hardware, does not add any mandatory GPU execution to this lesson.

---

## 10. Evidence-based troubleshooting and misconception correction

A symptom is not yet a cause. Record the expected work, actual available evidence, plausible explanations and a safe discriminating check. The table below contains synthetic symptoms, not actual device observations. All proposed checks are paper-based or use existing authorized, sanitized records; no new profiler, workload, command or installation is required.

| Synthetic symptom | Plausible explanation | Safe discriminating check | Unsupported conclusion to avoid |
|---|---|---|---|
| Only first 896 of 1,000 elements have assigned workers | Floor division used for 128-thread blocks | Recompute coverage and inspect last assigned index on paper | GPU is defective |
| First invalid index is permitted | Guard uses <= N rather than < N | Test indices N−1 and N in the written trace | All errors are caused by VRAM capacity |
| A block waits indefinitely in a proposed algorithm | Assumed another block must execute first | Draw a two-slot schedule where waiting blocks occupy all slots | All blocks are physically resident together |
| Partial sum sometimes lacks one contribution in a hypothetical trace | Consumer can read before required local writes | Identify producer/consumer boundary and missing ordering | Arithmetic hardware must be wrong |
| CPU reports an operation took 2 ms, later result appears at 15 ms | Timing includes submission only | Compare timing boundaries and existing completion evidence | Kernel execution must have taken 2 ms |
| A hypothetical launch fails after larger blocks are selected | Block dimensions or resource requirements may exceed supported limits | Compare exact documented limits and known requirements; retain UNKNOWN if missing | Installing a different driver must fix it |
| Many tiny operations have low apparent device activity | Submission overhead, input starvation or waiting may dominate | Inspect the supplied timeline and distinguish queue, compute and transfer | Larger blocks always fix utilization |
| All logical positions correspond to real data but throughput is poor | Memory stalls, insufficient concurrency or dependencies | List relevant missing measurements and alternative hypotheses | 100% valid positions means 100% hardware utilization |

Other failures can arise from software compatibility, unsupported architectures, unavailable device access or memory allocations (lesson 11 and later lesson 16). Do not change settings or attempt to reproduce a fault. If a real incident exists outside this lesson, report it through authorized support channels.

### Misconceptions to eliminate

| Misconception | Correct engineering interpretation |
|---|---|
| A GPU kernel is the same as an OS kernel | One is a launched compute operation; the other manages protected OS resources |
| One thread is one GPU core | Logical work is scheduled on reusable physical resources |
| A block is a warp | A block is a cooperation group, often containing multiple instruction groups |
| A grid must fit in GPU cores simultaneously | Ordinary blocks can be scheduled over time, subject to launch and resource limits |
| The highest block ID always executes last | Logical ID determines data mapping, not scheduling order |
| Only out-of-range threads evaluate a bounds check | In the basic mapping each thread conceptually checks the condition; only out-of-range positions skip the data work |
| A bounds check makes every memory access safe | Buffer capacity, addresses, lifetimes, arithmetic and other constraints must also be correct |
| A block barrier synchronizes the grid | Ordinary block synchronization is scoped to its participating block |
| Device submission returning means output is ready | Completion and required data availability must be established |
| Larger blocks or more occupancy always improve performance | Workload shape, locality, resource use, dependencies and overhead determine performance |

---

## 11. Guided practical activity — Map a logical grid and trace completion

**Purpose:** Develop correct indexing, coverage, synchronization and scheduling reasoning before learning actual GPU programming. This is a lesson-level activity, not the module's later guided lab or assessed project.

**Tools and access:** Paper and pencil, or a pre-existing plain-text editor and ordinary calculator in the authorized workspace. No GPU, programming, terminal, additional software, cloud account or privileged access is needed. Do not use real private data. Path B is sufficient for every activity. Do not change configurations, allocate accelerator memory or execute GPU workloads even if a GPU is available.

### 11.1 Activity A — Trace an independent elementwise operation

Use the synthetic list `[4, 1, 8, 3, 6, 2, 5]`, N = 7, B = 3. Your rule is output = input × 2. Use the following steps:

1. Write the zero-based input indices 0–6.
2. Compute G = ceil(7/3), L = GB and U = L−N.
3. Draw the blocks with local indices 0, 1, 2.
4. For every thread, compute i = bB+t, test i < 7 and record the output or “skip”.
5. Repeat the trace assuming the block order is 2, 0, 1. Write the resulting ordered output list. Do not move output values to match the order of completion.
6. Explain why a barrier within the block is unnecessary for this particular independent operation.

**Expected check (SIM):** G = 3, L = 9, U = 2. Blocks 0 and 1 each have three valid positions; block 2 contains global indices 6, 7 and 8, of which only 6 is valid. The output list is `[8, 2, 16, 6, 12, 4, 10]` under either schedule. All blocks read unchanged input and write distinct outputs. The final result can be consumed only after the required completion and visibility are established.

### 11.2 Activity B — Correct a proposed invalid dependency

Consider the same list, but suppose the goal is to calculate its sum. On paper, draw three blocks of three threads and use zero as the neutral contribution for out-of-range positions. Have each block produce a single partial sum after a correctly scoped cooperation boundary. Draw a second ordered stage that consumes the partial results.

**Expected check (SIM):** Block 0 computes 4+1+8 = 13, block 1 computes 3+6+2 = 11, and block 2 computes 5+0+0 = 5. Stage B combines 13+11+5 = 29. Block 0 must not assume block 2 has already produced its partial sum inside the ordinary first kernel. The second stage requires the first stage's completion, but the host does not need to wait between correctly ordered device operations.

### 11.3 Activity C — Compare possible schedules

Assume one block can reside per unit, with three blocks and two units. Each block takes 4 synthetic time units, with no other work or overhead. Draw two distinct permitted schedules and calculate total time. Explain how the order can change without changing the result of Activity A.

**Expected check (SIM):** Two blocks can run during 0–4 and the remaining block during 4–8. Total = 8 synthetic time units. An alternative schedule can admit block 2 and block 1 first and block 0 last. This is a possible model, not actual scheduling evidence.

### 11.4 Activity D — Establish a defensible performance statement

Suppose a supplied synthetic record lists submission time 1 ms, device work 6 ms and output availability work 2 ms, sequential with no overlap or other phases. Write the three boundaries and total. State one limitation of using only the host submission time and one limitation of using only kernel time.

**Expected check (SIM):** Submission completes at 1 ms; device work completes at 7 ms; host data is usable at 9 ms. The submission-only value omits 8 ms; the kernel-only value omits 3 ms from the stated elapsed boundary. Neither is the full result latency.

### 11.5 Record your evidence

In the lesson 12 entry of `learning-notes.md`, record your own diagram, calculations, first independent attempt and correction, using the existing journal headings. Use an evidence ID such as `L12-E01` and label the work SIM. Write the assumed mapping, N, B, G, boundary condition and ordering rule alongside the trace. Mark unknown real device characteristics as UNKNOWN. Do not claim observed execution, an actual supported launch or measured performance.

For the journal's distinct independent exercise, use N = 385 and B = 128. Attempt it without the worked solution or the calculator in the chat. Distinguish all logically launched threads (which conceptually evaluate the guard) from only the excess positions (which must skip data access). Then explain why a grid is not a diagram of simultaneous physical lanes and why a GPU kernel is not an OS kernel. The journal is a learner record; completing this file does not automatically mark it mastered.

---

## 12. Independent practice — Attempt before reading solutions

All numerical configurations and timelines are synthetic. Use positive integer block sizes, the one-thread-per-element mapping unless otherwise stated, and no GPU execution. Label your assumptions.

1. Explain GPU kernel versus OS kernel in two sentences and distinguish a compute kernel from a kernel-mode driver.
2. Draw a grid of three blocks, each containing five logical threads. State the total logical threads and the global index interval of each block.
3. With B = 64, find global index i for block 3, local thread 17. Reverse the calculation for i = 209.
4. For N = 320, B = 64, calculate G, L, U and the valid-position fraction.
5. For N = 321, B = 64, calculate G, L, U, the last block's interval and its data-valid local IDs.
6. For N = 19, B = 8, show what would happen with floor division instead of ceiling division. Which valid data indices would be omitted?
7. For N = 19, test i = 18, 19 and 20 against `i < N` and `i <= N`. Identify the unsafe condition.
8. A zero-element request is received with proposed B = 64. What is the paper planning grid size? What should the simple application do? Is the valid-position fraction defined?
9. For N = 150, B = 96, W = 32, calculate block count, launched threads, modeled groups, data-valid positions in each group of the final block and total tail positions.
10. For N = 70, B = 40, W = 32, distinguish group positions not corresponding to launched threads from launched positions beyond N. Compute total modeled group positions.
11. Trace doubling `[1, 4, 9, 2, 6]` with B = 2, using the block order 2, 0, 1. List outputs in data order and mark skipped indices.
12. A colleague argues that block 0 can always read the result of block 1 inside the same ordinary kernel because both can access global memory. Explain why this is unsafe and describe an alternative.
13. Four threads share local slots in a partial sum; only two data positions are valid, with values 9 and 2. Design the conceptual contributions and barrier participation to produce a correct sum.
14. For `[5, 3, 8, 1, 4, 6, 2]`, B = 3, compute partial sums and the final sum using two ordered stages. State why Stage B cannot consume unfinished partial results.
15. A synthetic GPU has three identical units, each with capacity for two resident blocks. A grid has 14 blocks; all take exactly 3 time units in a strict batch model, with no overhead. Find resident capacity, batch count, last-batch block count and modeled completion time.
16. A hypothetical unit has 768 thread slots, 24 KiB local storage and at most six blocks. B = 128 and each block requires 6 KiB local storage. All other resources are assumed nonlimiting. Calculate the simplified residency bound, then recalculate if local storage doubles.
17. In an optional 2D mapping, a 4-row by 7-column matrix uses blocks of width 4 and height 3. Compute grid dimensions, block count, total logical positions and excess positions. Give the coordinates and valid row-major index for block (1,1), local thread (2,0), using (x,y) order.
18. Ten serialized small operations each take 4 microseconds overhead plus 6 microseconds device work. A valid hypothetical combined operation takes one 4-microsecond overhead plus 60 microseconds device work. Calculate both totals, saved time and speedup. List two assumptions.
19. A timing trace gives 3 ms submission, 12 ms compute, 5 ms output copy, all sequential. Calculate host result latency and compare it with kernel-only and submission-only measurements. Does shared physical memory necessarily remove the need for ordering?
20. Two configurations both cover N = 1,024 elements exactly, with B = 128 or 256. Compare their block counts, list three factors besides data coverage that affect performance and explain why you cannot choose a universally optimal block size from this information.

---

## 13. Solutions, formula reference and technical review

### 13.1 Independent practice solutions

1. The OS kernel manages protected computer resources, while a GPU compute kernel is a device computation launched for a specific workload. A kernel-mode driver helps the OS and device interact; it is not the application's compute function.
2. G = 3, B = 5, L = 15. Block 0 covers 0–4, block 1 covers 5–9 and block 2 covers 10–14. Local IDs restart at 0 for every block. These are logical labels.
3. i = 3×64+17 = 209. Integer division gives floor(209/64) = 3 and remainder 209−192 = 17. Both mappings agree.
4. G = 320/64 = 5, L = 320, U = 0, V = 100%. This is complete data coverage, not measured utilization.
5. G = ceil(321/64) = 6, L = 384, U = 63. Block 5 starts at 320 and ends at 383. Only local ID 0 is data-valid; IDs 1–63 skip access. V = 321/384 × 100% = 83.59375%, about 83.59%.
6. floor(19/8) = 2, covering 16 indices, 0–15. It omits 16, 17 and 18. Ceiling division gives 3 blocks, 24 positions and 5 tail positions.
7. At i = 18, both conditions are true and the access is valid. At i = 19, the strict condition is false and the inclusive condition is true, which is unsafe. At i = 20 both are false. The valid index interval ends at 18.
8. G = 0 in the planning calculation. Skip the operation and provide an empty result through the application. Do not infer that a zero-dimensional launch is supported. L = 0, U = 0 and V is undefined because it would divide by zero.
9. G = 2, L = 192, U = 42. Each block has 3 groups, 6 total. The last block covers 96–191. Its groups cover 96–127 (32 valid), 128–159 (22 valid), and 160–191 (0 valid). The 42 tail positions consist of 10+32. There is no additional group padding for B = 96 and W = 32.
10. G = 2, L = 80, U = 10. Each block has ceil(40/32) = 2 groups, for four groups and 128 modeled positions. Positions not corresponding to launched threads = 128−80 = 48 (24 per block). Positions corresponding to launched but out-of-range threads = 10. The accounting check is 70+10+48 = 128.
11. G = 3, L = 6. Block 2 first writes position 4 = 12 and skips index 5. Block 0 writes 2 and 8 at positions 0 and 1; block 1 writes 18 and 4 at positions 2 and 3. Ordered output is `[2, 8, 18, 4, 12]`. Distinct writes and unchanged input make the result independent of the chosen block order.
12. Shared access is not ordered access. Block 1 might not have been admitted or might not have finished. An ordinary block barrier cannot wait for all blocks. Produce unique partial outputs in one kernel and consume them in a properly ordered later stage. Supported specialized mechanisms exist but are not assumed here.
13. Use local contributions `[9, 2, 0, 0]`. Guard the two invalid global reads, supply neutral values to the corresponding local slots, and arrange the required block-wide participation before the designated worker reads. Result = 11. Do not place the required common barrier only on the valid-data branch.
14. Block 0: 5+3+8 = 16. Block 1: 1+4+6 = 11. Block 2: 2+0+0 = 2. Stage B sums 16+11+2 = 29 after Stage A's required completion. Local cooperation cannot guarantee the entire grid is complete.
15. Resident capacity = 3×2 = 6 blocks. Strict batches = ceil(14/6) = 3. Last batch has 14−12 = 2 blocks. Completion time = 3×3 = 9 synthetic time units. This ignores independent admissions and variable durations.
16. Thread limit = floor(768/128) = 6; storage limit = floor(24/6) = 4; resident-block limit = 6. Combined simplified bound = 4 blocks. With 12 KiB per block the storage limit becomes 2, so the bound becomes 2. Register limits and allocation granularity could reduce real capacity.
17. Gx = ceil(7/4) = 2, Gy = ceil(4/3) = 2. Four blocks × 12 threads = 48 logical positions. Data-valid cells = 4×7 = 28, excess = 20. c = 1×4+2 = 6, r = 1×3+0 = 3. Both coordinates are valid; row-major index = 3×7+6 = 27.
18. Separate total = 10×(4+6) = 100 microseconds. Combined = 4+60 = 64 microseconds. Saved = 36 microseconds (36%); speedup = 100/64 = 1.5625×. Assumptions include identical correct results, no overlap, unchanged total device work, and no additional conversion or transfer cost. A real combined operation might change those quantities.
19. Host-visible result latency = 3+12+5 = 20 ms. Kernel-only = 12 ms, missing 8 ms. Submission-only = 3 ms, missing 17 ms. Shared memory may avoid certain copies, but data readiness, visibility and lifetime rules still apply.
20. B = 128 gives eight blocks; B = 256 gives four. Both have 1,024 logical threads and zero tail positions. Consider execution-group packing, registers, shared memory, number of available units, scheduling capacity, data locality and overhead. Actual support and performance evidence are necessary to choose for a specific workload.

**Journal check — after your independent attempt:** For N = 385 and B = 128, G = 4, L = 512, U = 127. The last block starts at 384; only its local ID 0 corresponds to valid data. Global positions 385–511 skip access. All 512 logical threads conceptually evaluate the guard in this mapping, not just the 127 excessive ones. The valid-position fraction is 385/512 = 75.1953125%, approximately 75.20%. If you read this before attempting the journal exercise, record that fact and use N = 641, B = 128 as a fresh analogous task with no worked answer in this lesson.

### 13.2 Formula reference

| Quantity | Formula | Conditions |
|---|---|---|
| Global index | i = bB+t | One-dimensional, zero-based mapping |
| Reverse mapping | b = floor(i/B), t = i−bB | i in launched logical range |
| Minimum blocks | G = ceil(N/B) | One thread per element, N > 0, B > 0 |
| Total logical positions | L = GB | Uniform blocks |
| Excess data positions | U = L−N | Launch covers all N elements |
| Valid-position percentage | 100N/L | L > 0; not occupancy or utilization |
| Valid threads in block b | max(0, min(B, N−bB)) | Valid b in launch, simple mapping |
| Groups per block | ceil(B/W) | Assumed fixed execution-group width W |
| Modeled group positions | G × ceil(B/W) × W | Uniform blocks; excludes physical timing interpretation |
| Simplified resident blocks per unit | Minimum of stated resource-based limits | Other constraints assumed nonlimiting |
| Strict equal-duration scheduling batches | ceil(G / resident block capacity across units) | Artificial model, positive capacity and no independent timing differences |
| Serialized execution time | Sum of phase times | No overlap; explicit time boundary |
| Speedup | Baseline time / candidate time | Identical work, quality and measurement boundary |

### 13.3 Summary of the execution model

The kernel describes work, the grid describes all logical blocks, each block describes a cooperation group, and individual logical threads use identifiers to choose data. Warps and wavefronts are instruction scheduling groups inside blocks, not separate launches. SMs and CUs are physical scheduling/execution resources. The scheduler admits eligible blocks as resources permit, so the grid is not limited to only the blocks that fit simultaneously. The ordinary block model requires independence from unspecified inter-block scheduling order.

A correct simple mapping covers every data element, prevents invalid accesses and respects data readiness, visibility and lifetime. Synchronization belongs at the appropriate dependency scope. Submission is not completion. Hardware support, resource constraints, numerical quality and workload-level metrics must be verified before choosing an implementation for real AI engineering.

---

## 14. Closed-book mastery verification and curriculum progression

Complete this after studying the lesson and doing independent practice. Use only paper and an ordinary calculator. Keep your initial answers before consulting the checking key. No GPU execution is part of this assessment.

### 14.1 Required roadmap mastery exercise (SIM)

For N = 513 elements, with 128 threads per block, calculate the minimum number of blocks, total logical thread positions and number of out-of-range logical positions. Draw the last block, label its valid and invalid local and global index intervals, and explain why the guard is necessary. State which logical threads conceptually evaluate the guard and which skip data access.

### 14.2 Additional mastery prompts

| Task | Points | What a complete answer demonstrates |
|---|---:|---|
| A. Roadmap exercise above | 5 | Correct G, L, U; correct last block and guard explanation |
| B. Define GPU kernel versus OS kernel | 2 | Distinct responsibilities, no privilege misconception |
| C. Draw grid → blocks → warps/wavefronts → logical threads, and distinguish physical SM/CU | 3 | Correct hierarchy, execution versus cooperation group, logical versus physical |
| D. Explain why block order cannot be assumed; give a correct two-stage sum strategy | 4 | Independent blocks, scoped barrier, ordered stages, no grid-wide ordinary barrier |
| E. For 2 ms submission, 7 ms computation and 1 ms output copy, all sequential, calculate elapsed result latency and identify the misleading timing boundaries | 3 | 10 ms total, separate submission and compute, correct readiness condition |
| F. Compare two possible block sizes for an identical workload | 3 | Resource constraints, performance uncertainty, evidence and no universal optimum |
| Total | 20 | Conceptual, numerical and safe engineering reasoning |

### 14.3 Checking key and scoring

Read only after completing the assessment.

- A (5): G = ceil(513/128) = 5 (1 point); L = 640 (1); U = 127 (1); block 4 starts at 512, local ID 0 is valid and IDs 1–127 correspond to global 513–639 (1); all logical threads conceptually test the condition and the excess skip both array accesses (1). The first invalid index is exactly N.
- B (2): one point for the OS resource-management role and one for the GPU compute function and its lack of implied OS privilege.
- C (3): one for grid/block/thread hierarchy, one for the execution-group distinction and one for stating that SMs/CUs schedule reusable physical resources rather than assigning one physical core permanently to every logical thread.
- D (4): one for unspecified order, one for describing a correct scoped block barrier, one for distinct partial-result slots and one for a properly ordered subsequent consumer. A correct alternative can be explained without naming an API.
- E (3): one for 10 ms, one for explaining that 2 ms is submission and 7 ms is computation rather than full latency, and one for identifying required completion and data availability before host consumption.
- F (3): one for naming at least two relevant resource or mapping factors, one for performance uncertainty despite geometry and one for requiring equivalent-work, supported-configuration evidence rather than a universal size recommendation.

Suggested lesson-level readiness: at least 16/20 and full credit on A and D, plus no unresolved unsafe or misleading claim concerning invalid accesses, ordinary synchronization scope, completion or evidence. This is an instructional checkpoint, not a replacement for the module-level project acceptance or mastery rules. Passing paper questions does not establish real GPU programming ability.

### 14.4 Remediation

If you miss an index, draw smaller blocks and trace every position. If you use floor division, find a one-element-overflow example and show the lost element. If you confuse block-local synchronization with grid-wide completion, draw two resident slots and an unscheduled block, then design an ordered second stage. If you confuse asynchronous submission with execution time, draw each phase on a timeline with explicit start/end boundaries. If you confuse valid-position fraction with occupancy, revisit lessons 03 and 04 and state each denominator separately.

Retest with a distinct input size, a new ordering problem or a different timeline; do not simply repeat memorized results. Record the initial mistake, corrected reasoning, evidence class and new assessment outcome in `learning-notes.md`. Use the journal's defined statuses: NOT STARTED if no evidence exists, IN PROGRESS while studying, REMEDIATE after an unsuccessful check, or BLOCKED if a prerequisite or authorization prevents progress. Do not claim PASS without sufficient evidence.

### 14.5 Next lesson

The next scheduled theoretical lesson is `13-accelerators-tpu-npu-and-ai-asics-overview.md`. It will compare general-purpose GPU compute with purpose-built AI accelerator classes. This lesson's work decomposition and synchronization concepts provide a basis for understanding that different accelerator architectures can expose different execution and software models. Do not assume that every TPU or NPU uses CUDA-style blocks and grids.

Before continuing, make sure you can reconstruct the 513-element diagram without notes and explain the difference between a logical launch, a physical scheduling resource and a host-visible result. The module's later labs and project will assess capability interpretation, not require writing or launching GPU kernels.
