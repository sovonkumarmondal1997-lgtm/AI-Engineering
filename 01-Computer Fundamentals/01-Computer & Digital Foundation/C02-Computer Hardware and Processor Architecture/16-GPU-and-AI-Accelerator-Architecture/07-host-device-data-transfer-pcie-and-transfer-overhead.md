# 07 — Host-Device Data Transfer, PCIe and Transfer Overhead

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Level:** Foundational computer architecture  
**Suggested study time:** 2–3 hours, plus independent practice  
**Previous lesson:** `06-gddr-hbm-and-memory-bandwidth.md`  
**Next lesson:** `08-matrix-multiplication-and-multiply-accumulate-intuition.md`

## 1. Purpose, prerequisites and learning outcomes

In lesson 02, you distinguished shared physical memory from separate host and GPU memory pools. In lessons 05 and 06, you learned about memory hierarchy, DRAM and bandwidth. Now consider the path between the CPU and a conventional discrete GPU. Even when a GPU executes arithmetic very quickly, it can spend time waiting for input to arrive or for software to submit its next task. A fast accelerator cannot process data it has not received or cannot access.

Imagine a factory with a fast processing machine and a slower delivery route. Increasing the machine's processing rate may accomplish little if supplies arrive too slowly. Moving unfinished products back to the warehouse after every processing step also wastes travel time. In a computer, the analogy is the movement of buffers between physical memory pools and the coordination of computation with that movement. The warehouse analogy is about the flow of work, not a literal hardware implementation.

This lesson teaches you how to trace a conventional data path, calculate transfer times, recognize directional limits and reason about how much of the overall execution time could be avoided. It does not require writing GPU code.

### 1.1 Prerequisite recall

Revisit the earlier computer fundamentals modules 05 (memory hierarchy) and 07 (buses, device interfaces and DMA), module 02 for measurement units, and lessons 01, 02, 05 and 06 of this module. Module 12 of the parent stage (software runtimes) is useful if already studied; its completion is not assumed. The essential knowledge is basic arithmetic, physical memory pools, rates, and the role of a device driver.

| Readiness question | Expected reasoning |
|---|---|
| What is the difference between RAM and storage? | RAM is working memory; persistent storage retains data beyond normal power-off. |
| What does VRAM ordinarily mean for a discrete GPU? | Device-local memory, distinct from system RAM in the conventional architecture. |
| Is 16 GB the same as 16 GB/s? | No: quantity versus rate. |
| How many bytes are in eight bits? | One. |
| What is the difference between a GPU's internal memory bandwidth and a host-device link? | They describe different paths, with different resources and rates. |
| What does a driver do? | It helps software and the OS manage and communicate with a device. |

If you cannot explain a prerequisite, revisit the corresponding earlier lesson and record the gap. These are proposed lesson-readiness checks, not verified parent-stage mandatory rules.

### 1.2 Learning outcomes

After the lesson, you should be able to:

- Draw the path from storage to host RAM, through a host-device connection to GPU memory, and back to a host result.
- Describe the responsibilities of application, runtime, driver, host interface, DMA/copy engine, GPU memory controller and compute units.
- Distinguish H2D, D2H and device-local movement; identify PCIe lanes, generation, negotiated width and full-duplex operation.
- Calculate raw directional PCIe rates for Gen1–Gen5 and distinguish encoded line capacity from useful payload throughput.
- Use a stated directional bandwidth to estimate transfer time, and separate dispatch, compute, copy and synchronization-related waiting without double counting.
- Explain pageable versus page-locked host memory conceptually, along with the limits of mapped or shared memory.
- Draw a dependency-aware timeline and identify independent stages that may overlap.
- Explain batching, data residency, offload and topology trade-offs, and propose safe follow-up observations for suspected transfer bottlenecks.

### 1.3 Boundaries and safety

Use paper, a calculator or a trusted installed text editor in the approved learning workspace. All workload sizes, timings and achieved rates in exercises are synthetic unless explicitly marked otherwise. No GPU, programming language, cloud account or paid execution is needed. Do not allocate GPU buffers to reproduce examples, pin host pages, install drivers, modify link settings, change BIOS/firmware, open a computer, disable IOMMU or security controls, stress-test or deliberately exhaust memory. Do not run unfamiliar tools on shared systems. No live command execution is required.

**Evidence labels:** SPEC = published specification; EST = estimate derived from stated evidence/assumptions; SIM = synthetic inputs and their calculations; OBS = directly observed results; UNKNOWN = not established. A mathematically correct estimate is not a hardware measurement. PCIe line rates are technology specifications, not observations of your machine. Keep personal identifiers, hostnames, serial numbers, device UUIDs and unrelated process details out of learning notes.

## 2. Host and device: two physical memory domains

### 2.1 The roles of the components

A **host** is the system that coordinates a device workload. In an ordinary discrete-GPU workstation, the CPU runs the application and supporting software, while the GPU executes suitable device work. System RAM and device DRAM are separate physical pools. A **buffer** is a region of memory used to hold data for some purpose, such as an input array or a result. A model, tensor, image or batch is represented by data in buffers.

| Component | Role in a conventional transfer path |
|---|---|
| Storage device | Supplies persistent input files or model artifacts; not normally the GPU's working memory. |
| CPU and host RAM | Prepare inputs, hold software state, and coordinate submission and output consumption. |
| Application and framework | Decide which operations to request and which data must be available. |
| Compute runtime and driver | Coordinate allocations, mappings, commands, dependencies and completion. |
| Host PCIe root complex / fabric | Routes PCIe transactions between the host memory subsystem and endpoints. |
| PCIe endpoint / GPU interface | Receives and sends link transactions for the device. |
| DMA/copy engine(s), where supported | Move buffers using hardware transfer mechanisms. |
| GPU memory controller | Mediates accesses to device DRAM. |
| GPU execution units | Execute requested arithmetic and other device instructions using accessible data. |

These responsibilities are conceptual. Physical placement, the number of copy engines, and exact software layers differ across systems.

### 2.2 A complete data journey

```text
  HOST SYSTEM                                         DISCRETE GPU
  +---------------------------+                       +-------------------------+
  | Application / CPU         |  commands, status     | Command / work queues   |
  | Framework, runtime, driver| --------------------> | GPU execution resources |
  +---------------------------+  <--------------------| Completion information  |
             |                                        +------------+------------+
             | prepare / consume                                   |
  +----------v----------------+                                    | local data
  | System RAM                |     H2D input bytes                |
  |   host input buffer       |  ==================> +-------------v-----------+
  |   host output buffer      |  <================== | Device DRAM / VRAM       |
  +----------^----------------+     D2H result bytes  | input, output, workspace |
             |                    PCIe / host link    +-------------------------+
      storage / file I/O
             |
       Persistent files
```

The arrows are logical paths; actual link transactions pass through the host/device interfaces, memory controllers and other fabric resources. CPU commands and bulk data need not have physically separate links. Local GPU memory accesses use GPU-local paths, not necessarily PCIe. Storage loading is a separate phase from the host-device copy; caching, storage-direct mechanisms and shared-memory platforms can change the path. The diagram is not a claim that every system must copy through host RAM.

A typical sequence is:

1. Obtain an input file from storage, or receive already prepared input in host memory.
2. Decode or transform it on the CPU as required, producing a host buffer.
3. Establish a suitable device buffer and request transfer or access through the runtime.
4. Ensure input data is available before the GPU consumes it.
5. Execute the device computation. Intermediate values may remain in registers, shared storage, caches or device DRAM.
6. If the host requires the output, request transfer of the result to a host buffer.
7. Establish completion before the CPU consumes or reuses that buffer; optionally write the result to storage.

Steps 3–7 may be queued or coordinated asynchronously; this numbered sequence expresses dependencies rather than a universal timeline of software calls.

### 2.3 Transfer directions

| Direction | Abbreviation | Example |
|---|---|---|
| Host to device | H2D | Prepared image batch into VRAM. |
| Device to host | D2H | Prediction scores returned to CPU. |
| Device to device | D2D | Copy between accessible device buffers; the physical path depends on whether the devices are the same or different. |
| Host to host | H2H | CPU-side copy between host buffers. |

A GPU's read of a local VRAM tensor during computation is not automatically an H2D transfer. Likewise, an SSD read into system RAM is not an H2D copy to the GPU. Count traffic at the boundary being studied.

## 3. PCI Express: the host-device interconnect

### 3.1 What PCIe is and why it exists

PCI Express (PCIe) is a high-speed serial interconnect used to connect devices such as GPUs, SSDs and network adapters. It transports transactions over point-to-point links, often through switches or a root complex. In a typical PC, a GPU is a PCIe endpoint. The root complex connects the PCIe hierarchy to the host processor/memory subsystem. A switch may allow several downstream devices to share upstream capacity.

A **lane** is a pair of directional serial communication paths: one transmit differential pair and one receive differential pair. The two directions can operate simultaneously. A link with x16 width uses 16 lanes, not sixteen bytes per clock and not sixteen total unidirectional wires. Widths such as x1, x4, x8 and x16 describe active or supported lane counts according to context.

```text
                 One lane (conceptual)
     Endpoint A  ====================>  Endpoint B
     Endpoint A  <====================  Endpoint B
                 independent directions

     x4 link = four such lanes in parallel
     x8 link = eight such lanes in parallel
     x16 link = sixteen such lanes in parallel
```

PCIe is **full duplex**: simultaneous traffic in each direction is possible at the link level. This does not guarantee the application can achieve the maximum rate in both directions at once. Host RAM, device DRAM, copy resources, contention and dependencies can constrain concurrent copies.

### 3.2 Generation, negotiated width and topology

A PCIe generation defines signaling and protocol capabilities. The device and its connected port negotiate a supported operating configuration. A physical x16-length slot may be wired for only x8; a Gen5-capable endpoint may operate at Gen4 if the rest of the path supports only that speed. Some devices can lower their current link speed while idle. An idle report is therefore not necessarily the under-load operating state.

Keep these fields separate:

| Field | Meaning |
|---|---|
| Device capability | Maximum advertised or supported generation and width for that endpoint. |
| Slot/port capability | Maximum capability and electrical wiring of the actual connection. |
| Current negotiated link | Speed and width at the time of the observation. |
| End-to-end path | All relevant upstream links, switches and memory resources. |
| Achieved copy rate | Payload bytes divided by the defined elapsed time for an actual copy measurement. |

A maximum field may reflect a particular tool's definition rather than the full platform design. Interpret it with the matching device/tool documentation. Do not infer throughput from slot appearance or a maximum field alone.

```text
 CPU / memory subsystem
          |
      root complex
       /        \
 GPU A link      upstream link
                     |
                  PCIe switch
                   /       \
            GPU B link    SSD link
```

Each downstream link has its own limits. Traffic from GPU B and the SSD that must traverse the same upstream link may compete for that link. Other transactions may follow different routes, depending on the platform. Do not add all downstream maxima and assume the root can deliver the sum. This is a conceptual topology, not a motherboard wiring guide. Multi-GPU routing and peer links are covered later in lesson 14.

### 3.3 Packet and protocol awareness

The CPU does not transmit a continuous stream of useful application bytes with no surrounding information. PCIe transports structured transactions. Headers, error checking, flow control, acknowledgments and other link activity can consume capacity or impose delay. Transaction sizes, read completions, platform behavior and traffic direction affect useful throughput. For this lesson, no protocol packet calculation is required beyond distinguishing raw signaling, line encoding and application payload.

## 4. Reading PCIe bandwidth without double counting

### 4.1 GT/s is not GB/s

GT/s means billions of transfers per second per lane when used as a PCIe signaling rate. Gb/s means billions of bits per second; GB/s means billions of bytes per second. For Gen1–Gen5, the binary NRZ signaling model has one raw bit per transfer, so the numeric raw bit rate in Gb/s per lane matches the GT/s value. This relationship must not be blindly extrapolated to later generations using different modulation and framing.

For Gen1–Gen5 only, in decimal units:

```text
Raw directional bandwidth (GB/s) = rate (GT/s per lane) × lane count / 8
```

The formula uses eight bits per byte and counts one direction. To account for line encoding in the simplified Gen1–Gen5 model, multiply by its coding efficiency:

```text
Line-encoding-adjusted directional rate = raw directional rate × efficiency
Gen1/Gen2 efficiency = 8 / 10
Gen3/Gen4/Gen5 efficiency = 128 / 130
```

Gen1/2 use 8b/10b coding; Gen3–5 use 128b/130b coding. The adjusted value remains a theoretical rate before other overhead. Actual payload throughput is usually lower for real copies. No specific percentage of peak is guaranteed.

### 4.2 Reference table for foundational generations

| PCIe generation | Signaling rate per lane | Encoding | x1 adjusted GB/s, one direction | x8 adjusted GB/s, one direction | x16 adjusted GB/s, one direction |
|---|---:|---|---:|---:|---:|
| Gen1 | 2.5 GT/s | 8b/10b | 0.250 | 2.000 | 4.000 |
| Gen2 | 5 GT/s | 8b/10b | 0.500 | 4.000 | 8.000 |
| Gen3 | 8 GT/s | 128b/130b | 0.985 | 7.877 | 15.754 |
| Gen4 | 16 GT/s | 128b/130b | 1.969 | 15.754 | 31.508 |
| Gen5 | 32 GT/s | 128b/130b | 3.938 | 31.508 | 63.015 |

Rates are rounded to three decimal places. Signaling rates and coding methods are SPEC; the table's bandwidth columns are EST theoretical calculations from them, excluding packet/protocol overhead. They are not guaranteed transfer results. The table deliberately stops at Gen5: Gen6 and subsequent signaling/framing are outside this lesson, not absent from the technology landscape.

### 4.3 Worked example: PCIe Gen5 x16

**Given:** 32 GT/s per lane, 16 lanes, one raw bit per transfer (Gen5).

\[
B_{raw}=\frac{32\times16}{8}=64\text{ GB/s per direction}
\]

If both directions operate at the theoretical raw rate, their sum is 128 GB/s. This is an aggregate raw rate, not 128 GB/s for a single H2D transfer.

\[
B_{encoded}=64\times\frac{128}{130}=63.01538\ldots\text{ GB/s per direction}
\]

The line-encoding-adjusted aggregate would be approximately 126.03 GB/s if both directions were fully occupied, still excluding other overheads. A real copy might use only a fraction of the directional capability. The fraction depends on the system and workload; it is not a fixed property of the generation.

```text
                  Host                 GPU
   raw H2D       64 GB/s  ------------->
   raw D2H       64 GB/s  <-------------

   Combined raw: 128 GB/s across both directions
   Single-direction raw ceiling: 64 GB/s
   Encoding-adjusted one-way rate: about 63.02 GB/s
   Actual one-way application copy rate: UNKNOWN
```

### 4.4 Worked example: a negotiated Gen4 x8 connection

Suppose a hypothetical endpoint advertises Gen5 x16 but the current connection is Gen4 x8. Use the current rate and width for the path's line-rate calculation:

- Raw = 16 × 8 / 8 = 16 GB/s per direction.
- Adjusted = 16 × 128 / 130 ≈ 15.754 GB/s per direction.
- Gen5 x16 adjusted = approximately 63.015 GB/s per direction.
- Ratio of theoretical rates = 63.01538… / 15.753846… = 4.

This is not a diagnosis of a faulty link or a 4× application speedup. It is a comparison of theoretical capabilities at two configurations. The current connection might be limited intentionally by platform wiring, power management or supported hardware. Application speed depends on how much work is actually constrained by the link.

### 4.5 Local GPU bandwidth versus PCIe bandwidth

Lesson 06 described a synthetic GPU memory interface of 512 GB/s. Suppose the same teaching scenario has an assumed achieved host-device payload rate of 16 GB/s. The ratio of these numbers is 32, but one is a theoretical local-memory rate and the other an assumed achieved link rate. They are not matched performance measurements.

For 1.024 GB of traffic, ideal local time at 512 GB/s is 2 ms; an H2D copy at the assumed 16 GB/s takes 64 ms. These describe different paths. A real operation can include both host-device movement and many local DRAM accesses. A high-bandwidth HBM device does not make its PCIe connection equally fast, nor must every tensor access go across PCIe.

## 5. DMA, runtime submission and memory readiness

### 5.1 What Direct Memory Access means

**Direct Memory Access (DMA)** describes mechanisms that permit a device or DMA engine to transfer data to or from memory without the CPU executing a load and store instruction for each byte being moved. The CPU still coordinates the transfer. A DMA-capable device must be able to address the appropriate buffer and must operate under the relevant OS, mapping and access rules.

A useful analogy is a delivery instruction: the CPU arranges a shipment by specifying the source, destination and amount; a transfer mechanism carries it out. The CPU does not personally carry each item. The delivery still uses a route, takes time, requires authorization and needs confirmation that it arrived.

### 5.2 Conceptual transfer sequence

```text
 CPU application
       |
       v
 Runtime / driver ---- establish permitted buffer mappings
       |               (address, extent, direction, lifetime)
       v
 Submit copy request: source -> destination, number of bytes
       |
       v
 Device / copy engine --- PCIe transactions ---> memory interface
       |
       v
 Completion state / event / notification
       |
       v
 Dependent GPU computation or host consumption may proceed
```

Depending on direction and implementation, the device may initiate reads from host memory or send writes to it. An operating system may use an IOMMU (input/output memory management unit) to translate device-visible addresses and constrain accessible memory. The application does not normally manipulate these mechanisms directly. Address translation, permissions, cache visibility and synchronization are all important; exact mechanisms depend on the OS and hardware. DMA is not permission to access arbitrary system memory.

### 5.3 Copy engine versus computation engine

A GPU can have hardware dedicated to moving data and separate execution units for arithmetic. The existence of a copy engine makes certain overlaps possible, but does not imply unlimited or simultaneous copies. Copy engines and execution units can share memory bandwidth, fabric or other resources. Some operations use different transfer implementations, such as execution-unit-driven movement. The term copy engine here describes a common accelerator capability, not a guarantee for every operation or GPU.

### 5.4 Submission is not completion

**Dispatch** means requesting or queuing work for execution. It can involve API processing, validation, queue management and driver overhead. A request may return to the CPU before the GPU has completed it. Such a call is asynchronous with respect to the host.

**Synchronization** establishes required ordering or completion between dependent actions. For example, the GPU must not consume input before it is ready, and the CPU must not consume an incomplete output. Synchronization can expose waiting time; it is not always a separate fixed cost. A host thread waiting for a previously counted copy or kernel is not additional elapsed time on the same timeline. Count distinct overhead only when it is separate and non-overlapping.

```text
 Host thread:   submit copy | submit dependent work | other allowed work | wait/check
 Device work:             [copy completes] -> [compute] -> [output ready]
```

The diagram illustrates asynchronous submission and dependency order, not exact durations. A synchronous API may wait before returning; an asynchronous API's return does not by itself prove readiness or overlap. Exact semantics vary by runtime, memory type and call; this lesson does not teach API usage.

## 6. Pageable, page-locked, mapped and shared memory

### 6.1 Pageable versus page-locked host memory

Ordinary application RAM is often **pageable**: the OS can manage its backing pages, including moving some contents to secondary storage under applicable policies. A **page** is a unit used for memory mapping. Page-locked (also called pinned) host memory is kept resident for the relevant registration/allocation lifetime so that the runtime/device can use stable backing pages under the required mapping rules.

Certain GPU transfer paths use pinned host buffers to avoid or reduce extra staging. An ordinary pageable-buffer copy may require the runtime to copy through pinned staging memory, depending on platform and API. A pinned buffer is still host RAM: it does not turn into VRAM. Pinning can improve transfer performance and is needed for some copy-compute overlap mechanisms; it does not automatically improve all workloads.

| Property | Pageable host memory | Page-locked host memory |
|---|---|---|
| Normal OS memory management | Pages may be pageable, subject to OS policy. | Relevant pages remain resident while locked. |
| GPU transfer | Runtime may stage or synchronize. | May enable more efficient DMA paths. |
| Resource cost | Ordinary host allocation constraints. | Reduces memory the OS can reclaim/page; setup and registration can cost time. |
| Lesson action | No allocation required. | Do not enable pinning or register pages. |

An application should not pin arbitrary amounts of system RAM. Excessive pinning can reduce system responsiveness and increase pressure on other workloads. A later authorized engineering environment is needed to test whether the benefit is worth the resource cost. Do not change your system for this lesson.

### 6.2 Mapped memory and zero-copy awareness

A supported mapped host allocation may be accessible directly by device instructions without an explicit bulk copy into device-local DRAM. This is often called zero-copy in the relevant programming model. It does **not** mean no data moves physically, no waiting occurs or no synchronization is required. A discrete GPU repeatedly reading mapped host data may cause repeated link traffic. Local VRAM reuse may then be preferable if the capacity and copy cost allow it.

Managed memory can provide a common programming abstraction while placement or migration is handled by software/hardware. A shared virtual address space is not proof of a shared physical pool. Revisit lesson 02 if the distinction is unclear. The possible benefits of zero-copy and managed memory depend on access patterns, device coherence, memory mapping and the specific runtime.

### 6.3 Integrated and coherent systems

A CPU and integrated GPU often access common physical RAM. An explicit H2D copy across a discrete PCIe link may therefore be unnecessary. Some accelerator packages also support different coherent or high-bandwidth interconnects. But shared physical memory does not eliminate resource contention, cache traffic, synchronization, permission checks or possible software copies. The discrete-GPU model is the main teaching case, not a universal requirement.

## 7. Transfer-time mathematics and overhead

### 7.1 Fundamental equations

Let D be the number of payload bytes moved and B the rate for that payload and direction. In a simplified constant-rate model:

\[
T_{transfer}=\frac{D}{B}
\]

Use the same unit family in numerator and denominator. With decimal GB and GB/s, the result is seconds. Multiply by 1,000 to obtain milliseconds. With decimal MB and GB/s, the numerical result D(MB)/B(GB/s) is already milliseconds, since 1 GB = 1,000 MB and 1 s = 1,000 ms. This convenient shortcut does not apply unchanged to MiB and decimal GB/s.

When the rate is a raw or line-encoding-adjusted theoretical ceiling, the resulting time is an optimistic lower bound for the stipulated traffic and model. When it is an assumed achieved payload rate, the time is conditional on that assumption. If the rate is measured over the exact same boundary (including copy setup), do not add that setup again.

If a rate models only the sustained portion of a copy, a simple additional fixed overhead L can be included:

\[
T_{copy}=L+\frac{D}{B}
\]

This affine model is instructional. Real small transfers may not follow a constant-rate relationship. The latency component can vary with queue state, mapping, software overhead, hardware and synchronization.

### 7.2 Roadmap worked example: 256 MB input and 64 MB output

**SIM:** 256 MB input, 64 MB output, assumed achieved transfer-phase rate 16 GB/s each way, 2 ms separate dispatch overhead and 10 ms computation. The rates are assumptions for the exercise, not a claim that any particular PCIe generation achieves 16 GB/s. Assume sequential phases, no overlap, input already in RAM, no further preprocessing or postprocessing.

H2D: 256 MB = 0.256 GB.

\[
T_{H2D}=\frac{0.256}{16}\text{ s}=0.016\text{ s}=16\text{ ms}
\]

D2H: 64 MB = 0.064 GB.

\[
T_{D2H}=\frac{0.064}{16}\text{ s}=0.004\text{ s}=4\text{ ms}
\]

Total sequential time:

\[
T_{total}=2+16+10+4=32\text{ ms}
\]

```text
 elapsed (ms)  0    2                    18             28    32
               |----|--------------------|--------------|-----|
 phase         dispatch    H2D (16 ms)     compute        D2H
               2 ms                        10 ms          4 ms
```

The dispatch stage here is placed at the beginning for teaching; in real software the overhead can occur at several submission points. The input transfer must finish before its dependent computation begins; output must be ready before its dependent return copy. The timeline is not a record of GPU calls or profiler output.

- Combined transfer time = 20 ms, or 62.5% of 32 ms.
- Compute phase = 10 ms, or 31.25%.
- Separate dispatch = 2 ms, or 6.25%.
- If compute were twice as fast (5 ms), with all other times unchanged, total = 27 ms. Speedup = 32 / 27 ≈ 1.19×, not 2×.
- If the CPU-only equivalent took 40 ms at the same boundary, GPU-assisted speedup = 40 / 32 = 1.25×. If the CPU-only equivalent took 25 ms, GPU-assisted execution would be slower (25 / 32 ≈ 0.781× speedup).

The CPU timings are independent synthetic alternatives, with identical work and assumed equivalent correctness. Do not compare a GPU kernel's 10 ms to a CPU's end-to-end time and call that an application speedup.

### 7.3 Worked example: 512 MB in one direction

At an assumed achieved payload rate of 16 GB/s, 512 MB / 16 = 32 ms. If a question mistakenly uses the 128 GB/s bidirectional raw rate of Gen5 x16, it gives 4 ms, which is not a valid one-way achieved rate calculation. Even the raw one-direction ceiling of 64 GB/s would give only an optimistic 8 ms bound before overhead. This shows why the metric's direction and evidence matter more than a large number on a spec sheet.

### 7.4 Different H2D and D2H rates

**SIM:** input 300 MB at 12 GB/s; output 60 MB at 6 GB/s; separate dispatch 3 ms; compute 8 ms. Sequential total:

| Phase | Calculation | Time |
|---|---|---:|
| H2D | 300 / 12 | 25 ms |
| D2H | 60 / 6 | 10 ms |
| Dispatch | given | 3 ms |
| Compute | given | 8 ms |
| Total | 25 + 10 + 3 + 8 | 46 ms |

Do not average the two directional rates and apply the average to the total bytes. If you want a combined sequential copy payload rate for these two copies only, it is (0.300 + 0.060) / 0.035 ≈ 10.29 GB/s across the two phases. This derived statistic is not a physical link direction or a one-way specification.

### 7.5 Decimal versus binary sizes

**SIM:** 512 MiB at 16 GB/s. Convert first:

\[
512\text{ MiB}=512\times 2^{20}=536,870,912\text{ bytes}
\]

\[
T=\frac{536,870,912}{16\times10^9}\times1000=33.554432\text{ ms}
\]

The same numeric label 512 MB gives 32 ms. Never silently exchange MB and MiB. If an actual tool reports binary sizes, keep them or convert explicitly.

### 7.6 Fixed copy overhead and batching

**SIM:** Eight 2 MB copies, all in one direction, sustained rate 10 GB/s, separate fixed setup cost 0.1 ms per copy. Assume the data can be packed without additional work for the initial comparison.

- Each copy takes 0.1 + 2/10 = 0.3 ms.
- Eight separate copies take 8 × 0.3 = 2.4 ms.
- One 16 MB copy takes 0.1 + 16/10 = 1.7 ms.
- Saving = 0.7 ms; time ratio = 2.4 / 1.7 ≈ 1.41×.
- If packing/unpacking costs a further non-overlapping 0.9 ms, the batched path takes 2.6 ms, so it loses to the separate-copy path under these assumptions.

The transfer-volume term is identical; batching amortizes setup. Batching can also increase queue delay, memory use and time to the first result. This is why the best batch size depends on the workload and latency objective.

## 8. Data residency, redundant copies and workload placement

### 8.1 Keeping intermediate values on the accelerator

Suppose an input passes through three GPU operations A, B and C. If the CPU does not need the intermediate results, transferring them back and forth is unnecessary in the conventional architecture.

```text
 Repeated copies:
 host input -> GPU A -> host intermediate -> GPU B -> host intermediate -> GPU C -> host result

 Resident intermediates:
 host input -> [GPU A -> GPU B -> GPU C] -> host result
```

The second path still reads/writes GPU-local memory and has software coordination costs. It avoids certain host-device copies, not all data movement. Residency requires enough device capacity and compatible operations. If an operation must run on the CPU, a return transfer or a supported alternative placement may be needed.

**SIM:** each of three stages takes 5 ms compute, 1 ms separate dispatch. Input and final output each 100 MB; intermediate buffers also 100 MB. Assume 10 GB/s both directions, sequential phases, no other overhead. All results are equivalent.

| Plan | Host-device traffic | Copy time | Compute + dispatch | Total |
|---|---:|---:|---:|---:|
| Round-trip per stage | 6 × 100 MB = 600 MB | 60 ms | 18 ms | 78 ms |
| Device-resident intermediates | 2 × 100 MB = 200 MB | 20 ms | 18 ms | 38 ms |

Traffic reduction = 400/600 ≈ 66.67%; total time reduction = 40/78 ≈ 51.28%; modeled end-to-end speedup = 78/38 ≈ 2.05×. The three arithmetic quantities answer different questions. No local memory performance is predicted by the copy count.

### 8.2 Capacity and reuse trade-off

Data residency reduces transfer overhead but requires device allocations. A simplified planning budget for an 8 GiB device might have 5 GiB already occupied and a 1 GiB margin, leaving 2 GiB for additional buffers. If retaining intermediates requires 2.5 GiB of additional simultaneously live allocations, reject that plan by 0.5 GiB rather than trying it. This is synthetic admission reasoning, not an OOM experiment. A different schedule, smaller batch, or fewer live buffers may reduce demand; feasibility must be verified separately.

### 8.3 Break-even reasoning

When a GPU is considered for an operation, compare the same end-to-end boundary. In a toy model, CPU compute takes 1 ms per item; GPU compute takes 0.2 ms per item; transfer and dispatch impose a combined 8 ms fixed overhead for the chosen batch range. Then:

\[
T_{CPU}=n,\qquad T_{GPU}=8+0.2n\quad\text{(ms)}
\]

Equality occurs at n = 10 items. At 8 items, CPU = 8 ms, GPU = 9.6 ms. At 20 items, CPU = 20 ms, GPU = 12 ms. GPU time wins for n greater than 10 in this simplified model. This assumes the overhead is constant within the range and no memory or quality constraint changes. Real copy volume often grows with batch size; model that dependence before drawing a real conclusion. The result is not a universal minimum GPU batch size.

## 9. Copy-compute overlap and dependency-aware schedules

### 9.1 What overlap means

Sequential execution completes each phase before the next begins. Overlap places independent work in the same time interval using suitable resources. For example, while the GPU computes batch A, it might receive batch B. This is a scheduling possibility, not an automatic outcome of an asynchronous call.

A **dependency** is an ordering requirement: B cannot start until the data or condition it needs is ready. A **critical path** is a longest dependency chain in a modeled schedule; its duration is a lower bound on completion time. Resource conflicts can create additional ordering requirements and longer schedules. In the roadmap example, input A → compute A → output A is a dependency chain; these three phases cannot be assumed to overlap for the same complete batch. Splitting work into chunks might introduce different independent operations, but chunking is beyond the implementation scope here.

### 9.2 Two-batch worked timeline

**SIM:** Each batch requires H2D 6 ms, compute 10 ms, D2H 3 ms. Omit dispatch from this isolated example. Assume buffers are distinct, independent batches, separate directional copy resources and compute resources can overlap without slowing each other, and dependencies are correctly enforced.

Sequential execution of two batches: 2 × (6 + 10 + 3) = 38 ms.

One feasible idealized schedule:

| Resource | Batch A interval (ms) | Batch B interval (ms) |
|---|---|---|
| H2D copy | 0–6 | 6–12 |
| GPU compute | 6–16 | 16–26 |
| D2H copy | 16–19 | 26–29 |

```text
 Each character represents 1 ms (A/B identify batches; . = idle).
 H2D:    AAAAAABBBBBB.................
 Compute: ......AAAAAAAAAABBBBBBBBBB...
 D2H:    ................AAA.......BBB

 Time: 0          10        20      29 ms (completion)
```

Batch A finishes at 19 ms; batch B finishes at 29 ms. Total completion time = 29 ms, time saving = 9 ms, speedup = 38/29 ≈ 1.31×. Each batch still needs its own 6, 10 and 3 ms phases. The improved completion time is achieved by overlapping independent work across batches. The above character rows cover the same 29 ms interval (each character occupies a unit interval, not an instant).

The first batch's latency from time zero is 19 ms. Batch B is ready at time zero in this model and completes at 29 ms (its latency from its own H2D start is 23 ms). Throughput over the two-batch window is 2/(0.029 s) ≈ 68.97 batches/s versus 52.63 batches/s for the sequential 38 ms schedule. Do not confuse window-average throughput with steady-state throughput.

Under the same idealized three-resource assumptions, N equal independent batches have a pipeline makespan:

\[
T_N=6+10+3+(N-1)\max(6,10,3)=19+10(N-1)\text{ ms}
\]

For N = 4, makespan = 49 ms versus 76 ms sequential; pipeline fill and drain remain. The long-run interval tends toward 10 ms per batch (100 batches/s) in this model. This expression is not valid if copy directions share a single busy engine, overlap slows down the stages, dispatch dominates, buffers cannot fit, or dependencies change. Do not treat it as a measured GPU throughput formula.

### 9.3 Conditions for possible overlap

- Hardware and runtime support the relevant simultaneous operations.
- Operations have no unresolved dependency on each other's results.
- The runtime can submit work with appropriate ordering and independence (conceptually, distinct streams or queues where needed).
- Host buffers and device mappings meet the API requirements; page-locked memory is commonly needed for specific asynchronous host transfers.
- Enough distinct buffer space exists to prevent overwriting data still in use.
- Shared bandwidth and other resources permit useful concurrency.

A stream is a conceptual sequence of submitted operations with ordering semantics. Exact stream, event and asynchronous copy APIs are deferred to later GPU programming. Do not attempt to implement them now.

### 9.4 A shared-resource counterexample

Suppose a copy and compute stage each take 10 ms when alone. Independent overlap might ideally finish in 10 ms. If concurrent execution makes both take 17 ms due to shared memory contention, overlap still helps compared with 20 ms sequential, but only by 3 ms. If concurrency introduces more overhead and takes 22 ms, it loses. These are synthetic cases. Hardware concurrency is a capability, not proof that a specific application improves.

## 10. Applications, trade-offs and diagnostic reasoning

### 10.1 Where this matters in AI engineering

| Scenario | Typical data path / possible constraint | Reasoning to apply |
|---|---|---|
| Training input pipeline | Storage/network → CPU decoding → host batch → GPU | Determine if input preparation or H2D can keep the accelerator supplied. |
| Image inference | CPU decoding and resizing, GPU prediction, CPU response formatting | Account for the complete request boundary and output-copy needs. |
| Language-model serving | Weights often retained on device; requests and outputs may be small relative to model state | Reuse model allocations where feasible; do not assume every token reloads all weights over PCIe. |
| CPU offload | Selected data lives in host RAM and is transferred or accessed when needed | More usable host capacity may trade off with transfer latency and bandwidth. |
| Multi-accelerator server | Shared PCIe paths, switches or alternative links | Check topology and competing traffic before interpreting rates. |
| Edge / integrated GPU | Shared physical memory or other heterogeneous placement | Do not impose the discrete-copy model universally; check actual platform behavior. |

These are architectural patterns, not recommendations to deploy particular systems. Detailed model training, inference caches, inter-GPU collectives and production benchmarking belong to later lessons.

### 10.2 Engineering trade-offs

| Choice | Potential benefit | Cost or limitation |
|---|---|---|
| Larger batch | Amortized setup and more work per submission | Queue delay, memory demand, time to first result. |
| Resident intermediates | Fewer host-device round trips | Device capacity, supported operations and buffer lifetimes. |
| Mapped host access | Avoid explicit bulk copy in eligible paths | Repeated remote reads, synchronization, mapping requirements. |
| Pinned buffers | Potentially improved transfer or overlap | Host memory pressure and setup cost; not an exercise here. |
| Concurrent copies and compute | Better use of independent resources | More buffers, coordination, contention and uncertain gains. |
| CPU-only execution | Avoid accelerator dispatch and copies | Potentially lower parallel computation throughput. |
| Faster link | Higher theoretical transfer capacity | May not help if compute, storage, CPU or local memory dominates. |

### 10.3 Performance and cost awareness

If an identical job hypothetically occupies one accelerator for 10 minutes at ₹120 per device-hour, compute-only spend is ₹20. If reducing transfer stalls shortens it to 8 minutes and billing is proportional, compute-only spend becomes ₹16, saving ₹4 (20%). This is SIM, not a real cloud price or billing guarantee. Other charges, billing granularity, reserved capacity, output quality and system utilization may change the business result. The authorized learning budget is zero; do not create or rent resources to test these numbers.

### 10.4 Evidence-first diagnosis

A slow workload with a fast GPU does not automatically indicate a PCIe problem. Think in terms of **observed symptom → hypothesis → discriminating observation → verified conclusion**. A hypothesis is a possible explanation, not a finding.

| Symptom (illustrative) | Plausible hypotheses | Safe follow-up evidence to request or inspect |
|---|---|---|
| GPU often idle, application slow | CPU preprocessing, slow storage, transfer wait, request gaps | Authorized existing timeline separating CPU preparation, input availability, copies and compute; no new benchmark required. |
| Link reported x8 instead of x16 | Platform wiring, supported negotiation, power state or link issue | Exact platform specification and existing permitted link report; note timestamp/state. |
| Device-local bandwidth high, H2D rate lower | Different physical paths, payload overhead, contention | Confirm rates use the same units but correctly labeled boundaries; compare applicable link specification. |
| Output buffer appears stale | Completion/ordering issue, incorrect buffer or application bug | Review allowed execution trace and dependency contract; do not repeatedly execute a faulty workload. |
| Increased batch causes memory pressure | More simultaneous buffers, retained intermediates, unrelated usage | Review memory ledger and sanitized existing evidence; reject risky allocations. |
| Device not available to framework | Runtime/build compatibility or visibility policy | Review exact compatibility information; defer configuration changes to authorized work. |

Optional read-only information may come from an already installed GPU inventory utility or system information report, if authorized. On NVIDIA systems, current/max PCIe generation and width may be available in the existing management tool; interpret them according to the installed version, not as measured throughput. AMD and other tools have their own fields and support. On Windows, Linux and macOS the available observations vary; integrated devices may not expose the same PCIe relationship. No specific tool or command is mandatory, and no live inspection is required. If fields are absent, record UNKNOWN. Do not install drivers, alter BIOS, change power settings, or attempt to force link retraining. Escalate suspected hardware issues to the owner of the device.

## 11. Guided practical activity — Trace and budget a transfer pipeline

**Purpose:** Apply the lesson by constructing a diagram, calculating directional rates and transfer times, and evaluating a dependency-aware plan. This is a lesson-level activity, not the later guided laboratory or assessed project.

**Tools:** Paper, calculator, optional trusted text editor, and the existing approved private workspace. Use only the supplied synthetic fixture; no GPU, internet account, administrator privilege or additional expenditure. If a device report is unavailable, all required outcomes remain assessable on paper.

### Step 1 — Draw the architecture

Draw the storage, host CPU/RAM, host input buffer, host output buffer, driver/runtime, PCIe connection, copy engine, VRAM input/output buffers and GPU execution units. Label H2D and D2H directions. Label the GPU-local memory interface separately. Explain why storage-to-host copying is outside the H2D timing boundary.

### Step 2 — Interpret the link

**SIM configuration:** GPU supports Gen5 x16; current negotiated link is Gen4 x8. Use the generation table in section 4. Record raw and line-encoding-adjusted directional rates and theoretical raw two-direction aggregate. Expected: 16 GB/s raw one-way, approximately 15.754 GB/s adjusted one-way, 32 GB/s raw aggregate. Actual payload rate is UNKNOWN. The configuration is fictional; do not infer that a real device is misconfigured.

### Step 3 — Calculate sequential time

**SIM workload:** 240 MB H2D at an assumed 12 GB/s, 60 MB D2H at an assumed 12 GB/s, separate dispatch 3 ms and compute 12 ms; input already prepared. Compute H2D = 20 ms, D2H = 5 ms, total = 40 ms. Transfer share = 25/40 = 62.5%. If compute improves to 6 ms, total = 34 ms and speedup ≈ 1.176×. These are conditional synthetic results; they are consistent with the learning journal's lesson 07 fixture.

### Step 4 — Identify opportunities and dependencies

Imagine two independent batches with 20 ms input, 12 ms compute, 5 ms output. Omit dispatch for this isolated scheduling comparison. Assume separate directional copies and compute resources, enough buffer space and no slowdown. Draw this schedule:

| Resource | A | B |
|---|---|---|
| H2D | 0–20 ms | 20–40 ms |
| Compute | 20–32 ms | 40–52 ms |
| D2H | 32–37 ms | 52–57 ms |

Sequential time = 74 ms, overlapped makespan = 57 ms, time saving = 17 ms. Explain why compute B cannot start at 32 ms even though compute A has finished: B input is not ready until 40 ms. Explain why this hypothetical timeline would need validation before any real workload change.

### Step 5 — Safe planning decision

A synthetic device planning budget has 1.5 GiB of headroom. A proposal to add two buffers of 0.9 GiB each needs 1.8 GiB. Reject the plan by 0.3 GiB. Do not allocate the buffers to see whether the device runs out of memory. Record smaller batches or fewer live buffers as hypotheses for later controlled validation, not commands.

### Step 6 — Evidence record and exit check

Record the date, route (paper/specification), diagram, all calculations with units, assumptions, evidence class SIM or EST as applicable, and what remains UNKNOWN. Use `L07-E01` or your established journal convention. Check your results against the above expected values after making your first attempt; note any incorrect reasoning and correct it. Explain the distinction between raw, encoded and achieved rates; explain DMA without claiming the CPU is absent; explain why asynchronous submission is not proof of concurrent execution. Save only your own sanitized notes. No cleanup beyond your own temporary files is necessary.

## 12. Independent practice questions

Complete the questions before checking the solutions. All numerical workloads and configurations are SIM unless the question explicitly refers to a generation specification. Do not perform any live copy or GPU allocation.

1. Draw a conventional discrete GPU data path, including disk, host input, H2D, device memory, computation, D2H and host output. Identify the local GPU memory path.
2. Explain what DMA does and name two CPU/OS responsibilities that remain.
3. Explain the difference between PCIe generation, lane count and a currently negotiated link.
4. Calculate raw and encoding-adjusted directional rates for PCIe Gen3 x4 (8 GT/s, 128b/130b).
5. Calculate raw and encoding-adjusted directional rates for PCIe Gen5 x16. State its bidirectional raw aggregate and why that aggregate cannot be used for a one-way copy.
6. A Gen4 x16 endpoint operates at Gen3 x8. Compute the ratio of adjusted theoretical one-way bandwidths (maximum endpoint configuration versus current configuration). Does it prove the application is that many times slower?
7. Transfer 512 MB at an assumed 16 GB/s. Compute time in milliseconds. Repeat for 512 MiB using the same rate.
8. Transfer 180 MB at 9 GB/s H2D and 48 MB at 6 GB/s D2H. Add 2 ms dispatch and 15 ms compute. Calculate sequential total and fraction of time in transfers.
9. In question 8, halve compute time. Calculate new total and end-to-end speedup.
10. Six copies each contain 4 MB. At 8 GB/s and 0.15 ms setup per copy (separate from the sustained-rate time), compare separate copies with one packed copy. Assume packing adds no time initially; then add 1 ms packing overhead.
11. A GPU-local peak is 800 GB/s and an assumed achieved H2D rate is 20 GB/s. Calculate the time to move 2 GB across each boundary under the stated rates. Explain why the result is not measured GPU performance.
12. A GPU pipeline has two operations with 200 MB input, 200 MB intermediate and 20 MB output. Calculate host-device traffic with a round trip after each operation versus retaining the intermediate. At 10 GB/s each way, estimate copy times and the saved time; ignore other phases.
13. Explain why page-locked memory may help a transfer, and why excessive pinning can be harmful.
14. Explain why zero-copy does not mean zero physical data movement. Give a situation where repeatedly accessing host memory may be less attractive than retaining data locally.
15. Two independent batches each require 4 ms H2D, 7 ms compute, 2 ms D2H. Assuming independent resources, no overhead and no slowdown, draw one feasible schedule and compute sequential and overlapped completion times.
16. With the assumptions in question 15, calculate ideal makespan for five batches. Why can this calculation fail for real systems?
17. A hypothetical job requires 6 GiB device memory already occupied on a device with 10 GiB total. Reserve 1 GiB; an overlap plan needs two additional 1.6 GiB buffers simultaneously. Determine whether it fits the planning budget.
18. The GPU is idle during a slow workload and an inventory reports a lower current link speed than maximum. Give at least two hypotheses and two safe discriminating observations. Explain why no root cause is verified yet.
19. Explain why a CPU/iGPU shared physical RAM architecture might not need an explicit PCIe H2D transfer, yet still needs memory management and synchronization.
20. A synthetic CPU-only workload takes 1.5 ms per item; GPU compute 0.5 ms per item, and combined fixed overhead 6 ms. Find the break-even batch size, and compare CPU/GPU at 4 and 12 items. State two limits of the model.

## 13. Detailed solutions, misconceptions and formula sheet

### 13.1 Solutions

1. A valid diagram shows storage → host RAM input → H2D link → VRAM input → device compute → VRAM output → D2H → host output. GPU-local memory movement occurs between GPU compute and device memory/cache paths; command/driver coordination should be distinguishable from bulk data. The physical topology may differ for other systems.
2. DMA permits hardware to move bytes without the CPU performing every load/store. The CPU/OS/driver still arrange permitted mappings, submit work, establish lifetimes, coordinate completion and handle errors. Any two suitable responsibilities suffice.
3. Generation sets signaling/protocol capability; width sets lane count. Negotiated link describes operating configuration at an observation time; it can differ from capability, and upstream limits may differ again.
4. Raw: 8 × 4 / 8 = 4 GB/s one-way. Adjusted: 4 × 128 / 130 ≈ 3.938 GB/s one-way. Neither is achieved payload throughput.
5. Raw: 32 × 16 / 8 = 64 GB/s per direction. Adjusted ≈ 63.015 GB/s per direction. Raw aggregate = 128 GB/s both directions; a single directional transfer cannot use the opposing direction as extra same-direction capacity.
6. Gen4 x16 adjusted = 32 × 128/130 ≈ 31.508 GB/s. Gen3 x8 adjusted = 8 × 128/130 ≈ 7.877 GB/s. Ratio = 4. This compares theoretical link rates; application time also depends on bytes moved, compute, other overhead, and actual rates.
7. 512/16 = 32 ms for decimal MB. Binary 512 MiB = 536,870,912 bytes; time = 33.554432 ms. Show the conversion.
8. H2D = 180/9 = 20 ms. D2H = 48/6 = 8 ms. Total = 20 + 8 + 2 + 15 = 45 ms. Copy share = 28/45 ≈ 62.22%.
9. New compute = 7.5 ms; total = 37.5 ms; speedup = 45/37.5 = 1.2×. Do not use 2× for total.
10. Separate: 6 × (0.15 + 4/8) = 3.9 ms. Packed: 0.15 + 24/8 = 3.15 ms; saving 0.75 ms. With 1 ms packing = 4.15 ms, worse than 3.9 ms.
11. Ideal local bound = 2/800 s = 2.5 ms. H2D estimate = 2/20 s = 100 ms. Different boundaries and evidence types; the former is peak-based and the latter assumption-based. Real traffic, latency, contention and software differ.
12. Round trip per operation: 200 + 200 + 200 + 20 = 620 MB; retained: 200 + 20 = 220 MB. Copy times: 62 ms vs 22 ms, saving 40 ms under the assumptions. Intermediate residency requires compatible operations and device capacity.
13. Pinned pages can permit efficient supported DMA/async transfer paths with less staging. Excessive pinning reduces reclaimable host memory and imposes management costs. No allocation is required.
14. Mapped host memory can avoid an explicit staging copy yet still be accessed across a physical fabric. Repeated reads of a large reusable array by a discrete GPU can create repeated remote traffic; a one-time copy to local memory may help if it fits and is supported. Neither path is universally best.
15. H2D A 0–4, B 4–8; compute A 4–11, B 11–18; D2H A 11–13, B 18–20. Sequential = 2 × 13 = 26 ms; overlap = 20 ms. Dependencies respected; speedup 1.3× if requested.
16. 13 + (5−1) × max(4,7,2) = 41 ms. Sequential 65 ms. Shared copy engines, dependencies, limited buffers, dispatch or contention can invalidate the ideal schedule.
17. Headroom = 10−6−1 = 3 GiB. Two buffers need 3.2 GiB; exceeds headroom by 0.2 GiB. Reject without trying to induce OOM.
18. Possible CPU/data starvation, request gaps, idle-state link downshifting, limited platform wiring or other issues. Review existing authorized stage timing and documented current/max link state or platform specs. No timing trace or matched configuration evidence establishes a root cause. Do not change settings.
19. CPU and iGPU can share physical DRAM, removing the need for certain explicit copies between separate pools. Access permissions, cache behavior, resource contention, visibility, software copies and completion ordering still matter. Confirm the specific architecture.
20. Equality 1.5n = 6 + 0.5n → n = 6. For n = 4: CPU 6 ms, GPU 8 ms. For n = 12: CPU 18 ms, GPU 12 ms. Fixed overhead and constant per-item rates are simplified assumptions; capacity, quality, changing transfer volumes and queue delay may invalidate them.

### 13.2 Common misconceptions

| Misconception | Correction |
|---|---|
| A GPU's HBM bandwidth is also its PCIe bandwidth. | These are distinct paths and scopes. |
| Gen5 x16 has 128 GB/s in one direction. | 128 GB/s is the raw two-direction aggregate; one-way raw is 64 GB/s. |
| GT/s always equals useful Gb/s. | Gen1–5 raw binary rate conversion is specific to those signaling methods; encoding/protocol overhead reduce useful rates. |
| A physical x16 slot always runs at x16. | Electrical wiring, negotiation and platform constraints matter. |
| DMA means the CPU and OS do nothing. | Setup, authorization, mapping, coordination and completion still matter. |
| Asynchronous means concurrent. | Submission can return before completion even if device work is serialized. |
| Full duplex guarantees simultaneous peak copy rates. | Other shared resources and dependencies may limit practical concurrency. |
| Page-locked memory is device VRAM. | It is resident host memory; it has separate resource costs. |
| Zero-copy eliminates all movement and synchronization. | It may eliminate a particular explicit copy, not physical access or ordering. |
| Faster kernel always means faster application. | Transfers, dispatch, preprocessing, queues and other stages may dominate. |
| Overlapping everything halves latency. | Dependencies and finite resources limit feasible schedules. |
| Low GPU activity proves a hardware issue. | Multiple explanations require evidence. |

### 13.3 Formula reference

| Quantity | Formula / convention | Conditions |
|---|---|---|
| Raw directional PCIe rate, GB/s | GT/s per lane × lanes / 8 | Gen1–Gen5 binary signaling, one direction. |
| Encoding-adjusted rate | raw × 8/10 or 128/130 | Gen1–2 or Gen3–5 respectively; before other overhead. |
| Raw aggregate full duplex | 2 × raw one-way | Theoretical sum of opposite directions, not one-way. |
| Transfer time | D/B | Matching units, scope and direction. |
| Time in ms from MB and GB/s | D(MB)/B(GB/s) | Decimal units only. |
| Time including fixed setup | L + D/B | L non-overlapping, B sustained-rate component. |
| Sequential stage time | sum of non-overlapping phases | Include storage/CPU/queue etc. only if within boundary; no double counting. |
| Speedup | baseline elapsed / new elapsed | Identical work, quality and boundary. |
| Transfer share | total transfer phase time / sequential total | For non-overlapping stage model only. |
| Ideal pipeline makespan | first batch sum + (N−1) × longest stage | Equal independent batches, one independent resource per stage, no additional overhead or slowdown. |
| Throughput | completed items / elapsed seconds | Specify items, timing window and latency boundary. |
| Planning headroom | capacity − existing occupancy − reserve | Simplified admission; actual allocatable memory UNKNOWN without evidence. |
| Hypothetical spend | device-hours × assumed rate | Excludes other costs unless added explicitly. |

## 14. Closed-book mastery verification and progression

Attempt a new scenario without copying the worked examples. Use paper or a calculator; do not run the workload. The scoring below is a proposed lesson-level learning aid, not a replacement for the module's official project and mastery gates.

| Component | Points | Task |
|---|---:|---|
| Architecture trace | 20 | Draw disk/host/device path, label directional buffers and local memory; explain runtime/driver and DMA. |
| Link interpretation | 20 | For Gen4 x8, derive raw and encoding-adjusted directional rates and identify aggregate limitations. |
| Transfer calculations | 25 | At 10 GB/s H2D, 5 GB/s D2H, transfer 150 MB and 25 MB; add 2 ms dispatch and 8 ms compute. Calculate total and speedup if compute halves. |
| Overlap reasoning | 20 | For two batches with H2D 5 ms, compute 8 ms, D2H 3 ms, draw a feasible idealized schedule and explain constraints. |
| Engineering judgment and safety | 15 | Explain pinned memory, device residency and why a synthetic fit or peak rate does not prove real performance; identify safe next evidence. |
| Total | 100 | |

**Self-check after your attempt:** Gen4 x8 raw 16 GB/s, adjusted about 15.754 GB/s, raw aggregate 32 GB/s. Transfer scenario: 15 ms + 5 ms + 2 ms + 8 ms = 30 ms. Halved compute → 26 ms, speedup 30/26 ≈ 1.154×. Overlap: H2D A 0–5, B 5–10; compute A 5–13, B 13–21; D2H A 13–16, B 21–24. Sequential 32 ms versus idealized 24 ms. Any equivalent feasible schedule with correct dependency and resource accounting is acceptable. The timings are SIM.

Suggested lesson readiness: at least 80/100, with at least half of each component's points (round up), all essential distinctions correct after remediation, and no safety/evidence integrity failure. A written answer should explain assumptions rather than supply an isolated number. If you mislabel theoretical/assumed results as observed, or propose unauthorized configuration changes, remediate irrespective of score. The module's separate formative quiz, project and mastery criteria remain unchanged.

### Remediation and learning journal

| Gap | Revisit |
|---|---|
| Confusion about RAM/VRAM or shared memory | Lesson 02 and section 2/6. |
| Bits/bytes, decimal/binary or bandwidth mistakes | Lesson 06 and sections 4/7. |
| Copy direction or double-counting | Sections 3, 4 and 7. |
| DMA or readiness confusion | Section 5. |
| Incorrect overlap timeline | Section 9; draw dependencies before assigning times. |
| Unsupported performance or compatibility claims | Section 10 and evidence conventions. |

In `learning-notes.md`, complete the lesson 07 entry: own definition, sanitized diagram, first independent calculation, evidence identifier and class, misconception corrected, mastery score and next revisit. Record whether you used only the paper route. Do not claim operational proficiency or actual PCIe throughput from a conceptual exercise.

### Transition to lesson 08

You now understand how data travels to an accelerator and how the transfer boundary affects the time available for computation. Next, `08-matrix-multiplication-and-multiply-accumulate-intuition.md` will explain a central type of arithmetic performed on that data. You will learn row-by-column multiplication, arithmetic operation counts and data reuse by hand. Detailed stream programming, profiling, pinned allocations, topology tuning and distributed execution remain deferred. Move forward only once you can explain the current lesson without notes and have recorded remaining gaps.
