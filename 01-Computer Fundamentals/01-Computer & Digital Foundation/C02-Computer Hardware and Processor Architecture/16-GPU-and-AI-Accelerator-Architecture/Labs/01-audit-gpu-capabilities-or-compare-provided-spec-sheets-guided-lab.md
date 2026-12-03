# Guided laboratory — Audit GPU capabilities or compare provided specification sheets

| Curriculum position | Value |
|---|---|
| Discipline | 01-Computer Fundamentals |
| Stage | 01-Computer & Digital Foundation |
| Category | C02-Computer Hardware and Processor Architecture |
| Module | 16-GPU-and-AI-Accelerator-Architecture |
| File | Labs/01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md |
| Phase | Guided laboratory (formative) |
| Estimated duration | 90–150 minutes |
| Additional spending | ₹0 |
| Default route | Path B — hardware-free |

## 1. Purpose, readiness and expected outputs

You are acting as a junior AI infrastructure engineer asked to prepare a capability audit before anyone authorizes a workload. Your job is to describe a device accurately, identify the resources and software required, calculate planning limits, recognize a potentially unsafe proposal and explain what the available evidence does **not** establish. You are not purchasing equipment, configuring drivers, testing a production system or benchmarking a GPU.

Read the [laboratory orientation](README.md), complete the applicable readiness checks, and keep your [learning journal](../learning-notes.md) open for recording your own evidence. Lessons 01–16 provide the theory; this lab consolidates it through one structured task. Use paper, a calculator or an existing trusted text editor. You need only arithmetic, units, basic computer architecture and the conceptual matrix calculations already taught. No programming, ML installation, account creation or dedicated GPU is required.

By the end you should be able to:

- Identify a precise product variant and separate its published capabilities from actual local observations.
- Draw and explain three core architecture diagrams with an integrated alternative and a multi-device inset.
- Interpret local memory capacity, peak bandwidth, compute rates, numerical formats and software support without equating them to measured performance.
- Reproduce twelve resource and computation calculations, with assumptions, units and evidence classes.
- Distinguish a resource-capacity failure from a software-compatibility or visibility problem and form competing hypotheses for ambiguous symptoms.
- Reject infeasible or unauthorized plans without attempting them.
- Produce a reproducible, privacy-preserving record and identify unknowns before handing off to independent work.

### 1.1 Route and sequence

| Step | Activity | Nominal time |
|---|---|---:|
| 1 | Scope and preflight | 10 min |
| 2 | Supplied specification sheets | 20 min |
| 3 | Optional existing hardware inventory (Path A only) | 15 min |
| 4 | Architecture trace | 15 min |
| 5 | Worksheet calculations | 25 min |
| 6 | Synthetic telemetry diagnosis | 15 min |
| 7 | Evidence report, cleanup and exit check | 10 min |

Nominal core time is 95 minutes for Path B and 110 minutes for Path A. Allow more time for drawing, checking and remediation within the suggested 90–150 minute range; take longer if necessary. Do not rush past a safety check to meet a schedule. The lab is guided: attempt each prompt first, then use the worked example. Preserve your attempt and corrections. The next laboratory uses different inputs and requires independent reasoning; the project is a separate assessment.

Path A audits one existing, authorized GPU. It uses the same supplied comparison and calculation/diagnostic fixtures as Path B, and adds a small optional inventory. Path B compares two precise supplied accelerator variants, with no hardware access. Neither route requires measured performance. If you cannot safely inspect an existing device, use Path B immediately; do not spend money or make a configuration change to unlock Path A.

```text
Readiness and permission confirmed?
   | no -> resolve core prerequisite or authorization; use paper route if possible
   v yes
Existing authorized device AND trusted installed tool available?
   | no -------------------------------> Path B
   | yes                                    |
   v                                        |
Path A: minimal read-only inventory          |
   | unavailable / denied / unclear --------+
   v                                        v
            Common specification comparison
                         |
         Three architecture diagrams + inset
                         |
           Twelve calculations + six cases
                         |
               Evidence and exit review
                         |
                 Independent laboratory
```

## 2. Step 1 — Scope and preflight (10 minutes)

### 2.1 Mandatory boundaries

Work only in your approved private learning workspace or on paper. The lab has **zero incremental spend**. Existing hardware is optional; do not buy, rent, provision or reserve an accelerator or a remote instance. Do not start a GPU workload, model, stress test, benchmark, profiling session or deliberately failing allocation merely to obtain evidence. Do not install or update drivers, libraries, frameworks, monitoring tools or toolkits. Do not request elevated privileges, modify permissions, reset devices, change firmware/BIOS, clocks, power settings, security controls, virtualization mappings or terminate processes. Do not change an existing workload's settings. A proposal to do so belongs outside this lab and would require separate authorization and review.

If a device is shared, managed, inaccessible, already showing overheating or hardware warnings, unstable, restricted by policy, or of unclear ownership, use Path B. If an existing observation produces errors, crashes, warnings, a permission failure, or unexpected prompts, stop that observation; record the minimal sanitized symptom as UNKNOWN where appropriate. Do not repeatedly retry or attempt a workaround. No remote session is required; only already available, specifically authorized remote inventory may be read without creating a new connection or resource. Follow local policies if stricter.

Do not capture serial numbers, UUIDs, PCI addresses tied to a private machine, hostnames, usernames, account IDs, credentials, private model/dataset names, unrelated process details or unredacted screenshots. Read locally and transcribe only necessary values. If you accidentally see sensitive material, omit it from the learning record and follow the owner's policy. Do not paste full diagnostic outputs into a public service.

### 2.2 Fill your preflight record

| Field | Your entry |
|---|---|
| Date / route A or B | |
| Authorized workspace (generic description) | |
| Permission and device owner role (not identity) | |
| OS and version if known; physical host / guest / container / none | |
| Existing approved tools or paper/calculator | |
| Scope of allowed observation | |
| Additional budget | ₹0 |
| Stop conditions and alternative route | |
| Theory readiness and unresolved gaps | |

Use NOT STARTED, IN PROGRESS, REMEDIATE, PASS or BLOCKED for learning status. An optional missing device/tool is not a blocked core lab. If a necessary safety condition or prerequisite is genuinely unresolved, mark BLOCKED and resolve it safely.

### 2.3 Unit readiness exercise

Before moving on, write the difference between GB and GiB in your own words. Decimal units: 1 GB = 1,000,000,000 bytes, 1 TB = 1,000 GB. Binary units: 1 GiB = 1,073,741,824 bytes, 1 GiB = 1,024 MiB. Thus 8 GiB = 8,192 MiB; 8 decimal GB is approximately 7.451 GiB. A memory label must be interpreted in its own reporting convention; do not silently convert a marketed figure to an asserted physical allocation capacity. Rate in GB/s is bytes per second at decimal scale, not Gb/s (bits per second). A millisecond is one thousandth of a second. Review lessons 06–07 if uncertain.

### 2.4 Evidence language used throughout

| Class | Meaning | Example in this lab |
|---|---|---|
| SPEC | Manufacturer-published specification or documented capability | Advertised HBM capacity for an exact SKU |
| EST | Derived estimate with stated inputs and assumptions | Ratio of two published capacity figures; bandwidth-only time bound |
| SIM | Invented input or arithmetic performed on a synthetic scenario | Hypothetical OOM planning case |
| OBS | Direct, authorized observation made by you | A permitted device inventory reading you actually obtained |
| UNKNOWN | Not established by the available evidence | Installed framework GPU compatibility for a data-sheet-only device |

Where a calculation combines SPEC with SIM, label the output EST (conditional on synthetic traffic and theoretical peak) and retain both input classes. Pure synthetic worksheet calculations remain SIM. A calculation you perform personally does not become observed GPU performance. A published benchmark would require its own provenance, workload and methodology; it would not be your OBS. Use evidence IDs such as G-S01, G-C01 or G-D01 (examples only), not personal or hardware identifiers.

## 3. Step 2 — Supplied public specification sheets (20 minutes)

### 3.1 Understand the comparison boundary

You are comparing **one NVIDIA H100 SXM GPU** and **one AMD Instinct MI300X OAM accelerator**, both data-center products. Treat the table as a supplied snapshot for this exercise, not a purchasing recommendation or a claim that either product is the latest. In this lab the word capacity refers to the advertised per-device quantity unless otherwise stated. The actual system may have partitions, reservations, a different SKU, driver limits or unrelated allocations.

| Field | NVIDIA H100 SXM | AMD Instinct MI300X | Class |
|---|---|---|---|
| Architecture | Hopper | CDNA 3 | SPEC |
| Module form factor | SXM | OAM | SPEC |
| Advertised memory per accelerator | 80 GB | 192 GB | SPEC |
| Local memory technology | HBM3 | HBM3 | SPEC |
| Peak local memory bandwidth per accelerator | 3.35 TB/s | 5.3 TB/s | SPEC |
| Published ordinary FP32 peak, not matrix-specific or sparse | 67 TFLOP/s | 163.4 TFLOP/s | SPEC |
| Compute ecosystem to investigate | CUDA | ROCm | SPEC |
| Power label | Maximum TDP up to 700 W, configurable | TBP listed as 750 W peak | SPEC |
| Measured model throughput or latency | UNKNOWN | UNKNOWN | UNKNOWN |
| Current available memory and installed compatible framework | UNKNOWN | UNKNOWN | UNKNOWN |

HBM3 is a high-bandwidth stacked-memory technology. It is local memory for these two discrete accelerator configurations. Other GPUs may use GDDR or shared system RAM. Memory capacity answers how much can be represented in the advertised pool; memory bandwidth answers how quickly data might move across the memory interface. Neither value alone tells how quickly an application runs. Ordinary FP32 rates describe a particular arithmetic class; Tensor Core or Matrix Core performance, FP16/BF16 and INT8 rates, and dense versus structured-sparse rates have different conditions. Do not substitute them for ordinary FP32 figures. TDP and TBP are different vendor power labels and not actual average power measurements.

Do not replace the H100 SXM row with an H100 NVL or H100 PCIe product. Older architectural descriptions can contain rounded or earlier target figures; use the exact product row (3.35 TB/s for the supplied H100 SXM). The MI300X product bandwidth is rounded to 5.3 TB/s. Do not claim more measurement precision than the published numbers warrant. Keep actual reported bytes and allocatable memory separate from marketed capacity. AMD architecture tables may label MI300X VRAM as 192 GiB even though its product page displays 192 GB; retain the source-specific units rather than treating those labels as identical byte counts. Calculation 1 compares the two displayed product-page numbers, not verified physical byte counts. Aggregate platform memory is not one device allocation pool.

### 3.2 Complete your capability worksheet

For Path B, transcribe the supplied table into your own notes; for Path A, retain that table as the common comparison and additionally fill the local column using step 3. Include actual access date for any source you personally consult. If internet access is unavailable, record that the fixture was supplied and that personal source rechecking was not performed; never invent an access date or source link. Recheck when safe access is available before marking the relevant exit requirement satisfied.

| Field | Product A | Product B | Optional local configuration | Evidence IDs / classes |
|---|---|---|---|---|
| Exact SKU, architecture and module form factor | | | | |
| Integrated/discrete/other arrangement | | | | |
| Memory technology and advertised capacity | | | | |
| Measured or reported memory (scope, timestamp, units) | | | | |
| Published peak local memory bandwidth | | | | |
| Host link or peer link, direction and scope | | | | |
| Ordinary FP32 peak and operation-count convention | | | | |
| Specialized matrix units and supported format evidence | | | | |
| Power metric and its exact label | | | | |
| Driver, runtime, toolkit and framework build (separate) | | | | |
| OS/version and visibility scope | | | | |
| Actual throughput and available memory | | | | |
| Unsupported or unknown claims | | | | |

Look up at least two exact product rows in official documentation, checking variant, units, metric scope and date. Use the roadmap's separate source register or official documentation already available to you. In your private notes, keep the actual source title, raw link, access date, exact field and qualifiers. For an architecture term, record a suitable official architecture reference in the private evidence (step 4). A manufacturer corroborating its own product numbers is not independent benchmark evidence. If documentation differs, retain the original fixture, the new evidence and a correction note; do not silently replace a number. Use the supplied numbers for the guided arithmetic so that it remains reproducible.

### 3.3 Practice interpreting rows

Question: Is the MI300X faster than H100 SXM for a 7B-parameter inference request because 192 is greater than 80? Answer: no. The first comparison concerns advertised capacity, not execution speed. The model must fit its actual working set on a supported stack. Its operators, format, cache, batch, data movement, queue, and kernel implementation affect latency and throughput. A larger capacity may permit a different batch or model placement but does not establish a performance ranking. A comparable benchmark would require equivalent model, quality, input shape, batch/concurrency, software stack, measurement boundary and environment.

Question: Is the ratio of FP32 peaks a Tensor Core speedup? Answer: no. Ordinary FP32 is not a comparison of specialized matrix throughput. Even when both rates are comparable theoretical peaks, they are not measured application rates. Record the conclusion as UNKNOWN until appropriate evidence is obtained.

## 4. Step 3 — Optional existing hardware inventory (15 minutes; Path A only)

Path B: mark this step **not observed — Path B** and continue to step 4. No tool output is required. Path A: choose one suitable, already installed and authorized route below. Read the installed tool help before using a query. Do not run every command, and never install a tool to finish this step. These are orientation examples, not instructions to create a runtime or launch GPU work. Limit inspection to the minimum fields for your audit.

| Environment | Permitted observation | Boundary |
|---|---|---|
| NVIDIA, existing SMI | `nvidia-smi --help-query-gpu`, then the selected field query below if supported | Driver and memory/activity reporting, not proof of model execution |
| AMD, existing AMD SMI | `amd-smi --help`; if listed, `amd-smi list` and `amd-smi metric --help` | Retain only relevant model/metric fields; no set/reset/process operations |
| Linux with existing pciutils | `lspci` | PCI device enumeration only, not proof of compute support |
| Windows | Task Manager → Performance → GPU; Device Manager → Display adapters | Record device name and labeled dedicated/shared capacity and engine activity only |
| macOS | Existing System Information graphics report, or Activity Monitor → Window → GPU History if available | Device identity or activity, not a separate VRAM claim for unified memory |
| Other or inaccessible environment | Existing authorized inventory record, or switch to Path B | No new access, tooling or hardware required |

### 4.1 NVIDIA example (read-only, conditional)

If the installed version confirms these field names and the device is authorized, one query is sufficient:

```text
nvidia-smi --query-gpu=name,driver_version,memory.total,memory.used,memory.free,utilization.gpu --format=csv
```

Some devices, partitions, OS modes or versions may not support every field. A reported N/A, error or unavailable field is not zero. If the query is not supported or permissions fail, stop and use a documented smaller authorized query only if its availability and safety are clear; otherwise mark UNKNOWN and continue with the supplied table. Do not probe unrelated processes. Do not infer a separately installed CUDA toolkit from driver interface reporting: the version a driver supports and the locally installed development tools are different things. Driver version alone cannot establish that an ML framework can execute on that device.

### 4.2 AMD example (read-only, conditional)

Consult the help of the existing tool:

```text
amd-smi --help
amd-smi list
amd-smi metric --help
```

Only run the latter two if listed as supported by the installed tool and approved in the current environment. `list` can contain hardware identifiers; keep only the model/variant fields and redact the rest. If a memory or activity query is explicitly supported by the installed documentation, one authorized, targeted read-only metric query may be used. Do not copy options from another release or guess flags. Do not use set, reset, control, process inventory or continuous monitoring commands. An absent AMD SMI is not proof of a missing AMD accelerator.

### 4.3 OS-only inventory alternative

On Linux, an existing `lspci` may show a graphics controller or compute accelerator even if a suitable compute driver is missing. Look only at the relevant device entry locally. A generic name or vendor ID is not always enough to establish exact SKU/form factor. On Windows, the GPU page may distinguish dedicated GPU memory and shared GPU memory and show activity of selected engines. Preserve those labels; the shared-memory allowance is not an extra dedicated VRAM pool. Graphics activity is not automatically ML compute activity. On macOS, record only the available device model and memory architecture evidence. Unified-memory systems do not automatically have a separately allocatable dedicated graphics pool equal to system memory. A host-visible device may be inaccessible from a guest or container. Record which environment produced the observation.

### 4.4 Record and interpret, do not manufacture evidence

| Observation record | Your entry |
|---|---|
| Evidence ID, actual date/time and tool/version | |
| Environment scope and device identity (no unique identifiers) | |
| GPU type and form factor if established | |
| Dedicated/shared memory values, labels and units | |
| Driver version | |
| Activity metric, engine label, sampling window (UNKNOWN if not reported) | |
| Independently established toolkit/runtime version | |
| Framework and backend build from existing approved records | |
| Relevant compatibility documentation row and date | |
| Missing fields / discrepancy / limitations | |

If no observation was made, leave all OBS fields empty and mark UNKNOWN or not observed. If a local reported capacity differs from a specification, keep both values with their respective scope and units. Possible reasons include a different variant, partitioning, reserved memory, ECC/reporting behavior or unit conventions. Do not subtract arbitrary reserves or conclude a defect. No illustrative output in this file is an observation of your computer.

### 4.5 Compatibility chain — complete a separate record

Use lessons 11 and 16. A GPU application needs more than a visible device. The hardware target, OS and driver, runtime and libraries, framework backend, device access and supported workload all matter. CUDA backward/minor-version/forward compatibility rules have conditions; ROCm has version- and platform-specific GPU/OS and driver support. Neither requires a universal identical version string across every layer. A CPU-only build cannot be treated as GPU-enabled because the hardware is visible. A full development toolkit may not be necessary for a prebuilt runtime; don't install it to remove uncertainty.

| Necessary condition | Evidence required | Your status (SUPPORTED / UNSUPPORTED / UNKNOWN) |
|---|---|---|
| Hardware and exact architecture target | SKU and supported device row | |
| OS and execution environment | Release and host/guest/container scope | |
| Driver and firmware where relevant | Existing version record and applicable requirement | |
| Runtime and libraries | Required and present versions, supported combination | |
| Framework/backend build | Documented device support for exact build | |
| Device visibility and permissions | Authorized observation or approved record | |
| Workload eligibility | Operators, precision, memory/shape requirements | |

Decision rule: any necessary UNSUPPORTED condition rejects the proposed GPU route; otherwise any UNKNOWN keeps the decision pending; all supported conditions make a documented candidate, not proof of execution. For Path B both product ecosystems are SPEC, but a concrete installed software chain is UNKNOWN. Do not fill it with guessed versions. Record what would be needed to verify support using documentation or the responsible owner. No test run is necessary.

## 5. Step 4 — Architecture trace (15 minutes)

Draw the following three core diagrams yourself, preferably without copying the examples line by line. Use the journal's D01–D03 identifiers; include D04 as an inset. Every arrow should have an explanation. These models are logical teaching diagrams, not actual chip layouts, exact memory paths or motherboard wiring. Establish the meaning of vendor-specific terms using at least one appropriate official architecture source for each term (one source can support several terms); keep the actual title, field/section and access date in your own private notes. Use lessons 01–14 to review the labels. Explain D05 (training versus inference) in the later memory ledger.

### 5.1 D01 — Host and device, with integrated alternative

```text
Discrete configuration (conceptual)

 HOST                                     DISCRETE DEVICE
 +----------------------+                 +-----------------------+
 | CPU: application     | commands        | GPU command control   |
 | and control          |---------------> | and execution units   |
 |         |            |                 |          |            |
 |    System RAM        | H2D / D2H       |     Local VRAM        |
 | input/output buffers |<--------------->| input/output buffers  |
 +----------------------+   host link     +-----------------------+
           ^                  (PCIe)               |
           |                                      local memory
      storage / input                              bandwidth
```

H2D means host to device; D2H means device to host. The CPU submits work through the software stack; supported DMA/copy engines can move data without the CPU copying each byte as a separate instruction. A copy may have launch, queueing and completion overhead. The GPU's local memory traffic is a different boundary from the PCIe path. A GPU does not need to return every intermediate result to host RAM. Reusing data on the device may reduce transfers, but requires live device storage and correct dependencies.

```text
Integrated alternative (one possible arrangement)

 CPU cores       Integrated GPU      (optional NPU)
      |                |                   |
      +-------- system fabric -------------+
                       |
              Shared physical DRAM
             (system + device allocations)
```

Physical sharing does not guarantee identical virtual addresses, zero copies, coherent access for every resource, or identical access cost. The GPU still has registers and local on-chip storage. An integrated GPU is not equivalent to CUDA's block-scoped shared memory. In a hybrid system both integrated and discrete paths may exist.

**Your task:** label CPU, system RAM, host link, commands, input/output data direction, GPU execution resources, local VRAM and shared system memory. Explain why moving 13.4 GB inside device memory is different from moving it over the host link. Identify the memory pool affected by a device allocation and by host preprocessing. Mark any missing physical-topology evidence UNKNOWN rather than presenting a conceptual model as a discovered device configuration.

### 5.2 D02 — Logical execution and memory hierarchy

```text
Logical launch                  Physical execution resources
 Grid                            GPU chip
  +-- Block 0 ---- dispatched --> SM / CU (one or more resident blocks)
  |    +-- group of threads          |  scheduler / issue resources
  |    +-- group of threads          |  arithmetic pipelines (SIMD lanes)
  +-- Block 1                       |  specialized matrix resources
  +-- ...                           |  registers (per-thread logical scope)
                                    |  shared memory / LDS (block scope)
                                    |  cache(s) (scope varies)
                                    v
                               chip-level cache / controllers
                                    |
                               device global memory (e.g. HBM3)
```

The grid specifies a logical workload, blocks organize cooperating threads, and execution groups organize instruction issue. SM means Streaming Multiprocessor in NVIDIA terminology; CU means Compute Unit in AMD terminology. NVIDIA warps are 32 logical threads; AMD wavefront width is architecture-dependent (CDNA 3 uses wave64). A CUDA or HIP logical thread is not a physical core. Scalar execution operates on individual values, vector/SIMD execution applies an instruction to multiple data lanes, and SIMT is a programming/execution model exposing individual logical threads grouped for instruction execution. Divergent control flow can reduce useful parallel work. These descriptions do not imply identical NVIDIA and AMD hardware.

Registers retain thread-local state; block-scoped shared memory or LDS enables cooperating threads to exchange or reuse values with appropriate synchronization. Cache hardware can retain frequently accessed data. Device global memory is a logical address space generally backed by device-accessible memory such as HBM on the supplied discrete products; actual placement and access paths depend on the platform. Shared memory, cache and register paths are not a mandatory serial sequence for all accesses. NVIDIA Tensor Cores and AMD Matrix Cores accelerate supported matrix operations. Their throughput, input formats, accumulation and software eligibility must be checked separately. Google TPUs use specialized matrix units (MXUs) alongside other resources; NPUs and other AI ASICs have vendor-specific designs. ASIC is a design category, not a guarantee of any particular architecture.

**Your task:** draw two or more logical blocks, show scheduling onto finite physical resources, place groups, registers, shared memory/LDS, caches, global memory and matrix units. Explain why a large grid need not fit all threads simultaneously. Show that different blocks need not execute in index order and that an ordinary block barrier does not synchronize the entire grid. For a supported operation, explain one data-reuse opportunity, such as loading a tile once for multiple MACs.

Optional quick trace (SIM, not an extra numbered worksheet requirement): for 1,000 elements and 128 logical threads per block, 8 blocks launch 1,024 positions. Indices 1,000–1,023 must skip out-of-range data access under one-thread-per-element mapping. The 24 excess positions are not 24 physical cores. A cooperative block algorithm may still require those threads to participate at a barrier, using safe neutral contributions instead of invalid reads. Refer to lesson 12.

### 5.3 D03 — Software execution stack

```text
 Application / model
        |
 Framework and operator implementation
        |
 Compute library (e.g. cuBLAS / rocBLAS)
        |
 Compute API and runtime (e.g. CUDA / HIP)
        |
 User-mode driver services
        |
 OS and kernel-mode driver / device access
        |
 GPU and firmware -> execution, memory and completion

 Development toolchain (separate build-time path)
 Source + headers + device target -> compiler -> executable/device code
                                    \-> some runtime compilation paths
```

This is a functional abstraction rather than a guarantee of the exact call sequence for every operation. Frameworks may implement or fuse operators themselves; not all operations pass through a named library. The driver mediates device access, and runtime/library code helps represent, submit and coordinate computation. A compiler creates device code for compatible architectures; some applications compile parts during execution. A toolkit is broader than a runtime. The presence of a compiler does not establish usable hardware or a working framework backend.

**Your task:** explain how a matrix product travels from the framework's request to a GPU computation and completion. Distinguish driver, runtime, library, framework and toolkit. Identify the layer at which a CPU-only framework, missing driver report, unsupported architecture target or allocation failure would first need investigation. Do not assert a particular library or specialized execution path without evidence.

### 5.4 D04 — Multi-device inset

```text
          Host / PCIe fabric
                |
      +---------+---------+
      |                   |
 GPU A (8 GiB)       GPU B (8 GiB)
 own local pool <--> own local pool
        supported peer path (if present)

 If different hosts: GPU A -- host / NIC -- network -- NIC / host -- GPU B
```

Peer access and link availability depend on the platform; e.g. NVLink and NVSwitch are NVIDIA interconnect/switch technologies, while AMD provides Infinity Fabric interconnects in supported designs. A host link and a peer path are not interchangeable with internal HBM bandwidth. In multi-node systems the network and software collectives add communication and synchronization costs. Data parallel training commonly replicates parameters and combines gradients; tensor or pipeline partitioning can distribute parts of a workload with explicit communication. Two 8 GiB devices do not automatically provide a single 16 GiB allocation pool. Explain this inset alongside D01 or D02, rather than inventing a fourth mandatory standalone artifact.

### 5.5 Diagram record and mentor check

| ID | Main components and arrow meanings | Vendor-specific term evidence IDs | One limitation / unknown |
|---|---|---|---|
| D01 + integrated alternative | | | |
| D02 | | | |
| D03 | | | |
| D04 inset | | | |

Cover all three diagrams and the inset, explain their relationships aloud, and distinguish architectural description from observations. If you cannot explain why a logical block is not a physical core or why an integrated memory pool is not block-scoped shared memory, revisit lessons 02–05 and 12 before proceeding.

## 6. Step 5 — Worksheet calculations (25 minutes)

Use the supplied numbers even if your optional local device has different specifications. Attempt each calculation before reading its worked reasoning. Retain the first attempt, inputs, unit conversions, intermediate steps, output, evidence class and one caveat. Round only at the end. All workload inputs, cost rates, allocation limits and timing assumptions here are synthetic. The only physical product values are SPEC in step 2. Where theoretical specifications are used as inputs for an estimate, do not claim a measured value.

### Calculation 1 — Capacity comparison (EST from SPEC)

**Task:** Find the ratio of advertised MI300X memory to H100 SXM memory.

\[
R_C=\frac{192\ \mathrm{GB}}{80\ \mathrm{GB}}=2.4
\]

The advertised memory quantity is 2.4 times as large. This dimensionless ratio is not the amount of free memory, the count of models that can be served, or a speedup. The same units and single-accelerator scope matter. To compare real fit, inspect individual budgets for the exact proposed deployment and all live allocations.

### Calculation 2 — Peak local bandwidth comparison (EST from SPEC)

**Task:** Compare the two published local memory bandwidths.

\[
R_B=\frac{5.3\ \mathrm{TB/s}}{3.35\ \mathrm{TB/s}}\approx1.5821
\]

The MI300X product's advertised rate is approximately 1.58 times the H100 SXM product's advertised rate. This is a theoretical peak ratio from rounded specifications. No observed bandwidth or application speedup follows from it. A matrix calculation may be limited by arithmetic, memory access, communication or overhead rather than the published interface limit.

### Calculation 3 — Ideal bandwidth-only time bound (EST from SPEC and SIM)

**Task:** Suppose exactly 13.4 GB of traffic crosses local memory and the published rate is usable as a theoretical upper bound. Ignore all other overhead and assume decimal units. Calculate the optimistic transfer time on each device.

\[
T=\frac{V}{B},\qquad T_{\mathrm{ms}}=1000\frac{V_{\mathrm{GB}}}{B_{\mathrm{GB/s}}}
\]

| Input or result | H100 SXM | MI300X |
|---|---:|---:|
| Synthetic memory traffic | 13.4 GB | 13.4 GB |
| Published peak (converted) | 3,350 GB/s | 5,300 GB/s |
| Seconds | 13.4 / 3,350 = 0.004 | 13.4 / 5,300 ≈ 0.0025283 |
| Milliseconds | 4 ms | ≈ 2.5283 ms |

Check: 3,350 × 0.004 = 13.4 GB. The actual transferred bytes can exceed the logical tensor payload or be reduced by cache reuse, and real memory transactions may not sustain the peak. The bound is conditional on that traffic actually crossing the specified interface, in the applicable rate convention. It is not an estimate of total model latency without the other phases. HBM rate must not be used to estimate an unrelated PCIe transfer.

### Calculation 4 — Sequential host-device path (SIM)

**Task:** Assume achieved payload rate of 16 GB/s in each direction, 0.256 GB input, 0.064 GB output, 2 ms dispatch, 10 ms computation, no overlap and no other overhead.

\[
T_{H2D}=\frac{0.256}{16}\times1000=16\ \mathrm{ms}
\]

\[
T_{D2H}=\frac{0.064}{16}\times1000=4\ \mathrm{ms}
\]

\[
T_{total}=2+16+10+4=32\ \mathrm{ms}
\]

```text
0       2                 18           28     32 ms
|submit|------ H2D -------|-- compute --| D2H |
```

This models a sequential dependency chain; the dispatch term represents an additional non-overlapping overhead, not a required exact position for all real host calls. Transfers account for 20/32 = 62.5% of this modeled elapsed time. A faster matrix unit alone cannot remove host-link time. Batching or keeping intermediates on the device may avoid or amortize transfers, but could increase memory requirements and latency. A possible overlap would require a separate justified schedule. Do not double a bidirectional aggregate bandwidth to derive an already one-way payload rate.

### Calculation 5 — Matrix product and operation count (SIM)

**Task:** Reproduce lesson 08's first 2×2 matrix example.

\[
A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\quad B=\begin{bmatrix}5&6\\7&8\end{bmatrix}
\]

Each output takes a row of A and a column of B. Both inner dimensions are 2. Show your product and sum for all four output cells.

| Output | Products | Sum |
|---|---|---:|
| C11 | 1×5 + 2×7 | 19 |
| C12 | 1×6 + 2×8 | 22 |
| C21 | 3×5 + 4×7 | 43 |
| C22 | 3×6 + 4×8 | 50 |

\[
C=AB=\begin{bmatrix}19&22\\43&50\end{bmatrix}
\]

For M=2, K=2, N=2, there are MKN=8 products and MN(K−1)=4 textbook additions (summing two products directly, without an initial addition to zero). Total textbook arithmetic = 12 operations. Accumulate from zero with eight MAC updates; by the standard dense floating-point workload convention 2MKN=16 nominal FLOPs. These integer-valued example operands are mathematical illustrations of that convention, not floating-point instructions actually executed. A fused multiply-add may count as two FLOPs even if it is one instruction, and matrix instructions can cover multiple contributions. Four output cells expose independent work, while each dot product combines its own terms. Specialized matrix hardware is useful only for eligible supported operations, formats and software paths.

### Calculation 6 — Numerical precision and raw parameter payload (SIM)

**Task:** A hypothetical model contains 7 billion parameters (7,000,000,000 values). Assume a homogeneous storage format and no other data.

| Format | Bytes/value | Raw payload | Reduction relative to FP32 |
|---|---:|---:|---:|
| FP32 | 4 | 28 GB | 0% |
| FP16 | 2 | 14 GB | 50% |
| BF16 | 2 | 14 GB | 50% |
| INT8 | 1 | 7 GB | 75% |

For FP16: 7,000,000,000 × 2 bytes = 14,000,000,000 bytes = 14 GB (decimal). FP16 and BF16 both occupy two bytes, but BF16 has more exponent bits and fewer fraction bits, giving a wider exponent range and coarser precision in shared normal ranges. INT8 is an integer format; quantization can use scale, zero point, rounding and clipping and may require additional metadata. Accumulator precision can differ from storage precision. The model may retain other representations or require conversion/workspace, cache and runtime allocations. No row proves model fit, supported execution, speed, or acceptable numerical/task quality. A reduced-precision route needs separate correctness and compatibility checks.

### Calculation 7 — Training memory ledger (SIM)

**Task:** Assume one billion FP32 parameters, one full FP32 gradient array, two full FP32 optimizer arrays, 3 GB of simultaneous temporary/activation allocation and 2 GB planning margin. No other amounts are modeled; assume these components coexist in the conservative planning ledger.

| Component | Derivation | Amount |
|---|---|---:|
| Weights | 1B × 4 bytes | 4 GB |
| Gradients | 1B × 4 bytes | 4 GB |
| Optimizer arrays | 2 × 1B × 4 bytes | 8 GB |
| Temporary/activation memory | Assumed | 3 GB |
| Live demand | 4+4+8+3 | 19 GB |
| Planning margin (not live allocation) | Assumed once | 2 GB |
| Total planning requirement | 19+2 | 21 GB |

D05 workload trace: input and current weights -> forward -> prediction and target/objective -> loss -> backward with needed retained/recomputed activations -> gradients -> optimizer update. The weight and optimizer state can persist, while activation and temporary memory lifetimes vary. This ledger assumes a particular optimizer representation and full parameter training, not all algorithms or precision policies. Some methods retain additional weight copies, others partition or recompute intermediates. Reserve the margin once, not as an extra reported allocation.

### Calculation 8 — Inference memory ledger (SIM)

**Task:** Assume 7B FP16 model weights, 6 GB of combined KV cache/workspace and 2 GB planning margin.

| Component | Amount |
|---|---:|
| Weight payload (7B × 2 bytes) | 14 GB |
| KV cache/workspace (combined synthetic allowance) | 6 GB |
| Live modeled requirement | 20 GB |
| Planning margin | 2 GB |
| Total planning requirement | 22 GB |

The simplified inference trace is input -> preparation -> forward using existing weights -> output, repeated as required for generation. Ordinary inference does not need gradients or optimizer updates. Temporary activations, workspace and request state may still require substantial memory. The KV cache retains information used in attention; its actual payload depends on model architecture, stored positions, request concurrency and numerical format. The 6 GB entry is an assumption, not a universal cache formula or a measured allocation. Do not compare 22 GB against 21 GB as a universal inference/training ordering: these examples have different parameter counts and formats.

### Calculation 9 — Admission and rejection (SIM)

**Task:** A synthetic device has a 20 GB planning limit (before counting this workload's 2 GB margin). Can it admit the 22 GB plan?

\[
H=20-22=-2\ \mathrm{GB}
\]

**Reject the proposed plan without executing it.** Even if a device advertises 24 GB, actual available memory and allocatable capacity may differ. In this model, 20 GB live demand alone leaves no room for the required margin. A hypothetical revised plan with 3 GB rather than 6 GB cache/workspace would require 14+3+2=19 GB, leaving 1 GB of planning headroom. Such a reduction needs justification (e.g. a supported lower batch or shorter context) and may lower throughput or change task quality. Do not actually change settings; record a proposed later design, subject to authorization and validation. If limits/compatibility are unknown, the correct result is pending, not approval. A planning fit is necessary but insufficient for successful allocation.

### Calculation 10 — Multi-device memory and collective arithmetic (SIM)

**Task A:** Two devices have 8 GiB each. A proposed single-device allocation requires 12 GiB.

Aggregate advertised capacity in the fixture = 16 GiB, but each pool = 8 GiB. The single allocation exceeds either by 4 GiB. Reject that placement. A hypothetical even weight partition uses 6 GiB per device, leaving 2 GiB on each before other live allocations and margin; it is only a possible design if the workload, software and interconnect support partitioning. Replication does not partition weights. Offload may introduce latency and other memory demands. No pooling or transfer is attempted.

**Task B:** Assume two equal-size contributions represented by vectors [2,4] and [6,8]. A sum reduction gives [8,12]; divide by the two equal contributors to obtain [4,6]. Both ranks can receive the same sum in an all-reduce. Equal-rank averaging is appropriate only when that is the intended weighting; unequal local sample counts may require weighting. The vectors are synthetic gradients for arithmetic practice, not an executed distributed training operation or parameter update.

### Calculation 11 — Cost planning and zero-spend admission (SIM)

**Task:** Hypothetical charge ₹100/device-hour, 2 devices for 3 hours, other charges ₹80, budget reserve 20% of pre-reserve total.

\[
H_{dev}=2\times3=6\ \text{device-hours}
\]

\[
C_{compute}=6\times100=600\quad\text{(INR)}
\]

Subtotal = ₹600 + ₹80 = ₹680. Reserve = 0.20 × ₹680 = ₹136. Total modeled budget = ₹680 + ₹136 = ₹816. These are invented rates, not cloud quotations or enforceable spending controls; actual pricing may include host, storage, data transfer, tax and minimum-duration charges. The approved incremental lab budget is ₹0, so reject paid execution regardless of modeled value. Do not provision resources or initiate a trial. An arithmetic estimate is not a bill.

### Calculation 12 — Power and energy (SIM)

**Task:** Assume an average power of 0.25 kW (250 W) over a 2-hour interval at a declared measurement boundary. Compute energy.

\[
E=P_{avg}\,t=0.25\ \mathrm{kW}\times2\ \mathrm{h}=0.5\ \mathrm{kWh}
\]

This is an assumed average power, not an actual reading, and not inferred from TDP or TBP. For real comparisons, match the boundary (device versus full system), interval and accepted workload/quality. A high-power device can use less energy for a shorter task or more energy for the same task; without time and work measurements there is no conclusion. Do not add energy charges twice if a hypothetical rental includes them.

### 6.13 Worksheet completion record

| Calculation | Evidence class | My result and unit | Independent check / correction | Limitation |
|---|---|---|---|---|
| 1 | EST | | | |
| 2 | EST | | | |
| 3 | EST (SPEC + SIM) | | | |
| 4 | SIM | | | |
| 5 | SIM | | | |
| 6 | SIM | | | |
| 7 | SIM | | | |
| 8 | SIM | | | |
| 9 | SIM | | | |
| 10 | SIM | | | |
| 11 | SIM | | | |
| 12 | SIM | | | |

As a cross-check, recompute at least one result in another way (e.g. 512 MiB/1,024 = 0.5 GiB, or reverse-multiply the bandwidth-only result). Use your own first attempt and actual verification record, not a copied claim that checks were done.

## 7. Step 6 — Diagnose supplied synthetic telemetry (15 minutes)

Every case below is SIM. The numbers are supplied scenario inputs, not readings taken from the learner's computer. Read each case as an incident report from a hypothetical system. Before reading the suggested reasoning, write the exact evidence, supported inference, competing hypotheses where ambiguous, one safe distinguishing check, unknowns and stop criteria. In a real incident these checks would be limited to existing authorized records. Here you are proposing checks, not executing a workload or changing anything.

| Case | Supplied evidence | Main question |
|---|---|---|
| A | Total 8,192 MiB; used 7,680 MiB; proposed extra allocation 1,024 MiB | Does this allocation fit the simplified budget? |
| B | Activity 5% in a sampling interval; memory used 94%; model already loaded | Does this prove a leak or a failed GPU? |
| C | Framework allocated 4 GiB; framework reserved 6 GiB | What does the difference mean? |
| D | Inventory visible; driver version known; framework build CPU-only | Is this an established GPU execution route? |
| E | One short sample shows 95% activity; requests are slow | Is high activity evidence of efficient execution? |
| F | Device visible in host, not visible in guest | Does this prove physical hardware failure? |

### Case A — Allocation exceeds the nominal free memory

**Evidence:** 8,192 MiB total, 7,680 MiB occupied, 1,024 MiB additional demand. Assume consistent device scope and timestamp, no release/reclaim or additional allocations in the simplified ledger.

Free = 8,192 − 7,680 = 512 MiB = 0.5 GiB. Demand − free = 1,024 − 512 = 512 MiB shortfall. Occupied fraction = 7,680 / 8,192 × 100 = 93.75%. Reject the proposal without attempting allocation.

```text
8,192 MiB total (SIM)
|---------------- 7,680 occupied ----------------|512 free|
                                                 |---- 1,024 requested ----|
                                                            |512 shortfall|
```

The arithmetic is decisive under the stated assumptions, but it is not a measured OOM. Two possible explanations for high occupancy in an actual system would be a legitimately resident model/other live allocations or retained allocator-managed memory. Additional workspace peaks, reserved capacity, fragmentation and changing usage could further constrain a real allocation; some memory might instead be reclaimable, which would require separate evidence. Do not use unverified reclaim to admit the plan. A safe distinguishing check would inspect already available same-scope allocator and device memory records, verifying whether allocations coexist at the planning point. Unknowns: exact allocation lifetime, allocatable limit, allocator and other workloads. Stop: never deliberately allocate to verify failure. A lower-concurrency or otherwise smaller supported design may be considered on paper, with task-quality and performance implications explicitly recorded.

### Case B — Low GPU activity, high occupied memory

**Evidence:** one interval reports 5% utilization, 94% memory used, with a loaded model. The utilization metric's exact engine and sampling window are not specified beyond the given interval. These are different quantities, not two percentages measuring the same resource.

**Supported inference:** the reported activity is low in that interval while capacity occupancy is high. A resident model can occupy memory when idle. There is no evidence of a memory leak or a hardware fault simply from these percentages.

Competing hypotheses: (1) the model is waiting for requests; (2) CPU preprocessing, storage/network supply or another dependency is delaying dispatch; (3) the short window missed intermittent bursts or reports an engine unrelated to the main computation. If pre-existing records are available, compare timestamp-aligned request arrival, queue depth, input/preprocessing timings, relevant GPU-engine activity and completed work. Low activity while no requests are waiting supports the idle explanation; waiting requests and long input preparation support, but do not alone establish, a data-supply bottleneck. A leak hypothesis needs repeated comparable memory-lifetime evidence, not one percentage. Unknowns: sampling definition, workload demand, memory composition, actual throughput and quality. Stop: do not generate test requests, stress the GPU, clear cache or terminate other processes.

### Case C — Allocated versus reserved

**Evidence:** allocated 4 GiB, reserved 6 GiB from a framework using caching-allocator semantics, with matching process, device, interval and units. Difference = 2 GiB = 2,048 MiB. Allocated is included within reserved; adding 4 and 6 would double count.

```text
Framework-managed reserved memory: 6 GiB
|---- live tensor allocations: 4 ----|-- remainder: 2 --|
Device-wide occupied memory: UNKNOWN (other allocations may exist)
```

Possible interpretations: (1) the remaining pool is retained for later reuse; (2) inactive portions, pending work or fragmentation may limit how much is immediately reusable. These are hypotheses, not findings. The difference is not proof of a leak, not necessarily device-wide free memory and not a promise that a single 2 GiB allocation will fit. Safe distinguishing check: examine already authorized time-aligned allocator summaries, memory lifetimes and device-wide accounting if available. Do not initiate profiling, call cache-clearing operations or run allocation experiments. Unknowns: allocator implementation, contiguous/reusable block availability, other allocations, external memory, precise lifetimes. Stop at missing records or policy restrictions and retain UNKNOWN.

### Case D — Inventory visible, framework build CPU-only

**Evidence:** device appears in inventory, driver version is known, framework build is CPU-only. A reported driver version establishes its identity, not compatibility with an unspecified runtime. CPU-only build is a known blocking condition for this proposed framework GPU route.

**Supported inference:** device visibility at the inventory layer is established in the synthetic case, but GPU execution through that CPU-only build is unsupported. Reject that route as stated. A CPU execution path may be a separate candidate if supported and authorized; the case does not establish it either. Possible explanations for the environment: CPU-only package intentionally selected, or an unexpected environment/build is being reported. Other compatibility conditions (OS, device architecture, libraries and driver-runtime support) remain unknown even if a GPU-enabled build exists elsewhere. Safe check: compare already available environment/build documentation against the intended framework and device support matrix, recording exact releases and scope. Stop: no framework installation, update, GPU probe or environment modification to prove support. A supported future design is a conditional proposal, not a verified remedy.

### Case E — High activity, slow requests

**Evidence:** a single short sample reports 95% activity, requests are slow. Exact latency, request size, throughput, engine definition and sample length are not supplied. Do not invent them.

**Supported inference:** the reported engine was active for a high fraction of the relevant sample according to its metric; this does not establish occupancy, FLOP/s, bandwidth saturation, efficiency or root cause. Plausible hypotheses include (1) memory-access delays or inefficient arithmetic within busy kernels, (2) high workload size, queueing or batching wait, (3) power/thermal limits or synchronization/transfer overhead outside the sampled window. Safe check: inspect pre-existing end-to-end stage timing, queue/service distinction, workload shapes, completion counts, relevant memory and clock/power indicators, and sampling scope. If slow requests primarily wait in queue, high kernel activity need not explain their total latency. If a computation stage dominates, appropriate existing telemetry may narrow the investigation but still not prove a cause. Unknowns: achieved computation rate, sustained throughput, accepted quality, actual bottleneck. Stop: no workload generation, profiler attachment or changing clocks, power or workload settings.

### Case F — Host sees device, guest does not

**Evidence:** device appears in an authorized host inventory but not in a guest inventory. The two observations are scoped to different execution environments. The exact guest configuration and permissions are not specified.

**Supported inference:** the absence is specific to the guest observation boundary. It is not evidence by itself of a physically defective GPU. Possible hypotheses: (1) no device mapping/passthrough or a different virtual GPU configuration was provisioned; (2) owner policy or guest permissions prevent visibility; (3) guest driver or inventory reporting cannot enumerate the available device. Safe check: review existing approved host/guest assignment records or ask the responsible administrator to confirm expected visibility and policy. Compare reported scope and documentation without exposing identifiers. Unknowns: authorized assignment, virtualization mechanism, guest software and physical health. Stop if assignment is unclear; escalate to the owner rather than changing hypervisor settings, device permissions, firmware, drivers or starting a new remote session.

### 7.7 Diagnostic worksheet

| Case | Evidence ID / class and exact symptom | Supported inference | Competing hypotheses and discriminating check | Unknowns / stop condition / conditional decision |
|---|---|---|---|---|
| A | SIM | | | |
| B | SIM | | | |
| C | SIM | | | |
| D | SIM | | | |
| E | SIM | | | |
| F | SIM | | | |

Use a separate row per case. For ambiguous symptoms retain at least two plausible hypotheses and explain what result of the proposed check would favor one over another. Do not mark a hypothetical check as performed. For A and D distinguish the definite planning rejection from unresolved cause or real-world execution status. A capacity-fit estimate never overrides a known unsupported software condition; a software support row never overrides an infeasible memory plan. Escalation is a valid outcome when owner-controlled evidence is unavailable.

## 8. Step 7 — Evidence report, cleanup and exit check (10 minutes)

### 8.1 Assemble your evidence package

Keep the record in your own private notes; you do not need to create new curriculum directories or change the supplied lab file. Use your actual date, route and evidence IDs. An optional Path A record supplements, rather than replaces, the common comparison and cases. The minimum report includes:

| Artifact | Required contents | Evidence ID / status |
|---|---|---|
| Preflight | Route, permission, zero spend, stop rules, tools | |
| Capability comparison | Exact two supplied variants, units and metric scope; local audit if authorized | |
| Compatibility matrix | Requirements, evidence, statuses and decision | |
| Three diagrams | D01 including integrated alternative, D02, D03, D04 inset; limitations | |
| Twelve calculations | Inputs, intermediate steps, results, units, classes, assumptions | |
| Six case records | Symptom, inference, hypotheses, safe check, unknowns, stop criteria | |
| Private provenance | At least two specification rows checked; vendor-term support; actual access dates | |
| Verification and correction record | One independent arithmetic cross-check, source discrepancies and corrections | |
| Limitations and exit | Unknowns, no-measurement statement if applicable, self-review, next action | |

For each private evidence entry, use a compact format such as the following. Fill real values only; this is a blank template, not a supplied citation or completed verification log.

| Field | Learner entry |
|---|---|
| Evidence ID and class | |
| Device/variant or synthetic fixture ID | |
| Exact field and value / units | |
| Scope, timestamp and sample interval if applicable | |
| Origin (actual source title and link in private notes, or supplied fixture) | |
| Assumptions and qualifier | |
| What the evidence supports | |
| What remains unknown | |
| Redaction and correction status | |

Review one worked result independently: you might verify the sum of gradient vectors by doubling each element of the average vector [4,6] and recovering the sum [8,12], or verify the H100 time by multiplying 3,350 GB/s × 0.004 s. Compare two product fields with their exact source rows. Note changed labels, rounding or unit differences; preserve both records. Review your notes for unique identifiers and unnecessary logs. Retain only your own sanitized work under your authorized workspace policy. No new cloud resources or GPU jobs were created by the prescribed lab, so no teardown is required. Delete only your own temporary copies if no longer needed; do not delete system logs, caches or other users' files or change device settings.

### 8.2 Write a limitations and conclusion statement

Example for Path B (adapt it truthfully, do not claim to have performed checks you did not perform):

> The comparison concerns the supplied NVIDIA H100 SXM and AMD Instinct MI300X OAM specifications. Capacity and peak-bandwidth ratios are derived estimates, and workload timing, memory, collective and cost examples use synthetic inputs. No live GPU measurement performed. Actual available memory, installed driver/runtime/framework compatibility, performance, allocation success and numerical task quality are unknown. The 22 GB proposal is rejected against the synthetic 20 GB planning limit; paid execution is outside the zero-spend authorization. No GPU workload was run. The next step is independent analysis using new input data.

For Path A, state exactly which authorized inventory fields you observed and when; distinguish them from the common fixture. If you made no live performance measurement, say so even if you observed device identity, memory or activity. Do not claim production readiness, successful model training, measured inference speed or an independent benchmark from this lab.

### 8.3 Guided exit check (closed notes for the recall portions)

1. Explain each of the three architecture diagrams, the integrated alternative and the multi-device inset in your own words. Identify command, data and memory boundaries, logical versus physical execution, and vendor-specific terms.
2. Randomly select five distinct integers from 1–12 using slips of paper or another simple no-cost selection method. Reproduce the corresponding calculations without copying the solved worksheet. Include all subparts and explain units and assumptions. Compare with the worked results only afterwards.
3. Explain SPEC, EST, SIM and OBS with one example of each (an OBS example may be hypothetical as an explanation, not an actual entry); describe how to record UNKNOWN when evidence is absent. Explain why the calculated 4 ms H100 time is not a benchmark and why a device report cannot prove framework compatibility.
4. Reject the 22 GB plan against 20 GB and the additional 1,024 MiB request against 512 MiB free without executing either. Explain the quality and throughput risks of a hypothetical revised design and why the ₹816 proposal is outside the zero-spend boundary.
5. Identify an unsupported claim from the cases or table, such as “94% occupied memory proves a leak” or “host visibility proves guest visibility.” Explain what safe evidence would be needed to investigate it.

Do not award completion for reading the solutions. All required outputs and checks must be satisfied; there is no invented percentage-based lab gate. If a randomly selected calculation is wrong, mark REMEDIATE, revisit the relevant lesson, correct it with explanation, then repeat with an equivalent new example before the independent laboratory. If source rechecking or a safety prerequisite remains unresolved, record the actual limitation. A missing live GPU observation on Path B is not a failure.

### 8.4 Targeted remediation

| Difficulty | Review and repeat |
|---|---|
| CPU/GPU design or memory placement confused | Lessons 01–02 and D01 |
| Threads, groups, occupancy, synchronization or memory scopes confused | Lessons 03–05 and 12, then D02 |
| Bandwidth or unit mistakes | Lessons 06–07; redo calculations 1–4 |
| Matrix shapes, MAC counts or format mistakes | Lessons 08–10; redo calculations 5–6 |
| Driver, runtime or framework compatibility claims | Lesson 11 and case D; redraw D03 |
| Accelerator types confused | Lesson 13; explain which term is vendor-specific |
| Aggregate memory or collective misunderstanding | Lesson 14 and calculation 10 |
| Training/inference ledger errors | Lesson 15; redo calculations 7–9 |
| Unsupported diagnosis or unsafe action | Lesson 16 and laboratory README; rework cases A–F |
| Cost or energy assumptions confused | Calculations 11–12; restate zero-spend policy |

| Correction item | First attempt / issue | Corrected result and reason | New equivalent check | Status |
|---|---|---|---|---|
| | | | | |

Safety/evidence vetoes override completion: unauthorized access, harmful configuration changes, disclosure of real credentials or sensitive identifiers, undisclosed spending, fabricated data or sources, presenting specifications or simulations as observed measurements, unsupported compatibility claims or executing a rejected workload. Stop and resolve appropriately with the responsible owner or mentor before recording PASS. Do not attempt unsafe remediation yourself.

### 8.5 Journal entry and handoff

| Field | My record |
|---|---|
| Route / date | |
| Evidence IDs for required artifacts | |
| Five selected calculations and outcome | |
| Diagram explanation and classification check | |
| Rejected unsafe plan and unsupported claim | |
| Unresolved unknowns and correction evidence | |
| Safety/evidence status | |
| Guided lab status (NOT STARTED / IN PROGRESS / REMEDIATE / PASS / BLOCKED) | |

Update the guided lab row in the learning journal only after demonstrating the exit requirements. The module's proposed project, formative practice and final mastery gates remain those established in the roadmap; this lab neither replaces them nor asserts parent-stage approval. No production capability is certified by these exercises.

**Next learning file:** [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md). After passing this guided lab, use new inputs and retain your independent first attempt before consulting solutions. Do not copy the guided examples into an independent assessment or begin the project prematurely. If the next file is not yet available, preserve your work until it is provided.
