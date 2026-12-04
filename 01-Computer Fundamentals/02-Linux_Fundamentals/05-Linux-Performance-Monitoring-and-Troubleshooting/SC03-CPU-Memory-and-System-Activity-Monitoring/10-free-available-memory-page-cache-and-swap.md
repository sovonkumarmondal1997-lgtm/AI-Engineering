# Linux Memory Monitoring: `free`, Available Memory, Page Cache and Swap

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Scheduled file:** 10/66 — theoretical lesson with guided practical work  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld (see separate review).

## 1. Purpose, prerequisites and learning outcomes

A Linux machine can report very little unused RAM while performing well. Conversely, a machine can report plenty of available memory while an application inside a restricted cgroup fails. This lesson teaches you to distinguish those situations before choosing a remedy. You will read system memory figures, understand how Linux uses RAM to avoid repeated storage access, distinguish occupied swap from ongoing swapping, and select evidence that supports or rejects a memory-pressure hypothesis.

This is the operational continuation of the computer memory architecture and operating-system virtual memory modules, not a replacement for their mechanisms. It extends [Lesson 09](09-proc-cpuinfo-meminfo-and-process-status.md) and prepares Lesson 11 (`vmstat`), Lesson 24 (cgroups), Lesson 25 (PSI), Lesson 35 (memory incidents), Lab 01 and the monitoring toolkit. No Python, ML framework, GPU or cloud subscription is required.

### 1.1 Entry check

Before starting, explain these concepts without looking at the solutions:

- Physical versus virtual addresses, page and page table, and why an address range does not necessarily occupy RAM.
- Page faults, processes and resident pages; distinction between `VmSize`, `VmRSS` and a system-wide memory total.
- Binary and decimal units, percentages, gauges versus interval rates, and timestamped measurement.
- A filesystem read, a write, a file descriptor and the difference between RAM and persistent storage.
- Authorized non-root lab operation, command exit status, process ownership and cleanup.

If any item is unclear, revisit the appropriate Stage 0 module (`05-Memory-Architecture-and-Hierarchy/`, `09-Operating-System-Memory-Management/`, `06-Storage-Devices-and-Data-Persistence/`, `10-Filesystems-Files-and-Data-Formats/`), Linux Module 02 or the previous lessons. Reuse [resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [measurement methodology](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [process monitoring](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) and [procfs](09-proc-cpuinfo-meminfo-and-process-status.md). Prior design completion is not proof of your mastery or lab admission.

### 1.2 Measurable outcomes

By the end, you should be able to:

1. Explain the relationships among physical memory, virtual address space, anonymous memory, file-backed memory, kernel memory and swap.
2. Interpret every ordinary `free` column and relate it to the relevant `/proc/meminfo` fields, using the installed utility's definitions.
3. Compute memory and swap occupancy, available fraction and unavailable estimates without double-counting overlapping categories.
4. Explain cache hits, clean and dirty pages, writeback, reclaim and why a low free-memory figure is not necessarily a fault.
5. Distinguish swap occupancy, swap-in/out rates, pressure stall time and application progress.
6. Identify system/guest versus process versus cgroup memory scope and state unknown limits explicitly.
7. Collect bounded observations, reconcile stable fields, recognize measurement uncertainty and defend an evidence-based diagnostic decision.

**Evidence policy:** `DOCUMENTED` is behavior supported by technical references; `ILLUSTRATIVE` and `SIMULATED` are invented teaching data; `CALCULATED` means arithmetic from stated inputs; `OBSERVED` requires actual execution, timestamp, scope and exit status; `HYPOTHESIS` is a proposed explanation; `VERIFIED FINDING` requires corroboration and a discriminating check. Unavailable or untested evidence is `PENDING/BLOCKED`, not zero. All printed examples in this lesson are illustrative unless explicitly labeled otherwise. Author-side verification belongs in the separate review report.

## 2. Physical and virtual memory: the operational model

### 2.1 Why Linux accounts for memory

RAM holds data and instructions that can be accessed by CPUs. Storage retains files beyond the lifetime of a process and generally has different latency and bandwidth. Linux manages physical pages and exposes virtual address spaces to processes. Virtual addresses are translated by the processor and operating system using page tables. A virtual region can be reserved, mapped to a file, shared, or backed by anonymous pages; pages can become resident only when touched. A mapped address does not necessarily have a physical page assigned at that instant.

```text
Process A: virtual addresses         Process B: virtual addresses
     |          |                         |           |
     +----------+------ page tables ------+-----------+
                         |
              +----------v--------------------------+
              | Physical RAM managed by Linux       |
              | anonymous | file-backed | kernel    |
              |   pages   | cached pages| objects   |
              +----+-------------+------------------+
                   |             |
           swap backing      persistent files
            (if enabled)     (where applicable)
```

This is a simplified resource map, not a partition of `/proc/meminfo`. [R7] Shared mappings can refer to the same page; tmpfs/shmem and swap cache make the accounting more nuanced. Kernel allocations also consume memory. A workload's demand changes with concurrency, input, cache behavior, allocation strategy and execution phase.

| Concept | Operational meaning | Typical evidence |
|---|---|---|
| Usable physical RAM | System-visible capacity after certain reservations | `MemTotal` |
| Virtual address space | Regions mapped/reserved in one process | `VmSize`, VIRT |
| Resident memory | Pages presently resident and mapped by a process, including shared pages | `VmRSS`, RES |
| Anonymous memory | Memory not backed by an ordinary file, such as much heap/stack memory | `AnonPages`, `RssAnon` (different scopes) |
| File-backed pages | Cached file content, including pages mapped by programs | `Cached`, `RssFile` (not identical scope) |
| Kernel allocations | Page tables, stacks, slab and other kernel data | `PageTables`, `KernelStack`, `Slab` |
| Swap | Backing space for eligible pages outside ordinary RAM residency | `SwapTotal`, `SwapFree`, interval `si/so` |

### 2.2 Process memory is not application-exclusive RAM

A process with 4 GiB virtual size and 300 MiB RSS is not necessarily consuming 4 GiB physical RAM. RSS counts mappings, including shared file pages. If two processes each map the same 100 MiB of resident file pages and have 50 MiB of private resident pages each, both RSS values are 150 MiB. Summing their RSS gives 300 MiB, while those particular pages occupy 200 MiB physical RAM (100 shared + 50 + 50). This simplified example excludes kernel costs and other mappings. PSS, where available and authorized, divides shared pages among mappings; deeper process mapping inspection is not required here. Neither RSS nor PSS equals a workload's complete cgroup charge.

Do not infer swapped bytes by subtracting RSS from virtual size. A virtual mapping may never have been faulted in, may be file-backed, or may have other backing. Host RAM and accelerator VRAM are different accounting domains; GPU memory allocation can fail even with substantial host `MemAvailable`.

## 3. Reading `free` correctly

### 3.1 What the utility does

`free` is normally supplied by procps/procps-ng. It reads memory-accounting data exposed through `/proc/meminfo` and formats the result. It does not measure memory bandwidth, per-process memory, page-fault latency or performance directly. It does not free memory. It is typically usable without elevated privileges; a container may expose a modified or incomplete view. [R1, R2]

Syntax: `free [option ...]`. Run only the read-only options below in an admitted environment.

| Option | Purpose | Notes |
|---|---|---|
| `-h` | Human-readable quantities | May round or choose different units per column; not suitable for exact calculations |
| `-b` | Bytes | Prefer for reconciliation and machine-readable arithmetic |
| `-k` | KiB | Conventional default for procps; verify local version |
| `-m` | MiB | Binary scale; display may round/truncate |
| `-g` | GiB | Large unit, can hide small changes |
| `--si` | Decimal scaling | Read local help; do not assume every implementation supports it |
| `-w` | Separate buffers and cache | Useful to inspect overlap; verify installed option |
| `-s 1 -c 3` | Three reports with about one-second delay | Both delay and count required for a bounded run; this lesson uses manual snapshots instead |
| `-V` | Version information | Capture installed implementation, not just the command name |

A successful status means the command ran, not that a particular memory interpretation is correct. An unknown option or unavailable `/proc` can fail; record actual status and stop rather than guessing syntax or installing packages. Use `command -v free` and local `man free`/`free --help` when necessary. Never rely on column positions from an unrelated version or localized output; prefer labeled fields for scripts.

### 3.2 Column-by-column interpretation

**ILLUSTRATIVE** modern `free -m` style output; values are intentionally simple:

```text
               total   used   free   shared   buff/cache   available
Mem:            8192   5120    512      128         2944        3072
Swap:           2048   1024   1024
```

| Column | RAM row meaning | Swap row meaning / caveat |
|---|---|---|
| total | `MemTotal` | `SwapTotal` |
| used | In current procps documentation, total minus available | Total swap minus unused swap; not current I/O |
| free | `MemFree`: currently unused RAM | `SwapFree`: unoccupied swap capacity |
| shared | Mostly tmpfs/shmem memory (`Shmem`) | Not applicable in ordinary output |
| buff/cache | Buffer accounting plus cached file/shmem pages and reclaimable slab in modern procps | Not a second independent pool of free memory |
| available | `MemAvailable` or version-specific fallback estimate | Not a swap capacity column |

Modern procps documentation defines RAM `used = total − available`. Older versions may define used by subtracting free and buffer/cache quantities, and BusyBox or other implementations may expose different columns. Always check the installed help/manual and reconcile actual output before interpreting. The current manual describes emulation of `MemAvailable` on certain older kernels; do not fabricate missing values in your own parser. [R1]

Under the modern definition, `used + available = total` (before rounding). `used + free + buff/cache` is **not** required to equal total. `shared` overlaps other accounting fields. None of these columns alone is equivalent to the sum of unique application allocations.

### 3.3 Exact units and percentages

For the relevant memory-size fields in Linux `/proc/meminfo`, the historical label `kB` conventionally denotes 1024 bytes. Do not apply that convention to arbitrary files or counters. Cgroup v2 memory sizes are bytes; counts of pages and PSI times have their own units.

| Quantity | Bytes |
|---|---:|
| 1 kB (decimal SI) | 1,000 |
| 1 KiB | 1,024 |
| 1 MB | 1,000,000 |
| 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 |
| 1 GiB | 1,073,741,824 |

Example: `MemAvailable: 3145728 kB` means 3,145,728 KiB = 3,221,225,472 bytes = 3072 MiB = 3 GiB. Do not multiply by 1000. Use unrounded byte values in a report, and apply rounding only for presentation.

## 4. Free memory versus available memory

`MemFree` is the unused portion in the reported system view. `MemAvailable` estimates memory that can be made available to new work without swapping. The Linux kernel estimator considers currently free pages, reclaimable file-cache pages and reclaimable kernel objects, while accounting for reserves/watermarks and the fact that not every cached page or object can be reclaimed immediately. It is an estimate, not a promise of a successful allocation. It can even be smaller than `MemFree` in a particular observation. [R2]

```text
Unused pages --------------------------+
                                       |
Some reclaimable file/cache resources -+--> estimation logic --> MemAvailable
                                       |
Reserves and non-reclaimable portions -+    (not an exact addition of columns)
```

A computer with unused RAM can productively cache file content rather than leave all of that capacity idle. Conversely, a small free count with a small available estimate and rising stall time deserves investigation. There is no universal percentage at which all systems become unhealthy. Workload criticality, peaks, latency, reservations, cgroup limits and historical context determine the decision.

### Worked example A — use the illustrative `free -m` output

1. Total usable RAM = 8192 MiB = 8 GiB.
2. Free fraction = 512 / 8192 × 100 = **6.25%**.
3. Available fraction = 3072 / 8192 × 100 = **37.5%**.
4. Unavailable estimate = 8192 − 3072 = 5120 MiB = **5 GiB**, or **62.5%**.
5. The difference between available and free = 2560 MiB = 2.5 GiB. It is a difference between an estimate and a gauge, not a precise cache-release budget.
6. For the modern definition used + available = 5120 + 3072 = 8192 MiB. Adding used + free + buff/cache gives 8576 MiB, not 8192. That is not an accounting error: the definitions overlap.

**Conclusion:** 6.25% free is not sufficient evidence for memory pressure. Check swap rates, pressure metrics, workload progress and the relevant resource scope. Do not try to allocate 3 GiB merely because this estimate is 3 GiB.

## 5. Page cache, buffers and kernel memory

### 5.1 Why caching exists

Suppose an ETL job reads a dataset through ordinary buffered I/O. On a cache miss, the filesystem must obtain the relevant file data (often from storage, possibly through other layers). Linux can retain those pages in RAM. A later read of the same content may be satisfied from the cache without repeating physical storage access. The application still performs work (system calls, copying, parsing, compute), so a cache hit does not imply zero latency. Direct I/O, different filesystems and remote storage can change this path.

```text
Buffered read request
        |
        v
     Page cache ---- hit ----> deliver file bytes to caller
        |
       miss
        v
  filesystem / storage path ----> populate cache ----> deliver bytes
```

The first run of a benchmark may differ from later ones due to warming, readahead, application initialization, allocator and storage caches. Do not attribute a faster repeated read to the Linux page cache without corroborating evidence. Do not intentionally clear the system cache to obtain a cold benchmark here. Label the cache state unknown if you cannot verify it.

### 5.2 Dirty pages and writeback

A buffered write can modify cached data before the storage operation completes. A changed page awaiting writeback is dirty. Background writeback or synchronous operations may move data to the underlying storage. Dirty pages are not simply disposable because doing so could lose data. Completion of a buffered write is not by itself a durability guarantee; application and filesystem durability contracts matter (reuse Stage 0 storage and filesystem lessons). Clean file pages can often be discarded and re-read if needed, but the re-read costs time and I/O. [R2, R6]

### 5.3 Field reference

The following `/proc/meminfo` fields are gauges at observation time. Availability varies by kernel configuration and platform. See [R2, R8].

| Field | Meaning and interpretation |
|---|---|
| `MemTotal` / `MemFree` / `MemAvailable` | Usable capacity, unused pages and estimated headroom; distinct definitions |
| `Buffers` | Kernel buffer accounting associated with block/device operations; not all kernel memory |
| `Cached` | File page-cache accounting also including tmpfs/shmem, excluding swap cache |
| `Shmem` | Shared-memory/tmpfs accounting; overlaps cache-related memory |
| `SReclaimable` | Portion of slab accounting that may be reclaimed |
| `SUnreclaim` | Portion of slab accounting not reclaimable through the normal slab reclaim mechanism |
| `Slab` | Kernel object caches; includes the reclaimable and unreclaimable portions |
| `KReclaimable` | Reclaimable kernel allocations including reclaimable slab and other eligible allocations, when exposed |
| `Dirty` / `Writeback` | Memory awaiting writeback / being written back; not I/O throughput |
| `Active` / `Inactive` | Activity/reclaim-list accounting; not direct application importance or exact recency |
| `AnonPages` | Anonymous pages mapped into user page tables |
| `PageTables` / `KernelStack` | Selected kernel costs; not a complete kernel-memory total |
| `Unevictable` / `Mlocked` | Pages not normally reclaimable / locked memory; overlapping concepts |
| `SwapCached` | Resident pages with valid swap backing, avoiding some repeat swap-out work |
| `SwapTotal` / `SwapFree` | Swap capacity and unused swap capacity |

Modern `free` commonly combines `Buffers + Cached + SReclaimable` into `buff/cache`. `KReclaimable` already includes `SReclaimable`; `Slab` includes both slab components; `Shmem` overlaps `Cached`. Do not add all these fields. Older versions may compute cache or used differently. [R1, R2]

### Worked example B — reconcile a supplied snapshot

**SIMULATED** values, all in KiB (the procfs label is `kB`):

| Field | Value |
|---|---:|
| MemTotal | 8388608 |
| MemFree | 524288 |
| MemAvailable | 3145728 |
| Buffers | 65536 |
| Cached | 2686976 |
| SReclaimable | 262144 |
| SUnreclaim | 131072 |
| Slab | 393216 |
| Shmem | 131072 |
| Dirty | 16384 |
| Writeback | 4096 |
| SwapTotal | 2097152 |
| SwapFree | 1048576 |

- `Buffers + Cached + SReclaimable` = 3,014,656 KiB = 2944 MiB = **2.875 GiB** (matches the illustrative `free` table).
- `Slab` = 262,144 + 131,072 = 393,216 KiB = **384 MiB**.
- `Dirty` = 16 MiB; `Writeback` = 4 MiB. These are sizes, not 16 MiB/s or 4 MiB/s.
- `Shmem` = 128 MiB. Do not add it again to the cache total.

The simplified fixture reconciles selected definitions; it is not a complete partition of RAM or a claim that all other memory fields equal zero.

## 6. Memory reclaim and its performance cost

When Linux needs more usable pages, the kernel can reclaim eligible memory. It may evict clean file-backed pages, write dirty pages back as appropriate, reclaim eligible kernel objects, or move eligible anonymous/shmem pages to swap when configured. Background reclaim (often associated with `kswapd`) and reclaim in an allocating task's path can have different impacts. Real reclaim decisions depend on kernel version, memory zones, cgroup protections, working-set behavior and other factors. This lesson is an operational model rather than a scheduler/reclaim-algorithm implementation course. [R7]

```text
Allocation request
   |
   +-- sufficient eligible pages? -- yes --> allocate
   |
   no
   v
Reclaim / writeback / eligible swapping (as applicable)
   |
   +-- enough eligible pages? ---- yes --> allocate (possibly delayed)
   |
   no
   v
Allocation may stall, fail, or invoke OOM handling depending on context
```

Reclaim is not free: discarding hot file pages can lead to refaults, writeback can consume I/O, and swapping may add substantial delay. A healthy system may reclaim memory intermittently without a performance incident. Persistent pressure becomes important when it disrupts workload progress. Lesson 35 investigates the different failure paths; do not deliberately reproduce them.

**Prohibited:** do not write to `drop_caches`, change swappiness, run `swapoff`/`swapon`, alter memory limits, force allocation failure, or deliberately fill memory to make a graph look different. The kernel already reclaims caches as appropriate, and discarding useful cached content can harm performance. [R6] For an actual capacity incident, preserve scoped evidence and escalate rather than modifying system settings.

## 7. Swap capacity, swap occupancy and activity

### 7.1 What swap is (and is not)

Swap provides backing for eligible memory pages when the kernel chooses to reclaim physical memory. It may use a swap partition, swap file, or a compressed RAM-backed device such as zram; zswap can cache compressed swapped pages in RAM. Do not assume swap always means spinning-disk I/O or that every page can be swapped. [R9, R10] Swapping can let inactive data leave RAM, but it does not turn swap capacity into equivalent RAM performance. File-backed clean pages can often be discarded instead of swapped.

A page can remain in swap after a previous period of pressure, even when the system is now quiet. Occupancy is a state; traffic is activity. These quantities are distinct.

| Metric | Unit | Type | Scope and meaning |
|---|---|---|---|
| `SwapTotal` | KiB in meminfo | Gauge | Capacity reported by system view |
| `SwapFree` | KiB | Gauge | Unoccupied capacity |
| `SwapTotal − SwapFree` | KiB | Derived gauge | Occupancy, not swapped-out bytes per second |
| `vmstat swpd` | configured memory units | Gauge | Swap used |
| `vmstat si`, `so` | configured units/s | Interval rates after first row | Swap-in and swap-out activity, not necessarily physical device throughput |
| Memory PSI | % stall-time trend or cumulative µs | Trend/counter | Resource scarcity impact on tasks, not RAM occupancy |

The procps `vmstat -S K 1 3` command requests KiB units, one-second spacing and three reports. Process and memory columns are snapshots. The first report's rate/CPU averages generally reflect activity since boot; the two subsequent rows describe intervals. The `-S` option affects memory and swap fields, not `bi` and `bo`. Check your version's header and documentation. Lesson 11 covers the other columns in depth. [R3]

### Worked example C — occupancy versus flow

A machine has 2048 MiB total swap and 1024 MiB free swap.

- Occupied swap = 2048 − 1024 = **1024 MiB (1 GiB)**.
- Occupancy = 1024 / 2048 × 100 = **50%**.
- If the two latest interval rows show `si=0`, `so=0`, no swap traffic is displayed at that resolution and scope. This does not prove there was no swapping before the sample or no memory pressure.

A separate **SIMULATED** two-second interval has average `si=4096 KiB/s` and `so=8192 KiB/s`. Estimated inbound swap volume = 8192 KiB = **8 MiB**; outbound = 16384 KiB = **16 MiB**. Do not infer net occupancy from subtraction alone: retained backing, freeing slots, measurement boundaries and accounting details can differ. The volume estimate is only for the specified rate interval.

If `SwapTotal=0`, `SwapFree=0`, used swap is zero in that view, but occupancy percentage is **not applicable** (division by zero). Do not treat this as proof of safety. Missing fields, inaccessible interfaces and actual zeros must be recorded differently.

### 7.2 Thrashing and OOM awareness

Swap thrashing means sustained costly page movement/reclaim with loss of useful progress. One nonzero swap-out interval does not establish thrashing. Look for repeated paging, memory stalls, latency increase and reduced throughput, with consistent scope. High major fault counts alone can be file-cache misses rather than swap reads. A workload can encounter memory allocation failure without swap activity (e.g., no swap configured, resource limits or GPU memory limits). OOM handling, allocator failure and leak analysis are deferred to Lesson 35. Never force an OOM in this lesson.

## 8. Memory pressure, workload health and diagnostic reasoning

Low `MemAvailable` may suggest constrained headroom, not prove that tasks are stalled. PSI provides scarcity-related stall-time information where supported. At system or mapped cgroup scope, memory `some` reflects time when at least one task is stalled on memory; `full` reflects simultaneous stalls of all non-idle tasks in that scope. `avg10`, `avg60`, `avg300` are recent trends; `total` is cumulative microseconds. A missing PSI file is unavailable, not zero. [R5] Read only if already accessible; detailed interpretation and interval calculations follow in Lesson 25.

### 8.1 A practical evidence chain

```text
Symptom: workload slowed, failed or latency increased
    |
    v
Confirm workload scope, timeframe, and baseline
    |
    v
free + selected meminfo fields (capacity, available, cache, swap)
    |
    v
vmstat interval rates + PSI if supported (activity, stalls)
    |
    v
Owned task RSS / known cgroup limits + progress + authorized logs
    |
    v
Compare alternatives, validate safely, escalate with evidence
```

Do not start with a hard-coded threshold. Use prior baselines, application requirements, task progress and repeatable measurements. The system might be CPU-bound, I/O-bound, waiting on a remote dependency, or cgroup-limited; a memory graph might only be correlated with the symptom. Corroborating evidence and a controlled, safe comparison are required for a finding.

### Worked example D — distinguish three conditions

**SIMULATED**, same system view and comparable workload; no actual incident was induced:

| State | Available (GiB) | Swap occupied (GiB) | si/so (KiB/s) | Memory PSI some avg10 | Progress |
|---|---:|---:|---|---:|---|
| A | 3.0 | 1.0 | 0 / 0 | 0.0% | 100 records/s |
| B | 0.4 | 1.2 | 4096 / 8192 | 18.0% | 40 records/s |
| C | 3.0 | 1.2 | 0 / 0 | unavailable | 100 records/s |

B's throughput reduction relative to A is `(100 − 40) / 100 × 100 = 60%`. The observed pattern in this fictional dataset supports a memory-pressure hypothesis. Other explanations (storage contention, different inputs or cgroup constraints) remain possible. C has high swap occupancy relative to A but no displayed traffic and restored progress; do not label it thrashing. Because PSI is missing in C, no PSI conclusion is justified. There is no claim of actual root cause or universal alert threshold.

## 9. System memory versus cgroup memory

A virtual machine reports its guest memory view; a container may read host-like accounting, a filtered view, or a runtime-provided view. Neither is automatically equal to the memory budget of a particular process or cgroup. Reuse Lesson 08's scope distinctions. Cgroup v2 charges applicable anonymous memory, file cache and kernel resources to a group hierarchy; it is not a sum of process RSS. [R4]

| Interface (cgroup v2) | Meaning | Limitation |
|---|---|---|
| `memory.current` | Current charged memory of group and descendants, bytes | Not process RSS or guaranteed physical RAM availability |
| `memory.max` | Hard memory limit, bytes or `max` | Ancestor restrictions still matter; allocation/reclaim behavior is contextual |
| `memory.high` | Threshold above which reclaim/throttling can occur | Not identical to hard OOM limit |
| `memory.events` | Event counters such as high/max/oom/oom_kill | Deltas and scope matter; a counter alone is not a root cause |
| `memory.swap.current` | Charged swap usage | Separate from RAM accounting |
| `memory.swap.max` | Swap limit, bytes or `max` | Not system swap capacity |

These names are for v2; cgroup v1 differs. Do not assume the root mount represents your workload. Mapping process membership, namespace, mount root and all visible ancestor limits is taught in Lesson 24. In this lesson, use only a supplied, previously verified mapping or mark actual cgroup entitlement unknown. Do not write any of these files.

### Worked example E — apparently healthy host, constrained workload

**SIMULATED:** System available = 6 GiB. A known cgroup has `memory.max=1073741824` B (1 GiB) and `memory.current=943718400` B (900 MiB).

- Arithmetic gap = 1,073,741,824 − 943,718,400 = **130,023,424 B = 124 MiB**.
- Occupied fraction of the stated limit = 900/1024 × 100 ≈ **87.89%**.

The gap is not a promised allocation budget: reclaimable charges, concurrent growth, hierarchical limits and other conditions matter. A group at its limit can experience pressure or failure despite available system memory. Do not change the limit or buy more RAM based on this one calculation. Confirm the actual group mapping, events, application behavior and owner constraints first.

## 10. Laboratory admission and evidence contract

Read-only monitoring is not permission to inspect an arbitrary machine. Use the admitted Stage 1 private Linux VM or an explicitly authorized isolated lab with a normal user, resource headroom and a private shell. The following exercises do not require package installation, elevated privilege, hardware changes, paid services or synthetic memory pressure. The waiting task is a proxy for repeated observations, not a benchmark or a memory-intensive workload.

Before running any commands, confirm:

- Owner authorization, private session, safe resource envelope and no critical workload at risk. Stop on unexpected pressure, errors, denied access, missing essential tools or uncertain scope.
- Non-root execution (`id -u` is nonzero); approved `bash`, procps `free`/`vmstat`, `awk`, `date`, `timeout`, `sleep` and `id` are present. Use local help if version flags differ.
- Capture only aggregate memory fields; do not inspect other users' processes, environment, maps, identifiers or logs. No global changes, sudo, memory stress, cache dropping, swap configuration, sysctls or cgroup writes.
- The `LAB_ADMITTED` variable below is an explicit assertion after manual authorization, not a mechanism granting access. If authorization is absent, do the supplied simulated exercises instead. If a command fails, record status and stop safely. Use an ordinary private Bash shell; no broad signal delivery. Keep evidence private.
- Record UTC timestamps, kernel/utility versions (redact private data), units, scope, exact command, statuses and whether a metric is observed/missing/estimated. Never mix simulated and observed evidence. One collector group at a time, bounded intervals; no repeated runs to manufacture a desired outcome.

## 11. Guided practical A — reconcile `free` and meminfo

### Objective

Inspect the same system view with two interfaces, calculate available and swap fractions, and distinguish changing gauges from stable capacity. This is not a guarantee of exact equality across separate reads. The script prints selected aggregate values without creating files or changing system state. Run from a dedicated ordinary-user shell **only after manual admission**; save the block as a local private script, then invoke `LAB_ADMITTED=YES bash ./memory-inventory.sh` if all checks are satisfied. Do not use sudo. If your local `free` implementation lacks an option, stop and use documented alternatives or simulated data.

```bash
#!/usr/bin/env bash
# memory-inventory.sh — run in admitted private lab only
set -u
export LC_ALL=C
if [[ $(id -u) == 0 || ${LAB_ADMITTED:-NO} != YES ]]; then
  printf 'REFUSED: non-root, manually admitted lab required\n' >&2
  exit 1
fi
for tool in date free awk; do
  command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 2; }
done
printf 'UTC start: '; date -u +%FT%TZ || exit 3
free -V || exit 3
printf '\nHuman-readable snapshot:\n'; free -h || exit 3
printf '\nByte snapshot:\n'; free -b || exit 3
printf '\nSelected procfs snapshot and calculated ratios:\n'
awk '
BEGIN {
  n=split("MemTotal MemFree MemAvailable Buffers Cached SReclaimable Slab Shmem Dirty Writeback SwapTotal SwapFree SwapCached", keys, " ")
  for(i=1;i<=n;i++) wanted[keys[i]]=1
}
{
  key=$1; sub(/:$/, "", key)
  if(key in wanted) {
    seen[key]++
    if(NF==3 && $2 ~ /^[0-9]+$/ && $3=="kB") {
      v[key]=$2+0; valid[key]=1
    } else valid[key]=0
  }
}
END {
  for(i=1;i<=n;i++) {
    k=keys[i]
    if(!(k in seen)) printf "%s: MISSING\n", k
    else if(seen[k]!=1 || !valid[k]) printf "%s: INVALID\n", k
    else printf "%s: %.0f KiB\n", k, v[k]
  }
  t="MemTotal"; a="MemAvailable"; f="MemFree"; st="SwapTotal"; sf="SwapFree"
  if(seen[t]==1 && valid[t] && v[t]>0) {
    if(seen[a]==1 && valid[a] && v[a]<=v[t]) {
      printf "Available: %.2f%%; estimated unavailable: %.0f KiB\n", 100*v[a]/v[t], v[t]-v[a]
    } else print "Available fraction: UNAVAILABLE/INVALID"
    if(seen[f]==1 && valid[f] && v[f]<=v[t]) printf "Free: %.2f%%\n",100*v[f]/v[t]
    else print "Free fraction: UNAVAILABLE/INVALID"
  } else print "RAM ratios: UNAVAILABLE/INVALID"
  if(seen[st]==1 && valid[st] && seen[sf]==1 && valid[sf] && v[sf]<=v[st]) {
    printf "Swap occupied: %.0f KiB\n",v[st]-v[sf]
    if(v[st]>0) printf "Swap occupancy: %.2f%%\n",100*(v[st]-v[sf])/v[st]
    else print "Swap occupancy: NOT APPLICABLE (zero capacity)"
  } else print "Swap: UNAVAILABLE/INVALID"
}' /proc/meminfo || exit 3
printf 'UTC end: '; date -u +%FT%TZ || exit 3
```

### Interpretation and independent verification

The AWK program selects exact field names, rejects duplicates, checks the expected size unit and numeric format, and preserves missing values. It deliberately does not emulate `MemAvailable`. A status of zero from the script does not imply every metric was present; inspect all status labels. Numeric calculations use ordinary AWK precision, suitable for these teaching-scale inputs; do not use this as an arbitrary precision production telemetry parser. The `LC_ALL=C` setting is limited to the script process.

1. Record `free` version, timestamps and scope. Convert the selected `MemTotal` from KiB to bytes and compare to `free -b` total. A stable capacity should generally reconcile; otherwise check scope, units, version and hotplug.
2. Compute available fraction and free fraction by hand from the same meminfo snapshot, and compare the script's displayed rounding. Do not compare different timestamps as if atomic.
3. Calculate swap occupancy only if capacity is positive. Record zero capacity as not applicable, not 0% pressure.
4. Check whether the installed implementation's `used` matches total minus available *within the same `free` byte snapshot*. A difference requires version/definition investigation, not editing the data.
5. Explain the overlap of `shared`, `buff/cache` and other memory fields. If `MemAvailable` is below `MemFree`, do not reject that observation solely for that ordering.

**Acceptance:** authorization and statuses recorded, correct units and denominators, stable fields reconciled or discrepancies explained, missing values preserved, no changes to the system. If blocked, use worked examples A–C and mark live exercise pending. Do not invent actual values.

## 12. Guided practical B — repeated memory observations and swap activity

### Objective

Take observations before and after an owned finite waiting task, then distinguish the first `vmstat` row from interval rows. The task does not intentionally load memory. This exercise demonstrates measurement procedure and scope, not cache warming, memory-pressure generation or real application performance.

After the same admission checks, save this block privately and invoke `LAB_ADMITTED=YES bash ./memory-intervals.sh`. The only child workload is a short `sleep` that finishes naturally. The `timeout` applies only to the bounded collector started by this script. No signal is manually sent to the child. Do not run the script in a shared production environment.

```bash
#!/usr/bin/env bash
# memory-intervals.sh — run in admitted private lab only
set -u
export LC_ALL=C
if [[ $(id -u) == 0 || ${LAB_ADMITTED:-NO} != YES ]]; then
  printf 'REFUSED: non-root, manually admitted lab required\n' >&2
  exit 1
fi
for tool in date free vmstat timeout sleep; do
  command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 2; }
done
printf 'UTC before: '; date -u +%FT%TZ || exit 3
vmstat -V || exit 3
free -b || exit 3
sleep 4 &
child=$!
# Three rows, normally initial average plus two one-second intervals.
# If collector errors or times out, still wait for the finite owned child.
timeout 5s vmstat -S K 1 3
collector_rc=$?
wait "$child"
child_rc=$?
printf 'collector_status=%s child_wait_status=%s\n' "$collector_rc" "$child_rc"
if (( collector_rc != 0 || child_rc != 0 )); then
  printf 'STOP: collector or child did not complete normally\n' >&2
  exit 4
fi
printf 'UTC after: '; date -u +%FT%TZ || exit 3
free -b || exit 3
# Optional single aggregate PSI read; no writes or privilege changes.
if [[ -r /proc/pressure/memory ]] && command -v cat >/dev/null; then
  if ! cat /proc/pressure/memory; then printf 'PSI: UNAVAILABLE (read failed)\n'; fi
else
  printf 'PSI: UNAVAILABLE (missing, unreadable or cat unavailable)\n'
fi
printf 'UTC end: '; date -u +%FT%TZ || exit 3
```

`timeout` is a collector safeguard, not a guarantee of instant termination in uninterruptible waits. The child is reaped with `wait`; if the shell is interrupted, the short child has a natural end condition. No additional background process or service is required. If any command is unavailable, do not install or escalate just to obtain a result; record the limitation and use the alternative fixture below. A private script file is your own artifact; preserve it for evidence or remove only that file after confirming its path. No other cleanup is needed for this waiting task.

### Alternative interval fixture

**SIMULATED**, `vmstat -S K` units (subset of columns only; this is not actual command output):

| Report | swpd (KiB) | free (KiB) | si (KiB/s) | so (KiB/s) |
|---|---:|---:|---:|---:|
| First | 1048576 | 524288 | 16 | 32 |
| Interval 1 | 1048576 | 520192 | 0 | 0 |
| Interval 2 | 1048576 | 524288 | 0 | 0 |

Ignore the initial average when describing current rates. Swap is occupied in both intervals but no current swap traffic is displayed. The slight free-memory variation does not establish a leak. If actual output has no swap or all rates are zero, report that limitation rather than inducing memory pressure. Label PSI read time separately; it is not aligned exactly with the earlier interval rows.

**Acceptance:** distinguish initial and interval rows, record units and statuses, verify child natural completion, explain scope and rounding, and state an alternative hypothesis. No live pressure, performance improvement or swap activity is required to pass the measurement workflow. Independent execution on a suitable learner environment is still required for practical mastery.

## 13. Diagnostic case studies

Each case is **SIMULATED**. Identify facts, hypotheses, disconfirming evidence and a safe next step. These worked cases teach reasoning; the independent exercises later have no full solutions.

### A. Low free memory, fast pipeline

A pipeline host has 16 GiB total, 0.25 GiB free, 6 GiB available, swap used 0.5 GiB, zero displayed interval swap rates and stable throughput. Free fraction ≈ 1.56%; available fraction = 37.5%. Healthy cache use is plausible. Check comparable workload history, memory PSI and group limits; avoid cache clearing. No verified pressure incident follows from low free alone.

### B. Busy page movement and declining throughput

An owned preprocessing job slows while available memory falls, swap traffic increases across intervals and memory stalls rise. Memory scarcity is plausible, but storage congestion and increased workload size can produce correlated symptoms. Verify input/worker settings, relevant cgroup counters, process memory and the progress measurement. If the owner authorizes a smaller workload comparison later, keep output correctness and input work comparable; no system settings are changed here.

### C. Cache and dirty pages after checkpointing

A training simulation writes artifacts. `Cached` rises and `Dirty` rises, then both dirty and writeback figures fall. This pattern can fit buffered writes and later writeback; it does not prove durable checkpoints or a memory leak. Verify the application durability contract and authorized I/O evidence. Do not force writeback or clear caches for this lesson.

### D. Host headroom with restricted group

A mock inference service shows 6 GiB available system RAM, but a verified group has 900 MiB current charge under a 1 GiB max. Use the arithmetic from Section 9 and correlate group events and latency. A group-local constraint is plausible, but limits at ancestors and other allocations may contribute. Report, do not change the limit.

### E. Rising RSS with constant work

An owned process reports RSS 200, 350 and 350 MiB at the end of three identical iterations. A warm-up cache, allocator retention or leak could explain growth. A plateau weakens a simple unbounded-growth hypothesis but proves neither absence nor presence of a leak. Compare longer authorized controlled observations in Lesson 35; do not indiscriminately restart or kill the service.

### F. GPU memory failure with host RAM available

A training worker cannot allocate accelerator memory although `free` reports 10 GiB available. Host memory is not device VRAM. Collect authorized vendor metrics in SC08 when compatible hardware exists, or use labeled supplied evidence. A CPU-side allocation failure or framework limitation remains an alternative until the exact error and scope are established.

## 14. Evidence worksheet, compatibility and engineering trade-offs

### 14.1 Reproducibility worksheet

Record one row per sampling window or snapshot. Attach sanitized raw output only when authorized. Do not combine figures from different snapshots without labeling timestamps and changes.

| Item | Learner entry |
|---|---|
| Lab admission, environment type and workload scope | |
| Tool versions and kernel | |
| UTC start/end and actual interval (if measured) | |
| Exact commands and exit statuses | |
| MemTotal / MemFree / MemAvailable (raw units) | |
| Calculated available and free fractions | |
| `free` used formula verified for installed version | |
| Buffers, Cached, SReclaimable, Shmem (overlap noted) | |
| SwapTotal / SwapFree / occupancy / status | |
| Interval si/so (exclude first rate average) | |
| PSI availability, sample time and scope | |
| Owned process or mapped group scope, if already verified | |
| Workload input, progress, correctness and baseline | |
| Observations, hypotheses, alternative explanation, proposed next check | |
| Cleanup and authorization boundaries | |

No precision beyond the sampled resolution. Do not call UTC wall-clock subtraction a precise monotonic measurement. If collecting counter deltas in later lessons, require positive measured elapsed time, unchanged scope and reset awareness. See Lesson 02.

### 14.2 Compatibility

| Environment | What may differ | Appropriate response |
|---|---|---|
| Native Linux | Memory reservations, kernel features, swap backend and tool versions | Inspect local docs and version; do not assume installed RAM equals MemTotal |
| Linux VM | Guest-visible RAM, ballooning, host contention not visible | Report guest scope; host capacity unknown |
| WSL | Linux guest memory reporting and host-managed limits/behavior | Record WSL version and documented platform limits; no host-setting modifications |
| Container | Host-like or virtualized memory views, cgroup v1/v2, masked PSI | Verify scope and group mapping later; missing not zero |
| Older/minimal distro | BusyBox output, absent fields or utility options | Use local documentation and labeled fixtures; no forced installation |

### 14.3 Engineering applications

- **Software/backend engineering:** size caches and worker pools by measured demand and response latency rather than a single free-memory percentage. More cache can improve hit rates at the cost of competing memory demand.
- **Data engineering:** file caching can improve repeated reads, but large joins or parallel workers may increase working-set size and reclaim pressure. Compare equivalent inputs and correct outputs.
- **ML and MLOps:** dataset preprocessing, loaders and checkpoints consume host RAM, page cache and storage I/O; accelerator memory must be assessed separately. More workers or larger batches can worsen memory pressure.
- **DevOps/SRE/platform engineering:** distinguish cgroup-local and system-level incidents. Use baselines and service objectives; alert on user-visible impact and corroborating resource evidence, not an arbitrary universal memory percentage.
- **AI infrastructure economics:** additional RAM can reduce reclaim or repeated I/O if evidence supports it; reducing unnecessary duplication or concurrency might be more cost-efficient. Neither is guaranteed to improve the real workload. Validate latency, throughput, reliability and correctness before recommending a change.

## 15. Common mistakes and corrective actions

| Mistake | Correct reasoning |
|---|---|
| Low free means RAM is exhausted | Evaluate available estimate, activity, pressure, scope and workload progress |
| Available is guaranteed safe allocation size | It is an estimate; cgroups, reservations, contention and allocation context matter |
| Used is all application RAM | Check utility definition; kernel and cache accounting also matter |
| Add all meminfo fields | Fields overlap; calculate only documented relationships |
| Treat `kB` in meminfo as decimal | For these size fields convert as KiB; check other interfaces separately |
| Treat shared as exclusively owned | Shared mappings and cache can overlap |
| Treat virtual memory minus RSS as swap | Virtual regions have multiple possible backing/residency states |
| Swap occupied proves current thrashing | Examine interval rates, stalls and progress |
| Zero swap capacity proves no memory risk | It only reports no capacity in the view; pressure or OOM can still occur |
| Compare first vmstat row to a current interval | Initial rates usually average since boot; subsequent rows use intervals |
| Treat unavailable PSI as zero | Preserve missing status and use independent evidence |
| Clear page cache routinely | Reclaim happens automatically; forced eviction can degrade performance |
| Treat host memory as container entitlement | Verify group membership, hierarchy and applicable limits |
| Sum RSS of all workers as unique RAM | Shared pages can be counted repeatedly; compare appropriate accounting |

## 16. Independent exercises — attempt before requesting solutions

Use illustrative fixtures unless the task explicitly says to run an admitted observation. Do not create memory pressure or change system settings. No full independent solutions are supplied.

1. **Units and headroom.** Given `MemTotal=12582912 kB`, `MemFree=262144 kB`, `MemAvailable=4718592 kB`, convert all to bytes and GiB, calculate free/available/unavailable fractions, and explain what the estimates cannot prove.
2. **Field reconciliation.** Given `Buffers=32768 kB`, `Cached=1048576 kB`, `SReclaimable=196608 kB`, `SUnreclaim=65536 kB`, `Shmem=131072 kB`, calculate modern buff/cache and slab in MiB. Explain which fields must not be added again.
3. **Swap.** Given `SwapTotal=4194304 kB`, `SwapFree=3145728 kB`, calculate occupancy. Explain how to handle zero swap capacity and missing SwapFree. For a supplied three-second interval with si=1024 KiB/s and so=2048 KiB/s, calculate estimated volumes and explain why the difference is not a verified occupancy change.
4. **Live read-only inventory.** In an admitted lab, run practical A independently and reconcile the stable capacity with `free -b`. Document one changing gauge, installed `used` semantics, units and any missing fields. If blocked, supply a fixture-based report labeled simulated and retain the live gate as pending.
5. **Pressure reasoning.** Compare workload X (available 5 GiB, 2 GiB swap occupied, zero displayed rates, stable throughput) and Y (available 0.25 GiB, 0.5 GiB occupied, persistent nonzero swap rates, rising latency). State the stronger memory-pressure hypothesis, two alternative explanations and the checks required to verify it. No universal threshold is allowed.
6. **Group scope.** A verified group has `memory.max=2147483648`, `memory.current=1879048192` bytes, host available 12 GiB and 3 worker RSS values of 600 MiB each. Calculate the arithmetic gap, explain why summing RSS or using host available is insufficient, and identify later cgroup evidence to inspect.
7. **Cache and correctness.** A repeated preprocessing run is faster, while cache size rises. Design a safe matched comparison of equivalent inputs, output hashes, time, and read-only observations. Explain at least three confounders and why cache clearing is not appropriate.
8. **Independent diagnostic report.** In admitted lab, reproduce practical B or use its labeled fixture. Identify the initial report, the interval rows, swap occupancy and activity, and PSI availability. Provide one competing hypothesis, stopping/cleanup evidence and the next observation needed. Do not claim a bottleneck based on a quiet waiting task.

## 17. Mastery verification and downstream dependencies

| Gate | Minimum evidence |
|---|---|
| Conceptual | Explain free vs available, page cache, dirty/writeback, reclaim and swap without notes; distinguish virtual vs resident and shared memory |
| Mathematical | Correct binary conversions, available and swap fractions, no divide by zero or double counting |
| Command selection | Select `free -h`, `free -b`, meminfo fields and bounded vmstat; explain version/scope and exit status |
| Practical | Independently collect and reconcile read-only measurements, identify initial versus interval rows, verify finite child completion |
| Diagnostic | Defend a hypothesis with corroborating evidence, an alternative and safe verification step |
| Safety/evidence | Non-root admitted scope, no mutation or deliberate pressure, no unsupported values or execution claims |

All are proposed formative gates derived from the supplied roadmap, not a new numerical pass threshold. Safety and practical evidence are mandatory where applicable. If only simulated analysis is possible, conceptual competency may be assessed but the live practical gate stays pending. Revisit earlier lessons if a gate fails. This file's review status is independent of learner mastery.

Next scheduled lesson: `11-vmstat-memory-paging-run-queue-and-io-wait.md` expands interval monitoring. Lesson 12 connects per-process activity; Lessons 24 and 25 develop cgroup and PSI methods; Lesson 35 investigates OOM, swap thrashing and leaks. Use these results in Lab 01, Lab 02 and Project 01, without prematurely treating the monitoring toolkit or integrated capstone as completed.

## 18. Technical references

References consulted for this lesson (online documentation, retrieval during author-side design; check installed versions in the actual lab). These sources support the definitions and safety boundaries; the instructional examples, figures and exercises are newly designed. See separate review for verification limitations.

- [R1 — procps-ng `free(1)` manual](https://man7.org/linux/man-pages/man1/free.1.html): columns, version-sensitive interpretation, options and data origin.
- [R2 — Linux kernel procfs documentation](https://docs.kernel.org/filesystems/proc.html): `/proc/meminfo`, memory categories, available estimation and process accounting.
- [R3 — procps-ng `vmstat(8)` manual](https://man7.org/linux/man-pages/man8/vmstat.8.html): initial report, interval data, memory/swap units and rate fields.
- [R4 — Linux kernel cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html): memory interface scope, bytes, hierarchy, limits, events and swap accounting.
- [R5 — Linux kernel PSI documentation](https://docs.kernel.org/accounting/psi.html): stall semantics, trend windows and cumulative stall time.
- [R6 — Linux kernel VM sysctl documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html): reclaim, writeback and risks of forced cache eviction. Read for understanding only; no configuration changes in this lesson.
- [R7 — Linux kernel memory-management concepts](https://docs.kernel.org/admin-guide/mm/concepts.html): virtual memory, caching, anonymous pages and reclaim.
- [R8 — `proc_meminfo(5)` manual](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html): field definitions, including unused swap capacity and kernel-dependent fields.
- [R9 — Linux kernel zram documentation](https://docs.kernel.org/admin-guide/blockdev/zram.html): compressed RAM block devices and swap use case.
- [R10 — Linux kernel zswap documentation](https://docs.kernel.org/admin-guide/mm/zswap.html): compressed swap-page cache and backing-device trade-offs.
