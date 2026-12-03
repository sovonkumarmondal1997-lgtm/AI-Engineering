# Module 16 — GPU and AI Accelerator Architecture

# Formative practice questions

**File:** `practice-questions.md`  
**Phase:** Formative assessment after the assessed project  
**Prerequisites:** Lessons 01–16, guided and independent laboratory work, and independently assessed project  
**Tools:** Paper, pen and an ordinary calculator; an authorized private plain-text workspace is optional  
**Additional expenditure:** ₹0; no GPU or programming required  
**Score:** 32 points, one point per original roadmap question  
**Target:** At least 26/32, with safety/evidence errors remediated

## 1. Purpose and assessment boundary

This formative check asks whether you can retrieve, explain and apply the module's central concepts without reading the answers. It tests foundational reasoning rather than memorization of product names or administrative commands. It is not a hardware certification, a benchmark, a second project or the final module mastery assessment.

Read the assessment boundaries in [README.md](README.md), retain records in [learning-notes.md](learning-notes.md), and confirm the result of your independently assessed [project](Projects/01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md) under its [acceptance contract](Projects/project-acceptance-criteria.md). If project acceptance is pending, you may revise the theory but do not mark the required sequence complete. No completion status is awarded for opening or reading this file alone.

By completing this check you should be able to explain CPU/GPU execution and memory organization, calculate basic performance and capacity quantities, distinguish numerical formats and operation-count conventions, explain runtime compatibility and specialized accelerators, reason about distributed computation and training/inference memory, and classify evidence and reject unsafe resource plans.

### 1.1 Assessment procedure

1. Set aside a suggested 40–55 minutes for the first attempt and initial marking; use additional time for remediation as needed. This is guidance, not a time-based gate. Work without lesson notes, the answer key, internet search, AI assistance or solved examples. A basic calculator is permitted.
2. Answer all 32 questions in order. Show equations, units, assumptions and interpretations for numerical questions; explain the mechanism or decision for conceptual questions. You may draw small diagrams to support an explanation. If uncertain, record your uncertainty rather than guessing an observation.
3. Retain your first attempt before opening section 4. Record actual date, route, evidence ID and any assistance. If you received help, record the attempt as assisted practice and make a fresh independent attempt for the affected competencies.
4. Mark the original attempt using the scoring rules and answer key. Keep the score unchanged in the first-attempt record even after corrections. Identify lesson gaps and safety/evidence errors.
5. Revisit each failed lesson, then attempt the corresponding equivalent question in section 6 before consulting its key. Record the fresh result and remaining gaps. Do not copy solutions as evidence of understanding.
6. Reassess readiness using section 7; proceed to the final mastery review only when the formative requirement and other applicable preparation gates are met.

```text
Complete project and required preparation
                 |
                 v
       Closed-book original Q01–Q32
                 |
        Retain first-attempt record
                 |
        Mark against separate key
                 |
        +--------+---------+
        |                  |
    Gaps / safety       Target met;
    evidence errors    errors addressed
        |                  |
    Revisit lesson         |
    Fresh equivalent       |
    Recheck and record ----+
                 |
      Formative readiness decision
                 |
       Unseen final mastery review
```

### 1.2 Safety and evidence rules

Both Path A (existing authorized hardware) and Path B (specification/synthetic analysis) take the same paper-based quiz. Do not run GPU workloads, monitoring commands, allocations, benchmarks, installations, driver updates, configuration changes, privileged operations, remote sessions or paid resources for this assessment. No sensitive data, device identifiers, unrelated process data or credentials are needed. Record Path B if you have no suitable authorized GPU; no live measurement is required. All supplied numeric scenarios are hypothetical unless explicitly described as published specifications.

| Label | Meaning | Use in this assessment |
|---|---|---|
| SPEC | Published specification | A documented hardware capacity or peak for a named variant, not your measurement |
| EST | Derived estimate | Conditional calculation using a real specification or other established inputs |
| SIM | Synthetic example or simulation | The invented values and arithmetic in this quiz |
| OBS | Actual authorized direct observation | Not produced by this quiz; do not label a calculation OBS |
| UNKNOWN | Insufficient evidence | Actual available memory, measured performance or support not established |

Do not present source-derived benchmark results as your own OBS. When inputs have mixed origins, identify each separately and state the assumptions of the derived estimate. A passing answer must not claim an unauthorized action or fabricate evidence. Preserve unknown fields.

### 1.3 Shared conventions (read before the first attempt)

Use decimal GB, Gb/s and GB/s unless GiB or MiB is explicitly stated. 1 GB = 1,000,000,000 bytes; 1 GiB = 1,073,741,824 bytes; 1 GiB = 1,024 MiB; one byte = eight bits; 1 second = 1,000 milliseconds. Q11's rate is effective per data pin. For Q15 use the conventional two FLOPs per multiply-accumulate term, and separately count textbook additions. For Q19 use signed INT8, zero point as specified, nearest-even rounding and saturation to the representable interval; compute decimal input values exactly on paper. For Q22 assume a one-dimensional mapping with one logical thread per element, zero-based indices and a positive block size. For Q25 and Q30 assume ordinary local device memory and no automatic migration/reclaim unless explicitly given. For Q31 rates are hypothetical and no actual spending is authorized. Do not use these conventions as a replacement for showing your calculation.

## 2. Original formative questions — closed-book first attempt

Answer all questions before opening the key. The following 32 questions preserve the roadmap's numbering and inputs. The lesson references are for later remediation, not a direction to open the lessons during the attempt.

### 2.1 A. Processor design, parallel execution and memory organization

**Q01.** Why can a CPU beat a GPU on a tiny serial job?

**Q02.** 240 items in 120 ms: throughput?

**Q03.** Why is shared system RAM not dedicated free VRAM?

**Q04.** Explain unified virtual addresses vs shared physical memory.

**Q05.** Distinguish scalar, SIMD and SIMT.

**Q06.** Why can divergence reduce efficiency?

**Q07.** How many CUDA warps for a 256-thread block?

**Q08.** Are all AMD wavefronts 64 threads?

**Q09.** What distinguishes registers, shared memory and caches?

**Q10.** Why does coalescing matter?

### 2.2 B. Bandwidth, transfers, matrix arithmetic and precision

**Q11.** 18 Gb/s × 256-bit interface: peak bandwidth?

**Q12.** 6 GB at assumed 300 GB/s: ideal time?

**Q13.** Why not use bidirectional aggregate PCIe speed for one-way copy?

**Q14.** Multiply [2,3] by column [4,5].

**Q15.** Shape 3×4 times 4×2, products and MAC convention FLOPs?

**Q16.** Why are sparse FP16 and dense FP32 peaks not comparable?

**Q17.** FP32 vs BF16 vs FP16 storage for 500M values?

**Q18.** BF16 vs FP16 range and precision?

**Q19.** Quantize 0.74 with scale 0.1, signed INT8 zero point 0.

### 2.3 C. Software compatibility, kernels and specialized accelerators

**Q20.** Does nvidia-smi CUDA version establish installed toolkit?

**Q21.** Device present but unsupported framework build: next step?

**Q22.** Grid for 130 elements, block 64?

**Q23.** What is a TPU MXU?

**Q24.** Why might NPU be appropriate for edge inference?

### 2.4 D. Multi-GPU, resource profiles, diagnosis and cost

**Q25.** Two 16 GiB GPUs: can one allocation of 25 GiB fit automatically?

**Q26.** All-reduce sum of [2,3] and [4,7]?

**Q27.** What extra memory does training commonly require?

**Q28.** 3B BF16 weights with 2 GB assumed workspace and 1 GB margin?

**Q29.** 90% GPU utilization: does it mean 90% peak FLOP/s?

**Q30.** 16 GiB total, 14 GiB occupied, new 3 GiB request?

**Q31.** ₹50/device-hour × 2 devices × 4 hours plus ₹100 other costs?

**Q32.** Is comparing published memory capacity an actual performance benchmark?

## 3. Scoring and first-attempt register

Each original question is worth exactly one point. Award 1 only when the answer contains the essential correct reasoning or result, required units and all requested parts. Award 0 for missing, incorrect, unsupported or materially incomplete answers. Equivalent wording and mathematically equivalent units are acceptable; for rounded results, accept an appropriately stated rounding that preserves the intended quantity. An unexplained numerical answer does not demonstrate reasoning. Do not award fractional points, bonus points or points for remediation exercises. The key's additional explanations provide teaching context; a learner need not reproduce every caveat verbatim if the essential answer and interpretation are correct. Where a question explicitly calls for a safety/evidence interpretation, an answer that gets the arithmetic right but recommends unsafe execution or mislabels the evidence earns zero and must be remediated.

For Q30, require the rejection decision in addition to the correct shortfall. For Q31, require the correct hypothetical cost and no inference of spending authorization. For Q32, require the SPEC versus OBS distinction. Also flag any unsupported compatibility, fabricated observation, harmful action, unauthorized access or misleading performance claim in any answer, even if the error occurs outside these questions. Safety/evidence remediation applies regardless of the score. A knowledge error is not evidence that an actual violation took place; a genuine violation invokes the module's applicable veto and independent review requirements.

Use the table after preserving your first attempt. Enter actual evidence only. Do not replace your first-attempt marks with corrected answers.

| Question | First-attempt answer/evidence ID | Score (0/1) | Lesson(s) to revisit | Safety/evidence issue? | Correction/retry ID |
|---|---|---:|---|---|---|
| Q01 | | | L01 | | |
| Q02 | | | L01 | | |
| Q03 | | | L02 | | |
| Q04 | | | L02 | | |
| Q05 | | | L03 | | |
| Q06 | | | L03, L04 | | |
| Q07 | | | L04 | | |
| Q08 | | | L04 | | |
| Q09 | | | L05 | | |
| Q10 | | | L05, L06 | | |
| Q11 | | | L06 | | |
| Q12 | | | L06, L07 | | |
| Q13 | | | L07 | | |
| Q14 | | | L08 | | |
| Q15 | | | L08, L09 | | |
| Q16 | | | L09, L10 | | |
| Q17 | | | L10 | | |
| Q18 | | | L10 | | |
| Q19 | | | L10 | | |
| Q20 | | | L11, L16 | | |
| Q21 | | | L11, L16 | | |
| Q22 | | | L12 | | |
| Q23 | | | L13 | | |
| Q24 | | | L13 | | |
| Q25 | | | L14 | | |
| Q26 | | | L14 | | |
| Q27 | | | L15 | | |
| Q28 | | | L15 | | |
| Q29 | | | L16 | | |
| Q30 | | | L16 | | |
| Q31 | | | L15, L16 | | |
| Q32 | | | L01–L16 | | |

Total first-attempt score: ___ / 32.

Percentage = score / 32 × 100. The minimum qualifying score is 26/32 = 81.25%. Up to six incorrect answers can coexist with the numeric target, but safety and evidence errors still require correction, and every failed lesson must be revisited with an analogous question. Do not round a score of 25/32 (78.125%) up to a pass. The formative score is a separate gate and is not a fifth component of the final weighted mastery score.

**Stop here until your first attempt is retained.**

---

## 4. Answer key and reasoning — open only after first attempt

These are model explanations for the original questions. Use them to check your own reasoning, not as a script to memorize. Numerical quantities are derived from the given data. The explanations explicitly distinguish a logical or theoretical result from a measured performance result.

### Q01 — Lesson(s) 01

A tiny serial job has little independent work to distribute. A CPU is designed for relatively low-latency general-purpose execution and can finish before GPU dispatch, synchronization and any required transfers are amortized. A GPU may win for sufficiently large parallel workloads, especially when data is already resident. This is a conditional architectural explanation, not a universal benchmark.

### Q02 — Lesson(s) 01

120 ms = 0.120 s. Throughput = 240 items / 0.120 s = **2,000 items/s**. Check: 2,000 × 0.120 = 240 items. This is an arithmetic rate for the supplied interval, not necessarily the latency of an individual item or the sustained rate of a service. SIM.

### Q03 — Lesson(s) 02

Integrated or unified-memory devices can access system RAM, which may also be used by CPU applications, the OS and other devices. OS policies, reserved regions, address mapping and allocator limits can restrict what is accessible. The installed physical capacity or reported shared-memory maximum is not guaranteed free dedicated VRAM. Actual available memory remains UNKNOWN unless established within the appropriate scope.

### Q04 — Lesson(s) 02

A unified virtual address space is an addressing abstraction: host and device allocations can be represented using one virtual address scheme on supported systems. Physical backing may still be separate host RAM and device memory. Addressing alone does not establish common physical storage, direct peer access, automatic coherence, zero-copy access or absence of synchronization requirements.

### Q05 — Lesson(s) 03

Scalar operations act on a single data element per conceptual operation. SIMD (Single Instruction, Multiple Data) applies an instruction across vector lanes containing multiple elements. SIMT (Single Instruction, Multiple Threads) presents logical threads with individual state and organizes groups of threads for instruction execution; physical hardware can use SIMD-like lanes to implement it. The programming abstraction is not identical to the physical execution machinery.

### Q06 — Lesson(s) 03, 04

Threads within a warp or wavefront may take different branches. Depending on architecture and compiler, different active subsets may execute different paths, reducing useful lane participation or increasing work. Modern scheduling does not make divergence free. Divergence is not evidence that the entire GPU has stopped or that all branches always run serially.

### Q07 — Lesson(s) 04

CUDA uses 32 threads per warp. 256 / 32 = **8 logical warps**. The division is exact; all groups are full in this launch geometry. This does not establish eight physical warp schedulers, simultaneous execution of all threads, occupancy or the number of cycles required. SIM.

### Q08 — Lesson(s) 04

No. AMD execution-group width varies by architecture and applicable mode; documented AMD designs include wave32 and wave64. Verify the exact GPU target and supported programming model. Do not convert every AMD thread count using 64 or assume that a wavefront maps to the same number of physical arithmetic units.

### Q09 — Lesson(s) 05

Registers hold per-thread working values in the programming model (the compiler may spill values). Shared memory, or LDS in the corresponding AMD context, provides explicitly managed group-scoped storage for cooperation; correct synchronization is needed. Caches generally retain copies automatically to exploit locality. Capacity, scope, latency and implementation vary; shared memory and cache are not necessarily physically separate on every design.

### Q10 — Lesson(s) 05, 06

Coalescing combines compatible memory requests from an execution group into the transactions needed to service them. Suitable nearby/aligned addresses can reduce transactions and wasted transferred bytes compared with scattered requests, improving effective bandwidth. Exact transaction count depends on architecture, alignment, element size and cache behavior.

### Q11 — Lesson(s) 06

Treat 18 Gb/s as the effective transfer rate per data pin, already expressed in bits per second. Peak bandwidth = (18 × 256) / 8 = 4,608 / 8 = **576 GB/s** (decimal). The result is a theoretical interface rate, not achieved bandwidth. No extra DDR factor should be applied to an already effective data rate. SIM.

### Q12 — Lesson(s) 06, 07

Assuming decimal GB and an effective or stipulated rate of 300 GB/s, t = 6 GB / (300 GB/s) = 0.02 s = **20 ms**. This excludes additional latency, contention and nonoverlapping work. The supplied inputs produce SIM evidence. If the bandwidth were a real sourced specification, the resulting theoretical prediction would be EST.

### Q13 — Lesson(s) 07

Full-duplex PCIe has distinct directions. Adding transmit and receive limits describes aggregate bidirectional capacity, not the capacity available for one transfer in a single direction. Negotiated generation/width, protocol overhead, host memory and device paths may lower effective payload bandwidth. Use a comparable one-direction rate for a one-way estimate.

### Q14 — Lesson(s) 08

The first vector is a row and the second a column: (1 × 2)(2 × 1) → (1 × 1). Multiply corresponding elements and sum: 2 × 4 + 3 × 5 = 8 + 15 = **23**. There are two scalar products and one textbook addition. No matrix accelerator is needed for this arithmetic. SIM.

### Q15 — Lesson(s) 08, 09

For A of shape M × K = 3 × 4 and B of shape K × N = 4 × 2, C is **3 × 2** (six output elements). Each element uses four products: 6 × 4 = **24 products**. The textbook sum uses three additions per element: 6 × 3 = **18 additions**. A conventional multiply-accumulate count uses 24 MAC terms × 2 FLOPs/MAC = **48 nominal FLOPs**. The textbook arithmetic total is 42 operations, while 48 is the specified nominal MAC convention, not a measured instruction count or FLOP/s. SIM.

### Q16 — Lesson(s) 09, 10

Sparse FP16 matrix peak and dense FP32 peak differ in input representation, eligible hardware paths, sparsity assumptions and potentially the convention for counting operations. A sparse theoretical rate may count equivalent dense work that need not actually be executed. Neither peak establishes the speed or accuracy of an arbitrary model. Compare matching precision, operation type, sparsity, counting convention, workload and quality constraints.

### Q17 — Lesson(s) 10

500 million = 500,000,000 values. FP32: 4 bytes/value × 500,000,000 = 2,000,000,000 bytes = **2 GB**. BF16 and FP16 each use 2 bytes/value, giving 1,000,000,000 bytes = **1 GB** each. These decimal quantities are bare payloads, not complete allocation requirements. Metadata, copies, temporary buffers and allocator overhead may add memory. SIM.

### Q18 — Lesson(s) 10

BF16 uses 8 exponent bits and 7 explicit fraction bits; FP16 uses 5 exponent bits and 10 explicit fraction bits. Both use 16 total bits including sign. BF16 has a wider exponent range, whereas FP16 can distinguish more nearby normal values within a common exponent interval. Neither is universally more accurate in all computations; overflow, underflow, rounding and accumulation format matter.

### Q19 — Lesson(s) 10

Use q = clip(round(x/s) + z, −128, 127), with nearest-even rounding, and reconstructed x̂ = s(q−z). Here x/s = 0.74/0.1 = 7.4; round to 7, add z = 0, no clipping needed. **q = 7**, x̂ = 0.1 × 7 = **0.7**; absolute reconstruction error = |0.74 − 0.7| = **0.04**. Treat decimal inputs exactly for this paper exercise; actual floating-point implementation can have representation effects. SIM.

### Q20 — Lesson(s) 11, 16

No. The CUDA version shown by nvidia-smi refers to the CUDA capability supported by the installed driver/user-mode driver interface, not necessarily an installed CUDA toolkit or the runtime bundled with a framework. A toolkit can be absent. Use exact existing version evidence and the relevant support matrix, with no changes or installations during this module. A displayed version alone cannot establish successful application execution.

### Q21 — Lesson(s) 11, 16

Device visibility is not proof that a particular framework can execute on it. If the specified build is known unsupported, reject that proposed GPU route. Identify exact device/architecture, OS, driver, runtime/libraries and framework build, then compare the documented support conditions. Preserve unknown fields and use a paper comparison or a separately approved alternative. Do not install, replace drivers or execute a rejected workload.

### Q22 — Lesson(s) 12

For one logical thread per element, block size B = 64 and N = 130. G = ceil(130/64) = **3 blocks**; launched logical positions L = 3 × 64 = **192**. Excess positions = 192 − 130 = **62**. Indices 0–129 are valid; 130–191 must skip data access. All threads in this simple mapping should evaluate an appropriate bound, not only the excess positions; these counts do not describe occupancy or physical cores. SIM.

### Q23 — Lesson(s) 13

MXU means matrix multiplication unit in documented Google TPU architectures. It is a specialized matrix multiply-accumulate resource, implemented with systolic-array dataflow in documented generations. Scalar and vector units serve other operations. Its design, data types and dimensions depend on generation. It is not a universal synonym for a GPU Tensor Core or a whole TPU.

### Q24 — Lesson(s) 13

An NPU may efficiently execute supported neural-network operations locally and can reduce energy or latency relative to an alternative under matching conditions. Suitability depends on model operators, shapes, precision, runtime/compiler support, memory, quality and full-system overhead. Local execution can also avoid some network delays, but does not guarantee that all data stays local or that every model fits. Verify support before declaring suitability.

### Q25 — Lesson(s) 14

No. Two 16 GiB GPUs have two local memory pools; 32 GiB aggregate is not automatically a 32 GiB local allocation pool. A single 25 GiB allocation exceeds each nominal 16 GiB capacity. A deliberately supported partitioning or managed-memory design may distribute data, but per-device budgets, mapping, runtime support and communication overhead must be verified. Reject the automatic-fit claim. SIM.

### Q26 — Lesson(s) 14

All-reduce sum combines corresponding elements: [2+4, 3+7] = **[6, 10]**. Each participating rank receives the same result. Dividing by two gives **[3, 5]** for an equal-rank average; averaging is not inherent in a sum and sample-weighted gradients can require different treatment. The logical result does not specify a physical communication algorithm or transfer time. SIM.

### Q27 — Lesson(s) 15

Conventional gradient-based training commonly needs parameter gradients, retained forward intermediates for backward computation (or recomputation), optimizer-state arrays and temporary buffers; mixed-precision implementations may also retain extra parameter representations. Exact memory depends on optimizer, trainable parameters, precision, batch, architecture and allocator. Ordinary inference omits gradient and optimizer updates but still needs workspace and possibly request-state caches.

### Q28 — Lesson(s) 15

3 billion BF16 values × 2 bytes/value = 6,000,000,000 bytes = 6 GB. Add workspace and margin: 6 + 2 + 1 = **9 GB**. The live modeled weights plus workspace are 8 GB; margin is a planning allowance, not a measured allocation. This is a partial synthetic ledger, not proof the model fits a real device; additional caches or other allocations may be necessary. SIM.

### Q29 — Lesson(s) 16

No. An activity counter can represent the fraction of a sampling interval during which a defined engine was active, not fraction of peak arithmetic performance. Vendor metric definition, sample window and engine scope matter. Occupancy, achieved FLOP/s, bandwidth, application latency and throughput are separate measures. Establish the achieved arithmetic rate and compatible theoretical peak, using matched operation and precision, before computing an efficiency ratio. No new benchmark is required here.

### Q30 — Lesson(s) 16

Under the supplied single-device ledger, with no release/reclaim or intervening usage change, nominal free = 16 − 14 = **2 GiB**. Request is 3 GiB, so the shortfall is 3 − 2 = **1 GiB** (1,024 MiB). Reject the proposed allocation; do not intentionally produce an OOM. Use paper-based alternatives such as revising the budget, reducing workload requirements or examining approved partitioning. This is a simulated rejection, not an observed failure. SIM.

### Q31 — Lesson(s) 15, 16

Allocated device-hours = 2 × 4 = 8 device-hours. Compute charge = 8 × ₹50 = ₹400. Add ₹100 other charges: **₹500** before contingency. This is hypothetical arithmetic, not a current quotation or spending authorization. The module’s additional budget is ₹0: do not provision any paid resource. SIM.

### Q32 — Lesson(s) 01–16

No. A published memory-capacity figure is SPEC for the named configuration. A ratio derived from compatible published specifications is EST; a hypothetical calculation is SIM. OBS requires an actual authorized direct observation with a documented method, scope and conditions. Capacity comparison is not a performance benchmark. Any later benchmark would require separate authorization, matched workloads, quality and measurement boundaries; this module does not require or permit running one to obtain evidence.

## 5. Diagnose knowledge gaps and plan remediation

Review the original attempt and identify the cause of each wrong or incomplete answer. A unit-conversion error requires a different remedy from confusing a logical thread with a physical core. Revisit only the relevant lessons; if several gaps share a cause, consolidate the revision but demonstrate each missed competency independently. Use the following routing table after marking.

| Lesson | Original question coverage | Common failure to address | Remediation objective |
|---|---|---|---|
| L01 — CPU versus GPU | Q01–02, Q32 | Assuming GPU is always faster; confusing rate and duration | Explain parallelism, overhead and matched measurements |
| L02 — Integrated/discrete memory | Q03–04 | Adding shared RAM as extra VRAM; address equals physical storage | Draw separate address and storage abstractions |
| L03 — SIMD/SIMT | Q05–06 | Equating logical threads and hardware lanes | Explain scalar/vector/group execution and masks |
| L04 — SM/CU, warps/wavefronts | Q06–08 | Universal group width or simultaneous execution | Verify architecture-specific group width and logical counts |
| L05 — Memory hierarchy | Q09–10 | Treating shared memory as an automatic cache | Identify scope, lifetime and reuse; explain access pattern |
| L06 — GDDR/HBM bandwidth | Q10–12 | Bits versus bytes; peak versus achieved | Recompute bandwidth and traffic/rate with units |
| L07 — PCIe transfers | Q12–13 | Summing opposite directions for a one-way copy | Draw directional paths and estimate duration |
| L08 — Matrix arithmetic | Q14–15 | Incorrect shapes or textbook additions | Trace one output and count products/additions |
| L09 — Specialized matrix units | Q15–16 | Treating sparse peak as universal speed | Compare equivalent arithmetic conventions and eligibility |
| L10 — Precision | Q16–19 | Treating equal bit width as equal range/precision | Calculate payload, rounding and reconstruction error |
| L11 — Drivers and runtimes | Q20–21 | Equating inventory/version with compatibility | Build a version-specific compatibility chain |
| L12 — Launch geometry | Q22 | Floor division or physical core inference | Trace all logical positions and guard excess accesses |
| L13 — TPU/NPU/ASIC | Q23–24 | Treating all matrix units or NPUs as identical | Explain specialization with implementation constraints |
| L14 — Multi-GPU | Q25–26 | Automatic memory pooling or implicit averaging | Calculate per-device capacity and collective results |
| L15 — Training/inference | Q27–28, Q31 | Weight-only sizing or universal memory multiplier | Construct separate planning ledgers and hypothetical costs |
| L16 — Diagnosis | Q20–21, Q29–31 | Activity equals efficiency; executing infeasible requests | Interpret scope/window, preserve unknowns and reject unsafe plans |
| All lessons — evidence | Q32 and any unsupported claim | SPEC/SIM presented as OBS | Classify inputs/results and disclose limitations |

### 5.1 Remediation record

For each failed competency, retain: original question ID; original answer and score; lesson/section reviewed; precise error; corrected principle; new question ID; independent calculation or explanation; actual date and any assistance; result and residual gap. Use statuses NOT STARTED, IN PROGRESS, REMEDIATE, PASS and BLOCKED consistently with the learning journal. If the equivalent item is already familiar from reading its key, ask a reviewer for another comparable item with different inputs; memorized solutions are not new evidence. Do not use the unseen final mastery assessment as a practice bank.

```text
Original answer → identify underlying error → revisit relevant lesson
                         ↓
              independent equivalent question
                         ↓
            verify and retain actual new evidence
                         ↓
          resolved / still needs targeted remediation
```

## 6. Equivalent-question bank — unscored remediation only

These supplementary questions are not part of the original 32-point assessment. Use them after targeted review, for the corresponding missed competency. Preserve your independent attempt before looking at section 6.2. For a new full formative attempt, a reviewer can prepare a fresh, comparable 32-question version covering the same original competencies, using the same one-point rule and 26/32 target. Do not combine scores from different versions or count this bank as extra credit. The bank is formative practice, not the unseen mastery assessment.

### 6.1 Independent equivalent questions

**R01 (Q01)** — A single dependent chain of 20 operations starts on the host. Explain why sending it to a discrete GPU may increase elapsed time.

**R02 (Q02)** — 360 completed items in 150 ms. Calculate interval throughput and explain why this is not necessarily per-item latency.

**R03 (Q03)** — An iGPU system has 16 GiB RAM and reports an 8 GiB shared GPU limit. Can you assume 8 GiB is free, or add it to the 16 GiB as extra physical memory?

**R04 (Q04)** — A discrete GPU runtime accepts host and device pointer values in a common address scheme. Does that prove all data is stored in GPU VRAM and no copies are needed?

**R05 (Q05)** — Explain the difference between adding two scalar values, a four-lane vector addition, and four logical threads each adding its own pair.

**R06 (Q06)** — In a conceptual execution group, half of the threads need branch A and half branch B. Why might this be less efficient than all threads taking the same branch?

**R07 (Q07)** — How many logical CUDA warps are associated with a 160-thread block? What does this not tell you?

**R08 (Q08)** — Two AMD devices use documented wave32 and wave64 modes respectively. How many groups cover 128 logical threads on each?

**R09 (Q09)** — A block repeatedly uses one small input tile, and each thread maintains a private accumulator. Identify suitable conceptual storage for the tile and accumulator, and describe the cache role.

**R10 (Q10)** — Compare neighboring threads reading adjacent aligned 4-byte elements versus widely separated elements. Which pattern tends to improve coalescing, and why is the exact gain unknown?

**R11 (Q11)** — A memory interface is 192 bits wide and has an effective rate of 20 Gb/s per pin. Find the theoretical decimal bandwidth.

**R12 (Q12)** — Calculate ideal time for 9 GB at an assumed 450 GB/s. Explain the evidence category.

**R13 (Q13)** — A hypothetical full-duplex link has 24 GB/s in each direction. A one-way 12 GB transfer uses which rate and has what ideal time?

**R14 (Q14)** — Multiply row [3, 5] by column [2, 4]. Show the two products and final sum.

**R15 (Q15)** — A 2 × 5 matrix multiplies a 5 × 3 matrix. Give output shape, product count, textbook additions and nominal FLOPs at two per MAC term.

**R16 (Q16)** — One device advertises sparse BF16 matrix throughput and another dense BF16 matrix throughput. Is the ratio automatically a model speedup?

**R17 (Q17)** — Find decimal payloads for 750 million values stored in FP32, BF16 and FP16.

**R18 (Q18)** — Which format, BF16 or FP16, generally offers finer spacing near 1, and which has wider exponent range? Explain using the bit allocation.

**R19 (Q19)** — Quantize x = −0.86, scale = 0.2, signed INT8 zero point = 0, with nearest-even rounding. Give q, reconstruction and absolute error.

**R20 (Q20)** — A supplied report shows a CUDA version field but no toolkit inventory or framework details. What can and cannot be concluded?

**R21 (Q21)** — A GPU is listed by an OS, but the supplied framework package explicitly supports only CPU execution. State the route decision and two safe next checks.

**R22 (Q22)** — Map 193 elements using blocks of 96 logical threads. Give blocks, total positions, excess count and valid index range.

**R23 (Q23)** — Draw or describe how a small systolic matrix unit reuses operands. Explain why the diagram does not identify every TPU design.

**R24 (Q24)** — A battery-powered device needs a supported image-classification model. Explain why an NPU is a candidate and what must be checked before choosing it.

**R25 (Q25)** — Two 12 GiB GPUs are available. Does an ordinary single-device allocation of 18 GiB fit automatically? What would an explicitly supported alternative require?

**R26 (Q26)** — Find the all-reduce sum of [1, 6] and [5, 2] and the equal-rank average. Where is the reduced result available?

**R27 (Q27)** — Why might two training runs of the same model have different memory requirements even when model weight storage is identical?

**R28 (Q28)** — A 2.5-billion-parameter BF16 model has 2.5 GB workspace and 0.5 GB margin. Find the stated planning quantity.

**R29 (Q29)** — An activity monitor shows 100% during one short interval. Requests are slow. Can you infer a compute bottleneck or maximum FLOP/s?

**R30 (Q30)** — A synthetic 20 GiB device has 17.5 GiB occupied, with no reclaim. A proposed allocation needs 3 GiB. Calculate free and shortfall; decide what to do.

**R31 (Q31)** — Three devices reserved hypothetically for two hours at ₹75/device-hour, plus ₹40 other charges. Compute total and state whether to spend it here.

**R32 (Q32)** — A manufacturer lists peak bandwidth, and you divide a hypothetical transfer size by it. Classify the published value and the derived conditional estimate. Have you measured speed?

---

### 6.2 Equivalent-question verification key

Read only after preserving the corresponding new attempt.

**R01.** Little independent work; dispatch and possible data transfer/completion overhead can dominate. A CPU may finish sooner; actual result requires comparable measurements.

**R02.** 150 ms = 0.150 s; 360 / 0.150 = 2,400 items/s. Batch processing and overlap can make reciprocal throughput different from request latency.

**R03.** No to both. It is a possible shared-memory limit within a system-memory accounting scheme; availability depends on current usage and platform limits.

**R04.** No. Address representation, physical location, access permissions, transfer/migration and synchronization are separate properties.

**R05.** Scalar: one pair per scalar operation; SIMD: one vector instruction across lanes; SIMT: logical per-thread work grouped for execution, with independent thread state.

**R06.** Different paths may require execution with different active masks, reducing useful participation. Actual overhead depends on instruction paths and implementation.

**R07.** 160 / 32 = 5 warps. It does not establish simultaneous execution, residency, physical lanes or completion time.

**R08.** 128 / 32 = 4; 128 / 64 = 2. These are logical group counts only; use the documented mode.

**R09.** Group-scoped shared memory/LDS for explicit tile reuse, registers for private accumulators where possible, caches for hardware-managed reuse. Actual mapping and capacity are implementation-dependent.

**R10.** Adjacent suitably aligned reads often need fewer transactions; architecture, alignment, cache and actual access pattern determine exact traffic and speed.

**R11.** 20 × 192 / 8 = 480 GB/s. This is a modeled interface peak, not a measured rate.

**R12.** 9 / 450 = 0.020 s = 20 ms. SIM when both inputs are hypothetical; not an actual measurement.

**R13.** 24 GB/s, not 48 GB/s; 12 / 24 = 0.5 s = 500 ms before overhead. SIM.

**R14.** 3 × 2 + 5 × 4 = 6 + 20 = 26, a 1 × 1 output.

**R15.** 2 × 3 output; 2 × 3 × 5 = 30 products; 6 × 4 = 24 additions; 2 × 30 = 60 nominal FLOPs.

**R16.** No. Match sparsity, supported shapes/operators, accumulation, operation-counting method and workload/quality; actual achieved performance requires measurement.

**R17.** FP32: 0.75 billion × 4 = 3 GB; BF16 and FP16: 0.75 billion × 2 = 1.5 GB each, excluding overhead.

**R18.** FP16 has 10 explicit fraction bits versus BF16’s 7, so finer spacing in the shared normal interval; BF16 has 8 exponent bits versus 5, so wider exponent range.

**R19.** −0.86/0.2 = −4.3; q = −4; x̂ = −0.8; |−0.86 − (−0.8)| = 0.06. No saturation.

**R20.** The driver advertises support information; installed toolkit and framework backend remain UNKNOWN. Verify existing documentation and authorized inventory, without installing or changing anything.

**R21.** Reject GPU execution through that build. Verify the existing framework build/backend and the version-specific OS/device/driver/runtime requirements using supplied or authorized records. Do not change the environment.

**R22.** ceil(193/96) = 3; 288 positions; 95 excess; valid 0–192. Guard accesses to indices 193–287.

**R23.** Operands move through neighboring processing elements, which accumulate partial products; local reuse can reduce repeated external reads. Array dimensions, dataflow and supported formats depend on implementation.

**R24.** Potential energy/latency benefits for supported inference. Check operator, shape and precision support, memory, runtime, actual quality and end-to-end energy/latency; do not assume all workloads accelerate.

**R25.** No; 18 > 12 on either device. A partitioned design needs supported mapping and per-device memory ledgers plus communication/workspace overhead and compatibility verification.

**R26.** Sum [6, 8] on both ranks; dividing by two gives [3, 4].

**R27.** Different optimizers, trainable subsets, retained activations, batch sizes, checkpointing, auxiliary copies or workspace change live allocations. No universal bytes-per-parameter multiplier.

**R28.** 2.5 billion × 2 bytes = 5 GB; 5 + 2.5 + 0.5 = 8 GB. A conditional ledger only.

**R29.** No. Need aligned workload, latency, queueing and resource evidence, and compatible actual rate and peak for an efficiency ratio. Preserve competing hypotheses.

**R30.** Free 2.5 GiB; shortfall 0.5 GiB = 512 MiB. Reject and do not execute. SIM, not OBS.

**R31.** 6 device-hours × ₹75 = ₹450; plus ₹40 = ₹490 before contingency. SIM; no paid execution is authorized.

**R32.** Published value SPEC; conditional estimate using a real specification EST (identify synthetic traffic separately). No OBS or actual benchmark.

## 7. Formative readiness and handoff

Use the following decisions to record the assessment result. The threshold is proposed by the original module roadmap; apply any additional authoritative parent-stage governance when available. The formative check is not the formal project acceptance or the final module mastery decision.

| Condition | Decision |
|---|---|
| Original or independently reviewed equivalent full assessment ≥26/32; missed competencies addressed with independent analogous attempts; safety/evidence errors remediated; no unresolved veto; applicable preparation complete | PASS for formative readiness |
| Score below 26/32, or missed competency or safety/evidence misunderstanding remains correctable | REMEDIATE; complete targeted work and, if below threshold, a fresh full assessment under equivalent conditions |
| Necessary preparation, independent verification or safe remediation unavailable; unresolved actual safety/integrity veto | BLOCKED for progression; record reason and obtain required review |
| Assessment not yet started or incomplete | NOT STARTED or IN PROGRESS; no passing status |

Illustrative outcomes (SIM): 26/32 with all missed competencies subsequently demonstrated and no unresolved safety/evidence issue meets the numerical and remediation conditions. A score of 31/32 with an uncorrected claim that a synthetic OOM actually occurred does not establish readiness. A score of 25/32 fails the numerical gate regardless of the absence of safety errors. A perfect score does not override an independently unaccepted project or an unresolved veto. Record the actual outcome rather than one of these examples.

### 7.1 Private assessment record

| Field | Learner record |
|---|---|
| Date and learning route | |
| Prerequisite/project acceptance evidence | |
| Original first-attempt evidence ID | |
| Original score /32 and percentage | |
| Assistance received (if any) | |
| Missed question IDs and lesson gaps | |
| Safety/evidence errors and status | |
| Analogous independent attempts and outcomes | |
| Fresh full assessment ID and score (if required) | |
| Remaining UNKNOWN fields or limitations | |
| Privacy, authorization and zero-spend check | |
| Actual formative status and rationale | |
| Reviewer or self-check scope; review date if applicable | |
| Next action | |

Self-marking is appropriate for this formative document; do not invent an independent reviewer or use self-marking to replace the independently accepted project. Keep all first attempts, correction records and actual results in your private workspace, and update the assessment entry in [learning-notes.md](learning-notes.md). If you chose Path B, record that no live GPU performance was measured. If Path A was used earlier for authorized inventory, distinguish those observations from this paper-only quiz.

### 7.2 Transition to the final module assessment

The separate final module review uses unseen values and scenarios. It assesses conceptual explanation (30%), numerical reasoning (25%), practical project (35%) and safety/evidence review (10%). The original proposed progression threshold is at least 80% weighted overall, each component at least 70% of its own points, independently accepted project meeting its own rubric, formative score at least 26/32 and all vetoes resolved. The project threshold remains at least 80/100 with individual criterion floors; the formative score is not folded into the weighted score. Do not claim readiness for module 17 from the formative result alone.

**Next learning file:** [module-review-and-mastery-check.md](module-review-and-mastery-check.md). Complete that assessment only after the applicable preparation and formative readiness requirements are met.
