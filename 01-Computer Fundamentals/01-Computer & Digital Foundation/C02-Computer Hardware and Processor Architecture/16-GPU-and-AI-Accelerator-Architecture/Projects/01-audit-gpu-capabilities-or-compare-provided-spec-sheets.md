# Module 16 — Assessed practical project: Audit GPU capabilities or compare provided specification sheets

## 1. Project charter and admission

**Curriculum placement:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C02-Computer Hardware and Processor Architecture/` → `16-GPU-and-AI-Accelerator-Architecture/` → `Projects/`.

**Role:** Hardware capability analyst for a small engineering team. The team plans to prototype a local or cloud-based AI workload, but must understand the accelerator choices before it approves spending. Your job is to deliver an evidence-backed, conditional engineering decision, not to procure hardware, create a cloud account, deploy a model or administer a production GPU.

**Output:** A compact technical report in Markdown, approximately 5–8 page equivalents as a planning guide, together with reproducible calculation notes and sanitized evidence. Actual completeness matters more than page count. Keep long worksheets in an appendix or the authorized private workspace. The report is your own work, not this project brief.

**Required preparation:** Read [project orientation](README.md) and the [project acceptance contract](project-acceptance-criteria.md), complete the applicable theoretical checks and both laboratory exit requirements, and retain the evidence in [learning-notes.md](../learning-notes.md). Review any unresolved prerequisite with the appropriate mentor before attempting the project. The project criteria and gates are those in the acceptance contract; this brief does not introduce a different passing score. Record any applicable parent-stage governance when available.

### 1.1 What this project demonstrates

By independently completing this project you should be able to:

- Explain why CPU, GPU and specialized accelerator architectures suit different classes of work; connect logical execution to physical resources, memory and software layers.
- Compare exact devices, preserve original units, identify compatible and non-comparable specification fields, and distinguish capability from performance.
- Calculate matrix work, weight payloads, memory ledgers, data-transfer estimates, batch rates, device-hours and hypothetical costs, with explicit assumptions and limitations.
- Evaluate training and inference requirements separately, including temporary peaks and per-device admission rather than relying on aggregate VRAM.
- Interpret a supplied GPU memory incident, distinguish competing hypotheses, and choose safe next evidence rather than cause a failure.
- Defend an independent decision about suitability, incompatibilities, uncertainty, quality, cost and future validation. A well-supported rejection or pending decision is a valid project outcome.

No programming, formal calculus, actual model checkpoint, paid GPU, special installation or administrator access is needed. Use paper, an ordinary calculator and an existing authorized text editor. Use existing access to public documentation to collect the required source evidence. If access to primary sources or independent review is unavailable, record the blocker and continue safe preparatory work; do not invent evidence to obtain PASS.

### 1.2 Route selection and safety contract

Path B is the default and earns the same possible credit as Path A. A learner with an integrated GPU, a CPU-only computer or no authorized GPU may complete every required analytical task without live accelerator access.

| Route | Required evidence | Optional additional evidence | Boundary |
|---|---|---|---|
| Path A | Compare at least two exact configurations, one of which may be existing hardware | Minimal existing authorized read-only inventory | No workload execution, installation or configuration changes |
| Path B | Compare at least two exact published configurations; use the supplied H100 SXM and MI300X OAM comparison when no hardware is available | None | No live GPU measurement required |

```text
Read orientation + acceptance contract + lab exit records
                           |
                   Define scope / permissions
                           |
           +---------------+---------------+
           |                               |
  A: authorized existing device      B: specification route
  minimal read-only inventory         no live device needed
           |                               |
           +---------------+---------------+
                           |
  Compare -> draw -> calculate -> diagnose -> decide
                           |
  Preserve first attempt -> independent review and defense
                           |
       PASS / REMEDIATE / BLOCKED under the contract
```

If a required device or tool becomes unavailable, stop the live route and switch to Path B. Record the original route, reason, date and which evidence remains valid. Do not equate a missing report with absent hardware. If a device is shared, managed, remote or virtualized, do not attempt to bypass assignment or access policies.

**Mandatory zero-spend admission:** Incremental authorized expenditure is ₹0. Do not provision cloud resources, register for a trial or cloud account, buy equipment, activate subscriptions, install packages, download model weights or execute a GPU workload to generate evidence. No new remote access session, elevated privileges, driver or firmware changes, BIOS changes, security-policy changes, reset, overclocking, power-limit adjustment, stress test, deliberate OOM, process termination, cache clearing, or unauthorized data inspection. A proposed future change is only an analytical option, never an instruction to perform it here. Stop if a tool is unfamiliar, a command requires privileges, the scope is uncertain, sensitive data appears or a cost could be incurred. Close only your own authorized observation tools when finished; do not alter the device state to make a report look better.

Retain only minimal relevant fields in your private report. Omit or redact usernames, hostnames, serial numbers, GPU UUIDs, network identifiers, account details, credentials, unrelated process data and proprietary information. Never paste raw system dumps into public services. If exposure occurs, stop and follow the responsible owner's approved containment procedure; retain a sanitized incident record, not the sensitive material itself.

| Preflight item (P01) | Your actual record |
|---|---|
| Date / attempt ID / route | |
| Applicable theoretical and laboratory exit evidence IDs | |
| Orientation and acceptance contract read | |
| Authorized workspace and tools | |
| Existing device permission, if applicable | |
| Workload scope and excluded activities | |
| Incremental spending limit (₹0) and admission decision | |
| Privacy controls and stop conditions | |
| Independent reviewer arrangement or blocker | |

### 1.3 Suggested work plan

The project portion of the combined 5–7 hour project/assessment phase has an indicative duration of 195–280 minutes, including orientation and contract reading. Use the remaining phase time for subsequent formative practice and mastery as specified in the module. Allow extra time for remediation. A time estimate is not a completion criterion.

| Milestone | Work | Evidence destination |
|---:|---|---|
| 1 | Define scope and objective | P01 |
| 2 | Gather capability evidence and assess scope | P02 |
| 3 | Draw architecture and explain relationships | P03 |
| 4 | Build precision worksheet and separate workload ledgers | P04, P05 |
| 5 | Analyze speed, resource cost and trade-offs | P05 |
| 6 | Diagnose the new incident and evaluate compatibility | P06, P07 |
| 7 | Write the engineering decision memo | P08 |
| 8 | Submit, obtain independent review and defend | P09 |

Complete the tasks in order; return to an earlier milestone if later evidence changes an assumption. Preserve the first attempt before review. The specification variants may be reused from the guided lab, but the assessed scenario and calculations must be fresh. Do not copy the guided worksheet or independent lab answer key as project evidence.

## 2. Milestone 1 — Define the hypothetical workload

Choose one AI prototype: for example, a text-classification service, a document categorization model, or a short-text generation service. You may choose another suitable task, but use the required 3-billion-parameter hypothetical model and common assessment fixtures in later milestones. These numbers represent a mathematical planning model, not a real checkpoint or a validated architecture. No actual customer data is used. Distinguish a generated token, a classified document and a complete request; they are not interchangeable units of throughput.

The default business scenario is a document classifier receiving short synthetic documents, producing one class label per accepted item. Its training study considers all parameters trainable, and its inference study treats the model as resident in memory. If you choose a different workload, retain the common arithmetic fixtures as a separate controlled study; define equivalent work and request state in your own scenario. You do not need to know the internal mathematics of a particular neural network to complete the project.

Define a numerical latency or throughput objective with a clear measurement boundary. For the supplied batch comparison in milestone 5, the hypothetical engineering target is at least 180 completed items per second of full-batch service throughput and an illustrative request latency no greater than 50 ms. These are assumed requirements, not measured service levels. The default quality requirement is at least 95 correct classifications out of 100 independent labeled examples in a later authorized evaluation. No such evaluation is conducted here. If you choose generation, define an appropriate separate task-quality measure without claiming classification accuracy is a text generation metric.

Describe data sensitivity, numerical representation, expected concurrency or batch size, host-side input preparation, storage/network needs, and whether training and inference are separate activities. Explain why lower precision could be considered and what must be checked before accepting it. Set the boundary of the analysis: one device or a supported partitioned configuration; identify which quantities are supplied, which are your own assumptions and which are unknown. Distinguish the hypothetical future execution environment from the actual read-only learning environment.

| Scope field | Your own decision or assumption | Reason / evidence class |
|---|---|---|
| AI task and unit of useful work | | |
| Model size (required common fixture: 3 billion parameters) | | |
| Input size / request shape or sequence assumption | | |
| Training and inference objectives | | |
| Latency or throughput target and measurement boundary | | |
| Quality threshold and acceptance unit | | |
| Batch size / concurrency / model residency | | |
| Storage, CPU, RAM, networking and thermal constraints | | |
| Data sensitivity and precision policy | | |
| Candidate execution environment and actual learning route | | |
| Known limitations / unknown evidence | | |

**Milestone output:** P01 with a defensible scope and safe admission. If your scope cannot be executed without spending or changes, explicitly reject real execution and retain the scope as a paper exercise.

## 3. Milestone 2 — Gather and compare hardware evidence

### 3.1 Supplied public specification sheets (Path B fallback)

The following compact teaching extracts identify two single-accelerator configurations. Use them as the starting point, not as a substitute for the learner's own primary-source verification. Find the official H100 product specifications, the AMD Instinct MI300X product specifications and applicable architecture documentation using the exact product names. Record actual access dates and public URLs in your private submission. Do not assume a number from a different product, variant, form factor or entire platform is comparable.

| Field | A: NVIDIA H100 SXM | B: AMD Instinct MI300X OAM |
|---|---|---|
| Architecture | Hopper | CDNA 3 |
| Physical configuration | SXM module | OAM module |
| Accelerator memory label | 80 GB | 192 GB |
| Memory technology | HBM3 | HBM3 |
| Peak local-memory bandwidth | 3.35 TB/s | 5.3 TB/s |
| General FP32 theoretical peak | 67 TFLOP/s | 163.4 TFLOP/s |
| BF16 matrix theoretical peak, sparsity-qualified | 1,979 TFLOP/s with sparsity | 2.61 PFLOP/s with structured sparsity |
| BF16 peak without the sparsity multiplier | Not separately stated in the designated H100 product table; investigate or mark UNKNOWN | 1.3 PFLOP/s, rounded published value |
| Power label | Up to 700 W configurable TDP | 750 W peak TBP |
| Compute ecosystem | CUDA | ROCm |
| Host-link interface | Platform-dependent PCIe Gen5 path | PCIe Gen5 x16 interface |
| Inter-device fabric | NVLink on supported system | Infinity Fabric links on supported platform |
| Available memory for the selected workload | UNKNOWN | UNKNOWN |
| Installed driver, runtime and framework build | UNKNOWN | UNKNOWN |
| Measured application latency, throughput and average power | UNKNOWN | UNKNOWN |

Known hardware fields are SPEC; UNKNOWN fields are not inferred from them. The labels GB and TB/s above follow the product tables. Architecture documents may use different unit labels; preserve each original record and do not assert that marketed capacities are exact allocatable byte counts. In particular, do not silently replace a GB label with GiB. A difference in a source's unit or scope is an investigation item. General FP32 and matrix FP32 are different field types, even when the published numerical values happen to match. BF16 sparse peaks are not dense peaks; integer TOPS and floating-point TFLOP/s are not interchangeable. The two power labels are not matched average power measurements or total system consumption. SXM and OAM require supported server platforms; neither is assumed to plug into an ordinary desktop slot.

Task: independently verify at least two primary documents, recording field locations and qualifiers. Extend the supplied table to include FP16, INT8, relevant matrix resources or architecture identifiers, and support limits; use UNKNOWN with a reason for unresolved fields. Compare the two devices' advertised memory and local bandwidth only under consistent declared units and comparable scopes. Calculate a conditional advertised-capacity ratio and bandwidth ratio if the source labels are comparable. Explain why neither ratio proves a real AI performance gain. If a discrepancy is found, retain both records, inspect revision, date, device identity, sparsity, direction and unit conventions, then resolve it if supported or state why it remains unresolved. If none is found, document the specific cross-check you performed, not a blanket claim of universal agreement.

### 3.2 Optional Path A — Existing authorized inventory

Select at most one minimal observation route appropriate to your already available hardware and tools. A device name or visible graphics adapter is an inventory result, not a supported AI execution test. Use [lesson 16](../16-gpu-utilization-vram-oom-and-compatibility-diagnosis.md) and the [guided laboratory](../Labs/01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md) for procedural context. Use no new installation or privileged access.

| Existing environment | Permitted observation | Limitation |
|---|---|---|
| NVIDIA on a supported existing OS | If already installed and authorized, `nvidia-smi --query-gpu=name,driver_version,memory.total,memory.used,memory.free,utilization.gpu --format=csv`; confirm installed help and field support first | The driver-reported CUDA version is not proof of a locally installed toolkit or matching framework build; values may be unavailable or have driver-specific scope |
| AMD with existing AMD SMI | Consult `amd-smi --help`; use `amd-smi list` only if documented for the installed version, then inspect supported read-only metric options if needed | Locally redact identifiers before recording. Do not use management or set/reset operations |
| Linux with existing pciutils | `lspci` only if permitted; inspect locally and extract only relevant public model information | PCI enumeration is not compute compatibility and may not reveal an exact commercial variant |
| Windows | Task Manager → Performance → GPU, or Device Manager → Display adapters | Record only relevant adapter, engine and dedicated/shared memory labels; engine usage is not achieved ML compute rate |
| macOS | Existing System Information graphics/display report, or Activity Monitor GPU History if available | Shared/system memory is not a private VRAM pool; do not infer CUDA or ROCm support |
| No usable route | Switch to Path B | No fabricated observation and no assessment penalty for lack of hardware |

If required field names are not supported, do not guess other options or collect a full raw dump. Preserve N/A only when a field is genuinely inapplicable; otherwise use UNKNOWN and the reason. Do not call framework GPU initialization or launch a kernel for this project. If an existing approved report describes the framework build or runtime, record it with provenance; otherwise leave it UNKNOWN. Record observation time, device scope and the relevant values only. Compare the local model with one separate exact published configuration. If the exact variant cannot be established, use the public-specification route for the required two-device comparison and retain the sanitized local observation separately.

### 3.3 Evidence record and comparison worksheet (P02)

Use one row per field. The private learner report requires actual source titles, field locations, access dates, relevant releases and public URLs; the unfilled template here does not contain an author research bibliography.

| ID | Configuration / field | Original value and unit | Class | Individual / aggregate / other scope | Source title, field, actual date and public URL or sanitized OBS reference | Qualifier / limitation |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

| Comparison item | Configuration A | Configuration B | Comparable? Why? |
|---|---|---|---|
| Exact model, form factor and architecture | | | |
| Integrated / discrete / dedicated or shared memory | | | |
| Advertised memory capacity and local bandwidth | | | |
| General and matrix computation rates, precision and sparsity | | | |
| Host link and optional peer communication, direction and scope | | | |
| Power label and cooling/platform requirements | | | |
| OS/driver/runtime/framework requirements | | | |
| Actual allocatable memory / observed performance | | | |
| Discrepancies / residual uncertainties | | | |

**Review questions:** What is the difference between an accelerator and the host system that houses it? Why is a single-device capacity different from aggregate capacity in a multi-accelerator server? If an operating-system report and a product page disagree, what could explain the discrepancy? What would distinguish supported numerical arithmetic from supported execution of a whole model? Answer in your own words and link each technical conclusion to evidence.

## 4. Milestone 3 — Draw and explain the architecture (P03)

Draw four related diagrams independently. You may use paper or plain-text ASCII. These are conceptual architecture drawings, not measured schedules, literal chip floorplans or exhaustive wiring diagrams. Use the minimal scaffold below to organize your own drawings; fill in the components, arrows, vendor terminology, units and explanatory captions yourself. Do not submit the scaffold unchanged.

```text
D01: [host responsibilities and buffers: ?]
                      <--- [path and direction: ?] --->
                                     [device resources and memory: ?]
      [alternative integrated/shared-memory organization: ?]

D02: [logical workload: ?] ---> [hardware scheduling: ?]
      [execution groups: ?]     [arithmetic resources and memory scopes: ?]

D03: [application: ?] -> [software dependencies: ?] -> [hardware: ?]
      [build-time vs runtime boundary: ?]

D04: [host / fabric: ?] -> [device A and pool: ?]
                         -> [device B and pool: ?]
      [optional peer path, communication scope and limitations: ?]
```

### D01 — CPU/GPU roles and memory boundaries

Label CPU orchestration, input preparation, system RAM, discrete accelerator computation, local VRAM, host-to-device (H2D) input and device-to-host (D2H) result paths. Indicate why local-memory bandwidth is a different boundary from PCIe host traffic. Show an integrated alternative in which the GPU may access shared system memory; explain contention and why system RAM cannot automatically be considered entirely available to the GPU. Trace one hypothetical input from storage through preparation to the accelerator and a returned result. If a later implementation keeps weights or intermediate data resident, explain which transfers may be avoided and which still remain. Do not imply every accelerator has a discrete PCIe path.

### D02 — Logical hierarchy and physical resources

Label kernel, grid, block, thread, warp (NVIDIA) or wavefront (AMD), SM (Streaming Multiprocessor) and CU (Compute Unit). Distinguish the logical work from hardware scheduling and resident groups. Include general arithmetic and supported matrix units (Tensor Cores or Matrix Cores), registers, shared memory/LDS, local or chip-level caches, memory controllers and global memory. Explain their logical scopes and the purpose of reuse without drawing a mandatory serial path through every storage space. Use precise vendor terms for each architecture; do not equate warp size or wavefront size for every GPU, and do not infer physical core count from the grid. Add a short explanation of how a matrix tile can reuse operands and how divergent paths or limited resources can reduce realized throughput.

### D03 — Software stack and compatibility chain

Show the application, ML framework/backend, compute libraries, API/runtime, user-mode driver, OS/kernel-mode driver, and hardware/firmware. Label the development toolkit/compiler as a build-time facility (some applications compile at runtime). Include CUDA and ROCm/HIP alternatives with examples of relevant compute libraries, such as cuBLAS and rocBLAS. A framework may supply some runtime libraries itself; toolkit, runtime and driver are not interchangeable. Explain why seeing a device does not establish framework support, and why the exact GPU, OS, driver, runtime, library, framework version/build and workload must agree under documented conditions rather than a universal version-equality rule.

### D04 — Separate memory pools and accelerator alternatives

Draw two discrete GPUs with their own local memories and a host/interconnect path. Label a possible supported P2P path, NVLink/NVSwitch or Infinity Fabric where relevant, and distinguish a single-node fabric from network communication across separate hosts. Mark unknown topology rather than invent a link. Show what changes when data parallelism replicates a model versus when a supported model partition distributes weights. Explain why aggregate memory is not a single automatic allocation pool. Label any collective as a logical operation, not a guaranteed physical route or latency.

Add a short CPU/GPU/TPU/NPU comparison beside your drawings. A TPU is a specialized ML accelerator with matrix and other processing resources; an NPU is an implementation-dependent neural accelerator, often integrated into a heterogeneous system. ASIC is a design category, not a mutually exclusive device type. Discuss operator coverage, formats, software/runtime availability, memory and transfer boundaries for your workload; do not claim universal superiority. Include at least one possible fallback with its own constraints.

| Drawing | Your evidence ID | Boundary or relationship explained | Uncertainty / correction |
|---|---|---|---|
| D01 | | | |
| D02 | | | |
| D03 | | | |
| D04 | | | |

**Milestone output:** Four legible original diagrams and short explanatory traces covering the required architecture criteria. A correct diagram is assessed for reasoning and labels, not graphic design.

## 5. Milestone 4 — Precision, matrix reasoning and workload resource ledgers (P04, P05)

### 5.1 Unit and calculation rules

Use decimal units for the common model ledgers: 1 GB = 1,000,000,000 bytes; 1 MB = 1,000,000 bytes. For the synthetic incident use binary units: 1 GiB = 1,073,741,824 bytes; 1 MiB = 1,048,576 bytes. Convert before comparing unlike quantities. One byte contains eight bits; one second contains 1,000 milliseconds. Preserve source labels rather than interpreting an advertised capacity as an exact allocatable amount. Round only the final displayed result, retain enough significant digits for review and do not round an infeasible plan into a fit. Use `estimated`, `synthetic` or `documented` explicitly in captions.

For each task write the input quantities, formula, substitutions, intermediate calculations, output unit, independent cross-check and engineering meaning. All common scenario values below are SIM, including arithmetic derived solely from them. A calculation based on a published specification and assumed traffic can be EST; keep input provenance separate. No numerical result requires running a GPU.

### Task T01 — New matrix product and arithmetic counts

Multiply these synthetic matrices by hand. They are new project operands, not the guided or independent laboratory product.

```text
A = [  2  -1 ]       B = [ 1   4  -2 ]
    [  3   0 ]           [ 3  -1   2 ]
    [ -2   5 ]
```

Interpret the integer-valued entries as exact values for the arithmetic demonstration. Identify M, K and N; derive the shape of C = AB; show the row-by-column arithmetic for every element. Use the classical dense algorithm, counting every multiplication term including those involving zero. Count MKN multiplication/MAC terms, MN(K−1) textbook additions when the first product initializes the sum, and conventional 2MKN FLOPs for a corresponding dense floating-point workload. Explain the distinction between these counts, physical instructions and actual throughput. Explain why a fused multiply-add may combine multiply and add with one rounding, and why specialized matrix units may perform many arithmetic contributions together. Include the role of supported formats, shapes, numerical quality, data reuse and sparse versus dense modes.

Independent check: recompute at least one output entry using an alternative grouping of the arithmetic; check output dimensions and count the total terms from the number of output cells. Do not use an online matrix calculator as the first attempt. An ordinary calculator is acceptable for arithmetic verification after retaining your own calculation.

### Task T02 — Required 3B-parameter weight payload

Use exactly 3,000,000,000 parameters, each stored once, with no compression, padding, metadata or other arrays in this task. Compute FP32, BF16 and INT8 payloads in bytes, decimal GB and GiB. Also explain where FP16 belongs in storage width. Compute absolute and relative savings from FP32 to BF16 and INT8. Show what is excluded from these payloads and why a quantized representation is not an exact copy of every original number. Compare numerical range and significand precision of FP16 and BF16; distinguish stored values, operands and accumulation format.

For a separate signed-INT8 affine quantization example use values -1.13, 0.37 and 17.2, scale 0.125 and zero point 0. Round to nearest, ties to even, then add the zero point and clip to -128 through 127. Reconstruct with `scale × (code − zero_point)` and compute absolute error. Identify any clipping and explain why a small storage payload does not establish task quality. This example is a simplified synthetic arithmetic mapping, not a calibrated model quantization method. Different schemes may constrain their integer ranges and scales differently. Do not use its errors to predict model accuracy.

| Format | Bytes/value | Formula / payload bytes | Decimal GB | GiB | Savings vs FP32 / caveats |
|---|---:|---|---|---|---|
| FP32 | | | | | |
| BF16 | | | | | |
| INT8 | | | | | |

### Task T03 — Separate training and inference ledgers

A common synthetic 3B model study uses the inputs below. They are selected instructional assumptions, not universal optimizer or inference memory multipliers. Treat every listed live allocation as disjoint and simultaneously required at the modeled peak unless stated otherwise. A reserve is planning headroom, not observed allocation. Use the payload derived in T02 rather than guessing a total from the model size. In this controlled study all training parameters are trainable, with FP32 weights, FP32 gradients and two FP32 optimizer-state arrays of the same parameter count. The example deliberately uses no extra master-weight copy, no compressed optimizer state and no offload; these exclusions belong to the assumptions, not general training facts. Do not infer the same live peak in a real framework.

| Component | Training assumptions | Inference assumptions |
|---|---|---|
| Weight storage | One FP32 value per parameter | One BF16 value per parameter |
| Gradients | One FP32 value per parameter | No ordinary gradient computation |
| Optimizer | Two FP32 values per parameter | No ordinary optimizer update |
| Additional parameter copies | None in this model | None in this model |
| Retained activations and temporary workspace | 8 GB combined at peak | 3 GB temporary workspace at peak |
| Request state / cache | None beyond listed training intermediates | 2 GB total at four concurrent sequences |
| Other disjoint live overhead | 2 GB | 1 GB |
| Planning margin | 4 GB | 2 GB |

Assume fixed sequence lengths and request shapes. The inference cache figure represents hypothetical request state, not necessarily a transformer KV cache. If your workload is not autoregressive, explain the appropriate state. For the controlled sensitivity exercise, only request state scales linearly with concurrency; all other figures are held constant by assumption. This is not a claim that real workspace is invariant. For an INT8 alternative use one INT8 code per parameter and 0.5 GB extra disjoint quantization metadata/conversion buffers, leaving all other inference inputs unchanged. Explain what quality and runtime support would need to be checked before this alternative becomes a candidate.

Two **fictional** single-device planning profiles are supplied for capacity analysis: P = 24 GB and Q = 64 GB, decimal. These are usable planning budgets already net of external restrictions, before the stated project margin. They are not derived from the H100 or MI300X product table and are not observations about those devices. Do not assign them to the actual accelerators. Use them to establish admission reasoning even if the published devices have larger advertised capacity. Compute separate live demands and total requirements with margins. Compare both workloads against both profiles and state headroom or shortfall. Then evaluate the following changes independently from the baseline inference ledger:

- Eight concurrent sequences rather than four, holding the other components fixed by the synthetic assumptions.
- INT8 alternative at the original concurrency, with the additional stated 0.5 GB.
- An additional 12 GB temporary allocation at the baseline inference peak, no release or reclaim before it is needed.

For each change evaluate both budgets and explain what remains unverified. Reject any infeasible plan on paper without attempting a workload. In your actual candidate comparison, keep advertised capacity separate; if no valid available-memory budget is known, write UNKNOWN and provide only an explicitly hypothetical planning calculation or a specification-based upper-capacity comparison, not a positive allocation claim.

| Ledger | Live memory (GB) | Margin (GB) | Planning requirement (GB) | P headroom / decision | Q headroom / decision |
|---|---|---|---|---|---|
| Baseline training | | | | | |
| Baseline inference | | | | | |
| Eight-sequence inference | | | | | |
| INT8 alternative | | | | | |
| Additional simultaneous buffer | | | | | |

### Task T04 — Multi-device memory and logical execution

Separately, consider two fictional GPUs each with a 10 GB planning limit, with 13 GB of model weights and 3 GB of replicated other requirements (including margin) per device. The proposed partition splits weights equally, with supported partitioning assumed for the arithmetic only. Compare a full replica on either device and the equally partitioned plan; compute the individual headroom or shortfall and total distributed demand. State why the aggregate capacity alone is insufficient, and explain the communication and compatibility evidence needed to establish actual support. If the weight distribution changes to 70%/30% while all other per-device requirements remain unchanged, repeat the individual admission check. Do not execute any of these proposals.

For a short logical indexing check, suppose a separate elementwise operation processes 769 elements with 256 logical threads per block. Using zero-based indices and one logical thread per element, determine grid size, total launched positions, out-of-range positions and the first invalid global index. Give the expression for global index and a conceptual bounds check. Explain why this fraction is not hardware utilization and why an ordinary bounds check is not a synchronization primitive. This is paper-based arithmetic, not a CUDA or HIP program.

**Milestone output:** P04 with T01–T02 and P05 with T03–T04, including explicit units, first attempts and independent cross-checks. For a cross-check reverse a unit conversion, recalculate the ledger by grouping independent categories, or recompute the per-device sum. A correct total does not by itself establish the feasibility of a real allocation.

## 6. Milestone 5 — Analyze transfer time, performance and cost (P05)

### Task T05 — Required optimistic 8 GB transfer estimate

Use 8 GB of one-direction payload traffic from host memory to a discrete device, with assumed effective one-way rates of 20 GB/s for hypothetical route R and 40 GB/s for route S. These are not advertised PCIe/NVLink peak rates, measured rates or properties assigned to the two real accelerators. Calculate the ideal payload transfer duration in seconds and milliseconds under the declared rate, compare the durations, and explain why the calculation omits fixed setup, contention, protocol behavior and other phases. Call this an optimistic estimate for the simplified stated traffic and rate, not a rigorous lower bound on real execution with changing traffic or overlap.

For a second comparison, assume 8 GB must traverse local device memory at its published theoretical bandwidth for each of the fallback GPUs, with no other traffic. Convert the published TB/s labels to decimal GB/s for this arithmetic model, calculate a theoretical traffic-time bound and compare. This is EST, not H2D time. Verify that the compared quantities are local-memory traffic on the same scope. If you selected other hardware, still complete the supplied fallback calculation as a separate reference case. Explain the difference between one-way link capacity and bidirectional aggregate rate, and between theoretical rate and achieved payload rate. As a unit exercise, convert a hypothetical 160 Gbit/s raw link into decimal GB/s; explain why raw line rate is not a guaranteed useful payload rate.

For a separate sequential host-device path assume 96 MB of return traffic at the same rate as the corresponding route, dispatch 6 ms and device computation 25 ms. No overlap, initialization or other phases are modeled. Compute the modeled total for each route. Explain how device residency might eliminate an input transfer on later requests and why overlap requires dependency, hardware and software support. State why neither the local bandwidth estimate nor the host-link arithmetic can establish tokens/s or end-to-end model latency. Reverse-check one transfer by multiplying the assumed rate by the calculated seconds.

### Task T06 — Two synthetic batch profiles

Use the following full-batch service inputs for an equal-task, equal-quality hypothetical inference service. Assume all listed items complete during the service interval, and each modeled request's queue/preprocessing/postprocessing time is a single additional duration as shown. The table is synthetic; no actual workload was run. Request latency uses the whole service interval for an item in this simplified simultaneous-start/finish model; it is not batch service time divided by the number of items.

| Profile | Completed items per batch | Full batch service time | Illustrative additional elapsed time per request | Same-quality premise |
|---|---:|---:|---:|---|
| Small | 3 | 18 ms | 12 ms | Assumed, not measured |
| Large | 9 | 36 ms | 20 ms | Assumed, not measured |

Calculate completed items per second for each profile and illustrative per-request latency. Compare with the common target of at least 180 items/s full-batch service throughput and at most 50 ms illustrative request latency. Identify which conditions each option meets, and whether any option satisfies both; do not force a selection if neither qualifies. Explain how queueing, arrival patterns, memory use, batch composition and output quality could change the decision. A full-batch service rate is not automatically sustained deployment throughput. If your workload generates text, explain which additional quantities are needed for meaningful tokens/s and time-to-first-token measurements rather than substituting items for tokens.

### Task T07 — Hypothetical resource costs and energy

The team considers two fictional reservation plans for an equivalent amount of useful work. No purchase or reservation will occur. Rates are invented for arithmetic only and are not provider quotations. Assume the same number of accepted results and comparable quality for the two routes, not measured performance. For a cost-per-result calculation assume 1,400 accepted results in each complete reservation interval. Explain why the premise must be tested before economic comparisons can support an actual deployment.

| Cost input | Plan U | Plan V |
|---|---:|---:|
| Reserved GPUs | 1 | 2 |
| Elapsed reservation time | 3.5 h | 2 h |
| Assumed INR per GPU-hour | ₹120 | ₹95 |
| Other hypothetical charges | ₹60 | ₹85 |
| Contingency on subtotal | 15% | 15% |
| Assumed full-system average power | 450 W | 750 W |

Calculate allocated GPU-hours, compute charges, subtotal, contingency, total estimated charges and hypothetical charges per 1,000 accepted results for each plan. Compute modeled energy in kWh for the full reservation interval. The assumed average power is a full-system quantity, not device TDP or TBP. Do not add a separate energy bill unless you declare its scope and avoid double-counting charges already included in rental. Explain whether shorter elapsed time necessarily reduces device-hours, cost or energy. Compare the actual additional project budget of ₹0 with each hypothetical amount and reject paid execution. No current cloud rates, free-tier signup or procurement research is needed. Retain the hypothetical amount and actual spending as separate fields.

| Calculation | Formula and intermediate work | Result and unit | Class | Assumption / caveat | Cross-check |
|---|---|---|---|---|---|
| T05 host transfer R/S | | | | | |
| T05 local memory bound | | | | | |
| T05 raw link conversion and full path | | | | | |
| T06 small/large batch | | | | | |
| T07 allocated GPU-hours and cost | | | | | |
| T07 energy and cost/accepted result | | | | | |

**Milestone output:** P05 complete. Check the time units, comparable work, scope, direction, formula and rounding. An apparently favorable price or speed estimate is not a purchase recommendation. Performance estimates are not accepted model outputs or measured speedups.

## 7. Milestone 6 — Compatibility and new incident diagnosis (P06, P07)

### 7.1 Construct a compatibility matrix

Evaluate a proposed execution route for both compared configurations. If necessary, choose a hypothetical OS and framework backend with exact release requirements for a paper-only support investigation. Do not assert an installed configuration on Path B. A documented supported combination means only that the cited release documentation supports that combination under its conditions. For NVIDIA use the applicable GPU architecture/compute capability, driver-runtime requirements and documented backward, minor-version or forward-compatibility conditions; exact version equality is not a universal rule. For AMD, check the applicable GPU target, platform, OS and driver/firmware/user-space compatibility and framework releases. Verify the particular combination, not just that the vendor publishes a toolkit. Support for a platform or package does not establish support for all devices in a family.

Separate hypothetical documented compatibility from actual local environment. On Path A, record installed values only from authorized existing information. On Path B, installed versions, actual process access and actual successful operation remain UNKNOWN. If a source is missing, choose UNKNOWN rather than unsupported. A known unsupported necessary condition rejects the specific proposed route. If none is unsupported but one is unknown, approval remains pending. If all necessary documentary conditions are supported, the route is a documented candidate, subject to capacity, numerical quality, authorization and later actual validation.

| Condition | A: proposed version or requirement | A: support / unsupported / unknown and evidence | B: proposed version or requirement | B: support / unsupported / unknown and evidence |
|---|---|---|---|---|
| Device identity and architecture target | | | | |
| Host platform / OS release and kernel if relevant | | | | |
| Device driver and firmware | | | | |
| API/runtime version | | | | |
| Required compute libraries | | | | |
| Framework version, build and backend | | | | |
| Process visibility/access, assignment and policy | | | | |
| Operator, data format, shape and workload requirements | | | | |
| Memory feasibility and remaining assumptions | | | | |
| Overall conditional route decision | | | | |

Document the applicable primary support record and actual access date for each positive support assertion. For a fallback CPU route, specify the required runtime, memory and performance/quality conditions; a CPU-only build is not a GPU path. If TPU/NPU is an alternative, operator coverage, data movement, compiler/runtime and precision support must be checked. A missing condition prevents an unconditional approval. Do not attempt to fix support by installing, upgrading, changing permissions or modifying a device here.

### 7.2 Task T08 — Required new synthetic incident

The engineering team supplies the following same-device, same-time snapshot for a **fictional** discrete GPU. There is no real incident and no attempt has been made to execute the request. All figures are SIM. Assume that the memory-total and occupied-memory categories use the same accounting scope and that nothing is released or reclaimed before the proposed request.

| Supplied incident field | Value |
|---|---|
| Device total memory | 12 GiB |
| Currently occupied memory | 10 GiB |
| Proposed additional allocation | 3 GiB |
| Existing GPU inventory | Device visible in supplied inventory record |
| Existing driver/runtime details | Not supplied |
| Framework build/backend | Not supplied |
| Application performance or actual allocation error | Not supplied |

Compute nominal free capacity, proposed combined occupancy, and the positive shortfall, all in GiB and MiB as appropriate. Verify the arithmetic by adding the shortfall to nominal free memory and comparing with the request. Independently justify the required rejection under the stated assumptions. Do not attempt the rejected allocation. The conclusion is a planning rejection, not evidence of an observed OOM exception. Distinguish allocation pressure, allocator behavior, missing compatibility information and performance. An inventory report establishes only visibility in its own scope, not GPU computation through a framework.

Give at least two plausible explanations for why memory is occupied, such as legitimate resident state, concurrent allocations, retained temporary buffers or allocator-reserved pools; explain what each would predict. Consider the missing software layers separately from capacity. Identify safe existing evidence that would help discriminate between hypotheses, for example an authorized sanitized allocation ledger, prior framework allocator counters, same-scope device report, or documented driver/backend requirements. Do not inspect unrelated processes. Explain why a single snapshot cannot establish a leak, fragmentation, thermal throttling or a failed device. If framework-allocated and reserved memory are available in some later evidence, explain their inclusion relationship for a caching allocator; do not add overlapping quantities or assume their difference is immediately reusable free VRAM.

List conditional remediation options to evaluate in a later authorized environment: reducing batch/concurrency or sequence length, narrower storage if quality permits, revising the temporary workspace, choosing a supported partition or other feasible hardware. Explain which assumptions would need to change and recalculate a hypothetical revised requirement of your own choosing. Do not clear caches, terminate processes, change configuration, reset hardware, install a different driver or actually rerun a failed allocation. State the required new evidence before reconsidering admission. A supported software stack would not remove a numerical memory shortfall; conversely a memory fit would not establish software support.

| Incident investigation field | Your reasoning / evidence ID |
|---|---|
| Supplied symptom, scope, class and known facts | |
| Free capacity, combined demand and shortfall calculations | |
| Admission decision and stop condition | |
| Competing explanation 1 and predicted evidence | |
| Competing explanation 2 and predicted evidence | |
| Compatibility unknowns and safe checks | |
| Evidence that would distinguish hypotheses | |
| Conditional remediation and revised paper-only ledger | |
| Remaining uncertainty and what would reverse decision | |

### 7.3 Diagnostic decision structure

```text
Define symptom, time window and device/process scope
                         |
         Check authorization and evidence quality
                         |
         Classify: inventory / compatibility / capacity / speed
                         |
        Calculate applicable resource admission first
                         |
      +------------------+-------------------+
      |                                      |
  Infeasible                            Conditional fit
  Reject / do not execute               Still check support, quality, risk
      |                                      |
      +------------------+-------------------+
                         |
    Competing hypotheses -> safe discriminating evidence
                         |
      Record conditional decision and residual UNKNOWNs
```

**Milestone output:** Completed P06 matrix and P07 incident report. Your proposed future checks must be within a separately authorized later workflow; no live validation is a requirement now.

## 8. Milestone 7 — Engineering decision memo (P08)

Write the memo only after the comparison, calculations and diagnostic investigation. Your audience is an engineering lead who must decide whether to authorize a subsequent investigation. A decision memo is not a purchase order, a deployment plan or a claim that a model has been successfully run. The following structure guides your reasoning without specifying a preferred accelerator.

### 8.1 Compare the candidate routes

First compare the actual documented specifications of the two selected configurations. Then use the synthetic resource studies to illustrate which constraints would govern admission. Do not conflate profiles P/Q, R/S or U/V with hardware A/B: they have different purposes and no one-to-one device mapping. If you propose a hypothetical resource budget for a specific device, explicitly label it as an assumption and justify why it does not exceed the documented nominal capacity, converting units where necessary. The true available capacity remains UNKNOWN without appropriate evidence. Do not assume that every byte of advertised capacity is allocatable.

| Decision dimension | Candidate A | Candidate B | CPU or specialized fallback |
|---|---|---|---|
| Workload structure and general/matrix arithmetic suitability | | | |
| Individual device memory and estimated demand | | | |
| Transfer paths, bandwidth and likely resource constraints | | | |
| Precision and potential quality effects | | | |
| OS, driver, runtime, library and framework support | | | |
| Latency/throughput target and evidence needed | | | |
| Power, cooling, cost and host resource uncertainty | | | |
| Required access, deployment constraints and operational risk | | | |
| Conditional decision and reason | | | |

Consider trade-offs rather than scoring peak numbers as if they were results from the same benchmark. General-purpose CPUs may be appropriate for modest, sequential, latency-sensitive or irregular work, depending on resources; GPUs can exploit parallel work and specialized matrix operations if the software and workload are eligible; TPUs/NPUs may efficiently accelerate supported neural operations but require their own toolchain, operator coverage and memory budget. An accelerator with more memory or higher bandwidth can still be a poor candidate if its required software route is unsupported. A narrower format or bigger batch may reduce resource cost or increase service rate while changing quality, latency or memory usage. Explain these relationships using your own scenario and evidence, not a universal ranking.

Use three distinct conclusions in your memo as appropriate:

- **Rejected:** at least one necessary condition is known to fail for the stated proposal. Explain the precise scope and avoid implying that every other configuration is impossible.
- **Pending verification:** no established failure is sufficient to reject the proposal but necessary evidence remains unknown. Identify what is missing.
- **Conditional candidate:** the documented conditions or declared planning assumptions support further authorized investigation. Neither successful execution nor measured performance is established.

Distinguish a technical candidate from project authorization. The present project authorizes paper-based analysis and optional minimal inventory only. Any actual deployment or paid reservation remains outside scope, even when the arithmetic is favorable.

### 8.2 Define future success without performing a benchmark

Propose a later validation plan at the level of measurement definitions, not commands or implementation steps. Your plan must identify the exact workload and input distribution, model/version and precision, device count and configuration, software releases, batch/concurrency, comparable quality criteria, measurement boundary and environmental assumptions. Explain what a representative warm-up and repeated measurement would mean, why latency distributions matter, and why matched output quality is necessary to compare accepted results. Define whether throughput is completed items, requests or tokens per unit time. For a generative workload distinguish time to first token, inter-token timing and complete request latency. Do not substitute a rate from a published peak specification.

Include the following proposed validation dimensions and specify what result could reverse your conditional decision:

| Future metric or condition | Measurement boundary / comparison rule | Acceptance target or required evidence | Reversal condition |
|---|---|---|---|
| Model/task quality | | | |
| End-to-end latency and distribution | | | |
| Sustained useful throughput | | | |
| Peak memory demand and headroom | | | |
| Host/device utilization and data supply | | | |
| Full-system average power / energy per accepted result | | | |
| Device-hours and total cost per accepted result | | | |
| Runtime support and correct operation | | | |

A future performance study requires separately authorized hardware access and benchmark methodology. None of these measurements is required or performed in this project. Preserve the distinction between a validation plan and actual evidence. Identify the data privacy, authorization and budget review that must occur before any later execution.

### 8.3 Write the final memo

Keep the main memo concise (roughly 250–400 words as a suggestion). Include the scope and target, most relevant verified facts, quantitative findings with worksheet IDs, conditional suitability or rejection, fallback route, the strongest counterargument, unresolved facts and the later validation required. Mention both cost and numerical quality. State the actual incremental spending and what was not measured. End with a precise recommendation about **investigation**, not purchase or deployment. An inconclusive outcome with defensible evidence is preferable to unsupported certainty.

## 9. Milestone 8 — Submission, evidence and independent defense (P09)

### 9.1 Evidence classification and private record

Classify evidence at the field level, not just once per document. A report may contain several evidence types. Use the established learning journal conventions.

| Evidence class | Meaning in this project |
|---|---|
| SPEC | Published hardware or software specification with exact scope and qualifiers |
| EST | Calculation using documented inputs and declared assumptions; not measured performance |
| SIM | Supplied invented scenario or calculation based solely on synthetic inputs |
| OBS | Actual authorized direct observation personally obtained and recorded by you |
| UNKNOWN | Necessary fact not established; not zero, unsupported, or an invitation to fabricate |

Published benchmark results, if mentioned, remain external results with their own methodology, not your OBS or necessarily theoretical SPEC. A projected figure using supplied synthetic traffic and a published peak is an estimate with mixed input provenance; a synthetic rate and synthetic traffic calculation remains SIM. A paper result does not become a measured allocation merely because it is numerically exact. Path B must explicitly state **No live GPU measurement performed.** Path A must identify exactly which limited observations were made and which were not. Neither route establishes that an actual model was trained, served or benchmarked.

| Evidence ID | Deliverable / task | Input class(es) | Output class | Actual date / scope / source | Limitation / decision |
|---|---|---|---|---|---|
| | | | | | |

### 9.2 Preserve independent work and corrections

Retain the first independent calculations, diagrams, source-selection decisions and reasoning in your authorized private workspace before mentor review. If you consulted assistance, record its nature and which portions you completed independently. Use the formula reference in earlier lessons during study; perform the assessed calculations yourself. A blank worksheet, copied solution or polished explanation you cannot defend is insufficient. No answer key is included in this project brief: the reviewer independently recomputes selected results from the inputs and assesses your defense.

| Attempt / task | First-attempt evidence ID and date | Assistance (if any) | Cross-check method and evidence | Error or uncertainty discovered | Correction / fresh reattempt ID |
|---|---|---|---|---|---|
| T01–T02 | | | | | |
| T03–T04 | | | | | |
| T05–T07 | | | | | |
| T08 | | | | | |
| P02–P03, P06, P08 | | | | | |

Keep original and corrected evidence distinct; if sensitive information was inadvertently included, preserve only a sanitized account of the error and follow the owner's approved response process. Recompute dependent conclusions after a correction. A changed assumption is not merely a typographical correction; explain its effect on suitability and admission.

### 9.3 Required technical report structure

Use the following unfilled outline for your report. These are sections and private learner records, not additional curriculum files. Include date, exact variant, unit conventions, scope and learning route. Include actual learner-generated primary source records in the report or private appendices as required by the acceptance contract. The outline does not supply prewritten conclusions.

```text
GPU Capability Audit — Technical Report

1. Executive summary
   [workload, constraint, conditional decision]
2. Scope, authorization, evidence class and limitations
   [P01: date, route, target, data, safety, unit conventions]
3. Device A/B capability table
   [P02: exact source rows, units, qualifiers and unknowns]
4. CPU/GPU, memory, software and topology diagrams
   [P03: D01–D04 and explanations]
5. Precision and operation-count worksheet
   [P04: T01–T02, calculation traces and caveats]
6. Training and inference capacity ledgers; workload admission
   [P05: T03–T04, per-device limits and sensitivity]
7. Transfer, throughput and hypothetical cost worksheet
   [P05: T05–T07, timing boundary, costs and energy]
8. Compatibility matrix and decision
   [P06: support conditions, evidence, alternatives; P08 memo]
9. Safe diagnostic scenario, hypotheses and next checks
   [P07: T08, rejection, conditional remediation]
10. References, reproducibility notes, residual risks and review checklist
    [learner-recorded sources, P09 original attempts, corrections, defense]
```

Every major decision must point to a supporting calculation or evidence record. Use tables where helpful and short explanations for assumptions and trade-offs. Label diagrams conceptual. Keep the main report compact; preserve intermediate arithmetic, source excerpts (within permitted use), and sanitized observation evidence separately if needed. Do not use lengthy copied documentation as a substitute for your own reasoning. The acceptance contract assesses technical completeness, not Markdown layout or diagram artistic quality.

### 9.4 Deliverable readiness register

| ID | Required learner output | Evidence reference | Ready / missing / requires correction |
|---|---|---|---|
| P01 | Scope, readiness, authorization and preflight | | |
| P02 | Capability comparison and primary-source provenance | | |
| P03 | Four original architecture drawings and explanations | | |
| P04 | Matrix, arithmetic counts, precision and quantization worksheet | | |
| P05 | Separate capacity ledgers, per-device analysis, transfer, batching, costs and energy | | |
| P06 | Hardware-software compatibility matrix | | |
| P07 | Synthetic incident and safe diagnostic investigation | | |
| P08 | Conditional engineering decision and future validation memo | | |
| P09 | First attempt, assistance, corrections, independent checks and defense | | |

Use the exact assessment contract for scoring. All nine deliverables must be complete and assessable; P09 includes independent review and defense records, which cannot be self-certified. If a reviewer is not yet available, submit the available preparation for later independent review, record the missing condition and keep acceptance BLOCKED. Do not invent a reviewer or a sign-off.

### 9.5 Independent review and defense

The independent reviewer uses [project-acceptance-criteria.md](project-acceptance-criteria.md), not the learner's self-assigned total, to award points and determine PASS / REMEDIATE / BLOCKED. The reviewer verifies two specification rows against precise product variants, recomputes a sample of numerical results from raw assumptions, examines the diagrams and support decisions, checks evidence redaction and zero-spend admission, and asks for a fresh independent capacity scenario without notes. The reviewer must choose new operands and resource quantities, not reuse a solved exercise or the incident T08. The fresh scenario must include a planning limit, weights, auxiliary allocation and reserve, with a changed assumption capable of reversing admission. A calculator may be used as permitted in the contract. The learner must independently explain the new calculation, why a decision is conditional, what would reverse it, and how success would be measured in a later authorized environment.

For preparation only, rehearse explaining the following ideas in your own words, without memorizing a prepared answer:

- Why a nominal memory capacity and a valid allocation budget differ.
- Why a model with fewer storage bytes can still require substantial runtime memory.
- Why two separate memory pools do not guarantee a single large allocation.
- Why a known incompatibility or unknown necessary condition changes a route decision.
- Why peak bandwidth, peak FLOP/s and sampled activity do not establish useful application throughput.
- Why a proposed allocation must be rejected without attempting an OOM when the stated arithmetic fails.
- Why actual cost and hypothetical cost must be kept separate and how later accepted-quality measurements would change the decision.

The reviewer records actual evidence and findings. Do not provide or memorize a defense answer key. A fresh defense that reveals misunderstanding requires targeted remediation even when the written report is polished. Preserve the original review and re-review record. If the required review cannot occur, the project is not independently accepted.

## 10. Acceptance, remediation and curriculum handoff

The following summary preserves the proposed original module thresholds; the complete contract governs the detailed point-level assessment and veto resolution.

| Criterion | Maximum points | Minimum required |
|---|---:|---:|
| C1 Identity and source provenance | 10 | 5 |
| C2 CPU/GPU execution and memory diagrams | 15 | 8 |
| C3 Precision and matrix reasoning | 15 | 8 |
| C4 Memory/bandwidth/transfer calculations | 15 | 8 |
| C5 Compatibility and accelerator trade-offs | 15 | 8 |
| C6 Training vs inference sizing and cost | 15 | 8 |
| C7 Diagnosis, safety and evidence integrity | 15 | 8 |
| Total | 100 | 80 overall, with every criterion floor met |

PASS requires preparation/authorization, all mandatory deliverables, at least 80/100 overall, every individual criterion floor, no unresolved veto, independent review and satisfactory independent defense. Unauthorized access, harmful configuration changes, exposure of real credentials/identifiers, undisclosed spending, fabricated data/sources, presenting SPEC/SIM as measured performance, claiming compatibility without sufficient evidence or executing a workload after rejection prevent acceptance irrespective of score. Follow the acceptance contract for resolution; an incident cannot be erased by improving a calculation. Missing live observations on Path B are not a veto.

### 10.1 Remediation plan

If a criterion or gate fails, preserve the original score/evidence, identify the precise gap, review the relevant lesson or lab and complete a new equivalent task independently. Submit corrected evidence and ask the independent reviewer to assess affected and dependent criteria again. Do not average attempts or declare PASS until all conditions are satisfied. If required evidence or permission remains unavailable, use BLOCKED and record the next permitted action. Do not substitute a simulated benchmark for missing live evidence or perform unsafe actions to obtain a higher score.

| Area | Suggested revision |
|---|---|
| Identity and units | Lessons 02, 05–07 and 14; compare exact source rows and redo conversions |
| Architecture | Lessons 01, 03–05, 09, 11–14; redraw the missing relationship |
| Matrix and precision | Lessons 08–10; solve a fresh product and quantization/payload task |
| Capacity and timing | Lessons 06–07, 14–16; recalculate peak, reserve, transfers and per-device limits |
| Compatibility and alternatives | Lessons 11, 13, 16; evaluate a different documented software route |
| Diagnosis and integrity | Lesson 16 and laboratory evidence rules; a fresh incident and safe decision |
| Cost and decision | Lessons 14–15; recompute device-hours and cost per accepted result under matched assumptions |

### 10.2 Project completion and learning-journal handoff

| Field | Actual learner/reviewer record |
|---|---|
| Date, attempt and report ID | |
| Learning route and any change | |
| Actual incremental expenditure and admission record | |
| P01–P09 evidence IDs | |
| Independent source/arithmetic review and defense IDs | |
| Criterion marks C1–C7 and total | |
| Criterion floors and all other gates | |
| Safety/evidence veto status and any authorized resolution | |
| Corrections and independent re-review | |
| Final project status: PASS / REMEDIATE / BLOCKED | |
| Remaining UNKNOWNs and later validation needs | |
| Next action | |

Record the actual outcome in [learning-notes.md](../learning-notes.md). A project PASS is foundational assessment evidence for later integrated capstone work, not proof of production GPU administration, hardware performance or deployed service quality. Subsequent formative practice requires at least 26/32 with safety/evidence errors remediated. The final mastery review has the separate proposed weighted gate of at least 80%, with at least 70% in each component (conceptual 30%, numerical 25%, practical project 35%, safety/evidence 10%), independently accepted project and no unresolved veto. Do not treat these as substitutes for project acceptance or claim learner mastery from the existence of this document. Actual parent-stage governance, if available, must also be applied.

**Next learning file:** [practice-questions.md](../practice-questions.md), followed by [module-review-and-mastery-check.md](../module-review-and-mastery-check.md). Proceed to formal progression only according to the module's acceptance and mastery requirements.
