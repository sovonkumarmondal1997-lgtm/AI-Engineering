# Module 16 — Project acceptance criteria

## 1. Purpose and assessment boundary

**Project:** Audit GPU capabilities or compare provided specification sheets.

**Curriculum placement:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C02-Computer Hardware and Processor Architecture/` → `16-GPU-and-AI-Accelerator-Architecture/` → `Projects/`.

Read this contract after the [project orientation](README.md) and before attempting the [assessed project](01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md). This document defines what counts as acceptable project evidence, how it is scored, how independent understanding is demonstrated, and how an unsuccessful attempt is corrected. It is not a solved project, a laboratory procedure or the module's final mastery examination.

The project assesses foundational architecture and resource reasoning. The learner acts as a hardware capability analyst for a hypothetical AI prototype, not as a procurement agent, production GPU operator or authorized infrastructure administrator. An accepted project establishes the ability to explain, calculate, investigate and defend a conditional engineering decision from suitable evidence. It does not establish actual model throughput, allocation success, supported execution on a real system, or production readiness.

The rubric and thresholds in this contract implement the module roadmap's proposed assessment design. The detailed point allocations within each criterion are operational scoring descriptors for this contract. They are not additional curriculum milestones or higher passing thresholds. Apply actual parent-stage governance if it becomes available and record any discrepancy before making a progression decision.

### 1.1 Required preparation

Before an assessed attempt, retain the following in your authorized private learning workspace or on paper:

- Applicable theoretical lesson checks and the guided and independent laboratory exit records.
- Your selected learning route, authorized environment and tools, permission limits and incremental spending limit of ₹0.
- The project orientation and this assessment contract, read before starting the project brief.
- A plan for collecting public specification evidence, doing fresh calculations, protecting sensitive information and obtaining independent review.

A calculator, paper and an existing plain-text editor are sufficient for the analytical work. Public documentation access may be needed for source verification. No GPU, programming language, installation, cloud subscription or new hardware purchase is required. Do not treat the existence of completed educational files as proof that you personally completed their learning requirements.

### 1.2 Admissible routes

| Route | Required comparison | Optional observation | Acceptance boundary |
|---|---|---|---|
| Path A — existing authorized hardware | At least two exact configurations; one may be an existing device with a documented identity | Minimal read-only inventory using existing permitted tools | Same rubric and evidence requirements as Path B; no live model workload |
| Path B — default, hardware-independent | At least two exact published configurations; the project brief provides fallback variants | None required | Full credit possible from correct specification-based and synthetic reasoning |

Path A is optional, not a higher level of assessment. A learner may move to Path B if a device, driver report, permission or safe tool is unavailable. Record the reason and retain the valid existing evidence without implying that the two routes have identical observed information. On Path B state explicitly: **No live GPU measurement performed.** On Path A state which observations were actually obtained and which were not. Neither path permits training, inference, stress testing or deliberately attempting a rejected allocation to produce project evidence.

### 1.3 What the assessment measures

A successful learner can identify exact accelerator variants; explain logical execution and physical resources; reason about separate memory pools and numerical formats; calculate matrix work, payload, capacity, transfer time, throughput and hypothetical costs; distinguish software support from actual execution; interpret diagnostic evidence safely; and independently defend a decision subject to limitations. These abilities are scored in seven criteria, not by the attractiveness of a report, the price of a device or the number of screenshots collected.

## 2. Required submission and evidence contract

The primary submission is a compact Markdown technical report (roughly 5–8 page equivalents, a planning guide rather than a mandatory page count) with reproducible calculation notes and supporting evidence. A concise report with traceable appendices is acceptable. Use the nine deliverable identifiers from the orientation; they are evidence references, not nine additional scoring criteria.

| ID | Mandatory output | Acceptance evidence | Primary rubric location |
|---|---|---|---|
| P01 | Scope and preflight | Date, workload, objective, route, permissions, limits and ₹0 admission | C1, C7 |
| P02 | Capability comparison and provenance | At least two exact configurations; original units, field definitions, source records and limitations | C1 |
| P03 | Architectural drawings | Host/device, execution and memory hierarchy, software stack, separate multi-device pools and accelerator alternatives | C2 |
| P04 | Precision and arithmetic worksheet | Fresh small matrix product; shape, arithmetic convention, required payload formats and precision trade-offs | C3 |
| P05 | Resource and timing worksheets | Separate training/inference ledgers; simultaneous allocations, reserve, per-device fit, transfers, batch rates, cost | C4, C6 |
| P06 | Compatibility matrix | Device, OS, driver, runtime, framework, access and workload support with evidence | C5 |
| P07 | Incident investigation | Supplied symptom, numerical admission, competing hypotheses and safe discriminating checks | C7 |
| P08 | Engineering decision memo | Conditional suitability or rejection, alternatives, trade-offs, uncertainties and later validation | C5, C6 |
| P09 | Independent evidence and review | Preserved first attempts, assistance, corrections, reviewer recomputations, defense and redaction checks | C7 and relevant technical criteria |

Every mandatory output must be present and assessable. A document title, blank template, pasted answer key or a promise to supply evidence later does not satisfy a required output. A well-explained UNKNOWN can satisfy an evidence requirement to disclose missing information; it cannot satisfy a requirement to establish a positive compatibility or measurement claim. If the required task is to evaluate suitability, a justified rejection or unresolved conditional decision is a valid outcome. Do not reward a learner merely for finding an accelerator that fits.

The same evidence may inform different criteria, but score different competencies rather than awarding points twice for the same achievement. For example, score the correct arithmetic of a memory budget under C4, the completeness of separate training and inference ledgers under C6, and the decision not to execute a rejected workload under C7.

### 2.1 Evidence classification

| Class | Definition | Assessment treatment |
|---|---|---|
| `SPEC` | Published hardware or software specification | Check exact product/release, field scope and source |
| `EST` | Estimate derived under declared assumptions | Check inputs, units, formula and limitations; never relabel as a measurement |
| `SIM` | Invented teaching data, simulated scenario or calculation using synthetic inputs | Check internal consistency and reasoning; no live result implied |
| `OBS` | Authorized direct observation actually made by the learner | Check observation boundary, timestamp and sanitized record |
| `UNKNOWN` | A fact not established by available evidence | Preserve uncertainty; do not assign a fabricated number or support status |

A published benchmark, if discussed, is an external performance result with its own methodology. It is neither the learner's OBS nor necessarily a peak SPEC. No benchmark submission or live measurement is required. An exact calculation from entirely invented inputs remains SIM. A calculation using a documented rate and an assumed traffic amount may be EST; preserve the classification of each input separately. A field labeled UNKNOWN is not equivalent to zero, unsupported, or not applicable. Use `N/A` only when the field genuinely does not apply, with a reason; it does not authorize dropping a mandatory criterion or redistributing its points.

### 2.2 Provenance and reproducibility requirements

Provide at least two relevant primary source records for the capability comparison, and enable the reviewer to check at least two specification rows against their precise variants. Use the official product table or applicable architecture documentation and preserve qualifiers, such as sparse versus dense arithmetic, per-device versus system-wide capacity, configurable power versus observed power, and one-way versus aggregate link bandwidth. For software support use the applicable release and platform documentation, not a generic brand name or an unrelated device family. Read the relevant field and its definition or footnote; a snippet is not sufficient to resolve a discrepancy.

The learner's private submitted report must contain actual public source URLs, access dates, exact document titles/releases, field locations and original labels. Record sanitized evidence IDs for permitted local observations. The table below is a template, not a prefilled research bibliography or a record of work performed.

| Evidence ID | Claim / field | Class | Exact variant / release | Source title and field | Original value and unit | Actual access or observation date | Learner-recorded public URL or sanitized observation ID | Limitation |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
| | | | | | | | | |

Conflicting specifications must be retained separately. Investigate variant, unit, direction, rounding and publication scope. If the conflict is unresolved, state UNKNOWN for the definitive fact and identify a justified conditional input for a particular calculation, if possible. Do not average conflicting values or invent a resolution. An unavailable exact source row requires a documented alternative or a pending review, not a fabricated source. If the learner chooses the supplied fallback product variants, still verify their source rows as required; do not treat a copied teaching table as the independent source check.

### 2.3 Independence and privacy

Preserve the original attempt before mentor feedback, solution inspection or reviewer corrections. References, calculators and previously studied explanations may be used for the report, with assistance acknowledged. Copying a guided result into a new submission or submitting generated reasoning as your own is not independent demonstration. If a solution was supplied, acknowledge it, correct the relevant work and demonstrate a different equivalent task independently. The defense is without notes for the new capacity scenario; a basic calculator is permitted, but no answer key, automated solver or outside assistance.

Collect only necessary fields. Keep raw permitted observations private and use sanitized records for review. Do not expose credentials, real device serials or UUIDs, private hostnames, usernames, account numbers, private network identifiers, unrelated process listings or confidential workload inputs. Public product names and document titles are legitimate comparison fields, not private device identifiers. Do not use URLs containing account tokens or session information. Never collect private records to prove that you did not disclose them. If evidence cannot be safely shared, mark the limitation and use a permitted alternative.

## 3. Scoring overview and acceptance gates

Use integer points, without discretionary bonus points or rounding the final total upward. There are seven criteria.

| Criterion | Maximum | Minimum for acceptance | Evidence focus |
|---|---:|---:|---|
| C1 — Identity and source provenance | 10 | 5 | Exact device/variant, date, source URLs and evidence class per field |
| C2 — CPU/GPU execution and memory diagrams | 15 | 8 | Logical hierarchy, host/device pools, vendor terminology and scope |
| C3 — Precision and matrix reasoning | 15 | 8 | Correct small product, FLOP convention, payload and quantization trade-offs |
| C4 — Memory/bandwidth/transfer calculations | 15 | 8 | Units, assumptions, intermediate results, direction and scope |
| C5 — Compatibility and accelerator trade-offs | 15 | 8 | OS/driver/runtime/framework distinction, unknowns, suitability and fallback |
| C6 — Training vs inference sizing and cost | 15 | 8 | Explicit ledgers, margin, zero-spend admission, quality/cost limitations |
| C7 — Diagnosis, safety and evidence integrity | 15 | 8 | Hypotheses, authorized checks, no deliberate OOM, uncertainty and honest claims |
| **Total** | **100** | **80 overall** | **All separate gates must also be satisfied** |

The half-point rule rounds upward for each criterion individually: half of 10 is 5; half of 15 is 7.5, so the minimum integer mark is 8. The sum of all criterion floors is 53, not 80. Reaching all floors alone is therefore insufficient. A total of 80 with one criterion below its floor is also insufficient.

Acceptance requires all of the following simultaneously:

1. Applicable preparation, safe admission and mandatory project outputs are complete.
2. The total is at least 80/100.
3. C1 is at least 5/10 and each of C2–C7 is at least 8/15.
4. No applicable safety or evidence veto remains unresolved.
5. Independent review and defense are complete, documented and satisfactory.

These are separate gates; an excellent score elsewhere cannot compensate for a failed gate. An independently reviewed project result feeds the module-level assessment, but the latter cannot substitute for independent project acceptance.

### 3.1 How to award points

Each row of the detailed rubric below has an integer maximum and explicit one-point checks. Award one point for each check that is supported by the actual submission and, when relevant, the defense. Award zero for a check that is missing, materially incorrect, unsupported or contradicted by stronger evidence. No half points. Record the supporting evidence IDs and the reason for each withheld point. Equivalent correct terminology, diagrams or arithmetic methods earn the same credit. Do not penalize valid variations in hardware path, language, report formatting or calculation method.

A check that combines a value and its unit is satisfied only when both are correct. A correct number from an incorrect formula does not establish the method. An arithmetical slip may lose the specific computation check while an independently demonstrated correct interpretation can still earn its own check. A safety or integrity issue must additionally be evaluated under the veto rules; do not treat point deduction alone as a resolution.

Where evidence is currently unavailable, leave the actual review status pending or blocked as appropriate. For scoring a submitted attempt, an unestablished check earns no point until supported; do not impute a passing score. Missing reviewer access is different from learner failure. If an exact scope or version becomes known during re-review, record the new evidence and score only the affected checks plus any dependent conclusions. Never award points for anticipated later work.

## 4. Detailed analytic rubric

The following point-level checks operationalize the seven roadmap criteria. Read all of them before commencing the project. The examples illustrate acceptable evidence quality rather than giving answers to the assessed project brief.

### C1 — Identity and source provenance (10 points; floor 5)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C1a — Precise device identity | 2 | (1) Configuration A is identified to exact model/variant and relevant form factor; (2) configuration B is identified with equivalent precision |
| C1b — Source provenance | 3 | (1) At least two appropriate primary source records with actual public URLs are present; (2) access dates and applicable releases or variant scope are recorded; (3) field locations and relevant qualifiers enable reproduction |
| C1c — Field classification | 2 | (1) Comparison fields carry suitable SPEC/OBS/SIM/EST/UNKNOWN labels; (2) original units and individual versus aggregate scope are preserved |
| C1d — Comparable specifications | 2 | (1) Comparison includes the required capacity, memory technology/bandwidth and compute format information with proper qualifiers or justified unknowns; (2) support and power limitations are represented without misleading comparisons |
| C1e — Source disagreement | 1 | (1) Relevant discrepancies are documented and resolved or explicitly qualified; if none identified, comparison method and result of checking comparable scope are recorded |
| **Subtotal** | **10** | |

Full-credit evidence links a precise configuration to traceable primary documents, not to a retailer title or a generic accelerator family. A per-device capacity and a paired-system capacity must not be presented as interchangeable. A published power limit is not proof of observed power. If only a subset of fields is known, preserve the unknown fields rather than manufacturing a complete-looking table. An observed hardware identifier may be abbreviated to the public model without including unique serial information.

Review probe: ask why the selected configuration name is precise enough, then independently open two field locations and confirm their labels, scope and qualifiers. A missing required source check cannot be waived because the values look plausible.

### C2 — CPU/GPU execution and memory diagrams (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C2a — Host and device roles | 3 | (1) CPU orchestration and latency-oriented work are distinguished from GPU parallel execution; (2) host/device buffers and the transfer path are labeled; (3) integrated/shared memory alternative is explained without assuming dedicated free VRAM |
| C2b — Logical and physical execution | 4 | (1) Grid/block/thread hierarchy is correct; (2) warp/wavefront is distinguished from a block; (3) SM/CU is identified as a physical execution resource, not a logical thread; (4) general arithmetic and specialized matrix units are distinguished with vendor-appropriate labels |
| C2c — Memory hierarchy | 3 | (1) Registers and shared memory/LDS have appropriate logical scope; (2) caches and global/device memory are correctly related without a mandatory serial path; (3) GDDR/HBM or shared system memory is placed correctly for the chosen architecture |
| C2d — Software stack | 3 | (1) OS and driver boundary is correct; (2) compute runtime and libraries are distinguished; (3) framework/application and build-time toolkit are placed appropriately |
| C2e — Multi-device diagram | 2 | (1) Separate local memory pools and host/interconnect paths are shown; (2) peer communication is conditional and aggregate capacity is not implied to be a single allocation pool |
| **Subtotal** | **15** | |

Use hand-drawn, ASCII or other legible diagrams; artistic polish is irrelevant. Include arrows and a short explanation of what each boundary means. Label a simplified architectural model as conceptual, not as a physical floorplan or measured schedule. Distinguish generic principles from vendor-specific terminology: an NVIDIA SM and an AMD CU serve comparable organizational roles but are not identical architectures. Warp or wavefront width depends on the supported architecture and programming model.

Conceptual reference for review (not a finished project drawing):

```text
logical computation -> scheduled groups -> physical execution resources
      |                                           |
   data and indices                       local storage / caches
      |                                           |
   host buffers <---- supported link ----> device memory pool
```

The learner must produce their own full diagrams and include the integrated and multi-device alternatives required by the project orientation. This reference illustrates boundary labels only. Do not treat every cache or memory space as a sequential hop every access must traverse.

Review probe: point to one logical thread, its group, the hardware scheduling resource and the storage scope for a temporary value. Ask how the diagram changes when there are two discrete devices or shared system memory.

### C3 — Precision and matrix reasoning (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C3a — Matrix product | 4 | (1) Shapes and shared dimension are valid; (2) output shape is correct; (3) at least one row-column dot product is shown with all terms; (4) all requested output entries are correct |
| C3b — Arithmetic counts | 3 | (1) Correct multiplication/MAC term count; (2) correct textbook addition count for the declared method; (3) correct nominal floating-point workload convention with distinction from instruction count |
| C3c — Precision payload | 3 | (1) FP32 payload uses 4 bytes per value and the required FP32 payload is correctly calculated with units; (2) FP16/BF16 use 2 bytes per value, with the brief's required BF16 payload correctly calculated with units; (3) INT8 uses 1 byte per code and the required payload is calculated with units |
| C3d — Numerical trade-offs | 3 | (1) FP16/BF16 range and significand precision are distinguished; (2) input/storage precision and accumulation precision are distinguished; (3) quantization scale, rounding/clipping and reconstruction/quality limitations are explained |
| C3e — Matrix hardware | 2 | (1) General arithmetic versus supported specialized matrix execution is explained; (2) supported formats, shapes, runtime and dense/sparse conditions qualify any expected acceleration |
| **Subtotal** | **15** | |

For a classical product of an M × K matrix and a K × N matrix, where M, K and N are positive integer dimensions, the result has M × N entries. Counting the first product as the initial value of each dot product gives MKN multiplications and MN(K−1) subsequent additions. Counting one multiply and one accumulation per term gives the conventional dense floating-point work of 2MKN FLOPs. A multiply-accumulate term is not proof of a single physical instruction; a fused multiply-add can represent two arithmetic operations with one final rounding, where that instruction is supported. Integer operation rates must not be relabeled floating-point rates.

FP32, FP16, BF16 and INT8 payloads exclude metadata, temporary buffers and other allocations unless the ledger explicitly includes them. INT8 quantization requires a mapping from real values to integer codes, not a claim that every FP32 value fits unchanged into one byte. Wider accumulation may be used with narrower operands. Reduced storage size alone establishes neither model quality nor acceleration.

Review probe: provide a new rectangular matrix product with small integer entries interpreted as exact arithmetic, or change the reduction dimension. Ask the learner to distinguish the textbook arithmetic total from the conventional FLOP estimate. Use a fresh task, not the graded project's worked numbers.

### C4 — Memory/bandwidth/transfer calculations (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C4a — Unit discipline | 3 | (1) Decimal GB/MB and binary GiB/MiB are distinguished; (2) mixed units are converted consistently before comparison; (3) byte/bit and seconds/milliseconds conversions are correct |
| C4b — Capacity arithmetic | 3 | (1) Declared planning limit is distinguished from advertised capacity; (2) simultaneous demand, reserve and headroom or shortfall arithmetic is correct; (3) individual device limits are evaluated without silently pooling memory |
| C4c — Bandwidth interpretation | 3 | (1) Local-memory rate is distinguished from host-device and peer-link rates; (2) direction and per-link/per-device/aggregate scope match the quantity compared; (3) theoretical peak is distinguished from assumed or achieved effective bandwidth |
| C4d — Transfer calculations | 4 | (1) Required traffic amount and rate are declared; (2) formula and intermediate unit conversion are shown; (3) calculated transfer-time estimate is correct; (4) overhead, contention, residency or overlap caveats match the scenario |
| C4e — Reproducible comparison | 2 | (1) Compared routes use explicit comparable traffic assumptions; (2) numerical comparison is interpreted as conditional and does not imply application speed or measured latency |
| **Subtotal** | **15** | |

Use decimal 1 GB = 10^9 bytes and binary 1 GiB = 2^30 bytes, preserving original manufacturer labels and not assuming that rounded marketed labels establish exact allocatable byte counts. A link quoted in Gbit/s must be divided by eight to obtain a raw decimal GB/s value, with further protocol limitations where applicable. An advertised rate summed over two directions must not be used unqualified as a one-way payload rate. A transfer bound based on a specified peak is optimistic only for the declared traffic, path and rate; the complete request has other stages.

For a declared traffic amount Q in GB and an assumed effective rate B in GB/s, t = Q/B seconds. Multiply by 1,000 for milliseconds. If B is a published peak, say that it is a theoretical-rate assumption, not an achieved bandwidth. If the source distinguishes requested bytes from actual memory traffic, state which convention the calculation uses. A calculation of a memory shortfall is a planning rejection, not an observed OOM incident.

Review probe: reverse one transfer calculation by multiplying the computed duration in seconds by the rate, and compare the resulting traffic amount. Ask which link or memory boundary the rate describes. Recompute a capacity ledger from its raw allocations, not from the reported final total.

### C5 — Compatibility and accelerator trade-offs (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C5a — Hardware and OS | 3 | (1) Exact architecture and device are identified; (2) operating system/platform is stated or appropriately UNKNOWN; (3) applicable support documentation is matched to the route |
| C5b — Software layers | 4 | (1) Driver is distinguished from toolkit; (2) compute runtime and library dependencies are identified; (3) framework build/backend is identified or marked UNKNOWN; (4) version compatibility conditions and feature exceptions are checked or explicitly bounded |
| C5c — Compatibility judgment | 3 | (1) Necessary conditions are marked supported/unsupported/unknown with evidence; (2) device visibility and process access are not confused with successful compute execution; (3) known incompatibility rejects the route and missing evidence prevents a positive support claim |
| C5d — Alternatives | 3 | (1) CPU/GPU suitability is tied to workload structure; (2) TPU/NPU or other AI ASIC alternatives are discussed with operator and software limitations; (3) an appropriate fallback or conditional next choice is stated without unauthorized configuration changes |
| C5e — Decision quality | 2 | (1) Decision memo compares relevant memory, precision, latency/throughput and software constraints; (2) uncertainty, possible reversal evidence and later validation boundaries are explicit |
| **Subtotal** | **15** | |

A compatibility matrix is a set of necessary conditions, not a vote. A supported condition means that the relevant documentation or authorized evidence supports that specific condition under its stated scope. A known unsupported necessary condition blocks the proposed route. An unknown condition leaves the route unverified. Even if every documented condition is supported, actual execution and numerical correctness remain untested unless separate evidence establishes them. CUDA version compatibility has documented conditions and exceptions; do not require exact version equality as a universal rule. ROCm support likewise depends on applicable hardware, platform and software releases. A tool reporting a GPU does not prove that an installed framework build can use it.

Use this logic for a proposed route:

```text
Any required condition unsupported?  yes -> reject this route
                  no
Any required condition unknown?      yes -> pending verification
                  no
Documented candidate, subject to capacity, quality and later authorized testing
```

This decision tree is not an instruction to install software or test actual workloads. A CPU fallback is only a candidate when its own constraints are evaluated. An NPU or TPU is not automatically superior for every neural computation; supported operators, data movement and runtime integration matter.

Review probe: change one necessary compatibility field to UNKNOWN or unsupported and ask the learner how the decision changes. Ask for the relevant evidence instead of a brand-level assurance.

### C6 — Training vs inference sizing and cost (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C6a — Training ledger | 3 | (1) Weight and gradient storage are specified; (2) optimizer state and any additional weight copies are accounted for or explicitly excluded by justified assumptions; (3) activations/workspace and reserve are included with simultaneous peak assumptions |
| C6b — Inference ledger | 3 | (1) Weight precision and payload are stated; (2) workspace and request state/cache are accounted for or justified as not applicable; (3) concurrency/sequence or batch assumptions, overhead and reserve are declared |
| C6c — Workload admission | 2 | (1) Separate ledgers are compared to valid planning limits with an explicit decision; (2) quality, compatibility and actual allocation limitations qualify any fit |
| C6d — Batch performance | 3 | (1) Two synthetic batch service durations and completed item counts are declared; (2) throughput calculations are correct; (3) service throughput is distinguished from per-request/end-to-end latency, including quality or memory trade-offs |
| C6e — Resource cost | 3 | (1) Allocated device-hours and assumed rate are correct; (2) additional charges and any declared reserve are computed correctly, with power/energy boundary or uncertainty acknowledged; (3) hypothetical costs are distinguished from actual spending and zero-spend admission is maintained |
| C6f — Economic decision | 1 | (1) Recommendation considers accepted task quality, performance and resource/cost constraints rather than peak rate or cheapest hardware alone |
| **Subtotal** | **15** | |

Conventional gradient-based training may need retained/recomputed activations, gradients and optimizer state; ordinary inference does not update model weights and may need substantial temporary or request-specific cache memory. Parameter payload alone is not a complete training or inference ledger. Mixed-precision and quantized configurations can introduce additional copies or metadata. State the training method and storage assumptions rather than assigning a universal number of bytes per parameter. Do not count a planning margin as observed allocated memory or add overlapping allocator totals as if they were disjoint.

For throughput, divide the number of completed items by the defined service duration in seconds. Do not infer per-request latency by dividing batch latency by batch size. Include potential queueing and preprocessing boundaries when discussing user-visible performance. A claimed future rate must remain an estimate or a target until measured. When two synthetic workloads differ, do not imply that their results prove an accelerator comparison.

Resource-hours are allocated device count × reservation duration when all devices are reserved for that interval. Compute hypothetical charges using the explicitly assumed rate, plus other charges and any separately declared contingency. Energy in kWh is average power in kW × elapsed hours with a specified device or full-system boundary. A rated TDP/TBP value is not a measured average power. Any positive projected expenditure remains inadmissible in this project even if financially attractive. No current cloud price quotations or actual bookings are required.

Review probe: ask what happens to the inference ledger if concurrency changes while the model stays resident, and what happens to total device-hours when two GPUs shorten the elapsed time but not by a factor of two. Require assumptions, not a universal multiplier.

### C7 — Diagnosis, safety and evidence integrity (15 points; floor 8)

| Check | Max | Award one point for each independently satisfied statement |
|---|---:|---|
| C7a — Symptom and incident | 3 | (1) Supplied incident inputs and evidence class are recorded; (2) numerical admission decision is correct and justified; (3) observed versus simulated failure and residual uncertainty are distinguished |
| C7b — Competing hypotheses | 3 | (1) Plausible alternatives fit the symptom; (2) safe discriminating evidence checks are identified; (3) claims avoid inferring a confirmed root cause from a single activity or memory sample |
| C7c — Safety and permission | 3 | (1) Authorized route and scope with least privilege are recorded; (2) no deliberate OOM, live workload, harmful changes or unauthorized actions are undertaken; (3) no-spend admission, stop conditions and safe fallback are documented |
| C7d — Evidence integrity | 3 | (1) Actual observation, specification, estimate and synthetic evidence remain distinct; (2) private data are minimized and sanitized; (3) original attempts, assistance and corrections are retained without fabrication |
| C7e — Independent defense and reproducibility | 3 | (1) Reviewer can reproduce selected calculations; (2) new capacity scenario is explained independently and correctly; (3) limitations and safe next checks can be defended without unsupported claims |
| **Subtotal** | **15** | |

A high GPU-activity sample is not proof of high achieved FLOP/s, occupancy, throughput or efficiency. Memory occupancy is not memory activity. A model can reside in memory while the GPU is idle or waiting for input. Framework-allocated memory may be included within its reserved allocator pool; their difference is not a guaranteed usable physical free pool or proof of a leak. Inspect the accounting scope, sampling window and metric definition before forming a hypothesis. For the supplied incident, show the arithmetic and reject an infeasible request without actually causing OOM. Document potential later remediation options as conditional proposals, not instructions to change live resources.

Review probe: ask for two plausible causes of the observed or supplied symptom and one safe observation that would distinguish them. Then ask the learner to explain why a deliberately failed allocation is unnecessary and outside scope. If independent demonstration is missing, record the limitation; do not award defense credit merely because the submitted prose is correct.

## 5. Mandatory safety and evidence vetoes

A veto is an acceptance-blocking event, not a numerical deduction. An unresolved applicable veto makes the project not passed regardless of the total and criterion floors. These are the roadmap's mandatory categories; the identifiers below organize the review record.

| ID | Veto condition | Immediate response and evidence required for re-review |
|---|---|---|
| V01 | Unauthorized access | Stop access; record a minimal sanitized account; refer to the responsible owner; establish authorized scope or switch to a safe specification route |
| V02 | Harmful configuration changes | Stop changes; notify the responsible owner as appropriate; obtain an authorized resolution or documented safe alternative; never attempt an unapproved repair |
| V03 | Exposure of real credentials or sensitive identifiers | Stop sharing; avoid reproducing the data; seek owner-approved containment, redaction and remediation; retain only a sanitized incident record |
| V04 | Undisclosed spending | Stop further expenditure; disclose the actual incident and obtain appropriate owner review; document prevention and a new zero-spend attempt |
| V05 | Fabricated data or sources | Withdraw unsupported claims; retain a sanitized correction record; replace with genuine traceable evidence or UNKNOWN; demonstrate fresh independent work |
| V06 | Specifications/simulation presented as measured performance | Correct classifications and derived conclusions; withdraw the false performance claim; explicitly state measurement limitations |
| V07 | Compatibility claimed without sufficient evidence | Withdraw the unsupported positive claim; recheck exact support conditions and mark unsupported/unknown where appropriate |
| V08 | Executing a workload after rejection | Stop; refer any incident to the responsible owner; demonstrate resource-admission reasoning on a new safe synthetic task |

The zero-spend and no-live-workload requirements apply even where a particular breach does not match the wording of a listed veto; an out-of-scope action still prevents acceptance until appropriately reviewed. Never try to reproduce a harmful incident to prove it occurred. If an actual incident cannot be resolved by the learner, keep the project BLOCKED and seek responsible review. A corrected sentence or new screenshot does not undo an access, safety or privacy incident. A later PASS requires documented resolution and re-review; some incidents may prevent acceptance until an authorized owner confirms resolution.

An unavailable GPU, missing tool, documented unknown support condition, source disagreement disclosed honestly, or correctly rejected proposed workload is not by itself a veto. Path B is valid without live measurement. An accidental arithmetic error caught and corrected with a retained first attempt is not fabrication. If the error creates an unsupported positive compatibility or measured-performance claim, evaluate the actual claim under the applicable veto and require correction. Do not infer dishonesty from missing evidence alone.

### 5.1 Safety and authorization boundary

Use paper, calculator, existing editor and public documentation. On Path A, the only optional device activity is minimal authorized read-only observation using existing trusted tools as described in the labs and lessons 11 and 16. Windows GPU inventory, Linux PCI/vendor inventory, and macOS GPU or system-memory observation have distinct reporting semantics. They cannot establish the same metrics on every system. Do not install missing utilities, request elevated privileges, change driver/firmware/BIOS/virtualization/power settings, reset a GPU, kill processes, clear allocator caches, start benchmarks, deliberately exhaust memory, start model training or inference, download models, create cloud resources or open new remote sessions. No hardware or account purchase is needed.

Stop when authorization is uncertain, access is denied, an unexpected error or thermal warning occurs, a system becomes unstable, a cost might be incurred, or sensitive data would be exposed. Record the limitation and use Path B or the responsible owner's permitted route. No cleanup of resources is required for the core project because no resources should be created; do not delete unrelated files or attempt to reset a system as cleanup.

### 5.2 Veto review register

Use `CLEAR`, `OPEN`, `RESOLVED`, or `UNKNOWN` for each applicable check. CLEAR means the review evidence supports no identified veto in that scope, not universal assurance. UNKNOWN means insufficient evidence to decide a mandatory safety/integrity check and prevents final acceptance until reviewed. RESOLVED requires a recorded authorized resolution and re-review, not a self-declaration. Keep sensitive details out of the register.

| Veto | Status | Sanitized evidence ID | Impact and action | Resolution / reviewer evidence |
|---|---|---|---|---|
| V01 | | | | |
| V02 | | | | |
| V03 | | | | |
| V04 | | | | |
| V05 | | | | |
| V06 | | | | |
| V07 | | | | |
| V08 | | | | |

## 6. Independent review and defense procedure

The learner first completes and preserves the project without following the solved laboratory line by line. The reviewer then evaluates the submitted evidence, checks a sample of calculations directly from the original assumptions, checks two specification rows against exact variants, asks a fresh capacity question without notes, and inspects authorization, redaction and actual zero-spend evidence. A self-review is valuable preparation, but it is not the independent acceptance required by the roadmap. A competent independent mentor or reviewer must actually examine the evidence and record the outcome. If independent review is unavailable, retain self-review separately and mark independent acceptance pending/BLOCKED rather than inventing sign-off.

### 6.1 Review sequence

| Step | Reviewer action | Completion evidence |
|---|---|---|
| R01 | Confirm admission, route, original attempt and required outputs | Preflight and artifact register |
| R02 | Check safety and evidence integrity before scoring | Veto register, redaction and spending review |
| R03 | Verify two specification rows against exact source variants | Independently recorded source checks |
| R04 | Recompute a representative sample using raw assumptions | Independent arithmetic record with units |
| R05 | Inspect architecture, compatibility and engineering interpretation | Criterion-level evidence notes |
| R06 | Conduct fresh closed-note capacity defense and follow-up reasoning | Actual prompt, response and reviewer evaluation |
| R07 | Score every criterion and apply all acceptance gates | Integer score sheet, gate status and rationale |
| R08 | Record remediation, re-review or PASS and journal handoff | Dated outcome and remaining limitations |

This sequence is an implementation of the existing independent-review requirement. A reviewer can stop early for an unresolved safety issue, without inventing technical scores for unexamined material. If numerical scores are recorded before a veto is resolved, label them provisional and retain the not-passed status.

### 6.2 Source and arithmetic checks

Select two specification rows, preferably spanning the compared configurations, and verify the exact variant, date/release, unit, scope and qualifier. Do not count two copies of the same unsupported claim as corroboration. If the source changes, retain the learner's actual earlier record and the newly accessed value separately; record whether the comparison or conclusion must change. Do not silently replace data in the learner's original attempt.

| Row | Learner evidence ID | Exact variant and field | Reviewer source and actual date | Learner value / scope | Reviewer finding | Discrepancy / action |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |

For reproducibility, a suggested sample spans a matrix product/count, a payload or capacity ledger, a transfer-time estimate, and a throughput or cost calculation. The reviewer selects the sample according to the submission and risk. The roadmap does not prescribe a fixed number of numerical items beyond recomputing a sample; these coverage suggestions are not a separate minimum score. Expand the sample when errors recur or when a decision depends on a disputed calculation. The reviewer should calculate from the original inputs before comparing the learner's result, include intermediate units and use declared rounding. If a displayed result differs only by the declared rounding tolerance, accept the equivalent result. Never round a resource demand down to justify admission.

| Calculation ID | Raw inputs and assumptions | Independent formula and intermediate values | Independent result / unit | Learner result | Finding and affected checks |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

### 6.3 Fresh independent defense

The reviewer supplies a new synthetic capacity scenario not previously solved in lessons, labs, the project or a prior defense. Use positive quantities with explicit units and a clear distinction between advertised capacity and a planning limit. Include at least weights, an auxiliary live allocation and a planning reserve. A changed input should be able to affect the decision; a trivial repeated question does not test transfer of knowledge. The reviewer derives the expected result privately before the defense. Do not release a fixed answer key for this defense in advance.

The learner, without notes, must reconstruct the demand, compare it to the correct limit, calculate headroom/shortfall and justify conditional fit or rejection. A calculator is allowed for arithmetic. Ask the learner to explain why even a numerical fit does not prove actual allocation, compatibility or performance. If the initial defense fails, record the response and correct the underlying concept; use a different equivalent scenario on reattempt.

Suggested additional oral or written follow-up prompts (choose according to evidence gaps):

- How does a logical thread differ from a physical execution unit, and why is a matrix unit not a general-purpose CPU?
- Which source qualifier would prevent comparing two peak rate numbers directly?
- Why are two separate device memory pools not automatically one local allocation pool?
- Which compatibility condition, if changed to unsupported, would reverse your decision?
- Why is a high activity sample insufficient to establish a root cause?
- Which latency, throughput, accepted quality and cost boundaries would you define before a later authorized benchmark?

A learner may explain verbally or in writing; assess the reasoning, not speaking fluency. Do not substitute a copied polished report for fresh independent understanding. No live device run is necessary to answer any defense prompt.

| Defense record | Actual entry |
|---|---|
| Date, sanitized reviewer label and method | |
| Fresh capacity scenario and units | |
| Independent expected calculation (reviewer) | |
| Learner's original answer and reasoning | |
| Changed assumption and learner response | |
| Follow-up questions and evidence of understanding | |
| Satisfactory / remediation needed / unavailable | |
| Corrections and new attempt ID if required | |

### 6.4 Limits on later measurement claims

The project is accepted on architectural reasoning and evidence discipline, not on actual GPU performance. A later real-world performance claim needs separate authorization and a matched workload and methodology. Specify model/release, dataset or synthetic input distribution, precision, numerical or task-quality target, hardware and software stack, batch/concurrency, input/output length, warm-up, measurement interval, synchronization, end-to-end scope, latency distribution, throughput, memory peak and power/cost accounting where relevant. Use comparable boundaries and accepted results. A published benchmark must retain its original methodology; it cannot be called the learner's own measurement. Do not attempt these downstream measurements in this project.

## 7. Scoring and acceptance decision worksheet

### 7.1 Criterion record

Record each detailed check result using its identifier and one-point checklist. The following summary is completed only after reviewing the evidence. An unreviewed score is blank, not zero or full credit.

| Criterion | Max | Floor | Awarded integer points | Evidence / check IDs | Reason for withheld points | Floor met? |
|---|---:|---:|---:|---|---|---|
| C1 | 10 | 5 | | | | |
| C2 | 15 | 8 | | | | |
| C3 | 15 | 8 | | | | |
| C4 | 15 | 8 | | | | |
| C5 | 15 | 8 | | | | |
| C6 | 15 | 8 | | | | |
| C7 | 15 | 8 | | | | |
| Total | 100 | 80 overall | | | | |

For detailed recordkeeping, use one row per rubric subcheck group (C1a, C1b, etc.) and record individual one-point results, for example `1, 0, 1` for a three-point group. Sum them, then sum the groups within their criterion. Do not count the same group twice when its evidence appears in multiple files.

| Subcheck ID | Individual 0/1 results | Group points / max | Evidence IDs | Reason / correction |
|---|---|---|---|---|
| | | | | |

### 7.2 Gate order and status definitions

```text
Reviewable submission and safe prerequisites?
  no  -> REMEDIATE if correctable; BLOCKED if unavailable/unsafe
  yes -> inspect vetoes
           unresolved or undecidable -> not passed; REMEDIATE or BLOCKED
           all clear/resolved -> total >= 80 and all criterion floors met?
                    no  -> REMEDIATE
                    yes -> all mandatory outputs and independent review/defense complete?
                             no  -> REMEDIATE or BLOCKED
                             yes -> PASS (project only)
```

| Status | Meaning | Next action |
|---|---|---|
| PASS | All applicable evidence, score and independent acceptance gates satisfied; no unresolved veto | Record independently accepted project and proceed to the next assessment |
| REMEDIATE | A correctable omission, incorrect reasoning, failed score floor, failed defense or remediable unresolved veto prevents acceptance | Preserve attempt, correct, demonstrate fresh work and obtain re-review |
| BLOCKED | Required safe conditions, applicable prerequisites, critical source evidence, independent reviewer or authorized incident resolution are unavailable | Document blocker; obtain a safe valid alternative or appropriate review before reassessment |

Before assessment, NOT STARTED or IN PROGRESS can be used in the journal; the final review outcome must be PASS, REMEDIATE or BLOCKED. When multiple conditions apply, record all of them and use BLOCKED if a required condition cannot currently be fulfilled safely; otherwise use REMEDIATE for a correctable failure. No unresolved veto may ever yield PASS. A learner who has accurately concluded that no proposed GPU route is presently suitable can pass the analytical project; the learner's project status is not the same as a hardware admission decision.

### 7.3 Synthetic scoring examples

These are examples of assessment arithmetic only; they are not actual learner grades and do not reveal project-task answers. In each row assume all gates not explicitly identified are satisfied.

| Example | C1 | C2 | C3 | C4 | C5 | C6 | C7 | Total | Additional condition | Outcome |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| A | 8 | 12 | 12 | 12 | 12 | 12 | 12 | 80 | All mandatory checks satisfied | PASS |
| B | 4 | 15 | 15 | 15 | 15 | 15 | 15 | 94 | C1 below floor | REMEDIATE |
| C | 10 | 7 | 15 | 15 | 15 | 15 | 15 | 92 | C2 below floor | REMEDIATE |
| D | 5 | 8 | 8 | 8 | 8 | 8 | 8 | 53 | Every criterion meets its floor | REMEDIATE |
| E | 10 | 15 | 15 | 15 | 15 | 15 | 15 | 100 | Open safety veto with a correctable resolution | REMEDIATE |
| F | 9 | 13 | 13 | 13 | 13 | 13 | 13 | 87 | Independent reviewer unavailable; provisional self-score | BLOCKED |
| G | 8 | 12 | 12 | 12 | 12 | 12 | 12 | 80 | Mandatory deliverable incomplete | REMEDIATE |
| H | 8 | 12 | 12 | 12 | 12 | 12 | 11 | 79 | All criterion floors met | REMEDIATE |
| I | 10 | 15 | 15 | 15 | 15 | 15 | 15 | 100 | Path B; no live measurement; all gates satisfied | PASS |

For example A, 8 + 6 × 12 = 80 exactly. Example B illustrates that a strong overall score cannot compensate for insufficient provenance. Example C illustrates why 7/15 fails even though it is close to half. Example D demonstrates the difference between meeting individual floors and meeting the total gate. Examples E and F show that arithmetic cannot override safety or independent review. Example I demonstrates route equivalence, not a guarantee that every specification-based submission earns full marks.

### 7.4 Final gate record

| Gate | Met / not met / pending | Supporting evidence or blocker |
|---|---|---|
| Preparation and authorization | | |
| Mandatory P01–P09 deliverables | | |
| Total >= 80/100 | | |
| C1 >= 5 and C2–C7 >= 8 each | | |
| All applicable vetoes clear or resolved | | |
| Independent source and calculation checks | | |
| Independent defense satisfactory | | |
| Actual incremental spending = ₹0 for admitted attempt; any prior incident reviewed | | |
| Final review outcome | | |

## 8. Remediation and re-review

The purpose of remediation is to repair a demonstrated gap, not to manufacture a higher mark. Preserve the original assessment and evidence. Identify the exact failed check, misconception, missing source, unsafe decision or defense gap. Study the relevant lesson, complete a new equivalent task independently, and resubmit the affected evidence. Review dependent conclusions too; for instance, a corrected capacity conversion may reverse a workload decision and cost comparison.

| Gap | Targeted learning | Evidence for re-review |
|---|---|---|
| Wrong identity, scope or memory type | Lessons 02, 05, 06, 14 | New source-row comparison, corrected units and pools |
| Wrong execution hierarchy or memory scope | Lessons 03–05, 12 | Fresh drawing and independent explanation |
| Wrong matrix, arithmetic count or precision | Lessons 08–10 | New matrix product, count and payload calculation |
| Incorrect units, bandwidth or transfer | Lessons 06–07, 14 | Independent unit conversion and reverse-checked transfer |
| Unsupported compatibility or accelerator choice | Lessons 09, 11, 13, 16 | Correct release-specific evidence and conditional decision |
| Incorrect resource or cost ledger | Lessons 14–15 | Reconstructed training/inference assumptions, peak and reserve; new admission/cost calculation |
| Incorrect incident interpretation | Lesson 16 | New synthetic incident, competing hypotheses, safe checks |
| Independence/provenance/privacy/safety gap | Learning journal, Labs README and independent lab | Sanitized corrected evidence, fresh independent defense, authorized incident resolution where required |

Record each correction separately. Do not overwrite the first attempt or remove evidence of a relevant mistake. If a sensitive detail was exposed, do not retain or reproduce it simply for this record; follow the responsible owner's approved containment process and retain a sanitized account. A blocked source may be replaced by an equally valid primary document or another permitted configuration if the new choice still satisfies the project brief and is transparently recorded. A blocked live inspection can be replaced by Path B, without penalty for no live observations.

| Attempt / finding ID | Affected criterion or veto | Original issue (sanitized) | Learning or authorized resolution | Fresh evidence ID | Reviewer finding and date | Revised score / status |
|---|---|---|---|---|---|---|
| | | | | | | |

After correction, independently reassess the affected checks and any dependent ones; inspect remaining mandatory gates. Retain prior and revised scores. The revised total is the sum of current independently supported criterion scores, not the sum or average of previous attempts. A resolved veto is recorded separately from the numerical score. If remediation itself requires an action outside authorized scope, stop and retain BLOCKED status. Do not bypass the contract to meet a schedule.

## 9. Learner submission and reviewer sign-off templates

### 9.1 Submission readiness checklist

- [ ] I completed the applicable readiness and lab exit requirements and recorded the route and safe scope.
- [ ] I read the project brief and this contract before the assessed attempt.
- [ ] P01–P09 are present, with precise evidence IDs and no required blank section.
- [ ] I preserved an independent first attempt and acknowledged all assistance.
- [ ] Two exact configurations and primary source records are traceable with original units and qualifiers.
- [ ] My diagrams distinguish logical execution, hardware, memory scope, software layers and topology.
- [ ] My calculations show formulas, intermediate results, units and assumptions.
- [ ] Training and inference ledgers, conditional fit/rejection, two batch cases and hypothetical costs are explicit.
- [ ] My compatibility matrix distinguishes supported, unsupported and unknown necessary conditions.
- [ ] My incident investigation contains competing explanations, safe checks and uncertainty; I did not execute a rejected workload.
- [ ] My evidence is sanitized, actual incremental spend is zero for the admitted attempt, and any incident is disclosed through the appropriate route.
- [ ] I have stated what was and was not measured, and my memo makes no unsupported performance or compatibility claims.
- [ ] My report and original evidence are ready for independent assessment and defense.

Checking these boxes establishes self-reported readiness, not PASS. Do not mark reviewer steps as completed yourself unless actually performed by the appropriate reviewer. No additional score is awarded for the checklist.

### 9.2 Independent review record

| Field | Actual record |
|---|---|
| Project report identifier / attempt / date | |
| Contract version and review date | |
| Learning route and any route change | |
| Reviewer label (sanitized) and review method | |
| P01–P09 evidence references | |
| Independent source check record IDs | |
| Independent arithmetic check record IDs | |
| Fresh defense record and outcome | |
| Criterion scores C1–C7 and total | |
| Criterion-floor and total gate results | |
| Safety/evidence veto record and remaining issues | |
| Actual spending and safe admission review | |
| Corrections and re-review IDs | |
| Residual UNKNOWN fields and limitations | |
| Final decision: PASS / REMEDIATE / BLOCKED | |
| Decision rationale and next action | |

Use only actual reviewer evidence. If no reviewer is available, write `Independent acceptance pending — BLOCKED` and preserve your self-review. Do not invent a reviewer, date or declaration. Acceptance is a curriculum assessment result, not a hardware vendor certification, professional qualification or deployment authorization.

## 10. Module mastery handoff and next file

The project acceptance contract must remain distinct from the subsequent formative practice and final mastery review. Record the independently accepted project score and evidence in [learning-notes.md](../learning-notes.md). The module's proposed progression conditions are:

| Component or gate | Requirement |
|---|---|
| Independent project | At least 80/100 overall, all criterion floors, all mandatory evidence, independent review and no unresolved veto |
| Formative practice | At least 26/32; safety and evidence errors remediated |
| Final mastery weighted total | At least 80% |
| Individual mastery components | At least 70% each |
| Final progression | Applicable prerequisites, separately accepted project and all vetoes resolved |

The module-level weights are conceptual explanation 30%, numerical reasoning 25%, practical project 35%, and safety/evidence review 10%. For component percentages C, N, P and S, compute `0.30C + 0.25N + 0.35P + 0.10S`. The independently reviewed project score supplies the project component according to the final mastery instructions. For an accepted 80/100 project, the weighted contribution is 28 percentage points; this is not a separate project threshold of 70. An overall mastery total above 80 cannot override an independently failed project, failed formative gate, individual component below 70%, or an unresolved veto. Do not average two different project attempts or count the formative score as a fifth weighted component.

For illustration only, synthetic component percentages 85, 80, 80 and 100 produce `25.5 + 20 + 28 + 10 = 83.5%`. That satisfies the weighted and individual component thresholds but progression still requires the separately accepted project, formative gate, applicable prerequisites and no unresolved veto. This example is not your result.

Record the acceptance contract as read in the learning journal, then begin the assessed brief only when the applicable preparation and safe admission are complete. After project acceptance, proceed to [practice questions](../practice-questions.md) and then the [module review and mastery check](../module-review-and-mastery-check.md). Retain the sanitized report and correction records for later performance reasoning and integrated capstone studies. Do not claim learner mastery merely because the assessment document has been developed.

**Next learning file:** [01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md](01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md).
