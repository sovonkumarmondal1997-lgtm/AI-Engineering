# 09 — Resident Memory, Virtual Memory and Page Cache

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `09-resident-memory-virtual-memory-and-page-cache.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](08-swap-pagefile-and-memory-pressure.md) · [Next lesson](10-copy-on-write-and-memory-sharing-awareness.md)

## 1. Introduction — what does “memory usage” actually mean?

Imagine a data-processing application that maps a 2 GiB dataset but is currently reading only a small portion. Its virtual memory size may be large while its resident memory is comparatively small. Another application has a smaller address space but keeps most of its pages in RAM. Two workers may use the same library pages without keeping two physical copies. Meanwhile, the operating system (OS) may retain recently accessed file contents in RAM even after the application has finished reading them.

All four situations can produce very different numbers in a monitoring tool. None of the numbers is inherently wrong. Each answers a different question.

- **Virtual extent:** how much virtual address space is represented by the mappings counted by the tool?
- **Residency:** how much memory accounted to this process is currently resident in physical RAM?
- **Sharing:** how much of that residency is unique, and how much is also counted by other mappings?
- **Commitment:** what backing obligations has the OS accepted under the applicable policy?
- **Availability:** how much physical memory can the system make available for new work under the metric's definition?
- **Cache:** how much memory is being used to retain data or metadata for future work?
- **Pressure:** is obtaining memory interfering with useful work?

The purpose of this lesson is to learn to answer the correct question with the correct metric, unit, scope and evidence. A memory dashboard is not useful merely because it contains numbers. It is useful when an engineer knows what those numbers represent and what they cannot prove.

### 1.1 Prerequisites and readiness

| Prior knowledge | Required recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Bytes, binary units, ratios, percentages, decimal and binary conversion. |
| Module 05 — Memory Architecture and Hierarchy | RAM, CPU data caches, hardware locality, latency and bandwidth. |
| Module 06 — Storage Devices and Data Persistence | Persistent backing storage, buffering, I/O and durability. |
| Module 08 — Operating Systems and Process Management | Process identity, PID reuse, threads, samples, workload context and isolation. |
| Lessons 02–03 | Address spaces, pages, frames, permission checks and translation. |
| Lesson 04 | Demand paging, anonymous/file-backed mappings and residency. |
| Lessons 05–06 | Memory regions, object lifetime and allocator retention. |
| Lesson 07 | Shared library pages, shared mappings and RSS double-counting. |
| Lesson 08 | Reclamation, free/available memory, swap stock versus activity, pressure. |

Entry check (closed notes): What is the difference between a mapped page and a resident page? Can two processes count the same physical frame? Does freeing an object guarantee that RSS falls? Is occupied swap a transfer rate? What is 1 GiB in MiB? Why must process identity be preserved between samples?

Check: a mapping establishes a relationship, residency concerns physical memory; yes; no; no; 1024 MiB; a reused process identifier or restarted process breaks continuity. Review earlier lessons if any answer is unclear. Delivery of earlier files is not evidence of learner mastery.

### 1.2 Learning objectives and depth

By completion, independently:

1. Explain mapped virtual extent, resident memory, proportional and unique accounting, private commitment, and physical-memory availability.
2. Compute RSS, PSS and USS in a stated sharing model and verify the answer using unique frames.
3. Explain why sums of process measurements do not reconcile all physical RAM.
4. Explain the page-cache hit/miss and reclamation mechanisms and distinguish five kinds of caches/buffers.
5. Interpret Linux, Windows and macOS metrics by their documented meaning rather than their similar names.
6. Calculate utilization fractions, occupancy, signed interval changes and rates with consistent units.
7. Detect incomparable or insufficient evidence, including changed process identity, host/group scope, rounding and missing samples.
8. Perform the safe supplied-data workflow or optional bounded read-only observation; document limitations without inventing observations.

**M — master:** virtual size, RSS, PSS, conceptual USS, working set, private/commit metrics, page cache, free, available, used, shared, accounting and trend calculations. **A — awareness:** `smaps` accounting, large-page exclusions/approximations, platform differences, wired/compressed memory and resource-scope overlap. **D — defer:** heap profilers, precise machine-wide reconciliation, kernel accounting implementation, cache tuning, production monitoring platforms, detailed runtime internals and container administration. Copy-on-write accounting is extended in Lesson 10; OOM diagnosis is extended in Lesson 11. Module 10 covers filesystem and durability mechanisms.

## 2. The layers behind a memory measurement

Recall that an address is a label and a mapping describes an address-space relationship. Pages can be mapped without being resident. When an allowed nonresident page is accessed, the OS may establish residency through demand-zero allocation, an existing cached page, or backing-store access. Translation structures do not themselves tell us whether an object is still useful to an application.

```text
Application logical objects / buffers
                │
        Runtime / allocator
                │ owns or reuses storage
                ▼
      Process virtual mappings ─── file or anonymous backing
                │ subset currently resident
                ▼
        Physical page frames ─────── may also be mapped by process B
                │
        RAM and hardware caches

Kernel resources and cached file pages may also occupy RAM
without being part of the measured process's resident mappings.
```

A logical object can cease to exist while its allocator retains a reusable block. A virtual mapping can remain while the physical pages are reclaimed. A file page can remain cached after its last process mapping is removed. These are distinct lifetimes.

| Quantity | What changes it in a simplified example | What need not change |
|---|---|---|
| Live object bytes | Creating or releasing a logical object | Mapping extent or RSS |
| Virtual mapped extent | Establishing/removing a mapping | Residency of unrelated pages |
| Resident bytes | Faulting in pages, reclaiming or removing resident mappings | Virtual extent |
| Unique resident bytes | Changes in frame ownership/sharing and residency | Sum of all virtual ranges |
| Commitment | OS accepting/releasing backing obligations | Current residence on RAM or storage |
| File cache | File access, readahead, writeback, reclaim | Application object lifetime |

### 2.1 Virtual size is not a physical capacity measurement

Virtual size (often called VSZ, Vsize or a platform-specific virtual-memory label) measures a defined extent of virtual address space. On Linux `VmSize` accounts virtual memory for the process; this is not the theoretical maximum address range available to that process, and it is not a guarantee that the bytes are accessible or resident. An OS can reserve or map a large range and populate only the pages actually used. Real tools differ in treatment of reservations, special mappings and other regions.

**MODEL/CALC — separate large teaching example, not E:** a process maps a 16 MiB file with 4 KiB pages. The number of mapped pages is `16 × 1024 / 4 = 4096`. Only two distinct pages are currently resident in its mapping, so the resident subset is `2 × 4 = 8 KiB`. Its resident fraction of this mapping is `8 / (16 × 1024) × 100 = 0.048828125%`. This says nothing about the rest of the process, cache elsewhere, or whether its other regions are resident. The 16 MiB extent does not mean 16 MiB of RAM was occupied by this mapping.

### 2.2 Resident Set Size (RSS)

RSS is resident-set accounting: it represents memory currently resident and counted in a process's mappings by the chosen interface. It includes private and potentially shared pages. Residency changes even when the virtual extent does not. It is not an object's live size, a memory allocation limit, an exact amount of RAM freed by terminating the process, or proof of a memory leak.

A tool may calculate a resident counter using inexpensive approximate tracking, while another scans mappings in more detail. The two may differ because of methodology and the time of sampling. Large pages, nonpageable allocations and special mappings can be counted differently. Do not assume every tool called RSS implements exactly the same accounting.

## 3. Mathematical foundations — shared residency and ownership

### 3.1 Notation and model assumptions

`B` is byte; `1 KiB = 1024 B`; `1 MiB = 1024 KiB`; `1 GiB = 1024 MiB`. Decimal units are different: `1 GB = 1,000,000,000 B`. Convert only when the unit convention is known. Preserve the raw unit and displayed precision otherwise.

For the following mathematical model all counted pages are resident, all have the same size unless explicitly stated, each physical frame is mapped at most once per participating process, all processes that share the counted pages are known, and there are no uncounted aliases, special pages, kernel overhead, rounding or sampling races. Each fixture is a separate snapshot. Model E is used only for the small byte-address exercise; the MiB accounting fixtures deliberately have a larger scope and are **not** E.

Let `P` be the page size in bytes, `F_i` the set of resident physical frames mapped by process `i`, `m(f)` the number of processes in the complete modeled population mapping frame `f`, and `|F_i|` the number of elements in that set. The union symbol `∪` means combine sets without counting duplicates.

- **RSS (Resident Set Size):** `RSS_i = P × |F_i|`.
- **PSS (Proportional Set Size):** `PSS_i = sum over f in F_i of P / m(f)`.
- **USS (Unique Set Size):** `USS_i = P × number of frames in F_i with m(f) = 1`.
- **Unique resident bytes of selected group S:** `U_S = P × |union of F_i for processes in S|`.
- **Duplicate counting within S:** `sum of RSS_i for i in S − U_S`.

PSS assigns each frame's cost proportionally; USS counts only frames unique to that process in this simplified population. `m(f)` uses the full modeled sharing population, even if the report lists only some processes. In the real Linux mapping interface, mapping counts rather than distinct processes may determine attribution, and aliases or large-page configurations introduce exceptions. Conceptual USS is commonly approximated using private clean and dirty resident accounting; it is not necessarily the exact physical bytes reclaimable at exit.

Useful independent checks under the model:

- `0 ≤ USS_i ≤ PSS_i ≤ RSS_i`.
- `U_S ≤ sum RSS_i`.
- Summed PSS for the **complete** participating population equals unique modeled bytes: each frame contributes `m(f) × P/m(f) = P`.
- A subset's PSS sum may be smaller than its unique mapped bytes because part of shared-frame attribution belongs to unlisted processes.
- These checks do not establish a universal OS accounting identity; do not use them to force live counters into agreement.

### 3.2 Required worked example: two processes sharing 8 MiB

**MODEL:** A has 12 MiB private resident pages, B has 8 MiB private resident pages. Both map the same 8 MiB shared resident object exactly once. All other memory and metadata excluded. Assume 4 KiB pages for an optional frame-count check.

```text
A private: 12 MiB ── A
                      ╲
                      shared 8 MiB (one physical copy)
                      ╱
B private:  8 MiB ── B
```

Step 1 — RSS: A counts `12 + 8 = 20 MiB`; B counts `8 + 8 = 16 MiB`. Summed RSS = `20 + 16 = 36 MiB`.

Step 2 — Unique bytes: `12 + 8 + 8 = 28 MiB`. The 8 MiB shared object was counted twice in the RSS sum, but once in the physical union. Duplicate counting = `36 − 28 = 8 MiB`.

Step 3 — PSS: each process is attributed `8 / 2 = 4 MiB` of shared bytes. A PSS = `12 + 4 = 16 MiB`. B PSS = `8 + 4 = 12 MiB`. Sum = `28 MiB`.

Step 4 — USS: A = 12 MiB; B = 8 MiB; sum = 20 MiB. USS is smaller than PSS when pages are shared.

| Process | Private MiB | Shared mapped MiB | RSS MiB | PSS MiB | USS MiB |
|---|---:|---:|---:|---:|---:|
| A | 12 | 8 | 20 | 16 | 12 |
| B | 8 | 8 | 16 | 12 | 8 |
| Sum of process values | 20 | 16 | 36 | 28 | 20 |

Step 5 — independent verification: 1 MiB contains `1024 / 4 = 256` 4 KiB pages. Private A = 3072 frames; private B = 2048; shared = 2048. Unique frames = `3072 + 2048 + 2048 = 7168`; `7168 × 4 KiB = 28672 KiB = 28 MiB`. A RSS = 5120 frames, B = 4096; the RSS frame sum exceeds 7168 by 2048. All identities hold.

### 3.3 Boundary case — an additional process not in the report

C now maps the same 8 MiB object, and has no other modeled pages. A and B retain their private pages. Their RSS and USS are unchanged; attribution changes because the sharing population changes.

| Process | RSS MiB | PSS MiB (exact) | USS MiB |
|---|---:|---:|---:|
| A | 20 | 44/3 | 12 |
| B | 16 | 32/3 | 8 |
| C | 8 | 8/3 | 0 |
| Total | 44 | 28 | 20 |

A and B's PSS sum = `76/3 = 25⅓ MiB`, although the union of frames they map still occupies 28 MiB. C contributes the remaining `8/3 MiB`. Their individual PSS fell even though neither removed a resident page. Use exact fractions until the final rounding step. This is why a lower PSS does not automatically prove that a process allocated less memory or released an object.

### 3.4 Required practice example: three processes with one shared library

**MODEL/CALC:** shared library = 6 MiB, private memory A/B/C = 3/5/7 MiB. Each process maps the entire resident library once. Shared attribution = `6/3 = 2 MiB` per process.

| Process | RSS MiB | PSS MiB | USS MiB |
|---|---:|---:|---:|
| A | 9 | 5 | 3 |
| B | 11 | 7 | 5 |
| C | 13 | 9 | 7 |
| Sum | 33 | 21 | 15 |

Unique = `3 + 5 + 7 + 6 = 21 MiB`; duplicate RSS count = `33 − 21 = 12 MiB`. Each shared byte occurs three times in RSS and once in the physical union. Verify: `6 × (3−1) = 12 MiB`.

### 3.5 Model E: per-frame accounting instead of assuming whole-library sharing

**MODEL E:** virtual addresses 16 bits (`0x0000–0xFFFF`); physical addresses 15 bits (`0x0000–0x7FFF`); modeled RAM 32 KiB; page and frame size 256 B; VPNs 0–255; PFNs 0–127. One-byte user-mode access, single-level abstract mapping, no aliases within a process, unspecified pages unmapped, no huge pages, ASLR, kernel mappings, dirty/accessed accounting or TLB timing. This is not a real ISA. All rows below are permitted resident mappings; they are an independent snapshot, not an extension of a preceding trace.

| Process | VPN | PFN | Permission |
|---|---|---|---|
| A | 0x12 | 0x05 | RW |
| A | 0x40 | 0x20 | RX |
| A | 0x41 | 0x21 | RX |
| B | 0x12 | 0x09 | RW |
| B | 0x50 | 0x20 | RX |
| C | 0x30 | 0x0A | RW |
| C | 0x60 | 0x21 | RX |

A maps `{05,20,21}`, B `{09,20}`, C `{0A,21}` (hex PFNs). Frame 0x20 has two mappers (A/B); 0x21 has two (A/C). Three other frames each have one mapper.

| Process | RSS B | PSS B | USS B |
|---|---:|---:|---:|
| A | 768 | 512 | 256 |
| B | 512 | 384 | 256 |
| C | 512 | 384 | 256 |
| Total | 1792 | 1280 | 768 |

Unique frames = 5, unique bytes = `5 × 256 = 1280 B`; duplicate = 512 B. Notice that A shares with two different partners, not one common group. Do not divide every shared page by three.

Recall address translation for A reading `0x400A` and B reading `0x500A`: VPN 0x40 or 0x50, offset 0x0A. In both mappings `PA = 0x20 × 256 + 0x0A = 0x200A` (8202 decimal). A write to either RX mapping is denied, so no usable PA for that write. This confirms that shared-frame identity is independent of the virtual label. No real memory access is performed.

### 3.6 Why a machine's RAM cannot be reconstructed from process totals

Even perfect modeled PSS covers only the mapped resident frames in the population. Real machines also have kernel objects, page tables, device buffers, unmapped cached files, reserved memory, huge pages or other exclusions. Tool-specific attribution can be approximate; live readings race with mapping changes. A process list may omit other users or protected processes. A process may map one frame multiple times, unlike our model. Thus even sum PSS across visible processes is not the same as total machine memory usage. A process exit does not guarantee its former USS is immediately usable by another workload: clean file pages can remain cached, kernel references may remain, and reclaim may be deferred.

## 4. The OS page cache

### 4.1 Why cache file pages?

Storage reads typically have greater latency than memory accesses. Keeping reusable file contents in RAM can reduce repeat storage I/O and help executable loading, file reads and mapped-file access. The page cache is maintained by the OS, not by the CPU cache controller or the application's allocator. It is a beneficial use of available capacity, not intrinsically wasted RAM.

The roadmap's conceptual access diagram:

```text
Application read/mapped access → kernel/file-backed mapping
                          ├─ page cache hit → RAM
                          └─ absent data → storage read → page cache → access
       CPU data caches operate at lower hardware level on memory references
```

This schematic describes ordinary cached regular-file access, not all I/O modes. An already resident mapped page may be accessed without a new system call or page fault. A cached page not yet mapped into the process may allow a fault to be satisfied without reading storage. Direct I/O or other special paths can differ; they are deferred.

### 4.2 First access, repeat access, and release

1. A regular-file read requests a range of bytes. The kernel checks the relevant file data; on an absent cached page it may obtain backing data and keep the resulting page in RAM. Readahead may fetch additional pages.
2. A later read of cached data may avoid a new storage read, subject to validity and policy. A mapping can reuse the same cached page rather than duplicate it.
3. When a process unmaps the region or closes the file, cached data may remain resident outside the process's RSS. The OS can retain useful pages or reclaim them as needed.
4. A clean file page with valid backing can often be discarded and reloaded later. A dirty file page may require writeback before reuse; active, locked or otherwise constrained pages are not freely reclaimable. Dirty shared writes can become visible according to mapping and synchronization rules; that does not prove durable storage.
5. Later access may fault or require I/O if the page has been reclaimed. The application need not know which physical frame previously held it.

```text
Backing file ── storage read ──► page cache frame in RAM
                                   │            │
                                mapped A     mapped B
                                   │            │
                    unmap A ───────┘            │
                    unmap B ────────────────────┘

Cached frame may remain with no process mappings
   ├── clean / valid backing: candidate for reclaim
   └── dirty / constrained: additional work or restrictions
```

### 4.3 Worked cache ledger — do not add overlapping categories

**MODEL:** a 4 KiB file has one resident cached frame. A maps it and B maps it; both map the whole frame once. Exclude all other memory. Initially A RSS = 4 KiB, B RSS = 4 KiB, both PSS = 2 KiB, both USS = 0, physical file-cache bytes = 4 KiB. The frame is both in the page cache and accounted by two processes. Adding `4 + 4 + 4 = 12 KiB` would count the same physical page three times.

If A unmaps, A RSS for the frame becomes 0; B RSS remains 4 KiB; B PSS and modeled USS become 4 KiB. Physical file-cache bytes may stay 4 KiB. If B unmaps too, both RSS contributions become 0 but the cache may still occupy 4 KiB. Only if the OS reclaims the cached frame does that frame become available for other purposes in this model. There is no promise of when reclamation happens.

### 4.4 Distinguishing memory-related caches

| Structure | Stores | Managed by | Why it matters |
|---|---|---|---|
| CPU L1/L2/L3 data cache | Recently used memory blocks/cache lines | Processor hardware | Avoids some slower memory accesses; not the OS file-cache counter |
| TLB (Translation Lookaside Buffer) | Address translations and associated attributes | Processor/architecture with OS cooperation | Speeds translation; not cached file data |
| OS page cache | File data retained in RAM | OS memory/filesystem subsystems | Can avoid storage reads and support mapped files |
| Storage-device cache | Data buffered inside a storage device/controller | Device/controller firmware and hardware | May speed I/O; persistence depends on device and write policy |
| Application cache | Results, objects, buffers or model/application state | Application/runtime | May consume private or shared process memory; ownership and policy vary |

Page cache and application cache can hold logically related data at the same time. They are not necessarily the same physical bytes. A database may use its own buffer pool while the OS caches files, depending on its I/O choices. Do not assume that clearing any cache is a safe or useful diagnostic. Detailed file buffering and persistence are covered in Module 10.

## 5. Platform-specific metric dictionary

A metric definition includes the object counted, inclusion/exclusion rules, scope, unit, timing and tool. Names such as “Memory,” “Private,” “Cached” and “Used” are not sufficient by themselves. The following dictionary preserves the roadmap distinctions. Actual field names and availability vary with OS and version; never infer a metric from an unlabeled column.

| Metric / platform | What it represents | What it does NOT establish |
|---|---|---|
| Linux VmSize (status), VSZ (some tools) | Total virtual size accounted for process mappings, in tool units | Physical usage or exact commit |
| Linux VmRSS / RSS | Resident-set accounting; shared mappings can appear in more than one process | Exclusive ownership; status value may be approximate |
| Linux smaps/rollup Pss | Share of resident mapped pages apportioned by mapping count | Exact total host RAM; exceptions and races exist |
| USS (concept) | Uniquely resident bytes attributable to a process; often approximated from private clean+dirty in smaps | Total virtual/private committed size; exact recoverable RAM on exit |
| Windows working set | Resident pageable memory accounted to process; excludes certain nonpageable/large-page allocations | Private bytes or system commit |
| Windows private bytes/PrivateUsage | Private committed memory within applicable API/counter definition | All currently resident or pagefile usage on disk |
| Windows Committed x/y (Task Manager) | System commit charge versus commit limit | Physical RAM utilization or amount currently swapped |
| Windows Available | Physical memory available for use, according to tool | Identical semantics to Linux MemAvailable |
| macOS Memory Pressure | OS composite pressure indicator (graph/color) | Simply used/total percentage |
| macOS App Memory, Wired, Compressed, Cached Files, Swap Used | OS-specific categories displayed by Activity Monitor | Equivalent to Linux RSS/PSS or additive with every other field |
| Linux MemTotal | Usable RAM reported by OS (not necessarily installed capacity) | Process limit, cgroup limit or exact installed RAM |
| Linux MemFree | Unused RAM | All RAM usable for new allocations |
| Linux MemAvailable | Estimate of RAM available for new applications without swapping | Guaranteed allocation or simple MemFree+Cached |
| Linux Cached, SReclaimable, Shmem | Partly overlapping accounting categories; use interface definitions | Separate disjoint summands, all instantly reclaimable |
| SwapTotal/SwapFree (Linux) | Configured total and remaining swap; used=total−free | Rate of page transfers |

### 5.1 Linux details at awareness depth

`/proc/meminfo` exposes system counters. MemTotal is OS-visible usable RAM; MemFree is unused RAM; MemAvailable is an estimate that also considers reclaimable resources and reserves. `Cached` includes file-cache and tmpfs/shared-memory accounting, while `Shmem` describes shared-memory/tmpfs usage. `SReclaimable` concerns potentially reclaimable kernel slab memory. Some categories overlap, and even those labeled reclaimable are not guaranteed to become immediately available. Do not add `Cached + Shmem` as if disjoint. Do not compute MemAvailable by simply adding free and cache.

Current documented procps-ng `free` calculates physical `used = total − available`; older versions may use other definitions. `buff/cache` and `shared` are not additional disjoint parts that must sum with `used` and `free` to total. The Linux `/proc` memory fields labeled `kB` conventionally represent 1024-byte units; `free -m` displays integer MiB, reducing precision. A UI label `MB` or `GB` is not automatically a binary unit. Record raw units and definitions.

`VmRSS` from process status is an inexpensive approximate measurement. Detailed mapping-based counters (`smaps` or aggregated `smaps_rollup`, if accessible) can differ and may take more work. `Private_Clean + Private_Dirty` is a useful USS approximation under ordinary assumptions; explicit hugetlb pages can be excluded from these counters and RSS/PSS. Some huge-page configurations approximate mapping counts. A privately mapped file page may currently share physical backing; the private mapping contract is not identical to the kernel's private resident accounting. Do not inspect detailed real maps or addresses in this course.

**SAMPLE:** Rss = 180 MiB, Pss = 140 MiB, Private_Clean = 20 MiB, Private_Dirty = 100 MiB; assume all values refer to the same ordinary mapping snapshot, no exceptional pages. Conceptual USS estimate = 120 MiB. PSS attribution above USS = 20 MiB; RSS above USS = 60 MiB. This does not establish how many other processes share the pages, nor which exact frames are reclaimable. If measurements are from different tools or times, even the apparent identities need not hold.

### 5.2 Windows details at awareness depth

Working set describes pageable virtual memory resident for a process; the documented interface excludes certain nonpageable and large-page allocations. Working set can count pages shared with other processes. Private working set and private committed bytes answer different questions. The former concerns resident private accounting; the latter concerns private backing commitments, including memory not currently resident. A historical API field called `PagefileUsage` can refer to commitment, not the actual bytes currently stored in a paging file. The field `PrivateUsage` reports private commitment in the applicable API. Do not interpret the default Task Manager process `Memory` column as Linux RSS without a verified definition.

System `Committed x/y` compares total commit charge with commit limit. The charge is a backing obligation under Windows policy and can exceed RAM; it is not necessarily physically resident, and the limit is influenced by pagefiles and OS accounting. It is not an instruction to change pagefile settings. A process can have a 600 MiB working set and 900 MiB private commitment, but adding these produces no useful total. Hard faults may involve file-backed pages as well as paging-file pages. Resource Monitor can expose hard faults per second; that is not swap-in rate.

### 5.3 macOS details at awareness depth

Activity Monitor's Memory pane exposes OS-specific categories. App Memory represents memory attributed to applications; Wired Memory concerns memory that must remain resident under the relevant OS accounting; Compressed reports memory represented through compression in the tool's convention; Cached Files indicates cached data kept for reuse; Swap Used indicates occupied swap storage. Memory Pressure combines multiple factors including reclaimability and paging behavior. It is a pressure indicator, not simply the percentage of physical memory occupied.

Interpret the graph with workload responsiveness, not its color alone. A green graph with stable responsiveness and nonzero Swap Used may be consistent with ordinary operation; it does not prove that every workload or limit is healthy. Yellow/red pressure alongside degraded response supports further investigation. Do not derive a Linux-style available-memory estimate from macOS category sums or treat App Memory as PSS. Check the local help for the displayed version's field definitions; if uncertain use UNKNOWN. Do not change compression, swap or process settings.

### 5.4 Scope is part of the metric

Host, guest virtual machine, container/group, process and accelerator are different resource scopes. A Linux container may see host-level `/proc/meminfo` while its cgroup has a lower memory limit. A guest may show its assigned RAM rather than the host's entire physical capacity. A process may have its own limits. Host RAM metrics do not report GPU VRAM capacity or residency. Detailed VM/container and GPU controls belong to Modules 15 and 16.

**SAMPLE:** host MemAvailable = 6 GiB, a resource group is limited to 2 GiB, with 1.8 GiB current accounted memory. Arithmetic headroom relative to that limit is `0.2 GiB` (~204.8 MiB if inputs exact). It is not a guaranteed next allocation; reclaim, other group activity and policy matter. Do not conclude the worker has 6 GiB available. Record host and group values separately and do not mix their denominators.

## 6. Capacity, utilization, trends and sampling

### 6.1 Stocks, counters and rates

A **stock** is a measurement at a point in time, for example RSS or occupied swap. A cumulative counter totals events or activity across time. A rate describes change or event accumulation per interval. The rate of change of RSS is not the page-fault rate, allocation throughput or swap transfer rate. It is the net change in an accounting stock.

Let `T` denote usable memory total, `F` free memory, `A` available estimate, `S_total` configured swap, `S_free` unused swap, `C` commit charge, `L` commit limit. Use matching scope, unit, time and definition. When a denominator is zero or unavailable, mark the ratio UNKNOWN/not applicable rather than divide by zero.

| Quantity | Formula | Interpretation |
|---|---|---|
| Free fraction (%) | `100 × F/T` | Unused share of usable physical RAM |
| Physical non-free fraction (%) | `100 × (T−F)/T` | Occupied/non-free share, not a universal used metric |
| Available fraction (%) | `100 × A/T` | Share represented by the availability estimate |
| Swap occupied (%) | `100 × (S_total−S_free)/S_total` | Swap occupancy, not current I/O |
| Commit fraction (%) | `100 × C/L` | Charge relative to commitment limit |
| Signed change | `M₂−M₁` | Stock difference, in original units |
| Average signed change rate | `(M₂−M₁)/(t₂−t₁)` | Stock difference per time; positive or negative |

For a cumulative event counter, negative changes can indicate a reset, wrap, changed identity or discontinuity; do not report a negative event rate. An RSS stock can legitimately fall. This is an important difference. For a positive time interval use actual elapsed seconds, not an assumed polling interval when samples were delayed.

### 6.2 Required free versus available examples

**SAMPLE/CALC:** `T = 4096 MiB`, `F = 128 MiB`, `A = 1024 MiB`.

- Free fraction: `128/4096 × 100 = 3.125%`.
- Available fraction: `1024/4096 × 100 = 25%`.
- Non-free fraction: `3968/4096 × 100 = 96.875%`.
- Under the current documented `free` used definition only: `4096−1024 = 3072 MiB`, or 75%.

The free and available percentages differ because unused RAM is not the only resource available to new work. These are not four mutually exclusive slices. Check the first and third fractions sum to 100%, not the first and second.

**SAMPLE/CALC:** total 8192 MiB and available 2048 MiB gives `2048/8192 × 100 = 25%`. This does not guarantee a 2 GiB allocation or rule out a group-specific failure.

### 6.3 Required RSS trend example

**SAMPLE:** one process A, unchanged identity, exact virtual size 2048 MiB, same RSS definition, samples at 0, 10 and 20 s. No workload or allocation history is supplied.

| Time (s) | Virtual size MiB | RSS MiB | RSS change MiB | RSS change rate MiB/s |
|---:|---:|---:|---:|---:|
| 0 | 2048 | 120 | — | — |
| 10 | 2048 | 180 | +60 | +6 |
| 20 | 2048 | 150 | −30 | −3 |

First interval: `(180−120)/10 = +6 MiB/s`. Second: `(150−180)/10 = −3 MiB/s`. Overall: `(150−120)/20 = +1.5 MiB/s`. Check the weighted interval sum: `6×10 + (−3)×10 = 30 MiB`.

```text
RSS (MiB), SAMPLE
180 |          ●
150 |                      ●
120 | ●
    +------------------------- time (s)
      0        10          20
```

Observation: virtual extent unchanged; resident accounting rose then fell; net rise 30 MiB. Plausible explanations include first touches, residency changes, allocator activity or shared pages. No cause is established. A leak requires independent evidence of unwanted retention under comparable workloads. Vsize cannot reveal commitment. Do not extrapolate +1.5 MiB/s into a predicted exhaustion time from these three samples alone.

### 6.4 Required Windows commitment example

**SAMPLE/CALC:** physical RAM 8 GiB, system commitment `9/12 GiB`.

`9/12 × 100 = 75%`; arithmetic commit headroom = `12−9 = 3 GiB`. Charge exceeds physical RAM by 1 GiB; this alone does not prove 1 GiB is currently in the pagefile. Some committed pages may not have been touched or may be nonresident. Commitment and RAM residency are different. Do not add system commitment to total working sets or divide commitment by physical RAM and call it physical utilization.

### 6.5 Reading a trend without forcing a cause

**SAMPLE:** same host and process A, same tool and interval. Linux-like units MiB; workload labels are supplied, not measured here. Nonzero occupied swap at all times.

| Time s | Work phase | Usable RAM | Free | Available | A RSS | Swap used | Response ms |
|---:|---|---:|---:|---:|---:|---:|---:|
| 0 | Baseline | 8192 | 256 | 3072 | 120 | 512 | 30 |
| 10 | Load begins | 8192 | 192 | 2560 | 180 | 512 | 32 |
| 20 | Steady | 8192 | 160 | 2304 | 150 | 512 | 31 |
| 30 | Steady | 8192 | 128 | 2304 | 150 | 512 | 30 |
| 40 | Steady | 8192 | 128 | 2304 | 150 | 512 | 30 |

Availability fell from 37.5% to 28.125%, then stabilized. RSS rose and fell, then plateaued. Final non-free share is `(8192−128)/8192 × 100 = 98.4375%`. No transfer counters are provided, so unchanged swap stock does not establish zero gross paging. Latency is stable after the initial phase; the dataset does not establish harmful current pressure or a leak. If the goal is to assess pressure, request interval paging or stall observations and a comparable workload baseline. A different case with steadily falling available memory, increasing stalls, and worse response would support a pressure hypothesis, not automatically identify the cause.

### 6.6 Comparison quality checklist

Before calculating or comparing, establish:

1. Same metric definition and inclusion/exclusion rules? If not, keep separate.
2. Same scope and denominator? A host metric and group limit are not equivalent.
3. Same process instance? PID reuse or restart means different identity; use an anonymized continuity check.
4. Same unit convention and adequate precision? If unknown, preserve raw label or mark conversion unavailable.
5. Known, positive elapsed interval? If missing, do not compute rates.
6. Same workload, phase and relevant configuration? If changed, report the difference rather than assuming cause.
7. Valid counter continuity? Reject counter deltas across resets/boots/wrap without explicit handling; stocks can increase or decrease.
8. Evidence enough for the claim? If not, state hypothesis and next safe evidence.

## 7. Safe practical observation workflow

**The primary learning route in this lesson is the supplied SAMPLE data.** The optional live route uses read-only built-in tools under the module safety contract. No programming, installation, privilege elevation, deliberate memory allocation, page-table inspection, `pagemap`, memory dumps, cache dropping, swap/pagefile changes, stress testing or termination of other processes. Do not collect actual addresses, usernames, PIDs, paths, credentials, memory contents or full process listings. Keep anonymous process labels only. No test file, network transfer or deliberate paging. For supplied cases label results MODEL, SAMPLE or CALC; never label them LIVE.

### 7.1 Preflight and sampling limits

Use an existing monitor or ordinary shell; no workload is required. If choosing the optional blank learner-owned text editor allowed by the module, use at most one such editor and one monitor. Do not launch it if availability is below 512 MiB, headroom unclear, pressure present, near commit limit on Windows, macOS pressure not green or headroom unclear, or policy forbids it. These are conservative lab rules, not OS health thresholds. Tool overhead is not hard capped. Five samples spaced 10 s apart (0,10,20,30,40 s, at most 60 s per series), at most two series/session, total session at most 15 min. Stop if responsiveness deteriorates, resources fall unexpectedly, pressure warning appears, or a utility requests elevation. Cancel and switch to sample route; do not retry unsafe operations. Close only your own blank editor normally. Do not intentionally provoke a change or save test files. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0.

### 7.2 Choose one supported platform route

**Windows:** Open Task Manager through Start search or Ctrl+Shift+Esc; use Performance > Memory. Record displayed Physical/Installed or total label, Available, In use (Compressed), Cached, Committed pair when visible. Use a matching usable total for fractions. In Details, if inspecting your already open blank app, choose documented named Working set or Commit size columns if available; otherwise retain exact label and mark meaning UNKNOWN if unverified. Do not record actual identifier. Resource Monitor's Memory pane is an alternative, not an additional simultaneous monitor; if shown, record Commit/Working Set/Shareable/Private and Hard Faults/sec as labeled. Shareable does not guarantee actual sharing by another process. Use local field help. Do not use End Task, priority controls, configuration changes or privileged collectors.

**macOS:** Open Activity Monitor through Spotlight, select Memory. Record Physical Memory, Memory Used, App Memory, Wired, Compressed, Cached Files, Swap Used and pressure graph/color if shown. Keep labels and displayed units. Observe only the owned blank app if needed. Do not treat its Memory value as RSS/PSS unless definition confirmed. Do not use Force Quit, change preferences affecting resources or attempt to generate pressure. If graph is not green or headroom unclear, choose samples instead.

**Linux:** Use a read-only desktop System Monitor if present. Alternatively, if the preceding safe-tool readiness is established, use one ordinary terminal; the prewritten commands below are optional and require no new packages or administration. Select only needed commands, do not run both monitor routes. They print data and do not modify files or memory policy. If unsupported, slow or restricted, stop; never elevate. Full maps/status output is prohibited. The shell itself, not the desktop or another application, is the sample process for the filtered commands.

```sh
# Physical and swap stocks in MiB, if procps-ng is installed
free -m
# Selected system fields only (raw kB units)
grep -E '^(MemTotal|MemFree|MemAvailable|Cached|SReclaimable|Shmem|SwapTotal|SwapFree):' /proc/meminfo
# Selected current shell fields; $$ expands to the shell's own identifier
grep -E '^(VmSize|VmRSS|RssAnon|RssFile|RssShmem):' /proc/$$/status
# Optional aggregate-only mapping accounting, if supported and permitted
grep -E '^(Rss|Pss|Private_Clean|Private_Dirty):' /proc/$$/smaps_rollup
```

These filtered examples print metric names and values, not real memory addresses. Do not paste the actual process identifier or full unfiltered output into notes. Aggregate accounting can take longer than simple counters; skip it if uncertain. Different commands read at slightly different times, so exact equality is not guaranteed. Do not run repeated scans in parallel. `free -m` is integer MiB; use raw units when comparing. If platform scope is unclear, mark UNKNOWN. These examples introduce no shell scripting requirement; deeper terminal study is Module 11.

### 7.3 Evidence worksheet

Record OS/version and tool/version if known (otherwise UNKNOWN), scope, metric definition, raw value/unit, workload, anonymous process identity continuity, time/interval, limitations and label. Example worksheet (blank, not evidence):

| Time | Scope / alias | Total label & value | Free/available label & value | Process metric label & value | Commit/virtual label & value | Cache/swap/pressure labels | Work phase / limits |
|---|---|---|---|---|---|---|---|
| t0 | | | | | | | |
| t10 | | | | | | | |
| t20 | | | | | | | |
| t30 | | | | | | | |
| t40 | | | | | | | |

Use the supplied timeline in §6.5 instead if live route unavailable; fill at least one metric definition, two fractions and one signed interval change. Write one observation, one plausible hypothesis, one evidence limitation, and one safe validation step. The sample route receives equal mastery credit. A missing live value is not failure. Do not claim execution or actual learner results from supplied numbers. The guided and independent labs will extend the workflow after Lessons 10–11.

## 8. Engineering applications and trade-offs

Memory measurements are useful when connected to a decision. A dashboard reporting “90% memory used” without its definition, workload and time scope can cause unnecessary capacity purchases or obscure a constrained worker. Engineers should separate physical pressure, virtual extent, commitment, shared-page accounting and application ownership before choosing an intervention.

| Engineering discipline | Application of this lesson | Deeper work reserved for later |
|---|---|---|
| Software engineering / Python | Distinguish object lifetime, allocator retention and resident metrics; compare repeat workloads | Heap analysis, language-specific profiling |
| Data engineering | Interpret cached input files, data-loader residency and memory peaks across batches | Pipeline partitioning, buffering and spill policies |
| Backend and distributed systems | Account for worker replicas and shared libraries; distinguish host versus process capacity | Service concurrency design and distributed telemetry |
| DevOps / SRE / platform engineering | Build meaningful resource dashboards and incident evidence using correct metric scopes | Monitoring stacks, memory limits, production tuning |
| ML / deep learning | Understand CPU-side dataset caching, host-memory demand and worker sharing | Tensor runtime memory and device-side profiling |
| MLOps / ML platform | Estimate model-serving worker footprint while retaining host capacity for services | Model lifecycle, resource orchestration and autoscaling |
| GenAI / LLM engineering | Separate model-weight file mapping, resident model pages and request memory | GPU weights, KV cache and inference optimization |
| Agentic AI | Recognize retained task state or memory variation across concurrent workflow workers | Durable orchestration and workload-bound policies |
| AI infrastructure | Avoid double-counting host RAM; recognize scoped limits before capacity decisions | GPU/CPU capacity benchmarking, cluster economics |
| Full-stack AI | Compare service and worker metrics without confusing frontend/runtime representations | Application profiling and end-to-end telemetry |
| AI solution architecture | Communicate assumptions, constraints, measurement uncertainty and reliability risks | Production sizing and total-cost analysis |

### 8.1 Engineering example — a model-serving host

**SAMPLE:** four inference workers each have 500 MiB private resident host memory and map the same 1500 MiB resident read-only model file. Assume all four map the complete shared object, no aliases or other mappers, all pages resident, and no additional accounted regions.

Per-worker RSS = `500 + 1500 = 2000 MiB`. Summed RSS = `4 × 2000 = 8000 MiB`. Unique modeled worker bytes = `4 × 500 + 1500 = 3500 MiB`. PSS per worker = `500 + 1500/4 = 875 MiB`; sum = 3500 MiB. USS per worker = 500 MiB. Duplicate RSS count = 4500 MiB.

If the OS-visible host has 8192 MiB usable RAM, 3500 MiB of modeled worker bytes is not the host's total used memory. There may be other services, kernel resources, request buffers and uncached/resident changes. Model pages may not actually be shared in a given runtime. CPU model mappings and GPU allocations are different domains. The engineer must verify real sharing and compare available memory, workload throughput, latency and peak footprints before sizing or adding replicas. No actual deployment or workload execution is needed for this lesson.

### 8.2 Trade-offs and limitations

- Simple counters are often convenient and inexpensive; they may be approximate or represent only a subset. Detailed mapping accounting can be more informative but may require more work and permission. Never elevate access for this lesson.
- RSS is helpful for assessing a process's current counted residency, but adding RSS duplicates shared pages. PSS improves attribution under the relevant rules, but changes when sharing changes. USS is useful for unique residency, but is not a guaranteed reclaim-on-exit measure.
- Page caching improves repeated file access, but retaining and reclaiming cache involves capacity and latency trade-offs. Reclamation can reduce future cache hits. Dirty and pinned data may not be immediately available.
- Snapshot metrics are transient; sampling helps reveal changes but cannot by itself reveal ownership or causality. Higher-frequency observation may add overhead. Use the module's bounded observation rules.
- Cross-platform dashboards require a definition register and consistent scopes. Converting all labels to MiB does not make distinct metrics semantically equivalent.

## 9. Common mistakes and misconceptions

| Mistake | Correct reasoning |
|---|---|
| “Virtual size is RAM consumed.” | Virtual extent may include nonresident mappings; physical residency is distinct. |
| “RSS is private physical memory.” | RSS may include shared resident pages and interface-specific exclusions. |
| “PSS is exactly the amount freed on exit.” | PSS allocates proportional attribution; not an exit/reclaim forecast. |
| “USS equals private committed bytes.” | Unique residency and private commitment are different quantities. |
| “PSS must stay constant if RSS stays constant.” | Sharing population may change, affecting each process's attribution. |
| “Total system RAM used equals summed PSS.” | Unmapped cache, kernel memory, missing processes, special pages and timing matter. |
| “All cached memory is instantly free.” | Some pages need writeback, remain in use, or have other restrictions. |
| “Page cache and CPU cache are the same.” | They differ in manager, granularity, purpose and reporting. |
| “Free + Cached is MemAvailable.” | Availability is an estimate with additional inputs and reserves. |
| “Used means the same thing in every version of free.” | Check the exact tool definition and unit. |
| “Hard faults mean swap reads.” | Windows hard faults may read mapped files as well as pagefiles. |
| “Swap Used unchanged means no paging.” | Gross transfers may occur while net occupancy stays unchanged. |
| “Commit beyond RAM proves that difference is on disk.” | Commitment concerns backing obligations, not current page location. |
| “A high utilization snapshot proves a leak.” | Need comparable workload, time series and ownership/retention evidence. |
| “A host with available RAM proves a container is safe.” | Local limits and accounting may differ from host capacity. |
| “Unknown means zero.” | UNKNOWN means unavailable or unverified; do not substitute a numeric value. |
| “Clearing cache is needed to verify the lesson.” | Unsafe and out of scope; use paper models and bounded observation instead. |

## 10. Practical exercises — work independently first

Use a calculator if needed, not an actual allocation, file-mapping or memory-pressure workload. All cases below are MODEL/SAMPLE. Show formulas, intermediate values, units, assumptions and an independent check. Record your own CALC evidence in the learning notes. Read the solutions only after attempting the exercises.

### Exercise 1 — virtual extent and residency

A separate byte-addressed teaching model has a file mapping of 32 MiB and 4 KiB pages. At a snapshot, 64 distinct pages in that mapping are resident, with no aliases. Compute the virtual page count, resident bytes in KiB and MiB, and resident fraction. Explain why this is not the entire process's RSS. State whether the mapping's full virtual extent tells you how much data was read from storage.

### Exercise 2 — two-worker accounting

Two processes share exactly 10 MiB of resident file-backed pages and have 14 MiB and 6 MiB private resident pages respectively. All mappers are included, with no other regions or aliasing. Calculate individual RSS, PSS, USS, their sums, unique physical bytes and duplicate accounting. Verify with the complete-population PSS identity.

### Exercise 3 — different sharing sets

Use model E with 256 B resident frames. A maps PFNs `{0x01,0x10,0x11}`, B `{0x02,0x10}`, C `{0x03,0x10,0x11}`. No aliases within a process, all mappers known. Compute each RSS, PSS and USS, total unique bytes, and RSS duplication. Then compute A and B's PSS subtotal and their own unique union. Keep exact fractions rather than forcing rounded integer byte shares.

### Exercise 4 — sharing changes without allocation

In Exercise 2, a third process C begins mapping the same resident 10 MiB object, without adding private memory or new physical frames in the model. Recalculate A and B's PSS and C's RSS/PSS/USS. Explain why A's RSS and unique union with B are unchanged but PSS falls. Does the change establish an application memory release?

### Exercise 5 — cache and memory accounting

A 4 KiB cached file page is mapped into two processes. Initially the cached page is clean. Both processes unmap it, but the OS retains the cache page. Describe resident accounting, unique physical bytes and possible later reclaim. Draw how a third process may use the cached page without reading storage. Explain why mapping removal does not establish persistence, and why dirty pages change the reclaim decision.

### Exercise 6 — physical and swap fractions

Linux-like system, exact MiB units: total 8192, free 384, available 2560, SwapTotal 4096 and SwapFree 3072. Calculate free, available, non-free and occupied-swap percentages; calculate modern `free` used memory under the stated definition. Explain whether the data alone supports a harmful-pressure diagnosis.

### Exercise 7 — commitment versus working set

Windows sample: usable RAM 16 GiB, system Committed `15/20 GiB`, process A working set 800 MiB and private commitment 1300 MiB. Compute system commitment fraction/headroom; explain why neither `800 + 1300` nor `15/16 × 100` is an appropriate physical usage calculation. What extra evidence would help assess current physical pressure?

### Exercise 8 — signed trend and discontinuities

Process A (instance 1) RSS is 240 MiB at t=0, 300 at t=12, 270 at t=18. At t=30 the same PID is assigned to a new instance 2 with RSS 110 MiB. Calculate the two valid interval rates and net rate over t=0–18. Should you calculate a continuous process trend from t=18–30? Explain. At the system level a cumulative swap-in counter drops from 900 to 100 following reboot; is a negative swap-in rate valid?

### Exercise 9 — platform metric dictionary

For each pair, explain which metric answers the stated question and why the other does not:

| Question | Candidate metrics |
|---|---|
| Linux process virtual extent | VmSize / VmRSS |
| Linux proportional mapped residency | Pss / Private_Dirty |
| Windows system commitment fraction | Committed x/y / Available |
| Windows process resident pageable pages | Working Set / PrivateUsage |
| macOS current pressure indication | Memory Pressure / Swap Used |
| Linux availability estimate for new apps | MemAvailable / MemFree |

Explain why Linux RSS and Windows default Memory column cannot be directly compared without defining both. Also identify the difference between CPU data cache, TLB, OS page cache, storage-device cache and application cache.

### Exercise 10 — safe diagnostic comparison

**SAMPLE A:** macOS Memory Pressure green, response stable, occupied swap 1 GiB. **SAMPLE B:** Linux host MemAvailable 6 GiB; workload group current 1.9 GiB, limit 2 GiB; workload latency deteriorates and group memory stalls rise. **SAMPLE C:** process RSS rises from 200 to 500 MiB over warmup and remains 500 MiB across four equal bounded batches, but no ownership information is supplied.

For each case write an observation, plausible interpretation, missing evidence, and one safe next evidence request. Do not recommend changing pagefile, killing processes, dropping caches, using administrator access or inducing memory pressure. Use the sample or optional live worksheet in §7.3, including metric labels, raw units and continuity checks. State which values are SAMPLE and which are CALC.

## 11. Worked solutions and verification

### Solution 1

32 MiB = 32768 KiB. `32768/4 = 8192` virtual pages. Resident = `64×4 = 256 KiB = 0.25 MiB`. Fraction = `64/8192×100 = 0.78125%`; verify `0.25/32×100` equals it. The measurement covers only one mapping. Other mappings may contribute to process RSS. Cached pages, readahead and repeated or avoided reads mean extent does not establish storage traffic.

### Solution 2

| Process | RSS MiB | PSS MiB | USS MiB |
|---|---:|---:|---:|
| A | 24 | 19 | 14 |
| B | 16 | 11 | 6 |
| Total | 40 | 30 | 20 |

Unique = `14+6+10 = 30 MiB`; duplicate = `40−30 = 10 MiB`. Each process receives `10/2 = 5 MiB` proportional attribution; PSS total equals unique, not host physical usage.

### Solution 3

0x10 has three mappers; 0x11 has two; 0x01/02/03 each have one. In B units:

| Process | RSS | PSS (exact) | USS |
|---|---:|---:|---:|
| A | 768 | 1408/3 | 256 |
| B | 512 | 1024/3 | 256 |
| C | 768 | 1408/3 | 256 |
| Total | 2048 | 1280 | 768 |

A/C each receive `256 + 256/3 + 256/2 = 1408/3 B`; B receives `256 + 256/3 = 1024/3 B`. Unique frames = five, so unique = 1280 B; duplicate = 768 B. A/B subtotal PSS = `2432/3 B`; their union `{01,02,10,11}` = 4 frames = 1024 B. Partial attribution to C accounts for the difference (`640/3 B` within those shared frames). Keep rational arithmetic exact; real counters round and use mapping-specific rules.

### Solution 4

New A PSS = `14+10/3 = 52/3 MiB`; B = `6+10/3 = 28/3 MiB`; C RSS = 10 MiB, PSS = 10/3 MiB, USS = 0. A RSS stays 24, B stays 16; A/B union = 30 MiB; complete PSS sum = `(52+28+10)/3 = 30 MiB`. A/B PSS sum is `80/3 MiB`. Sharing changes attribution without proving object release or physical reduction.

### Solution 5

Initially each RSS includes 4 KiB, each PSS = 2 KiB, each USS = 0 under assumptions. After both unmap, their RSS/PSS/USS contributions are zero; physical cached bytes remain 4 KiB. A third mapping may reuse that page if it is still valid and present. Reclaim may drop a clean page, but dirty pages may require writeback and other constraints matter. Mapping removal does not establish disk durability. Label all as MODEL, not LIVE.

### Solution 6

Free = `384/8192×100 = 4.6875%`; available = `2560/8192×100 = 31.25%`; non-free = 95.3125%; occupied swap = `(4096−3072)/4096×100 = 25%`. Modern defined used = `8192−2560 = 5632 MiB`, or 68.75%. Verify free+non-free = 100%. Availability and swap stock do not establish active paging, stalls or responsiveness. Need matched interval activity and workload evidence.

### Solution 7

Commit fraction `15/20×100 = 75%`; headroom `20−15 = 5 GiB`. Working set and private commitment overlap semantically but are not two disjoint quantities to add. 15/16 compares commitment with physical RAM, not resident bytes with usable RAM. Obtain Available, response/throughput and relevant fault or paging trends within the correct scope. Do not assume hard faults are pagefile reads.

### Solution 8

`(300−240)/12 = +5 MiB/s`; `(270−300)/6 = −5 MiB/s`. Overall `(270−240)/18 = 5/3 MiB/s` (~1.667). Weighted check: `5×12−5×6 = 30 MiB`. A different process instance invalidates the continuous t=18–30 comparison. The reboot invalidates the cumulative counter delta; no negative transfer rate should be reported.

### Solution 9

VmSize; Pss; Committed x/y; Working Set; Memory Pressure; MemAvailable. Use §5 to explain each alternative. The names and units do not establish identical semantics. The five structures store memory blocks, translations, file data in RAM, storage-controller buffers and application-managed data respectively. Their managers and inclusion in counters differ.

### Solution 10

A: nonzero swap stock and green pressure with stable response; no sufficient evidence of harmful current pressure. Missing activity timeline and specific workload/resource limits. Request same-scope graph/response samples without increasing workload. B: group arithmetic headroom 0.1 GiB (102.4 MiB if exact), host availability does not resolve group-local constraints. Stalls and latency support resource-pressure hypothesis; missing limit-event and comparable workload evidence. Request authorized aggregate group accounting or supplied event case; do not change limit. C: warmup rise followed by plateau does not prove leak; allocator retention or cache may explain it. Missing ownership/retained-object information and longer comparable workload evidence. Use repeated existing workload records or supplied case, not a stress test. For all cases keep evidence types and uncertainty; any live fields must come from actual authorized observations, otherwise UNKNOWN.

## 12. Mastery assessment and remediation

### 12.1 Mandatory mastery gate

Complete the required examples and exercises without looking at solutions, using a calculator only for arithmetic. The following are core competencies, each scored 0 (not demonstrated), 1 (partial/assisted), 2 (independently correct with reasoning). No average compensates for a missing core skill.

| Competency | Observable evidence required for score 2 |
|---|---|
| M01 — Accounting | Correct two- and three-process RSS/PSS/USS, unique union, duplication and subset case; intermediate steps and units. |
| M02 — Trends and capacity | Correct free/available/non-free, swap occupancy and commit fractions; signed interval rates; reject discontinuity. |
| M03 — Metric dictionary | At least the six required platform metrics in Exercise 9 accurately defined, with one limitation each; no unsupported equivalences. |
| M04 — Cache mechanism | Redraw page-cache workflow; distinguish hardware data cache and TLB, OS page cache, storage-device and application caches; explain dirty/clean and unmapped cache. |
| M05 — Scope and reasoning | Explain host/group/process distinction, why high utilization and one snapshot do not prove leak or pressure, and what evidence is missing. |
| M06 — Evidence and safety | Complete SAMPLE or safe LIVE worksheet, with correct labels, units, time and limitations; no prohibited activity or sensitive data. |

### 12.2 Fresh independent retest (different fixture)

Attempt after studying and correcting mistakes. Do not use the worked solution values as your answer.

- **R1:** A, B, C share 12 MiB resident pages; A/B/C private resident bytes 4/8/10 MiB. All counted once per process; calculate RSS/PSS/USS for each, unique group total and summed RSS duplication. Then report A+B PSS subtotal and their union.
- **R2:** Linux-like total 6144 MiB, free 192, available 1536, swap configured 2048, occupied 768 MiB. Calculate four fractions (free, non-free, available, swap occupied). Does occupancy prove current activity? Separately a Windows system charge 10 GiB, limit 16 GiB; calculate fraction and headroom, identify correct denominator.
- **R3:** RSS 96, 144, 132 MiB at t=0, 8, 20 s, same identity and metric. Compute both rates and overall rate. A restart at t=22 yields 40 MiB; reject a continuous identity comparison. Identify the missing evidence for leak diagnosis.
- **R4:** Define VmSize, Pss, Windows Working Set, Windows Committed, macOS Memory Pressure and Linux MemAvailable. Draw cached-file access and explain why the cached page can stay after unmapping and why a hard fault need not be a pagefile read. Explain how an unavailable metric is recorded.
- **R5:** Host MemAvailable 3 GiB; group limit 1024 MiB, current 960 MiB. Compute arithmetic headroom, explain why it is not an allocation guarantee. Complete a SAMPLE worksheet using one of the scenarios above, noting raw units, time/interval if supplied, scope, inference limitations and safe next evidence. Do not fabricate missing fields.

**Retest key (check only after solving):**

R1: RSS 16/20/22 MiB, PSS 8/12/14 MiB, USS 4/8/10 MiB; sum RSS 58, unique 34, duplication 24, sum PSS 34. A+B PSS sum 20 MiB, union `4+8+12 = 24 MiB`; C receives remaining 4 MiB of shared attribution. R2: 3.125%, 96.875%, 25%, 37.5%; swap occupancy not activity. Windows 62.5%, headroom 6 GiB. R3: `+48/8 = +6`, `−12/12 = −1`, `+36/20 = +1.8 MiB/s`; same instance ends at restart; need retained-object/ownership evidence and comparable repeated workload. R4: use exact definitions in §5 and mechanism in §4, clearly identify optional unavailable fields UNKNOWN; no equation between hard faults and swap. R5: 64 MiB arithmetic headroom; other tasks, policy, reclaim and accounting may matter. Host and group scope separate. Correct worksheet uses only given sample data and identifies unknown time/metrics if not supplied.

### 12.3 Learning-note and remediation requirements

In `learning-notes.md`, complete the Lesson 09 record with an own-word explanation, an annotated diagram or formula, a hand-worked example, assumptions and units, an independent check, evidence type, applicable source ID and section from the roadmap reference register, a boundary case, downstream use, and a question to resolve. Record date, study time, actual mastery score, mistake and independent retest result. Use spaced recall the next day and one week later; do not mark a future review complete in advance. Suggested roadmap source groups for your register: R07, R11, R14–R18, as appropriate. Record only sources actually consulted and mark inaccessible/partial sources accordingly.

If any core skill scores 0 or 1, revisit the relevant section, explain the distinction aloud without notes, redo a fresh example with new inputs and verify by a second method. If the failure involves privacy or safety, cease live observation, correct the evidence and use the supplied route before reassessment. No learner completion may be inferred from the presence of the file or answer key.

## 13. Summary and downstream handoff

A memory metric is a scoped, defined observation, not a universal measure of application memory. Virtual extent describes mapped address ranges; RSS describes counted physical residency; PSS apportions shared residency; conceptual USS identifies unique residency. Commitment measures backing obligations under applicable OS policy. Free and available are different concepts. Cache can be beneficial while occupying RAM and may outlive a process mapping. Swap stock is not transfer activity. These measurements are related, not generally additive.

Carry forward a verified sharing ledger, the platform metric dictionary, the page-cache diagram, a signed trend calculation and a scope-aware diagnostic worksheet. Lesson 10 extends sharing accounting to copy-on-write: how private-write semantics change unique resident pages while RSS can remain stable. Lesson 11 builds on memory pressure and metric evidence to classify allocation failures and OOM safely. The guided/independent lab and assessed project use these same distinctions. Do not advance until the current gate is independently met and the next lesson is explicitly scheduled.
