# 08 — Swap, Pagefile and Memory Pressure

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `08-swap-pagefile-and-memory-pressure.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](07-shared-libraries-and-shared-memory-mappings.md) · [Next lesson](09-resident-memory-virtual-memory-and-page-cache.md)

## 1. Introduction: when working memory becomes scarce

Imagine a computer with several applications open: an editor, a browser, and a document-processing application. Each needs some working memory. The operating system (OS) also needs memory for its kernel, drivers, filesystem metadata, and cached data. Physical RAM is finite, while applications can request new memory at unpredictable times.

A computer does not necessarily become unhealthy when nearly all its RAM contains something. It may be using spare capacity to cache recently read files so that a second read is faster. Some of these pages can be given to another workload if needed. Other pages hold important application state that cannot be discarded simply because another program requests memory.

The OS must determine which physical frames can be made available, which contents must be preserved, and how to meet new demands without excessively delaying useful work. This is the problem of **memory reclamation**. If satisfying demand becomes difficult enough to compete with ongoing work, the system experiences memory pressure. Storage-backed paging and memory compression are possible mechanisms for dealing with that demand; neither creates additional physical RAM.

The central engineering question is therefore not “How much RAM is used?” It is “Can this workload obtain the memory it needs, at the required time and scope, without unacceptable loss of throughput, response time or reliability?”

### 1.1 Prerequisites and readiness

| Required knowledge | Recall before studying |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary units, percentages, powers of two, quotient and remainder. |
| Module 05 — Memory Architecture and Hierarchy | Physical RAM, CPU caches, latency versus bandwidth, locality. |
| Module 06 — Storage Devices and Data Persistence | Storage versus volatile memory, I/O latency, write buffering, persistence. |
| Module 08 — Operating Systems and Process Management | Process identity, resource ownership, workload context, sampling. |
| Lessons 01–03 | Virtual addresses, physical frames, page tables, protection and MMU/TLB. |
| Lesson 04 | Demand paging, legal nonresident accesses, anonymous and file-backed mappings. |
| Lessons 05–07 | Memory regions, allocator reuse, private/shared pages and accounting overlap. |

**Entry check — answer before reading the solutions:**

1. Convert 4 KiB to bytes and 8 GiB to MiB.
2. What is the difference between RAM and an SSD?
3. Must an entire virtual mapping be resident in RAM?
4. Can a valid demand-zero page fault be resolved without reading a storage device?
5. Is freeing an object identical to reclaiming its physical page?
6. Why might adding the RSS of two processes overcount physical RAM?
7. Can an interval rate be inferred from one cumulative counter reading?

Answers: 4096 B and 8192 MiB; RAM holds working state and SSD provides persistent storage with different performance characteristics; no; yes; no; shared resident pages can appear in both counts; no, unless a valid baseline and interval are independently known. Revisit the relevant earlier lesson if any answer is unclear. Previous file delivery does not establish learner mastery.

### 1.2 Learning objectives and depth contract

After this lesson, independently:

- Explain what memory reclamation does and classify clean file-backed, dirty file-backed, anonymous, and nonreclaimable pages.
- Distinguish free memory, available memory, RAM non-free percentage, swap capacity, occupied swap and current swap activity.
- Explain swap files, swap partitions, Windows pagefiles, and memory compression without equating them with virtual memory or physical RAM.
- Calculate occupancy, valid interval rates, and stall-time percentages with stated units and assumptions.
- Explain why page movement, stall time and application responsiveness matter more than one utilization number.
- Compare stable high-utilization and pressure scenarios, reject incomparable observations, and propose safe evidence to distinguish hypotheses.
- Explain the cost of repeated reclaim and refault activity, including thrashing, and its engineering implications.

**M (master):** free/available, clean and dirty file pages, anonymous pages, swap capacity/occupancy/activity, rate arithmetic, workload latency, reclamation and thrashing intuition. **A (awareness):** Linux swap files/partitions and compressed swap, Windows pagefile/commit, macOS compressed/wired memory, Linux Pressure Stall Information (PSI) and group-local pressure. **D (defer):** kernel replacement algorithms, detailed compression internals, swap or pagefile tuning, kernel performance profiling, cgroup configuration, and real pressure generation. Lesson 09 develops the broader memory metric dictionary, Lesson 10 develops copy-on-write, and Lesson 11 addresses safe OOM diagnosis.

## 2. Physical memory demand and reclamation

### 2.1 What is consuming the physical frames?

A physical frame is a fixed-size unit of RAM, as established in Lesson 03. At a particular time, a frame may hold process instructions, an anonymous working buffer, a cached file page, kernel data, or device-related memory. Some frames may be free. A page can be referenced by several process mappings, so counting process references is different from counting unique physical frames.

**Reclamation** means making a physical frame available for another use while respecting the contents and permissions of the original mapping. It is not necessarily the same as deleting a file, ending a process, freeing an application object, or reducing a virtual address-space extent. The OS may remove residency while keeping the original virtual region logically valid. If that page is accessed again, translation and fault handling may restore its contents into a frame.

A page that stores an allocated object does not automatically become reclaimable the moment the application no longer needs the object. The allocator may keep its block available for future use; other objects may also occupy the page. Recall the separate layers from Lesson 06: application lifetime, allocator ownership, virtual mappings, and physical residency.

### 2.2 Reclaim candidates and their backing

A **clean file-backed page** contains data consistent with its backing file under the OS's coherence rules. A **dirty page** contains modifications that must be preserved according to its mapping semantics. “Dirty” is a technical term for changed data, not corrupted data. A **pinned page** is prevented from being repurposed while a particular use requires it to remain resident. Actual reclaimability depends on permissions, references, backing validity, kernel policy and current activity.

| Page category | What must be preserved? | Possible reclamation action | What later access may require |
|---|---|---|---|
| Eligible clean file-backed page | Original valid file contents | Discard resident copy without writing it back | Reload from file or use another cached copy |
| Eligible dirty shared file-backed page | Modifications owed to the backing file | Writeback, then reclaim when safe | Read the appropriate backing contents |
| Eligible modified anonymous or private copy page | Private working contents, not just original file bytes | Preserve through compression or swap if supported; reclaim frame when safe | Recover stored contents, possibly decompress or read backing storage |
| Untouched or reconstructible zero contents | Required logical zero value | Avoid or discard a dedicated frame where semantics allow | Provide a valid zero-filled representation |
| Pinned, wired or otherwise unreclaimable page | Active state that cannot currently be evicted | Retain until the restriction is removed | Existing frame remains available to permitted accesses |

These are possible actions, not a universal victim-selection algorithm. A private modification to a file-backed mapping does not necessarily belong in the backing file. A clean file page may be actively used, pinned, or expensive to reclaim. A dirty page may be in the middle of writeback. A modified anonymous page with no valid recoverable copy cannot be simply discarded while its contents remain required.

### 2.3 Reclamation workflow

The following is the module's conceptual reclamation flow:

```text
Demand increases → OS evaluates reclaim candidates
       ├─ clean file-backed page: may discard, later reload from file
       ├─ dirty file-backed page: may need writeback before reclaim
       ├─ eligible anonymous contents: may compress / page to swap if configured
       └─ pinned or otherwise unreclaimable: cannot simply discard
                    ↓ free frame for new demand (if possible)
                    ↓ later access may fault and restore contents
```

The branches represent possible page treatments; a pinned page does not produce a free frame by itself. If no suitable candidate can be reclaimed quickly enough, a request may wait, fail or trigger further OS-specific responses. Do not infer an OOM termination solely from this conceptual diagram.

In a typical permitted eviction:

1. The OS identifies a candidate and determines its backing and whether it can safely stop being resident.
2. It preserves required contents, if necessary, through the appropriate backing mechanism.
3. It updates relevant mapping/residency information and ensures translation consistency before repurposing the frame.
4. The reclaimed frame can satisfy other demand.
5. A later permitted access may fault; the OS resolves it from the appropriate backing, if resources allow, and retries the access.

This is the inverse side of the demand-paging intuition introduced in Lesson 04. Hardware address translation does not itself choose which application data to discard. The OS and backing mechanisms govern residency; the hardware enforces address translation and protection. Some reclaim is background work, while reclaim on an allocation path can delay the requesting task. Linux supports both forms; the exact trigger, policy and timing depend on its implementation and configuration.

### 2.4 A small conceptual frame ledger

**MODEL:** reuse the module's model E only here: 16-bit virtual addresses (`0x0000–0xFFFF`), 15-bit physical addresses (`0x0000–0x7FFF`), 256 B pages and frames, 128 physical frames, 32 KiB of modeled RAM. Consider five occupied frames in this subset, all distinct, no aliases, other frames outside the subset unmodeled. No page-table overhead, concurrency, compression, readahead or new demand until the stated event. Assume a fixed valid file backing and a successful writeback/swap operation whenever specified. Do not confuse these 256 B units with the separate 4 KiB counter examples later.

| Frame | Contents | Candidate status in this exercise |
|---|---|---|
| `0x05` | Clean file page | Eligible now |
| `0x09` | Dirty shared file page | Eligible after required writeback succeeds |
| `0x20` | Anonymous modified page | Eligible after contents are safely saved to swap |
| `0x21` | Pinned page | Not eligible |
| `0x22` | Active anonymous page | Keep resident under the exercise's policy |

Suppose the next workload needs three new frames and the first three candidates are successfully reclaimed. Initially the five modeled occupied frames contain `5 × 256 = 1280 B` of resident data. After reclaim, three frames or `3 × 256 = 768 B` are newly available; the retained two frames contain `2 × 256 = 512 B`. After new demand occupies those three reclaimed frames, this subset is again fully occupied (1280 B). Reclamation changed which contents are resident, not the RAM capacity. Re-accessing an evicted legal mapping may require a new frame, which could require further reclamation. This exercise is a subset accounting model, not a claim about the rest of the physical frame pool.

## 3. Swap and pagefiles

### 3.1 Why a backing mechanism exists

Virtual memory is the system of address-space abstraction, translation, protection, sharing, and residency management. It can exist without configured swap or a pagefile. Swap is a mechanism that can preserve eligible memory contents outside their ordinary uncompressed resident frames. In conventional disk-backed paging, some contents can be stored on a storage device and restored when accessed again.

Consider an anonymous buffer holding a batch-processing application's intermediate results. It has no original ordinary file from which its modified contents can simply be reconstructed. If the OS needs its physical frame and the page is eligible, it may preserve those contents using an available swap mechanism. The application can retain the logical right to access its virtual page even after that page becomes nonresident. The physical frame may be reused by another workload. A later reference can cause a recoverable page fault and the contents can be restored to some frame, not necessarily the old frame.

```text
Before eviction                   After successful eviction
Process virtual page P            Process virtual page P
        |                                 |
        v                                 v
Resident frame F with data D      Nonresident mapping + backing reference
                                          |
                                          v
                                  Preserved contents D in swap
Frame F remains occupied          Frame F may be used for new demand

Later legal access to P
        |
        v
Fault resolution → obtain a frame → restore D → update mapping → retry
```

The diagram assumes a conventional storage-backed swap path, no compressed cache and successful resolution. Some implementations use a compressed-memory tier or keep a swap-backed page resident at the same time. Occupied swap and resident RAM are not necessarily disjoint accounting categories for logical contents.

### 3.2 Linux swap files, partitions and compressed configurations (A)

Linux systems may have no swap, a swap file located in an ordinary filesystem, a dedicated swap partition, or supported compressed-memory configurations. The kernel manages paging according to its policies and the nature of the backing. A swap partition is a designated storage region; a swap file uses supported file-backed storage as swap backing. Both can serve the purpose of preserving eligible pages. Neither is universally superior without workload, storage, filesystem and operating-policy context.

Linux also supports optional compressed-memory arrangements. For example, zswap can retain compressed swap-page contents in a RAM-based cache, reducing some backing-device traffic in exchange for CPU and RAM overhead. Its behavior depends on configuration. This does not mean every Linux system uses compression, that every page is compressed, or that a swap counter directly measures physical disk bytes.

No swap setup, resizing, disabling or tuning is required in this module. Whether these mechanisms are available is a system-specific fact, not a prerequisite for learning the model.

### 3.3 Windows pagefile and commitment (A)

A Windows **pagefile** is an OS-managed backing file that can support moving eligible modified contents out of RAM and increasing the system's commitment capacity. Pagefiles can also support certain crash-dump requirements. The system may use a pagefile even when a snapshot of physical memory does not appear alarming; conversely, some systems may operate without one, subject to their requirements.

The Windows memory manager distinguishes virtual-address reservation, commitment and residency. A reserved address range is not proof that the pages are physically resident. Committed private memory represents a backing obligation; a system-wide commit charge approaches a limit according to system configuration. The `Committed x/y` display in Task Manager represents system commitment relative to that limit, not physical RAM usage or bytes actually paged out to disk. Do not treat pagefile occupancy as identical to system commit.

A Windows hard fault may need to read a page from a mapped executable/data file or from a pagefile. A soft fault may be resolved without such backing-store access, for example by using already-resident data or demand-zero handling. Thus “hard faults per second” is not interchangeable with “pagefile reads per second.” Recall Lesson 04's distinction between normal fault resolution and invalid accesses.

### 3.4 macOS compression, wired memory and swap (A)

macOS Activity Monitor exposes a Memory Pressure indicator and categories such as compressed memory, wired memory, cached files and swap used. Pressure reflects multiple conditions, not a conversion of memory-used percentage into a color. Wired memory must remain resident for its intended use; cached file contents may be useful but can often be repurposed when safe. Compression can make more working capacity available without first moving those contents to storage. Swap Used is a stock of backing space occupied, not an interval rate. A nonzero compressed or swap value with stable response and low pressure is not by itself a failure.

Activity Monitor's labels and accounting depend on macOS version. Do not equate them with Linux `MemAvailable`, `pswpin`, or PSI. For this lesson use only the platform-specific sample cases; actual inspection procedures are reserved for the guided lab.

### 3.5 Compression: why CPU work can trade for physical capacity

Lossless compression represents compressible data with fewer bytes while allowing restoration of the original contents. A compressed pool consumes physical RAM and metadata. Compressing and decompressing uses CPU time; benefits depend on data compressibility, policy and access frequency. Some data cannot be reduced enough to justify the work.

**MODEL:** Assume 64 pages of 4 KiB each contain compressible data. The compression mechanism stores each page in 2 KiB and requires 8 KiB aggregate metadata. No other overhead, page rounding, fragmentation, concurrent access, or extra copies in this example. Original footprint: `64 × 4 = 256 KiB`. Compressed pool including metadata: `64 × 2 + 8 = 136 KiB`. Net modeled saving: `256 − 136 = 120 KiB`, or `120 / 256 × 100 = 46.875%`. This is an illustrative byte-accounting exercise, not a guarantee of reclaiming exactly 120 KiB on a real OS. Actual pool allocation and residency vary. Restoring a page can require decompression and ordinary frame allocation.

| Mechanism | Main resource trade-off | What it does not do |
|---|---|---|
| Discard eligible clean file pages | More available frames now versus possible later file reads | Does not remove the backing file |
| Writeback dirty file pages | Preserving modifications may require I/O before safe reuse | Does not mean every dirty page can immediately be reclaimed |
| Conventional storage-backed swap | More reusable frames versus backing-store I/O and possible later stalls | Does not add physical RAM or replace the MMU |
| Compressed-memory pool | Potential lower footprint versus CPU and pool overhead | Does not guarantee every page compresses well |
| Retain pinned or wired pages | Preserve required residency versus fewer reclaimable frames | Does not make those pages available to arbitrary workloads |

## 4. Free memory, available memory and pressure

### 4.1 Different questions, different metrics

An OS may maintain caches so recently accessed files and metadata can be accessed more quickly. A low unused-frame count is therefore not automatically a capacity emergency. Some of the frames that are not currently free could be reclaimed in time to serve new allocations. Some cannot. The cost of reclaiming them is as important as their count.

| Term | Question answered | Important limit |
|---|---|---|
| Installed RAM | How much physical RAM is installed? | Not necessarily all usable by the OS |
| Usable RAM / total in specified tool | How much RAM is accounted as usable in this scope? | May differ from installed memory or container limits |
| Free RAM | How much memory is currently unused under this tool's definition? | Does not include every reclaimable resource |
| Available RAM | How much memory is estimated to be usable for new demand under tool-specific assumptions? | Not guaranteed allocatable capacity or a universal formula |
| Non-free RAM | How much of the chosen total is not labeled free? | Includes more than application-private resident data |
| Reclaimable memory | Which occupied resources may be repurposed under applicable conditions? | Not all reclaimable bytes can be reclaimed instantly or without cost |
| Memory pressure | Is memory demand competing with usable resources and delaying work? | Cannot be diagnosed from one usage percentage |

For Linux, `MemAvailable` is an estimate of memory that can be used for new applications without swapping; it accounts for factors such as free pages, page-cache reclaimability and reclaimable kernel memory. It is not simply `MemFree + Cached`. The procps-ng `free` utility documents its `used` column as total minus available in its current definition; verify the actual installed version rather than applying that formula to every tool or historical release. The non-free calculation in this lesson is explicitly `total − free`, and must not be mislabeled as that `used` column.

### 4.2 Why high usage can be healthy

**SAMPLE A:** a machine is running a steady data-processing workload and caching frequently read files. 90% of its usable RAM is non-free, 2 GiB is estimated available, no swap movement is recorded in the interval, and latency remains within the observed baseline. These observations do not support harmful current pressure. They do not prove the machine will have enough memory for future larger workloads.

**SAMPLE B:** another interval also reports 90% non-free RAM, but available memory is falling, swap-in and swap-out rates are rising, and tasks are stalling. The same non-free percentage is now accompanied by evidence that the memory subsystem is competing with useful work. Pressure is a plausible and supported interpretation; exact root cause still requires workload context and other corroborating metrics.

The two cases have equal non-free percentages but different availability, activity and application outcomes. A utilization threshold alone cannot distinguish them. The 90% value is a synthetic example, not an OS warning threshold.

### 4.3 When reclamation becomes expensive

A workload has an **active working footprint**: the code and data it repeatedly needs over a relevant interval. This is an intuitive workload property, not a claim that it equals a platform's reported process working-set metric. A short burst can use available frames and finish quickly. A larger or long-running workload may repeatedly request pages that were recently evicted.

```text
Demand competes with reusable frames
        |
        v
Reclaim / writeback / compress / swap
        |
        v
A recently evicted page is needed again
        |
        v
Fault + restoration + possibly further reclaim
        |
        v
If repeated excessively: less useful work per unit time
```

**Thrashing** refers to a pathological pattern in which frequent reclaim/refault or paging activity substantially interferes with useful progress. It is not merely a high swap-usage number or a single major fault. An ordinary initial model load may produce many file-backed faults and then settle. Conversely, a workload repeatedly cycling through data that does not fit in usable memory can cause sustained delays. Severe pressure can also occur with zero configured swap, through other reclaim mechanisms and allocation stalls or failures. A low or zero swap rate does not prove that all memory demand is comfortably satisfied.

The engineering consequences include longer request latency, reduced throughput, variable completion times, delayed allocation, and possibly memory-related failures. Other bottlenecks such as CPU contention, slow storage, lock contention, or network delays can also affect response time. A diagnosis must not convert correlation into proof of the exact cause.

## 5. Mathematical foundations: stocks, ratios and flows

All following numerical fixtures are **MODEL** or **SAMPLE** data; the arithmetic is **CALC**. They are not measurements. They use independent, larger accounting models, not the 32 KiB RAM and 256 B page size of model E. No real allocation or file I/O is required.

### 5.1 Units and notation

| Symbol | Meaning |
|---|---|
| `T` | Usable physical RAM total in the stated scope |
| `F` | Free RAM under the stated metric definition |
| `A` | Available RAM estimate |
| `C` | Configured swap capacity |
| `U` | Occupied swap capacity |
| `N0`, `N1` | Counter readings at the beginning and end of an interval |
| `ΔN` | Change in counter, `N1 − N0` |
| `Δt` | Positive elapsed time in seconds |
| `P` | Bytes per counted page or accounting unit, explicitly specified |
| `B` | Byte |
| `KiB`, `MiB`, `GiB` | 1024 B, 1024 KiB, 1024 MiB respectively |
| `µs` | Microsecond; 1 second = 1,000,000 µs |
| `ms` | Millisecond; 1 second = 1000 ms |

Before division, align units. Percentages are dimensionless ratios multiplied by 100. Decimal GB means 10^9 B; GiB means 2^30 B. Do not divide a value in MiB by a value in GiB without converting one to the other's unit.

A **stock** is a quantity at an instant, such as occupied swap in MiB. A **flow** or rate describes movement during an interval, such as KiB/s. A **cumulative counter** records events or accounted units from a defined starting point; it must be differenced to obtain an interval quantity. A pressure-time percentage is neither stock nor byte-flow rate.

### 5.2 Core formulas

- Non-free physical memory in this definition: `T − F`.
- Non-free percentage: `(T − F) / T × 100`, for `T > 0`.
- Available percentage: `A / T × 100`, for `T > 0`.
- Swap occupancy percentage: `U / C × 100`, for `C > 0`.
- Swap free capacity (same scope/definition): `C − U`.
- Page movement in an interval: `ΔN = N1 − N0`.
- Page rate: `ΔN / Δt` pages/s.
- Accounted byte rate: `ΔN × P / Δt` B/s.
- Accounted KiB rate: `ΔN × P / (1024 × Δt)` KiB/s.

Do not subtract an availability estimate from a free quantity to infer a guaranteed cache size. Do not add overlapping OS memory categories to force reconciliation. When `C = 0`, report swap occupancy percentage as **not applicable**, not 0% from division by zero. A known 0 B occupied with zero configured swap is still a valid stock observation. A missing stock or counter is UNKNOWN, not a numeric zero.

### 5.3 Worked example 1 — high non-free RAM and stable swap

**SAMPLE (roadmap fixture):** Linux-like usable RAM 8 GiB, free 256 MiB, available 3072 MiB; configured swap 2048 MiB; occupied swap 512 MiB. No scope change; fixed capacity. First convert the total to MiB:

1. `8 GiB × 1024 MiB/GiB = 8192 MiB`.
2. Non-free RAM = `8192 − 256 = 7936 MiB`.
3. Non-free percentage = `7936 / 8192 × 100 = 96.875%`.
4. Available percentage = `3072 / 8192 × 100 = 37.5%`.
5. Swap occupancy = `512 / 2048 × 100 = 25%`.
6. Unoccupied swap capacity = `2048 − 512 = 1536 MiB`.

In the next 10 seconds, suppose the `pswpin` and `pswpout` counters both increase by zero. That means no movement was recorded by those counters in the interval. The 512 MiB occupied stock could reflect prior activity. There is no sufficient evidence here of harmful current pressure, and we do not know task latency or stall behavior from these stocks alone.

**Independent check:** non-free plus free equals total (`7936 + 256 = 8192 MiB`); available equals 3/8 of usable RAM; occupied plus unoccupied swap equals capacity (`512 + 1536 = 2048 MiB`). Non-free and available percentages are not complements because available is not simply free.

### 5.4 Worked example 2 — counter rates

Linux-like `pswpin` and `pswpout` represent cumulative swap-page accounting events. Use a documented accounting unit for the specific interface and configuration; for every page-counter calculation here, assume 4096 B = 4 KiB per counted unit. These counters are not every major fault, every disk operation, or physical device byte counts. A compressed configuration may change the relationship between accounted page movement and disk traffic.

**SAMPLE:** In a 10 s interval, swap-in increases by 320 pages. Swap-out increases by zero in this particular example.

1. `ΔNin = 320 pages`.
2. `320 / 10 = 32 pages/s`.
3. `32 × 4096 = 131072 B/s`.
4. `131072 / 1024 = 128 KiB/s`.
5. Total accounted bytes over the interval = `320 × 4096 = 1310720 B = 1280 KiB`.

Check the result by calculating directly in KiB: `320 × 4 KiB / 10 s = 128 KiB/s`.

**Additional roadmap practice:** 160 pages over 5 s also yields `160 / 5 = 32 pages/s`, or `32 × 4 = 128 KiB/s`. The same rate over different intervals does not imply the same total quantity.

### 5.5 Gross activity is not net occupancy change

**SAMPLE:** fixed swap capacity 4096 MiB; occupied swap stock at both endpoints is 1024 MiB. In a 10 s interval, `pswpin` increases by 2560 pages and `pswpout` increases by 2560 pages (4 KiB per counted unit).

- Occupancy at each endpoint = `1024 / 4096 × 100 = 25%`.
- Swap-in rate = `2560 × 4 / 10 = 1024 KiB/s = 1 MiB/s`.
- Swap-out rate = `2560 × 4 / 10 = 1024 KiB/s = 1 MiB/s`.
- Gross accounted page movement rate = `1024 + 1024 = 2048 KiB/s = 2 MiB/s`.
- Observed occupied stock change = `1024 − 1024 = 0 MiB`.

Equal endpoint occupancy does not mean no paging occurred. Conversely, occupied capacity cannot generally be reconciled by merely subtracting swap-in page counts from swap-out counts. A swap slot may remain associated with resident contents, be released when no longer needed, be reused, or be affected by other accounting and configuration changes. Keep measured stock differences and counter-derived flows separate. Do not infer actual storage-device throughput by adding these counters.

### 5.6 Validating counter intervals and tool semantics

Before calculating a rate, verify:

1. Same system, boot or counter epoch, resource scope, counter definition and accounting unit at both endpoints.
2. Known positive elapsed time, not an assumed interval contradicted by timestamps.
3. Both readings available and comparable; no reset, unknown wrap, or discontinuity.
4. For a monotonic cumulative counter, `N1 ≥ N0`. A decrease is a rejection condition in this curriculum model, not a negative paging rate. Do not attempt counter-wrap correction without documented evidence.
5. If the interface already reports an interval rate, do not difference it again. Use its displayed units.

Linux's `vmstat` command can provide interval activity fields, but the first report's rate fields may summarize activity since boot. The process and memory stock fields are instantaneous even in that report. A first-line boot average is not evidence for the latest 10 seconds. Later interval reports can be used only with known tool semantics and units. Actual command usage is reserved for the guided lab; no commands need to be executed for this lesson.

## 6. Pressure Stall Information and workload evidence (A)

### 6.1 What PSI measures

Linux Pressure Stall Information (PSI) reports the time impact of contention for CPU, memory and I/O resources in a supported scope. For this lesson only memory PSI is relevant. A memory stall means a task is delayed because of memory-related resource contention. PSI is not a count of bytes allocated, pages swapped, or CPU utilization. It can support a pressure hypothesis even when swap traffic is zero.

- `some`: time during which at least one task in the scope experiences a stall due to the resource.
- `full`: time during which all non-idle tasks in the scope are simultaneously stalled due to the resource.
- `avg10`, `avg60`, `avg300`: reported recent percentage averages over their respective time scales.
- `total`: cumulative stall time, in microseconds, for the stated category and scope.

A `full` stall interval is contained within `some` stall time for memory. The two percentages must not be added; they are not disjoint categories. `some` time is not a sum of each task's stall duration. Ten tasks simultaneously stalled for one second contribute one second to the relevant scope-level time, not ten seconds. A moving average and an exact difference of cumulative totals need not match because the time windows and accounting methods differ.

### 6.2 Worked example 3 — stall-time percentages

**SAMPLE (roadmap fixture):** same Linux memory PSI scope, same counter epoch, positive elapsed time of 10 seconds. `some total` increases by 2,000,000 µs; `full total` increases by 500,000 µs.

Convert the elapsed time first:

`10 s × 1,000,000 µs/s = 10,000,000 µs`.

Then calculate:

- `some = 2,000,000 / 10,000,000 × 100 = 20%`.
- `full = 500,000 / 10,000,000 × 100 = 5%`.
- Under these assumptions the portion of elapsed time with some but not full memory stall is `20 − 5 = 15` percentage points.

Verify `0 ≤ full ≤ some ≤ 100%`, and verify by converting the deltas into seconds: 2 s and 0.5 s divided by 10 s. Do not treat 20% as “20% of RAM is used” or infer an individual process's time from the scope total. Reject reset/discontinuous counters and inconsistent units; if a small sampling skew or rounding makes a real comparison questionable, record the limitation rather than forcing a conclusion.

### 6.3 Host versus restricted resource scope

A host, virtual machine, or resource-controlled group may have different effective capacity and pressure. For example, a Linux cgroup can be subject to memory controls and report group-scoped pressure. The host may have substantial available RAM while a group experiences reclaim, stalls or memory failures due to its resource constraints. Likewise a virtual machine's view of memory is not automatically the physical host's view. Group counters cannot be mixed with host totals as if they describe the same scope.

Container isolation and detailed control configuration are deferred. At this level, record the measurement scope and only compare like with like. If scope cannot be established, mark UNKNOWN and do not calculate a misleading capacity ratio. A host's apparently healthy free memory does not rule out a local constraint.

## 7. Integrated trend analysis: separate observation from diagnosis

### 7.1 Supplied five-point timeline

**SAMPLE:** invented Linux-like host H, boot epoch A, fixed usable RAM 8192 MiB and swap capacity 2048 MiB. Counters use 4 KiB units, PSI cumulative `some total` is in µs. The same data-processing workload's representative operation latency is supplied at each timestamp, in ms; no guarantee that workload intensity is identical. The data deliberately illustrate cache-friendly usage, pressure and apparent relief. They are not actual system observations and are not the later guided lab's G fixture.

| t (s) | Free (MiB) | Available (MiB) | Swap used (MiB) | pswpin (pages) | pswpout (pages) | PSI some total (µs) | Latency (ms) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 256 | 3072 | 512 | 1000 | 2000 | 1000000 | 50 |
| 10 | 192 | 2944 | 512 | 1000 | 2000 | 1000000 | 52 |
| 20 | 96 | 512 | 640 | 1320 | 34768 | 3000000 | 180 |
| 30 | 80 | 384 | 768 | 2920 | 67536 | 7000000 | 290 |
| 40 | 160 | 2048 | 768 | 2920 | 67536 | 7000000 | 70 |

The first row contains stocks and cumulative baselines but no preceding interval in the dataset. An interval rate is assigned to its ending time. For the interval 10–20 s, for example:

- Available percentage at 20 s: `512 / 8192 × 100 = 6.25%`.
- Occupancy at 20 s: `640 / 2048 × 100 = 31.25%`.
- Swap-in rate: `(1320 − 1000) × 4 / 10 = 128 KiB/s`.
- Swap-out rate: `(34768 − 2000) × 4 / 10 = 13107.2 KiB/s`.
- PSI some: `(3000000 − 1000000) / 10000000 × 100 = 20%`.
- Latency ratio relative to t0: `180 / 50 = 3.6` times. This is not a claim that pressure explains all 130 ms of extra latency.

**CALC — expected ledger** (non-free, available and occupancy percentages rounded to two decimals where needed; rates in KiB/s):

| t (s) | Non-free % | Available % | Occupied % | Swap-in | Swap-out | PSI some % |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 96.88 | 37.50 | 25.00 | — | — | — |
| 10 | 97.66 | 35.94 | 25.00 | 0 | 0 | 0 |
| 20 | 98.83 | 6.25 | 31.25 | 128 | 13107.2 | 20 |
| 30 | 99.02 | 4.69 | 37.50 | 640 | 13107.2 | 40 |
| 40 | 98.05 | 25.00 | 37.50 | 0 | 0 | 0 |

Checks: all stock ratios are in valid ranges, the counter changes are nonnegative, all intervals are 10 s, and the rate and stall columns are not stocks. The swap-out counters are deliberately synthetic and need not be reconciled to net occupied capacity by an in-minus-out identity; no physical disk-byte measurement was supplied.

### 7.2 How to interpret the timeline

| Interval | Observation | Supported interpretation | What remains unknown |
|---|---|---|---|
| 0–10 s | Low free, substantial available, no recorded paging/stall, similar latency | No sufficient evidence of harmful active pressure in this interval | Future capacity, exact cache composition and workload demand |
| 10–20 s | Available decreases, paging and PSI increase, latency rises | Memory pressure likely contributes to latency | Exact workload growth, other bottlenecks and responsible task |
| 20–30 s | Availability low, sustained movement, larger stall fraction and latency | Continued harmful pressure is supported; repeated reclaim is a concern | Whether sustained reclaim/refault and poor throughput meet a thrashing diagnosis |
| 30–40 s | Available recovers, counters stable, latency improves while swap remains occupied | Active pressure appears relieved in this sampled interval | Cause of relief, persistent workload changes, long-term stability |

A line plot of Available (MiB) against t, a second plot of PSI some (%) and a third plot of latency (ms) can make the changes easier to inspect. Use separate panels or clearly separated axes and units, not a single mixed-unit sum. Mark the interval-ending time for rates and PSI percentages; do not plot the baseline as if a zero interval measurement were supplied. No live chart is required; draw on paper.

Do not conclude that the program has a memory leak, that every observed stall came from swap, or that the pressure is solved permanently. Such conclusions require additional evidence. An authorized future assessment could compare bounded workload sizes, request latency and throughput, memory availability, paging/reclaim and scope. No live stress experiment is allowed here.

### 7.3 Evidence-led reasoning sequence

```text
Confirm scope, time, units and counter continuity
        |
        v
Separate stocks (RAM/swap) from interval rates and stall time
        |
        v
Compare availability and activity with workload response
        |
        v
State the supported hypothesis and alternative explanations
        |
        v
Identify missing evidence and a safe, bounded next assessment
```

Examples of alternative explanations: file-loading activity can cause faults without persistent pressure; a CPU-bound workload can have slow responses despite normal memory health; lock or I/O contention can contribute to stalls; an application may be retaining useful cache or unnecessary references. In a future authorized diagnostic workflow, compare like-for-like workloads, quantify changes and verify correctness. For this lesson write proposed actions only; do not change a running system.

## 8. Engineering implications, trade-offs and downstream relevance

### 8.1 Capacity planning is a workload question

A system needs enough effective memory capacity to maintain acceptable useful work for its expected workloads. This does not imply that every byte of a dataset or every reserved virtual address must be resident. It means accounting for active data, concurrent working state, shared pages, relevant OS/runtime overhead and the cost of any required reclamation. The appropriate margin depends on variability, resource controls, response-time objectives and the cost of failure.

**MODEL — deliberately simple capacity budget:** An isolated workload is planned with 6144 MiB of usable RAM, including a 1536 MiB allowance for system/runtime overhead and a 512 MiB margin for uncertainty. Assume that three workers each need 1024 MiB of simultaneously resident private memory, plus a single 768 MiB resident shared read-only mapping, all other memory included in the allowance, no overlap between the allowance, worker pages and margin, no reclaim or compression, and no other workloads. The margin is a planning reservation, not an additional allocation.

- Three workers: `3 × 1024 + 768 + 1536 + 512 = 5888 MiB` budgeted, leaving `6144 − 5888 = 256 MiB` beyond the margin.
- Four workers: `4 × 1024 + 768 + 1536 + 512 = 6912 MiB` budgeted, exceeding the assumed capacity by `6912 − 6144 = 768 MiB`.

This budget can help explain why an extra worker could create pressure, but does not predict an OS failure threshold or exact peak. Shared physical pages must be counted only once in this model (Lesson 07). A production estimate would require observed peaks, scope-specific limits, realistic overhead and workload measurements. Do not start workers to reproduce the example.

### 8.2 Cause-specific choices and costs

| Possible future engineering choice | Why it might help | Trade-off or condition |
|---|---|---|
| Smaller bounded data batches | Reduce concurrently needed intermediate data | More batches or repeated setup may increase elapsed time |
| Fewer parallel workers | Reduce simultaneous private memory demands | May reduce throughput; contention can also decrease, so measure rather than assume |
| Release resources with ended useful lifetimes | Reduce unnecessary retained objects | Allocator reuse does not guarantee immediate OS reclamation; verify actual ownership |
| Preserve useful file cache where appropriate | Reduce repeated backing-file reads | Cache competes with other demand and has reclaim costs |
| Evaluate capacity with the responsible owner | Increase effective headroom where evidence supports it | Larger memory capacity costs money; local limits may matter more than installed RAM |

These are future design decisions to evaluate using authorized, bounded workloads. They are not instructions to alter a production system, terminate another process, or change the learner's primary computer. Every mitigation should have a verification criterion, for example: same logical output, lower peak memory demand and less stall time at acceptable latency and throughput. A proposal is not an observed improvement.

Disabling swap can reduce backing capacity or change reclamation choices. Enlarging a pagefile does not make ordinary storage access as fast as RAM. Dropping cached pages can remove useful data and create additional future reads. Such changes require system-specific analysis, appropriate authorization and the ability to recover. None is a default solution to high memory utilization or a permitted practical exercise in this module.

### 8.3 Why an AI engineer needs these concepts

| Engineering discipline | Example of the relevance | Scope of later study |
|---|---|---|
| Software engineering | Distinguish allocator retention from real workload growth and understand the cost of a larger active footprint | Language-specific profilers, data structures, allocation strategies |
| Data engineering | Large datasets, preprocessing batches and concurrent readers can compete for memory; file caching can reduce I/O | Streaming, batch sizing, buffering and controlled spill-to-disk |
| Backend and distributed systems | Per-worker private memory, request buffers and queues influence latency under concurrent demand | Backpressure, workload admission, concurrency controls and service capacity planning |
| DevOps, SRE and platform engineering | A high utilization dashboard does not diagnose pressure; combine rates, stalls, scope and service outcomes | Observability, incident response, memory limits and resource governance |
| Machine learning and deep learning | Data-loading workers and host-side preprocessing can consume RAM independently of model/device allocations | Training pipeline behavior and host/device memory profiling |
| MLOps and ML platform engineering | Serving replicas and model-loading activity can create workload-specific host memory peaks | Capacity engineering, model serving, resource management and scaling |
| Generative AI and LLM engineering | Loading model files and handling multiple requests requires understanding host-side working memory and cache behavior | Device memory, inference batching and KV-cache management |
| Agentic AI engineering | Concurrent tasks and retained intermediate state can increase working footprints | Bounded concurrency, lifecycle management and workflow reliability |
| AI infrastructure engineering | Memory headroom, storage-backed paging and stall costs affect cost-performance | GPU platforms, resource-aware scheduling, profiling and system optimization |
| Full-stack AI engineering | Client/server workloads have separate memory contexts and response-time objectives | End-to-end performance measurement and runtime-specific diagnosis |
| AI solution engineering and architecture | Resource estimates should reflect workload evidence, not RAM utilization alone | Deployment sizing, cost modeling, service-level requirements and reliability trade-offs |

System RAM and GPU/device memory are distinct resource domains for diagnosis, even though some hardware uses shared or unified physical memory. A GPU-memory error is not proof of system RAM exhaustion. The relevant architecture and device-specific metrics are covered in Module 16. No GPU installation or experiment is needed for this lesson.

## 9. Common mistakes and safety boundaries

| Misconception | Correct interpretation |
|---|---|
| Virtual memory is just using disk as extra RAM. | It is the address-space and protection abstraction; storage-backed paging is one possible backing mechanism. |
| Occupied swap means swap is currently busy. | Occupied swap is a stock; current movement requires comparable interval evidence. |
| Stable swap occupancy means no paging. | Gross in/out activity can occur while the stock stays stable. |
| Low free RAM proves the system needs more RAM. | Availability, reclaimability, workload behavior and outcomes matter. |
| Every cached page is immediately freeable. | Active use, dirty state, backing validity, pins and policy affect reclaimability. |
| A Windows pagefile is physical RAM. | It is backing storage; it may increase the commit limit, not installed RAM. |
| Every hard or major fault means swap-in. | A fault may read an ordinary mapped file, among other possibilities. |
| Zero swap activity means no memory pressure. | Reclaim and allocation stalls may occur without storage-backed swapping. |
| A swap rate is the actual SSD throughput. | Counter units and backing arrangements differ; separate device I/O measurement is needed. |
| PSI some/full percentages should be added. | Full stall time is a subset of some stall time for the same memory scope and interval. |
| PSI 20% means 20% of RAM is occupied. | It measures a fraction of elapsed stall time, not memory bytes. |
| A negative counter delta means memory was returned. | A cumulative counter decrease makes this interval invalid under the lesson contract. |
| One latency spike and a high RAM percentage prove thrashing. | Evidence of repeated costly reclamation/refault and impaired useful progress is needed. |
| The host has spare RAM, so a constrained worker cannot face pressure. | A process, VM or group can face an effective local resource constraint. |
| Turning off swap or clearing cache is the standard cure. | These changes can remove useful resources, worsen stalls or create new failures; they are not permitted here. |

**Practical safety contract:** all activities in this file are paper-based or calculator-based. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0 B. No programming, installation, elevated privileges, real memory inspection, test workload or OS configuration changes are required. Never intentionally exhaust RAM, generate sustained paging, run a stress tool, disable swap, resize a pagefile, drop caches, change memory-pressure controls, inspect private memory or terminate other processes. The supplied sample cases earn the required learning evidence without live execution. Later labs have a distinct optional observation-only route governed by the module README; those limits do not authorize experiments in this lesson.

If your actual machine is slow, unstable or reporting pressure, do not use it to reproduce these cases. Stop the exercise and use the supplied data. If needed, seek authorized local IT assistance. No user or process identifiers, raw paths, private memory addresses, credentials or dumps are needed. Mark evidence honestly: THEORY (mechanism), MODEL (assumed architecture), CALC (arithmetic), SAMPLE (invented case), LIVE (only actually observed by the learner), UNKNOWN (not accessible or verified). A copied answer key is not independent work or live evidence.

## 10. Practical exercises — complete before opening the worked solutions

**Materials:** this file, paper and calculator. Suggested duration: 45–75 minutes, flexible; time spent is not proof of mastery. Use exact units and show intermediate steps. For every scenario identify assumptions, result, and at least one limitation. The exercises are independent of the later G/I/P/K lab and assessment fixtures.

### Exercise 1 — redraw and classify reclaim candidates

Redraw the reclamation flow from memory. Consider four separate pages: (a) clean inactive file data with valid backing, (b) dirty shared file data, (c) modified anonymous working data, (d) pinned I/O buffer. For each, state what needs to be preserved, whether the page may be reclaimed under the given conditions, and what a later permitted access could require. Explain why a modified private file mapping cannot automatically be written back to the original file as a shared modification.

### Exercise 2 — calculate free, available and occupied fractions

**SAMPLE:** Linux-like usable RAM is 12 GiB, free RAM is 384 MiB, and available memory is 4608 MiB. Configured swap is 4 GiB, of which 1 GiB is occupied. Convert the relevant values to MiB. Calculate non-free memory in MiB and percent, available percent, occupied swap percent, and unoccupied swap capacity. State why available and non-free percentages need not sum to 100%.

### Exercise 3 — derive a swap rate and check its units

**SAMPLE:** 4 KiB accounting units, same boot and scope, 15-second interval. Swap-in counter changes from 700 to 1180, swap-out from 1200 to 2100. Calculate each delta, each pages/s rate, each KiB/s rate and the gross accounted rate. Then solve the roadmap practice example of 160 pages in 5 seconds. Explain why the gross rate is not automatically the device's physical throughput.

### Exercise 4 — compare stocks and flows

**SAMPLE:** configured swap remains 4096 MiB and occupied swap is 1024 MiB at both t0 and t10. In that interval 640 pages are counted in and 1280 out, with the assumed 4 KiB units. Calculate the occupied fraction at both endpoints, swap-in and swap-out rates, and net observed change in the occupied stock. Is the occupied fraction enough to infer paging activity? Must the net occupied stock change equal the difference between the in/out byte counts?

### Exercise 5 — reject invalid comparisons

For each proposed comparison decide VALID, INVALID, or UNKNOWN, state why, and compute a rate only when valid. Counter units are 4 KiB where stated; no wrap correction is available. Assume the same counter definition and epoch unless the context states otherwise. Classify byte-rate validity separately from count-rate validity when the accounting unit is unknown.

| Case | First reading | Later reading | Context |
|---|---|---|---|
| A | 100 at 0 s | 300 at 10 s | Same scope, boot, documented 4 KiB unit |
| B | 900 at 0 s | 20 at 10 s | Different boot epochs |
| C | 100 at 0 s | 300 at 10 s | First host counter, second group counter |
| D | 100 at 5 s | 110 at 5 s | Same reported timestamp; no independent interval |
| E | 100 at 0 s | unavailable at 10 s | Same scope, missing final reading |
| F | 100 at 0 s | 300 at 10 s | Same scope, unknown accounting unit |

Also explain why a first `vmstat` boot-average rate cannot be treated as a recent interval rate.

### Exercise 6 — memory compression and reclaim model

**MODEL:** 40 pages of 4 KiB are represented in a compressed pool at 1.5 KiB per page, with 4 KiB aggregate metadata. Assume no extra copies, rounding or other overhead. Calculate original footprint, compressed footprint, net modeled saving and percentage saved. Explain why a real OS may not reclaim exactly this many physical bytes and why compressed contents do not add installed RAM.

### Exercise 7 — PSI stall time

**SAMPLE:** same Linux memory scope and boot epoch, a 20-second interval. `some total` changes from 9,000,000 µs to 14,000,000 µs. `full total` changes from 2,000,000 µs to 3,000,000 µs. Compute both interval stall percentages and the some-but-not-full portion. Explain the difference between a cumulative total and `avg10`. What should you do if the final full delta exceeds the some delta for an otherwise precisely aligned teaching fixture?

### Exercise 8 — compare equal utilization with different pressure

The following two samples are independent intervals on systems with comparable 8 GiB usable RAM, not a single time series. Both have 90% non-free RAM, as rounded synthetic metrics.

| Case | Available at start → end | Current activity | Latency |
|---|---|---|---|
| A | 2 GiB → 2 GiB | Zero swap movement recorded, no supplied stall issue | Stable at baseline |
| B | 1 GiB → 384 MiB | Rising swap-in/out; memory stalls increase | Deteriorates |

State for each: what is observed, whether harmful pressure is supported, what cannot be concluded, and one additional measurement or contextual fact you would request. Explain why neither case justifies disabling swap, dropping caches, or intentionally stressing RAM. If you suspect thrashing in B, what additional pattern would strengthen that hypothesis?

### Exercise 9 — platform-specific interpretation

**SAMPLE:** (A) Windows machine: 8 GiB usable RAM, 2 GiB physically available, `Committed 11.5 / 12 GiB`; no other workload or commit change in a hypothetical instant. A request would require 768 MiB of additional private commitment. Calculate commit headroom and compare it with the request. Does this prove a real allocation failed? Are Windows hard faults always pagefile reads? (B) macOS machine: Memory Pressure remains green, Swap Used is nonzero, Compressed is nonzero, response stable. Is current harmful pressure established? (C) Linux host shows 3 GiB available, but a group reports memory stalls. Which scope should you investigate first, and what cannot be inferred from host available RAM alone?

### Exercise 10 — independent timeline and evidence ledger

Without copying the solution in §7, independently recompute all percentages and interval rates in the five-point timeline using the raw readings only. Plot availability and latency separately, mark interval-ending times, and write a short evidence ledger for the 20–30 s interval and the 30–40 s interval. For each record an observation, hypothesis, corroborating evidence, remaining uncertainty, and a bounded future validation criterion. Explain why a stable nonzero swap stock after t30 does not show continued swap movement. Do not claim an actual live observation.

## 11. Worked solutions and independent checks

### Solution 1

(a) If eligible and the file is a valid backing, discard the clean page without a writeback; later access may need a file reload. (b) Preserve modifications according to the shared file mapping's semantics; after successful required writeback and safe eligibility, reclaim; later access may restore from backing. (c) Preserve private contents through a suitable supported backing or compression mechanism, if available and permitted; a subsequent access may restore the original content to a new frame. (d) Keep the buffer resident until the pin is removed; it does not supply a reclaimable frame merely because demand increased. A private mapping's modifications are not ordinary shared writes into its backing file. The diagram should show a decision step, successful reclaim leading to available frames, and a separate not-eligible/failure path. Do not imply every candidate is reclaimed.

### Solution 2

`12 × 1024 = 12288 MiB` total, `4 × 1024 = 4096 MiB` configured swap and `1 × 1024 = 1024 MiB` occupied. Non-free `12288 − 384 = 11904 MiB`. Non-free percent `11904 / 12288 × 100 = 96.875%`. Available `4608 / 12288 × 100 = 37.5%`. Occupied `1024 / 4096 × 100 = 25%`. Unoccupied swap `4096 − 1024 = 3072 MiB`. Check: `11904 + 384 = 12288`; occupied and unoccupied sum to 4096 MiB. Availability includes more than unused RAM and is an estimate; it is not the complement of non-free memory.

### Solution 3

Swap-in delta `1180 − 700 = 480 pages`; `480 / 15 = 32 pages/s`; `32 × 4 = 128 KiB/s`. Swap-out delta `2100 − 1200 = 900 pages`; `900 / 15 = 60 pages/s`; `60 × 4 = 240 KiB/s`. Gross rate `128 + 240 = 368 KiB/s`. Independent check: `(480 + 900) × 4096 / (15 × 1024) = 368 KiB/s`. Roadmap practice: `160 × 4 / 5 = 128 KiB/s`. These are accounted flows; a compressed backend, buffering, device write patterns and other I/O can make physical throughput differ.

### Solution 4

Occupancy at both times `1024 / 4096 × 100 = 25%`. Swap-in rate `640 × 4 / 10 = 256 KiB/s`. Swap-out rate `1280 × 4 / 10 = 512 KiB/s`. Gross activity `768 KiB/s`. Observed stock change `1024 − 1024 = 0 MiB`. The endpoint stock is unchanged while both flows are nonzero. Occupied slot accounting is not a conservation equation formed from these counters alone. This is an invented fixture with specified stock and counter values, not a measured device trace.

### Solution 5

| Case | Decision | Reason and result |
|---|---|---|
| A | VALID | `200 / 10 = 20 pages/s`; `20 × 4 = 80 KiB/s`. |
| B | INVALID | Boot changed; no comparable cumulative baseline. |
| C | INVALID | Scope changed even if both readings are nonnegative. |
| D | INVALID | No known positive interval; division by zero prohibited. |
| E | UNKNOWN | Missing final reading; no rate. |
| F | UNKNOWN byte rate; VALID count rate | The counter-unit event rate is `200 / 10 = 20 counted units/s` under comparable counter semantics, but conversion to bytes/s is unknown until unit size is established. |

For F, a valid event delta does not authorize guessing the byte conversion. The first `vmstat` rate report can average from boot; it is not a rate specifically measured over the last requested interval. Its instantaneous memory stock fields remain a different category.

### Solution 6

Original `40 × 4 = 160 KiB`. Compressed `40 × 1.5 + 4 = 64 KiB`. Saving `160 − 64 = 96 KiB`. Percentage `96 / 160 × 100 = 60%`. Verify original equals compressed plus modeled saving. Real pool rounding, metadata, compressibility, copies, pinned state and overhead may differ; physical capacity is unchanged, only the possible footprint of retained contents changes. Compression consumes computation and does not guarantee low latency.

### Solution 7

Elapsed time `20 × 1,000,000 = 20,000,000 µs`. Some delta `14,000,000 − 9,000,000 = 5,000,000 µs`, so `25%`. Full delta `3,000,000 − 2,000,000 = 1,000,000 µs`, so `5%`. Some-but-not-full = `25 − 5 = 20` percentage points. Verify full is a subset of some. `total` is cumulative; `avg10` reports a recent average rather than an arbitrary exact interval difference. A full delta larger than some in this aligned model is inconsistent: reject the interval and recheck scope, units, timestamps and readings. Do not manipulate the data to fit the formula.

### Solution 8

A: high non-free stock but stable available, no recorded swap movement and stable latency; insufficient evidence of harmful current pressure. Unknown whether future demand will increase, and stalls not measured in full. Ask for same-scope stall trend or a comparable workload history. B: falling availability, rising movement, stalls and latency provide converging evidence for harmful pressure, but not an exact cause, leak or proof of thrashing. Ask for repeated reclaim/refault and useful-work throughput evidence together with workload size/concurrency. If pressure and poor throughput persist across comparable intervals, the thrashing hypothesis becomes stronger. Neither case authorizes unsafe tuning, memory stress or system changes.

### Solution 9

A: `12 − 11.5 = 0.5 GiB = 512 MiB` commit headroom. `768 MiB − 512 MiB = 256 MiB` shortfall under the stated fixed-limit assumption. A commitment constraint is plausible even though physical availability is 2 GiB. Actual outcome depends on the allocation type, concurrent releases, possible limit growth, and the actual error; failure is not established. Hard faults can read mapped files, not only pagefiles. B: current harmful pressure is not established by nonzero swap/compression when the supplied pressure indicator and response remain stable; investigate trends if symptoms arise. C: prioritize the group's resource scope, limits and workload evidence. Host availability alone does not settle group-level demand or failure.

### Solution 10

Compare the independently computed ledger against §7.1 only after completing the arithmetic. The expected non-free/available/occupancy percentages at t30 are approximately 99.02/4.69/37.50, and at t40 are 98.05/25.00/37.50. For t20–30, interval swap-in/out rates are 640 and 13107.2 KiB/s and memory PSI some is 40%; for t30–40, both rates and PSI some are zero in the sample. A correct evidence ledger states that sustained pressure is supported during the first interval but the exact cause and persistence are unknown; the second shows apparent relief in the limited sampled interval, not permanent resolution. A future authorized assessment could compare the same bounded workload's output, peak/available memory, stall time, latency and throughput. The endpoint occupied stock is unchanged over the last interval and the cumulative counters also remain unchanged; this is why no movement is recorded in that interval. Stock alone would not justify the conclusion. Label this evidence SAMPLE and CALC, not LIVE.

## 12. Mastery assessment and remediation

### 12.1 Required lesson gate (closed notes)

Use the module's 0–2 scale: 0 = incorrect/unable; 1 = partial or guided; 2 = independently correct and reproducible. The following are all required; do not use an average to conceal a failed core skill.

| Gate | Independently demonstrate | Completion evidence |
|---|---|---|
| M08-1 | Explain reclamation and draw all four main page-treatment branches with an explicit eligibility/failure condition | Correct annotated diagram and one explanation for each category |
| M08-2 | Distinguish RAM free, available, non-free, swap capacity, occupancy and current movement | Correct roadmap calculations for 8 GiB RAM, 4 GiB swap occupancy and no-movement interpretation |
| M08-3 | Compute valid interval rates and reject invalid comparisons | Correct 320 pages/10 s and 160 pages/5 s examples, plus all fresh rate calculations and invalid intervals below |
| M08-4 | Explain swap/pagefile/compression and pressure, with platform qualifications | State why virtual memory is broader; explain Windows commit/hard faults, macOS pressure and Linux rate/PSI terminology at awareness depth |
| M08-5 | Interpret both 90%-non-free cases and PSI | Correct 20%/5% PSI example, defensible case A and B interpretations, at least two explicit limitations |
| M08-6 | Diagnose only what the evidence supports; explain thrashing and safe next steps | Distinguish observation/hypothesis, corroborating evidence and missing evidence; no unsafe recommendation or fabricated LIVE evidence |

All rate and capacity arithmetic, including unit conversions, must be correct. Redraw the reclamation workflow, explain the two contrasting cases, and state at least two limitations (for example, a scope change invalidates comparisons; occupied swap is not current movement; `MemAvailable` is an estimate; high non-free is not a failure; major faults are not all swap reads). The sample route fully satisfies the required gate; no live measurements are necessary.

### 12.2 Fresh independent retest fixture

This fixture is distinct from the worked examples and from G/I/P/K. Attempt it without reading the key. Use a calculator for arithmetic, but explain each answer in your own words. Label evidence SAMPLE/CALC. Do not simulate demand on actual hardware.

**R1 — reclamation:** Draw an OS decision for a clean file page with valid backing, a modified shared file page needing writeback, a modified anonymous page with supported swap, and a pinned page. State how later accesses differ and identify one reason that an otherwise eligible page may not be reclaimed immediately.

**R2 — stock and flow:** A synthetic Linux-like host has usable RAM 6 GiB, free 192 MiB, available 1536 MiB. Swap capacity 3072 MiB and occupied 768 MiB at both t0 and t8. In this 8 s interval (same scope/epoch, 4 KiB units), swap-in increases by 96 pages and swap-out increases by 480 pages. Calculate non-free and available percentages, occupied percent, unoccupied swap capacity, both rates and gross rate. Explain why constant occupancy does not imply zero activity. Also state the appropriate occupancy percentage when configured swap is zero.

**R3 — PSI and rejected comparisons:** Over the same 8 s interval, memory PSI some total rises by 1,600,000 µs and full by 240,000 µs. Compute both percentages and some-but-not-full time fraction. Next consider a separate comparison: a counter is 550 at 8 s in boot A, then 600 at 16 s in boot B. May you calculate an interval rate? Explain why a higher final value is not enough.

**R4 — interpretation and safety:** Case X: high non-free, adequate stable availability, no recorded movement, stable responsiveness. Case Y: equally high non-free, rapidly falling availability, repeated paging, memory stalls and declining throughput. Which supports harmful pressure? Can you conclude a leak or a definite thrashing diagnosis from these observations alone? Identify two missing evidence items or limits; state one cause-specific proposed future validation and two prohibited operations. Explain how your interpretation changes if the host has ample memory but the relevant scope is a resource-controlled group.

**R5 — platform boundary:** Explain in your own words why nonzero Swap Used on a stable macOS machine, a Windows hard fault, and a Linux PSI some reading are three different types of evidence. State one difference between compression and disk-backed paging, and one reason not to disable swap automatically. No platform-specific threshold is needed.

### 12.3 Retest key — open only after completing R1–R5

- **R1:** Follow the four-branch diagram and preserve required contents. A pinned page does not immediately provide a frame. Clean file may be discarded when eligible; dirty shared data may need writeback; anonymous contents require preservation or a valid reconstructible representation; later legal accesses may fault and reload/restore. Eligibility can depend on current references, pinning, pending I/O, backing availability or policy.
- **R2:** `6 × 1024 = 6144 MiB`. Non-free `5952 / 6144 × 100 = 96.875%`; available `1536 / 6144 × 100 = 25%`; occupied `768 / 3072 × 100 = 25%`; unoccupied `2304 MiB`. Swap-in `96 × 4 / 8 = 48 KiB/s`, swap-out `480 × 4 / 8 = 240 KiB/s`, gross `288 KiB/s`. Stable occupied capacity and nonzero movement are compatible. Zero configured capacity makes the percentage not applicable, not a computed zero.
- **R3:** `8 × 1,000,000 = 8,000,000 µs`; some `1,600,000 / 8,000,000 × 100 = 20%`; full `240,000 / 8,000,000 × 100 = 3%`; some-but-not-full `17` percentage points. Boot B is a different counter epoch; reject the comparison even though 600 exceeds 550.
- **R4:** Y supports harmful pressure and possible sustained reclaim-related impairment. X lacks sufficient evidence of harmful current pressure. Neither proves a leak or definite root cause; sustained reclaim/refault with impaired useful progress would strengthen a thrashing diagnosis. Missing evidence may include actual workload demand/concurrency, scope/limit, ownership/lifetime evidence, repeated refault behavior, or competing CPU/storage bottlenecks. A future approved smaller batch assessment may compare identical logical output, lower peak/stall activity and acceptable latency/throughput. No intentional memory exhaustion, swap/cache tuning or other unsafe operation. Scope-specific group limits can matter even if host memory appears available.
- **R5:** Swap Used is occupied backing stock; a hard fault describes a backing-store read that may involve a mapped file; PSI some represents elapsed time with at least one task stalled on memory in a measured scope. Compression retains encoded contents in memory and trades CPU/overhead for possible footprint savings, whereas conventional swap can involve storage I/O. Disabling swap may reduce backing/commit capacity or increase reclaim/failure risk; cannot be assumed to fix pressure.

### 12.4 Remediation, evidence and spaced recall

Record the exact filename, date, own-word explanation, annotated diagram or formula, intermediate calculations and units, evidence labels, one boundary case, downstream application, one question or unresolved issue, and independent retest score in [learning-notes.md](learning-notes.md). The learning notes have a dedicated record for this lesson. For a score of 0 or 1, identify the specific misconception, return to the relevant section, solve a fresh fixture with changed values and no key, and record the result. Never copy a solution as an independent result. If safety or evidence integrity fails, stop any live activity and repeat the paper route; safety and evidence gates cannot be offset by arithmetic scores.

Suggested fresh practice if needed: keep the units and scope fixed but choose a new positive interval and nondecreasing counters; verify the rate through both pages/s and bytes/s. For a pressure diagnosis, compare two equal non-free percentages with different availability, stalls and response. Check `0 ≤ full ≤ some ≤ 100` for a valid aligned PSI fixture. Repeat closed-notes recall the next day and after one week. Advance only after every required core gate is independently at level 2 and both safety and evidence requirements are satisfied.

## 13. Summary and downstream handoff

- Physical memory is limited; reclamation safely repurposes eligible frames without necessarily removing the associated virtual mapping.
- Clean file-backed, dirty file-backed, modified anonymous and pinned pages have different reclamation constraints.
- Swap, pagefiles and compression are possible backing or footprint-management mechanisms, not definitions of virtual memory or new physical RAM.
- Free memory, available memory and non-free memory answer different questions. A high non-free ratio alone is not proof of insufficient capacity.
- Occupied swap is a stock. Paging rates require comparable cumulative counter readings and a known positive interval with explicit units.
- PSI time fractions, workload responsiveness, available memory and paging evidence can support a pressure hypothesis; none alone identifies the complete cause.
- Thrashing involves repeated costly memory-management activity and degraded useful progress. Preventing such behavior requires workload- and scope-specific evidence, not unsafe experiments.

Carry forward the reclamation diagram, stock/flow calculations, interval validation rules, PSI distinctions, pressure timeline and safe evidence ledger. Lesson 09 will extend these skills into resident and virtual memory metrics, proportional and unique resident accounting, page-cache interpretation and cross-platform monitoring terminology. Use the prescribed order in [README.md](README.md) and proceed to [09-resident-memory-virtual-memory-and-page-cache.md](09-resident-memory-virtual-memory-and-page-cache.md) only after the current lesson gate is satisfied.
