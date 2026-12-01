# 02 — SSD, NAND Flash, Pages, Blocks and Endurance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Version:** 1.0 · Core lesson with explicitly marked awareness topics

## 1. Introduction: why solid-state storage works differently

Imagine saving a new version of a model checkpoint. To the application, the operation looks like an ordinary write to a file. The operating system and SSD cooperate to store the new bytes, but inside the SSD the old physical recording often cannot be freely overwritten. A controller may place the replacement elsewhere, record a new address mapping, and reclaim the obsolete location later. Understanding that difference is central to reasoning about SSD performance and endurance.

An SSD (solid-state drive) is a storage device that uses electronic memory rather than moving recording heads and spinning platters. This lesson concerns NAND-flash SSDs, the usual contemporary design; it does not define every possible solid-state medium as NAND. NAND flash is nonvolatile: its cells can retain recorded states without ordinary continuous power. Nonvolatile does not mean indestructible, permanent forever or crash-safe at every software acknowledgement.

Unlike an HDD, an SSD has no mechanical seek or rotational waiting time. Its access delays come from other mechanisms, including command processing, address translation, scheduling, media operations and data transfer. The absence of mechanical positioning is helpful for scattered requests, but does not establish a universal SSD/HDD speed ratio. This lesson develops the internal model needed to explain why a device that is fast at reading can behave differently during sustained writes, and why an engineer checks endurance in addition to capacity and interface speed.

### 1.1 Learning objectives

By the end, independently:

- Explain SSD, NAND flash, nonvolatility, and the distinction between storage and working memory.
- Sketch host, controller, channel, package/die, erase block, page and cell; identify which objects are logical versus physical abstractions.
- Explain read, program and erase operations and why their granularities differ.
- Explain SLC, MLC, TLC and QLC in terms of bits and distinguishable threshold states without inventing universal P/E cycle counts.
- Compute data capacity from synthetic page/block geometry, then trace an out-of-place update and identify valid, invalid and erased pages.
- Distinguish host and NAND writes, calculate write amplification over a defined interval, and explain controller management techniques at awareness depth.
- Derive and calculate TBW, DWPD, rated average daily host-write budgets and workload totals with decimal units and explicit rating periods.
- Interpret the exact 480 GB DC600M and DC2000B comparison records without converting a rating into a guarantee of lifespan or measured performance.

## 2. Prerequisite recall, notation and safety

Read [module orientation](README.md), [learning notes](learning-notes.md) and the preceding [HDD lesson](01-hdd-platters-seek-time-and-rotational-latency.md). Recall bits and bytes (Module 02), memory and persistence (Modules 01 and 05) and the distinction between latency and throughput. No transistor fabrication, semiconductor physics calculations, programming or privileged device access is required.

| Readiness question | Your response before checking |
|---|---|
| How many distinct binary patterns do two bits represent? | |
| How many bytes are in 16 KiB? | |
| How many GB make one decimal TB? | |
| What is the difference between volatile and nonvolatile storage? | |
| What HDD components cause seek and rotational wait? | |
| Does a 480 GB capacity specify how many bytes can be written over five years? | |

Check after attempting: 4 patterns; 16,384 B; 1000 GB; volatile state normally requires continuous power, whereas nonvolatile media can retain stored states without it; head/actuator and platter rotation; no, capacity and cumulative write rating are different. Revisit the related topic before proceeding if any reasoning is missing.

| Symbol | Meaning and units |
|---|---|
| b, B | bit, byte; 1 B = 8 b |
| kB, MB, GB, TB | decimal powers of 1000 bytes |
| KiB, MiB, GiB | binary powers of 1024 bytes |
| k | number of bits encoded per cell |
| p | nominal data bytes per NAND page in a simplified geometry |
| n | number of pages per erase block |
| C | advertised SSD capacity in decimal TB for endurance arithmetic |
| E | rated total host-write amount in decimal TB (TBW: terabytes written) |
| d | number of days in the stated rating period |
| w | workload mean host writes, TB/day unless explicitly labeled GB/day |
| H, F | host-write bytes and internal NAND-write bytes over the same interval |
| WAF | write amplification factor, F/H, dimensionless |
| P/E | program/erase cycle |
| DWPD | drive writes per day, expressed as full advertised-capacity equivalents per day |
| LBA | logical block address, not a physical flash coordinate |
| FTL | flash translation layer; controller-managed logical-to-physical mapping |
| ECC, PLP | error-correcting code, power-loss protection |

A decimal TB is 1,000,000,000,000 B. A binary TiB is 1,099,511,627,776 B. Use decimal capacity consistently in the TBW/DWPD calculations. In examples, use 365 days per year for planning rather than counting actual calendar days. A vendor warranty may have different terms.

**Safety:** all activities in this lesson use paper or a calculator and supplied specifications. Do not generate writes to estimate endurance, fill a disk, open a drive, modify firmware, manually issue TRIM, change caches, format, access raw storage, run self-tests or use elevated privileges. Do not inspect a failing device by creating additional I/O. If specifications or health are unavailable, mark U (not exposed/unverified). Read [Labs/README.md](Labs/README.md) before the later optional observation activity; no observation run is required here. Paper route P is fully valid. Do not publish serial numbers, private paths, machine identifiers or confidential logs.

## 3. NAND flash: cells and stored information

### 3.1 Cell intuition (awareness)

A cell is a tiny physical recording element. Conceptually, a NAND cell has a transistor whose conduction behavior changes with the stored electrical charge. A threshold voltage is the control voltage associated with a change in conduction behavior. Electronics can distinguish ranges of this threshold and assign binary information to those ranges. Floating-gate and charge-trap implementations differ physically, so use this threshold model only as an abstraction. No universal threshold voltages or exact bit-to-state ordering are assumed.

Recording changes the stored charge state. Reading senses the cell response relative to reference levels. Erasing restores a group of cells to a state suitable for later programming. An SSD does not use the ordinary NAND logic gate from Module 03 as its storage cell; the name refers to the flash array organization. The device stores data in nonvolatile media, but its controller can also use volatile memory for temporary work. These are different layers.

A single bit has two possible values. With two bits, combinations 00, 01, 10 and 11 represent four possible values. In general, k bits require 2^k distinguishable encoded states. For a conceptual multi-bit cell these are threshold ranges, not k separate switches within the cell.

| Cell type | Bits per cell | Ideal distinguishable states | Engineering intuition |
|---|---:|---:|---|
| SLC (single-level cell) | 1 | 2 | Fewer levels; typically less demanding state discrimination |
| MLC (multi-level cell, common two-bit product usage) | 2 | 4 | More bits per cell; additional state distinctions |
| TLC (triple-level cell) | 3 | 8 | Higher density and more precise sensing/programming |
| QLC (quad-level cell) | 4 | 16 | Still greater bit density; performance and endurance depend on implementation |

MLC can also be a general term for multiple bits per cell. Here use the common two-bit product meaning. The table does not rank actual SSD lifetimes: different NAND processes, controller designs, spare capacity, temperature, firmware and workloads can change the device-level outcome. Do not memorize a universal P/E cycle-count table. 3D NAND describes physical stacking of cells; SLC/MLC/TLC/QLC describe encoding density. A 3D TLC drive is therefore not a contradiction.

Consider an invented group of 1024 cells with no metadata, redundancy or unusable states. At 1 bit/cell the mathematical information capacity is 1024 bits = 128 B. At 4 bits/cell it is 4096 bits = 512 B. This demonstrates density only. It does not predict the capacity, cost or speed of a manufactured drive, because usable capacity also depends on the physical organization and controller reservations.

### 3.2 Why read, program and erase are distinct

| Operation | Conceptual purpose | Typical granularity in the lesson model |
|---|---|---|
| Read | Sense recorded state and decode data | Page |
| Program | Record a new state in eligible erased media | Page |
| Erase | Reset a group of cells for future use | Whole erase block |

The teaching model treats a page as a unit of data programming/reading and a block as the erase unit. Real NAND may expose partial-page operations, multiple logical pages associated with multibit cells, paired pages, planes and specific programming-order constraints. The exact requirements depend on the NAND type. Do not infer that a cell is individually host-addressable or that all SSDs use the geometry in Section 5.

A flash page cannot in general be overwritten arbitrarily like a RAM location. Programming and erasing operate differently on threshold states, and block erasure can destroy other valid pages if they are not preserved. A controller can avoid rewriting the original page immediately by placing a new version in a suitable erased location. Topic 05 will study the mapping and reclaim procedure in more detail.

## 4. SSD architecture and organization

### 4.1 Original roadmap architecture

```text
Host -> SSD controller -> NAND channels -> package/die -> erase block
                                                              |
                                               +--------------+----------+
                                               | page 0 | page 1 | ... |
                                               +------------------------+
                                                  each page has cells
Read/program: page-level intuition; erase: whole erase block
```

The diagram is a conceptual hierarchy, not a device layout or electrical schematic. Each connection represents communication or containment as appropriate. The host submits logical requests; it does not choose physical cell coordinates. A channel may serve multiple dies and packages; details of planes and chip organization are deferred. Pages in the model belong to erase blocks, and cell states encode the page's data. In multi-level NAND, multiple data pages may share cell groups; the hierarchy is a pedagogical simplification, not a claim that every logical page owns an entirely separate set of physical cells.

| Component | Function | Distinction to remember |
|---|---|---|
| Host (computer/OS) | Requests logical storage operations | Does not normally manage raw flash cells |
| Host-facing interface | Carries commands, data and completion status | SATA/NVMe/PCIe details belong to Topic 03 |
| SSD controller | Schedules requests, maps addresses, manages errors and flash media | Not the NAND storage itself |
| Channel | Path used by controller to communicate with flash | Independent channels can enable concurrent media activity |
| NAND package/die | Physical semiconductor components containing flash arrays | Not necessarily one host-visible disk |
| Erase block | Collection of pages managed for erase operations | Not the same as filesystem allocation block or host sector |
| NAND page | Typical granularity for flash data access/programming | Not automatically 4 KiB or one logical block |
| Cell | Physical state-holding element | Encodes one or more bits, not a file or LBA |
| Optional DRAM or other controller memory | Temporary metadata/data workspace | Ordinary DRAM is volatile |

### 4.2 Reading and updating data: a host perspective

```text
Application/file read or write
          |
          v
OS storage stack and possible RAM cache
          |
          v
Host interface: logical request (LBA/range)
          |
          v
SSD controller: lookup, scheduling, ECC, media operations
          |
          v
NAND channels -> dies -> physical pages in erase blocks
          |
          +---- data/status returns through controller and host stack
```

For a read that actually reaches the device, the controller identifies the physical recording associated with the logical address, issues media operations, senses and decodes data, applies error correction where necessary, and returns the requested data/status. Caches can satisfy some requests before the medium is read. The request does not cause a platter to rotate. Media access, queueing, decoding and data movement still consume time.

For a write, the controller can allocate a suitable flash location, program data, update its mapping and later reclaim the old location. Buffers and internal scheduling may influence when each step occurs. A host acknowledgement is not proof that all relevant data and metadata have reached a durable state. The actual completion contract depends on the stack, flush semantics and power-loss protection. This distinction is developed in Topic 09; do not try to test it by interrupting power.

### 4.3 HDD, SSD and RAM compared

| Property | HDD | NAND SSD | Ordinary DRAM |
|---|---|---|---|
| Primary role | Persistent secondary storage | Persistent secondary storage | Volatile working memory |
| Recording mechanism | Magnetic states | Charge-dependent threshold states | Electrically maintained state, refreshed periodically |
| Access mechanism | Mechanical positioning and electronic read/write | Electronic controller and media operations | Electronic memory access |
| Update intuition | Can modify magnetic recording, subject to recording/layout constraints | Program/erase asymmetry, often out-of-place updates | Arbitrary ordinary memory updates without flash block erasure |
| Typical exposed unit | Logical storage block | Logical storage block | CPU-visible byte-addressed memory abstraction |
| Reliability | Mechanical/media/electronic failures possible | Wear, retention, electronics and firmware failures possible | Volatile contents lost on power removal; errors possible |

SSD is not a faster replacement for RAM in all respects. It provides persistence, usually a block interface and a different latency/throughput regime. A program may use RAM as a cache for SSD data; this can make file-level timings appear much faster than actual media access. Topic 07 will explain boundary-aware performance metrics.

## 5. Mathematical flash geometry

Geometry describes the organization of a hypothetical array. Use only supplied page size and pages per block; don't derive real geometry from device marketing capacity, reported sector size or a filesystem block size.

For p data bytes per page and n pages per erase block:

`block data bytes = p × n`

Units cancel as `(B/page) × (pages/block) = B/block`. If m equal blocks are assumed and no overhead is modeled, total data bytes = m × n × p. Real dies include reserved space, bad blocks and metadata; the formula is not an estimate of exposed SSD capacity unless those assumptions are justified.

### 5.1 Roadmap example: 16 KiB pages, 256 pages/block (S → D)

1. Page payload = 16 × 1024 B = 16,384 B.
2. Pages per erase block = 256.
3. Block payload = 16 × 256 KiB = 4096 KiB.
4. Divide by 1024 KiB/MiB: 4096/1024 = 4 MiB.
5. Cross-check in bytes: 16,384 × 256 = 4,194,304 B = 4 × 1,048,576 B.

This assumes data bytes only, excluding spare/ECC/metadata areas. It is synthetic geometry, not a Kingston or Seagate physical specification. A single 4 KiB host write need not correspond to one full physical page program and certainly does not imply a single block erase on that command. The controller may combine data, use smaller programming units where supported, buffer, relocate or update mappings. A host-visible 4 KiB logical block, where that size is exposed, is an address unit; the NAND page and erase block are physical abstractions. Topic 04 formalizes logical addressing.

### 5.2 Fresh guided geometry exercise

Assume 8 KiB data pages, 128 pages per erase block and 32 equal erase blocks. Calculate page bytes, block bytes and total ideal data bytes before looking below.

Check: 8 × 1024 = 8192 B/page; 8192 × 128 = 1,048,576 B/block = 1 MiB; 32 × 1 MiB = 32 MiB = 33,554,432 B. No metadata or reserved areas are included. If a logical device reports a 512 B sector, that does not change the invented NAND geometry and does not prove how sectors are mapped.

## 6. Out-of-place updates and controller management (awareness)

### 6.1 Why invalid does not mean erased

Use a miniature paper model with one logical block per physical page, one four-page erase block A and a second empty block B. Assume every replacement is written to an eligible erased page; mapping changes are successful; no failure occurs mid-step. E means erased/eligible, V means the current valid copy, I means obsolete/invalid. Real mapping, programming and recovery rules are more complex.

```text
Initial map: L0 -> A0, L1 -> A1
A: [L0 V] [L1 V] [ E ] [ E ]
B: [ E ]  [ E ]  [ E ] [ E ]

Host updates L0; program A2, switch L0 mapping, mark old A0 invalid:
A: [ I ]  [L1 V] [L0 V] [ E ]
B: [ E ]  [ E ]  [ E ]  [ E ]
Map: L0 -> A2, L1 -> A1
```

The logical address L0 remains stable from the host's perspective. Its current physical location changes. A0 is obsolete, but it has not magically been erased. When reclaiming A, copy both current pages to B, update mapping, then erase the entire A block. The model requires valid data preservation before erase. If a host writes another version of L1 to A3 before reclaim, the number of current logical blocks is still two. Draw this case independently in the notes.

| Stage | A pages | B pages | Mapping |
|---|---|---|---|
| Initial | L0 V, L1 V, E, E | E, E, E, E | L0→A0; L1→A1 |
| Update L0 | I, L1 V, L0 V, E | E, E, E, E | L0→A2; L1→A1 |
| Copy current pages to B and update mapping | I, I, I, E | L0 V, L1 V, E, E | L0→B0; L1→B1 |
| Erase A | E, E, E, E | L0 V, L1 V, E, E | L0→B0; L1→B1 |

The example counts 1 host page update and 3 physical page programs (the replacement plus two relocations) after initialization. The old A0 contents may remain until actual erasure. This model does not guarantee physical deletion or represent the exact ordering used by any SSD. Topic 05 includes deallocation and more complete mapping exercises.

### 6.2 What the controller manages

| Mechanism | Why it exists | Limitation |
|---|---|---|
| FTL | Translate stable host logical addresses into changing media locations | Mapping granularity and recovery methods vary |
| Garbage collection | Recover erased capacity by moving retained data and erasing reclaimable blocks | Competes for flash resources; can add internal writes |
| Wear leveling | Distribute programming/erasing across eligible media | Reduces uneven wear, not infinite life |
| Overprovisioning | Reserve media capacity for internal management | Not identical to filesystem free space; size depends on device |
| ECC and bad-block management | Detect/correct certain errors and retire unusable blocks | Correction capacity and spares are finite |
| DRAM or pseudo-SLC cache | Buffer, manage metadata or temporarily program fewer bits per cell for performance | Presence and behavior are device-specific; bursts need not persist at same speed |

TRIM/deallocation informs supported devices that specified logical ranges are no longer needed by the host. It can assist reclamation but is neither guaranteed immediate erase nor secure sanitization. Do not run it manually. Wear leveling, garbage collection and deallocation are distinct mechanisms; later study will explain their interaction. The above model needs no physical storage actions.

## 7. Finite program/erase endurance and write amplification

### 7.1 Why NAND wears

Repeated programming and erasing stresses physical structures involved in retaining charge. Over time the device may become less able to maintain sufficiently distinguishable states; correction and retirement mechanisms manage some errors. Wear is not the only limitation: data retention depends on conditions including temperature and previous wear; electronics, firmware, power interruption and physical damage can also cause loss. Reading does not itself count as a full program/erase cycle, although reads may contribute to disturbance and maintenance activity on real devices. Do not equate a host write request with one complete P/E cycle of a specific block.

Endurance is the cumulative writing workload a device is rated to tolerate under stated conditions. Retention is the ability of the medium to preserve data over time. Durability is a property of a storage system's commitment to retaining completed data across specified failures; nonvolatile media alone does not guarantee durability. Availability is the ability to access a service or data when needed. Reliability covers behavior over time under specified conditions. These concepts overlap but do not mean the same thing.

### 7.2 Host writes and NAND writes are different boundaries

Host writes are bytes issued to the SSD at its external logical interface. NAND writes count programming activity inside the flash media at the defined internal boundary. Internal copying and data management may add writes. Application bytes written need not equal SSD host writes (the OS/filesystem may add or combine work). Define the period and both measurement boundaries before using a ratio.

`WAF = NAND write bytes / host write bytes = F/H`, for H > 0.

WAF is dimensionless. It is not a percentage of capacity used, a failure probability, or the same as a vendor TBW rating. If H=0 the ratio is undefined for that interval, even if internal maintenance produces NAND writes. Values depend on implementation, workload, caching, sampling interval and counter definitions. The simplified examples do not establish a universal minimum for all possible real counter regimes or devices.

### 7.3 Roadmap example: 150 GB internal, 100 GB host (S → D)

1. Define a single interval with 100 GB host writes and 150 GB NAND data writes.
2. Convert both into the same units; because each is decimal GB, the units cancel directly.
3. Compute 150/100 = 1.5.
4. The internal writes are 50 GB greater than host writes in this simplified example, equivalent to 50% additional bytes relative to the host total.

A second example uses the Section 6 trace. Exclude initialization, metadata, erase operations and different page sizes. Host writes = one page payload; NAND programs = three page payloads. Ratio = 3/1 = 3. The ratio is a paper-model result, not measured WAF. Erasing a block is not counted as a page program in this numerator.

If a vendor rates host TBW, compare actual or projected **host** writes to that host rating. Do not multiply host writes by WAF and compare the larger number to a host TBW rating; that mixes boundaries and double-counts the controller-level factors embodied in the rating. When exploring raw flash endurance at a separate internal boundary, the analysis needs actual physical geometry, spare capacity, workload, mapping and counter definitions. That is beyond this module.

## 8. TBW and DWPD: the rated-write budget

### 8.1 Capacity versus cumulative writes

A 1 TB SSD can store approximately one advertised TB of addressable data at a time, subject to actual exposed capacity and filesystem overhead. It can have a 600 TBW rating even though it cannot store 600 TB at once: logical addresses may be reused over time. In the rating convention here, 600 TBW means a rated cumulative 600 TB of host writes under specified test/workload and product conditions. It is not 600 TB of free space or a calendar-expiration timestamp.

DWPD (drive writes per day) expresses the average full-drive-capacity equivalents of writes per day for a rating period. One DWPD for a 480 GB device means a host-write budget equivalent to 480 GB/day, not a requirement to overwrite all addresses every day. Daily values can fluctuate, but the rating interpretation and warranty conditions must still be checked. Do not mistake rated averages for a recommended maximum daily schedule or instantaneous throughput.

### 8.2 Derive the formulas

Define C in decimal TB, E in decimal TB of rated host writes, d in days. Total full-drive equivalents = E/C. Divide by days:

`DWPD = E / (C × d)`

Rearrange by multiplying both sides by C × d:

`E = DWPD × C × d`

Average rated daily host-write budget: `E/d` TB/day or `1000 × E/d` GB/day. Equivalently `DWPD × C` TB/day. For a workload writing w TB/day over d days, projected host writes = w × d TB; workload DWPD = w/C. Use d = years × 365 for the authored planning examples. All denominators must be positive; a missing/unknown rating cannot be replaced by zero.

For a constant workload across a period, the fraction of the stated write rating represented by the workload is `(w × d)/E` (dimensionless) and its percentage is that fraction × 100. If only prior accumulated host writes are known, subtract them from E to compute a remaining *arithmetic budget*, never a forecast of reliable time left. If negative, the numeric rating has been exceeded; do not infer the drive has physically failed or remains safe to use.

### 8.3 Roadmap worked example: 1 TB, 600 TBW, five years

- C = 1 TB; E = 600 TB; d = 5 × 365 = 1825 days.
- DWPD = 600/(1 × 1825) = 0.328767… ≈ 0.3288 DWPD.
- Rated daily amount = 600/1825 = 0.328767… TB/day.
- Convert to decimal GB: 328.767… GB/day ≈ 329 GB/day.
- Cross-check: 0.328767… × 1 × 1825 = 600 TB. Use the unrounded value for verification.

The calculation normalizes a rating; it does not assert a measurement of device performance or actual endurance. If a workload were observed to be 100 GB/day for 365 days at the host boundary, its accumulated writes would be `100 × 365 = 36,500 GB = 36.5 TB` (conditional on constancy). Over five 365-day years, the same assumed rate gives 182.5 TB, about 30.42% of 600 TBW. The straight-line extrapolation 600/36.5 ≈ 16.44 years is **not** a predicted lifespan or an extended warranty. Workload changes, wear, retention, environmental conditions, component failures and the calendar terms all matter. No real host counter was collected for this example.

### 8.4 Roadmap worked example: 2 TB, 0.5 DWPD, five years

1. Total days = 1825.
2. Full-drive equivalents/day = 0.5; daily rated writes = 0.5 × 2 TB = 1 TB/day.
3. E = 0.5 × 2 × 1825 = 1825 TBW.
4. Reverse check: 1825/(2 × 1825) = 0.5 DWPD.

A different rating period requires recalculation. A three-year normalization of the same 1825 TB number would yield a larger DWPD number, not a magically changed total endurance. Read the actual rating period before comparing products.

### 8.5 Worked planning case: variable writes

Invent a workload writing 180 GB/day for 100 days and 40 GB/day for 265 days. Host total = 18,000 + 10,600 GB = 28,600 GB = 28.6 TB. Mean = 28,600/365 ≈ 78.356 GB/day. A simple unweighted mean of the two daily rates, 110 GB/day, would be wrong because the durations differ. On a hypothetical 1 TB, 300 TBW drive, this annual total corresponds to about 9.53% of the stated rating. It is not a probability of failure or a SMART wear percentage. Compare cumulative host bytes rather than assuming every day is the busiest one; separately plan for write peaks, capacity and sustained performance.

## 9. Interpreting real manufacturer specifications (M) without benchmarking

The roadmap comparison uses the following two **exact capacity variants**. The numbers are reported product specifications, not observations, measured workload results or a purchasing recommendation. A third HDD comparison record is in Topic 01. Interface limits are studied in Topic 03.

| Field | M-S: Kingston DC600M 480 GB | M-N: Kingston DC2000B 480 GB |
|---|---|---|
| Advertised capacity | 480 GB | 480 GB |
| NAND technology | 3D TLC | 3D TLC |
| Form factor | 2.5-inch | M.2 2280 |
| Interface | SATA Rev. 3.0, 6 Gb/s | PCIe Gen 4 ×4 NVMe |
| Reported sequential read/write | 560/470 MB/s | 7000/800 MB/s |
| Reported steady-state 4k read/write | 94,000/41,000 IOPS (random) | 530,000/32,000 IOPS |
| Rated host writes | 876 TBW | 350 TBW |
| Published 5-year DWPD rating | 1 | 0.4 (rounded) |
| Hardware power-loss protection | Reported yes | Reported yes |
| Exact raw page/block geometry | Not listed in this comparison | Not listed in this comparison |

A manufacturer uses its own workload and test conditions, often referencing standardized endurance workloads. For these particular published product rows, DC600M footnote 5 identifies the JEDEC Enterprise workload (JESD219A) for both TBW and DWPD. DC2000B footnotes 3 and 4 identify the JEDEC Client workload for TBW and Enterprise workload for DWPD, respectively. Therefore calculating 350/(0.48 × 1825) is a numerical normalization of the stated TBW, not proof that the two workload-based ratings are experimentally interchangeable. The comparison is conditional on the published conventions, not an equal-workload test. The DC600M conditional warranty also uses a vendor SATA wear indicator, while DC2000B references its NVMe Percentage Used indicator; consult applicable warranty terms rather than assuming the calendar alone determines coverage. JESD218/JESD219 refer to SSD endurance requirements/test methods and workload definitions respectively; this lesson does not teach or certify normative conformance. Before using a specification in a report, locate the exact capacity row, document/revision and any relevant workload/conditioning/warranty footnotes. Preserve the vendor's `4k` label rather than silently converting it to a particular request size if conditions are not confirmed. Do not combine rates and latency numbers from unrelated measurement regimes. PLP refers to a device feature with a defined protection scope, not guaranteed application-level crash safety or a substitute for backup. No device is assumed installed on your machine.

### 9.1 Normalize both ratings

Both capacities = 480/1000 = 0.48 TB. Five-year simplified denominator C × d = 0.48 × 1825 = 876 TB. The roadmap independent problem is DC600M's 876 TBW over 1825 days:

- M-S: 876/876 = 1 DWPD; 876/1825 = 0.48 TB/day = 480 GB/day.
- M-N: 350/876 = 0.399543… DWPD ≈ 0.4; 350/1825 = 0.1917808… TB/day ≈ 191.8 GB/day.

Use the unrounded 350 TB figure for exact arithmetic rather than recomputing from the rounded 0.4 DWPD (which gives 350.4 TB). This numerical difference is not evidence of an error or equivalent test conditions; the vendor footnotes identify different workload definitions. Equal nominal capacity does not imply equal write budgets. Both use TLC, so the cell-type label alone cannot explain their different ratings. Their intended use, controller design, firmware and provisioning may differ; do not assert a specific reason without product evidence.

### 9.2 Prepare for the assessed project: 250 GB/day scenario

Synthetic team workload, 250 GB/day at the host boundary, constant over 1825 days. Convert to 0.25 TB/day; projected writes = 0.25 × 1825 = 456.25 TB. Workload DWPD = 0.25/0.48 ≈ 0.52083.

| Device | Rated budget (TB) | Projected host writes (TB) | Arithmetic comparison only |
|---|---:|---:|---|
| DC600M 480 GB | 876 | 456.25 | 419.75 TB below rating |
| DC2000B 480 GB | 350 | 456.25 | 106.25 TB above rating |

The M-S rating accommodates the synthetic total under this simple arithmetic, M-N's does not. Since the published TBW workloads differ, the arithmetic is a screening comparison only, not an equal-workload endurance ranking. This does not select a device for actual deployment. Determine compatibility, workload patterns, peak/sustained writes, data protection, current vendor terms and the real host-write rate. A faster advertised read interface does not establish a higher write rating. No hardware purchase or stress test is required.

## 10. Engineering applications and trade-offs

Storage for AI systems is not merely a capacity decision. A dataset scan may favor high sustained byte throughput. Random metadata lookups and small index reads may favor low response time and concurrency. Training checkpoints and dataset staging can write significant data; the workload total and temporary peaks matter. Model-serving workloads often read artifacts and caches, while logging or frequent model updates can add substantial writes. The workload must be specified before predicting whether storage is a bottleneck.

| Engineering context | Reason to consider SSD | Trade-off or verification question |
|---|---|---|
| Software development and local build caches | Scattered access, dependency and metadata reads | Are file reads actually cache hits? How much temporary space is needed? |
| Data engineering ETL and indexing | Many small operations, repeated staging | What are the host-write volume, I/O mix and sustained rates? |
| ML training and checkpoints | Dataset preparation and repeated state snapshots | What is the retention policy, daily write budget and restore plan? |
| Model inference services | Model artifact loading and local caching | What is the actual bottleneck: storage, RAM, network or compute? |
| DevOps and infrastructure | Local workspace and logs | How will health, capacity, backups and maintenance be monitored? |
| Archival storage | Electronic access can help retrieval | Compare retention, recoverability, capacity and cost; no universal media ranking |

SSD strengths include lack of mechanical positioning, potential media parallelism and compact form factors. Limitations include finite endurance, write variability, thermal constraints and the possibility of sudden failure. Burst rates may benefit from cache; sustained rates after cache exhaustion or during garbage collection can differ. Avoid universal speed ratios. Never infer sustained performance from one sequential maximum, and do not infer drive lifetime from a capacity or NAND label. Important data should have independent recoverable copies, regardless of media.

## 11. Guided practical learning (paper only)

1. Draw the original host/controller/channel/package/die/block/page/cell hierarchy on paper. Label each arrow with what moves or what is contained. Mark a possible RAM cache as volatile and the NAND medium as nonvolatile.
2. Reproduce the 16 KiB × 256 geometry calculation, writing units at every step. Check bytes and MiB independently. Explain why a logical 4 KiB write does not prove page geometry.
3. Draw four pages in two blocks and simulate the Section 6 update using E/V/I. Mark the mapping after each stage. Explain why invalid pages are not eligible to reprogram until the necessary erase and why erasing before preserving valid data is unsafe in the paper model.
4. Calculate WAF for 100 GB host and 150 GB NAND data. Label each boundary; explain why the host TBW comparison must use host bytes rather than WAF-adjusted bytes.
5. Recalculate both roadmap endurance examples and the manufacturer 480 GB example. Check the formula forward and backward with a calculator. Record model, exact capacity, reported rating, period, assumptions and missing specifications. If the source is unavailable, use the supplied M rows and say the original footnote has not been independently reopened by you.
6. Write one paragraph explaining why a device that has consumed 50% of a nominal TBW budget does not have a 50% probability of failing. Include three other failure or reliability caveats. Record any correction without erasing the original attempt.

| Evidence ID | Required artifact | Label |
|---|---|---|
| T02-A | Own hierarchy diagram and RAM comparison | D (own reasoning) |
| T02-B | Geometry worksheet with unit checks | S input, D result |
| T02-C | Annotated E/V/I mapping trace | S input, D result |
| T02-D | WAF and two endurance calculations | S input, D result |
| T02-E | Capacity-specific specification comparison and conditions | M, D; U for missing fields |
| T02-F | Failure-caveat explanation and fresh retry | D |

Use [learning-notes.md](learning-notes.md) for dates, assumptions, original work, corrections, evidence locations and score. An actual observed hardware field is O only if collected during a permitted activity; none is necessary here. Do not copy derived answers into observation columns.

## 12. Independent practice — attempt before checking

| ID | Task |
|---|---|
| Q01 | Explain how a cell retains bits and why that is distinct from a volatile controller buffer. |
| Q02 | For 2048 ideal cells, calculate the ideal number of encoded bits and bytes with SLC, TLC and QLC. How many states per TLC cell? |
| Q03 | Synthetic geometry: 32 KiB per page, 128 pages per erase block. Find block data bytes and MiB. |
| Q04 | Explain why an already programmed page cannot in general be arbitrarily overwritten like RAM. What should be preserved before block erase? |
| Q05 | In the Section 6 initial map, update L1 to A2 instead of L0; retain L0. Copy both valid pages to B (L0→B0, L1→B1) and erase A. Draw each state and compute model WAF after initialization. |
| Q06 | During a defined interval, 80 GB host writes and 120 GB NAND writes occur. Calculate WAF. What if host bytes are zero? |
| Q07 | 480 GB, 876 TBW over 1825 days: compute DWPD and the daily rated amount in GB. |
| Q08 | A 2 TB SSD is rated 1200 TBW over five years of 365 days. Calculate DWPD and daily budget. |
| Q09 | A 0.96 TB drive is rated 0.8 DWPD for three years of 365 days. Calculate rated TBW. |
| Q10 | A hypothetical 1 TB, 400 TBW drive receives 200 GB/day for five years. Calculate total and fraction of rating. Does this establish lifespan? |
| Q11 | Half of a rated write budget has been consumed. Explain why that does not mean half of reliable lifetime is left, and list three failure caveats. |
| Q12 | Both M-S and M-N are 480 GB TLC SSDs. Why can their host-write ratings differ, and why would a 250 GB/day workload require more than read-speed comparison? |

### 12.1 Worked solutions (open after attempt)

**Q01.** A cell's charge-dependent threshold state can remain without ordinary power; sensing and decoding recover bits. A DRAM buffer is volatile and may contain temporary data or mapping information. Retained cell contents alone do not prove durable completion of a write.

**Q02.** SLC: 2048 × 1 = 2048 bits = 256 B; TLC: 2048 × 3 = 6144 bits = 768 B; QLC: 2048 × 4 = 8192 bits = 1024 B. TLC needs 2³ = 8 distinguishable states. The capacities ignore all practical overhead.

**Q03.** 32 × 1024 × 128 = 4,194,304 B = 4 MiB. Check: 32 × 128 = 4096 KiB; divide by 1024.

**Q04.** Program changes eligible flash states; reuse generally requires erase at block granularity. Preserve each still-valid page and its correct logical mapping before erasing the block. Updating only one host block is not identical to a raw page rewrite.

**Q05.** A becomes [L0 V, I, L1 V, E], B remains empty, map L0→A0, L1→A2. Copy to B as stated; then A is all E, B=[L0 V,L1 V,E,E]. One replacement and two relocations = three NAND page programs for one host page update; WAF=3 under the given model.

**Q06.** 120/80=1.5. With zero host writes the denominator is zero, so WAF is undefined; it must not be reported as zero or infinity without an explicitly defined alternative metric.

**Q07.** Convert 480 GB to 0.48 TB. 876/(0.48 × 1825)=1 DWPD. 876/1825=0.48 TB/day=480 GB/day.

**Q08.** d=1825; 1200/(2 × 1825)≈0.328767 DWPD; daily rated amount=1200/1825≈0.657534 TB/day≈657.5 GB/day. Capacity is not the daily budget.

**Q09.** d=1095; E=0.8 × 0.96 × 1095=840.96 TBW. Cross-check: divide E by 0.96 × 1095.

**Q10.** 0.2 × 1825=365 TB; 365/400=0.9125=91.25% of the rated amount. Under these assumptions the total is 35 TB below the rating, not a guarantee of successful operation or warranty coverage.

**Q11.** The ratio measures cumulative host writes relative to a stated rating, not a survival distribution or remaining P/E cycles of every block. Possible caveats: retention/temperature conditions, component or firmware failure, unexpected power interruption, uneven wear and changing workload. State at least three and do not claim backups are optional.

**Q12.** Same density and capacity do not determine controller behavior, reserve, product validation or workload conditions. 250 GB/day ×1825=456.25 TB; compare 876 and 350 TBW separately. Check actual write pattern, interface compatibility, sustained behavior and recovery needs; do not treat synthetic estimates as measurements.

## 13. Common errors and correction method

| Misconception | Correct reasoning |
|---|---|
| NAND block is a filesystem block | NAND erase geometry and host/filesystem layers are different. |
| SSD has no moving parts, so access is instantaneous | Controller, queues, media and transfers impose delays. |
| One host write erases exactly one NAND block | Mapping, buffering and reclaim are device-specific. |
| Invalid means erased | Obsolete data can persist physically; erase is separate. |
| Every TLC drive has the same lifespan | Product design, conditions and workload differ. |
| TBW is usable capacity | TBW accumulates writes over time. |
| Multiply host workload by WAF to check host TBW | Use host bytes against a host-write rating. |
| 0.4 DWPD is exact for every product period | Published values can be rounded; use TBW and stated period. |
| Normal health or unused TBW guarantees safety | Health and endurance are limited indicators, not guarantees. |
| Hardware PLP means all application data is safe | Protection scope and software persistence contracts matter. |
| Stress testing proves endurance | Unsafe, outside scope and not a valid inference from a small test. |

When a calculation is wrong, retain the original attempt, identify its unit/denominator/boundary mistake, derive a corrected result and check a fresh example. When evidence is missing, use U rather than inventing a value. Do not run physical tests to correct paper arithmetic. A new attempt should demonstrate reasoning, not memory of the answer key.

## 14. Mastery and completion gate

Score each core item: 0 = not demonstrated/incorrect; 1 = partial or guided; 2 = independently correct with explanation and traceable evidence. No averaging away missing competencies. Complete all original roadmap requirements before advancing.

| Core gate | Independent demonstration | Score (pending) |
|---|---|---|
| G1 — Geometry | Draw NAND hierarchy and independently calculate block payload from unseen page size/count with units. Distinguish host logical blocks. | |
| G2 — Endurance calculation | Independently solve two fresh TBW/DWPD conversions, daily budget and reverse-check the arithmetic. | |
| G3 — Operation and mapping | Explain program vs erase; independently trace an update with valid/invalid/erased state and preserve valid data. Explain WAF boundary. | |
| G4 — Reliability and interpretation | Explain at least three failure caveats, reject lifespan/failure-probability claims, interpret an exact capacity-specific rating and identify unknowns. | |

Fresh assessment inputs (do not use worked key until you attempt): geometry 64 KiB/page × 64 pages/block; rating A = 1.6 TB, 1460 TBW, five years; rating B = 0.5 TB, 0.6 DWPD, three years. Draw a three-page block with two valid pages and one erased page, update one logical page, and explain how another block can receive both live pages before reclaim. Explain three failure caveats. Record your own answer in the journal before checking.

Check fresh numeric answers only: geometry 4 MiB; rating A = 1460/(1.6 × 1825)=0.5 DWPD, daily amount 0.8 TB=800 GB; rating B = 0.6 × 0.5 ×1095=328.5 TBW. Paper trace should show stable logical addresses, moved physical mapping, old copy invalid and retained pages protected before erase. If the answers were seen before attempt, choose fresh numbers and get an independently derived reference. Score 2 requires independent demonstration, not a correct copied number.

Safety and evidence integrity are separate vetoes. A destructive action, skipped safety rule or fabricated observation invalidates the relevant assessment. Stop, document the issue honestly, remediate with paper reasoning and seek authorized help where needed. All four rows must reach 2 with both vetoes clear. Revisit in 1–3 days and before the capstone. This lesson records no actual learner scores.

## 15. Summary and next lesson

NAND stores bits using distinguishable physical states; pages and erase blocks represent different media operation granularities. An SSD controller bridges logical host requests to media operations and manages wear, errors, reclamation and temporary data. Rated TBW and DWPD describe a specified cumulative host-write workload, not capacity, physical NAND writes, failure probability or a guaranteed service lifetime. These distinctions support later interface comparisons, logical addressing, FTL traces, I/O metrics, durability and capacity planning.

Next: `03-sata-nvme-and-pcie-storage-interfaces.md`. Proceed only after independently demonstrating the core gate and according to the prescribed learning sequence.
