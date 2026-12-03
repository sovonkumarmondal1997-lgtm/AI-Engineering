# 05 — GPU Memory Hierarchy: Registers, Shared Memory, Cache and VRAM

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md`  
**Learning level:** Foundational computer architecture  
**Suggested study time:** 120–180 minutes, including independent practice; revise as needed.

## 1. Purpose, prerequisites and learning objectives

A GPU can have many arithmetic execution units and still spend considerable time waiting for data. Arithmetic requires inputs, temporary values and output storage. The way these values are stored, retrieved, reused and transferred is therefore fundamental to accelerated computing.

In lesson 01, you learned that a GPU is designed to achieve high throughput on suitable workloads, and that faster arithmetic does not necessarily make an entire application faster. Lesson 02 distinguished physical system RAM from dedicated device memory. Lesson 03 introduced logical threads and execution groups. Lesson 04 explained how those groups reside on Streaming Multiprocessors (SMs) or Compute Units (CUs), subject to limited hardware resources.

This lesson connects those concepts: **where do the values used by GPU threads actually reside, how do threads obtain those values, and why can the arrangement of accesses influence performance?**

We will reason about memory using diagrams, small lists of numbers and synthetic arithmetic. No programming, CUDA or HIP installation, dedicated GPU, paid service, or live performance benchmark is required. The goal is architectural understanding, not production kernel optimization.

### 1.1 Prerequisite recall

Recall the earlier computer memory hierarchy lessons in parent module 05, instruction execution from parent module 04, and lessons 02–04 of this module. Parent module 09's address-space concepts can help if already studied, but are not mandatory for the paper exercises.

| Readiness question | Self-check |
|---|---|
| How many bytes are in 32 bits? | Four bytes. |
| What does an arithmetic instruction require? | Operands, an operation and a destination or result. |
| What is a cache? | A limited storage mechanism that retains copies of data to make suitable subsequent accesses more efficient. |
| What is the difference between capacity and bandwidth? | Capacity is an amount of storage; bandwidth is a rate of data movement. |
| What is a logical thread? | An individual execution context, not necessarily a dedicated physical core. |
| What is a thread block or workgroup? | A collection of logical threads with a defined cooperation scope in the ordinary programming model. |
| Why does physical shared RAM differ from a unified virtual address space? | Addressing does not by itself determine physical placement, coherence or data movement. |

If an answer is unclear, revisit the relevant topic before proceeding. These are lesson-level readiness prompts, not newly imposed parent-stage prerequisites.

### 1.2 Learning objectives

By the end you should be able to:

- Draw the conceptual GPU memory hierarchy and identify the roles of registers, shared memory/LDS, caches, device/global memory and host memory.
- Distinguish physical placement, logical address space, access scope, lifetime and ownership.
- Explain why registers and shared memory consume limited execution-unit resources and how their usage can constrain residency.
- Distinguish CUDA local memory from AMD Local Data Share (LDS) and from shared system RAM.
- Explain spatial and temporal locality, cache hits and misses, and why the same logical load count can produce different physical traffic.
- Calculate a simple one-time staging/reuse ratio and interpret it without claiming a measured speedup.
- Identify contiguous, misaligned and strided access patterns; calculate their coverage in an explicitly stated simplified transaction model.
- Explain why cross-thread communication requires appropriate synchronization and why caching alone cannot guarantee correctness.
- Describe register spilling and recognize why more occupancy or more shared memory does not always improve performance.
- Connect the hierarchy to matrix computation, convolution, attention, embeddings and AI workload capacity planning at a conceptual level.
- Complete a hardware-independent activity, record evidence and demonstrate mastery before advancing.

## 2. Why GPUs need a memory hierarchy

### 2.1 Follow an ordinary calculation

Consider `result = 7 × 3 + 2`. To compute it, a processor needs the values 7, 3 and 2. It multiplies the first two to produce 21, then adds 2 to produce 23. A real implementation may combine the arithmetic when supported; the point here is that inputs and results must exist somewhere.

Imagine many threads performing this computation on different numbers. Each thread requires temporary state. Some input values may be common to multiple threads. The final outputs may be consumed by the next operation. Putting every intermediate value into large external memory would cause unnecessary data movement and waiting.

A useful design therefore provides several storage resources:

- Very small storage close to arithmetic units for immediately required operands and temporary values.
- Limited on-chip storage for cooperation and reuse by a group of threads.
- Automatically managed caches to exploit recurring or nearby accesses.
- Larger device-accessible memory for datasets, model parameters, tensors and longer-lived results.
- Host memory for CPU-side work and, depending on the system, data accessible to the GPU.

A tensor is an array of numerical values used in computation. For now, think of it as a list, table or higher-dimensional collection. You do not need tensor mathematics to understand where its elements reside.

### 2.2 Capacity, latency and bandwidth are different quantities

| Quantity | Meaning | Illustrative example |
|---|---|---|
| Capacity | How many bytes can be stored | 8 GiB |
| Access latency | How long an access takes under defined conditions | A hypothetical 100 ns |
| Bandwidth | How many bytes can be moved per unit time | 100 GB/s |
| Achieved throughput | Actual completed work or transferred data per time under a stated measurement boundary | 200 completed images/s |

The numbers in the table are unrelated synthetic quantities, not specifications of one device. Higher bandwidth can coexist with substantial latency. A large memory system can serve many concurrent requests efficiently while an individual dependent load still waits.

Think of a library: a note on your desk is immediately available; a book on a nearby shelf takes more effort; a large warehouse can hold many more books but retrieving one may take longer. A delivery truck can carry many books per trip, improving delivery throughput without eliminating the travel delay. The analogy illustrates a trade-off, not literal cache behavior.

### 2.3 A hierarchy is not one mandatory chain of stops

```text
          Conceptual conventional discrete GPU
  +---------------------------------------------------+
  | SM / CU 0                  SM / CU 1              |
  | +----------------------+   +--------------------+ |
  | | Execution pipelines  |   | Execution pipelines| |
  | | Register file        |   | Register file      | |
  | | Shared memory / LDS  |   | Shared memory / LDS| |
  | | Nearby cache(s)      |   | Nearby cache(s)    | |
  | +----------+-----------+   +----------+---------+ |
  |            |                          |           |
  |            +----------+---------------+           |
  |                       |                           |
  |             Shared cache / fabric                 |
  |                       |                           |
  |              Memory controller(s)                 |
  +-----------------------+---------------------------+
                          |
                Device DRAM / VRAM
                          
  CPU + system RAM <---- host/device link ----> GPU
```

The drawing describes relationships and storage locations; it is not an exact data-routing schematic. A register operation need not traverse caches. Shared memory is not simply a compulsory intermediate step on every global-memory access. A cache hit can avoid a request to external DRAM. Cache placement, sharing, bypass options, chiplets and memory controllers vary across devices. Some designs share physical resources between L1 caching and programmer-managed shared storage; this does not make their logical roles identical.

For an integrated GPU or another coherent heterogeneous design, device-visible global allocations may be backed by shared physical memory instead of a separate VRAM pool. Lesson 02 established that physical topology. This lesson uses a conventional discrete GPU as the default diagram and labels exceptions explicitly.

## 3. Registers — private working values

### 3.1 What a register is

A register is a small hardware storage location used to hold values needed by executing instructions. A register file is an organized collection of such storage locations with paths that supply operands to arithmetic and other execution units.

GPU threads commonly keep their current intermediate values in registers. Although a physical register file is shared as a hardware resource among resident execution contexts, each thread's ordinary register values are logically private to that thread. Two threads using the same symbolic variable name do not thereby share a value.

Consider four logical threads. Each has its own input and multiplies it by 2, then adds 1.

| Thread | Input | Temporary value | Result |
|---|---:|---:|---:|
| 0 | 3 | 6 | 7 |
| 1 | 5 | 10 | 11 |
| 2 | 8 | 16 | 17 |
| 3 | 10 | 20 | 21 |

The temporary values 6, 10, 16 and 20 are conceptually private. No thread needs another thread's intermediate result. The compiler, a software component that translates a program into lower-level instructions, decides how to allocate registers and may eliminate or combine temporaries. The table is a teaching trace, not a compiler allocation report.

```text
Thread 0: input 3 --> [private temporary 6] --> result 7
Thread 1: input 5 --> [private temporary 10] -> result 11
Thread 2: input 8 --> [private temporary 16] -> result 17
Thread 3: input 10 -> [private temporary 20] -> result 21

   Logical private values reside in assigned hardware resources
   while the corresponding thread context needs them.
```

On AMD GPUs, vector general-purpose registers can hold lane-specific values; scalar register resources also exist for wave-uniform computation. NVIDIA architectures use their own register organization. Do not infer the number of physical register cells or the mapping of thread state from these toy diagrams.

### 3.2 Why registers matter

Registers allow repeated arithmetic on intermediate values without requiring each step to fetch them from large memory. They are generally among the lowest-latency storage resources for execution operands. Register operations still obey instruction dependencies, port/bank limits and scheduling constraints; they are not universally instantaneous.

A finite register file must accommodate resident work. If each thread requires more registers, fewer blocks or execution groups may be able to reside at once, depending on other limits. That connects directly to lesson 04's occupancy discussion.

### 3.3 Worked example — register capacity (SIM)

Assume a fictional SM has 32,768 allocatable register entries, each 32 bits wide. Assume each block has 128 threads and each thread uses 32 such entries. Ignore allocation granularity, scheduler partitioning, and all other limits.

1. A 32-bit entry occupies 4 bytes.
2. Register entries needed per block = 128 × 32 = 4,096 entries.
3. Equivalent register payload per block = 4,096 × 4 = 16,384 bytes = 16 KiB.
4. Register-only upper bound on resident blocks = floor(32,768 / 4,096) = 8.

If the program instead needs 64 entries per thread, the block needs 8,192 entries and the register-only bound becomes 4 blocks.

These are **upper bounds under the simplified assumptions**. They neither guarantee a launch configuration nor predict performance. Other limits include shared storage, block slots and group slots. Actual register allocation can be rounded or partitioned; hardware and compiler documentation are required for a particular device. More registers can be beneficial if they allow useful independent arithmetic or avoid spilling.

## 4. On-chip shared memory — cooperation within a block

### 4.1 What shared memory and LDS mean

In the ordinary CUDA model, shared memory is an explicitly managed, block-scoped storage space. In AMD HIP, the corresponding workgroup storage is implemented using Local Data Share (LDS). This is fast, limited on-chip storage accessible to cooperating threads in the same block/workgroup. It is not the system RAM discussed in lesson 02.

Shared storage is allocated per block; the physical resource is divided among resident blocks as permitted by the implementation. In the ordinary model, another block does not simply read the first block's private shared array. Some architectures offer additional explicit cooperation mechanisms, such as CUDA thread-block clusters on supported devices. Those are not assumed in our foundational model.

The lifetime of ordinary block-scoped shared storage is tied to that block's execution. Data that must be retained for a later independent operation normally needs an appropriate longer-lived allocation.

### 4.2 Three common uses

1. **Reuse:** load a small piece of data once and use it across several cooperating threads.
2. **Communication:** make a partial result available to other threads in the block after appropriate synchronization.
3. **Rearrangement:** temporarily arrange data in a layout that makes access to another memory level more efficient.

A tile is a small subset of a larger data collection that is processed together. It might be four values from a long list or a small rectangular region of a matrix. You will learn matrix multiplication itself in lesson 08; no implementation is required now.

### 4.3 Example — a shared tile

A block has four logical threads. Each needs the common coefficients `[2, 4, 6, 8]`. These could be teaching examples of weights used in several output calculations.

```text
Device/global allocation: [2] [4] [6] [8]
                              |
                  cooperative loading phase
                              v
Block's shared tile:       [2] [4] [6] [8]
                              |
             synchronization / readiness established
                              |
           +----------+-------+-------+----------+
           v          v               v          v
         Thread 0   Thread 1        Thread 2   Thread 3
           |          |               |          |
           +----- independent private results ---+
                              |
                       output allocation
```

In one conceptual loading assignment, thread 0 loads the first coefficient, thread 1 the second, and so on. All four coefficients are written to the block's shared tile. Once the appropriate block synchronization establishes that the data is ready, each thread can use all four values.

The threads still perform the necessary arithmetic. The shared tile reduces repeated logical requests to the global-memory address space in this model; it does not eliminate the need to read the data from the shared tile, write output, or perform synchronization.

### 4.4 Visibility, synchronization and correctness

Access scope is the set of threads permitted to access a storage object. Memory ordering specifies the guarantees about the order and visibility of operations. Synchronization coordinates execution and can provide the relevant memory-ordering guarantees when used correctly. These are related but different concepts.

Imagine thread A is responsible for placing 9 in a shared slot and thread B must use that 9. If B reads before the correct write has become visible, there is no basis for trusting the result. The fact that both threads can address the slot does not guarantee that the data is ready.

```text
Incorrect assumption:        Correct conceptual phases:

A: write shared value        A: write shared value ---+
B: read whenever ready       B: reach barrier -------+--> appropriate
                                                       synchronization
No ordering guarantee.       A and B proceed when conditions satisfied.
                             B: read the completed value.
```

In the ordinary model, a block-wide barrier is a coordination point for participating block threads, with the memory visibility guarantees of the chosen API. It is not automatically a device-wide barrier. If shared storage is reused for a later tile, consumers must finish before producers overwrite the old contents. Concurrent conflicting access without the required coordination can cause a data race. A race is a correctness problem, not merely a performance issue.

Do not infer correctness from warp lockstep, cache proximity, or the order of lines in a diagram. Exact barrier and memory-order semantics will be studied during later GPU programming. No real concurrency code is executed here.

### 4.5 Finite capacity and bank organization

On-chip shared storage is limited. Larger per-block allocations can leave less space for other resident blocks. In addition, typical implementations organize shared memory into banks: partitions that can serve accesses under specific hardware rules. Certain patterns in which simultaneous requests target different addresses within the same bank can require multiple service steps. This is called a bank conflict. Some same-address access patterns can be served by broadcasting; the exact conditions vary.

This lesson introduces the concept only. Do not assume a universal bank count, mapping rule, bank width or conflict cost. Global-memory coalescing (section 7) and shared-memory banking are distinct mechanisms. Bank-level optimization belongs to later GPU programming and profiling study.

## 5. Caches, global memory and host memory

### 5.1 Hardware-managed caches

A cache is a limited storage structure that can hold recently or otherwise selected copies of data. It is typically managed largely by hardware, although software and instructions may influence caching policies. GPUs commonly have multiple cache levels. An SM/CU may have nearby caches; a larger cache or fabric may be shared across a wider set of execution resources. Exact organization is architecture-dependent.

A cache line is a unit of data stored or tracked by a cache. Depending on the design, a cache line may contain multiple smaller sectors or support transactions of different sizes. When a requested value can be served at the cache level, it is a hit at that level; when it cannot, it is a miss and the system must obtain the value from elsewhere or handle the request according to the relevant policy. Stores, invalidation, replacement and coherence are more complicated than the simplified read examples used here.

```text
Thread requests a value from global memory
                      |
                cache lookup
                 /         \
           cache hit      cache miss
              |                |
        supply value      next level / memory
                               |
                       data returned; cache may
                       retain it according to policy
```

A cache miss at one level is not necessarily an external DRAM access; a lower cache level may satisfy it. Cache hit rate alone cannot establish overall performance.

### 5.2 Cache versus shared memory

| Question | Hardware-managed cache | Ordinary shared memory/LDS |
|---|---|---|
| Who generally decides which values are stored? | Hardware policy, possibly influenced by software | Program explicitly requests storage and arranges the values |
| How long does a value remain? | Depends on cache behavior, replacement, invalidation and access history | Ordinary block/workgroup allocation lifetime |
| What determines access? | Valid address-space access and cache policy; cache does not grant new permission | Cooperation within the defined block/workgroup |
| Can repeated access avoid slower-level traffic? | Often, if requests hit | Often, if the value is explicitly staged and reused |
| Is it an automatic synchronization primitive? | No | No; correct coordination is still needed |
| Are physical resources always distinct? | No; some architectures share configurable resources with shared memory | Logical role remains distinct even if physical resources overlap |

Do not think of shared memory as simply another name for L1 cache. They differ in management and intended use. Likewise, having cached copies of the same address does not make every read/write ordering safe.

### 5.3 Global memory and VRAM

Global memory is a device-code address space used for broadly accessible allocations. In an ordinary discrete accelerator, much of it is backed by large device DRAM, often called VRAM. HBM and GDDR are common device-memory technologies; lesson 06 will examine them in detail. Device-local memory generally offers greater capacity than the on-chip storage available to one SM or CU, but access typically involves longer data paths and latency.

Examples of global allocations include input batches, model parameters, intermediate tensors that must persist between operations, and output buffers. A global allocation is accessible to authorized device code under the programming model, including threads in different blocks that have valid references to it. This is not permission to read every byte of physical VRAM, another process's allocation, or another GPU's memory.

Lifetime is determined by allocation and ownership rules. A buffer may remain available across many GPU operations until it is released or otherwise invalidated. The lifetime of a global allocation is therefore not inherently limited to one thread or block.

Global memory addressability is not equivalent to physical VRAM capacity. Some implementations allow mappings or migration involving host memory; integrated GPUs can use shared physical DRAM. Operating-system reservations, runtime allocations and competing workloads also affect available capacity.

### 5.4 Host memory

Host memory is the memory used by the CPU-side system. An ordinary discrete GPU may receive a copy of a host buffer in a device allocation and later return a result. Other supported memory paths can allow direct access or managed placement. These mechanisms depend on hardware, mappings, drivers and runtime configuration.

```text
Storage (persistent file)
          |
          v
Host RAM: application input buffer
          |
          | data transfer or supported mapped access
          v
Device/global allocation: input values
          |
          v
GPU execution: cache / registers / shared storage as needed
          |
          v
Device/global allocation: results
          |
          v
Host consumption when completion and visibility are established
```

The arrows depict a conventional workload; not every operation requires all transfers, and data can remain on the device for the next operation. Lesson 07 will quantify host-device transfer costs.

## 6. Address spaces, scope, lifetime and register spilling

### 6.1 A summary by storage role

| Storage | Typical physical backing | Logical access or management scope | Typical lifetime |
|---|---|---|---|
| Registers | On-chip register resources | Thread-private values in the ordinary thread model; wave-uniform resources also exist | While needed by the execution context |
| CUDA local memory | Device/global backing, potentially cached | Private to a thread | As required by thread-local variables or compiler temporaries |
| Ordinary shared memory / AMD LDS | On-chip scratchpad resources | Block/workgroup | Block execution |
| L1 / nearby caches | On-chip cache resources | Hardware-managed; organization varies | Policy dependent |
| L2 / wider caches | On-chip or wider device cache structures | Hardware-managed; sharing depends on design | Policy dependent |
| Global device allocation | Commonly device DRAM; other supported mappings possible | Authorized device threads with valid address and synchronization | Allocation lifetime |
| Host allocation | Host physical memory | CPU and authorized mapped/shared access when supported | Host allocation lifetime |

This table describes common roles rather than a universal guarantee about every device or API. Specialized constant and texture access mechanisms also exist; these can use dedicated caches or other resources and are not necessarily separate physical DRAM pools. Their programming semantics are deferred.

### 6.2 The important naming trap: CUDA local memory vs AMD LDS

- **CUDA local memory:** a thread-private address space backed by device memory in the conventional CUDA model. It can be cached. The word local refers to access scope, not closeness to the arithmetic unit.
- **AMD Local Data Share (LDS):** group-scoped on-chip scratchpad storage used by cooperating threads, corresponding to HIP shared memory.
- **Shared system RAM:** physical host memory potentially used by multiple processors, as explained in lesson 02.

These three expressions must not be treated as synonyms. A device's user interface reporting shared GPU memory is not reporting the total capacity of all workgroup LDS allocations.

### 6.3 What register spilling is

Suppose the compiler needs to maintain several intermediate values for a thread. If their register demand exceeds the allocation it chooses or is permitted to use, some values may be stored in another backing location and reloaded later. This is called register spilling.

```text
Normal conceptual path:     operand -> register -> arithmetic

Spilling conceptual path:  register value -> spill storage
                                               |
                                reload when the value is needed
                                               |
                                            arithmetic
```

In the conventional CUDA model, spills commonly use thread-private local memory backed by device memory. AMD devices likewise have mechanisms for private scratch storage. Cache hits may reduce the external traffic caused by some accesses. Not all thread-private memory is due to spilling: for example, a large private array can be placed there for other compiler reasons.

Some newer compiler/toolchain features can use available on-chip shared memory for spills under documented conditions; CUDA 13.0 introduced an opt-in mechanism of this kind. This is a version- and configuration-specific exception, not an assumption for the exercises. Do not configure it in this module.

Spilling can introduce additional memory operations, waiting and pressure on cache or device memory. However, artificially reducing register usage to obtain higher occupancy can itself create spills and make a workload slower. The correct engineering decision depends on the workload, hardware and measured performance, not on one resource metric.

### 6.4 Worked example — simplified spill traffic (SIM)

Suppose 64 threads each save and later reload two distinct 4-byte temporary values exactly once. Count only the modeled payload of the spill operations, ignoring caches and transaction granularity:

- Stores = 64 × 2 × 4 = 512 bytes.
- Reloads = 64 × 2 × 4 = 512 bytes.
- Total logical spill payload = 1,024 bytes = 1 KiB.

The actual compiler might generate a different instruction sequence or avoid spills entirely. Some requests may hit caches. This count is not a measured off-chip byte count or a timing estimate.

## 7. Locality, cache behavior and coalescing

### 7.1 Temporal and spatial locality

Temporal locality occurs when an address is accessed again within a useful interval. Spatial locality occurs when accesses target nearby addresses, making data fetched together potentially useful. The concepts are properties of access patterns in relation to the storage system and its policies, not guarantees of hits.

| Access pattern (element indices) | Potential locality |
|---|---|
| 0, 0, 0, 0 | Temporal reuse of one value |
| 0, 1, 2, 3 | Spatial proximity |
| 0, 1, 0, 1 | Both proximity and reuse |
| 0, 1000, 2000, 3000 | Sparse pattern with little nearby reuse in this short example |

An array stores a collection of elements. For a simplified contiguous array starting at byte address 0, with each element occupying 4 bytes, index 0 begins at byte 0, index 1 at byte 4, index 2 at byte 8, and so on. The address calculation is `base + index × element size`.

### 7.2 Worked cache example (SIM)

Assume a fictional read-only cache that holds one aligned 16-byte line. Each element is 4 bytes, so one line holds four elements. The cache starts empty, fills the complete line on each miss, and replaces the old line on a miss to a different line. Ignore all other caches, prefetching, parallel requests and write traffic.

Read the indices `[0, 1, 2, 3, 0, 4, 5, 0]` in this exact serial order.

| Step | Index | Line (indices covered) | Hit or miss? |
|---:|---:|---|---|
| 1 | 0 | 0–3 | Miss |
| 2 | 1 | 0–3 | Hit |
| 3 | 2 | 0–3 | Hit |
| 4 | 3 | 0–3 | Hit |
| 5 | 0 | 0–3 | Hit |
| 6 | 4 | 4–7 | Miss; previous line replaced |
| 7 | 5 | 4–7 | Hit |
| 8 | 0 | 0–3 | Miss; earlier line no longer present |

Five hits out of eight requests give a modeled hit rate of 5/8 = 62.5%. Three line fills × 16 bytes = 48 bytes obtained from the modeled next level. Eight logical requests × 4 bytes = 32 bytes of requested payload. These quantities count different things: a line fill can fetch bytes not used by the current request, and an address requested earlier may have to be fetched again.

This example is intentionally serial and very small. A real GPU has concurrent execution groups, cache policies, line/sector structures, and further memory levels. Do not use the toy hit rate to predict a real accelerator's hit rate or latency.

### 7.3 What coalescing is

GPU execution groups can issue many logical memory requests for one grouped instruction. When those requests address suitably located data, the hardware can combine them into fewer transactions at a relevant memory-system interface. This is called coalescing.

Contiguous accesses by neighboring lanes are often an effective way to obtain coalesced transfers, but contiguity of lane numbering is not a strict mathematical requirement: a permutation of addresses within the same aligned segments may also touch the same segments. Alignment, active lanes, element width, instruction, cache level and hardware rules matter.

A stride is the spacing between successive accessed indices or addresses. If threads request indices 0, 2, 4 and 6, the stride is two elements, or eight bytes for four-byte values. Large strides can spread a small amount of useful data across many segments.

### 7.4 Worked example — four-lane transaction model (SIM)

Assumptions: four logical lanes simultaneously request one 4-byte element each, base address is 0, each modeled transaction covers one aligned 16-byte segment, there are no cache hits or other requests, and all four addresses are distinct. The simplified model services each distinct touched segment once. These are fictional segment dimensions, not a GPU specification.

```text
Byte addresses:
Segment 0: [ 0..3 ] [ 4..7 ] [ 8..11] [12..15]
Segment 1: [16..19] [20..23] [24..27] [28..31]
Segment 2: [32..35] [36..39] [40..43] [44..47]
Segment 3: [48..51] [52..55] [56..59] [60..63]
```

| Pattern | Requested starting byte addresses | Segments touched | Modeled transferred bytes | Useful unique bytes / transferred bytes |
|---|---|---:|---:|---:|
| Contiguous aligned | 0, 4, 8, 12 | 1 | 16 | 16/16 = 100% |
| Contiguous shifted | 4, 8, 12, 16 | 2 | 32 | 16/32 = 50% |
| Stride 2 elements | 0, 8, 16, 24 | 2 | 32 | 16/32 = 50% |
| Stride 4 elements | 0, 16, 32, 48 | 4 | 64 | 16/64 = 25% |
| Permuted contiguous | 8, 0, 12, 4 | 1 | 16 | 16/16 = 100% |

For the strided-four pattern, lane 0 needs the first four bytes in segment 0, lane 1 the first four in segment 1, lane 2 the first four in segment 2, and lane 3 the first four in segment 3. The useful payload is unchanged at 16 bytes, but the model covers 64 bytes. The other 48 bytes are not requested by that instruction.

A repeated-address case is different: if all four lanes request address 0, their logical request payload is 16 bytes when counted per lane, but the unique requested bytes are only 4. Under the same fictional coverage model, one 16-byte segment is sufficient. The unique-byte fraction is 4/16 = 25%; this does not mean reuse is bad. In actual hardware, broadcast or cache behavior may make such requests efficient. Always state whether a metric counts per-thread requests or unique bytes.

### 7.5 Connecting to a documented architectural example

Some CUDA architectures with compute capability 6.0 or higher use a 32-byte transaction-coverage model for the global accesses described here. A 32-thread warp requesting 32 consecutive, aligned 4-byte values covers 128 bytes in four 32-byte segments. If every active thread requests a 4-byte value in a different such segment, 32 segments cover 1,024 bytes for 128 useful unique bytes (12.5%).

This is an architecture-qualified illustration of transaction coverage, not a universal rule about all GPU memory levels or proof that precisely that many bytes will reach DRAM. AMD documentation describes architecture-dependent naturally aligned access granularity and coalescing; do not transplant the CUDA example as an exact AMD rule. Cache hits, overlapping transactions, compression, write policies and the observed interface can change physical traffic. No live measurement was performed.

## 8. Explicit data reuse and mathematical demonstrations

### 8.1 Original roadmap example: eight outputs reuse four inputs

Assume eight output computations each require the same four values `[2, 4, 6, 8]`. Each value occupies four bytes. The outputs may involve different additional operands; for now count only reads of these four shared inputs.

**Naive logical access model:** each of eight consumers reads all four inputs from the global address space. This gives 8 × 4 = 32 logical global input reads and 32 × 4 = 128 bytes of requested logical input payload.

**Ideal one-time staging model:** load each of the four inputs from global memory once into shared storage within one cooperating block. This gives 4 logical global input reads and 4 × 4 = 16 bytes of logical global input payload. The consumers still need 32 logical shared input reads (unless a different implementation eliminates some), and there are shared writes and synchronization costs.

| Quantity | Naive model | Staged model |
|---|---:|---:|
| Global input reads | 32 | 4 |
| Logical global input payload | 128 B | 16 B |
| Shared tile size | Not used | 16 B |
| Shared input reads | Not used | 32 |
| Modeled global input-read reduction | — | 28 reads (87.5%) |

The ratio of global input reads is 32 / 4 = 8. This is **an eightfold reduction in the counted logical global input reads**, not a measured 8× speedup, not an eightfold reduction in total instructions, and not a claim about actual DRAM traffic.

Reasons the ratio is not a performance prediction:

- The naive version may obtain repeated values from hardware caches.
- Staging requires storage, writes and coordination; access patterns can affect shared-memory service.
- Arithmetic, other input reads, output writes and scheduling still require time.
- The larger allocation may reduce residency and the ability to hide latency.
- Global and shared memory operations can be served in groups, so one logical read does not necessarily mean one physical transaction.

### 8.2 General reuse model

For `T` consumers within one cooperating group, each consuming `K` identical input values once, with each value occupying `b` bytes:

```text
Naive logical global input reads = T × K
Ideal one-time staged global reads = K
Naive requested global input payload = T × K × b bytes
Staged requested global input payload = K × b bytes
Shared tile storage = K × b bytes
Logical global input-read ratio = T (for K > 0)
Reduction percentage = (1 - 1/T) × 100% (for T >= 1)
```

These equations assume that all consumers can access the same staged copy, the inputs remain valid, and every required input is loaded exactly once for the modeled stage. They exclude all other traffic and overhead. If the consumers are in separate blocks, a separate staged copy may be required per block; an ordinary block's shared tile cannot simply be reused by every other block.

### 8.3 Worked example — multiple blocks (SIM)

Suppose 4 blocks each contain 32 consumers, and each consumer uses the same 8 four-byte inputs. Each block stages its own copy.

- Total consumers = 4 × 32 = 128.
- Naive logical global input reads = 128 × 8 = 1,024.
- Ideal staged global input reads = 4 × 8 = 32.
- Read-count ratio = 1,024 / 32 = 32, not 128.
- Shared tile size per block = 8 × 4 = 32 bytes.
- Naive global logical input payload = 1,024 × 4 = 4,096 bytes.
- Staged global logical input payload = 32 × 4 = 128 bytes.

The model does not say whether caching already serves requests across blocks or how many blocks are simultaneously resident.

### 8.4 Worked example — all traffic is not input traffic (SIM)

Return to eight consumers and four shared inputs. Suppose every consumer also writes one four-byte output. Count logical global payload only, including those writes:

- Naive input reads: 128 B; output writes: 8 × 4 = 32 B; total = 160 B.
- Staged input reads: 16 B; output writes: 32 B; total = 48 B.
- Ratio of these counted payloads = 160/48 ≈ 3.33, not 8.

Even this more complete ratio is not a speedup. It excludes shared writes and reads, barriers, caches, transaction sizes and computation. This is why an engineering comparison must clearly state which boundary and traffic categories are included.

### 8.5 Worked example — shared-memory capacity and residency (SIM)

Assume a fictional execution unit has 48 KiB of allocatable shared storage and a maximum of eight resident blocks. Each block has 128 threads, with an assumed width of 32 threads per execution group (four groups per block). Assume a maximum of 32 resident groups, and that registers and other constraints do not bind. Ignore allocation rounding and reserved capacity.

| Shared memory per block | Shared-only bound | Combined resident-block bound | Resident groups | Modeled occupancy bound |
|---:|---:|---:|---:|---:|
| 8 KiB | floor(48/8) = 6 | 6 | 24 | 24/32 = 75% |
| 16 KiB | floor(48/16) = 3 | 3 | 12 | 12/32 = 37.5% |
| 24 KiB | floor(48/24) = 2 | 2 | 8 | 8/32 = 25% |

The group limit permits at most 32/4 = 8 blocks, so the shared capacity is binding in all three cases. A larger tile could improve reuse despite lowering the occupancy bound. Conversely, lower occupancy may leave fewer ready groups to hide stalls. No row can be declared faster without evidence from a matched workload.

## 9. Engineering applications, trade-offs and troubleshooting

### 9.1 Why AI engineers study this hierarchy

| Workload | Conceptual memory behavior | Engineering question |
|---|---|---|
| Matrix multiplication | Input tiles can be reused across many output calculations | Can the implementation reduce repeated slower-level requests while preserving correctness? |
| Convolution | Nearby image positions may use overlapping input regions | How can reuse be exploited without fetching excessive unused data? |
| Attention | Large intermediate computations and data movement can contribute to cost | Can the implementation reduce unnecessary movement or materialization of intermediates? |
| Embedding lookup | Different identifiers can refer to distant rows | Does the access pattern exhibit locality, and does irregular access reduce effective throughput? |
| Elementwise transformation | Contiguous inputs and outputs may be read/written once | Is there enough reuse to justify explicit staging, or is direct streaming simpler? |
| Model serving | Weights, activations and request-specific buffers occupy memory | Which quantities consume capacity, and which access patterns influence throughput? |

These are introductory mechanisms, not statements that every implementation behaves the same. A particular library may already use specialized data layouts, compiler transformations, fused operations or device-specific matrix units. Lessons 08–10, 15 and the later ML curriculum will deepen these concepts. No attention implementation, matrix-kernel tuning or model deployment is required in this lesson.

### 9.2 Engineering trade-offs

**Register usage versus residency.** More register storage can keep intermediates close to execution units but limit how much work resides simultaneously. Reducing register demand can increase residency but may cause spills or more instructions. Occupancy is a constraint, not a performance objective by itself.

**Shared storage versus cache and occupancy.** Explicit staging offers predictable reuse under correct programming, but requires cooperative loading, space and ordering. Some hardware divides a physical on-chip resource between caching and shared allocation. Giving more space to one use can change the other. Read the exact device documentation rather than assume a fixed relationship.

**Reuse versus simplicity.** Staging data that will be read only once may add overhead without reducing logical global reads. Cache reuse can already capture much of the benefit in some workloads. Additional shared storage is useful only when the full cost and correctness trade-off supports it.

**Coalescing versus data layout.** Rearranging elements may reduce transaction coverage, but reordering itself costs work and storage and can complicate indexing. The same layout can benefit one operation and disadvantage another. Consider the whole workload, not one access pattern in isolation.

**Capacity versus movement.** A model may fit into VRAM yet run slowly because data movement constrains execution. A model that does not fit cannot be made to fit merely by increasing bandwidth. Large caches are not general-purpose additional VRAM. On-chip storage capacity is not a pool that an application can automatically add to advertised global allocation capacity.

**Performance versus cost and power.** Reducing unnecessary memory traffic can reduce execution time or energy in suitable conditions, potentially lowering cost. Actual gains depend on the workload and the device. A single calculated ratio cannot establish electricity use, billing savings or tokens per second.

### 9.3 Evidence-first diagnosis

| Symptom or supplied evidence | Plausible explanations | Safe next reasoning step |
|---|---|---|
| High logical load count in a synthetic trace | Many repeated requests, little reuse, inefficient algorithm, or a deliberate design | Separate unique inputs from requests; identify reuse scope and consider caches. |
| Strided access in a paper diagram | Layout mismatch or intentional indexing | Calculate modeled segment coverage for the actual address pattern; do not assume measured traffic. |
| Lower modeled resident-block bound after increasing a tile | Shared storage becomes binding; another resource could also bind | Calculate all simplified resource bounds and compare only the stated configurations. |
| Supplied report mentions spills | Register allocation pressure or other thread-private storage; terminology may vary | Establish whether the report actually identifies spill loads/stores, its tool version and target; do not infer from local-memory size alone. |
| Low observed device activity in a hypothetical scenario | Waiting for data, insufficient work, synchronization, CPU starvation or an idle device | Check evidence scope and timing; do not conclude a memory bottleneck from a single metric. |
| Wrong result after sharing data | Missing coordination, invalid index, overwrite or a different numerical problem | Trace ownership, write/read order and lifetime before trying to improve speed. |

A symptom is a clue, a hypothesis is a possible explanation, and a verified cause requires evidence that distinguishes it from alternatives. The module's later diagnostic lesson (16) and performance module (17) will explore operational methodology. This lesson deliberately does not run a profiler or alter launch/resource settings.

### 9.4 What a specification sheet can and cannot establish

For a named GPU architecture a public specification may report device memory capacity, bandwidth, register resources or configurable shared storage. Read the exact variant and unit, and distinguish per-SM/per-CU resources from device-wide resources and per-block limits. The number of execution units times the resources per unit does not automatically become one allocation pool. A manufacturer's peak bandwidth is not achieved throughput for a particular operation. If a quantity is absent, record `UNKNOWN`, not a guessed value.

No actual product specifications are required to complete the calculations in this lesson. All numerical resource fixtures above are synthetic and do not assert support by any NVIDIA, AMD or other device.

## 10. Guided practical activity — Trace memory scope, reuse and access patterns

**Purpose:** Develop architectural reasoning on paper before the later guided lab. This is a lesson-level formative activity, not the module project or a GPU benchmark.

**Tools:** Paper and a calculator or an existing trusted plain-text editor in the authorized private learning workspace. No installation, terminal command, elevated privilege, hardware access or cloud resource is required. Use only synthetic data. The incremental cost is zero. Do not change device settings, run stress tests, or deliberately allocate memory to provoke failures.

**Evidence:** All supplied scenarios and calculations here are `SIM`. Your own completed worksheet is evidence that you performed the reasoning, not evidence that a GPU executed the workload. Use the journal in `learning-notes.md` (lesson 05). Record missing hardware information as `UNKNOWN` when applicable; actual system measurement is not required.

### Step 1 — Draw and label two hierarchies

Draw a conventional discrete GPU with host RAM and device DRAM. Add two execution units, registers, shared memory/LDS and caches. Draw an integrated variant with a shared physical DRAM pool. Label the ordinary block scope and mark why caches and shared storage have different management roles.

Expected result: both drawings distinguish physical pools from logical scopes. The integrated diagram must not label system RAM as LDS. Arrows must be conceptual rather than asserting every request follows a fixed path.

### Step 2 — Trace a private value and a shared value

Four consumers use the common values `[1, 3, 5, 7]`. Each consumer has a private factor: thread 0 uses 1, thread 1 uses 2, thread 2 uses 3 and thread 3 uses 4. Each computes the sum of the shared values multiplied by its own factor.

Write the sum `1 + 3 + 5 + 7 = 16`, then compute outputs `[16, 32, 48, 64]`. The common values can be staged once per block; the private factor and running result can conceptually remain private. Draw the cooperative load, synchronization, arithmetic and final output. The compiler may choose a different arithmetic arrangement; the mathematical outputs are the intended results.

### Step 3 — Count logical input requests

Calculate the naive count for four consumers using all four common inputs: 4 × 4 = 16. Calculate the staged count: 4. Ratio = 4. With four-byte values, the common input payload is 64 B versus 16 B. Add four four-byte output writes: modeled logical global payload becomes 80 B versus 32 B, a ratio of 2.5. State why none of these ratios is a measured speedup.

### Step 4 — Compare two access patterns

Use the fictional 16-byte aligned segment model from section 7. Four lanes request four-byte values. Compare indices `[0,1,2,3]` with `[0,4,8,12]`.

Expected result: first pattern covers one segment (16 B), second covers four (64 B). Both request 16 distinct useful bytes. Calculate 100% and 25% unique-byte coverage fractions. Draw segments and mark requested positions. Explicitly label the model `SIM`.

### Step 5 — Check a resource constraint

Assume an execution unit has 32 KiB of allocatable shared storage, at most four resident blocks, and all other limits nonbinding. Compare 8 KiB and 12 KiB per block. Compute floor(32/8) = 4 and floor(32/12) = 2. The second allocation leaves 8 KiB unused in this simplified packing because another 12 KiB block would exceed capacity. Do not infer that the first workload is twice as fast.

### Step 6 — Correct an unsafe or unsupported conclusion

Someone claims: “Our cache and LDS are both shared memory. We have four blocks, so each can read the other's tile without synchronization. We reduced global input requests fourfold, therefore the GPU is four times faster.”

Write a corrected explanation. Expected: distinguish management and access scope; ordinary block shared storage cannot be assumed accessible from other blocks; same-block communication requires proper ordering; read-count ratios do not establish performance. Record which further measurements would be needed, but do not perform a GPU run.

### Step 7 — Record the evidence and exit check

In your learning journal, retain the original calculations, corrected calculations if any, two hierarchy diagrams, access-pattern drawings, assumptions and a brief misconception correction. Label the evidence with a learner-controlled ID such as `L05-E01`, `SIM`, date, and fixture name. If recording a public specification later, use `SPEC`; an estimate from stated assumptions and real specifications can be `EST`; an actual authorized observation can be `OBS`. Do not include unrelated device identifiers, usernames, hostnames, serial numbers, credentials, or sensitive workloads. No hardware or software installation is needed to demonstrate mastery.

## 11. Independent practice questions

Attempt these without looking at the solutions. Use units, explain your reasoning and preserve your initial answers in the journal. Assume all numerical data in this section are synthetic. Unless specified otherwise, memory values occupy four bytes, shared storage is ordinary block-scoped, and the simplified examples ignore architecture-specific allocation rounding.

1. Explain the purpose of a GPU memory hierarchy and distinguish capacity, latency and bandwidth.
2. Draw an SM or CU containing register resources, shared storage and nearby caches; connect it to larger device memory. Explain why the drawing is not a compulsory path for every load.
3. Two threads use a variable named `sum`. Does this imply they share a register value? Explain the logical and physical distinction.
4. Distinguish CUDA local memory, AMD LDS and shared system RAM. Which normally has private thread scope and which has block/workgroup scope?
5. Why may global memory remain accessible across separate GPU operations while ordinary shared storage cannot be treated as a persistent allocation?
6. Thread A writes a value to a shared slot. Thread B reads it before a suitable coordination step. What is the risk? Does shared addressability establish readiness?
7. Give an example of temporal locality and one of spatial locality. Can a cache miss at L1 still avoid a DRAM access?
8. A toy cache holds one 16-byte line and starts empty. Under the same serial replacement model from section 7, trace indices `[0,1,4,5,0,2]`. Calculate hit rate and modeled line-fill bytes.
9. In the fictional four-lane, 16-byte segment model, calculate segments and transferred bytes for byte addresses `[0,4,8,12]` and `[4,8,12,16]`. Calculate unique-byte fractions.
10. Under that model, compare starting addresses `[0,16,32,48]` with `[12,4,8,0]`. Explain why non-monotonic lane ordering is not necessarily inefficient.
11. The roadmap's mastery scenario has 64 threads each consuming four common inputs from a single block. Calculate naive logical global input reads, ideal one-time staged reads, the ratio and percentage reduction. Give three reasons this ratio does not equal speedup.
12. Complete the independent journal exercise: 16 outputs in one group use the same five inputs. Calculate the two global input-read counts and ratio. Calculate tile size and global logical input payloads in bytes.
13. Three blocks each contain 16 consumers, each using six common inputs. Each block stages its own copy. Compute total naive and staged global input reads and the ratio. Why is the ratio not 48?
14. In a fictional SM with 24,576 available 32-bit register entries, each block has 128 threads and each thread needs 48 entries. Ignoring all other constraints, calculate entries per block, equivalent bytes and register-only resident-block bound.
15. Each of 96 threads saves and reloads three distinct four-byte temporaries once. Compute logical payload of stores, reloads and total; explain why this is not measured DRAM traffic.
16. An execution unit has 64 KiB shared storage, a maximum of 8 resident blocks and 32 resident groups. Each block contains 128 threads with group width 32. Compare per-block shared storage of 8 KiB and 20 KiB. Compute resident-block and group bounds and the modeled occupancy bounds. All other resources are assumed nonbinding.
17. Distinguish coalescing and bank conflicts conceptually. Why should one not reuse a global transaction-granularity rule to predict shared-memory banking behavior?
18. A synthetic scenario reports a large register demand and a reduced theoretical occupancy bound. Can you conclude that reducing registers will always increase performance? Give two reasons.
19. Select two AI workloads from section 9 and explain their potential data reuse or irregular access behavior. State one possible trade-off for each.
20. Correct this claim: “A GPU with 8 GiB VRAM plus 16 GiB shared system memory and on-chip cache can always allocate one 24 GiB tensor on the device. High bandwidth guarantees high throughput.” Explain what evidence is needed before a real deployment decision.

## 12. Solutions and technical explanations

Check only after attempting the questions. Equivalent reasoning is acceptable if it preserves the evidence boundaries and assumptions.

1. The hierarchy provides different capacity, access and management characteristics so that frequently needed data can be kept close to execution and larger data can reside in larger memory. Capacity is stored bytes, latency is time per access under stated conditions, bandwidth is bytes per time.
2. Show private register state, block-shared storage, nearby cache(s), wider cache/fabric and device DRAM. Register-only arithmetic does not fetch global memory; a cache hit can stop a request before DRAM; shared memory is explicitly addressed. Exact paths vary by architecture.
3. No. The symbolic variable may refer to each thread's logically private state. Hardware register files are finite shared physical resources allocated to execution contexts. The compiler may eliminate or reorganize a variable.
4. CUDA local memory is private to a thread and conventionally backed by device memory; AMD LDS is on-chip workgroup shared storage; system RAM is a physical host memory pool. The latter is not an ordinary block-scoped scratchpad.
5. A global allocation's lifetime can extend across operations until released, subject to ownership. Ordinary block-shared allocation ends with that block's lifetime. Data persistence for later work requires an appropriate longer-lived allocation and correct ordering.
6. The reader may use an unavailable or incorrectly ordered value. Appropriate synchronization and memory semantics must establish safe communication. Addressability and timing are distinct; physical proximity is not a correctness guarantee.
7. Temporal: indices 5,5,5. Spatial: 5,6,7. Yes, L2 or another cache/memory level may satisfy an L1 miss. Cache policies determine actual behavior.
8. Trace: miss (line 0–3), hit, miss (line 4–7), hit, miss (line 0–3), hit. Three hits of six = 50%; three line fills × 16 B = 48 B. Requested logical payload = 6 × 4 = 24 B. Neither is a measured GPU quantity.
9. First pattern: one segment, 16 B, fraction 16/16 = 100%. Shifted pattern: two segments, 32 B, fraction 16/32 = 50%. Both have 16 distinct useful bytes.
10. Strided addresses: four segments, 64 B, 25%. Permuted contiguous addresses: one segment, 16 B, 100%. The set of covered aligned segments, not just monotonically increasing lane addresses, determines the simplified count.
11. Naive = 64 × 4 = 256 reads; staged = 4 reads; ratio = 64; reduction = 252/256 × 100% = 98.4375%. Cache reuse, staging/synchronization, output traffic, arithmetic, residency and transaction granularity can all change runtime. Any three explained correctly suffice.
12. Naive = 16 × 5 = 80; staged = 5; ratio = 16. Tile = 5 × 4 = 20 B. Logical global payloads = 80 × 4 = 320 B and 5 × 4 = 20 B. The global input-read reduction is 75/80 = 93.75%.
13. Consumers = 3 × 16 = 48. Naive = 48 × 6 = 288 reads. Staged = 3 × 6 = 18. Ratio = 288/18 = 16. Each block needs its own staged copy in the ordinary block-scoped model; one tile cannot be assumed shared across all blocks.
14. Entries per block = 128 × 48 = 6,144. Equivalent payload = 6,144 × 4 = 24,576 B = 24 KiB. Register-only bound = floor(24,576 entries / 6,144 entries) = 4 blocks. Real constraints may reduce that bound.
15. Stores = 96 × 3 × 4 = 1,152 B. Reloads = 1,152 B. Total = 2,304 B (2.25 KiB). Compiler behavior, cache hits and transaction granularity affect actual off-chip traffic.
16. Four groups per block. 8 KiB: floor(64/8) = 8 blocks, 32 groups, 100% modeled occupancy bound. 20 KiB: floor(64/20) = 3 blocks, 12 groups, 37.5%. The block and group bounds are not exceeded; no measured speed follows from this comparison.
17. Coalescing combines compatible global-memory requests into fewer transactions. Shared storage banking concerns simultaneous accesses to banked on-chip resources. Granularities, mapping and broadcast rules differ, so global coverage does not predict bank conflict cost.
18. No. Lower register usage may generate extra spills or restrict useful independent arithmetic. Occupancy may not be the bottleneck; fewer groups can suffice to cover waiting time. Compare correctness and matched workload performance in a later authorized environment.
19. Example: matrix multiplication reuses input tiles across output calculations; staging costs storage and coordination. Embedding lookup can be irregular, reducing nearby reuse; reordering requests can change overhead or latency. Other accurate workload-specific explanations are acceptable.
20. Separate pools and reporting categories do not establish one usable device allocation. Cache is not additional allocatable VRAM. Mapped access or migration requires documented support and may have costs. Check exact device, physical topology, software/runtime support, usable capacity, all simultaneous buffers, workload access patterns and actual measurements under approved conditions. No purchase or allocation should be based on the unsupported claim.

## 13. Summary, reference formulas and common misconceptions

### 13.1 Formula sheet

All resource formulas here are conceptual models using consistent units and stated assumptions.

| Quantity | Formula | Qualification |
|---|---|---|
| Bytes | bits / 8 | Eight bits per byte |
| Binary units | 1 KiB = 1,024 B; 1 MiB = 1,048,576 B; 1 GiB = 1,073,741,824 B | Do not substitute decimal GB without conversion |
| Element address | base + index × bytes per element | Simple contiguous layout |
| Logical payload | logical accesses × bytes per access | Not physical traffic |
| Modeled segment coverage | number of distinct touched segments × segment size | Assumes one transfer per touched segment in the chosen model |
| Unique-byte coverage fraction | distinct requested bytes / modeled covered bytes | Does not count repeat requests as new unique bytes |
| Hit rate | hits / requests × 100% | Define the cache level and request unit |
| Naive logical global input reads | consumers × common values | All consumers request all common values once |
| Staged logical global input reads | blocks × common values | One complete staged copy per cooperating block |
| Input-read reduction | (naive − staged) / naive × 100% | Naive count must be positive; counts only stated input reads |
| Register-only block bound | floor(available entries / entries per block) | Idealized; other resource limits and rounding apply |
| Shared-only block bound | floor(available shared bytes / bytes per block) | Positive per-block allocation; actual hardware constraints apply |
| Modeled occupancy bound | resident execution-group upper bound / maximum supported resident groups × 100% | Not achieved occupancy, lane utilization or speed |

For the segment model with byte address `a`, segment size `S` and an access of `b` bytes, consider every segment intersecting bytes `a` through `a+b−1`. A segment number is floor(byte address / S). The exercises used aligned four-byte values that do not cross a modeled segment boundary. The more general rule also handles a request crossing a boundary.

### 13.2 Common misconceptions to correct

| Incorrect statement | Correct reasoning |
|---|---|
| Shared memory is shared system RAM. | On-chip block-scoped shared storage and shared physical host memory are different concepts. |
| CUDA local memory is always in a fast register file. | Local refers to private thread scope; conventional local storage is backed by device memory and can be cached. |
| AMD LDS is CUDA local memory. | LDS is the workgroup scratchpad corresponding to ordinary shared storage. |
| Every load must pass through every memory tier. | Address space, cache policy, access path and hardware vary. |
| Cache and shared memory have the same management. | Cache is generally policy-managed; shared storage is explicitly arranged by the program. |
| If another thread can address a value, it is ready. | Correct execution ordering and memory visibility must be established. |
| More logical reads always mean more DRAM bytes. | Caching, coalescing, reuse and transaction granularity alter traffic. |
| Contiguous accesses always mean one transaction. | Coverage depends on alignment, size and the applicable transaction rules. |
| More shared memory or higher occupancy guarantees speed. | Resource use, reuse, spills and scheduling can trade off against each other. |
| All register spills always go to DRAM. | Conventional spill backing can be cached; some supported toolchains offer other spill placements. |
| A reduction in modeled memory traffic proves the same speedup. | Timing depends on all computation and movement, synchronization and actual hardware behavior. |
| VRAM, cache and registers can be added to obtain one allocation pool. | They have distinct capacity, allocation and scope rules. |

## 14. Mastery verification and curriculum progression

### 14.1 Closed-book assessment

After studying the lesson, complete the following without referring to the worked examples. Use paper and a calculator. Explain every answer, including units and assumptions. All quantitative fixtures are synthetic.

| Task | Points |
|---|---:|
| Draw a labeled discrete GPU hierarchy; identify physical backing, management and access scope of registers, shared storage, caches, global memory and host memory. | 20 |
| Explain CUDA local memory vs AMD LDS vs shared system RAM; describe block lifetime and safe cross-thread communication. | 20 |
| Calculate reuse: 64 consumers in one block, four common inputs of four bytes each. Report naive/staged read counts and logical global payloads; give at least three reasons the ratio does not establish speedup. | 20 |
| Compare transaction coverage: four active lanes, 4-byte distinct accesses, 16-byte aligned segments. Addresses A = 0,4,8,12; B = 0,8,16,24. Compute covered bytes and unique-byte fractions. Explain cache/architecture limitations. | 15 |
| Explain spilling and residency: fictional 48 KiB allocatable shared capacity, four maximum blocks, 12 KiB versus 20 KiB per block, other constraints nonbinding. Compute shared-limited block bounds and explain trade-offs. | 15 |
| Explain one AI workload's reuse or access pattern and provide a safe evidence-based diagnostic hypothesis, without claiming a benchmark. | 10 |
| **Total** | **100** |

**Self-check after completion:** reuse = 256 vs 4 reads, 1,024 B vs 16 B, ratio 64. Transaction pattern A = 16 B and 100%; B = 32 B and 50%. Shared-only and combined bounds = four versus two blocks. The first diagram must distinguish shared system RAM from shared memory/LDS, and scope from physical placement. An answer that predicts measured speedup or grants universal cross-block synchronization is not satisfactory.

**Suggested lesson readiness criterion:** at least 80/100, with all critical memory-scope, safety and evidence distinctions correct. This is a proposed lesson-level self-check, not a replacement for the roadmap's module-level rubric. Reading the answers is not evidence of mastery. Retest failed concepts with different values and an independently drawn diagram.

### 14.2 Remediation map

| If you struggle with… | Revisit and repeat |
|---|---|
| Register versus shared scope | Sections 3–4 and a four-thread private/shared trace |
| Physical pools or CUDA local memory | Sections 5–6 and lesson 02 |
| Readiness and synchronization | Section 4.4; draw producer, consumer and overwrite phases |
| Locality and hits | Section 7.1–7.2; make a fresh address trace |
| Coalescing and segment alignment | Section 7.3–7.5; draw aligned byte intervals |
| Reuse calculations | Section 8; vary consumers, common input count and number of blocks |
| Occupancy and spill reasoning | Sections 3.3, 6.3–6.4 and 8.5; recall lesson 04 |
| Performance/evidence claims | Sections 9–10; distinguish requests, transactions, measured bytes and elapsed time |

### 14.3 Journal record and next lesson

Complete the lesson 05 entry in `learning-notes.md`. Include your explanation, diagrams, original independent calculation, correction, evidence class, reflection on reuse and occupancy, and mastery result. Record unresolved gaps honestly. No dedicated hardware is required, and no actual performance measurement has been made in this educational exercise.

The next lesson is `06-gddr-hbm-and-memory-bandwidth.md`. It explains the physical memory technologies that back many discrete GPUs, and how capacity, pin data rate, interface width and theoretical bandwidth differ. Keep today's distinction between logical access payload and physical traffic: it will be essential when interpreting bandwidth. Later lessons address PCIe transfer overhead, matrix computation, precision, software compatibility, workload sizing and diagnostics.

Advance only after you can explain the memory hierarchy, calculate one reuse example and distinguish local memory, LDS, system RAM, cache and VRAM without notes.
