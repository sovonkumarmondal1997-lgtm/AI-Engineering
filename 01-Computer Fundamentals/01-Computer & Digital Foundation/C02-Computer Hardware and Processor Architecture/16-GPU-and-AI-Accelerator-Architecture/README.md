# Module 16 — GPU and AI Accelerator Architecture

## 1. Module identity and purpose

| Curriculum level | Original name |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0 in its overview) |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| Current file | `README.md` |
| Learning level | Foundational computer systems; beginner to intermediate architectural understanding |
| Estimated module study time | 32–44 hours, adjustable to learning needs |
| Required additional spending | ₹0 |
| Default study route | Path B — specification-based and synthetic learning |

This module introduces the graphics processing unit (GPU) as a computational processor and explains how GPUs and specialized AI accelerators perform numerical work, manage memory and communicate with the rest of a computer system.

Earlier modules introduced digital data, arithmetic logic units, CPU instructions, memory hierarchy, storage and device interfaces. Here, you will apply that knowledge to accelerated computation. You will learn to reason about hardware, software, data movement, numerical representation, capacity, performance and cost as connected parts of one engineering system.

You do not need to purchase a GPU, subscribe to a cloud service, install a compute toolkit, write GPU programs or know machine learning before beginning.

## 2. Why this module matters

Consider a future AI application that receives an input, processes it, runs a numerical model and returns a result. Its performance depends on the entire path, not just its accelerator.

```text
Input data
    |
    v
Host system: application, CPU and system memory
    |
    | Submit work / make required data available
    v
GPU or another supported accelerator
    |
    | Perform supported numerical operations
    v
Host or application consumes the result
```

This is a conceptual workflow, not a mandatory physical arrangement. CPU and accelerator work may overlap; data may already be accessible to the device or remain there between operations. Some integrated devices share physical system memory.

A CPU (central processing unit) is designed for flexible general-purpose processing. GPUs generally emphasize performing large amounts of parallel computation. Both can execute parallel work, and neither is automatically faster for every task. Other accelerators may be designed around narrower classes of computation.

For example, preparing incoming data may be limited by the CPU or storage while the numerical model may be limited by accelerator computation or memory. A device with more arithmetic hardware will not necessarily solve a data-loading bottleneck.

### 2.1 A first engineering example

Assume the same batch of 100 items is processed correctly in two hypothetical configurations:

| Configuration | Total elapsed time | Throughput |
|---|---:|---:|
| CPU-only | 100 ms | 1,000 items/s |
| CPU + GPU, including setup and transfers | 30 ms | Approximately 3,333 items/s |

For the second configuration, assume 10 ms of device computation and 20 ms of other sequential work. Then:

- Total time = 10 + 20 = 30 ms = 0.03 s.
- Throughput = 100 ÷ 0.03 ≈ 3,333 items/s.
- End-to-end speedup = 100 ÷ 30 ≈ 3.33 times.

The device computation is only one component of elapsed time. These synthetic values are for understanding latency and throughput; they are not measured results or evidence that any particular GPU is faster than a CPU. Lesson 01 develops this reasoning in detail.

## 3. Learning objectives and scope

By the end of the module, you should be able to:

1. Explain CPU and GPU design goals, integrated and discrete devices, and the difference between latency and throughput.
2. Distinguish scalar, vector, SIMD and SIMT execution, and explain the relationship between logical threads and physical execution resources.
3. Draw a conceptual GPU execution hierarchy, identifying NVIDIA Streaming Multiprocessors (SMs), AMD Compute Units (CUs), warps and wavefronts in their appropriate vendor contexts.
4. Explain registers, shared storage, caches, global device memory, GDDR, HBM and host/device communication.
5. Calculate elementary memory capacities, bandwidths, transfer times and matrix products, using consistent units and explicit counting conventions.
6. Explain specialized matrix hardware, FP32, FP16, BF16 and INT8, and their implications for storage, numerical behavior and supported computation.
7. Describe the GPU software stack, CUDA and ROCm ecosystems, and the conceptual roles of kernels, threads, blocks and grids.
8. Distinguish GPUs, TPUs, NPUs and other AI accelerators, and understand why multi-device capacity and performance are not automatically additive.
9. Prepare separate conceptual training and inference memory ledgers, including relevant overhead and planning headroom.
10. Interpret a capability sheet or synthetic diagnostic record and distinguish device visibility, software compatibility, utilization and memory exhaustion.
11. Produce an independently defensible capability audit or specification-based comparison with correct calculations, evidence classifications, limitations and safe engineering decisions.

### 3.1 Boundaries

The module is about architectural understanding and safe foundational investigations. It is not a hardware purchase guide or a certification in GPU administration.

The following are intentionally deferred: CUDA/HIP programming, kernel tuning, detailed roofline analysis, advanced performance profiling, formal linear algebra, backpropagation, distributed training implementation, cloud provisioning, cluster management and production inference optimization. Later modules and disciplines deepen these subjects.

A successful specification-based project establishes conceptual and analytical competence. It does not establish that you have trained a model, operated a GPU cluster or measured real accelerator performance.

## 4. Prerequisites and readiness

### 4.1 Essential conceptual prerequisites

| Earlier module | Knowledge to recall |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware versus software, CPU, GPU, RAM and storage |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, decimal/binary units and basic numerical representation |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Arithmetic and logic, ALU and digital data processing |
| `04-CPU-Organization-and-Instruction-Execution/` | Instructions, cores, registers and execution |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, locality, capacity, bandwidth and latency |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Device interfaces, buses, PCIe and drivers |

Module 06 provides useful storage and persistence context, particularly for loading data and saving model artifacts, but is not needed to complete a paper matrix calculation.

You need basic addition, subtraction, multiplication, division, comparisons and unit conversions. No programming, formal linear algebra, calculus or prior ML course is required. Revisit only the concepts you cannot yet explain.

### 4.2 Additional readiness for optional device observations

If you choose Path A, recall operating system processes (module 08), OS memory management (09), terminal safety (11), software and runtime boundaries (12), and security practices (14). Networking (13) and virtualization (15) are useful when interpreting remote or guest-device visibility. Do not execute unfamiliar commands merely to satisfy a learning exercise.

Consult the parent stage's `00-Stage-0-Overview/`, especially:

- `safe-lab-environment-and-tooling-guide.md`
- `module-dependency-and-study-order.md`
- `core-prerequisite-vs-deferred-depth-mastery-matrix.md`

Use the actual stage rules when available. The readiness checks in this README are proposed module-level learning gates, not independently established replacements for the parent's mandatory prerequisites. If authorization or the stage-approved workspace is unclear, use paper-based Path B and postpone any local device investigation.

### 4.3 Beginner diagnostic

Answer without consulting the answers below. Explain your reasoning, not just the result.

| No. | Question | Revisit if uncertain |
|---:|---|---|
| 1 | How many bytes are in 32 bits? | Module 02 |
| 2 | How does 8 GB differ from 8 GB/s? | Modules 02, 05 |
| 3 | What does an ALU do? | Modules 03, 04 |
| 4 | Why can a cache reduce repeated memory access traffic? | Module 05 |
| 5 | What is a PCIe link used for? | Module 07 |
| 6 | What is a device driver? | Modules 01, 07; module 12 for deeper runtime context |
| 7 | Is a running process the same as a physical processor? | Module 01; module 08 for process detail |
| 8 | What system information may you collect during a lab? | Stage safety guide; module 14 |

**Self-check:**

1. Four bytes, because 32 ÷ 8 = 4.
2. 8 GB is a quantity of data; 8 GB/s is a rate of moving data.
3. It performs arithmetic and logic operations.
4. It can serve repeated accesses from a closer memory layer, avoiding some slower-layer accesses.
5. PCIe provides communication between system components, for example a host and a discrete accelerator.
6. It is software that helps the operating system communicate with and manage a device.
7. No. A process is an executing program instance managed by an operating system; a processor is hardware.
8. Only minimal, relevant information you are authorized to inspect, without exposing unrelated or sensitive information.

Remediate incorrect answers before proceeding with the corresponding lessons. Questions 6–8 also check observation readiness. If an operational prerequisite is missing, stay on the paper/specification route rather than attempting to learn it through unauthorized or unfamiliar system operations.

## 5. Original module project tree

The directory structure below shows the module's learning files and supporting documents. It identifies intended deliverables; an entry alone does not mean that its content has already been developed.

```text
16-GPU-and-AI-Accelerator-Architecture/
├── 01-cpu-versus-gpu-design-goals-latency-and-throughput.md
├── 02-integrated-versus-discrete-gpus-and-shared-memory.md
├── 03-scalar-vector-simd-and-simt-execution-intuition.md
├── 04-gpu-cores-streaming-multiprocessors-warps-and-wavefronts.md
├── 05-gpu-memory-hierarchy-registers-shared-memory-cache-and-vram.md
├── 06-gddr-hbm-and-memory-bandwidth.md
├── 07-host-device-data-transfer-pcie-and-transfer-overhead.md
├── 08-matrix-multiplication-and-multiply-accumulate-intuition.md
├── 09-tensor-cores-and-specialized-matrix-units.md
├── 10-fp32-fp16-bf16-int8-and-precision-tradeoffs.md
├── 11-gpu-drivers-cuda-rocm-and-compute-runtime-layers.md
├── 12-gpu-kernels-threads-blocks-and-grids-conceptual.md
├── 13-accelerators-tpu-npu-and-ai-asics-overview.md
├── 14-multi-gpu-interconnects-nvlink-and-distributed-compute-awareness.md
├── 15-training-versus-inference-resource-profiles-intuition.md
├── 16-gpu-utilization-vram-oom-and-compatibility-diagnosis.md
├── Labs/
│   ├── 01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

The numbering applies to the original lesson files. The reading order begins with the module-level `README.md` and `learning-notes.md`, even though they appear near the end of the directory listing. The README files under `Labs/` and `Projects/` serve different purposes.

## 6. Learning sequence and checkpoints

Follow lessons 01–16 in their original order. Complete guided practice before independent practice, and read the project acceptance criteria before beginning the assessed project.

| Phase | Read or complete | Suggested time | Progression checkpoint |
|---|---|---:|---|
| 1. Orientation | Module `README.md`, then `learning-notes.md` | 1–2 h | Choose route, establish safety rules and pass readiness diagnostic |
| 2. Architecture | Lessons 01–04 | 5–6 h | Explain CPU/GPU roles and execution groups without comparing raw core counts |
| 3. Memory and movement | Lessons 05–07 | 4–5 h | Draw the memory hierarchy and calculate bandwidth and transfer time |
| 4. Arithmetic and precision | Lessons 08–10 | 5–7 h | Multiply small matrices and distinguish precision, range and memory requirements |
| 5. Software and execution | Lessons 11–12 | 3–4 h | Draw the software stack and explain a logical kernel launch |
| 6. Specialized and distributed compute | Lessons 13–14 | 3–4 h | Compare accelerator classes and explain separate memory pools and communication |
| 7. Workload sizing and diagnosis | Lessons 15–16 | 3–4 h | Prepare a memory ledger and reason safely about synthetic OOM |
| 8. Laboratories | `Labs/README.md`, guided lab, independent lab | 3–5 h | Submit reproducible and correctly labeled evidence |
| 9. Project and assessment | `Projects/README.md`, acceptance criteria, project, `practice-questions.md`, `module-review-and-mastery-check.md` | 5–7 h | Meet project and module mastery gates |
| | **Total** | **32–44 h** | |

These durations are planning estimates, not deadlines. Spend more time where necessary. Do not advance merely because the scheduled time has elapsed.

### 6.1 Study method

For each theoretical lesson:

1. Read the objectives and prerequisite reminders.
2. Understand each new term and explain it in your own words.
3. Redraw the relevant conceptual diagram and label the responsibilities of each component.
4. Work through the example and then solve a different example without looking at the solution.
5. Identify an application, a trade-off and a misconception.
6. Complete the mastery questions; verify calculations and consult the module roadmap's separate reference material when needed.
7. Record what you learned, your evidence, errors, corrections and remaining gaps in `learning-notes.md`.

Do not mistake recognition of a term for understanding. For example, being able to say "VRAM" is not the same as explaining the difference between memory capacity, memory bandwidth and available allocatable memory.

## 7. Choose a learning route and prepare a workspace

Both routes support the same core architecture, quantitative reasoning and project assessment outcomes.

| | Path A — existing authorized device | Path B — no device required (default) |
|---|---|---|
| Hardware | An existing GPU you are permitted to inspect | Paper or an ordinary existing computer |
| Evidence | Minimal read-only observations, public specifications, synthetic cases | Public specifications, calculations and synthetic cases |
| Software | Existing trusted system tools only, where supported | Paper, calculator or existing text editor |
| GPU workload execution | Not required or authorized by this module | None |
| Additional cost | ₹0 | ₹0 |
| Live measurements | Only authorized observations actually made; not a performance benchmark | Not observed |

Path A is not a higher assessment tier. Path B is equally valid for core outcomes. If GPU access, tool support, permissions or device ownership is uncertain, choose Path B. Record the route change if it becomes necessary later.

### 7.1 Safe workspace setup

Use the private sandbox previously authorized in the stage overview. If you do not have one, keep paper notes until its rules are available. In the authorized workspace, keep your study plan, learning notes, diagrams, calculations and later lab/project evidence. Do not create or modify any system configuration or prescribe additional curriculum paths.

Prepare only:

- Paper or an already available trusted plain-text editor.
- An ordinary calculator or manual arithmetic.
- The module roadmap, this README and the subsequent learning files as they become available.
- Manufacturer specification material for the later comparisons.
- Optional existing system information tools, only for Path A.

For Windows, Linux and macOS, device inventory and metric names can differ. Hardware presence, an installed graphics driver and compute framework compatibility are separate questions. Do not infer CUDA, ROCm or another backend's support from a GPU name alone. The optional lab will address exact device, OS, driver, runtime and framework checks.

### 7.2 Safety and resource admission

This module authorizes no spending or changes to device configurations. Apply these limits to all module activities:

- Inspect only your own authorized device or another device explicitly approved for this purpose; do not initiate new remote sessions.
- Use read-only inspection where applicable and obey applicable administrator or workplace policies.
- Do not request elevated privileges, install or update drivers/toolkits, alter BIOS/firmware, change clock or power settings, reset devices, disable security controls or terminate processes.
- Do not run stress tests, deliberately trigger out-of-memory errors, execute GPU workloads for evidence or provision cloud resources.
- Use synthetic data. Do not copy credentials, serial numbers, device UUIDs, hostnames, usernames, unrelated process listings or private datasets into learning evidence.
- Never infer usable memory from a device's advertised capacity. Maintain a planning margin in hypothetical calculations; do not test a rejected memory plan.
- Stop optional observation if authorization becomes unclear, a tool is unavailable, permission is denied, unexpected errors occur, a system becomes unstable or a thermal warning appears. Do not attempt disruptive remediation; switch to Path B or contact the authorized system owner if appropriate.

There is no mandatory installation, download, hardware purchase or cloud account. Even an advertised free tier is not permission to create resources. Your approved incremental spend is ₹0.

## 8. Evidence and performance interpretation

Use these evidence classes consistently in your notes, labs and project.

| Class | Meaning | Example |
|---|---|---|
| SPEC | Published specification | A manufacturer lists a particular device variant's memory capacity |
| EST | Calculated estimate with stated assumptions | Transfer time calculated from an assumed bandwidth |
| SIM | Synthetic example or simulated arithmetic | An invented telemetry sample for practicing diagnosis |
| OBS | Direct observation in an authorized environment | A memory value actually read from an existing device tool |
| UNKNOWN | Evidence is unavailable or insufficient | Installed compute-framework compatibility has not been established |

Keep the original class of input data distinct from the class of the conclusion. A transfer estimate based on SPEC bandwidth is EST, not OBS. A calculation based solely on invented teaching values remains a synthetic exercise (SIM). Document the assumptions.

### 8.1 Rules for interpreting evidence

- A specification is not a benchmark. A published peak is not achieved application performance.
- Compare matching device variants, measurement units, numerical formats, workload definitions and measurement boundaries.
- Keep memory capacity, memory transfer rate and actual allocatable memory separate.
- Keep device activity, efficiency and elapsed application time separate.
- Treat a diagnostic symptom as evidence, a proposed explanation as a hypothesis, and a confirmed cause as a conclusion requiring adequate verification.
- For facts that depend on a manufacturer or software version, retain exact product identity, applicable versions, date and supporting evidence in your own study records. Consult the separate roadmap reference register when needed.
- If information is unavailable, record UNKNOWN instead of inventing a value. For Path B, explicitly record that no live GPU measurement was performed.

### 8.2 A short evidence exercise

Suppose a synthetic device has a planning limit of 9 GiB and a proposed workload requires 10 GiB including its margin.

The shortfall is 10 − 9 = 1 GiB. Reject the proposed plan on paper. Do not attempt an allocation to see whether it fails.

This is SIM evidence. It demonstrates arithmetic and safe decision-making, not real device failure or the actual usable capacity of any GPU.

## 9. Practical work and assessment

The guided laboratory provides a structured capability audit and worked specification-comparison examples. The independent laboratory requires a different scenario and your own calculations before checking solutions. The project combines these skills into a separate technical report.

The main expected evidence includes:

- A scoped and sanitized capability table.
- Three core architectural diagrams: host/device, execution/memory hierarchy and software stack, with integrated and multi-device alternatives where relevant.
- Numerical worksheets covering matrix operations, precision, memory, bandwidth, transfer time, throughput and illustrative cost.
- Separate training and inference memory ledgers.
- A compatibility assessment that preserves unknowns.
- Safe diagnostic hypotheses, trade-offs, a conditional decision and limitations.
- Independent project work, practice answers and a mastery review record.

### 9.1 Completion gates

The following are the module roadmap's proposed assessment requirements. Detailed scoring procedures belong to the dedicated assessment documents.

| Assessment | Target |
|---|---|
| Theory | All 16 lessons completed with documented mastery checks |
| Guided and independent labs | Required outputs complete and evidence correctly classified |
| Project | At least 80/100 overall and at least half of each criterion's points, rounded up where applicable |
| Formative practice | At least 26 correct out of 32 questions; safety/evidence mistakes remediated |
| Final mastery | At least 80% overall and at least 70% in each weighted component, with the project independently accepted |

The final mastery weighting is conceptual explanation (30%), numerical reasoning (25%), practical project (35%) and safety/evidence review (10%).

Mandatory safety and integrity vetoes override numerical scores. Examples include unauthorized access, harmful configuration changes, exposing sensitive identifiers or credentials, undisclosed spending, fabricated evidence, unsupported compatibility claims, presenting synthetic or specification data as measured performance, or executing a rejected workload. A veto must be corrected and reviewed before passing.

A lack of live measurements on Path B is not a veto. Reading the theory alone is not completion. If a gate is missed, revisit the relevant concept, correct your work and attempt a new equivalent assessment.

## 10. Connections to subsequent learning

The following handoffs identify how the concepts will be reused; they are not an instruction to enroll in every downstream module.

| Later curriculum | What this module prepares you to understand |
|---|---|
| `17-System-Performance-Measurement-and-Troubleshooting/` | Resource metrics, bottlenecks, peak versus achieved performance and benchmarking methodology |
| `19-Integrated-Capstone-and-Programming-Readiness/` | CPU/GPU/storage bottleneck reasoning and AI workstation capacity planning |
| `02-Linux_Fundamentals/` | Later authorized system monitoring, especially `05-Linux-Performance-Monitoring-and-Troubleshooting/` |
| `02-Python Programming & DSA/` | Implementing tested arithmetic and computational ideas later |
| `03-Data Engineering & Architecture/` | Data loading, memory movement and I/O bottlenecks |
| `04-DevOps/` | Reproducible environments, accelerator scheduling, observability and resource governance |
| `05-Machine Learning Foundation/` | Numerical computation, model training, inference and MLOps |
| `06-Machine Learning Specialization/` | GPU performance modeling, efficient and scalable ML systems, advanced kernels and distributed computing |
| `07-Backend & Distributed Systems/`, `08-Full Stack AI Engineering/`, `09-Cloud AI Services for Enterprise/` | Model serving, capacity planning, performance trade-offs and cost-aware AI systems |

Retain your sanitized architecture diagrams, capability report, calculation notes and unresolved questions for these later studies. Do not treat this foundational module as a substitute for their practical or production-level assessments.

## 11. Start-of-module study plan

Complete this record before proceeding. Leave unavailable fields as UNKNOWN; do not fabricate information.

| Field | Your record |
|---|---|
| Start date | |
| Learning route (A or B) | |
| Authorization and workspace status (no sensitive details) | |
| Existing GPU availability (optional; not needed on Path B) | |
| Readiness diagnostic result and topics to revisit | |
| Estimated total study time | |
| Planned first study session | |
| Available tools | |
| Approved incremental spending | ₹0 |
| Live measurement status at start | Not observed |
| Questions or learning gaps | |

### 11.1 Orientation exit checklist

- [ ] I can state what this module teaches and what it defers.
- [ ] I understand why GPU architecture matters to AI engineering.
- [ ] I have answered the readiness diagnostic and identified gaps.
- [ ] I have chosen an appropriate learning route and a permitted workspace or paper alternative.
- [ ] I understand the zero-spend and no-configuration-change rules.
- [ ] I can distinguish SPEC, EST, SIM, OBS and UNKNOWN.
- [ ] I understand why a capability audit is not a benchmark or proof of software compatibility.
- [ ] I know the learning sequence, practical outputs and proposed completion gates.
- [ ] I have completed my study plan.

If a safety or evidence rule is unclear, resolve it before device observation. Continue on Path B if optional hardware-related readiness cannot be established.

**Next file:** `learning-notes.md`

Set up your learning record before studying `01-cpu-versus-gpu-design-goals-latency-and-throughput.md`.
