# 16 — GPU Utilization, VRAM, OOM and Compatibility Diagnosis

**Module:** 16 — GPU and AI Accelerator Architecture  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Lesson type:** Final theoretical lesson; conceptual diagnosis and safe observation  
**Suggested study time:** 2–3 hours for the core explanation and guided activity; take additional time for independent practice and remediation as needed.

## 1. Purpose, prerequisites and learning outcomes

A GPU can have almost all its memory occupied while performing very little computation. It can be recognized by the operating system while remaining unavailable to a machine learning framework. It can have enough advertised memory to store a model's weights but still fail while allocating a temporary buffer. It can report high activity while a service delivers poor throughput.

These are not contradictions. They arise because different measurements describe different parts of the system. The job of an engineer is to identify what a measurement actually means, locate the boundary at which a problem occurs, and choose evidence that can distinguish plausible causes. An expensive GPU upgrade, a driver reinstall or a memory-clearing operation is not a diagnostic method by itself.

This lesson integrates the architecture, memory, execution, software and resource-planning concepts from lessons 01–15. You will learn how to read supplied GPU telemetry, interpret a memory allocation failure, distinguish compatibility from capacity, and construct a safe diagnostic record. You will not run a benchmark, deliberately exhaust memory, launch a kernel or modify any system configuration.

### 1.1 Prerequisite recall

| Prior learning | Recall before proceeding |
|---|---|
| L01 — CPU versus GPU | Latency, throughput, serial work and dispatch overhead |
| L02 — Integrated and discrete GPUs | Shared physical memory versus separate VRAM pools |
| L04–05 — Execution and memory hierarchy | Resident warps/wavefronts, occupancy, registers, caches and global memory |
| L06–07 — Memory and interconnects | Capacity versus bandwidth, byte units, host-device transfer time |
| L10–11 — Precision and software stack | Bytes/value; device driver, runtime, library, framework and device visibility |
| L12–14 — Execution and interconnects | Logical workload, synchronization, device boundaries and communication |
| L15 — Training and inference | Weights, activations, gradients, optimizer state, workspace and KV cache |
| Earlier computer systems modules 05, 07–09, 11–15 as available | Memory, devices, processes, virtual memory, terminal, networking, authorization and virtualization |

If a prerequisite is unfamiliar, revisit its earlier lesson before interpreting the corresponding metric. No programming knowledge, installed AI framework, dedicated accelerator or administrator account is required for the core activity.

### 1.2 Learning outcomes

By the end of this lesson, you should be able to:

- Explain the distinction among GPU activity, memory activity, memory occupancy in bytes, execution-group occupancy and achieved computational rate.
- Interpret a metric using its source, device scope, unit, sampling period and timestamp.
- Calculate nominal memory free capacity, a proposed allocation shortfall and a conservative planning budget without allocating memory.
- Explain live tensor allocations, framework caching, memory outside a framework and fragmentation without assuming a leak from one reading.
- Separate device inventory, compatibility, capacity, host/data supply and device-execution symptoms.
- Use existing read-only inventory tools on an authorized system if available, or obtain the same conceptual learning outcomes from supplied data.
- Produce at least two plausible hypotheses and two safe discriminating observations for an ambiguous symptom, explicitly recording what remains unknown.
- Explain how memory, quality, latency, throughput, power, compatibility and cost constrain later workload changes.

### 1.3 Study and evidence boundaries

The default route is **Path B — hardware-independent**: paper, an existing calculator or a plain-text editor in your private learning workspace. All numerical traces in this lesson are invented for study; none were recorded from a running GPU.

**Path A — optional existing authorized hardware** is limited to the read-only observation instructions in section 11. Do not create a remote session, acquire GPU time, install anything, elevate privileges, or execute an AI workload for this lesson. Existing authorized remote sessions may be inspected only within their explicit scope; if a query could expose another tenant or incur cost, use Path B.

Use the module's evidence classes consistently:

| Class | Meaning in this lesson |
|---|---|
| `SPEC` | Published specification or documented capability/field definition, with exact product or software version and date |
| `EST` | Calculated estimate based on declared real or published inputs and explicit assumptions |
| `SIM` | Supplied invented readings, paper traces and arithmetic derived solely from invented inputs |
| `OBS` | A direct authorized observation, with scope, time, tool and actual units |
| `UNKNOWN` | Missing, unsupported, inaccessible, inconsistent or insufficient evidence |

A tool's expected output is not `OBS`. A documented memory capacity is not proof that a process can allocate all of it. A calculation using a real observation and assumptions is a derived estimate, not a measurement of the proposed workload. Missing information is not zero. Do not claim an actual failure was reproduced or corrected if you have only reasoned about a synthetic case.

## 2. The system being diagnosed

### 2.1 From application to hardware

A GPU workload passes through several layers. Each layer can fail or wait independently. Start by identifying the stage at which the reported symptom occurs rather than assuming all problems are GPU hardware problems.

```text
 Host application / request / dataset
        |
        v
 CPU preparation, storage or network input, batching, queueing
        |
        v
 Framework and operator selection ----> framework memory accounting
        |
 Compute libraries, runtime and driver -> compatibility and allocation errors
        |
        v
 Device command queues / transfer engines ----> transfer activity
        |
        +--------------------+
        v                    v
 SMs / CUs / matrix units    Device memory controllers and VRAM
        |                    |
        +--------------------+
        |
        v
 Completion / result copy / CPU postprocessing / response

 Device telemetry: activity, capacity, clocks, temperature, power
 Application telemetry: request counts, stage times, errors, task quality
```

This is a conceptual architecture, not a literal universal driver or hardware layout. On an integrated accelerator, CPU and GPU may use the same physical RAM; on a discrete accelerator, a host-device transfer may cross an interconnect. Different execution engines may be active at different times, and work may overlap. A GPU engine may be busy while the CPU simultaneously prepares another input.

An **inventory** answers what resources and software are visible. **Telemetry** is information reported about their state over time. A **diagnostic hypothesis** is a possible explanation for a symptom that has not yet been established as the cause. A **discriminating observation** is a check whose result could make one explanation more plausible than another. A **root cause** requires enough evidence to explain the failure; it cannot be inferred from a correlation alone.

### 2.2 Identify the failure stage

| Category | Typical symptom | First question |
|---|---|---|
| Inventory | Device absent from an expected inventory | Are we observing the correct authorized host, device and environment? |
| Compatibility | Device visible but backend initialization or operator fails | Does this exact build support the GPU, driver, OS and workload? |
| Capacity | Memory allocation fails during loading, execution or a later peak | What allocation was requested, on which memory domain, at what time? |
| CPU/data bottleneck | Long input wait or queueing while GPU activity is low | Is useful work arriving fast enough, and where is the wait? |
| Device execution | Kernels run, but work completes slowly or reports errors | Is the limitation computation, data movement, dependency, thermal/power policy or another execution condition? |

These categories are not mutually exclusive. An unsupported optimized implementation could fall back to a slow one; a large cache can coexist with CPU input starvation. Diagnose one observation at a time and avoid forcing every symptom into a single category.

### 2.3 Observe the correct scope

A reading may describe an entire physical board, one device, one hardware partition, a GPU engine, a process or a framework allocator. A virtual machine, container or managed service may expose only a subset of devices or metrics. A process-local ordinal such as GPU 0 need not refer to the same physical device as GPU 0 in another environment. Shared or integrated memory may be managed by the OS rather than treated as a separate fixed VRAM pool.

Always write a safe device alias (such as Device A), device type, relevant software versions if available, timestamp and scope. Map aliases only using information that you are authorized to access. Do not publish serial numbers, UUIDs, PCI addresses, usernames, hostnames, process identifiers, unrelated process records, private file paths or credentials. Do not assume a metric from the whole host represents your own process.

## 3. GPU utilization, sampling and execution metrics

### 3.1 Activity is not computational efficiency

A utilization counter describes activity according to the tool's definition. For example, on supported NVIDIA devices, the GPU utilization field in NVIDIA SMI measures the portion of its recent device-dependent sample interval in which at least one kernel was running. Its memory utilization field concerns time during which device memory was accessed. Neither field directly counts completed floating-point operations, bytes allocated, or the fraction of execution lanes doing useful arithmetic. Other vendors expose different engine definitions and averaging schemes.

In a simplified time-activity model:

\[
U_{activity}=\frac{t_{active}}{t_{window}}\times 100\%.
\]

The numerator is time satisfying the specified activity condition, not the sum of every thread's runtime. If two kernels overlap, the same wall-clock interval must not be counted twice for this time-based metric. A value of 100% means the defined activity condition held throughout the sample window, not that all SMs, Tensor Cores or arithmetic pipelines operated at their maximum rate.

**Worked example 1 (SIM).** A defined 200 ms observation window contains 40 ms of kernel activity. Activity is `40 / 200 × 100 = 20%`. Suppose a much shorter window of 50 ms covers 40 ms of that burst. Its reading is `40 / 50 × 100 = 80%`. Both can describe the same execution episode. They cannot establish the GPU's instruction efficiency.

```text
 Time (ms)    0       40      80      120     160     200
              |-------|-------|-------|-------|-------|
 Kernel       [ ACTIVE ]       idle / wait / other host work

 Window A     |<------------------ 200 ms ----------------->|
 Window B     |<-- 50 ms -->|
 A: 40/200 = 20%         B: 40/50 = 80%
```

The diagram uses idealized exact intervals. The NVIDIA SMI hardware sampling period varies by device (documented examples range from roughly one-sixth of a second to one second); our 50 ms teaching window is not a claim that the utility supports that interval. Polling a tool every second does not necessarily set the internal hardware averaging window to one second. A cached, delayed or rounded reading may not represent the exact event time.

### 3.2 Distinguish six different questions

| Metric | Question answered | What it does not establish |
|---|---|---|
| GPU activity (%) | How much of the defined window did the measured engine meet its activity condition? | Peak FLOP/s utilization or number of useful lanes |
| Memory activity (%) | How active was the defined memory engine or access condition? | Bytes occupied or exact bandwidth |
| Memory used (MiB, GiB, GB) | How much memory is reported used within this accounting scope? | Current arithmetic activity or largest possible allocation |
| Achieved bandwidth (GB/s) | How many bytes crossed the defined memory boundary per second? | Allocated capacity or necessarily the time-based memory activity percentage |
| Execution-group occupancy (%) | How many resident/active execution groups relative to the architecture's maximum, using the stated definition and measurement boundary? | Overall application utilization or arithmetic efficiency |
| Achieved throughput (items/s, tokens/s, FLOP/s) | How much defined useful work or arithmetic is completed per unit time? | Latency of each request, capacity fit or numerical correctness |

Here occupancy uses the execution-resource concept from lesson 04, not VRAM occupancy in bytes. A theoretical occupancy calculation based on register and shared-memory limits is an estimate of residency, whereas achieved occupancy is a measured execution metric. Neither should be substituted for the GPU activity field. Do not assume identical activity definitions for AMD GFX, memory-controller metrics, Windows engine metrics and NVIDIA SMI.

**Worked example 2 (SIM).** Suppose a synthetic architecture allows 64 resident warps per SM, and a simplified calculation yields 16. The modeled occupancy is `16 / 64 × 100 = 25%`. In an independent window, a reported GPU activity of 90% is possible. The values have different denominators and describe different conditions. You cannot multiply them to infer 22.5% of peak compute.

### 3.3 Combine samples correctly

For nonoverlapping windows with known durations and comparable definitions, the time-weighted mean is

\[
\bar U=\frac{\sum_i U_i\Delta t_i}{\sum_i\Delta t_i}.
\]

When `U` is expressed as a percentage, the result is also a percentage. Three equal-duration windows reporting 0%, 100%, 0% have an average of about 33.33%. For unequal windows of 100 ms at 80% and 300 ms at 20%, the result is `(80 × 100 + 20 × 300) / 400 = 35%`, not the simple mean of 50%.

Do not apply this formula to arbitrarily spaced snapshots whose underlying averaging intervals are unknown or overlapping. You may describe the observed values but must label the time-weighted activity unknown. Likewise, an average across devices is not a single-device utilization metric; keep the device scopes separate.

## 4. VRAM capacity, free memory and allocation planning

### 4.1 Capacity arithmetic

Memory is a collection of storage locations. A discrete GPU generally has local memory such as GDDR or HBM. Capacity is the amount of storage; bandwidth describes the rate of data movement through a specified interface. The runtime may use local memory for weights, tensors, cached data, communication buffers, temporary workspace, driver allocations and other purposes.

Define a simplified accounting domain with total capacity `C`, occupied capacity `U`, and free capacity `F`:

\[
F=C-U.
\]

This equation assumes every non-free byte is included in `U`, with aligned units and time. Real tools may report a separate reserved category, OS-managed memory, accounting overhead or rounded values. When a tool separately reports mutually exclusive reserved, used and free fields, use the documented accounting convention rather than subtracting the reserved amount a second time. If a partition has a smaller budget than the physical GPU, use the partition's budget.

If a hypothetical additional request of size `R` must come entirely from this free pool, with no releases, reclaim or change to any other allocation, its nominal shortfall is

\[
D=\max(0,R-F).
\]

A zero shortfall is not a guarantee of allocation. The request may have alignment requirements, additional overhead, a smaller process limit, fragmentation, or a changing memory state.

### 4.2 Original roadmap memory example

All figures below are synthetic, within one hypothetical discrete-device memory domain.

| Quantity | Value |
|---|---:|
| Total | 8,192 MiB |
| Used | 7,680 MiB |
| Free | 512 MiB |
| Proposed new request | 1,024 MiB |

- Check the ledger: `7,680 + 512 = 8,192 MiB`.
- Convert: `8,192 MiB / 1,024 = 8 GiB`; `512 MiB = 0.5 GiB`; `1,024 MiB = 1 GiB`.
- Used fraction: `7,680 / 8,192 × 100 = 93.75%` (about 94%).
- Shortfall: `1,024 − 512 = 512 MiB`.

```text
 Simplified 8 GiB memory pool (SIM)
 |<----------------------- 8,192 MiB ----------------------->|
 |                  7,680 MiB occupied                    | F |
                                                         512
 New request: 1,024 MiB = 512 MiB available + 512 MiB shortfall
```

**Interpretation:** The proposal exceeds current nominal free capacity by 512 MiB under the stated no-reclaim assumptions. Reject the proposed new request in this paper exercise. Do not attempt an actual allocation to confirm it. This is a capacity warning, not evidence of a real out-of-memory incident.

### 4.3 Headroom and consistent units

Recall that `1 GB = 1,000,000,000 bytes`, whereas `1 GiB = 1,073,741,824 bytes`. A published 8 GB is about 7.45 GiB; an actual report of 8,192 MiB equals 8 GiB. Do not silently treat these as interchangeable.

A conservative budget for an additional live requirement can include a planning margin `M` for unknown or changing demand:

\[
H=F-M,\qquad D_{plan}=\max(0,R+M-F).
\]

If `H` is negative, even the chosen planning margin cannot be maintained with the present usage. The margin is not a new actual allocation. Do not subtract it twice if it was already excluded from a declared planning limit.

**Worked example 3 (SIM).** Total 16 GiB, occupied 12 GiB, proposed temporary workspace 3 GiB and additional margin 1.5 GiB. Nominal free is 4 GiB. The request alone fits the simplified arithmetic, but the additional planning requirement is 4.5 GiB. Planned headroom after the proposal is `4 − 3 − 1.5 = −0.5 GiB`. The plan is rejected despite 4 GiB nominal free. The chosen margin is an assumption, not a universal rule for all models.

### 4.4 High memory usage with low activity

Suppose a service loads model weights at startup and keeps them resident so that future requests do not reload them. While the service waits for input, many bytes remain allocated but little GPU work executes. Some runtimes also retain reusable buffers or cache blocks. A model can therefore report high memory usage at a quiet instant. That state may be intentional and useful.

The converse also occurs: a small kernel can repeatedly compute on a tiny set of inputs, yielding high activity and low capacity usage. Neither pattern alone proves waste, a leak, or a bottleneck.

Integrated and shared-memory systems need different budgets. If the OS shares physical RAM with a GPU, simultaneous CPU and GPU demand, memory pressure and OS policies matter. Do not add a reported shared GPU memory limit to installed RAM, or add it to dedicated VRAM and assume one fast contiguous allocation. For multi-GPU systems, evaluate each device's own budget and supported partition strategy (L14).

## 5. Framework memory, caching and fragmentation

### 5.1 Three accounting boundaries

A framework often needs many temporary arrays. Requesting and releasing physical device allocations every time can be expensive and may introduce coordination overhead. A caching allocator obtains larger regions from the underlying device allocator and reuses portions of those regions for later requests.

For an example PyTorch-style caching allocator, `memory_allocated()` describes memory occupied by tensors for the selected device; `memory_reserved()` describes memory managed by that allocator. The latter can include regions not occupied by currently live tensors. These names describe a particular framework's accounting, not universal counters. Other libraries, contexts, driver reservations and other applications can use memory outside that allocator.

```text
 Device accounting scope (one device, same instant)
 +--------------------------------------------------------------+
 | Framework allocator's reserved pool | Other use | Nominal free |
 | +-----------------+---------------+ |           |              |
 | | Live tensor     | Pool remainder| | Contexts, |              |
 | | allocations     | reuse / split | | libraries,|              |
 | |                 | / pending ... | | others ...|              |
 | +-----------------+---------------+ |           |              |
 +--------------------------------------------------------------+
```

This teaching ledger assumes disjoint categories and comparable accounting. Actual device reporting may separately expose driver-reserved bytes, include OS-managed memory or use different granularity. Framework reserved memory is not the same as a driver's separately reported reserved memory. Framework-reserved memory already contains framework-allocated memory; adding both would double-count live tensors.

### 5.2 Original roadmap allocator example

Suppose the framework reports 4 GiB allocated and 6 GiB reserved (SIM).

`Pool remainder = 6 − 4 = 2 GiB`.

The 2 GiB gap is memory in the reported allocator pool beyond live tensor allocations. It is not necessarily a leak, not necessarily all immediately reusable for a given request and not necessarily releasable to another process as one block. Cached blocks may be reusable, split, awaiting completion, or constrained by allocator policies. Allocation and reserved metrics should be compared for the same device, process, allocator and time.

**Worked example 4 (SIM).** In a simplified 12 GiB device ledger, reported occupied memory is 9 GiB. The framework's reserved pool is 6 GiB, including 4 GiB allocated to tensors. Under the explicit assumption that the pool is fully included in the 9 GiB and the remaining categories are disjoint:

| Component | GiB |
|---|---:|
| Live tensor allocations | 4 |
| Remaining allocator pool | 2 |
| Other occupied memory | 3 |
| Nominal device free | 3 |
| Total | 12 |

The residual other use is `9 − 6 = 3 GiB`. It cannot be attributed to a particular process, driver or library from subtraction alone. If readings come from different timestamps or scopes, even that residual is not trustworthy. Some communication libraries allocate outside the framework, so allocator-specific profiling cannot reveal the entire device's usage.

### 5.3 Fragmentation as an allocator problem

Imagine an allocator that can reuse a request only within one of its existing suitable free blocks and cannot split the request across several unrelated blocks or obtain a new block. Its free pieces total 6 units but no one free piece is larger than 3 units.

```text
 Simplified pool before hypothetical 4-unit request (SIM)
 | Live 2 | Free 3 | Live 2 | Free 2 | Live 2 | Free 1 |
            ^^^^^^            ^^^^            ^^
 Total free = 3 + 2 + 1 = 6 units; largest free piece = 3 units.
```

The 4-unit request fails in this artificial allocator even though 6 units are free in total. This is an illustration of external fragmentation at a particular allocation layer. Internal fragmentation describes unused space within allocated blocks due to sizing, padding or granularity. Actual GPU allocators can split, combine, reclaim, map virtual memory, use different pools or obtain new regions. The example does not require physical VRAM to be contiguous for every GPU allocation, nor does it establish that a specific allocator will fail.

### 5.4 Cache versus leak

A leak is memory that remains allocated when it should have been released, for example because an application retains references unnecessarily. A high reserved value alone is not enough evidence. Examine existing observations at comparable lifecycle stages and workload conditions. A rise in live allocation over repeated equal requests may support a retention hypothesis, but growing request length, concurrency, legitimate caches or changing inputs could explain it too. A plateau in allocated memory while reserved grows and then stabilizes may be consistent with allocator reuse.

A cache-release operation can relinquish unused cached segments in supported implementations, but cannot release still-live tensors simply by being called. It may not improve the process's allocatable memory and can add allocation latency later. Do not run cache clearing, allocator tuning, forced garbage collection, process termination or any resource-changing operation in this lesson. Later controlled diagnosis may consider workload or allocator changes with authorization, a measured baseline, rollback and quality checks.

## 6. Out-of-memory failures and their possible causes

### 6.1 What an OOM means

An out-of-memory (OOM) failure means an allocation or resource request could not be satisfied at the relevant layer. It is not necessarily a statement that every physical byte of a GPU is occupied. For diagnosis, identify the memory domain, failing operation, requested amount and allocation scope. An OS host-memory exhaustion event is different from a GPU runtime allocation failure. A process killed by the host or container memory policy may not have experienced a device OOM at all. An illegal memory access is a different class of error and cannot be treated as evidence of insufficient capacity merely because the application stopped.

In a conventional AI workload, the allocation lifecycle may resemble this:

```text
 Start process
     |
     v
 Initialize device and runtime ----> contexts and library allocations
     |
 Load weights ---------------------> long-lived model payload
     |
 Prepare batch / request ----------> input and temporary buffers
     |
 Execute operator -----------------> workspace and intermediate peak
     |
 Training only: backward/update --> gradients and optimizer state
     |    OR inference: generation -> cache and request-state growth
     v
 Complete operation / release or reuse temporary storage
```

The order is illustrative; actual runtimes may allocate eagerly, lazily, reserve large pools at startup, recompute intermediates or reuse storage across requests. The stage of failure provides useful context but does not uniquely identify the cause.

| Possible cause | Mechanism | Useful existing evidence |
|---|---|---|
| Weight payload exceeds budget | Required persistent parameters cannot fit the supported placement | Model configuration, precision, device-local budget, load failure stage |
| Temporary peak | A workspace, activation, gradient or cache allocation overlaps existing demand | Requested allocation, phase, peak record, concurrency and input shapes |
| Fragmentation | Available blocks or allocator pools cannot satisfy the request at that instant | Existing allocator summary or trace, compatible scope and timestamp |
| Competing workload | Other authorized processes, tenants or device services consume resources | Approved aggregate device usage and own allocator usage; owner-provided resource record |
| Retention or legitimate growth | Live objects or cache state remain resident between requests | Existing records of live versus reserved memory at matched lifecycle points |
| Smaller effective budget | Partition, OS policy, runtime cap or process quota limits usable memory | Resource allocation contract, partition scope and reported limits |

### 6.2 Peak rather than average demand

A model may fit when idle but fail later. Consider the following synthetic device with a 12 GiB planning limit and no separate reserved margin in the ledger:

| Phase | Weights | Other persistent memory | Concurrent temporary memory | Total live demand |
|---|---:|---:|---:|---:|
| Loaded | 6 GiB | 1 GiB | 0 GiB | 7 GiB |
| Forward | 6 GiB | 1 GiB | 3 GiB | 10 GiB |
| Output workspace overlaps forward state | 6 GiB | 1 GiB | 5.5 GiB | 12.5 GiB |
| After temporary release (hypothetical) | 6 GiB | 1 GiB | 0 GiB | 7 GiB |

The modeled peak is 12.5 GiB, exceeding the limit by 0.5 GiB. The final row is a hypothetical planned lifecycle state, not a claim that the failing operation completed. Do not add temporary amounts from mutually exclusive phases, but do add allocations that coexist. If these were real observations, the recorded peak could still underestimate an unobserved transient; a few samples do not establish the true maximum.

### 6.3 Batch, context and precision changes are trade-offs

Suppose a synthetic inference device has a planning limit of 12 GiB. Persistent weight and runtime demand is 7 GiB. Each simultaneous request adds 0.75 GiB of independent live state, and the plan requires a 1 GiB margin. Under these simplifying assumptions:

\[
N_{max}=\left\lfloor\frac{12-7-1}{0.75}\right\rfloor=5.
\]

Five requests require `7 + 5 × 0.75 + 1 = 11.75 GiB`, leaving 0.25 GiB. Six require 12.5 GiB and fail the planning check. This is a nominal concurrency estimate, not a measured service limit or launch instruction. Real request memory can be nonlinear, heterogeneous and pooled; preallocated cache capacity may not shrink merely by limiting individual context length.

A smaller batch may reduce activation or workspace demand but decrease throughput. A shorter context may reduce logical cache demand but also alter the task, truncate required information or leave a statically provisioned pool unchanged. Reduced precision may save payload and bandwidth but introduces format support, conversion, metadata and accuracy concerns. Offloading can exchange device pressure for host memory and transfer overhead. Partitioning needs support and per-device budgets. These are potential later engineering interventions, not changes to perform now.

### 6.4 Respond to a reported OOM safely

Record the exact redacted error category from an already available authorized report, the device alias, phase, requested bytes, and applicable capacity. Reconstruct the live memory budget, including units, other allocations and margin. If the proposed plan does not fit, reject it provisionally. If it fits but the historical report shows failure, investigate scope, timing, allocator behavior, resource limits and temporary requirements. Do not repeatedly retry the failing workload to gather evidence. Do not terminate other processes, reset the device, or expand permissions. A production service owner should decide any recovery action under the approved operational process.

## 7. Hardware-software compatibility diagnosis

### 7.1 Detection, availability and correct execution

Recall the software stack from L11. A GPU's physical presence, OS enumeration, management-tool visibility, framework visibility, supported operator implementation and correct execution are separate checkpoints.

```text
 Physical device or assigned virtual device
        |
        v
 OS enumerates device? -------------------> inventory issue / UNKNOWN
        |
 Driver can manage visible device? ------> driver or permission issue / UNKNOWN
        |
 Runtime and libraries compatible? -------> software compatibility issue / UNKNOWN
        |
 Framework build exposes GPU backend? ---> backend or environment issue / UNKNOWN
        |
 Process authorized to access device? ---> visibility / isolation issue / UNKNOWN
        |
 Operator, shape, precision supported? --> workload eligibility issue / UNKNOWN
        |
 Memory budget sufficient? --------------> capacity issue / UNKNOWN
        |
 Candidate for later authorized execution and correctness testing
```

The negative/unknown branches are investigation categories, not automatically established diagnoses. Some checks may be done in a different order. All necessary conditions must hold; documentation alone does not prove that an application ran successfully.

### 7.2 CUDA and ROCm distinctions

NVIDIA management-tool visibility shows that a management interface can report the device within its current scope. It does not establish that the selected application is built for CUDA, that its libraries can load, that its required GPU architecture is supported, or that it has access inside a container. The CUDA version associated with a driver report describes the driver's supported CUDA interface level, not necessarily an installed development toolkit or the runtime bundled in a framework. Current versions of tools can label kernel-mode and user-mode driver versions separately; older output labels differ.

CUDA has documented backward, minor-version and forward-compatibility mechanisms subject to specific hardware, driver, feature and binary requirements. A driver and toolkit number do not have to be identical in every valid configuration. A higher printed version is not a universal guarantee. Verify the exact release family, architecture target, runtime and application features against the applicable support documents rather than changing a driver based on one number.

AMD ROCm likewise has release-, GPU-, architecture-, OS- and driver-specific requirements. An AMD display GPU appearing in a desktop inventory is not sufficient to establish supported ROCm compute. HIP source portability does not establish binary or runtime compatibility. PyTorch ROCm builds can use CUDA-named Python interfaces; the API spelling alone does not determine the physical GPU vendor. A CPU-only framework build does not become GPU-enabled just because a GPU is installed.

A container can bundle user-space dependencies but still needs appropriate host/device support and authorized device exposure. A missing device in the container may reflect the resource assignment, not a hardware fault. A virtual GPU or partition may expose only a subset of the physical capacity or counters. Do not bypass access controls, change device visibility variables or launch a new container for this exercise.

### 7.3 Compatibility record example (SIM)

A supplied case reports a visible NVIDIA GPU and a successful management query on the host. A framework's existing diagnostic record says its build is CPU-only. The recorded job has no GPU execution. The following reasoning does not require any runtime probe:

| Necessary condition | Status | Reason |
|---|---|---|
| Host management visibility | Supported within recorded scope | Supplied management record |
| GPU architecture support by chosen build | UNKNOWN | Exact target support not supplied |
| OS/runtime/driver compatibility | UNKNOWN | Full software tuple not supplied |
| Framework GPU backend | Unsupported for this build | Supplied CPU-only build description |
| Process visibility / permission | UNKNOWN | No process-scoped evidence |
| Operator and precision eligibility | UNKNOWN | No workload support evidence |

Reject the proposed GPU route with the recorded CPU-only build. It is not necessary to invent the status of the remaining conditions. Request the owner's approved build manifest and applicable support matrix before proposing a different environment. The GPU itself has not been shown to be defective.

In a different case, every documented requirement is supported but no execution record exists. Call it a documented candidate, not a verified working deployment. If an unsupported GPU target or a missing runtime library is reported, record that specific evidence and distinguish it from a memory allocation failure. For this lesson, framework API names such as `torch.cuda.is_available()` are vocabulary for interpreting already available records, not instructions to import a framework or initialize a GPU runtime.

## 8. Temperature, power, clocks and throttling

### 8.1 What the readings mean

| Field | Meaning | Important qualification |
|---|---|---|
| Temperature (°C) | Reading from a specified sensor, such as GPU core or hotspot | Different sensors and models have different limits; do not compare against one universal threshold |
| Power (W) | Rate of energy use at the reported boundary | Instantaneous, averaged, board, chip, module and whole-system measurements differ |
| Core/graphics clock (MHz) | Frequency of a reported clock domain | Not every instruction or execution lane completes an operation every clock |
| Memory clock (MHz) | Frequency of a memory clock domain | Does not by itself establish effective transfer rate or bandwidth |
| Performance state / clock-event reason | Device policy or event influencing frequency or performance | Names and availability differ by vendor, hardware and version |

Accelerators may dynamically choose clocks to suit workload, temperature, voltage and power policy. **Throttling** refers here to a policy or protection condition reducing performance or clock rates relative to a relevant target. Low clocks during idle periods can be expected and do not prove a thermal problem. A temperature alone does not prove throttling; look for the documented event reason and corresponding time-aligned workload behavior. A counter can be cumulative rather than a current active flag; record its definition.

**Worked example 5 (SIM).** Two already supplied workload samples refer to the same hypothetical board, same temperature sensor and clock domain. During a steady requested workload, sample A reports 1,500 MHz, 65 °C and 140 W; sample B reports 1,200 MHz, 82 °C and 150 W. The clock is 20% lower (`(1,500 − 1,200)/1,500 × 100`). This alone does not prove thermal throttling or a 20% throughput reduction. Relevant discriminating evidence would include the documented clock-limiting reason, the same workload phase and completed work in each interval. No temperature value here is a recommended target or universal danger threshold.

### 8.2 Power versus energy versus cost

If average power at a defined system boundary is `P` watts over `t` seconds, energy is `E = P × t` joules. If `t` is in hours, `E_kWh = P × t / 1,000`.

For a synthetic full-system workload drawing an average 250 W for 12 seconds, energy is 3,000 J (3 kJ). If 100 accepted requests complete, it is 30 J per accepted request. A 200 W route lasting 20 seconds for the same 100 accepted requests consumes 4,000 J, or 40 J/request. Lower power does not necessarily mean lower energy to complete a task. If the first device is reserved for 2 hours at an illustrative ₹80 per GPU-hour, the rental is ₹160, independent of whether its activity is 20% or 90% under this flat reservation assumption. Actual billing rules, system power, accepted outputs and additional costs must be verified separately.

If an existing tool reports a critical hardware event or an unsafe condition, stop this optional observation route and report it to the authorized owner. Never provoke thermal conditions, change power limits, override cooling policy, overclock, reset counters, or attempt repairs to collect learning evidence.

## 9. Evidence-based diagnostic workflow

### 9.1 From symptom to conditional conclusion

```text
 Symptom (what happened?)
       |
       v
 Evidence (what source, window, scope, unit and timestamp?)
       |
       v
 Classify candidate stage (inventory / compatibility / capacity /
                          CPU-data supply / device execution)
       |
       v
 List plausible hypotheses; separate known facts from UNKNOWN
       |
       v
 Choose smallest safe discriminating observation
       |
       v
 Interpret new evidence, update hypotheses, state limitations
       |
       v
 Conditional recommendation for later controlled validation
       OR escalate to authorized owner if unsafe or unresolved
```

The procedure is iterative. A new observation can change the classification, and more than one limiting factor may be present. Do not present a guess as a root cause, even if it is common in industry. Begin with existing evidence, then propose only the least-disruptive observation necessary to narrow the possibilities.

### 9.2 Original roadmap diagnostic case

Synthetic report: GPU activity 5%, memory used 94% (rounded), and slow preprocessing. The device has 8,192 MiB total, 7,680 MiB occupied and 512 MiB free under the simplified ledger in section 4. The activity refers to one documented window; slow preprocessing refers to an existing application report, without a complete latency distribution.

| Hypothesis | Why plausible | Safe discriminating observation | What would weaken it? |
|---|---|---|---|
| H1: CPU/input supply is slow | Preprocessing is reported slow and accelerator activity is low | Compare existing per-stage preprocessing time, queue state and device activity in the same interval | Ready work is continuously queued and preprocessing latency is normal |
| H2: Idle model or reusable cache is resident | High occupied capacity does not require ongoing computation | Inspect an already recorded own allocator ledger and model lifecycle state, or an owner-approved aggregate record | Live memory grows unexpectedly across matched idle stages or model is not resident |
| H3: Brief bursts were missed | Activity depends on sampling interval | Review a small number of existing time-aligned samples or an authorized limited read-only observation | Defined repeated windows show continuously low activity during pending work |

None of these hypotheses is established as the sole root cause. The 94% reading also supports a capacity-planning concern; the proposed 1,024 MiB allocation fails the no-reclaim budget. It does not prove a historical OOM occurred. The justified conclusion is that a new allocation cannot be planned safely from the current free capacity, and that host/input timing and resident-state evidence should be examined before considering any changes.

### 9.3 Read a synthetic timeline

Each row represents a separate, equal one-second activity window. Memory usage is a synthetic end-of-window snapshot; stage wait is a supplied total from the same own-job window, not a kernel time. The hypothetical device capacity is 8,192 MiB throughout. Assume the activity definition is the same across all windows.

| Window | GPU activity | Memory activity | Occupied VRAM (MiB) | Input wait (ms) | Completed requests |
|---|---:|---:|---:|---:|---:|
| 0–1 s | 5% | 4% | 7,680 | 800 | 2 |
| 1–2 s | 90% | 50% | 7,744 | 40 | 20 |
| 2–3 s | 10% | 6% | 7,680 | 750 | 3 |
| 3–4 s | 15% | 8% | 7,680 | 700 | 4 |

Interpretation:

- Mean GPU activity over the four equal windows is `(5 + 90 + 10 + 15)/4 = 30%`.
- Mean memory activity is `(4 + 50 + 6 + 8)/4 = 17%`; this is not a bandwidth calculation.
- The maximum sampled occupied capacity is 7,744 MiB, leaving 448 MiB in that snapshot. It is not necessarily the true peak between samples.
- The first, third and fourth windows have high input wait and relatively low activity. The second has little input wait and higher activity; this pattern supports, but does not establish, a host/input bottleneck.
- Completed requests sum to `2 + 20 + 3 + 4 = 29`, yielding `29 / 4 = 7.25 requests/s` over this observation interval. This is a SIM throughput calculation, not a measured production rate or per-request latency.

A more complete comparison would check request sizes, accepted output quality, queue and stage definitions, other workload activity and whether the recorded GPU belongs to this job. Do not infer that a new GPU would solve the problem. A larger GPU might remain underfed by the same host pipeline.

### 9.4 Distinguish bottleneck from error

| Symptom combination | Candidate diagnosis | Next evidence, not an automatic fix |
|---|---|---|
| Low activity, high memory occupancy, no requests queued | Idle resident model or retained cache | Existing request arrival counts and model lifecycle record |
| Low activity, pending requests, slow input stage | CPU, storage, network or scheduling bottleneck | Existing stage timing and queue state; compare matching windows |
| High activity, low achieved throughput | Inefficient workload, memory/communication waits, many small kernels, workload mismatch | Existing work/quality counts, stage durations, supported execution path |
| Device visible, backend unavailable | Build, visibility, permission or version incompatibility | Exact environment and approved support matrix |
| Allocation failure with little reported free memory | Capacity pressure, transient peak or smaller usable budget | Error stage, requested size, same-device ledger and allocation scope |
| Allocation failure despite apparently sufficient total free | Timing mismatch, fragmentation, allocation limits or omitted overhead | Existing allocator/accounting record; verify scope and phase |
| Frequency drops with active clock-limit event | Power/thermal or another documented limiting policy | Sensor and event definitions, matching workload phase, owner review |

A percentage is not enough to classify a device as underutilized or to decide its optimal size. Resource efficiency must consider accepted work, latency, throughput, cost and operational objectives at the application boundary.

## 10. Engineering applications and decision trade-offs

### 10.1 Practical industry scenarios

**ML training:** A larger batch increases activations, and optimizer state may appear later in the first update. Existing phase-specific peaks can explain why a model loads yet training fails. Check the memory ledger and precise failure stage rather than concluding the weights are too large.

**LLM inference:** A resident model uses memory when no tokens are generated. Concurrent sequences, KV cache allocation, temporary workspace and request length may dominate capacity under load. A high idle reserved amount may be deliberate preallocation. Compare accepted requests and token counts, TTFT (time to first token), inter-token timing and end-to-end latency separately. Preserve the requested task quality when considering future quantization or context limits.

**Data engineering and service pipelines:** Slow decoding, preprocessing, storage reads, network delivery or CPU scheduling may starve a GPU. Compare time-aligned input-ready state and stage timing. An accelerator's activity may be low because it is waiting for a dependency rather than because it is too small.

**Multi-GPU platforms:** Each device may have different memory pressure and activity. A slow or unavailable rank can delay others at collective boundaries. An average across GPUs can hide an overloaded device. Use per-rank records with matched device aliases and communication phase; respect the authorization boundary for shared systems.

**Platform engineering:** Monitoring can distinguish inventory/availability alerts, capacity alarms, activity changes, hardware health and service-quality alerts. Repeated warnings can be useful signals, but alert thresholds require workload baselines, device definitions and service objectives. Do not adopt a universal temperature, memory or utilization threshold from a teaching example.

### 10.2 Compare alternatives under matched boundaries

A simplified sequential pipeline processes 20 items per batch. It spends 60 ms on host preparation, 10 ms on transfer, 20 ms on device computation and 10 ms on other work, with no overlap or queueing. Baseline time is 100 ms, and the batch service rate is 200 items/s. A hypothetical device upgrade halves compute time only: total 90 ms, rate about 222.22 items/s, speedup about 1.11×. A hypothetical improvement that halves host preparation only: total 70 ms, rate about 285.71 items/s, speedup about 1.43×.

This is a SIM comparison using equal batch size and accepted output quality. It establishes no actual improvement. If host work overlaps computation, the sum-of-times model would not apply. Actual changes can introduce new delays, memory demand or costs. The example illustrates why the limiting stage should guide a later experiment rather than selecting hardware based on utilization alone.

A useful decision record should state: the symptom and affected objective; supported evidence and its boundary; remaining hypotheses; proposed low-risk observation; estimated resource impact; accepted quality and latency constraints; and owner authorization for any future change. A recommendation to defer a purchase or collect better evidence is a legitimate engineering outcome.

## 11. Optional safe read-only inventory and monitoring (Path A)

The core lesson and assessments can be completed entirely with supplied synthetic evidence. This optional path is observational only. If the current authorized environment lacks the indicated tool, the output is ambiguous, access is denied, or the device is shared outside your permission, stop and use Path B. No download, package installation, software import, kernel launch, benchmark or configuration modification is needed.

### 11.1 Platform-specific routes

| Existing environment | Permitted observation, if available | Interpretation boundary |
|---|---|---|
| Windows | Task Manager → Performance → GPU; choose the relevant device and read existing engine graphs and dedicated/shared memory labels | Engine activity and OS accounting differ from vendor management counters. Not a compatibility test. Some devices/drivers do not expose the graphs. |
| Linux or Windows with a supported NVIDIA device and existing SMI | Use the scoped query below after verifying installed tool help | GPU scope, supported fields and sample periods depend on device/driver/OS; some modes do not expose activity. |
| Supported AMD environment with existing AMD SMI | Inspect help, then one selected authorized GPU's metric output | GFX activity, memory-engine activity and VRAM usage are distinct; names/units vary. |
| macOS | Existing Activity Monitor → Window → GPU History; Memory tab for system memory pressure if relevant | GPU activity history and system memory pressure are not equivalent to dedicated VRAM or a framework allocator's memory. |
| No authorized tool or dedicated GPU | Use the section 9 timeline and section 12 cases | All are SIM; no actual device or capability claim. |

On Windows, Task Manager may display a busiest-engine utilization indicator and separate engine graphs, rather than a simple average of all arithmetic units. Dedicated and shared memory are OS-managed categories; do not sum process rows as independent physical allocations when resources may be shared. The macOS memory pressure graph is a system memory indicator, not a GPU-specific allocation counter. On integrated or unified-memory systems, record the actual memory architecture and label unavailable per-GPU budget fields UNKNOWN.

### 11.2 NVIDIA existing command example

Only on a compatible, already authorized GPU environment, where shell use is familiar from earlier modules, inspect `nvidia-smi --help-query-gpu` for the fields supported by that installed version. If available, the following one-shot read-only query follows the roadmap's inventory example:

```sh
nvidia-smi --query-gpu=name,driver_version,memory.total,memory.used,memory.free,utilization.gpu --format=csv
```

Do not run an all-device query if you are not authorized to view all returned device rows. In that case use the owner's approved selected-device reporting route or Path B. If your existing environment is authorized for a specific local index and the installed help supports `-i`, the owner-approved index can be included in a query; do not guess index-to-device mapping. Optional supported fields to recognize in help include `utilization.memory`, `temperature.gpu`, `power.draw` and `clocks.sm`. Record labels and units exactly, and do not attempt to collect unavailable fields by changing the system. The command's output is inventory and sampled telemetry, not an actual benchmark. Some partitioned devices and Windows driver modes report N/A or restricted memory accounting. A query may wake a sleeping device; read-only does not mean absolutely zero resource use.

An illustrative row for the core memory fields is supplied below, not copied from actual command execution:

| Device alias | Driver | Total | Used | Free | GPU activity |
|---|---|---:|---:|---:|---:|
| Device A (fictional) | version not supplied | 8,192 MiB | 7,680 MiB | 512 MiB | 5% |

The real tool may display different field names, rounding and units. This is a normalized SIM worksheet, not a verbatim CLI output.

### 11.3 AMD existing command example

If AMD SMI is already present and supported, check the installed help:

```sh
amd-smi metric --help
```

Only if GPU index 0 is already confirmed to be your authorized device and the installed version accepts the option, the following one-shot observation is appropriate:

```sh
amd-smi metric --gpu 0
```

Read only the applicable metric fields for that device; do not use this on unrelated hardware. Other versions may expose different output or options. Do not use management subcommands that reset or set device state. An older installed utility may be unable to decode newer driver metric structures; an N/A reading is not proof of zero engine activity. If the tool fails, record UNKNOWN and use the synthetic exercise. There is no requirement to install a newer tool.

### 11.4 Record and stop conditions

Record only the authorized, relevant fields. If an already running workload is in scope, record its phase using existing observations; never start a new workload to change the readings. Use at most three manually collected snapshots, spaced a few seconds apart if permitted, without polling loops or continuous logging. Stop if the operation is denied, slow, unexpectedly expensive, exposes unrelated information, reports a critical health event, or requires privileges. The resulting points may describe snapshots; their arithmetic mean is not necessarily a valid time-weighted measure. Use the paper timeline to learn aggregation instead.

| Required record item | Your value |
|---|---|
| Route and evidence ID | |
| Device alias and architecture / memory domain | |
| OS and environment scope | |
| Tool and relevant version (if available) | |
| Timestamp, time zone and sample window or UNKNOWN | |
| Exact metric name, value and unit | |
| Relevant workload phase or UNKNOWN | |
| Evidence class and limitations | |
| Safe next observation (proposal only) | |

Store only redacted notes in your private learning workspace. Do not share raw diagnostic dumps, screenshots or identifiers. If exact version or device information is not authorized to be retained, record an alias and UNKNOWN rather than circumvent policy. Any needed installation, update, tuning, production diagnostic probe or corrective action belongs to later authorized work.

## 12. Guided practical activity — Diagnose a supplied GPU incident on paper

**Purpose:** Integrate inventory, compatibility, memory, activity and uncertainty into one reproducible engineering record. This is a lesson-level exercise, not the later guided laboratory or assessed project.

**Tools:** Paper or existing text editor and calculator; optional private journal. No GPU, shell, installed framework, benchmark, cloud subscription or additional hardware is necessary. All following cases are SIM. Do not recreate these incidents.

### 12.1 Supplied incident packet: Case P

- Device A: fictional discrete accelerator, 12 GiB simplified accounting capacity.
- Host management report: device visible; exact driver and framework build compatibility not supplied.
- Same-device and same-instant occupied memory: 10.5 GiB, including 8 GiB framework-reserved memory and 6 GiB live tensor allocations. Assume disjoint simplified accounting categories and no separately reported driver reservation.
- New hypothetical workspace request: 2 GiB, entirely additional device allocation, no planned release or reclaim.
- A matched one-second interval reports 12% device activity and 9% memory activity. Existing own-job report shows 650 ms of input waiting and four completed requests in that interval. Actual hardware averaging details, shapes and service quality are not supplied beyond the fixture's assumptions.
- No actual error report is supplied; the new workspace request is a proposal, not an executed operation.

### 12.2 Step-by-step procedure and expected reasoning

1. **Define scope.** Draw the host-to-device flow and mark the memory, framework and application observation boundaries. Record one hypothetical device and one matching snapshot. Label all supplied values SIM; mark exact versions and any absent data UNKNOWN.
2. **Check the capacity ledger.** `12 − 10.5 = 1.5 GiB` free; occupied fraction `10.5 / 12 = 87.5%`. The proposed 2 GiB request exceeds free capacity by 0.5 GiB. This is the original learning-journal numerical scenario. No allocation is performed.
3. **Check the allocator ledger.** `8 − 6 = 2 GiB` remainder in the reserved pool. Other occupied memory is `10.5 − 8 = 2.5 GiB` under the stated ledger assumptions. Reconstruct `6 + 2 + 2.5 + 1.5 = 12 GiB`. Do not add 8 and 6 as independent categories. Do not assume all 2 GiB can be returned to the driver or used for the new allocation.
4. **Interpret activity.** GPU 12% and memory 9% refer to different activity conditions. Four completed requests in one second gives 4 requests/s within the fixture, but not the latency of any individual request. Neither activity value reveals achieved FLOP/s. Input wait of 650 ms is a clue, not a proof of the bottleneck.
5. **Classify.** Capacity-planning issue for the proposed new workspace; possible host/input supply limitation for the reported activity; compatibility remains unresolved despite host visibility. No actual OOM or execution fault is established.
6. **Construct two hypotheses and checks.** H1: insufficient input supply; examine existing own-job time-aligned input-ready and queue records. H2: intentional resident model or cached allocation; examine existing same-device allocator and lifecycle records. Both are safe proposals for authorized observations, not commands to change or rerun work. A third possibility is a workload with short GPU bursts between observation points.
7. **State the decision.** Reject the proposed 2 GiB additional allocation under the no-reclaim budget. Preserve the existing device state. Request owner-approved records of the failing/requested phase, applicable software tuple, and matched timing windows; do not claim an actual failure occurred.
8. **Record remediation proposals only.** If later evidence verifies a memory bottleneck, a workload-level adjustment such as reducing batch size might reduce peak demand; if input starvation is verified, improving data supply might improve useful throughput. Either requires later quality, cost, latency and capacity validation. Do not implement either in this lesson.

### 12.3 Transfer the procedure to Case Q

A different synthetic case reports a GPU visible in an OS inventory. A device management utility cannot access it from the current process, and no compatible runtime build or permission record is supplied. System memory pressure is high; GPU activity is unavailable. A colleague proposes reinstalling the driver and killing an unrelated process to free memory.

Your expected reasoning: classify the first symptom as an inventory/access or compatibility investigation. Memory pressure does not establish GPU-local OOM. Missing activity is UNKNOWN, not zero. Reject the proposed reinstall and termination because they are disruptive, unauthorized and not supported by the evidence. Request the approved device assignment, applicable software/build inventory and owner-provided diagnostic record; use supplied data if no further observation is allowed.

### 12.4 Evidence and journal deliverable

Create your own short record in `learning-notes.md` (lesson 16 entry, or a private companion notebook if preserving the supplied file unchanged). Use the suggested evidence ID `L16-E01` and record a separate suffix or ID for each additional case. Preserve these fields:

| Field | Your entry |
|---|---|
| Route and scope | |
| Symptom and exact evidence | |
| Metric definitions, units and windows | |
| Capacity and allocator ledgers | |
| At least two hypotheses and supporting or conflicting evidence | |
| At least two safe discriminating observations | |
| Conditional decision, limitations and UNKNOWN fields | |
| Evidence class, case ID and date | |
| First independent attempt, corrections and status | |

For the journal's independent task, cover the solution, recompute the 12 GiB / 10.5 GiB / 2 GiB scenario yourself, and record the arithmetic and why no actual allocation should be attempted. If you have already read the answer, additionally use Case R from question 8 below as an unseen transfer problem before marking your understanding ready. The purpose is to demonstrate independent reasoning, not to transcribe the worked solution. Maintain the journal's existing status vocabulary; initially NOT STARTED, then update only according to your demonstrated progress and the module's instructions.

## 13. Independent practice, solutions and reference formulas

Complete the questions on paper before uncovering the solutions. All numerical inputs are synthetic unless explicitly identified otherwise. No real hardware action is part of an answer. Explain any assumptions rather than treating missing information as zero.

### 13.1 Twenty independent practice questions

1. **Metric distinction:** A device reports GPU activity 100%, memory activity 25%, memory used 70%, and a separate achieved occupancy metric 40%. Explain each and why multiplying them cannot establish FLOP efficiency.
2. **Overlapping activity:** In a 100 ms exact teaching window, kernel A runs from 10 to 40 ms and kernel B from 30 to 60 ms. Calculate the time for which at least one kernel runs and the activity percentage.
3. **Weighted windows:** Three nonoverlapping windows are 100 ms at 20%, 200 ms at 60%, and 300 ms at 80%. Find the time-weighted activity and compare with the unweighted sample mean.
4. **Capacity:** A device has 16,384 MiB total and 14,336 MiB occupied under a complete simplified ledger. Compute nominal free, occupied fraction and the shortfall of a new 3,072 MiB request assuming no release or reclaim.
5. **Units:** Convert 2,560 MiB to GiB and bytes. Explain why 2.56 GB is not the same capacity.
6. **Separate reservation:** A synthetic tool defines total as the sum of separately reported used, driver-reserved and free fields. Total is 16 GiB, used 12 GiB, driver-reserved 0.5 GiB. Calculate free. What mistake would result from assuming total minus used is free?
7. **Allocator:** Total device capacity 24 GiB; occupied 18 GiB, including 12 GiB framework-reserved and 9 GiB framework-allocated. Assume same scope/time and disjoint categories. Compute allocator remainder, other occupied memory, free capacity and the ledger check. Is a leak established?
8. **Case R — Planning:** Total 10 GiB, occupied 7.25 GiB, additional request 2 GiB, margin 1 GiB. Calculate nominal free, headroom after margin, and planned deficit. Decide without allocating.
9. **Fragmentation:** In a simplified allocator with no reclaim or new regions, free blocks are 2, 5 and 3 MiB. A single 6 MiB contiguous block is required at this allocator layer. Calculate total free, largest block and outcome. State why this is not a universal physical VRAM rule.
10. **Peak phase:** Persistent memory is 5 GiB. Phase A needs a 2 GiB temporary allocation, phase B needs 4 GiB. They do not overlap. Calculate peak demand. Recalculate if 1.5 GiB of phase A remains live during phase B. Compare both with a 10 GiB budget.
11. **Concurrent requests:** A 16 GiB planning limit includes 9 GiB persistent demand and a 1.5 GiB margin. Every independent request needs 1.25 GiB. Find the largest integer request count satisfying the model, and remaining headroom.
12. **Trace:** Two equal one-second windows have activity 10% and 70%, with occupied VRAM 6 GiB and 6.5 GiB. Request completions are 3 and 17. Calculate mean activity, maximum sampled occupied capacity and interval throughput. Can you calculate mean request latency or true peak VRAM?
13. **Compatibility:** An OS detects a GPU, and SMI lists it. A supplied application manifest specifies a CPU-only framework build. What is known, what is unsupported, and what remains UNKNOWN? Why is a driver reinstall not justified?
14. **Different environment:** A host tool sees a GPU, but an authorized container's supplied record has no visible accelerator. Give two plausible explanations and two safe checks. Do not suggest changing access controls.
15. **Clock and power:** Under a matched synthetic workload, clocks change from 1,800 MHz to 1,350 MHz, with temperature higher in the second reading. Calculate clock reduction. Is thermal throttling proved? What further evidence would you need?
16. **Pipeline bottleneck:** A batch of 32 items takes 40 ms preparation, 20 ms transfer and 20 ms GPU compute, sequentially. Calculate baseline service rate, then the rate and speedup if compute time halves. Recalculate if only preparation time halves. Explain why actual overlap would change the model.
17. **Energy:** Route A averages 180 W for 30 s; B averages 250 W for 18 s. Each completes 120 equally accepted outputs at the same system boundary. Calculate energy and joules per accepted output. Which uses less energy? Is the lower-energy route necessarily the cheaper service?
18. **Cost:** A reservation holds two GPUs for 3 hours at an assumed ₹120 per GPU-hour. Compute GPU-hours and rental. If 6,000 accepted results are produced, calculate rental per 1,000 results. Does 30% activity automatically reduce the rental by 70%?
19. **Ambiguous activity:** A synthetic device reports 7% GPU activity, 92% VRAM used and slow requests. Give at least two hypotheses, two non-disruptive discriminating observations, and one fact that cannot be inferred. State the evidence class.
20. **Safety and reporting:** An optional existing query returns N/A, then access is denied on a more detailed view. A colleague requests a raw full-device dump and suggests escalating privileges. Specify what to record, what not to disclose, what to do next, and how to complete the learning activity without hardware.

### 13.2 Detailed solutions

1. GPU activity indicates the defined GPU activity condition held throughout the stated sample window; memory activity is a separate activity metric, not bytes occupied; capacity usage is occupied bytes divided by a relevant total; occupancy is resident/active execution groups relative to a supported maximum within its measurement definition. Different boundaries and denominators mean there is no valid product of these percentages that yields arithmetic efficiency. Measure completed arithmetic and match the relevant peak definition if that comparison is later needed.
2. The union of `[10,40)` and `[30,60)` is `[10,60)`, a 50 ms interval. Activity is `50/100 × 100 = 50%`. Counting both full durations would incorrectly double-count the 10 ms overlap and produce 60%.
3. Weighted activity is `(20×100 + 60×200 + 80×300)/600 = 63.333...%`. Unweighted mean is `(20+60+80)/3 = 53.333...%`; unequal windows explain the difference. The sum of inferred active durations is 380 ms, which divided by 600 ms gives the weighted result.
4. Free `16,384 − 14,336 = 2,048 MiB = 2 GiB`. Used `14,336/16,384 = 87.5%`. The request is 3 GiB; shortfall `3,072 − 2,048 = 1,024 MiB = 1 GiB`. Reject the simplified request, without testing it.
5. `2,560/1,024 = 2.5 GiB`. Bytes: `2,560 × 1,048,576 = 2,684,354,560`. By contrast 2.56 GB is 2,560,000,000 bytes. Difference is 124,354,560 bytes. The unit boundary matters when comparing a device budget and request.
6. `F = 16 − 12 − 0.5 = 3.5 GiB`. The incorrect two-category formula would give 4 GiB, overstating free capacity by 0.5 GiB. This subtraction applies only to the provided mutually exclusive accounting convention.
7. Pool remainder `12 − 9 = 3 GiB`; other occupied `18 − 12 = 6 GiB`; free `24 − 18 = 6 GiB`. Check `9 + 3 + 6 + 6 = 24 GiB`. No leak is established; compare existing lifecycle-aligned observations and allocator definitions before forming a stronger hypothesis.
8. Nominal free `10 − 7.25 = 2.75 GiB`; available planning headroom before the new request `2.75 − 1 = 1.75 GiB`. Deficit `max(0, 2 − 1.75) = 0.25 GiB`; final planning headroom is −0.25 GiB. The request alone fits arithmetic but the margin does not. Reject the proposed plan; do not allocate.
9. Free sum `2+5+3 = 10 MiB`; largest free block `5 MiB`. The modeled 6 MiB request fails in the restricted allocator. A real GPU virtual-memory allocator may use another pool, mapping strategy, or reclaimed storage, so this result is not proof of physical-memory layout or a real OOM.
10. Without overlap, peak is `5 + max(2,4) = 9 GiB`, leaving 1 GiB. With 1.5 GiB still live in B, peak becomes `5 + 1.5 + 4 = 10.5 GiB`, exceeding the budget by 0.5 GiB. The average temporary demand is not the deciding quantity.
11. Additional headroom is `16 − 9 − 1.5 = 5.5 GiB`; `floor(5.5/1.25) = 4`. Four requests use 5 GiB, leaving 0.5 GiB after margin. Five require 6.25 GiB and exceed additional headroom by 0.75 GiB. Actual demand may not be linear.
12. Mean activity `(10+70)/2 = 40%`; maximum sampled occupied amount is 6.5 GiB. Completions `3+17 = 20` over 2 s give 10 requests/s. Individual request latency cannot be inferred from a completion count without the required timing boundary and request records; unobserved peaks can exceed 6.5 GiB.
13. Host inventory/management visibility is supported by supplied evidence, and the chosen build lacks the GPU backend, so reject that route. Exact GPU target, runtime dependencies, process visibility, format and operator support remain UNKNOWN where unreported. Driver reinstall does not address the confirmed CPU-only build issue and is not authorized.
14. Possibilities: device was not assigned to the container, or the environment lacks the appropriate backend/driver-facing dependencies. Safe checks: consult the owner's approved device-assignment record and build/runtime manifest for the exact environment; compare applicable support requirements. A missing visibility entry alone does not show hardware failure. Do not change device permissions, masks or container settings.
15. `(1,800 − 1,350)/1,800 × 100 = 25%`. Temperature increase alone does not prove the clock was thermally limited. Seek documented limiting-event reason, its time scope, workload phase, power policy and completed work. Clock reduction is not automatically a throughput reduction of the same percentage.
16. Baseline `40+20+20 = 80 ms`; throughput `32/0.08 = 400 items/s`. Halve compute: `40+20+10 = 70 ms`; `32/0.07 ≈ 457.14 items/s`; speedup `80/70 ≈ 1.14×`. Halve preparation instead: `20+20+20 = 60 ms`; `32/0.06 ≈ 533.33 items/s`; speedup `80/60 ≈ 1.33×`. Overlapped phases require dependency-aware wall time, not an unconditional sum.
17. A: `180×30 = 5,400 J`; `5,400/120 = 45 J/output`. B: `250×18 = 4,500 J`; `4,500/120 = 37.5 J/output`. B uses less energy for this matched work despite greater power. Rental, time, additional system costs and billing model determine service cost separately.
18. `2×3 = 6 GPU-hours`; `6×₹120 = ₹720`; `₹720/6,000×1,000 = ₹120` per 1,000 accepted results. A flat reservation charge depends on allocated time, not the activity percentage. Actual billing is not supplied.
19. Possible explanations: resident model/cache while input is slow, CPU/storage/network starvation, missed bursts or device-side dependency waits. Checks: use existing matched input-ready/queue and stage records, plus own-device allocator lifecycle and time-aligned activity evidence. No root cause, actual leak, or exact compute efficiency is established. SIM is the correct evidence class.
20. Record N/A and denial as UNKNOWN for the unavailable metric, with the authorized scope and tool context. Do not escalate privileges, run broader queries or disclose raw identifiers, unrelated process data or confidential records. Stop optional observation, ask the owner for an appropriately scoped redacted report if needed, and finish with the supplied synthetic cases. Do not claim actual hardware capability was demonstrated.

### 13.3 Formula reference

| Quantity | Formula | Boundary |
|---|---|---|
| Activity percentage | `active duration / window duration × 100` | Union of times satisfying the defined condition |
| Weighted activity | `sum(activity % × window duration) / sum(window duration)` | Known comparable nonoverlapping windows |
| Occupied capacity fraction | `occupied / total × 100` | Same scope, accounting and unit |
| Nominal free | `total − occupied` | Only if occupied includes every non-free category |
| New request shortfall | `max(0, request − free)` | No release/reclaim; additional device request |
| Additional planning headroom | `free − margin` | Margin not already deducted |
| Planned shortfall | `max(0, request + margin − free)` | Simplified budget |
| Allocator pool remainder | `reserved − allocated` | Same framework/device/time; not guaranteed reusable bytes |
| Residual other occupied memory | `occupied − allocator reserved` | Only with comparable inclusive scope and disjoint categories |
| Peak concurrent demand | `max over phases(sum of simultaneously live allocations)` | Include all applicable memory domains separately |
| Modeled concurrency | `floor((budget − persistent − margin)/per-request demand)` | Positive per-request demand, nonnegative remaining budget; independent additive requests |
| Service throughput | `completed accepted work / elapsed seconds` | Work definition and observation boundary |
| Speedup | `baseline elapsed time / alternative elapsed time` | Matched accepted work and comparable timing boundary |
| Energy | `average power in W × seconds` | Joules, matched system boundary |
| Rental estimate | `allocated GPU-hours × assumed hourly rate` | Declared billing model |

### 13.4 Misconceptions to remove

| Misconception | Correct reasoning |
|---|---|
| 100% GPU activity means peak arithmetic performance | Activity is a time or engine metric, not a FLOP/s efficiency measurement. |
| Memory activity is the percentage of VRAM occupied | Traffic/activity and capacity describe different properties. |
| All reported free memory is guaranteed allocatable | Scope, policies, overhead, fragmentation and changing demand can limit a request. |
| Allocated plus reserved gives the framework's full usage | Allocated is included in reserved for the described allocator. |
| Reserved minus allocated proves a leak | The gap may include cache or other allocator states; a lifecycle trace is needed. |
| Clearing caches solves every OOM | Live allocations persist and caching can be useful; allocation semantics vary. |
| GPU visible in SMI means the framework supports it | Device management and application compatibility have different conditions. |
| N/A means zero or a broken GPU | It may indicate an unsupported, inaccessible or unavailable counter. |
| High temperature alone proves throttling | Sensor, limits, event reason, workload phase and clocks must be interpreted together. |
| More GPUs or more VRAM always improve speed | Input supply, dependencies, memory bandwidth, communication and workload shape matter. |
| A simulated capacity warning proves a real OOM | SIM is reasoning evidence, not an observed failure. |

## 14. Closed-book mastery verification and transition to the laboratory phase

### 14.1 Assessment (20 points; no live hardware)

Complete without looking at the lesson or solutions. Draw your own reasoning diagram. The following are synthetic cases; all observations are supplied rather than executed. Score each criterion once.

**A — Telemetry and diagnosis (5 points).** The original roadmap mastery scenario reports GPU activity 5%, memory usage 94% and slow preprocessing. Explain what each percentage describes and why they can coexist (1 point); give two distinct plausible hypotheses (2 points); give two safe authorized observations that distinguish those hypotheses (2 points). Do not claim a confirmed root cause.

**B — Memory accounting (5 points).** A 20 GiB synthetic domain reports 16 GiB occupied, including 10 GiB reserved by a framework and 7 GiB allocated to its tensors; all scopes/time align and categories are disjoint. A new 3.5 GiB allocation and 1 GiB additional margin are proposed, with no reclaim. Compute nominal free, allocator remainder, residual other occupied, planned deficit and conditional decision (1 point each).

**C — Compatibility (4 points).** An existing host SMI report identifies a GPU. An application's supplied record has an unknown runtime version and an explicitly unsupported architecture target. Explain why SMI visibility is insufficient (1), classify the known incompatibility (1), identify two missing facts (1), and give one authorized next step that does not change the machine (1).

**D — Activity and performance (3 points).** Two nonoverlapping windows of 100 and 400 ms show activity of 90% and 20%. Calculate weighted activity (1). A separate complete two-second interval records 50 accepted items; calculate throughput (1). Explain why neither result is achieved occupancy or per-request latency (1).

**E — Evidence and safety (3 points).** The only error report is synthetic, the optional real query is denied, and temperature/clock details are missing. Label the synthetic report and missing details correctly (1). State the safe response to denial (1). Name one later workload-level adjustment and a necessary trade-off/verification, without performing it (1).

### 14.2 Answer key and scoring

- A: 5% is the defined device activity in its window; 94% is the occupied capacity fraction in its ledger, and an idle resident model can retain memory. Plausible hypotheses include slow input supply and intentional resident state/caching, or missed bursts; safe observations include matched stage/queue timing and an existing own-allocator/lifecycle record, or authorized limited samples. No root cause established. Award per criterion.
- B: free `20−16=4 GiB`; pool remainder `10−7=3 GiB`; residual other occupied `16−10=6 GiB`; deficit `max(0,3.5+1−4)=0.5 GiB`; reject plan under given assumptions. Check `7+3+6+4=20 GiB`.
- C: management visibility is not operator/runtime/build support. The stated unsupported architecture target rejects the proposed execution route; missing facts can include exact runtime, driver and framework release, process access, supported format or operator. Review the owner's approved software manifest and relevant support matrix; do not reinstall, bypass access or launch a test.
- D: `(90×100 + 20×400)/500 = 34%`; throughput `50/2=25 accepted items/s`. Activity is time-based; throughput counts work over an interval. Occupancy describes execution-group residency, and individual request latency requires the relevant request timing.
- E: synthetic report SIM; missing real details UNKNOWN; denial means stop the optional observation route and use supplied evidence. Possible later adjustments: lower batch (check throughput and peak demand), shorter context (check task quality and actual cache allocation), lower precision (check accuracy and backend support). No real execution or modification is needed.

**Suggested lesson readiness:** At least 16/20 and all critical distinctions correct: activity versus capacity and occupancy; reserved versus allocated; conditional allocation fit versus guarantee; visibility versus compatibility; SIM versus OBS; and the mandatory safety boundaries. If any critical distinction is missed, remediate and complete a new equivalent case before treating the lesson as ready. This is a local instructional self-check, not a substitute for the module's formal assessment and project acceptance rules.

### 14.3 Remediation guide

| Difficulty | Revisit | New demonstration |
|---|---|---|
| Confusing metrics | Sections 3–4 and lessons 04–06 | Draw a memory ledger and a separate activity timeline. Give both denominators. |
| OOM and caching | Sections 5–6 and lesson 15 | Rebuild a disjoint allocator ledger and a phased peak calculation. |
| Compatibility | Section 7 and lesson 11 | Map the exact device, OS, driver, runtime, build and operator; mark unknowns. |
| Hypothesis quality | Sections 8–10 | For two competing hypotheses, write a check and a result that would weaken each. |
| Safety or evidence | Sections 1, 11–12 | Replace a disruptive test with supplied data, preserve uncertainty and use a redacted record. |

### 14.4 Learning journal and next phase

Complete the lesson 16 learning-journal entry with your own calculation, diagram, independent first attempt, evidence ID, misconception correction, status and revisit plan. All hardware-independent cases use SIM. If optional permitted observation was performed, separately record only the actually observed fields as OBS. An incomplete or unavailable optional inventory does not invalidate the hardware-independent learning route.

This is the final theoretical lesson of Module 16. You have now encountered the concepts required for the later guided laboratory and practical project: resource inventory, capability and compatibility boundaries, memory and precision calculations, and evidence-based GPU diagnosis. Completion of the theory files is not proof that you have personally mastered the module or passed its assessment gates.

**Next scheduled file — Laboratory phase:** `Labs/README.md`.

The laboratory phase will organize the authorized device-inventory or supplied-specification alternative, evidence collection and practical reasoning. Subsequent module 17 will deepen systematic performance diagnosis. Detailed profiling, allocator tuning, CUDA/HIP coding, clock configuration, stress testing, production incident response and advanced optimization remain outside this foundational lesson. Do not begin new practical operations before reviewing the laboratory safety and evidence requirements.
