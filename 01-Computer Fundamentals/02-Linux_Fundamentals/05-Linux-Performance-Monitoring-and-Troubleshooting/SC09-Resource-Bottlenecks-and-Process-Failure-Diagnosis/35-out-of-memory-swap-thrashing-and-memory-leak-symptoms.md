# 35 — Out-of-Memory, Swap Thrashing and Memory Leak Symptoms

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`  
**Scheduled file:** 35/66  
**Learning mode:** Theory → worked diagnostic evidence → bounded observation → independent investigation → mastery verification.

## 1. Purpose and learning outcomes

A job becomes slow, a service disappears, or an application reports that it cannot allocate memory. These are three different symptoms. They may originate in the same memory constraint, but they may also have unrelated causes. Your objective is to locate the relevant memory boundary, explain the mechanism, collect evidence from the correct scope and verify a safe response. Do not try to cure a symptom simply by adding RAM, adding swap or restarting a process.

After this lesson, you should be able to:

- Explain memory exhaustion, page reclamation and the cost of repeated paging.
- Distinguish host-wide kernel OOM, memory-cgroup OOM, application allocation failure and GPU allocation failure; recognize userspace pressure-based termination as an additional possibility.
- Interpret memory headroom, swap occupancy, paging rates, process RSS, cgroup counters, PSI and correlated logs without confusing their scopes.
- Explain why high swap occupancy, low free RAM, a high RSS or exit status 137 does not establish a diagnosis.
- Investigate memory growth over comparable work cycles, distinguish a leak hypothesis from caching, allocator retention and rising workload demand, and design a discriminating test.
- Recommend authorized, evidence-based mitigation, escalation and recovery verification without creating actual memory exhaustion.

### 1.1 Prerequisite check

| Upstream material | Reuse | Self-check |
|---|---|---|
| Stage 0 `05-Memory-Architecture-and-Hierarchy/`, `09-Operating-System-Memory-Management/` | RAM, virtual memory, pages, working set, faults | Why can virtual memory exceed physical RAM? |
| Stage 0 `08-Operating-Systems-and-Process-Management/`, `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Process lifecycle, signals, scope and isolation | Is a killed process necessarily a victim of OOM? |
| Linux module 01 | Bash, exit status, safe private workspace | Can you capture an exit code without overwriting it? |
| Linux module 02 | Limits, cgroups, journal, backup and recovery | Can a container reach its memory limit with free host RAM? |
| Linux modules 03–04 | Reliable evidence, timestamps, remote authorization | How will you record missing values and correlate observations? |
| Module 05 lessons 09–12, 24–25, 29 | Memory accounting, vmstat, pidstat, cgroups, PSI, GPU memory | Explain RSS, MemAvailable, swap traffic, `oom_kill`, `some`/`full` and VRAM occupancy. |
| Module 05 [lesson 34](34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | Resource constraint classification and matched experiments | Why does a memory-bandwidth bottleneck not necessarily imply exhaustion? |

If a check fails, revise the exact upstream topic before live work. Study simulated cases first if any practical admission gate is unresolved. No programming language, ML framework, GPU or paid infrastructure is required. Deep allocator internals, language-specific heap profiling, production configuration changes, accelerator optimization and distributed training belong to later curriculum units.

## 2. The mental model: memory demand versus effective capacity

Imagine a desk with enough space for the pages you frequently need. Unused pages can be stored elsewhere; retrieving them takes time. If you constantly replace a needed page with another needed page, little useful reading gets done. Linux has much more sophisticated memory policies, but this captures why capacity and repeated movement matter.

```text
Application requests virtual memory
                 |
                 v
Allocation / address-space policy (allocator, limits, commitment)
                 |
          page access / fault
                 |
                 v
     RAM: anonymous pages | file-backed pages | kernel charges
                 |
        eligible reclaim / writeback / swap
                 |
                 v
    progress continues OR repeated stalls OR allocation cannot proceed
                                           |
                              possible failure / OOM action
```

This is a conceptual flow, not a universal kernel call sequence. A program may reserve virtual address ranges without making every page resident. Accessing a page can trigger a page fault so the OS can provide or map it. Minor faults do not require fetching a page from storage; major faults generally require I/O to resolve a missing page. An allocation may fail before a page is touched, and particular allocations may fail without invoking the OOM killer.

**Working set** means the pages needed actively during a particular period. Its size changes with the workload. A large dataset on disk does not imply that every byte must be in RAM simultaneously. Streaming small batches can reduce the active working set; a larger batch may improve compute efficiency but require more memory.

**Effective capacity** is what the workload can actually use under its current operating conditions. Consider host capacity, virtual machine allocation, cgroup hierarchy, process limits, NUMA or permitted memory nodes, pinned/unevictable pages, reclaim costs and device-specific capacity. The effective constraint can change over time. The installed RAM number is not a guaranteed allocation budget.

### 2.1 What reclaim does and why it can become expensive

The OS can recover some memory by discarding clean file-backed cache pages that can be fetched again. Modified file-backed pages may need writeback before eviction; eligible anonymous pages may be transferred to swap when available. Not every page is reclaimable or swappable. Compressed RAM swap and compressed swap caches can alter the physical I/O path. Memory management also uses background reclaim and, when necessary, allocation-path reclaim. The latter may delay useful application work.

A healthy system often uses otherwise idle RAM for cache. Reclaim may be entirely normal when a new task starts. Pressure becomes an engineering concern when resource scarcity causes material delays, throughput loss, repeated failures or threatens reliability.

| Condition | Meaning | What it does not prove |
|---|---|---|
| High memory occupancy | Many bytes are currently accounted for | Shortage, leak, or slow application |
| Low `MemFree` | Little RAM is completely unused | Little reclaimable capacity |
| Low `MemAvailable` | Kernel estimates limited room for new work without swap | That a particular process will fail immediately |
| Memory pressure | Work is stalled by memory scarcity | Which allocation or process is responsible |
| Memory exhaustion | Relevant allocation demand cannot be met under existing constraints | That all physical RAM is occupied or that the kernel killed a process |
| Memory bandwidth/latency constraint | Data movement or access delays limit useful execution | Capacity exhaustion or swap activity |

## 3. Out-of-memory conditions: identify the failure domain

OOM means out of memory, but the name is used for several failure mechanisms. First ask: *whose memory, which limit, which action, which process and when?*

### 3.1 Host-wide kernel OOM

Under severe allocation pressure, after applicable reclaim and retry attempts fail, Linux can invoke its OOM machinery. It may select a victim to release resources. Selection depends on the relevant allocation domain, task eligibility, memory accounting, policy and OOM score adjustments; it is not simply the last allocator or the largest process. Some allocation contexts have more restricted eligible memory than the entire machine. Some failures return an error rather than triggering OOM killing.

A kernel OOM kill may terminate a service or worker abruptly, bypassing normal application cleanup. Memory release may help the remaining workloads, but it does not prove the original problem has been solved. The victim can be a symptom of pressure created elsewhere.

Useful evidence: time-matched kernel records describing the allocation constraint and victim, PID identity, boot identity, host memory history, swap and reclaim evidence, workload progress, and relevant cgroup membership. Kernel log formats vary. A current `free` reading taken after a process was killed may look healthy because the victim's resources were released.

### 3.2 Cgroup-specific OOM and pressure before OOM

A cgroup is a hierarchical resource-accounting and control boundary. A container or systemd service may use less memory than a host can supply. A workload can encounter its own limit or an ancestor's limit even when the host still has substantial available RAM.

```text
Host usable RAM:                    16 GiB (ILLUSTRATIVE)
  Other workloads + system
  Parent allocation / shared constraints
     Training worker cgroup:
         memory.max:               512 MiB
         memory.current:           448 MiB
         Arithmetic difference:      64 MiB
```

The 64 MiB is only a snapshot subtraction, not a promise that another 64 MiB allocation will succeed. Sibling use at an ancestor, reclaim, competing charges and accounting scope affect the result.

| cgroup v2 file | Meaning and unit | Diagnostic significance |
|---|---|---|
| `memory.current` | Bytes charged to group and descendants | Includes more than one process's RSS |
| `memory.high` | Reclaim/throttling boundary in bytes or `max` | Repeated breaches can slow the job; exceeding this boundary does not itself trigger kernel OOM killing |
| `memory.max` | Hard memory boundary in bytes or `max` | If charges cannot be reduced sufficiently, eligible allocations can trigger cgroup OOM; temporary excess can occur |
| `memory.events` | Event counters including `high`, `max`, `oom`, `oom_kill` | Generally hierarchical; compare deltas and confirm mount options |
| `memory.events.local` | Counters for local events, if available | Helps distinguish descendant events; not a standalone causal record |
| `memory.stat` | Named memory categories and activity counters | Compare `anon`, `file`, `kernel` where present; do not sum overlapping subcategories |
| `memory.swap.current` | Swap bytes charged to group and descendants | Occupancy, not transfer rate |
| `memory.swap.max` | Swap hard boundary in bytes or `max` | May prevent additional swap charges even when host swap has room |
| `memory.pressure` | Group memory PSI, where supported | Time stalled by memory scarcity within this scope |

Read values, never write them in this lesson. `max` is a literal indicating no limit at that interface; it does not mean the host or ancestor provides unlimited RAM. A cgroup v1 or hybrid environment uses different interfaces and may not expose the same evidence. Do not substitute v2 interpretations for v1 counters.

#### Reading event counters correctly

- `high`: counts events associated with exceeding the high boundary and throttling/direct reclaim. It is not a duration or a count of killed processes.
- `max`: records attempts around the hard limit; reclaim may allow work to continue.
- `oom`: records eligible allocation situations near failure at the limit; not every failure invokes this path.
- `oom_kill`: counts processes in the group killed by an OOM killer in the kernel's OOM accounting, including victims of global OOM. It does not by itself identify the triggering limit.
- `oom_group_kill`, if exposed: group OOM occurrences, not the same as victim count. Group-kill behavior can be configured; do not assume every service process dies together.

Counters may be historical, hierarchical and reset when a cgroup is recreated. Compare the same group identity and boot over a known interval. A negative difference or changed identity invalidates a naïve delta. Obtain time-matched logs, victim identity and local/ancestor limit evidence to distinguish a local cgroup OOM from a global OOM victim belonging to that group.

### 3.3 Application allocation failure without kernel OOM kill

An application requests memory from a language runtime or allocator. The request can fail because of a process address-space/data limit, commitment policy, allocator constraints, mapping-count limits or inability to obtain suitable memory. The runtime may raise an exception, return an error, reject a request or exit. A handled failure can leave the process running.

For example, a C library allocation may report `ENOMEM`; a higher-level runtime may report an out-of-memory exception. These are examples of error reporting, not programming prerequisites. Linux can permit virtual allocations under overcommit and later encounter pressure when pages are used. Conversely, restrictive policies or process limits may reject allocation while host `MemAvailable` looks adequate.

Look for the exact error, requested allocation, runtime and scope, process limits and time-aligned memory evidence. No kernel OOM event is required for every application allocation failure. Absence of an event is not proof that it never happened if evidence is incomplete.

### 3.4 GPU allocation failure

An AI workload can run out of device memory while CPU RAM remains available. For a discrete GPU, device memory is a distinct resource with its own allocations, reserved pools, runtime constraints, partitions and visibility. Integrated or unified-memory architectures can share system memory, so verify the actual memory architecture before interpreting capacity. GPU memory occupancy is not compute utilization or memory bandwidth. Depending on the runtime, a request can fail because usable device memory is insufficient, the allocator cannot satisfy the requested layout or another workload holds memory. Even a displayed free-memory number is not a guarantee of allocatability.

Use the actual device/runtime error and, when authorized and supported, device-scoped memory telemetry. Reuse SC08; a visible device is not proof of working compute. No GPU is necessary for this lesson: analyze the simulated case below. Do not reset a device, empty another workload's allocations, install drivers or create a GPU OOM to learn this topic.

### 3.5 Other termination mechanisms and exit status

A supervisor, administrator or userspace pressure-management service can also terminate a process. On some systemd systems, `systemd-oomd` uses cgroup v2 and PSI to act before kernel OOM. Its journal is a different evidence source from kernel OOM logs. Not all Linux systems run it.

Bash commonly reports status 137 for a child terminated by signal 9 (128 + 9), and status 143 for signal 15 (128 + 15). But an application can also explicitly exit with those numbers, and orchestration tools may expose a different result format. SIGKILL has multiple possible senders. **137 is not an OOM diagnosis.** Confirm actual signal/exit metadata, timestamps and cause through authorized records. Never reproduce a kill merely to test this conclusion.

| Scenario | Evidence that would support it | Critical discriminator |
|---|---|---|
| Host-wide kernel OOM | Kernel OOM record, matching victim and global allocation constraint | Actual OOM domain and time, not post-kill free RAM |
| Cgroup kernel OOM | Cgroup-limit-related kernel record, matching victim, relevant group/ancestor events | Which memory boundary triggered the OOM? |
| Application allocation failure | Exact allocator/runtime error, request size, process limits | Failure without assuming a kernel kill |
| GPU allocation failure | Device-specific allocation error, scoped device metrics | Device vs host memory and runtime constraints |
| Userspace or other termination | Supervisor/audit/oomd event with matching identity | Sender or policy, not exit code alone |

## 4. Swap and thrashing

Swap provides backing for eligible pages that need not remain resident. The total configured swap capacity and used swap capacity are not measures of current traffic. A page may remain in swap while active memory demand is low. A system with no configured swap can still experience severe memory pressure, repeated file-page refaults, reclaim stalls and OOM.

**Swap thrashing** describes repeated costly page movement when the active working set exceeds usable resident capacity enough that useful work suffers. The system may evict pages that are soon needed again. The same logical operation takes longer because the process waits or spends CPU time on memory management instead of progressing.

```text
Need page A -> fault -> reclaim page B -> load A -> use A
Need page B -> fault -> reclaim page A -> load B -> use B
                         ... repeated ...
    Result: many costly paging/reclaim operations, little useful progress
```

This diagram is illustrative. Real systems may also refault file-backed pages without swap traffic, use zram (compressed RAM-backed block storage) or zswap (compressed cache for swap pages), and incur CPU overhead rather than conventional disk waits. Distinguish the mechanism before assigning the label. A burst of swap-out during normal reclaim or swap-in during resuming a cold process does not prove thrashing.

### 4.1 Three measurements to combine

1. **Occupancy:** `free -b` reports swap total/used/free. Cgroup `memory.swap.current` gives a separate scoped gauge. This says how much is stored, not how fast pages move.
2. **Activity:** interval `vmstat` fields `si` and `so` report swap-in/out rates (check installed manual and actual units). `/proc/vmstat` counters `pswpin`, `pswpout` count swapped pages; use compatible deltas and base page size to estimate transferred page bytes, not physical disk throughput.
3. **Impact:** memory PSI, major-fault activity, reclaim/refault patterns, wall time, throughput and latency help establish whether repeated paging is hurting useful work. Device latency, CPU time and logs can distinguish competing mechanisms.

For `vmstat`, the initial rate/CPU report is commonly averaged since boot; process and memory columns are snapshots. Later reports describe the specified intervals. Use `vmstat 1 4` for the initial row plus three interval observations. Do not interpret its `wa` column as disk latency or attribute system-wide swap traffic to one process without corroboration.

### 4.2 Worked swap comparison (SIMULATED)

Assume an authorized fictional VM; three 1-second intervals with the same workload, rates in KiB/s, swap used in MiB, memory PSI `some` calculated from cumulative interval deltas. These are selected fields, not a literal utility output.

| Interval | Swap used (MiB) | si (KiB/s) | so (KiB/s) | Memory some (%) | Completed records/s |
|---|---:|---:|---:|---:|---:|
| Baseline 1 | 1024 | 0 | 0 | 0 | 100 |
| Baseline 2 | 1024 | 0 | 0 | 0 | 102 |
| Baseline 3 | 1024 | 0 | 0 | 0 | 98 |
| Incident 1 | 1100 | 16384 | 94208 | 35 | 28 |
| Incident 2 | 1100 | 24576 | 24576 | 52 | 20 |
| Incident 3 | 1100 | 32768 | 32768 | 48 | 18 |

**CALCULATED:** baseline mean = (100 + 102 + 98)/3 = 100 records/s. Incident mean = (28 + 20 + 18)/3 = 22 records/s. Reduction = (100 − 22)/100 × 100 = 78%.

Incident swap-in total across these equal one-second intervals = 16 + 24 + 32 = 72 MiB; swap-out = 92 + 24 + 32 = 148 MiB. Approximate net change = 76 MiB, matching this simplified fixture. Real swap occupancy changes need not reconcile exactly with page traffic because pages may be freed, swap slots retained, accounting windows differ and compression changes backing. The example is not a physical disk benchmark.

**HYPOTHESIS:** repeated paging contributes to the slowdown. The second and third incident rows are especially instructive: swap occupancy is constant while traffic remains active. Check the affected process's faults/progress and scoped pressure; verify the backing path and competing CPU or storage contention. A controlled, equivalent-output test with a smaller working set would strengthen or weaken this explanation. Do not attempt to recreate the incident by forcing swap.

### 4.3 Calculate page rates and PSI

**ILLUSTRATIVE:** on a system with a 4096-byte base page, `pswpin` increases from 120000 to 124096 over 4 actual seconds.

- Delta = 4096 pages.
- Page rate = 4096 / 4 = 1024 pages/s.
- Logical byte rate = 1024 × 4096 = 4,194,304 B/s = 4 MiB/s.

Use `getconf PAGESIZE` for the local base page size if supported; record the returned byte value and status. Do not assume 4 KiB universally. This describes counter-accounted page traffic, not necessarily device bytes/s.

For memory PSI, `some` represents periods when at least one task is memory-stalled, while `full` represents periods when all non-idle tasks in scope are simultaneously stalled by memory scarcity. `avg10`, `avg60`, `avg300` describe recent averages on different horizons; `total` accumulates microseconds. A custom interval fraction is:

```text
stall percentage = (total_end - total_start) / (elapsed_seconds * 1,000,000) * 100
```

Example: delta 300000 microseconds over 10 s means 0.3/10 × 100 = 3%. This is not 3% of RAM occupied, nor is it necessarily identical to `avg10`. Missing PSI is unknown, not zero. A memory PSI stall does not uniquely identify swap or a leak. Correlate with I/O PSI and workload results if applicable; pressure fractions across resources can overlap and should not be blindly added.

## 5. Memory leaks and competing explanations

A memory leak occurs when resources that should have been released remain allocated or retained beyond their intended lifetime. In manual memory management, an allocation might become unreachable without being freed. In managed runtimes, retained references can keep objects alive despite garbage collection. This lesson requires reasoning about lifetime, not implementing a language-specific allocator or profiler.

A growing RSS is a symptom, not a definition of a leak. RSS approximates resident mappings, including shared pages. A program may retain legitimate caches, reserve virtual address space, keep reusable allocator arenas, expand input size, process more concurrent work or have pages newly faulted into RAM. Even after an object is freed, the allocator may retain memory for reuse instead of immediately returning it to the OS. Conversely, a leak may not immediately increase RSS if pages are swapped out or not yet touched.

### 5.1 Compare memory measurements by scope

| Metric | What it represents | Limitations |
|---|---|---|
| `VmSize` / VSZ | Virtual address-space size | Not physical memory demand or committed resident bytes |
| `VmRSS` / RSS | Resident memory estimate | Shared pages counted in more than one process; approximate |
| `VmHWM` | Peak resident estimate since relevant process accounting origin | Peak, not current memory |
| `RssAnon`, `RssFile`, `RssShmem` | Types of resident mappings | Not an ownership or object-lifetime report |
| `VmSwap` | Swap for private anonymous memory | Excludes shared-memory swap; not all process-associated swap |
| PSS in `smaps_rollup`, if supported | Proportional share of resident mappings | More costly to collect; permission and coverage limitations |
| cgroup `memory.current` | Charged group memory including descendants | Not the sum of selected process RSS values |
| `memory.stat` categories | Group memory categories and activity | Some entries overlap; unit depends on key |

`/proc/PID/status` labels these common size fields `kB`, conventionally 1024-byte units. `ps rss,vsz` reports KiB in the documented procps implementation. Check actual output and tool version. Do not read another user's mappings, environment or memory. Prefer selected numeric fields; detailed `smaps` can expose mapped paths and impose overhead.

### 5.2 Lifetime reasoning: measure at consistent boundaries

Suppose a worker should process a batch and release temporary buffers before starting the next batch. A useful comparison samples the post-batch memory after a consistent warm-up and a defined quiet point, not one sample during a large batch and another after cleanup. Record batch size, workers, request count, concurrency, output correctness, cache configuration, process start identity, input characteristics, interval and pressure.

**SIMULATED:** identical batches of 100 records. Post-batch RSS measured at comparable quiet points, in MiB. No restart or workload-size change.

| Batch completed | Worker A | Worker B | Worker C |
|---:|---:|---:|---:|
| 0 | 100 | 100 | 100 |
| 1 | 180 | 140 | 180 |
| 2 | 200 | 180 | 160 |
| 3 | 200 | 220 | 180 |
| 4 | 200 | 260 | 160 |
| 5 | 200 | 300 | 180 |

```text
ILLUSTRATIVE pattern (not measured):
A: 100 -> 180 -> 200 -> 200 -> 200 -> 200  plateau
B: 100 -> 140 -> 180 -> 220 -> 260 -> 300  continuing growth
C: 100 -> 180 -> 160 -> 180 -> 160 -> 180  bounded variation
```

A may be warming a bounded cache or allocator pool. B is a stronger leak candidate, but unbounded legitimate caching or a growing internal index could produce the same shape. C shows bounded variation in the observed interval. None proves absence or presence of a leak on its own.

**CALCULATED:** B's observed increase = 300 − 100 = 200 MiB over 5 batches = 40 MiB/batch = 0.4 MiB/record (500 records). This is an observed-pattern calculation from simulated inputs, not a measurement of leaked bytes. If growth remained linear, it would predict another 200 MiB after five identical batches, but this extrapolation is uncertain and must not be tested until OOM.

### 5.3 Hypotheses and controlled discrimination

| Hypothesis | Prediction | Safe discriminating evidence/test |
|---|---|---|
| Retention/leak | Retained live data grows after comparable completed work | Later code/runtime-specific retained-object or allocation evidence; bounded repeated inputs; compare known corrected implementation when available |
| Bounded cache | Growth slows after population, cache hit behavior changes | Same repeated keys, documented cache limit/eviction; compare a controlled smaller-cache setting in an authorized fixture only |
| Unbounded cache | Growth follows distinct keys or accumulated entries | Compare same record count with repeated vs distinct keys; check intended retention contract |
| Allocator reuse or fragmentation | Live data falls but RSS may remain high | Compare runtime-reported live allocations with RSS/PSS; do not force global reclaim |
| Higher workload demand | Memory tracks larger batch or more in-flight work | Match input size and concurrency; reduce one variable while preserving equivalent output |
| File-backed mapping/cache growth | File-related memory categories rise | Compare file/anonymous categories and mapped-workload characteristics, without reading private mapping names |
| Multiple processes | Group charge rises while one worker looks stable | Confirm group membership and owned worker identities; examine comparable group/category and selected process evidence |

A legitimate cache can itself become an operational defect if its retention policy is inappropriate for the available capacity. The causal question is whether the retained resources are required and bounded under the intended workload. A plateau during a short run does not rule out a slower leak or later input-dependent growth. For a verified code-level leak, seek evidence about object lifetime or unreleased allocation and a controlled fix that removes the unintended retention while preserving behavior. Linux RSS alone cannot supply that proof.

## 6. Diagnostic toolkit: combine observations, not commands

Reuse previous lessons for syntax depth. These commands are read-only observations in admitted scopes, except for the separate local worksheet that performs arithmetic on invented data. No installation or privilege escalation is required. If a command is absent, blocked or has different options, consult the installed manual, record the limitation and use the corresponding fixture.

| Observation | Command or interface | Interpretation / limitation |
|---|---|---|
| Memory snapshot | `free -b` | Bytes, system-visible scope; available is an estimate; not container entitlement |
| Selected memory fields | `grep -E '^(MemTotal|MemFree|MemAvailable|Cached|SwapTotal|SwapFree|CommitLimit|Committed_AS):' /proc/meminfo` | Size fields in kernel kB units; commitment is not RSS |
| Activity | `vmstat 1 4` | First row versus three interval rows; si/so rates, r/b snapshots; check units |
| Own shell memory | `ps -p "$$" -o pid,ppid,rss,vsz,stat,comm` | Exact PID; RSS/VSZ in KiB, snapshot; no command arguments |
| Selected own process fields | `grep -E '^(VmSize|VmRSS|VmHWM|RssAnon|RssFile|RssShmem|VmSwap|Threads):' /proc/$$/status` | Approximate sizes, fields may be absent |
| Process limits | `cat /proc/$$/limits` | Current shell's limits, not necessarily those of the incident process; inspect privately |
| Per-task faults | `pidstat -r -p "$p" 1 3` | sysstat; `p` must be a still-living authorized owned PID with verified identity; faults/s and memory fields; skip if unsupported |
| PSI | `cat /proc/pressure/memory` | System-visible pressure; use scoped cgroup file for group diagnosis |
| Page movement | `grep -E '^(pswpin|pswpout) ' /proc/vmstat` | Cumulative page counts; two comparable snapshots and actual elapsed time required |
| Group scope | `cat /proc/self/cgroup`; `findmnt -t cgroup2` | Map membership against mount root and namespace; do not assume a root path represents workload |
| Group counters | selected files under verified group directory | Read only approved group and ancestors; do not recursively collect other tenants |
| Historical logs | time-bounded `journalctl` in authorized private VM | Kernel, service and optional oomd sources; missing logs ≠ no OOM |
| GPU memory | supported vendor query from lesson 29/32 | Device-specific occupancy; no live requirement, not host memory |

For `grep`, status 0 means a match, 1 means no match, and an error is normally 2; absence of individual keys is possible even when other keys match. For commands, capture exit status immediately, record missing fields and validate output. `pidstat -r` includes minor/major fault rates, VSZ/RSS and possibly `%MEM`; verify its version and interval scope. Major faults can reflect ordinary file reads, not only swap.

### 6.1 Cgroup and log inspection workflow

Use lesson 24's namespace-aware cgroup mapping. Inspect mountpoint **and mount root** (e.g. `findmnt -t cgroup2 -o TARGET,ROOT` if the installed utility supports those fields; alternatively inspect relevant authorized mountinfo). Match the target's membership to that hierarchy, including the correct namespace and owner-approved group. Never concatenate an arbitrary incident PID's path to `/sys/fs/cgroup` and assume it is correct. If the mapping or access cannot be verified, leave group evidence unavailable. Do not traverse outside authorized scope. Capture `memory.current`, `memory.max`, `memory.high`, selected event keys, `memory.swap.current` and pressure where available; use comparable before/after samples. If a group disappears after exit, do not substitute a new group with the same name.

For kernel and service logs, use a verified incident interval and boot. The following are **syntax examples**; replace the quoted symbolic values with authorized, known timestamps and a specific owned test unit name. Do not run literal placeholders or query production journals without approval.

```text
journalctl -k -b --since "$start" --until "$end" -n 50 --no-pager --utc
journalctl -u "$unit" -b --since "$start" --until "$end" -n 50 --no-pager --utc
journalctl -u systemd-oomd.service -b --since "$start" --until "$end" -n 50 --no-pager --utc
```

The first restricts to kernel records and current boot, the second to a known unit, the third to the userspace OOM service if relevant and authorized. Use explicit timestamps including timezone, and a verified boot selector for historical incidents; `--utc` affects output presentation. `-n 50` bounds returned records but can omit earlier causal events; if authorized, refine the window rather than interpreting omissions as absence. `--no-pager` avoids interactive paging. No `sudo`, log clearing, service restart or security-policy change. The unit name and timestamps are intentionally not assigned here because no actual incident exists. Preserve relevant raw evidence privately; redact personal paths, payloads, command arguments and identifiers from shared reports. Do not publish memory dumps.

A trustworthy incident timeline aligns process start identity (PID alone can be reused), membership, boot, timestamp, exit metadata, progress and resource measurements. Time correlation supports a hypothesis; it is not automatically causal. Monitoring after a restart cannot reconstruct missing pre-incident evidence.

## 7. Guided diagnostic cases

All cases are **SIMULATED**; numbers and log summaries are constructed for learning, not observations from your machine. Worked answers illustrate reasoning. Do not recreate a failure in a live environment.

### Case A — roadmap Fixture B: pressure, not confirmed OOM

The same fictional cgroup over ten seconds:

```text
cpu.max:          50000 100000
cpu.stat:         nr_periods 100 -> 120; nr_throttled 10 -> 20
memory.current:   402653184 -> 469762048 bytes
memory.max:       536870912 bytes
memory.events:    high 3 -> 8; max 1 -> 1; oom 0 -> 0; oom_kill 0 -> 0
memory PSI some:  total 1000000 -> 1300000 microseconds
memory PSI full:  total 100000 -> 120000 microseconds
```

**CALCULATED:** memory.current = 384 → 448 MiB (divide by 1,048,576); limit = 512 MiB. Snapshot headroom = 512 − 448 = 64 MiB; occupancy = 448/512 × 100 = 87.5%. High events increased by 5. No observed increment in max, oom or oom_kill. `some` delta = 300000 μs / 10,000,000 μs = 3%; `full` delta = 20000 / 10,000,000 = 0.2%. CPU quota = 0.5 CPU equivalent. Throttled periods increased by 10 of 20 counted periods = 50% of counted periods, not 50% of CPU time lost.

**Interpretation:** high-boundary/reclaim activity and some memory stall are present in the supplied evidence. CPU throttling is a separate competing or contributing constraint. There is no new OOM kill in this window. Without progress and a controlled test, we cannot quantify which constraint is more important. Inspect matched progress, effective ancestor limits, memory categories and CPU evidence. Change a single workload variable only in an approved, bounded comparison. Do not modify `memory.high` or `cpu.max` to prove a point.

### Case B — host OOM versus group OOM

| Evidence at comparable times | Host case | Group case |
|---|---|---|
| Host MemAvailable before failure | 80 MiB | 6 GiB |
| Group current/max | 700 MiB / max | 510 MiB / 512 MiB |
| Relevant `oom_kill` delta | 1 | 1 |
| Kernel log summary (fictional) | System-level allocation failure; victim worker A | Memory-cgroup constraint; victim worker B in specified hierarchy |
| Exit metadata | SIGKILL | SIGKILL |

The log summary and scope are the discriminators, not the identical `oom_kill` increments. For host case, verify global domain and contributing workloads; for group case, identify the relevant limit/ancestor. The host case's `max` does not exclude a parent restriction in reality; the fictional log supplies the domain here. Both require a time and identity match. If the kernel log were missing, the appropriate finding would be *OOM victim suspected; triggering domain unresolved*. Do not fabricate a log to close the gap.

### Case C — allocation failure without termination

A fictional service reports `ENOMEM` for a request, catches the failure and continues responding to other requests. Its authorized limit snapshot indicates a 512 MiB address-space limit and virtual size already at 490 MiB. The request needs 64 MiB of additional address space. Host available RAM is 4 GiB and no matching OOM kill is reported.

**CALCULATED:** simplified address-space demand = 490 + 64 = 554 MiB, greater than the stated limit by 42 MiB. **HYPOTHESIS:** process address-space limit prevents the request. Check the exact limit at the incident time and allocation semantics (an allocator may reuse existing space, so the calculation only applies to the stated additional-address-space need). Do not conclude that buying physical RAM resolves the limit. Other allocation policies or mapping constraints remain possible.

### Case D — GPU OOM with ample CPU RAM

A fictional training worker reports a device allocation failure requesting 768 MiB of new device allocation. The device reports 8192 MiB total and 7680 MiB used in a nearby sample. Host available RAM is 10 GiB.

**CALCULATED:** displayed occupancy = 7680/8192 × 100 = 93.75%; arithmetic total-minus-used difference = 512 MiB (not necessarily reported free memory; reserved capacity may also matter). Requested additional 768 MiB exceeds that snapshot difference by 256 MiB. **HYPOTHESIS:** device-memory capacity or allocator constraints. Verify correct GPU/partition, timing, runtime allocation versus reserved memory, and owned workload. A later smaller-batch comparison may be appropriate if the workload contract permits it and output/model requirements are checked. No GPU operation is required now. Do not equate 93.75% memory occupancy with 93.75% GPU activity.

### Case E — unexplained termination

A fictional job wrapper reports `137`. The host is now quiet, the cgroup was removed, and the logs are unavailable. No other evidence is provided.

Correct answer: **PENDING / BLOCKED** for cause verification. The number is compatible with SIGKILL in some shells but not proof of it or OOM. Request supervisor metadata, prior telemetry, authorized kernel/service logs and job identity. Do not restart indefinitely or increase memory limits based on this number alone.

## 8. Hands-on guided activity — bounded observation, not an OOM experiment

### 8.1 Admission and safety

Follow Module 00 G3 safety and G4 live-lab admission. Prefer an approved disposable local Linux VM, ordinary non-root user, private shell and local Linux filesystem. Native Linux/WSL/container read-only observations are permitted only when their scope is authorized and the relevant limits are known; shared server access alone is not permission. No GPU, memory stressor, Python, compiler, package installation or service change is needed.

For this read-only lesson, no large allocation, swap manipulation, cache dropping, induced paging, limit change or new test service is allowed. Use one collector at a time, one sequence of three one-second interval samples, at most three short repeat trials if authorized. A collector has its own overhead; record it as unmeasured if a controlled comparison cannot be made. If the system already shows concerning pressure, degraded responsiveness, unexpected errors or unknown resource scope, stop and use the fixtures. Do not attempt to collect more evidence by stressing an unstable machine. Use a private admitted workspace with enough free bytes/inodes and no personal files; capture selected fields only, and keep logs bounded. Check current resource headroom and owner's limits manually before execution.

### 8.2 Guided read-only snapshot

Run only in a dedicated admitted Bash shell, not as root. First predict each output. This block performs observations only, writes no files and starts no persistent processes. Each command reports its own exit status; the labels use a timestamp before the command, not a claim of simultaneous sampling. If a required tool is missing or an observation fails, stop the sequence and record the missing evidence. No live output is supplied here.

```bash
# Run only after manual admission and resource/scope checks.
lab_uid=$(id -u) || exit 1
if [ "$lab_uid" -eq 0 ]; then
    printf 'Refusing root lab\n' >&2
    exit 1
fi
export LC_ALL=C
observe() {
    date -u +%FT%TZ || return 1
    printf 'Command:'; printf ' %q' "$@"; printf '\n'
    local rc
    if "$@"; then rc=0; else rc=$?; fi
    printf 'exit_status=%s\n' "$rc"
    return "$rc"
}
for tool in date free vmstat ps grep cat; do
    command -v "$tool" >/dev/null || { printf 'Unavailable: %s\n' "$tool"; exit 1; }
done
observe free -b || exit 1
observe grep -E '^(VmSize|VmRSS|VmHWM|RssAnon|RssFile|RssShmem|VmSwap):' \
    "/proc/$$/status" || exit 1
observe ps -p "$$" -o pid,ppid,rss,vsz,stat,comm || exit 1
if [ -r /proc/pressure/memory ]; then
    observe cat /proc/pressure/memory || exit 1
else
    printf 'Memory PSI: unavailable (not zero)\n'
fi
observe vmstat 1 4 || exit 1
observe free -b || exit 1
```

The `observe` function uses quoted argument forwarding, records the command result, and returns that status. The `if` condition permits explicit handling of nonzero exits; it does not claim a diagnostic success just because execution succeeded. Shell identity is known because `$$` is this dedicated Bash process; the observations describe this shell, not every process using the system. `grep` may omit fields that your kernel does not support. `vmstat` reports intervals for activity fields, and the first row is not the active sample baseline. Inspect all units and save sanitized selected values by hand. Before a repeated run, check tool versions (`free -V`, `vmstat -V`, `ps --version` where documented) and verify the same scope. If syntax differs, do not improvise unsafe alternatives.

Optional read-only cgroup observation: apply §6.1 after the mapping is approved. Do not open other tenants' group files. Optional owned-process fault observation: use `pidstat -r -p "$p" 1 3` only if the intended already-running owned process is expected to remain alive and identity is verified. No process creation is required; when unavailable, use §7. None of these readings proves a leak in your machine. Stop on failure or pressure. There are no persistent children or files to remove from the snapshot block; let each collector return or interrupt its foreground command and confirm exit before closing your shell.

### 8.3 Analyze a bounded synthetic trend using existing AWK skills

This exercise calculates memory growth from a tiny inline **SIMULATED** dataset. It allocates no workload-sized memory and intentionally does not produce a leak. It is a data-analysis exercise, not a memory-pressure benchmark. Run only in the same admitted ordinary-user Bash shell if `awk` is already installed. A conceptual route is to calculate manually.

```bash
lab_uid=$(id -u) || exit 1
if [ "$lab_uid" -eq 0 ]; then exit 1; fi
command -v awk >/dev/null || exit 1
LC_ALL=C awk '
BEGIN { FS=","; n=0; bad=0 }
NR==1 { if ($0 != "batch,rss_mib") bad=1; next }
NF!=2 || $1 !~ /^[0-9]+$/ || $2 !~ /^[0-9]+$/ { bad=1; next }
{
    if ($1 != n) bad=1
    if (n==0) first=$2
    last=$2; n++
}
END {
    if (bad || n!=6) { print "Invalid fixture" > "/dev/stderr"; exit 2 }
    printf "SIMULATED: growth_mib=%d, growth_per_batch_mib=%.1f\n", last-first, (last-first)/(n-1)
}' <<'DATA'
batch,rss_mib
0,100
1,140
2,180
3,220
4,260
5,300
DATA
rc=$?
printf 'exit_status=%s\n' "$rc"
if [ "$rc" -ne 0 ]; then exit "$rc"; fi
```

Expected output (**CALCULATED from simulated inputs**, not an execution claim):

```text
SIMULATED: growth_mib=200, growth_per_batch_mib=40.0
exit_status=0
```

The header and six contiguous nonnegative integer rows are validated. The arithmetic uses the five intervals, not six snapshots. The parser is intentionally scoped to this exact tiny teaching fixture; it is not a general metrics ingestion or leak detector. Verify independently by subtracting the first value from the last and dividing by the number of completed batches. To explore a bounded plateau, substitute the six values of Worker A from §5.2 while keeping the same row structure. The overall average may still be positive even when the final intervals have no growth; examine interval deltas as well. Do not replace the values with actual personal process data for publication.

### 8.4 Interpretation, repeatability and fallback

Create a private record containing UTC times, boot/context identifier (redacted in shared output), scope, installed version, command status, memory fields, PSI where supported, and three interval rows. Mark baseline and workload conditions. In the read-only exercise there is no controlled active memory-intensive workload: report it as an idle/ordinary observation, not as a performance benchmark. Do not claim that a lack of swap activity proves adequate memory for future workloads. If you have admitted baseline evidence from lesson 34 or Lab 01, compare only equivalent scopes and workload conditions; otherwise use the three simulated cases instead.

When evaluating a later authorized test, hold input data, total equivalent work, concurrency, version, cache/warm-up conditions and resource limits constant except the single planned workload variable. Use three bounded comparable repetitions when supported, report median and range, successful work and correctness. Compare with/without a collector to estimate overhead only if repeated tests remain safe; otherwise record overhead unknown. Never attempt to reach a failing threshold. The 10-second and longer simulated examples are arithmetic fixtures, not instructions to run high-pressure workloads.

If read-only commands are blocked or a suitable lab is unavailable, complete §§4, 5, 7 and the independent worksheet manually. Label all outputs simulated or calculated. Record practical collection as pending and identify a later admitted environment for verification. No paid cloud or GPU purchase is needed.

## 9. Evidence-based remediation and escalation

### 9.1 Diagnostic decision sequence

```text
Slow / allocation failure / terminated job
  |
  +-- Immediate risk to data, service or host? -> owner escalation; preserve evidence
  |
  +-- Allocation error? -> identify host/process/group/device and exact request
  |
  +-- Terminated? -> verify exit/signal, victim identity, kernel/supervisor records
  |
  +-- Slowed? -> matched progress + pressure + paging/reclaim + competing CPU/I/O
  |
  +-- Memory increasing over equivalent cycles? -> lifetime / cache / demand hypotheses
  |
  +-- Evidence missing? -> record unknown and request authorized evidence
  |
  `-- Test a safe discriminating change -> verify correctness + performance + no regression
```

Do not skip the impact and safety check. A real system with active memory exhaustion is not an appropriate experimental laboratory. On shared/production systems collect only explicitly approved diagnostics and notify the responsible operator. Escalate persistent high pressure, repeated kills, inaccessible kernel evidence, suspected system-wide failure or uncertain ownership. Do not independently change OOM scores, overcommit, swappiness, swap configuration, cgroup settings, systemd policy or kernel parameters.

### 9.2 Match the remedy to the supported hypothesis

| Supported problem | Possible owner-approved action (not a live command) | Trade-off / verification |
|---|---|---|
| Excessive batch working set | Reduce batch size, stream equivalent input, cap parallel workers | Can reduce throughput or change numerical behavior; verify total successful output and latency |
| Group limit too small for legitimate demand | Capacity review and approved rightsizing by platform owner | Higher memory cost, possible pressure at ancestors; verify new entitlement, host budget, sibling impact |
| Reclaim/swap thrashing | Reduce in-flight work, defer restartable work, improve data locality, review capacity | May reduce concurrency; verify progress and lower stall/paging evidence, not just swap occupancy |
| Unbounded retained objects or cache | Correct retention/eviction lifecycle; validate a bounded cache policy | Smaller cache can increase storage/network requests; verify correctness and bounded trend |
| Suspected leak | Escalate to application owner for object/allocation-level investigation; controlled checkpointed restart as temporary mitigation only if authorized | Restart may lose state and hide evidence; leak can recur |
| GPU allocation failure | Revisit memory demand and compatible workload size/device entitlement with owner | Batch/model changes can alter behavior; validate results, throughput and runtime constraints |
| Allocation policy or process limit | Review intended policy and actual request; approved owner correction only | Raising limits may move failure to another resource; verify security and capacity |

Do not recommend `drop_caches`, `swapoff`, arbitrary `kill -9`, unlimited memory, broad process termination or indiscriminate restarting. Disabling swap under pressure can worsen failure. Adding swap may help some capacity situations but is not a general cure for a hot working set; it can increase paging latency. Forcing termination risks data loss or partially written output. Follow authorized shutdown, checkpoint and cleanup procedures from lessons 05 and 46, not a generic command sequence.

### 9.3 Recovery acceptance example (SIMULATED)

A fictional batch worker processes the same 600 records with one planned change: smaller per-batch memory demand. The baseline pressure-heavy trial durations are 29, 30, 31 s; after the change 11, 12, 13 s. Output count and digest match for all trials. No other workload, input or resource-limit change is assumed in this fictional comparison.

- Median before = 30 s, range = 31 − 29 = 2 s; median after = 12 s, range = 13 − 11 = 2 s.
- Median-duration representative throughput = 600/30 = 20 records/s before; 600/12 = 50 records/s after.
- Speedup = 30/12 = 2.5×; elapsed-time reduction = (30 − 12)/30 × 100 = 60%.
- At a fictional constant host cost of 60 currency units/hour (same single host, no billing rounding, no other costs), cost per successful 600-record run = 60 × 30/3600 = 0.50 before; 60 × 12/3600 = 0.20 after. Actual service cost depends on billing, overhead and sharing.

A reduced duration with correct output supports a useful improvement, but does not alone prove memory was the cause. Add time-aligned memory PSI, swap rates and group evidence; check other bottlenecks and capacity. To claim recovery, verify workload contract, no new matching OOM events, acceptable progress, regression checks, and bounded memory over an appropriate owner-approved observation period. A counter that stopped rising for a few seconds is not proof that a long-term leak is fixed. If results worsen or correctness changes, restore the previous approved workload configuration, verify rollback and escalate. Keep a known-good configuration/checkpoint and record changes before any authorized action. A restart that clears RSS is mitigation, not proof of permanent resolution.

## 10. Engineering applications and trade-offs

- **Software/backend services:** a growing request cache, buffered responses or in-flight requests can increase the working set. Analyze per-request progress, memory per worker, lifetime and concurrency. A process restarted by a supervisor may hide recurring memory growth; correlate restart times and logs.
- **Data engineering:** a sort or join may retain intermediate data; streaming/chunking or an appropriately designed spill path can reduce RAM needs at the cost of I/O. Preserve row counts, checksums and correctness; do not call a faster incomplete pipeline an improvement.
- **DevOps/SRE/platform:** container and service limits are capacity and isolation controls, not optional obstacles. Distinguish host-level scarcity from one tenant's limit; rightsize from representative evidence rather than a universal percentage threshold. Use sanitized incident history and a verified rollback plan.
- **ML/MLOps/AI infrastructure:** loading datasets, preprocessing workers, pinned host buffers, model allocations and GPU memory have different lifetimes. Increasing workers may increase memory demand without increasing training progress. Use step time and samples processed; defer framework profilers and device-specific tuning to later courses.
- **Generative AI and agentic applications:** concurrent requests, retained histories, document parsing and tool results can grow memory demand. Admission control and bounded retention are conceptual options; actual serving engine and state management design belong downstream. Measure successful responses and correctness, not simply high GPU occupancy.
- **Cloud and distributed systems:** a local node's OOM can produce retries or cascading work elsewhere. Additional memory can increase cost; retry loops may multiply load. Validate the service contract and cross-scope effects before changing capacity. No production action is assigned here.

Engineering judgment balances throughput, tail latency, functional correctness, memory headroom, resource isolation, cost, recovery time and evidence quality. A small memory footprint that requires expensive repeated recomputation may be worse than a safely bounded cache. There is no universal healthy RSS, PSI, swap use or memory utilization threshold across all workloads.

## 11. Common mistakes and portability

| Mistake | Correct approach |
|---|---|
| Low free RAM means shortage | Examine available memory, reclaim, group limit and progress |
| Swap used means thrashing | Compare swap traffic, stalls and useful work over time |
| No swap means no memory pressure | Reclaim and file-backed refaults can still cause stalls |
| Major fault means a swap read | Fault may require file-backed I/O; investigate source |
| High VSZ equals RAM consumed | Compare resident and charge metrics in scope |
| Sum RSS across workers to calculate exact group usage | Shared pages can be counted multiple times; consult group accounting and supported PSS |
| RSS grows, so memory leak proven | Compare expected lifetime, demand, categories and runtime evidence |
| 137 means OOM | Confirm signal, sender/policy, logs and identity |
| `oom_kill` rose, so the local group limit caused it | Check kernel OOM domain and relevant ancestors |
| `memory.high` is an OOM trigger | It applies reclaim/throttling; hard-limit OOM is a different mechanism |
| Free host RAM means container can allocate | Inspect group hierarchy and process limits |
| GPU memory percentage measures compute | Distinguish capacity, allocator and utilization |
| Restart fixes leak | Verify repeated workload trend and causal fix |
| Missing log or counter is zero | Mark unknown; seek approved evidence |

Distribution utilities differ; `free`, `vmstat`, `ps` commonly come from procps-ng and `pidstat` from sysstat, but package naming/options vary. Use installed help/manual and approved package process, not arbitrary downloads. Some kernels lack PSI or selected proc/cgroup fields. WSL 2 reports a Linux guest/VM view that may differ from Windows host accounting. Container `/proc` may expose host-like values while cgroup limits restrict workload entitlement; PID namespaces alter identity. Cgroup v1 uses different interfaces. Systemd and journal retention are not universal. Device metrics depend on vendor, driver, partition and supported field; no cross-vendor equivalence is assumed. On restricted or remote systems, stop on permission failures, never elevate just to obtain a metric. Use labeled fixtures instead.

## 12. Independent practice — complete before requesting solutions

The following inputs are simulated unless explicitly stated otherwise. Do not reproduce resource exhaustion.

1. A host reports 8 GiB usable memory, 0.2 GiB free, 3 GiB available, 2 GiB swap used, zero interval swap traffic and normal throughput. Explain whether exhaustion or thrashing is supported and identify two next observations if latency later increases.
2. Over a 5-second interval a memory PSI `some total` increases from 2,000,000 to 2,750,000 μs and `full total` from 100,000 to 175,000 μs. Calculate both interval percentages. Explain why neither gives used-memory percentage.
3. An unchanged cgroup reports `memory.current=805306368`, `memory.max=1073741824`, `high 10→15`, `max 2→2`, `oom 1→1`, `oom_kill 1→1`. Convert bytes to MiB, calculate arithmetic headroom and explain whether another OOM victim is recorded in the group during the interval. What other constraint might still cause pressure?
4. Two otherwise similar jobs exit with a wrapper status 137. Job X has a matching kernel OOM record with a cgroup constraint. Job Y has a matching administrator termination record and no matching kernel OOM evidence. State the supported cause for each and what the common number does not prove.
5. For the same completed batch sizes, a process's post-batch RSS in MiB is 80, 120, 160, 200, 240, 280. Calculate growth per batch. Propose two non-leak explanations, identify evidence that would distinguish them, and describe a bounded test without driving the process toward exhaustion.
6. A worker has device memory 24 GiB total, 23 GiB used and reports failure for an additional 2 GiB allocation. Host memory is plentiful. Explain the relevant domain, calculate the arithmetic difference, identify two missing runtime details and recommend an authorized next step.
7. Design a no-GPU, no-stress investigation plan for a slow synthetic batch job using ordinary observation and supplied metrics. Specify evidence scope, baseline, competing hypotheses, one safe control variable, output validation, stop conditions and fallback. Do not implement a memory-consuming workload.
8. Using an admitted private Linux environment only, perform the read-only observation in §8 or document why it is blocked. Record status, three interval samples, selected memory fields, scope, limitations and cleanup. Explain why your results cannot establish absence of leaks under an untested workload.
9. Propose recovery acceptance criteria for a service suspected of retention growth. Include owner approval, checkpoint/rollback, matched workload, memory trend, request correctness, error and progress metrics, and regression verification. Keep the actual service unchanged.

## 13. Evidence worksheet and mastery gate

Use the module evidence labels consistently:

| Label | Use in this lesson |
|---|---|
| OBSERVED | Actual authorized command output with timestamp, status and scope |
| DOCUMENTED | Behavior from a verified manual or specification; not execution |
| ILLUSTRATIVE | Invented example or conceptual diagram |
| SIMULATED | Synthetic incident/trend fixture; not hardware measurements |
| RECORDED | Historical evidence with known provenance; none supplied for actual GPU use here |
| CALCULATED | Arithmetic from stated inputs, with their original evidence label |
| ESTIMATED | Assumptions/projections, not measured performance |
| HYPOTHESIS | Candidate explanation requiring a test |
| VERIFIED FINDING | Supported conclusion with scoped independent evidence and a discriminating test, uncertainty stated |
| PENDING / BLOCKED | Missing authorization, tool, evidence, or required live verification |

Copy this template to your private learning notes; do not create extra curriculum files or submit raw secrets.

```text
Incident or exercise ID:
Evidence label(s):
Authorization and environment / scope:
UTC interval / boot and group identity (private):
Target process start identity and membership (if applicable):
Workload / equivalent work / expected output:
Baseline and warm-up:
Command, version, status, units, sampling method:
Memory observations (host, process, group, device separately):
Swap occupancy and activity / PSI / progress:
Relevant authorized logs and exit metadata:
Calculation(s) and denominator(s):
Strongest hypothesis and competing explanation:
Discriminating test, control variable, expected results:
Impact, safety limits, stopping conditions:
Finding, contrary evidence and unresolved uncertainty:
Remediation proposal / authorization / rollback:
Functional and performance verification / regression checks:
Cleanup and practical evidence status:
```

### 13.1 Proposed lesson-level mastery criteria

These are lesson-specific design criteria, not an attained result or a replacement for the module-wide assessment. Before advancing to integrated live practice, independently demonstrate all applicable items:

| Gate | Required demonstration |
|---|---|
| Conceptual distinction | Correctly explain four OOM/failure domains, userspace termination alternative, memory reclaim and thrashing |
| Metric reasoning | Distinguish occupancy, rate, pressure, RSS/VSZ, group charge; calculate headroom, counter deltas and PSI with units |
| Evidence discipline | Explain why 137, RSS growth and a lone `oom_kill` count do not establish causes; identify missing evidence |
| Diagnostic reasoning | For cases A–E and an unseen case, defend strongest and competing hypotheses and select safe discriminating tests |
| Practical observation | Collect scoped read-only evidence with three valid interval samples where supported, or explicitly keep live competency pending |
| Operational safety | State stop conditions, reject intentional exhaustion, avoid unauthorized configuration and process changes |
| Recovery judgment | Propose owner-approved action with rollback, correct output, matched performance and recurrence checks |
| Independence | Complete independent questions without supplied solutions; explain the reasoning in your own words |

Any unsafe action, fabricated evidence, missing required live verification or unsupported causal conclusion prevents full practical approval. Conceptual mastery and analytical competence using simulated evidence can be assessed separately; they do not establish actual GPU operation or live incident handling. Review any failed prerequisite before proceeding. Integrated module assessment and capstone gates remain separate.

## 14. Summary and downstream handoff

Memory exhaustion is about inability to satisfy demand in the relevant allocation domain. Swap thrashing requires repeated costly paging with degraded useful progress, not merely occupied swap. A leak is a lifetime/retention problem, not any high memory number. Correct diagnosis combines memory gauges, rates, pressure, workload progress, limits, identity and logs. Confirm the triggering domain and competing explanations, and verify a safe remedy against functional and performance requirements.

The next lesson, [36 — Disk-full, inode-full and deleted-open-file incidents](36-disk-full-inode-full-and-deleted-open-file-incidents.md), applies similar evidence-based reasoning to storage capacity. Lesson 37 revisits blocked I/O; lesson 38 covers stuck and exited processes. Lessons 42–43 extend this foundation to training and inference; lessons 45–46 teach full incident triage and remediation. Reuse this lesson's worksheet in the later monitoring toolkit, ML bottleneck investigation and inference-host incident project. Do not start those projects or assume their mastery from this lesson alone.
