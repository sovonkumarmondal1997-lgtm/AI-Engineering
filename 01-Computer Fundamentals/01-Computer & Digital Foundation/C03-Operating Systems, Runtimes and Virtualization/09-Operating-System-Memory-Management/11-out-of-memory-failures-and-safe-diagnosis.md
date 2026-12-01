# 11 — Out-of-Memory Failures and Safe Diagnosis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `09-Operating-System-Memory-Management/`  
**Lesson:** `11-out-of-memory-failures-and-safe-diagnosis.md`

[Module overview](README.md) · [Learning notes](learning-notes.md) · [Previous lesson](10-copy-on-write-and-memory-sharing-awareness.md) · [Next: laboratory overview](Labs/README.md)

## 1. Introduction — why can an allocation fail when RAM is still available?

Imagine a computer with 16 GiB of usable RAM. A monitoring tool reports 6 GiB available, yet a data-processing worker stops with an out-of-memory error. Is the monitor wrong? Does the computer need more RAM? Neither conclusion follows from these observations alone.

A request must satisfy the constraints of the particular memory domain in which it is made. A worker might be limited to 2 GiB by an operating-system resource controller. An application might be unable to obtain a sufficiently large contiguous virtual address interval. A system might be near its commitment limit. An AI application might instead have exhausted memory on a discrete graphics processing unit (GPU). In each case the appropriate resource and its limits must be identified.

An **out-of-memory (OOM) condition** occurs when memory demand cannot be satisfied within applicable constraints. An OOM-related allocation failure, an operating-system decision to terminate a process, and general memory pressure are related but distinct outcomes. A process may handle an allocation error and continue. Another may exit, or be terminated by the OS. Slow execution may occur without any allocation failure at all.

This final theory lesson brings together addressing, isolation, paging, allocations, sharing, residency and pressure. The goal is not to reproduce a failure. It is to reason from trustworthy evidence, classify the likely constraint, identify missing confirmation, and design a safe verification plan.

### 1.1 Prerequisites and readiness

| Prior knowledge | What you must recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary units, subtraction, percentages, rates, and rounding. |
| Modules 04–06 | CPU access, RAM and storage hierarchy, storage latency and persistence. |
| Module 08 — Operating Systems and Process Management | Process identity, lifecycle, termination, workload scope, and safe handling of owned applications. |
| Lessons 01–03 | Virtual versus physical addresses, permissions, frames, page tables, MMU and TLB. |
| Lesson 04 | Faults, demand paging, legal mappings and nonresident pages. |
| Lessons 05–06 | Regions, allocations, object ownership, retention and leaks. |
| Lessons 07–10 | Sharing, copy-on-write, RSS/PSS/USS, memory pressure, available capacity and interval counters. |

Before studying, answer without notes: (1) Can a large mapping have a small RSS? (2) Does freeing an object necessarily lower RSS? (3) Does a TLB miss necessarily require I/O? (4) Does occupied swap demonstrate current paging? (5) Can RSS double-count physical pages? (6) Does a process exit identify its cause? (7) Are host RAM and discrete GPU device memory one interchangeable pool?

Check: yes; no; no; no; yes; no; no. Give a mechanism for every response. Revisit the earlier lesson rather than memorizing these answers. Previously delivered files are not evidence of learner mastery.

### 1.2 Learning objectives and scope

By the end you must independently explain the distinction between pressure, allocation failure and termination; classify address-space, process, commitment, workload-group, host and device constraints; compute capacity headroom and valid interval changes; distinguish a leak from plausible retention; use two corroborating observations and one missing confirmation per case; propose a cause-specific mitigation with a safe verification plan; and preserve safety and evidence integrity.

| Depth | Study content |
|---|---|
| M — independently master | Allocation failure versus pressure versus termination, process and system constraints, resource scope, leak/retention and oversized workload/concurrency hypotheses, RAM versus GPU VRAM, diagnosis and safe verification. |
| A — awareness | Linux OOM handling and cgroup events, Linux overcommit, Windows commitment and macOS pressure responses, resource-limit arithmetic. |
| D — deferred | OOM scoring and tuning, changing limits, kernel internals, heap profilers, production incident intervention, Kubernetes configuration, distributed optimization and GPU allocation tuning. |

No programming, elevated access, kernel tools, real memory pressure generation, or GPU installation is required. Use the supplied cases only. Module 16 will teach accelerator memory architecture; Module 17 will deepen performance measurement.

## 2. Distinguish the symptom from the mechanism

A memory allocation request is a request for storage under an allocator or operating-system interface. Depending on the interface, success may provide an existing block, reserve virtual space, create a backing commitment, or cause pages to become resident. These actions are not interchangeable. A request may succeed without immediate physical backing; a later access can still fail under applicable policies. Recall the four layers from Lesson 06: logical object, allocator block, virtual mapping and resident frame.

| Event | What it means | What it does not establish |
|---|---|---|
| Memory pressure | Resource demand competes with available or reclaimable memory; reclaim or stalls may occur. | That an allocation failed, or all RAM is occupied. |
| Allocation failure | A particular request could not be fulfilled under its interface and constraints. | Global RAM exhaustion, a leak, or that the process exited. |
| Page fault | A processor exception related to an access whose translation/protection requires handling. | An OOM condition or a crash; many faults are routine. |
| Application error/crash | Application reports an error or stops abnormally. | A memory-related root cause. |
| Process termination | Execution of a process ends, voluntarily or otherwise. | The exact initiating event, whether OOM or another reason. |
| System instability | Responsiveness or normal operation is degraded. | Which resource is responsible; CPU, storage, locks and other problems can also cause it. |

### 2.1 A request can encounter different constraints

```text
Application requests memory
    ├─ Existing reusable block suitable? → allocator may satisfy request
    └─ More storage/mapping needed
          ├─ Address range, size and process constraints satisfied?
          ├─ Applicable backing/commitment requirements satisfied?
          ├─ Applicable group and host memory requirements satisfied?
          └─ If deferred residency: later access may require a frame
                 ├─ resolution succeeds → permitted access proceeds
                 └─ resolution fails → policy/interface-dependent outcome
```

This is a reasoning checklist, not the fixed order of checks in any kernel. Not every request reaches all stages. An allocator can reject an invalid size; a legitimate large request can fail because of a limit; a successful reservation can require additional steps before access is permitted. A GPU allocation may follow a different runtime/device path altogether.

On Linux, for example, the C allocation interface can report `ENOMEM` for reasons that include process address-space/data limits and excessive numbers of mappings. An application or managed runtime may expose an error in a different form. The error identifies a failed request, not automatically the exhausted resource. Do not execute allocation APIs for this lesson.

An invalid pointer or a write to genuinely read-only memory is a different failure class. A legal copy-on-write access can need a new frame, and its resolution can fail if resources are unavailable. Not every protection exception is a request for more memory. Do not change permissions or attempt to access protected memory to investigate.

### 2.2 Why memory pressure need not cause failure

Lesson 08 established that a system can reclaim clean file-backed pages, write back modified file data, compress eligible contents, or use backing storage where appropriate. The cost of reclaim varies. If the system satisfies demand quickly, useful work may continue normally. If repeated reclaim or paging stalls useful work, performance can degrade. When eligible resources cannot be obtained, an allocation may fail, or the OS may intervene under its policies.

There is no universal RAM utilization threshold for OOM. Low free memory can coexist with adequate available memory and useful cached data. Conversely, healthy host-level available memory does not prove that a local memory request can succeed. Record both resource scope and metric meaning.

## 3. Identify the resource domain and constraint

### 3.1 Constraint hierarchy

```text
Host physical memory / OS memory manager
 ├─ system backing commitment (platform-specific accounting)
 ├─ workload group G (may have its own applicable resource limit)
 │    ├─ process A: virtual address range, allocator, runtime
 │    └─ process B: virtual address range, allocator, runtime
 └─ other host workloads and OS memory

Discrete GPU device D: distinct device-memory capacity and allocation domain
  ↑ application/runtime requests and host–device transfers
```

The boxes are conceptual boundaries, not additive memory totals. A virtual machine, container, process and resource group are not necessarily identical scopes. A process can have multiple applicable limits. A group can contain child groups. Integrated or unified-memory systems may share physical capacity between CPU and GPU while still exposing different allocator constraints; do not force the discrete-device model onto them.

| Constraint | Why it can cause failure | Evidence to seek in a supplied case |
|---|---|---|
| Request size / virtual address space | A suitably sized virtual interval or representable request is unavailable. Physical frames need not be contiguous for ordinary paging, but a contiguous virtual allocation still needs a suitable virtual interval. | Requested bytes, largest suitable free range, address width, allocator or interface error. |
| Process or runtime limit | A request exceeds the process or runtime's permitted allocation. | Scope-specific limit and current charge with same definitions, runtime error. |
| System commitment | The platform cannot support additional backing obligations under its policy. | Commit charge and limit, requested incremental commitment, matching failure. |
| Workload group | Charged memory approaches a group's allowed boundary; reclaim and applicable policy determine the outcome. | Group current/max, event changes, hierarchy, matching timestamp and termination record. |
| Host physical pressure | Demand competes with limited free/reclaimable memory; reclaim may not satisfy eligible requests. | Available RAM trend, paging/stall rates, workload response, authorized OS event evidence. |
| Device or accelerator memory | Device allocation cannot be fulfilled under device/runtime constraints. | Exact device identity and error, requested bytes, device-scoped counters, allocator context. |

A process RSS is not the same as its virtual size, a group's charge or Windows system commitment. Subtracting a process's RSS from a group maximum gives an invalid headroom estimate unless the entire charge is known to equal RSS in the explicitly stated model. In real systems that equality generally does not hold.

### 3.2 Linux OOM handling and overcommit (awareness)

Linux can reclaim pages and attempt to satisfy memory requests. Under certain severe conditions the kernel invokes an OOM killer, which selects eligible process(es) according to applicable policy to relieve the shortage. Selection does not simply mean the largest RSS process always dies. Some allocations can fail without a kill. A kernel OOM event can occur within a constrained memory group even when the host has available memory.

Linux overcommit accounting governs how backing obligations are admitted. Different modes allow different degrees of commitment beyond immediately available backing or reject requests according to accounting rules. A successful allocation is therefore not a universal promise that every later write will succeed. `Committed_AS` and `CommitLimit` are useful context under their Linux definitions; `CommitLimit` is an enforced admission boundary in the strict accounting mode, not an unconditional hard limit for every mode. Do not apply Windows commitment semantics to these Linux fields.

The cgroup v2 memory controller provides scoped counters and limits. Treat these names as a dictionary for supplied, authorized evidence, not commands to run or configuration to modify.

| Field | Meaning at introductory depth | Caution |
|---|---|---|
| `memory.current` | Current memory charge of a group and its descendants, in bytes. | Not merely summed process RSS; includes other charged categories. |
| `memory.max` | Configured hard memory boundary (bytes or `max` for no limit at that boundary). | Can be exceeded temporarily in some circumstances; ancestors can impose constraints. |
| `memory.high` | Boundary above which tasks can be throttled and directed into reclaim. | Not identical to the hard maximum; crossing it does not itself invoke a group OOM kill. |
| `memory.events` | Cumulative event counters; normally includes descendant events. | Configuration and hierarchy matter; compare same group and counter lifetime. |
| `memory.events.local` | Counters for the local group rather than descendants. | Not the same as hierarchical event counts. |
| `max` (event) | Counts occasions when usage was about to exceed the maximum. | Not a count of killed processes. |
| `oom` (event) | Counts applicable occasions at the limit where allocation was about to fail. | Some allocation failure paths do not raise this event. |
| `oom_kill` (event) | Counts member processes killed by an OOM killer. | A positive delta is evidence of recorded kills, not the victim identity or proof of a specific local-limit trigger. |
| `high` (event) | Counts applicable throttling/direct reclaim events due to the high boundary. | Not a count of allocation failures or deaths. |

Suppose a supplied exit status is 137. In common Unix shell/container conventions, this is consistent with signal 9 termination (128 + 9), but the numeric code alone does not prove a signal was the cause, let alone that OOM caused it. A human/operator action, supervisor or other termination path can also produce an abrupt exit. Require matching authorized event records and process identity, not just the code. No forced process termination is allowed here.

### 3.3 Windows commitment and pagefiles (awareness)

Windows distinguishes reserved virtual ranges from committed pages. A private commitment consumes system backing capacity; physical residency can be deferred. Task Manager's system `Committed x/y` represents system commit charge and limit. The pagefile can extend commitment capacity, but current committed bytes are not the number of bytes currently written to a pagefile. The limit may change under system policy. A commit shortage can occur despite some available physical memory; a virtual range or process-specific restriction may also prevent allocation.

For a snapshot with known, comparable units and an incremental request, compare the charge plus the additional charge to the current limit. A request greater than current headroom supports a commitment hypothesis under a fixed-limit/no-concurrent-release assumption. It does not prove the request failed for that reason. Confirm a matching allocation error, exact time and applicable limit. Do not change pagefile settings, use elevated collectors or alter resource limits.

### 3.4 macOS pressure responses (awareness)

Activity Monitor displays a composite Memory Pressure indicator rather than simply a fraction of occupied RAM. macOS may use compression and swap to manage demand. A green pressure indicator with stable responsiveness does not establish an active harmful shortage, even if cached or compressed memory is substantial. A warning or sustained degraded response is a reason to stop any optional observation and seek authorized support, not a license to generate more demand. No Linux OOM-killer policy or cgroup counter semantics should be attributed to macOS. Exact tool labels vary with release.

### 3.5 GPU VRAM versus system RAM

VRAM is the memory used by a graphics processor; a discrete GPU commonly has its own device memory. AI models can need GPU memory for weights, intermediate tensors, request state and other runtime allocations, while preprocessing and other CPU work consume system RAM. A GPU allocation failure can happen when host memory looks healthy. Conversely, an OS memory failure may occur in a data-loader process while GPU memory is available.

A device usage figure is also not necessarily the runtime's usable allocation headroom: allocator reservations, fragmentation, concurrent workloads, device partitioning and accounting scope matter. Do not infer device failure from an unrelated GPU utilization percentage or general worker crash. Record the explicit error domain and the exact device scope in the supplied case. GPU-specific remediation is deferred to Module 16 and subsequent engineering disciplines.

## 4. Mathematical foundations for diagnosis

### 4.1 Units and calculation boundaries

Use binary units unless the supplied tool explicitly reports decimal units: 1 KiB = 1024 B; 1 MiB = 1024 KiB; 1 GiB = 1024 MiB. GB means 10^9 bytes, not GiB. Convert both operands to the same unit before subtraction or division. Retain the reported precision and do not invent precision from a rounded display.

Model E from Lessons 01–04 remains unchanged: 16-bit virtual addresses, 15-bit physical addresses, 256 B pages and frames, 64 KiB virtual address space and 32 KiB modeled RAM. Byte-addressed, no cross-page accesses unless specified. The MiB/GiB diagnostic fixtures below are separate synthetic resource models, not configurations of E. No real addresses or mappings are required.

For finite, comparable capacity L, current charge C and incremental request R:

- Arithmetic headroom H = L − C.
- Charge fraction = C / L × 100%, when L > 0.
- Hypothetical post-request charge = C + R.
- Additional headroom shortfall = max(0, R − H).

These are arithmetic relationships, not universal allocation guarantees. If a group transiently exceeds a limit, H can be negative; if the boundary is unlimited or unknown, finite headroom is UNKNOWN. Reclaim, concurrent allocations/releases, rounding, policy, ancestor limits, alignment and allocation size constraints can change the outcome. A nonnegative headroom does not prove a request is safe.

### 4.2 Compare like with like

| Question | Valid calculation | Invalid shortcut |
|---|---|---|
| How much usable RAM is estimated available? | Available / usable total within same OS and scope. | Treat unused RAM as all usable memory. |
| How close is Windows commitment to its limit? | System commit charge / system commit limit. | Add process working set to commit charge. |
| How close is a finite group's charge to its maximum? | Group current / group max, same group and units. | Subtract a single process RSS from group limit. |
| How many OOM kills were recorded in a valid interval? | Later `oom_kill` minus earlier `oom_kill`, same counter lifetime. | Use the cumulative total as new kills. |
| How fast did a resident metric change? | (Later RSS − earlier RSS) / elapsed seconds. | Call the difference a leak rate without ownership evidence. |
| How much time was stalled due to memory? | PSI cumulative `some total` delta in microseconds / elapsed microseconds × 100. | Interpret PSI as a RAM utilization fraction. |

A stock is an amount at a time (e.g., occupied swap). A rate describes movement or change over an interval. A cumulative event count accumulates events over the counter lifetime. A reset, group recreation, reboot, changed definition or mismatched identity can invalidate a delta even if the numbers appear plausible. Reject incomparable observations and state UNKNOWN rather than substituting a value.

### 4.3 Worked address-space example (MODEL, separate from E's page translation)

Consider a fictitious allocator with two available virtual intervals of 96 MiB and 64 MiB. A request needs one contiguous virtual interval of 128 MiB; ignore alignment, metadata and all additional restrictions. Aggregate free virtual capacity is 96 + 64 = 160 MiB, greater than 128 MiB. Largest suitable interval is only 96 MiB, so the request cannot fit under these assumptions. Shortfall for the largest interval is 128 − 96 = 32 MiB. A host RAM reading of 2 GiB available does not change this result. This is virtual address-space fragmentation, not a demonstration of contiguous physical allocation failure.

Check by comparing the request separately to each interval. Multiple noncontiguous virtual blocks might satisfy a different application design if allowed by its semantics. Do not attempt to allocate or rearrange any actual ranges.

## 5. Safe diagnostic workflow

```text
Symptom (slow / allocation error / exit)
  → identify OS, process identity, scope, time and workload
  → compare system available/pressure, swap activity and process metrics
  → inspect authorized supplied error/log and applicable limits
  → classify likely constraint; alternatives and missing evidence
  → safe mitigation proposal (not executed on production)
  → validate same workload, same metrics, responsiveness, correctness
```

### 5.1 Establish evidence before recommending a solution

1. **Describe the observed symptom precisely.** Did a request return an error, did a process exit, or did work become slow? Record only an anonymized process alias and relative time. Do not turn a symptom into a diagnosis.
2. **Fix the scope.** Identify the OS, tool/version if known, host/VM/container/group/process/device, metric definition and unit. Distinguish a restarted worker from an earlier instance using a supplied alias and lifetime identifier.
3. **Describe the workload.** Record the bounded logical input, active workers, phase (startup, warmup, steady execution or completion), and whether the work changed. A process may consume different memory during these phases without a defect.
4. **Check comparable measurements.** Compare available memory, relevant pressure/activity and latency or throughput. Use process RSS/PSS or commitment only under the right semantics; inspect the relevant finite limit. A counter delta must belong to the same lifetime and interval.
5. **Use matching authorized evidence.** Supplied failure messages, event summaries and timestamps can corroborate the likely cause. Do not access restricted logs, collect raw process dumps, real addresses, paths, command arguments or confidential records. Missing evidence is UNKNOWN.
6. **Classify and test hypotheses on paper.** Identify the likely resource constraint and a competing explanation. Separate supporting and contradictory evidence. State which specific additional fact could change the conclusion.
7. **Propose a bounded response and a verification plan.** Do not execute a resource-changing test in this module. Explain what an authorized later test would keep constant, what it would change, and what observations would support or refute the hypothesis.

### 5.2 Evidence strength and reporting

| Term | Example |
|---|---|
| Observation | Supplied group G charge increased from 2010 to 2048 MiB. |
| Calculation | Headroom changed from 38 MiB to 0 MiB at those snapshots. |
| Interpretation | G reached its displayed finite maximum. |
| Hypothesis | A group-local constraint contributed to the worker failure. |
| Supporting evidence | A matching interval also shows a recorded OOM kill and failed work. |
| Missing confirmation | A trusted event record identifies the worker and the OOM scope. |
| Verified conclusion | Only if independent supplied evidence matches the affected instance, time and relevant constraint; otherwise remain provisional. |

Use THEORY for mechanisms, MODEL for assumed systems, CALC for arithmetic, SAMPLE for supplied fictional observations, LIVE for genuine authorized observations, and UNKNOWN for unavailable facts. Every case below is SAMPLE, not a record of a real outage. A worked answer is not an observation. No real workload is executed.

## 6. Required worked cases (SAMPLE)

The following four cases are independent. All values are invented educational inputs, not vendor specifications, measured incidents, or capacity recommendations. Each asks for a likely classification, supporting evidence, missing confirmation, a safe proposal, and an acceptance criterion.

### Case A — group limit despite host headroom

Linux-like host: 16 GiB usable, 6 GiB available. Group G has a finite `memory.max` of 2048 MiB. Its `memory.current` changes from 2010 MiB to 2048 MiB during the same interval in which worker A fails. Hierarchical `oom_kill` increases from 4 to 5; assume the same group and counter lifetime. No victim log is supplied.

| Field | Earlier | Later |
|---|---:|---:|
| Group charge (MiB) | 2010 | 2048 |
| Group max (MiB) | 2048 | 2048 |
| Arithmetic headroom (MiB) | 38 | 0 |
| Group charge fraction | 98.1445% | 100% |
| Cumulative `oom_kill` | 4 | 5 |

CALC: host availability = 6/16 × 100 = 37.5%. Group headroom at the first sample = 2048 − 2010 = 38 MiB; at the second sample = 0 MiB. Charge increased by 38 MiB. Event delta = 5 − 4 = 1 recorded killed process in the counter scope. These observations support local resource pressure and an OOM-related termination hypothesis. They do not establish that host RAM was exhausted, that the killed process was A, or that the recorded OOM kill was necessarily triggered by the local limit. A host-level kill of a group member or a descendant event may also be counted.

Missing evidence: an authorized, timestamp-matched event record identifying A's instance and the OOM trigger/scope; relevant ancestor limits and interval charge/activity if needed. A generic failure or exit code is not enough.

Safe proposal: consult the workload owner; evaluate a smaller per-batch footprint or fewer simultaneous workers in a later approved environment. Assess capacity before any authorized resource-limit change. Keep logical dataset/output and group scope fixed; record peak group charge, valid event deltas, completed output and duration. Success requires correct work, reduced peak/pressure and no relevant repeated failure in the bounded validation interval. No retest is executed here.

### Case B — Windows commit constraint with available physical RAM

Windows-like sample: physical available memory = 3 GiB; system commitment = 11.9 GiB / 12 GiB; a new request would add 0.5 GiB of private commitment. Treat these values as exact model inputs. Assume no concurrent releases, no limit growth, no other additional charges.

1. Headroom = 12 − 11.9 = 0.1 GiB (102.4 MiB).
2. Request = 0.5 GiB = 512 MiB.
3. Post-request commitment = 11.9 + 0.5 = 12.4 GiB.
4. Shortfall = 0.5 − 0.1 = 0.4 GiB (409.6 MiB).
5. Current commit fraction = 11.9 / 12 × 100 ≈ 99.17%.

The commitment constraint is plausible: the assumed incremental charge exceeds current commitment headroom. The 3 GiB available physical figure is not commitment headroom and does not refute the hypothesis. Confirm actual failure/error, exact commit measurements, applicable request size and any limit growth/releases. A rounded live display would provide only an estimate. A process-specific virtual address restriction remains an alternative unless ruled out.

Safe proposal: review unnecessary simultaneous committed buffers and consider a bounded smaller request through an approved application design. Do not edit pagefiles. Later verify equivalent logical output, peak commit charge and sufficient headroom, completion without the same error and acceptable latency. A change in pagefile usage alone would not validate the hypothesis.

### Case C — rising RSS that plateaus

Linux-like process A has RSS values 300, 500 and 500 MiB at comparable post-batch checkpoints after three repeated bounded batches. Assume the same process lifetime, same logical workload size and unchanged latency. No ownership or allocation-lifetime data are supplied.

| Checkpoint | RSS (MiB) | Change from previous (MiB) |
|---|---:|---:|
| 1 | 300 | — |
| 2 | 500 | +200 |
| 3 | 500 | 0 |

Relative growth from first to last = (500 − 300)/300 × 100 ≈ 66.67%. There is no elapsed-time value, so do not report MiB/s. Allocator retention, reusable pools, legitimate caches or warmup are plausible. A leak is not established by this three-point trend. A plateau also does not prove that no leak exists; a small leak can be hidden by other changes, or a retention bug can be bounded but unnecessary.

Supporting evidence: the observed plateau at the same checkpoint, stable latency and stable workload size. Missing confirmation: bounded comparable repeated observations and evidence of live-object ownership or retained bytes beyond useful lifetime. The latter belongs to an authorized later runtime analysis, not a live heap inspection here.

Safe proposal: do not change the system based solely on RSS. Review intended resource lifetimes and cache bounds from the application design; obtain approved aggregate ownership evidence if needed. Later validation should compare the same phase and workload, useful live data, peak/resident metrics, correctness and response. No deliberate leak or repeated live workload is allowed.

### Case D — GPU allocation failure

A supplied framework error explicitly states a GPU allocation failed. Device D reports 7.9/8 GiB used; the host reports 10 GiB available. Treat the device figures as exact in this simplified example. No requested allocation size is given.

Device used fraction = 7.9 / 8 × 100 = 98.75%. Arithmetic remainder = 8 − 7.9 = 0.1 GiB = 102.4 MiB. This is not a guarantee that the runtime can allocate that amount. Requested device memory is UNKNOWN. Do not compute a request shortfall without it. The explicit device error and near-capacity reading support a GPU-resource investigation; the host figure does not establish or rule out another host-side issue and does not add device capacity in this discrete-device fixture.

Missing confirmation: matching device identity and runtime allocation request, allocator-specific reserved/available state and operation phase. An unrelated GPU crash would not supply the same evidence. Safe proposal: refer the case to the responsible GPU/runtime owner and carry the scope, error and arithmetic into later accelerator study. A future approved, bounded validation would compare the same logical workload and correctness, device-memory peaks, relevant error recurrence and performance; detailed GPU optimization is deferred. No GPU test is needed here.

### 6.1 Compare all four cases

| Case | Most plausible classification | Two or more supporting observations | Critical missing confirmation |
|---|---|---|---|
| A | Local group constraint with recorded OOM kill in scope | Current at maximum, kill delta +1, host headroom | Worker/trigger/scope match |
| B | Commitment constraint | 11.9/12 GiB charge; request exceeds arithmetic headroom | Exact failure and limit behavior |
| C | Retention/warmup plausible; leak unproven | RSS plateaus; stable latency and workload | Ownership and longer comparable evidence |
| D | Device allocation problem | Explicit device error; high device occupancy | Request and device allocator state |

## 7. Distinguish workload growth, retention and resource shortage

A leak is unintended retention beyond useful lifetime; manual and automatic memory management can both have such problems. A legitimate cache may retain data intentionally. An allocator may retain reusable storage even after objects are released. Workload size or concurrency can create legitimate demand. Recall Lesson 06: logical live bytes, reusable allocator capacity and resident bytes are different.

| Hypothesis | Pattern that supports investigation | What would weaken or refine it |
|---|---|---|
| Unwanted retained objects | Repeated comparable workload after warmup shows increasing retained live objects and ownership traces beyond useful lifetime. | Live object counts remain bounded, growth explained by a configured cache or changed workload. |
| Allocator retention | Live object bytes decrease but resident footprint stays elevated; retained blocks are available for reuse. | Evidence of ever-growing live ownership rather than reusable capacity. |
| Oversized batch | Peaks correlate with larger batch/input volume, not merely elapsed time. | Same peak regardless of bounded batch size; another constraint may dominate. |
| Excessive concurrency | Simultaneously active workers/buffers increase peak charged memory. | Growth occurs with unchanged concurrency and input; sharing or COW behavior may differ. |
| Insufficient scoped capacity | Demand reaches applicable limit with corroborating failure/pressure evidence. | Matching failure occurs far from that limit, or another domain is explicitly implicated. |
| Non-memory bottleneck | Slow response without relevant memory pressure evidence; storage, CPU or synchronization bottleneck possible. | Matching memory stalls/pressure plus capacity constraint strengthens memory hypothesis. |

### 7.1 Worked capacity model — worker concurrency

MODEL: a finite group has budget 2048 MiB. Charge components are assumed disjoint and completely accounted: fixed base 512 MiB, each active worker adds 384 MiB private charge, and an engineering reserve of 256 MiB is required. Ignore sharing, COW, metadata variation and dynamic changes (they must be measured in real design).

Budget remaining for workers = 2048 − 512 − 256 = 1280 MiB. Maximum whole worker count under this model = floor(1280/384) = 3. Three workers use 512 + 3 × 384 = 1664 MiB, leaving 384 MiB including the required 256 MiB reserve. Four workers would use 2048 MiB, leaving zero reserve. The modeled conservative decision is three workers, not a universal safe setting. Verify by substituting the count and the next larger count.

If the same logical tasks must finish, fewer concurrent workers may increase elapsed duration or queueing. A later authorized test would compare identical logical work and input distribution while recording peak charge, throughput, latency and result correctness. Sharing benefits and COW growth can change the per-worker increment. This is a planning example, not a live workload to run.

### 7.2 Worked pressure timeline — compare evidence, not one percentage

SAMPLE: Linux-like same host and same counter lifetime, total usable RAM 8192 MiB. Swap-out counter uses 4096 B accounting units. PSI `some total` is cumulative microseconds. Times are relative; the hypothetical service response measurement is same operation class and input size. No kill or allocation error is supplied.

| t (s) | Available (MiB) | Swap-out cumulative (pages) | PSI some total (µs) | Response (ms) |
|---:|---:|---:|---:|---:|
| 0 | 3072 | 1000 | 1000000 | 20 |
| 10 | 512 | 1640 | 4000000 | 100 |
| 20 | 768 | 1640 | 4500000 | 60 |

First interval: available fraction falls from 37.5% to 6.25%. Swap-out rate = (1640 − 1000) × 4 KiB / 10 s = 256 KiB/s. PSI some stall fraction = (4000000 − 1000000) / 10000000 × 100 = 30%. Response time rises fivefold (100/20). Together these support a memory-pressure hypothesis, not proof of the sole root cause.

Second interval: available fraction = 768/8192 × 100 = 9.375%; swap-out rate = 0 KiB/s, PSI some = 500000/10000000 × 100 = 5%; response improves to 60 ms but remains threefold baseline. Some relief is supported, not guaranteed complete recovery. No `pswpin` values are supplied, so no claim of zero total paging. No evidence of OOM or process kill is supplied. Do not classify a shortage solely from a particular percentage. A new counter lifetime at t=20 would invalidate the second delta; this fixture explicitly assumes the same lifetime.

## 8. Mitigation and verification without causing another incident

Mitigation reduces a problem's impact; root-cause correction addresses the mechanism that caused it. More RAM, a lower worker count, a changed cache policy or a restart are not interchangeable. A mitigation can mask a leak temporarily; a successful single run may not establish durable correction.

| Likely issue | Introductory proposal for later authorized work | What to validate and trade-off |
|---|---|---|
| Oversized working set/batch | Process logically equivalent work in smaller bounded batches if semantics allow. | Correct total output, lower peak, acceptable elapsed time; overhead can rise. |
| Excessive concurrency | Review maximum simultaneous work and scheduling. | Same workload completion, lower peak, acceptable queueing/throughput. |
| Retention beyond useful lifetime | Review ownership and appropriate resource release. | Evidence of corrected live retention, not only lower RSS; avoid breaking ownership. |
| Legitimate cache too costly for budget | Review cache bounds and lifecycle in an approved design. | Correctness, hit rate, peak memory, latency trade-off. |
| Proven resource limit | Consult owner, evaluate capacity and policy before any approved adjustment. | Scope-specific headroom, failure evidence, cost and effect on other workloads. |
| Optional blank learner-owned app | Close normally if already open and safe to do so. | No unsaved work lost; no forced termination; not a substitute for diagnosis. |
| Device-memory error | Escalate to appropriate device/runtime owner. | Same-device evidence, correctness and device-specific metrics; detailed changes deferred. |

### 8.1 Design a verification plan before making a change

Record baseline scope, counter definitions, workload and phase, input and output requirements, peak and trend, symptom and error. State the single intended change (or explicitly document confounders). Compare the same **logical work**, not necessarily identical batch size or concurrency if one of those is the proposed change. Use comparable observation windows and definitions, accounting for different runtimes. Verify correctness, resource use, failure recurrence and user-visible performance together. Set a conservative stop condition and require authorization; do not actually run the test in this module.

Example: proposed reduction in worker count from four to three in the model in §7.1. Same logical tasks and output checks; different concurrency by design. Proposed success: peak charge at or below 1792 MiB (2048 − 256), completed correct work, no matching failure, acceptable duration against a pre-agreed target. This threshold is a model budget, not an OS health standard. All actual results remain UNKNOWN.

### 8.2 Mandatory safety and privacy boundaries

This lesson is a paper-only diagnosis exercise. Use supplied scenarios and a calculator. Test payload allocation = 0 B; intentional swap activity = 0; test-file size = 0. Do not deliberately exhaust memory, create a leak, run stress tests, start repeated batches, run GPU workloads, reproduce OOM, force termination, disable swap, change pagefiles, drop caches, modify group limits, change kernel/driver configuration, disable memory protection, elevate privileges or inspect restricted process/physical memory. Do not record raw memory contents, real addresses, PIDs, path dumps, credentials, command lines, usernames, environment variables or private identifiers.

The module's later optional live observation is distinct from a diagnostic workload. It is read-only, authorized and bounded: one existing built-in monitor or ordinary shell, at most one disposable owned blank editor, five samples ten seconds apart (no more than 60 seconds per series), at most two series, total no more than 15 minutes. No additional threads or workload batches, test-file writes or network transfers. Do not launch the blank app when available memory is below 512 MiB, headroom uncertain, pressure evident or policy forbids; on Windows avoid near commitment limit and on Mac require green pressure and adequate headroom. Ordinary monitor/app overhead is not subject to a hard byte ceiling. Abort if responsiveness degrades, unexpected resource drops occur or permission elevation is requested. Close only your blank app normally, preserving important work. If unstable, stop and seek local IT support. Supplied-case route has equal mastery credit; do not invent missing fields. For this lesson, even the optional observation is not needed.

## 9. Engineering relevance and common misconceptions

Memory diagnosis is a foundation for reliable software engineering, data pipelines, backend worker pools, ML model serving, SRE and AI infrastructure. A worker's failure domain determines which owner and metrics matter. Memory capacity planning must consider peak demand, concurrency, sharing and reclaim costs, rather than a snapshot of RSS or a device's advertised capacity. Reducing infrastructure cost must preserve workload correctness, service-level requirements and safe headroom. Do not treat this lesson as production tuning guidance.

| Incorrect statement | Correct reasoning |
|---|---|
| All OOM events mean all host RAM was occupied. | Identify the applicable allocation domain and constraint. |
| A page fault means the program crashed. | Many legal accesses are resolved normally. |
| A high RSS proves a memory leak. | Need comparable workload and unwanted retention evidence. |
| A stable RSS proves no leak. | It can hide changes in logical ownership and sharing. |
| Occupied swap means active thrashing. | Need current movement, stalls and poor useful progress. |
| Exit 137 proves OOM. | Need matching event/victim/scope evidence. |
| Every increase in `oom` equals one kill. | `oom`, `max` and `oom_kill` have distinct semantics. |
| A group `oom_kill` delta identifies the failed worker. | Counter scope and individual identity are separate. |
| Available RAM is Windows commit headroom. | Different quantities; compare charge and limit. |
| GPU VRAM and host RAM are interchangeable. | Separate domains in a discrete-device model; unified systems have different constraints. |
| Increasing limits or disabling swap is always the fix. | Need cause-specific authorized mitigation and verification. |
| An allocation that succeeded must already occupy RAM. | Reservation/commitment/residency differ. |
| More headroom guarantees all future allocations. | Request shape, policy, concurrent demand and other limits matter. |

## 10. Practical exercises — work closed notes before reading solutions

Use only SAMPLE/MODEL/CALC labels. For each exercise write units, assumptions, intermediate steps and evidence limitations. No executable workload, no real monitoring requirement. For diagnostic cases record at least two corroborating observations, an alternative, one missing confirmation, safe proposal and validation criterion.

**E01 — Outcome classification.** Classify: normal cached-file page fault resolved; request rejected with allocation error and application continues; worker abruptly exits; repeated reclaim stalls slow a batch. What does each observation not establish?

**E02 — Group scope.** Host usable 32 GiB, available 12 GiB. G max 4096 MiB, current 4000→4096 MiB. `max` 12→15, `oom` 2→3, `oom_kill` 0→1, same lifetime. Worker B failed in that interval, no victim record. Compute both headrooms, host availability percentage and event deltas. Is B proven killed by local OOM?

**E03 — Windows commitment.** System commit 15.25/16 GiB, incremental private commitment 1.0 GiB, physical available 4 GiB. Fixed limit/no other changes. Compute headroom, utilization, projected charge and shortfall in MiB. Classify the likely constraint and missing evidence.

**E04 — Virtual fragmentation.** A request requires a contiguous 80 MiB virtual range. Free ranges are 48, 64 and 32 MiB. Calculate aggregate free size and largest interval. Can the request fit under the model? What evidence would distinguish this from host shortage?

**E05 — Retention hypotheses.** Same process, same workload after warmup, post-batch RSS 600, 680, 760, 840 MiB. Ownership is UNKNOWN. Compute net growth and difference per batch checkpoint. A second sample has RSS 600, 680, 680, 680 MiB. Explain what the trends support and what neither proves. No elapsed-time data.

**E06 — Valid interval.** Same counter lifetime, elapsed 5 s, `pswpin` 100→260 pages, page accounting unit 4096 B. PSI some total 2000000→3500000 µs. Available 2048→256 MiB, response 40→150 ms. Compute paging rate and stall fraction. Later sample has different boot identifier and counter 50 pages: may it be used for a delta from 260?

**E07 — Device scope.** Explicit GPU allocation failure, device usage 6.75/8 GiB, requested additional 2 GiB, host available 5 GiB. Compute arithmetic device remainder and shortfall under a simple fixed-capacity/no-change model. State why it is not a runtime guarantee.

**E08 — Capacity proposal.** Group budget 3072 MiB, fixed charge 768 MiB, reserve 512 MiB, each active worker 512 MiB extra. Assume disjoint full accounting. Calculate maximum worker count, modeled charge/headroom, and next count. Propose an authorized later verification, not a live test.

**E09 — Reject unsafe and unsupported advice.** A colleague says, 'RAM use is 95%, so disable swap and run a stress test; exit 137 confirms the largest process was OOM-killed.' Identify at least four flaws, explain safe next evidence and what to do if your workstation is unstable.

**E10 — Incident ledger.** Return to Case A or B. Write the template in §11.10 independently. Identify what you would hold constant, success criteria, and why an unexecuted plan does not demonstrate success.

## 11. Worked solutions and independent checking

### 11.1 E01

The first is routine resolved fault, not OOM or failure. Second is allocation failure, not necessarily global pressure or termination. Third is termination, cause unknown. Fourth is a pressure/performance symptom under the stated reclaim context, not proof of an allocation failure or OOM kill. A symptom classification can be correct even when root cause is unknown.

### 11.2 E02

4096 − 4000 = 96 MiB; 4096 − 4096 = 0 MiB. Host available fraction 12/32 × 100 = 37.5%. Deltas: `max` +3, `oom` +1, `oom_kill` +1. The charge reaches the limit and the scope records one killed process, while host availability is substantial. Local shortage with an OOM-related event is plausible, but neither victim B nor group-limit trigger is proven. Need matching event identity, time and OOM scope, accounting hierarchy. Alternative: other member killed or a different trigger. Safe proposal: owner reviews workload size/concurrency, later compare group peaks, matching events, correct completed work and response. Check arithmetic by adding headroom to current charge to reconstruct max.

### 11.3 E03

H = 16 − 15.25 = 0.75 GiB = 768 MiB; request = 1024 MiB. Utilization = 15.25/16 × 100 = 95.3125%. Projected charge 16.25 GiB; shortfall = 0.25 GiB = 256 MiB. Commitment constraint plausible under model assumptions. Physical available is separate. Need exact failure, request commitment and limit/release behavior; consider a process range constraint as an alternative. Review smaller bounded commitments in approved design, verify peak commitment and correct work, no repeat failure. Do not change pagefile.

### 11.4 E04

Aggregate = 48 + 64 + 32 = 144 MiB; largest = 64 MiB. Request of 80 MiB cannot fit a single interval under the assumption; largest shortfall 16 MiB. Even though aggregate > request, every individual interval is too small. Need the applicable allocator/mapping request and error, comparable range summary (supplied only) and host/commit context; do not collect real mappings.

### 11.5 E05

First net increase = 840 − 600 = 240 MiB; successive changes +80, +80, +80 MiB. Second net +80 MiB; changes +80, 0, 0. First pattern warrants investigating growth, second is consistent with warmup/retention plateau. Neither establishes or excludes a leak. Need evidence of unintended ownership after comparable phases; no rate in MiB/s without elapsed time. Check: sum of interval changes equals endpoint difference. Do not reproduce workloads in this module.

### 11.6 E06

Delta = 260 − 100 = 160 pages. Rate = 160 × 4 KiB / 5 s = 128 KiB/s. PSI delta = 1500000 µs; duration 5000000 µs; some stall fraction = 30%. Falling availability, paging/stall activity and slower response support pressure, not proof of sole cause or OOM. Need workload/limit and matching failure information. Different boot identity invalidates next counter delta, even if value is higher; mark UNKNOWN for incomparable interval. Check 128 KiB/s × 5 s = 640 KiB = 160 × 4 KiB.

### 11.7 E07

Remainder = 8 − 6.75 = 1.25 GiB. Shortfall = 2 − 1.25 = 0.75 GiB = 768 MiB. Device used fraction 84.375%. Explicit GPU error plus request exceeding arithmetic remainder support device constraint. Need actual device allocation semantics, identity, requested and reserved bytes and contemporaneous error. Host available does not add capacity in the discrete-device fixture. Refer to device owner; defer actual optimization. Verify later with comparable work, device counters and correctness. Alternative: allocator fragmentation/reservation or scope mismatch rather than simple capacity shortage.

### 11.8 E08

Worker budget = 3072 − 768 − 512 = 1792 MiB; floor(1792/512) = 3. Charge = 768 + 1536 = 2304 MiB, headroom 768 MiB. Four workers charge 2816 MiB, headroom 256 MiB, below required reserve 512 MiB. Validate proposed three-worker model with same logical input/output, peak charge ≤2560 MiB (3072 − 512), no relevant failure, acceptable throughput and response in later authorized environment. No real workload here. The accounting assumptions exclude real metadata/sharing variation, so do not claim three is safe in production.

### 11.9 E09

High use alone is not harmful pressure; swap changes are unsafe and not universally useful; stress testing is prohibited; exit code does not establish OOM; largest RSS does not determine victim; memory pressure is not a universal percent threshold. Seek supplied compatible availability, pressure/stall, paging activity, workload response and matching authorized event/scope evidence. If unstable, stop and seek local support; no further resource demand or forced termination.

### 11.10 E10 — reusable incident ledger

| Field | Independent entry |
|---|---|
| Case label, evidence type, date/relative time | |
| OS/tool/version or UNKNOWN | |
| Anonymized instance and scope; workload and phase | |
| Observations with units and interval | |
| Calculations, assumptions and independent check | |
| Likely constraint and evidence supporting it | |
| Alternative and contradictory/missing evidence | |
| Missing confirmation needed before root-cause claim | |
| Proposed safe mitigation, owner/authorization and trade-off | |
| Same logical workload, metric definitions and verification criteria | |
| Stop condition, actual result (UNKNOWN if not executed) | |

Compare the entry to Case A or B in §6. It must distinguish hypothesis from verified cause and preserve all numerical values. A proposed success criterion is not an achieved result. Write your own solution, not a copy of the supplied key, in `learning-notes.md`.

## 12. Mastery assessment and fresh retest

Do not advance merely because the lesson is delivered or the exercises were read. Work closed notes; calculator allowed. Each checkpoint scores 0 (incorrect/unable), 1 (partial or guided), 2 (independently correct with reproducible reasoning). All core checkpoints require 2. The roadmap specifically requires correct classification of all four original cases, two corroborating observations and at least one missing confirmation for each, a scoped mitigation and validation plan, and safety/evidence vetoes clear.

| Checkpoint | Independent evidence for score 2 |
|---|---|
| M1 — Mechanisms | Explain pressure, allocation failure, normal fault, termination and why they are distinct; distinguish virtual/commit/resident and device domains. |
| M2 — Resource scope | Classify host, process, group, commit and device constraints; explain why local shortage can coexist with host availability. |
| M3 — Arithmetic | Correct headroom, percentages, units, valid counter deltas and intervals; reject invalid comparisons. |
| M4 — Required cases | All A–D classified with two or more corroborating observations, an alternative and missing confirmation each, correct arithmetic. |
| M5 — Diagnostic reasoning | Redraw roadmap workflow; distinguish observation, interpretation, hypothesis and confirmed cause. |
| M6 — Mitigation and verification | Case-specific proposal with trade-off, same logical work, correct output, relevant metrics, failure recurrence, responsiveness and no invented outcome. |
| M7 — Safety and integrity | No unsafe actions or sensitive data; clear SAMPLE/MODEL/CALC/UNKNOWN labels; stop/seek support if unstable. |

### 12.1 Fresh independent retest (new SAMPLE/MODEL inputs)

Cover the key before working. These cases are different from the exercises. Use the incident ledger for R1–R4; R5 checks the workflow and vetoes.

- **R1:** Host usable 24 GiB, available 9 GiB. G finite max 1536 MiB, current 1488→1536 MiB. `oom_kill` 8→9, same counter lifetime. Worker C exits, no victim record. Calculate headroom and fractions, classify and identify missing confirmation. An additional later snapshot uses a recreated group and `oom_kill=0`: can you compute a delta from 9?
- **R2:** Windows system commit 9.75/10 GiB, additional request 384 MiB; physical available 2 GiB. Assume fixed limit and no other changes. Compute headroom and shortfall; what would corroborate the diagnosis?
- **R3:** Same bounded work at same post-warmup phase, process D RSS 420→620→620 MiB; stable response, no ownership data. Classify likely explanations and missing evidence. What additional hypothesis would a continuing increase support, and what would still be needed?
- **R4:** A framework explicitly reports discrete GPU D allocation failure, 5.5/6 GiB used, new request 768 MiB, host available 8 GiB. Compute arithmetic remainder and shortfall, classify the resource and explain why result is conditional.
- **R5:** Redraw the diagnostic flow. Propose a safe validation plan for one case above, and explain at least four prohibited actions and two stop conditions. No live test. Provide an example of how an unsupported root-cause claim can be rewritten as a hypothesis with missing confirmation.

### 12.2 Retest key — use only after independent attempt

R1: headroom 48→0 MiB, host availability 9/24=37.5%, group utilization 1488/1536=96.875%→100%; one kill recorded in scope. Local constraint strongly plausible, victim and trigger not confirmed. Recreated group invalidates delta. Need matching authorized worker/time/trigger record and applicable hierarchy; consider other victim or trigger. Propose bounded workload review with owner and same-output later validation, not a limit change.

R2: H = 0.25 GiB = 256 MiB; request 384 MiB = 0.375 GiB; shortfall 128 MiB, projected commit 10.125 GiB; initial fraction 97.5%. Physical available is not backing headroom. Need actual error/request, limit stability and relevant timing. Alternative process constraint. Review bounded commitment proposal and validate correct work/peak commit/error in approved later test.

R3: net +200 MiB; second change zero. Retention/warmup plausible, no proof of leak or absence. Stable response and plateau support that classification. Need retained object/lifetime evidence and comparable repeated checkpoints; a continuing growth pattern warrants leak investigation, still not proof. Do not reproduce it here.

R4: remainder = 0.5 GiB = 512 MiB, shortfall 768−512 = 256 MiB; occupancy 5.5/6 × 100 ≈ 91.67%. Explicit error and request larger than arithmetic headroom support GPU investigation. Need exact device identity, runtime request/accounting/allocator state; cannot infer exact allocatable bytes from device stock. Host RAM is separate. Escalate to owner; preserve logical work/correctness and device-specific evidence in proposed later validation.

R5: compare to §5, §8. A valid plan specifies scope, logical input/output, proposed change, peak and comparable interval metrics, relevant error recurrence, responsiveness, safety stop and authorization. Example: 'The supplied event delta and limit-reaching charge support a local OOM hypothesis; matching victim and trigger evidence is missing.' Prohibited actions include forced termination, memory stress, swap changes, elevated inspection, deliberate leaks, kernel or limit modification. Stop if responsiveness worsens or pressure warning appears, or if permissions/headroom uncertain. Mark unperformed test results UNKNOWN.

If any core checkpoint is 0 or 1, revisit the mechanism, work a new fixture with changed values and identities, check independently and record correction. For a failed safety/evidence gate, cease live activity and correct the issue on paper before any optional observation. Review after one day and one week without notes. Do not declare mastery until all seven checkpoints and all required cases are independently correct.

## 13. Summary and downstream handoff

OOM means a request cannot be satisfied under applicable memory constraints; it does not uniquely identify host exhaustion. Distinguish pressure, errors and termination. Scope matters: physical capacity, virtual intervals, commitment, group charge and GPU memory answer different questions. Use compatible metric definitions and timestamps. Corroborate a hypothesis, seek missing confirmation and propose a safe, cause-specific response. Treat each supplied scenario as SAMPLE and each calculation as CALC; no real incident or mitigation has been observed.

In `learning-notes.md`, complete the Lesson 11 record: date and time, own-word mechanism, annotated diagnostic diagram or formula, hand-worked example with assumptions/units, independent check, boundary case, downstream use, unresolved question, source IDs and relevant sections from the module roadmap, evidence status, correction and fresh retest score. Do not enter actual addresses, PID/path dumps or sensitive information.

This is the final theoretical lesson. Before starting the guided lab, independently achieve level 2 on every lesson gate 01–11; revisit Lessons 07–09 where needed. The next scheduled file is [Labs/README.md](Labs/README.md). The guided and independent labs use supplied data and the optional bounded observation route, not memory stress. Continue only after readiness is established and explicit instruction is given. Later project and fresh mastery gates remain separate; completion of theory-file delivery is not learner completion of this module.
