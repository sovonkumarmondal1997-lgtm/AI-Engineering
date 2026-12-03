# Module 16 — Laboratory phase: GPU and AI Accelerator Architecture

## 1. Purpose and position in the curriculum

| Curriculum level | Placement |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `16-GPU-and-AI-Accelerator-Architecture/` |
| File | `Labs/README.md` |
| Purpose | Laboratory admission, orientation, safety, evidence and progression |
| Estimated laboratory phase duration | 3–5 hours, including guided and independent work |
| Required additional spending | ₹0 |

The 16 theoretical lessons explain how GPUs and other accelerators compute, store and move data, how software reaches the device, and how engineers interpret hardware capability and resource pressure. This laboratory phase converts that knowledge into practical engineering reasoning. Your task is to understand a device or documented configuration, calculate resource requirements, interpret limited evidence, and defend a safe decision. You are not expected to write GPU kernels, train a model, tune a server or perform a benchmark.

The central question is: **Given an accelerator, a workload and incomplete evidence, what can I establish about its capabilities, and what must remain unknown before execution is considered?**

A hardware inventory is a description of an existing environment. A specification comparison is a study of published product properties. A resource estimate is a calculation under assumptions. None of these alone is an execution test.

This README defines the common procedure for both laboratories. The detailed supplied device specifications, exercises, worksheets and case-specific solutions belong to the guided and independent laboratory files, not this orientation document. Follow the parent stage's actual safety and prerequisite rules wherever applicable; the readiness and assessment requirements here implement the module roadmap, not a substitute for any additional parent-stage rules.

## 2. Learning outcomes and prerequisite readiness

By the end of the laboratory phase, you should be able to:

1. Identify an exact accelerator configuration, its memory organization and the relevant software ecosystem using permitted evidence.
2. Distinguish local memory capacity, available memory, memory bandwidth, interconnect bandwidth, theoretical arithmetic throughput and application performance.
3. Draw the CPU–GPU data path, GPU execution/memory hierarchy and compute software stack, with integrated and multi-device alternatives.
4. Reproduce matrix, precision, payload, transfer, memory-budget, throughput, energy and hypothetical cost calculations with explicit units and assumptions.
5. Assess hardware, OS, driver, runtime and framework compatibility separately; record unsupported or unknown conditions honestly.
6. Interpret supplied utilization and allocation symptoms, propose competing explanations and select safe discriminating checks.
7. Reject an infeasible or unauthorized plan without executing it; explain trade-offs involving memory, speed, quality and cost.
8. Retain independent, reproducible and sanitized evidence and communicate a provisional conclusion with limitations.

### 2.1 Prerequisite recall map

Review the relevant sections of the 16 lessons rather than rereading every file indiscriminately.

| Lessons | What you need to recall | Why the lab needs it |
|---|---|---|
| L01–L02 | Latency/throughput; host and device; integrated/discrete memory | Choose the right architecture and memory boundary |
| L03–L04 | Scalar, vector, SIMD, SIMT; logical threads, SMs/CUs, warps/wavefronts | Interpret architecture without equating logical threads with cores |
| L05–L07 | Registers, shared memory/LDS, caches, VRAM, GDDR/HBM, PCIe | Explain memory access and distinguish local bandwidth from link bandwidth |
| L08–L10 | Matrix multiplication, MAC/FLOP conventions, specialized units, FP32/FP16/BF16/INT8 | Calculate arithmetic work and numerical storage; assess precision trade-offs |
| L11–L12 | Driver, runtime, toolkit, framework; grid/block indexing and synchronization | Classify software compatibility and logical execution |
| L13–L14 | TPU/NPU/ASIC distinctions, device topology, replication and partitioning | Evaluate alternatives and per-device allocation limits |
| L15–L16 | Training/inference ledgers, activity, OOM and diagnostic boundaries | Build resource plans and reason about symptoms |

Also recall the earlier computer fundamentals lessons on bits and bytes, CPU instruction execution, memory, system buses, operating systems and basic security. Use shell tools only if the relevant prior shell and OS learning is already complete and the tool is explicitly permitted. The default paper-based path does not depend on shell or programming ability. No calculus, formal linear algebra, CUDA/HIP programming or model training is required.

### 2.2 Readiness self-check before practical work

Try these short questions without opening your prior solutions. They are orientation checks, not a replacement for the guided laboratory exit check.

| Check | Task | Review if uncertain |
|---|---|---|
| R01 | Convert 2 GiB to MiB, and 500 MB to decimal GB. | L02, L06 |
| R02 | Explain why an 8 GiB GPU cannot be assumed to provide 8 GiB of free allocatable memory. | L05, L16 |
| R03 | Calculate the bytes needed for 250 million FP32 values and for the same number of BF16 values. | L10 |
| R04 | Explain why PCIe bandwidth is not HBM bandwidth. | L06–L07 |
| R05 | Identify the difference between a driver and an installed framework build. | L11 |
| R06 | State why GPU activity is not a percentage of peak FLOP/s. | L04, L16 |
| R07 | Explain whether two 8 GiB devices automatically provide one 16 GiB allocation. | L14 |
| R08 | Decide what to do if a GPU query requires administrator access or a paid instance. | L11, L16; safety rules below |

Check after attempting: R01 = 2,048 MiB and 0.5 GB. R02: existing allocations, reserves, accounting and runtime limits can reduce usable memory. R03 = 1,000,000,000 bytes (1 GB) and 500,000,000 bytes (0.5 GB), payload only. R04: the links connect different endpoints and have different traffic boundaries. R05: a driver provides device-facing services; a framework build packages or selects a particular software backend and its dependencies. R06: a busy interval does not measure arithmetic rate. R07: no, not without an appropriate supported allocation or partition/offload mechanism. R08: stop the optional activity and use Path B; do not obtain elevated access or create paid resources.

Review any missed check and retry it with different values or a new explanation. Record genuine learning gaps in `../learning-notes.md`. The absence of dedicated hardware does not constitute a prerequisite failure.

## 3. Laboratory sequence and directory

```text
Labs/
├── 01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md
├── 02-independent-practice-and-evidence.md
└── README.md
```

Read in this order, not alphabetical order:

| Order | File | Purpose | Suggested duration |
|---:|---|---|---|
| 1 | `README.md` (this file) | Select route, establish permissions, complete readiness and zero-spend preflight | 15–30 minutes |
| 2 | [Guided capability audit or specification comparison](01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md) | Work through the supplied examples, record capability and compatibility evidence, draw diagrams, calculate and diagnose | 90–150 minutes |
| 3 | [Independent practice and evidence](02-independent-practice-and-evidence.md) | Repeat on a different device/configuration or supplied synthetic fixture without copying the guided answers | 75–120 minutes |

The intervals sum to 180–300 minutes. Breaks and remediation may extend the time; completing quickly does not prove competence. If a subsequent file is not yet available, finish orientation and mark that activity NOT STARTED until its instructions are available. Do not invent its contents.

The guided lab teaches a method. The independent lab tests transfer of that method to new inputs. The project is a separate assessed synthesis, not another copy of either lab. Use the module [README](../README.md) for the overall sequence and the [learning journal](../learning-notes.md) for evidence and status tracking.

## 4. Select a safe learning route

### 4.1 Route definitions

| Dimension | Path A — existing authorized device | Path B — hardware-free (default) |
|---|---|---|
| Environment | Existing device and permission to inspect it | Paper or an already available ordinary computer |
| Data | Minimal read-only local observations, manufacturer specifications and synthetic cases | Supplied verified specification table and synthetic fixtures |
| GPU or accelerator ownership | Explicit permission required | Not required |
| Tools | Existing trusted tools only; no installation | Paper, calculator, optionally existing text editor |
| Live workloads | Not required or permitted merely to obtain evidence | None |
| New remote sessions | Not permitted | None |
| Incremental spend | ₹0 | ₹0 |
| Evidence of observed device state | Only if personally and safely collected | Not observed |
| Core learning outcomes | Same | Same |

A laptop with integrated graphics, a desktop without a supported accelerator, or a system with a CPU-only framework is sufficient for Path B. Even if you own a capable GPU, you may choose Path B. The two routes are equally valid for the core learning outcomes; hardware ownership or additional telemetry is not a separate assessment criterion.

Path A permits limited inventory of an existing device; it does not grant permission to execute a workload. If using an existing authorized remote session, stay within its existing access scope and zero-incremental-spend conditions. Do not establish a new session. For shared, managed or workplace hardware, default to Path B. Never assume access to a device implies permission to inspect it.

### 4.2 Route decision

```text
Start
  |
  +-- Existing device, explicit inspection permission, safe tool,
  |   zero incremental spend and no new remote session?
  |       |
  |       +-- No / unknown --> Path B
  |       |
  |       +-- Yes --> Is the optional inspection familiar and permitted?
  |                      |
  |                      +-- No / unknown --> Path B
  |                      |
  |                      +-- Yes --> Path A: minimal read-only observations
  |                                      |
  |                                      +-- Missing or unsafe field?
  |                                             Stop affected inspection;
  |                                             record UNKNOWN; use Path B
  |
  +-- Both routes --> architecture diagrams, calculations, diagnosis,
                     evidence review and independent practice
```

If switching routes, preserve the original evidence labels. Example: a device name read locally is OBS; a published bandwidth is SPEC; a supplied error case is SIM. The switch does not turn the specification into an observation. State which route each record used.

### 4.3 Tools and private workspace

Required: a copy of the module learning files, paper or a trusted installed plain-text editor, and manual arithmetic or an ordinary calculator. For hardware-free comparison, use the specification table and fixtures supplied in the detailed lab. If permitted, consult official public manufacturer product and compatibility documentation using an existing browser; this is not authorization to download installers, create accounts or use paid services.

Keep notes in the stage-approved private sandbox. If no such workspace is authorized, work on paper with synthetic values until the rules are available. You may organize your own evidence into separate sections or files in that private workspace. The curriculum tree above is unchanged; no additional evidence-directory structure is prescribed.

Optional existing tools vary by platform and device. You do not need all of them; one permitted route is enough. Do not install a missing tool. Do not substitute commands found on random forums or scripts downloaded from the internet.

## 5. Mandatory safety and zero-spend admission

### 5.1 Preflight record

Complete this record before any optional observation. Blank entries are not approvals. A paper-based route needs no device authorization, but the workspace and privacy rules still apply.

| Field | My entry |
|---|---|
| Date and activity ID | |
| Chosen route A or B, and reason | |
| Device owner / permission status (role only; no private identifiers) | |
| Authorized scope and restrictions, if using Path A | |
| OS and device type, if already known and relevant | |
| Existing trusted tools available | |
| Workspace authorization or paper alternative | |
| Incremental spend limit | ₹0 |
| Planned operation | Paper calculations / minimal read-only observation |
| Stop conditions understood | |
| Privacy and redaction method | |
| Admission decision | |

If using Path A, confirm every relevant item below. Otherwise use Path B and mark the hardware-related entries not applicable, without claiming they passed on a real device.

- [ ] Permission and ownership are clear; the target and the operation are in scope.
- [ ] The selected tool is already installed, trusted and documented for this environment.
- [ ] No elevated privileges, new remote session, driver change, device configuration change or workload execution is required.
- [ ] No cloud resource creation, subscription, paid API, download or purchase is required.
- [ ] Only minimal permitted fields will be retained, with unrelated data removed locally.
- [ ] Existing CPU, RAM, storage, power, thermal and network constraints will not be disturbed.
- [ ] I know how to stop the observation safely and continue on paper.

### 5.2 Prohibited actions

Do not install/update drivers, CUDA/ROCm toolkits, packages or frameworks for this lab. Do not request administrator/root privileges or bypass access controls. Do not modify BIOS/UEFI, firmware, device partitioning, passthrough, clocks, voltage, fan or power settings. Do not reset devices, disable security controls, stop other users' processes, terminate processes to free memory, or change service configuration. Do not run stress tests, benchmarks, GPU kernels or model workloads just to obtain evidence. Do not deliberately exhaust VRAM or host RAM, attempt an allocation already rejected by the ledger, or repeatedly retry a failing tool.

No cloud account or instance creation, paid subscription, accelerator purchase or network performance test is needed. An apparently free trial or promotional credit is not authorization to provision resources. A hypothetical charge or budget is a calculation, not permission to spend. No data upload, model download or customer workload is required.

### 5.3 Stop and transition rules

| Trigger | Required response |
|---|---|
| Unclear permission, ownership or policy | Do not start or continue inspection; use Path B |
| Tool missing, unsupported option, permission denial or unavailable field | Stop that inspection; record UNKNOWN; use supplied evidence |
| Unexpected errors, crashes, thermal warning or system instability | Stop optional observation; notify the authorized owner if appropriate; do not attempt repair |
| Shared/managed workload or risk of service interruption | Default to Path B; do not inspect unrelated workloads |
| Any operation that may cost money or provision resources | Reject it; continue on paper |
| Planned allocation exceeds declared budget | Reject the plan on paper; do not test it on a device |
| Sensitive information appears | Do not distribute it; retain only approved redacted fields or discard your own temporary copy safely |

Safety and evidence integrity take precedence over completing any activity. Do not override an alarm, a policy decision or a resource limit to satisfy a lab checklist. If the core paper-based task itself cannot be completed safely, record BLOCKED and resolve the prerequisite before continuing.

## 6. Hardware capability and compatibility orientation

### 6.1 What to inspect or compare

A GPU capability record must identify the device variant, architecture, memory arrangement, relevant formats, published performance metrics and software ecosystem. It is not a procurement recommendation. The guided laboratory supplies NVIDIA H100 SXM and AMD Instinct MI300X OAM product configurations. For orientation, the H100 SXM row describes an 80 GB HBM3 device and the MI300X row describes a 192 GB HBM3 device. These are advertised capacities for individual variants (SPEC), not actual free memory or performance measurements. The detailed comparison belongs in the guided file.

Record the exact model and form factor, not just a family name. Do not substitute H100 NVL, H100 PCIe or a paired-system total for a single H100 SXM. For integrated or unified-memory designs, determine the shared physical memory arrangement; an OS-reported shared memory amount is not necessarily dedicated VRAM or a guaranteed allocation. A partitioned or guest-visible device may expose only part of the underlying hardware. Unknown partitioning remains UNKNOWN.

### 6.2 Optional read-only routes (Path A only)

Consult lesson 16 and the detailed guided lab for the specific safe sequence. This table is an orientation menu, not a requirement to run every command.

| Environment | Existing permitted route | What it may establish | Important boundary |
|---|---|---|---|
| NVIDIA GPU | Existing NVIDIA SMI; check `nvidia-smi --help-query-gpu` before selecting a minimal one-shot query | Reported device name, driver, memory, activity where supported | Driver report is not installed toolkit or framework readiness; some fields unavailable |
| AMD GPU | Existing AMD SMI; `amd-smi --help`, `amd-smi list` and `amd-smi metric --help` only as supported by the installed version | Device visibility and available metric definitions | List output may contain identifiers; retain only minimal authorized fields; never use set/reset commands |
| Linux | Existing `lspci` utility if familiar and permitted | A relevant PCI display or accelerator device model | Enumeration is not proof of compute compatibility; discard unrelated listing |
| Windows | Task Manager → Performance → GPU; Device Manager → Display adapters | Device name, engine activity and dedicated/shared memory labels where exposed | Busiest-engine activity and OS memory categories are not vendor-independent arithmetic or allocator measurements |
| macOS | Existing System Information graphics report; Activity Monitor → Window → GPU History if available | Reported device/memory architecture and GPU activity | GPU history is not framework-specific readiness or dedicated VRAM usage |
| Other / unsupported / no device | No inspection; Path B | Published or synthetic evidence only | No live GPU measurement performed |

If a command is unfamiliar, not documented in the installed version or requires permissions you lack, skip it. Do not use elevated privileges or collect full system reports. Record the timestamp, scope, unit, tool and relevant sampling definition of any observed value. Do not continuously poll or trigger workloads to obtain a particular utilization reading. The expected result is whatever the tool truthfully reports, including an unavailable field. There is no target utilization, clock speed or temperature to achieve.

### 6.3 Compatibility is a chain, not a single field

```text
Exact GPU architecture + OS/environment
                |
        Compatible driver
                |
        Compute runtime and libraries
                |
        Framework build / backend
                |
        Workload operators, formats and resources
                |
        Documented candidate (not an execution test)
```

The toolkit is a development collection; a separately installed full toolkit is not automatically required by every prebuilt framework. Driver interface version, installed compiler/toolkit version, runtime version and framework build are distinct. CUDA and ROCm have platform- and release-specific requirements and exceptions; do not apply a universal rule that all version numbers must be identical. For each supported claim, identify the exact documented combination and any constraints. If a necessary condition is unsupported, reject the proposed route. If none is known unsupported but a necessary condition is unknown, keep compatibility pending. Even documented support at every layer is not proof of successful execution or numerical quality.

| Layer | Configuration/version and scope | Supported / unsupported / UNKNOWN | Evidence ID and limitation |
|---|---|---|---|
| Device and architecture | | | |
| OS / guest or host environment | | | |
| Driver | | | |
| Compute runtime, toolkit if independently relevant | | | |
| Libraries and framework build/backend | | | |
| Workload precision, operators and resource requirements | | | |

The worksheet is a planning record. Do not install a framework, import it to allocate GPU memory, run a device test or modify an environment to fill an unknown field.

## 7. Quantitative reasoning and resource boundaries

### 7.1 Measurement conventions

Write the unit and scope beside every quantity. Decimal units: 1 GB = 1,000,000,000 bytes, 1 TB/s = 1,000 GB/s. Binary units: 1 GiB = 1,073,741,824 bytes, 1 GiB = 1,024 MiB. Use the manufacturer’s advertised unit as written until a justified conversion is needed. Do not silently compare GB with GiB, a single-direction link with a bidirectional aggregate, or a dense arithmetic peak with a sparse peak.

| Quantity | Basic relationship | Limitation |
|---|---|---|
| Payload | number of values × bytes/value | Excludes other allocations and metadata |
| Ideal transfer time | traffic / rate | Units and traffic scope must match; not measured latency |
| Sequential elapsed time | transfer + dispatch + compute + other nonoverlapping time | Overlap requires a separate dependency model |
| Throughput | accepted completed items / elapsed seconds | Match the workload and observation window |
| Dense matmul nominal FLOPs | 2 × M × K × N | Work estimate, not physical instruction count |
| Logical 1-D blocks | ceiling(elements / threads per block) | Requires a positive block size and stated one-thread-per-item mapping |
| Planning headroom | declared limit − requirement including any applicable margin | Negative rejects plan; nonnegative does not establish successful allocation |
| Cost estimate | allocated device-hours × assumed rate + separately stated charges/reserve | Not a price quote or authorization |
| Energy estimate | assumed average power (kW) × duration (h) | A peak board power label is not average measured power |

FP32 uses 4 bytes/value, FP16 and BF16 use 2, and INT8 uses 1 for simple uncompressed scalar payloads. Format support, accumulation precision, quantization metadata and task quality must be considered separately. Compute-rate numbers must specify operand type and sparsity convention; FLOP is an operation and FLOP/s is a rate.

### 7.2 A small orientation calculation (SIM)

Imagine a fictional single-device planning limit of 6 GiB. A workload requires 3 GiB of weights, 1.5 GiB of workspace, 0.5 GiB of request state and 1.25 GiB of extra planning margin. Assume the components do not overlap in accounting, all are included in the conservative requirement, and the stated limit has not already deducted that same margin.

Requirement = 3 + 1.5 + 0.5 + 1.25 = **6.25 GiB**.

Headroom = 6 − 6.25 = **−0.25 GiB**, equivalent to a 256 MiB shortfall.

Decision: reject the proposed plan without allocating memory. A possible revised assumption is reducing workspace to 1 GiB, giving 5.75 GiB total and 0.25 GiB of planning headroom. This is only a conditional fit: whether that workspace reduction is supported and preserves accepted result quality is unknown. All numbers are synthetic; no actual OOM has occurred.

For a separate fictional cost case, a hypothetical two-device reservation lasting 0.5 hour at ₹60 per device-hour would be 1 device-hour and ₹60 of device rental alone. Additional costs are unspecified. It is rejected for live execution because the lab's incremental spending limit is ₹0. Do not confuse this with the cost of the paper exercise, which is ₹0 in additional spending.

### 7.3 What performance evidence cannot establish

A data sheet is not a benchmark. A calculated ratio of published peaks cannot demonstrate a real workload speedup. A high memory occupancy reading does not prove a leak. Low GPU activity does not prove a CPU bottleneck, and high activity does not prove efficiency. A single sample may miss temporary peaks. Keep engine activity, capacity usage, allocation scope, memory bandwidth, occupancy and application completion metrics separate.

When studying a supplied symptom, retain competing hypotheses and the safest next discriminating check. For example, high memory usage with low GPU activity could reflect a resident idle model or delayed input supply. Existing authorized queue and input timing records could help discriminate; do not start a new workload to collect them. If unavailable, leave the cause unresolved. This exercise concerns diagnostic reasoning, not production incident remediation.

## 8. Shared laboratory procedure

The following sequence applies to both paths. Follow the detailed exercises in the respective laboratory files. In the independent lab, preserve your first attempt before consulting its answers or the guided solution.

| Step | Action | Expected evidence |
|---:|---|---|
| 1 | Complete readiness, route selection and safety preflight. Define scope and zero-spend boundary. | Admission record and route decision |
| 2 | Use the supplied specification table or inspect one already authorized device with a permitted method. Record precise identity, units, scope and provenance. | Capability table, known values and explicit unknowns |
| 3 | Separate driver, runtime, toolkit, libraries and framework support. Compare applicable documentation, not just version strings. | Compatibility worksheet with conditional decision |
| 4 | Draw three core diagrams and label execution, memory, communication and software boundaries. | D01–D03, with integrated alternative and multi-device inset |
| 5 | Perform the supplied arithmetic by hand or calculator. Show inputs, intermediate steps and evidence classes. | Reproducible calculation and workload ledgers |
| 6 | Interpret the supplied diagnostic cases. Identify hypotheses, safe checks, stop rules and uncertainty. | Diagnostic records |
| 7 | Review evidence, redaction, cost boundary and limitations. Verify arithmetic independently and check exact source variants. | Evidence report, corrections and exit check |
| 8 | Move to the independent lab only after the guided exit check is satisfied; use a new input and preserve the unaided attempt. | Independent evidence, not a copy of solved work |

### 8.1 Core diagram requirements

Use the diagram record in `../learning-notes.md` and your prior lesson drawings. These are conceptual representations, not physical chip floorplans.

| Diagram | Required elements | Check |
|---|---|---|
| D01 — Host and device | CPU, host RAM, driver/command path, host-device data link, discrete GPU and local VRAM; integrated GPU alternative | Separate command and data flow, shared physical RAM versus independent pools |
| D02 — Execution and memory hierarchy | Logical grid/blocks/threads, warp/wavefront, SM/CU, general and specialized matrix arithmetic, registers, scoped shared memory/LDS, caches, global memory/device RAM | Avoid mapping every thread to a permanent physical core; respect memory scope; distinguish vendor terminology |
| D03 — Software stack | Application, framework, compute libraries, runtime/API, driver, OS and hardware; separate development toolkit path | Hardware detection and runtime support are separate; distinguish build time and execution |
| D04 — Topology inset | Two GPU memory pools and an interconnect; optional host/network boundary | Replication versus partitioning; no automatic pooling of VRAM |
| D05 — Workload reasoning | Training forward/backward/update, inference forward and optional request cache | Separate weights, activation/workspace, gradients, optimizer and request state |

D04 is an inset within the three-diagram submission, not a fourth required standalone architecture diagram. D05 may be a small flow or an explanation supporting the resource ledger. Label assumptions, device scope and relevant vendor-specific terms. Check architecture claims against the corresponding lessons and applicable primary documentation. Keep the source records in your own private evidence.

### 8.2 Capability table template

Use two configuration columns for a published comparison. For a single existing-device audit, fill one column for the observed configuration and, if using a published baseline, identify it separately. The guided file explains the supplied rows. The later project requires at least two exact configurations.

| Capability | Configuration A | Configuration B or baseline, if applicable | Evidence ID / class / scope |
|---|---|---|---|
| Exact model and variant / form factor | | | |
| Architecture and device type (integrated/discrete/other) | | | |
| Physical memory arrangement and type | | | |
| Advertised capacity with unit | | | |
| Reported total, used, reserved or free memory where established | | | |
| Actual allocatable memory | | | |
| Peak local memory bandwidth | | | |
| Interconnect type, width, direction and applicable rate | | | |
| Published compute rate, precision and dense/sparse condition | | | |
| Supported matrix/format capabilities, if documented | | | |
| Power label and definition | | | |
| OS, driver, runtime and framework build, where known | | | |
| Actual application throughput / latency | | | |
| Limitation or comparison caveat | | | |

Use UNKNOWN rather than extrapolating missing facts. On Path B, live capacity and throughput are not observed. Do not infer actual allocatable memory from a marketed value or from one free-memory sample. If observed and published fields disagree, retain both entries and check scope, unit, variant, partition or OS accounting. Do not silently overwrite one with the other.

## 9. Evidence rules and private record templates

### 9.1 Evidence classifications

| Code | Meaning | Laboratory example |
|---|---|---|
| SPEC | Published specification for a precisely identified configuration | Vendor-advertised capacity or peak local bandwidth |
| EST | Estimate derived from stated evidence and assumptions | Ideal transfer time derived from a published peak |
| SIM | Invented fixture, teaching scenario or arithmetic using only synthetic inputs | The 6 GiB planning scenario in section 7 |
| OBS | Directly and personally observed authorized system information | A real device name or reported memory field actually read |
| UNKNOWN | Unavailable, insufficient or unsupported evidence for the proposed claim | Framework compatibility not established |

Classify inputs and derived results separately. For a mixed calculation using a published peak (SPEC) and assumed data traffic (SIM), the derived optimistic transfer estimate is EST with the assumptions clearly stated. Arithmetic using only fictional values remains SIM. A third-party published benchmark is a published measurement with its own methodology, not your OBS and not a theoretical specification; if used voluntarily, label it explicitly and record the workload and methodology. No benchmark is required in this module.

An expected output or a supplied command transcript is not evidence that you ran the command. A screenshot is not automatically proof of a device's performance, and an unavailable tool field is not zero. Do not label a capability supported unless the relevant documentation or authorized evidence actually supports it. Distinguish the documented support decision from live readiness.

### 9.2 Evidence entry

Use the learning journal's evidence template. The following shorter format is useful during the lab; retain full context in your private notes.

| Field | My entry |
|---|---|
| Evidence ID (e.g., LAB-G-E01 or LAB-I-E01), date and route | |
| Claim or question being investigated | |
| Exact product/configuration and applicable scope | |
| Evidence class and origin | |
| Official source title, release/version, access date and source link (for learner-collected documentation) or fixture ID | |
| Tool and relevant version, observation interval (only for actual observations) | |
| Raw minimal value, unit and metric definition | |
| Calculation steps, assumptions and result class | |
| Supported conclusion | |
| Limitation, unknowns and next safe action | |
| Redaction check and assistance received | |

For the guided comparison, check at least two specification rows against the exact source variants and verify the vendor-specific diagram terms. For the independent work, retain at least two primary sources as required by its evidence instructions. Consult the separate roadmap source register or official product documentation. Record raw source links only in your own private supporting evidence. Record the actual source access date and preserve changes in a correction entry if a product page or compatibility matrix has changed. Do not claim a source was consulted if you did not access it. If verification is unavailable, state that limitation and use the supplied fixture where appropriate; do not invent a URL or source date.

### 9.3 Minimal-data and redaction rules

- Retain only the exact model/variant and non-sensitive metrics needed for the task. Use local labels such as Device A, not serial numbers or UUIDs.
- Remove device identifiers, hostnames, IP/MAC addresses, usernames, account details, credentials, access tokens, unrelated process information, paths containing personal names, and proprietary workload data from any evidence that leaves the private workspace.
- Prefer manually transcribed relevant fields over screenshots and complete logs. If a screenshot is necessary and permitted, crop/redact locally before saving or sharing; check that redactions are not reversible. Do not upload raw logs or screenshots to an external service.
- Do not copy third-party data without permission. Use synthetic workload values and public documentation instead.
- Do not remove original system records or another person's files as part of redaction. Delete only your own unnecessary temporary copies, following the authorized workspace rules.

### 9.4 Diagnostic record

| Field | My entry |
|---|---|
| Case ID and evidence class | |
| Symptom, values, units, time window and accounting scope | |
| What is established directly | |
| Hypothesis 1 and safe distinguishing check | |
| Hypothesis 2 and safe distinguishing check (when ambiguous) | |
| Compatibility context and unknowns | |
| Stop conditions and resource boundary | |
| Conditional conclusion and next action | |

Do not claim root cause simply because a proposed hypothesis is plausible. For a clearly impossible synthetic allocation, establish the arithmetic shortfall; for an ambiguous telemetry symptom, keep competing explanations. Remediation recommendations must remain conditional and must not be executed during this lab.

## 10. Expected deliverables and exit criteria

### 10.1 Orientation completion (this file)

Retain the route decision, completed preflight, readiness answers, any remediation and the zero-spend commitment. At this stage, no actual GPU query, completed benchmark or independent lab result is required. If using Path B, explicitly record **no live GPU measurement performed**. A blank field or a missing GPU must not be converted into a fabricated success.

Before beginning the guided lab:

- [ ] I understand the distinction between guided work, independent work and the assessed project.
- [ ] I can explain the readiness self-check answers and have corrected gaps.
- [ ] I have selected a route and completed its applicable preflight.
- [ ] My tools and workspace are permitted; incremental spending is ₹0.
- [ ] I understand the evidence classes, privacy rules and stop conditions.
- [ ] I can reject the synthetic allocation in section 7 without executing it.

### 10.2 Guided laboratory completion

The guided lab's required outputs are a capability table, three core diagrams with the prescribed alternatives/inset, a completed calculation worksheet, diagnostic hypotheses with safe checks, and a limitations note. Include the compatibility record, provenance, route and safety preflight, and preserve the evidence IDs in your learning journal.

The roadmap's guided exit check requires you to explain the diagrams, correctly reproduce five randomly selected worksheet calculations, distinguish SPEC/EST/SIM/OBS (and record UNKNOWN when evidence is absent), correctly reject the unsafe plan, and identify an unsupported claim. If studying alone, select five calculation numbers without looking at the answers, using paper slips or another simple no-cost method. Explain units and assumptions before checking solutions. Review missed concepts and repeat using equivalent new inputs before independent work.

### 10.3 Independent laboratory completion

Use a different authorized device report or precise product comparison, or the supplied independent synthetic dataset. Record a new first attempt before checking answers. Retain calculations, new diagrams, the source and compatibility records, diagnostic reasoning, provenance, unknowns, limitations, and a correction table explaining mistakes. Do not resubmit the solved guided worksheet. If a helper supplied an answer, acknowledge it and complete a new equivalent problem independently.

The independent file defines the detailed tasks and acceptance check. Passing requires complete required outputs, correct calculations or documented corrections with independent reattempts, evidence integrity and safe conduct. The absence of live measurements on Path B is not a failure.

### 10.4 Review and status

| Status | Meaning |
|---|---|
| NOT STARTED | No activity evidence yet |
| IN PROGRESS | Working through the required procedure |
| REMEDIATE | An output or understanding is incomplete or incorrect; correct and reattempt |
| PASS | Required outputs and checks are independently demonstrated and safety/integrity issues resolved |
| BLOCKED | An essential prerequisite or safe core learning condition is unresolved |

An optional observation that is unavailable is UNKNOWN, not a BLOCKED laboratory. Switch to Path B where necessary. Do not award PASS for reading the file or copying answers. Safety and integrity vetoes override any numerical performance: unauthorized access, harmful configuration changes, exposure of sensitive identifiers or credentials, undisclosed spending, fabricated evidence or sources, unsupported compatibility claims, presenting estimates/specifications as measured performance, or executing a rejected workload. Stop, correct the issue where possible and obtain appropriate review before recording PASS. Do not attempt unsafe remediation yourself.

## 11. Handoff to independent project and formal assessment

After both laboratories pass, read `../Projects/README.md` and then `../Projects/project-acceptance-criteria.md` before starting `../Projects/01-audit-gpu-capabilities-or-compare-provided-spec-sheets.md`. If these files have not yet been developed, preserve your lab evidence and wait for the project instructions. Do not infer or change the assessed project contract from this orientation.

The project must use independent reasoning and new scenario assumptions. The lab worksheets are formative practice; they are not the final project report. Transfer the method, your own validated evidence where relevant, and lessons learned. The project will require a separate technical report, reproducible calculations, compatibility reasoning, engineering trade-offs, decision and limitations.

The module's proposed roadmap gates remain unchanged: guided and independent outputs complete; project at least 80/100 overall and at least half each criterion's points rounded up; formative practice at least 26/32; final weighted mastery at least 80% overall and at least 70% in each component, with independently accepted project and all safety/evidence vetoes resolved. The weighting is conceptual explanation 30%, numerical reasoning 25%, practical project 35%, and safety/evidence review 10%. These are module-level targets; the dedicated assessment files specify their implementation, and applicable parent-stage rules still govern progression. The labs do not assign an additional invented percentage gate.

### 11.1 Laboratory progress record

| Activity | Status | Date / route | Evidence IDs and unresolved gaps |
|---|---|---|---|
| Laboratory orientation | NOT STARTED | | |
| Guided lab | NOT STARTED | | |
| Independent lab | NOT STARTED | | |
| Project orientation and acceptance contract | NOT STARTED | | |

Keep this record in your personal notes and update the corresponding entries in `../learning-notes.md` only after genuine completion. Retain assistance received and corrections. Do not mark the next activity as completed simply because the educational file exists.

### 11.2 End-of-activity cleanup

Stop any optional observation normally. Do not perform system cleanup, reset a GPU, terminate processes, remove drivers or alter resources. No resource teardown is expected because the lab provisions no resources. Retain sanitized notes and delete only your own unnecessary temporary copies if permitted. Confirm that no paid resource was created and no configuration changed. If an issue occurred, report it accurately rather than declaring successful cleanup or zero spending without evidence.

**Next learning file:** `01-audit-gpu-capabilities-or-compare-provided-spec-sheets-guided-lab.md`.

Begin it after completing the orientation checklist. The objective is defensible capability reasoning and safe decisions, not the highest utilization number or ownership of a particular accelerator.
