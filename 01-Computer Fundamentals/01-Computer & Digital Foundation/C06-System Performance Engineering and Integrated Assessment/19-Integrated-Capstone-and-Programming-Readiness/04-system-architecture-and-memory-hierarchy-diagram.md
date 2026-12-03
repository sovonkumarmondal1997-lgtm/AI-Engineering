# 04 — System Architecture and Memory Hierarchy Diagram

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**File:** `04-system-architecture-and-memory-hierarchy-diagram.md`

## 1. Purpose and learning outcomes

In the previous lesson, you followed four machine instructions and recorded changes to registers, memory and the program counter. In the inventory lesson, you identified resources that your operating system could report. This lesson connects those two perspectives: how does a program actually use the computer whose resources you have identified?

A system architecture diagram is a deliberately simplified representation of the parts of a system and their relationships. It is not necessarily a picture of the motherboard. A useful diagram answers a particular engineering question: where does an operation execute, which component provides the data, who controls access, and where might a delay occur?

By the end, you should independently be able to:

- Distinguish the logical software and privilege model from the physical/logical hardware resource model.
- Explain the responsibilities of an application, runtime, OS kernel, CPU, memory management unit (MMU), caches, DRAM, storage, device controllers, drivers, GPU and network interface.
- Draw a boot path separately from the normal application execution path.
- Explain virtual addresses, physical addresses, page tables, translation lookaside buffers (TLBs), and recoverable versus invalid memory accesses at foundational depth.
- Trace a local file read through the runtime, filesystem, kernel and memory system, considering both cached and uncached data.
- Trace a simple register operation and an optional CPU-to-GPU transfer without implying that all programs use a GPU.
- Explain latency, bandwidth, capacity, persistence and locality, and use simple calculations with explicit assumptions.
- Adapt the diagrams to an observed system, mark unknown topology, and distinguish discrete, integrated/shared-memory and virtualized configurations.
- Produce two independently drawn diagrams, a legend, at least five numbered relationships, evidence references, assumptions and a defensible explanation.

This is an integrated learning activity, not a hardware teardown, a benchmark, an assembly programming assignment, or the final capstone project. The drawings are conceptual unless supported by specific evidence. You will not need to purchase hardware, install drivers, change firmware or provision a cloud environment.

## 2. Prerequisite review and integration

Use your own completed upstream lessons and the current module's first three files. Review only the concepts you cannot explain. Module numbers below refer to Stage 0.

| Upstream module | Knowledge to bring | Application here |
|---|---|---|
| 00 — Stage overview | Safe learning environment, units, progress tracking | Scope and evidence rules |
| 01 — Computer systems and digital literacy | Input, processing, output, storage; hardware/software/firmware | System boundaries and the layered view |
| 02 — Number systems and digital data representation | Bytes, binary, hexadecimal, decimal/binary prefixes | Address and capacity examples |
| 03 — Digital logic and computer building blocks | Registers, Boolean operations, state | Register data flow |
| 04 — CPU organization and instruction execution | ISA, PC, ALU, instruction fetch/load/store | Execution trace |
| 05 — Memory architecture and hierarchy | Registers, caches, locality, DRAM | Resource diagram |
| 06 — Storage devices and data persistence | Files versus devices, SSD/HDD, persistence | File-read path |
| 07 — Motherboard, buses, devices and system boot | Interconnects, firmware, bootloader | Boot and device relationships |
| 08 — Operating systems and process management | Process, thread, scheduler, syscall | Software and privilege layers |
| 09 — Operating system memory management | Virtual addresses, pages, protection, page faults | Translation and paging |
| 10 — Filesystems, files and data formats | Paths, files, metadata, file bytes | File lookup and data movement |
| 11 — Terminal, shell and Linux fundamentals | Safe navigation and command scope | Optional local demonstration |
| 12 — Programs, languages and runtime foundations | Interpreter, libraries, program versus process | Python execution path |
| 13 — Computer networks and internet fundamentals | NIC, local/remote communication | Network I/O boundary |
| 14 — Computer security, privacy and reliability | Least privilege, authorization, redaction | Access boundaries |
| 15 — Virtualization, containers and cloud compute foundations | Host, guest, container, quotas | Alternative architecture views |
| 16 — GPU and AI accelerator architecture | Host/device memory, compute, transfer | GPU branch |
| 17 — System performance measurement and troubleshooting | Latency, throughput, hypotheses | Reasoning about possible bottlenecks |
| 18 — Developer workstation and programming readiness | Trusted interpreter, private workspace | Optional supplied program |

Within Module 19, reuse `01-capstone-brief-and-system-context.md` for the investigation charter, `02-hardware-and-operating-system-inventory.md` for observed resource information, and `03-digital-data-representation-and-instruction-trace.md` for the register/ALU example. Do not repeat those complete activities.

### 2.1 Entry diagnostic

Before continuing, explain the following without notes:

1. Why is a program stored on disk different from a running process?
2. What is the difference between a CPU register and RAM?
3. Why can the same virtual address refer to different physical pages in two processes?
4. What is the difference between a storage volume and a physical SSD?
5. Can a GPU use system memory? Is that the same as having a separate VRAM pool?
6. What happens to the program counter and destination register in a simple ADD instruction?

If any response is unclear, revisit the corresponding upstream module. For question 3, use the address translation explanation below after revisiting Module 09; for question 6, repeat the paper trace in the previous file. Record the gap rather than assuming mastery. This diagnostic is formative, not the final Stage 0 assessment.

## 3. Understanding architectural viewpoints

### 3.1 System, component, interface and boundary

A **system** is a collection of cooperating components that delivers a result. A component has responsibilities; an interface defines how one component interacts with another. A boundary defines the scope of a diagram or the rules governing an interaction.

For example, a text editor reads a saved note. The editor is a software component, the file API is an interface, the OS mediates access to the file, and the SSD may hold the persistent bytes. The CPU executes the instructions of both the editor and the operating system. The note is not an instruction simply because it travels through the same hardware.

A diagram can represent several different kinds of relationships:

| Relationship | Question it answers | Example |
|---|---|---|
| Software dependency | What service does this code use? | Application uses a runtime library |
| Control or privilege boundary | Who may perform this operation? | User process requests kernel service |
| Physical connectivity | Which hardware resources communicate? | CPU memory controller connects to DRAM |
| Logical mapping | How is one identifier related to another? | Virtual page maps to a physical frame |
| Data movement | Where do the bytes go? | Storage to RAM, then CPU access |
| Execution | Where are instructions carried out? | CPU executes interpreter instructions |
| Temporal sequence | What normally happens before what? | Firmware initializes platform before OS startup |

Do not combine all seven meanings into unlabeled arrows. A line from Python to a CPU could describe execution; a line from a CPU to DRAM could describe memory transactions. These are not the same relationship.

### 3.2 Choose the right abstraction

Imagine a city map. A road map, a public transport map and a property ownership map describe the same city for different questions. Combining all three without a legend can make the result less useful. Likewise, an OS-layer diagram and a hardware diagram are complementary, not competing explanations.

For this lesson, draw two primary views:

- **View A: software and privilege layers.** Show the running process and services, the controlled boundary, and device interfaces. Add a separate boot inset.
- **View B: physical/logical resource view.** Show CPU registers, caches, memory controller, DRAM, I/O fabric, storage, network interface, and optional GPU. Add a virtual-address mapping inset that is explicitly logical.

Neither drawing claims exact electrical wiring or timing. A third optional inset can show an alternative integrated GPU or VM. Do not use the diagram to infer hidden cache sizes, lane widths, memory channels, controller placement or firmware settings.

### 3.3 Evidence before detail

Use the inventory from lesson 02 as the source of system-specific labels. If it reports 8 logical CPUs, write `8 logical CPUs visible to the current OS` rather than `8 physical cores`. If it reports 16 GiB usable RAM, distinguish that from installed RAM and available RAM. If the GPU memory is shared or unreported, do not draw a dedicated 8 GiB bank just because another system has one.

Use the roadmap's evidence types: OBS (observed), RUN (executed command/result), SUP (supplied), SYN (authored synthetic case), SIM (simulation), CALC (calculation), EST (estimate), EXP (expected), REF (specification), REV (reviewed conclusion). A drawn relationship that represents a general mechanism is a conceptual model; cite your evidence IDs within your own portfolio for any observed system-specific label. A drawing does not itself prove the relationship occurred on the device.

## 4. View A — software architecture and privilege model

### 4.1 Responsibilities of each layer

| Component | Role | What it is not |
|---|---|---|
| Application | Performs the user task; for example, reads and displays text | A physical processor |
| Runtime and libraries | Provide execution and reusable services; for example, CPython interprets Python code and provides file APIs | Necessarily a separate process or an OS kernel |
| Process | Running program context, virtual address space and managed resources | The saved program file |
| Thread | Execution context within a process, scheduled by the OS | A physical CPU core |
| System call | Controlled entry to request kernel functionality | A direct unprivileged hardware command |
| Kernel | Manages scheduling, memory mappings, I/O and access controls | All software installed on the computer |
| Filesystem | Organizes named files and metadata and resolves operations | A synonym for SSD |
| Driver | Software component mediating access to a device or virtual device | The physical device itself |
| Hardware | Executes instructions, stores data and communicates with devices | A software privilege level |

A runtime can make use of libraries within a process. It may also interact with other processes or services. Not every library function causes a system call: adding two values or decoding bytes already in a buffer can happen in user mode. A runtime file API can cause several system calls or satisfy a request from an existing buffer. Never assume a one-to-one correspondence between a Python statement, a syscall and a machine instruction.

### 4.2 Diagram A: running system and boot inset

```text
VIEW A — logical software and privilege view (conceptual)

          User / input / authorized task
                        |
                  [Application]
                        | A1: runtime/library API
      +-----------------v------------------------+
      | User-mode process                        |
      | Python interpreter, libraries, buffers   |
      | Virtual address space; thread(s)         |
      +-----------------+------------------------+
                        | A2: syscall request / return
      ==================|=========================
        USER / KERNEL PRIVILEGE BOUNDARY
      ==================|=========================
      +-----------------v------------------------+
      | OS kernel                                |
      | Scheduler  | virtual memory management   |
      | Filesystem | I/O and access control       |
      | OS-managed page cache (in system RAM)    |
      +-----------------+------------------------+
                        | A3: device operation, if needed
                  [Device driver(s)]
                        | A4: device interface / completion
      +-----------------v------------------------+
      | Hardware resources (see View B)          |
      | CPU, DRAM, storage, NIC, optional GPU    |
      +------------------------------------------+

 A5: CPU executes both user-mode and kernel-mode instructions.
     MMU enforces relevant memory access permissions.
     (A5 is a cross-layer execution/protection relationship.)

 BOOT INSET — separate time sequence, not per-file-read stack
 [Power/reset] -> [Platform firmware] -> [Boot manager/loader]
                   -> [OS kernel initialization]
                   -> [System services/session] -> [Application]
```

**Legend:** vertical arrows show service requests or their logical delegation; the actual return path is in the reverse direction or via an asynchronous completion. The double line marks a privilege boundary. A1–A5 are relationship identifiers, not fixed sequential instruction numbers. The boot arrows show approximate chronological progression. The application box represents the user's program logic, normally executing within the depicted process, not an extra process outside the boundary. Drivers can operate in user mode or kernel mode depending on the OS and device; the drawing shows the common kernel-mediated I/O path, not a universal driver architecture. Kernel and page cache boxes are software abstractions; their code and data occupy physical memory as needed.

### 4.3 The privilege boundary and why it matters

Modern general-purpose operating systems use processor privilege mechanisms to restrict ordinary application code. The OS configures permissions and memory mappings. Hardware enforces relevant access rules, and the OS handles exceptions and system-service requests. A process can request a file read but cannot simply read arbitrary physical RAM or another user's file by choosing an address.

A system call is a controlled transfer into a kernel service. The kernel checks the relevant request and access rights; results may be successful or an error. For example, opening a file can fail if the path does not exist or the caller lacks permission. Reading from a file already opened uses its established access rights and other applicable checks. Exact details depend on the operating system, filesystem and security policy.

User mode is not the same as a normal user account. An administrator's application can still execute in user mode. Conversely, kernel mode is a processor execution privilege, not a username. Neither a diagram nor the existence of permissions proves that every security control is correctly configured.

### 4.4 Boot sequence versus runtime

For a typical UEFI-based PC, firmware performs platform initialization, selects an appropriate boot entry, and loads a compatible boot application or OS loader. The loader and OS perform the next stages of startup, including kernel initialization and launching essential services. The exact steps vary; some firmware loads an OS kernel through an EFI-compatible entry, while other platforms have different boot chains. Some firmware services remain available after startup, and devices may have their own firmware.

Once an application is running, ordinary arithmetic or file reading does not require restarting firmware or the bootloader. Firmware is not a compulsory layer traversed by every syscall. Device firmware can participate in device operation, but that is different from rerunning the platform boot sequence.

Do not enter firmware setup, change Secure Boot, modify the boot order, or restart the machine solely to draw this diagram. The boot inset is a conceptual explanation, not evidence that a particular boot configuration was observed.

## 5. View B — hardware resources and memory hierarchy

### 5.1 What each resource does

| Resource | Typical purpose | Important distinction |
|---|---|---|
| CPU architectural registers | Hold operands, results and execution state | Named by machine instructions; not an L1 cache |
| ALU and other execution units | Perform operations on operands | Compute hardware, not a storage level |
| CPU caches | Retain data/instructions in fast hardware-managed storage | Not the OS filesystem page cache |
| Memory controller | Coordinates transactions with system memory | May be integrated into the processor or SoC |
| System DRAM | Holds active code/data and OS-managed memory pages | Volatile; capacity differs from bandwidth |
| I/O interconnect and controllers | Connect and coordinate peripheral transactions | Not the filesystem or scheduler |
| SSD/HDD | Stores persistent data | Device capacity differs from free filesystem space |
| Network interface (NIC) | Sends and receives network data | Not itself an HTTP service or authorization policy |
| GPU and device memory | Executes suitable parallel workloads; stores device data in applicable architectures | May have dedicated or shared memory; not required for ordinary file reads |

### 5.2 Diagram B: typical discrete-GPU workstation

```text
VIEW B — resource relationships (illustrative, not a board schematic)

 +---------------- CPU / processor package -------------------+
 | [Registers] <---- B1: operands/results ----> [ALU]          |
 |     |  instruction fetch and load/store mechanism          |
 |     v                                                     |
 | [L1 I/D caches] <-> [L2] <-> [Last-level cache, if present] |
 |                  B2: cache access / fills                 |
 |                          |                                |
 |                 [CPU interconnect / fabric]               |
 +----------------------+-------------------+-----------------+
                        |                   |
            [Memory controller]       [I/O root/fabric]
                        | B3                | B4: device I/O
                        v                   +---- [SSD controller] <-> [SSD]
                 [System DRAM]              |
                        ^                   +---- [Network interface] <-> Network
                        |                   |
                        |                   +---- [Discrete GPU] <-> [Device memory]
                        |                                |
                        +---- B5: possible DMA transfers-+
                              via memory/I/O fabric

 Logical mapping inset (not an extra physical memory bank):
 CPU virtual address -> MMU / TLB -> physical address + permissions
                         ^
                  OS-managed page tables
```

**Legend:** bidirectional arrows represent possible exchange of data or requests/completions, not simultaneous transfer or exact wire routes. B1 shows execution operands and results; B2 shows a simplified hierarchy; B3 shows memory-controller transactions; B4 shows example peripheral paths; B5 illustrates a possible host/device transfer over the existing fabric, not a dedicated extra cable. The controller and root/fabric may be on-package, integrated in a system-on-chip, or distributed differently. Actual SSDs can use NVMe/PCIe, SATA or other interfaces. The NIC can be integrated, attached, wireless or virtual. The diagram assumes a discrete GPU with separate device memory; if absent, omit or mark it as hypothetical. Some caches are shared, some private, and some designs do not have the illustrated three levels. Inclusive/exclusive policies and exact cache lookup order are outside this lesson.

The MMU inset describes address translation, not an additional storage tier through which all bytes physically pass. The TLB caches translations, not the application's data. Physical addresses can designate regions other than DRAM, but the simplified memory examples here use normal RAM-backed pages. Device address translation and IOMMU implementation are deferred.

### 5.3 Memory hierarchy as an engineering trade-off

Fast storage close to execution hardware is generally expensive in area and capacity. Larger storage can retain much more information but often takes longer to access. Designers use multiple levels to balance speed, capacity, cost, power and persistence.

```text
  Conceptual proximity to CPU execution (typical)

       Architectural registers        smallest, immediate operands
                   |
          L1 / L2 / other cache       small, fast hardware storage
                   |
             System DRAM              larger, volatile working memory
                   :
          Persistent storage          much larger, usually slower I/O

  : = software/device-managed movement when necessary;
      a CPU cache miss does not automatically access an SSD.
```

The drawing compares typical roles rather than universal speed rankings or measured latencies. GPU memory is a separate branch or shared resource depending on architecture; it is not automatically the next level below system RAM. Network storage is a service reached through I/O, not another mandatory CPU cache.

| Property | Meaning | Question to ask |
|---|---|---|
| Capacity | Quantity of data a resource can hold | Does the working set fit? |
| Latency | Time to complete an operation | How long does one dependent request wait? |
| Bandwidth | Potential or achieved transfer rate, as specified | How many bytes per second can move? |
| Throughput | Completed work per unit time | How many records/tasks finish per second? |
| Persistence | Ability to retain information after loss of power under specified conditions | Is a verified durable copy available? |

A 32 GiB RAM machine does not automatically have twice the bandwidth or half the latency of a 16 GiB machine. An SSD with more free capacity does not necessarily have greater read throughput. A fast cache may reduce some delays without changing total DRAM capacity.

## 6. CPU caches, locality and register execution

### 6.1 How caching works conceptually

A CPU executes an instruction that accesses memory. Hardware checks whether a suitable valid cache line can satisfy the access. If the requested data is available, the access is a **cache hit** at that level; otherwise it is a **cache miss** at that level. A lower cache or DRAM may supply the needed data. Actual microarchitectures can perform translation and cache lookup in overlapping ways; the sequence is a teaching abstraction.

A cache line holds a block of nearby bytes. This helps when a program exhibits:

- **Temporal locality:** it accesses a recently used value again.
- **Spatial locality:** it accesses nearby addresses, such as adjacent elements in an array.

Neither guarantees a hit: competing accesses, cache capacity and mapping policies can evict data. A cache is not a backup. Dirty data can be newer in a cache than in a lower level until the relevant write policy and coherence mechanisms propagate it.

### 6.2 Worked example: simplified cache behavior

Assume an imaginary cache with 64-byte lines, starting empty, and a readable memory region beginning at byte address 0x1000. Assume all accesses are single-byte reads, no competing accesses, no prefetching and enough cache capacity. These are teaching assumptions, not observations about your processor.

| Access | Cache line base | Expected state in the model |
|---|---|---|
| 0x1000 | 0x1000 | Miss; line 0x1000–0x103F becomes resident |
| 0x1001 | 0x1000 | Hit; spatial locality |
| 0x103F | 0x1000 | Hit; spatial locality |
| 0x1040 | 0x1040 | Miss; new line becomes resident |
| 0x1000 | 0x1000 | Hit; temporal locality |

Hit count = 3; access count = 5. Hit fraction = 3 / 5 = 0.60 = 60%. The miss fraction is 2 / 5 = 40%. A cache line size of 64 bytes is a common example, not a requirement for all CPUs. The real cache may behave differently even for the same addresses.

### 6.3 Worked example: mean access time

Purpose: understand why a modest number of slow accesses can increase average waiting time.

Assume 100 independent accesses, 90 completed in 2 ns and 10 completed in 82 ns. The miss-case latency of 82 ns is the **entire** access time, including the initial lookup. Ignore overlap and other delays.

Formula:

```text
Mean latency = (hit_count × hit_latency + miss_count × miss_latency)
               / total_accesses
```

Substitute: `(90 × 2 ns + 10 × 82 ns) / 100 = (180 + 820) ns / 100 = 10 ns`.

Equivalently, if a miss incurs an additional 80 ns after a 2 ns lookup, the mean is `2 ns + 0.10 × 80 ns = 10 ns`. Do not add the lookup twice when the miss latency already includes it.

If 95 accesses hit and 5 miss under the same assumptions, the mean is `(95 × 2 + 5 × 82) / 100 = 6 ns`. This is an illustrative arithmetic comparison, not a measured performance improvement. Real execution time can differ because of overlapping requests, cache levels, instruction dependencies, scheduling and other resources.

### 6.4 Connect to the previous RV32I trace

Recall the previous example: `lw x5,0(x10)` loads 7, `lw x6,4(x10)` loads 5, `add x7,x5,x6` produces 12, and `sw x7,8(x10)` stores 12. The previous paper trace used aligned abstract word addresses and did not specify an operating system or MMU. Do not silently reinterpret its small addresses as valid user-space addresses on your laptop.

To connect that trace to View B, imagine an equivalent valid mapped region in a general-purpose operating system:

1. Instruction fetch obtains the instruction bytes; caches and address translation can participate.
2. The load instructions access their memory operands through the memory access machinery. The values become available in architectural registers.
3. The ADD instruction takes register operands and computes the result. For this abstract trace, no extra data memory access is required by the ADD itself, although instruction fetch and other microarchitectural activity still occur.
4. The store instruction requests an update to the destination memory location. A cache/store buffer can hold the change before lower levels are updated; the instruction's architectural result does not prove persistence to disk.

In the previous trace the PC advances by four bytes per instruction because the example uses ordinary 32-bit RV32I instructions and no branches/exceptions. That is an ISA-model result, not a universal instruction size or a measured cycle count. A modern CPU can implement the ISA using internal registers, pipelines and other structures without changing the architectural behavior required by the instruction sequence.

## 7. Virtual memory and address translation

### 7.1 Why addresses need translation

When a program runs, it needs a way to identify its instructions, variables, stack, libraries and buffers. A virtual address is an address in its virtual address space. A physical address is an address in the physical memory system. On a typical protected, paged system, the processor uses an MMU and OS-established translation information to map the former to the latter.

Virtual memory allows the OS to give processes useful address spaces without requiring each process to occupy a single contiguous region of physical RAM. It also supports protection, controlled sharing and demand allocation. Virtual memory is not simply a portion of the disk used as additional RAM. Swap or a paging file is one possible backing mechanism; many mappings are backed by files, anonymous RAM, or other objects, and some virtual ranges may have no resident page yet.

Consider two processes, A and B. Both may use the same numerical virtual address while mapping to different physical pages. The mapping depends on the address-space context. Conversely, two virtual pages may intentionally map the same physical page to share a library or other permitted data.

### 7.2 Pages, frames and permissions

A **virtual page** is a fixed-size region of virtual address space for a given mapping granularity. A **physical page frame** is a corresponding-sized physical memory region. Page tables record mapping and protection information. A page table entry may indicate a valid mapping, relevant read/write/execute protections or other state used by the OS and hardware.

A TLB caches recently used address translations to avoid repeatedly consulting page-table structures. This is not the same as caching the actual data at that address. A TLB miss can cause a page-table lookup (hardware-managed or software-assisted depending on the architecture); it is not automatically a page fault. A cache miss in the CPU data cache is a different event again.

```text
 Logical translation example (normal RAM-backed memory)

 Process A: virtual page 5, offset 20
                     |
                 [MMU / TLB] <--- OS-established page table
                     |                 page 5 -> frame 12 (read permitted)
                     v
             Physical frame 12, offset 20
                     |
             Memory access machinery -> cache / DRAM as needed

 Process B: virtual page 5, offset 20
                     |
                 [MMU / TLB] <--- different address-space context
                     v
             Physical frame 30, offset 20 (example)
```

The arrows represent translation and a subsequent access, not a mandatory fixed sequence of hardware cycles. Access rights must permit the operation. A processor may check permissions and consult caches in overlapping ways. The numbers are synthetic and do not describe the addresses of real processes.

### 7.3 Worked calculation: page number and offset

Assume a simplified machine using 4 KiB pages, byte addressing, and a valid mapping from virtual page 5 to physical frame 12. Both page/frame numbering schemes start at zero. The access is permitted.

Purpose: demonstrate that a page mapping changes the page base, not the offset within that page.

Let `P` be the page size in bytes, `VA` the virtual byte address, `VPN` the virtual page number, `PFN` the physical frame number, and `offset` the byte position within the page.

```text
P      = 4 × 1024 bytes = 4096 bytes = 0x1000 bytes
VPN    = integer quotient of VA / P
Offset = remainder of VA / P
PA     = PFN × P + Offset
```

Take `VA = 0x5014 = 20,500` (an illustrative numeric address):

1. Divide 20,500 by 4,096: the quotient is 5, remainder 20.
2. `VPN = 5`, and `offset = 20 = 0x14`.
3. Look up the supplied mapping: virtual page 5 maps to frame 12.
4. Frame 12 begins at `12 × 4096 = 49,152 = 0xC000`.
5. Add the unchanged offset: `49,152 + 20 = 49,172 = 0xC014`.

Therefore, under these assumptions, virtual byte address `0x5014` maps to physical byte address `0xC014`. If Process B instead maps virtual page 5 to frame 30, the same address maps to `30 × 4096 + 20 = 122,900 = 0x1E014`.

Check: the offset is less than 4096, and the last three hex digits are `014` in both mapped addresses for this particular power-of-two page size. A 4 KiB page contains 4096 bytes; it is not 4000 bytes.

Real machines use several possible page sizes and additional rules; the actual page-table structures, physical address widths and permissions are architecture-dependent. No real mapping can be inferred from this calculation. Do not inspect physical memory or privileged page-table interfaces for this exercise.

### 7.4 Page faults: an exception, not always a storage read

Suppose an instruction references a virtual address and the processor cannot complete the access under the current translation/protection state. A page-fault exception or corresponding architecture-specific fault can transfer control to the OS. The OS decides how to respond.

| Situation (illustrative) | Possible OS response | Must disk data be read? |
|---|---|---|
| A valid anonymous region needs its first page | Establish a zero-filled page or suitable mapping | No, not inherently |
| A valid file-backed page is already resident in the page cache | Establish the missing process mapping | No, not necessarily |
| A required file-backed page is not resident | Obtain data from the backing filesystem/storage path | May require I/O |
| A valid anonymous page was previously swapped out | Retrieve the page from its backing mechanism | May require I/O; backing can vary |
| A write targets a valid copy-on-write mapping | Create a private writable copy if permitted | Not necessarily |
| Access violates permissions or has no valid mapping | Reject it and report an exception/error to the process as appropriate | No recovery through disk merely because the address is invalid |

For a recoverable fault, the OS can arrange the required mapping or data and let execution continue/retry according to the architecture. Not every fault is recoverable. Operating systems and tools classify faults differently; do not label all faults as major faults or assume every reported fault is a performance problem.

```text
 Memory reference
      |
 translation/protection available and permits access?
      | yes                          | no / fault condition
      v                              v
 cache/DRAM access as needed      OS fault handler
                                    |                 |
                              valid demand         invalid access
                              mapping / data       or permission violation
                                    |                 |
                              resolve if possible  reject / report
                                    |
                              resume or retry as appropriate
```

This is a decision model. It does not depict all architecture-specific fault classes, resource failures or signal behavior. A valid demand request can also fail if resources cannot be obtained.

### 7.5 CPU cache, TLB and OS page cache compared

| Concept | What is retained | Common scope/manager | Example of missing information |
|---|---|---|---|
| CPU data/instruction cache | Copies of memory contents in cache lines | Hardware, per-core or shared depending on design | Access may fetch from another cache or DRAM |
| TLB | Address translations and associated information | Processor translation machinery | Translation lookup or software assistance may be needed |
| OS page cache | Cached file data in memory | OS memory/filesystem subsystem | Normal buffered read may require filesystem I/O |
| Swap or paging backing | Data that can be retrieved as needed | OS and its backing mechanism | A swapped-out page may require retrieval |

A CPU cache hit does not prove that the file is in the OS page cache; the CPU may be accessing unrelated memory. A TLB hit does not imply that the actual data is cached. A page-cache hit does not imply that the bytes are in L1. A page fault may be resolved using data already in RAM.

## 8. Integrated trace: reading a file and executing a program

### 8.1 The task

Assume an authorized learner runs a supplied Python program that reads a three-byte synthetic file, `abc`, and displays its length. The file contains exactly three ASCII bytes with no newline. The computer has a normal general-purpose OS and an accessible local filesystem. This is a CPU-oriented operation; a GPU is not required.

At rest, program files and data may be on persistent storage. At runtime, the interpreter executes as a process with instructions and data in mapped memory. Libraries may already be mapped or loaded on demand. The CPU executes the runtime's native instructions; Python source statements are not directly identical to CPU machine instructions.

### 8.2 Logical sequence of the file read

```text
 Application logic (request: read bytes from a named file)
        | F1: Python file API
 Runtime and I/O library in the process
        | F2: OS service request(s), if needed
 ------------------ privilege boundary ------------------
 Kernel: filesystem name resolution / access / file handle
        | F3: normal buffered file data request
 OS-managed file page cache in RAM
        |                               |
        | cached file data              | data not resident
        |                               v
        |                      filesystem/storage I/O path
        |                               | F4: device request and completion
        |                       driver/controller/SSD
        |                               |
        +<------------------------------+ data returned into memory
        |
        | F5: bytes made available to the caller's buffer
 ------------------ privilege boundary ------------------
 Runtime buffer / bytes object in process virtual memory
        | F6: CPU load / compute / result (translation and caches)
 Output to authorized terminal or other destination
```

The diagram depicts an ordinary buffered read on a conventional OS, illustrated with Linux-style page-cache terminology. Other systems have similar but differently organized file caching mechanisms. Not every file or I/O mode follows the exact route; some operations bypass the page cache, and files can be on remote or memory-backed filesystems. The application-level API may also satisfy a request from an existing user-space buffer without a new syscall. The number of physical copies and exact interrupt/DMA behavior are implementation-specific.

### 8.3 Explain each arrow

| Arrow | Meaning | Evidence needed to claim it happened |
|---|---|---|
| F1 | Program requests bytes using its file API | Supplied source or an observed run of the known program |
| F2 | Runtime requests OS file services when required | Authorized tracing evidence for exact calls, not merely the printed result |
| F3 | Filesystem retrieves requested data using its normal caching path | OS and I/O-mode knowledge; specific cache-hit claim needs additional evidence |
| F4 | Storage controller/device services an I/O request if necessary | Scoped device I/O evidence linked to this request |
| F5 | Data becomes available to the calling process | Correct program output supports the functional result, not exact copy count |
| F6 | Runtime executes instructions to compute the length and output | Successful execution supports functional behavior; register/cache-specific claims require additional evidence |

At this stage you do not need to collect privileged traces. Use the right confidence level: describe F1–F6 as an architecture model with conditional paths. Record which aspects were directly observed and which were inferred from the supplied program and general architecture.

### 8.4 Cached versus uncached file data

Imagine the file has already been read and its contents are retained in the OS's file cache. A later buffered request can obtain the data from RAM without reading the physical SSD for those contents. Metadata lookups, other application activity, and unrelated device I/O may still occur. Conversely, if the required file data is absent from the cache, the filesystem may request it from storage; a device's own cache, remote backend or other intermediary can affect the actual source of the bytes.

A second read is not proof of a cache hit merely because it returns the same data or takes less time. To establish a cache hit for a particular operation, you would need appropriate scoped instrumentation and a controlled comparison. Do not flush system caches, reboot, or run repeated load tests to manufacture an observation. Those actions are unnecessary for this learning objective.

### 8.5 Optional small functional demonstration

**Safety:** optional, not an additional mandatory live gate for lesson 04. Run only on your authorized machine in a new private folder, with an existing trusted Python interpreter verified during previous learning. No installation, elevated privileges, network access, or monitoring tools are necessary. If the interpreter is unavailable or folder creation is not permitted, perform the trace on paper and label it conceptual; do not claim actual execution.

1. Using an existing editor or file manager, create a new disposable folder under your approved workspace. Do not reuse an existing folder or follow a symlink. Create a new file named `sample.txt` containing exactly `abc`. Do not serve the directory over a network.
2. Save the following supplied program as a new file, `read-sample.py`, in that same folder. It only reads the named file and prints a byte count and comparison. You are not required to write Python independently.

```python
with open("sample.txt", "rb") as file:
    data = file.read()
print("Byte count:", len(data))
print("Exact match:", data == b"abc")
```

3. Open a terminal in the new folder. Confirm the current location with `pwd` on Linux/macOS or `Get-Location` in Windows PowerShell. Use the actual trusted interpreter name/path, not an unverified executable. Typical examples (choose one, and execute separately):

```sh
python3 read-sample.py
echo $?
```

```powershell
python read-sample.py
$LASTEXITCODE
```

Capture the status immediately after the native program. If you already use an approved virtual environment, the explicit interpreter path from your previous setup may be preferable. Do not change PATH, permissions, execution policy or system settings to make a command work.

4. Expected output for the exact three-byte fixture:

```text
Byte count: 3
Exact match: True
```

Expected exit status is 0. This program reports a failed comparison as `False` but does not automatically return a nonzero status for that comparison. Therefore status 0 alone is not sufficient. If an editor adds a newline, BOM or other bytes, the count or comparison may differ; report the actual result and verify the synthetic input. A missing file should produce an error rather than the expected successful output. Do not try to read a real private file to investigate it.

5. Draw F1–F6 for your run and identify what the output supports. Do not claim the exact cache level, physical address, disk I/O, GPU activity or syscall count from this output. Keep the optional exercise evidence in your private workspace. Close the program and terminals normally. Retain only the synthetic artifacts needed for review; if cleanup is required, use the file manager after confirming the exact new files, never recursive deletion.

The example intentionally does not measure time, use a GPU, or inspect another process. Its role is to connect a functional result to a conceptual system model. The later file-integrity and workspace lessons require separate execution evidence under their own acceptance rules.

## 9. Alternative architectures: GPU, virtual machine and container

### 9.1 Discrete GPU path

A discrete GPU commonly has its own device memory and communicates with the host through an interconnect. The CPU runs the host application and its compute library. That software may ask the GPU runtime/driver to allocate device resources, move data and submit work. The GPU executes suitable operations on device data; a result may remain on the device or be returned to host memory when needed.

```text
 Optional accelerator path — explicit-copy example

 Host CPU/runtime: prepare input
                 |
           Host DRAM buffer
                 | G1: authorized host/device transfer
         CPU/GPU interconnect and driver-managed operation
                 v
           Device memory <----> GPU execution units
                 | G2: result transfer if host needs it
                 v
           Host DRAM buffer -> CPU/runtime -> output
```

The interconnect carries transactions; the CPU does not necessarily copy every byte using individual load/store instructions. Direct memory access (DMA) can allow a device or transfer engine to move data under the appropriate configuration and access rules. The runtime and driver manage the operation and synchronization; the exact mechanism depends on hardware and APIs. Never assume all discrete systems use the same transfer mechanism or that all data must be explicitly copied. Unified/managed memory, mapped memory and other arrangements can change the logical programming model and physical placement.

Do not draw this branch as compulsory for the simple Python file-read example. If no compatible GPU workload was submitted, no such GPU compute transfer is established by the program output.

### 9.2 Integrated GPU/shared-memory alternative

```text
 Shared-memory example (conceptual SoC)

    CPU cores/caches       GPU cores/caches
           |                      |
           +------ SoC fabric ----+
                       |
                Memory controller
                       |
                  Shared DRAM

       CPU and GPU access eligible shared resources
       subject to runtime, mapping and synchronization rules.
```

An integrated GPU can share physical memory with the CPU. A unified physical memory architecture may avoid some copies between separate memory banks, but it does not remove all costs: cache coherence, contention, memory bandwidth, synchronization and API-specific resource handling still matter. Some integrated designs reserve regions of memory; some expose dynamically shared memory; not every SoC has the same organization.

For the roadmap's synthetic profile S1 (8 visible logical CPUs, 16 GiB usable system RAM, integrated GPU, no separately reported VRAM), label the GPU's memory as shared/not separately reported. Do not add a reported shared-memory allowance to the 16 GiB as if it were extra installed physical RAM. Do not invent cache sizes or topology.

Distinguish physical unified memory from a runtime feature that presents a unified address space or manages memory placement. The same term may appear in different vendor documents with different scope. A programming abstraction alone does not prove a single physical memory pool.

### 9.3 Worked calculation: transfer time and compute time

Purpose: see why an accelerator with fast computation may not improve end-to-end latency if input/output movement is expensive.

Assume a hypothetical discrete-device workload transfers 240 MB of input to the GPU and 60 MB of output back. Assume both transfer directions achieve 6 GB/s of payload bandwidth, use decimal units, and run sequentially with 20 ms of device compute time. Ignore setup, queuing and any CPU preprocessing. These are synthetic achieved-rate assumptions, not hardware specifications.

Let `D` be data size in bytes, `B` achieved transfer bandwidth in bytes/s, and `T = D / B` transfer time in seconds.

- Input time: `240 × 10^6 / (6 × 10^9) = 0.040 s = 40 ms`.
- Output time: `60 × 10^6 / (6 × 10^9) = 0.010 s = 10 ms`.
- Sequential total: `40 + 20 + 10 = 70 ms`.
- If a hypothetical CPU-only implementation completes the same task in 60 ms, this GPU route is slower under these assumptions even though device compute takes just 20 ms.

Do not compare the 20 ms GPU compute time alone with the 60 ms CPU total. Compare equivalent workload, correctness, and timing boundaries. Real systems can overlap transfers and computation or avoid some transfers, but doing so is not assumed in this arithmetic. Bandwidth is not the same as computation throughput, and published peak bandwidth is not guaranteed achieved payload bandwidth.

### 9.4 VM and container views

```text
 Virtual machine (conceptual)            Linux container (conceptual)

 Guest application/runtime              Containerized application/runtime
             |                                        |
 Guest OS kernel                        Relevant host Linux kernel
             |                                        |
 Virtual CPU/memory/devices                         Host resources
             |                                        |
 Hypervisor / virtualization layer      (limits and isolation may apply)
             |
 Physical host resources
```

A VM commonly has a guest OS kernel and virtual resources; the virtualization layer maps those resources to underlying hardware. A Linux container generally shares the relevant host Linux kernel while isolating selected resources and applying controls. On Windows/macOS, Linux containers may run inside a Linux VM, so the relevant shared kernel is not necessarily the desktop's native kernel.

A guest may see a virtual SSD, a virtual NIC or no visible physical GPU. A container may expose processor counts or memory information that do not directly represent its usable quota. Therefore the resource view must explicitly label scope. Draw only the layer that your evidence supports. Do not enter another VM, create a new container, provision cloud instances or modify limits for this exercise.

## 10. Engineering reasoning and common mistakes

### 10.1 From architecture to diagnostic questions

The diagram becomes useful when a symptom appears. It provides possible mechanisms and questions, not an automatic diagnosis.

| Symptom (hypothetical) | Plausible explanation | Discriminating evidence needed |
|---|---|---|
| Repeated file read appears faster | File data or metadata cached; other load changed | Matched workload and appropriately scoped file/device activity |
| Application uses more RAM | Larger working set, more buffers, shared mappings, other processes | Per-process and system memory definitions, allocation/pressure evidence |
| Slow operations while CPU busy is low | Storage wait, network dependency, single-thread limit, quota or scheduling | Per-resource and per-thread observations over same interval |
| GPU utilization low | Host preprocessing, transfer delay, insufficient submitted work, wrong measurement scope | Timeline of host/device work and data movement |
| Application exits after invalid memory access | Invalid pointer/mapping, permission issue or another software error | Appropriate authorized application error evidence |
| Host and guest report different memory | Virtual allocation, quota or accounting difference | Separate host/guest scope and definitions |

This table offers hypotheses. It does not tell you to run advanced profiling or to change the operating system. Later lessons introduce resource interpretation and safe incident analysis.

### 10.2 Trade-offs

- Larger caches can improve locality-dependent workloads but occupy hardware area and consume power; they do not make every operation faster.
- More RAM can reduce pressure for memory-constrained workloads, but cannot automatically fix arithmetic throughput, storage latency or an external network bottleneck.
- Persistent storage provides durability-oriented capacity, but application buffers and write caching can delay persistence. A completed CPU store is not proof of a durable file write.
- Virtual address translation supports protection and flexible mappings but can incur translation overhead. Larger mappings can change that overhead and have allocation trade-offs; configuration tuning is deferred.
- A discrete GPU may provide valuable parallel compute and dedicated memory, but requires compatible hardware/software and can incur transfer overhead. Shared memory avoids some separate-bank copies but shares resources and does not guarantee performance.
- Virtualization and containers improve isolation or flexibility but can add resource and visibility constraints. They do not replace correct authorization or guarantee security.

### 10.3 Misconception correction table

| Incorrect statement | Corrected reasoning |
|---|---|
| The OS is a physical layer between CPU and RAM. | The OS is software executed by processors; memory controllers and interconnects are hardware. |
| The runtime is always a separate process. | It often runs within the application process; external services are possible but must not be assumed. |
| Firmware runs from the beginning on every file read. | Platform boot and ordinary runtime I/O are different sequences. Device firmware can still participate in operation. |
| Every CPU cache miss goes to disk. | It may hit another cache or DRAM; storage backing is a separate OS/I/O issue. |
| A TLB miss is the same as a page fault. | A missing cached translation can be resolved by a valid page-table lookup. |
| A page fault always means data is read from SSD. | Some are resolved using zero-filled or already-resident memory, and invalid accesses may be rejected. |
| A virtual page is a location on the SSD. | It is an address-space region; backing and residency vary. |
| All L3 caches are private to individual cores. | Cache levels and sharing depend on microarchitecture. |
| System RAM and shared GPU memory can always be added. | A shared-memory allowance may refer to the same physical pool. |
| Seeing a GPU in inventory proves Python used it. | Hardware availability differs from actual workload execution. |
| A drawing with exact PCIe lane count looks more professional. | Unsupported precision makes a diagram less reliable. Mark the unknown. |
| A correct printout proves the exact physical data path. | It supports the observed functional output, not hidden cache/transfer behavior. |

### 10.4 Real-world engineering applications

A backend engineer uses logical service diagrams to explain where file and network operations cross security boundaries. A data engineer traces dataset bytes through disk, RAM and processing to reason about resource needs. An SRE correlates observed delays with the relevant hardware and software layers before selecting a diagnostic check. An AI engineer must distinguish host memory, device memory, data loading and accelerator compute when estimating a workload. These applications motivate the model; production profiling, NUMA optimization, kernel engineering and model deployment are not requirements of this lesson.

## 11. Guided practical investigation — draw your own two-view system model

**Purpose:** integrate inventory and instruction tracing into a defensible architecture model. **Tools:** paper or an existing text/diagram editor, your redacted lesson 02 inventory, lesson 03 trace, calculator if needed. No new application installation, admin access, live network requests, chassis access or system changes. You may complete the drawings offline. The optional demonstration in Section 8 is separate from the mandatory drawing exercise.

### Step 1 — Establish context

Open the charter from lesson 01. Identify the authorized environment using a neutral alias, such as `LAB-A`. Record whether it is a physical host, guest VM, container or unknown. If actual inventory is unavailable, use synthetic profile S1 and mark SUP; do not mix it with observations.

### Step 2 — Create a resource annotation sheet

| Resource | Value / scope | Evidence ID or model assumption | Unknown / limitation |
|---|---|---|---|
| CPU | ___ logical processors; architecture ___ | ___ | Physical core count/cache topology if unknown |
| RAM | ___ usable; ___ available if observed | ___ | Installed capacity if not verified |
| Storage | ___ volume capacity / free space | ___ | Physical media or interconnect if unknown |
| GPU | discrete / shared / absent / unknown | ___ | Dedicated memory and compatibility if not verified |
| NIC | present / virtual / unknown | ___ | Exact connectivity/adapter topology if unknown |
| OS/environment | ___; host/guest/container | ___ | Underlying host resources if not observed |

For S1, use the values specified in lesson 02: 8 logical CPUs, 16 GiB usable RAM, 512 GB marketed SSD, volume capacity 450 GiB, 180 GiB available, integrated GPU with no separately reported VRAM. Do not infer NIC model or physical CPU topology. Any extra values must be explicitly synthetic assumptions, not measurements.

### Step 3 — Draw View A independently

Without copying Diagram A verbatim, place application/runtime and process context above the privilege boundary. Add scheduler, virtual memory, filesystem, I/O and access control responsibilities below it. Show the driver interface and hardware resources. Add a separate boot inset.

Label the arrows as service request, response, execution or boot progression. Include a note that the CPU executes both ordinary application instructions and kernel instructions. Show the page cache as OS-managed data in RAM, not a hardware device.

### Step 4 — Draw View B independently

Draw CPU register/ALU relationships, cache hierarchy, memory controller and DRAM, I/O fabric, SSD/storage controller, NIC and appropriate GPU branch. Use a generic topology if the exact hardware is unknown; annotate unknown cache levels or controller placement. Add an inset for virtual-to-physical translation and permissions. If using S1, use shared memory rather than a fabricated dedicated VRAM bank.

### Step 5 — Annotate at least five numbered relationships

The roadmap requires five numbered arrows; provide at least five meaningful identifiers across the two views, and more if needed to make each relationship understandable. Suggested minimum coverage:

| ID | Explain the relationship in your own words |
|---|---|
| D1 | Application/runtime invokes a service; not necessarily a syscall for every function. |
| D2 | Controlled user/kernel transition and relevant authorization. |
| D3 | Virtual address mapping and access permission. |
| D4 | CPU register operation and cache/DRAM relationship. |
| D5 | File-backed data path through filesystem, page cache and conditional storage I/O. |
| D6 | Optional GPU path or shared-memory alternative. |
| D7 | NIC/device interface and distinction between physical connectivity and application service. |

You may use different numbering, but each arrow must have a clear meaning and connect correctly identified components. Include a legend and distinguish logical, physical, conditional and temporal arrows.

### Step 6 — Trace three operations

1. **File read:** follow a known file from application to runtime, kernel/filesystem and memory. Draw separate cached and uncached branches. State when storage access might be needed and why you cannot prove the actual branch without suitable evidence.
2. **Register operation:** reuse your own lesson 03 trace to explain loads, ADD, store, and architectural versus implementation behavior. Explain why a CPU store is not necessarily persistent.
3. **Optional accelerator path:** show data movement from host memory to device memory in a discrete model, or access to an eligible shared allocation in an integrated model. State the conditions for a compatible workload and why the ordinary file read does not establish GPU use.

Explain one cache hit and one page fault that does not require disk I/O. Include one platform-dependent difference and at least one unknown resource detail. If you have no observed GPU, draw the discrete alternative as SYN and do not claim it belongs to the real machine.

### Step 7 — Check consistency and prepare evidence

Compare resource labels with lesson 02, and register/PC effects with lesson 03. Cross out unsupported hardware-specific assumptions. Ensure the boot inset is not part of the runtime request path. Explain every numbered relationship aloud.

If you executed the optional fixture, record its actual output and status, not the expected values copied from the lesson. If you did not, label the path conceptual. Preserve a separate sanitized copy of the drawings and evidence register; avoid identifying hostnames, usernames, serials, network identifiers and private paths. Do not publish your full inventory.

### Example review of a faulty draft

A hypothetical learner drew `Python -> firmware -> GPU -> SSD -> CPU` and labeled the system `8 physical cores, 24 GiB RAM` after reading S1. The errors are: firmware is placed in the ordinary runtime path; GPU is made compulsory; SSD is drawn as a CPU instruction-execution unit; visible logical CPUs are renamed physical cores; and an unreported/shared GPU capacity appears to have been added to RAM. Correct the logical service view, redraw the resource view and retain only the supported inventory labels. This is a synthetic example, not a learner result.

## 12. Independent problem-solving

Attempt all tasks before viewing Section 13. Use fresh drawings; avoid tracing the worked diagram line-for-line. These exercises are formative and do not replace the final stage assessments.

### Exercise A — Two independent diagrams

Synthetic environment: a guest Linux VM reports 4 logical CPUs, 8 GiB usable memory and a 100 GiB virtual volume. It has a virtual NIC and no exposed GPU. The physical host details are unknown.

Draw the guest's logical software/privilege model and resource model, with a virtualization boundary. Show the boot inset, file read, address translation, register/cache/DRAM concept and the virtual NIC. Label the CPU/cache/DRAM machinery as a conceptual execution mechanism where underlying topology is unknown. Mark host resource details as unknown and explain why the guest inventory cannot establish physical host resources. Then state how a Linux container inside that guest would change the software model.

### Exercise B — Address translation and permissions

Assume 4 KiB pages and permitted reads. A virtual address is `0x712C`. The supplied mapping is virtual page 7 to physical frame 21.

1. Convert the address to a page number and offset in decimal and hexadecimal.
2. Calculate the physical address in both forms.
3. Explain what happens if a second process maps page 7 to frame 10 instead.
4. Explain why the mapping alone is insufficient to authorize a write, and why a TLB miss need not be a page fault.

### Exercise C — Cache behavior and interpretation

Use an empty conceptual cache with 32-byte lines, sufficient capacity, no competing accesses or prefetching. Process these single-byte addresses in order: `0x2000`, `0x201F`, `0x2020`, `0x2001`, `0x203F`. Identify line bases, hit/miss sequence and hit fraction.

For a different synthetic workload, suppose 80 out of 100 accesses take 3 ns and 20 take 53 ns in total. Compute the mean. Explain why this cannot establish the actual execution time of a program.

### Exercise D — File read and diagnosis

A program reads the same small file twice and returns the correct bytes each time. A second read is reported as faster, but no scoped disk or cache measurements were collected. Draw the possible file-read path for each call and give at least two plausible explanations. Identify what additional evidence would distinguish them. Explain one legitimate page fault that does not read a disk and one invalid access that cannot simply be corrected by loading data.

Do not execute a cache flush or change settings to solve the question.

### Exercise E — Accelerator trade-offs

Synthetic workload: 150 MB input, 50 MB output, 5 GB/s achieved transfer bandwidth in both directions, 12 ms device compute. Sequential operations, decimal units, no other overhead. Calculate input, output and total time. Compare against a CPU-only total of 45 ms. Redraw for a shared-memory device and explain why the original transfer formula may no longer describe the physical path. State two missing pieces of evidence needed to recommend either design for a real workload.

## 13. Practice answer guide — read after attempting the exercises

### A — Diagram review

The guest application and runtime execute in a guest process; guest system calls reach the guest kernel. The guest kernel sees virtual devices and manages guest mappings. The hypervisor/virtualization layer connects guest resources to physical resources through its own implementation. A guest physical address is not necessarily a machine physical address; nested translation details are deferred. Virtual storage is not proof of an independent physical SSD. The guest's 4 visible logical CPUs are not proof of four exclusive host cores. Mark actual host cache topology, installed RAM, storage layout and GPU availability as unknown. A Linux container in the guest generally shares that guest Linux kernel and is not another complete guest OS by default. Quotas can restrict capacity. The boot sequence of the guest may involve virtual firmware, a loader and guest kernel; do not infer the host boot chain.

### B — Calculation

`0x712C = 28,972`. Page number = 7 (`0x7`); offset = `0x12C = 300`. Frame 21 begins at `21 × 4096 = 86,016 = 0x15000`. Physical address = `86,016 + 300 = 86,316 = 0x1512C`. Frame 10 would yield `40,960 + 300 = 41,260 = 0xA12C`. Write permissions require relevant access rights in addition to a mapping. A TLB miss may be satisfied by a valid page-table lookup.

### C — Calculation

32 bytes = `0x20`. Line bases in order: `0x2000`, `0x2000`, `0x2020`, `0x2000`, `0x2020`. Outcomes: miss, hit, miss, hit, hit. Hit fraction = 3/5 = 60%. Mean latency = `(80 × 3 + 20 × 53) / 100 = (240 + 1060) / 100 = 13 ns`. Real program time includes compute, memory-level overlap, OS scheduling and other effects; the hypothetical mean is not a benchmark.

### D — Reasoning

The first read may be served by the OS page cache or storage depending on residency; the second may be served from cached file data or an existing runtime buffer, or may still involve I/O. Other causes include scheduling differences or device-side caching. A faster reported time does not isolate a mechanism. Appropriate matched timing and scoped cache/device evidence would help; no privileged action is required for the reasoning exercise. A valid first access to anonymous zero-filled memory can be resolved without reading disk. An access to a forbidden address can be rejected rather than resolved by storage retrieval. Distinguish these from a file-backed nonresident page that may need I/O.

### E — Calculation

Input `150 MB / 5 GB/s = 0.030 s = 30 ms`; output `50 MB / 5 GB/s = 0.010 s = 10 ms`. Total = `30 + 12 + 10 = 52 ms`, which exceeds the hypothetical 45 ms CPU total by 7 ms under the stated assumptions. A shared-memory system may allow both processors to access eligible allocations without explicit copies across separate device memory banks, but still incurs access and synchronization costs. Actual compatibility, correctness, workload timing, resource pressure, and measured data movement are needed before making a recommendation. Do not assume the new design has zero overhead.

## 14. Documentation, mastery and remediation

### 14.1 Required deliverables

Prepare these as evidence artifacts in your separate private workspace. The artifact labels below are suggestions for organizing evidence, not additions to the official module tree.

| Deliverable | Minimum contents |
|---|---|
| D-A software diagram | Application/runtime, process, privilege boundary, kernel responsibilities, driver/hardware interface, separate boot inset |
| D-B resource diagram | Registers/ALU, caches, DRAM/controller, storage, NIC, applicable GPU branch, translation inset |
| D-L legend and relationship list | At least five numbered arrows, their meanings and conditional paths |
| D-T operation traces | File read including cache/uncached paths, register operation, optional GPU data flow |
| D-I inventory and assumptions | Reference to lesson 02 evidence or SUP profile, scope, unknowns and platform difference |
| D-C calculation worksheet | Page translation, cache example and transfer-time example with units and assumptions |
| D-R independent review | Independent exercise results, corrections, limitations and readiness decision |
| Optional D-O | Actual functional demonstration output and exit status if executed; otherwise omit or mark pending |

Use this evidence record format:

| Evidence ID | Type | Scope / date | Description and input | Result | Interpretation | Limitation / redaction | Linked requirement |
|---|---|---|---|---|---|---|---|
| E-___ | OBS/RUN/SUP/SYN/CALC/EXP/etc. | host/guest, time | ___ | ___ | ___ | ___ | D-___ |

A diagram can incorporate OBS and REF facts alongside general conceptual relationships and SYN assumptions. Make those distinctions visible. A CALC worksheet demonstrates arithmetic; it is not an observed physical mapping. A functional RUN record does not prove unseen device operations.

### 14.2 Mastery check — independent explanation

Close the lesson and redraw both diagrams on blank paper or in an approved editor. Explain:

1. What executes the runtime and OS code, and what the user/kernel boundary controls.
2. What firmware does before startup and why boot is separate from a normal file read.
3. How a virtual address, page table, TLB and physical memory relate; why a page fault need not cause disk I/O.
4. How the page cache differs from CPU cache; when a file read may avoid the SSD.
5. Where register operands and results reside in the abstract load/add/store trace.
6. How the optional discrete GPU transfer works and how the shared-memory model differs.
7. Why more RAM or a larger GPU does not automatically fix every bottleneck.
8. Which details were observed, supplied or assumed, and what remains unknown.

### 14.3 Formative completion criteria

These are lesson-level operationalizations of the roadmap's mastery check, not additional official Stage 0 scoring thresholds. Mark each row `demonstrated`, `needs revision`, or `pending evidence`. Do not declare mastery while a required row remains unresolved.

| Criterion | Demonstrated when… | Remediation if not met |
|---|---|---|
| Software/privilege diagram | Roles and controlled boundary correct; boot separate | Revisit Modules 07, 08, 12, 14; redraw View A |
| Physical/logical resource diagram | All relevant components and interconnects shown without unsupported topology | Revisit Modules 01, 04–07, 16; redraw View B |
| Address translation | Fresh mapping/offset calculation and TLB/page-fault distinction correct | Revisit Modules 02 and 09; calculate new mapping |
| File-read path | Cached/uncached branches correct; OS page cache distinguished from CPU cache | Revisit Modules 05, 06, 10, 12; redraw conditional trace |
| Register operation | Correct data and PC state interpretation; no persistence claim from store | Repeat lesson 03 with fresh operands |
| GPU alternative | Dedicated versus shared memory and optional transfer correctly explained | Revisit Modules 15–16; compare diagrams |
| Mathematical reasoning | Formulas, units, assumptions and results explained independently | Review unit conversions and redo fresh examples |
| Evidence integrity | Scope, at least one unknown, evidence labels and redaction present | Revisit lessons 01–02; correct inventory labels |
| Independent defense | At least five arrows explained and a new scenario reasoned through without copying | Repeat Exercise A with a different environment |

For a fresh retest, change virtual page/frame numbers, cache line size, transfer sizes and environment profile; do not merely memorize the supplied answers. If you cannot obtain live hardware details, the supplied-data route is valid for diagram and conceptual reasoning objectives. It is not proof of actual hardware inspection, GPU execution or other mandatory practical skills assessed elsewhere.

Record your actual learning status after completing the work. Review and approval of the educational file do not imply that you have passed the lesson, any capstone project, or the final assessments.

## 15. Connection to the remaining capstone

The diagrams and reasoning from this lesson become reusable artifacts in the later capstone:

- `05-file-integrity-terminal-and-process-investigation.md` — apply the file and process layers to actual authorized observations and verify integrity and restoration.
- `06-network-request-and-security-boundary-trace.md` — extend the NIC and process/security boundaries into a network service trace.
- `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` — use the component model to interpret scoped resource signals.
- `08-incident-diagnosis-and-recovery-report.md` — evaluate competing mechanisms and verify safe remediation.
- `09-reproducible-python-workspace-verification.md` — verify interpreter and runtime behavior rather than assume it.
- `10-capstone-evidence-portfolio-and-technical-review.md` — preserve diagrams, evidence links and limitations.
- `Projects/01-end-to-end-computer-system-investigation.md` — independently build and defend integrated architecture evidence.
- `Projects/03-ai-workstation-capacity-planning-case-study.md` — use hardware/resource relationships to reason about capacity and transfer assumptions.

The final knowledge and practical assessments will test transfer to fresh tasks. The immediate next stage is `02-Linux_Fundamentals/`, not independent Python programming. Keep the foundational architectural model and evidence discipline for the next stage, and defer advanced hardware design, kernel internals, GPU programming, cache optimization and production capacity planning until their designated curriculum sections.

**Next file:** `05-file-integrity-terminal-and-process-investigation.md`.
