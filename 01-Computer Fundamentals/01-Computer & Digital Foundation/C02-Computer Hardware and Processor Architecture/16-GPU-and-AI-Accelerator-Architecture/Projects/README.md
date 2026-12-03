# Module 16 — Project phase: Audit GPU capabilities or compare provided specification sheets

## 1. Purpose, placement and project objective

| Curriculum level | Placement |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| File | `Projects/README.md` |
| Phase | Assessed practical project orientation |
| Project title | Audit GPU capabilities or compare provided specification sheets |
| Combined project and assessment phase | 5–7 hours, adjustable |
| Required incremental spending | ₹0 |

You are acting as a hardware capability analyst for a small engineering team considering a hypothetical AI prototype. The team needs to understand whether a CPU, GPU or specialized accelerator is a reasonable candidate before anyone authorizes a deployment or purchase. Your deliverable is a compact, independently produced technical report (roughly 5–8 pages equivalent in Markdown, not a mandatory page count) supported by reproducible calculation notes and a short independent defense.

The engineering problem is not to find the largest advertised FLOP/s figure. It is to make a defensible, limited decision under constraints: does the proposed workload fit a declared resource budget, is the intended software route documented as supported, which performance claims are justified, what uncertainty remains, and what must be checked before any future execution?

The theoretical lessons established the concepts. The guided laboratory demonstrated a method. The independent laboratory tested whether you could transfer that method to a new case. This project integrates those capabilities into a coherent assessment artifact. It is not a second guided exercise, a procurement recommendation, a live deployment, a benchmark or a GPU administration certification.

This README defines project admission, scope, navigation, shared methods, deliverable expectations and handoff. Read the separate acceptance contract before starting the assessed project. The detailed task inputs, required project milestones and submission procedures belong to the project brief; detailed criterion scoring belongs to the acceptance contract. Neither is replaced by this overview.

## 2. Project sequence and readiness

### 2.1 Original project directory

```text
Projects/
├── 01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md
├── README.md
└── project-acceptance-criteria.md
```

Read the files in the following order, rather than their alphabetical order.

| Order | File | Purpose |
|---:|---|---|
| 1 | `README.md` (this file) | Define scope, routes, prerequisites, deliverables and safety boundaries |
| 2 | [Project acceptance criteria](project-acceptance-criteria.md) | Understand required evidence, scoring, vetoes and independent review before any assessed attempt |
| 3 | [GPU capability audit or specification comparison](01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md) | Complete the actual project independently, using its instructions |
| 4 | [Formative practice questions](../practice-questions.md) | Demonstrate knowledge and quantitative reasoning separately from the report |
| 5 | [Module review and mastery check](../module-review-and-mastery-check.md) | Consolidate evidence and decide readiness for subsequent study |

If a later file is not yet available, finish the current orientation and retain your evidence. Do not substitute guessed assessment instructions or begin the assessed work without the acceptance contract. Apply the parent stage's actual prerequisite and workspace rules when available; this module's roadmap-derived thresholds are proposed instructional gates, not independently established parent-stage policy.

### 2.2 Admission checklist

Before starting the project brief, confirm that:

- [ ] The module [README](../README.md) and [learning journal](../learning-notes.md) have been reviewed, with all 16 lesson checks documented and remaining relevant gaps remediated.
- [ ] The [laboratory orientation](../Labs/README.md) has been completed.
- [ ] The [guided laboratory](../Labs/01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md) has met its exit requirements.
- [ ] The [independent laboratory](../Labs/02-independent-practice-and-evidence.md) has met its exit requirements, including an independent attempt, corrections and defense.
- [ ] The project acceptance contract has been read and its requirements understood.
- [ ] The selected route, authorized workspace, tools and zero-spend boundary have been recorded.
- [ ] Any applicable safety or evidence integrity issues have been resolved and reviewed.

These are admission requirements for learning, not proof of project acceptance. The absence of a dedicated GPU does not block admission. If live inspection is unsafe, unavailable or unapproved, choose Path B. If source access needed for a mandatory comparison is unavailable, retain provisional work and mark the affected requirement pending rather than claiming that it has been verified.

### 2.3 Competency recall map

| Lessons | Required understanding | Project use |
|---|---|---|
| 01–02 | CPU latency-oriented roles, GPU throughput-oriented roles, integrated and discrete memory | Explain host/device responsibilities and memory pools |
| 03–04 | SIMD, SIMT, logical threads, blocks, SMs/CUs, warps/wavefronts | Explain how parallel work reaches physical resources |
| 05–07 | Registers, shared memory/LDS, caches, VRAM, GDDR/HBM, PCIe | Draw memory boundaries; calculate traffic and transfer time |
| 08–10 | Matrix shape, MACs, FLOPs, matrix units, FP32/FP16/BF16/INT8 | Explain arithmetic and payload/quality trade-offs |
| 11–12 | Driver, runtime, framework, kernel, indexing and synchronization | Build a support chain; distinguish logical launch from execution |
| 13–14 | TPU/NPU/ASIC, multi-GPU topology, partitioning, communication | Compare alternatives and per-device resource budgets |
| 15–16 | Training/inference ledgers, telemetry, allocator accounting, OOM | Admit or reject a modeled workload and diagnose a supplied symptom |

Check your readiness without rereading solved lab examples: explain why an advertised memory capacity is not a free allocation budget; why 100% GPU activity is not 100% of peak arithmetic throughput; why a CPU-only framework build is a blocking condition for its GPU route; why a pair of 8 GiB devices does not automatically offer a single 16 GiB allocation; and why a smaller numerical payload does not guarantee unchanged task quality. If you cannot explain one distinction, revisit its lessons and independently solve a new equivalent example. Do not start with the project answers.

### 2.4 Suggested planning intervals

The roadmap allocates 5–7 hours to the combined project and assessment phase, including subsequent practice questions and final review. The following is a suggested division of that existing allowance, not a new deadline or an additional assessment criterion.

| Activity | Minutes |
|---|---:|
| Orientation and acceptance contract | 20–30 |
| Scope and capability evidence | 35–50 |
| Architecture and compatibility | 35–50 |
| Numerical worksheets and resource ledger | 45–65 |
| Diagnosis and decision memo | 25–35 |
| Report assembly, review and defense | 35–50 |
| Subsequent formative practice | 40–55 |
| Final module review and mastery check | 65–85 |
| Combined total | 300–420 |

The first six activities total 195–280 minutes. The last two account for 105–140 minutes. Revise the estimate for your needs; an elapsed-time target must never replace a correctness or safety check. Record additional remediation time separately.

## 3. Choose an admissible learning route

| Dimension | Path A — Existing authorized hardware | Path B — Specification route (default) |
|---|---|---|
| Environment | Existing permitted GPU or accelerator; ordinary private workspace | Paper or existing ordinary computer |
| Evidence | Minimal read-only inventory plus public specifications and synthetic cases | Public specifications, supplied configurations and synthetic cases |
| Comparison | At least two exact configurations, optionally one existing device plus one documented device | At least two exact documented configurations; H100 SXM and MI300X available as the roadmap fallback |
| Tools | Existing trusted read-only utilities if understood and permitted; paper/calculator/editor | Paper, calculator, optionally existing trusted text editor |
| Live GPU workload | Not authorized for this project | None |
| New remote sessions | Not allowed | None |
| Incremental spending | ₹0 | ₹0 |
| Result | Conditional analytical decision; only actual permitted observations labeled OBS | Conditional analytical decision; no device performance measured |

Both routes qualify equally for all core outcomes and use the same assessment requirements. Having hardware does not earn additional points merely for ownership or screenshots. A specification-based report must explicitly state that no device performance was measured. A hardware-based report must distinguish what was actually observed from what was inferred, and must not imply a model was run or benchmarked when it was not.

```text
Theory and both laboratory exit checks
                  |
         Read acceptance contract
                  |
        Choose and record scope
                  |
   Is device access authorized, safe,
   necessary and supported by existing tools?
           /                  \
         Yes                  No / uncertain
          |                         |
   Path A optional local       Path B default:
   read-only observation       documented specifications
          |                         |
          +-----------+-------------+
                      |
         Compare two exact configurations
                      |
      New assumptions, drawings and calculations
                      |
     Compatibility, diagnosis, conditional decision
                      |
        Independent review and evidence defense
                      |
     PASS / REMEDIATE / BLOCKED under contract
```

If Path A becomes unavailable, stop the optional inspection. Record the date, reason, observations already made and change to Path B. Preserve the original provenance; do not turn an old screenshot, supplied output or copied report into a new OBS claim. If a live tool is missing, no installation is needed. Complete the remaining project with documented specifications and supplied cases.

## 4. Scope, safety and resource admission

### 4.1 What is authorized in this learning project

Use an existing authorized private workspace. If its rules are unavailable, keep work on paper until an explicitly permitted workspace is established. Use synthetic workload inputs rather than confidential business data. Paper, a calculator and an existing plain-text editor are sufficient; access to public documentation may be necessary for source verification. No new programming language, package, GPU driver, SDK, cloud account or paid subscription is required.

Permitted: manual arithmetic, drawing diagrams, interpreting supplied tables, ordinary read-only public documentation lookup, and minimal local inventory using already present trusted tools when Path A is authorized and prerequisite learning is complete. Use the cross-platform guidance in the laboratory files and lessons 11 and 16 instead of experimenting with unfamiliar commands.

Not authorized: elevated privileges; installing/upgrading drivers or runtimes; changing firmware, BIOS, virtualization settings, security controls, clocks, power limits or persistence settings; resetting a device; terminating other processes; clearing caches to make space; deliberate OOM tests; stress tests; model training/inference for evidence; downloading model weights; resource provisioning, cloud registration, free-tier resource creation, purchasing hardware or paid services; unauthorized remote access. Do not try an infeasible plan to see whether it fails. Do not remove or overwrite unrelated files. This is an analytical project, not implementation of its hypothetical deployment.

### 4.2 Optional platform-specific observation boundaries

| Platform | Existing permitted observation route | Limits |
|---|---|---|
| Windows | Device Manager or Task Manager GPU view; existing vendor tool if supported | Display adapters and engine metrics do not prove framework support; distinguish dedicated/shared memory |
| Linux | Existing permitted local inventory (for example `lspci`), vendor reporting tool if present | PCI visibility does not prove runtime access; no elevated access or package installation |
| macOS | Existing System Information or Activity Monitor GPU History, if available | Integrated/unified memory may share system resources; do not infer CUDA/ROCm support or discrete VRAM from a name |
| VM or container already in scope | Existing authorized report of guest-visible devices and owner-supplied mapping | Do not create a guest, initiate a remote session or change device assignment |
| Any unavailable tool/platform | Path B | Mark direct observations unavailable; use exact documented configurations |

The commands and UI routes here are pointers to the prior laboratory procedures, not instructions to execute every listed tool. Use only the least-privileged existing method that can supply a necessary field. Avoid full inventories or process lists that reveal unrelated users' information. Record tool version and field meaning if available; otherwise record limitations.

### 4.3 Preflight record

Complete and retain this before any optional device inspection or assessed analysis.

| Field | My record |
|---|---|
| Date and selected route | |
| Lab exit evidence IDs | |
| Acceptance contract read / version | |
| Hypothetical workload and objective | |
| Authorized environment (sanitized label) | |
| Permission scope and permitted tools | |
| Incremental spending limit | ₹0 |
| No live GPU workload / no configuration changes | |
| Data sensitivity and redaction plan | |
| Stop conditions and fallback route | |
| Remaining readiness gaps | |

Stop optional observation if permission is unclear, access is denied, tool support is absent, an unexpected error or thermal warning occurs, the system becomes unstable, sensitive data would be exposed, or a cost may be incurred. Do not try to fix a system you are not authorized to administer. Record the symptom, stop, choose Path B or consult the responsible owner where appropriate. This orientation does not grant permission to make any change.

## 5. Investigation and comparison method

### 5.1 Frame an engineering question before choosing hardware

Choose one hypothetical workload as instructed in the project brief. Identify whether the goal is training or inference, define what counts as a useful result, state the data/precision assumptions, and provide a latency or throughput objective with units and scope. Define host CPU, RAM, storage and network requirements as known, assumed or unknown. Establish a separate planning limit for each relevant memory pool. Include a quality constraint so that a smaller or faster numerical format is not automatically declared acceptable. If a property of a real model is not known, use a clearly synthetic value instead of inventing a model fact.

A good question is bounded: “Under the stated inference assumptions, is either documented configuration a candidate for further authorized validation, without exceeding its assumed memory limit?” A poor question is “Which GPU is best?” because the latter does not define a workload, target, compatible software route or performance boundary.

### 5.2 Capability and provenance table

Use the detailed project brief for the comparison inputs. Compare at least two exact configurations; an existing permitted device plus a documented comparator is acceptable. Path B may use the roadmap's H100 SXM and MI300X fallback, but even when using the same hardware names as the guided laboratory, independently verify the relevant source rows and use new workload assumptions, new calculations, fresh drawings and independent conclusions. Do not copy the solved lab report.

For every field identify the device count, form factor or variant, precision, sparsity mode, measurement boundary and evidence class as applicable. Preserve original vendor labels when byte units are ambiguous; explicitly convert if an actual byte count is established. Do not silently equate advertised GB with GiB. Do not use a server-level memory or power figure as a single-device specification.

| Capability | Configuration A | Configuration B | Evidence ID / scope |
|---|---|---|---|
| Manufacturer, exact SKU and form factor | | | |
| Architecture and compute ecosystem | | | |
| Device count and local/shared memory | | | |
| Advertised capacity and unit label | | | |
| Actual available memory, if observed | | | |
| Memory technology and peak local bandwidth | | | |
| Host link and peer interconnect, direction and scope | | | |
| Ordinary FP32 peak, if documented | | | |
| Matrix precision and dense/sparse peak, if documented | | | |
| Power specification label and boundary | | | |
| OS/driver/runtime/framework support | | | |
| Workload suitability and unresolved fields | | | |

Do not conflate the following:

- Capacity (GB or GiB) is storage quantity. Bandwidth (GB/s or GiB/s) is a rate; latency is time. HBM bandwidth describes a different path from host PCIe or GPU-peer connectivity.
- A device's advertised peak arithmetic rate is conditional on operation type, numerical format and implementation. TOPS and floating-point FLOP/s are not interchangeable without a matching operation definition. A dense peak is not directly comparable to a structured-sparse peak as though both were the same workload.
- Power design limits are not measured power. A single GPU's local capacity is not an aggregate node memory pool. A manufacturer specification is not a performance result for your workload.
- A report on a different device variant, software release, host platform or partition cannot fill a missing field for the proposed configuration without explicit supporting evidence.

### 5.3 Compatibility chain

Check hardware, OS, driver, compute runtime and required libraries, framework build and target architecture, permitted device visibility and workload operator/precision support. Use the vendor's applicable version-specific support matrix, not a universal rule that versions must match exactly. CUDA compatibility has documented conditional exceptions; ROCm compatibility depends on the selected hardware and software stack. A prebuilt framework can include runtime libraries without requiring an entire separately installed development toolkit. Do not infer an installed toolkit version from a device-management utility's supported CUDA interface version.

| Necessary condition | Intended configuration / version | Status (supported / unsupported / unknown) | Evidence and limitation |
|---|---|---|---|
| Device identity and target architecture | | | |
| OS and platform | | | |
| Kernel/user driver components | | | |
| Compute runtime and libraries | | | |
| Framework build and backend | | | |
| Authorized process-level access | | | |
| Model operators, formats and resource limits | | | |

A documented support row may establish support for the specified combination, not actual installation or execution on an unobserved machine. If a necessary condition is unsupported, reject the intended route. If none is known unsupported but a necessary condition is unknown, record pending verification. If all modeled necessary conditions have documentation, call the route a documented candidate, not an operationally proven configuration. The hardware-free route does not require proving that a software stack exists on your computer.

## 6. Architecture and quantitative analysis expectations

### 6.1 Architecture deliverables

Create new diagrams in your own words. Each drawing must state its scope, the distinction between logical and physical components, which data or control flows cross a boundary, and vendor-specific labels where applicable. An ASCII diagram or a clear hand drawing is sufficient. Use private, sanitized notes; a polished diagram is not a substitute for correctness.

| Drawing | Required explanatory content |
|---|---|
| D01 — Host/device and memory pools | CPU orchestration, host RAM, storage/input path, host-to-device and device-to-host transfers, local VRAM and an integrated/shared-memory alternative |
| D02 — Execution and memory hierarchy | Logical grid/block/thread grouping, NVIDIA SM/warp or AMD CU/wavefront as appropriate, arithmetic and matrix units, registers, shared memory/LDS, caches and device memory |
| D03 — Software and compatibility stack | Application, framework, compute libraries, runtime/API, user-mode driver, OS/kernel-mode driver, device/firmware; compiler/toolkit as development or applicable runtime compilation facilities, not a mandatory per-operation stage |
| D04 — Multi-device topology | Separate memory pools, host/peer communication paths, supported interconnects, replication vs partitioning and communication constraints |

Use the following blank relationship guide to check the organization of your work, not as a finished submission. Fill in the exact device-specific boundaries and explain how work moves between them.

```text
[Workload and inputs]
        |
[Host resources] <-- identify input/storage/network boundary
        |
[Software stack] <-- identify compatibility checkpoints
        |
[Logical execution] --> [Physical execution resources]
                               |
                        [Memory hierarchy]
                               |
                         [Result boundary]

[Device A memory pool] <-- supported communication --> [Device B memory pool]
       A's budget                                       B's budget
```

For a TPU or NPU alternative, explain its specialized operation resources and software/operator support, rather than borrowing GPU terminology as if all accelerators used identical execution groups. Include the difference between general-purpose flexibility and specialized computation, memory access and runtime constraints. Do not infer a universal accelerator ranking from the chip category alone.

### 6.2 Calculation worksheet contract

The project brief supplies the exact exercise requirements. Your report must show the relevant equations, input provenance, units, intermediate steps, assumptions, independent checks and conclusions. The following formula guide summarizes earlier lessons; it is not a solved project.

| Calculation | Formula or method | Boundary/caveat |
|---|---|---|
| Decimal and binary conversion | 1 GB = 10^9 bytes; 1 GiB = 2^30 bytes; 1 GiB = 1,024 MiB | Match the original unit before comparing |
| Matrix product | A (M × K) times B (K × N) yields C (M × N); each output is a row-column dot product | Classical dense multiplication; verify shapes and values |
| Textbook arithmetic count | MKN multiplications; MN(K−1) additions for K ≥ 1 | Counts a sum starting with the first product |
| Nominal MAC and FLOP count | MKN MACs; 2MKN conventional floating-point operations | Not physical instructions or measured elapsed time |
| Weight payload | parameter count × bytes per stored value | FP32 4, FP16/BF16 2, INT8 1; excludes metadata and other allocations |
| Quantized value | clamp(round(x/s) + z, −128, 127), positive scale s; reconstruction s(q−z) | Use nearest-even rounding for this model; document clipping, metadata and task-quality limitations |
| Logical grid sizing | blocks = ceil(N/B); positions = blocks × B | One logical position per data element; not occupancy |
| Transfer estimate | traffic / assumed effective rate | Match direction, traffic scope and units; add other overhead separately |
| Sequential phase time | sum of transfer, dispatch, compute and other nonoverlapping times | Do not assume overlap without evidence |
| Batch service rate | completed items / batch service seconds | Does not include queueing unless explicitly modeled |
| Memory admission | simultaneous live requirements + explicit planning margin ≤ declared budget | Fit is conditional, not successful allocation evidence |
| Scaling | baseline time / new time; efficiency = speedup / device count | Match total work and quality; do not confuse with utilization |
| Hypothetical rental | allocated device-hours × assumed rate + stated other charges and contingency | No current price quote, resource creation or spending authorization |
| Energy estimate | assumed average power in kW × elapsed hours | Label device/system boundary and do not substitute TDP for measured power |

For matrix products and payloads, independently recalculate from the original input quantities. For timing, reverse the equation (time × rate) to check the declared traffic. For memory, sum the ledger by independent grouping and verify unit conversions. For costs, check device count, elapsed allocation time, billing scope, arithmetic and contingency base. Round only when reporting results; retain enough digits to reproduce the decision.

### 6.3 A short orientation-only sanity check

This separate illustrative example is not an assessed input. Suppose a synthetic device has a 5 GiB planning limit, with 2 GiB weights, 1.25 GiB workspace, 0.5 GiB request state and a 0.5 GiB planning margin. The total planning requirement is 2 + 1.25 + 0.5 + 0.5 = 4.25 GiB. The remaining planning headroom is 5 − 4.25 = 0.75 GiB = 768 MiB. If a simultaneous additional 1 GiB buffer is required and nothing is released, the requirement becomes 5.25 GiB, exceeding the planning limit by 0.25 GiB = 256 MiB. Reject that revised plan without executing it. This entire example is SIM evidence. The original fit is conditional and neither outcome is an observed allocation result.

For a separate synthetic transfer, 0.6 GB of traffic at an assumed 12 GB/s gives 0.6 / 12 = 0.05 seconds = 50 ms. This models only the stated path. It says nothing about how quickly a real model runs or how long other phases take. The project uses its own specified traffic and scenario, not these values.

### 6.4 Workload admission and comparison

Build distinct training and inference ledgers. Include weights, applicable gradients and optimizer arrays, retained activations, temporary workspace, request cache, additional copies or conversion metadata where relevant, other live allocations and an explicit planning reserve. Count only simultaneous demands in a peak ledger; do not double-count a tensor inside a framework-reserved pool. For inference, gradients and optimizer state are normally not needed for ordinary prediction, but temporary and request-specific allocations still matter. For training, the exact state requirements depend on optimizer, precision, retained intermediates and selected trainable parameters. Do not assert a universal bytes-per-parameter training multiplier.

For multiple GPUs, assess each device separately under a stated replication or partitioning assumption, including replicated overhead. Aggregate capacity can be useful for a supported partitioned workload; it does not imply that an individual allocation automatically fits. Cross-device communication, temporary peaks and support are separate constraints.

Memory fit, documented compatibility and a latency or throughput objective are different checks. If a required check fails, reject the proposed route under those assumptions; if required evidence is unknown, defer approval. A faster hypothetical route may increase device-hours, memory demand, power or numerical error. Compare quality-equivalent accepted outcomes and distinguish actual expenditure (zero for this project) from illustrative cost estimates. A hypothetical budget that could pay for a future execution does not authorize it now.

## 7. Evidence-based diagnosis and engineering decision

### 7.1 Incident investigation method

The assessed project contains a new synthetic incident. Treat the supplied values as a case description, not as a live failure. Identify the symptom, scope and unit of the observed or supplied value. Decide what the arithmetic alone supports, then distinguish competing hypotheses and the evidence needed to separate them.

| Symptom class | Plausible explanations to consider | Safe evidence to seek |
|---|---|---|
| Device absent from inventory | Device mapping, permissions, missing report, unsupported hardware or driver issue | Existing permitted inventory and owner-provided configuration records |
| Device present but GPU backend unavailable | CPU-only framework build, incompatible runtime, access restriction, missing dependency | Existing version and backend records; applicable support matrix |
| Allocation rejected | Insufficient budget, temporary peak, allocator constraints, per-process limits | Supplied ledger, existing allocator/accounting records, explicit allocation request |
| Low activity with high occupied memory | Idle model residency, host input wait, sampling mismatch, other scoped allocations | Existing time-aligned input, memory and completion evidence |
| High activity with low useful throughput | Workload shape, bandwidth pressure, inefficient operators, queueing, synchronization or thermal/power limitation | Matched activity windows, accepted-output counts, existing power/clock and latency records |

A possible explanation is not a confirmed cause. For instance, a short activity sample cannot establish compute saturation, and allocator-reserved minus allocated memory does not establish a leak or immediately reusable capacity. When discussing temperature, clocks or power, distinguish a warning or symptom from evidence of an active limiting condition. The scope of each metric matters: device, engine, process, host or complete application.

For each project incident, retain the following record:

| Field | My investigation |
|---|---|
| Incident ID and evidence classification | |
| Symptom, time/window, scope and units | |
| Directly supported numerical conclusion | |
| Hypothesis A and supporting/contradicting evidence | |
| Hypothesis B and supporting/contradicting evidence | |
| Safe next check and expected discriminating evidence | |
| Capacity or compatibility admission decision | |
| Conditional remediation option for later authorized evaluation | |
| Remaining UNKNOWN fields | |

Do not enact remediation in this project. You may explain how a smaller batch, lower-precision representation, different backend or supported partition might change the modeled resource requirement, but must account for changes in numerical quality, latency, throughput and compatibility. A numerical redesign that fits the budget is still only a candidate for later verification.

### 7.2 Decision memo and trade-offs

The report should end with a bounded recommendation about the hypothetical workload, not a product ranking or purchase instruction. A decision may be a conditional candidate, rejection of the stated route, or deferral pending evidence. A negative or unknown result is not automatically a poor project; unsupported certainty is worse than a well-supported limitation.

| Consideration | Decision question |
|---|---|
| Workload and quality | What computation and accepted-result quality must remain unchanged? |
| Architecture | Which operations suit the CPU, GPU or specialized accelerator, and which require another path? |
| Capacity | Does each relevant memory pool satisfy the explicit peak planning requirement and margin? |
| Compatibility | Which hardware and software conditions are documented, unsupported or unknown? |
| Performance | What can be estimated from stated traffic/rate assumptions? What requires actual matched measurement? |
| Energy and cost | What resource-hours and energy are assumed? What costs, power boundaries or operational requirements remain unknown? |
| Safety | Is the proposed investigation within the approved scope and zero-spend constraint? |
| Reversibility | Which new fact or changed assumption would reverse the decision? |

Explain at least one relevant trade-off for the CPU, GPU and a specialized alternative such as a TPU or NPU. For example, a specialized accelerator may improve efficiency for supported operations while increasing dependency on a compiler/runtime and model-operator support. A larger local memory pool may simplify a model placement without improving latency for a small workload. A multi-device plan may reduce per-device payload while adding communication and coordination. These are possible relationships, not measured outcomes for the project devices.

List what you would need to measure in a later separately authorized environment: exact model/version, precision and quality threshold, input shapes and concurrency, device count, software versions, warm-up and timing boundary, representative latency distribution, useful throughput, peak memory, power/energy and total cost. Do not collect those measurements here by launching workloads. Detailed benchmark methodology and production optimization belong to subsequent performance and AI systems modules.

## 8. Evidence integrity, reproducibility and privacy

### 8.1 Evidence classification

Use the same evidence vocabulary as the module README, learning journal and laboratory files.

| Class | Meaning | Example in the project |
|---|---|---|
| `SPEC` | Published specification | Advertised memory of a precise accelerator variant |
| `EST` | Derived estimate under stated assumptions | Optimistic transfer time derived from published bandwidth and assumed traffic |
| `SIM` | Synthetic or simulated data and calculations using invented inputs | Supplied OOM case or modeled allocation budget |
| `OBS` | Direct authorized observation actually made by the learner | A minimal device memory field read from an existing local tool |
| `UNKNOWN` | Insufficient or unavailable evidence | Installed framework compatibility not established |

A published benchmark is externally reported performance evidence, not your own OBS; if discussed, identify its original workload, methodology, hardware and software boundary separately. It is not a manufacturer peak specification or an observed result from your project. The project does not require any published benchmark values. Do not relabel an illustrative command output as an observation, a calculated upper bound on rate as an achieved rate, or a modeled shortfall as a real OOM. Preserve the classes of input records and conclusions separately. A calculation using only invented teaching inputs is SIM even if the arithmetic is exact; a derived estimate based on a documented rate remains EST, not OBS.

### 8.2 Learner-generated provenance register

Create your own private source register as part of the assessed report and supporting evidence. It must identify the exact primary documents or permitted observations used, the actual access date, applicable variant/release, original units and field location. The learner-produced project report must include the public source URLs needed for another reviewer to reproduce its comparison. These are learner-collected project evidence, not a prefilled bibliography in this orientation file.

| Record ID | Field / claim | Evidence class | Document title or permitted observation | Exact variant, release and section | Date / original units | Learner-recorded public URL or sanitized evidence ID | Limitation |
|---|---|---|---|---|---|---|---|
| S01 | | | | | | | |
| S02 | | | | | | | |
| S03 | | | | | | | |

Use at least two relevant primary source records for the comparison so the independent reviewer can verify two specification rows against the exact variants. Read the relevant field and any footnote or definition; a search-result snippet alone is not sufficient to settle a conflicting metric. Record page release/version if available, and distinguish publication date from the date you accessed it. Never invent access dates, source titles, document identifiers or URLs.

If two sources disagree, do not average them or silently pick the more convenient value. Check variant, configuration, units, direction, rounding and publication context. Record each claim with its own provenance. State which value, if any, is justified for a reproducible scenario calculation and why. If the actual value cannot be reconciled, leave it UNKNOWN for a definitive claim and explain how that uncertainty affects the decision. A declared scenario assumption may still support a conditional estimate. A disclosed disagreement is not a reason to fabricate a resolution. Failure to perform a mandatory source check is different and requires remediation or a pending status.

### 8.3 Independent work and correction record

Preserve original work before consulting a mentor or reviewer. Use the lab methodology, not the lab answer key as your submission. You may refer to lesson explanations, the roadmap fallback product names and relevant official documentation; acknowledge the assistance received. If someone supplies a calculation or conclusion, retain that assistance record, correct the work and independently demonstrate a new equivalent task. Do not submit generated or copied text as evidence of personal mastery.

| Attempt ID | Task | Original input / output evidence | Assistance received | Error or uncertainty | Correction and reason | New independent attempt ID |
|---|---|---|---|---|---|---|
| | | | | | | |

Retain the calculation assumptions and exact intermediate values so a reviewer can recompute them without guessing. Separate original attempts from corrections; a rewritten correct answer must not erase evidence of earlier misunderstanding. If a reviewer asks a new scenario, preserve that answer and any subsequent correction too.

### 8.4 Privacy, security and storage

Keep raw observations local and collect only fields necessary for the project. Prefer a typed, minimal sanitized record to a full screenshot or inventory dump. Do not reproduce credentials, API keys, account numbers, device serials/UUIDs, hostnames, usernames, private network identifiers, unrelated process listings, private model inputs or other users' information. Remove sensitive metadata from shared copies. If redaction would remove the only necessary evidence, do not disclose it; record the limitation and use the specification route or seek the owner's appropriate approved method.

Public document URLs in your private project provenance should not contain session tokens or account-specific identifiers. Do not upload private logs or device reports to external services. No repository publication or cloud storage is required. Keep the report, raw permitted notes, corrected worksheet and review evidence in the existing authorized private workspace (or on paper where necessary). No additional curriculum directories or filenames are prescribed by this README.

## 9. Deliverables and report organization

Produce a compact technical report, approximately 5–8 pages equivalent in Markdown. Markdown is not inherently paginated; content completeness and reproducibility take priority over a page count. Place long intermediate calculations and permitted supporting evidence in separate private notes or an appendix instead of hiding assumptions to make the report shorter. The report and supporting calculations are learner deliverables, not new curriculum files.

### 9.1 Deliverable register

| ID | Required output | Minimum content |
|---|---|---|
| P01 | Scope and preflight | Date, scenario, objective, route, authorization, constraints, zero-spend admission |
| P02 | Capability comparison and provenance | Two precise configurations, scoped product fields, actual source records, units and unknowns |
| P03 | Architectural drawings | Host/device, execution/memory, software stack and multi-device topology; vendor terms and alternatives |
| P04 | Precision and arithmetic worksheet | Independent small matrix product, explicit MAC/FLOP convention, format payloads and quantization trade-offs |
| P05 | Resource and timing worksheets | Training/inference ledgers, margin, per-device budget, bandwidth/transfer, two batch cases, hypothetical cost and stated assumptions |
| P06 | Compatibility matrix | Device, OS, driver, runtime, framework, access, workload support, status and evidence |
| P07 | Incident investigation | Supplied evidence, numerical admission decision, competing hypotheses, safe checks and uncertainty |
| P08 | Engineering decision memo | Conditional choice or rejection, trade-offs, quality/cost limitations and later validation requirements |
| P09 | Independent evidence and review | First attempts, assistance, corrections, reproduced calculations, defense, redaction and acceptance result |

These IDs organize evidence; they are not additional scoring criteria. Use the dedicated acceptance contract to determine how each required output is assessed. Cross-reference an artifact by its ID instead of copying large amounts of evidence into multiple report sections.

### 9.2 Suggested unfilled report outline

Use this outline to organize your own report after reading the actual brief. It preserves the roadmap's report content without supplying the assessed answers.

```text
Project title and date

1. Executive summary
   Workload, constraint, conditional decision and main limitation
2. Scope, authorization, evidence route and limitations
   Scenario, objective, unit conventions, no-spend record
3. Device A/B capability table
   Exact configuration, source rows, data scope and unknown fields
4. Architecture diagrams
   CPU/GPU, memory/execution, software stack and multi-device topology
5. Precision and operation-count worksheet
   Matrix reasoning, numerical formats and payload/quality trade-offs
6. Training and inference capacity ledgers
   Simultaneous demand, reserve, per-device admission decision
7. Transfer, throughput and hypothetical cost worksheet
   Assumed rate, timing boundary, batching, resource-hours and cost
8. Compatibility matrix and decision
   Supported / unsupported / unknown conditions with evidence
9. Safe diagnostic scenario
   Arithmetic conclusion, hypotheses, discriminating checks and next action
10. References, reproducibility notes and residual risks
    Learner-generated source register, evidence IDs, review checklist,
    assistance/corrections and independent defense result
```

The executive summary is written after the analysis, not before evidence is collected. State the actual conclusion of the investigation, not an optimistic intention. Make it easy for the reviewer to find the supporting calculation or compatibility field for every important claim. Include an explicit no-live-performance-measurement statement on Path B. On Path A, state exactly which read-only observations were made and which were not; do not claim a benchmark or workload run.

### 9.3 Eight project milestones — navigation only

The project brief defines the task-specific instructions. Use the following sequence to plan your progress; it is not a worked solution.

| Milestone | Purpose | Evidence destination |
|---:|---|---|
| 1. Define scope | Select hypothetical workload, target, route and authorization | P01 |
| 2. Gather evidence | Compare at least two exact configurations and verify source rows | P02 |
| 3. Draw architecture | Explain host/device, memory, execution, software and topology | P03 |
| 4. Build workload ledger | Apply the brief's model size, formats and training/inference assumptions | P04, P05 |
| 5. Analyze speed and cost | Calculate traffic time, batch rates and hypothetical cost under declared assumptions | P05 |
| 6. Diagnose a new case | Independently solve the supplied incident and select safe next evidence | P06, P07 |
| 7. Write decision memo | Explain conditional placement, trade-offs, uncertainty and future validation | P08 |
| 8. Submit and defend | Verify evidence and demonstrate independent reasoning under the rubric | P09 |

Preserve your independent first attempt before consulting any solution or review feedback. Use a new scenario and fresh calculations even if you reuse the roadmap's fallback hardware variants. A project is not passed because the guided and independent laboratory files have been read.

## 10. Submission readiness, review and progression

### 10.1 Acceptance contract and proposed gates

Read `project-acceptance-criteria.md` before beginning the assessed project. That file will provide the detailed assessment contract, criterion descriptors, scoring and review procedures. The original roadmap proposes the following gates, which are unchanged by this orientation:

| Check | Roadmap requirement |
|---|---|
| Project total | At least 80/100 |
| Project criterion floors | At least half the points in every criterion, rounded up where applicable |
| Project acceptance | Independently reviewed evidence and defense, with no unresolved veto |
| Formative practice | At least 26/32; safety and evidence errors remediated |
| Final weighted mastery | At least 80% overall and at least 70% in every weighted component |
| Final progression | Separately accepted project, applicable prerequisites and all safety/evidence vetoes resolved |

The module-level weighting remains conceptual explanation 30%, numerical reasoning 25%, practical project 35%, and safety/evidence review 10%. This overview does not introduce a new percentage threshold or detailed rubric. Do not average away a failed project criterion, substitute the final mastery score for the independent project acceptance, or use a high project mark to override a safety veto. Apply actual parent-stage governance when available.

### 10.2 Non-negotiable safety and evidence vetoes

A project cannot pass while an applicable veto remains unresolved, regardless of numerical score. The roadmap's vetoes are:

- Unauthorized access or harmful configuration changes.
- Disclosure of real credentials or sensitive identifiers.
- Undisclosed spending.
- Fabricated data or source records.
- Presenting specifications or simulation as measured performance.
- Claiming compatibility without sufficient evidence.
- Executing a workload after its rejection.

Stop, record and seek appropriate review for any such issue. Do not attempt unauthorized fixes or conceal the original incident. Resolve the issue and demonstrate the corrected behavior before re-review. The absence of live observations or performance measurements on Path B is not a veto. A documented UNKNOWN value is not a fabricated fact; evaluate whether it prevents satisfying a required evidence item or concluding that the proposed route is supported.

### 10.3 Submission readiness checklist

- [ ] All required deliverables are present, and the report is independent of the solved laboratory reports.
- [ ] The source records identify exact variants, access dates, units and relevant support conditions.
- [ ] Architecture drawings distinguish logical execution, physical resources, memory pools and software layers.
- [ ] Matrix arithmetic, payload, capacity, transfer, throughput and cost calculations are reproducible with explicit assumptions.
- [ ] Training and inference have separate ledgers and a declared reserve; multi-device budgets are not silently pooled.
- [ ] Unsupported and unknown compatibility conditions are distinguished; no unsupported execution claim is made.
- [ ] The incident diagnosis uses competing hypotheses, safe discriminating checks and a justified admission decision.
- [ ] The decision memo states conditional conclusions, quality/cost trade-offs and further evidence requirements.
- [ ] Original attempts, assistance, corrections and equivalent independent reattempts are retained.
- [ ] Evidence is sanitized; incremental spending is zero; no live workload or configuration change was undertaken.
- [ ] All unresolved limitations are disclosed, and the report is ready for independent review under the acceptance contract.

Checking every item is a self-reported readiness statement, not an acceptance decision.

### 10.4 Independent review and defense

The reviewer should recompute a sample of the calculations directly from raw assumptions, verify at least two specification rows against exact source variants, ask for a fresh capacity calculation without notes, inspect the privacy and no-spend evidence, and test whether the decision changes appropriately when a key assumption changes. Use the detailed contract for actual scoring and the acceptance result. If self-studying, retain a first attempt, perform a separate reproducibility check, and seek independent review where available. Do not mislabel self-checking as an independent review or record an independently accepted project without the required review evidence.

Prepare to explain why your proposed device route is only conditional, why a memory fit does not imply compatibility or speed, what evidence could reverse the decision, and how later authorized success measurements would be scoped. If an answer is memorized from the solved lab or depends entirely on assistance, repeat a fresh equivalent task independently. The project is designed to assess reasoning, not the ability to reproduce a report template.

| Status | Meaning |
|---|---|
| NOT STARTED | No assessed attempt yet |
| IN PROGRESS | Analysis or evidence collection underway |
| REMEDIATE | A required output, independent demonstration, criterion floor or review check remains unsatisfied and can be corrected |
| BLOCKED | A required prerequisite, mandatory source check, independent review or safe condition is unavailable |
| PASS | Applicable contract requirements independently met; all vetoes resolved |

An unavailable reviewer may prevent final independent acceptance even when a self-review is complete. Keep the self-review result and mark independent acceptance pending rather than inventing a reviewer or sign-off. The detailed contract governs the final determination.

### 10.5 Targeted remediation map

| Gap | Review and action |
|---|---|
| Incorrect device identity or memory scope | Lessons 02, 05 and 14; check exact variant and redraw pools |
| Arithmetic, unit or bandwidth error | Lessons 06–10; solve a new product/traffic/payload task and reverse-check units |
| Logical execution or software layer confused | Lessons 03–04, 11–12; redraw hierarchy and support chain |
| Unsuitable accelerator or unsupported compatibility | Lessons 09, 11 and 13; locate applicable documentation and record limitations |
| Incorrect ledger or cost decision | Lessons 14–15; reconstruct fresh per-device assumptions and calculate headroom/cost |
| Unsupported diagnosis or unsafe action | Lesson 16 and laboratory orientation; repeat a synthetic incident within scope |
| Evidence or independence gap | Learning journal and independent lab; retain original, correct provenance and demonstrate a fresh task |

Record review findings and evidence IDs in the project review record. Correct the affected work and submit it for re-review rather than claiming that a corrected arithmetic answer alone resolves the entire project.

## 11. Journal handoff and next learning file

Record the orientation status in the project README row of [learning-notes.md](../learning-notes.md). Once the project is complete and assessed, record its result in the separate project and assessment rows. Do not mark any later activity as complete merely because its file exists.

| Record | My entry |
|---|---|
| Orientation date / route | |
| Guided and independent lab exit evidence | |
| Project acceptance contract version / read date | |
| Workload scope and preflight ID | |
| Report and supporting evidence IDs | |
| Original attempt and assistance records | |
| Reviewer / actual review evidence (sanitized) | |
| Actual criterion results and total (after assessment) | |
| Defense and correction evidence | |
| Remaining UNKNOWN fields and limitations | |
| Safety/evidence veto status | |
| Actual incremental spending | |
| Project status and next action | |

After the independently accepted project, complete `../practice-questions.md`, then `../module-review-and-mastery-check.md` according to their separate instructions. Preserve the sanitized capability report and architecture drawings for later Module 17 performance reasoning, Module 19 integrated capstone and Linux performance studies. The assessed project demonstrates foundational architecture and resource reasoning. It does not establish production GPU administration, actual training/serving performance or operational deployment readiness.

**Next learning file:** [project-acceptance-criteria.md](project-acceptance-criteria.md). Read that contract before starting the assessed project brief.
