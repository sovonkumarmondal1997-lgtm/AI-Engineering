# 06 — GDDR, HBM and Memory Bandwidth

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `16-GPU-and-AI-Accelerator-Architecture/`  
**Level:** Foundational computer architecture  
**Suggested study time:** 2–3 hours, plus independent practice as needed  
**Previous lesson:** `05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md`  
**Next lesson:** `07-host-device-data-transfer-pcie-and-transfer-overhead.md`

## 1. Purpose, prerequisites and learning outcomes

In the previous lesson, you learned that a GPU has several memory resources. Registers hold small working values, shared memory or LDS supports cooperation, caches provide opportunities for automatic reuse, and device DRAM holds large allocations. This lesson concentrates on the physical DRAM technology and the rate at which data can move between that memory and the accelerator.

Imagine two warehouses. One can hold 8,000 boxes and has a loading system that can move 512 boxes per second. Another can hold 16,000 boxes but moves 300 boxes per second. The second warehouse holds more, while the first can move more boxes per second under the stated conditions. Neither number tells you how long it takes to retrieve a particular box. A GPU has analogous, but distinct, properties: memory capacity, memory bandwidth and memory access latency.

The central engineering question is not simply “Which memory is faster?” It is “Can the workload fit, can its data reach the computation at the required rate, and what other constraints limit the result?” You will answer that question using diagrams, arithmetic and evidence rather than marketing labels.

### 1.1 Prerequisite recall

Revisit module 02 for binary representation and units, module 05 for the general memory hierarchy, module 07 for device interfaces, and lessons 02 and 05 of this module for physical memory pools and GPU-local memory. You need no programming, calculus, machine learning mathematics, GPU ownership or paid service.

| Readiness question | Expected reasoning |
|---|---|
| How many bits are in one byte? | Eight. |
| Is 16 GB the same as 16 GB/s? | No; the former is a quantity, the latter a rate. |
| What is DRAM? | Volatile working memory whose stored information needs periodic refresh. |
| Why might a cache help? | It can serve repeated or nearby accesses without fetching every requested value from a slower layer. |
| Does a discrete GPU ordinarily use the same physical pool as the CPU? | No; conventional discrete devices have their own local memory, although heterogeneous architectures and mapped/managed memory introduce exceptions. |

If a distinction is unclear, revisit the relevant lesson before starting. Record the result in `learning-notes.md`. This is a lesson-level readiness check, not an independently verified parent-stage rule.

### 1.2 What you will be able to do

- Explain GDDR (Graphics Double Data Rate memory) and HBM (High Bandwidth Memory) as DRAM technologies, including their typical physical integration.
- Explain memory controllers, channels, data pins, interface width, per-pin data rate and stacked memory.
- Read capacity, bandwidth and latency as different quantities; distinguish decimal and binary units.
- Derive simplified peak bandwidth from an explicitly stated interface width and effective bit rate, without multiplying a DDR factor twice.
- Calculate theoretical transfer-time bounds and conditional estimates using assumed achieved rates.
- Compare product-specific published specifications using comparable metric boundaries and scope.
- Explain why memory bandwidth is important for AI, why higher bandwidth does not necessarily produce lower latency, and why capacity and performance must be evaluated separately.
- Identify potential memory bottlenecks and propose safe, evidence-based follow-up observations without running a benchmark.

### 1.3 Scope and safety

This is a foundational architectural lesson. Detailed DRAM command timing, signaling circuits, packaging design, performance counters, roofline modeling, PCIe transfer calculations and kernel optimization belong to later study. Matrix and model-training mathematics are also deferred.

All practical work here uses paper, a calculator or an existing trusted text editor. No driver installation, firmware change, hardware disassembly, overclocking, memory stress test, deliberate OOM (out-of-memory error), GPU allocation or cloud provisioning is necessary. Use the module's private workspace and synthetic data; do not collect identifiers or unrelated process information. Stop if an optional information source requires unauthorized access, downloads or payment.

**Evidence convention:** SPEC = published specification; EST = calculation derived from stated evidence and assumptions; SIM = synthetic example, including arithmetic based entirely on synthetic inputs; OBS = directly observed result; UNKNOWN = missing evidence. No timing in this lesson is a live benchmark.

## 2. Memory capacity, latency and bandwidth

### 2.1 Three different properties

| Property | Question answered | Typical unit | Example (SIM) |
|---|---|---|---|
| Capacity | How much can be stored? | B, GB, GiB | 16 GiB |
| Access latency | How long does a defined access take? | ns, µs, ms | 100 ns from request to first response |
| Bandwidth | How much data can move in a defined interval? | GB/s, TB/s | 512 GB/s theoretical |

Latency needs a start and end boundary. Time to first data, time to complete a transfer and time for an application to finish are not interchangeable. Bandwidth also needs a boundary: GPU-local DRAM, cache, a host-device link and a network have different paths and rates.

Throughput is a broad term for a rate of completed work. Memory bandwidth describes a data-transfer rate; application throughput may instead count requests, images or tokens per second. Bytes per second are not requests per second.

### 2.2 Why a wide interface need not reduce access latency

Imagine a truck loading station with an initial preparation delay of 10 seconds. Once ready, it loads 100 boxes per second. A second station has the same preparation delay but loads 200 boxes per second. For 1,000 boxes, a simple sequential model gives 20 seconds versus 15 seconds. For one box, the difference is very small, because preparation dominates.

Real DRAM uses overlapping requests, controllers, scheduling and many other mechanisms; this analogy is not a timing model for real hardware. Its purpose is to show that increasing transfer rate does not necessarily reduce the fixed part of an access.

GPU arithmetic units may need operands from memory before they can execute an instruction. While one group waits, the scheduler may issue work from another ready group, as discussed in lesson 04. Many outstanding independent accesses can help sustain bandwidth, but dependent requests and irregular addresses may still experience latency limitations.

### 2.3 Capacity is not automatically available capacity

A physical device may advertise 16 GB, but runtime availability depends on system or device reservations, current allocations, software policy, device partitioning, allocator behavior and additional workload buffers. The displayed unit also matters. An application requiring 16 GB of model weights does not necessarily fit in a device advertising 16 GB.

A planning margin is an amount intentionally left unused in a budget; it is not a claim that the driver actually reserved that amount. A positive planning margin is not a runtime allocation guarantee.

## 3. Units: from bits and bytes to bandwidth

### 3.1 Decimal and binary quantities

| Unit | Exact quantity |
|---|---:|
| 1 byte (B) | 8 bits |
| 1 MB | 1,000,000 bytes |
| 1 GB | 1,000,000,000 bytes |
| 1 TB | 1,000,000,000,000 bytes |
| 1 MiB | 1,048,576 bytes |
| 1 GiB | 1,073,741,824 bytes |
| 1 TiB | 1,099,511,627,776 bytes |
| 1 Gb/s | 1,000,000,000 bits per second |
| 1 GB/s | 1,000,000,000 bytes per second |
| 1 TB/s | 1,000 GB/s |
| 1 second | 1,000 ms |

Lowercase `b` means bit; uppercase `B` means byte. The difference changes a calculation by a factor of eight. `16 Gb` describes a capacity in bits; `16 Gb/s` describes a rate; `16 GB` describes a capacity in bytes. A rate per data pin must not be treated as the total rate of an interface.

A memory manufacturer may name a device density in gigabits under a particular product convention. Use its specified organization and actual addressable capacity if exact bytes matter. Do not infer exact installed bytes solely from a rounded product label. For all synthetic calculations in this lesson, GB and TB are decimal unless explicitly stated otherwise.

### 3.2 Worked conversion examples (SIM)

**Example A:** 24 Gb/s ÷ 8 = 3 GB/s of equivalent bit-to-byte rate on one data signal. This is not the aggregate GPU memory bandwidth.

**Example B:** 8 GiB = 8 × 1,073,741,824 = 8,589,934,592 bytes = 8.589934592 GB. Conversely, a hypothetical exact 8,000,000,000-byte capacity is approximately 7.451 GiB. These conversions do not imply that an advertised 8 GB accelerator has one particular exact physical byte count.

**Example C:** 5.3 TB/s = 5,300 GB/s, while 5.3 TiB/s = 5.3 × 1,024 GiB/s = 5,427.2 GiB/s. They use different units. Do not use a factor of 1,024 to convert decimal TB/s to GB/s.

**Check yourself:** Convert 40 Gb/s to GB/s; convert 2.4 TB/s to GB/s. Answers: 5 GB/s; 2,400 GB/s.

## 4. How a memory interface works

### 4.1 From a load instruction to DRAM

A simplified path for a GPU-local memory read is:

```text
GPU execution group
        |
        v
Load/store machinery and address handling
        |
        v
Cache lookup (where applicable)
        |
        | request requires DRAM service
        v
Memory fabric and controller(s)
        |
        v
DRAM channel / bank / selected memory location
        |
        | returned data
        v
Cache or other return path --> destination operand
```

This is a logical trace, not a universal literal wiring diagram. Some accesses bypass particular caches; multiple requests may be combined; different architectures use different controller and fabric arrangements.

The memory controller accepts requests and coordinates DRAM access. DRAM contains arrays of storage cells organized into structures such as banks and rows. The controller manages command ordering, timing constraints, refresh, and movement of read and write data. Banks and channels allow some work to proceed concurrently, subject to hardware restrictions. The memory technology determines the electrical and organizational interface available to the controller, but the controller and workload determine how much of its capacity to transfer data is useful in practice.

### 4.2 Channels, data pins and interface width

A **channel** is a memory communication subdivision with its own defined resources and command/data organization. A **data pin** (often described as DQ) carries data signals. Some connections are used for commands, addresses, clocks, power and other functions; not all physical package connections count toward data-interface width.

**Interface width** counts the aggregate data-bit positions of a defined interface. In a simplified example, a 256-bit interface can represent 256 bits of data in one full logical transfer across its width. This corresponds to 32 bytes. The actual transaction granularity of a GPU memory access need not be 32 bytes; access granularity, bursts and protocol details are separate.

```text
Illustrative 128-bit aggregate data interface (SIM)

GPU memory controller complex
  |-- 32 data bits --> memory component / segment A
  |-- 32 data bits --> memory component / segment B
  |-- 32 data bits --> memory component / segment C
  `-- 32 data bits --> memory component / segment D

Aggregate data width = 32 + 32 + 32 + 32 = 128 bits
```

This model assumes independent, active interface segments and a uniform bit rate. Actual components can contain multiple channels; one component's data width is not necessarily a channel width. Some devices use different memory organizations or inactive interfaces. Use the stated aggregate data width rather than guessing from the visible number of chips.

### 4.3 Data rate per pin versus clock frequency

A bit rate of 16 Gb/s per pin means that the interface can communicate 16 billion data bits per second per active data signal under the stated operating conditions. It is not a statement that the DRAM core or GPU runs at 16 GHz.

For a simplified binary double-data-rate interface, two transfers can occur per reference clock cycle (one on each edge). A hypothetical 1 GHz reference clock with two one-bit transfers per cycle yields 2 Gb/s per pin. Actual GDDR and HBM clock domains, prefetch arrangements and signaling methods are more complex. Multi-level signaling may carry more information per symbol; symbol rate (baud), transfer rate (GT/s) and bit rate (Gb/s) cannot be substituted without knowing the signaling convention.

**Critical rule:** If the specification already supplies the effective bit rate per pin, use it directly. Do not multiply by two again because the technology name contains DDR. Only derive a rate from a clock if the relevant clock domain and bits transferred per cycle are explicitly known.

## 5. GDDR — Graphics Double Data Rate memory

### 5.1 What GDDR is

GDDR is a family of DRAM technologies developed for high-throughput graphics and related data-intensive computation. It is also used in some compute accelerators and other systems. Common generation names include GDDR6, GDDR6X (a related technology with different signaling), and GDDR7. A generation name alone does not specify capacity, interface width, configured rate or realized performance.

In a conventional discrete graphics card, GDDR memory packages are mounted on the printed circuit board (PCB), connected to the GPU's memory interfaces through board traces. The packages contain DRAM, not independent general-purpose GPUs. The physical arrangement and number of components vary by board and memory configuration.

### 5.2 Conceptual physical integration

```text
Conventional discrete GPU board (top-down, conceptual)
+-------------------------------------------------------+
| PCB                                                   |
|  [GDDR]     [GDDR]     [GDDR]     [GDDR]              |
|       \         |        |         /                 |
|        +---------------------------+                  |
|        | GPU package               |                  |
|        | compute + memory control  |                  |
|        +---------------------------+                  |
|       /         |        |         \                 |
|  [GDDR]     [GDDR]     [GDDR]     [GDDR]              |
+-------------------------------------------------------+
      Data paths run between GPU and memory packages.
```

This is not a teardown diagram, pinout or claim that every board has eight chips. GDDR packages can themselves contain multiple dies depending on the product. Unlike the typical HBM integration described later, the defining architectural picture here is high-rate board-level memory links to separate packages.

### 5.3 Why GDDR delivers high bandwidth

GDDR combines multiple data connections with high effective signaling rates. For example, if eight independent 32-bit segments together form 256 bits and each signal carries 16 Gb/s, the arithmetic peak is 512 GB/s. Increasing the number of active data connections or raising the effective bit rate increases this ideal aggregate rate, assuming the other quantity is unchanged.

High-rate board routing imposes signal-integrity, power and thermal design constraints. Memory controllers and the PCB must be designed for a particular memory technology; a user cannot simply replace GDDR with HBM, or install a newer GDDR generation as if it were an ordinary interchangeable RAM module. Even when capacity could theoretically increase, controller addressability, physical design and firmware compatibility constrain real products.

### 5.4 Typical applications and limitations

GDDR is widely used for graphics, image processing and parallel numerical computation. It can be a good engineering option where a device's capacity, bandwidth, compute capability, software support and total cost meet the workload requirements. A consumer GPU is not automatically unsuitable for AI, and a GDDR device is not automatically less useful than every HBM device.

Potential design trade-offs include board space, high-speed signal routing, power consumption and the attainable interface width. The actual system cost, temperature and performance cannot be deduced from the memory name alone. Do not modify memory frequency or cooling to test these ideas.

## 6. HBM — High Bandwidth Memory

### 6.1 What HBM is

HBM is a DRAM technology that integrates memory dies in vertical stacks and uses many parallel data connections. The stacks are typically packaged close to a processor. Terms such as HBM2, HBM3, HBM3E and HBM4 describe technology families or generations; exact widths, rates, stack heights and capacities vary by generation and implementation.

A **die** is a piece of semiconductor containing integrated circuits. A **stack** combines multiple dies in a vertical arrangement. Through-silicon vias (TSVs) provide electrical connections through silicon layers; microbumps or other bonding structures connect layers. An interposer or other advanced packaging structure can connect the processor to the memory stacks. These are conceptual descriptions: exact packaging, base dies and bonding technology depend on the product.

### 6.2 Physical organization

```text
Illustrative HBM system-in-package (side view)

    HBM stack A               GPU / accelerator          HBM stack B
   +------------+             +------------------+       +------------+
   | DRAM die 3 |             |                  |       | DRAM die 3 |
   | DRAM die 2 |             | Compute and      |       | DRAM die 2 |
   | DRAM die 1 |             | memory control   |       | DRAM die 1 |
   | base layer*|             |                  |       | base layer*|
   +------------+             +------------------+       +------------+
        ||||                         ||||                     ||||
  ====================================================================
         Short, wide package-level interconnect / interposer example
  ====================================================================
                       Package substrate / board

  * Base-layer structure and stack height are implementation-dependent.
  Vertical connections inside the stacks are not drawn to scale.
```

The memory stacks are drawn beside the GPU, not stacked on top of the GPU die. This is a common conceptual arrangement, not a rule covering every advanced packaging design. The number of stacks in the illustration is not a device specification.

### 6.3 Why HBM can achieve very high aggregate bandwidth

A wide memory interface allows many bits to be communicated in parallel. Even if the rate per signal is lower than that of a particular GDDR interface, the much larger aggregate width can yield greater bandwidth. Short package-level connections also provide opportunities for improved energy efficiency per transferred bit.

Consider a purely synthetic HBM-like stack with 1,024 data bits at 6.4 Gb/s per pin. Its simplified peak is 819.2 GB/s. Four independent stacks with identical active interfaces give an arithmetic aggregate of 3,276.8 GB/s. That total is conditional on the assumed configuration; it is not a specification of HBM in general or any named accelerator.

Adding dies to a stack can increase storage capacity without proportionally increasing external interface width. A taller stack is not automatically a wider interface. Adding independently connected stacks can increase both capacity and aggregate width, but only where the processor and package support that arrangement.

### 6.4 Typical applications and trade-offs

HBM is useful for accelerators that repeatedly access large volumes of numerical data, including large-model training and inference, scientific computing and memory-intensive data analytics. Its compact, high-bandwidth integration can help reduce data movement energy and sustain computation.

Advanced packaging adds engineering complexity, manufacturing constraints, thermal challenges and potential cost. Higher bandwidth per watt of memory traffic does not mean lower total system watts; a powerful accelerator can consume substantial power. Nor does higher peak bandwidth guarantee lower access latency or higher application throughput. The correct choice depends on the complete hardware/software system and workload.

## 7. Comparing GDDR and HBM

| Dimension | Typical GDDR implementation | Typical HBM implementation |
|---|---|---|
| Placement | Separate memory packages connected over board-level traces | Vertically stacked DRAM near processor in advanced package |
| Interface strategy | High rate per signal across an aggregate interface | Very wide parallel interfaces, short package paths |
| Capacity | Determined by device organization and number/density of components | Determined by stack density, stack count and system design |
| Bandwidth | Depends on width and configured effective rate | Depends on stack interfaces, count and configured effective rate |
| Energy | High-rate signaling and board routing influence consumption | Short wide links can reduce energy per transferred bit |
| Integration | Board design and controller compatibility constraints | Advanced packaging, stack integration and thermal constraints |
| Typical use | Graphics and some AI/compute devices | High-performance computing and data-center AI, among others |
| Universal performance ranking? | No | No |

**A numerical comparison (SIM):**

- GDDR-like interface: 256 bits × 16 Gb/s per pin ÷ 8 = 512 GB/s.
- HBM-like interface: 1,024 bits × 6.4 Gb/s per pin ÷ 8 = 819.2 GB/s.
- The HBM-like example has 40% of the per-pin rate but four times the width; aggregate bandwidth is 1.6 times as large.

The example compares hypothetical interfaces, not equal-cost products or measured workloads. Actual configurations can reverse an assumed ranking. Some integrated GPUs use shared system DRAM rather than GDDR or HBM, and some heterogeneous processor packages share HBM. Memory technology does not by itself establish whether memory is private, shared or coherent; recall lesson 02.

## 8. Calculate theoretical bandwidth

### 8.1 Formula and derivation

Let W be the aggregate data-interface width in bits (equivalently, the number of active one-bit data positions in the simplified model), and R be the effective data rate per position in Gb/s. Assume uniform rate across all positions and that the stated interface can transfer data at that rate simultaneously.

```text
Aggregate rate in gigabits/s = R × W

Peak theoretical bandwidth in GB/s = (R × W) / 8
```

Dividing by eight converts bits to bytes. No additional decimal multiplier is necessary because R is already expressed in billions of bits per second and the result uses billions of bytes per second.

If interfaces differ in width or rate, calculate each defined segment's rate and add only simultaneously usable, independent interfaces within the relevant boundary. Do not sum a per-device total with its constituent per-stack totals; that double-counts the same resource. Nor should you multiply the bandwidth by two to count both reading and writing unless a documented independent directional interface and metric explicitly justify that calculation.

### 8.2 Roadmap worked example: 16 Gb/s × 256 bits (SIM)

1. Data width: 256 bits.
2. Effective bit rate: 16 Gb/s per data position.
3. Aggregate bit rate: 16 × 256 = 4,096 Gb/s.
4. Divide by eight: 4,096 ÷ 8 = **512 GB/s**.
5. In decimal TB/s: 512 ÷ 1,000 = 0.512 TB/s.

This is the theoretical transfer rate for the assumed memory interface, not the rate of reading a specific file from storage or sending a tensor across PCIe.

### 8.3 Changing one variable (SIM)

| Scenario | Effective rate per pin | Width | Peak GB/s |
|---|---:|---:|---:|
| A | 16 Gb/s | 256 bits | 512 |
| B | 20 Gb/s | 256 bits | 640 |
| C | 16 Gb/s | 128 bits | 256 |
| D | 20 Gb/s | 128 bits | 320 |

Scenario B increases rate by 25% relative to A. Scenario C halves width and therefore halves the arithmetic peak. Scenario D has a higher per-pin rate than A but lower aggregate peak because its interface is narrower. This is why reading only the memory-speed number in a specification can mislead.

### 8.4 Multiple independent stacks (SIM)

Assume four stacks, each with an explicitly defined 1,024-bit interface, 6.4 Gb/s per pin and 24 GB capacity. Each stack contributes 819.2 GB/s. Total modeled width = 4 × 1,024 = 4,096 bits; arithmetic bandwidth = 3,276.8 GB/s = 3.2768 TB/s. Total installed capacity under these synthetic assumptions = 96 GB.

The width and speed are sufficient for the bandwidth equation, but not for the capacity equation. Capacity required another input, 24 GB per stack. Neither calculation establishes allocatable memory, peak compute performance or real application speed.

### 8.5 Reverse calculation (SIM)

A hypothetical interface has 384 data bits and a peak of 960 GB/s. If the rate is uniform and the simple formula applies:

```text
R = (960 × 8) / 384 = 20 Gb/s per pin
```

An engineering cross-check of a published product table can use this relationship. A mismatch might indicate rounding, a different metric boundary, a misunderstood clock or signaling convention, or a source error. Investigate rather than silently replacing published data.

## 9. Transfer time, effective bandwidth and traffic

### 9.1 The data-size/rate equation

For a known amount of traffic D in GB and a stated transfer rate B in GB/s, the idealized transfer time is:

```text
T_seconds = D / B
T_milliseconds = (D / B) × 1,000
```

At a theoretical maximum, this is an optimistic lower bound for servicing the specified traffic through that interface, assuming the traffic really traverses it and no rate beyond the defined maximum is possible. At an assumed achieved rate it is a conditional estimate, not an observation. A small request may not reach the sustained rate at all. A cached operation may require less DRAM traffic than its logical input size; in that case a bound calculated from the logical size is not a valid DRAM lower bound.

### 9.2 Original roadmap example (SIM)

Assume 1.024 GB of traffic must traverse the interface:

| Rate assumption | Calculation | Modeled time |
|---|---|---:|
| Peak 512 GB/s | 1.024 ÷ 512 × 1,000 | 2 ms |
| Assumed achieved 256 GB/s | 1.024 ÷ 256 × 1,000 | 4 ms |

Halving the rate doubles the transfer-only time under identical traffic assumptions. It does not necessarily double the full program time because other work may be present or may overlap the transfer.

**Unit trap:** 1.024 GiB is not 1.024 GB. If the traffic is 1 GiB and the assumed rate is 512 GB/s, the decimal traffic size is 1.073741824 GB. The time is about 2.09715 ms, not exactly 2 ms.

### 9.3 Reads, writes and logical effective bandwidth

A computation that reads 2 GB and writes 1 GB has 3 GB of logical read/write payload, not 2 GB. If its hypothetical elapsed time is 10 ms, its modeled effective bandwidth is:

```text
(2 + 1) GB / 0.010 s = 300 GB/s
```

This calculation is based on the logical payload and chosen timing boundary. It is distinct from actual transactions at the DRAM interface, which may differ due to cache hits, write policy, transaction granularity, redundant fetches and other behavior. The same metric name can have different definitions in vendor tools or product marketing; always read the definition.

For a second synthetic scenario, 400 GB/s is the defined theoretical DRAM peak and physical DRAM traffic of 2 GB is assumed to complete in 10 ms. The corresponding modeled physical throughput is 200 GB/s, or 50% of that peak. The numerator and denominator share the same interface boundary and units. This remains synthetic, not an actual bandwidth-utilization measurement.

If a cache-served operation reports 600 GB/s of logical effective payload on a device with a 400 GB/s DRAM peak, it does not prove that the DRAM interface exceeds its specification. Comparing those different metrics as if they were identical is invalid.

### 9.4 Why achieved bandwidth differs from theoretical peak

- Refresh and DRAM command timing consume opportunities to transfer data.
- Address patterns may distribute traffic unevenly across memory channels or banks.
- Read/write direction changes and contention can introduce delays.
- Small or dependent requests may not provide enough concurrent work.
- Misaligned or scattered accesses can increase transaction traffic relative to useful bytes, as in lesson 05.
- Caches and data reuse can reduce required DRAM accesses; this can improve application performance without increasing physical DRAM bandwidth.
- Actual configured clocks, power/thermal restrictions and other workloads affect conditions.

None of these explanations establishes a root cause for a real system. A numerical ratio based on different counters, windows or boundaries is not valid evidence. Do not intentionally stress the GPU to investigate.

### 9.5 Memory bandwidth versus the host-device link

```text
Host RAM  <--- host-device link --->  GPU local DRAM
                                           |
                                     memory interface
                                           |
                                      GPU computation
```

A device with 512 GB/s of local DRAM bandwidth does not necessarily move data from host RAM at 512 GB/s. The host-device interconnect is a separate communication path, with its own rate, protocol and dependencies. Lesson 07 will explain this in detail. In an integrated or coherent heterogeneous system the topology may differ; identify the actual path before choosing a rate.

## 10. Read real specifications without confusing them with measurements

The following are selected manufacturer-published specifications (SPEC), recorded for the named configurations on 2026-12-03. They are historical examples for learning, not a current-product ranking or buying recommendation. Preserve the capacity labels as published; exact usable bytes require independent environment evidence.

| Exact product/configuration | Memory technology | Published capacity | Published local memory bandwidth |
|---|---|---:|---:|
| AMD Radeon RX 7900 XTX | GDDR6 | 24 GB | Up to 960 GB/s |
| NVIDIA H100 SXM | HBM3 | 80 GB | 3.35 TB/s |
| AMD Instinct MI300X | HBM3 | 192 GB | 5.3 TB/s |

The RX 7900 XTX example has a published 384-bit memory interface and an effective memory speed of up to 20 Gb/s per data pin. Applying the simplified formula yields 960 GB/s, consistent with the published physical memory bandwidth. AMD separately lists an effective memory bandwidth figure of up to 3,500 GB/s for this product; that is not the physical DRAM interface peak. Do not substitute it into the peak DRAM transfer equation or compare it directly with the H100 SXM or MI300X physical memory bandwidth.

The H100 SXM figures refer to one device, not H100 NVL or a whole eight-GPU server. The MI300X figures refer to one accelerator, not the aggregate capacity of an eight-device platform. A published rate may be rounded; retain the displayed precision rather than inventing additional digits.

### 10.1 Comparative worksheet (EST)

Using the published values and a hypothetical identical 13.4 GB of actual DRAM traffic, with decimal units and no other delays:

| Product | Peak expressed in GB/s | Optimistic transfer bound |
|---|---:|---:|
| RX 7900 XTX | 960 | 13.4 / 960 × 1,000 ≈ 13.96 ms |
| H100 SXM | 3,350 | 13.4 / 3,350 × 1,000 = 4 ms |
| MI300X | 5,300 | 13.4 / 5,300 × 1,000 ≈ 2.53 ms |

The MI300X-to-H100 SXM advertised capacity ratio is 192/80 = 2.4. The published local bandwidth ratio is 5.3/3.35 ≈ 1.58. Neither ratio proves a corresponding model throughput ratio. Actual traffic, software ecosystem, arithmetic precision, kernel implementation, device availability, workload shape and achieved rates are not specified here.

Notice that these estimates combine SPEC values with a synthetic traffic assumption, so classify them as EST, not SPEC or OBS. All actual workload timings, usable capacities and compatible installed frameworks are UNKNOWN.

### 10.2 Specification-reading checklist

When reviewing any memory specification:

1. Record manufacturer, exact SKU and form factor, date, and whether the value describes one component, one stack, one device or an aggregate system.
2. Identify memory type, capacity label, interface width (if published), effective bit rate (if clearly defined), and local peak bandwidth.
3. Preserve the units, qualifiers such as “up to,” rounding and any footnotes.
4. Separate DRAM physical bandwidth from cache-adjusted figures, interconnect rates and measured workload throughput.
5. Cross-check compatible units and arithmetic if sufficient fields are provided. Mark ambiguous fields UNKNOWN; do not infer undocumented rates from a clock label.
6. Identify whether the application actually needs the advertised capacity and rate. Treat actual runtime availability, compatibility and measured performance as UNKNOWN until independently established.

## 11. Engineering applications, trade-offs and diagnostic reasoning

### 11.1 Capacity-bound, bandwidth-bound and compute-bound scenarios

A **capacity constraint** occurs when necessary simultaneous allocations exceed a defensible available-memory budget. A **bandwidth constraint** occurs when the rate of movement of data limits progress. A **compute constraint** occurs when arithmetic execution is the limiting resource. Real workloads can also be limited by latency, host processing, synchronization or other factors, and the dominant constraint can change across phases.

Consider two synthetic devices:

| Device | Capacity | Theoretical local bandwidth | Conservative planning limit |
|---|---:|---:|---:|
| A | 8 GB | 512 GB/s | 6 GB |
| B | 16 GB | 300 GB/s | 12 GB |

A workload requiring 10 GB simultaneously fails the planning admission for A and conditionally fits B with 2 GB remaining. A's greater bandwidth is irrelevant to the rejected plan unless the workload is safely redesigned. For a different workload requiring only 4 GB of allocations and 6 GB of actual DRAM traffic, both may fit; ideal transfer bounds are approximately 11.72 ms on A and 20 ms on B. The total traffic can exceed the simultaneous allocation size because the same memory may be accessed repeatedly. These bounds cannot prove which device finishes the complete workload sooner.

A bandwidth-bound workload often involves moving many bytes for relatively little arithmetic. For example, an elementwise transform that reads each input once and writes one output may require substantial traffic compared with its arithmetic. A compute-heavy calculation that reuses operands many times may instead spend much of its time performing arithmetic. Lesson 08 will introduce matrix arithmetic; module 17 will formalize more systematic performance analysis. No detailed roofline modeling is required here.

### 11.2 AI applications

| Application | Why memory matters | Additional factors to investigate |
|---|---|---|
| Large-language-model generation | Repeated access to model weights and request-specific state can make data movement important | Model architecture, batch size, sequence length, caching, precision, software |
| Model training | Weights, gradients, saved intermediate values, optimizer state and buffers use capacity and bandwidth | Training algorithm, arithmetic intensity, communication, software support |
| Embedding lookup and recommendation | Irregular accesses to large tables may have weak locality | Cache behavior, access distribution, host/device placement |
| Image or video transforms | Large data streams can require repeated reads and writes | Resolution, format, arithmetic, storage and decoding throughput |
| Numerical simulations | Large arrays may be read and updated over many iterations | Data reuse, dependency patterns, numerical accuracy, communication |

Model weights are stored numerical parameters; inference uses existing parameters to produce outputs, while training updates parameters according to data and an optimization procedure. These are introductory definitions only. Lesson 15 and later ML curricula cover sizing and training in depth.

### 11.3 Cost and power awareness

More bandwidth can reduce elapsed time for some workloads, potentially reducing device-hours or increasing requests served per device. But a higher-bandwidth device can also cost more per hour, and a workload that is not bandwidth-limited might gain very little.

**Synthetic cost comparison:** A completes a hypothetical workload in 3 hours at an assumed ₹100/device-hour; B completes it in 2 hours at ₹180/device-hour. Compute-only costs are ₹300 and ₹360 respectively. B is faster under these assumptions but more expensive for that workload. This ignores storage, networking, idle time, billing increments, service quality and other expenses. These are not market prices and no spending is authorized.

**Synthetic energy comparison:** If a memory subsystem hypothetically consumes 5 pJ per transferred bit, then 10^12 bits would require 5 joules for that defined energy component. This follows from 1 pJ = 10^-12 J. It excludes GPU computation, idle power, cooling and other system resources. Energy per bit cannot be converted into total board power without an appropriate traffic rate and measurement boundary. Do not compare different vendor power labels as though they were observed workload power.

### 11.4 Evidence-based troubleshooting (conceptual)

| Symptom or supplied evidence | Plausible hypotheses | Safe next question or observation |
|---|---|---|
| Workload memory requirement exceeds planning limit | Insufficient device capacity; additional buffers omitted | Review explicit memory ledger and units; reject unsafe allocation; consider a later authorized workload redesign |
| Low achieved bandwidth in a supplied trace | Small requests, irregular access, cache effects, limited concurrency | Check which metric, traffic boundary, window and workload the trace represents |
| High allocated VRAM but slow application | Data starvation, compute bottleneck, memory traffic or other waiting | Separate capacity from activity; inspect authorized end-to-end timing if already available |
| Higher published memory bandwidth but slower supplied application result | Different precision, compute resources, software or actual traffic | Verify workload equivalence and metric definitions before concluding anything |
| Tool displays a different capacity than a data sheet | Different units, partition, reservations or SKU | Verify identity and unit; keep both records instead of replacing one |

Do not install profiling tools, trigger memory exhaustion, change clocks, run a benchmark or access a shared machine without authorization. If no direct observations exist, label the diagnosis as hypotheses. Module 17 and lesson 16 will teach more detailed performance and diagnostic methods.

## 12. Guided practical activity — Compare memory layouts and calculate bandwidth

**Purpose:** Practise reading memory-interface specifications and calculating rates without confusing capacity, transfer bounds and measured performance. This is a lesson-level activity, not the later guided module lab or assessed project.

**Tools and environment:** Paper or existing text editor and calculator; supplied tables only. Zero incremental cost. No GPU, internet account, software installation, command execution, hardware access or paid resources required. Optional public specification reading is permitted if available; no login or hardware configuration changes. Use synthetic scenarios, never private workload information.

### Step 1 — Draw two memory layouts

Draw a GPU package with four separate GDDR packages on a PCB. Then draw a GPU package beside two conceptual HBM stacks. Label the controller, the DRAM, the aggregate data interface, and the GPU computation. On the HBM drawing, distinguish the vertical die connections from the GPU-to-stack package interconnect. Do not label the drawing as a literal diagram of a named product.

**Expected result:** Two readable conceptual diagrams, one showing board-level memory packages and the other showing stacked memory and a wide package interface. Write one sentence about why both architectures still have controllers and DRAM access latency.

### Step 2 — Calculate a synthetic GDDR interface

Use 16 Gb/s per data pin and 256 data bits. Record the arithmetic peak in GB/s, TB/s, and the ideal time for 1.024 GB at peak and at an assumed 50% of peak. Show units at each step.

**Expected (SIM):** 512 GB/s; 0.512 TB/s; 2 ms and 4 ms. State that no hardware measurement was conducted.

### Step 3 — Calculate a synthetic HBM configuration

Use two independent stacks, each with a 1,024-bit data interface, 6.4 Gb/s per pin and 24 GB capacity. Calculate per-stack bandwidth, device aggregate bandwidth and total installed capacity under these assumptions.

**Expected (SIM):** 819.2 GB/s per stack; 1,638.4 GB/s aggregate (1.6384 TB/s); 48 GB capacity. The total interface width is 2,048 bits. Do not treat the configuration as a named product specification.

### Step 4 — Interpret real published specifications

Use the three product rows in section 10. Record exact variant, capacity, rate, unit, technology and SPEC class. Choose H100 SXM and MI300X for the comparison required by the module lab's later roadmap. Calculate the advertised capacity ratio and published physical bandwidth ratio. Record the assumed 13.4 GB transfer bounds as EST.

**Expected:** 2.4 capacity ratio, about 1.58 bandwidth ratio, 4 ms and about 2.53 ms optimistic bounds. Actual runtime memory, achieved bandwidth and workload performance remain UNKNOWN.

### Step 5 — Make a safe planning decision

Two synthetic devices have planning limits 10 GB and 20 GB. A hypothetical workload requires 12 GB of weights, 2 GB of other buffers and 1 GB of margin, for a total of 15 GB. Assume all values use the same unit and that the planning limits are defined before subtracting this workload-specific margin; count the margin only once. Decide whether each plan can be admitted. Explain why the second is still conditional.

**Expected (SIM):** First rejected (5 GB short), second conditionally fits (5 GB remains). Do not run a workload to prove the answer.

### Step 6 — Diagnose misleading metrics

A supplied synthetic table contains “logical effective bandwidth 600 GB/s” and “physical DRAM peak 400 GB/s.” Write why dividing the former by the latter does not prove 150% physical DRAM utilization. Identify the metric boundaries and state what physical traffic evidence is missing.

**Expected:** Logical payload can differ from physical transactions and caches may serve data. The ratio uses unlike quantities. Actual physical traffic and matched elapsed time are UNKNOWN.

### Step 7 — Save evidence and repeat independently

Use `learning-notes.md`, lesson 06. Record the date, route, diagrams, assumptions, first attempt, calculated results, corrections, evidence identifiers and learning gaps. Use the existing private workspace. Keep specification provenance in the learner's evidence record when consulting a specification; do not paste unrelated device identifiers or private information.

For the journal's independent exercise, use 14 Gb/s per pin and 256 bits and calculate ideal time for 0.896 GB. Attempt it before consulting the answer. Expected: 448 GB/s; 2 ms. Explain why installed capacity and measured elapsed time cannot be inferred from the equation. Mark the journal status only after an independent correct explanation.

## 13. Independent practice, solutions and misconceptions

### 13.1 Questions (attempt without reading the answers)

All fictional configurations and workload timings are SIM. Published example rows from section 10 are SPEC; any calculations using their rates and assumed traffic are EST.

1. Define memory capacity, bandwidth and access latency. Give one unit for each.
2. Convert 48 Gb/s to GB/s. Convert 1.2 TB/s to GB/s.
3. Convert 2 GiB to exact bytes and decimal GB.
4. Draw the typical physical arrangement of GDDR packages and HBM stacks. Identify memory controller and interconnect in each.
5. Explain data pins, interface width, channels and memory components. Why does the number of packages not necessarily identify the interface width?
6. Compute peak bandwidth for 20 Gb/s per pin and a 128-bit interface. Find the ideal time for 0.64 GB of DRAM traffic.
7. A 192-bit interface operates at 24 Gb/s per pin. Compute the arithmetic peak. Is an extra DDR factor required?
8. A simplified binary interface has a known 2 GHz transfer clock and two one-bit transfers per cycle. With 64 data positions, calculate the bit rate per pin and aggregate bandwidth. Why must the clock convention be known?
9. Three independent stacks each have a 1,024-bit interface and 4 Gb/s per pin. Find aggregate peak. Can you calculate installed capacity without another input?
10. If those three hypothetical stacks each have 16 GB capacity, compute aggregate capacity. If density per stack doubles at the same width and rate, what happens to arithmetic peak?
11. For a synthetic 512 GB/s peak, estimate the ideal time for 1 GiB of traffic in decimal GB/s. Do not treat 1 GiB as 1 GB.
12. A synthetic operation reads 0.75 GB and writes 0.25 GB in 4 ms. Calculate logical effective bandwidth. Is it necessarily physical DRAM throughput?
13. Given a physical peak of 800 GB/s and an assumed 400 GB/s achieved rate for matched DRAM traffic, calculate the fraction of peak and time for 4 GB.
14. Compare two synthetic interfaces: 16 Gb/s × 256 bits versus 8 Gb/s × 1,024 bits. Which has the greater peak, and by what ratio?
15. Device P advertises 12 GB and 600 GB/s with a 9 GB planning limit; Q advertises 24 GB and 400 GB/s with a 19 GB planning limit. Workload requires 13 GB including margin. Which plans are admitted? What remains unknown?
16. Using section 10, compute the RX 7900 XTX-to-H100 SXM physical bandwidth ratio (RX divided by H100). Why would using the RX's effective figure change the meaning of the comparison?
17. Why can a cached logical effective bandwidth exceed a DRAM peak without violating physical limits?
18. A synthetic memory interface has 2 TB/s local bandwidth. Can you infer the rate for a transfer from host RAM? Explain.
19. Hypothetical job A costs ₹90/device-hour and takes 4 hours. Job B costs ₹150/device-hour and takes 2 hours. Compute costs and explain why these do not establish real cost efficiency.
20. A memory-heavy inference workload is slow. Give two plausible hypotheses and two safe discriminating checks. Explain why higher bandwidth alone does not establish the solution.

### 13.2 Solutions

1. Capacity is stored quantity (GB/GiB); bandwidth is transfer rate over a boundary (GB/s); latency is elapsed time between defined access events (ns/ms). None determines both others.
2. 48/8 = 6 GB/s; 1.2 × 1,000 = 1,200 GB/s.
3. 2 × 1,073,741,824 = 2,147,483,648 bytes = 2.147483648 GB.
4. GDDR commonly uses discrete board-level packages. HBM stacks DRAM dies near the processor in advanced packaging. Both connect to memory controllers; the precise physical arrangement varies. Compare your diagram against sections 5 and 6.
5. Data pins carry data; aggregate width counts data positions; channels subdivide communication resources; components are physical packages or devices. Their organization varies, and not all package connections carry data.
6. 20 × 128 / 8 = 320 GB/s; 0.64/320 × 1,000 = 2 ms. This is the roadmap's independent mastery calculation.
7. 24 × 192 / 8 = 576 GB/s. No extra DDR multiplier: the supplied rate is effective bits per second.
8. 2 × 2 = 4 Gb/s per pin; 4 × 64 / 8 = 32 GB/s. The explicit binary signal and transfer-clock assumption is essential. Real reported memory clocks can use other conventions.
9. 4 × 1,024 / 8 = 512 GB/s per stack; 3 × 512 = 1,536 GB/s = 1.536 TB/s total. Capacity unknown.
10. 3 × 16 = 48 GB; doubled density means 96 GB under the stated assumptions, but unchanged rate and width mean unchanged arithmetic peak.
11. 1 GiB = 1.073741824 GB; 1.073741824/512 × 1,000 = 2.097152 ms.
12. (0.75 + 0.25)/0.004 = 250 GB/s logical effective bandwidth. Cache effects, transaction granularity and timing boundary mean it is not necessarily DRAM throughput.
13. 400/800 = 0.5 = 50%; 4/400 × 1,000 = 10 ms. Both figures are synthetic and depend on the matched boundary.
14. 512 GB/s versus 1,024 GB/s. The second has twice the peak in this model despite half the bit rate per pin.
15. P rejected (4 GB short); Q conditionally fits (6 GB headroom). Actual allocatable memory, software compatibility, performance and cost remain unknown.
16. 960/3,350 ≈ 0.2866 (28.66%). The separate effective bandwidth figure does not describe the same physical interface metric and is not a comparable numerator.
17. Logical payload can be served by cache, and may not correspond to physical DRAM transfers. Different boundary, not a violation of DRAM capacity to transfer data.
18. No. A host-device interconnect has its own topology, negotiated configuration and rate. Integrated systems may have a different topology; determine the actual path.
19. A: 90 × 4 = ₹360; B: 150 × 2 = ₹300. The rates and times are hypothetical, compute-only, and omit other costs and service quality. No spending is needed.
20. Possible causes include poor data locality, memory contention, a CPU input bottleneck or a compute bottleneck. Safe checks include verifying the definitions of supplied metrics and examining existing authorized end-to-end timing or traffic evidence. A faster memory interface helps only if the relevant data movement is materially limiting performance.

### 13.3 Common misconceptions

| Misconception | Correct understanding |
|---|---|
| GDDR is used only for games. | It also supports other parallel and AI workloads on suitable devices. |
| HBM is on-chip cache. | HBM is stacked DRAM, usually packaged near the processor. It is not a register or cache merely because it is close. |
| All HBM stacks have the same width. | Width depends on generation and implementation. Use an explicit specification. |
| More dies means proportionally greater bandwidth. | Capacity can increase without widening the external interface. |
| A 256-bit bus has 256 GB of memory. | Width counts data positions, not installed storage. |
| DDR always requires doubling the advertised data rate. | Already-effective bit rates must not be doubled again. |
| GB and GiB are interchangeable. | Their exact byte definitions differ. |
| Peak bandwidth equals observed application bandwidth. | It is a theoretical interface quantity; realized performance depends on many factors. |
| HBM always has lower latency than GDDR. | Latency depends on the full request path and architecture. |
| Higher memory bandwidth means a larger model fits. | Capacity and allocation requirements determine planning fit. |
| A larger cache-adjusted bandwidth number is a larger DRAM interface peak. | Those may be different metrics with different boundaries. |
| More GPU memory bandwidth means faster disk or PCIe transfers. | Storage, host-device links and GPU-local memory are distinct. |

### 13.4 Formula reference

| Quantity | Formula | Required qualification |
|---|---|---|
| Bit-to-byte rate | Gb/s ÷ 8 | Same boundary and decimal units |
| Peak memory bandwidth | Effective Gb/s per pin × data width / 8 | Uniform active bit rate; no double DDR factor |
| Aggregate of independent interfaces | Sum of corresponding peak rates | No duplicated per-stack/per-device totals |
| Decimal TB/s to GB/s | TB/s × 1,000 | Do not use binary factor |
| GiB to decimal GB | GiB × 2^30 / 10^9 | Exact binary input |
| Ideal transfer time | GB / (GB/s) | Traffic crossing the specified interface |
| Logical effective bandwidth | (Logical bytes read + written) / elapsed time | Defined payload and timing boundary; convert units |
| Fraction of physical peak | Matched physical rate / physical peak | Same metric, interface and units |
| Planning headroom | Planning limit − required amount | Conditional capacity estimate |
| Compute-only cost | Assumed rate × allocated device-hours | Not a price quote or permission to spend |

## 14. Mastery verification and progression

### 14.1 Closed-book assessment

Complete independently before checking the solution. Use a calculator if required. All quantities below are hypothetical, not hardware observations. The proposed lesson-level score is 20 points; it does not replace the module's formative, project or mastery gates.

| Task | Points |
|---|---:|
| Explain GDDR and HBM, draw both typical integrations and label memory controller, physical storage and data interface. | 4 |
| Define capacity, latency and bandwidth; explain why more bandwidth does not guarantee lower latency. | 3 |
| Calculate peak for 18 Gb/s per pin × 192 bits and ideal time for 0.864 GB; state the DDR convention. | 4 |
| Compare two independent 1,024-bit interfaces at 5 Gb/s per pin with one 256-bit interface at 20 Gb/s; give each aggregate rate and ratio, then state why capacity is unknown. | 4 |
| A device planning limit is 12 GB and the workload ledger requires 13 GB. State admission decision and safe response. | 2 |
| Explain SPEC/EST/SIM/OBS/UNKNOWN using one example of each; explain why a peak-rate comparison is not a real benchmark. | 3 |

### 14.2 Answer guide

- The diagrams should match the conceptual structures in sections 5 and 6, without implying universal stack count or exact chip layout.
- Distinguish stored quantity, elapsed access time and transfer rate; give suitable units and explain independent constraints.
- 18 × 192 / 8 = 432 GB/s. 0.864/432 × 1,000 = 2 ms. Rate is already effective; no extra factor of two.
- Two interfaces: 2 × 1,024 × 5 / 8 = 1,280 GB/s. One interface: 256 × 20 / 8 = 640 GB/s. Ratio 2. Capacity needs separate density/organization information.
- Reject the 13 GB plan; 1 GB short. Do not allocate to provoke failure. Review assumptions or propose a smaller workload for later authorized validation.
- Example: published 3.35 TB/s H100 SXM = SPEC; 4 ms optimistic bound derived from that spec and assumed traffic = EST; entirely hypothetical 512 GB/s calculation = SIM; actual measured data from an authorized environment would be OBS (none supplied here); actual runtime capacity or measured throughput = UNKNOWN. No specification-only comparison demonstrates achieved performance.

**Suggested readiness:** at least 16/20, correct units and calculation method, correct safety/admission and evidence-class distinctions, and ability to explain each major concept without notes. Correct all errors and repeat using fresh numbers before advancing; do not treat memorization or reading as mastery. This lesson-level recommendation is an instructional design aid, not a new module assessment contract.

### 14.3 Remediation map

| Learning gap | Revisit | New practice |
|---|---|---|
| Bits, bytes or decimal/binary errors | Section 3 and module 02 | Convert 6 GiB to bytes; convert 2.8 TB/s to GB/s |
| Confusing stacks and interfaces | Sections 4–7 | Redraw two memory layouts and label scope |
| Incorrect peak calculation | Section 8 | Use 22 Gb/s × 128 bits; check dimensions |
| Confusing traffic with capacity | Sections 9 and 11 | Calculate 8 GB traffic from repeated accesses to a 2 GB allocation |
| Unsupported performance claim | Sections 9–10 | Rewrite a peak comparison as a conditional estimate |
| Unsafe diagnosis | Sections 11–12 | Reject an oversized ledger and list safe follow-up evidence |

Remediation calculation checks: 6 GiB = 6,442,450,944 bytes; 2.8 TB/s = 2,800 GB/s; 22 × 128 / 8 = 352 GB/s. Four complete reads of a 2 GB allocation have 8 GB of logical read payload, not necessarily 8 GB of physical DRAM traffic.

### 14.4 Final learning record

In `learning-notes.md`, record your own explanation, both diagrams, arithmetic attempts, evidence class and assumptions, corrected misconception, independent mastery result and one engineering reflection on the distinction between capacity and bandwidth. Leave missing observations as UNKNOWN. No measured hardware capability is required to pass this lesson's conceptual learning goals.

You are ready for `07-host-device-data-transfer-pcie-and-transfer-overhead.md` when you can explain why an accelerator's local memory bandwidth is different from the rate of moving data between the host and the device. Carry forward your unit conversions, traffic-versus-capacity distinction, rate equation and evidence discipline. Do not start that lesson until the current learning gaps have been addressed.
