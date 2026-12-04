# /proc/cpuinfo, /proc/meminfo, and Process Status

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Lesson:** 09 — Kernel-generated CPU, memory and process-status information  
**Level:** Beginner to advanced foundational Linux operations

## 1. Purpose, prerequisites and learning outcomes

Suppose a model-training worker reports an allocation failure even though the operating system appears to have gigabytes of available memory. Another engineer sees a large virtual-memory figure and concludes that the worker is leaking RAM. Neither statement establishes the cause. Before interpreting resource usage, you need to know what Linux exposes, what a field measures, which workload it describes and whether that workload has access to the reported resources.

This lesson introduces direct, read-only inspection of three interfaces: `/proc/cpuinfo`, `/proc/meminfo`, and `/proc/<PID>/status`. You will use them to explain the evidence behind higher-level tools, not to replace every monitoring tool with a custom parser. The notation `<PID>` denotes a numeric process ID, not literal shell syntax.

### 1.1 Prerequisite check

Reuse Stage 0 `04-CPU-Organization-and-Instruction-Execution/`, `05-Memory-Architecture-and-Hierarchy/`, `08-Operating-Systems-and-Process-Management/`, `09-Operating-System-Memory-Management/`, `10-Filesystems-Files-and-Data-Formats/` and `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`. Reuse Module 01 quoting, shell variables and exit-status handling; Module 02 permissions, procfs awareness and resource limits; Module 03 exact field selection, AWK, numeric validation and evidence handling.

| Existing lesson | Knowledge reused |
|---|---|
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Resource capacity, demand and bottlenecks |
| [02 — Baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Gauges, counters, time, units, scope and missing values |
| [03 — Load and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Runnable versus blocked tasks; pressure is not occupancy |
| [04 — Process inspection](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | PID, PPID, threads, ownership and process state |
| [06 — top and htop](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | VIRT, RES, shared pages, sampling |
| [08 — CPU topology](08-lscpu-nproc-and-cpu-topology.md) | Architecture, exposed CPUs, affinity and entitlement |

Before proceeding, explain why 1 MiB is 1,048,576 bytes, how a process differs from a thread, what virtual memory means, why a VM may report guest resources and why PID identity can change. Revisit the applicable prerequisite if necessary. Reading prior lessons does not establish practical mastery.

### 1.2 Outcomes and boundaries

By the end you should be able to:

- Explain how Linux produces procfs data and why ordinary file semantics do not always apply.
- Select and interpret CPU identity, feature and topology fields without inferring physical hardware or performance from them.
- Explain system-level memory fields, their units and overlap; compare selected values with `free`.
- Explain process identity, state, virtual/resident memory, thread count, context switches, capability sets and affinity.
- Calculate memory conversions, available-memory and swap occupancy fractions and context-switch deltas with explicit scope.
- Collect selected information only from an authorized environment and your own shell, distinguish missing values from zero and document changing snapshots.
- Reconcile host-like memory visibility with a supplied cgroup limit example, without inventing a hidden limit.

Scope: read-only foundational observation. No writes to `/proc`, changes to permissions, sysctls, mounts, affinity, capability sets, security controls or cgroups. No other-user process inspection, full process dumps, memory stress, hardware probes or deliberate fault generation. Detailed cache/swap behavior follows in Lesson 10, per-process interval accounting in Lesson 12, cgroup mapping in Lesson 24 and OOM/leak investigation in Lesson 35.

## 2. How procfs works

### 2.1 Ordinary file versus kernel interface

A regular file usually stores bytes that persist until changed or removed. Procfs is a virtual filesystem. Its familiar path, `/proc`, gives user-space programs file-shaped access to selected kernel information and controls. The kernel can construct text when a reader opens and reads an entry; the reported values can change as processes and resources change. A displayed file size of zero does not mean a procfs entry contains no readable data. Do not infer disk usage from procfs file sizes.

```text
ILLUSTRATIVE — conceptual data path
CPU topology / scheduler / memory manager / task structures
                         |
                         v
               Linux kernel accounting
                         |
                         v
   procfs interface: cpuinfo | meminfo | PID/status
                         |
                  read-only open/read
                         v
       grep / awk / free / lscpu / your own analysis
```

The diagram is a teaching abstraction. Tools may also use sysfs, other procfs entries, system calls and library logic. Not every value is computed afresh at the same instant, and some kernel accounting is approximate. A procfs text read is not a transaction spanning all resources. Even two fields printed in one report can reflect accounting updates at slightly different moments. Do not infer an exact global accounting identity unless the specific interface defines one.

### 2.2 Three scopes, three questions

| Interface | Question | Scope and limitations |
|---|---|---|
| `/proc/cpuinfo` | What CPU characteristics are exposed? | Architecture and kernel dependent, often one record per logical CPU; not task eligibility |
| `/proc/meminfo` | What memory accounting does this kernel view expose? | System/guest view, potentially virtualized by container tooling; not necessarily a cgroup budget |
| `/proc/<PID>/status` | What identity, state and resource attributes does the specified task expose? | PID namespace and task context; some fields describe the shared process address space, others an individual thread |

The symbolic link `/proc/self` refers to the process accessing it. Thus `grep '^Pid:' /proc/self/status` normally describes `grep` itself, not its parent interactive shell. In a dedicated Bash script, `/proc/$$/status` selects that script's shell PID. In a Bash subshell, `$$` still represents the invoking shell's PID, while `$BASHPID` identifies the current Bash process; capture the intended target before invoking another command. This distinction matters when interpreting context switches and affinity. Use a fresh script with no subshell ambiguity for the exercises.

### 2.3 Visibility, permissions and lifecycle

A process can exit while you inspect it; its PID can later be reused. `/proc/PID/status` may disappear, or subsequent independent opens can refer to a different process. PID namespace mappings can make IDs differ across a host and container. Permission checks, mount policies (including `hidepid` and `subset=pid` where supported), security modules and namespace restrictions affect visibility. Read failure does not prove that a task does not exist. A field may also be omitted by the kernel, unavailable for a task with no address space, or hidden by the environment. Record `PENDING/BLOCKED` or `UNAVAILABLE` with reason; never fabricate a zero or bypass a restriction.

For the practical work only inspect the script's own live shell; do not enumerate `/proc/[0-9]*`, read other users' status, or collect command arguments, environment variables, memory mappings, credentials or raw security details. All selected data stays private. If inspection is unauthorized, use the supplied simulated fixtures.

## 3. CPU information: /proc/cpuinfo

### 3.1 Common fields and their meaning

The field names and layout depend on the CPU architecture, kernel and virtualization layer. For many x86 systems the file contains repeating records separated by blank lines, with one `processor` value per represented logical CPU. A first-record sample is enough to learn field interpretation but not enough to establish uniform features or topology across all CPUs.

| Common field (where present) | Meaning | Do not infer |
|---|---|---|
| `processor` | Linux logical CPU identifier | Physical core count or task affinity from an ID |
| `vendor_id` | Presented x86 vendor identifier | Physical host model in a guest |
| `model name` | Presented processor description | Current speed, benchmark score, or actual underlying hardware |
| `cpu family`, `model`, `stepping` | Processor identification components on x86 | Globally portable architecture taxonomy |
| `physical id`, `core id` | Package and core identifiers on supported systems | Unique global core IDs without package context |
| `siblings`, `cpu cores` | Presented package topology counts on supported x86 kernels | Counts are universal or currently eligible for your task |
| `cpu MHz` | A reported frequency value when implemented | Stable clock, sustained performance or accurate benchmark |
| `cache size` | Architecture-specific reported cache information | Sum per-CPU values to obtain total unique cache capacity |
| `flags` (x86), `Features` (often Arm) | Advertised feature names | Complete list of usable features, application compatibility or measured acceleration |
| `bogomips` | Kernel calibration-related quantity | A meaningful general-purpose speed benchmark |

For architecture identification use `uname -m` and the previous lesson's `lscpu`, cross-checking the environment. For example x86-64 and AArch64 have different instruction sets. An x86 `avx2` flag indicates a feature advertised through the kernel's x86 interface, not that a particular binary actually uses AVX2. Absence of a flag alone is not definitive proof of unsupported hardware; kernel enablement, guest exposure and reporting rules matter. An Arm `Features` list is not an x86 `flags` list. Applications must use appropriate runtime feature detection and supported builds. Never install or force a binary on the basis of a model name alone.

### 3.2 Worked topology example

```text
SIMULATED — shortened x86-style records
processor   : 0
physical id : 0
core id     : 0

processor   : 1
physical id : 0
core id     : 0

processor   : 2
physical id : 0
core id     : 1

processor   : 3
physical id : 0
core id     : 1
```

These four records represent four logical CPU identifiers and two distinct `(physical id, core id)` pairs. The simple exposed topology is consistent with two hardware contexts per core. It does not establish two physical host cores if this is a VM. If the observed affinity list is `1,3`, there are two eligible logical CPUs for that thread, not four. If a known applicable quota is 0.5 CPU equivalent, the long-run CPU-time bound is smaller still. Reuse Lesson 08 instead of treating record count as a worker-count rule.

### 3.3 Inspection strategy and command semantics

`grep -E` uses extended regular expressions. `^` anchors the match at line start. `awk` can select a bounded first record and avoid printing the entire CPU inventory. `lscpu` may summarize CPU relationships using procfs and sysfs; `nproc` estimates available processing units using implementation-specific rules. None is a performance measurement.

For a quick memory observation in an admitted environment, `grep -E '^(MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree):' /proc/meminfo` selects exactly the roadmap’s core keys. To inspect the current top-level, non-subshell Bash process, `grep -E '^(State|Pid|PPid|VmSize|VmRSS|Threads|Cpus_allowed_list):' /proc/$$/status` selects only the named fields. Do not use these as a substitute for admission or missing-field checks.

In Activity A you will print only a bounded first-record set of identity fields and report whether feature field names occur, without collecting the full flag list. Some architectures omit all the selected x86-specific fields; this is a legitimate unsupported/alternate-format outcome. Do not parse field position or assume CPU identifiers are consecutive. An optional selected feature check is conceptual: compare tokens separated by whitespace, not a substring (e.g. `avx` is not identical to `avx2`). Never treat an absent feature field as a negative runtime capability test.

## 4. System memory information: /proc/meminfo

### 4.1 Memory accounting model

Reuse the Stage 0 memory hierarchy and virtual-memory lessons. A program's virtual address space contains mapped regions. Physical pages may back some regions when accessed; some can be shared, reclaimed, or swapped. Linux also uses RAM for file caching, buffers, kernel data and page tables. It is normal for usable memory to be employed for useful cache rather than sit unused.

```text
ILLUSTRATIVE — categories, not an additive partition
Usable RAM reported by MemTotal
  +-- Unused pages (MemFree)
  +-- Resident application pages, some shared
  +-- File cache / tmpfs / shared memory
  +-- Kernel structures and other charged pages
           ^
           | some pages can be reclaimed, some cannot
MemAvailable estimates usable headroom without swapping.
Swap capacity is separate accounting, not extra physical RAM.
```

Several reported categories overlap. `Cached` can include tmpfs/shared-memory pages, and `SReclaimable` is part of `Slab`. Adding all memory fields double-counts memory. The `MemAvailable` estimator accounts for reclaimable memory and reserves/watermarks; it is not an exact guarantee that a particular allocation will succeed. Lesson 10 expands this mechanism.

### 4.2 Core system memory fields

| Field | Meaning | Interpretation limitation |
|---|---|---|
| `MemTotal` | Usable RAM in the reported system view | Not installed hardware capacity or cgroup limit |
| `MemFree` | Currently unused RAM | Low free does not establish pressure |
| `MemAvailable` | Estimated RAM usable for new work without swapping | May be absent on old kernels; estimate, not reservation |
| `Buffers` | Kernel buffer accounting, commonly block-related | Not all kernel memory |
| `Cached` | File-page-cache accounting including tmpfs/shmem; excludes SwapCached | Not all immediately reclaimable; overlaps other fields |
| `SwapCached` | Resident pages still associated with swap backing | Not additional swap capacity or current I/O rate |
| `SwapTotal`, `SwapFree` | Total and unused swap capacity | Difference is occupancy, not swap-in/out rate |
| `Active`, `Inactive` | Page-reclaim activity categories | Not a count of running/sleeping processes |
| `Active(anon)`, `Inactive(anon)` | Anonymous-side reclaim-list categories | Not identical to a sum of process anonymous RSS |
| `Active(file)`, `Inactive(file)` | File-side reclaim-list categories | Not a measure of file operations per second |
| `AnonPages` | Resident non-file-backed user pages reported by kernel accounting | Not the only source of application memory |
| `Shmem` | Shared-memory/tmpfs-related accounting | Not a unique per-process footprint |
| `Slab` | Kernel object-cache allocation | Includes reclaimable and unreclaimable portions |
| `SReclaimable`, `SUnreclaim` | Reclaimable and unreclaimable slab portions | Reclaimable does not mean immediately free |
| `Dirty`, `Writeback` | Modified pages awaiting writeback / pages under writeback | Snapshot, not write bandwidth or disk saturation |
| `KernelStack`, `PageTables` | Kernel stack and page-table accounting | Not per-process user stack or all kernel usage |
| `CommitLimit`, `Committed_AS` | Commit accounting limit and committed address-space estimate | Not physical RSS; enforcement depends on overcommit policy |
| `HugePages_Total`, `HugePages_Free`, `Hugepagesize` | HugeTLB pool counts and page size where applicable | Counts are unitless pages; not all huge pages or all free RAM |

Do not assume a field exists simply because it occurs in another distribution or kernel. Use field names exactly, including capitalization. Distinguish an actual present `0 kB` from an omitted key. A nonzero `Dirty` value does not prove storage is slow; corroborate with I/O rates, queueing, time and workload progress in later lessons.

### 4.3 Units and dimensionally correct calculations

The `kB` suffix in these Linux memory-size interfaces conventionally represents 1024 bytes (KiB). Preserve the raw label and state the interpretation when reporting. Some fields are counts with no suffix; never apply the KiB conversion to a count such as `HugePages_Total` or `Threads`.

**CALCULATED — unit conversions:**

- 8192 kB = 8192 KiB = 8192 × 1024 B = 8,388,608 B = 8 MiB.
- 1,048,576 kB = 1024 MiB = 1 GiB.
- 1,000 MiB = 1,024,000 KiB; this is about 0.9765625 GiB, not 1 GB or 1 GiB.
- If `HugePages_Total=4` and `Hugepagesize=2048 kB`, the indicated default-size pool is 4 × 2048 KiB = 8 MiB. This calculation is for the reported pool, not all huge-page sizes or transparent huge pages.

### 4.4 Worked memory fixture

```text
SIMULATED — selected memory fields only
MemTotal:        8388608 kB
MemFree:          524288 kB
MemAvailable:   3145728 kB
Buffers:           65536 kB
Cached:          2097152 kB
Shmem:            131072 kB
SReclaimable:     262144 kB
SwapTotal:       2097152 kB
SwapFree:        1572864 kB
```

1. Total = 8,388,608 / 1,048,576 = 8 GiB.
2. Free = 524,288 / 1024 = 512 MiB = 0.5 GiB.
3. Available = 3,145,728 / 1,048,576 = 3 GiB.
4. Available fraction = 3 / 8 × 100 = 37.5%. Free fraction = 0.5 / 8 × 100 = 6.25%.
5. Total minus available = 5 GiB. This is an estimated unavailable portion under the `MemAvailable` definition, not exclusive application memory.
6. Swap used = (2,097,152 − 1,572,864) KiB = 524,288 KiB = 512 MiB; occupancy = 0.5 / 2 × 100 = 25%.
7. For modern `free` versions using `Buffers + Cached + SReclaimable`, the illustrative buff/cache amount is 65,536 + 2,097,152 + 262,144 = 2,424,832 KiB = 2368 MiB. Do not add `Shmem` again, and do not treat this as `MemAvailable`.

The difference between free and available is not all instantly reclaimable cache. Reserves and the estimation method can even make reported available memory lower than free memory; do not enforce `MemAvailable >= MemFree` as a validity rule. This fixture does not establish swapping activity, an OOM event, memory pressure, or a safe allocation size. If swap total is zero, the swap occupancy percentage is not applicable; do not divide by zero.

## 5. Process status: /proc/<PID>/status

### 5.1 Identity and state

A process may contain multiple threads sharing an address space. Linux exposes task-specific metadata through `/proc/PID/status`; when the path identifies a thread group leader, it describes that task plus shared process-related attributes. `/proc/PID/task/TID/status` can expose an individual thread (not needed in the lab). Some fields are per-thread and some describe the entire memory space. Always identify the task and namespace scope.

| Field | Meaning | Important caveat |
|---|---|---|
| `Name` | Kernel task name | May be truncated or changed; not verified executable identity |
| `State` | Current task state | Snapshot, not a complete execution timeline |
| `Tgid` | Thread group identifier | Common process identifier shared by threads |
| `Pid` | Task ID in the procfs namespace | Can equal Tgid for leader; ID may be reused |
| `PPid` | Parent process identifier as exposed | Reparenting and namespace visibility can change it |
| `NStgid`, `NSpid` | IDs across visible PID namespace nesting | Field availability and mapping depend on mount and namespace |
| `Uid`, `Gid` | Real, effective, saved-set and filesystem identity values | Four distinct values; privacy-sensitive, not a complete authorization proof |
| `Threads` | Number of threads in the thread group | Not runnable-thread count or parallel CPU usage |
| `FDSize` | Allocated descriptor table slots | Not number of currently open files; Lesson 19 covers descriptors |

Reuse Lesson 04: R means running/runnable, S interruptible sleep, D uninterruptible sleep, T stopped, t tracing stop, Z zombie; other codes and labels depend on version. A sleeping process may be healthy. A single snapshot cannot establish that a task was idle throughout an interval. No need to induce stopped, zombie or D states to learn these interpretations.

### 5.2 Virtual versus resident memory

Imagine a book catalogue with 1000 pages listed, but only 120 currently open on a desk. The catalogue describes address-space extent; the desk describes resident backing. The analogy is imperfect because mapped memory can be shared, duplicated or reserved and the kernel tracks pages rather than books.

```text
ILLUSTRATIVE — same address space, different backing states
Virtual address space (VmSize)
   [mapped code] [heap] [stack] [file map] [reserved range]
         |          |       |       |           |
         v          v       v       v           v
       RAM       RAM/swap  RAM    RAM/file    not resident
          \__________ resident pages __________/
                        VmRSS (estimate)
A resident page may also be mapped by another process.
```

| Field | What is reported | What it is not |
|---|---|---|
| `VmSize` | Virtual address-space size | RAM actually consumed |
| `VmPeak` | Peak virtual size | Peak resident memory |
| `VmRSS` | Approximate resident size, including shared mapped pages | Exclusive RAM ownership or complete cgroup charge |
| `VmHWM` | Approximate resident high-water mark | Current usage or exact lifetime maximum |
| `RssAnon` | Resident anonymous pages | All allocated heap bytes |
| `RssFile` | Resident file mappings | All page cache on the machine |
| `RssShmem` | Resident shared-memory mappings | All shared pages (file pages can also be shared) |
| `VmData`, `VmStk`, `VmExe`, `VmLib` | Address-space categories for data, stack, executable and libraries | Independently additive physical memory amounts |
| `VmSwap` | Swapped-out anonymous private data as reported; excludes shmem swap | Whole-process total swap burden in all cases |
| `VmLck`, `VmPin` | Locked/pinned memory information where supported | Complete accounting of every hardware-pinned allocation |
| `VmPTE` | Page-table entry memory accounting | Entire process memory footprint |

The kernel's RSS breakdown is `VmRSS = RssAnon + RssFile + RssShmem` when these fields are present, subject to approximate accounting. Do not assume that separate reads will exactly reconcile. Proportional set size (PSS) divides shared pages proportionally among mappings; it is a different metric, not available as a `VmRSS` field. More detailed mapping accounting can be costly and sensitive, and is outside this lesson. GPU device memory is a separate resource, even when CPU-side buffers are visible in process RAM.

### 5.3 Worked process memory example

```text
SIMULATED — selected status fields for one task
State: S (sleeping)
Tgid:  300
Pid:   300
PPid:  250
VmSize:    1024000 kB
VmRSS:      122880 kB
VmHWM:      163840 kB
RssAnon:     81920 kB
RssFile:     30720 kB
RssShmem:    10240 kB
VmSwap:       8192 kB
Threads:         4
Cpus_allowed_list: 0-1,4,6-7
voluntary_ctxt_switches: 120
nonvoluntary_ctxt_switches: 30
```

- VmSize = 1,000 MiB; RSS = 120 MiB; high-water mark = 160 MiB.
- Resident breakdown = 80 + 30 + 10 = 120 MiB.
- Resident/virtual ratio = 120/1000 × 100 = 12%. The remaining 880 MiB is a difference between reported accounting measures, not a measured swapped size, leak size or unused heap.
- VmSwap = 8 MiB, not 880 MiB.
- On the simulated 8 GiB system in Section 4, RSS / MemTotal = 120/8192 × 100 ≈ 1.46%. This is a scoped ratio, not exclusive use of that system and not percentage of a cgroup allowance.
- Four threads do not imply four active CPUs. The allowed list contains CPUs 0,1,4,6,7: five distinct eligible identifiers for the selected task. It says nothing about available quota or other threads' masks.

**Shared page example (simplified, CALCULATED):** Two workers have 40 MiB of exclusive resident pages each and map the same 60 MiB of resident file pages once each. Each RSS = 100 MiB; summed RSS = 200 MiB. Unique physical pages in this simplified example = 40 + 40 + 60 = 140 MiB. If the shared pages have exactly those two mappings, each PSS ≈ 40 + 60/2 = 70 MiB. Do not infer PSS from actual RSS alone; actual mapping patterns, kernel accounting and sharing vary.

## 6. Context switches, affinity and capabilities

### 6.1 Cumulative context-switch counters

A context switch changes the executing task. A task may voluntarily yield/block while waiting, or be switched away involuntarily due to scheduling, for example when another runnable task is selected. The `voluntary_ctxt_switches` and `nonvoluntary_ctxt_switches` fields count switches for the selected task over its lifetime. They do not measure task progress, wait duration, CPU utilization or context-switch cost. For a multithreaded process, the leader's counters are not automatically the sum of all threads.

| SIMULATED sample | Elapsed | Voluntary | Nonvoluntary |
|---|---:|---:|---:|
| A | 0 s | 120 | 30 |
| B | 2 s | 150 | 38 |

CALCULATED: voluntary delta = 30, rate = 30/2 = 15 switches/s. Nonvoluntary delta = 8, rate = 8/2 = 4 switches/s. Combined rate = 19 switches/s for this task and window. A lifetime count of 150 is not 150 switches/s. A negative delta or changed identity invalidates the comparison. Read timestamps and actual elapsed interval; a nominal sleep is not a precision timing source. In Activity B you collect two status readings to observe changes, not to benchmark switch cost. The collecting shell itself can accrue switches while waiting for external commands or sleep, so this is observer overhead, not a pure workload characterization.

### 6.2 CPU and NUMA eligibility fields

`Cpus_allowed` is a hexadecimal bit mask; `Cpus_allowed_list` expresses the eligible logical IDs as ranges and single values. For a simple eight-CPU mask `000000b3`, hexadecimal B3 = binary 10110011. Bits 0,1,4,5,7 are set, so the list is `0-1,4-5,7` (five CPUs). Read rightmost bit as CPU 0 in this simple mask. Prefer the list representation on large systems; masks can span comma-separated words. Neither field establishes exclusive CPU allocation. Other threads may have different masks. `Mems_allowed` and `Mems_allowed_list` indicate allowed memory NUMA nodes (not actual physical placement). A list of node `0` alone does not prove the physical host has one node. Lesson 23 expands locality.

### 6.3 Capability and security-state awareness

Linux capabilities divide privileged operations into units and are per-thread. The following masks are hexadecimal bitsets, not numbers of privileges or a guarantee of permission:

| Field | Conceptual meaning |
|---|---|
| `CapInh` | Inheritable capability set |
| `CapPrm` | Permitted capability set |
| `CapEff` | Effective capability set consulted for capability checks |
| `CapBnd` | Capability bounding set, constraining acquisition through exec rules |
| `CapAmb` | Ambient capability set, subject to exec transition rules |
| `NoNewPrivs` | Whether the no-new-privileges attribute is set |
| `Seccomp` | Seccomp mode (0 disabled, 1 strict, 2 filter where supported) |
| `Seccomp_filters` | Attached filter count where supported |

A nonzero mask does not prove permission for a specific operation: namespace context, ownership, LSM policy and other conditions matter. Zero effective capabilities do not imply the task cannot perform ordinary permitted work. A missing seccomp field is not a confirmed disabled filter. Learn to recognize fields only; do not change, decode and publish real environment capability masks, or use them to circumvent restrictions. The practical script reports presence, not actual security values.

## 7. Measurement method, field parsing and safe admission

### 7.1 A trustworthy observation

Record tool version, kernel release, architecture, environment type (native/VM/container/WSL/unknown), UTC start/end, intended process scope, workload and output status. For a gauge, record the observed value and units. For a cumulative counter, record two values for the same task and a measured interval before deriving a rate. A missing field is `UNAVAILABLE`; a failed read is `BLOCKED`; a zero printed by the kernel is a real reported zero with the relevant definition and resolution. Retain raw selected values locally, sanitize identifiers and security data before sharing, and do not label an illustrative example as observed.

`grep` ordinarily returns 0 for at least one selected line, 1 for no match and 2 for errors. A match to one of several alternatives does not prove every requested field exists. AWK reads text, selects named keys, splits numeric values and units and may return success even when a key is missing unless the script checks. Avoid assuming row order, using generic word matching, treating blanks as zero, or blindly summing fields. Use `LC_ALL=C` for predictable parsing. For these exercises a missing optional field is reported by key; a failed read stops the activity. Do not use `sudo` to get an answer.

### 7.2 Admission checklist (mandatory)

- Use an admitted non-root, private Linux VM or appropriate isolated Linux environment with owner permission; no production or shared-host inspection. A read-only environment can still reveal sensitive information.
- Use a fresh dedicated Bash invocation, ordinary account, and bounded local commands; do not run in an existing privileged shell. Confirm identity and authorized scope first. Do not copy commands to an unrelated environment.
- Only selected CPU/system memory fields and the script's own shell status may be read. Do not inspect `/proc/PID/environ`, `cmdline`, `maps`, `mem`, arbitrary descriptors or `/proc/sys`.
- No stress, allocation, process signals, sysctl writes, mount changes or changes to quotas/affinity/security controls. Only a one-second passive wait in Activity B, no background jobs.
- Scripts write no diagnostic files by default; use terminal output privately. If saving selected evidence, use the admitted private workspace and restrictive permissions, inspect only your own evidence file and remove only that known file after retention requirements. Stop on permission errors, unsupported tools, unexpected scope or sensitive output. A timeout or missing interface is not permission to elevate privileges.

The `--admitted` argument used below records your manual decision; it does not prove authorization or isolation. If admission cannot be confirmed, analyze the simulated cases. These exercises do not require GPU hardware, cloud accounts or paid services.

## 8. Guided practical A — CPU and system memory inventory

### 8.1 Objective and procedure

Predict which fields appear before collecting. In an admitted private workspace, save the following as `inventory09.sh` (a learner-owned temporary script, not an additional curriculum file). Review it, run `bash -n inventory09.sh`, then `bash inventory09.sh --admitted` only after manual admission. The script reads at most the first CPU record and selected memory keys. It reports architecture-specific field absence without claiming unsupported hardware. It does not need elevated privileges.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
if [[ $(id -u) == 0 || ${1-} != --admitted || $# != 1 ]]; then
  printf 'Refused: ordinary user and explicit lab admission required\n' >&2
  exit 2
fi
for cmd in date uname awk free lscpu nproc; do
  command -v "$cmd" >/dev/null || { printf 'BLOCKED: %s missing\n' "$cmd" >&2; exit 3; }
done
printf 'UTC start: '; date -u +%FT%TZ || exit 3
uname -sr || exit 3
uname -m || exit 3
lscpu --version || exit 3
nproc --version || exit 3
free --version || exit 3
printf '\nFirst CPU record (selected keys):\n'
awk -F: '
  /^[[:space:]]*$/ {if (seen) exit; next}
  {seen=1; key=$1; sub(/[[:space:]]+$/, "", key)}
  key ~ /^(processor|vendor_id|model name|cpu family|model|stepping|physical id|core id|cpu cores|siblings)$/ {print; selected++}
  key == "flags" || key == "Features" {print key ": PRESENT (value omitted)"; selected++}
  END {if (!selected) print "UNAVAILABLE: no selected architecture-specific keys"}
' /proc/cpuinfo || exit 3
printf '\nSelected memory keys:\n'
awk '
  BEGIN {n=split("MemTotal MemFree MemAvailable Buffers Cached SwapTotal SwapFree Shmem SReclaimable", wanted, " ")}
  {key=$1; sub(/:$/, "", key); for(i=1;i<=n;i++) if(key==wanted[i]) {
    if(NF==3 && $2 ~ /^[0-9]+$/ && $3=="kB") {print key ":", $2, $3; present[key]=1}
    else {print key ": UNAVAILABLE (unexpected format)"; present[key]=1}
  }}
  END {for(i=1;i<=n;i++) if(!present[wanted[i]]) print wanted[i] ": UNAVAILABLE (absent)"}
' /proc/meminfo || exit 3
printf '\nIndependent summary (later snapshot):\n'
free -b || exit 3
printf 'nproc (current environment): '; nproc || exit 3
printf 'UTC end: '; date -u +%FT%TZ || exit 3
```

### 8.2 Interpretation and verification

The `awk -F:` stage treats the colon as a field separator, strips trailing whitespace from key names and exits at the first record boundary after nonblank data. The second AWK stage validates decimal integer and `kB` tokens, and reports absent fields explicitly. It reads the entire bounded memory-information interface, not arbitrary files. `free -b` displays byte counts; the `free` implementation and kernel version determine derived columns. `nproc` reports a count, not CPU activity. A status 0 establishes successful execution of these checks, not completeness of all optional fields. If a core field is unavailable, its calculation remains pending.

Record `MemTotal`, `MemFree`, `MemAvailable`, `SwapTotal`, `SwapFree` if valid. Convert each to bytes and MiB. Compare `MemTotal × 1024` with the total column of `free -b`; compare free, available and swap separately, allowing changes between the reads. On a typical modern procps implementation, used is total minus available; older versions differ. The next lesson develops `free` in depth. Do not impose byte-for-byte equality on changing gauges. If total differs, verify scope, version, hotplug/virtualization and units before claiming error. If the environment changes during collection, repeat only after admission and record the change.

Expected outcome (not a measured result): an architecture/version report, selected first-record fields or an explicit alternate-format message, nine memory keys each labeled with a value or unavailable reason, a `free` summary and an `nproc` count. If any read fails, stop. Capture the script exit code immediately (`printf 'status=%s\n' "$?"` after execution in a shell without automatic exit on failure). Do not publish CPU model names, feature lists or raw host memory values if they disclose sensitive inventory.

## 9. Guided practical B — own-shell status and context-switch observations

### 9.1 Objective and procedure

Save this as `status09.sh` in the same admitted private workspace. The target is the fresh Bash script itself, not a user-provided PID. No other process is inspected. Two samples are separated by a one-second sleep. The UTC labels aid correlation but do not measure a precise monotonic interval; do not derive a live rate from this exercise without a separately verified elapsed-time measurement.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
if [[ $(id -u) == 0 || ${1-} != --admitted || $# != 1 ]]; then
  printf 'Refused: ordinary user and explicit lab admission required\n' >&2
  exit 2
fi
for cmd in date awk ps sleep; do
  command -v "$cmd" >/dev/null || { printf 'BLOCKED: %s missing\n' "$cmd" >&2; exit 3; }
done
p=$$
status=/proc/$p/status
# Exact task check: own fresh Bash parent remains alive throughout collection.
identity=$(awk -v pid="$p" '$1=="Pid:" {if($2==pid) ok=1} END {if(!ok) exit 1; print "verified"}' "$status") || exit 3
[[ $identity == verified ]] || exit 3
sample() {
  printf 'UTC sample: '; date -u +%FT%TZ || return 3
  awk '
    BEGIN {n=split("State Pid PPid Tgid Threads VmSize VmRSS VmHWM RssAnon RssFile RssShmem VmSwap Cpus_allowed_list Mems_allowed_list voluntary_ctxt_switches nonvoluntary_ctxt_switches", wanted, " ")}
    {key=$1; sub(/:$/, "", key); for(i=1;i<=n;i++) if(key==wanted[i]) {print; present[key]=1}
     if(key ~ /^(CapInh|CapPrm|CapEff|CapBnd|CapAmb|NoNewPrivs|Seccomp|Seccomp_filters)$/) print key ": PRESENT (value omitted)"}
    END {for(i=1;i<=n;i++) if(!present[wanted[i]]) print wanted[i] ": UNAVAILABLE (absent)"}
  ' "$status"
}
printf 'Snapshot A\n'; sample || exit 3
sleep 1 || exit 3
printf '\nSnapshot B\n'; sample || exit 3
printf '\nIndependent ps snapshot (later):\n'
ps -p "$p" -o pid,ppid,stat,nlwp,vsz,rss,comm || exit 3
printf 'UTC end: '; date -u +%FT%TZ || exit 3
```

### 9.2 Expected behavior and independent cross-check

- `p=$$` captures the script shell PID before the command substitution launches its reader. The script remains alive until the observations finish. `awk -v pid=...` checks the `Pid` key against that known target.
- `ps -p` selects the same task; `-o` requests PID, parent, state, thread count, virtual/resident sizes and short command name. Procps `vsz` and `rss` are normally in KiB. Confirm installed version; later snapshots and rounding/accounting can differ.
- The status reader prints only specified keys. Sensitive capability values are omitted. PID/PPID, task name and allowed CPU/node lists should be anonymized if shared. A missing security key is not evidence of disabled protection.
- Compare Pid and PPid, `Threads` versus `nlwp`, and `VmSize`/`VmRSS` versus `vsz`/`rss`. Do not expect identical state or memory counters across independent reads. The Bash shell may be sleeping while its child runs `awk` or `ps`; state is a single observation.
- Validate integer syntax, nonnegative counters, and unit suffixes before arithmetic. If all RSS component fields are valid, compare their sum with the same report's `VmRSS`. If the difference is unexpected, retain it, inspect accounting definitions and do not force equality by editing evidence.
- Compare A and B counter deltas only if the task remains the same and both counters are present. Any negative delta invalidates a simple comparison. The sleep and collector induce context switches, so the difference is not evidence of a performance incident.
- The script exits naturally with no background jobs, process signals or system modifications. Check its exit status and retain only authorized selected output. Cleanup is removal of your own temporary scripts after review; do not delete any procfs entries.

If `ps` does not support these format specifiers, record compatibility as pending; do not substitute a full process listing. If procfs is masked or an optional field is absent, use Section 5.3 and Section 6.1 for conceptual study. Do not grant the live practical gate solely from fixture analysis.

## 10. Cgroup scope and memory interpretation

Process RSS, system memory and cgroup memory accounting answer different questions. A cgroup controller charges memory to a workload hierarchy, including applicable anonymous memory, file cache and kernel memory. `memory.current` and a finite `memory.max` are byte-valued cgroup v2 interfaces. `memory.max` is not `/proc/meminfo` MemTotal; `memory.current` is not a sum of member RSS. Limits can be hierarchical and sibling workloads may compete. Some runtimes virtualize memory views; do not assume every container reports host RAM or that it always reports its quota.

```text
SIMULATED — a workload inside an 8 GiB reported system
System MemAvailable       3 GiB
Known workload memory.max 1 GiB  = 1,073,741,824 B
Known memory.current      0.9 GiB (rounded teaching value)
Estimated arithmetic gap  0.1 GiB (about 102.4 MiB)
```

The arithmetic gap is not a guaranteed safe allocation; reclaim, high limits, parent limits, concurrent activity and accounting can affect results. This simulated example deliberately supplies an already verified group mapping. In a real system the group path, mount root, namespace and ancestor limits must be reconciled first (Lesson 24). Do not read an arbitrary cgroup root as if it represented the current task. `max` is not a numeric byte value and does not prove ancestors are unlimited. For this lesson record actual cgroup limit as unknown unless already verified through an authorized upstream artifact; no cgroup writes or pressure induction.

## 11. Diagnostic cases — practice evidence-based reasoning

All cases are SIMULATED; values are invented for learning. Each starts with a symptom, forms a testable hypothesis and identifies evidence that could reject it. Do not perform corrective actions on real systems during this lesson.

### Case A — Large virtual address space

An inference worker has VmSize 8 GiB and RSS 400 MiB. It is not necessarily using 8 GiB physical RAM. A possible explanation is large mapped/reserved address ranges. Alternative: actual resident memory may grow under sustained demand. Compare same-task RSS and breakdown over equal workload phases, actual cgroup accounting and output progress. Do not subtract RSS from VmSize and call the difference swapped memory. No leak is verified.

### Case B — Low free memory but substantial available memory

A host reports 16 GiB total, 256 MiB free, 6 GiB available and 2 GiB swap occupied. Available fraction = 6/16 = 37.5%; free fraction = 0.25/16 = 1.5625%. The snapshot does not establish thrashing. Inspect interval swap traffic, memory PSI and workload latency in Lessons 10, 11 and 25. A cgroup limit may coexist with apparently healthy host memory.

### Case C — Four loader threads, narrow affinity

A training-like data loader reports four threads and allowed list `2-3`. Two eligible logical CPUs for the inspected task do not prove all worker threads have the same mask. Four active CPU-bound threads on those two CPUs would contend, but some may wait for I/O. Verify per-thread scope, quota and interval CPU/run-queue metrics. Do not change affinity or worker counts as an untested fix.

### Case D — Inconsistent process identity

Two status readings labeled PID 410 contain different Tgid or parent identity and a counter falls from 800 to 20. A reset/restart or PID reuse is plausible; reparenting alone can change PPid. The 780-switch decrease is not a valid negative workload rate. Reject the interval, establish lifecycle and stable identity, and collect fresh authorized evidence. PID equality is necessary but not sufficient for general monitoring.

### Case E — Architecture-specific fields absent

An Arm guest omits `vendor_id`, `cpu MHz` and `flags`, but exposes a `Features` field. The parser must not declare the CPU unusable or report all x86 flags false. Confirm `uname -m`, guest topology and supported feature detection. Use architecture-specific documentation and approved application smoke tests later, not binary execution merely to prove a feature.

### Case F — High context-switch count

A task reports 10,000 voluntary switches and 500 nonvoluntary switches after running for hours. The absolute count has no meaningful rate without start/end identity and elapsed interval. Suppose a controlled follow-up observes 50 and 5 additional switches over 5 s; the rates are 10/s and 1/s. Possible explanations include legitimate waiting, synchronization or scheduling competition. Compare throughput, latency, CPU time and workload conditions. Neither rate independently proves a bottleneck.

## 12. Evidence worksheet and compatibility

Use the worksheet after admission and execution, leaving missing values explicitly unavailable. Include UTC timestamps, tool/kernel versions, environment and scope, exact commands or script version/hash if stored, exit statuses, original units, derived calculations, and a sanitized summary. Do not publish identifiers or sensitive values. Record observed snapshots separately from calculated and simulated values.

| Field / check | Raw value + unit | Scope + sample time | Evidence label | Interpretation / limitation |
|---|---|---|---|---|
| Architecture / selected CPU record | | | | Guest versus physical unknown? |
| MemTotal | | | | Compare with `free -b` |
| MemAvailable | | | | Estimate, not guaranteed entitlement |
| SwapTotal / SwapFree | | | | Occupancy only |
| Own Pid/Tgid/PPid | Sanitized identifiers | | | Same live shell? |
| VmSize / VmRSS | | | | Virtual vs resident |
| RSS components | | | | Approximate, shared mappings |
| Threads / allowed CPU list | | | | Per-task eligibility |
| Context switches A/B | | | | Same task, delta only unless elapsed measured |
| Capability key presence | Values omitted | | | No inference of permission |
| Cgroup scope | Verified or unknown | | | No guessed root mapping |
| Cross-check exit status | | | | Success does not prove diagnosis |

| Environment | Likely visibility | Caveat |
|---|---|---|
| Native Linux | Native kernel topology and accounting | Kernel version, hotplug, privileges, actual cgroups |
| VM/cloud guest | Guest CPU and memory view | Physical host, overcommit and placement unknown |
| Container | Shared kernel view, possibly filtered/virtualized | PID namespace, cgroups, mount options and masked files |
| WSL 2 | Linux guest kernel interfaces | Managed guest resource visibility differs from Windows host |
| WSL 1/minimal systems | Some interfaces emulated, absent or differently formatted | Use version-aware documentation or fixtures; do not force access |
| Different CPU architecture | Architecture-specific `cpuinfo` labels | Feature names and topology records not portable |

An inventory is inexpensive relative to many profilers, but repeated reads still consume CPU and can expose metadata. Collect only fields required to answer a question. Avoid high-frequency polling, huge full-host exports and retaining unnecessary raw data. In production a versioned, tested collector with bounded scope is preferable to an ad hoc parser, but enterprise telemetry architecture belongs to later disciplines.

## 13. Engineering applications and trade-offs

| Domain | Example use | Follow-up evidence |
|---|---|---|
| Software/backend | Distinguish virtual reservations from resident worker memory | Repeated workload-aligned RSS, errors, functional progress |
| Data engineering | Check memory availability before choosing processing strategy | Actual workload peak, cgroup budget, I/O and output correctness |
| DevOps/SRE/platform | Document scope before triaging resource alerts | Interval metrics, log correlation, applicable quota/limit |
| ML/MLOps | CPU feature visibility and loader thread count before training | Supported runtime, measured step time, CPU activity and GPU feed |
| Generative AI/agents | Inspect host-side serving workers | Request latency, throughput, GPU memory, errors and limit evidence |
| Cloud/AI infrastructure | Avoid treating visible RAM/CPU as dedicated entitlement | Verified service limits, billed resources and cost per successful workload |

Do not recommend buying RAM, changing instance types or raising resource limits based only on one snapshot. More resources may mask an underlying bug, and smaller allocations may harm correctness, latency or reliability. Establish the constrained resource, validate a controlled hypothesis, and measure the same work before making performance or cost claims. This lesson establishes observation skills, not production remediation authority.

## 14. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Procfs file size zero means no content | Read selected authorized fields; procfs is virtual |
| `/proc/self` always refers to my shell | It refers to the reading process; select the intended live shell |
| Every CPU record describes a physical core | Check logical IDs, topology and guest scope |
| A missing CPU flag proves unsupported hardware | Reporting and runtime detection differ |
| MHz or bogomips measures throughput | Benchmark defined work separately |
| All meminfo fields can be added | Many fields overlap and measure different categories |
| `kB` is always decimal or every field is a size | Interpret these memory labels as KiB; counts have no unit |
| Low MemFree alone proves pressure | Compare available, rates, PSI and workload symptoms |
| MemAvailable is an allocation guarantee | It is an estimate, not cgroup entitlement |
| VmSize is RSS, or VmSize−RSS is swap | Distinct measures; use actual VmSwap semantics |
| Sum worker RSS to get unique RAM | Shared pages may be counted repeatedly |
| Threads equals runnable CPUs | Threads include waiting tasks; verify affinity and interval use |
| Context-switch count is a rate | Use same-task deltas and measured time |
| Capability masks prove permission | Effective set, namespaces and other checks matter |
| Missing means zero | Record unavailable/blocked explicitly |
| All snapshots should match exactly | Check scope, units, time and accounting before interpretation |
| Read-only means privacy-safe | Collect only authorized selected fields |

## 15. Independent exercises (attempt before requesting solutions)

No complete solutions are provided for these independent tasks. Write your reasoning, units, evidence label and uncertainty. Use only admitted read-only commands, not production resources. If live work is unavailable, mark it pending and use the supplied fixtures for analytical practice.

1. **Topology and features.** A guest exposes CPU IDs 0,2,4,6, with package/core pairs `(0,0)`, `(0,0)`, `(0,1)`, `(0,1)`. Calculate represented logical CPUs and distinct package/core pairs. Explain why a missing `avx2` token alone cannot prove the underlying physical processor lacks it.
2. **Units.** Convert `MemTotal: 12582912 kB`, `MemAvailable: 4718592 kB` and `MemFree: 262144 kB` into MiB/GiB and calculate available and free percentages. State what the differences do and do not establish.
3. **Swap and missing fields.** SwapTotal = 4,194,304 kB; SwapFree = 3,145,728 kB. Compute occupied size and fraction. Explain what can be concluded if SwapTotal is zero, or if SwapFree is absent.
4. **Process memory.** VmSize 2,048,000 kB, VmRSS 256,000 kB, RssAnon 192,000 kB, RssFile 51,200 kB and RssShmem 12,800 kB. Reconcile components, convert sizes and explain why the difference between virtual and resident memory cannot prove a leak. Describe how two processes might share file pages.
5. **Task identity and context switches.** Two samples for a verified task 4 s apart have voluntary counters 200 and 260, nonvoluntary 30 and 50. Compute both rates and combined rate. Explain what to do if the task restarts between samples. Describe why leader counters do not represent every thread.
6. **Affinity and capability reasoning.** Expand `0-2,5,8-9`. Explain what the eligible count means; identify additional evidence required to infer quota. Explain why a missing `CapEff` or `Seccomp` key must not be interpreted as zero.
7. **Live inventory.** In an admitted environment run Activities A and B, capture status and sanitized worksheet, independently verify selected units and compare `free` and `ps` snapshots. Explain `/proc/self` versus `$$`. Do not invent values if unavailable. Derive context-switch rates only if you also possess an authorized, independently measured elapsed interval.
8. **AI workload diagnosis.** A worker has RSS 600 MiB, VmSize 5 GiB, 12 threads and a known cgroup limit of 1 GiB; system available RAM is 10 GiB. List three hypotheses, distinguish process from group memory, specify which subsequent observations could reject each, and describe the safe escalation path without changing resource controls.

## 16. Mastery verification and downstream dependencies

Proposed formative gate: explain the three scopes and dynamic procfs model; distinguish per-task versus shared process fields; select architecture-specific fields without overclaiming; calculate KiB conversions, RSS breakdown, available and swap fractions and reset-aware counter rates; interpret CPU lists and capabilities at awareness level; demonstrate safe live own-shell inspection and independent reconciliation when admitted; and defend a diagnostic hypothesis using more than one evidence source.

Pass only when applicable arithmetic and explanations are correct, the worksheet distinguishes observed/calculated/simulated/missing evidence, no unauthorized inspection or changes occurred, and discrepancies are documented instead of hidden. Actual execution remains pending when the environment or command is unavailable. Simulation demonstrates analytical competency only. Safety and live practical gates from the stage overview remain veto conditions; no invented numerical score or automatic learner approval. Revisit prerequisites and retry in an authorized environment if needed.

Next scheduled lesson: `10-free-available-memory-page-cache-and-swap.md` develops memory accounting and reclaim/swap interpretation. Lesson 11 introduces interval memory and paging activity; Lesson 12 connects per-task resource rates; Lesson 19 develops file descriptor inspection; Lesson 23 develops NUMA; Lessons 24–25 develop cgroup and pressure monitoring; Lesson 35 applies these distinctions to OOM and leak hypotheses. Reuse the worksheet in Lab 01 and the health-monitoring toolkit. Do not advance your mastery record merely because a file has been designed.

**Key principle:** A kernel field is evidence about a defined scope at a particular time. Understand its meaning, units and limitations before making an engineering decision.
