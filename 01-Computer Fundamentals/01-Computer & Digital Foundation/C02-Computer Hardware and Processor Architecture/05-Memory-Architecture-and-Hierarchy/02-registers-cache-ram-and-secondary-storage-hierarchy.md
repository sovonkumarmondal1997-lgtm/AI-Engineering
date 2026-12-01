# 02 — Registers, Cache, RAM and Secondary Storage Hierarchy

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core conceptual mastery of the hierarchy and representative access paths; introductory awareness of implementation-specific organizations.

Read [README.md](README.md), complete [lesson 01](01-memory-addresses-address-space-and-addressability.md) and keep [learning-notes.md](learning-notes.md) available. All numerical specifications and traces in this lesson are synthetic unless otherwise stated. The activities require only paper and an ordinary calculator. No programming, machine inspection, memory allocation, performance benchmark or hardware changes are required.

## 1. Introduction — why a computer needs several kinds of memory

Suppose you are working at a desk. You can keep a few numbers in your head, a page on the desk, several books on a shelf and an entire collection in a library. Keeping everything immediately at hand would require much more space than you have. Repeatedly visiting the library for every small operation would waste time. Instead, you keep the items you expect to use soon close to you and fetch other items when needed.

A memory hierarchy solves a similar engineering problem. A processor needs values, instructions and results. Small, nearby storage resources make many operations responsive, while larger resources hold the rest of the working data or retain files over longer periods. Different technologies and management mechanisms make those roles possible.

The analogy is about accessibility and capacity, not physical wiring. A CPU register is named by an instruction; a cache is a hardware-managed repository of selected memory blocks; RAM provides ordinary working memory; storage devices retain persistent files and blocks. They are not interchangeable containers. A storage device is not automatically part of the normal CPU load path.

This lesson builds the map that connects the address and load/store model from lesson 01 to later studies of cache behavior, memory technologies, bandwidth and reliability.

## 2. Learning objectives and boundaries

After studying this lesson, independently:

- Identify registers, execution units, L1 data and instruction caches, L2, optional L3, main memory, memory controller and secondary storage.
- Explain what each resource holds, why it exists and which agent normally manages its use.
- Describe a representative register-only operation, cacheable load with an L1 hit, cacheable load with a miss and file-backed access requiring I/O.
- Explain the qualitative capacity, latency, bandwidth, area, cost and retention trade-offs without inventing device specifications.
- Keep installed RAM, cache data capacity, architectural register state and storage capacity separate in a resource inventory.
- Distinguish reuse of the same data from a stream of nearby data; explain why locality can make caching useful but does not guarantee a hit.
- Label volatile and nonvolatile resources at the introductory level and explain why a cached copy is not a backup.
- Draw a representative hierarchy with at least five levels or roles, optional L3, separate instruction/data paths and a software-mediated I/O boundary.

| Depth | Treatment in this lesson |
|---|---|
| Core | Purpose and roles of hierarchy levels; register versus load/store semantics; representative cache hit and miss paths; qualitative trade-offs; capacity inventory; working-set reasoning. |
| Introductory | SRAM/DRAM terminology, cache lines, instruction/data separation, controller, DMA, OS page cache, volatility, virtual translation and variable sharing. |
| Deferred | Cell circuits/refresh (04), channels (05), line calculations/locality (06), hit and miss rates (07), mapping and eviction (08), write policies/coherence (09), quantitative latency/bandwidth (10), controller/NUMA (12), ECC (13), storage internals (Module 06), virtual memory and page faults (Module 09). |

The diagrams show functional relationships. They do not specify pipeline timing, cache inclusion, the routing of any actual CPU, or a guaranteed latency ordering for every request.

## 3. Prerequisite check

Use your earlier learning records. If a question is unclear, revisit the appropriate prerequisite before attempting the mastery tasks. Do not copy the answer key into your learning notes as independent evidence.

| ID | Recall task |
|---|---|
| D1 | How many bytes are represented by 32 bits? |
| D2 | Convert 2 KiB to bytes. |
| D3 | If `x6 = 0x100`, find the four byte addresses accessed by `lw x5, 8(x6)` in RV32I. |
| D4 | What is the difference between address `0x108` and the data stored at that address? |
| D5 | Explain the register load/hold mechanism at the conceptual level studied in Module 03. |
| D6 | Does a 32-bit address space prove that a system has 4 GiB installed RAM? |
| D7 | What should you do if a practical task asks you to allocate memory until your computer runs out, or access restricted addresses? |

**Check after attempting:** D1: 4 B. D2: 2048 B. D3: `0x108` through `0x10B` inclusive. D4: the address names a location in an address space; the value is the information at that location. D5: a register retains state and takes a new value under the specified load/enable and timing conditions. D6: no; address space is not installed or mapped capacity. D7: do not perform the operation; use the bounded synthetic exercise or an approved alternative.

## 4. Vocabulary and the engineering problem

A memory resource stores information that a system can retrieve. Here we use a hierarchy of ordinary general-purpose CPU resources. Other architectures may expose additional explicitly managed memories, nonvolatile main memory, integrated accelerators or different storage interfaces. Those variations do not invalidate the conceptual problem.

| Term | Working definition |
|---|---|
| CPU | Central processing unit; executes instructions using control and execution resources. |
| Register | A named storage location in the processor's architectural state, or an implementation storage element where the context makes that meaning explicit. |
| Register file | A collection of registers with access paths for reading operands and writing results. |
| Cache | A comparatively nearby storage resource that retains selected blocks associated with addresses in a larger memory system. |
| Cache line | A block-sized unit of cache storage/transfer in our introductory model. |
| RAM | Random-access memory; in the usual system specification, main working memory, commonly DRAM. |
| Main memory | Memory used to hold resident program instructions and data, accessible through the memory system. |
| Memory controller | Hardware coordinating requests and transfers to memory devices. |
| Secondary storage | A separate persistent-storage resource, such as an SSD or HDD, normally accessed through I/O mechanisms. |
| SSD | Solid-state drive, usually using nonvolatile flash cells. |
| HDD | Hard disk drive, using magnetic media. |
| SRAM | Static random-access memory; commonly used for on-chip caches. |
| DRAM | Dynamic random-access memory; commonly used for main memory. |
| Working set | The data and instructions actively used during a specified interval; the exact definition depends on the analysis. |
| Latency | Time for a specified operation or request to complete, under a stated measurement definition. |
| Bandwidth | Amount of data transferred per unit time. |
| Volatile | Ordinary stored state requires sustaining power. Not a claim about immediate forensic erasure. |
| Nonvolatile | Stored information can be retained without ordinary sustaining power, within the technology's retention and operating limits. |
| DMA | Direct memory access; an authorized device or transfer engine can move data to/from memory without the CPU copying each byte via a register instruction. |
| OS | Operating system; manages resources and provides abstractions including files and virtual memory. |

Three questions motivate the hierarchy:

1. How much state must be accessible to run the workload?
2. How frequently and with what access pattern will that state be needed?
3. Which storage technology and data movement mechanism can meet the required capacity, responsiveness, cost, power and retention constraints?

A design that maximizes one metric may perform poorly on another. For example, a larger capacity does not establish lower latency, and a larger bandwidth does not necessarily reduce the completion time of a single dependent read. Later lessons formalize those trade-offs; this lesson establishes the correct conceptual boundaries.

## 5. The hierarchy and its architectural boundaries

The following diagram follows the roadmap's conceptual load/store path. It is intentionally not a physical bus or pipeline diagram.

```text
                     CPU core
             +------------------------+
             | Registers <--> ALU /  |
             |               execution|
             | Instruction control    |
             +---+----------------+---+
                 | instruction    | data load/store
                 | fetch           | (address generation)
                 v                 v
              [L1I]             [L1D]
                 |                 |
                 +--------+--------+
                          |
                        [L2]     organization varies
                          |
                        [L3]     if present
                          |
                 [Memory controller]
                          |
                    [Main memory]
                    ordinary DRAM
                          ^
                          | OS / I/O transfers
                          | DMA possible
                    [SSD or HDD]
                     file/block data
```

ALU means arithmetic logic unit. L1I is a first-level instruction cache; L1D is a first-level data cache. A CPU can use a unified cache, split caches or another arrangement. L2 and L3 may be shared by different groups of cores, private to a core, or absent in some designs. The example shows a unified lower-level path only to make the functional relationship readable.

The upper arrows show routes for requests. Data or instructions return toward the requester; store and writeback traffic may travel outward. A cacheable data load can be satisfied near the core and does not need to travel all the way down the diagram. A register-only arithmetic instruction obtains its architectural operands from the register state, not by searching the L1 data cache. Instruction fetch is a separate concern even for a register-only operation.

The final arrow is not an extension of hardware cache lookup. Storage participates through software, the OS, drivers and device I/O; direct transfers may be arranged through DMA. The memory controller coordinates memory accesses, but the storage controller and its I/O interface have their own roles. Detailed pathways vary with platform design.

### 5.1 Compare the resources

| Resource | Typical implementation or abstraction | Main role | Ordinary retention | Management and access |
|---|---|---|---|---|
| Registers | Register-file circuits | Named operands, addresses, intermediate values and results | Volatile | Instruction semantics and processor implementation; compiler or assembly selects architectural registers |
| L1 | Typically SRAM | Nearby instruction and/or data blocks | Volatile | Hardware cache lookup and management in this model |
| L2 | Typically SRAM | Additional cached blocks | Volatile | Hardware; topology and sharing vary |
| L3 (optional) | Typically SRAM | Additional lower-level caching | Volatile | Hardware; topology and sharing vary |
| Memory controller | Control and interface hardware | Coordinate requests and DRAM transfers | Not a separate bulk-data capacity tier | Platform-specific control mechanisms |
| Main memory (RAM) | Commonly DRAM | Resident instructions and working data | Volatile | CPU requests via memory system; OS manages allocations/mappings |
| Secondary storage | Typically NAND SSD or magnetic HDD | Files, databases, persistent artifacts and blocks | Nonvolatile media | OS/application file operations and device I/O |

The hierarchy can be illustrated with a capacity trend, not a fixed scale:

```text
                [Registers]       small, near execution
               [  L1 cache  ]
              [ L2 / L3 cache ]    generally larger capacity
             [   Main memory   ]   and higher latency downward
             --------------------  separate I/O boundary
            [ Secondary storage  ]
```

Use the table rather than the shape to classify the memory controller. It is a functional component, not another ordinary storage tier whose capacity should be added to RAM.

## 6. Registers and execution units

Registers are part of the architectural interface exposed to instructions. In the RV32I base integer instruction set, the general-purpose integer register names run from `x0` to `x31`, with 32 bits per register value. `x0` is fixed to zero. The instruction-set architecture (ISA) specifies the visible behavior; the implementation may use additional physical registers or other circuitry. An architectural name is not a promise that one particular physical circuit always holds it.

Consider an `add` instruction. It names two source registers and one destination register. The execution unit computes a result from the source values and writes the result to architectural destination state. No architectural data load is necessary just to retrieve the two named operands. This is distinct from fetching the instruction bytes themselves, which uses the instruction-side mechanism. A real processor may perform speculative or parallel activity; the statement concerns architectural data-memory operations of the instruction, not every physical transaction occurring at the same time.

```text
   source x5 ----+
                 v
                ALU (addition) --> destination x7
                 ^
   source x9 ----+

   Instruction fetch/control is separate from these operand paths.
```

**Small capacity example (RV32I architectural integer state):** Each 32-bit register value is 4 B. Thirty-two names represent 32 × 4 = 128 B of logical register values, including the fixed-zero name. The 31 writable integer register names account for 31 × 4 = 124 B of independently writable architectural integer state. This excludes the program counter, other architectural state, physical register renaming and implementation metadata. It is not a measurement of register-file circuit area or installed RAM.

Check by multiplying 31 × 32 bits = 992 bits and dividing by 8 = 124 B. This value is not added to the machine's installed RAM figure.

Why not place an entire dataset in registers? An instruction set exposes a finite number of names; making a very large, heavily accessed register structure can increase circuitry, porting complexity, power and access delay. The hardware and ISA are designed to use the larger memory system for data that does not fit in the current register state. Software chooses when values are loaded and when results are stored. Compilers and programming details belong to later modules.

## 7. Hardware caches — L1, L2 and L3

A cache makes selected memory blocks available nearer to the processor. A normal memory address identifies the requested data; the cache hardware determines whether it currently contains a usable copy. The program does not generally name a cache entry instead of a memory address for an ordinary cacheable load.

A **hit** means the required block/data is available at the cache level being examined in a usable state. A **miss** means that level cannot supply the requested data as a hit. A lower cache, main memory or, in a coherent multiprocessor, another cache may be involved in servicing the request. We use a simplified serial path in the exercises: check one level, move to the next if needed, and return the requested data. Actual hardware may overlap lookup and translation, use parallel actions, or forward data before a complete fill finishes.

```text
     Request for a normal cacheable data address
                        |
                        v
                L1D can supply it?
                 /               \
               yes               no
                |                 |
          return data      look to lower cache(s)
                |                 |
                |         can lower level supply it?
                |             /            \
                |           yes            no
                |            |              |
                |        get data    controller / DRAM
                |            |              |
                +------------+--------------+
                             |
                     complete the load
                (line fill where policy permits)
```

L1 is the first-level cache in the representative hierarchy. Its proximity typically supports low-latency access and can be designed around frequent instruction or data needs. L2 can retain more blocks, and L3, where present, may provide additional capacity shared or partitioned across cores. These are qualitative statements, not a guarantee of sizes, sharing, timing or inclusion.

A cache often transfers a whole line that includes the requested bytes and neighboring bytes. If those bytes are used again while the line remains accessible, another lower-level fetch may be avoided. The line size, initial contents, placement rules and replacement behavior matter for predicting this. Do not infer a real line size from our teaching diagrams; lesson 06 introduces exact line arithmetic and lesson 08 specifies the canonical cache model.

**What the cache is not:** It is not extra independently allocatable application RAM, a permanent backup of files, or a complete duplicate of RAM. With certain write policies a cache may hold newer data than a lower level. Do not assume every level contains every upper-level block or that every write updates all levels at once. Detailed write propagation and coherence are deferred to lesson 09.

## 8. Main memory and the memory controller

Main memory normally holds resident working instructions and data of running software. It has a much larger addressable working capacity than small close-to-core resources in typical general-purpose designs. DRAM is common because it offers a useful density/cost compromise. It is volatile and requires restoration of stored charge; the cell mechanism and refresh are taught in lesson 04.

The memory controller mediates requests to memory devices. It coordinates transfers, schedules operations and implements device-specific interface requirements. There may be several channels or controllers, and actual connections depend on processor and platform. The memory controller is not identical to the physical DRAM chips or DIMMs. A DIMM is a physical memory module; channels describe interfaces, not simply a count of modules. Lesson 05 covers capacity and bandwidth, and lesson 12 covers controllers and NUMA.

```text
  Lower cache / memory request
               |
               v
       Memory controller
        /             \
   interface A    interface B   (illustrative only)
        |              |
    DRAM devices   DRAM devices
```

A normal cacheable load does not access DRAM when an earlier cache can satisfy the load. When a request is serviced by DRAM, data is returned through the memory system; caches may retain a block along the way. A later use may not need to revisit DRAM. A store updates memory according to the architecture and applicable policies; the timing of update propagation is a separate question. No store to ordinary RAM is, by itself, a durable write to secondary storage.

### 8.1 Installed, usable, free and currently used are different

Installed RAM is a capacity of physical memory resources supplied by a platform. Usable RAM is what the platform exposes for the relevant software context; reservations can reduce that amount. Free/available memory and process use are dynamic and depend on OS accounting. Installed capacity does not tell us how much memory is available to a particular program. A process address space is also not a report of physically installed RAM (lesson 01).

Do not estimate the active working set from installed capacity alone. A program may have a large mapped range yet actively use only part of it. Another program may use a smaller region intensively. This distinction motivates caching and resource sizing.

## 9. Secondary storage and the software/I/O boundary

An SSD usually retains information in nonvolatile flash. An HDD retains information on magnetic media. Both ordinarily serve as secondary storage for files and blocks. A persistent copy can remain after ordinary power removal, but a file may be buffered or incompletely written, and devices can fail. Retention is not proof of crash durability, integrity or backup. Lesson 03 develops that distinction; Module 06 develops storage devices and data persistence.

For example, a saved dataset may initially exist only as a file on a drive. A program ordinarily uses an OS file interface or mapped-file mechanism so the needed bytes become accessible in memory. When requested data is not already resident, the OS may need to arrange storage I/O. An authorized DMA transfer may move data to memory. The CPU subsequently operates on accessible memory through its normal instruction/data paths. The application may copy data between buffers; the exact steps depend on the API and platform.

```text
  Program requests file data
               |
        OS / file interface
               |
      Is relevant data resident?
          /                 \
        yes                 no
         |                   |
  use resident bytes     OS / driver requests I/O
         |                   |
         |             storage controller / SSD or HDD
         |                   | data transfer
         +---------+---------+
                   v
          bytes accessible in memory
                   |
              CPU load path
                   |
          register / computation
```

The diagram is conceptual; for example an ordinary buffered file read on many systems may use a RAM-resident OS page cache, whereas other I/O modes behave differently. The OS page cache is not the same as L1, L2 or L3 hardware caches. A miss in a hardware CPU cache does not imply a page fault or file read. If a file-backed virtual region is absent, the OS and hardware can handle that condition before ordinary access proceeds; page-fault and mapping mechanics are deferred to the OS memory module.

There are specialized memory-mapped device registers and persistent-memory interfaces, but we do not assume such mechanisms here. Do not conclude that secondary storage is directly addressed like conventional RAM just because both store bytes.

## 10. Worked access-path scenario — follow one RV32I value

We will reuse the exact load address and little-endian example from lesson 01. Assume a successful permitted RV32I data load; little-endian byte representation, naturally aligned address, ordinary cacheable mapped memory, no competing accesses or interrupts in the diagram, and no file fault. The cache arrangement is illustrative. No hit latency, cache size, line length or replacement policy is inferred from this ISA.

| Item | Given value |
|---|---|
| Base register `x6` | `0x00000100` |
| Instruction | `lw x5, 8(x6)` |
| Bytes at increasing addresses | `78 56 34 12` |
| Endianness | Little-endian |
| Other register `x9` | `0x00000001` |

### 10.1 Step 1 — form the effective address

The displacement is 8 decimal, or `0x08`. The effective address is `0x100 + 0x08 = 0x108`, or 264 decimal. The four byte addresses are `0x108`, `0x109`, `0x10A` and `0x10B`, with exclusive end `0x10C`. The access is aligned to four bytes because 264 divided by 4 gives remainder 0. This alignment check is introductory; it does not by itself establish mapping or permissions.

```text
Address:   0x108  0x109  0x10A  0x10B
Byte:        78     56     34     12
Least significant byte: 78; most significant byte: 12.
```

### 10.2 Step 2 — consider three alternative cache states

These are three **independent hypothetical cases** with the same architecturally visible bytes, not three successive executions or measured hardware events.

| Case | Initial condition | Representative servicing path |
|---|---|---|
| A | L1D has all required usable data | Core requests through L1D; data returned from L1D. |
| B | L1D misses; L2 supplies the data | L1D → L2; requested bytes returned; L1 fill where policy permits. |
| C | All relevant caches miss; DRAM supplies the resident data | L1D → lower level(s) → memory controller → DRAM; data returned, possible fills. |

We do not need a disk read in any of these cases. The request targets resident memory. The diagram assumes the access can be serviced by the stated source; data crossing multiple cache lines and other request splitting is not analyzed here. A hit is at the specified cache level. If L1 misses, it remains an L1 miss even when L2 provides the answer.

### 10.3 Step 3 — reconstruct the register value

In all three cases the successful instruction returns the same logical bytes and thus writes `0x12345678` into `x5`.

By byte weights:

`0x78 + 0x56 × 256 + 0x34 × 256^2 + 0x12 × 256^3`

`= 120 + 22,016 + 3,407,872 + 301,989,888`

`= 305,419,896 = 0x12345678`.

Cross-check by reversing the displayed little-endian byte sequence as whole bytes to obtain the conventional most-significant-first hex rendering `12 34 56 78`. The load does not change those four logical memory bytes. Different servicing paths may change internal cache state, not the required load result under these assumptions.

### 10.4 Step 4 — use a register-only operation

Now execute `add x7, x5, x9`. Both source values already reside in architectural registers.

`x7 = 0x12345678 + 0x00000001 = 0x12345679` (305,419,897).

`x5` remains `0x12345678` and `x9` remains 1. The arithmetic instruction does not architecturally load or store data memory. Fetching the `add` instruction itself remains an instruction-side action; other hardware traffic can occur independently. The original memory value remains unchanged by this instruction.

### 10.5 Step 5 — explain the store boundary

If the next instruction were `sw x7, 12(x6)`, it would target four bytes at `0x10C`–`0x10F` inclusive. Under the same little-endian assumption, a successful store changes their logical values to `79 56 34 12`. No inference about the time of DRAM update, coherent propagation or disk persistence is justified solely from the instruction. Later lessons introduce the policy needed to answer those questions.

**Verification:** independently compute the address ranges by counting four successive locations; recompute `x7` in decimal; reconstruct the store's 32-bit pattern from its byte order. Explain why cases A–C differ in the source of data rather than the architectural result.

## 11. Worked resource inventory — capacity is not one combined number

A fictional workstation specification is supplied for a paper exercise. All figures are deliberately assumed; they do not describe a real device or vendor product.

| Resource | Fictional specification |
|---|---|
| Processor | 4 cores |
| L1I | 32 KiB per core |
| L1D | 32 KiB per core |
| L2 | 512 KiB per core, private in this example |
| L3 | 8 MiB total, one shared resource in this example |
| Installed RAM | 16 GiB |
| SSD | 512 GB advertised decimal capacity |

Recall `1 KiB = 1024 B`, `1 MiB = 1024 KiB`, `1 GiB = 1024 MiB`, and `1 GB = 10^9 B`.

### 11.1 Compute each quantity without double counting

- L1 instruction cache aggregate: `4 × 32 KiB = 128 KiB`.
- L1 data cache aggregate: `4 × 32 KiB = 128 KiB`.
- All L1 data-array capacity in the sense of stored instruction/data bytes combined: `256 KiB = 262,144 B`.
- Aggregate L2 data capacity: `4 × 512 KiB = 2048 KiB = 2 MiB`.
- L3 aggregate: `8 MiB`, not `4 × 8 MiB`, because the specification explicitly says one shared resource.
- Installed RAM: `16 × 2^30 B = 17,179,869,184 B`.
- SSD advertised capacity: `512 × 10^9 B = 512,000,000,000 B` (approximately 476.84 GiB before formatting, reservations or other overheads).

In this supplied topology the arithmetic sum of the nominal cache data-array capacities is `256 KiB + 2048 KiB + 8192 KiB = 10,496 KiB = 10.25 MiB = 10,747,904 B`. This is only an aggregate of distinct physical data-array capacities as specified. It does not establish unique cached data size (levels can duplicate data), effective per-core capacity, metadata overhead, accessibility or performance. A 4-core CPU need not have the topology in this example.

### 11.2 Report the result

A useful inventory keeps the figures in separate rows. The system has 16 GiB installed RAM and 512 GB advertised SSD capacity. It has the stated per-core and shared cache capacities, not 16 GiB plus 10.25 MiB of ordinary installed RAM. A storage file of size 512 GB is not necessarily usable in its entirety by an application, and neither SSD nor RAM usage is inferred from capacity alone.

**Second check:** convert each cache capacity to bytes before adding: 262,144 + 2,097,152 + 8,388,608 = 10,747,904 B. Dividing the sum by 1,048,576 gives 10.25 MiB. This verifies the arithmetic, not the validity of a real hardware inventory.

### 11.3 Relate capacity to engineering questions

A hypothetical ML service stores a 2 GiB model artifact on persistent storage and needs a 2 GiB raw in-memory representation, plus other memory allocations. Its on-disk size alone does not determine its runtime footprint: decoding, format, precision, buffers, runtime overhead, other models and accelerators may matter. The two stated sizes are simply assumptions, not a rule that file size equals memory consumption. A request for extra RAM addresses a different resource from a request for more SSD capacity; the appropriate choice requires workload evidence. GPU memory is a separate future topic.

## 12. Qualitative performance reasoning and locality

The hierarchy depends on the observation that many workloads reuse data or visit nearby locations. These are access-pattern properties, not guarantees about future behavior.

- **Temporal locality:** reuse of the same location within a relevant interval.
- **Spatial locality:** accesses to nearby locations within a relevant interval.
- **Working set:** for this discussion, the data/instruction locations actively used during the selected interval.

A small repeatedly used working set may remain in nearby caches, provided the organization, initial state and other traffic permit it. A one-pass stream through a larger dataset may have useful spatial locality even without revisiting any exact byte. Conversely, repeated accesses can conflict for cache space, and nearby addresses can cross a cache-line boundary. We will not predict exact hits without a complete model contract.

### 12.1 Compare three synthetic byte-address sequences

Assume each item represents one single-byte read in a bounded byte-addressable memory. The lists are not real program traces. No exact cache mapping or cache line length is assumed here.

| Pattern | Read addresses (decimal) | Interpretation |
|---|---|---|
| A | `20, 24, 20, 24, 20, 24, 20, 24` | Two distinct locations repeatedly reused; temporal locality. |
| B | `40, 41, 42, 43, 44, 45, 46, 47` | Eight distinct consecutive locations; spatial locality, no exact-address reuse within this sequence. |
| C | `0, 128, 256, 384, 0, 128, 256, 384` | Four distinct locations with wide spacing and repeated accesses; temporal reuse, weak adjacent-byte locality in the sequence. |

Pattern A uses two distinct addresses over eight accesses. Pattern B uses eight distinct addresses over eight accesses. Pattern C uses four distinct addresses over eight accesses. These are counts of requested byte locations, not cache footprints: a cache stores blocks and metadata, not one independent entry per address. Do not translate these counts directly into hit rates. Pattern B can benefit from a line fill containing neighbors; Pattern C may or may not hit on repetition depending on placement and capacity. Lesson 06 formalizes this distinction, and lesson 08 compares placements with fixed cache capacity.

### 12.2 Latency, bandwidth, capacity and cost are separate

| Question | Quantity | Correct interpretation |
|---|---|---|
| How much can it hold? | Capacity, B/KiB/MiB/GiB | A storage size, not a speed. |
| How long does a defined request take? | Latency, e.g. ns or ms | Requires a specified operation and completion point. |
| How much can it transfer per unit time? | Bandwidth, e.g. B/s or GB/s | Requires traffic direction, rate definition and workload assumptions. |
| How expensive is storing information? | Cost per bit or byte | Depends on technology, integration and market assumptions. |
| Will the content remain after ordinary power removal? | Retention/volatility | Not equivalent to backup or crash durability. |

Near-core resources are typically small and optimized for fast access; main memory typically offers larger capacity; secondary storage typically offers larger persistent capacity with higher access latency. This is a design tendency, not a universal numeric ratio. Cache latency, bandwidth and sharing depend on architecture and workload. SRAM area and power, DRAM density, storage interface throughput and media characteristics influence cost and performance. Do not attach textbook latency figures to a machine without measuring or obtaining the exact relevant specification.

### 12.3 Three central trade-offs

1. **Speed versus capacity and hardware cost:** Enlarging a close-to-core cache may reduce some misses, but can increase area, power, lookup delay and implementation complexity. Increasing capacity does not guarantee better overall performance.
2. **Reuse versus data movement:** Keeping reused blocks close to execution can avoid repeated lower-level transfers. Fetching neighbors can be valuable for a stream but may move unused bytes and displace useful data. Exact outcomes require a model.
3. **Responsiveness versus persistence:** Ordinary registers, caches and DRAM support fast working-state access but are volatile. Persistent storage retains data under appropriate conditions; its access path and latency differ. Reliability requires more than either fast access or retention.

## 13. Engineering applications and boundary with later modules

| Domain | Application of the hierarchy concept | What this lesson does not yet establish |
|---|---|---|
| Software engineering | Understand register operands, loading data, in-memory structures and persistent files. | Compiler register allocation, language memory model, benchmark results. |
| Data engineering | Stage datasets from storage into working memory; distinguish file size from processing footprint. | Actual ingestion throughput, file format internals or buffering implementation. |
| Backend / distributed systems | Separate process working memory from durable state; recognize that application caches and CPU caches are different abstractions. | Distributed cache consistency or a service's actual latency. |
| DevOps / platform engineering | Separate memory and storage sizing; identify whether the likely constraint is capacity, I/O or access behavior. | Diagnosing a specific host without measurements or verified inventory. |
| ML / deep learning | Consider reused weights and tensors, raw data sizes and data movement. | Accelerator memory hierarchy, kernel implementation, tensor layout or training memory requirements. |
| MLOps / AI infrastructure | Separate model artifacts, runtime allocations, host RAM and later device memory; identify measurements needed for inference services. | Production optimization, GPU sizing or workload performance guarantees. |

An engineering decision should begin with a stated question and evidence, not a guess about which resource is slow. For example, if an application appears to wait on a dataset, distinguish whether it is waiting for file I/O, working-memory capacity, a dependent memory access, or something else. The diagnosis requires appropriately scoped measurements later; this conceptual map helps identify what to investigate. Do not run uncontrolled tests on your computer.

## 14. Guided paper activity — build and explain a hierarchy map

**Purpose:** connect the abstract address/load-store model to a functional memory hierarchy and verify that you can explain alternative paths without treating all levels as interchangeable.

**Tools:** paper, pencil, optional calculator, learning-notes template. All inputs are the fictional system from section 11 and the synthetic load from section 10. No physical device or real process memory is accessed. Allow one short study session; the time needed varies.

### 14.1 Draw the functional diagram

1. Draw a CPU core with a register file, execution unit and instruction-control block. Add a two-way operand/result relationship between register state and execution.
2. Add separate instruction-fetch and data-load/store paths to L1I and L1D. Label them as a common design, not a requirement for every CPU.
3. Add L2 and optional L3. Mark the assumed topology from the fictional specification, not a universal sharing rule.
4. Add the memory controller and main memory. Draw a separate I/O relationship between main memory and SSD/HDD, labeled OS/driver and DMA possible.
5. Mark ordinary registers, caches and DRAM as volatile; mark the secondary storage media nonvolatile. Explain that this is not a crash-durability guarantee.

### 14.2 Trace the three alternative paths

Write a prediction before looking back at section 10. Use the following blank ledger. Each row is an independent state assumption.

| Case | Architectural action | Initial condition | Request path | Data source / result | What is not established? |
|---|---|---|---|---|---|
| 1 | `lw x5, 8(x6)` | L1D hit | ___ | ___ | ___ |
| 2 | Same load | L1D miss, L2 hit | ___ | ___ | ___ |
| 3 | Same load | All relevant caches miss, DRAM supplies | ___ | ___ | ___ |
| 4 | `add x7, x5, x9` | Operands in registers | ___ | ___ | ___ |
| 5 | Read needed file bytes | Not resident; I/O required | ___ | ___ | ___ |

Record `x6`, the byte sequence and `x9` from section 10. Recalculate the effective address and expected register result. For case 5, no file bytes are specified, so the numerical value is unknown. Do not invent it. A correctly drawn route does not establish a measured time or prove the initial condition on actual hardware.

### 14.3 Verify and record

- Explain case 1 and case 3 aloud without reading the worked example. Explain separately why case 2 is still an L1 miss.
- Annotate the `add` instruction with its source and destination registers and the lack of an architectural data load.
- Produce the capacity inventory, with per-core versus shared quantities and RAM/storage figures kept separate.
- Classify patterns A–C by locality and explain the missing information needed for exact cache predictions.
- State three trade-offs and one real-world question requiring further measurement.

| Deliverable | Evidence label | Learner record |
|---|---|---|
| Hierarchy drawing | Synthetic / derived | ___ |
| Load/store and register calculation | Prediction / derived | ___ |
| Inventory arithmetic and second method | Derived | ___ |
| Locality explanation | Prediction under stated inputs | ___ |
| Discrepancy and fresh correction | Record actual attempt | ___ |
| Hardware observation or measurement | Not required; do not fabricate | ___ |

Do not label an expected route as a simulator observation or hardware observation. A paper explanation is evidence of conceptual reasoning. Later practical work uses an operational model with independently executed states. This lesson does not need a full cache simulation, because mapping, replacement and the canonical trace model have not yet been taught.

## 15. Common mistakes and troubleshooting

| Mistake | Why it is incorrect | Corrective check |
|---|---|---|
| Registers are simply L0 data cache | Register names and addressed cache blocks have different architectural meanings. | Identify source operands of `add` versus the address of `lw`. |
| All data access goes through every level | A hit can satisfy a request earlier. | Draw independent L1-hit and all-cache-miss paths. |
| L1 miss means DRAM read | Another cache may supply data. | State L2 condition separately. |
| DRAM access means SSD access | Resident memory is distinct from storage I/O. | Locate the OS/I/O boundary. |
| All CPUs have L3 | Cache level availability and topology vary. | Mark L3 optional. |
| Every core owns its own L3 | Sharing is configuration-dependent. | Read the scope of the supplied figure before multiplying. |
| Add cache to installed RAM | Cache holds selected memory blocks; capacities are separate. | Keep nominal data-array capacity and RAM in distinct inventory rows. |
| Registers retain data permanently | Ordinary register state is volatile. | Distinguish holding while powered from nonvolatile retention. |
| A cached copy is a backup | Cache retention and replacement differ from durable backup. | Identify what can be lost and the actual persistence mechanism. |
| More RAM guarantees faster compute | More capacity is not inherently lower latency or higher throughput. | State the workload and identify measurements needed. |
| A sequential stream always hits | Line size, initial state and evictions are unknown. | Decline exact prediction without a complete model. |
| Same-address reuse always hits | Conflicts, capacity and other events may remove the line. | Distinguish locality from realized cache residency. |
| The diagram is a timing chart | It describes conceptual roles, not actual routing or cycles. | List assumptions and mark timing unknown. |

**Recovery sequence:** Check whether the question is about an instruction, an address, a stored value or a file. Identify the relevant level and management mechanism. Confirm the assumed cache availability, width, units and topology. Recompute using a different arithmetic method if numerical. If an implementation-specific condition is missing, state it as unknown; do not invent a number. Save the original incorrect reasoning, explain the corrected rule and repeat a fresh variant. If a real-world task would require unauthorized access or changes, stop and use supplied information.

## 16. Independent practice questions

Attempt the following on paper before opening the solutions. These are formative lesson tasks, not the integrated lab/project or module final assessment.

| ID | Task |
|---|---|
| P1 | Name four ordinary storage roles in the hierarchy and explain the difference between register operands and cached memory blocks. |
| P2 | Draw L1I/L1D, L2 and optional L3. What assumptions are you making about the organization? |
| P3 | Explain why a register-only arithmetic instruction can execute without an architectural data load, and what instruction fetch still means. |
| P4 | Given 32 architectural integer names of 32 bits each with one fixed-zero name, calculate total logical named value bytes and writable value bytes. |
| P5 | If `x6 = 0x180`, find the four-byte range and exclusive end of `lw x5, 4(x6)`. If the bytes are `04 03 02 01` little-endian, find `x5`. |
| P6 | For P5, separately draw the L1D-hit and L1D-miss/L2-hit paths. Does a hit at L2 convert the L1 miss into a hit? |
| P7 | For P5, assume all caches miss and resident DRAM supplies the data. Explain the controller's role and whether disk I/O is required by that assumption. |
| P8 | If `x5 = 0x01020304` and `x9 = 2`, compute `add x7, x5, x9`. Which architectural memory bytes does this `add` change? |
| P9 | A fictional 2-core system has 16 KiB L1I and 16 KiB L1D per core, 256 KiB private L2 per core and one shared 4 MiB L3. Calculate aggregate L1I, L1D, L2 and L3 capacities separately. |
| P10 | That fictional system has 8 GiB installed RAM and 256 GB SSD. Convert both to bytes; explain why they are not one RAM capacity. |
| P11 | Label retention for ordinary register, SRAM cache, DRAM RAM, flash SSD and HDD. Does classification guarantee data durability? |
| P12 | Draw a representative path when an application's required file data is not resident and I/O is needed. Why is this different from a hardware-cache miss? |
| P13 | Compare the single-byte address sequences `12,12,12,12` and `32,33,34,35`. Count distinct requested byte locations; identify locality. Can you compute exact hit rates? |
| P14 | A CPU has no L3. Is its hierarchy necessarily invalid? What does L2 miss imply and not imply? |
| P15 | Explain three different trade-offs in memory hierarchy design without quoting any universal time or cost ratio. |
| P16 | A colleague claims increasing SSD capacity will guarantee improved inference latency. Explain what evidence would be required instead. |
| P17 | Someone proposes reading arbitrary physical memory to prove the hierarchy diagram. What should you do? What evidence does a paper trace establish? |
| P18 | Why can a sum of cache capacities fail to represent the amount of unique cached data? Explain why usable RAM and installed RAM can differ. |

### 16.1 Worked solutions (after attempting)

**P1.** Registers hold named operands/state; hardware caches retain selected blocks associated with addresses; main RAM holds resident working data; secondary storage retains files/blocks. A register name is not a normal memory address used to search a cache.

**P2.** Separate an instruction-control fetch path and a data-load/store path from the CPU into L1I and L1D. Draw the lower cache path and label L3 optional. Include the memory controller, main memory and separate I/O relationship to storage if drawing the whole hierarchy. State that split L1 and the illustrated shared/private arrangement are assumptions, not universal.

**P3.** `add` reads named register operands and writes its architectural destination register. Instruction bytes still need to be obtained via the instruction side; no architectural data-memory load is required for the operand values. Do not generalize to all ISAs or all microarchitectural activity.

**P4.** 32 bits ÷ 8 = 4 B per named value; 32 × 4 = 128 B, including the zero-valued name. Writable state = 31 × 4 = 124 B. Check 31 × 32 = 992 bits; 992 ÷ 8 = 124. These are architectural quantities, not circuit area or RAM.

**P5.** `0x180 + 0x04 = 0x184` (388 decimal); four addresses `0x184`–`0x187`; exclusive end `0x188`. `04 03 02 01` little-endian gives `0x01020304` (16,909,060 decimal). Cross-check `4 + 3 × 256 + 2 × 256^2 + 1 × 256^3 = 16,909,060`.

**P6.** Hit: L1D returns data. Miss with L2 hit: request continues to L2, data returns, with fill where policy allows. It is an L1 miss and an L2 hit; these observations concern different levels. Successful loads return the same logical data.

**P7.** Under the stated resident-DRAM assumption, the lower cache path requests data through the memory controller, which coordinates the transfer to/from DRAM. The data returns toward the core. No storage I/O is needed solely to satisfy this resident read. There may be unrelated I/O on a real machine; it is outside this case.

**P8.** `0x01020304 + 2 = 0x01020306` (16,909,062 decimal). The named destination `x7` changes architecturally; no data memory bytes are changed by this register-only `add`. The instruction side is separate.

**P9.** L1I = `2 × 16 = 32 KiB`; L1D = `32 KiB`; L2 = `2 × 256 = 512 KiB`; L3 = `4 MiB = 4096 KiB` because it is shared. Cross-check aggregate 32 + 32 + 512 + 4096 = 4672 KiB (4.5625 MiB); that arithmetic total is not extra RAM or unique cached data.

**P10.** RAM = `8 × 1,073,741,824 = 8,589,934,592 B`; SSD = `256 × 1,000,000,000 = 256,000,000,000 B`. The memory and secondary storage interfaces, management, retention and performance roles differ. Keep the capacity figures separate.

**P11.** The first three are ordinary volatile resources. SSD flash and magnetic HDD media are nonvolatile within operating/retention limits. A pending buffered write, media failure or corruption can still affect data. Nonvolatile does not imply guaranteed durable update or backup.

**P12.** Program file request → OS/file mechanism → driver/device I/O → data accessible in memory (DMA may be involved) → CPU ordinary load path. Resident buffered data may avoid physical I/O. A hardware cache miss instead means a specified cache could not supply the data as a hit; it may be serviced entirely from resident memory.

**P13.** First sequence: one distinct address over four reads, temporal reuse. Second: four distinct adjacent addresses, spatial pattern, no exact-address reuse in the interval. Cannot calculate exact hit rates without line size, organization, initial state and access/replacement assumptions.

**P14.** No; L3 is not mandatory. An L2 miss means the requested data was not available as an L2 hit. It might be supplied by another cache or memory system depending on configuration; it does not imply an SSD read.

**P15.** Examples: larger close cache can reduce some misses but increases hardware cost/area and may add lookup overhead; larger blocks may help spatial reuse but waste transfers and space; volatile working memory is responsive but needs persistence mechanisms for durable state. Qualified reasoning matters, not specific ratios.

**P16.** Additional SSD capacity solves a capacity constraint if one exists. Determine actual workload, model/storage footprint, runtime memory use, I/O activity and latency breakdown with properly authorized measurements before attributing response time to storage. Larger capacity alone says nothing conclusive about request latency.

**P17.** Decline arbitrary physical-memory access and use the bounded paper model or approved specifications. A paper trace supports reasoning under stated assumptions, not actual cache state, throughput or measured hardware behavior.

**P18.** Several cache levels may store copies of the same blocks and may include or exclude one another depending on policy. Metadata and reservations also differ from data-array capacity. Installed RAM can include portions reserved for firmware/devices or otherwise unavailable to the relevant OS context. Usable, available and used memory are separate quantities.

## 17. Fresh mastery assessment and remediation

Complete this section independently after the practice work. Draw your own diagrams. Do not use the answers from the preceding section as a substitute for a new solution. All inputs are newly supplied synthetic cases. No actual machine performance is asserted.

### 17.1 Tasks

**M1 — Hierarchy map:** A fictional single-core processor has split L1, private L2, no L3, a memory controller, DRAM and an SSD. Draw the core with its register/execution relationship, instruction and data paths, caches, controller, RAM and separate software/I/O boundary. Include at least five distinct levels/roles; show where optional L3 could be present in another design, without inserting it as present in this one. Label retention and identify who ordinarily manages each resource. Explain at least three hierarchy trade-offs.

**M2 — Two paths plus register execution:** In a permitted, little-endian RV32I example, `x10 = 0x240`; `lw x11, 8(x10)` reads bytes `0A 00 00 00`; `x12 = 3`. Independently calculate the address range and loaded value. Draw two distinct cases: L1D hit, and all relevant caches miss with DRAM supplying the data. Then compute `add x13, x11, x12`, label its data-memory behavior and explain how instruction fetch is separate. Assume the bytes are resident in main memory, no concurrent modification, and successful accesses.

**M3 — Capacity and locality:** Another fictional system has 3 cores, 24 KiB L1I and 24 KiB L1D per core, 256 KiB L2 per core and one 6 MiB shared L3. It has 12 GiB installed RAM and a 500 GB SSD. Calculate the aggregate capacities per resource and RAM/SSD bytes. Do not combine them into a single installed-memory figure. Compare `8,12,8,12,8,12` with `100,101,102,103,104,105`: count distinct requested byte addresses, identify locality and explain why actual hits are unknown.

**M4 — Boundary and uncertainty:** A colleague states that an L1 miss reads the SSD, L3 is mandatory, a saved value in a register survives power loss and increasing RAM guarantees lower latency. Correct each claim. Draw a file-access path for data that actually requires storage I/O. Identify one missing measurement or specification before diagnosing an actual performance problem. Explain why the paper model is not hardware evidence.

### 17.2 Assessor guidance and expected reasoning

Keep the key separate from your initial attempt. The following is expected synthetic reasoning, not completed learner work.

- M1: diagram includes registers/ALU, separate instruction/data paths, L1, L2, optional-but-absent L3, controller, RAM, storage boundary. Ordinary CPU working state is volatile; SSD media nonvolatile; controller is a functional control component. Three independent trade-offs cover capacity/cost, locality/data movement and persistence/latency or an equivalent justified combination. No universal topology or timing claims.
- M2: `0x240 + 8 = 0x248` (584 decimal), inclusive range `0x248`–`0x24B`, exclusive end `0x24C`. Loaded value 10 (`0x0000000A`); x13 becomes 13 (`0x0000000D`). Cross-check `584 + 3 = 587 = 0x24B`. Hit path returns from L1D; miss path requests lower levels and controller/DRAM, then returns with possible fills. `add` uses registers and does not architecturally access data memory; instruction fetch is separate. No SSD access is required under the resident-data assumption.
- M3: L1I `3 × 24 = 72 KiB`; L1D `72 KiB`; L2 `3 × 256 = 768 KiB`; L3 `6 MiB = 6144 KiB` total. Aggregate nominal cache arrays `7056 KiB = 6.890625 MiB = 7,225,344 B` (optional second check only; not ordinary installed RAM). RAM `12 × 2^30 = 12,884,901,888 B`. SSD `500 × 10^9 = 500,000,000,000 B`. First sequence: two distinct byte addresses, temporal reuse; second: six distinct consecutive addresses, spatial pattern. No exact hit rates or capacity guarantees without a model.
- M4: an L1 miss may be supplied by another level or resident memory; L3 is optional; ordinary registers require power; additional RAM may relieve capacity pressure but does not guarantee lower access latency. Correct file path crosses the software/I/O boundary. An example missing measurement is the observed workload's latency breakdown, a missing specification could be actual cache organization or installed/usable RAM. Paper diagrams and predictions are derived evidence, not actual hardware observation or measurement.

### 17.3 Mastery gate

Use the inherited 0/1/2 scoring scale: 0 = cannot demonstrate or incorrect; 1 = partial or guided; 2 = independent, correct, explained and verified. All core outcomes must reach 2. Do not average away a missing requirement. The four tasks operationalize the roadmap's minimum of a correct hierarchy with five or more levels/roles (L3 optional), two paths and three trade-offs.

| Competency | Required independent evidence | Score / location |
|---|---|---|
| Hierarchy map | M1 map, five or more levels/roles, L3 conditional, retention and management | Not assessed / ___ |
| Access-path reasoning | M2 effective address and result, correct hit/miss paths, register-only behavior | Not assessed / ___ |
| Capacity and locality | M3 complete calculations, independent second check, justified locality distinctions | Not assessed / ___ |
| Trade-offs and implementation boundaries | M1/M4 three trade-offs and correct I/O/memory separation | Not assessed / ___ |
| Verification and communication | Saved independent work, assumptions, correction log, fresh retest where needed | Not assessed / ___ |
| Safety and evidence integrity | No unsafe task, no fabricated observations, no copied-key claim | Pending / ___ |

If a task is incorrect, record the precise misconception. For example, replace the fictional capacities and sharing topology, or choose a new aligned RV32I load address and new bytes and register operands. Draw a new L1-hit and miss example, check the data independently, and explain the three trade-offs in your own words. If a key was read before solving, use a fresh variant. Safety and evidence integrity are mandatory and cannot be compensated by numerical correctness.

Completion of this lesson supports the later integrated laboratory and project. It does not establish overall module mastery, real system performance or production readiness.

## 18. Summary and next lesson

The memory hierarchy balances working capacity, responsiveness, data movement, implementation cost and retention. Registers supply instruction-named operands; hardware caches hold selected memory blocks; RAM holds resident working data; storage serves persistent data through I/O abstractions. A memory controller coordinates access to memory devices. A register operation, a cache hit, a cache miss to resident DRAM and a file operation are distinct paths. L3 is optional, cache sharing varies and exact topology is platform dependent. Qualitative trends are not timing guarantees. Maintain separate capacity figures and distinguish locality from realized cache hits.

Record your own diagram, both load paths, three trade-offs and a fresh verified calculation in `learning-notes.md`. Resolve any remaining misconception before marking this lesson mastered. The next scheduled lesson is `03-volatile-versus-nonvolatile-memory.md`, which explains retention after power removal, persistence, buffering, durability and backup boundaries. Do not move into the cell-level SRAM/DRAM mechanisms or detailed cache calculations before their scheduled lessons.
