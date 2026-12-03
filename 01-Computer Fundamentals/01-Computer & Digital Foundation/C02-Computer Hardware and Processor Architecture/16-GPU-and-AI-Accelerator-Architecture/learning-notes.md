# Module 16 — Learning Notes and Mastery Journal

## 1. Identity and purpose

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| Current file | `learning-notes.md` |
| Purpose | Personal learning journal, evidence record, correction log and mastery tracker |

Read the module `README.md` first. Use this document throughout the module, rather than reading it once and marking it complete. Its purpose is to help you build and demonstrate your own understanding of GPU and accelerator architecture, not to replace the 16 theoretical lessons, guided laboratory, independent laboratory, project or final assessment.

The initial template contains prompts, worked teaching examples and empty records. None of these establishes that you have completed a lesson or performed a practical investigation. Complete the entries as you study. Keep your original attempts, corrections and later independent attempts separate.

**Study method:** learn → explain in your own words → draw or calculate → check → practice independently → correct mistakes → verify mastery → record the next action.

### 1.1 Start-of-module record

Transfer your readiness results and study plan from the module README; you do not need to repeat a diagnostic that you have already completed successfully.

| Field | Your record |
|---|---|
| Start date | |
| Learning route (A or B) | |
| Workspace/authorization status (sanitized) | |
| Readiness diagnostic result (out of 8) | |
| Prerequisite gaps and planned revisits | |
| Estimated study time (roadmap: 32–44 hours) | |
| Tools already available | |
| Approved incremental spending | ₹0 |
| Live GPU measurement status at start | Not observed |
| First scheduled lesson | `01-cpu-versus-gpu-design-goals-latency-and-throughput.md` |

Path A means optional, authorized read-only observations using existing tools. Path B means hardware-free study using paper, calculator, supplied specifications and synthetic data. Path B is the default and is sufficient for the core learning objectives. A lack of hardware is not a failed learning outcome. If the stage-approved workspace or permission is uncertain, use paper and Path B. Record any later route change and its reason.

## 2. How to maintain your learning record

### 2.1 Before, during and after each lesson

**Before studying:** read the objectives; identify what you already know; try the prerequisite check; record gaps without guessing. Revisit the earlier module if necessary.

**During studying:** record definitions in your own words, label each diagram, and explain how components interact. Write calculations with their inputs, units and assumptions. Distinguish a hardware fact from a simplified example or an inference.

**After studying:** close the lesson, answer the lesson's mastery question, reproduce a diagram or calculation, and explain an engineering trade-off. Preserve the first attempt before checking the answer. If you made a mistake, document the reason, then solve a different equivalent problem. A correct copied answer is not independent mastery.

A short, precise entry is more useful than copying entire lessons. Record one clear example and one misconception for each lesson, then add details when a gap becomes evident. If a topic is still unclear, mark it as needing remediation instead of advancing automatically.

### 2.2 Reusable session record

Fill one record per lesson, and append another when revisiting it. Use the lesson-specific prompts in section 4 to guide the record. If using paper, label the relevant page with the lesson number and date. If using an authorized local Markdown copy, paste this template below the relevant lesson heading. The original curriculum file names and positions remain unchanged.

```text
Lesson number and exact filename:
Date and study duration:
Learning route: A / B
Prerequisite readiness and gaps:
Learning objective in my words:
Concept explanation (what, why and how):
Components, responsibilities and relationships:
My diagram or diagram record ID (with explanation):
Worked calculation or conceptual example (with evidence ID):
Independent attempt (before looking at the answer):
Evidence class, source identifier/version/date or fixture ID:
Practical application and engineering trade-off:
Misconception or error corrected (why it was wrong):
Mastery question and my independent answer:
Verification method and outcome:
Status: NOT STARTED / IN PROGRESS / REMEDIATE / PASS / BLOCKED
Remaining uncertainty and next revisit:
Next action:
```

A non-numerical lesson may use a conceptual example instead of a calculation. Do not invent measurements to fill fields. Use `UNKNOWN` when a fact is not established, and `Not applicable` with a reason when a field genuinely does not apply.

### 2.3 Status definitions

| Status | Meaning | Action |
|---|---|---|
| NOT STARTED | No study evidence recorded | Start the lesson when ready |
| IN PROGRESS | Studying or checking work | Finish the lesson's required checks |
| REMEDIATE | A knowledge, calculation or reasoning gap remains | Correct the gap and attempt a new equivalent task |
| PASS | Required lesson checks independently demonstrated | Record evidence and proceed in the study sequence |
| BLOCKED | A required prerequisite or safe learning condition is unresolved | Resolve the blocker or use a permitted alternative |

If an optional hardware observation is unavailable, mark that observation `UNKNOWN` or not observed and continue on Path B. Do not mark the entire lesson BLOCKED merely for lacking a GPU. Do not record PASS simply because the file was read.

## 3. Evidence integrity and practical safety

### 3.1 Evidence classes

| Class | Meaning | Example |
|---|---|---|
| SPEC | Published hardware specification, with precise product identity and scope | Advertised memory capacity for a named variant |
| EST | Derived estimate with stated assumptions | Transfer-time estimate derived from a published peak rate |
| SIM | Synthetic or simulated teaching example, including arithmetic based only on invented inputs | A hypothetical memory ledger or telemetry case |
| OBS | Actual authorized direct observation | A value personally read from an existing device information tool |
| UNKNOWN | Evidence not available or insufficient | Whether a particular installed framework can execute on the GPU |

Classify both inputs and conclusions. For instance, a published peak bandwidth is SPEC; the ideal transfer time calculated from it is EST. It is not measured application throughput. A fictional device and rate used in an arithmetic exercise remain SIM. A published benchmark is a third party's reported measurement, not your own OBS and not a theoretical hardware specification; if consulted, label it explicitly as a published benchmark, record its workload and methodology separately, and do not generalize beyond that scope. The core module does not require benchmark execution or published benchmark comparisons.

A screenshot or command output is OBS only when actually collected in a permitted environment. Illustrative outputs and supplied synthetic traces are SIM. If a tool reports a value as unavailable, retain UNKNOWN rather than replacing it with an estimate presented as a fact.

### 3.2 Evidence entry template

Use identifiers such as `L06-E01`, `LAB-G-E01` or `PROJ-E01` for your own records. These identifiers are just labels; they do not create additional curriculum files.

| Field | Record |
|---|---|
| Evidence ID and lesson/activity | |
| Date and, if relevant, observation interval | |
| Evidence class and origin | |
| Device model/variant and per-device or aggregate scope (if applicable) | |
| OS, tool, driver, runtime and framework versions (only if relevant and independently known) | |
| Source identifier or fixture identifier; applicable version/edition and date | |
| Input value, unit and metric definition | |
| Assumptions and calculation or reasoning | |
| Result and its evidence class | |
| What this establishes | |
| What it does not establish | |
| Privacy/redaction check and next action | |

For a specification or version-dependent claim, consult the separate module roadmap reference material or the applicable official product documentation. Record a short source identifier (for example, the ID assigned in the roadmap) and applicable version, date and product scope in your personal notes. Keep any necessary external references in your private supporting evidence rather than adding a research bibliography to this educational template. If a source has changed, preserve the old entry, note the new version/date and reassess the affected claim. Do not claim to have consulted documentation that you did not read.

### 3.3 Worked example of a complete short note

The following is an illustrative note, not your own learning evidence and not a hardware measurement.

| Field | Example entry |
|---|---|
| Lesson | L06 — GDDR, HBM and memory bandwidth |
| Evidence ID | L06-EXAMPLE (SIM) |
| Date / route | Example only; Path B |
| Concept | Bandwidth is data transferred per unit time, not storage capacity |
| Inputs | Synthetic pin rate 16 Gb/s; interface width 256 bits |
| Calculation | 16 × 256 ÷ 8 = 512 GB/s theoretical bandwidth |
| Assumptions | Decimal units; stated interface rate; no overhead modeled |
| Diagram | Memory chips ↔ memory interface ↔ accelerator |
| Misconception corrected | 512 GB/s does not mean 512 GB of installed memory |
| Application / trade-off | A bandwidth-sensitive workload may benefit from faster memory only if the working set and access pattern allow it |
| Independent check | 20 × 128 ÷ 8 = 320 GB/s; 0.64 GB ÷ 320 GB/s = 0.002 s = 2 ms (SIM ideal bound) |
| Verification basis | Teaching fixture and arithmetic; no hardware observed |
| Limitation | Actual bandwidth and usable memory are UNKNOWN |
| Status | Example only; learner mastery not assessed |

For your actual L06 entry, write a new example yourself and check its units. Do not copy this example as independent work.

### 3.4 Safety rules for notes and optional observations

- Use paper, a calculator or an existing trusted editor; no additional spending, GPU purchase, toolkit installation, paid cloud resources or GPU workload execution is required.
- Only inspect an existing device when explicitly authorized, using permitted read-only procedures from the later lab. Do not request administrator access or initiate new remote access.
- Do not alter driver, BIOS, firmware, clock, power, memory or security settings; reset devices; terminate processes; run stress tests; or deliberately trigger out-of-memory errors.
- Stop if permission is unclear, tools fail, hardware warnings appear or you are unsure of the procedure. Switch to Path B and record the limitation.
- Retain only minimal, relevant information. Exclude credentials, device serial numbers, UUIDs, hostnames, usernames, unrelated process listings and real datasets. Do not copy unredacted screenshots or logs. Record only necessary, permitted versions and non-identifying values.
- Keep capacity calculations on paper. Reject a workload that exceeds its planning limit. Never attempt the allocation just to demonstrate failure.
- A device being visible is not proof of runtime/framework compatibility. Operating system, hardware, software version and metric semantics may differ across Windows, Linux and macOS. Record unknowns without trying to fix the system.

## 4. Lesson-by-lesson learning journal

All entries below start as NOT STARTED. For each, complete the full session record from section 2.2 in your own words and attach the indicated evidence (or refer to your paper notes). The prompts are a study guide, not a replacement for the full lessons. All additional numerical exercises here are synthetic teaching cases. Attempt them before checking section 5.4. Use the corresponding lesson's own mastery verification as well.

### 01 — `01-cpu-versus-gpu-design-goals-latency-and-throughput.md`

**Focus:** CPU/GPU design goals, serial and parallel work, latency versus throughput, overhead and end-to-end speedup.

**Prerequisite recall:** Recall modules 01, 02, 03, 04 and 05: processor roles, arithmetic, time units and memory.

**Journal tasks:**

- Diagram or conceptual trace: Draw CPU-only and host-plus-GPU paths; identify where dispatch, data transfer and compute occur.
- Independent practice (SIM): A batch of 120 items takes 120 ms on a CPU. An alternative takes 15 ms compute and 25 ms other sequential work. Find throughput for both and end-to-end speedup.
- Explain without notes: Why might a branching parser run better on a CPU while a large independent arithmetic batch benefits from a GPU? Why is device time alone insufficient?
- Engineering reflection: Explain a latency/throughput trade-off for future interactive inference.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L01-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 02 — `02-integrated-versus-discrete-gpus-and-shared-memory.md`

**Focus:** Integrated and discrete GPU designs, shared physical memory, dedicated memory, unified addressing and contention.

**Prerequisite recall:** Recall modules 01, 05 and 07; use L01 placement reasoning.

**Journal tasks:**

- Diagram or conceptual trace: Draw two memory-pool diagrams, including CPU/OS use and host-device connection when applicable.
- Independent practice (SIM): A synthetic shared pool has 24 GiB total, 11 GiB already used and 4 GiB planning reserve. Calculate remaining planning headroom. Explain why it is not dedicated VRAM.
- Explain without notes: Can a discrete GPU with 8 GiB VRAM and a host with 16 GiB RAM automatically provide one 24 GiB device allocation? Why not?
- Engineering reflection: Identify one benefit and one constraint of sharing memory; separate physical storage from address mapping.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L02-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 03 — `03-scalar-vector-simd-and-simt-execution-intuition.md`

**Focus:** Scalar and vector computation, SIMD, SIMT, logical threads, masks and divergence.

**Prerequisite recall:** Recall ALU and instruction execution (03–04) and L01–02.

**Journal tasks:**

- Diagram or conceptual trace: Draw a toy four-lane group and map elements to independent logical threads.
- Independent practice (SIM): Add [3, 5, 7, 9] and [1, 2, 3, 4]. Then label a toy conditional where lanes 0 and 3 take path A, lanes 1 and 2 take B. Write masks in lane order 0–3.
- Explain without notes: Explain SIMD versus SIMT and why divergence can reduce efficiency without predicting an exact speedup.
- Engineering reflection: Connect regular numerical work and irregular branching to accelerator suitability.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L03-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 04 — `04-gpu-cores-streaming-multiprocessors-warps-and-wavefronts.md`

**Focus:** NVIDIA SMs, AMD CUs, execution units, resident groups, warp/wavefront and resource-limited occupancy.

**Prerequisite recall:** Recall module 04 and L01, L03.

**Journal tasks:**

- Diagram or conceptual trace: Draw chip → SM/CU → scheduler, execution resources and resident groups; label vendor terminology.
- Independent practice (SIM): For 192 logical threads in one groupable workload, count groups at width 32 and at an assumed width 64.
- Explain without notes: Why do these group counts not establish physical core counts, simultaneous execution cycles or relative speed? Distinguish occupancy from utilization.
- Engineering reflection: Record a resource constraint that could limit residency and why more occupancy need not improve performance.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L04-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 05 — `05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md`

**Focus:** Registers, group-scoped shared storage/LDS, caches, global memory, locality, scope, coalescing and spilling awareness.

**Prerequisite recall:** Recall module 05 and L03–04; use module 09 address-space intuition if available.

**Journal tasks:**

- Diagram or conceptual trace: Draw memory hierarchy and annotate ownership, visibility, reuse and scope; distinguish shared system RAM from on-chip shared storage.
- Independent practice (SIM): A toy group of 16 outputs uses the same 5 inputs. Compare naive logical input reads with ideal one-time staging.
- Explain without notes: Why is that read-count ratio not a measured speedup? What distinguishes CUDA local memory from AMD LDS?
- Engineering reflection: Explain how reuse can reduce slower-layer traffic and why limited on-chip memory can constrain residency.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L05-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 06 — `06-gddr-hbm-and-memory-bandwidth.md`

**Focus:** GDDR, HBM, interface width, pin rate, capacity, peak versus achieved bandwidth.

**Prerequisite recall:** Recall bits/bytes, memory hierarchy and device interfaces (02, 05, 07), and L05.

**Journal tasks:**

- Diagram or conceptual trace: Draw conceptual memory-interface layouts; label capacity separately from rate.
- Independent practice (SIM): Use a synthetic 14 Gb/s pin rate and 256-bit interface. Calculate peak GB/s and ideal time for 0.896 GB.
- Explain without notes: Why does the bandwidth equation not reveal installed capacity or actual elapsed time?
- Engineering reflection: Record how a workload can be constrained by capacity, bandwidth or neither; do not infer a universal technology winner.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L06-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 07 — `07-host-device-data-transfer-pcie-and-transfer-overhead.md`

**Focus:** Host/device memory, PCIe link scope and direction, DMA intuition, dispatch, synchronization and overlap awareness.

**Prerequisite recall:** Recall modules 05 and 07, plus L02, L05–06.

**Journal tasks:**

- Diagram or conceptual trace: Draw disk → host memory → discrete accelerator → host result, distinguishing local memory from interconnect.
- Independent practice (SIM): At an assumed 12 GB/s in each direction, transfer 0.24 GB input and 0.06 GB output. Add 3 ms dispatch and 12 ms computation; assume no overlap. Find total time.
- Explain without notes: Why cannot a bidirectional aggregate link rate be used as one-way payload throughput? When might overlap be possible?
- Engineering reflection: Explain how retaining data on device or batching may change end-to-end latency and cost.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L07-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 08 — `08-matrix-multiplication-and-multiply-accumulate-intuition.md`

**Focus:** Rows, columns, shapes, dot products, MAC, arithmetic counts and reuse.

**Prerequisite recall:** Recall basic arithmetic and ALU concepts (02–04), L01, L03 and L05.

**Journal tasks:**

- Diagram or conceptual trace: Draw two small input matrices and the row-by-column flow for one output.
- Independent practice (SIM): Multiply [[1, 3], [2, 0]] by [[2, 1], [4, 5]]. Count exact multiplications/additions and FLOPs under the 2MKN MAC convention.
- Explain without notes: What does the inner dimension control? Why are operation counts not elapsed time?
- Engineering reflection: Explain how independent outputs and reuse make dense matrix work a candidate for acceleration.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L08-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 09 — `09-tensor-cores-and-specialized-matrix-units.md`

**Focus:** Specialized matrix units, general arithmetic lanes, supported formats/shapes and dense versus sparse peak rates.

**Prerequisite recall:** Recall L03–05, L08 and numerical representation from module 02.

**Journal tasks:**

- Diagram or conceptual trace: Draw a tile of outputs mapped conceptually to multiple MAC units, not an exact chip diagram.
- Independent practice (SIM): Compare two synthetic claims: dense FP32 40 TFLOPS versus sparse FP16 320 TFLOPS. Explain why the arithmetic ratio of 8 is not a valid application speedup claim.
- Explain without notes: What format, sparsity, operator and software conditions must be established before comparing rates?
- Engineering reflection: Record one benefit and one eligibility or numerical-quality limitation of matrix acceleration.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L09-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 10 — `10-fp32-fp16-bf16-int8-and-precision-tradeoffs.md`

**Focus:** Format width, range, precision, rounding, accumulation, quantization and quality checks.

**Prerequisite recall:** Recall module 02 representation and L08–09 arithmetic.

**Journal tasks:**

- Diagram or conceptual trace: Draw sign/exponent/fraction fields for the three floating formats; represent signed INT8 separately.
- Independent practice (SIM): For 4 million values, find FP32, FP16, BF16 and INT8 payloads. With signed INT8 scale 0.1 and zero point 0, round 0.86 to the nearest integer after scaling and reconstruct it.
- Explain without notes: Why do FP16 and BF16 occupy equal bytes yet have different range and precision? Why does INT8 support not guarantee model quality?
- Engineering reflection: Explain storage vs compute vs accumulation precision and one accuracy/performance trade-off.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L10-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 11 — `11-gpu-drivers-cuda-rocm-and-compute-runtime-layers.md`

**Focus:** Hardware, firmware, driver, runtime, toolkit, library, framework and application; CUDA/ROCm compatibility.

**Prerequisite recall:** Recall modules 01, 07, 08 and 12 where studied; L02.

**Journal tasks:**

- Diagram or conceptual trace: Draw the software stack; label build-time toolkit use versus runtime execution.
- Independent practice (SIM): Synthetic record: device and driver are visible; framework build is unknown; toolkit installation is not observed. Classify what is established and what remains UNKNOWN.
- Explain without notes: Why is device visibility or a driver-reported CUDA interface version not proof of an installed toolkit or GPU-enabled framework?
- Engineering reflection: Prepare a version-specific compatibility table without installation or changes.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L11-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 12 — `12-gpu-kernels-threads-blocks-and-grids-conceptual.md`

**Focus:** Kernel, logical threads, blocks/workgroups, grid, indices, bounds and synchronization scope.

**Prerequisite recall:** Recall L03–05, L07, L11 and module 04 instructions.

**Journal tasks:**

- Diagram or conceptual trace: Draw a logical grid with a partially used final block; identify valid indices.
- Independent practice (SIM): For 385 elements and 128 threads per block, compute the number of blocks, logical threads and positions requiring a bounds check.
- Explain without notes: Why is a grid not a diagram of simultaneous physical lanes? Why is a GPU kernel not an OS kernel?
- Engineering reflection: Explain the trade-off between launch overhead, workload size and resource constraints without choosing a universal block size.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L12-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 13 — `13-accelerators-tpu-npu-and-ai-asics-overview.md`

**Focus:** GPU, TPU, NPU, ASIC, matrix/dataflow units, operator support and workload flexibility.

**Prerequisite recall:** Recall L01 and L08–11; module 07 SoC context.

**Journal tasks:**

- Diagram or conceptual trace: Draw host → accelerator runtime → supported operators → result; indicate possible fallback or unsupported execution.
- Independent practice (SIM): Compare an offline, low-power speech inference scenario with a large dense training scenario. Propose candidate classes and list unknown evidence.
- Explain without notes: Why does a specialized accelerator not necessarily win on all workloads? Why is ASIC a broad hardware design term?
- Engineering reflection: Record how operator coverage, quality, latency, memory, energy and tool support affect selection.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L13-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 14 — `14-multi-gpu-interconnects-nvlink-and-distributed-compute-awareness.md`

**Focus:** Separate memory pools, PCIe/NVLink and other interconnects, replication, partitioning, collective operations and communication overhead.

**Prerequisite recall:** Recall module 07, L02, L06–08, L11; module 13 networking if studied.

**Journal tasks:**

- Diagram or conceptual trace: Draw two devices on one host and then separate hosts; mark memory and communication boundaries.
- Independent practice (SIM): Average vectors [3, 5] and [7, 9]. Compare a 120 ms single-device task with 60 ms computation plus 20 ms communication on two devices (no overlap).
- Explain without notes: Can two 8 GiB devices automatically accept one 12 GiB allocation? Why does adding devices not guarantee proportional speedup?
- Engineering reflection: Identify a communication or memory-duplication trade-off and the evidence needed for a partitioned design.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L14-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 15 — `15-training-versus-inference-resource-profiles-intuition.md`

**Focus:** Weights, forward/backward computation, gradients, optimizer state, activation/workspace, request cache and batch trade-offs.

**Prerequisite recall:** Recall L06, L08–10, L12 and L14; no ML mathematics assumed.

**Journal tasks:**

- Diagram or conceptual trace: Draw conceptual training and inference flows, labeling which states differ.
- Independent practice (SIM): For 2B parameters stored as FP16, find weights-only payload. Assume inference requires 3 GB cache/workspace and 1 GB margin. Compare with a synthetic 7 GB planning limit.
- Explain without notes: Why are weights-only memory and total workload memory different? Which assumptions are needed for separate training and inference ledgers?
- Engineering reflection: Record the throughput/latency/quality and cost implications of batching and precision; avoid universal bytes-per-parameter rules.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L15-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

### 16 — `16-gpu-utilization-vram-oom-and-compatibility-diagnosis.md`

**Focus:** Device activity, capacity, allocator reservation, OOM, compatibility, hypotheses and safe next observations.

**Prerequisite recall:** Recall L02, L05–07, L10–11, L15; earlier OS/runtime/security concepts as available.

**Journal tasks:**

- Diagram or conceptual trace: Draw symptom → evidence → hypothesis → safe discriminating check → conditional conclusion.
- Independent practice (SIM): Synthetic: 12 GiB total, 10.5 GiB occupied, hypothetical 2 GiB new request. Compute nominal free capacity and shortfall. Do not allocate.
- Explain without notes: Explain how low GPU activity and high memory usage can coexist. Give two plausible hypotheses and two authorized non-disruptive checks; do not claim a root cause.
- Engineering reflection: Distinguish resource exhaustion, runtime incompatibility and input starvation; retain UNKNOWN where evidence is insufficient.

**Your record**

- Date, route and session record (section 2.2):
- Own explanation and diagram:
- First independent attempt and supporting calculation or reasoning:
- Evidence ID (suggested `L16-E01`), class, source/fixture identifier, version/date:
- Misconception, correction and new mastery attempt:
- Status: NOT STARTED
- Next revisit or handoff:

## 5. Reusable calculation and architecture worksheets

### 5.1 Calculation record

For every numerical problem, use the following sequence. Keep values in compatible units before substituting into a formula. Check the result against a second calculation or an inverse operation whenever possible.

| Step | My work |
|---|---|
| Problem and requested quantity | |
| Input values, units and evidence classes | |
| Assumptions, scope and comparison boundary | |
| Formula or counting convention | |
| Unit conversions | |
| Substitution and intermediate steps | |
| Result, unit and evidence class | |
| Independent check or inverse operation | |
| Meaning and limitations | |

Use decimal units (GB = 1,000,000,000 bytes; MB = 1,000,000 bytes) or binary units (GiB = 1,073,741,824 bytes; MiB = 1,048,576 bytes) as specified by the inputs. Do not silently substitute one for the other. Convert milliseconds to seconds when the desired rate is per second.

| Quantity | Reminder | Record your independent example under |
|---|---|---|
| Throughput | items ÷ elapsed seconds | L01 |
| Speedup | baseline time ÷ alternative time, same workload/boundary | L01, L14 |
| Capacity headroom | planning limit − estimated requirement | L02, L15–16 |
| Ideal memory-interface rate | pin rate in Gb/s × interface width in bits ÷ 8 | L06 |
| Ideal transfer time | data quantity ÷ stated compatible rate | L06–07 |
| Matrix arithmetic | M × K times K × N yields M × N; MKN products and MN(K−1) additions for an ordinary dot-product sum | L08 |
| Common matrix FLOP convention | 2MKN for multiply-accumulate counting | L08–09 |
| Weight payload | number of parameters × bytes/value (excluding other memory costs) | L10, L15 |
| Grid size | round up elements ÷ threads per block for the stated one-dimensional mapping | L12 |
| Hypothetical spend | allocated device-hours × assumed rate, plus stated other charges and reserve | Lab/project |
| Energy estimate | assumed average power in kW × hours | Lab/project |

A theoretical rate can yield an optimistic transfer-time bound; it does not give measured application latency. FLOP is a count, FLOP/s is a rate. Neither is a byte count. Always state precision, dense/sparse assumptions and comparison conditions for performance specifications.

### 5.2 Architecture diagram record

For each diagram, record its purpose, components, arrows, boundaries and one limitation. A conceptual diagram need not reproduce the physical floorplan of a processor.

| Diagram ID | Required representation | Key checks | My record/status |
|---|---|---|---|
| D01 | Host and device, with integrated alternative | Separate/shared physical pools; distinguish command path and data path | |
| D02 | Execution and memory hierarchy | Threads, blocks, groups, SM/CU, registers, scoped shared storage, caches, device memory | |
| D03 | Software stack | Driver, runtime, libraries/framework, application and hardware; toolkit distinct | |
| D04 | Multi-device topology inset | Per-device memory, interconnect versus network, replication versus partitioning | |
| D05 | Training versus inference | Parameters, forward computation, training gradients/optimizer, optional request cache | |

Use D01–D03 as the three core architecture diagrams for the later guided lab. Incorporate D04 as an inset and D05 in your workload reasoning. Redraw from memory rather than simply copying. Record vendor-specific differences and uncertainties.

### 5.3 Capability, compatibility and workload records

Use this compact capability worksheet when a later lesson or laboratory calls for a comparison. Leave unknown fields blank or mark UNKNOWN until you have adequate evidence.

| Field | Device/configuration A | Device/configuration B | Evidence ID/class and comparison caveat |
|---|---|---|---|
| Exact model, variant, form factor | | | |
| Integrated/discrete or other accelerator topology | | | |
| Physical memory type and advertised capacity | | | |
| Available/allocatable memory (if established) | | | |
| Published local memory bandwidth, units and scope | | | |
| Host/device or device/device link, direction and scope | | | |
| Published compute rate, precision and sparsity convention | | | |
| Relevant matrix/operator and format support | | | |
| Power label and definition (not assumed measured draw) | | | |
| Actual application performance (not required here) | | | |

**Compatibility record:** distinguish support documented for an exact combination from evidence of actual installed readiness. A documented supported combination alone is not a successful execution test.

| Layer | Exact configuration/version if known | Supported / unsupported / UNKNOWN | Evidence ID and limitation |
|---|---|---|---|
| Device/architecture and OS | | | |
| Driver | | | |
| Compute runtime/toolkit | | | |
| Libraries and framework build/backend | | | |
| Workload format/operators | | | |

**Workload memory ledger:** fill separate columns with explicit assumptions; a component may be absent or implementation-dependent. Do not count the same buffer twice. Use consistent units for the ledger and convert a device's advertised capacity when necessary.

| Component | Training estimate | Inference estimate | Assumption / evidence ID |
|---|---|---|---|
| Weights/parameters | | | |
| Gradients | | | |
| Optimizer state | | | |
| Activations and intermediate buffers | | | |
| Temporary workspace | | | |
| Request-specific cache (if relevant) | | | |
| Other distinct overhead | | | |
| Planning margin | | | |
| Total requirement | | | |
| Independently stated planning limit | | | |
| Headroom or shortfall | | | |
| Decision: reject / conditional planning fit / insufficient evidence | | | |

Include margin only once. A planning limit must specify whether it already excludes a reserve; avoid double-counting the same reserve. Conditional planning fit is not proof of successful allocation, compatible software or acceptable model quality. A rejected plan must remain a paper exercise.

**Diagnostic record:** distinguish symptom from hypothesis. Record the metric source, engine and sample window, if available. For an ambiguous case, retain at least two plausible explanations and a safe discriminating check for each.

| Field | My record |
|---|---|
| Case ID and evidence class | |
| Symptom, values, units and time window | |
| What the observation actually establishes | |
| Hypothesis 1 and safe check | |
| Hypothesis 2 and safe check | |
| Remaining uncertainties and compatibility context | |
| Resource/authorization stop condition | |
| Conditional conclusion and next action | |

### 5.4 Self-check for the additional journal exercises

Use these only after preserving your first attempts in section 4. These are solutions to the synthetic practice cases, not evidence of your mastery. For conceptual tasks, a complete answer must explain the mechanism and relevant limitations, not just reproduce the keywords below.

| Lesson | Check result or expected reasoning |
|---|---|
| L01 | 120/0.12 = 1,000 items/s; alternative 40 ms = 0.04 s; 3,000 items/s; 120/40 = 3× end-to-end speedup. |
| L02 | 24 − 11 − 4 = 9 GiB remaining planning headroom in the shared pool; it is not dedicated VRAM. |
| L03 | [4, 7, 10, 13]; path A mask 1001 and path B mask 0110, using the stated lane order. The group is illustrative only. |
| L04 | 192/32 = 6; 192/64 = 3. Width is an explicit assumption, not a universal hardware value. |
| L05 | 16 × 5 = 80 naive logical reads versus 5 ideal staged reads; caching, actual transactions, synchronization and other costs prevent equating this ratio to speedup. |
| L06 | 14 × 256 ÷ 8 = 448 GB/s; 0.896 ÷ 448 = 0.002 s = 2 ms ideal bound. |
| L07 | 0.24/12 = 20 ms; 0.06/12 = 5 ms; 20 + 5 + 3 + 12 = 40 ms, without overlap. |
| L08 | [[14, 16], [4, 2]]; 8 products and 4 additions in the textbook sum; 16 FLOPs under the MAC convention. |
| L09 | 320/40 = 8, but precision, sparsity, execution eligibility and workload differ. No application speedup can be inferred. |
| L10 | 16 MB, 8 MB, 8 MB, 4 MB respectively (decimal payload); round(0.86/0.1) = 9; reconstructed 0.9; absolute error 0.04. |
| L11 | Inventory and driver visibility are established within the synthetic case; toolkit installation, framework GPU support and actual execution remain UNKNOWN. |
| L12 | Round up 385/128 to 4 blocks; 512 logical threads; 127 out-of-range positions requiring guards. |
| L13 | A supported low-power NPU or other suitable accelerator could be a candidate for offline inference; a GPU or training-capable TPU could be a candidate for dense training. Need actual model/operator support, capacity, software, quality, latency, energy and cost evidence. |
| L14 | Average [5, 7]; 80 ms total; 120/80 = 1.5×. Memory pools remain separate absent a supported mapping/partition design. |
| L15 | 2B × 2 bytes = 4 GB weights; 4 + 3 + 1 = 8 GB; 1 GB above the 7 GB limit. Reject on paper. |
| L16 | 12 − 10.5 = 1.5 GiB nominal free; 2 − 1.5 = 0.5 GiB shortfall. Reject on paper; runtime constraints may reduce usable capacity further. |

If an answer differs, trace the mistake to a concept, formula, conversion, assumption or interpretation. Do not change the initial attempt to match the solution. Use a new equivalent problem to verify remediation.

## 6. Learning gaps, corrections and revision

Keep a cumulative record of conceptual and numerical errors. Example (illustrative only): confusing 8 GB of capacity with 8 GB/s of bandwidth is a unit/interpretation error; correcting it requires explaining a quantity versus a rate and solving a new transfer-time question.

| Gap ID/date | Lesson and original misunderstanding | Correction and reason | Revisit or new independent task | Outcome / status |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Suggested targeted revisits: L01 for end-to-end performance; L02/L05 for memory scope; L03–04/L12 for logical execution groups; L06–07 for units and data movement; L08–10 for matrix arithmetic and precision; L11/L16 for compatibility and telemetry; L14 for multi-device scaling; L15 for memory ledgers. Review earlier modules where a prerequisite, rather than the current explanation, is the source of the gap.

| Revisit date | Lesson or earlier prerequisite | New evidence/attempt | Result | Next review date or action |
|---|---|---|---|---|
| | | | | |
| | | | | |

Revision dates are personal study choices, not mandatory curriculum deadlines.

## 7. Laboratory and project evidence handoff

Use the dedicated lab/project instructions when you reach them. This journal tracks evidence and learning gaps; it does not substitute for their full procedures or acceptance criteria. Do not submit the solved guided example as independent lab or project evidence.

| Scheduled file | Evidence to retain | My status / evidence IDs |
|---|---|---|
| `Labs/README.md` | Route, safety and permission check, zero-spend preflight | NOT STARTED |
| `Labs/01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md` | Capability table, core diagrams, calculation worksheet, diagnostic hypotheses, exit check and limitations | NOT STARTED |
| `Labs/02-independent-practice-and-evidence.md` | New scenario, first independent attempt, calculations, corrections, provenance and unknowns | NOT STARTED |
| `Projects/README.md` | Scope, deliverables and selected route | NOT STARTED |
| `Projects/project-acceptance-criteria.md` | Read acceptance contract before project; retain applicable rubric | NOT STARTED |
| `Projects/01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md` | Independent technical report, reproducible calculations, compatibility, decision and defense | NOT STARTED |
| `practice-questions.md` | Closed-book answers, score, corrections and new attempts | NOT STARTED |
| `module-review-and-mastery-check.md` | Unseen tasks, final score, reviewed evidence, progression decision | NOT STARTED |

For each activity, also record the date, route, evidence IDs, any assistance received, remaining limitations, privacy check and next action. Keep the project report distinct from this journal. Reuse the underlying reasoning and your own evidence, not copied solutions. If switching from Path A to Path B, record the change and preserve the difference between observed and synthetic evidence.

## 8. Mastery tracking and final record

### 8.1 Lesson progress register

Update only after completing the corresponding record and checking independent understanding. Pass status requires evidence, not merely attendance or elapsed time.

| Lesson | Date | Status | Evidence IDs | Gap/next action |
|---|---|---|---|---|
| L01 | | NOT STARTED | | |
| L02 | | NOT STARTED | | |
| L03 | | NOT STARTED | | |
| L04 | | NOT STARTED | | |
| L05 | | NOT STARTED | | |
| L06 | | NOT STARTED | | |
| L07 | | NOT STARTED | | |
| L08 | | NOT STARTED | | |
| L09 | | NOT STARTED | | |
| L10 | | NOT STARTED | | |
| L11 | | NOT STARTED | | |
| L12 | | NOT STARTED | | |
| L13 | | NOT STARTED | | |
| L14 | | NOT STARTED | | |
| L15 | | NOT STARTED | | |
| L16 | | NOT STARTED | | |

Lessons passed: ___ / 16. This is separate from the final module assessment.

### 8.2 Assessment record

The following thresholds are the roadmap's proposed module-level assessment gates. Follow the parent stage's applicable rules when available and the dedicated assessment files when developed. These notes do not independently establish mandatory parent-stage prerequisites.

| Assessment | Roadmap target | My actual result/evidence |
|---|---|---|
| Theory | 16/16 lesson checks documented | |
| Guided lab | Required evidence and exit checks complete | |
| Independent lab | Independent work and evidence checks complete | |
| Project | At least 80/100 overall and at least half of each criterion's points, rounded up | |
| Formative practice | At least 26/32, with safety/evidence errors remediated | |
| Final mastery | At least 80% weighted total; at least 70% of available points in each component | |
| Safety and integrity | All vetoes resolved; no unresolved violation | |

| Mastery component | Weight | Actual score (%) | Weighted contribution (percentage points) |
|---|---:|---:|---:|
| Conceptual explanation | 30% | | |
| Numerical reasoning | 25% | | |
| Practical project | 35% | | |
| Safety and evidence review | 10% | | |
| Total | 100% | | |

For the weighted total, multiply each component's percentage score by its decimal weight and sum the four contributions. For example, synthetic scores of 90%, 80%, 85% and 100% produce 27 + 20 + 29.75 + 10 = 86.75%. That exceeds the numerical threshold, but the learner must also meet the separate project and formative gates and resolve all safety/integrity vetoes. This example is not your score.

Safety and integrity vetoes include unauthorized access, harmful configuration changes, disclosure of sensitive identifiers or credentials, undisclosed spending, fabricated evidence, unsupported compatibility claims, treating specifications or simulation as measured results, and executing a rejected workload. A score cannot override an unresolved veto. An absence of live GPU measurements on Path B is not a veto.

### 8.3 Final learning summary

Complete only after the module review. Use the actual results, not the worked examples.

| Field | My record |
|---|---|
| Completion date | |
| Route and any changes | |
| Lesson checks passed / 16 | |
| Guided and independent lab evidence IDs | |
| Project report and acceptance result | |
| Formative practice score / 32 | |
| Weighted mastery result and component scores | |
| Safety/evidence veto status | |
| Live GPU observation/measurement status | |
| Source or specification revisions affecting my work | |
| Three concepts I can explain independently | |
| Unresolved learning gaps, limitations and revisit plan | |
| Final decision: PASS / REMEDIATE / BLOCKED | |
| Ready for `17-System-Performance-Measurement-and-Troubleshooting/`? | |

If you used Path B, explicitly record **No live GPU measurement performed**. If you used Path A for inventory only, state exactly what was observed and that no workload benchmark was executed. Do not claim operational GPU administration, model training or production deployment competence based on these notes alone.

Retain the sanitized diagrams, unit/calculation worksheets and capability report for `17-System-Performance-Measurement-and-Troubleshooting/`, `19-Integrated-Capstone-and-Programming-Readiness/` and the later `05-Linux-Performance-Monitoring-and-Troubleshooting/` category in `02-Linux_Fundamentals/`. Future ML, MLOps and AI infrastructure studies can revisit these foundations at their appropriate depth. Do not use this journal to certify skills that belong to those later studies.

## 9. Before starting the first theoretical lesson

- [ ] I have read the module README and recorded my readiness result.
- [ ] I have selected Path A or Path B and understand that no hardware purchase or spending is required.
- [ ] I can distinguish SPEC, EST, SIM, OBS and UNKNOWN and understand the limits of each.
- [ ] I understand how to complete a session record and preserve independent attempts.
- [ ] I know how to record units, assumptions, evidence, errors and revisions.
- [ ] I understand that no device or system configuration changes are required.
- [ ] I know when to mark a result UNKNOWN, REMEDIATE or BLOCKED rather than guessing or claiming mastery.

**Next file:** `01-cpu-versus-gpu-design-goals-latency-and-throughput.md`

Begin the first theoretical lesson after completing the orientation and readiness checks. Continue filling this journal throughout the module.
