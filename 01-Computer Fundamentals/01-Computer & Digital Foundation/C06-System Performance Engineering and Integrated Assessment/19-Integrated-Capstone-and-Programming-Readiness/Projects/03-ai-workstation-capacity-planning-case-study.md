# Project 3 — AI Workstation Capacity Planning Case Study

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**Original path:** `Projects/03-ai-workstation-capacity-planning-case-study.md`

**Project type:** Independent foundational engineering capacity plan using supplied synthetic workload and hardware profiles.  
**Suggested effort:** 2–3 hours (planning estimate, excluding individualized remediation and optional additional research; not a mastery threshold).  
**Navigation:** [Project guide](README.md) · [Acceptance rubric](capstone-acceptance-rubric.md) · [Module overview](../README.md).

## 1. Project context, objectives and learning outcomes

A small engineering team wants to prepare a workstation for a hypothetical AI inference demonstration. It already has a general-purpose computer and is considering whether additional computing resources are necessary. The team has a limited budget, no verified measurements of the proposed model, and incomplete information about software compatibility. A hardware vendor's capacity and compute-rate specifications alone cannot establish whether the demonstration will work at the required quality and speed.

You are the engineer responsible for a preliminary feasibility report. Your assignment is not to buy a device, run an actual model, or choose the most powerful GPU. It is to translate a bounded workload into resource requirements, compare alternatives, distinguish known feasibility from unknown feasibility, calculate costs, and justify an appropriately conditional recommendation.

A good outcome may be a decision to retain the existing machine and gather evidence before committing any money. Even if an alternative fits the mathematical memory budget, the correct recommendation can remain conditional on compatibility, actual memory use, accuracy, and measured performance. This is a design investigation, not a shopping guide, performance benchmark or production sizing certification.

By completion, you should be able to:

- Define a workload's purpose, execution scope, input assumptions, output requirements, hard constraints and unknowns before considering hardware.
- Apply decimal and binary unit conversions to parameter storage, host memory, dedicated device memory, disk capacity and network transfer time.
- Explain why CPU instruction execution, caches, memory bandwidth, GPU parallel compute, PCIe transfers and storage I/O all matter to a complete AI workload.
- Distinguish physical memory capacity, effective allocation limits, occupied memory, available memory, reserved headroom, memory bandwidth and GPU compute activity.
- Compare FP16 and idealized INT8 weight representations without assuming an entire runtime uses that representation or achieves equal quality.
- Explain inference versus training resource profiles at an architectural level, without implementing an ML algorithm.
- Read comparable manufacturer-published specifications, retain the exact model variant and identify unresolved compatibility requirements.
- Develop a paper-only local versus remote/cloud cost comparison, including energy, storage, network, billing and lifecycle assumptions.
- Build a defensible option matrix, reject configurations that fail hard constraints, retain unresolved checks, and recalculate feasibility under a changed workload.
- Present calculations and design decisions with clear evidence types, reproducible assumptions, appropriate uncertainty and an independent technical defense.

Project 1 developed the system model; Project 2 investigated symptoms and recovery; Project 3 uses those capabilities to reason before an implementation is authorized. Later AI infrastructure engineering will extend these principles to model-specific profiling, large-scale serving, distributed execution, fleet reliability, capacity forecasting and cost optimization. None of those advanced implementations is required here.

## 2. Prerequisites and independent learning contract

Complete the earlier capstone components, especially [02 — inventory](../02-hardware-and-operating-system-inventory.md), [03 — digital representation and instruction trace](../03-digital-data-representation-and-instruction-trace.md), [04 — system architecture](../04-system-architecture-and-memory-hierarchy-diagram.md), [06 — networking](../06-network-request-and-security-boundary-trace.md), [07 — resource analysis](../07-cpu-gpu-storage-and-resource-bottleneck-analysis.md) and [09 — workspace verification](../09-reproducible-python-workspace-verification.md). Review Project 1 and Project 2's accepted or pending evidence. Do not assume completing the written files means completing their practical gates.

| Upstream module | Focused prerequisite | Applied here |
|---|---|---|
| 00 — Stage-0-Overview | Scope, authorization, units and mastery rules | Project safety and evidence admission |
| 02 — Number-Systems-and-Digital-Data-Representation | Bits, bytes, binary powers, signed values and numerical representation | Weight-storage and transfer calculations |
| 04 — CPU-Organization-and-Instruction-Execution | ISA, CPU cores, execution and clock rate | CPU workload and ISA compatibility |
| 05 — Memory-Architecture-and-Hierarchy | Cache, locality, RAM, capacity, latency and bandwidth | Host memory and data movement |
| 06 — Storage-Devices-and-Data-Persistence | Capacity, persistence, IOPS, sequential and random access | Dataset/artifact footprint and loading |
| 07 — Motherboard-Buses-Devices-and-System-Boot | PCIe, device integration, power and firmware boundaries | Host/device compatibility |
| 09 — Operating-System-Memory-Management | Available memory, virtual memory, reclaim, page faults, swap | Effective host capacity and pressure |
| 13 — Computer-Networks-and-Internet-Fundamentals | Bit rate, payload goodput, RTT, latency | Remote access and transfer estimates |
| 14 — Computer-Security-Privacy-and-Reliability | Least privilege, approved data, secrets and backups | Local/cloud data handling |
| 15 — Virtualization-Containers-and-Cloud-Compute-Foundations | Host/guest, resource entitlement, quotas, remote compute and billing | Effective capacity and remote option evaluation |
| 16 — GPU-and-AI-Accelerator-Architecture | CPU/GPU roles, VRAM, shared memory, bandwidth, precision and runtimes | Model feasibility and device constraints |
| 17 — System-Performance-Measurement-and-Troubleshooting | Baseline, utilization, bottlenecks, evidence and hypotheses | Distinguishing fit from performance |
| 18 — Developer-Workstation-and-Programming-Readiness | Trusted environment, dependencies and reproducibility | Supported software stack and documentation |

### 2.1 Admission self-check

Before calculating the case, independently explain these distinctions: bit versus byte; GB versus GiB; logical processor versus physical core; capacity versus bandwidth; host RAM versus device memory; available memory versus an application's memory usage; training versus inference; advertised peak versus measured throughput; and a VM's CPU allocation versus the physical host's CPU count. Explain why buying a GPU does not guarantee that a framework can use it. If any distinction is unclear, review only the relevant module, work a new small example and explain it again before proceeding.

### 2.2 Attempt protocol

1. Read Sections 3–5 and the blank submission templates. Record your assumptions and predict which options may fit before looking at the feedback.
2. Complete the calculations, architectural analysis, option comparison, compatibility checklist, cost worksheet and recommendation independently using Sections 6–12. The small worked examples illustrate methods on different data; do not treat them as the answer to workload W.
3. Attempt the changed-assumption case in Section 13 without looking at the answer section. Submit a dated first attempt and disclose any prior exposure to the original roadmap's calculations.
4. Use the feedback in Section 15 only after submitting that attempt. A reviewer should supply a fresh equivalent variant if you already know the changed-assumption answer. The original workload W remains a required artifact; a variant supplements it rather than replacing it.
5. Correct errors, keep the original attempt, and demonstrate fresh reasoning. Actual acceptance follows the common rubric; self-review is provisional.

Use a calculator, paper, existing notes and permitted manufacturer documentation. No independent Python coding is required. Do not ask an assistant to produce your final calculation sheet or evidence. Assistance during remediation should be recorded; reassess the affected criterion independently. The actual learner's measurements, judgments and defense must come from the learner, not from an authored example.

## 3. Tools, authorization and practical safety

| Resource | Required or optional |
|---|---|
| Calculator or paper | Required for arithmetic; an ordinary existing calculator is sufficient. |
| Local editor or notebook | Required to record the report; a paper report is acceptable if evidence remains readable. |
| Supplied workload W and A/B/C profiles | Required; all inputs are synthetic. |
| Manufacturer specification pages | Optional learner research route when access and need exist; the supplied example in Section 10 teaches the interpretation method. |
| Authorized inventory or telemetry tools | Optional read-only route; existing approved tools only. No local observations are needed to solve the base case. |
| GPU, AI model, ML framework, cloud account | Not required. No installation, provisioning, model download, benchmarking or purchase. |
| Reviewer | Needed for independently confirmed acceptance; record self-review as provisional when unavailable. |

Use a fresh private local evidence workspace under an authorized parent, or paper. Keep synthetic design inputs separate from optional observations of your own computer. Do not treat your computer as option A unless actual evidence independently establishes matching characteristics, and even then do not replace the case's supplied assumptions.

Safety rules: use synthetic or explicitly authorized public specification information. Do not reveal serial numbers, device IDs, hostnames, account IDs, tokens, private paths, customer data, screenshots containing other applications, or private machine configurations. Do not change BIOS/UEFI, clock speeds, voltages, fan profiles, memory allocations, security controls, device drivers, quotas, or cloud billing settings. Do not open a chassis, test live electrical connections, stress hardware, start training or inference, or intentionally exhaust memory. Do not upload confidential data to a remote service. Do not create cloud resources, enter payment details or start a trial to satisfy this project. Any actual installation or hardware change belongs to a separately authorized task and is outside the current scope.

If a resource is inaccessible, record the specific limitation and use the synthetic route for conceptual/specification analysis. Missing GPU access is not an assessment blocker in this project. An unresolved actual SKU or driver check limits real-world conclusions, not the validity of an appropriately qualified paper analysis. If an optional action produces an unexpected warning, permission request or evidence of an unrelated problem, stop, preserve non-sensitive evidence and ask the owner. Close any optional observation windows you opened and retain only the authorized project notes.

### 3.1 Evidence model

| Label | Meaning in this project |
|---|---|
| OBS | Direct observation of an authorized system; record scope and time. |
| RUN | Actual executed procedure with command/tool, input, output and outcome; only if performed. |
| SUP | Evidence supplied in the curriculum; not observed on your machine. |
| SYN | Artificial scenario, profile or assumption; workload W, A/B/C and prices are SYN, supplied to you. |
| SIM | Result of a conceptual or explicitly defined simulation; not a real benchmark. |
| CALC | Derived arithmetic with formula, inputs, units and rounding. |
| EST | Estimate under assumptions; transfer time and cost projections may be both CALC and EST. |
| EXP | Expected result or proposed acceptance condition, not evidence of execution. |
| REF | Manufacturer or technical specification with identifiable model, edition/date and field definition. |
| REV | Reviewer-confirmed judgment linked to the evidence reviewed. |

Record input provenance separately from derived results. For instance `SYN (supplied workload W) -> CALC/EST (memory projection)` is valid; `OBS GPU used 7.588 GiB` is not valid unless a real device was observed, which this project does not ask you to do. A manufacturer's nominal memory specification is REF, not the available memory observed in your session. Do not mark paper calculations RUN merely because they were typed in a report. If an approved calculator or script is actually run, the execution can be recorded as RUN alongside the CALC result, but it remains a calculation, not a hardware measurement.

## 4. Conceptual system model: from workload to resources

### 4.1 A simple inference workload

A model is a set of numerical parameters and computation rules. A parameter (often called a weight in this introductory context) is a learned numerical value used in computation. Training adjusts parameters; inference uses a trained model to produce an output for a new input. Model architecture, input format, sequence length, batch size, implementation and precision can affect resource demand. A parameter count alone does not determine either output quality or execution time.

The hypothetical workload in this project is inference. Imagine a program that reads model and input data from storage, prepares data using the host CPU, submits operations to an accelerator through a compatible runtime, reads output and saves a result. It is a mental model, not an implementation instruction. Some real workloads execute entirely on the CPU; some use shared memory; others use several devices. The following figure is for a typical discrete-device path.

```text
Authorized local input / remote input
                |
                v
    SSD or other storage (capacity, I/O latency, throughput)
                |
           OS / filesystem / page cache
                |
                v
    Host RAM <------> CPU registers / caches / cores
       |                 preprocessing, orchestration,
       |                 parsing, runtime calls, output handling
       |                         |
       |                  framework / runtime / driver
       |                         |
       +--------- host-device link (e.g. PCIe) --------+
                                                        |
                                                        v
                                          GPU device memory (VRAM)
                                          weights, cache, buffers
                                                        |
                                          GPU caches / compute units
                                                        |
                                          results -> host -> output
```

Annotate each arrow with what moves or controls it. The CPU may queue accelerator operations asynchronously. A transfer need not occur for every operation; weights may remain resident. Unified address abstractions can hide explicit copies but cannot remove finite physical resources or contention. Actual placement depends on the runtime, memory model and hardware. A host-device link is not the same as internal GPU memory bandwidth. An input downloaded over the internet must first traverse the network path; PCIe does not accelerate that connection.

### 4.2 Distinct meanings of resource capacity and performance

| Concept | Meaning | Example unit | Question answered |
|---|---|---|---|
| Capacity | Maximum available quantity under a defined scope | GiB | Can the planned allocation fit? |
| Occupancy | Allocated/used portion according to a metric definition | GiB or % | How much is currently occupied? |
| Utilization | Fraction of time or resources busy, with a defined measurement interval | % | Is a resource active? |
| Bandwidth | Rate at which data can be moved | GB/s | How quickly can bytes travel across a particular link? |
| Compute rate | Arithmetic operation rate under stated precision/convention | FLOP/s or OP/s | How much arithmetic can be performed per unit time? |
| Latency | Time for a specified action | ms | How long does one action take? |
| Throughput | Completed work per unit time | requests/s, tokens/s | How much useful work finishes? |
| IOPS | I/O operations per second under a stated request pattern | operations/s | How many storage requests are served? |
| Headroom | Unconsumed capacity relative to a specified limit | GiB or % | What reserve or uncertainty margin remains? |

A 16 GiB device can still be slow; an 8 GiB device can be fast for a fitting workload. High GPU memory occupancy does not prove high arithmetic activity. A fast compute unit waiting for a slow storage input does not achieve its peak. The engineering goal is not maximum utilization of every component; it is meeting correctness, performance and resource constraints with justified cost and operational risk.

### 4.3 Feasibility is a conjunction, not a ranking

```text
Workload and quality requirements
         |
         v
[Host RAM fit] AND [Disk capacity fit] AND [Device memory fit]
         AND [Budget fit] AND [Supported software stack]
         AND [Power / thermal / physical fit] AND [Authorization]
         |
         v
preliminary feasible candidate, only if all applicable checks hold
         |
         v
future authorized validation of accuracy, actual memory and performance
         |
         v
implementation decision (not performed here)
```

Use three decision states for an individual check: `PASS under stated model`, `FAIL under stated model`, or `UNKNOWN / verification required`. A failed hard constraint disqualifies the option for that workload until the constraint or configuration changes with authorization. An unknown hard constraint means no unconditional deployment approval. A pass means exactly the tested proposition is supported; it does not certify the entire system.

## 5. Original supplied workload and option profiles

### 5.1 Workload W — SYN assumptions (original case)

The synthetic teaching inference workload has **3 billion parameters**. Consider FP16 weight storage (2 bytes/parameter) versus idealized INT8 weight storage (1 byte/parameter). GPU inference needs an additional **2 GiB** of working memory in this hypothetical case, a simplified allowance for activations, buffers and runtime. Real needs depend on model, sequence length, batch size, KV cache, quantization metadata and framework. Keep **20% of advertised usable device capacity free** as a planning reserve, not a manufacturer rule. Host workload memory is estimated at 12 GiB, with a 4 GiB host reserve. Storage needs are 60 GiB dataset, 20 GiB model/artifacts, 20 GiB temporary outputs and 20 GiB reserve. The transfer example is 10 GB at an achieved 100 Mbit/s payload rate. The budget ceiling is **₹50,000** for this synthetic case.

| Requirement | Original assumed value | Interpretation |
|---|---:|---|
| Parameter count | 3,000,000,000 | Decimal count, not 3 Gi parameters |
| FP16 stored weight size | 2 bytes/parameter | Idealized all-weight representation |
| INT8 stored weight size | 1 byte/parameter | Idealized; excludes extra metadata unless separately allowed |
| Additional device working memory | 2 GiB | Simplified fixed allowance; not a measured runtime requirement |
| Free device reserve | 20% | Fraction of stated usable capacity |
| Host workload | 12 GiB | Separate host requirement in discrete-device case |
| Host reserve | 4 GiB | Required buffer beyond estimated workload |
| Dataset | 60 GiB | Local planning footprint |
| Model/artifacts | 20 GiB | Storage footprint, not equal to weight bytes alone |
| Temporary outputs | 20 GiB | Peak planned temporary footprint |
| Disk reserve | 20 GiB | Preserve free space under this plan |
| Transfer payload | 10 GB | Decimal GB |
| Achieved payload transfer rate | 100 Mbit/s | Decimal rate; already excludes protocol overhead from payload rate |
| Incremental budget ceiling | ₹50,000 | Not a current hardware price or all-inclusive operating budget |

No exact model architecture, maximum batch or sequence length, accuracy requirement, latency target, throughput target, CPU ISA, software versions, electrical specifications or measured resource usage is supplied. Record each as an unknown rather than inventing it. The capacity-only exercise uses fixed memory assumptions; the real workload specification would need those missing quantities. Treat precision choice as a design alternative contingent on approved model quality and supported implementation. Do not assume FP16 or INT8 is mandatory when the case merely asks to consider both.

### 5.2 Original hardware profiles

All entries are synthetic design inputs, not manufacturer products or price quotations. Device figures for B and C are expressly usable dedicated GiB **for the exercise**.

| Option | CPU (logical CPUs) | Host RAM (GiB usable) | Available local disk (GiB) | GPU (usable dedicated GiB for exercise) | Illustrative incremental cost (INR) |
|---|---:|---:|---:|---|---:|
| A existing | 8 | 16 | 130 | Integrated, shared memory, no dedicated figure | 0 |
| B hypothetical | 12 | 32 | 240 | Discrete, 8 GiB | 35,000 |
| C hypothetical | 16 | 32 | 300 | Discrete, 16 GiB | 60,000 |

Option A is the existing machine in the scenario. It does not have a supplied independent dedicated VRAM number. Its CPU-based educational suitability and possible accelerator feasibility are separate questions. Option B and option C are hypothetical configurations; they do not correspond to the real manufacturer examples in Section 10. Prices are incremental one-time costs for the exercise and do not include measured energy, real taxes, warranty or other unspecified charges.

### 5.3 Task P3-01 — establish requirements

Produce a scope charter and requirements table. Include the precise objective, non-objectives, authorization basis, model/storage/host/device/network assumptions, budget, and acceptance conditions. Separate hard constraints from optimization preferences. For example, preserving the reserve is a hard condition in this model; reducing cost among candidates that meet every hard requirement is a preference. A different future reserve would require explicitly revised assumptions. Explain why an unapproved cloud resource cannot be selected just because it appears inexpensive.

Suggested charter fields:

| Field | Your entry |
|---|---|
| Decision question and intended user outcome | |
| Workload scope and precision alternatives | |
| Required resources and units | |
| Hard constraints / desirable properties | |
| Unknown quality/performance targets | |
| Assumptions and evidence labels | |
| Authorization, safety and privacy limits | |
| Explicit non-goals and decision owner | |

## 6. GPU memory capacity calculation — P3-02

### 6.1 Units and precision

A bit is a binary digit; a byte is eight bits. FP16 denotes a 16-bit floating-point representation (2 bytes per element); INT8 denotes an 8-bit integer representation (1 byte per element). Floating point uses a representation intended to accommodate a range of magnitudes; integers represent discrete integral values in a fixed range. Quantization approximates numerical values using a lower-precision representation, typically with additional scaling information or other metadata. Storage representation does not establish the precision of intermediate arithmetic or accumulators. Some weights may remain higher precision. Hardware support, backend kernels and model quality must be checked.

| Unit | Exact size |
|---|---:|
| 1 byte | 8 bits |
| 1 MB | 1,000,000 bytes |
| 1 MiB | 1,048,576 bytes |
| 1 GB | 1,000,000,000 bytes |
| 1 GiB | 1,073,741,824 bytes |
| 1 Mbit/s | 1,000,000 bits/s |

The `B` in GB is a byte; the `b` in a common network notation such as Mb/s is a bit. Use the explicit spelling Mbit/s when possible. Convert to a common unit before adding or comparing. Keep full precision in intermediate calculations and round only for display (three decimal places are sufficient for the main case, unless a value is close to a decision boundary).

### 6.2 Memory-fit model and derivation

Define:

- `N`: parameter count (dimensionless number of parameters).
- `b`: stored bytes per parameter.
- `G = 2^30 = 1,073,741,824 bytes/GiB`.
- `W = N × b / G`: idealized weight storage in GiB.
- `M_work`: additional working-memory allowance in GiB (2 for workload W).
- `M_req = W + M_work`: total planned occupied device memory, GiB.
- `C`: stated usable dedicated device memory, GiB.
- `r`: reserve fraction of C, between 0 and 1 exclusive of 1.
- `C_allow = C × (1 − r)`: capacity allowed for the workload after setting aside reserve.
- `S = C_allow − M_req`: surplus beyond the planned reserve (negative means shortfall).

The fit condition is `M_req ≤ C_allow`, or equivalently `M_req + r × C ≤ C`. The reserve is part of total capacity, not a fraction of the model size. Do not add 20% of the model footprint to the model and call it equivalent. Algebraically, if `r < 1`, the minimum usable device capacity is `M_req / (1 − r)`. This is a theoretical threshold in the simplified model, not a claim that a device with that advertised size has that much allocatable memory in every environment.

```text
Total stated usable device memory C
+-------------------------------------------------------+
|    workload memory M_req    | extra slack S | reserve |
| weights + working allowance | if nonnegative| r × C   |
+-------------------------------------------------------+
<------------ allowance C × (1 - r) --------->
```

When `S < 0`, the picture cannot be laid out with the required reserve; report a failure instead of drawing negative physical memory. A device may technically fit the bytes with no reserve while failing the planning rule. If runtime already accounts for the reserve in a measured available capacity, reconcile the definition before applying the reserve again. The model assumes the stated C values are usable before this project-specific reserve is applied.

### 6.3 Worked method on a smaller synthetic example (not W)

A toy model contains 1,000,000,000 parameters stored at 2 bytes each. The exercise assumes 1 GiB working memory, a 4 GiB usable device and a 25% reserve.

1. `1,000,000,000 × 2 = 2,000,000,000 bytes = 2 GB`.
2. `2,000,000,000 / 1,073,741,824 ≈ 1.863 GiB`.
3. Required occupied memory `≈ 1.863 + 1 = 2.863 GiB`.
4. Allowed memory `4 × 0.75 = 3 GiB`; reserved memory `4 × 0.25 = 1 GiB`.
5. Surplus beyond reserve `≈ 3 − 2.863 = 0.137 GiB`.
6. Minimum usable device capacity `≈ 2.863 / 0.75 = 3.817 GiB` (use the unrounded result in the calculation).

The toy case passes only the simplified memory constraint. A small surplus means modest variation could make the plan fail. This is a good example of why a theoretical pass is not necessarily robust. Extra quantization metadata, larger batches, longer sequences, allocation fragmentation or a competing process could invalidate the assumption. Do not infer latency or throughput from this calculation.

### 6.4 Independent case calculation

For workload W, independently calculate and show both precision scenarios:

| Item | FP16 | Idealized INT8 |
|---|---:|---:|
| Parameter count | | |
| Bytes/parameter | | |
| Weight bytes | | |
| Weight GB | | |
| Weight GiB | | |
| Working memory GiB | | |
| Total required GiB | | |
| Minimum usable device GiB with reserve | | |

For B and C, calculate the reserve, allowance, surplus, actual fraction of stated C consumed by the estimate, and pass/fail for both scenarios. If the workload exceeds capacity entirely, explain that failure; if it fits C but exceeds C_allow, explain why it fails this specific planning rule. For A, record `UNKNOWN` for dedicated GPU fit and explain the host/shared-memory interaction. Do not write zero or infinity in place of the unknown device allowance. Do not simply add integrated graphics shared memory to host RAM as an independently available pool.

| Option / precision | C (GiB) | Reserve (GiB) | C_allow (GiB) | M_req (GiB) | S (GiB) | Memory gate | Evidence |
|---|---:|---:|---:|---:|---:|---|---|
| A / FP16 | unknown | unknown | unknown | | unknown | unknown | SYN + CALC |
| A / INT8 | unknown | unknown | unknown | | unknown | unknown | SYN + CALC |
| B / FP16 | | | | | | | |
| B / INT8 | | | | | | | |
| C / FP16 | | | | | | | |
| C / INT8 | | | | | | | |

Explain why a theoretical INT8 weight footprint is not an actual framework allocation: scales, zero points where applicable, padding, mixed precision layers, cache, runtime context, temporary allocations and kernel workspaces may increase it. Quantization may affect output quality or latency and can require backend-specific support. The 2 GiB working allowance is stipulated for both base scenarios; if extra metadata or another overhead is not covered, it must be modeled separately in a future assessment, not silently assumed zero in a real implementation.

### 6.5 Shared memory and effective resource limits

A discrete GPU ordinarily has local device memory; host RAM and local VRAM are different resources with distinct allocation and transfer constraints. An integrated GPU often uses part of system RAM. A common address space or an OS-reported shared-memory maximum does not imply two additive physical pools, guaranteed reservation or unrestricted access. Option A's workload and reserve already consume the modeled 16 GiB of host capacity. An additional overlapping GPU allocation could create pressure if not already accounted for. We do not know how much of the model footprint can share allocations or whether the host workload estimate already includes some model buffers. Therefore, do not assert either a definitive GPU pass or a definitive GPU failure solely from the missing figure. CPU-only use for smaller, ordinary educational tasks is distinct from W's hypothetical GPU inference mode.

In a VM or container, an application may have a smaller memory or CPU allowance than the physical machine. A GPU may be absent, shared, partitioned or restricted. A 16 GiB card at the host level does not prove a guest can allocate 16 GiB. In a multi-device system, 8 GiB + 8 GiB is not automatically a single 16 GiB contiguous allocation; placement, replicated state, runtime support and interconnect matter. Do not introduce multi-GPU execution into this exercise. Record scope and effective capacity rather than guessing from totals.

## 7. Host memory, storage and network — P3-03 and P3-04

### 7.1 Host memory

Host memory is needed for the operating environment, runtime process, preprocessing, input buffers, storage caching and output handling. Depending on the stack, some model weights may exist on the host during loading, but the case has supplied a host workload estimate rather than a detailed allocator trace. The host workload estimate and reserve must be compared with host usable memory on the same basis.

Formula: `H_req = H_work + H_reserve`; `H_slack = H_usable − H_req`. For the supplied workload, calculate the required capacity and each option's slack. A zero slack value means the stated reserve is retained exactly under the model, not that no reserve exists and not that the system has zero available memory at runtime. It means there is no additional margin beyond that stipulated reserve. A larger host capacity can support larger buffers or more concurrent processes, but not necessarily make a compute-bound operation faster. Do not infer application memory usage from a snapshot of total minus available memory without understanding the OS accounting.

### 7.2 Storage capacity and performance

Model weights are only one part of the total on-disk footprint. Input data, tokenizers/configuration, serialized artifacts, temporary outputs, logs and software may occupy additional space. The original case already groups model/artifacts and temporary outputs in separate quantities. Do not double-count weight bytes on top of the stipulated 20 GiB model/artifact footprint without changing the assumption. Calculate `D_req = dataset + artifacts + temporary + reserve` and `D_slack = available local disk − D_req`. Use available filesystem space, not nominal raw drive capacity. Document the assumed concurrency of those footprints at peak; a real workflow may require simultaneous old/new artifact copies or additional space for recovery.

Capacity answers whether files can be stored. It does not tell how quickly they can be read or written. Storage performance depends on request sizes, sequential/random pattern, queue depth, controller, filesystem, cache, temperature and contention. IOPS and bandwidth are different quantities: under a simplified uniform request size, payload rate equals completed operations/s multiplied by bytes/operation. Do not combine unrelated advertised peak IOPS and peak sequential throughput as if achieved simultaneously.

Small worked example: 400 I/O operations/s × 4 KiB/operation = 1,600 KiB/s = 1.5625 MiB/s. If a synthetic 2 GiB artifact can be read at a sustained payload rate of 256 MiB/s, estimated read time is `2 × 1024 / 256 = 8 s`. This ignores startup, parsing, cache effects and simultaneous I/O. The same artifact on a disk with 500 GiB free cannot be assigned a read time without a rate.

Complete the host and disk comparison:

| Option | Host usable GiB | Host required GiB | Host slack GiB | Host gate | Disk available GiB | Disk required GiB | Disk slack GiB | Disk gate |
|---|---:|---:|---:|---|---:|---:|---:|---|
| A | | | | | | | | |
| B | | | | | | | | |
| C | | | | | | | | |

Then describe two reasons a disk-capacity pass could still leave a storage bottleneck. Relate paging to storage I/O using Project 2 without claiming this synthetic capacity case exhibits paging. A future controlled observation could compare process memory, I/O rates and wait times under an ordinary matched workload, but no such workload is run here.

### 7.3 Network transfer estimate

A remote training or inference environment may need input uploads, model/artifact transfers and result downloads. Latency includes propagation, connection setup, waiting and processing. Achieved payload goodput is useful data delivered per unit time; a link's advertised line rate does not necessarily equal goodput. When the rate is already measured as payload goodput for the full transfer, do not subtract protocol overhead a second time. When using line rate alone, treat the calculated time as an idealized lower bound under assumptions about link behavior; actual throughput may be lower. Changes in rate, retries, congestion, remote storage and server behavior may extend elapsed time.

For a constant achieved payload rate `R` bits/s and data size `D` bytes, estimated time `t = (8 × D)/R`. Multiply GB by 10^9, Mbit/s by 10^6. Convert seconds into minutes and seconds.

Method example: 2 GB over an achieved 80 Mbit/s = `2 × 10^9 × 8 / (80 × 10^6) = 200 s = 3 min 20 s`. If the achieved rate halves, the transfer estimate doubles, holding size constant. Do not add a network latency value from an unrelated RTT measurement directly to each byte's transfer time.

For workload W, calculate the transfer time for 10 GB at 100 Mbit/s and express it in seconds and minutes/seconds. Recalculate for an achieved rate of 50 Mbit/s as an illustrative sensitivity scenario (SYN addition). Explain why the 10 GB transfer example is not automatically the time needed to upload the entire 60 GiB dataset. State which direction, data size and achievable rate would need verification for a real remote plan. Do not perform the actual transfer.

## 8. CPU/GPU computational capacity, data movement and bottlenecks — P3-05

### 8.1 What the CPU profile tells you (and what it does not)

Logical processors are OS-visible execution contexts, not necessarily independent physical cores. SMT may allow two or more logical contexts to share one core's execution resources. CPU architecture and microarchitecture affect instruction set support, vector operations, cache sizes, memory behavior and execution efficiency. Clock rate measures cycles per second, not completed instructions per second; effective work per cycle varies with workload and stalls. A VM's visible vCPUs can have restricted entitlement. A CPU with more logical processors does not necessarily execute a single-threaded or memory-limited program faster.

In AI applications, CPUs can decode input, normalize or tokenize data, handle filesystem/network operations, prepare batches and orchestrate devices. Some AI computation can run on the CPU, including with optimized vector instructions; supported precision and software matter. The supplied logical processor counts are useful inventory inputs, not enough to rank CPU performance. In the comparison, state which information is missing (physical topology, ISA, supported vector operations, cache, memory channels, clocks, workload parallelism, quotas, sustained power).

### 8.2 What the GPU profile tells you

GPUs have parallel compute resources designed for large numbers of concurrent operations. Different architectures and execution units have different supported data types, scheduling, memory paths and instruction capabilities. A published count of cores from one architecture cannot be directly compared with a different architecture's core count as a universal speed metric. Some specialized matrix units accelerate particular operations when precision, dimensions and libraries match. They do not speed up every stage of the pipeline. A device can have ample VRAM but little useful work scheduled because the CPU or I/O path is limiting throughput.

A floating-point operation is an arithmetic operation on a floating-point value. FLOP/s is floating-point operations per second; TFLOP/s denotes 10^12 FLOP/s. TOPS denotes 10^12 operations per second and may describe integer or other operations depending on the vendor's definition. Some advertised rates use boost clocks, fused multiply-add counting (often two arithmetic operations), sparse rather than dense operations, or a specific numerical precision. Never directly compare a sparse FP8 TOPS figure with a dense FP32 FLOP/s figure as if they describe the same operation rate. Peak theoretical rates are upper bounds under specified conventions, not measured useful model throughput.

Worked abstract example: a hypothetical computation requires 2 × 10^12 floating-point operations under a stated counting convention. A device advertises 4 × 10^12 FLOP/s for that same precision and convention. The idealized arithmetic-only lower bound is `2/4 = 0.5 s`, assuming the peak were sustained and all operations suitable. At an illustrative achieved 1 × 10^12 FLOP/s, the arithmetic portion would be 2 s under the same conditions. Neither rate is measured here. This says nothing about actual token rate, loading, cache, I/O, scheduling or correctness; W supplies no operation count and no real compute rate.

### 8.3 Distinguish three bandwidths

| Data path | What the rate describes | Possible limitation |
|---|---|---|
| CPU ↔ host RAM | Data movement between memory controller/cache hierarchy and RAM | Memory channels, access pattern, other processes |
| Host ↔ discrete GPU | Transfers across an interconnect such as PCIe | Negotiated link width/speed, direction, overhead, contention |
| GPU ↔ local device memory | Device-side reads/writes between compute and VRAM | Memory type, controller, locality, access pattern, other GPU activity |

Nominal PCIe generation and lane count describe the link interface, not the achieved payload throughput. On compatible links, different negotiated speeds and widths are possible. Sharing lanes or devices, protocol overhead and platform configuration matter. Manufacturer GPU memory bandwidth is not automatically available across PCIe. Unified/shared memory architectures require a different model; shared capacity and bandwidth can contend with CPU use.

Worked transfer example: suppose a hypothetical host-device copy moves 2 decimal GB at an achieved payload rate of 8 GB/s. `2/8 = 0.25 s`. A separate device-local read of the same 2 GB at an achieved 200 GB/s would be `2/200 = 0.01 s`. These are separate synthetic estimates, not observed rates or guarantees. If they occur serially with no overlap, their combined idealized time is 0.26 s; if the runtime overlaps independent work, the end-to-end time is not generally the sum. Do not combine peak specifications from different scopes as measured rates.

### 8.4 Pipeline and competing bottlenecks

Consider a separate illustrative pipeline with CPU preprocessing 40 ms, host-device transfer 10 ms, GPU compute 25 ms and output handling 5 ms per request. Under a serial, non-overlapping model, total latency is `40 + 10 + 25 + 5 = 80 ms`, and one serial worker's idealized throughput would be `1/0.080 = 12.5 requests/s` if nothing else intervenes. Halving only GPU compute time gives `40 + 10 + 12.5 + 5 = 67.5 ms`, not 40 ms. The idealized latency speedup is `80/67.5 ≈ 1.19×`. For a fully overlapped steady-state pipeline with one independent stage per resource and no overhead, the slowest stage may limit rate; this is another model, not an assumption about W. In real workloads, shared resource contention, queues, scheduling, batching and dependencies complicate both models.

| Hypothetical symptom (not measured here) | Candidate mechanism | Future authorized discriminating evidence |
|---|---|---|
| GPU activity low while input queue empties | CPU preprocessing or storage cannot feed it | Matched CPU per-core activity, stage duration, storage wait and queue occupancy |
| GPU activity high with low output rate | Compute-bound operations, inefficient implementation or memory stalls | Matched request profile, stage timing, device memory activity and software/backend details |
| Device allocation fails at model load | Effective VRAM limit, extra allocations, fragmentation or unsupported placement | Exact error, effective device capacity, process allocations and runtime configuration |
| Slow initial load, normal subsequent inference | Storage or network input and cold-cache/runtime initialization | Cold versus warm timing with same model, file/cache scope and transfer statistics |
| Host memory low and storage wait rising | Memory pressure and paging or another I/O-heavy task | Available memory, paging counters, matched I/O and process-level evidence |
| Remote response time high while compute stage is short | Transport, dependency queueing or remote I/O | End-to-end timing, remote compute stage duration and achieved network goodput |
| Clock/rate drops during ordinary authorized use | Power or thermal constraints, scheduler or workload changes | Trusted telemetry over matched intervals, ambient conditions, documented limits |

These are possible mechanisms, not diagnoses of A/B/C. Choose two bottleneck candidates for W, explain the causal path, and identify safe discriminating observations a future implementation could collect. Relate the choice to Project 2's principle that correlation does not prove a cause. No deliberate load test, resource exhaustion, driver installation or thermal experiment is needed. A future test must be approved, bounded and defined by representative inputs, quality checks, latency percentiles, achieved throughput, memory high-water marks, error rates, scope, versions and stop conditions.

### 8.5 Power, thermal and physical infrastructure

Compute resources consume electrical energy and dissipate heat. A power limit may constrain sustained clocks; cooling, ambient temperature and airflow can affect performance. A manufacturer's GPU power specification is not necessarily a whole-system wall-power measurement, an average energy rate, a PSU recommendation, or a guarantee of sustained clocks. CPU TDP, GPU board power and measured power are different fields whose definitions must be retained. Physical constraints include motherboard slots, lane configuration, case dimensions, cooling clearance, power connector availability, PSU rating and system vendor support. Laptop and workstation limits may differ even for similar model names.

At the planning stage check these on paper, using exact variants and approved documentation. Do not open equipment or alter cooling, voltage or power limits. Record all unknowns for A/B/C; the case gives no power, dimensions, actual link speeds or thermal telemetry. The energy-cost example in Section 11 uses invented whole-system average draw, not a manufacturer peak rating. A thermal/power pass requires model-specific evidence before implementation, not simply comparing one advertised number with PSU watts.

## 9. Training, inference and numerical precision — P3-08

Inference uses an existing model to compute outputs. Training changes parameters by using data, a loss function, gradients and an optimization process. You do not need to understand backpropagation mathematics or implement either activity at this stage; you need to identify why their resource demands differ.

```text
INFERENCE                         TRAINING (conceptual)
pretrained weights                current trainable weights
input -> forward computation      batch -> forward computation
       -> output                         -> loss evaluation
weights + temporary state                -> backward computation
+ cache if applicable                    -> optimizer update
                                         -> revised weights
                                  weights + retained activations
                                  + gradients + optimizer state
                                  + temporary workspace
```

| Memory or compute category | Inference | Training |
|---|---|---|
| Model parameters | Stored/loaded representation; may be quantized | Trainable and/or frozen parameters; copies or master weights may be needed |
| Activations | Temporary intermediate data; lifetime depends on runtime | Some intermediate data retained or recomputed for gradient computation |
| Gradients | Normally not needed in ordinary inference without gradient tracking | Needed for trainable parameters in common gradient-based methods |
| Optimizer state | Normally absent in ordinary inference | Depends on algorithm and trainable parameters |
| KV cache | May grow with context length/batch in autoregressive transformer inference | Architecture and training strategy dependent; do not assume same cache behavior |
| Runtime buffers and temporary workspace | Required as appropriate | Required as appropriate |
| Computation | Forward calculation, generation loop if applicable | Forward, gradient computation and update; details depend on training method |
| Persistent storage | Model, input, output and metadata | May also include dataset versions, intermediate checkpoints and optimizer state |

A KV cache stores key/value tensors for reuse during attention-based autoregressive generation. It can avoid recomputing some previous context work at the expense of memory; its footprint depends on the model architecture, number of tokens, batch, cache dtype and implementation. Not every model uses a KV cache. Do not infer W's actual cache from its parameter count. Its additional 2 GiB is an intentionally simplified working allowance, not a real transformer configuration. Increasing batch size or context may increase memory or change throughput and latency; quality and maximum context must be specified before sizing a real system.

An illustrative memory-accounting exercise (not W): imagine a toy model with 100 million parameters in an explicitly stipulated 4-byte training representation, one equally sized gradient array, and two equally sized optimizer arrays. Those four arrays total `100,000,000 × 4 × 4 = 1,600,000,000 bytes = 1.6 GB` before activations and runtime memory. The four-array assumption is made for this example, not a universal multiplier. Different optimizer methods, frozen weights, mixed precision, checkpointing, offloading, parameter-efficient adaptation and model architecture change the accounting. Do not apply the example as a training formula for W. W's inference capacity fit cannot establish full training feasibility.

Record in your report the distinct categories above, and explain why quantized weight storage may save capacity without assuring accuracy, supported execution, or a specific speedup. Do not download or train a model. Advanced topics such as optimizer implementations, tensor/pipeline parallelism, quantized kernel development and distributed training are deferred.

## 10. Manufacturer specifications and compatibility — P3-06

### 10.1 Reading a specification correctly

A manufacturer specification describes a defined product variant. It is not a measurement of your machine, a software support certificate or a quotation. A specification can be authoritative for the field it defines while still leaving many deployment questions unanswered. Identify the exact vendor, product family, model variant, desktop/mobile form factor, memory configuration, interface, publication/revision date if stated and retrieval date. Avoid treating similar names as identical. For a real assessment, compare two equivalent types of documents (for example, two official workstation product specification pages or two comparable datasheets). Capture the field label and unit as published, note peak versus measured status, and preserve footnotes that affect interpretation.

The following separate real-specification exercise is provided so that you can practise without needing to browse or own the hardware. These are real manufacturer-published figures, not profiles A/B/C. The example is educational, not a purchasing recommendation. No current price, driver installation or benchmark is implied.

### 10.2 Manufacturer-published example (REF)

Specification pages: NVIDIA RTX 2000 Ada Generation and NVIDIA RTX 4000 SFF Ada Generation, official desktop workstation product specification pages, retrieved 2026-12-03. The page publication/revision date is not specified in this exercise. Preserve the vendor's stated units; the stated GB memory label is not silently relabeled as the case's usable GiB. These entries describe the named variants, not the separate RTX PRO Blackwell family or non-SFF RTX 4000 model.

| Published field | RTX 2000 Ada Generation | RTX 4000 SFF Ada Generation |
|---|---|---|
| Graphics memory | 16 GB GDDR6 with ECC | 20 GB GDDR6 with ECC |
| Graphics interface | PCIe Gen 4 ×8 | PCIe Gen 4 ×16 |
| Maximum power consumption | 70 W | 70 W |
| Form factor | 2.7 in high, 6.6 in long, dual-slot | 2.7 in high, 6.6 in long, dual-slot |
| Cooling | Active | Active |
| Peak single-precision performance | 12.0 TFLOP/s | 19.2 TFLOP/s |
| Peak tensor performance | Different labeling conventions on the product pages; not directly compared | Different labeling conventions on the product pages; not directly compared |
| Effective usable device memory for your runtime | Unknown | Unknown |
| Measured W accuracy, latency, throughput and power | Unknown | Unknown |
| Current acquisition cost | Not supplied | Not supplied |

The single-precision peaks are based on GPU boost clock. The vendor's tensor figures refer to FP8 with sparsity, and their labels differ (effective TFLOPS versus theoretical TOPS). Do not use those values to predict FP16 or INT8 inference performance or infer a dense operation rate. ECC refers to error-correcting memory capability; it does not prove data integrity throughout the entire system or guarantee the exact usable allocation. The ×8 and ×16 interface widths are not a measured twofold application speedup. Maximum power consumption is not average wall energy or PSU size.

Your task is to explain what each field does and does not establish. Calculate the ratio of the two **published single-precision peaks**, label it CALC derived from REF, and explain why this ratio is not an inference speedup. Compare nominal memory labels as written; for the memory-fit model, request confirmation of effective usable bytes before translating these nominal labels to the case's GiB allowance. Do not declare either real variant identical to B or C. Check physical size and slot count against a hypothetical documented enclosure, not by opening the computer. Explain why the equal maximum power fields do not imply equal energy per useful inference. Do not assume exact INT8 operation support or backend compatibility solely from the architecture name.

The vendor example teaches interpretation of product specifications. If you have access and a genuine need to do an independent manufacturer comparison, choose two comparable exact variants, retrieve their current official specifications, and record source identity/URL and retrieval date in your private evidence register. Keep the documentation separate from the learning file. Distinguish facts observed in official specifications from values reported by marketing or measured by a third party, and distinguish both from your own observations. Do not use retail listings as the authority for architecture or support. If access is unavailable, complete the supplied synthetic-profile comparison and explain that independent real-SKU verification remains pending; the educational planning task can still be completed. No purchase research, vendor contact or driver download is required.

### 10.3 Software compatibility layers

```text
Application and model format / numerical representation
                         |
Framework and backend (supported release and operators)
                         |
User-space compute libraries / runtime / dependencies
                         |
Vendor driver and OS kernel/device interface
                         |
Supported accelerator architecture + hardware resources
                         |
Motherboard/host CPU ISA, interconnect, power and thermal limits
```

A driver mediates access to hardware; a compute runtime and libraries provide interfaces and implementations for applications. A framework invokes operations through its supported backend. The model format, framework build, backend, driver, accelerator architecture, OS and CPU architecture must all be compatible. A Python virtual environment isolates packages but does not create a compatible GPU driver, provide a GPU, or remove kernel/OS constraints. Containers share a host kernel under the usual Linux container model (with a possible intervening VM on desktop platforms); a containerized application still needs supported host-device access and compatible drivers. A virtual machine may need an explicitly supported accelerator assignment; it cannot assume physical GPU visibility.

CUDA is NVIDIA's compute platform. ROCm/HIP support depends on AMD's published hardware and software support matrices; other accelerator families use their own supported stacks. A suitable NVIDIA GPU still requires a compatible driver, OS, runtime and framework build. CUDA compatibility includes supported cases where an application built for one toolkit release can run with a driver from another release, with conditions and feature limitations. Do not assume that any newer toolkit works with any old driver, nor that matching a version number in one tool establishes the entire stack. A package may bundle some user-space libraries while depending on the host driver. Vendor-specific runtime/device support is not universal. Check exact versions and support matrices before any implementation is approved. No installation or upgrade is necessary for this case.

### 10.4 Independent compatibility checklist

For each option A/B/C, fill a row-by-row status (`PASS on supplied inputs`, `FAIL`, `UNKNOWN` or `not applicable` with justification). Most real-stack facts are absent from the base packet, so many entries should be unknown. A reviewer should reject invented version or SKU information. Include an optional REF-based record for the manufacturer example or a permitted fresh comparison.

| Compatibility dimension | Evidence required before real implementation | A | B | C |
|---|---|---|---|---|
| CPU ISA and OS | x86-64/ARM64 or actual architecture, supported OS release, CPU instructions needed by software | | | |
| Device type and exact variant | Supported architecture, memory model and hardware identity | | | |
| Effective memory entitlement | Available allocation capacity under host/guest scope, competing occupancy, reserve basis | | | |
| Driver and compute runtime | Compatible version family, minimum supported versions, runtime constraints | | | |
| Framework / backend / packages | Supported build, OS/ISA, accelerator, dependencies and versions | | | |
| Model format and precision | Required operator coverage, numerical format, quantization metadata, supported quality evaluation | | | |
| Interconnect | Negotiated interface, slot, transfer path, virtualized access | | | |
| Host and local storage | Effective RAM, disk free space, filesystem and data access | | | |
| Power, cooling and form factor | System vendor compatibility, connectors, PSU and cooling/clearance | | | |
| Authorization and licensing | Approved software, model/data rights, appropriate access and approved operational plan | | | |
| Performance and quality | Representative approved measurement and agreed targets | | | |

Optional read-only observation: if already installed and authorized, consult the existing system information utility or vendor GPU query. Linux `lscpu`, `free -h`, `df -h .` report different aspects of scope and capacity; a supported NVIDIA device may allow `nvidia-smi` to report device memory and driver information. On Windows use existing Task Manager's Performance view; on macOS use System Information and Activity Monitor. Retain only necessary fields and the metric definition; redact identifiers. A missing GPU query or restricted driver is not a reason to install anything, and output does not replace the compatibility checklist. Never assume a vendor utility's reported memory unit, supported CUDA indicator or utilization means an actual framework allocation or installed toolkit. No command execution is mandatory for Project 3. If you use an existing observation, record the actual platform and scope as OBS/RUN; do not substitute it for synthetic case inputs.

## 11. Local versus remote capacity and cost model — P3-07

### 11.1 Local acquisition and recurring operation

An acquisition cost is a one-time payment for additional hardware or a configuration change. Operational costs are recurring costs to use, maintain and support it. Total cost over a selected horizon should use the same boundary across alternatives. Typical cost categories include electricity, storage maintenance, replacement, warranty/support, cooling, network access, administration, downtime, licensing, taxes and eventual disposal or residual value. Not all are supplied in this case; record unknown rather than zero unless zero is explicitly assumed. The cost for option A is **incremental acquisition cost**, not the cost of the existing machine or an assertion that running it is free.

Calculate the budget difference as `budget ceiling − incremental cost` for A/B/C. Negative means the option exceeds the budget. Do not change the budget or prices to make an option feasible. The case has no actual offer, taxes, compatibility verification or measured energy. A candidate can pass acquisition budget and still be unattractive on a longer operating horizon.

Illustrative energy calculation (new SYN example, not A/B/C): assume whole-system average draw 200 W, 30 hours of use and ₹8/kWh. Convert power to kW: `200/1000 = 0.2 kW`. Energy `= 0.2 × 30 = 6 kWh`. Electricity expense `= 6 × ₹8 = ₹48`. This arithmetic uses a hypothetical average draw and tariff. It excludes idle time, cooling, losses not included at the assumed measurement boundary and other costs. Real electricity tariffs vary and GPU maximum board power is not a substitute for whole-system average draw. Do not measure electricity using unsafe connections; the paper estimate is sufficient.

For an optional equal-horizon illustration, assume an incremental setup cost of ₹12,000, ₹48/month energy and ₹150/month maintenance, with 12 months and no residual value/taxes (all invented). Total `= 12,000 + 12 × (48 + 150) = ₹14,376`. No inference should be drawn about the original profiles. If two candidates offer different service quality or useful output, compare costs per equivalent delivered workload only after that quality/throughput is verified. The least expensive resource by hourly price may not minimize cost per completed job.

### 11.2 Original cloud alternative — paper only

The original roadmap stipulates an invented cloud rate of ₹120/hour for 10 hours, plus ₹200 storage/transfer. Use a 20% contingency on the subtotal. These are SYN assumptions for arithmetic only, not current provider pricing, region availability or a quotation. The case does not specify an actual instance, GPU memory, actual run time, billing granularity, tax or performance. Compute the subtotal, contingency amount and resulting pre-tax planning total. Record those values as CALC/EST. Explain why contingency is not a guarantee or an authorization to spend.

A remote service might offer temporary access to a device rather than permanent local acquisition. However, the device may be virtualized, shared or restricted, and no cloud instance is specified here. Remote access requires an approved data-handling policy, software and accelerator compatibility, sufficient effective RAM/storage, authentication, network throughput and a defined teardown/retention plan. No account is needed to calculate these costs. Do not enter payment details, create resources, transfer real data or run a remote workload.

A paper-only lifecycle:

```text
Define workload and data policy -> select hypothetical resource shape
  -> estimate compute, storage, transfer and contingency
  -> verify availability, compatibility and approved cost controls (future)
  -> hypothetical provisioning and execution (not performed)
  -> planned stop/delete/release and verify residual charges (future)
```

Stopping compute does not universally delete attached storage, snapshots, reserved addresses, or other billable resources; provider and service terms differ. Billing alerts may be delayed and may only notify; they do not generally guarantee a hard stop. Some provider-specific budget actions or restrictions can limit particular services under documented conditions, but that is distinct from a universal hard spending cap. Check actual billing units, minimums, region, taxes, data transfer directions, storage duration, idle time, service-level quotas and cleanup behavior before approval. No billing control is changed in this project.

### 11.3 Comparison worksheet and sensitivity

| Cost item | A | B | C | Paper-only remote |
|---|---:|---:|---:|---:|
| Incremental acquisition (INR) | | | | not specified / no local purchase assumed |
| Compute duration and rate | unknown | unknown | unknown | |
| Storage/transfer | unknown | unknown | unknown | |
| Energy / recurring local cost | unknown | unknown | unknown | not estimated separately |
| Contingency | unknown | unknown | unknown | |
| Budget difference / comparable subtotal | | | | |
| Tax, billing, licensing and other exclusions | | | | |
| Actual total cost over common horizon | unknown | unknown | unknown | unknown |

Recalculate the cloud estimate for 20 hours holding the rate and ₹200 combined storage/transfer amount fixed, with the same 20% contingency (new SYN sensitivity scenario). State why this is only an arithmetic scenario: real storage charges may change with duration, and actual elapsed time/transfer volume depend on workload. Do not compare ₹35,000 acquisition directly with one 10-hour cloud estimate as though it established lifetime value. For an optional purely mathematical break-even thought exercise, if all other costs and delivered performance were identical, a ₹12,000 one-time cost divided by a ₹100/hour differential equals 120 hours. This is not a break-even result for workload W; actual local operating costs, cloud fees, performance equivalence, schedule and resale value are unknown.

### 11.4 Local, remote and deferral trade-offs

| Consideration | Local workstation | Remote/cloud alternative |
|---|---|---|
| Acquisition | Possible up-front cost; reuse may avoid incremental spend | Temporary access possible; ongoing usage charges |
| Capacity and availability | Fixed installed resources; exact effective entitlement must be checked | Resource shape/quota/region availability; not always guaranteed |
| Data locality | May keep data local under approved policy | Network transfer, storage location, identity and privacy requirements |
| Latency | Local storage and device path; no guarantee of fast computation | Connection, upload/download, service latency and remote queues |
| Utilization and duration | Useful when access is regular; idle resources still have costs | Flexible short-term allocation; billing while idle or retained resources possible |
| Compatibility | Depends on actual hardware, OS, driver and framework | Depends on instance type, image, driver, framework and device entitlement |
| Operational responsibility | Cooling, power, maintenance, backups | Billing controls, access, resource lifecycle and provider dependencies |

Retaining the existing environment and deferring W is a legitimate third alternative when the business need is not established. A smaller approved workload or CPU-focused educational exercise may satisfy the actual learning objective at lower cost. Changing parameter count, precision, batch size or model architecture is a change in workload/quality assumptions, not a free optimization. Preserve the original task and compare any proposed change separately.

## 12. Independent option matrix and engineering recommendation — P3-09

Construct a decision matrix using the values from your earlier calculations. Each criterion has a definition, a scope and an evidence ID. Preserve `UNKNOWN` even when an option is attractive. Do not let a weighted preference score hide a hard constraint. The following structure compares the original options, not the manufacturer examples.

| Decision dimension | A existing | B hypothetical | C hypothetical | Evidence / limitation |
|---|---|---|---|---|
| Host RAM with reserve | | | | |
| Disk with reserve | | | | |
| Dedicated GPU FP16 fit with reserve | | | | |
| Dedicated GPU idealized INT8 fit with reserve | | | | |
| Incremental budget fit | | | | |
| Effective CPU/GPU performance | unknown | unknown | unknown | Logical count and capacity only |
| Quality and model/backend support | unknown | unknown | unknown | No model/version/quality evidence |
| Interconnect / physical / power / thermal | unknown | unknown | unknown | No actual system specifications |
| Authorization and deployment approval | not granted by exercise | not granted by exercise | not granted by exercise | Paper only |
| Preliminary feasibility disposition | | | | |

Write a short recommendation for the synthetic decision owner. Address all of the following:

1. Which option should be retained for ordinary Stage 0 learning, and why does that not establish W's GPU inference feasibility?
2. Which precision/option combinations pass the simplified device memory and budget gates? Which fail and by how much? Are there capacity passes that still violate cost?
3. Which option is a conditional candidate if W is genuinely required and quality permits the proposed representation? What must be confirmed first?
4. What alternative would you offer if FP16 were mandatory, or if the runtime memory estimate grew? State whether it requires a new authorization or revised workload.
5. What evidence must a future authorized validation collect: exact hardware/OS/runtime versions, supported precision, model quality, memory high-water marks, CPU/data path behavior, achieved latency and throughput, power and thermal conditions, and comparable cost assumptions?
6. What can be recommended now without a purchase or deployment? What is outside the scope of the plan?

The engineering decision is based on necessary feasibility conditions and unresolved evidence, not maximum GPU capacity alone. You cannot rank speed from the supplied CPU counts, memory sizes or prices. Do not manufacture performance values for A, B or C. Treat remote execution as an unverified alternative, not an automatic fallback that meets all constraints. If there is no acceptable verified configuration, recommend a pause or a revised approved requirement instead of claiming that the best of three insufficient options is production-ready.

## 13. Changed-assumption case and sensitivity analysis — P3-10

A plan must withstand changes in assumptions or explicitly state when it no longer holds. Recompute the decision independently using the following fresh arithmetic scenario. This is a separate SYN variant of W, not a replacement for the original 3-billion-parameter case.

**Workload W2:** 4 billion parameters; retain the two weight-storage representations (2 bytes and 1 byte per parameter), the 2 GiB additional working-memory allowance and all host/disk/budget inputs from W. Change the required device reserve from 20% to **25%**. No actual model, quality, performance, compatibility or hardware observation is supplied. Holding the host/storage assumptions fixed is a deliberate simplification for isolating GPU memory sensitivity; real scaling could affect them too.

Calculate:

- Weight bytes, GB and GiB for both precision scenarios.
- Total device memory requirement and minimum usable capacity with reserve.
- B/C reserve, allowed capacity and surplus beyond reserve for each precision.
- Whether B's remaining INT8 margin is robust if an extra 0.5 GiB (new SYN sensitivity assumption) is required beyond the stipulated 2 GiB. Do not fold the 0.5 GiB into the base W2 answer before presenting both cases.
- Which original conclusions change, which remain unchanged and which remain unknown.

| Scenario / option | Weight GiB | Total GiB | Allowance GiB | Surplus GiB | Memory gate | Budget gate | Disposition |
|---|---:|---:|---:|---:|---|---|---|
| W2 FP16 / B | | | | | | | |
| W2 INT8 / B | | | | | | | |
| W2 FP16 / C | | | | | | | |
| W2 INT8 / C | | | | | | | |
| W2 INT8 + 0.5 GiB / B | | | | | | | |

Explain why increasing parameter count and reserve can shrink feasibility margins without necessarily changing price. Use the sign of unrounded surplus for the decision. Note that the original case already supplied the example of a 4-billion-parameter/25% variant; if you have studied the calculations, a reviewer must change the input values again for independent verification. For instance the reviewer can set a different positive parameter count, a reserve between 0 and 1, an explicitly stated extra memory allowance and the same cost ceiling. Use realistic but clearly synthetic assumptions, and avoid creating a new requirement to execute a model.

### 13.1 Further independent reasoning questions

Answer without referring to the feedback section:

1. An option has 16 GiB usable device memory and 90% GPU active time during a hypothetical test, but measured throughput is below target. Which evidence is needed to decide whether arithmetic, memory bandwidth, input preparation or queuing is responsible? Why is VRAM capacity insufficient evidence?
2. Suppose two 8 GiB devices exist. Why is it incorrect to treat them as one automatically allocatable 16 GiB pool? What support and transfer assumptions would have to change?
3. A configuration reports 8 host logical CPUs in a container but is restricted to 2 CPU equivalents. Explain why both statements may be true and why neither guarantees throughput.
4. A manufacturer lists 20 GB graphics memory and 70 W maximum power. Explain why neither figure gives actual available GiB or the monthly electricity bill without further assumptions.
5. A model's idealized INT8 weight representation fits but the supported backend only executes it using larger intermediate buffers. What must the engineer change in the capacity model and approval decision?
6. If an organization requires data to remain within a specific approved boundary, can a lower remote compute cost override that condition? Explain using hard constraints and unknowns.

## 14. Evidence, deliverables and acceptance contract

### 14.1 Required artifacts

Use the following ten checks from the common rubric. Each is a required artifact or observable reasoning outcome; they are not additional weighted criteria. These artifacts can be supplied in a single private Markdown report with clearly separated sections and a calculation sheet, or as a small set of local notes. Do not create additional files inside the original curriculum tree. Suggested evidence identifiers are instructional aids.

| Check | Required deliverable and observable acceptance evidence | Primary criteria |
|---|---|---|
| P3-01 Requirements | Workload definition, precision scenarios, 2 GiB working-memory assumption, 20% device reserve, host/disk requirements, network rate, ₹50,000 budget and constraints, all correctly labeled | Scope; technical |
| P3-02 GPU memory | FP16 and idealized INT8 weight storage calculations; decimal bytes/GB converted to GiB; working memory and reserve included; memory-fit inequality for options B/C; shared-memory option A qualified | Technical; tasks |
| P3-03 Host and storage | Host workload + reserve, disk dataset/model/temp/reserve total, correct comparison to available capacity; distinguish capacity from bandwidth, IOPS and achieved speed | Technical; tasks |
| P3-04 Network estimate | Transfer time from data size and achieved payload rate with bits/bytes correctly converted; assumptions and overhead limits | Technical; tasks |
| P3-05 CPU/GPU resource reasoning | Compare CPU architecture, logical resources, CPU preprocessing, GPU compute, memory bandwidth and transfers; no fabricated benchmarks or linear speedup claims; thermal/power and interconnect constraints | Reasoning; technical |
| P3-06 Compatibility | OS/ISA, driver/runtime, framework/backend, precision support, memory model, power/thermal and form-factor checklist; exact variant and source/date if real specifications are used; unknowns retained | Technical; evidence; reasoning |
| P3-07 Options and costs | Compare A/B/C under the budget and technical constraints; paper-only cloud alternative with compute, storage/transfer and contingency assumptions; acquisition versus operating cost and billing limitations | Technical; reasoning; tasks |
| P3-08 Training versus inference | Explain additional training memory categories and inference memory dependencies; quantization metadata and workload variation; no universal multipliers or assumed pooled VRAM | Technical; reasoning |
| P3-09 Conditional recommendation | Justified workload-based alternative, explain what measurement/compatibility/quality evidence is still necessary, no mandatory purchase or unsupported performance guarantee | Reasoning; communication; safety |
| P3-10 Changed-assumption calculation and report | Fresh parameter count or reserve assumption, correct independent recalculation and revised feasibility conclusion; requirements table, calculation sheet, option matrix, compatibility checklist, cost model, explicit limitations and technical defense | Tasks; evidence; reasoning; communication |

### 14.2 Evidence register and reproducibility

| Evidence ID | Related check | Type / origin | Input and scope | Method, units and rounding | Result / artifact location | Limitations | Review status |
|---|---|---|---|---|---|---|---|
| P3-E___ | | | | | | | pending |

For each calculation include the equation, exact input values, conversion constants, intermediate values, rounded presentation and pass/fail criterion. For each REF field include the exact variant, field definition, document name/revision/date if known and retrieval date; preserve the source URL in the private evidence record where necessary to reproduce the comparison. For each unknown include a proposed evidence source and the consequence of proceeding without it. For any optional RUN/OBS record time, command/tool version, actual platform and scope; minimize output and separate sensitive information from the submission. Do not fabricate records to fill a template. Store first attempt and revised attempt separately, with reasons for changes. Explain whether another reviewer can recompute the results from the recorded inputs using an ordinary calculator. A paper CALC record is appropriate proof of arithmetic; it is not a benchmark.

### 14.3 Technical report template

Suggested structure (retain only necessary scope; no word-count requirement):

1. Executive decision: what is proposed now, what is deferred, and why.
2. Requirements and scope: W, option profiles, precision alternatives, reserves, budget and authorization.
3. System architecture: annotated data path and resource definitions.
4. Calculation sheet: weight bytes/GB/GiB, device reserve/allowance/surplus, host/disk, network and cloud cost.
5. Option matrix: separate capacity gates, cost gates, compatibility and unknowns.
6. Manufacturer comparison and software/hardware compatibility checklist.
7. Training/inference differences, bottlenecks, power and infrastructure considerations.
8. Sensitivity analysis: W2 and additional memory case; describe assumptions retained or changed.
9. Conditional recommendation and future verification plan: quality, actual memory, supported stack, performance, cost and safe stop criteria.
10. Evidence register, limitations, privacy and any optional cleanup record.
11. Independent defense, reviewer feedback and remediation history.

A report saying “B is fastest because it has a GPU” is not acceptable. A report that states “under the given representation and memory allowance this capacity gate passes, but actual compatibility and model quality remain unknown” is a properly scoped engineering claim, provided it cites its evidence ID and shows the calculation.

### 14.4 Common 100-point rubric

Use [capstone-acceptance-rubric.md](capstone-acceptance-rubric.md). The original proposed per-project criteria and score values apply independently to Project 3. Each row receives full, half or zero credit; do not award arbitrary intermediate scores. The original official assessment policy must be reconciled with this proposed contract before unconditional certification.

| Criterion | Maximum | Full | Half | Zero | Original minimum |
|---|---:|---:|---:|---:|---:|
| Scope and prerequisites | 10 | 10 | 5 | 0 | — |
| Technical correctness | 20 | 20 | 10 | 0 | 16 |
| Completion of required tasks | 20 | 20 | 10 | 0 | 16 |
| Engineering reasoning | 20 | 20 | 10 | 0 | 16 |
| Evidence integrity and reproducibility | 15 | 15 | 7.5 | 0 | 12 |
| Safety and privacy | 10 | 10 | 5 | 0 | 10 |
| Communication | 5 | 5 | 2.5 | 0 | — |
| **Overall** | **100** | **100** | **50** | **0** | **80** |

The original thresholds are overall ≥80/100, technical ≥16/20, tasks ≥16/20, reasoning ≥16/20, evidence ≥12/15 and safety/privacy 10/10. With full/half/zero row scoring, the five gated criteria require full marks, totaling 85 before scope or communication. Thus 85/100 is the lowest *numerically attainable* total satisfying all numerical gates, not a replacement for the original 80-point threshold. Required artifacts, demonstrated independent reasoning, defense and safety remain additional acceptance conditions, so a score alone cannot establish acceptance. Do not average this project's result with Project 1 or Project 2 to conceal a failure. An 18/20 award is not allowed by this project rubric even though other assessment types may use different grading systems.

There is **no mandatory live GPU or model execution gate** for Project 3. CALC, SYN, EST and supplied evidence are sufficient for the required quantitative planning, with REF as appropriate for specification analysis. This differs from Project 1 and Project 2 where particular live procedures are mandatory. No dedicated hardware or paid cloud resource should be purchased to remediate this project. Independent arithmetic and technical defense, valid artifacts, authorization, privacy and evidence integrity are mandatory. Any unsafe action, fabricated benchmark, false evidence label or exposed credential blocks acceptance until resolved under the applicable policy. Missing independent review yields provisional self-review rather than confirmed acceptance.

### 14.5 Independent technical defense

Explain your calculation sheet and decision in approximately five minutes or in an equivalent written exchange, then answer fresh questions. The reviewer should select one arithmetic change and one mechanism question that you have not rehearsed as answers. Suggested prompts:

- Derive the reserve inequality from total capacity and explain why a raw capacity fit is not a reserve fit.
- Identify which number is a synthetic price, which is a manufacturer claim and which is a calculated result.
- Describe the path between storage, host CPU, host memory and device memory. Where can bandwidth constrain the pipeline?
- Explain why B's conditional INT8 capacity fit is not proof of actual INT8 operator support or quality.
- Recompute fit if a reviewer supplies a new parameter count or reserve. State what remains unknown.
- Explain why an existing GPU is unnecessary to demonstrate the required planning skill and why a future implementation still needs compatibility and performance evidence.

Record the actual question, learner reasoning, evidence ID, reviewer decision and any correction. A model-generated answer, a memorized example or a completed checkbox is not evidence of independent mastery.

## 15. Post-attempt interpretation and mathematical feedback

**Consult only after completing your independent first attempt.** These are CALC/EST derived from SYN inputs (and REF for the specification comparison). They are not learner results, actual hardware measurements or a product recommendation. The original case solutions are included here for corrective learning; if they were already known, use a fresh reviewer-selected variant to demonstrate independent skill.

### 15.1 Workload W: original device memory calculations

| Calculation | FP16 | Idealized INT8 |
|---|---:|---:|
| Stored bytes per parameter | 2 | 1 |
| Weight bytes | 6,000,000,000 | 3,000,000,000 |
| Weight GB | 6 | 3 |
| Weight GiB | 5.588 | 2.794 |
| Working-memory allowance (GiB) | 2 | 2 |
| Total occupied requirement (GiB) | 7.588 | 4.794 |
| Minimum usable capacity preserving 20% reserve (GiB) | 9.485 | 5.992 |

Derivation: FP16 `3 × 10^9 × 2 = 6 × 10^9 bytes`; divide by `2^30` to obtain `5.587935447692871... GiB`. Add 2 GiB to obtain `7.587935447692871... GiB`. INT8 `3 × 10^9 × 1 = 3 × 10^9 bytes`; divide by `2^30` to obtain `2.793967723846435... GiB`. Add 2 GiB to obtain `4.793967723846435... GiB`. Use the unrounded values in all gate comparisons. A 20% reserve is `0.20 × C`, not `0.20 × M_req`.

| Option / precision | C GiB | Reserve GiB | Allowed GiB | Required GiB | Surplus beyond reserve GiB | Estimated occupancy of C | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| B / FP16 | 8 | 1.6 | 6.4 | 7.588 | −1.188 | 94.85% | Fail |
| B / INT8 | 8 | 1.6 | 6.4 | 4.794 | 1.606 | 59.92% | Pass under model |
| C / FP16 | 16 | 3.2 | 12.8 | 7.588 | 5.212 | 47.42% | Pass under model |
| C / INT8 | 16 | 3.2 | 12.8 | 4.794 | 8.006 | 29.96% | Pass under model |

B's FP16 requirement is below the stated 8 GiB raw usable capacity but exceeds the 6.4 GiB allowance. It leaves approximately 0.412 GiB free, less than the required 1.6 GiB reserve. Its memory gate fails even though the simplified occupied bytes alone fit. B INT8 passes the simplified memory gate; the actual runtime overhead, accuracy and backend support remain unknown. C passes both memory gates but is over budget. A has no supplied dedicated device figure; both GPU gates are unknown, not automatic pass or fail. Its shared memory may compete for host RAM, so the combined host/device allocation must be verified without double-counting.

### 15.2 Host, storage and network

Required host capacity `12 + 4 = 16 GiB`. Required disk space `60 + 20 + 20 + 20 = 120 GiB`. All three options meet the host and disk gates on the original model; A meets the host requirement exactly with the 4 GiB reserve already accounted for.

| Option | Host usable GiB | Host slack beyond reserve GiB | Disk available GiB | Disk slack beyond reserve GiB | Host/disk gates |
|---|---:|---:|---:|---:|---|
| A | 16 | 0 | 130 | 10 | Pass / pass |
| B | 32 | 16 | 240 | 120 | Pass / pass |
| C | 32 | 16 | 300 | 180 | Pass / pass |

Network `10 × 10^9 bytes × 8 bits/byte / (100 × 10^6 bits/s) = 800 s = 13 min 20 s`. At 50 Mbit/s, holding all else fixed, `1600 s = 26 min 40 s`. These are estimated payload transfer times, not measured times; the original 10 GB size is not the entire 60 GiB dataset. A nominal 100 Mbit/s link does not necessarily provide 100 Mbit/s achieved payload rate.

### 15.3 Cost and option disposition

| Option | Incremental cost INR | Budget difference INR | Device memory disposition | Overall planning disposition |
|---|---:|---:|---|---|
| A | 0 | 50,000 | Shared GPU; unknown | Retain for general education; W GPU feasibility unknown |
| B | 35,000 | 15,000 | FP16 fails; idealized INT8 fits | Conditional INT8 candidate if W required and compatibility/quality/performance verified |
| C | 60,000 | −10,000 | Both precision cases fit | Fails budget regardless of memory fit |

Paper-only cloud alternative: `₹120 × 10 = ₹1,200`; add ₹200 storage/transfer gives ₹1,400 before tax and contingency. `0.20 × 1,400 = ₹280` contingency; total `₹1,680` before taxes. At 20 hours, holding the other charges constant, compute is ₹2,400, subtotal ₹2,600, contingency ₹520 and total ₹3,120 before taxes. These estimates assume the given fictional prices and do not establish a real cloud shape, comparable performance or complete ownership cost.

The original recommendation is to retain A for learning and defer purchase. If W is genuinely required and the numerical representation is acceptable, B is a conditional candidate for idealized INT8 under the supplied model; C fails the synthetic acquisition budget. No option has demonstrated all actual deployment gates. If FP16 is mandatory under the unchanged budget, B fails the device reserve requirement, C exceeds budget, and A remains unverified for GPU inference. Evaluate an approved remote or revised workload alternative on paper, without asserting that it meets the requirement. Do not make a purchase.

### 15.4 Manufacturer specification interpretation

`19.2 / 12.0 = 1.6` is the ratio of the two named products' published single-precision peak rates, not a speedup measured for W. It does not predict FP16 or INT8 inference, transfer overhead, quality or actual sustained rate. Both published maximum power figures are 70 W; that does not show equal energy use because actual whole-system power, duration and delivered work are unknown. The interface widths and published nominal memory differ; effective memory, negotiated links and backend support must be verified. The real examples are not B or C and their prices were not supplied.

### 15.5 W2: changed parameter count and reserve

At 4 billion parameters, FP16 weights occupy 8,000,000,000 bytes = 8 GB ≈7.451 GiB; idealized INT8 weights occupy 4,000,000,000 bytes = 4 GB ≈3.725 GiB. With the same 2 GiB working allowance, totals are approximately 9.451 GiB and 5.725 GiB. The minimum usable capacities to preserve 25% reserve are approximately 12.601 GiB and 7.634 GiB respectively. B's reserve becomes 2 GiB and allowance 6 GiB; C's reserve becomes 4 GiB and allowance 12 GiB.

| Scenario / option | Required GiB | Allowance GiB | Surplus GiB | Memory gate | Budget gate |
|---|---:|---:|---:|---|---|
| W2 FP16 / B | 9.451 | 6 | −3.451 | Fail | Pass |
| W2 INT8 / B | 5.725 | 6 | 0.275 | Pass under model | Pass |
| W2 FP16 / C | 9.451 | 12 | 2.549 | Pass under model | Fail |
| W2 INT8 / C | 5.725 | 12 | 6.275 | Pass under model | Fail |
| W2 INT8 plus extra 0.5 GiB / B | 6.225 | 6 | −0.225 | Fail | Pass |

B's INT8 surplus shrinks from about 1.606 GiB in W to 0.275 GiB in W2. A further 0.5 GiB of allocation makes it fail the reserve constraint. Its cost remains unchanged, but a marginal planning pass is less robust. C still fails budget; A's GPU memory remains unknown. Host/disk conclusions stay unchanged only because the variant expressly holds those assumptions fixed. If the real workload grew, host, disk, precision support, cache and performance could change. The correct conclusion is not that any hardware has failed experimentally, but that the proposed feasibility model has become more restrictive. Reassess on a new variant if the answers were already known.

### 15.6 Feedback on independent reasoning questions

1. Capacity and active time alone cannot establish whether arithmetic operations, stalls or a queue dominate. Compare matched stage durations, data rates, CPU/device telemetry, exact software and useful throughput. A GPU can be active without executing at peak efficiency; do not treat busy time as percentage of theoretical FLOP/s.
2. Each device has its own allocation space and may need replicated state. Supported partitioning, placement, communication and software are required for multi-device use. The sum of physical memory is not automatically a single allocation pool.
3. Logical CPU visibility and quota/entitlement describe different scopes. Two CPU equivalents may permit time sharing among multiple visible logical CPUs; they do not imply exactly two dedicated physical cores or a known throughput. Verify effective limits and workload behavior.
4. Vendor nominal memory and effective usable memory are different. A power ceiling and duration do not establish actual average whole-system draw; the energy estimate requires an appropriate draw, usage hours and tariff. Preserve the unit and field definitions.
5. Add or revise runtime allocations in the model, reevaluate fit and reserve, verify supported backend and quality, and defer actual deployment until evidence supports it. An idealized one-byte representation is not proof of one-byte total memory per parameter.
6. A required data boundary is a hard condition. An apparently cheap remote alternative cannot override it; use an approved configuration or defer until authorization and compatibility are established.

## 16. Common errors, targeted remediation and mastery verification

| Error | Why it matters | Focused remediation / fresh evidence |
|---|---|---|
| Dividing decimal bytes by 10^9 and calling the result GiB | Mixes units; can change fit decisions | Revisit Module 02 and recalculate a fresh parameter count using both units |
| Calculating reserve as 20% of model memory | Different inequality from required fraction of capacity | Draw the capacity bar and derive `M_req ≤ C(1−r)` on new values |
| Ignoring the 2 GiB working allowance | Underestimates occupancy | Reconstruct weight/working breakdown and calculate a new margin |
| Treating an integrated GPU as additional independent RAM | Double-counts shared resources | Revisit Modules 05, 09 and 16; diagram actual memory ownership and unknowns |
| Equating disk space with loading rate | Capacity and performance are different | Revisit Module 06; calculate a fresh read-time example using a stated payload rate |
| Treating Mbit/s as MB/s | Eightfold unit error | Revisit Module 13; convert new size/rate and show all units |
| Ranking CPU speed by logical processor count | Ignores topology, quotas, IPC, memory and workload | Revisit Modules 04 and 15; compare two hypothetical resource scopes |
| Treating peak TOPS/TFLOP/s as measured throughput | Precision, operation convention and real system overhead differ | Revisit Modules 16–17; compare only same-definition peaks and specify actual evidence needed |
| Assuming compatible GPU means compatible model execution | Driver, runtime, backend and operators may differ | Review Modules 16 and 18; complete a fresh layered checklist |
| Treating INT8 capacity fit as accuracy/speed proof | Representation, metadata, kernels and quality differ | Explain supported representation versus actual allocation and quality checks |
| Assuming training is just inference with larger inputs | Gradients, optimizer states and retained activations can change demand | Review Section 9 with a fresh conceptual accounting example |
| Selecting option C solely on memory | Violates a hard cost constraint | Recalculate the option matrix and identify feasible/unknown alternatives |
| Treating budget alerts as universal spend caps | May leave billable usage or delayed alerts | Revisit Module 15; produce a paper-only lifecycle and cost-control plan |
| Using maximum GPU wattage as average whole-system power | Misstates energy and infrastructure constraints | Calculate a new energy estimate with explicitly assumed average draw and tariff |
| Fabricating actual benchmark, price or compatibility results | Invalidates evidence and acceptance | Stop, correct the provenance, retain limitations and submit fresh independent evidence under review |
| Repeating the original answer as mastery | Does not establish transfer to a new problem | Complete an unseen parameter/reserve/overhead variant and defend the conclusion |

### 16.1 Completion checklist

- [ ] P3-01: Original W requirements, all A/B/C inputs, evidence types and boundaries preserved.
- [ ] P3-02: Exact unit conversions, both precision cases, reserve and surplus calculations, shared-memory unknowns explained.
- [ ] P3-03: Host/disk requirements and all capacity comparisons complete; performance distinctions explained.
- [ ] P3-04: Network payload time and sensitivity independently calculated, with limitations.
- [ ] P3-05: Architecture, CPU/GPU computational capacity, memory bandwidth, data movement, bottleneck candidates, power and cooling analysis complete.
- [ ] P3-06: Comparable specification interpretation and layered compatibility checklist; exact variant and provenance for actual specifications; actual unknowns retained.
- [ ] P3-07: Local option/budget comparison, original remote cost estimate, operating costs and lifecycle assumptions documented.
- [ ] P3-08: Training/inference resource categories, quantization caveats and non-additive device memory explained.
- [ ] P3-09: Conditional recommendation, alternatives, unknowns and future approved validation plan; no purchase or unsupported performance claims.
- [ ] P3-10: Fresh changed-assumption calculation, complete report, evidence register and independent defense.
- [ ] Safety, privacy, authorization and evidence integrity satisfied; optional activity windows closed and cleanup documented where applicable.
- [ ] Score, criterion minima, all required artifacts and non-numerical acceptance gates verified under the applicable rubric.
- [ ] Independent reviewer and applicable curriculum policy confirmed, or status explicitly provisional.

Do not check an item solely because you read the example or because an author verified a calculation. Record a dated result and linked evidence. If a check fails, classify the specific gap (conceptual, arithmetic, procedural, compatibility-evidence, safety or independent reasoning), identify the relevant prerequisite, revisit it, solve a new task and obtain a new review. Keep earlier attempts and do not lower thresholds to force a pass. A missing GPU, unavailable manufacturer page or absence of paid cloud access is not a reason to buy resources; complete the permitted analytical route and preserve any unresolved real-world verification. A missing mandatory project artifact or independent reasoning result remains a gap regardless of hardware availability.

## 17. Capstone integration and Stage 1 handoff

Project 3 completes the third independent capstone investigation's design scope. It does not certify completion merely by being read. Integrate the three separately identifiable accepted project outputs and review evidence into [10 — capstone evidence portfolio and technical review](../10-capstone-evidence-portfolio-and-technical-review.md). Complete the [11 — final knowledge assessment](../11-stage-0-final-knowledge-assessment.md) and [12 — final practical assessment](../12-stage-0-practical-assessment.md) using fresh reviewer-selected assessment variants and actual execution evidence where those assessments require it. Use [13 — Stage 1 entry criteria and remediation plan](../13-stage-1-entry-criteria-and-remediation-plan.md) to determine readiness and remediate outstanding criteria. The common rubric's discrete full/half/zero scoring applies to each capstone project; distinguish it from the knowledge and practical assessment scoring frameworks.

The immediate downstream curriculum is Stage 1 `02-Linux_Fundamentals/`. This foundational capacity planning project is preparation for later programming and AI systems work, not a substitute for the Linux stage and not proof of production AI infrastructure design. No independent training, deployment, GPU kernel engineering, distributed systems optimization or purchase is required. Verify the original Stage 0 and Stage 1 policy documents before claiming official readiness. If earlier project execution, evidence, final assessment or safety gates are pending, the stage remains unconfirmed. Carry forward a sanitized record of demonstrated strengths, remaining gaps, approved Linux environment and unresolved limitations, not confidential hardware data.

**Completion principle:** capacity fit is necessary for the stipulated resource model, but it is not sufficient for compatibility, accuracy, measured performance or operational feasibility. A justified decision to defer an implementation can demonstrate stronger engineering reasoning than an unsupported recommendation to acquire hardware.
