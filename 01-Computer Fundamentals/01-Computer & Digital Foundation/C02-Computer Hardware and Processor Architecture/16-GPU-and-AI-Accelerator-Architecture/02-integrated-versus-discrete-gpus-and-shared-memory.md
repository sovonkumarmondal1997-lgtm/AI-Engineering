# Lesson 02 — Integrated versus Discrete GPUs and Shared Memory

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**File:** `02-integrated-versus-discrete-gpus-and-shared-memory.md`  
**Suggested study time:** 90–120 minutes, plus remediation if needed.  
**Required tools:** Paper or an existing plain-text editor and calculator. An authorized existing computer is optional. No GPU purchase, programming, cloud account, or software installation is required.

## 1. Purpose, learning objectives and prerequisites

In lesson 01, you learned that a CPU and GPU have different design priorities and that accelerated execution is not necessarily faster after including data movement. This lesson explains **where the data actually lives** when those processors cooperate. Two machines may both contain a GPU yet have very different memory capacity, bandwidth, transfer behavior and software constraints.

Imagine that a CPU prepares an image and a GPU performs calculations on its pixels. Before the GPU can compute anything, it needs access to the numbers. Does it read the same physical memory as the CPU, or must the numbers be transferred to a second memory pool? Where will the result be stored? Can both processors use the memory at once? The answers depend on the hardware topology and software memory model.

By the end, you should be able to:

- Define integrated GPU (iGPU), discrete GPU (dGPU), system-on-chip (SoC), host memory and device-local memory.
- Draw the physical memory arrangements of a typical shared-DRAM iGPU and separate-memory dGPU system, including controllers and interconnects.
- Explain how a driver, operating system and hardware establish allocations and access permissions.
- Distinguish physical memory, virtual addressing, managed memory, coherence, synchronization and migration at a conceptual level.
- Explain how shared capacity and bandwidth can create contention, and why separate VRAM can improve some workloads without guaranteeing better performance.
- Calculate conservative shared and separate memory budgets and identify potential workload admission failures.
- Interpret a public hardware specification or optional existing read-only device report without confusing reported limits with actual usable memory.
- Make a conditional architectural decision for local AI, cloud inference, video processing or an edge workload without claiming that hardware specifications prove runtime compatibility or measured performance.

### 1.1 Prerequisite recall

| Earlier topic | Knowledge to bring into this lesson |
|---|---|
| Module 01 — computer systems and digital literacy | CPU, GPU, RAM, storage, hardware/software roles |
| Module 02 — numerical representation | Bytes, GB and GiB, simple subtraction and ratios |
| Module 05 — memory hierarchy | DRAM, caches, locality, memory capacity, latency and bandwidth |
| Module 07 — motherboard and device interfaces | SoCs, memory controllers, buses, PCIe and connected devices |
| Lesson 01 of this module | Workload placement, CPU/GPU cooperation, throughput and transfer overhead |

Recall OS memory management if you have already studied it. You do not need to understand page tables in detail, write GPU code, or know machine learning mathematics.

### 1.2 Readiness diagnostic

Answer before reading further. If uncertain, revisit the indicated prerequisite.

| Question | Expected short answer |
|---|---|
| Is RAM the same as an SSD? | No. RAM is working memory; an SSD is persistent storage. |
| What does a memory controller do? | Coordinates access to physical memory devices. |
| What is PCIe used for? | Communication between components, including host and attached devices. |
| Does 8 GB/s mean a device holds 8 GB? | No; it is a transfer rate, not capacity. |
| Can a GPU always speed up a small task? | No; setup and transfers may outweigh compute benefits. |
| How many bytes are in 1 GiB? | 1,073,741,824 bytes. |

## 2. Fundamental concepts: processor, package and memory

### 2.1 What a GPU is — and what integration means

A GPU is a processor designed to execute many suitable computations in parallel. A GPU can process graphics, video and supported general-purpose numerical operations. Whether it can accelerate a particular AI application depends on its instruction capabilities, memory resources and supported software.

The terms **integrated** and **discrete** describe how a GPU is incorporated into the computer. They do not, on their own, describe a universal execution model, memory bandwidth, numerical capability, performance ranking or software ecosystem.

An **integrated GPU (iGPU)** is incorporated into a processor or system-on-chip design, rather than operating as a separate conventional graphics processor attached to the host. A common arrangement combines CPU cores, GPU execution hardware and controllers in a closely integrated package and uses shared physical system memory.

A **discrete GPU (dGPU)** is a separate graphics or compute processor in relation to the host CPU. A common arrangement has a dedicated GPU memory pool and communicates with the host through PCI Express (PCIe) or another system interconnect. A dGPU may be a desktop add-in card, a soldered laptop component or a data-center accelerator module. A removable card is not a requirement for being discrete.

A **system-on-chip (SoC)** integrates multiple functional components of a computer system, such as CPU cores, a GPU, memory controllers, I/O and sometimes specialized accelerators. Modern designs may integrate functionality using multiple dies and advanced packaging. Do not infer a literal single silicon die solely from a product's marketing label.

An **accelerated processing unit (APU)** is terminology used by AMD for certain designs combining CPU and GPU processing capabilities. It is not a synonym for every iGPU, nor a guarantee that every product has the same memory arrangement.

### 2.2 Vocabulary for memory architecture

| Term | Meaning at this stage |
|---|---|
| DRAM | Dynamic random-access memory technology used for working memory in many systems. |
| System RAM / host memory | Physical working memory available to the host computing system, subject to reservations and access rules. |
| Device-local memory | Memory attached to or local to an accelerator through its memory subsystem. |
| VRAM | Common term for graphics/device memory; check whether the context means physical dedicated memory or an OS reporting label. |
| Memory pool | A collection of memory capacity being considered together for a particular allocation or planning purpose. |
| Memory controller | Hardware that coordinates requests and commands to the memory devices. |
| Interconnect | Communication path carrying requests or data between hardware components. |
| Allocation | A request for a region of memory for use by software or a device. |
| Buffer | A region of memory used to hold data such as input, intermediate results or output. |
| Contention | Competition for a finite resource, such as capacity, memory bandwidth or an interconnect. |

VRAM is not persistent storage. Like system DRAM, ordinary GPU device DRAM is volatile. A model stored on an SSD still needs a supported working-memory representation before the processor can operate on it.

### 2.3 Three separate questions

When inspecting a GPU, always ask three distinct questions:

1. **Physical topology:** Which processors are connected to which physical memory pools?
2. **Software accessibility:** Which allocations can each processor address and access under the actual OS, driver, runtime and permissions?
3. **Workload suitability:** Does the complete workload fit, and can the supported execution path meet latency, throughput, quality, cost and power objectives?

Knowing the first answer is essential but does not automatically establish the other two.

## 3. Integrated GPU architecture and shared physical memory

### 3.1 A typical shared-DRAM design

The following is a simplified conceptual arrangement for a computer with integrated graphics. It is not a literal chip floorplan or a universal SoC layout.

```text
       INTEGRATED PROCESSOR / SoC
    +----------------------------------+
    | CPU cores          GPU units     |
    | CPU-side cache     GPU-side cache|
    |       |                 |        |
    |       +-- on-chip fabric +        |
    |                 |                |
    |         Memory controller(s)     |
    +-----------------+----------------+
                      |
              Memory interface
                      |
    +-----------------v----------------+
    |       Shared physical DRAM       |
    | OS | CPU buffers | GPU buffers   |
    |        Other allocations         |
    +----------------------------------+
```

The CPU and GPU have their own execution hardware and may have separate caches. Their memory requests can reach the same physical DRAM through the system's interconnect and memory controllers. The location of the DRAM, cache organization and number of controllers vary. Memory might be on a motherboard, within a package or in another closely connected arrangement.

A common mistake is to imagine that the GPU is implemented in software running on CPU cores. An integrated GPU has real GPU execution hardware. Integration describes its system arrangement, not CPU emulation.

### 3.2 How a CPU and iGPU use one physical pool

Suppose an application processes an image. The following trace assumes a supported shareable buffer and a correctly synchronized producer-consumer handoff:

1. The application requests a memory region through a supported software interface.
2. The OS, driver and runtime arrange backing memory, device access rights and mappings as applicable.
3. The CPU prepares the image data in the permitted region.
4. The application submits GPU work and establishes the required ordering so that the GPU can consume the prepared data.
5. GPU memory requests access the data through the applicable caches, fabric and controllers.
6. The GPU writes output into an appropriately allocated region of shared physical memory.
7. After completion and the required visibility guarantees, the CPU or another authorized consumer uses the output.

```text
CPU writes input       GPU reads input / writes output       CPU reads output
      |                              |                             ^
      v                              v                             |
+------------------------------------------------------------------+
|         Shared physical DRAM: input buffer | output buffer        |
+------------------------------------------------------------------+
          ordered handoff                       completion handoff
```

The same backing buffer may be accessible to CPU and GPU; if the chosen software interface and memory layout support it, the application can avoid making a second explicit host-to-device copy. This does **not** mean that all programs automatically use the same buffer, that there are no physical memory transactions, or that synchronization becomes unnecessary.

### 3.3 Why a shared pool is not free GPU memory

A computer's installed RAM is not all available for a new task. Existing programs, the OS, display resources, firmware reservations, background processes, caches and other device allocations can consume or constrain portions of the pool. Some memory may be reclaimable under OS policy; not all of it can necessarily be used by the GPU. The OS and runtime may impose further allocation limits.

Think of a shared pool as a warehouse used by multiple teams. If there are 16 shelves in total, a GPU does not automatically obtain 16 empty shelves. The CPU and other users need shelf space too. The warehouse analogy describes capacity only; real memory also has allocation, addressing and access rules.

An iGPU may use memory dynamically as work changes. Some systems also reserve a region for graphics or report an amount of dedicated graphics memory. A reporting category or reserved region does not prove the existence of a physically separate VRAM chip.

### 3.4 Capacity contention versus bandwidth contention

**Capacity contention** occurs when several consumers need space in the same pool. For example, a CPU application expands its buffers while the GPU holds model data. A new allocation might no longer satisfy the memory budget.

**Bandwidth contention** occurs when concurrent requests compete for the rate at which data can travel through the memory subsystem. Even when plenty of capacity remains, CPU preprocessing and GPU computation can generate more memory traffic than the shared subsystem can serve at the desired rate.

These problems are different:

- A nearly empty memory pool may still be heavily accessed.
- A nearly full memory pool may contain idle data that currently generates little traffic.
- A larger memory capacity does not automatically provide higher memory bandwidth.
- The CPU and GPU do not necessarily each receive the full published system memory bandwidth at the same time.

The controller and interconnect arbitrate requests. Cache behavior, access locality, priorities, memory channels and other activity influence achieved throughput. Exact arbitration policies depend on architecture.

### 3.5 Benefits and limitations

Potential advantages of an integrated shared-memory design include fewer explicit duplicate buffers for suitable workloads, simpler data exchange when the software supports sharing, compact system construction and potentially favorable power consumption. These can be valuable in battery-powered and space-constrained systems.

Potential constraints include competition for system capacity and bandwidth, device-specific allocation limits, shared thermal or power budgets, and support limitations in compute frameworks. Some integrated accelerators have very high bandwidth; others do not. Do not infer their performance from the label alone.

## 4. Discrete GPU architecture and dedicated memory

### 4.1 Typical separate-memory design

```text
                HOST COMPUTER                      DISCRETE GPU
    +----------------------------+       +-----------------------------+
    | CPU cores + CPU caches     |       | GPU execution units         |
    | Host memory controller(s)  |       | GPU caches / controllers    |
    | PCIe root / host interface |<----->| Device interface            |
    +------------+---------------+ PCIe  +-------------+---------------+
                 |                 link                |
          Host memory interface                  Device memory interface
                 |                                     |
    +------------v---------------+       +-------------v---------------+
    | System RAM (host DRAM)     |       | Dedicated local GPU DRAM    |
    | OS, input and CPU buffers  |       | Model data, GPU buffers      |
    +----------------------------+       +-----------------------------+
```

The physical RAM used by the host and the physical memory local to the GPU are distinct in this typical design. The GPU accesses its local DRAM through its own memory subsystem. Depending on the product, that device memory may use graphics-oriented memory or high-bandwidth memory technologies. Lesson 06 will examine GDDR and HBM in detail.

The host-device interconnect carries commands, data and other transactions as supported by the system. The host-device link and the local GPU memory interface are not the same interface and do not have the same performance characteristics.

### 4.2 How a typical explicit-copy workflow operates

Consider the same image-processing example. Here the application uses a separate host buffer and device-local input/output buffers.

1. The input is loaded or prepared in host RAM.
2. Through a supported runtime, the application requests enough device memory for the input, output and other required resources.
3. Input data is transferred into the device-local buffer over the supported interconnect.
4. The host submits GPU work with the appropriate dependencies on the transfer.
5. GPU arithmetic units access the local buffers through GPU memory resources.
6. If the CPU needs the result, the application arranges an output transfer or another supported access mechanism.
7. When work is complete, the consumer uses the output, and the application releases resources according to the software's ownership and lifetime rules.

```text
  Host input           Device-local input       Device-local output
+-------------+        +----------------+       +------------------+
| Input image |------->| Input image    |------>| Computed result  |
+-------------+  copy  +----------------+ GPU   +------------------+
                                                          |
  Host output                Optional result transfer     |
+-------------+<------------------------------------------+
| Result      |
+-------------+
```

The last arrow returns the result to a distinct host-side output buffer in this example. Actual applications may reuse storage when the relevant lifetime and correctness rules allow it.

This sequence is conceptual, not an API implementation. In actual systems, requests may be asynchronous, dependencies can permit overlapping work, and a runtime can handle movement differently. Lesson 07 examines transfers more closely; lessons 11 and 12 address runtime layers and logical GPU dispatch.

### 4.3 Why copies consume capacity as well as time

Suppose a host keeps a 2 GiB input and transfers a copy into 2 GiB of local GPU memory. While both allocations remain resident, the two physical pools together hold 4 GiB of input representations. Each pool has consumed 2 GiB. If the computation requires an additional result buffer or temporary workspace, those allocations must also be accounted for.

If a supported shared-memory arrangement permits one backing buffer, the input may occupy 2 GiB rather than two 2 GiB copies, ignoring other implementation overheads. This comparison does not imply that all workloads need one input buffer only, nor that the shared design will be faster. Copies may be necessary for data formats, alignment, access patterns or software support, even on an integrated system.

### 4.4 Why separate local memory can be useful

Local memory can be optimized for the GPU's parallel access pattern and can provide a separate capacity and bandwidth resource for GPU work. Keeping data local may reduce repeated host-device transfers. In some applications the CPU can prepare another input while the GPU processes its own local buffers.

However, local memory capacity can be too small for a workload, and moving data across the interconnect can reduce end-to-end speed. Additional hardware can have acquisition, cooling, power and deployment costs. Laptop dGPUs, desktop graphics cards and data-center devices differ substantially; a dGPU is not always faster or more expensive than every iGPU.

### 4.5 Separate memory is not an inaccessible island

Dedicated device memory means that the physical backing belongs to the device's local memory subsystem in this design. It does not establish that the host can never access it. Depending on the hardware, driver and runtime, host access, peer access, mapping, copies or migration may be supported. Conversely, GPU access to some host memory may be supported without placing that data in local VRAM.

The supported access path is a separate question from physical location. Accessing memory remotely can have different latency, bandwidth and compatibility characteristics from accessing local memory. Do not assume every allocation type supports every access pattern.

## 5. Package topology, addressing and software memory models

The word **unified** is used in different architectural and software contexts. The key to interpreting it is to identify exactly what is unified: physical storage, addressing, allocation management or a coherence mechanism.

### 5.1 Shared physical memory

A shared physical-memory design lets CPU and GPU access a common physical backing pool under the applicable access rules. A supported allocation can refer to the same physical bytes rather than requiring one permanent copy for each processor.

Examples of real design families include Apple silicon systems with unified physical memory and heterogeneous AMD designs such as the MI300A that share high-bandwidth memory between CPU and GPU. These examples show that shared physical memory is not restricted to low-power laptops. A system's packaging, memory placement and capabilities must be established from its own architecture documentation.

### 5.2 Virtual addresses and mappings

A **physical address** identifies a location in the relevant physical memory addressing system. A **virtual address** is an address used by software, translated through hardware and software-managed mappings to the backing memory. The mapping also helps enforce access permissions. The exact translation mechanisms and address spaces vary across platforms.

For intuition, imagine an address book in which a contact name refers to a particular room. Changing the address-book entry can change where you find the contact without changing the name. A virtual address is not a physical storage location, and the analogy does not imply that arbitrary programs can read each other's memory.

```text
Software address               Mapping                 Physical backing
 virtual address A  -----------> lookup -------------> system DRAM page
 virtual address B  -----------> lookup -------------> GPU-local DRAM page
```

A page is a region of a specified size used in a memory management system. Page sizes, mappings and access permissions depend on the platform. No page-table implementation is required here.

### 5.3 Unified virtual addressing (UVA)

In supported GPU environments, a unified virtual address space can give host and device memory allocations distinguishable ranges within one addressing scheme. NVIDIA CUDA calls this capability Unified Virtual Addressing (UVA).

A common virtual address space can simplify identifying and referring to allocations. However, it does not eliminate the distinction between the physical memory pools or guarantee that a processor is allowed to dereference every address. A valid reference is not proof of local placement, free capacity, cache coherence or efficient access.

```text
          One conceptual virtual address space
       +----------------------------------------+
       | Host range         | Device range      |
       +----------+-------------------+---------+
                  |                   |
                  v                   v
       +------------------+    +----------------+
       | Physical host RAM|    | Physical VRAM  |
       +------------------+    +----------------+
               STILL TWO PHYSICAL POOLS
```

In this illustration the ranges are not numerical product-specific address ranges. They are conceptual labels. The exact accessibility of an allocation depends on the hardware and runtime configuration.

### 5.4 Managed memory and migration

A supported **managed-memory** mechanism can automate aspects of data placement and accessibility for allocations used by multiple processors. CUDA Unified Memory and managed memory support in AMD HIP are examples of vendor-specific software ecosystems with features that vary by device, operating system and runtime.

One possible behavior in a separate-memory system is **migration**: moving the backing data to a memory location closer to the processor that needs it. Another supported behavior can allow direct access to data located in another processor's memory. Implementations may choose different approaches based on capabilities and workload behavior.

```text
Time 1: CPU prepares a managed region
     Virtual allocation X --> host RAM backing

Time 2: GPU accesses the region (illustrative migration case)
     Virtual allocation X --> device-local backing
                         host-to-device data movement

Time 3: CPU needs the updated region
     Depending on the supported system, data may migrate back
     or become accessible through another permitted mechanism.
```

A program may not issue an explicit copy while the runtime or hardware still moves data. Therefore, removing explicit copy calls is not proof of zero movement or zero cost. On a system that supports oversubscription or migration, a workload larger than local VRAM may sometimes run using supported mechanisms; it is not automatically a local-memory fit, and its performance can differ greatly. Do not attempt oversubscription in this foundational module.

### 5.5 Coherence and synchronization

Processors can cache memory contents. If one processor writes a value, another processor needs the applicable guarantees before using the updated value.

- **Coherence** concerns how the memory system keeps observations of the same memory location consistent under its defined rules.
- **Synchronization and ordering** establish when one operation may rely on another having occurred and when shared data may safely be consumed.

A coherent system is not a license for unsynchronized conflicting accesses. For example, if a CPU writes an input at the same time that a GPU reads it without the required ordering, the computation may not use the intended complete input. A supported completion or synchronization mechanism is still needed. On systems without a suitable hardware coherence mechanism for the allocation, software may need to arrange visibility by other supported means.

This module does not teach coherence protocols, memory fences, atomic programming or allocator API details. Understand only that physical sharing, address translation, coherence and correct ordering are related but distinct.

### 5.6 What “zero-copy” can and cannot mean

In a particular software path, zero-copy commonly describes avoiding an explicit extra copy of a buffer by allowing a processor to access suitable backing memory directly. It does not mean zero memory traffic. The GPU still reads and writes data, and accesses can traverse an interconnect or use caches. Compatibility, access locality, and synchronization still matter.

For example, repeated reads of a host-resident region across a discrete host-device link can be less efficient than transferring the region once into local memory and reusing it. An integrated system can also require internal copies or format conversions. A zero-copy claim must identify the allocation type and the particular data path.

### 5.7 Comparison of concepts

| Concept | What it establishes | What it does not establish |
|---|---|---|
| Shared physical memory | A common backing pool exists for participating processors | Unlimited GPU access, no contention or no synchronization |
| Dedicated local memory | A separate local physical pool exists | Host can never access it, or performance is always superior |
| Unified virtual addressing | A common addressing arrangement in the supported environment | One physical pool, automatic migration, unrestricted access |
| Managed memory | Supported mechanisms manage aspects of placement/access | All data is local, migration is free or every system supports it |
| Coherence | Defined consistency behavior for applicable accesses | Correct ordering of all program operations without synchronization |
| Zero-copy data path | A particular explicit duplicate copy is avoided | No physical traffic, no format conversion elsewhere, or guaranteed speedup |

**Mastery idea:** If a documentation page says “unified memory,” ask whether it refers to physical memory architecture or a software facility and read the surrounding definition. Do not transfer a vendor's terminology to another ecosystem without checking its meaning.

## 6. How operating systems and hardware manage access

### 6.1 Responsibilities across layers

```text
Application / model
       |
       v
Framework or compute / graphics API
       |
       v
Runtime + driver + OS memory management
       |  allocation, permissions, mappings, scheduling
       v
Hardware address translation / interconnect / memory controllers
       |
       v
Physical system DRAM and/or device-local DRAM
```

This is a conceptual responsibility diagram, not a universal call stack. Some services are implemented in hardware, kernel components, user-mode drivers or libraries. The division of responsibility varies by platform.

The application decides what data and buffers are needed through the available APIs. The runtime may manage allocation pools, movement and lifetime. The driver and OS cooperate to enforce supported access, residency and resource management. Hardware translates and routes requests to the relevant memory resources.

Do not confuse a GPU driver being installed with a particular ML framework having a supported GPU backend. The driver/runtime/backend compatibility lesson will develop that distinction in greater detail.

### 6.2 Allocated, reserved, used, available and reported capacity

| Quantity | Interpretation |
|---|---|
| Installed or advertised capacity | Physical or product-rated total in the stated scope and units. |
| Firmware/OS reservation | Capacity set aside for system or device needs; the reporting basis matters. |
| Existing use | Memory currently used according to a stated reporting mechanism. |
| Reported free or available | A tool-specific indication that may include different notions of reclaimability or availability. |
| Reported shared-memory limit | Maximum or budget reported by a memory manager for shared usage, not a second installed physical pool. |
| Planning margin | A deliberately uncommitted allowance chosen for variability and unknown overheads. |
| Allocatable memory for a workload | What the actual supported allocator can provide under real constraints; not established by simple subtraction alone. |

These are different categories. Before subtracting quantities, confirm that they refer to the same physical pool, units, time and accounting boundary. Do not count a reservation twice if it is already excluded from a reported total or included in an existing-use figure. Do not add overlapping memory accounting counters.

### 6.3 Interpreting Windows shared GPU memory

On supported Windows systems, Task Manager's GPU Performance page can expose dedicated and shared GPU memory information. A shared memory budget can refer to system memory that the OS allows the GPU to use; it does not establish a separate set of installed VRAM chips. On some iGPU systems, a dedicated category can reflect system memory reserved for graphics or a reporting convention. The label must be understood in the context of the device and driver.

For example, a display showing 8 GiB dedicated GPU memory and an 8 GiB shared limit does not establish a 16 GiB local VRAM pool. Host memory use remains subject to the system memory budget and permitted access mechanisms.

Do not alter BIOS graphics reservations, registry settings, drivers or paging configurations to obtain a different number. A larger reported graphics-memory limit is not proof of increased physical memory or improved AI performance.

### 6.4 Other environments

On Linux, an existing graphical hardware-information tool or a previously approved read-only inventory can identify a device. A device name or bus listing alone cannot establish the exact physical memory layout, the available memory budget or compute readiness. If you have not learned the relevant terminal safety practices, do not use unfamiliar commands.

On macOS, the system information interface can identify the machine and its graphics hardware. On an Apple silicon system, a unified memory specification describes shared system capacity; it must not be added to itself as separate GPU memory. Different generations and Intel-based Macs can have different arrangements.

On virtual machines or managed cloud systems, the visible device may be a partition, virtualized GPU or device assigned to the guest. The guest's reported memory may not describe the full physical host accelerator. Treat unsupported or inaccessible information as `UNKNOWN` and consult authorized documentation, not the host's restricted resources.

## 7. Worked calculations — capacity and bandwidth

All invented device configurations, inputs and calculations in this section are **SIM**. They are paper-based teaching fixtures, not specifications or measurements of an actual GPU. A derived estimate using published specifications or observations would be `EST` with the assumptions documented.

### 7.1 First recall units

- 1 byte = 8 bits.
- 1 GB = 1,000,000,000 bytes.
- 1 GiB = 1,073,741,824 bytes.
- 1 second = 1,000 milliseconds (ms).
- GB and GiB express capacity; GB/s and GiB/s express transfer rates.

For capacity ledgers below, use GiB consistently. For the bandwidth examples, use decimal GB and GB/s consistently. Do not subtract a quantity in GB directly from a quantity in GiB unless you first convert them to the same unit.

Example: 8 GiB = 8 × 1,073,741,824 = 8,589,934,592 bytes = 8.589934592 GB. Conversely, 8 GB is about 7.45 GiB. The label on a specification and the unit used by a tool must be checked before comparing them.

### 7.2 Roadmap example A — shared 16 GiB laptop

Assume a simplified shared physical memory pool of 16 GiB. The OS and existing applications use 9 GiB. Keep 3 GiB uncommitted as a planning margin. Assume these quantities are distinct and the total is already the applicable planning pool, with no additional reservations counted here.

```text
Total shared physical pool: 16 GiB
+------------------+------+--------+
| Existing: 9 GiB  | 3 GiB| 4 GiB  |
|                  |margin| planning|
+------------------+------+--------+
```

Calculation:

```text
Nominal remaining capacity before margin = 16 - 9 = 7 GiB
Planning headroom = 16 - 9 - 3 = 4 GiB
```

The 4 GiB is a conservative estimate for **additional combined allocations** in this simplified ledger. It is not dedicated GPU memory and not a verified allocator limit.

Suppose a model's resident weights alone require 6 GiB. Even before additional working memory, the model exceeds the 4 GiB planning headroom by 2 GiB. Reject the proposed all-resident plan under these assumptions. Do not launch an allocation to verify the shortfall.

Although the nominal remaining 7 GiB is numerically larger than 6 GiB, using 6 GiB would leave only 1 GiB, below the chosen 3 GiB margin. The distinction matters: failing the conservative plan does not prove the allocator would fail immediately, and the inverse is also true.

### 7.3 Roadmap example B — 16 GiB RAM plus 8 GiB VRAM

A hypothetical workstation has 16 GiB of system RAM and 8 GiB of GPU-local memory. There are 24 GiB of total physical capacity across the two pools, but not one ordinary 24 GiB local GPU allocation pool.

```text
Host pool: 16 GiB                 Device-local pool: 8 GiB
+----------------------+          +----------------------+
| OS + CPU allocations |<-------->| GPU allocations      |
+----------------------+   link   +----------------------+
       budget A                            budget B
```

Suppose:

| Item | Host pool | GPU-local pool |
|---|---:|---:|
| Total | 16 GiB | 8 GiB |
| Existing use | 9 GiB | 1 GiB |
| Planning margin | 2 GiB | 1 GiB |
| Additional planning headroom | 5 GiB | 6 GiB |

Compute the budgets independently:

- Host: 16 − 9 − 2 = 5 GiB.
- GPU: 8 − 1 − 1 = 6 GiB.

The same 6 GiB weights-only model would exactly consume the device's 6 GiB planning headroom before any extra input, output, cache or workspace. If 1 GiB extra device workspace is needed, the device requirement is 7 GiB and exceeds its planning headroom by 1 GiB. If loading also requires a complete 6 GiB host-side representation at the same time, that representation exceeds the host's planning headroom by 1 GiB.

A design may stream data in smaller chunks rather than keeping an entire host copy, but that is an implementation-dependent option, not a guarantee. For the specified all-resident plan, reject admission. If an alternative uses supported offload, remote access or migration, establish new budgets and performance constraints separately.

### 7.4 Planning both pools with temporary buffers

Consider a separate-memory system in which the host has a 5 GiB additional budget and the device a 6 GiB additional budget. The proposed input is 2 GiB, output is 1 GiB, GPU working buffer is 2 GiB, and host-side loading workspace is 1 GiB. Assume all of the following allocations overlap in lifetime and there is no hidden overhead included.

| Component | Host additional | GPU additional |
|---|---:|---:|
| Input copy | 2 GiB | 2 GiB |
| Output buffer | 1 GiB | 1 GiB |
| Host loading workspace | 1 GiB | — |
| Device working buffer | — | 2 GiB |
| Total required | 4 GiB | 5 GiB |
| Budget | 5 GiB | 6 GiB |
| Remaining planned headroom | 1 GiB | 1 GiB |

This is a **conditional planning fit** in both pools, not a successful execution test. Some applications release or reuse buffers between phases, making peak memory usage lower than the sum of all allocations over the entire program. Other implementations allocate hidden buffers and need more memory. The appropriate quantity is concurrent peak demand within each accounting boundary, not the cumulative sum of everything ever allocated.

### 7.5 Shared-buffer version of the same workload

Suppose a supported shared-pool implementation can use the same 2 GiB input and the same 1 GiB output on both processors. Assume the same 1 GiB host workspace and 2 GiB GPU working buffer, all live together. The combined requirement is:

```text
2 + 1 + 1 + 2 = 6 GiB shared physical demand
```

The separate-memory example consumed 4 + 5 = 9 GiB across both physical pools; the shareable-buffer example consumes 6 GiB under its assumptions, a difference of 3 GiB. The difference comes from avoiding one duplicate 2 GiB input and one duplicate 1 GiB output. It does not mean the shared version runs 1.5 times faster; memory volume and performance are different quantities.

### 7.6 Capacity versus bandwidth: competing memory requests

A simplified shared memory subsystem has an assumed sustainable rate of 40 GB/s for a specific mix of traffic. Assume CPU and GPU requests use the same bottleneck. At one moment, the CPU needs 15 GB/s and the GPU requests 35 GB/s to meet its desired workload rate.

```text
Combined requested rate = 15 + 35 = 50 GB/s
Excess over assumed shared rate = 50 - 40 = 10 GB/s
```

Under this simplified model, both desired rates cannot be maintained simultaneously. If the CPU receives exactly 15 GB/s, no more than 25 GB/s remains for the GPU at that bottleneck. This is an illustrative arithmetic bound, not a claim that the controller divides bandwidth using this policy. Real throughput also depends on transaction patterns, caches, priorities and other traffic.

A separate-memory system can have an independent local GPU memory interface, but host access and transfers can still contend with CPU activity. Separation does not remove every shared system bottleneck.

### 7.7 Data movement versus local reuse

For an idealized sequential transfer, assume an achieved rate of 8 GB/s and a 0.8 GB input payload.

```text
Time = data size / rate
     = 0.8 GB / 8 GB/s
     = 0.1 s = 100 ms
```

If a supported shared buffer avoids this particular explicit copy, the 100 ms synthetic transfer component is removed from that simplified sequential model. It does not prove a 100 ms end-to-end saving on a real system: cache misses, memory accesses, synchronization, format conversion, different execution times and overlap can change the result.

If the same input is used ten times on a dGPU, placing it in local memory once may avoid repeated interconnect transfers. The input must fit and remain resident, and the application must be able to reuse it. Lesson 07 will expand this reasoning.

### 7.8 A reusable planning method

For each distinct physical pool, define the following quantities in matching units and accounting scope:

```text
C = applicable pool capacity
U = existing use not already excluded from C
R = additional deliberately uncommitted planning margin
H = C - U - R  (estimated additional planning headroom)
D = estimated new peak concurrent demand in that pool
Remaining additional headroom beyond R = H - D
```

If `H` is negative, existing use plus the desired reserve already exceeds the planning pool. There is no additional admissible demand under this model. If `D > H`, reject the plan under its assumptions. If `D <= H`, the plan is a conditional planning fit only. Check allocator limits, actual usable capacity, framework support, other resource constraints and workload-specific measurements before real execution.

For a shared pool, include CPU and GPU demand together, counting genuinely shared backing only once. For separate pools, compute each independently, count simultaneous copies in their respective pools and require both budgets to satisfy admission. Do not sum the headroom values and use the result as a local VRAM limit.

## 8. Comparative architecture and engineering trade-offs

| Dimension | Typical shared-DRAM integrated design | Typical separate-memory discrete design |
|---|---|---|
| Physical backing | Common physical DRAM pool | Host RAM and local GPU memory are distinct |
| Capacity accounting | Combined CPU/GPU/system usage | Separate host and device budgets |
| Data movement | Shared-buffer paths may avoid explicit duplication | Transfers or supported mappings/migration may be needed |
| Bandwidth | Requests can compete on shared memory resources | Local GPU interface can supply independent bandwidth; interconnect is still relevant |
| Memory access | Depends on mappings, runtime and ordering | Depends on placement, interconnect, mappings, runtime and ordering |
| Power and thermal | May share package power/thermal constraints; often compact | May require additional power/cooling; design-dependent |
| Software compatibility | Exact architecture, OS and backend support required | Exact architecture, OS and backend support required |
| Typical strengths | Compact systems, supported shared-buffer pipelines, low-overhead data exchange | Local reuse, independent device capacity, large suitable parallel workloads |
| Key caveat | Shared capacity is not dedicated free VRAM | Local VRAM plus host RAM is not automatically one allocation pool |

Neither column is a universal claim about every product. Advanced heterogeneous packages may share HBM, use coherent interconnects or combine several memory types. Classify the actual topology rather than trying to force every architecture into a simplistic binary rule.

### 8.1 Performance and cost decisions

A decision should start with the workload rather than the GPU name. Consider the amount of memory required at peak, how often data moves, compute intensity, supported numerical formats, CPU work, responsiveness and available runtime. Then evaluate power and thermal restrictions, system cost or billed cloud time.

A shared-memory device may suit an application that frequently exchanges buffers between CPU and GPU, provided the actual software supports the arrangement and bandwidth is sufficient. A dGPU may suit a compute-heavy workload with repeated reuse of resident model data, provided local capacity and software support are adequate. A larger GPU or cloud device is not automatically necessary when an existing CPU or supported integrated device can meet the objective.

No current purchase price or cloud tariff is assumed here. The correct economic comparison would use measured, quality-matched workload performance and total costs, including any billed idle capacity. Do not incur charges for this lesson.

## 9. Industry applications

### 9.1 Local AI model experimentation

A beginner wants to run a local model. The model file on disk is only one piece of the requirement: the application may need resident weight representations, temporary buffers, input/output data and other state. On a shared pool, CPU and GPU usage compete for the same budget. On a discrete system, both the host loading path and device-resident demand must fit their relevant pools.

Do not infer model fit from downloaded file size alone. The runtime may decompress, convert or duplicate representations, and software support may vary. Lesson 15 introduces training and inference memory ledgers more formally.

### 9.2 Video preprocessing and edge AI

A camera pipeline might decode images using an available processor, then apply supported GPU calculations. A shared-buffer architecture can sometimes reduce duplication between processing stages. The benefit depends on allocation type, pixel formats, synchronization and the hardware-supported path. An edge device also has constraints on power, heat, available RAM and sustained latency.

### 9.3 AI PCs and heterogeneous accelerators

A modern PC may include CPU, integrated GPU, discrete GPU and an NPU. The presence of these devices does not mean the same program can use every device automatically. Workload placement depends on supported operators and backend selection. The memory topology and applicable resource budgets can differ across processors. Lesson 13 covers specialized accelerator categories.

### 9.4 Cloud inference and workstations

A hosted GPU server commonly has substantial host RAM and one or more device-local memory pools. Input pipelines, model loading, queues and CPU services consume host resources; model computation and buffers can consume device resources. A large host RAM specification does not eliminate the need to check device memory. A virtual device can expose only part of a physical resource.

Capacity planning, workload admission and diagnosis require exact device identity and applicable limits. At this stage, use reasoning and public specifications rather than provisioning paid infrastructure.

## 10. Common misconceptions and evidence-first troubleshooting

| Misconception or symptom | Correct reasoning / safe next step |
|---|---|
| “An iGPU is software graphics.” | It contains actual GPU hardware; software fallback is a separate concept. |
| “An iGPU always has slow memory.” | Verify actual memory subsystem, bandwidth and workload. |
| “All installed RAM is available to the integrated GPU.” | Check existing use, reservation, policy, allocation limits and margin. |
| “An 8 GiB shared limit is another 8 GiB chip.” | Shared reporting may refer to host memory, not additional physical capacity. |
| “16 GiB RAM plus 8 GiB VRAM equals 24 GiB local VRAM.” | Maintain separate budgets; supported offload/migration is not equivalent to local memory. |
| “A unified address space means unified physical RAM.” | Establish physical backing separately from virtual mapping. |
| “Managed memory means there are no transfers.” | Managed placement can involve migration or remote access. |
| “A coherent shared pool requires no synchronization.” | Correct producer-consumer ordering remains necessary. |
| “Shared memory always means on-chip GPU scratchpad.” | System shared RAM and on-chip group-scoped GPU shared memory are different. Lesson 05 develops the latter. |
| “Low free memory proves a leak.” | Existing legitimate allocations, caching or accounting may explain it; do not infer a cause from one number. |
| “The GPU appears in a system tool, therefore my ML framework supports it.” | Hardware visibility and framework compatibility are separate; check the exact software configuration. |
| “A GPU with dedicated memory must outperform every iGPU.” | Compare the actual workload, bandwidth, compute, transfer overhead and supported backend. |

### 10.1 Safe diagnostic flow

Suppose an application reports that it cannot place a model on the GPU. Do not immediately replace hardware, reinstall a driver or deliberately reproduce memory exhaustion.

```text
Identify the exact device and environment
                    |
                    v
Establish physical pools and the meaning of reported values
                    |
                    v
Check matching units, existing usage and planning margin
                    |
                    v
Estimate new concurrent demand in each required pool
                    |
                    v
Check applicable backend / allocation support
                    |
                    v
Record plausible causes, unknowns and safe next observations
```

A capacity shortfall and a compatibility failure can produce different remedies. Example hypotheses include insufficient local device budget, excess shared system use, an unsupported backend, or an incomplete inventory. Without a real authorized measurement and error context, these are hypotheses, not diagnosed root causes.

If a proposed budget fails, revise the hypothetical plan on paper. Later authorized work may explore a smaller workload, supported memory strategy or different execution path. Do not change BIOS settings, terminate other users' processes, modify drivers, or force memory allocation to test a theory.

## 11. Guided practical activity — Draw and audit memory pools

**Purpose:** Establish the physical topology of two GPU designs, distinguish reported memory categories from actual backing and calculate conservative capacity budgets. This is a lesson-level activity, not the later guided module laboratory or assessed project.

**Tools and safety:** Use paper, a calculator or a trusted existing plain-text editor in the private learning workspace. The default route needs no hardware. Optionally read an official public specification or view minimal read-only device information on your own authorized system. No configuration changes, installation, administrative privileges, benchmark execution, intentional OOM or paid services. If ownership, permission or a tool's behavior is unclear, use the hardware-free route. Stop optional observation at warnings, instability or policy restrictions.

### 11.1 Draw both topologies from memory

First draw the typical laptop with an iGPU and common DRAM. Include CPU, GPU, controllers or fabric, physical RAM and existing OS/CPU usage. Next draw the typical discrete design: host CPU, host RAM, PCIe or other host-device link, GPU and dedicated local memory.

Label arrows as memory-access paths or host-device communication. Use dashed lines if representing a logical software mapping, and clearly distinguish them from physical wires. Explain which allocations can compete for each physical resource. Compare with sections 3 and 4 only after attempting your own diagrams.

### 11.2 Read a specification — hardware-free route (Path B)

The following are **SPEC** examples of specific publicly documented configurations, not observations of your own device. They illustrate terminology, not a like-for-like performance comparison or purchase recommendation. The units retain the manufacturer labels; do not silently interpret them as GiB.

| Exact example | Published memory label | Physical interpretation | Actual available memory |
|---|---|---|---|
| Apple Mac mini (2024), M4 configuration with 16 GB unified memory | 16 GB unified memory | Common system capacity used by the CPU and GPU under system rules | UNKNOWN |
| NVIDIA H100 SXM accelerator, 80 GB variant | 80 GB GPU memory | Device-local accelerator memory; host memory is separate in the conventional attached system | UNKNOWN |

The H100 entry describes a device, not an entire workstation or server's total RAM. The Apple entry describes a system configuration, not a separate GPU-local DRAM pool. The products are from different markets; neither the capacity labels nor this table establish relative latency, throughput or model support.

Open the official manufacturer product-support or specification page for one of these exact configurations, if internet access is available, and locate the memory row. You may also choose a different precise device. Record the model and form factor, exact memory label, unit, scope, date and evidence class in your private learning notes. If the current specification is not accessible, use the supplied table and record that you did not independently retrieve it. Do not invent an observation or an unspecified field.

### 11.3 Optional read-only inventory (Path A)

This optional step does not affect the core theory outcome if you have no authorized device or the relevant information is unavailable.

| Environment | Existing read-only route | What to retain |
|---|---|---|
| Windows | Task Manager → Performance → GPU, if GPU entries are available; use the device name with the appropriate official specification | Model, dedicated/shared labels and units only; note date and scope |
| Linux | Existing graphical system/hardware information interface, if present and familiar; otherwise use Path B | Relevant model and any explicitly identified memory field; do not infer absent VRAM |
| macOS | Existing About This Mac or System Information interface; menus may vary by version | Exact model/chip and published or reported memory arrangement |
| Managed / virtual environment | Existing authorized inventory information only | Exposed device and reported scope; underlying physical pool may be UNKNOWN |

Collect only what you need. Do not copy serial numbers, machine names, UUIDs, user information, unrelated processes, screenshots with personal data or raw system reports into your journal. A direct reading of a label is `OBS` with its tool and scope; a physical topology inferred from it remains an inference to check against the product documentation. A live memory figure is a snapshot, not a promise of future allocatable capacity.

### 11.4 Complete the roadmap memory cases

Without looking at the solution, complete the following worksheet using the original roadmap's SIM values.

| Case | Given | Your calculation / decision |
|---|---|---|
| Shared pool | 16 GiB total, 9 GiB existing use, 3 GiB reserve | Additional combined headroom: ___ |
| Shared pool with model | 6 GiB model weights | Shortfall and reason: ___ |
| Separate pools | 16 GiB host, 8 GiB device, 9 GiB host use, 1 GiB device use, 2 GiB host reserve, 1 GiB device reserve | Host headroom: ___; device headroom: ___ |
| Separate-pool model | 6 GiB weights plus 1 GiB GPU workspace | Device planning fit or shortfall: ___ |

Check your results: 4 GiB shared headroom, 2 GiB shared planning shortfall for the weights; 5 GiB host headroom and 6 GiB device headroom; 1 GiB device planning shortfall for the 7 GiB requirement. The host loading requirement is a separate unknown unless you specify its representation and peak lifetime.

### 11.5 Record evidence and limitations

Use `learning-notes.md`, lesson 02, and the suggested evidence identifier `L02-E01`. Record one concept explanation, both diagrams, your original calculation and correction if needed, date, route, and the appropriate evidence classifications:

| Class | Meaning | Example in this activity |
|---|---|---|
| SPEC | Published hardware specification | 80 GB H100 SXM product memory label |
| SIM | Synthetic fixture or calculation based only on invented inputs | 16 − 9 − 3 = 4 GiB |
| EST | Derived estimate with documented assumptions and non-synthetic source evidence | A planning estimate using a documented real capacity and an explicitly assumed reserve |
| OBS | Authorized direct observation | A personally viewed GPU memory label with tool and date |
| UNKNOWN | Missing or insufficient evidence | Actual framework support or allocatable memory not demonstrated |

Do not convert `SPEC` or `SIM` to `OBS` simply because you wrote or recalculated it. The output is a pair of diagrams, capacity ledger, specification interpretation and limitations note, not a benchmark or a deployment approval.

## 12. Independent practice

Attempt the questions before reading the answer key. Use paper and a calculator. Keep the evidence class `SIM` for every invented numerical scenario.

1. Define integrated GPU and discrete GPU. Does a soldered laptop GPU have to be integrated?
2. Draw a typical shared-memory SoC and label the CPU, GPU, memory controller and common DRAM. Explain which resource can be contested.
3. Draw a separate-memory system and mark the host-device link separately from the local memory interface.
4. A synthetic shared system has 24 GiB total, 11 GiB existing use and a 4 GiB planning reserve. Calculate additional combined planning headroom. Explain why it is not dedicated VRAM.
5. A 32 GiB shared pool has 15 GiB existing use, a 5 GiB reserve and a new task that requires 4 GiB CPU buffers and 7 GiB GPU buffers, with no shared backing between those buffers. Determine planning fit and remaining headroom.
6. A separate system has 32 GiB host RAM and 12 GiB device RAM. Host existing use is 18 GiB with a 4 GiB reserve. Device existing use is 2 GiB with a 2 GiB reserve. Compute each budget. A proposed task requires 9 GiB host and 9 GiB device. Does it meet both budgets?
7. A 3 GiB input is present in a host buffer and copied to a 3 GiB GPU buffer. How much physical memory is occupied across the two pools by those copies? What if supported physical sharing permits one backing buffer?
8. An assumed shared memory subsystem can sustain 60 GB/s for a particular synthetic workload mix. CPU and GPU request 22 GB/s and 48 GB/s respectively. By how much does total demand exceed the assumed rate? If the CPU receives 22 GB/s, what is the simplified maximum remaining rate?
9. Calculate ideal transfer time for a synthetic 1.2 GB input at an assumed achieved 12 GB/s. Why does avoiding that transfer not guarantee the same end-to-end saving?
10. A dGPU system supports a unified virtual address space. Does that establish one physical memory pool? Explain.
11. Explain how managed memory could avoid an explicit copy call while still moving data.
12. A CPU writes a shared image and a GPU reads it. Why must ordering and completion be respected even in a coherent system?
13. A device report shows 8 GiB dedicated memory and 8 GiB shared memory limit. Explain what is known and what cannot be inferred. What two sources of evidence would help interpret the report?
14. Convert 16 GiB to bytes and to decimal GB. Why should you preserve the original units in a product table?
15. Choose a provisional architecture for a power-constrained camera pipeline and a dense, compute-heavy workload with repeated access to resident data. State at least two conditions for each decision. Explain why neither is a guaranteed performance ranking.
16. An application reports an allocation failure on a machine with a visible GPU. Give two possible explanations and two safe checks without executing another GPU workload.
17. Distinguish shared system memory from the on-chip shared memory concept you will study in lesson 05.
18. Classify: a published 16 GB unified-memory specification, a hypothetical 6 GiB memory budget, an actual read-only local device label and an unverified framework capability.

### 12.1 Answer key — after independent attempt

1. An iGPU is integrated into the processor or SoC design; a conventional dGPU is separate relative to the host. A soldered separate chip can still be discrete. Packaging alone is not sufficient to establish the memory arrangement.
2. CPU and GPU connect to a common physical DRAM via the applicable fabric/controllers. Capacity and bandwidth may both be contested. Distinct caches and mappings can still exist.
3. Host CPU connects to host RAM; the GPU has its own local memory subsystem. The host-device link connects the processors/interfaces, not the same local GPU memory interface.
4. 24 − 11 − 4 = **9 GiB** of combined additional planning headroom. The memory serves other consumers and may have additional allocation limits.
5. Headroom = 32 − 15 − 5 = 12 GiB. New demand = 4 + 7 = 11 GiB. Conditional planning fit, with 1 GiB additional headroom after the demand. Runtime fit is not established.
6. Host headroom = 32 − 18 − 4 = 10 GiB. Device headroom = 12 − 2 − 2 = 8 GiB. Host has 1 GiB remaining, device is short 1 GiB. Reject the combined plan; spare host memory does not automatically remove the device-local shortfall.
7. Two simultaneous copies occupy 6 GiB across the two pools. One supported shared backing occupies 3 GiB for that data only, ignoring implementation overhead. Other buffers and caches may still consume memory.
8. Requested = 22 + 48 = 70 GB/s. Excess = 10 GB/s. If the CPU obtains 22 GB/s, the simplified remaining bound is 60 − 22 = 38 GB/s. This is not an arbitration policy or measurement.
9. 1.2 / 12 = 0.1 s = 100 ms. Actual savings depend on overlap, memory traffic, synchronization, execution differences and other overheads.
10. No. Shared virtual addressing can map host and device regions backed by separate physical pools. Accessibility and coherence also require appropriate support.
11. The runtime/hardware may migrate a backing region or arrange a supported remote access path. The program need not issue an explicit copy for traffic to occur.
12. Coherence does not guarantee that a reader waits for the writer to finish. The supported ordering/completion mechanism is needed to consume the intended data.
13. The report establishes only the labels and their values in that reporting scope. It does not prove 16 GiB physical local VRAM, current free capacity or compatible ML runtime. Check the exact manufacturer specification and OS/driver documentation describing the counters; then establish the current permitted memory budget if needed.
14. 16 × 1,073,741,824 = 17,179,869,184 bytes = 17.179869184 GB. GB and GiB are different units, and product reporting conventions must remain traceable.
15. A supported shared-buffer design may be a candidate for the camera pipeline if operator/format support, bandwidth, power and latency fit. A dGPU with enough local memory may be a candidate for repeated dense computations if the software supports the operations and transfer/compute behavior meets the objective. Measure actual matched workloads before ranking.
16. Possible explanations include insufficient permitted memory or an unsupported backend. Check the documented capacity and existing authorized memory information; separately check the exact OS/driver/runtime/framework support. Do not trigger another allocation failure.
17. Shared system DRAM is a physical system capacity resource. On-chip GPU shared memory is a distinct local, group-scoped resource on applicable architectures, not extra system RAM.
18. SPEC, SIM, OBS (for the exact personally viewed label), and UNKNOWN respectively.

## 13. Lesson summary and formula reference

The most important principle is that **physical topology and software memory abstractions answer different questions**. Integrated designs commonly share physical system DRAM. Conventional discrete designs usually have their own local memory pool. Neither design guarantees compatibility, capacity fit or application performance. A unified address space can cover physically separate memories, while managed memory may arrange data movement behind a software abstraction.

A CPU and GPU sharing memory still need appropriate allocation, visibility, ordering and resource management. Separate GPU memory can offer local bandwidth and capacity independence but also introduces data placement and transfer considerations. Read both host and device budgets, distinguish capacity from rate, and verify the actual implementation rather than reasoning from a marketing term.

| Formula | Use and caution |
|---|---|
| `bytes = bits / 8` | Convert data quantity, not bandwidth labels without also preserving time units. |
| `1 GiB = 2^30 bytes` | Convert binary capacity to bytes. |
| `1 GB = 10^9 bytes` | Convert decimal capacity to bytes. |
| `H = C - U - R` | Conservative planning headroom, distinct accounting quantities only. |
| `D = sum of concurrent new demand` | Count overlapping allocations in their physical pools; shared backing once. |
| `H - D` | Remaining additional planning headroom; negative means planning rejection. |
| `T = data size / transfer rate` | Idealized transfer duration using consistent units and stated achieved/assumed rate. |
| `R_total = sum of requested rates` | Simple shared-bottleneck demand model; not a measured arbitration result. |

**Remember:** A nonnegative calculated headroom is a necessary condition for the simplified plan, not evidence of successful allocation or production readiness.

## 14. Mastery verification and next learning step

Complete the following without notes. A proposed lesson-level gate is to satisfy every essential item below; this is a study aid, not a new module scoring rule or replacement for the module's established project and mastery assessment.

| Check | Demonstrate |
|---|---|
| Device identity | Explain integrated versus discrete GPU and give an exception to a simplistic low-power/high-power classification. |
| Architecture | Draw both memory-pool diagrams and identify the controllers and link boundaries. |
| Shared capacity | Recompute the roadmap 16 GiB shared example and explain why 6 GiB weights fail the conservative plan. |
| Separate capacity | Explain why 16 GiB host plus 8 GiB VRAM is not one 24 GiB local allocation; compute both example budgets. |
| Memory abstraction | Explain shared physical memory, unified virtual addressing, managed migration, coherence and synchronization using distinct definitions. |
| Performance reasoning | Explain capacity versus bandwidth contention, and why avoiding copies is not proof of higher throughput. |
| Evidence integrity | Interpret a specification/report without claiming actual memory availability or framework support. |
| Safe decision | Reject a budget shortfall on paper and propose a non-disruptive next observation. |

If a check fails, revisit the relevant section and attempt a new example. For a capacity error, recompute the independent 24 GiB and 32 GiB cases. For an addressing error, redraw the virtual-to-physical mapping of two separate pools. For a performance misconception, explain why data placement and local reuse change the transfer path. For an evidence error, reclassify the examples in section 11.5.

Record date, route, independent results, any misconception, correction, remaining gap and mastery status in `learning-notes.md`. Do not mark a practical observation as passed if it was not performed. Lack of hardware does not prevent passing the paper/specification route. Do not proceed solely because you have read the lesson.

### 14.1 Connection to the next lesson

You now understand where CPU and GPU data can reside, and why allocation and communication depend on the hardware and software design. The next theoretical lesson, `03-scalar-vector-simd-and-simt-execution-intuition.md`, will shift attention to how processors execute arithmetic across many data elements. Later lessons will deepen execution groups, on-chip memory, memory bandwidth, transfers, compute runtimes and workload diagnosis. Do not introduce allocator programming or advanced performance profiling at this point.
