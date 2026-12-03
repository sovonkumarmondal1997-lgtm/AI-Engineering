# 05 — Memory Usage, Cache, Pressure and Swap Interpretation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `17-System-Performance-Measurement-and-Troubleshooting/`  
**Lesson:** `05-memory-usage-cache-pressure-and-swap-interpretation.md`

## 1. Learning objectives and prerequisite readiness

A computer can have very little completely unused RAM and still perform well. Another computer with the same installed RAM can become almost unusable because its active workloads compete for memory. The difference is not simply the percentage of RAM occupied. It is the relationship between memory demand, reclaimable memory, available capacity, the cost of obtaining additional pages and the useful progress of applications.

This lesson teaches you to interpret that relationship. It builds on Module 05 (memory hierarchy), Module 09 (operating system memory management), Module 10 (filesystems), Module 15 (virtualization) and Module 16 (GPU architecture), together with Lessons 01–04 of this module. It does not require programming, administrator access, a GPU, a paid service or a memory benchmark.

By the end you should be able to:

- Distinguish installed and usable RAM, free memory, available memory, reserved and resident memory, working sets and caches.
- Explain virtual memory, page faults, reclaim, compression, swap and page files at an operational level.
- Calculate available-memory fractions, conditional capacity estimates, swap occupancy, paging rates and cumulative stall fractions.
- Interpret Linux memory counters and PSI, Windows memory and commit counters, and macOS memory pressure without treating them as equivalent.
- Distinguish capacity pressure, bandwidth and access-latency constraints; evaluate a possible memory leak without jumping to conclusions.
- Correlate memory evidence with application latency, successful throughput and storage activity, account for container limits, and decide when to escalate.

### 1.1 Readiness checkpoint

| Question | Expected prerequisite understanding |
|---|---|
| What happens to RAM contents when ordinary volatile RAM loses power? | The contents are lost; persistent storage is a separate resource. |
| What is a page? | A unit used in virtual memory management; its size depends on the system. |
| What is a process? | A running program with an execution context and resources, including a virtual address space. |
| How many MiB are in 1 GiB? | 1,024 MiB. |
| Does 25% CPU utilization establish that CPU performance is adequate? | No; scope, effective entitlement, individual threads and useful work matter. |
| What is the difference between a counter and a rate? | A cumulative count records accumulated events; a rate relates a change in count to elapsed time. |

If a question is unclear, revisit the relevant earlier material. Do not advance to the practical activity until you can explain each answer in your own words.

### 1.2 Learning sequence and evidence contract

Study capacity → virtual memory → cache and reclaim → paging and swap → pressure → process and container accounting → calculations → platform interpretation → diagnosis → exercises → mastery.

All numerical examples, timelines and command-like outputs below are **SUPPLIED-SYNTHETIC** unless explicitly stated otherwise. Arithmetic derived from them is **CALCULATED**, and a prediction about future resource demand is **ESTIMATED**. An actual authorized measurement may be labeled **OBSERVED** only after you collect it. A manufacturer value would be **SPECIFICATION**; a missing, unsupported or incomparable measurement is **UNKNOWN**, not zero. None of the synthetic examples constitutes a measured computer benchmark or a real incident.

## 2. RAM capacity, occupancy and available memory

### 2.1 What RAM does

RAM stores instructions and data that the computer needs to access during operation. A document editor may hold its current document, buffers and application state in RAM; a data-processing program may hold records and intermediate results; a model-serving process may hold model parameters or request state in host memory.

Physical memory is shared by applications, operating system components and caches. Not all installed memory is necessarily available for normal OS allocation: firmware, devices, and platform reservations can reduce usable capacity. Always use the denominator corresponding to the metric's scope.

```text
                  Physical RAM (conceptual)
  +--------------------------------------------------+
  | OS/kernel | Resident application pages | Caches   |
  |           | Other allocations           | Free     |
  +--------------------------------------------------+
                          |
                          v
        Reclaim eligible pages when new demand arises
```

The categories in a real monitoring tool may overlap. This diagram is conceptual, not an accounting equation for any operating system.

### 2.2 Essential terms

| Term | Meaning | What it does not tell you |
|---|---|---|
| Installed RAM | Physical memory fitted to or provided by the machine | Exact usable memory for an application |
| Usable RAM | Memory available to the OS within the reported scope | Guaranteed additional allocation capacity |
| Free RAM | Physical memory currently unused in the tool's accounting | All memory that could be made available |
| Available RAM | Platform-defined estimate of usable headroom, including eligible reclaimable memory | A promise of allocation success |
| Resident memory | Pages of a process or mapping currently present in physical RAM | All virtual allocations or exclusive ownership |
| Working set | Pages actively needed over a relevant workload interval; some OS tools use the term for resident process pages | A single universally defined counter |
| Cache | Retained data intended to reduce repeated access cost | Automatically wasted memory or a leak |
| Memory pressure | Competition for memory that increases the work or delay needed to satisfy demand | A universal used-memory percentage |
| Swap/page file | Backing mechanism for eligible virtual memory pages | Extra RAM with the same speed or semantics |

A crucial distinction: "used memory" is not a standardized calculation across tools. One view might count nearly all nonfree RAM as occupied; another may exclude reclaimable capacity. For example, current procps `free` defines its `used` field from total minus available. Always identify the tool and version. Do not add columns that overlap or subtract cache twice.

### 2.3 Why low free memory can be healthy

Imagine a library with 16 shelves. Some shelves are occupied by books needed now, some hold frequently borrowed books that can be moved back to storage, and a small number are empty. An empty shelf is immediately usable. A shelf holding a readily replaceable book can also be made usable. Shelves holding essential materials cannot necessarily be cleared. This analogy helps distinguish free space from estimated usable space, but real memory management has time costs, permissions, dirty data and minimum reserves.

A healthy system may retain recently read files in otherwise idle memory. When another program needs space, the OS can often repurpose part of that cache. Retaining data until needed avoids unnecessary storage reads.

Consider this synthetic Linux-style snapshot:

| Metric | Value |
|---|---:|
| Total usable RAM | 16 GiB |
| Completely free RAM | 0.6 GiB |
| Estimated available RAM | 7 GiB |
| Occupied swap | 1 GiB |
| Swap-in rate | 0 MiB/s |
| Swap-out rate | 0 MiB/s |
| Pressure | No notable stall signal in the sampled window |

Free fraction = 0.6 / 16 × 100 = 3.75%. Available fraction = 7 / 16 × 100 = 43.75%. Both refer to the same physical-memory denominator but answer different questions. A low free fraction alone is weak evidence of a shortage. Even 7 GiB available is an estimate, not a guarantee that a particular allocation or workload will succeed.

## 3. Virtual memory, residency and page faults

### 3.1 What happens when a program accesses memory?

A process typically uses virtual addresses rather than directly choosing physical RAM locations. The CPU's memory-management hardware works with operating system-managed page tables to translate addresses and enforce access rules. A translation cache (TLB) can accelerate repeated translations. Some virtual addresses have resident physical backing; others may require the OS to establish backing or bring data into memory.

```text
Application requests data at a virtual address
                 |
                 v
        CPU / MMU translates address
                 |
       +---------+-----------+
       | valid resident page |----> access RAM / CPU cache
       +---------------------+
                 |
        page fault if needed
                 v
        OS checks mapping and permission
          /          |             \
   valid, no I/O   backing I/O    invalid access
   resolve mapping  retrieve page  report error
          \          /
          resume when resolved
```

This is simplified: a fault may also occur because of protection or copy-on-write, and not every fault is resolved successfully. A TLB miss alone is not necessarily a page fault. A CPU cache miss is also a different event.

### 3.2 Reserved, allocated, committed and resident

An application may reserve virtual address space before using it. Depending on the platform, an allocation can establish a virtual mapping, commit backing resources, or materialize physical pages when first accessed. These events need not happen at the same time. The term "allocated" requires context: it may refer to a language allocator, an OS mapping, committed memory, or physical pages.

For example, a synthetic application reserves an 8 GiB virtual region but has only 2 GiB resident in the simplified view. The unused part of the mapping does not imply 6 GiB of swap occupancy. Other mappings, shared pages and OS accounting also matter. Do not infer a resident requirement solely from address-space size.

### 3.3 File-backed versus anonymous pages

File-backed pages represent data associated with files, such as executable code or file mappings. Clean pages whose contents can be recovered from backing storage may be discarded and later read again. Modified file-backed data may need writeback first. Private modified mappings can acquire anonymous backing.

Anonymous memory is not directly backed by an ordinary file containing the application's data, as with much heap and stack memory. Live anonymous data cannot simply be discarded while preserving program state. Depending on policy and platform, eligible pages can be moved to swap or compressed. Pinned, wired or otherwise unreclaimable pages impose additional constraints.

### 3.4 Page faults: normal activity versus costly activity

A page fault is an exception that asks the OS to handle a virtual-memory access that cannot proceed through the current mapping and permissions. It does not automatically mean broken RAM, an application crash or disk activity.

| Example | Interpretation |
|---|---|
| A new anonymous page is initialized on first use | May be resolved without backing-store I/O. |
| A mapped file page is already present in the OS page cache | Mapping may be established without storage read. |
| A required file page must be brought from backing storage | May require I/O and add delay. |
| A needed anonymous page must be restored from swap | May require paging work and possibly backing I/O. |
| An application accesses an invalid address | May lead to an access violation or signal, not ordinary successful demand paging. |

On Linux, minor fault accounting distinguishes faults resolved without I/O from major faults requiring I/O. Windows hard faults can involve reads from executable or mapped files as well as a page file. They are not an exact cross-platform equivalent of every Linux major-fault counter. Fault counts measure events, not their duration or transferred bytes. Several events may be satisfied by a single storage read, and prefetching may affect the relationship.

A cold application launch can legitimately incur many file-related faults. Repeated costly faults together with low available memory, pressure and deteriorating workload progress are more concerning.

## 4. Cache usage, reclaim and compression

### 4.1 Different caches at different layers

| Cache layer | Typical location | Purpose |
|---|---|---|
| CPU L1/L2/L3 cache | Processor hardware | Reduce access latency for repeatedly accessed memory lines |
| OS page cache | Host RAM | Avoid repeated file-backed I/O |
| Application cache | Application-managed memory or another storage layer | Avoid recomputation, repeated requests or parsing |
| Model-serving cache | Host or accelerator memory, depending on system | Retain useful intermediate data or reusable results |

The operating system page cache is not the same as CPU cache. In this lesson the word cache primarily refers to RAM used by the OS for cached data. A large application cache may be intentional and useful but is not necessarily reclaimable by the kernel in the same way as clean file pages.

### 4.2 How reclaim works

Reclaim is the process of making physical pages available for another purpose. The OS may discard eligible clean file pages, arrange writeback for dirty file pages, move eligible anonymous pages to swap, or reclaim other suitable memory. Exact policies vary. The goal is to satisfy new demand while preserving correctness and useful cached information.

```text
New memory demand
       |
       +--> sufficient ready pages? --> allocate
       |
       +--> otherwise, look for reclaimable pages
                |
                +--> clean file data: discard if eligible
                +--> dirty file data: arrange safe writeback
                +--> eligible anonymous data: swap/compress if supported
                +--> pinned/essential data: cannot simply discard
                           |
                     enough pages?
                    yes /       \ no
                  progress     further reclaim, failure or OOM handling
```

Linux can reclaim in the background or cause an allocating task to participate in reclaim. The latter can increase application latency. No specific internal threshold or eviction algorithm is assumed here. Page-cache activity and reclaim are normal; repeated costly reclaim is a possible performance constraint.

### 4.3 Conceptual memory-budget example

Assume a fictional 16 GiB system has these *disjoint teaching categories*, not actual tool fields:

| Category | GiB |
|---|---:|
| Non-reclaimable and currently needed pages | 8 |
| Potentially reclaimable clean file pages | 6 |
| Other occupied pages | 1 |
| Free pages | 1 |
| Total | 16 |

If an additional 2 GiB of resident demand arrives, the system could use 1 GiB of free pages and reclaim 1 GiB of eligible cache under idealized assumptions. The cached contents remain recoverable from their original backing files. If subsequent reads need those pages again, storage reads can become necessary. This illustrates a performance trade-off: releasing cache creates headroom but can increase future I/O. Do not use this simplified sum as a real MemAvailable formula.

### 4.4 Dirty data and durability

A dirty page contains changes that have not yet been synchronized to the relevant backing store. A system cannot safely forget those changes just to free memory. Writeback and persistence guarantees depend on filesystem, application and storage behavior. An application's write call returning does not by itself establish durable persistence. Dirty-page activity may explain storage traffic even in the absence of swap activity.

### 4.5 Compression

Some platforms compress less-active memory pages to reduce their physical footprint. Compression retains more logical data in RAM but consumes CPU and introduces work to decompress pages on access. The achievable compression ratio depends on the contents. For a synthetic estimate, compressing 600 MiB of data into 240 MiB gives a 2.5:1 ratio and 360 MiB gross space reduction, before metadata and operational overhead. This is not a real performance measurement or a guarantee of reclaimed RAM.

## 5. Swap, page files and paging activity

### 5.1 Why swap exists

RAM is finite. A virtual-memory system may preserve eligible less-active pages outside their original physical RAM frames. Linux can use swap files or partitions; Windows can use page files. Some implementations also use compressed RAM-backed mechanisms or compression caches, so swap accounting does not always translate directly into physical disk traffic.

```text
       Page currently resident in RAM
                    |
             eligible eviction
                    v
        swap backing / compressed backing
                    |
        later reference to needed page
                    v
            restore access to data
```

Swap-out is movement toward swap backing; swap-in restores needed swapped data. Paging is broader: it includes page-management activity and file-backed faults, not only swap. Swapping may preserve capacity and avoid immediate allocation failure, but repeated costly restores can reduce performance. Storage is not equivalent to RAM, and configuring a large swap area does not turn it into fast physical memory.

### 5.2 Occupancy is a stock; activity is a flow

A stock is a quantity at a moment. A flow is a quantity per unit time. Swap total, used and free are stock quantities. Swap-in and swap-out rates are flows.

| Synthetic observation | What it supports |
|---|---|
| 2 GiB swap used, zero current swap rates | Some swap space remains occupied; no active swap transfers shown in this window. |
| 0.2 GiB swap used, sustained 30 MiB/s swap-out | Current movement toward swap backing; investigate context and pressure. |
| 2 GiB swap used, sustained swap-in/out, rising latency | Possible costly paging cycle, especially if memory pressure also rises. |
| Swap disabled or unavailable, zero swap activity | No observed swap transfers; pressure may still be severe through reclaim or allocation failure. |

Previously swapped pages may remain there even after a workload ends or pressure declines. They do not have to be restored merely to make the swap-used number zero. Conversely, zero swap activity does not demonstrate zero memory pressure.

### 5.3 Calculate swap occupancy and transfers

**Purpose:** distinguish capacity from transfer activity.

Let `S_total` and `S_used` be swap capacity and occupied space in matching units. Occupancy = S_used / S_total × 100%, if total is positive. If swap is absent, report that state; the fraction is undefined, not a meaningful 0/0 percentage.

Example: 1 GiB used of 4 GiB total = 25% occupancy. This says nothing about current swap rate.

For a rate `R` in MiB/s and a duration `t` in seconds, transferred volume = R × t, assuming R is the mean over that interval or remains constant.

At 40 MiB/s for 5 s: 40 × 5 = 200 MiB. If the corresponding swap-in rate is 10 MiB/s, the incoming volume is 50 MiB. Do not assume 150 MiB is the change in occupied swap: slot reuse, swap cache, process exits, concurrent activity and accounting boundaries can break that equality. Also do not label all of these logical transfers as actual device bytes without device-level evidence.

### 5.4 Thrashing and allocation failure

Thrashing is a condition in which repeated page replacement and retrieval consume substantial resources while useful workload progress degrades. It is not a synonym for nonzero swap, a single fault or even a short swap burst. Look for persistent competition, costly reclaim or repeated refaults, paging activity where relevant, and poor application progress. A workload can thrash on file-backed pages with little or no swap activity.

If an allocation cannot be satisfied, the application may receive an allocation failure. Depending on OS policy and configuration, an out-of-memory (OOM) mechanism may terminate a process to recover resources. Linux cgroups can encounter local memory exhaustion despite adequate host capacity. Windows commit-limit exhaustion can also cause allocation failures. OOM is not proof of a software leak or faulty hardware. It is a serious symptom that needs context and escalation.

Never reproduce an actual OOM or thrashing event on your workstation for this lesson.

## 6. Memory pressure and resource accounting

### 6.1 Occupancy versus pressure

Capacity asks how much memory exists. Occupancy asks how much is accounted as used. Pressure asks how difficult it is for workloads to obtain or retain the memory they need. An occupied memory page can be useful, harmlessly reclaimable or expensive to evict. Two systems with equal occupancy can have very different behavior.

| Condition | Available headroom | Activity | Workload behavior |
|---|---|---|---|
| Healthy cache-rich system | Adequate for current needs | Limited costly reclaim | Stable latency and goodput |
| Capacity pressure | Low relative to demand | Reclaim, refaults or paging may increase | Allocation delays and slow progress possible |
| Local limit pressure | Host may have ample capacity | Reclaim or failures in limited scope | Affected application slows or fails |
| Bandwidth constraint | Can be ample | Sustained data movement at relevant boundary | Compute may wait for data |
| Access-latency constraint | Can be ample | Dependent or poorly localized accesses | Long waits even without maximum bandwidth |

### 6.2 Linux Pressure Stall Information (PSI)

Where enabled and supported, Linux reports resource-related stall information through files such as `/proc/pressure/memory`. A memory PSI reading has two lines: `some` and `full`.

- `some`: time share during which at least one task in the measured scope experiences a memory-related stall.
- `full`: time share during which all non-idle tasks in that scope simultaneously experience the relevant stall. This represents a more severe loss of productive opportunity in that scope.
- `avg10`, `avg60`, `avg300`: recent exponentially averaged percentages over the corresponding time horizons. They are not exact rectangular-window arithmetic averages.
- `total`: cumulative stall time in microseconds for that line.

Illustrative output (fictional, not collected):

```text
some avg10=25.00 avg60=9.00 avg300=3.00 total=15000000
full avg10=4.00 avg60=1.00 avg300=0.30 total=2000000
```

Interpretation: recent memory-related stalls affect at least some tasks for a substantial time share. The shorter-horizon average exceeds the longer-horizon values, which is consistent with a recent deterioration; exact trend requires repeated samples. `avg10=25.00` does not mean 25% of RAM is used, 25% of all tasks are stalled, or that exactly 2.5 seconds of the last 10 wall-clock seconds were stalled. `some` and `full` overlap: do not sum them. A system-wide value cannot directly attribute pressure to a specific application.

### 6.3 Calculate a stall fraction from cumulative totals

Suppose synthetic `some total` changes from 10,000,000 to 12,500,000 microseconds during an exactly 10 s interval. The change is 2,500,000 µs = 2.5 s. Interval stall fraction = 2.5 / 10 × 100 = 25%. This is a calculation from cumulative totals for a matched scope, distinct from reading `avg10`.

If `full total` increases by 400,000 µs in that interval, its fraction is 0.4 / 10 × 100 = 4%. The full interval is included within the some interval; it is not an additional 4% to add to 25%. If counters reset, scope changes, units are unclear or sampling timestamps are missing, report UNKNOWN rather than deriving a misleading rate.

### 6.4 Application outcome is essential

A pressure signal indicates resource-related waiting, but a performance investigation still needs a workload outcome: latency, successful completions, errors, or batch progress. A short pressure burst may not affect the workload you care about. Sustained pressure and worsening outcomes in matched windows are stronger evidence. Correlation supports a hypothesis but does not by itself identify the initiating mechanism.

## 7. Process memory, working-set growth and local limits

### 7.1 Virtual size, RSS, shared pages and PSS

A process's virtual memory size measures mappings in its address space; RSS (resident set size) describes resident pages attributed to that process. A shared library page can be counted in the RSS of more than one process. Summing RSS can therefore double-count physical pages. Some Linux interfaces report PSS (proportional set size), distributing each shared page's cost among the mappings that share it. PSS is a useful accounting perspective, not a universal exact measure of all machine memory.

Simplified example: process A has 200 MiB of private resident pages and process B has 100 MiB private; both map the same 100 MiB resident region, shared only between them. Ignore all other pages and mapping complications.

| Metric | A | B | Sum |
|---|---:|---:|---:|
| RSS | 300 MiB | 200 MiB | 500 MiB |
| PSS | 250 MiB | 150 MiB | 400 MiB |

Distinct physical pages in this simplified example = 200 + 100 + 100 = 400 MiB. The RSS sum overcounts by 100 MiB. PSS distributes the shared amount as 50 MiB to each. This example does not mean summing two PSS values always gives the full host footprint: other processes, kernel memory, unmapped cache and changing mappings matter.

### 7.2 Working-set growth versus memory leaks

A software memory leak is a failure to release memory that is no longer needed, such as allocations retained indefinitely because of a defect. A process may also grow legitimately while initializing, filling an intentionally bounded cache, handling more concurrent requests, processing larger input, or retaining allocator memory for future use. An RSS plateau above the starting value is not proof of a leak. Virtual size growth alone is not proof either.

Study the following fictional hourly snapshots. The workload is declared comparable; memory is measured with the same process accounting definition.

| Hour | Process A RSS (GiB) | Process B RSS (GiB) |
|---:|---:|---:|
| 0 | 1.0 | 1.0 |
| 1 | 1.8 | 1.5 |
| 2 | 2.0 | 2.0 |
| 3 | 2.0 | 2.5 |
| 4 | 2.0 | 3.0 |

```text
RSS in GiB (synthetic; schematic vertical spacing)
3.0 |                         B
2.5 |                   B
2.0 |             X     A     A
1.8 |       A
1.5 |       B
1.0 | X
    +----------------------------> elapsed hours
      0     1     2     3     4
X = both series coincide; vertical spacing is schematic, not a linear scale.
```

The table is authoritative; the graph is a coarse illustration. A stabilizes after warmup, consistent with a bounded cache or steady working set. B grows by 2 GiB over four hours, averaging 0.5 GiB/hour across the interval. That motivates a leak hypothesis but does not verify it. Ask whether demand, concurrency, object retention, cache limits, allocator behavior, and measurement scope are truly comparable. Detailed heap profiling belongs to later modules.

### 7.3 Host, VM and container scope

A host may have 16 GiB RAM and 7 GiB available, while a service has a configured memory budget of 2 GiB. The service can experience local pressure despite the healthy host snapshot. Virtual machines also have guest-visible capacity that differs from the host's total.

For awareness, Linux cgroup v2 can expose these fields, depending on configuration and permissions:

| Field | Interpretation |
|---|---|
| `memory.current` | Charged memory for the cgroup and descendants; not just process RSS |
| `memory.high` | Configured pressure/throttling boundary, not a hard guarantee |
| `memory.max` | Configured hard limit; failed reclaim may trigger cgroup OOM; temporary excursions can occur |
| `memory.events` | Cumulative event counts, normally hierarchical |
| `memory.events.local` | Local rather than hierarchical event counts |
| `memory.pressure` | PSI within the cgroup scope, if supported |
| `memory.swap.current` | Current swap usage charged to the scope, if supported |

Ancestors can impose tighter effective limits; `max` can mean no configured limit at that level. Do not treat a difference between limit and usage as immediately available RAM. A group may reclaim cache, compete with siblings, or encounter constraints elsewhere. `high`, `max`, `oom` and `oom_kill` events count different occurrences. An event delta is not stall duration and an OOM event need not imply a kill.

A fictional cgroup has `memory.current=1.8 GiB` (converted from bytes), `memory.max=2 GiB` and `memory.high=1.5 GiB`. Simple hard-limit occupancy is 1.8 / 2 × 100 = 90%; nominal difference is 0.2 GiB. The high boundary is exceeded in the snapshot. If high events increase and cgroup PSI rises while application latency worsens, local reclaim is a reasonable hypothesis. Host free memory alone cannot refute it. Do not change any limits in this lesson.

## 8. Mathematical reasoning and engineering capacity estimates

### 8.1 Available-memory fraction

**Purpose:** express estimated physical headroom relative to the reported usable total.

Let `M_total` = usable RAM, `M_avail` = available RAM, both in GiB or another matching unit. For positive total:

\[
A = \frac{M_{avail}}{M_{total}}\times100\%
\]

Use the roadmap's supplied comparison:

| Metric | Window A | Window B |
|---|---:|---:|
| Usable RAM | 16 GiB | 16 GiB |
| Free RAM | 0.6 GiB | UNKNOWN |
| Available RAM | 7 GiB | 0.3 GiB |
| Swap used | 1 GiB | UNKNOWN |
| Swap-out mean over a 5 s interval | 0 MiB/s | 40 MiB/s |
| Swap-in mean | 0 MiB/s | UNKNOWN |
| Memory PSI some avg10 | No notable pressure | 25% |
| Workload latency | Normal | Rising |

A = 7 / 16 × 100 = 43.75%. B = 0.3 / 16 × 100 = 1.875%. The estimate of available memory fell by 6.7 GiB. B has much less available headroom alongside paging and stalls, so capacity pressure is supported. There is no process-specific evidence to establish a leak, and the actual disk contribution is UNKNOWN.

### 8.2 Estimate the effect of an additional workload

**Purpose:** preliminary planning, not live allocation approval.

`H_est = M_avail − D_extra`, where `D_extra` is estimated additional resident demand over a stated horizon. The estimate assumes the current headroom remains stable, additional demand is not already included, and no other changes occur. All inputs must use compatible accounting boundaries. Do not use an application's virtual-size reservation as if it were additional resident demand.

For a candidate workload estimated to need 3 GiB extra:

- Window A: 7 − 3 = 4 GiB estimated remaining.
- Window B: 0.3 − 3 = −2.7 GiB, meaning a 2.7 GiB shortfall against this simple estimate, not negative physical RAM.

Even A does not guarantee safe allocation. The estimate omits future concurrent work, memory limits, allocation restrictions, temporary peaks, and policy. The correct action for this lesson is to analyze on paper, not run the workload.

### 8.3 Model memory estimates with a declared reserve

Suppose a hypothetical 16 GiB usable environment has an existing 5 GiB resident/resource demand, a proposed 4 GiB input/intermediate footprint and a 2 GiB planning reserve. Assume disjoint capacity categories and no sharing, cache double counting, swap or other limits. Planned demand including reserve = 5 + 4 + 2 = 11 GiB; arithmetic margin = 16 − 11 = 5 GiB. The reserve is a chosen classroom assumption, not a universal recommendation. Real estimates must address peaks and dependencies and be validated safely in an appropriate later stage.

### 8.4 Capacity, bandwidth and latency are different dimensions

Capacity measures bytes that can be held. Bandwidth measures bytes transferred per unit time across a particular interface. Access latency measures the delay to obtain data. A large memory capacity does not guarantee high bandwidth or low access latency.

For a hypothetical workload that transfers 12 GB across a memory interface sustaining 6 GB/s, the ideal transfer-only time is 12 / 6 = 2 s. This assumes that the data actually crosses that boundary once as counted, bandwidth is sustainable, and other overhead is omitted. If bandwidth were 12 GB/s, the ideal transfer-only time would be 1 s. Neither number predicts total application runtime. A dependency-limited pattern may achieve much less bandwidth even if RAM is abundant. Lesson 09 will introduce the Roofline model; do not infer a compute or bandwidth bottleneck solely from capacity statistics.

### 8.5 Array footprint and shared accelerator awareness

A simple dense array of 1,000,000 elements, each storing 4 bytes, has a raw payload of 4,000,000 bytes = 4 MB ≈ 3.815 MiB. Three separate arrays of that size have 12 MB ≈ 11.444 MiB of raw payload. Actual memory includes runtime metadata, allocator overhead, copies, buffers and other state. Python lists of objects do not necessarily use four bytes per element; this is a generic packed array example, not a claim about a Python container.

Model serving may involve distinct host RAM and accelerator memory budgets. Unified/shared memory architectures and device-specific accounting complicate separation. A GPU with free memory does not prove host memory is sufficient, and vice versa. Later lessons will address GPU metrics; no accelerator allocation is needed here.

## 9. Cross-platform memory interpretation

### 9.1 Linux: `free`, `/proc/meminfo`, `vmstat`, PSI

| Field | Interpretation and caution |
|---|---|
| `MemTotal` | Usable physical RAM in the reported scope, not necessarily installed capacity |
| `MemFree` | Currently unused RAM |
| `MemAvailable` | Estimate of capacity for new applications without swapping, accounting for reclaimable resources and reserves |
| `Cached` | File/page cache accounting that can also include shared-memory-related pages; not all immediately reclaimable |
| `SReclaimable` | Potentially reclaimable slab memory, not guaranteed instant headroom |
| `SwapTotal`, `SwapFree` | Swap capacity and unoccupied swap space |
| `vmstat` `swpd` | Occupied swap |
| `vmstat` `si`, `so` | Swap-in and swap-out rates in the tool's units |
| Memory PSI | Stall information for the reported scope; not an occupancy measure |

`MemAvailable` is not simply `MemFree + Cached`: the estimate accounts for what may be reclaimable and what must remain reserved. Real fields overlap. In Linux `/proc/meminfo`, the displayed `kB` values conventionally represent 1,024-byte units. Do not confuse them with SI kB in transfer-rate problems. `free -h` produces human-readable rounded values, which may be unsuitable for precise differences.

Illustrative `free -h` output, not collected (rounded to demonstrate modern total-minus-available used accounting):

```text
               total   used   free  shared  buff/cache  available
Mem:            16Gi    9Gi  0.6Gi   0.2Gi       7.4Gi       7Gi
Swap:            4Gi    1Gi    3Gi
```

Do not sum every column: available is an estimate, shared can overlap other categories, and used depends on tool version. This output is compatible with a healthy cache-rich hypothesis when combined with stable workload results and negligible stalls, but it is not enough alone.

### 9.2 Windows: available, working set, commit and hard faults

Windows Task Manager's Performance → Memory view may expose physical memory in use, available memory, committed memory, cached memory and compressed memory. Resource Monitor and existing Performance Monitor counters may provide additional context. Labels, units and access vary by release and configuration.

System commit is the amount of committed virtual memory for which backing resources are promised; the commit limit is the system's current backing capacity for that commitment, broadly associated with RAM and page files, subject to OS accounting and configuration. Commit is not resident RAM usage and is not the number of bytes actually occupying the page file. Limits may change as page files grow or configuration changes.

Synthetic example: usable physical RAM 16 GiB, available 5 GiB, committed 18 GiB / 24 GiB. Commit fraction = 18 / 24 × 100 = 75%. Nominal remaining commit capacity = 6 GiB. Committed memory exceeding physical capacity does not prove current excessive paging. A second example with 23.5 GiB / 24 GiB commitment has only 0.5 GiB nominal commit margin, despite possible available physical memory. Investigate allocation demand and commit-limit behavior; do not modify the page file.

Hard faults/sec can include backing reads from files, not only from a paging file. Page reads/writes, availability, commitment and application behavior can help distinguish competing explanations. The number of hard faults does not automatically identify page-file bytes or disk IOPS. Do not apply a Windows Server guide's illustrative numeric thresholds to every workstation.

### 9.3 macOS: Memory Pressure and compression

Activity Monitor's Memory pane includes physical memory, memory used, cached files, wired and compressed memory and swap usage, depending on system/version. The Memory Pressure graph combines several signals related to the OS's ability to meet memory demand, rather than exposing a Linux PSI-style stall percentage.

Green generally indicates memory resources are serving demand efficiently; yellow indicates elevated pressure; red indicates substantial pressure. Treat the color as a platform-specific diagnostic signal, not a fixed percentage of physical RAM or a universal upgrade threshold. Check sustained behavior and application impact. Wired memory is not freely pageable in the usual way; compressed memory reduces physical footprint at a cost; cached files may provide reclaimable capacity. Swap Used is an occupancy metric. These fields need not sum in the way you expect from a Linux table.

### 9.4 Compare concepts, not label strings

| Diagnostic question | Linux example | Windows example | macOS example |
|---|---|---|---|
| How much physical capacity can be made available? | `MemAvailable` estimate | Available physical memory | Memory usage, cached files and pressure context |
| Is backing commitment nearly exhausted? | Commitment and overcommit policy, scope-specific | Committed / Commit Limit | Not an equivalent Task Manager-style metric in the basic pane |
| Is memory contention delaying work? | Memory PSI and application progress | Paging/reclaim indicators plus application progress | Memory Pressure graph plus application progress |
| Is swap backing occupied? | Swap used | Page-file usage counters where available | Swap Used |
| Is current backing traffic high? | Swap-in/out rates, device evidence | Paging-related counters and device evidence | Available paging activity indicators, if supported |

These are diagnostic analogues, not interchangeable measurements. If an exact metric is absent, mark it UNKNOWN. Windows WSL, virtual machines, containers and managed workstations may expose restricted scopes. Record the relevant version, scope and metric definition before comparing observations.

## 10. Evidence-based interpretation and engineering applications

### 10.1 Build a diagnostic chain

Start with a workload symptom, not a presumed resource failure. Compare matched demand, input size, concurrency, output correctness, latency and goodput. Identify the time window and scope. Inspect headroom, pressure, paging, process memory trend, storage activity and other plausible causes. Form a hypothesis and state what would weaken it.

```text
Observed slow application / reduced useful progress
                 |
          compare matched baseline
                 |
      +----------+----------+-----------------+
      | capacity | bandwidth/access latency  | other resources
      | pressure | (ample RAM possible)      | CPU/disk/network
      +----------+----------+-----------------+
                 |
       check compatible evidence and alternatives
                 |
     conclude provisionally or request missing evidence
```

A plausible chain is increasing working-set demand → reduced available RAM → reclaim and page retrieval → storage queues → slow application reads → lower goodput. That is a mechanism to test, not a law that every slow application follows. Storage slowdown may itself increase the cost of reclaim; changed demand or concurrent activity can produce both symptoms. Aligned time windows and scope are essential.

### 10.2 Diagnostic patterns and falsifiers

| Hypothesis | Supporting observations | Evidence that would weaken it |
|---|---|---|
| Capacity pressure | Low available headroom, costly reclaim or stalls, paging and reduced progress under matched work | Repeated normal pressure and ample relevant headroom while delay is attributed elsewhere |
| Leak or unbounded retention | Sustained comparable process/private memory growth with no expected bound | Stabilization or explained cache/concurrency growth; attributed memory released or reused under matched lifecycle |
| Local limit | Host headroom adequate, local high/max events and pressure increasing | Verified relevant limits not approached and no local contention during affected intervals |
| File-backed cold reads | First-use faults and storage reads; later matched warm access improves | Repeated delays independent of cache state, with another attributed cause |
| Bandwidth/access latency | Adequate capacity but data access limits useful computation | Matched measurement showing input waits or another phase dominates; no supporting bandwidth/access evidence |
| Independent storage issue | Storage latency rises without matching memory-pressure change | Storage slowdown closely explained by attributed paging/reclaim and reverses in a matched supplied comparison |

Missing evidence is not evidence of absence. A coarse host-wide measurement may hide one service or process. Record alternative hypotheses before selecting a preferred explanation.

### 10.3 Common engineering decisions

| Context | Memory reasoning | Trade-off |
|---|---|---|
| Data engineering | Estimate raw records and temporary intermediate buffers; investigate spills and paging | Smaller batches can reduce peaks but increase overhead |
| Backend engineering | Evaluate request concurrency and cache policy | Caching may lower response latency at the cost of resident memory |
| Machine learning | Account for model, dataset, batch and intermediate state | Lower batch sizes may reduce capacity demand but affect throughput |
| MLOps and platform engineering | Track memory budgets and workload-level pressure | Higher workload density lowers cost per allocated instance but reduces resilience margins |
| AI infrastructure | Separate host RAM, device memory and data-movement constraints | Larger device capacity does not fix host-side memory stalls |
| Reliability engineering | Preserve evidence, verify recovery and escalate unsafe conditions | Immediate changes can destroy diagnostic evidence or cause regressions |

A synthetic capacity choice: an environment costs ₹10/hour and another ₹15/hour. A matched job taking 2 hours on the first costs ₹20; if the second actually completes the same correct job in 1 hour, it costs ₹15. The comparison is hypothetical, not a price quote or measured speedup. More RAM will only justify a performance-related expense when evidence identifies a relevant capacity constraint and the resulting trade-offs are acceptable.

### 10.4 When to stop and escalate

Stop an optional inspection if the device becomes unusually slow, hot, unstable or shows a genuine OOM, data loss, write error or security concern. Do not kill processes, clear caches, disable swap, edit page-file configuration, change cgroups or launch a stress test. If evidence suggests sustained pressure in a real managed system, notify the authorized owner with scope, time, symptoms, privacy-safe observations, hypotheses and missing evidence. Remediation and recovery verification are owner-approved activities and are not performed in this lesson.

## 11. Guided practical activity — Interpret supplied memory evidence

### 11.1 Objective and safety

This is a lesson-level activity, not the later guided incident lab or assessed project. Use the supplied snapshots, paper or a calculator, and a private notes file if desired. No new software, hardware, administrator access, cloud use or live workload is required. The fictional values are not collected on your device. Complete the calculations and hypotheses yourself before reading the worked answers.

### 11.2 Case A and B: healthy cache versus pressure

The following table extends the roadmap's synthetic memory comparison with illustrative application and storage metrics. All values refer to the same hypothetical host; snapshots and mean rates are identified separately. The same input distribution and arrival rate are assumed. p95 is supplied for successful completions; raw latencies and semantic correctness beyond reported successful completion are UNKNOWN. The windows are separate 5-second observations, not a continuous timeline.

| Metric | A: reference | B: incident |
|---|---:|---:|
| Usable RAM (GiB) | 16 | 16 |
| Free RAM (GiB) | 0.6 | UNKNOWN |
| Available RAM (GiB) | 7 | 0.3 |
| Swap used (GiB) | 1 | UNKNOWN |
| Swap-out mean (MiB/s) | 0 | 40 |
| Swap-in mean (MiB/s) | 0 | UNKNOWN |
| Memory PSI some avg10 (%) | 0.1 | 25 |
| Memory PSI full avg10 (%) | 0 | 4 |
| Successful completions in 5 s | 450 | 250 |
| p95 successful latency (ms) | 80 | 320 |
| Mean host device I/O latency (ms) | 3 | 24 |
| Process-specific memory and I/O | UNKNOWN | UNKNOWN |

Tasks:

1. Identify the workload symptom and the metric populations.
2. Calculate available fractions and headroom difference.
3. Estimate the remaining available capacity if another workload would add 3 GiB resident demand; do not run it.
4. Calculate the swap-out volume in B. Explain why swap occupancy change is UNKNOWN.
5. Calculate goodput and p95 change; describe the meaning of PSI averages.
6. Propose two competing hypotheses, predictions and falsifiers. State a safe next evidence request for each.
7. Write a conclusion with scope, confidence, limitations and escalation guidance.

#### Worked solution

A available fraction = 43.75%; B = 1.875%; difference in reported headroom = 6.7 GiB (41.875 percentage points of total). Estimated margins after hypothetical additional 3 GiB demand: 4 GiB and −2.7 GiB. B transfers 40 × 5 = 200 MiB toward swap backing under the given rate. Neither B swap occupancy nor actual physical device bytes is established.

Successful throughput = 450 / 5 = 90/s versus 250 / 5 = 50/s. Relative reduction = (90 − 50) / 90 × 100 ≈ 44.44%. The p95 ratio is 320 / 80 = 4× and increase is 300%. This is p95 of successful completions only; failed completion rate, actual output correctness and tail distribution beyond the supplied quantile remain unknown. Device I/O latency increases 24 / 3 = 8×. The PSI readings have their own averaging horizon; do not multiply avg10 by the 5 s measurement interval to claim exact stall duration.

```text
Available RAM (GiB; each # approx 0.5 GiB)
A  7.0 | ##############
B  0.3 | #

Successful throughput (requests/s; each # = 10/s)
A   90 | #########
B   50 | #####
```

The exact table values govern calculations. The first B bar is rounded to one character and is not an exact visual scale. Different units are kept in separate panels.

H1: memory capacity pressure leads to expensive reclaim/paging and slower application progress. Predictions: relevant process or group demand increases; attributed reclaim/refault activity and waits rise; progress improves in a matched, authorized comparison where demand declines. A normal pressure signal in the relevant scope and evidence placing delays entirely in another phase would weaken H1. Ask the authorized owner for aligned per-process/group memory and reclaim evidence.

H2: independent storage contention causes part of the latency increase, possibly prolonging page retrieval. Predictions: storage waits remain high even in comparable windows without memory contention; I/O attribution points to another workload or storage mechanism. Evidence that device activity is primarily attributable to paging and falls in a matched recovery replay would weaken it. Ask the authorized storage owner for matching device and workload attribution.

Conclusion: the evidence strongly supports memory contention as a plausible contributor in this supplied case; storage latency is also elevated. No exact initiating cause or memory leak is confirmed. Escalate real sustained pressure or OOM to the owner rather than creating a similar condition. An authorized recovery would need matched workload outcomes, correctness, pressure and side-effect checks. No recovery observation is supplied here.

### 11.3 Case C: host health does not establish container health

Fictional independent case, two matched 10 s windows; the host reports 16 GiB usable RAM and 7 GiB available in both. The service runs under a cgroup v2 memory budget. All memory counters below refer to the same cgroup unless marked host. Values are simplified and already converted to GiB. No real system is altered.

| Metric | Reference | Incident |
|---|---:|---:|
| `memory.current` at end (GiB) | 1.2 | 1.8 |
| `memory.high` (GiB) | 1.5 | 1.5 |
| `memory.max` (GiB) | 2 | 2 |
| `memory.events.local` high count (start → end) | 10 → 10 | 10 → 60 |
| `oom_kill` delta | 0 | 0 |
| PSI some total delta (µs) | 100,000 | 3,000,000 |
| Successful completions | 400 | 280 |
| p95 latency (ms) | 100 | 250 |
| Host swap-out mean (MiB/s) | 0 | 0 |

Questions: calculate nominal max occupancy and margins, local high-event delta, interval PSI and goodput; explain why host memory and zero swap-out do not refute local pressure.

Worked solution: occupancy 60% and 90%; nominal margin 0.8 and 0.2 GiB. High-event delta 0 and 50 (5 events/s in the incident window), not 50 seconds of waiting. PSI some interval fractions 1% and 30%. Goodput 40/s and 28/s, a 30% reduction; p95 increases 2.5×. The group is above the high boundary in the incident snapshot. This supports a local reclaim/limit hypothesis. Zero observed OOM kills does not establish that all allocation operations succeeded. Host swap activity is not a complete measure of group-level reclaim, and a higher configured limit is not automatically the appropriate remedy. An authorized owner should investigate relevant demand and other constraints. Do not change the limit.

### 11.4 Optional short, read-only observation

The synthetic route is sufficient. Only use this complementary activity if you have a healthy, owned or explicitly authorized system, existing tools and a private place for sanitized notes. No additional workload is generated. Maximum 30 seconds per observation session and three sessions total; stop immediately if the device behaves abnormally or access is not authorized. Never collect real customer data, process command lines, usernames, machine identifiers, unrelated logs or credentials. If a tool is unavailable or restricted, mark UNKNOWN and return to synthetic evidence; do not install it or elevate privileges.

**Linux (if already available):**

```bash
free -h
vmstat 1 3
cat /proc/pressure/memory
```

`free -h` provides a snapshot in rounded human-readable units. `vmstat 1 3` requests three reports at one-second intervals; the initial report's rate fields normally summarize activity since boot, while later reports describe the sampling interval. Memory stock fields are instantaneous; consult the installed version for units and behavior before calculating. The PSI file may be absent or inaccessible. `cat` reads it without configuring triggers. Do not write to `/proc` or inspect unrelated processes. No root access is necessary for the intended readable interfaces.

**Windows:** open existing Task Manager → Performance → Memory. If available and authorized, use Resource Monitor's Memory pane for context; focus on aggregate fields rather than copying process identities. Record available and committed values with their labels and units. Do not end tasks or adjust virtual-memory settings.

**macOS:** open existing Activity Monitor → Memory. Note the pressure color/graph, physical memory, memory used, cached files, compressed memory and swap used when displayed. Do not force-quit processes. A single screen is a snapshot, not evidence of a trend.

Use this evidence record, keeping any optional local observations separate from the cases above:

```text
Case/device alias:
Evidence label: SUPPLIED-SYNTHETIC / OBSERVED / CALCULATED / ESTIMATED / UNKNOWN
Timestamp and timezone:
Platform, tool and version (if known):
Scope: host / guest / cgroup / process
Metric name, definition, units:
Sample type: point / interval / cumulative counter / smoothed average
Interval and workload condition:
Raw sanitized value:
Derived calculation (if any):
Interpretation and alternative explanation:
Unavailable fields and limitations:
Safety boundary and next decision:
```

Expected result: one correctly labeled record, not a predetermined memory percentage. Never compare your device's readings with the fictional incident as though they were matched baseline and incident windows. No live action or benchmark is required. If the only available output includes identifiers, transcribe approved aggregate numbers instead of sharing the output.

## 12. Independent practice and common misconceptions

### 12.1 Independent exercises

Attempt these without viewing the solutions. All numerical inputs are fictional. Show formulas, units, scope and assumptions. For a diagnosis, write both a plausible explanation and one thing the available evidence cannot establish.

| # | Exercise |
|---:|---|
| 1 | A 32 GiB system reports 0.8 GiB free and 8 GiB available. Calculate both percentages. Is low free RAM enough to establish a shortage? |
| 2 | A 16 GiB system has 6 GiB available. An additional workload is estimated to require 4.5 GiB resident. Calculate the conditional remaining headroom and explain why it is not permission to allocate. |
| 3 | A 4 GiB swap area has 2.5 GiB used; both current swap rates are zero. Calculate occupancy and interpret it. |
| 4 | Swap-out averages 12 MiB/s for 10 s; swap-in averages 5 MiB/s. Compute the two volumes. Can you calculate the change in swap occupancy? |
| 5 | A cumulative PSI some counter increases from 8,000,000 to 9,800,000 µs in 6 s. Full increases by 300,000 µs. Calculate both interval fractions. |
| 6 | Explain why PSI `some avg10=30.00` is neither 30% RAM usage nor an exact 3 s count in the preceding 10 seconds. |
| 7 | A process reserves 12 GiB virtual address space but its RSS is 2 GiB. Explain why the 10 GiB difference cannot be called swap used. |
| 8 | Processes A and B each have 150 MiB private and share a single 60 MiB region exclusively between them. Compute individual RSS, summed RSS, individual PSS and distinct physical bytes in MiB. |
| 9 | A program's major faults rise during first launch; subsequent launches complete quickly. State a plausible explanation and why a leak is unproven. |
| 10 | Windows reports committed 20 GiB / 25 GiB and 6 GiB available physical memory. Calculate nominal commit margin and commit fraction. Are they the physical available fraction? |
| 11 | macOS shows yellow Memory Pressure, a large cache and nonzero swap used. What additional evidence would help interpret whether current application performance is affected? |
| 12 | A host has 10 GiB available; a service group reports 3.6 GiB charged against a 4 GiB hard limit. Calculate occupancy and nominal margin; explain why the host's headroom cannot be assigned directly to the service. |
| 13 | Process RSS over four matched hourly snapshots: 1.0, 1.4, 1.8, 2.2 GiB. Calculate mean growth per hour from first to last. Identify two alternatives to a leak. |
| 14 | A packed array contains 2,000,000 elements at 8 bytes each. Calculate raw bytes, MB and MiB. State two sources of additional actual memory demand. |
| 15 | A workload transfers 24 GB at a sustained 8 GB/s across a specified boundary. Calculate the ideal transfer-only time. Explain why doubling RAM capacity does not necessarily improve it. |
| 16 | In a synthetic system, 800 MiB of logical data compresses to 320 MiB. Find compression ratio and gross reduction. State one cost of compression. |
| 17 | Two hosts each report 90% occupied RAM under an identical tool-specific occupancy definition that includes cached pages. A has 6 GiB available, no paging and stable workload latency; B has 0.2 GiB available, sustained page-out and increasing pressure and latency. Which is more concerning and what remains unproven? |
| 18 | Host free memory drops, application latency doubles, disk latency rises, but pressure and swap activity are UNKNOWN. Propose two competing hypotheses and one discriminating evidence request for each. |

### 12.2 Answer guidance

1. Free = 0.8/32 × 100 = 2.5%; available = 8/32 × 100 = 25%. Low free alone is insufficient; observe availability, demand, pressure and application behavior.
2. 6 − 4.5 = 1.5 GiB estimated margin. Peak demand, concurrent activity, reclaim cost, local limits and allocation constraints remain uncertain.
3. 2.5/4 × 100 = 62.5%. Occupied backing space does not establish active paging or thrashing; the zero rates apply only to the given window.
4. Out = 12 × 10 = 120 MiB; in = 5 × 10 = 50 MiB. The difference between transfer volumes is 70 MiB, but that is not a verified occupancy change.
5. Some: 1,800,000 µs = 1.8 s; 1.8/6 × 100 = 30%. Full: 300,000 µs = 0.3 s; 0.3/6 × 100 = 5%. Do not sum these overlapping fractions.
6. It is a smoothed recent stall-time percentage, not a memory occupancy, task count or exact rectangular interval measurement. Cumulative counter deltas with timestamps are needed for an exact measured interval fraction.
7. Virtual mappings can be reserved, unmaterialized, shared or backed by files. RSS is resident accounting; the difference is not a swap measurement.
8. RSS per process = 150 + 60 = 210 MiB, summed RSS = 420 MiB. PSS per process = 150 + 30 = 180 MiB, sum = 360 MiB; distinct physical memory in the example = 150 + 150 + 60 = 360 MiB.
9. Cold file-backed reads may populate page cache; later reads may reuse it. A fault count alone cannot establish allocation retention or a leak.
10. Commit margin = 25 − 20 = 5 GiB; commit fraction = 20/25 × 100 = 80%. They concern commitment, not the available-physical-RAM denominator.
11. Observe matched application latency, progress, repeated pressure indicators, compression/paging activity where available and relevant demand. Yellow alone cannot prove a specific application is stalled or identify the cause.
12. 3.6/4 × 100 = 90%; nominal margin 0.4 GiB. The cgroup and its ancestors can impose limits independent of host availability; its own reclaim behavior and other constraints matter.
13. (2.2 − 1.0)/3 = 0.4 GiB/hour. Possible alternatives: an intentionally growing cache, greater concurrency or allocator retention. Verify matched input and lifecycle, private/shared accounting and expected bounds.
14. 2,000,000 × 8 = 16,000,000 B = 16 MB ≈ 15.259 MiB. Examples of overhead: allocator metadata, additional arrays or temporary copies, application state.
15. 24/8 = 3 s. Capacity is not bandwidth. Transfer scope, dependencies and actual sustainable bandwidth determine the relevant limit.
16. 800/320 = 2.5:1; gross reduction = 480 MiB. CPU work, metadata and decompression latency may offset the benefit.
17. B is more concerning because low available capacity, paging, pressure and degraded outcomes coincide. A's occupancy alone does not establish a problem. B does not establish a leak, the exact process responsible, or a proven physical root cause. The 90% figure is a supplied tool-specific occupancy measure, not necessarily the modern Linux `free` used-memory percentage.
18. H1: memory pressure causes reclaim-related storage delay; request matched pressure/reclaim and paging data for the relevant scope. H2: independent storage contention slows application reads; request attributed storage latency and workload activity. Both remain hypotheses; do not run a stress test to distinguish them.

### 12.3 Common misconceptions and corrections

| Incorrect conclusion | Correct engineering reasoning |
|---|---|
| "Almost all RAM is occupied, therefore the system is broken." | Occupancy can include useful reclaimable caches. Check demand, availability, pressure and outcome. |
| "Available RAM equals free RAM plus all cache." | Available capacity is platform-specific and accounts for reserves and eligibility; fields overlap. |
| "All caches can be cleared without cost." | Some data is dirty, essential, pinned or application-managed; eviction can increase I/O and latency. |
| "A page fault means a hardware failure." | Many faults are expected operations of virtual memory. Invalid accesses and hardware errors are different matters. |
| "Hard faults mean page-file reads only." | File-backed reads can also contribute. Check the counter definition. |
| "Nonzero swap means the system is thrashing." | Occupancy is a stock; sustained costly replacement and degraded progress are more relevant. |
| "Zero swap means no memory pressure." | Reclaim, compression, file refaults or local limits can produce pressure without swap transfers. |
| "RSS growth proves a memory leak." | A cache, workload growth or allocator retention may explain the pattern. Establish attributable retention under comparable work. |
| "Host memory available means every container can allocate that amount." | Guest/cgroup boundaries and policies can impose much smaller effective budgets. |
| "PSI 25% means RAM is 25% full." | PSI describes stall time, not occupied memory. |
| "Windows committed memory equals physical RAM used." | Commitment concerns promised backing; residency is distinct. |
| "Green macOS pressure equals Linux PSI zero." | They have different definitions and are not numerically interchangeable. |
| "More RAM always makes a program faster." | It can help capacity constraints but not necessarily bandwidth, latency, CPU or other bottlenecks. |
| "A successful allocation proves a safe workload budget." | Peak resident demand, competition and correctness remain to be validated. |

## 13. Mastery verification and revision sheet

### 13.1 Closed-book mastery check

This proposed lesson-level check prepares you for the module's later assessment. It does not replace the original lab or project acceptance criteria. Use paper or a calculator. Do not perform live resource-exhaustion tests. Award one point for a correct answer with required reasoning, units and limitations.

1. Define physical memory capacity, free memory, available memory and memory pressure in your own words. Explain why the four are not interchangeable.
2. Draw a simplified path from a virtual address to a resident page, and explain how a valid nonresident access may be resolved. Contrast a CPU cache miss with a page fault.
3. A 16 GiB system has 0.6 GiB free, 7 GiB available and 1 GiB swap used with zero swap rates. Calculate the available fraction and explain why you cannot declare a shortage or thrashing.
4. In the same synthetic capacity, another window reports 0.3 GiB available, swap-out 40 MiB/s for 5 s, and memory PSI some avg10 = 25%. Calculate available fraction and transferred volume. Explain what PSI means and what remains unknown.
5. An estimated extra resident demand is 3 GiB. Calculate the simple headroom margin for both windows in questions 3 and 4. Explain why even the positive estimate is not guaranteed.
6. Explain why adding process RSS values can double-count shared pages. Contrast RSS with PSS using a small example of your own.
7. Differentiate Linux memory PSI, Windows commit accounting and macOS Memory Pressure. Explain why a major/hard fault is not automatically a swap read.
8. A service has nominal limit 8 GiB and usage 7.5 GiB. Host available memory is 20 GiB. Calculate nominal service limit occupancy and margin; explain how local memory pressure remains possible.
9. Two systems both report 90% occupied RAM under the same cache-inclusive accounting definition. One has 6 GiB available and no paging; the other has 0.2 GiB available with sustained page-out, pressure and increased latency. Rank your concern, propose at least one alternate hypothesis and specify evidence to test a leak rather than assume one.
10. A managed workstation becomes unstable and shows an OOM warning during optional observation. State what to do, what not to do, and how to preserve a privacy-safe evidence record.

### 13.2 Mastery answer key

1. Capacity = reported usable quantity; free = unused now; available = estimate of usable headroom; pressure = competition/delay in satisfying memory demand. The interpretation depends on platform, scope and time.
2. CPU/MMU and OS-managed page tables map a valid address to a physical page or handle a fault by establishing/retrieving backing. Invalid access may fail. A CPU cache miss usually requires obtaining a line from a lower memory level and is not inherently a virtual-memory fault.
3. 7/16 × 100 = 43.75%. Low free RAM may coexist with cache-derived headroom; occupied swap need not be active. Current workload outcomes and pressure matter.
4. 0.3/16 × 100 = 1.875%; 40 × 5 = 200 MiB. PSI is a smoothed recent memory stall-time percentage. Swap occupancy change, disk-device traffic, process attribution, exact cause and leak status are unknown.
5. 7 − 3 = 4 GiB; 0.3 − 3 = −2.7 GiB (estimated shortfall). Workload peaks, concurrent demand, limits and reclaim may change the result.
6. Example: two processes each count a shared 40 MiB mapping in RSS, so it contributes 80 MiB to summed RSS despite using only 40 MiB physically. If shared only by those two, PSS attributes 20 MiB to each for that mapping. Other pages and scopes still matter.
7. PSI describes stalls; Windows commit describes backing commitments and limit; macOS pressure combines OS-specific resource signals. File-backed I/O may generate major/hard faults without a swap read; minor faults need not involve I/O.
8. 7.5/8 × 100 = 93.75%; nominal margin 0.5 GiB. Group/ancestor limits, reclaim and memory demand can create local pressure independently of host headroom.
9. Second system is more concerning. Capacity pressure is supported, but independent storage contention or changed demand is possible. To investigate a leak, gather sustained comparable per-process/private memory trends, expected cache bounds and lifecycle/reuse information with owner authorization. Do not infer causation from simultaneous changes alone.
10. Stop the optional observation. Do not kill processes, stress memory, change swap, clear caches or elevate privileges. Record only permitted aggregate information already available, the symptom, time, scope and unknowns; notify the authorized owner. Protect private data and do not claim recovery without evidence.

### 13.3 Mastery gate

Suggested first-attempt threshold: at least 8/10, followed by correction and independent re-explanation of every missed item. Require all ten correct on retry and completion of the guided synthetic activity with correct calculations, a competing hypothesis and explicit uncertainty. Practical safety and evidence integrity are hard gates irrespective of score. A numerical score cannot compensate for presenting fictional telemetry as observed or proposing an unsafe memory stress test. This check is an instructional recommendation for this lesson; actual mastery is demonstrated by the learner, not by reading the answer key.

### 13.4 Formula revision sheet

| Quantity | Formula | Interpretation / condition |
|---|---|---|
| Free fraction | Free / usable total × 100% | Occupancy perspective; total positive |
| Available fraction | Available / usable total × 100% | Estimate of physical headroom |
| Additional-demand estimate | Available − estimated extra resident demand | Conditional margin; not allocation guarantee |
| Swap occupancy | Swap used / swap total × 100% | Stock; swap total positive |
| Transfer volume | Mean transfer rate × duration | Same scope and units; not necessarily device bytes |
| Counter event rate | (End − start) / elapsed time | Valid cumulative counter, no unexplained reset |
| PSI interval fraction | Δtotal in µs / elapsed time in µs × 100% | Separate some/full, same scope |
| Nominal commit margin | Commit limit − committed amount | Commitment, not physical headroom |
| Nominal limit occupancy | Charged usage / finite positive limit × 100% | Local accounting; does not prove safe allocation |
| Raw array payload | Element count × bytes per element | Excludes overhead and copies |
| Ideal transfer time | Bytes transferred / sustained bytes per second | Specified boundary, simplified model |
| Compression ratio | Original size / compressed size | Positive compressed size; excludes overhead |
| Successful throughput | Successful completions / elapsed seconds | Define population and correctness limitations |

### 13.5 Learning-notes entry and next checkpoint

Record the most important distinction you learned, one worked capacity calculation, one paging-volume calculation, one explanation of PSI, and one diagnostic hypothesis with a falsifier. Record an example of an unsupported conclusion you initially might have made and how you corrected it. Keep synthetic and optional observations separate.

Before proceeding, explain the chain from memory demand to reclaim, possible storage I/O and application latency. The next theoretical lesson, `06-disk-capacity-io-latency-and-throughput-interpretation.md`, will distinguish storage capacity, I/O latency, throughput, IOPS and queueing. You will build on this lesson's distinction between paging-related storage traffic and an independent storage bottleneck.
