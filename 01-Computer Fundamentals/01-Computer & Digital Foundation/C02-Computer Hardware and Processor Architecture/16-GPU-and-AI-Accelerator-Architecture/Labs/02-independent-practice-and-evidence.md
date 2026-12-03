# Module 16 — Independent laboratory: GPU capability analysis and evidence

## 1. Purpose, admission and learning outcomes

| Curriculum level | Placement |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| File | `Labs/02-independent-practice-and-evidence.md` |
| Phase | Independent formative practical laboratory |
| Suggested duration | 75–120 minutes, excluding additional remediation |
| Incremental expenditure | ₹0 |

This laboratory is the second practical stage after the orientation and guided laboratory. You are now responsible for the analysis: identify the evidence, choose the calculation, check the assumptions, interpret the result and explain what you cannot establish. The objective is not to operate the fastest GPU, but to produce a defensible engineering record that another person could reproduce.

Read [the laboratory orientation](README.md) and complete the [guided laboratory](01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md), including its exit check, before beginning. Use the [learning journal](../learning-notes.md) to record gaps and progress. The theoretical lessons 01–16 are your preparation. Applicable parent-stage rules govern your workspace and permissions. If they are unavailable, keep the activity on paper or use an explicitly authorized alternative; do not assume missing rules are permission to access a device.

By the end you should independently be able to:

- Distinguish exact accelerator variants, local memory, aggregate memory, available memory and comparable bandwidth metrics.
- Draw the CPU–GPU execution and memory architecture, with appropriate vendor terminology and a separate runtime stack.
- Calculate workload memory, timing, batch throughput, logical launch geometry, numerical payload and hypothetical infrastructure cost from new assumptions.
- Explain why a planning fit is conditional, and reject a capacity- or authorization-limited plan without running it.
- Investigate missing driver information and other diagnostic symptoms through safe observations and competing hypotheses.
- Preserve your original attempt, corrections, source provenance, evidence classes, unknowns and limitations.
- Defend your decision without copying the guided solutions or claiming measured performance.

### 1.1 How to work independently

Use paper, a calculator or an existing trusted plain-text editor. No code, GPU allocation, paid service or formal calculus is necessary. You may consult the theoretical lessons and official documentation during the investigation, but record which references and assistance you used. Try the recall and calculations without notes first. The answer key is deliberately separated at the end of this file; do not read it until your first attempt is saved. Some Markdown viewers render the whole document at once, so stop at the explicit answer-key boundary.

If you cannot start a task, write what you know, what you need, and the step at which you became uncertain. Do not replace a blank attempt with a copied answer and call it independent. After reviewing, retain the original, append a correction and complete an equivalent fresh task without the solution. An assisted attempt is valid study evidence when honestly recorded, but independent capability must still be demonstrated.

| Activity | Suggested minutes |
|---|---:|
| Preflight and route selection | 5–10 |
| New capability comparison and source checks | 15–25 |
| Fresh architecture drawings | 10–15 |
| Independent numerical tasks | 20–30 |
| Diagnostic reasoning and decision | 10–15 |
| Evidence review, correction and exit check | 15–25 |
| Total | 75–120 |

These are planning intervals, not speed-based passing criteria. Take additional time when necessary. The final project has a separate brief and acceptance contract; this formative laboratory is not that project.

## 2. Safety, route selection and evidence boundaries

### 2.1 Choose an authorized route

**Path B — default (hardware-free):** compare the supplied H100 SXM and H100 NVL product variants, or a different precise product comparison supported by public manufacturer documentation. Complete the common X/Y/Z synthetic dataset below regardless of the comparison choice. A calculator and the supplied fixtures are sufficient for the arithmetic. No live GPU measurement is required. If public documents are inaccessible, complete the synthetic work, preserve the supplied specification fields and mark personal source verification pending. Do not fabricate a second source to meet the exit requirements.

**Path A — optional (authorized existing hardware):** choose a different existing device report from the guided attempt, or a new precise comparison of an existing authorized device and a published configuration. Reuse only the approved read-only methods in the guided lab. An existing sanitized report is sufficient; no new tool invocation is necessary. The report must be genuinely new relative to the guided worksheet and its origin must be clear. If a report was supplied by someone else, distinguish its reported values from your own direct observations. If ownership, permissions, tool availability or safety is uncertain, stop that route and use Path B. Complete the same independent synthetic calculations.

An inventory may identify a GPU, driver or memory field but does not establish a supported end-to-end compute path. If an optional tool is already installed and explicitly authorized, follow its documented read-only options and retain minimal relevant fields. On Windows use the existing approved device inventory interface; on Linux use the already approved vendor or PCI inventory procedure; on macOS use available system information. Do not assume the same utilities, device architectures or GPU compute backends are supported across platforms. If no tool is available, do not install one. An existing authorized remote session may only be used within its original permissions; do not initiate one for this lab.

```text
Guided exit checks satisfied?
  no -> remediate the guided lab before independent work
  yes
   |
Authorized existing device/report with new evidence?
  yes -> optional Path A, minimal read-only evidence
  no  -> Path B, supplied/public specifications
   |                    |
   +--------------------+
             |
     New independent analysis
             |
     Common synthetic tasks (X/Y/Z)
             |
     Save first attempt -> check -> correct -> fresh reattempt
             |
     Evidence and safety checks satisfied?
      no -> REMEDIATE or BLOCKED with reason
      yes -> record PASS and read project orientation
```

### 2.2 Mandatory preflight record

Complete this in your private notes before the comparison. Keep paper notes if a safe digital workspace has not been established.

| Field | My record |
|---|---|
| Date and route A/B | |
| Guided exit evidence ID | |
| New comparison identity and why different | |
| Authorized workspace / owner permission (if applicable) | |
| Approved tools / existing records only | |
| Additional expenditure limit | ₹0 |
| Planned activities and stop conditions | |
| Sensitive information excluded | |
| Route switch and reason, if applicable | |

Stop if a tool requires administrator/root permissions, an installation, a system change, a new paid resource, unauthorized access, or if warnings/crashes/overheating appear. Do not reset a GPU, adjust clocks or power limits, change BIOS/firmware, alter security controls, stop other processes, run a workload for evidence, intentionally exhaust memory, run a benchmark, provision cloud compute, start a paid trial or purchase hardware. An estimated fit never grants permission to execute. If you encounter an unsafe condition, stop and notify the responsible owner through an approved channel. Do not attempt corrective system changes yourself.

Keep only your own sanitized information. Exclude serial numbers, UUIDs, usernames, hostnames, IP addresses, credentials, unrelated process information and private paths. Do not upload raw logs or screenshots from managed systems. Retain the necessary model and version strings only where disclosure is allowed. Source links to public documentation may be recorded privately; never expose private or signed URLs or credentials. Use synthetic workload data throughout.

### 2.3 Evidence classes and units

| Class | Meaning | What is not justified |
|---|---|---|
| SPEC | Published hardware specification, tied to an exact configuration | A live measured result or universally available capacity |
| EST | Derived estimate from stated assumptions and evidence | An observed execution time or guaranteed result |
| SIM | Synthetic teaching data and arithmetic using invented inputs | Observation of a physical device or actual expense |
| OBS | Actual authorized direct observation, with time and scope | Unsupported extrapolation to another device or environment |
| UNKNOWN | Evidence missing or insufficient | Invented values, zero by default or automatic incompatibility |

Use SPEC for applicable manufacturer figures; use EST for ratios derived from those figures. Every input and computed result in the common fictional dataset is SIM, even when the quantity is described as an assumed achieved rate or batch duration. If combining evidence of different classes, identify the inputs individually and classify the resulting estimate honestly. Public benchmark results, if encountered, are published measurements under another party's conditions, not your OBS. Documentation of software requirements is supporting evidence for a conditional compatibility assessment, not proof of installed compatibility. An absent report is UNKNOWN, not proof that a driver is absent.

For this worksheet, 1 GB = 10^9 bytes, 1 TB = 10^12 bytes, 1 GiB = 2^30 bytes and 1 MiB = 2^20 bytes. Therefore 1 GiB = 1,024 MiB, 1 TB/s = 1,000 GB/s in decimal notation, and 1 second = 1,000 milliseconds. Preserve a manufacturer's original labels even if marketed capacity is not a verified byte count. Do not convert such a label into exact usable memory without confirming its meaning. The B in a parameter count means one billion values, not bytes. Use FLOP for an operation count and FLOP/s for a rate. The total memory of a multi-GPU configuration is not a single allocatable local pool.

## 3. Independent capability comparison and architecture tasks

### 3.1 Comparison fixture C1 — Two H100 variants

This is a supplied product-table extract for learning; it is not a buying recommendation or a benchmark. The nominal figures refer to each listed GPU unless the row explicitly identifies a pair. Preserve the source labels, especially GB rather than an assumed exact GiB conversion. The configurations are discrete data-center GPUs, not local devices you have personally inspected.

| Field | H100 SXM | H100 NVL | Class / scope |
|---|---|---|---|
| Vendor / architecture | NVIDIA / Hopper | NVIDIA / Hopper | SPEC |
| Form factor | SXM | PCIe, dual-slot air-cooled | SPEC |
| Advertised GPU memory | 80 GB | 94 GB | SPEC, individual GPU |
| Memory technology | HBM3 | HBM3 | SPEC |
| Published local memory bandwidth | 3.35 TB/s | 3.9 TB/s | SPEC, product table per GPU |
| Ordinary FP32 peak | 67 TFLOP/s | 60 TFLOP/s | SPEC, not matrix-specific |
| BF16 Tensor Core peak | 1,979 TFLOP/s | 1,671 TFLOP/s | SPEC, with sparsity |
| Power label | Up to 700 W, configurable TDP | 350–400 W, configurable TDP | SPEC, not measured power |
| Advertised interconnect figure | NVLink 900 GB/s | NVLink 600 GB/s | SPEC, not a one-way application payload rate |
| Advertised paired NVL memory | Not applicable to this paired NVL description | 188 GB across two GPUs | SPEC, aggregate |
| Actual available device memory | UNKNOWN | UNKNOWN | No live allocation evidence |
| Installed driver / runtime / framework | UNKNOWN | UNKNOWN | No actual environment specified |
| Measured model latency / throughput | UNKNOWN | UNKNOWN | No benchmark performed |

Do not confuse the H100 NVL with a generic PCIe H100 80 GB configuration or other H100 variants. The NVL pair consists of two GPU boards, not one 188 GB local VRAM bank. Interconnect access and workload partitioning depend on supported platform and software mechanisms. Similarly, a nominal 80 GB memory label on SXM does not guarantee a single 80 GB allocation. Peak FP32, sparse BF16 matrix throughput and memory bandwidth are different metrics; compare only equivalent scopes, formats and sparsity conditions.

**Task C1:** Create a fresh capability table (do not simply submit this supplied table). Recheck the exact model and at least two specification fields against official documentation. Identify which numbers apply to an individual GPU and which to a pair. Calculate the ratio of advertised per-GPU memory and the ratio of published local memory bandwidth using the product-table figures. Express what those ratios mean and identify at least three facts they cannot establish. Explain why comparing the paired NVL 188 GB directly with the SXM 80 GB as if both were individual GPU capacity would be misleading. If another authorized comparison is selected, still explain this paired-memory distinction and use the common synthetic tasks.

### 3.2 Independent source reconciliation (C2)

Consult at least two actual primary documents: for example, an official manufacturer product table and a manufacturer architecture or technical document. A driver/runtime compatibility guide or official programming model documentation can be another primary source. Use official public documentation already available to you or accessible without payment or account creation. A primary source may corroborate its own product claims; that is not an independent third-party benchmark. Verify exact variants, units, precision and measurement scope, not just similar product names.

One important comparison trap is that different published descriptions of H100 NVL local memory bandwidth can show different figures (3.9 TB/s in the product table and 3.35 TB/s in another technical description). Treat the latter as a separate published claim with its own context. Do not average them or infer a reason for the difference without evidence. Preserve both in the private provenance register, check the exact variant, version, revision date, scope and wording; use 3.9 TB/s only for the designated product-table arithmetic in this exercise. If the discrepancy is not resolvable from the documents you access, state it explicitly and do not use it as a definitive cross-device ranking. If a product table changes, record the actual current row separately from the supplied exercise fixture. Do not silently update the exercise's original assumptions. The arithmetic from the fictional dataset does not depend on resolving this discrepancy.

| Source record field | My entry for document 1 | My entry for document 2 |
|---|---|---|
| Private source ID and actual title | | |
| Official publisher and public link | | |
| Actual access date; version/date if given | | |
| Exact model / configuration / field | | |
| Value, unit, direction or precision qualifier | | |
| Agreement, discrepancy or inapplicability | | |
| What the source does not establish | | |

Add more rows or source records as needed, including an architecture source for each vendor-specific term used in your drawings. The above template belongs in your own private work. Do not claim to have consulted a document merely because a fixture or another learner contains its numbers. When unable to access a second primary source, mark the source-check requirement pending; lack of a GPU alone does not block Path B.

### 3.3 New architecture drawings (D01–D04)

Draw the following from memory on paper, then check against the theoretical lessons and the vendor architecture documentation. Use a new drawing rather than tracing the guided lab. The frame below deliberately omits component labels and arrows so you supply the explanation yourself.

```text
D01 — host/device sketch to complete
+----------------------+          +----------------------+
| Host                 |          | Accelerator          |
| [component?]         |          | [component?]         |
| [memory?]            |          | [memory?]            |
+----------------------+          +----------------------+
       Identify command path, input/output data paths and link.

D02 — execution/memory sketch to complete
[logical launch?] -> [logical groups?] -> [physical resources?]
                         Add memory scopes and matrix resources.

D03 — software stack to complete
[application?] -> [ ... ] -> [ ... ] -> [hardware?]
             Place OS/driver boundary and build-time tools.

D04 — paired topology inset to complete
[host or fabric?] -> [GPU 0 + memory?]   [GPU 1 + memory?]
                    Label supported peer path and separate pools.
```

For D01, distinguish CPU orchestration, RAM, storage/input, discrete device compute, local VRAM and PCIe transfers in both directions. Include an integrated-GPU alternative with shared system memory, noting that common physical memory does not eliminate all access or synchronization costs. Explain latency versus throughput and a reason the CPU can be more appropriate for small or serial work.

For D02, show grid, blocks and threads, warp/wavefront grouping, scheduling onto SMs or CUs, arithmetic and specialized matrix units. Include registers, block-scoped shared storage/LDS, caches and device global memory. Label scope, not a mandatory serial memory access order. If using AMD terminology, distinguish LDS and wavefront, and do not apply one fixed group width to all architectures. Explain SIMD versus SIMT at a conceptual level. Distinguish a logical thread from a physical lane and explain why independent blocks cannot depend on an arbitrary execution order.

For D03, show application, framework, compute libraries, runtime/API, user-mode and OS/kernel driver services, hardware/firmware. Identify compiler/toolkit as a development facility distinct from runtime requirements. Name the CUDA or ROCm/HIP ecosystem appropriate to the selected product, or leave unsupported information UNKNOWN. Do not imply all calls use exactly the same path. For D04, draw the H100 NVL pair or another explicitly identified configuration, show separate per-device local memory, PCIe and any supported peer link. Explain replication versus explicit partitioning, and label inter-node networking as a different boundary if relevant. Show why a fast interconnect does not automatically merge local allocations. Explain one situation in which a TPU/NPU could be a candidate, subject to operator, precision, memory and software compatibility.

| Diagram | My evidence ID | Boundary / arrows explained | Vendor term verified | Limitation / correction |
|---|---|---|---|---|
| D01, including integrated alternative | | | | |
| D02, execution and memory | | | | |
| D03, software stack | | | | |
| D04, topology inset | | | | |

Each drawing is a conceptual model; do not claim it is a chip floorplan or measured dataflow. Attach the diagram or retain it in your private notes with its evidence ID and a short verbal explanation.

## 4. Independent quantitative investigation — common dataset

### 4.1 Supplied fixture Z1 (all SIM)

A hypothetical team must decide whether Workload Z is a reasonable candidate for one of two fictional GPUs. The devices are unrelated to the named H100 products in section 3. All quantities in the following tables are invented inputs; none describes a measured device, application or supplier quotation. The planning limits are already stated as budgets for the proposed workload, so do not subtract the difference from physical capacity a second time. The separate workload margin is included within that budget.

| Device property | Device X | Device Y |
|---|---:|---:|
| Total physical memory in the model | 12 GiB | 16 GiB |
| Declared planning limit for this workload | 9 GiB | 12 GiB |
| Assumed effective local memory bandwidth | 200 GB/s | 320 GB/s |
| Actual SKU, architecture and runtime | UNKNOWN | UNKNOWN |
| Actual free memory and measured throughput | UNKNOWN | UNKNOWN |

| Workload Z component | Size |
|---|---:|
| Model weights | 6 GiB |
| Temporary workspace | 2 GiB |
| Cache | 1 GiB |
| Planning margin | 1 GiB |
| Total local-memory traffic for a separate timing exercise | 6.4 GB (decimal) |

Assume the weights, workspace and cache are simultaneously required in this simplified ledger. The planning margin is a reservation of headroom, not an already occupied live allocation. For the memory traffic exercise, assume the 6.4 GB is the total traffic counted at the same local memory boundary as the stated rate, with no additional latency or overhead. Do not assume this is H2D transfer traffic, a training step or an end-to-end inference request. The decimal traffic quantity is intentionally separate from the binary capacity ledger.

| Independent batch-timing fixture B1 | Workload P | Workload Q |
|---|---:|---:|
| Completed items in one full batch | 4 | 8 |
| Batch service duration | 20 ms | 32 ms |

P and Q are different hypothetical workloads; they are not identified with X and Y and no evidence establishes equivalent task quality, item complexity or arrival patterns. Compute the illustrative service rate for each separately under the assumption of sequential, continuously available full batches with no additional overhead. Do not infer that one workload or device is better.

| Hypothetical cost fixture K1 | Input |
|---|---:|
| Rate per device-hour | ₹80 |
| Total allocated device-hours | 1.5 |
| Other charges | ₹30 |
| Contingency reserve | 10% of subtotal |
| Authorized incremental laboratory expenditure | ₹0 |

Allocated device-hours are already summed across devices, so do not multiply by a device count again. The cost fixture is a paper estimate; it is not a cloud quote, reservation or bill. Contingency is a planning allowance rather than a known expense.

### 4.2 Core tasks — first attempt required

Use the relevant earlier lesson if you are unable to recall a formula, and mark that assistance. For each calculation record the raw inputs, formula, intermediate result, unit, conclusion and assumptions. Round only the displayed result when necessary; retain sufficient precision for decisions. Do not open section 8 yet.

**Q01 — Memory admission (L02, L05, L15–L16).** Compute the live memory demand, total planning requirement, and remaining headroom (or shortfall) on X and Y. Classify each route as rejected, conditional planning fit, or unverified. Explain why physical capacity alone is not the correct planning denominator. Convert the total requirement to MiB. Identify the effect of a temporary extra 2.5 GiB live allocation if it overlaps the supplied allocations and the margin must remain intact. Do not propose executing any allocation.

**Q02 — Local memory timing (L06–L07).** Compute the ideal transfer time for 6.4 GB at each assumed effective local rate in seconds and milliseconds. Calculate the ratio of the two rates and compare it with the inverse ratio of the corresponding times. Verify one result by reversing the equation to recover the traffic. Explain why neither a peak data-sheet number nor a synthetic effective rate is an observed end-to-end latency. Name two factors that could make a real application slower.

**Q03 — Batch service rates (L01, L15).** Compute the item throughput for workload P and workload Q. Keep milliseconds and seconds consistent. Calculate the numerical ratio of the two service rates, and state whether it supports a same-workload speedup conclusion. Explain why dividing batch service time by batch size does not automatically establish individual request latency. What additional observations and quality controls would be needed before changing a real service's batch size?

**Q04 — Infrastructure budget (L13–L15).** Calculate the compute charge, subtotal, contingency allowance and total planned cost. State the device-hour unit and the basis for the contingency. Decide whether paid execution is authorized. Explain why an efficient device can still lead to higher total costs if reserved for longer or underutilized. Do not consult paid pricing tools, start a trial or provision any resource.

**Q05 — Launch geometry (L03–L04, L12).** Map 257 data elements to 64 logical threads per block under a one-dimensional, one-thread-per-element mapping. Compute the minimum block count, launched positions, valid positions, out-of-range positions and last valid global index. For the last block, identify the block index and valid local thread indices. Calculate the global index of its local thread 1 and determine whether a data access is valid. Draw the number of blocks your calculation requires, showing the valid and out-of-range portions, and explain why the logical positions do not establish physical GPU utilization or occupancy. If the exercise were changed into a block-local reduction, explain why a bounds check alone would not justify skipping a required block barrier.

**Q06 — Numerical payload (L08–L10, L15).** A separate hypothetical model contains 3 billion parameters, each stored exactly once. Compute the FP32 and BF16 weight payloads in bytes and decimal GB. Convert both to GiB, calculate absolute and percentage savings, and explain why neither amount determines training memory or complete inference demand. Explain the difference between BF16 and FP16 numerical range and spacing without assuming that either always preserves model quality. Do not substitute these values into Z1; it is a distinct exercise.

### 4.3 Integrating earlier concepts — short extension tasks

These tasks exercise the remaining conceptual connections needed for the practical handoff. They use independent inputs rather than answers from the guided worksheet.

**Q07 — Matrix and specialization (L08–L10).** On paper, multiply A = [[2, −1, 3], [0, 4, 1]] by B = [[1, 2], [3, 0], [−2, 5]]. Show the row-by-column arithmetic for each output. Identify M, K and N, count scalar products and textbook additions (start with the first product), and state the conventional 2MKN floating-point work estimate for a dense matmul of that shape. Explain why a specialized matrix instruction may cover many arithmetic contributions, and why supported format and software matter. The integer-valued operands are synthetic mathematical examples; the operation count describes a conventional floating-point workload, not executed instructions.

**Q08 — Host-link overhead and energy (L06–L07, L13–L15).** For a separate synthetic discrete GPU task, assume input traffic 180 MB, output traffic 60 MB, achieved one-direction payload rate 12 GB/s for each direction, dispatch 3 ms and computation 8 ms, with no overlap. Calculate the sequential end-to-end time. If a revised implementation can reuse the input already resident on the device and all other durations remain unchanged, calculate the new time and speedup. Explain the assumptions required before omitting a transfer. Separately assume a whole-system average power of 450 W over a 40-minute interval; estimate energy in kWh. Do not interpret this synthetic power as a device TDP or a measured consumption figure.

**Q09 — Resource profile and partitioning (L14–L15).** A fictional training ledger has 3 GiB weights, 3 GiB gradients, 6 GiB optimizer arrays, 2 GiB retained activations/temporary workspace and 1 GiB margin. A separate inference ledger for the same hypothetical weight payload has 3 GiB weights, 1.5 GiB cache/workspace and 1 GiB margin. Compare the planning requirements with a 10 GiB single-device limit. Explain the distinct purposes of gradients, optimizer arrays and inference state. For a separate two-GPU example, two devices each have 6 GiB available planning budget. A hypothetical explicitly supported equal weight partition divides 9 GiB of weights across the pair, with 1 GiB other requirements per device (including margin). Compare the single-device full-weight allocation and the per-device partitioned plan. State why neither aggregate capacity nor a partitioning calculation proves execution support. Explain which design would need communication and what remains UNKNOWN.

### 4.4 Blank calculation register

Complete the register in your private notes. Use a separate scratch section for full arithmetic; the table is only an index. Record the unrounded result and units before comparing with any answer.

| Task ID | Fixture / evidence class | Formula and intermediate steps ID | First result and units | Decision or interpretation | Verification / correction ID |
|---|---|---|---|---|---|
| Q01 | Z1 / SIM | | | | |
| Q02 | Z1 / SIM | | | | |
| Q03 | B1 / SIM | | | | |
| Q04 | K1 / SIM | | | | |
| Q05 | Synthetic / SIM | | | | |
| Q06 | Synthetic / SIM | | | | |
| Q07 | Synthetic / SIM | | | | |
| Q08 | Synthetic / SIM | | | | |
| Q09 | Synthetic / SIM | | | | |

Do not fill the table by transcribing the answer key. At minimum, independently verify one capacity arithmetic result and one timing or throughput result using an inverse operation or another valid method. Compare calculations against the original fixture, not a modified one. For a memory ledger, a useful check is to sum the components in a different order and then verify that demand plus headroom equals the stated limit (allow a negative headroom when the plan exceeds the limit).

## 5. Independent diagnostic reasoning and engineering decision

### 5.1 Required case I1 — Missing driver report

A colleague supplies a sanitized OS inventory summary showing an accelerator name. There is no driver version field, no toolkit/runtime information and no framework build information. The team asks, "Can we start a GPU job now?" This is a SIM case; it is not a real incident or observation.

Write a safe response in your own words. Distinguish device visibility from the actual installed driver, runtime/library requirements, framework backend and process access. Identify at least two plausible explanations for the missing information without concluding that the driver is absent. Propose a minimal authorized read-only observation or an existing approved inventory record, including what field you would look for. If unavailable, explain how to mark UNKNOWN and switch to Path B. Identify what public compatibility document you would compare with an exact configuration if one became available. Do not install a driver, run a model or launch a test kernel. State the admission decision and what would be necessary before a later authorized execution.

Use a compatibility record with the following independent rows rather than guessing a combined verdict from a product name.

| Required condition | Available evidence ID | SUPPORTED / UNSUPPORTED / UNKNOWN | Missing field / next safe check |
|---|---|---|---|
| Exact GPU variant and architecture | | | |
| OS / release and applicable platform | | | |
| Driver and firmware (where required) | | | |
| Runtime and required libraries | | | |
| Framework build, backend and device target | | | |
| Process visibility, device assignment and permission | | | |
| Workload precision / operators / resources | | | |

A supported public row does not establish that the row describes the installed environment. If any necessary condition is known unsupported, reject that route. If necessary information remains unknown, leave compatibility pending. If all documented conditions agree, record a documented candidate, not a tested or production-ready environment.

### 5.2 Additional case I2 — Low activity and memory pressure

The following unrelated synthetic telemetry is from a fictional 10 GiB device. Each row is a complete one-second reporting window. GPU activity and input-wait fraction are independently defined metrics over the indicated interval; they need not sum to 100%. Occupied memory is sampled once at the end of each window. Completed items count useful outputs during the window; no quality measurement is supplied.

| Window | GPU activity | Input-wait fraction | Occupied memory | Completed items |
|---|---:|---:|---:|---:|
| 0–1 s | 20% | 60% | 8.5 GiB | 3 |
| 1–2 s | 80% | 10% | 9.0 GiB | 9 |
| 2–3 s | 10% | 75% | 9.0 GiB | 0 |

Compute the equal-duration mean activity, mean input-wait fraction, maximum sampled memory occupancy in GiB and percent, and item throughput over the complete interval. At the final snapshot a proposed new 1.5 GiB allocation would be required without release or reclaim. Calculate nominal free memory and the shortfall. Reject an infeasible allocation without execution. Give two plausible explanations for the performance pattern, at least one competing explanation for high occupied memory, and safe evidence that could distinguish them. Explain why the maximum sampled memory is not necessarily the true peak, why high memory use is not proof of a leak, and why utilization is not occupancy or FLOP/s. Do not claim these are actual GPU measurements.

### 5.3 Hypothesis record and conditional decision memo

Use the following pattern for both cases. Keep observed or supplied facts separate from interpretations. Rank hypotheses by relevance to the evidence, not by how familiar they sound.

| Case / symptom | Evidence class and source | Hypothesis | Safe discriminating evidence | Status / uncertainty |
|---|---|---|---|---|
| I1 | SIM | | | |
| I1 | SIM | | | |
| I2 | SIM | | | |
| I2 | SIM | | | |

Then write a short decision memo (roughly 150–250 words, suggested rather than mandatory) for the fictional team. Include the exact comparison configuration, planning admission results for Z1, the boundaries of the timing and cost estimates, whether installed compatibility is established, and the evidence necessary for a later decision. Explain trade-offs between memory headroom, precision and quality, local bandwidth and host-link costs, CPU/GPU or specialized accelerator alternatives, and power or infrastructure costs. Identify at least one condition that could reverse the recommendation, such as a changed cache requirement or unsupported operator. A conditional candidate is not a purchasing, deployment or execution recommendation. Do not present X/Y as actual products or assume the two batch timings characterize those devices.

## 6. Preserve evidence, validate the first attempt and correct errors

### 6.1 Evidence register

Before reading solutions, save the first attempt in your authorized private workspace or on paper. Record the date and assign local evidence IDs. Keep the original unchanged; append corrections in a new section or on a new page. The labels below are suggestions for your own notes, not additional curriculum paths or required new files.

| Record | Minimum required content | My evidence ID / status |
|---|---|---|
| E01 Preflight | Date, route, permission, zero spend, stop conditions and guided exit | |
| E02 Capability table | New comparison, exact variant, scope, original labels and unknowns | |
| E03 Source provenance | At least two primary documents, verified rows, actual access dates, discrepancies | |
| E04 Drawings | Fresh D01–D03 and D04 inset, explanations, applicable vendor term evidence | |
| E05 First attempt | Q01–Q09, calculations, formula choices, units, assumptions and answers before key | |
| E06 Diagnosis | I1, I2, compatibility record, competing hypotheses, safe checks | |
| E07 Decision | Conditional memo, limitations, safety admission and trade-offs | |
| E08 Review | Inverse checks, source comparison, corrections, fresh reattempts and assistance | |
| E09 Exit | Independent defense, privacy review, unresolved facts and status | |

Record each quantity with evidence class, scope, units, date or fixture identifier. For actual authorized observations, include the observation time/window, tool or approved record identity, metric definition and relevant version only if established. For supplied reports from another party, note their origin and do not label them your own direct OBS; preserve the source's observation status separately. Keep a SPEC row and an OBS row separate if they differ. Record observed discrepancies rather than rewriting either original number. If you could not inspect hardware, explicitly write “no live GPU measurement performed.” If you used Path A only for inventory, still distinguish inventory observations from unperformed live performance measurements.

### 6.2 First-attempt checkpoint (complete before section 8)

- [ ] I saved the independent capability comparison, diagrams and source records, or identified source verification that remains pending.
- [ ] I saved my first answers or clearly marked unanswered questions for Q01–Q09.
- [ ] I retained both diagnostic responses, the compatibility table and the decision memo.
- [ ] I recorded all assistance received, including formula or answer hints.
- [ ] I separated SPEC, EST, SIM, OBS and UNKNOWN and identified units.
- [ ] I confirmed that no prohibited activity was performed and no paid resources were created; any incident or unexpected cost is documented honestly.

If any first-attempt work is missing, complete it or record the gap before looking at the key. Preserve the record even if it is wrong. Do not mark PASS based on reading the solutions.

### 6.3 Corrections and reproducibility

After checking section 8, mark each task correct, partially correct, incorrect, unanswered or source-check pending. Explain any mistake in your own words: wrong unit, wrong formula, wrong scope, assumption not supported, unsafe action or arithmetic error. Recalculate from the raw input. Retain the original result, corrected result, rationale and a fresh equivalent reattempt. For a source discrepancy, retain both actual records with dates, scope and any unresolved difference. If you made no errors, explicitly record that and show the independent cross-checks; do not fabricate mistakes to populate the table.

| Task / evidence ID | Original attempt / error | Root cause | Corrected result and reasoning | New equivalent input / result ID | Status |
|---|---|---|---|---|---|
| | | | | | |

To demonstrate a new equivalent attempt, ask a mentor or study partner to choose new positive input values for the same mathematical structure, or use paper slips to select new values before solving. For example, choose another integer element count and block size, another nonzero effective bandwidth and traffic amount, or another memory ledger with a declared limit. Set the assumptions and record the inputs before solving; independently verify by inverse arithmetic or exhaustive indexing on paper. Do not change inputs until you obtain a desired result. If the gap concerns a source or compatibility claim, find a different exact documented row, explain its applicability and retain the new comparison. If the gap concerns an unsafe action, repeat the decision using a different hypothetical capacity or visibility problem without executing it.

### 6.4 Limitations and redaction record

| Fact to verify | Established evidence or UNKNOWN | Why it matters / next authorized evidence |
|---|---|---|
| Actual available GPU memory at workload start and peak | | |
| Exact installed driver/runtime/framework compatibility | | |
| Supported precision, operator and device assignment | | |
| Measured same-workload latency, throughput and output quality | | |
| Actual energy consumption and infrastructure cost | | |
| Real-world partitioning or communication behavior | | |
| Unresolved specification differences | | |

Before retaining or sharing any record, check for real credentials, identifiers, private URLs, unrelated device/process data or personal information. Redact the minimal copy before sharing it in an authorized setting. Never invent values to replace removed fields. If a field cannot be retained safely, record UNKNOWN or “withheld for privacy” with a reason. End any optional observation normally. No teardown is expected because this activity provisions nothing. Delete only your own unnecessary temporary copies when permitted; never perform system cleanup, reset devices, purge allocator caches, remove drivers or stop processes.

## 7. Exit criteria, independent defense and project handoff

Complete this section after checking and correcting your first attempt. It is a formative completion check, not the formal project rubric or final module examination.

### 7.1 Independent defense

Explain the following without reading the solved worksheet. A study partner or mentor can select the prompts; if studying alone, speak the explanation aloud or write it from memory, then compare against the required reasoning. Keep your answer and evidence ID. Use a fresh equivalent capacity, bandwidth or indexing example selected before solving, not a repeated memorized numerical answer.

| Check | Required demonstration | My record |
|---|---|---|
| New source comparison | Identify exact variants, distinguish 94 GB per NVL GPU from the paired 188 GB, and explain an unresolved specification difference | |
| Architectural boundaries | Explain fresh D01–D03 and D04, and why physical memory pools and logical execution groups differ | |
| Quantitative reasoning | Reproduce the core calculations, explain units and independently cross-check at least two results; demonstrate a fresh equivalent calculation without notes | |
| Diagnostic reasoning | Explain why missing driver information is UNKNOWN, not proof of absence; justify safe next evidence and reject the infeasible plan | |
| Decision and limitations | Explain why a conditional memory fit, assumed bandwidth, two different batch workloads and hypothetical cost do not establish actual performance, compatibility or spending permission | |
| Safety and evidence integrity | Distinguish SPEC/EST/SIM/OBS/UNKNOWN and demonstrate zero-spend and privacy compliance | |

If you find a gap, use targeted remediation rather than restarting the entire module.

| Gap | Review and fresh attempt |
|---|---|
| Product variant or memory pool confused | Lessons 02, 05, 14; redraw D01/D04 with a new explicitly scoped capacity |
| Incorrect unit, rate or time | Lessons 06–07; use fresh traffic/rate and reverse the calculation |
| Matrix shape, operation count or format misunderstood | Lessons 08–10; solve a different small product and new parameter payload |
| Grid or synchronization error | Lessons 03–05, 12; enumerate a fresh non-multiple element count on paper |
| Accelerator or runtime assumptions unsupported | Lessons 09, 11, 13; identify a different exact support row and its limitations |
| Partitioning or resource ledger incorrect | Lessons 14–15; construct a new memory plan with explicit margins |
| Unjustified diagnosis or safety violation | Lesson 16 and laboratory README; rework a fresh synthetic incident, without device changes |
| Missing provenance or incorrect evidence class | Learning journal sections 3 and 7; correct and verify a new source record |

### 7.2 Acceptance check

Record PASS only when all applicable checks are satisfied: the new comparison and required primary-source provenance are complete, all drawings and tasks are independently demonstrated, incorrect or assisted answers have been corrected and followed by equivalent independent reattempts, the diagnostic cases preserve uncertainty, the memo rejects infeasible and unauthorized execution, and the evidence is reproducible and sanitized. A disclosed unresolved difference between otherwise verified specification records is not itself a failure if the comparison is properly qualified and the learner does not claim a definitive unsupported value. Failure to perform required source checks is different and remains pending. Path B does not require hardware observations, live benchmark results, paid resources or actual model execution.

| Status | Meaning |
|---|---|
| NOT STARTED | No independent attempt yet |
| IN PROGRESS | Investigation, calculation or checking underway |
| REMEDIATE | Incorrect, assisted without independent follow-up, or incomplete reasoning/output |
| BLOCKED | A required prerequisite, safe learning condition or mandatory source check remains unavailable |
| PASS | All applicable independent outputs and checks demonstrated with safety and integrity issues resolved |

Safety and evidence vetoes override the status: unauthorized access, harmful configuration changes, exposure of sensitive identifiers or credentials, undisclosed spending, fabricated data or sources, presenting specifications or simulated estimates as observed measurements, unsupported compatibility claims, or executing a workload after rejection. Stop and record the actual issue; obtain appropriate review and remediation before PASS. Do not attempt unauthorized repairs. No additional percentage-based lab gate is imposed.

### 7.3 Final journal entry and next learning file

| Field | My record |
|---|---|
| Date / route / route changes | |
| Guided lab exit reference | |
| New comparison / fixture IDs | |
| Original independent attempt IDs | |
| At least two primary-source records and scope | |
| Drawing and calculation evidence | |
| Incident and decision memo evidence | |
| Errors, corrections and independent reattempts | |
| Assistance received | |
| Remaining UNKNOWN fields / source discrepancies | |
| Live observation and performance-measurement status | |
| Privacy / safety / zero-spend review | |
| Independent lab status | |
| Next action | |

Transfer the evidence IDs and remaining gaps to the independent-lab row in [learning-notes.md](../learning-notes.md). This is a learner action, not a change automatically made by this instructional file. Preserve the guided and independent work separately.

After passing both laboratories, read [Projects/README.md](../Projects/README.md), then `../Projects/project-acceptance-criteria.md` before beginning the assessed project. If those files have not yet been developed, retain the lab evidence and wait for the project instructions. The project must use new scenario assumptions and independent reasoning; do not submit this solved laboratory as a project. The module's proposed gates are unchanged: independent project ≥80/100 overall and at least half of each criterion's points rounded up; formative practice ≥26/32; weighted mastery ≥80% overall and at least 70% of each component with an independently accepted project and all safety/evidence vetoes resolved. Conceptual explanation is weighted 30%, numerical reasoning 25%, project 35% and safety/evidence review 10%. Applicable parent-stage rules still govern progression. Reading this lab or completing its answer key does not certify production competency.

---

## 8. Answer key and verification guide — open only after saving the first attempt

**STOP:** If you have not recorded your independent answers, return to sections 3–6 now. This key is for feedback and correction, not submission. A matching numerical result alone does not demonstrate valid assumptions, unit discipline or independent understanding. The supplied tasks and key are all instructional; no actual device test was conducted.

### C1 and C2 — Capability comparison

Using the product-table labels, 94 / 80 = 1.175. The advertised per-GPU NVL memory figure is 17.5% greater than the corresponding SXM label. Local peak bandwidth ratio = 3.9 / 3.35 = 78 / 67 ≈ 1.16418 (about 16.42% greater according to those specific table entries). Both derived ratios are EST, not OBS. The compared capacity labels do not establish actual available bytes, allocatable memory, supported operators, numerical quality, installed compatibility, power consumption or real application performance. A different official technical description reports 3.35 TB/s for NVL; a learner who encounters it should preserve the separate claim and its exact context, not alter the arithmetic fixture. If unresolved, explicitly qualify the bandwidth ratio as conditional on the chosen table, not a definitive hardware comparison.

Two NVL GPUs at 94 GB each give 188 GB of advertised aggregate capacity (EST arithmetic corroborating the SPEC pair label). The two local pools remain distinct. A 188/80 ratio mixes a paired configuration with an individual GPU; it is not a per-device capacity ratio and cannot establish that a 188 GB single allocation is feasible. Peer access or distributed memory mechanisms may permit explicitly supported multi-device access or allocation strategies; they do not turn the advertised aggregate into one automatically available local VRAM pool.

For C2, an acceptable answer contains actual primary-source access records, precise field scopes, any discrepancies and a reason for their treatment. No fixed answer substitutes for the learner's own consulted sources. If choosing another comparison, verify its own figures and preserve the same device/scope discipline. Do not assume source verification of these supplied values proves the learner accessed the documents.

### D01–D04 — Drawing reference and explanation checklist

Your drawing can differ visually if the relationships and boundaries are correct. Compare the following conceptual examples only after recording your own. They are not literal chip layouts.

```text
D01 — discrete device
 Host CPU ------ commands via runtime/driver/PCIe ----> GPU execution
    |                                                       |
 Storage/input -> host RAM <---- H2D / D2H via PCIe ----> local VRAM
                         H2D: host RAM to device
                         D2H: device to host RAM

 Integrated alternative:
    CPU -------- system fabric/controller -------- integrated GPU
                      |                            |
                      +---- shared system RAM -----+
               (allocation, cache and sync rules still apply)
```

The discrete CPU orchestrates work and may perform preprocessing. Host-device movement has its own bandwidth and overhead; local VRAM traffic is a different boundary. A CPU can be a better candidate for small or serial tasks when offload overhead outweighs parallel computation benefits. An integrated GPU can share physical system RAM without eliminating synchronization or memory contention.

```text
D02 — logical versus physical execution and memory
 Logical grid -> blocks -> threads (grouped for execution)
                    |
              device scheduling
                    v
  +---------------------- SM / CU ----------------------+
  | scheduler / issue resources -> arithmetic pipelines |
  |                         \----> matrix units*        |
  | per-thread registers; block-scoped shared / LDS     |
  | local caches (architecture dependent)                |
  +-----------------------------------------------------+
           chip-level cache(s) / memory controllers
                             |
                        global memory
  *where supported; not every thread or operator uses them
```

A grid is a logical collection of blocks, not a physical chip. A block's threads execute on a corresponding SM or CU in ordinary CUDA/HIP models, with finite resident capacity. Warp is NVIDIA terminology and also appears in HIP; wavefront is the common AMD ISA term. Width and scheduling behavior depend on architecture. SIMD concerns lanes operating on multiple data elements per instruction; SIMT exposes logical threads and their state while groups of threads share instruction execution resources. Registers are thread-private in the programming model, shared memory/LDS supports block-local cooperation, and global memory has wider visibility subject to access and ordering rules. Caches and storage paths need not form the serial sequence implied by a simple diagram. For the chosen vendor, use its official terms; no specific architecture was supplied for X or Y.

```text
D03 — software stack
  Application / model
           |
  Framework and compute libraries
           |
  Runtime / compute API
           |
  User-mode driver services
           |
  OS / kernel-mode driver services
           |
  Device hardware and firmware

  Compiler/toolkit --> built device/application code
  (separate development dependency, not a mandatory runtime hop)
```

The stack provides a useful dependency model. Actual execution may bypass a library or use different runtime and driver entry points. CUDA and ROCm/HIP are distinct ecosystems. Installed framework build, device target, supported OS, driver and runtime dependencies must be checked in context. An inventory tool does not prove these conditions.

```text
D04 — illustrative NVL pair, separate memory scopes
                  Host / PCIe connectivity
                     /               \
                 GPU 0               GPU 1
             [94 GB local] <---> [94 GB local]
                      supported NVLink path
     Aggregate label 188 GB; not a single local allocation pool
```

Replication places a copy of selected data/model on each device, while partitioning explicitly divides the data or work with necessary coordination. Exact supported communication and synchronization must be checked; inter-node networking is a separate system boundary. A TPU may be a candidate for a supported matrix-heavy workload with an appropriate compilation path, and an NPU may be a candidate for supported on-device inference with energy or privacy constraints. Neither label alone guarantees operator support, accuracy, memory fit or performance.

### Q01 — Memory admission

Live demand = 6 + 2 + 1 = 9 GiB. The planning requirement includes the separate 1 GiB margin: 9 + 1 = 10 GiB = 10 × 1,024 = 10,240 MiB. Do not call 10 GiB a live allocation; the 1 GiB is reserved headroom.

| Device | Planning limit | Requirement | Headroom = limit − requirement | Decision |
|---|---:|---:|---:|---|
| X | 9 GiB | 10 GiB | −1 GiB | Reject |
| Y | 12 GiB | 10 GiB | +2 GiB | Conditional planning fit |

X's 12 GiB total and Y's 16 GiB total are physical capacities in this model, not the budgets authorized for Workload Z. The planning limits already incorporate the outer capacity restriction; do not subtract it again. If the additional 2.5 GiB temporary allocation overlaps the original components, live demand becomes 11.5 GiB and planning demand 12.5 GiB. X has a 3.5 GiB shortfall; Y has a 0.5 GiB shortfall. Both revised plans are rejected. This illustrates how a temporary peak can reverse a conditional fit. Real allocator behavior, process limits and compatibility are still unknown; neither a live OOM nor a successful allocation was observed.

Check: 10 − 1 = 9 GiB for X and 10 + 2 = 12 GiB for Y. The result and all inputs are SIM.

### Q02 — Local-memory time

With time in seconds = traffic in GB / bandwidth in GB/s:

- X: 6.4 / 200 = 0.032 s = 32 ms.
- Y: 6.4 / 320 = 0.020 s = 20 ms.
- Rate ratio Y/X = 320/200 = 1.6; time ratio X/Y = 32/20 = 1.6 under the same-traffic model.
- Inverse check: 320 GB/s × 0.020 s = 6.4 GB.

These ideal times at assumed effective local rates are SIM. They are not independently measured bandwidths or application latencies. A real application may incur data preparation, dispatch, host-link movement, other kernels, imperfect locality, different physical traffic, synchronization or queueing. If an estimate uses a real published peak instead, it is an optimistic bandwidth-only EST under its assumptions, not a benchmark.

### Q03 — Batch service rate

Convert each batch time to seconds before dividing. P: 4/0.020 = 200 items/s. Q: 8/0.032 = 250 items/s. The numerical ratio is 250/200 = 1.25 (25% greater rate in the supplied examples). P and Q are different workloads. This ratio does not establish a same-workload speedup, a device comparison or a quality-equivalent service improvement.

A batch duration divided by its item count gives amortized service time per item under the stated throughput model (5 ms and 4 ms respectively); it is not necessarily individual elapsed request latency. Requests may wait for a batch and share the batch's execution interval, plus preprocessing, scheduling and postprocessing. A real comparison would hold model, data distribution, precision, quality target, hardware/software, arrival pattern and measurement boundaries constant as appropriate; it would collect sustained throughput, latency distributions, memory peaks and accepted-result quality. The two supplied rates are SIM and not linked to X or Y.

### Q04 — Cost and authorization

Compute charge = 1.5 device-hours × ₹80/device-hour = ₹120. Subtotal = ₹120 + ₹30 = ₹150. Contingency = 0.10 × ₹150 = ₹15. Total = ₹120 + ₹30 + ₹15 = ₹165. Contingency is 10% of the subtotal, not 10% of compute alone. Device-hours are already aggregated; no further multiplication by device count is justified.

The cost is SIM and not a quotation, reservation, bill or incurred expense. The ₹0 additional-spend limit prohibits paid execution. Even a high-performance GPU can have a high cost per accepted result if reserved for long periods, idle, poorly batched, repeatedly failing or generating unacceptable outputs. Actual energy, host/network/storage charges, pricing and billing units are unknown. Do not create a resource to validate this estimate.

### Q05 — Logical geometry

Required blocks = ceil(257/64) = 5 because 4 × 64 = 256 does not cover the last item. Launched logical positions = 5 × 64 = 320; valid = 257; out-of-range = 63. The valid global index interval is 0–256, so the last valid index is 256. Last block index is 4; only its local thread 0 maps to valid data. For local thread 1, i = 4 × 64 + 1 = 257, which is not a valid index for 257 elements. Use a bounds check i < 257 before data access.

```text
Block 0 | 64 valid         | global 0–63
Block 1 | 64 valid         | global 64–127
Block 2 | 64 valid         | global 128–191
Block 3 | 64 valid         | global 192–255
Block 4 | 1 valid + 63 out | global 256–319
```

Logical valid-position fraction = 257/320 × 100 = 80.3125%; not a utilization, occupancy or achieved throughput metric. Physical scheduling and resource residency are not specified. For a block-local reduction, out-of-range data positions can contribute a neutral value without an invalid read, then participate in any required barrier. A block barrier is scoped to its required participants and does not establish grid-wide synchronization; do not return early in a way that violates required barrier participation. This is SIM, not executed kernel code.

### Q06 — Model payload

3 billion parameters = 3,000,000,000 values. FP32 uses 4 bytes/value, BF16 uses 2 bytes/value in this storage model.

| Format | Bytes | Decimal GB | Binary GiB (approximate) |
|---|---:|---:|---:|
| FP32 | 12,000,000,000 | 12 | 11.1759 |
| BF16 | 6,000,000,000 | 6 | 5.5879 |

Savings = 6,000,000,000 bytes = 6 GB ≈ 5.5879 GiB = 50% of the FP32 payload. These are SIM estimates for weights alone, not a full allocation ledger. Training may retain gradients, optimizer arrays, activations and other copies; inference can require cache, temporary workspace, metadata and runtime allocations. BF16 uses more exponent bits than FP16 (8 versus 5) and fewer fraction bits (7 versus 10), giving broader normal exponent range and coarser significand spacing at the same normal exponent. Precision changes require numerical and task-quality validation plus hardware/software support. Neither representation is universally preferable.

### Q07 — Matrix multiplication

A has shape 2×3; B has shape 3×2; C has shape 2×2. M=2, K=3, N=2.

- C[0,0] = 2×1 + (−1)×3 + 3×(−2) = 2 − 3 − 6 = −7.
- C[0,1] = 2×2 + (−1)×0 + 3×5 = 4 + 0 + 15 = 19.
- C[1,0] = 0×1 + 4×3 + 1×(−2) = 0 + 12 − 2 = 10.
- C[1,1] = 0×2 + 4×0 + 1×5 = 5.

Result C = [[−7, 19], [10, 5]]. Classical dense evaluation counts MKN=12 products (including products by zero), MN(K−1)=8 textbook additions, and 20 total textbook arithmetic operations. Under the conventional dense MAC workload count, 2MKN=24 nominal FLOPs. A from-zero accumulator uses 12 MAC updates, potentially with fused arithmetic, but neither that count nor the nominal FLOPs is a physical instruction count. Specialized matrix resources can compute many contributions cooperatively if the formats, shapes and software path are eligible. Input reuse can also matter. No real GPU operation was performed.

### Q08 — Host transfer and energy

180 MB = 0.180 GB and 60 MB = 0.060 GB. With the stated 12 GB/s directional payload rate, H2D time = 0.180/12 s = 15 ms; D2H time = 0.060/12 s = 5 ms. Sequential total = 15 + 5 + 3 + 8 = 31 ms. If a valid device-resident input eliminates the entire 15 ms copy and all other durations remain unchanged, new time = 16 ms; speedup = 31/16 = 1.9375×. This assumes the input is current, accessible, correctly synchronized, and already resident before the timed interval, with no new memory pressure or preparation overhead. Moving the transfer outside a timing boundary does not eliminate its cost across a larger lifecycle. Host-link bandwidth is not the same as local-memory bandwidth.

For the separate energy fixture, 450 W = 0.45 kW and 40 minutes = 2/3 hour. Energy = 0.45 × 2/3 = 0.30 kWh. This is SIM whole-system energy at assumed constant average power, not a measured GPU-only value. A rated TDP is not a measured average power. No actual expenditure or energy measurement is established.

### Q09 — Resource profile and partitioning

Training planning requirement = 3 + 3 + 6 + 2 + 1 = 15 GiB (14 GiB live demand plus 1 GiB margin). Against 10 GiB the shortfall is 5 GiB: reject. Inference planning requirement = 3 + 1.5 + 1 = 5.5 GiB (4.5 GiB live plus margin); remaining headroom = 4.5 GiB: conditional fit. Gradients describe sensitivities used for updates; optimizer state supports the update rule; activations can be retained or recomputed during training. Ordinary inference does not update the model via a backward pass but may maintain request-specific caches and temporary workspace. The ledger is not a universal training/inference ratio.

Two 6 GiB device planning budgets total 12 GiB, but the 9 GiB full-weight payload alone exceeds either individual budget. If the full weight and 1 GiB other requirement must reside on one device, demand is 10 GiB, a 4 GiB shortfall. With the stated supported equal partition, 9/2 = 4.5 GiB weights per device and 4.5 + 1 = 5.5 GiB total per device; each has 0.5 GiB headroom. The partitioned plan is a conditional fit. A replicated full model would not fit under the stated budget. Partitioned computation can require exchanges of intermediate values or other coordination; replicated training can also require collective gradient communication. Actual compatibility, data movement, temporary peaks, latency, numerical quality and communication overhead are unknown. Do not infer a real partition strategy from the calculation alone.

### I1 — Missing driver report

A defensible response distinguishes an omitted field from an absent driver. The report may have been generated by an OS inventory interface that does not expose the version, the field may have been filtered out, or the necessary management utility might be unavailable. None is proven. Exact device variant may also be unknown if only a generic name appears. Keep driver, runtime, framework and process-level access UNKNOWN until independently established. With permission, inspect the existing approved inventory or vendor management interface for the relevant driver version and device name. If using an existing NVIDIA SMI interface, distinguish its driver/Kernel Mode Driver version from the reported CUDA support or CUDA User Mode Driver version; the latter is not proof of an installed development toolkit. For AMD, use only the documented read-only fields available for the installed tool and OS. Do not add tool installation or a test workload. Compare an exact GPU, OS, driver and software-release combination with the vendor's relevant compatibility documentation and framework support conditions. If no safe evidence is available, stop live inspection and use Path B. The execution route remains unverified and is not authorized in this lab.

### I2 — Telemetry and memory pressure

All inputs are SIM. Equal-duration mean GPU activity = (20+80+10)/3 = 36.6667% approximately; mean input-wait fraction = (60+10+75)/3 = 48.3333% approximately. Maximum sampled memory = 9.0 GiB / 10 GiB = 90%. Total completed items = 3+9+0=12; interval rate = 12/3 = 4 items/s. The final nominal free memory is 10−9=1 GiB, so a further 1.5 GiB with no release/reclaim would exceed that amount by 0.5 GiB (512 MiB). Reject the proposed allocation without testing it.

The pattern of higher input wait with lower activity is consistent with input starvation, but variable demand, CPU preprocessing, queueing, transfer waits or an ordering dependency could also explain the pattern. Existing time-aligned queue depths, input completion counts and timing records could help distinguish these hypotheses. Memory occupancy may include resident weights, temporary state, framework-reserved storage, or unrelated permitted use; these are hypotheses, not established allocations. Compare existing scoped allocator and device records with appropriate permission, but do not inspect unrelated private processes or reset the allocator. A single sample can miss temporary memory peaks; high occupancy of memory capacity is not a memory leak diagnosis. Activity indicates a defined engine condition over an interval; it does not quantify execution-group occupancy or achieved arithmetic throughput. Accepted-result quality remains unknown. Do not infer performance efficiency from the activity percentages alone.

### Decision memo — review dimensions rather than a copyable submission

A defensible memo explains the comparison's precise scope, records the two sources and any discrepancy, rejects X for Workload Z while identifying Y as a conditional planning candidate, and rejects the revised temporary-peak scenario on both. It qualifies the bandwidth-only timing, separates the two batch workloads, treats ₹165 as hypothetical and denies paid execution. It states that no actual device or framework is identified for X/Y, preserves unknown compatibility and performance, and proposes only future authorized checks. The learner should discuss alternative precision or workload placement with quality, resource and support caveats rather than declare a universal winner. The selected candidate can change when memory peaks, operator support, cost or quality constraints change. The memo must be your own synthesis, not a transcription of this feedback.

**End of laboratory:** complete the corrections and independent defense in sections 6–7 before recording a status. The next scheduled learning file is `../Projects/README.md`.
