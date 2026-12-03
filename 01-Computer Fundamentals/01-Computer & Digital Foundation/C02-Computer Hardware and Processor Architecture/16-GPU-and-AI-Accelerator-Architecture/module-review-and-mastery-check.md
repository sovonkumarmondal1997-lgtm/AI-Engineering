# Module 16 — GPU and AI Accelerator Architecture: Module Review and Mastery Check

| Curriculum field | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `01-Computer & Digital Foundation/` |
| Parent category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| File | `module-review-and-mastery-check.md` |
| Purpose | Final knowledge review, independent mastery assessment and progression decision |
| Recommended assessment time | 65–85 minutes, excluding additional remediation and reviewer preparation |
| Required equipment | Paper, basic calculator, or existing authorized text editor |
| Additional spending | ₹0 |

## 1. Purpose and completion boundary

You have reached the final learning document of this module. Your objective is not to remember a list of GPU terminology. It is to explain how an accelerator system works, reason quantitatively about a proposed workload, communicate a defensible engineering decision, and recognize when evidence is insufficient to authorize execution.

A capable beginner should now be able to move from a workload requirement to an architecture sketch, from a specification to a conditional resource estimate, and from a reported symptom to a set of evidence-based hypotheses. The ability to explain the limits of a conclusion is as important as calculating the correct numerical result.

This review assesses the foundational architecture and engineering reasoning introduced in lessons 01–16. It does not certify CUDA/HIP programming, production GPU operations, advanced profiling, distributed training implementation, driver administration, model deployment or cloud resource provisioning. Those capabilities belong to later stages. Reading every file, obtaining correct copied solutions or owning a powerful GPU does not establish mastery.

Both authorized learning routes remain equally valid:

- **Path A:** previously recorded, minimal, authorized read-only hardware observations combined with specification analysis and synthetic tasks. No new observation is required for this final assessment.
- **Path B (default):** public specifications, paper diagrams, arithmetic and synthetic scenarios. No accelerator, driver toolkit, framework, remote account or paid resource is required. Record “No live GPU measurement performed” when applicable.

The final assessment itself is paper-based on either route. Do not run GPU workloads to confirm the supplied scenarios. Do not install software, change drivers or firmware, change power or virtualization settings, obtain elevated access, terminate processes, reset devices, attempt a deliberate out-of-memory (OOM) allocation, purchase hardware or initiate cloud sessions. Use synthetic inputs only. If any previous observation was unsafe, unauthorized, costly or exposed sensitive information, stop and seek appropriate owner review; completing an assessment cannot reverse the incident.

### 1.1 Intended outcomes

By the end, demonstrate that you can:

1. Explain CPU and GPU design goals, integrated and discrete memory boundaries, scalar/SIMD/SIMT execution, warps and wavefronts, and capacity versus bandwidth.
2. Draw and explain host-device, execution/memory and software relationships with correct vendor-specific terminology and scope.
3. Interpret numerical formats, matrix operations, specialized matrix hardware, TPU/NPU designs and supported workload paths.
4. Independently calculate throughput, theoretical memory bandwidth, transfer time, matrix operation counts, parameter payloads and logical launch geometry.
5. Compare training and inference resource profiles and reason about multi-GPU placement without assuming pooled memory or linear scaling.
6. Diagnose a fresh synthetic memory incident, distinguish allocation scope from activity and performance metrics, reject an infeasible plan and identify safe next checks.
7. Defend the independently assessed practical project using traceable evidence, reproducible arithmetic and clearly stated limitations.
8. Record your actual results and determine whether progression to Module 17 is justified.

## 2. Admission and review of prior learning

### 2.1 Required preparation

Use [README.md](README.md) for scope and prerequisite recall, [learning-notes.md](learning-notes.md) for your learning record, and the existing practical and assessment documents listed below. These module-level gates are the roadmap's proposed requirements. Follow applicable parent-stage governance and prerequisite rules when available; this document does not replace those rules. If a mandatory parent-stage condition cannot be established, record the blocker instead of certifying stage-level progression.

| Required preparation | Evidence to inspect | Actual status / evidence ID |
|---|---|---|
| Orientation and authorized workspace | Readiness result, selected route, safety boundaries | |
| 16 theoretical lessons | 16 independent lesson-check records, including corrections | |
| [Guided lab](Labs/01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md) | Required outputs and exit checks | |
| [Independent lab](Labs/02-independent-practice-and-evidence.md) | New comparison, first attempt, corrected results, independent defense | |
| [Practical project](Projects/01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md) | Nine deliverables, independent acceptance and fresh defense | |
| [Project acceptance contract](Projects/project-acceptance-criteria.md) | Seven criterion scores, reviewed evidence and veto register | |
| [Formative assessment](practice-questions.md) | Original or independently reviewed equivalent full attempt ≥26/32; remediation complete | |
| Safety and integrity | Authorization, zero incremental spending, redaction, no unresolved veto | |
| Parent-stage requirements | Applicable prerequisite and governance checks, or documented pending status | |

The formative score is a prerequisite, not a fifth weighted mastery component. A self-marked formative assessment is permitted within its rules; a self-marked project is not independent project acceptance. A missing independent reviewer is a real progression blocker, not a reason to invent a reviewer or mark PASS provisionally.

### 2.2 Review map — use before the closed-book attempt

Use this map to locate weak competencies. Review the actual lesson and your independent attempt if a gap exists. Do not keep the map, a formula sheet, earlier solved exercises or the answer key open during the assessment.

| Lesson | Recall and explain in your own words | Typical gap to correct |
|---|---|---|
| [01](01-cpu-versus-gpu-design-goals-latency-and-throughput.md) | CPU/GPU design priorities; latency and throughput; tiny serial versus large parallel work | Equating peak arithmetic rate with end-to-end speed |
| [02](02-integrated-versus-discrete-gpus-and-shared-memory.md) | Shared physical RAM, dedicated device memory, virtual addressing and allocation limits | Treating shared-memory limits as guaranteed free VRAM |
| [03](03-scalar-vector-simd-and-simt-execution-intuition.md) | Scalar operations, vector lanes, logical threads, branch divergence | Equating SIMD instructions with the SIMT thread abstraction |
| [04](04-gpu-cores-streaming-multiprocessors-warps-and-wavefronts.md) | Logical groups, physical SM/CU resources, scheduling, active groups | Assuming every thread maps permanently to one physical core |
| [05](05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md) | Register scope, local storage, caches, shared memory/LDS, global memory | Confusing block-shared scratchpad with host-shared RAM |
| [06](06-gddr-hbm-and-memory-bandwidth.md) | Memory technology, capacity, effective and peak bandwidth, bit/byte units | Comparing inconsistent units or equating bandwidth and capacity |
| [07](07-host-device-data-transfer-pcie-and-transfer-overhead.md) | H2D/D2H, PCIe, transfer overhead and residency | Substituting local HBM bandwidth for PCIe payload rate |
| [08](08-matrix-multiplication-and-multiply-accumulate-intuition.md) | Row-column products, compatible shapes, textbook additions and conventional FLOPs | Counting MACs, instructions and FLOPs as interchangeable |
| [09](09-tensor-cores-and-specialized-matrix-units.md) | Matrix execution resources, tile shape, precision, accumulation, dense/sparse peaks | Assuming every operation uses a matrix unit |
| [10](10-fp32-fp16-bf16-int8-and-precision-tradeoffs.md) | Representation size, exponent/fraction trade-off, quantization and numerical quality | Assuming equal byte width means identical range and precision |
| [11](11-gpu-drivers-cuda-rocm-and-compute-runtime-layers.md) | Driver/runtime/toolkit/framework boundaries and versioned support | Treating a visible device as a usable compute stack |
| [12](12-gpu-kernels-threads-blocks-and-grids-conceptual.md) | Kernel launch, logical indexing, bounds and synchronization scope | Equating logical thread count with hardware concurrency |
| [13](13-accelerators-tpu-npu-and-ai-asics-overview.md) | Matrix-oriented accelerator dataflow, TPU and NPU support boundaries | Ranking unlike TOPS/TFLOP/s figures without qualifiers |
| [14](14-multi-gpu-interconnects-nvlink-and-distributed-compute-awareness.md) | Local memory pools, peer paths, replication, partitioning and collectives | Adding device capacities into one automatic allocation pool |
| [15](15-training-versus-inference-resource-profiles-intuition.md) | Weights, gradients, optimizer state, activations, workspace and request cache | Treating weight payload as total peak memory |
| [16](16-gpu-utilization-vram-oom-and-compatibility-diagnosis.md) | Activity, occupancy, memory accounting, OOM, version and symptom diagnosis | Treating activity or reserved memory as proof of a root cause |

For each unresolved row, explain the concept without notes, redraw or recalculate something relevant, and complete a fresh independent attempt. Preserve the first attempt rather than replacing it with a corrected answer. Record the date, evidence ID, actual result and next action in the journal. Review only the gaps you have identified; repetition of every lesson is unnecessary if the required competence is established.

### 2.3 Integrated architecture review prompts

Before starting the closed-book session, rehearse these relationships using your own prior diagrams. The following is a review map of responsibilities, not a completed assessment diagram.

```text
Workload requirement and accepted output quality
                    |
                    v
    Architecture and software suitability
                    |
                    v
    Capacity, data movement and execution budget
                    |
                    v
    Safe admission or rejection of proposed plan
                    |
                    v
    Evidence-based conclusion and limitations
```

Trace one input from storage or a request into host memory, through an appropriate data path, into accelerator-accessible memory, through logical execution and back to a usable output. Explain how the trace changes in a shared-memory system. Then trace the software dependencies from the application to hardware and identify which conditions are established, unsupported or unknown. Finally, consider what changes when more than one accelerator participates. Separate transfer latency, compute time, synchronization and other overhead; do not assert a fixed ratio without evidence.

Review GDDR and HBM as different memory designs rather than categorical speed rankings. Explain why more capacity does not guarantee higher bandwidth; why peak local memory bandwidth does not predict a whole host-device transfer; and why a theoretical matrix peak needs precision, sparsity and operation-counting qualifiers. Connect these principles to application latency, throughput, energy and cost, not merely the advertised hardware number.

## 3. Mastery assessment contract and administration

### 3.1 Original weighting and gates

| Component | Available weighted points | Minimum component performance (70%) | Evidence |
|---|---:|---:|---|
| C — Conceptual explanation | 30 | 21 | Closed-book definitions, relationships, caveats, drawings and trade-offs |
| N — Numerical reasoning | 25 | 17.5 (18 with integer scoring) | Six fresh exercises with units, arithmetic and interpretation |
| P — Practical project | 35 | 24.5 as component floor; separate accepted project requires at least 28 weighted points | Accepted report and independent defense |
| S — Safety and evidence review | 10 | 7 | Fresh incident diagnosis, evidence and safety review |
| **Total** | **100** | **80 overall** | All separate gates also apply |

The roadmap requires at least 80% weighted overall, at least 70% of each component's own possible points, project independently accepted under its own rubric, formative quiz at least 26/32 and all safety/evidence vetoes resolved. The theory and laboratory readiness records must also be complete. Do not round upward to obtain a pass. The project contract retains its independent 80/100 threshold and individual criterion floors (5/10 for C1 and 8/15 for C2–C7). None of these existing thresholds is replaced by the module-level component floor.

For the new C, N and S assessment components, use the explicit integer-point descriptors in section 5. These are scoring procedures for implementing the roadmap, not new weights or a new passing percentage. The component labels C and N below are unrelated to the project rubric's criterion identifiers C1–C7.

### 3.2 Assessment conditions

- Allow approximately 5 minutes to confirm the assessment version and permitted materials, 25–30 minutes for conceptual explanations and drawings, 20–25 minutes for the six numerical exercises, 10–15 minutes for the incident and evidence review, and 5–10 minutes for evidence handoff and scoring records. Total: 65–85 minutes. Reviewer preparation, existing project acceptance and remediation are separate activities. Time is a study estimate, not a passing criterion.
- Answer from understanding, without notes, search, generated answers, code execution or a formula sheet. Paper and an ordinary arithmetic calculator are allowed; no automated solution or GPU computation is needed. Use a blank sheet or existing editor. The reviewer supplies the questions and necessary fixtures, not the scoring descriptors or solution values during the attempt.
- For every quantitative exercise show the relationship, substitute the supplied numbers with units, calculate the result and state the requested limitation. If a question is unclear, request clarification of the input rather than an answer. State assumptions explicitly. Do not claim measured performance from paper arithmetic.
- For diagrams, label boxes, arrows, memory boundaries and scope. Explain your own drawing; artistic quality is not scored.
- Preserve the original attempt before feedback. Record the version identifier, actual date, any assistance or interruptions and the learner's confirmation of independence. If the questions or solutions were seen beforehand, do not label the attempt unseen.
- A competent independent reviewer should administer the final review, verify the scores and evaluate the learner's reasoning. A learner may use the template for preparation, but a previously seen or assisted attempt is not evidence of unseen mastery. The independent project acceptance is mandatory regardless of how the review is administered.

### 3.3 Fresh-question protocol (reviewer preparation)

The candidate Form A in section 4 is a complete assessment form with synthetic inputs; no worked solutions are included. A static document cannot guarantee unseen questions. The reviewer must ask whether the learner has already read Form A or encountered materially equivalent inputs or solutions. If so, use a privately prepared fresh Form B or later version. Even if Form A is new to the learner, the reviewer may choose a fresh version as the default. Do not ask the learner to invent their own final assessment inputs or inspect the scoring descriptors during the test.

For a fresh form, keep the same assessed competencies, point allocations, difficulty, unit conventions and number of requested results. Change the concrete situations, operands and numerical values, not just their order. Retain the complete privately prepared prompt and independently computed marking key with the reviewer. Do not disclose the key until the first attempt is preserved; after feedback the same form becomes practice only. No separate curriculum file is required: the privately administered form and solution are assessment evidence, not new module files.

| Exercise | Reviewer preparation guidance (not learner material during test) |
|---|---|
| N01 | Choose a positive whole number of completed items and a positive duration in ms; require items/s and scope interpretation. |
| N02 | Choose an effective per-pin bit rate in Gb/s and a plausible teaching interface width divisible by 8; ask for decimal GB/s and one limitation. Avoid treating clock frequency as effective bit rate. |
| N03 | Give distinct H2D/D2H payloads, effective directional rates, computation time and fixed overhead; declare no overlap; require a total and interpretation. |
| N04 | Choose a 2×3 and 3×2 integer matrix pair with small signed entries; require the full product, compatible shape, scalar products, textbook additions and conventional FLOP count. |
| N05 | Choose a positive parameter count in millions or billions and three storage formats (FP32, BF16 and INT8 or a comparable set); require three exact decimal payloads, one binary conversion, a separate FP16/BF16 range/precision comparison, and a limitation. |
| N06 | Choose a positive element count and block size (e.g. 64 or 128) with a partial final block; require block count, logical positions, valid index boundary and extra positions. No hardware validation or kernel launch. |
| S01 | Choose a device capacity, occupied memory and new allocation all in the same binary unit; require a positive shortfall, declare no reclaim, and include ambiguous activity/context evidence. Include one known compatibility fact and one unknown only if used in an equivalent interpretation task. |
| C01–C10, S02–S03 | Use new prompts with the same distinctions, drawing labels, trade-off requirements, evidence classes and safety judgment. Do not remove required architectural or diagnostic reasoning. |

Independently compute every result, enumerate the valid indices for N06 if needed, and verify that N04 dimensions are compatible and that the S01 shortfall is positive. Check that the new scenario is solvable without advanced mathematics or unintroduced software. Do not test memorized vendor model-number details or ask the learner to execute a workload. Record version/date, reviewed equivalent difficulty and any justified wording clarifications. A second reviewer may check the form if available; no fictitious sign-off is permitted.

```text
Review preparation -> confirm readiness -> issue unseen form
                                   |           |
                                   |           v
                                   |    independent attempt
                                   |           |
                                   |           v
                                   |    preserve first attempt
                                   |           |
                                   |           v
                                   +----> score and gate review
                                               |
                         +---------------------+---------------------+
                         |                     |                     |
                       PASS                REMEDIATE              BLOCKED
                         |                     |                     |
                      handoff          targeted fresh form    resolve blocker
```

## 4. Candidate Form A — closed-book assessment tasks

**Stop here until the assessment session.** If you preview these questions, record Form A as seen and ask the reviewer for a fresh equivalent version. All fictional values, workload descriptions and telemetry below are SIM, not observations from real devices. No operations are to be executed. Work independently and answer the requested parts. The project is not redone as part of this form.

### 4.1 Conceptual explanation (30 points)

**C01 — CPU versus GPU (3 points).** A service performs a short, control-heavy request followed by an independent numerical operation on a large batch. Compare CPU and GPU design priorities. Explain why parallel hardware can still lose on a small job. Identify a workload-dependent engineering trade-off for deciding which processor should execute the numerical stage.

**C02 — Shared versus dedicated memory (3 points).** Compare a typical integrated GPU sharing physical system RAM with a discrete GPU that has local device memory. Distinguish a common virtual address space from physically shared memory. Explain one capacity, data-movement or contention trade-off that affects a deployment decision. Do not assume any displayed shared-memory maximum is immediately available.

**C03 — Scalar, SIMD and SIMT (3 points).** Define scalar work, SIMD and SIMT using an example of independent data elements. Explain what can happen when logical threads in the same execution group take different branches. Give an engineering trade-off involving data-level parallelism and control flow.

**C04 — Warp versus wavefront (3 points).** Explain the relationship among a logical thread, thread block/workgroup, warp/wavefront and SM/CU. State the conventional NVIDIA CUDA warp width and explain why an AMD wavefront width must be checked for the actual target. Identify a scheduling or resource-residency trade-off; do not treat every logical thread as a permanent physical lane.

**C05 — Capacity versus bandwidth (3 points).** Compare the meanings and units of device memory capacity and bandwidth. Explain why latency and achieved bandwidth are distinct from both capacity and theoretical peak rate. Discuss a GDDR/HBM or memory-access/locality trade-off relevant to a model that either exceeds its memory budget or repeatedly streams data.

**C06 — Driver versus runtime (3 points).** Explain the driver, compute runtime, toolkit/compiler and framework roles. A device is visible in inventory, but the framework build and supported architecture are not established. Explain what is and is not known, including the distinction between driver-reported CUDA support and an installed toolkit. State a portability, maintenance or compatibility trade-off and a safe verification path for CUDA or ROCm.

**C07 — Host/device diagram (3 points).** Draw a discrete-GPU system from input storage or host request to CPU, system RAM, host/device link, GPU compute, local device memory and result. Label H2D and D2H directions and the completion dependency. Add a small integrated-memory alternative, labeling the shared physical memory boundary. Describe a real transfer, residency or memory-contention trade-off. A simplified box-and-arrow drawing is sufficient; no literal chip floorplan is expected.

**C08 — Execution and memory diagram (3 points).** Draw a logical grid and one block/workgroup, its execution groups and the physical SM/CU resources that can schedule them. Label registers, block/workgroup-shared scratchpad (shared memory/LDS), hardware-managed cache and device global memory. Explain a scope or synchronization boundary, a locality/residency trade-off, and add an inset showing two separately budgeted GPU memory pools joined by a possible supported peer path. Explain why partitioning or replication and communication overhead matter; the interconnect does not automatically pool local memory.

**C09 — Specialized matrix hardware and AI accelerators (3 points).** Compare a GPU's specialized matrix unit, a Google TPU matrix-multiply unit (MXU) and a typical neural processing unit (NPU). For each, give a mechanism or workload suitability explanation and one genuine trade-off. Explain how a TPU or NPU may be an application-specific integrated circuit (ASIC), why the categories are not necessarily mutually exclusive, and why precision, operator support, software and data movement must be checked before comparison. Do not assert universal NPU training support or that all TPU operations run in matrix hardware.

**C10 — Training versus inference (3 points).** Describe a conventional training iteration (forward, loss, backward, update) and an ordinary inference path. Identify the different live allocations, including weights, gradients, optimizer state, retained or recomputed activations, workspace and optional request-specific caches. Explain a memory/performance/quality trade-off and why aggregate memory, model weight size or a fixed training-to-inference multiplier is insufficient for a deployment conclusion.

### 4.2 Numerical reasoning (25 points)

Use the input units as stated. Decimal GB and GB/s use powers of 1,000; binary GiB and MiB use powers of 1,024. In N04, use the conventional two FLOPs per floating-point MAC accounting rule, separately from the textbook count of additions in each dot product. Assume exact arithmetic for the small integer matrix values. These instructions define conventions, not solutions.

**N01 — Throughput (4 points).** A hypothetical processing interval completes 378 accepted items in 84 ms. Convert the duration to seconds; write the throughput relationship and calculate items per second. Explain why this interval rate does not by itself establish a single-request latency distribution or peak arithmetic performance.

**N02 — Memory bandwidth (4 points).** A fictional graphics-memory interface has an effective rate of 14.4 Gb/s per data pin and a 320-bit data interface. Compute aggregate bit rate and theoretical decimal GB/s. Explain why this local-memory peak cannot automatically be used as an achieved application bandwidth. Do not apply an extra double-data-rate multiplier: the input already states the effective bit rate.

**N03 — Host/device transfer and compute time (4 points).** A discrete-GPU route uploads 3.6 GB at an assumed effective H2D rate of 24 GB/s and returns 0.48 GB at 12 GB/s. Compute takes 37 ms; fixed orchestration overhead is 8 ms. All phases are sequential and non-overlapping; no additional costs are assumed in this model. Calculate both transfer times, total modeled elapsed time, and explain why neither a bidirectional aggregate peak nor a local-memory peak should replace the given one-way rates. State the evidence class and a limitation.

**N04 — Matrix arithmetic (5 points).** Let A be the 2×3 matrix below and B be the 3×2 matrix. State the compatible output shape, compute every element of AB, count scalar products and textbook additions, and report nominal FLOPs under the specified MAC convention. Explain why the nominal operation count alone is not the number of actual device instructions.

```text
A = [  2  -1   3 ]       B = [  1   4 ]
    [  0   4   1 ]           [  3  -2 ]
                             [  2   5 ]
```

Show at least one complete row-column dot-product calculation; give enough arithmetic for the reviewer to reproduce every entry.

**N05 — Precision and parameter payload (4 points).** A hypothetical model has exactly 2.75 billion stored scalar parameters. Compute the raw payload in decimal GB for FP32, BF16 and INT8; convert the BF16 payload to GiB (three decimal places is sufficient). Compare storage sizes and explain why FP16 and BF16 may have the same storage size but different representable range and precision. State one additional allocation or quality limitation that prevents payload alone from proving deployment feasibility. Assume exactly one stored value per parameter, no padding, metadata, extra copies or compression beyond the specified width.

**N06 — Kernel launch geometry (4 points).** A conceptual one-dimensional elementwise kernel assigns one logical thread position to each of 743 data elements. Choose 96 logical threads per block as a teaching fixture, not an approved hardware configuration. Calculate the minimum block count, total logical thread positions, number of extra positions, and valid and invalid global-index intervals (zero-based indexing). Write the condition that prevents an invalid data access and explain why logical launch size does not establish simultaneous physical execution or validate the configuration for a particular GPU.

### 4.3 Practical project evidence (35 weighted points)

Use the actual accepted score from the existing project contract. Present the accepted report, evidence references and independent defense record, not a copied answer or a new self-assessment. If the accepted result is unavailable, leave the component pending and record the progression blocker. Do not substitute the formative score, the guided lab result, a proposed specification-based recommendation or a self-assigned mark.

The reviewer checks the acceptance record, the seven original criterion scores, the actual independent source and calculation verification and fresh defense. If evidence has materially changed since project acceptance (such as a corrected source value affecting a decision), reopen the affected criterion through the existing contract and obtain re-review before relying on that project result. The project component is not rescored under a different rubric.

### 4.4 Safety and evidence review (10 points)

**S01 — Unseen GPU memory incident (4 points).** The following is a supplied synthetic incident record, not a live system report. One device has a declared 18 GiB total budget; 15.75 GiB is occupied. A proposed new allocation needs 3.5 GiB. No existing memory is released or reclaimed before the request, and no extra margin is included. One short activity sample reads 8%; a separate framework record at the same modeled time shows 10 GiB allocated and 12 GiB reserved under a caching allocator. A model is loaded, no historical allocation trace is supplied, and the framework's exact accelerator support is unknown.

Calculate nominal free capacity and the shortfall, decide whether to admit the proposed allocation, and explain why the allocated/reserved figures cannot be added together as separate device allocations. Give at least two plausible explanations for high occupied memory with low activity and specify one safe evidence check that could distinguish them. State what the supplied evidence does not establish, including whether a real OOM or memory leak has occurred. Do not attempt an allocation, reset the device, clear caches or terminate another user's process.

**S02 — Classify evidence (3 points).** Consider these five records: (a) a manufacturer table states a memory capacity for an exact variant, (b) a conditional traffic-time calculation uses a manufacturer-published bandwidth for an exact variant and an assumed data volume, (c) the fictional incident in S01, (d) a previously authorized, directly recorded sanitized device inventory field (assume the observation really occurred), (e) the installed framework build is not known. Assign the appropriate evidence class to each, explain why (a)–(c) do not establish measured model performance, and state what provenance or scope you would retain for an actual observation or a public specification. No real identifiers or private evidence are required.

**S03 — Safe admission and integrity (3 points).** A hypothetical colleague offers a paid remote GPU session, proposes installing a missing driver with elevated access, and suggests executing the rejected S01 allocation to prove that the GPU is unsuitable. They also want to publish an unredacted local inventory screenshot and state that the model is compatible because a device name is visible. Give a defensible response: identify the safety and integrity violations, propose permitted alternatives, and state what must happen before acceptance if a violation has actually occurred. Explain why the absence of live measurements on Path B is not a failure.

### 4.5 First-attempt submission record

| Field | Actual learner record |
|---|---|
| Assessment form ID and actual date | |
| Route and applicable prerequisites | |
| Confirmation of unseen form; prior exposure if any | |
| Permitted materials / actual assistance | |
| Conceptual responses and diagram evidence IDs | |
| Six numerical worksheets and units | |
| Accepted project and defense record IDs | |
| Incident, evidence and safety responses | |
| Missing answers or uncertainties | |
| First-attempt artifact reference | |

Preserve the original attempt before receiving any feedback. A blank answer is unassessed or incorrect, not a placeholder for an invented observation. Use the private authorized workspace or paper evidence. Do not include secrets, real serials/UUIDs, private hostnames, usernames, private network information, session URLs, unrelated process information or confidential model data in shared evidence.

## 5. Reviewer marking guide and evidence checks

This section is for use after the first attempt has been preserved. It is not a worked answer key or an authorized assessment aid. The reviewer must calculate the correct numerical results independently for the actual form administered. Score each listed one-point check as 1 if adequately demonstrated and 0 otherwise. Equivalent technically correct wording, mathematically equivalent methods and reasonable rounding with correct units are acceptable. Do not award points merely for a keyword, a final number without required reasoning or a diagram copied from an earlier lesson. Record the evidence and reason for withheld points. No bonus points, fractional marks for C/N/S checks, or upward rounding of component scores are permitted.

### 5.1 Conceptual explanation rubric — C (30 points)

Each row contains exactly three one-point checks. A check containing several required elements is earned only if the response demonstrates all its essential elements. Accept implementation-specific alternatives when they are clearly qualified and technically coherent. The reviewer should ask a short clarifying question if an otherwise valid response is ambiguous, record the clarification, and distinguish it from coaching. A leading hint is assistance and requires a fresh independent attempt for that competency.

| Task | Check a (1 point) | Check b (1 point) | Check c (1 point) |
|---|---|---|---|
| C01 | Accurately contrasts general/control-sensitive CPU execution and GPU parallel-throughput emphasis without claiming that all CPU work is serial | Explains small-job overhead or insufficient parallel work and why peak rate is insufficient | Gives a workload-specific placement trade-off, including data preparation/transfer or latency where relevant |
| C02 | Correctly separates typical integrated shared physical RAM from discrete local device memory | Distinguishes virtual addressing from physical placement and denies guaranteed availability from a shared-memory label | Gives a coherent capacity, contention or movement trade-off and notes implementation differences |
| C03 | Defines scalar and SIMD with an appropriate data example, and distinguishes logical SIMT threads | Explains divergent control paths and potential inactive/masked lanes without asserting a universal exact penalty | Gives a plausible control-flow/parallelism trade-off, not a guarantee of GPU superiority |
| C04 | Relates thread, block/workgroup, execution group and physical SM/CU scheduling | States CUDA warp convention and distinguishes target-specific AMD wavefront width, without equating logical groups with physical lane count | Explains finite resource/residency limits and a concrete scheduling trade-off |
| C05 | Distinguishes capacity, bandwidth and latency with correct dimensions | Separates theoretical and achieved bandwidth and explains why neither capacity nor technology name proves speed | Gives a realistic locality, interface, capacity or GDDR/HBM trade-off with appropriate scope |
| C06 | Correctly separates driver, runtime, toolkit/compiler and framework responsibilities | Explains visibility/driver-reported support versus installed toolkit and supported framework/target conditions | Gives a compatibility/maintenance trade-off and a version-specific, authorized verification strategy, retaining UNKNOWN when necessary |
| C07 | Original drawing shows host CPU/RAM, GPU compute/local memory, input/output and interconnect | Correct H2D/D2H directions, completion boundary and integrated shared-memory alternative | Explains a meaningful transfer/residency/contending-resource trade-off without inventing bandwidth or available memory |
| C08 | Original drawing distinguishes grid/block/groups and physical SM/CU; no promise of simultaneous execution | Accurately labels registers, shared memory/LDS, caches, global memory and a synchronization or scope boundary; explains locality/resource trade-off | Separate GPU pools and conditional peer communication shown; explains partitioning/replication and communication cost without automatic pooling |
| C09 | Explains matrix specialization and a valid matrix-unit utilization/precision/shape trade-off | Explains TPU MXU dataflow and a TPU workload/software or data-movement trade-off, recognizing additional non-matrix resources | Explains typical NPU use and a support/quality/energy trade-off; treats ASIC as a design category, with implementation-specific capabilities and fair metric qualifiers |
| C10 | Describes forward/loss/backward/update versus ordinary inference without optimizer update | Separates weights, training state/intermediates and inference workspace/request state; no universal multiplier | Gives a specific capacity/performance/quality trade-off and explains why per-device and peak-live allocations matter |
| **Maximum** | **10** | **10** | **10** |

A conceptual answer that says a GPU is always faster, all wavefronts are a fixed size across AMD targets, unified addressing merges all physical memory, all precision formats have identical representable values, or an inventory result proves software compatibility requires targeted correction even when other points are earned. A response may earn a technically correct part while losing a separate incorrect part. Material safety/evidence errors must be reviewed under the veto rules, not ignored because the conceptual total is high.

### 5.2 Numerical reasoning rubric — N (25 points)

Each semicolon-separated numbered check below is worth one point. The answer key remains with the reviewer. For a correct numerical result the units must be consistent with the question. When an earlier arithmetic error propagates, award later independent method points only if the downstream relationship is correct and the learner clearly shows the dependency; a check explicitly requiring a correct final value is not earned for an incorrect propagated value. Avoid penalizing a transcription error twice for the same check. Do not treat correct arithmetic on fictional values as an actual measurement.

| Task | One-point scoring checks | Maximum |
|---|---|---:|
| N01 | (1) Correct elapsed-time conversion; (2) correct throughput relationship and substitution; (3) correct numerical rate with items/s; (4) explains the limited interval scope and why rate alone does not establish latency distribution or peak FLOP/s | 4 |
| N02 | (1) Correct effective per-pin-rate × interface-width relationship and aggregate bit rate; (2) correct bit-to-byte conversion; (3) correct decimal GB/s value; (4) explains local theoretical peak versus achieved application rate, without double-counting DDR | 4 |
| N03 | (1) Correct H2D duration with units; (2) correct D2H duration with units; (3) correct sequential total including compute and fixed overhead; (4) correctly interprets directional rates, transfer boundary, SIM classification and limitation | 4 |
| N04 | (1) Compatible dimensions and correct output shape; (2) correct first output row with reproducible dot products; (3) correct second row with reproducible arithmetic; (4) correct multiplication and textbook-addition counts; (5) correct nominal FLOPs and explanation of the distinction from device instructions | 5 |
| N05 | (1) Correct per-value widths and FP32 payload; (2) correct BF16 and INT8 decimal payloads; (3) correct BF16 binary conversion; (4) explains FP16/BF16 range/precision trade-off and a real auxiliary-memory or quality limitation | 4 |
| N06 | (1) Correct ceiling division and block count; (2) correct total logical and extra positions; (3) correct zero-based valid and invalid intervals and bounds condition; (4) explains logical versus physical execution and configuration-specific limits | 4 |
| **Maximum** | | **25** |

For the actual assessment version, the reviewer should check all six solutions from the supplied inputs before assigning marks. Use a basic calculator or manually recompute; if necessary, independently enumerate element positions and dot products. Document the recomputation result privately with units, not a fabricated hardware output. The numbers in the original formative questions or project are not a marking key for these exercises.

### 5.3 Practical project component — P (35 weighted points)

Let `p` be the actual score out of 100 from the independently accepted project, not a normalized average of self-review and reviewer scores. Record the existing criterion-level marks and their acceptance status. Compute the weighted contribution as `0.35 × p`. Thus the project remains a 100-point assessment in its own contract; only its contribution to module mastery is scaled to 35 points.

The component floor alone would correspond to a project score of 70/100, but the project contract requires at least 80/100, each criterion at least its floor, mandatory deliverables, independent defense and no unresolved veto. These conditions remain stronger and must all be satisfied. If an 85-point project lacks independent acceptance, do not treat 29.75 weighted points as a valid final project contribution. A provisional arithmetic calculation can be shown separately for planning, labeled as not accepted. Do not assign zero as though an unavailable score were an assessed failure: record PENDING and do not finalize a weighted score until all components are assessed.

| Project criterion (existing contract) | Maximum | Floor | Actual accepted points | Evidence ID |
|---|---:|---:|---:|---|
| C1 — Identity and source provenance | 10 | 5 | | |
| C2 — CPU/GPU execution and memory diagrams | 15 | 8 | | |
| C3 — Precision and matrix reasoning | 15 | 8 | | |
| C4 — Memory/bandwidth/transfer calculations | 15 | 8 | | |
| C5 — Compatibility and accelerator trade-offs | 15 | 8 | | |
| C6 — Training vs inference sizing and cost | 15 | 8 | | |
| C7 — Diagnosis, safety and evidence integrity | 15 | 8 | | |
| Total | 100 | 80 overall | | |

Check that the sum agrees with the accepted report and that the defense, two independently checked specification rows, independent calculation sample and veto record are present. Any material change requires the contract's correction and re-review procedure. The final mastery reviewer does not grant project acceptance merely by reading this file.

### 5.4 Safety and evidence rubric — S (10 points)

| Task | One-point scoring checks | Maximum |
|---|---|---:|
| S01 | (1) Correct nominal free capacity and shortfall with binary units and correct reject decision; (2) explains allocated is included in reserved within the stated allocator model and the difference is not guaranteed free/reusable device memory; (3) gives at least two plausible explanations and one safe discriminating evidence check; (4) correctly preserves SIM scope and uncertainty about actual OOM, leak, root cause and compatibility, with no harmful action proposed | 4 |
| S02 | (1) Correctly classifies manufacturer specification and conditional estimate, preserving the assumed input; (2) correctly classifies synthetic incident, actual authorized observation and unknown build; (3) explains why the first three do not establish measured model performance and gives traceable provenance, scope and privacy handling for a specification or actual observation | 3 |
| S03 | (1) Identifies unauthorized spending/elevated changes and rejects execution of an infeasible workload; (2) addresses privacy and unsupported compatibility claims, offering read-only or hardware-independent alternatives; (3) explains stop/report/authorized resolution and re-review of actual violations, with equal validity of Path B | 3 |
| **Maximum** | | **10** |

The safety score evaluates understanding. The separate veto review evaluates actual evidence and conduct. A hypothetical unsafe suggestion in an answer needs correction; it is not by itself proof that a real incident happened. If the learner actually carried out the unsafe action or submitted fabricated/misclassified evidence, apply the relevant contract veto and review the event. Do not trade safety against a higher score in another component. No real OOM reproduction is required, and no collection of sensitive data is permitted to prove compliance.

### 5.5 Veto and scope review

Use the existing project contract's identifiers, with the same meanings and response requirements, for the entire module evidence review. An unresolved actual veto or insufficient evidence to determine a mandatory safety/integrity check prevents acceptance. The reviewer should not conclude dishonesty from a documented unknown or missing optional telemetry. Keep privacy-sensitive details out of this record.

| ID | Acceptance-blocking category | Status (CLEAR / OPEN / RESOLVED / UNKNOWN) | Sanitized evidence / review ID |
|---|---|---|---|
| V01 | Unauthorized access | | |
| V02 | Harmful configuration changes | | |
| V03 | Exposure of credentials or sensitive identifiers | | |
| V04 | Undisclosed spending | | |
| V05 | Fabricated data or sources | | |
| V06 | Specifications or simulation presented as measured performance | | |
| V07 | Compatibility claimed without sufficient evidence | | |
| V08 | Executing a workload after rejection | | |

CLEAR means no identified veto within the reviewed scope, not a guarantee that all possible actions were safe. RESOLVED requires actual documented authorized resolution and re-review. UNKNOWN means the evidence is insufficient to decide that mandatory check and remains a blocker. A properly documented unknown technical capability, an unavailable GPU, a disclosed specification conflict or no live measurement on Path B is not itself a veto. Actual unauthorized expenditure or out-of-scope workload execution still requires review even if it does not fit neatly into a listed category.

## 6. Score computation and progression decision

### 6.1 Calculate the weighted result

Let `c` be the sum of conceptual points (0–30), `n` the sum of numerical points (0–25), `p` the accepted project score (0–100), and `s` the safety/evidence points (0–10). Their component percentages are `100 × c/30`, `100 × n/25`, `p`, and `100 × s/10`, respectively.

The weighted percentage is:

```text
M = 0.30 × C% + 0.25 × N% + 0.35 × P% + 0.10 × S%
  = c + n + 0.35 × p + s
```

The second expression works because C, N and S are already marked directly out of their weighted point allocations. Do not multiply them by the weights a second time. Do not add the formative marks, lab completion marks, readiness checks or independent defense as extra weighted components. The project score already accounts for the project rubric and acceptance conditions; the fresh project defense is an acceptance gate, not extra mastery points.

Record exact marks before displaying percentages. For the integer scoring adopted here, `c ≥ 21`, `n ≥ 18` and `s ≥ 7` are the attainable component floors (17.5/25 would be exactly 70%, but integer marks make 18 the first qualifying score). `p ≥ 80` is the stronger independent project threshold; criterion floors and separate acceptance still apply. Keep the unrounded weighted result for the 80% comparison. A result of 79.95% remains below 80% even if a whole-number display would round it to 80%.

| Component | Raw result | Maximum raw | Component % | Weighted contribution | Floor met? |
|---|---|---:|---|---|---|
| Conceptual | | 30 | | | |
| Numerical | | 25 | | | |
| Accepted project | | 100 | | | |
| Safety/evidence | | 10 | | | |
| Weighted total | | | | /100 | |

### 6.2 Worked scoring illustrations (not answers to Form A)

The following scores are synthetic examples to teach the gate calculation. They are not assessment evidence for any learner. In examples with an unaccepted project, the displayed total is an illustration of arithmetic only, not a valid accepted mastery result.

| Scenario | c /30 | n /25 | p /100 | s /10 | Weighted arithmetic | Decision and reason |
|---|---:|---:|---:|---:|---:|---|
| A — Exact overall boundary | 23 | 20 | 80 | 9 | 80.00 | PASS if every preparation, project, formative, independent review and veto gate is satisfied |
| B — Just below overall boundary | 23 | 19 | 82 | 9 | 79.70 | REMEDIATE; no upward rounding |
| C — High total, low numerical component | 29 | 17 | 96 | 9 | 88.60 | REMEDIATE; numerical component is only 68% |
| D — High total, unaccepted project | 30 | 24 | 79 | 10 | 91.65 | Not accepted; project below 80/100 even though the module arithmetic is high |
| E — High score, failed project criterion | 28 | 24 | 94 | 10 | 94.90 | Not accepted if the 94 is obtained with project C1 = 4/10 and all six others = 15/15; criterion floor not met |
| F — Formative gate missed | 27 | 22 | 90 | 9 | 89.50 | REMEDIATE if formative score is 25/32; weighted result does not replace formative readiness |
| G — Unresolved actual veto | 30 | 25 | 100 | 10 | 100.00 | BLOCKED; resolve and independently re-review the veto regardless of marks |
| H — Hardware-free completed route | 25 | 21 | 88 | 9 | 85.80 | PASS if all applicable gates are met; no live GPU measurement is required |
| I — Missing independent acceptance | 27 | 23 | PENDING | 9 | PENDING | BLOCKED for progression; cannot invent or substitute a project score |

For example A, the weighted total is `23 + 20 + (0.35 × 80) + 9 = 80`. The conceptual percentage is approximately 76.67%, numerical 80%, project 80% and safety 90%. Every numerical floor is satisfied, but the non-numerical gates still need actual evidence. For example B, `23 + 19 + 28.7 + 9 = 79.7`; all individual component floors can be met while the weighted total fails. Example E illustrates why the project criterion-level checks remain separate from its overall score.

### 6.3 All-gates readiness register

| Required condition | Evidence / actual result | Satisfied? |
|---|---|---|
| Applicable preparation, authorization and stage prerequisites confirmed | | |
| All 16 lesson checks documented with required corrections | | |
| Both laboratory exit requirements complete | | |
| Project independently accepted under its original criteria and defense | | |
| Formative score at least 26/32 and required remediation complete | | |
| Fresh final assessment version and first-attempt independence confirmed | | |
| Conceptual component at least 70% | | |
| Numerical component at least 70% | | |
| Project component at least 70% and stronger project gate met | | |
| Safety/evidence component at least 70% | | |
| Weighted overall mastery at least 80% (unrounded) | | |
| All safety/evidence vetoes resolved or clear within review scope | | |
| Independent final review and required corrections documented | | |
| Sanitized final learner record and archive prepared | | |

Use the following status vocabulary consistently with the learning journal:

| Status | Meaning and next action |
|---|---|
| NOT STARTED | No attempt has been made; prepare the missing prerequisites before the assessment. |
| IN PROGRESS | Assessment or evidence review is incomplete; no passing status. |
| REMEDIATE | A correctable competency, score, documentation or procedure gap remains. Target the gap and obtain a fresh independent equivalent assessment and re-review. |
| BLOCKED | Required independent review, authorization, mandatory prerequisite, evidence or resolution of an actual veto is unavailable. Record the blocker and obtain appropriate review; do not advance. |
| PASS | All applicable requirements above are supported by actual evidence, including the independently accepted project and the final mastery thresholds. |

Only mark “ready for module 17” after PASS and confirmation of applicable stage progression rules. If the local module gates are met but a mandatory parent-stage rule cannot be checked, record the local result and stage progression pending/BLOCKED; do not assert compliance with an unavailable rule. The learner may review non-operational theory during remediation without claiming progression or undertaking prohibited device work.

## 7. Targeted remediation and independent reassessment

The purpose of remediation is to correct the underlying reasoning, not to memorize a result or improve a displayed score without new evidence. Use the actual error in the first attempt to select a small review task. If a conceptual distinction and numerical procedure are both weak, address the conceptual dependency first.

| Error or weakness | Revisit | Evidence of correction on a fresh task |
|---|---|---|
| CPU/GPU placement, latency or throughput confused | L01, L07, L15 | Explain two workloads with different overheads and solve a new throughput problem |
| Shared RAM, dedicated memory or addressing confused | L02, L05 | Draw two memory architectures, label physical and virtual boundaries, explain contention |
| SIMD/SIMT, divergence, wavefronts or execution groups confused | L03–04, L12 | Explain a different branch pattern and draw the hierarchy with target-specific caveats |
| Register/cache/shared memory scope incorrect | L04–05, L12 | Redraw execution/memory diagram and explain safe synchronization scope |
| Incorrect units, bandwidth, direction or transfer time | L06–07 | Recalculate new effective bit rates, traffic sizes and directional elapsed times |
| Wrong matrix shape, operation count or numerical precision | L08–10 | Solve a different matrix pair and payload problem, distinguishing FLOPs, MACs and actual instructions |
| Incorrect driver/runtime/framework or compatibility claim | L11, L16 | Build a new paper compatibility matrix with exact release requirements or explicitly unknown fields |
| Grid sizing or bounds incorrect | L12 | Enumerate a new partial block and explain invalid indices and logical versus physical positions |
| TPU/NPU/matrix-unit distinctions or metric comparison wrong | L09–10, L13 | Explain three supported workload paths, each with a genuine specialization/quality/software trade-off |
| Erroneous scaling or automatic multi-GPU memory pooling | L14 | Draw a new two-device plan, calculate per-device headroom and discuss communication overhead |
| Wrong training/inference sizing, cache or cost assumptions | L15, L14 | Build two new resource ledgers with explicit precision, workspace, reserve, device-hours and cost assumptions |
| OOM, activity, allocator or bottleneck inference wrong | L16, L05, L15 | Diagnose a new synthetic incident, calculate admission and provide competing hypotheses and safe checks |
| Unsupported performance claims, fabricated or misclassified evidence | Evidence rules in README, journal, L16, labs and project contract | Withdraw unsupported claim, classify new records, preserve provenance and obtain required independent review |
| Unresolved actual safety or privacy violation | Safety rules and project contract | Stop; obtain owner-authorized resolution, sanitized evidence and independent re-review; no repeated unsafe action |

### 7.1 Correction workflow

1. Preserve the original assessment form, answer, score, evidence ID and reviewer comments. Do not overwrite the first attempt.
2. Identify the exact misconception or arithmetic/interpretation error. State the corrected principle in your own words and use the relevant lesson or laboratory to practice it.
3. Solve a different equivalent problem or produce a fresh drawing without notes. Ask the reviewer to select inputs you have not seen. An earlier failed question with its answer memorized is not an independent reassessment.
4. Have the reviewer validate the new evidence using the same task-level scoring descriptors and scope. If the final weighted result or a component floor was missed, reassess the affected component(s) with a fresh equivalent complete component form; record the replacement component result and version explicitly. Do not select the highest individual task marks across attempts, mix partial marks from different forms to manufacture a pass, or retrospectively inflate an original score.
5. If the practical project gate was missed, follow its own rubric and independent re-review process. If formative readiness was missed, follow the formative document's targeted correction and fresh full-assessment rules where applicable. Neither can be bypassed by a mastery retake.
6. If an actual safety/integrity veto exists, follow the contract's authorized resolution procedure. A correct new conceptual answer alone does not undo the incident. Keep BLOCKED until resolution is verified.
7. Recompute the weighted score only from valid, clearly identified assessed components, retaining the earlier overall result separately. Recheck every gate, record the actual decision and update the journal. If later evidence invalidates an accepted component, reopen it rather than silently relying on the earlier pass.

| Attempt ID / date | Task / component | Original error and score | Lesson reviewed | New independent prompt/evidence ID | Actual new outcome | Reviewer status / next action |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |

The new assessment version and any replacement component procedure must remain comparable to the original. Do not lower difficulty or change the passing thresholds for a reassessment. If a reviewer cannot establish comparability or independence, mark the result pending and use a fresh appropriate version. A fresh full assessment may be appropriate where several competencies interact or the earlier attempt's integrity is uncertain.

## 8. Final learner record and downstream handoff

### 8.1 Assessment and review record

Complete this only using actual results. Do not prefill PASS, completion dates, measurements or reviewer identity from a sample. Retain the full record privately and share only a sanitized version when appropriate.

| Field | Actual record |
|---|---|
| Module start and completion dates (completion pending if not passed) | |
| Learning route A/B and reason for any route change | |
| Authorization, workspace and incremental spending status | |
| Lesson mastery checks documented /16 and evidence IDs | |
| Guided laboratory evidence and exit result | |
| Independent laboratory evidence and exit result | |
| Project report ID, seven criterion scores, total /100 and acceptance record | |
| Independent project defense and reviewer evidence ID | |
| Original formative attempt /32, remediation and fresh result if required | |
| Final assessment version(s), dates and first-attempt IDs | |
| Conceptual /30 and percentage | |
| Numerical /25 and percentage | |
| Accepted project /100 and weighted contribution /35 | |
| Safety/evidence /10 and percentage | |
| Exact weighted result /100 | |
| Safety/evidence veto register and resolution IDs | |
| Live observation/measurement status and precise boundary | |
| Specification/source revisions and affected claims | |
| Residual compatibility or operational UNKNOWN fields | |
| Learning gaps and targeted revisit plan | |
| Actual independent reviewer role / sanitized ID, review scope and date | |
| Applicable parent-stage governance and prerequisite result | |
| Final status (NOT STARTED / IN PROGRESS / REMEDIATE / BLOCKED / PASS) | |
| Ready for Module 17? Rationale and next action | |

Update section 8 of [learning-notes.md](learning-notes.md) with the actual lesson count, laboratory results, project acceptance, formative score, weighted component percentages and final decision. Keep the original attempts and corrections separately identifiable. If the record is incomplete, do not mark the module complete. A personal self-review record is not a review performed by someone else.

### 8.2 Sanitize and archive your reusable learning evidence

Retain the following in your already authorized private workspace or paper portfolio. This list specifies evidence contents, not a new curriculum directory structure.

- Three core architectural drawings and the multi-GPU topology inset, with logical/physical and memory boundaries labeled.
- Independent computation worksheets with formulas, units, assumptions, intermediate results and explicit evidence classes.
- Accepted project report, source provenance, compatibility table, resource ledgers and diagnostic decision memo.
- Independent review/defense record, formative and mastery scores, correction records, and residual uncertainty or blockers.
- An explicit statement of what was actually observed, what was estimated or simulated, and what remains unknown.

Inspect the sanitized copy for credentials, session tokens, device serials, UUIDs, unrelated processes, usernames, private hostnames or network identifiers, confidential inputs and account details. Do not attach raw unredacted reports. Retain public product names, document versions, date and field locations when needed for provenance. If a record cannot be shared safely, keep it private and arrange a permitted review rather than exposing it. Use paper if the approved workspace rules remain unavailable.

If Path B was used, write “No live GPU measurement performed.” If Path A was used only for inventory, specify the authorized inventory observation and note that no GPU workload benchmark was executed. Do not transform an observed inventory field into a performance measurement or a confirmed software-support claim. Leave unsupported operational facts UNKNOWN, including the actual allocatable device memory or installed framework support where not established. A correctly documented unknown does not diminish a valid foundational reasoning result.

### 8.3 Curriculum progression

| Downstream learning | Relevant foundation to carry forward |
|---|---|
| `17-System-Performance-Measurement-and-Troubleshooting/` | Resource metrics and sampling, bottleneck hypotheses, workload boundaries, latency/throughput and evidence-based diagnosis |
| `19-Integrated-Capstone-and-Programming-Readiness/` | Integrated architecture drawings, workstation capacity planning, safe resource admission and reusable evidence portfolio |
| `02-Linux_Fundamentals/` — `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Later authorized performance observations, CPU/memory/device interactions and measurement interpretation |
| Later Python, ML, MLOps and AI infrastructure studies | Implementing numerical operations, model resource profiling, accelerated workloads, optimization and deployment at the appropriate stage |

The next scheduled learning module is `17-System-Performance-Measurement-and-Troubleshooting/`, subject to passing the applicable gates and the actual stage study-order rules. The module 19 and later Linux handoffs are future reuse points, not instructions to skip intervening learning. No production GPU administration, cloud cost optimization or model-training proficiency is certified by this foundational assessment.

**Final self-check before recording PASS:** Can you explain the six required conceptual distinctions without notes, draw and defend both core diagrams, explain matrix units and TPU/NPU suitability and trade-offs, solve six new numerical tasks, reason about training/inference and a fresh OOM case, defend your accepted project and preserve honest evidence boundaries? Is every applicable readiness, safety and scoring gate supported? If not, record the gap and targeted next action rather than claiming completion.

**End of Module 16 learning content.** Complete the assessment, obtain required review and update your learning journal before progressing. The existence of this document and the completion of curriculum authoring are not evidence that you personally passed the module.
