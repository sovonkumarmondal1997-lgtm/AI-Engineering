# 05 — RAM Capacity, Memory Channels and Bandwidth

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core capacity, channel topology, effective transfer rate and theoretical payload bandwidth; introductory ranks, banks and channel interleaving.

Read the [module README](README.md), complete [lesson 04](04-sram-dram-and-memory-refresh.md), and use the [learning-notes workbook](learning-notes.md). Every hardware configuration and achieved-rate example in this lesson is a supplied synthetic teaching case, not an observation of your computer or a product recommendation. Calculations assume the stated active paths, payload widths and effective rates. Do not change hardware or firmware to reproduce a case.

## 1. Introduction — how much fits and how fast can it move?

Imagine a kitchen with cupboards and a worktop. Cupboard space determines how much food fits; the number and width of the routes to the worktop determine how much can be moved per second. These are different properties. A large cupboard does not make a narrow route wider. Similarly, a computer can have abundant RAM but a limited rate of data movement between that RAM and the processor.

**Capacity** is an amount of information a memory can hold, measured in bytes and their multiples. **Bandwidth** is the amount of data transferred per unit time, commonly expressed as bytes per second. **Latency** is the delay associated with completing an access or receiving a response. It is a time, not a data rate. A wide path can carry substantial data in a second without making the first requested byte arrive sooner.

In lesson 02 you learned why a processor uses caches and main memory. In lesson 04 you learned that DRAM is organized into arrays and needs sensing, restoration and refresh. Now we connect those ideas to the external data path of main memory. The CPU's memory controller coordinates many operations; transfer rate and independent data widths determine an ideal aggregate transfer ceiling. How close a program gets to that ceiling is a different question.

This distinction matters when sizing a data-processing service, reading cloud-instance specifications, or estimating the movement of model weights. A workload may fit in memory but still be limited by data movement. Conversely, a high transfer ceiling cannot make an oversized working set fit in insufficient memory.

## 2. Learning objectives and scope

After completing the lesson, independently:

- Convert RAM capacities between B, MiB, GiB and decimal GB and distinguish installed, usable and available memory.
- Explain DIMMs, slots, memory controllers, channels, ranks, banks and the meaning of independent payload paths.
- Explain the simplified DDR timing relationship and distinguish MHz from MT/s.
- Calculate ideal payload bandwidth for equal and unequal independent paths, with correct units.
- Explain the representative DDR4 64-bit data path and DDR5 division into two 32-bit subchannels; show equivalent counting without duplication.
- Exclude additional ECC check bits from user-data width.
- Distinguish supported, rated, configured, theoretical peak and achieved values; leave unknown facts unknown.
- Compare synthetic capacity and bandwidth configurations and explain practical limits without claiming measured performance.
- Complete three fresh peak-bandwidth problems, one fresh DDR5 subchannel equivalence and one fresh capacity/units problem, and document independent verification.

| Depth | Included treatment |
|---|---|
| Core mastery | Capacity, units, modules versus channels, effective rate, payload width, peak bandwidth, rate labels and evidence. |
| Introductory awareness | Rank/bank distinction, channel interleaving, ECC check lanes, refresh and transaction overhead. |
| Deferred | Electrical interfaces, JEDEC timing compliance, detailed channel/address mapping, controller scheduling, actual benchmarks, NUMA tuning, GPU memory organization and memory installation. |

This lesson builds on lessons 01–04. Lesson 06 develops cache lines and locality, and lesson 10 develops latency, bandwidth, transfer duration and average access time in greater detail. Lessons 12 and 13 develop memory controllers, NUMA and ECC respectively. No programming is required now.

## 3. Prerequisite assessment

Attempt these before reading the answers. Record any gap in your learning notes, review the matching prerequisite and retest on different values.

| Check | Question | Prerequisite |
|---|---|---|
| D1 | How many bits are in 8 B? | Module 02 |
| D2 | Convert 2 GiB to B. | Module 02 |
| D3 | What is the abstract capacity of a 12-bit byte-addressed space with every pattern usable? | Lesson 01 |
| D4 | Is a 512 GB SSD part of installed RAM? | Lesson 02 |
| D5 | Does ordinary DRAM retain its logical contents reliably without sustaining power? | Lesson 03 |
| D6 | Why does DRAM require refresh even when no application reads it? | Lesson 04 |
| D7 | Compute 3/8 as a percentage and 64/8 as an integer. | Arithmetic |

Expected answers: D1 64 bits; D2 2 × 1,073,741,824 = 2,147,483,648 B; D3 2^12 = 4,096 B = 4 KiB; D4 no, storage and main memory are distinct resources; D5 no; D6 charge leaks and stored states need periodic restoration; D7 37.5% and 8. These are expected answers, not learner assessment records.

## 4. RAM capacity and units

### 4.1 Capacity is not address-space size

Installed RAM capacity is the amount of main-memory data storage physically provided by the installed or integrated memory population. It is not automatically the size of the processor's abstract address space. A system can use an address width that permits far more addresses than the amount of physical RAM. Some physical address ranges may be reserved or mapped to devices. Likewise, the amount available to an application depends on the operating system, mappings and current use.

Do not add L1, L2 or L3 cache capacities to installed RAM. Caches retain selected copies of memory blocks; their capacity is a separate architectural characteristic. Do not add SSD or HDD capacity either. File storage, RAM and cache represent different roles, even when operating-system mechanisms move information between them.

| Quantity | Meaning | What cannot be inferred from it alone |
|---|---|---|
| Abstract address capacity | Maximum modeled addressable data under stated width and addressability | Installed RAM |
| Installed RAM | Nominal data capacity of the memory population | Current free/available memory or bandwidth |
| Usable RAM | Memory made available to the OS under its platform configuration | All physical address space |
| Available memory | OS-specific estimate of memory available for work, potentially including reclaimable data | Installed capacity or guaranteed application allocation |
| Storage capacity | Capacity of persistent storage media | Installed RAM |

### 4.2 Decimal and binary prefixes

The uppercase `B` means byte; `bit` means one binary digit. One byte contains eight bits. A prefix changes the numerical multiplier, not the meaning of byte. In this lesson use the exact definitions below, even if a vendor or utility uses a less precise label such as GB for a binary capacity. Preserve the original label as reported and convert only when the unit meaning is established.

| Quantity | Exact value |
|---|---:|
| 1 kB | 1,000 B |
| 1 KiB | 1,024 B |
| 1 MB | 1,000,000 B |
| 1 MiB | 1,048,576 B |
| 1 GB | 1,000,000,000 B |
| 1 GiB | 1,073,741,824 B |
| 1 GB/s | 1,000,000,000 B/s |
| 1 GiB/s | 1,073,741,824 B/s |

A capacity of 16 GiB is exactly 17,179,869,184 B, or 17.179869184 GB. A capacity of 16 GB is exactly 16,000,000,000 B, or approximately 14.90 GiB. They are not identical quantities. The rate conversions work the same way, with the `/s` retained.

### 4.3 Calculate the total memory population

If `m` identical modules each provide data capacity `q` B, installed data capacity is

$$C_{installed}=m q.$$

If capacities differ, sum the capacities after converting to the same unit:

$$C_{installed}=\sum_{j=1}^{m} q_j.$$

The subscript `j` labels a module. The sum notation means add each contribution once. These formulas assume all listed modules are installed and their data capacity is recognized for the stated configuration. A module can include additional check-bit storage not included in its nominal user-data capacity. Do not add that redundancy to usable RAM. Soldered memory can also provide capacity without a DIMM; count its known nonoverlapping contribution separately.

**Worked example — equal modules.** Two modules of 8 GiB each give 2 × 8 = 16 GiB. Converting to bytes gives 16 × 2^30 = 17,179,869,184 B. Independent check: each module contains 8,589,934,592 B; adding them gives the same total.

**Worked example — unequal modules (synthetic).** A supported population includes 8 GiB and 16 GiB. Its total is 24 GiB = 25,769,803,776 B. If exactly 512 MiB is reserved and there are no other reservations in this simplified capacity accounting, usable capacity is 24 GiB − 0.5 GiB = 23.5 GiB = 25,232,932,864 B. This is not an estimate of any particular OS's available memory. It tells nothing about active channel width or configured rate.

## 5. Memory controller, modules, channels, ranks and banks

### 5.1 Physical and functional organization

A **memory controller** coordinates communication with DRAM: it translates requests into appropriate memory operations, selects the relevant targets, schedules operations and transfers data. Its precise placement and implementation depend on the processor/platform; it is often integrated in the processor package. The external paths illustrated below connect the controller to memory devices, not individual CPU registers directly to DIMMs.

A **DIMM** (dual in-line memory module) is a physical circuit board containing memory devices and associated circuitry. A **slot** is a connector to accept a compatible module. A **channel** is a controller interface with data and control paths connected to a memory population. An independently usable channel contributes its own data-transfer width. Several slots may share one channel. Some systems use memory soldered to a board or in a package and have no removable DIMMs.

A **rank** is a group of DRAM devices (or logical organization of devices) selected to cooperate in supplying the relevant data width. Multiple ranks can share the same data path; their existence does not multiply that path's physical data width. A **bank** is an independently selectable internal DRAM array subdivision with row/column access mechanisms. Banks and ranks may offer scheduling opportunities, but the shared external path still constrains total payload traffic. The precise mapping of ranks and banks is architecture-specific.

```text
One possible conventional DDR4 teaching topology

                CPU core(s) and caches
                          |
                   Memory controller
                  /                 \
       Channel A / 64 data bits      \ Channel B / 64 data bits
                |                     |
         +------+-------+       +-----+-------+
         |              |       |             |
      Slot A0        Slot A1  Slot B0      Slot B1
      DIMM 8 GiB     empty    DIMM 8 GiB   empty

Two independent active 64-bit paths; total active payload width 128 bits.
Two DIMMs; total installed data capacity 16 GiB.
Each pair of slots shares its respective channel in this fictional wiring.
```

The data-width labels omit command/address wiring and possible ECC check bits. This is a logical diagram, not a universal motherboard slot assignment. Do not interpret the numbers as an installation guide. The paths are not wires through which every core gets a dedicated channel.

| Term | What it counts | Incorrect substitution |
|---|---|---|
| DIMM | Physical module | DIMM count = channel count |
| Slot | Physical connector | All slots = all active paths |
| Channel/subchannel | Data-transfer interface | Number of ranks = number of independent paths |
| Rank | Selectable organization of devices supplying data | Rank count doubles physical width |
| Bank | Internal array subdivision | Bank count multiplies external width |
| Payload width | User-data bits per transfer on a path | Total pins or check bits = payload bits |

### 5.2 Same capacity, different possible paths

Suppose the controller in the diagram has two slots per channel. Consider two explicitly supported fictional populations, each with two 8 GiB modules. In case A both modules share channel A and B is inactive. In case B one module uses each of the two channels. Both contain 16 GiB, but case A has one active aggregate 64-bit data path while case B has two. If both cases run at the same configured rate and each independent path can transfer at peak, case B has twice the theoretical aggregate payload rate. It does not guarantee twice the program throughput.

```text
Case A (shared path):           Case B (two paths):
Controller                      Controller
 A 64b ---> [8] + [8]            A 64b ---> [8]
 B inactive                      B 64b ---> [8]
Capacity: 16 GiB                Capacity: 16 GiB
Width:    64 bits               Width:    128 bits
```

The `+` in case A indicates two modules on one shared interface, not parallel widths. In a real platform extra modules/ranks can change the negotiated rate, usable capacity or mode. Different CPU models, board routing, firmware, memory generations and populations have different constraints. The case establishes a logical possibility, not an instruction to move modules.

### 5.3 Channel interleaving — introductory intuition

A controller may distribute addresses or requests across channels to allow overlapping memory work. Imagine an educational mapping of four abstract blocks B0–B3 alternating between channel A and B: B0 and B2 go to A, B1 and B3 go to B. This provides opportunities for two distinct paths to carry useful traffic. If a workload repeatedly targets only A, B's theoretical capability may not be used. The real address mapping is not assumed to alternate this simply; it may be proprietary, hashed, dependent on memory population or combined with other mechanisms. Do not infer a channel from an arbitrary physical or virtual address in this lesson.

## 6. DDR and effective transfer rates

### 6.1 Frequency versus transfer rate

**Hz** (hertz) means cycles per second; MHz means million cycles per second. **MT/s** means million data transfers per second, not million bytes or million clock cycles. In a simplified single-data-rate interface, one data transfer occurs per cycle. A double-data-rate (DDR) interface transfers data on both edges of the relevant data timing signal, yielding two transfers per cycle in the simplified interface model.

```text
Time increases -->
Cycle:          |   1      1   |   2      2   |   3      3   |
Edge:           | rise   fall  | rise   fall  | rise   fall  |
Data transfer:  |   1      2   |   3      4   |   5      6   |
Two transfer opportunities per complete cycle in this model.
```

The rising/falling edge illustration is idealized. Actual DDR data transfer timing involves source-synchronous strobes, internal prefetch, bursts and generation-specific details. The frequency here is the relevant interface clock in the elementary two-transfers-per-cycle model, not a universal internal DRAM cell-array clock or the CPU core clock.

Let `f` be the interface clock frequency in MHz and `r` the effective DDR transfer rate in MT/s. For this simplified model:

$$r=2f.$$

Example: at 1,600 MHz, 2 × 1,600 = 3,200 MT/s. Conversely DDR4-3200 corresponds to 1,600 MHz in this model. DDR5-5600 corresponds to 2,800 MHz under the same elementary interpretation. A reported 3,200 MT/s is **already** an effective data-transfer rate. Multiplying it by two again is incorrect. An ambiguous diagnostic label such as `3200 MHz` must be interpreted using that tool's documentation before converting; it may be displaying a rate imprecisely.

### 6.2 Rated, supported, configured, peak and achieved

| Label | Meaning | Example (synthetic) |
|---|---|---|
| Rated | Module's specified effective transfer rate for a stated profile | 5,600 MT/s |
| Supported | Processor/board limits under stated population/conditions | Up to 5,200 MT/s in this case |
| Configured | Actual selected operating transfer rate for a path | 4,800 MT/s |
| Theoretical peak | Ideal payload transfer ceiling calculated from configured width/rate | Calculated in B/s or GB/s |
| Achieved | Observed or benchmark-reported rate under a defined workload and method | 60 GB/s in a supplied fictional measurement record |

A module's rating is not necessarily a current setting. A system's maximum supported speed is conditional on configuration. The lowest stated maximum may be an upper limit, not a measurement of configured speed. If active rate or active width is unknown, the actual configured peak is unknown; calculate a clearly labeled conditional scenario instead. No attempt to read or modify firmware is required.

## 7. Deriving the theoretical peak payload bandwidth

### 7.1 One independent path

Suppose one memory path moves `w` payload bits per transfer. Because 8 bits form a byte, each transfer moves `w/8` B of user data. Suppose the path's effective data rate is `r` MT/s. Multiplying by one million converts MT/s into transfers/s.

$$B_{path}=r\times10^6\times\frac{w}{8}\quad\text{B/s}.$$

For a 64-bit path, `w/8 = 8 B/transfer`. For a 32-bit path, `w/8 = 4 B/transfer`. The dimensions verify the formula:

```text
r × 10^6 transfers/s  ×  w bits/transfer  ×  1 B/8 bits
                         cancel transfers and bits
                       = bytes/second
```

The transfer rate counts data beats on the path. Do not multiply by burst length, number of banks, number of ranks or DDR again. A burst contains several transfers; all of them are already included in the rate. A bandwidth of 25.6 GB/s is not a count of requests/s unless the request size and actual traffic are known.

### 7.2 Multiple equal independent paths

For `c` independent active paths with identical `r` and `w`, add their ideal rates:

$$B_{peak}=r\times10^6\times(w/8)\times c\quad\text{B/s}.$$

Dividing by 10^9 B/GB gives a convenient decimal rate formula:

$$B_{peak,GB/s}=\frac{r\times(w/8)\times c}{1000}.$$

For a binary rate use the full B/s expression and divide by 2^30 B/GiB:

$$B_{peak,GiB/s}=\frac{r\times10^6\times(w/8)\times c}{2^{30}}.$$

The model assumes the paths can transfer useful payload concurrently at their stated rates, with no idle cycles, contention or overhead on the data path. It is a theoretical data-bus ceiling, not a guaranteed program or memory-controller throughput. A shared bottleneck can make the sum unattainable. Count the same payload wires exactly once. A 64-bit conventional path is normally bidirectional for reads and writes over time; do not count the read and write ceilings as simultaneous independent full-rate transfers on the same wires.

### 7.3 Unequal independent paths

When paths have different widths or effective rates, use an individual term for each genuinely independent path:

$$B_{peak}=\sum_{j=1}^{c}r_j\times10^6\times(w_j/8)\quad\text{B/s}.$$

For example, in a fictional device with independent paths A (3,200 MT/s, 64 bits) and B (4,000 MT/s, 32 bits), the sum is 25.6 + 16.0 = 41.6 GB/s. This is a mathematical example, not a claim that a conventional mixed DDR DIMM population can run each path independently at those rates. If the paths share resources, this sum is only an aggregate interface ceiling. Do not average widths or rates without checking that the mathematical result is equivalent.

### 7.4 Check bits versus payload width

Some memory interfaces include additional check bits to support error detection and correction. For a declared 72-bit interface made of 64 user-data bits plus 8 ECC check bits, the user-data bandwidth calculation uses 64, not 72. At 3,200 MT/s, the payload ceiling is 3,200 × 8/1000 = 25.6 GB/s. Counting 72 would instead calculate a nominal total data-plus-check-bit signaling rate of 28.8 GB/s, not user payload. DDR5 on-die ECC is an internal device protection mechanism and must not be confused with end-to-end system ECC or treated as added external user-data width. Detailed reliability coverage belongs to lesson 13.

## 8. Roadmap worked example A — DDR4-3200

**Given (synthetic):** two 8 GiB modules, two independent active 64-bit payload channels, each configured to 3,200 MT/s, ideal concurrent use. All quantities below are derived from that specification.

1. Installed data capacity: 2 × 8 GiB = 16 GiB = 17,179,869,184 B.
2. Interface clock in the simple DDR model: 3,200/2 = 1,600 MHz.
3. Payload per transfer per channel: 64/8 = 8 B.
4. Transfers per second per channel: 3,200 × 10^6 = 3,200,000,000.
5. Peak per channel: 3,200,000,000 × 8 = 25,600,000,000 B/s = 25.6 GB/s.
6. Aggregate peak: 25.6 × 2 = 51.2 GB/s = 51,200,000,000 B/s.
7. Binary rate: 51,200,000,000/1,073,741,824 ≈ 47.68 GiB/s (rounded to two decimal places).

**Second method:** aggregate width 64 + 64 = 128 bits = 16 B per aggregate transfer opportunity. 3,200 × 16/1000 = 51.2 GB/s. This is algebraically equivalent because the active paths have the same rate. An independent dimensional check converts the aggregate bit rate 3,200 × 10^6 × 128 = 409,600,000,000 bit/s to bytes/s by dividing by 8.

**What cannot be concluded:** actual transfer efficiency, memory latency, application speed, cache behavior and simultaneous full-rate read plus write traffic. The capacity calculation does not use channel count as a multiplier beyond the actual module population.

## 9. Roadmap worked example B — DDR5-5600 subchannels

A representative DDR5 DIMM divides an aggregate 64-bit user-data interface into two independently operable 32-bit subchannels. The independent scheduling opportunities can improve bus utilization for suitable traffic. Splitting the width does not by itself create a wider aggregate data interface. Different DDR5 implementations and naming conventions exist; the model below explicitly assumes two populated aggregate 64-bit paths, each composed of two 32-bit subchannels.

```text
Controller                       Aggregate A (64 payload bits)
  |---------------------------> A0 32 bits + A1 32 bits
  |
  |---------------------------> B0 32 bits + B1 32 bits
                                 Aggregate B (64 payload bits)

Total width = 64 + 64 = 32 + 32 + 32 + 32 = 128 bits.
Count either the two aggregate groups OR the four subchannels.
```

All four subchannels are assumed active at 5,600 MT/s with ideal concurrent use. Use either of the equivalent calculation routes:

| Quantity | Aggregate-path view | Subchannel view |
|---|---:|---:|
| Effective rate | 5,600 MT/s | 5,600 MT/s |
| Width per counted path | 64 bits | 32 bits |
| Bytes per transfer | 8 B | 4 B |
| Number of counted paths | 2 | 4 |
| Aggregate payload width | 128 bits | 128 bits |
| Peak decimal bandwidth | 89.6 GB/s | 89.6 GB/s |

Route 1: 5,600 × 8 × 2/1000 = 89.6 GB/s.

Route 2: 5,600 × 4 × 4/1000 = 89.6 GB/s.

One active aggregate 64-bit group (two 32-bit subchannels) at the same rate gives 5,600 × 8/1000 = 44.8 GB/s. Four independent 32-bit paths give 89.6 GB/s, **not** 179.2 GB/s. Using four paths each 64 bits would count 256 bits, double the declared 128-bit aggregate width. Multiplying two aggregate groups by four total subchannels on top of a 64-bit width is also invalid.

If a tool labels the four subchannels as four channels, establish what each label means and its payload width. The word “channel” alone does not determine width. Capacity cannot be inferred from 5,600 MT/s or from subchannel count; module capacities are needed separately.

## 10. Capacity, channel population and achieved bandwidth examples

### 10.1 Roadmap supplied practice sheet

| Configuration | Full population | Reduced population |
|---|---|---|
| Modules | 2 × 16 GiB | 1 × 16 GiB |
| Effective rate (assumed same) | 4,800 MT/s | 4,800 MT/s |
| Independent aggregate paths | 2 × 64 bits | 1 × 64 bits |
| Installed capacity | 32 GiB | 16 GiB |
| Peak bandwidth | 76.8 GB/s | 38.4 GB/s |

For the full population, 2 × 16 GiB = 32 GiB = 34,359,738,368 B, and 4,800 × 8 × 2/1000 = 76.8 GB/s. For the reduced population, 16 GiB = 17,179,869,184 B, and 4,800 × 8/1000 = 38.4 GB/s. Verify by counting 4 B per subchannel, four and two subchannels respectively. The reduced population is an alternative supplied model, not a task to remove RAM. In actual hardware the effective rate or topology could change.

### 10.2 Supported rate versus configured rate

A fictional two-path system has 2 × 16 GiB rated DDR5-5600 modules and two 64-bit aggregate paths. The supplied current operating rate is 4,800 MT/s. The ideal configured ceiling is 76.8 GB/s. The 89.6 GB/s number is a hypothetical ceiling at 5,600 MT/s, not the configured ceiling. The difference is 12.8 GB/s; the configured peak is 76.8/89.6 = 6/7 ≈ 85.71% of the hypothetical peak. Installed capacity remains 32 GiB in both conditional calculations. This example does not advise altering the speed setting.

### 10.3 Synthetic achieved-to-peak comparison

Let `B_achieved` be an achieved rate and `B_peak` the theoretical ceiling for the same paths, payload, direction/accounting and scope. For positive peak, the ratio is

$$\eta=\frac{B_{achieved}}{B_{peak}},\qquad \eta_{percent}=100\eta.$$

Use consistent units. In the roadmap example the supplied synthetic achieved bandwidth is 38.4 GB/s and the configured ideal peak is 51.2 GB/s. Then `38.4/51.2 = 0.75`, or 75%. The difference is 12.8 GB/s. Independent check: 51.2 × 3/4 = 38.4. This is arithmetic on synthetic input, not an actual benchmark result, and 75% is not a universal utilization factor.

If the reported achieved rate exceeds the calculated peak, do not silently clip it to 100% or announce impossible hardware. Check whether a benchmark includes cache hits, compression, logical rather than physical bytes, combined read/write accounting, inconsistent time windows or units, or a wrong channel/rate assumption. A zero peak gives an undefined ratio, not 0% utilization. Do not use an unknown peak as zero.

### 10.4 Capacity sufficiency is not bandwidth sufficiency

For a fictional workload with 12 GiB of raw working data plus 3 GiB of other required RAM state, the modeled need is 15 GiB. If 16 GiB is installed but only 14 GiB is usable in the scenario, the modeled shortfall is 1 GiB. If 32 GiB is usable, there is a modeled 17 GiB margin. Neither result is evidence about program speed. The actual working set, allocator overhead, sharing, reservations and operating-system behavior must be accounted for in real sizing. A workload can benefit from more capacity if it avoids expensive storage traffic, but “more RAM always increases bandwidth” is false.

## 11. Why achieved bandwidth can be lower than peak

Bandwidth describes a rate over time; it is not a prediction that every cycle delivers useful data to a program. The ideal formula does not model:

- DRAM activation and precharge delays, row conflicts and refresh restrictions (lesson 04).
- Direction changes between reads and writes and gaps between data transfers.
- Uneven requests across channels, banks or ranks; limited parallel requests and controller scheduling.
- Processor caches, prefetch, access patterns, concurrency and contention from other cores/devices.
- Platform-specific power states, supported populations and configured effective speeds.
- Differences between useful application bytes and traffic on the DRAM interface, including fetched but unused bytes and writes.

A one-pass sequential stream may present more opportunities to use multiple paths than a dependent chain of small requests. A small repeatedly used working set may remain in cache, reducing DRAM traffic. A CPU can therefore report high application throughput while the actual DRAM interface moves less data. Do not use the DRAM ceiling as the ceiling of cache bandwidth. Lesson 06 explains locality more carefully; lesson 10 separates response delay and sustained transfer duration.

| Engineering change | Potential benefit | Limitation |
|---|---|---|
| Increase usable RAM | Fit larger working sets, potentially avoid storage traffic | Does not necessarily increase active data width or rate |
| Increase independent active payload width | Higher ideal aggregate rate | Requires compatible topology and traffic to use the paths |
| Increase configured effective rate | Higher ideal ceiling at equal width | Platform, stability, population and timing constraints |
| Improve access pattern | More useful data per transfer and better reuse | Workload-dependent; requires measurement to quantify |
| Increase ranks/banks | May expose more scheduling opportunities | Does not multiply shared external bus width |
| Add reliability mechanisms | May reduce certain data corruption risks | Added check storage or system constraints; not extra payload |

A theoretical increase in peak rate is not equivalent to an increase in application performance or decrease in cost. The engineering decision depends on the bottleneck and workload; actual benchmarks require a defined methodology, which is deferred.

## 12. Real-world and downstream engineering relevance

**Software and backend engineering:** Estimate whether data structures, worker state and buffers can fit, distinguish payload size from real allocation, and investigate whether increasing concurrent work merely adds memory contention. A request handler that waits on serial memory dependencies may be latency-bound, not bandwidth-bound.

**Data engineering:** Large scans, columnar processing and joins may move substantial data. A nominal memory transfer ceiling gives context for resource sizing but cannot replace measurements of actual bytes, CPU work, caching and I/O. A dataset's compressed file size is not automatically its in-memory size.

**DevOps and distributed systems:** A cloud instance's advertised RAM size and supported memory configuration are distinct from workload-observed performance. Shared hosts, NUMA placement (lesson 12), virtualized reporting and other tenants can complicate interpretation. Record which quantities are provider-reported and which are observed; do not infer hardware topology from an instance memory capacity.

**Machine learning, MLOps and AI infrastructure:** A model's raw parameter storage is one component of the memory budget. For example, 1,000,000,000 FP32 elements each occupy 4 B in a dense raw representation, totaling 4,000,000,000 B = 4 GB ≈ 3.73 GiB. Other runtime state, activation storage, optimizer state during training, allocator behavior and framework overhead can add capacity needs. GPU memory and device-specific bandwidth are separate from host RAM; host memory bandwidth does not determine GPU inference throughput. If a workload streams weights, sustained memory movement may be important, but the actual traffic per inference and achieved rate must be measured before making a performance or cost claim. Detailed model execution and accelerator memory are deferred.

## 13. Guided practical activity — read a synthetic memory specification

### 13.1 Environment and safety

Use paper, a basic calculator and the private learning-notes record. No commands, memory allocation, stress tests, benchmarks, downloads, administrator privileges, physical installation/removal or BIOS/firmware changes are required. Do not inspect arbitrary memory addresses. If you later choose authorized inventory, follow the module's laboratory safety guide; never force a blocked tool. Do not include serial numbers, private hostnames or confidential hardware information in your report.

### 13.2 Supplied specification card H5 (fictional)

| Field | Supplied value |
|---|---|
| Memory technology | DDR5 DRAM |
| Installed modules | 2 × 16 GiB |
| Module rating | 5,600 MT/s |
| Processor/board supported maximum for this fictional population | 5,200 MT/s |
| Current configured effective rate | 4,800 MT/s |
| Active payload paths | Two aggregate groups of 64 bits each |
| Subchannels per group | Two 32-bit payload paths |
| Modeled reservation | 1 GiB |
| Supplied hypothetical achieved rate | 57.6 GB/s of matching payload/direction/scope |
| Rank count, bank count, actual ECC support, actual benchmark provenance | Unknown / not supplied |

H5 is a lesson-specific supplied card, not one of the later lab/project baselines and not actual hardware inventory. For its achieved-rate arithmetic, treat the value as hypothetical. It is not measured.

### 13.3 Procedure (predict before checking)

1. Copy the card without modifying values. Label each input supplied synthetic. Identify the rated, supported, configured and hypothetical achieved rates separately.
2. Draw a controller and two aggregate paths, each split into two subchannels. Annotate widths and avoid counting any path twice.
3. Calculate installed and modeled usable data capacity in GiB and B. Use only the stated reservation, assuming no other reductions.
4. Convert the configured effective rate to the simple DDR interface clock frequency. Calculate per-group and aggregate ideal payload bandwidth in GB/s.
5. Recalculate using 32-bit subchannels. Then calculate the conditional peak if the module-rated rate could be used and label it hypothetical.
6. Calculate the ratio between the supplied hypothetical achieved rate and the configured peak. Do not use the rated peak as denominator.
7. Explain whether one could conclude the real ECC capability, bank count or actual latency from this card. Give three reasons an actual application might not reach the ideal peak.
8. Record independent checks, uncertainty, errors and fresh retests in your learning notes. Do not treat the answer key as your observation.

| Result to record | First calculation | Independent second method | Evidence class / limitation |
|---|---|---|---|
| Installed capacity | ___ | ___ | ___ |
| Modeled usable capacity | ___ | ___ | ___ |
| Clock and effective rate | ___ | ___ | ___ |
| Per-path and aggregate peak | ___ | ___ | ___ |
| Subchannel equivalence | ___ | ___ | ___ |
| Conditional rated peak | ___ | ___ | ___ |
| Hypothetical achieved ratio | ___ | ___ | ___ |
| Unknown features | ___ | ___ | ___ |

### 13.4 Expected worked result (check after attempting)

Installed 32 GiB = 34,359,738,368 B; modeled usable 31 GiB = 33,285,996,544 B. Check by subtracting 1,073,741,824 B. Configured effective rate 4,800 MT/s corresponds to 2,400 MHz in the simplified DDR model; reverse check by doubling the clock. Per-group peak 4,800 × 8/1000 = 38.4 GB/s; total 76.8 GB/s. Four 32-bit subchannels independently give 4,800 × 4 × 4/1000 = 76.8 GB/s. Conditional rated peak 5,600 × 8 × 2/1000 = 89.6 GB/s, not the configured peak. Hypothetical achieved ratio 57.6/76.8 = 3/4 = 75%; check 76.8 × 0.75 = 57.6. Unknowns remain unknown. Suitable limitations include refresh/row access overhead, uneven channel use, and contention. These results are derived from H5, not observed.

### 13.5 Independent transfer and correction

Create a fresh fictional card with a different positive configured rate, different module capacity, and a stated active width/count. Include at least one unavailable feature. Predict a peak, then verify by dimensional cancellation and by calculating per-path values separately. Deliberately make one arithmetic or assumption error on a separate copy (e.g., use rated instead of configured rate), diagnose it and record the corrected result. Keep the original card unchanged. If the chosen inputs do not describe a supported real platform, label it an abstract arithmetic model rather than claiming hardware compatibility.

## 14. Common mistakes and troubleshooting

| Symptom / mistaken claim | Likely cause | Correct reasoning |
|---|---|---|
| Capacity is doubled because there are two channels | Counted modules again | Sum installed nonoverlapping data capacities once |
| 16 GiB equals 16 billion bytes | Mixed binary and decimal prefixes | Convert with 2^30 B/GiB |
| Two DIMMs must mean two independent channels | Confused module and interface | Obtain actual topology or keep it unknown |
| DDR4-3200 means 6,400 MT/s | Multiplied an effective rate by two | Double only a relevant clock frequency, not MT/s |
| 64-bit path transfers 64 B per beat | Confused bits and bytes | Divide by eight |
| Four DDR5 subchannels each counted as 64 bits | Double-counted aggregate width | Count each as 32 bits in the stated model |
| Higher rated speed is current speed | Confused specification and operation | Use the configured rate or a conditional estimate |
| 72 total bits means 72 user-data bits | Included ECC check bits | Use 64 payload bits if 64+8 is declared |
| More ranks/banks doubles peak | Counted shared buses repeatedly | Count only independent external data paths |
| Peak proves actual throughput | Confused ideal and observed rates | Label evidence and identify workload limitations |
| All channels transfer at peak during every request | Ignored distribution and overhead | State ideal assumptions and distinguish individual requests |
| 51.2 GB/s read plus 51.2 GB/s write means 102.4 GB/s | Counted same bidirectional data bus twice | Use a declared traffic accounting model |

Troubleshoot a discrepancy in this order: source and version → capacity units → rated versus configured rate → topology and independent paths → user payload width → conversion to B/transfer → arithmetic and unit conversion → workload and measurement scope. Record the first inconsistent assumption. Recalculate using a second method and retain the original result in the correction log. If the active hardware values cannot be established, report a conditional result and leave the actual configured ceiling unknown. Never change hardware or privileges merely to resolve a learning exercise.

## 15. Independent practice questions

Attempt these without the key. Every numeric answer must show inputs, units, formula, result and second check. Each configuration is synthetic, with equal independent paths and ideal aggregate transfer unless a question explicitly states otherwise.

| ID | Task |
|---|---|
| Q1 | Distinguish capacity, latency and bandwidth in one example. |
| Q2 | Convert 12 GiB into B and decimal GB. |
| Q3 | Find installed capacity for 3 × 8 GiB and one 16 GiB module. Does that establish channel count? |
| Q4 | From 32 GiB installed, subtract 768 MiB in an otherwise fully usable model. Give GiB and B. |
| Q5 | Explain channel, DIMM, rank and bank in your own words. |
| Q6 | Two 8 GiB DIMMs share a single active 64-bit path. What are the data capacity and aggregate width? |
| Q7 | In the simplified DDR model, convert 1,200 MHz to MT/s and 6,400 MT/s to MHz. |
| Q8 | Why is doubling a specified 3,600 MT/s incorrect? |
| Q9 | One 64-bit path at 2,666 MT/s: find ideal peak B/s and GB/s. |
| Q10 | Two 64-bit paths at 3,600 MT/s: find peak GB/s and approximately GiB/s. |
| Q11 | Four 64-bit paths at 3,200 MT/s: calculate peak and compare with two such paths. |
| Q12 | DDR5: two aggregate 64-bit groups at 6,000 MT/s. Recompute as four 32-bit subchannels; identify the wrong result if each subchannel is counted as 64 bits. |
| Q13 | A path contains 64 data bits + 8 check bits at 2,400 MT/s. Compute payload peak and distinguish total data-plus-check signaling rate. |
| Q14 | Independent path A is 64-bit at 3,000 MT/s; B is 32-bit at 5,000 MT/s. Calculate aggregate ideal peak. |
| Q15 | A two-aggregate-path DDR5 system has rated 6,000, supported maximum 5,600 and configured 5,200 MT/s, each 64-bit. Calculate the configured peak, hypothetical rated peak and difference. |
| Q16 | A supplied synthetic achieved 48 GB/s is compared with a matching configured peak of 64 GB/s. Compute the percentage. Can this be claimed as measured on your computer? |
| Q17 | Two modules are rated 5,600 MT/s but active widths and configured rates are unknown. Can the active peak be established? State one conditional scenario. |
| Q18 | A benchmark reports 90 GB/s against a calculated 76.8 GB/s DRAM peak. List three checks before interpreting the discrepancy. |
| Q19 | A dense array has 250,000,000 FP32 elements. Find raw bytes, GB and approximate GiB. Does that establish total application RAM? |
| Q20 | Compare the full and reduced DDR5-4800 populations from section 10.1. Why does the factor-of-two peak change not prove a factor-of-two application speedup? |

## 16. Worked answers and independent verification

**Q1.** A fictional 16 GiB main memory has a modeled 40 GB/s transfer ceiling and a 100 ns response delay for a specified access. Capacity is an amount, bandwidth a rate, latency a time. Check units: B, B/s and s are different dimensions. These values do not describe actual hardware.

**Q2.** 12 × 2^30 = 12,884,901,888 B = 12.884901888 GB. Check 12,884,901,888/1,073,741,824 = 12.

**Q3.** 3 × 8 + 16 = 40 GiB = 42,949,672,960 B. Check sum in MiB: 3 × 8192 + 16384 = 40960 MiB = 40 GiB. Channel count is unknown; module count alone does not identify independent data paths.

**Q4.** 768 MiB = 768/1024 GiB = 0.75 GiB. 32 − 0.75 = 31.25 GiB = 33,554,432,000 B. Check 32,768 MiB − 768 MiB = 32,000 MiB; multiply by 1,048,576 B/MiB.

**Q5.** A channel is a controller data interface; a DIMM a physical board/module; a rank a selectable cooperating organization of devices; a bank an internal DRAM array subdivision. Draw a shared channel with two DIMMs and explain why ranks/banks do not create new external data wires. Check against the roles in section 5.

**Q6.** 2 × 8 = 16 GiB; width 64 bits = 8 B per transfer, not 128 bits. Check that both modules are explicitly attached to the same path, so only one path contributes width.

**Q7.** 1,200 × 2 = 2,400 MT/s; 6,400/2 = 3,200 MHz. Check by reversing both conversions. These are simplified interface clock relationships, not core clocks.

**Q8.** MT/s is already effective transfers per second in millions. At the simplified interface, 3,600 MT/s corresponds to 1,800 MHz. Check: 1,800 × 2 = 3,600, not 7,200 MT/s.

**Q9.** Width = 64/8 = 8 B. 2,666 × 10^6 × 8 = 21,328,000,000 B/s = 21.328 GB/s. Independent check: 2,666 × 64 = 170,624 million bit/s; divide by eight.

**Q10.** 3,600 × 8 × 2/1000 = 57.6 GB/s. Binary rate = 57,600,000,000/2^30 ≈ 53.64 GiB/s. Check each path = 28.8 GB/s, summed twice.

**Q11.** 3,200 × 8 × 4/1000 = 102.4 GB/s. Two paths = 51.2 GB/s. Ratio = 2 under the same ideal model. Check aggregate width = 256 bits versus 128 bits. No doubling of actual performance is established.

**Q12.** 6,000 × 8 × 2/1000 = 96 GB/s. Four subchannels: 6,000 × 4 × 4/1000 = 96 GB/s. Incorrectly using 8 B for each 32-bit subchannel yields 192 GB/s. Check aggregate payload width is 128 bits, not 256.

**Q13.** Payload = 2,400 × 8/1000 = 19.2 GB/s. Data-plus-check rate = 2,400 × 9/1000 = 21.6 GB/s under the declared signaling model. Difference = 2.4 GB/s of check-bit signaling, not additional user data. Check total width 72/8 = 9 B; the user width remains 8 B.

**Q14.** A: 3,000 × 8/1000 = 24 GB/s. B: 5,000 × 4/1000 = 20 GB/s. Sum = 44 GB/s. Check by adding 192 and 160 billion bit/s and dividing by eight. The independent differing-rate paths are abstract, not a claimed mixed-generation DIMM configuration.

**Q15.** Configured: 5,200 × 8 × 2/1000 = 83.2 GB/s. Hypothetical rated: 6,000 × 8 × 2/1000 = 96 GB/s. Difference 12.8 GB/s. The rated case is not supported by the given platform maximum; it is only a mathematical comparison. Check `(6000−5200) × 16/1000 = 12.8`.

**Q16.** 48/64 = 3/4 = 75%. Check 64 × 0.75 = 48. The input is supplied synthetic; no actual benchmark has occurred.

**Q17.** No active peak can be established. Conditional scenario: if two independent aggregate 64-bit paths were active at 5,600 MT/s, the ideal sum would be 89.6 GB/s. Label the assumed path width and active rate. Check with four 32-bit subchannels if that is the assumed topology. Do not report a conditional value as observed.

**Q18.** Verify cache versus DRAM scope, actual configured width/rate and GB versus GiB units. Also compare direction/read-write accounting, logical versus physical traffic and interval/workload definitions. No specific cause is established by the numbers alone. Check that numerator and denominator describe the same scope before computing a ratio.

**Q19.** 250,000,000 × 4 = 1,000,000,000 B = 1 GB ≈ 0.9313 GiB. Check 1,000,000,000/4 = 250,000,000. Raw dense elements are not total application memory; metadata and runtime state may add costs.

**Q20.** Full: 32 GiB, 76.8 GB/s. Reduced: 16 GiB, 38.4 GB/s. Both factors of two follow the supplied equal-rate population assumption. Actual speed also depends on latency, working-set fit, cache behavior, controller scheduling, parallelism and other bottlenecks. Check arithmetic with 4 B × four or two subchannels. The cases are not actual experimental observations.

## 17. Fresh mastery assessment and remediation

Do these on a new sheet without reading the key. Save the first attempt and show dimensional reasoning, an independently checked result and evidence class. All five numerical cases and the labeling requirement below must be independently correct for the roadmap mastery gate.

| ID | Fresh task |
|---|---|
| M1 — peak problem 1 | Two independent 64-bit paths, 2,400 MT/s configured. Calculate per-path and total peak in GB/s and B/s. |
| M2 — peak problem 2 | Three independent 64-bit paths, 4,000 MT/s configured. Calculate peak in decimal GB/s and approximately binary GiB/s. |
| M3 — peak problem 3 | Two independent abstract paths: 64 bits at 2,800 MT/s and 32 bits at 4,400 MT/s. Calculate peak using a sum. |
| M4 — DDR5 equivalence | Three aggregate 64-bit groups, each split into two 32-bit subchannels, 5,200 MT/s configured. Calculate the peak both ways and explain which quantities must not be multiplied together. |
| M5 — capacity/units | A supported fictional population of 2 × 24 GiB has a stated reservation of 1,536 MiB. Find installed and modeled usable capacities in GiB and B, and installed decimal GB. |
| M6 — labels and limitations | In M4, suppose module rating is 5,600 MT/s, supported maximum 5,200 MT/s, actual configured rate 5,200 MT/s and hypothetical achieved 99.84 GB/s. Label all four rate concepts, calculate peak and achieved percentage, give three limitations and state the evidence boundary. |

### 17.1 Assessor key (open only after independent attempt)

- M1: each path = 2,400 × 8/1000 = 19.2 GB/s = 19,200,000,000 B/s; total = 38.4 GB/s = 38,400,000,000 B/s. Check aggregate 128-bit width.
- M2: 4,000 × 8 × 3/1000 = 96 GB/s = 96,000,000,000 B/s ≈ 89.41 GiB/s. Check 32 GB/s per path summed three times.
- M3: A = 2,800 × 8/1000 = 22.4 GB/s; B = 4,400 × 4/1000 = 17.6 GB/s; total = 40 GB/s. Check aggregate bit rates 179.2 + 140.8 = 320 Gbit/s, divide by eight.
- M4: three aggregate groups = 5,200 × 8 × 3/1000 = 124.8 GB/s; six subchannels = 5,200 × 4 × 6/1000 = 124.8 GB/s. Check both describe 192 payload bits. Do not multiply three aggregate groups by six total subchannels or count six 64-bit paths.
- M5: 48 GiB installed = 51,539,607,552 B = 51.539607552 GB. 1,536 MiB = 1.5 GiB. Usable = 46.5 GiB = 49,928,994,816 B. Check via 49,152 MiB − 1,536 MiB = 47,616 MiB, then multiply by 1,048,576 B/MiB. The reservation is modeled, not an OS observation.
- M6: module rated 5,600 MT/s; platform supported maximum 5,200 MT/s; configured 5,200 MT/s; derived peak 124.8 GB/s; supplied hypothetical achieved 99.84 GB/s. 99.84/124.8 = 0.8 = 80%. Check 124.8 × 4/5 = 99.84. Examples of limitations: row/refresh timing, contention, uneven distribution. The achieved figure is synthetic, not measured. MT/s and GB/s are not interchangeable.

### 17.2 Mastery evidence and scoring

Use the module's inherited 0/1/2 scale: 0 = incorrect, absent or cannot explain; 1 = partly correct or assisted; 2 = independently correct, explained and reproducibly verified. All listed competencies must reach 2. The following rows are blank assessment records, not pre-awarded scores.

| Competency | Evidence required | Score/status |
|---|---|---|
| Capacity and units | M5 and independent unit check | Not assessed |
| Channel organization | Labeled diagrams and DIMM/rank/bank distinction | Not assessed |
| Effective DDR rate | Independent forward and reverse conversion | Not assessed |
| Equal and unequal peak calculations | M1–M3 with units and second methods | Not assessed |
| DDR5 subchannel equivalence | M4, both routes and no double-counting | Not assessed |
| Rate labels and actual-performance boundary | M6 with limitations and evidence class | Not assessed |
| Practical transfer | H5 and a fresh independent card, correction trail | Not assessed |

Safety and evidence integrity are mandatory: a claim of independent work must be supported by the learner's actual calculations, and no unauthorized system action is permitted. If an answer is wrong, keep the first attempt, identify the earliest mistaken assumption, review the matching section and construct a fresh problem with changed values or ask a mentor to select one. A corrected copy of the key is not a fresh mastery demonstration. If you read the key before attempting, use fresh values. Do not advance by averaging scores or by inferring real hardware observations from the supplied cards.

## 18. Summary and next lesson

Capacity, memory interfaces and transfer rates solve different problems. Count installed data capacity once; count each independent payload path once; convert effective transfers and bits to bytes before assigning a bandwidth. The basic equal-path peak formula is `r × (w/8) × c / 1000 GB/s`. MT/s is already effective, and typical DDR5 32-bit subchannels partition aggregate width rather than create extra payload bits. A configured theoretical ceiling is not a measured application rate. A rated specification, a derived calculation and an actual observation are different kinds of evidence.

Before continuing, retain your channel diagrams, H5 report, fresh variation and mastery assessment in your private learning-notes record. Verify all five required numerical cases and the rate-label requirement, and resolve missed concepts safely. Subsequent lesson: `06-cache-lines-and-spatial-temporal-locality.md`. That lesson explains how nearby and repeated accesses can reduce the need to use main-memory bandwidth by reusing cache lines. Detailed latency/transfer-duration mathematics, controller/NUMA mechanisms and ECC coverage remain assigned to their later lessons. Proceed only on the prescribed learning sequence.
