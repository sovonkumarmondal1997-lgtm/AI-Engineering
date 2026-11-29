# 11 — Reading System Specifications and Hardware Requirements

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**File:** `11-reading-system-specifications-and-hardware-requirements.md`  
**Version:** 1.0 | Beginner | Theory and safe practical investigation

**Previous:** [10 — Local, remote, client and server computers](10-local-remote-client-and-server-computers.md)  
**Next:** [Practice questions](practice-questions.md)  
**Working record:** [Learning notes — Lesson 11](learning-notes.md) | [Module guidance](README.md) | [Lab guidance](Labs/README.md) | [Project guidance](Projects/README.md)

## 1. Introduction, prerequisites and learning objectives

Imagine two computers advertised as having 16 GB memory and 512 GB storage. Both might look suitable for a software exercise, yet one may run an unsupported operating system, have a different processor architecture, or have almost no free space on its intended working volume. A second computer might have a smaller storage device but enough free space to satisfy the exercise. The larger advertised numbers do not automatically identify the suitable machine.

This lesson teaches you to answer a precise question: **Does the identified execution environment meet the stated requirements of a specified workload, given the evidence currently available?** You are not choosing a new computer, certifying a production platform or measuring the speed of an AI model. You are learning to make a transparent, reproducible first-stage compatibility judgment.

The approach connects the preceding lessons: system categories (04), board topology (05), resource roles (06), peripheral interfaces (07), OS facilities (08), abstraction layers (09) and execution location (10). The overview arithmetic readiness provides the ability to compare numbers and units. Your final output will be an inventory, a requirement matrix, an overall decision and a statement of its limitations.

### 1.1 Prerequisites and readiness

Before proceeding, explain without looking at the answers:

- Which resource holds active instructions and data, and which retains saved files?
- Why does a logical processor count not necessarily equal a physical core count?
- Why can a USB-C connector's shape fail to establish its functions?
- What does an OS provide to applications, and what might be different across OS versions?
- Where does the computation occur when a local application uses a remote AI API?
- Which evidence classes distinguish direct observations, documentation, inference, supplied examples and unknown information?
- Can you compare 12 and 8, subtract 15 from 20, and distinguish a quantity from its unit?

If an essential distinction is unclear, revisit the relevant lesson or the overview arithmetic refresher. No coding, hardware purchase, cloud account, model download, administrator access or system modification is needed.

### 1.2 Observable learning objectives

After studying and practicing independently, you should be able to:

1. Define specifications, requirements, minimum, recommended, compatibility and headroom.
2. Identify the actual workload and system boundary before evaluating specifications.
3. Accurately record at least eight system fields or justified unknowns, with labels, units and scope.
4. Distinguish installed, usable, used, available, total and free capacity without mixing their meanings.
5. Compare decimal and binary units using exact byte equivalents when the labels are established.
6. Construct a requirement matrix for two cases, handling failures, unknowns, optional fields and recommendations correctly.
7. Explain why satisfying listed minimum requirements does not establish actual performance or constitute hardware purchasing advice.

The mandatory completion rules are in Section 12. The supplemental examples develop these competencies; they do not change the roadmap's thresholds.

## 2. Specifications, requirements and the engineering decision

### 2.1 What is a system specification?

A specification describes a property of a device, component or execution environment. It may be an advertised configuration, a documented capability, a current system-reported value or a limit assigned to a virtual environment. These are not interchangeable sources of truth.

For instance, a manufacturer's statement that a laptop family supports up to 32 GiB of RAM describes a possible configuration. It does not establish whether your individual laptop contains 8, 16 or 32 GiB. A system information tool may report a particular installed capacity, but its visible values may be restricted to a virtual machine or an operating-system view. A report is useful when you understand the field it actually represents.

A specification is not necessarily a measured performance metric. A processor's nominal frequency and a storage device's capacity describe different properties; neither proves how long your program will take to execute.

### 2.2 What is a workload requirement?

A requirement describes a condition a specified workload needs to satisfy. Workloads include opening a small local document, running a data-processing exercise, accessing a remote service or executing a local model. Requirements may be about software compatibility, resource capacity, connectivity, device support, permissions or expected behavior.

A real requirement must be interpreted in context: product and version, target operating environment, installation or runtime stage, input size and any relevant optional features. An application may need more storage to install than to hold its executable; a workload may have additional working-space requirements. A version supported by one release is not necessarily supported by a different release.

| Concept | Question answered | Example (supplied) | What it does not establish |
|---|---|---|---|
| Specification | What property does the system have? | 12 GiB installed RAM | Workload fit by itself |
| Requirement | What does the workload need? | At least 8 GiB installed RAM | Actual available RAM |
| Minimum | What mandatory threshold must be met? | 10 GB free storage | Comfortable performance |
| Recommended | What target is suggested? | 20 GB free storage | Universal adequacy |
| Capability | What operation is supported? | Compatible processor architecture | Actual successful execution |
| Usage | What is being consumed now? | 5 GiB reported used RAM | Installed capacity by itself |
| Headroom | What margin exists relative to a stated threshold? | 5 GB above minimum free space | Future resource sufficiency |
| Acceptance | What decision follows from agreed evidence and conditions? | Listed minimum meets | Production readiness |

### 2.3 Why context precedes comparison

A laptop running an editor, a guest operating system running a local exercise, and a browser calling a hosted inference service are three different execution contexts. A remote GPU specification does not describe the laptop. A host's RAM is not automatically the RAM allocated to its guest. A workstation may have several disks, but the exercise may write to only one volume. The word “computer” is not sufficiently precise when you are deciding whether a workload fits.

```text
Defined workload and version
         |
         v
Required execution environment (local / guest / remote)
         |
         +--> Requirements: mandatory / recommended / optional
         |
         +--> Evidence: actual configuration, metrics, documentation
                         |
                         v
              Match field, scope, unit, time
                         |
                         v
               Per-field requirement verdicts
                         |
                         v
               Overall minimum + recommendation verdict
                         |
                         v
               Limitations and next evidence needed
```

This workflow is conceptual. It compares evidence; it does not cause a program to execute or guarantee a successful deployment.

### 2.4 Minimum versus recommended versus optional

A minimum is a mandatory threshold in a stated contract. An “at least” requirement is inclusive: exactly the stated minimum meets it, provided the measurement and scope are correct. A recommendation is assessed separately. Falling below a recommended capacity is not automatically a minimum failure. An optional capability is not a mandatory requirement unless the selected feature or workload explicitly makes it one.

For example, an exercise might not require a GPU at all. A GPU can still exist and be listed in the system inventory, but its unknown model does not prevent the hypothetical exercise from meeting its GPU requirement (there is none). Conversely, if a later workload explicitly requires a particular GPU execution capability, merely knowing that the device has graphics output does not meet the requirement.

These distinctions matter in enterprise engineering. If mandatory conditions are not met, documenting a recommendation as met cannot compensate. If evidence is incomplete, the correct conclusion is limited, not an optimistic guess. A minimum is also not a promise of responsiveness, reliability or successful execution of every input.

## 3. Read the properties of the actual environment

### 3.1 Identity, system type and scope

Start with the exact model, where available, and the OS name and version. Record the model identifier rather than the machine's personal name, serial number or asset tag. A model family may have multiple hardware configurations. For a self-built machine or a guest, a precise commercial model may not apply; explain that context and record the visible model information or a justified unknown.

A system may be a desktop, laptop, server, mobile or embedded device. The type helps you understand constraints but does not establish capability. A laptop can host a local service. A desktop may have more RAM than a particular server. Your current OS can run in a guest, while the hardware resides on another host. Identify the boundary relevant to the exercise rather than combining specifications from multiple contexts.

### 3.2 Operating system and software compatibility

Record the OS family, version and, where required, edition or build. A requirement naming an OS family alone may be less precise than one naming supported releases. When the requirement is version-specific, an OS name without the required version evidence may leave compatibility unknown.

Software relies on OS interfaces and execution facilities from lesson 08. An application may use features absent from older releases or depend on compatible runtimes and libraries. The processor may be physically capable while the executable, OS or library is incompatible. Compatibility is therefore a relationship between the selected software and its execution environment, not a single permanent property of a computer.

In this lesson, “supported OS” and “compatible CPU architecture” are explicitly supplied predicates in the hypothetical cases. They are not a list of real supported systems. For your actual device, record the actual OS/version and architecture; if no support policy has been supplied, the corresponding compatibility decision stays unknown unless a clearly labeled teaching assumption or supplied fixture defines it. Do not silently assume Windows, macOS or Linux is supported simply because it is installed.

### 3.3 CPU identity and architecture

The CPU executes instructions. Its architecture describes the instruction-level conventions relevant to compatible machine code. Common architecture labels include x86-64 (also called AMD64 in many software contexts) and Arm64 (often called AArch64). An OS system-type label may describe the running software, the processor, or both. “64-bit” by itself does not distinguish x86-64 from Arm64.

Record the CPU model, reported architecture, physical core count and logical processor count if shown. A logical processor is a processing context visible to the OS; it does not necessarily correspond one-to-one with physical cores. Virtual CPUs in a guest describe allocated or visible execution resources, not exclusive physical cores. A higher clock frequency or more cores does not imply a proportionally faster workload, because instruction efficiency, workload structure, memory behavior, thermal limits and concurrent work matter.

Example: a supplied exercise supports only a particular executable architecture. A computer with sufficient RAM but an unknown architecture has an unresolved compatibility check. An officially supported translation mechanism may change the decision for a real product, but do not assume translation is available, supported or sufficiently fast. No translation setup is required here.

### 3.4 GPU and accelerator information

Record the GPU model, integrated/discrete/unknown classification and memory type only when evidence supports it. A system may expose multiple graphics devices or virtual adapters. The presence of a GPU is distinct from its support for a specified computation. Drivers, runtime compatibility, operations supported by software and memory availability may affect suitability.

An integrated GPU often shares system RAM; a discrete GPU often has dedicated device memory. These are tendencies, not universal definitions of memory placement. Do not add a reported shared GPU memory allowance to installed system RAM. Do not use total graphics memory or an advertised device family limit as evidence of dedicated VRAM. Detailed model-memory estimation and accelerator compatibility testing are deferred.

### 3.5 Storage, network and peripheral properties

Storage retains files and programs. Its type (SSD, HDD or another supported storage resource), capacity, free space, and the volume or filesystem to which the figures refer are separate fields. A volume is a logical storage area presented to the OS. A single physical drive may contain multiple volumes. Some volumes may share underlying space; summing them without understanding the layout can double-count capacity.

A network adapter supports communication. Record wired/wireless/virtual type and current connection status without collecting IP addresses, MAC addresses, network names or other identifiers. A connected adapter does not establish reachability of a particular remote service, usable throughput, latency, authentication or permission. A link rate is not the actual rate at which application data arrives.

A peripheral specification may describe its role, interface and supported features. Lesson 07 established that connectors alone do not prove capability. If the workload requires a particular display or sensor, check the required feature, not simply the physical connector. The hypothetical exercise here has no mandatory peripheral or network requirement stated; their inventory values are still useful context.

| Inventory field | Record when available | Do not substitute |
|---|---|---|
| Model and system type | Exact model/configuration if known, system category | Serial number, marketing family maximum |
| Environment scope | Physical system or guest-visible/remote context | Host capacity for guest allocation |
| OS | Name, version, edition/build if relevant | Desktop appearance |
| CPU | Model, architecture as reported | Clock frequency as actual speed |
| CPU counts | Physical cores and logical processors separately | One count for the other |
| RAM | Installed and usable/visible values, labels and units | Current used RAM for installed RAM |
| Current RAM metric | Used/available as reported, time and scope | Free disk space |
| Storage | Total and free on relevant volume, labels and units | Total for free, other volume's free space |
| Storage type | SSD/HDD/other if supported by evidence | Capacity as a device-type indicator |
| GPU | Model, type and memory details if evidenced | Shared memory as extra physical RAM |
| Network | Adapter type/status | Link rate as internet performance |
| Board/peripherals | Documented topology and roles where relevant | Visual guesses about unknown capability |

Do not turn unavailable fields into invented measurements. Unknown is a valid record when justified.

## 4. Capacity, usage and measurement semantics

### 4.1 Installed, usable and available memory

Installed RAM describes physical installed memory when the field actually reports that property. An allocated guest memory value describes a guest resource assignment, not a physical inventory of the host. Usable or visible RAM may be less than installed/assigned capacity because of hardware reservations, firmware/OS accounting or environment limits. Current usage and availability can change as applications run. Different tools define these fields differently.

```text
Supplied conceptual example (not an actual tool reading)
Installed physical RAM: 16 GiB
+---------------------------------------------------+
| OS-visible usable memory: 15 GiB            | 1  |
+---------------------------------------------------+
                                               reserved
Within that 15 GiB at a particular instant:
+--------------------------+------------------------+
| active / other usage     | free or reclaimable    |
+--------------------------+------------------------+
```

The illustration is a simplified explanation, not an exact memory-accounting equation for every OS. The same system can report cached, compressed, shared, reserved and available memory under different definitions. Some operating systems count reclaimable cache in availability estimates. An available value therefore need not equal the displayed free value. Swap or paging storage does not add installed RAM.

| Metric | Meaning | Time behavior | Suitable comparison |
|---|---|---|---|
| Installed RAM | Reported physical memory capacity | Usually stable until configuration changes | Installed-RAM minimum |
| Allocated guest RAM | Memory assigned to a guest environment | Can change with allocation policy | Guest allocation requirement if explicitly allowed |
| Usable/visible RAM | Capacity accessible in the reported context | Usually stable within that context | Requirement for usable memory |
| Used RAM | Consumption under the tool's definition | Changes with activity | Current usage question |
| Available RAM | Estimate or reported quantity usable for new work | Changes with activity | Requirement explicitly about availability |
| Free RAM | Unused memory under the tool's definition | Changes with activity | Requirement explicitly about free memory |

Example: installed RAM is 12 GiB, OS-visible RAM is 11 GiB, and available RAM is 3 GiB at the time of observation. The installed threshold of 8 GiB is met. A separate requirement for 6 GiB available now is not met at that instant. Neither comparison should overwrite the other. The example provides supplied values rather than measurements on your system.

### 4.2 Storage total, used, free and available

A 512 GB advertised drive capacity does not mean 512 GB free space is available for an exercise. OS files, installed applications, user files, filesystem structures, reserved resources and other partitions may consume or limit the available space. A tool may report a filesystem or volume instead of the entire device. Some storage reports distinguish free from available to the current user, and may include reclaimable or purgeable capacity according to OS definitions. Preserve those labels; establish whether the value is suitable for the requirement before comparing.

```text
One hypothetical target volume, simplified accounting
Total: 100 GB
+-------------------------------------------+
| Used: 85 GB                 | Free: 15 GB |
+-------------------------------------------+
Minimum requirement: 10 GB free
Recommended target: 20 GB free
```

The example meets the free-space minimum by 5 GB but is 5 GB below recommended. It says nothing about write speed, durability, future growth, permissions or whether the program can create a file. Another volume might have 300 GB free, but unless the workload is allowed and configured to use it, that capacity is not a substitute for the target volume.

### 4.3 Capacity, utilization, throughput and latency

Capacity answers how much a resource can hold or provide. Utilization is the extent to which a resource is used over a stated interval or under a specified measurement definition. Throughput describes completed work or transferred information per unit time. Latency describes the delay associated with an operation. These are separate dimensions.

A 1 TB disk does not establish the time to load a dataset. A CPU utilization of 90% during an ordinary task does not establish its cause or whether another task would benefit from a faster processor. Network throughput depends on endpoints, network conditions, protocol overhead and application behavior; link rate is only one relevant property. A system can meet capacity requirements and still respond slowly.

Do not create stress to investigate this lesson. Read the built-in views during ordinary work; report the visible values and timestamps without diagnosing a bottleneck from one snapshot. Benchmarking, performance profiling and production sizing belong to later study.

### 4.4 Stable facts and changing observations

A model identifier and installed RAM are normally stable until a configuration change; free storage, current memory usage and connection status can change in seconds. Two observations from different times need not agree. Comparing an advertised capability with a current metric is also not a contradiction: they answer different questions.

When a stable field disagrees between two views, record both values, units, time and scope. Investigate whether the difference is caused by rounding, guest visibility, installed versus usable capacity, or the tool's label. Treat each possible explanation as a hypothesis until confirmed. Do not average incompatible measurements to produce a single convenient number.

## 5. Units and comparison mathematics

### 5.1 Decimal and binary measurement units

A byte is a unit of information equal to eight bits. For storage and memory comparisons, the unit label identifies the multiplier. Decimal and binary multipliers are not interchangeable. You do not need binary arithmetic or number-system conversion for this lesson; simply use the byte equivalences below.

| Unit | Meaning | Exact bytes |
|---|---|---:|
| MB | Megabyte (decimal) | 1,000,000 |
| MiB | Mebibyte (binary) | 1,048,576 |
| GB | Gigabyte (decimal) | 1,000,000,000 |
| GiB | Gibibyte (binary) | 1,073,741,824 |
| TB | Terabyte (decimal) | 1,000,000,000,000 |
| TiB | Tebibyte (binary) | 1,099,511,627,776 |

GB = 10^9 bytes; GiB = 2^30 bytes. By the defined multipliers, 1 GiB = 1.073741824 GB. The same number of bytes can have different numerical representations in GB and GiB without any loss of physical capacity.

### 5.2 How to normalize units

If both measurements are already in the same unambiguous unit, compare directly. If they use different unambiguous units, multiply each by its exact bytes-per-unit factor, compare the resulting byte counts and retain the original labels in your record. Alternatively, convert both to the same defined unit without prematurely rounding. For a threshold decision, use exact quantities when available.

```text
Original value and label --> Confirm unit meaning and field scope
                                     |
                       +-------------+-------------+
                       |                           |
                 Clearly defined             Ambiguous label
                       |                           |
                Convert if needed          Seek documentation or
                       |                   exact byte count; U if
                 Compare like units        unresolved
```

Example A: 8 GiB equals 8,589,934,592 bytes (8.589934592 GB). A supplied system with exactly 8 GB (8,000,000,000 bytes) of installed RAM does not meet a strict 8 GiB installed-RAM threshold. Do not make the same conclusion about an ambiguous display that says “8 GB” without knowing its interpretation.

Example B: a target volume has exactly 10 GiB free. This is 10,737,418,240 bytes, which meets a 10 GB free-space threshold. The reverse comparison is different: 10 GB is less than 10 GiB.

Example C: a storage device with exactly 500 GB capacity has approximately 465.66 GiB of capacity before accounting for other factors. This conversion is only a different unit expression. It does not explain every difference between an advertised capacity and a formatted volume or its free space.

Example D: a tool displays 9.31 GiB free, rounded to two decimal places. A decimal threshold of 10 GB is approximately 9.313225746 GiB. Because the displayed reading may represent an underlying quantity on either side of the threshold, do not decide solely by the rounded display. Obtain the exact byte count or a documented sufficiently precise value if available; otherwise record unknown.

### 5.3 Ambiguous interface labels and safe comparison

Some software displays a decimal-looking suffix even when its calculation uses binary quantities. A screen label is evidence of what the screen reports, not necessarily the underlying unit convention. Keep the exact displayed label, raw value and tool name. Consult the tool documentation or an exact byte count if the distinction changes the decision. If the meaning cannot be established, use `unknown` for that comparison. Never silently relabel GB as GiB.

| Situation | Correct action | Incorrect action |
|---|---|---|
| 12 GiB installed versus 8 GiB required | Direct comparison; meets | Convert unnecessarily and round |
| Exactly 8 GB versus 8 GiB required | Compare bytes; fails | Treat equal numeral as equal quantity |
| Ambiguous 8 GB label near threshold | Preserve label, investigate, unknown if unresolved | Assume binary units |
| 15 GB total versus 10 GB free required | Obtain free value or mark unknown | Treat total as free |
| 15 GB free on a different volume | Check workload target or mark unknown | Add unrelated volume capacity |
| Available RAM reported instead of installed RAM | Find installed/allocated evidence as appropriate | Compare different metrics |

### 5.4 Margin and headroom

For like-unit, like-scope quantities, the margin relative to a threshold is the measured value minus the threshold. A positive margin means the recorded quantity exceeds that threshold. A negative margin means it is below. Zero means it is equal for an inclusive minimum. Margin is useful for communicating an immediate numerical comparison, not a prediction of performance or future usage.

For the supplied 12 GiB installed-RAM and 15 GB free-storage machine:

- Installed-RAM margin above minimum: 12 − 8 = 4 GiB.
- Installed-RAM margin relative to recommended: 12 − 16 = −4 GiB.
- Free-storage margin above minimum: 15 − 10 = 5 GB.
- Free-storage margin relative to recommended: 15 − 20 = −5 GB.

Never add these margins into a combined score. RAM and storage have different functional meanings, and satisfying one cannot offset failure in another.

## 6. Compatibility decisions and requirement matrices

### 6.1 Compare fields, not impressions

A requirement matrix is a structured set of checks. Each row should correspond to a defined condition. Record the requirement, its priority, actual or supplied evidence, units, scope, verdict and limitations. For recommended conditions, keep separate verdicts rather than overwriting the minimum decision. For a combined OS-and-architecture statement, separate subchecks in your own matrix if one is unknown.

Use the following controlled terms:

| Verdict | Meaning | Example |
|---|---|---|
| `meets` | Relevant evidence establishes the stated condition | 12 GiB installed versus 8 GiB minimum |
| `does not meet` | Relevant evidence establishes failure of the stated condition | 4 GiB installed versus 8 GiB minimum |
| `unknown` | Relevant evidence or requirement definition is insufficient | CPU architecture not provided |
| `not applicable` | The stated check is not required in this workload | GPU when no GPU required |

These are compatibility row verdicts, not evidence classes or mastery scores. A row can have an evidence class S and a verdict `meets` when a supplied scenario satisfies a teaching requirement. This means the *case* meets the requirement, not that your hardware has been inspected.

### 6.2 Aggregate mandatory checks

When all applicable mandatory conditions are conjunctive (all must hold), evaluate the minimum as follows:

```text
Evaluate all applicable mandatory rows
             |
             v
Any known mandatory failure? -- yes --> does not meet
             |
             no
             v
Any mandatory unknown? ------ yes --> unknown
             |
             no
             v
All applicable mandatory rows meet --> meets listed minimum

Optional/not-applicable rows do not change the mandatory result.
Assess recommended capacity separately.
```

An OR condition in a real product requirement (for example, one of two supported architectures) must be evaluated according to its actual wording. This lesson's teaching requirements are all mandatory together except the GPU, which is not required. A table with no identified mandatory requirements does not establish compatibility: first obtain an actual requirement contract.

A known failure dominates unknowns: if RAM is below minimum and CPU architecture is unknown, the overall minimum is not met. Still retain the unknown because fixing RAM would not resolve it. When no failures exist but a mandatory field is unknown, you cannot conclude a pass. When all applicable minimum checks meet, state the limited conclusion: **meets listed minimum requirements for this specified case**.

### 6.3 Recommended target and acceptance boundaries

Recommendations are useful guidance about a particular workload and assumptions. Report whether each recommendation is met, below target or unknown. If mandatory conditions fail, even a met recommendation for one resource does not establish overall readiness. Similarly, meeting all recommended capacities does not establish supported OS or architecture.

Acceptance in later engineering may require additional functional tests, correctness, security controls, performance targets and failure recovery. A requirement matrix is only one evidence artifact. For this lesson, no software installation or actual execution of the hypothetical workload is required. Do not translate a preliminary compatibility result into a purchase, upgrade, or production acceptance claim.

## 7. Original worked example — Case A

### 7.1 The hypothetical exercise contract

The following requirements are invented teaching requirements, not a real software product specification or hardware recommendation. The exercise is assumed to execute locally within the identified environment.

| Requirement | Minimum | Recommended | Priority |
|---|---|---|---|
| Operating system | Supported OS | No separate target specified | Mandatory |
| CPU architecture | Compatible CPU architecture | No separate target specified | Mandatory |
| Installed RAM | 8 GiB | 16 GiB | Mandatory minimum, separate recommendation |
| Free storage | 10 GB | 20 GB | Mandatory minimum, separate recommendation |
| GPU | Not required | No target specified | Not applicable |

The roadmap supplies a machine with a supported OS, compatible CPU, 12 GiB installed RAM and 15 GB free storage. For this case, those compatibility facts and units are explicitly supplied; you are not required to identify a real OS product or CPU model. GPU information is unknown. Treat the entire case as S (supplied).

### 7.2 Original requirement matrix

| Check | Hypothetical minimum | Observed in example | Status |
|---|---|---|---|
| OS and architecture | Supported / compatible | Verified for example | Meets |
| Installed RAM | 8 GiB | 12 GiB | Meets minimum |
| Free storage | 10 GB | 15 GB | Meets minimum |
| GPU | Not required | Unknown | Not applicable |
| Recommended capacity | 16 GiB / 20 GB | 12 GiB / 15 GB | Below recommended |

The phrase “Observed in example” is the original teaching table's column label; all its values are supplied, not live observations. Use the controlled verdicts in your own records. In particular, the recommended capacity row can be expanded into separate RAM and storage recommendation checks.

### 7.3 Reason through the decision

The operating-system and CPU architecture checks are both given as satisfied. The installed RAM is greater than or equal to the minimum in the same unit: 12 GiB ≥ 8 GiB. The target free space is also greater than or equal to the minimum: 15 GB ≥ 10 GB. The GPU is not required, so the unknown GPU specification does not prevent a minimum pass. Therefore the case meets the listed minimum requirements.

However, 12 GiB is below 16 GiB and 15 GB is below 20 GB. Both capacity recommendations are unmet. Current available memory, storage activity, CPU load and other running programs are unspecified. Consequently, actual execution performance remains unknown.

Two counterfactuals demonstrate why field semantics matter:

- If the required OS version were not known, and the case did not explicitly establish support, the overall minimum would be `unknown` unless another mandatory failure were known.
- If 15 GB were total capacity rather than free capacity, the free-space check would be `unknown` without additional free-space evidence (although a total below 10 GB would establish that 10 GB free on that same volume is impossible).

A correct engineering conclusion is: “Case A meets the listed minimum conditions, is below both recommended capacity targets and provides no actual performance evidence.” It is not: “Any computer with 12 GiB RAM can run AI workloads.”

## 8. Original second case and guided reasoning

### 8.1 Case B — A mandatory failure and an unknown

The second supplied machine has 4 GiB installed RAM, 25 GB free storage, a supported OS and unknown CPU architecture. The hypothetical contract is unchanged. Before reading the answer, fill the verdicts independently on paper.

| Requirement | Minimum | Case B evidence (S) | Minimum verdict | Recommendation verdict |
|---|---|---|---|---|
| OS | Supported | Supported | meets | not applicable |
| CPU architecture | Compatible | Unknown | unknown | not applicable |
| Installed RAM | 8 GiB | 4 GiB | does not meet | does not meet (16 GiB) |
| Free storage | 10 GB | 25 GB | meets | meets (20 GB) |
| GPU | Not required | Not specified | not applicable | not applicable |

Overall minimum: `does not meet`. The failing RAM condition alone is sufficient to establish this result even though CPU architecture remains unknown. The storage exceeds minimum by 15 GB and recommendation by 5 GB; these surpluses cannot compensate for insufficient installed RAM. The RAM shortfall is 4 GiB relative to minimum. No hardware purchase or actual upgrade is proposed.

Suppose someone provides new evidence that the architecture is compatible. The CPU row changes to `meets`, but the overall minimum still does not meet because installed RAM has not changed. Suppose instead the RAM evidence is corrected to 12 GiB, with CPU architecture still unknown. The overall verdict becomes `unknown` until architecture compatibility is established. This is the reason engineers retain every unresolved row rather than reporting only the first failure.

### 8.2 Case C — Preview of the project case

A supplied case used later in the project has 16 GiB installed RAM, 8 GB free storage, a compatible OS and unknown CPU architecture. The project contract explicitly permits installed or allocated RAM; Device C specifically reports installed RAM. Do not assume a guest's host capacity is available to it.

The RAM minimum and recommendation are met, the storage minimum and recommendation fail, the CPU architecture is unknown, and GPU is not required. Overall minimum: `does not meet`. In the project, explain this reasoning independently rather than copying the conclusion. The case does not describe the learner's machine.

### 8.3 Guided comparison practice before live inspection

For each of the following independent changes to Case A, predict the decision and then check the explanation. All unspecified fields retain Case A's supplied values; the changes are not cumulative.

| Change | Expected minimum decision | Why |
|---|---|---|
| Exactly 8 GiB installed and 10 GB free | meets | Inclusive minimum thresholds |
| Exactly 8 GB installed, decimal meaning established | does not meet | Less than 8 GiB |
| GPU model becomes unknown | meets | Not required |
| OS support becomes unknown | unknown | Mandatory predicate unverified |
| 15 GB refers to total, free space unknown | unknown | Free-space condition unverified |
| Compatible architecture is explicitly absent | does not meet | Mandatory compatibility failure |
| Free storage grows to 25 GB | meets | RAM recommendation still unmet |

Write one sentence distinguishing minimum decision, recommendation decision and performance in each case. If you find yourself assigning a pass because the numbers look large, repeat the row-by-row comparison.

## 9. Guided practical investigation — Read and compare your own specifications

### 9.1 Goal, environment and safety

Investigate one authorized computer or clearly identified execution environment using existing read-only system-information tools. Prepare for the guided lab in [Labs/README.md](Labs/README.md) by collecting a small inventory and building a compatibility matrix. This lesson-level exercise does not replace either lab or the final independent practical assessment.

Use one OS family, not all three. You need permission to view its system properties, a private local place for your notes, and ordinary built-in tools. A calculator or paper is sufficient for the unit comparisons. Do not install anything merely for this exercise, use paid services, run a benchmark, change OS settings, create resource pressure, stop processes, open the device, connect or disconnect cables, or enter firmware setup. Do not access another system without authorization. If access is denied, stop and record the limitation rather than elevating permissions.

Protect your privacy: do not copy full system reports or screenshots containing usernames, hostnames, personal paths, serial numbers, asset tags, product IDs, license keys, account details, hardware IDs, MAC or IP addresses, Wi-Fi names, unrelated apps or credentials. Transcribe the selected non-sensitive fields manually. If a view shows sensitive information, skip it or redact before sharing. For the local practice exercise, there is no need to publish or send any system information.

If no authorized system is available, use Case A, Case B and the supplied inventory in Section 10 as simulated data. Label it S and record `simulation complete; live inspection pending`. Do not claim that a simulated inventory proves independent live practical competency.

### 9.2 Evidence classes and recording rules

Use the evidence convention established in the module:

| Class | Meaning | Example |
|---|---|---|
| O | Directly observed in your authorized environment | A visible OS version field |
| D | Documented in authoritative material | Exact device manual supports a feature |
| I | Inferred from observations or documented mechanisms | A possible reason for differing memory totals |
| S | Supplied or simulated teaching data | Case B's 4 GiB installed RAM |
| U | Unknown or not established | Architecture not visible in permitted tools |

Record the displayed label and original unit exactly. Add an interpretation separately if necessary, and document the basis for converting a value. An O record confirms what you saw, not the correctness of every system-reported property or an inferred physical mechanism. D evidence for a family maximum does not establish installed capacity; D evidence for the exact configuration can support a property where the model and variant are verified. S does not become O because you transcribe it or calculate a result from it.

### 9.3 Step 1 — Define the comparison boundary

Choose the computer on which you would run the hypothetical local exercise. State whether the environment is a physical OS, VM, WSL guest or other authorized context. If using a guest, distinguish its visible and allocated resources from host-installed resources. The lesson contract specifically asks for installed RAM; use allocated RAM as an equivalent only when the requirement explicitly permits it, as in the project adaptation. Otherwise a guest-only report cannot by itself establish installed physical RAM.

Identify the intended working volume for the exercise without copying private paths. For example, write “authorized local practice volume” rather than the full path containing your username. Record the date and approximate local time. State the exact hypothetical requirements from Section 7 and whether a teaching support predicate has been provided. Do not assume that your OS and architecture are supported in the absence of a support definition.

Expected result: a short, unambiguous statement of scope. Verification: every measurement you subsequently use must belong to that environment or be explicitly labeled as evidence from another scope.

### 9.4 Step 2 — Use one read-only platform route

The following table is adapted from the module's guided inventory. Menu names vary by OS release, desktop environment, hardware and permissions. Use the installed OS help or exact device documentation where the path differs; do not change any setting to make the view appear.

| Field | Windows | macOS | Ubuntu desktop (other distributions differ) |
|---|---|---|---|
| Model, OS and CPU | Settings → System → About; optionally search Start for System Information (`msinfo32`) | Apple menu → System Settings → General → About; System Report if present | Settings → About; some versions use System → About |
| CPU/RAM/GPU | Task Manager → Performance; selected System Information fields | About or System Report for hardware; Activity Monitor for memory/CPU observations | About and System Monitor where present; hardware details only as shown |
| Storage | Settings → System → Storage or File Explorer → This PC, relevant volume | System Settings → General → Storage or Finder volume information | Files volume properties, System Monitor or Disks information view |
| Network | Settings → Network & internet; view only | System Settings → Network or Wi-Fi; type/status only | Settings → Network or Wi-Fi; type/status only |

Windows: use About for processor and installed RAM, and the Windows specifications section for OS version. The system type may distinguish OS bitness and processor architecture; transcribe exactly, rather than converting “64-bit” into an x86-64 claim. In Task Manager, select CPU or Memory under Performance when available. Record the displayed labels for cores, logical processors, memory total and current usage, not unrelated processes. For storage, identify the target volume and its free-space value; do not use storage-cleanup actions, change settings or run a drive optimization. If you open System Information, read only the necessary fields and do not export a report. Restricted information may be incomplete; note U if needed.

macOS: About can show the model and chip or processor, memory and OS version. System Report can provide additional hardware details. Some systems use an integrated memory architecture; record the displayed memory value without treating GPU-accessible memory as an extra installed allocation. Activity Monitor's Memory view can show physical memory, memory used, cached files and other metrics. Preserve the reported labels and do not force these into another OS's definitions. In Storage or Finder, identify the target volume and note if the displayed metric is “available” rather than strictly free. Do not delete files, change iCloud settings or manage storage to satisfy the fictional target.

Ubuntu: use About for the displayed hardware model, processor, memory and OS information. System Monitor, if present, can show resource and filesystem information. Files or Disks can show a volume's properties; only inspect existing information, never format, mount an unfamiliar device or change partitions. If the necessary field is not displayed, record U. Other Linux desktops may have different paths.

Optional Linux terminal route, only if already comfortable opening a terminal and the tools are installed: `uname -m` reports the running kernel's machine architecture; `lscpu` displays CPU architecture and other CPU information; `free -h` displays memory statistics with human-readable units, including available when reported; `df -h .` displays filesystem space information for the current directory. Use the last command only from the authorized practice folder and record only the relevant numeric fields, not personal mount paths. The output may be guest-visible and rounded; check local help/man pages before interpreting. `free` total is OS-visible memory, not automatically physically installed RAM. `df` available is not necessarily a raw physical drive free-space metric. No `sudo`, installation, remote commands, export or scripting is required. The graphical route is sufficient.

Expected result: some fields become available; others may remain unknown. Verify that the view belongs to the intended device and that you can explain each recorded label. If an optional command is missing, use the graphical route or record U.

### 9.5 Step 3 — Build the inventory

Complete the following worksheet in your existing learning notes or authorized practice record. The blank fields are intentional. They are not prefilled with assumed hardware specifications. Eight accurately recorded fields or justified unknowns is the original lesson mastery threshold; collect all relevant fields you can without exceeding safe access. The guided lab and project later require their own more comprehensive inventory.

| Field | Exact value/label and unit | Class | Tool, date and scope | Interpretation or limitation |
|---|---|---|---|---|
| Exact system model/type | | | | |
| Environment scope | | | | |
| OS and version | | | | |
| CPU model/architecture | | | | |
| Physical/logical count if displayed | | | | |
| Installed/usable/allocated RAM (label separately) | | | | |
| Current memory metric and time | | | | |
| Target volume total/free or available (label separately) | | | | |
| Storage type if evidenced | | | | |
| GPU model/type/memory if evidenced | | | | |
| Network adapter type/status | | | | |
| Board/SoC or peripheral roles if relevant | | | | |

A justified unknown is a specific explanation: “U — the permitted About view reports a processor name but not its architecture; the exact configuration documentation was unavailable.” “U — no evidence” without describing the attempted safe view is less useful. Do not pad the count with duplicate readings of the same field or mark every field unknown to avoid the investigation. Record actual observations when safely accessible.

### 9.6 Step 4 — Cross-check and normalize

Choose one stable field, such as the CPU model or installed memory. Compare it against a second permitted view or the exact manufacturer documentation. If the manufacturer only documents a range of options, record the scope mismatch and do not call it confirmation. If the two fields agree after accounting for labels and units, record that limited result. If they differ, preserve both and state what is unresolved. This is practice for the cross-check in the subsequent lab.

For a capacity field with an unambiguous unit, compare it directly to the matching requirement or convert both to bytes. For an ambiguous displayed label or a rounded reading close to the threshold, investigate only through permitted views or documentation. If insufficient evidence remains, keep U and `unknown`. Do not interpret OS-visible memory as installed RAM without supporting evidence.

| Cross-check field | First value / class / source | Second value / class / source | Scope and units | Resolution or unknown |
|---|---|---|---|---|
| | | | | |

Expected result: an auditable comparison, not necessarily two identical numbers. Verification: another reader can see why the fields are equivalent or why they cannot be reconciled.

### 9.7 Step 5 — Compare your system with the hypothetical contract

Construct the following matrix using your own evidence. The support predicates are intentionally generic, so you must not assume that your OS and architecture qualify. If you explicitly adopt a hypothetical support rule for practice, label that rule S and clearly separate the resulting conditional verdict from any real compatibility assertion. A missing support definition means `unknown` for the corresponding actual comparison. No specific real software is needed.

| Field | Minimum | Recommended | Recorded evidence / unit / class | Minimum verdict | Recommendation verdict | Limitation / next evidence |
|---|---|---|---|---|---|---|
| OS | Supported | — | | | | |
| CPU architecture | Compatible | — | | | | |
| Installed RAM | 8 GiB | 16 GiB | | | | |
| Target free storage | 10 GB | 20 GB | | | | |
| GPU | Not required | — | | | | |

Apply the aggregation rule in Section 6. If a mandatory row fails, overall minimum does not meet; if none fails but one is unknown, overall minimum is unknown; otherwise the listed minimum meets. Report recommendations separately. For absent recommendations use `not applicable`. Retain the GPU inventory value or unknown but mark its requirement not applicable. Do not invent a network requirement for this fictional local exercise.

Write a concise conclusion using this pattern:

```text
Environment and date:
Overall listed minimum: [meets / does not meet / unknown]
Reasons (mandatory rows, not impressions):
Recommended RAM and free storage verdicts:
Unknowns and what would resolve them:
Performance and actual execution: not established by this comparison.
Evidence classes and any simulated assumptions:
```

### 9.8 Step 6 — Verify, document and stop

Check that every conclusion is supported by a row, every row refers to the correct requirement, and all units and scopes match. Confirm that your evidence includes no sensitive identifiers. If you saved a disposable learning note, close it normally and reopen it to confirm your notes are retained, without claiming that this proves crash durability. Stop after inspection; do not attempt to satisfy the hypothetical thresholds by changing the machine.

Your deliverables for this lesson are the inventory, one cross-check, your own requirement matrix and a conclusion explaining minimum, recommendation, unknowns and lack of performance evidence. Repeat a second supplied case independently in Section 10. Record self-scores only after completing the evidence.

### 9.9 Troubleshooting the practical activity

| Symptom | Safe response | What not to claim or do |
|---|---|---|
| About view absent | Use installed help or another permitted view | Install a third-party inventory tool |
| Permission denied | Stop that inspection and record U | Request administrator rights merely for the exercise |
| Host and guest totals differ | Identify both contexts and compare the intended one | Sum host and guest capacity |
| Storage report uses “available” | Record label, consult definition, compare only if equivalent | Rename it “free” automatically |
| RAM label ambiguous near threshold | Obtain unambiguous bytes if available or keep unknown | Round upward to pass |
| GPU absent from one view | Check permitted hardware details or record unknown | Assume the computer has no GPU |
| Network icon indicates connected | Record status and scope | Claim a remote service is reachable or test private networks |
| Device model has multiple variants | Record the observed variant or unknown | Treat family specifications as installed facts |

## 10. Independent practice and competency transfer

Do not read the answer guidance until you have committed your own decisions. The purpose is to reproduce the reasoning on fresh inputs rather than remember the original examples. Label all supplied inputs S. Use a separate attempt in the existing notes rather than creating a new curriculum file.

### 10.1 Independent inventory task

Return to your authorized environment without following the guided steps line by line. Define the scope, obtain at least eight accurately recorded fields or justified unknowns, preserve original labels, identify at least one field whose value can change with time and one normally stable field, and repeat one permitted stable-field cross-check. Explain why the field is relevant to the requirement or inventory. A simulated attempt is useful preparation but must be labeled; live inspection remains pending if unavailable.

### 10.2 Independent comparison cases

Use the original hypothetical requirements of Section 7. Assume all capacities below are exact and their units are defined unless the case states otherwise. Each case concerns the target execution environment and working volume unless explicitly qualified. For each case, produce the per-field minimum and recommendation verdicts, the overall minimum result, and one limitation. Do not just report the overall decision.

| Fresh case (S) | OS | Architecture | Installed RAM | Target storage | GPU |
|---|---|---|---|---|---|
| D | Supported | Compatible | 8 GiB | 10 GB free | Unknown |
| E | Supported | Unknown | 16 GiB | 25 GB free | Present |
| F | Supported | Compatible | Exactly 8 GB (decimal) | 20 GB free | Unknown |
| G | Supported | Compatible | 16 GiB | 30 GB total; free unknown | Unknown |
| H | Unsupported | Compatible | 32 GiB | 50 GB free | Present |
| J | Supported | Compatible | 16 GiB | 10 GiB free | Unknown |

Complete at least two independent requirement cases for mastery, choosing examples that demonstrate a known failure and correct unknown handling. In addition, attempt all fresh cases as formative practice. Case A and B are required roadmap examples, not substitutes for independent transfer if you have copied the worked answers.

### 10.3 Supplied inventory for the no-device pathway

The following data describe a fictional guest environment. No physical host details are supplied. Do not combine guest resources with assumptions about the host.

| Field | Supplied value (S) |
|---|---|
| Environment | Guest VM for a local exercise |
| OS | Teaching OS Q version 2; explicitly supported for this example |
| Architecture | Compatible with the supplied executable |
| CPU | Four guest-visible logical processors; physical core count unknown |
| Memory allocation | 12 GiB assigned; physical host installed RAM unknown |
| Visible memory | 11 GiB |
| Available memory at time T | 3 GiB |
| Target filesystem | 50 GB total, 15 GB free |
| Storage device type | Unknown behind virtualization |
| GPU | Unknown |
| Network | Virtual adapter, connected in supplied record |

Answer two variants:

1. Original requirement: at least 8 GiB installed RAM. Does the guest's assignment alone establish that exact property? Explain.
2. Explicit adapted requirement: at least 8 GiB allocated guest RAM, recommended 16 GiB allocated; all other requirements unchanged. Compare the same guest evidence again. Does the changed requirement alter the verdict? Why?

In both variants, distinguish the available memory snapshot from assigned memory. A local exercise may need runtime resources beyond the listed capacities, but no actual run is being performed.

### 10.4 Independent ambiguity and engineering reasoning

Explain these scenarios in your own words:

- Two tools report 16 GB installed and 15 GiB usable. Can you conclude that memory is defective? Identify what must be verified first.
- A storage advertisement says 500 GB and a tool says 465.66 GiB total. Is this difference alone evidence that files were lost?
- A laptop has 16 GiB installed RAM and a shared GPU memory allowance of 8 GiB. Is installed system RAM now 24 GiB?
- A host has 32 GiB installed RAM and the assigned VM memory is 4 GiB. Which value matters if the VM workload explicitly requires 8 GiB allocated RAM?
- A service request times out although the local device meets minimum storage and memory. Identify two plausible failure boundaries and one piece of additional evidence for each. Do not run a network diagnostic or induce a timeout.

### 10.5 Answer guidance — open after attempting

| Case | Minimum row reasoning | Overall minimum | Capacity recommendation |
|---|---|---|---|
| D | OS/architecture meet; 8 GiB and 10 GB equal minimum; GPU N/A | meets | Both below recommended |
| E | OS and capacities meet; architecture unknown; GPU N/A | unknown | Both meet, not a compatibility pass |
| F | 8 GB is 8 billion bytes, below 8 GiB; remaining mandatory rows meet | does not meet | RAM below; storage meets |
| G | OS/architecture/RAM meet; free space unknown; GPU N/A | unknown | RAM meets; storage unknown |
| H | OS fails despite sufficient other mandatory resources; GPU N/A | does not meet | Both meet |
| J | 10 GiB = 10.73741824 GB free; mandatory rows meet | meets | RAM meets; free space below 20 GB |

Every case is a statement about the supplied data and listed requirements only. Actual performance is not established. A present GPU has no bearing on this particular exercise's mandatory conditions. N/A means `not applicable`.

Guest variant 1: the original installed-RAM check is unknown because allocated guest memory does not establish physically installed memory. All other applicable mandatory checks meet, so the overall minimum is unknown. Guest variant 2: the explicitly adapted allocated-memory check meets (12 GiB ≥ 8 GiB), and storage meets (15 GB ≥ 10 GB); OS and architecture are supplied as supported. Overall minimum meets, both capacity recommendations are below target. The 3 GiB available snapshot does not change the allocated-memory check, but it is relevant to potential runtime resource availability. Actual performance is still unknown.

Ambiguity reasoning: the 16 GB/15 GiB report may involve different units, installed versus usable accounting or other factors; no defect is established. A decimal/binary conversion can explain approximately 465.66 GiB for 500 GB, so that difference alone does not establish data loss. Shared GPU memory does not create extra physical RAM. The VM allocation requirement fails at 4 GiB regardless of the host total. For the timeout, a communication-path issue and a remote service-side issue are plausible distinct layers; relevant evidence could be an authorized client error/status and a service operator's documented health information. A local capacity matrix does not diagnose either cause.

## 11. Engineering applications, trade-offs and knowledge assessment

### 11.1 Why engineers use this skill

A specification and requirement comparison is the foundation for environment validation. It helps teams avoid confusing a desired configuration with what is actually deployed. A software developer checks OS and runtime support before attempting a build. A data engineer identifies the intended working storage and memory constraints before running a transformation. A reliability engineer records resource scopes and timestamps so that a guest metric is not mistaken for a host metric. An AI engineer distinguishes the machine presenting an interface from the environment executing the model.

| Discipline | Foundational application | Deferred engineering depth |
|---|---|---|
| Software Engineering | Match runtime, OS and architecture prerequisites | Automated compatibility and integration testing |
| Data Engineering | Distinguish storage, working memory and data location | Data-volume modeling and pipeline sizing |
| DevOps / SRE | Record actual resource scope and configuration | Infrastructure policy, monitoring and capacity planning |
| Backend / Distributed Systems | Identify the service execution environment | Concurrency, workload distribution and performance tests |
| ML Engineering | Distinguish training and inference requirements | Profiling datasets, models and runtime behavior |
| MLOps | Document environment and deployment dependencies | Reproducible builds and acceptance pipelines |
| AI Infrastructure | Identify CPU/GPU/memory/storage/network resources | VRAM budgeting and accelerator performance engineering |
| Full-Stack AI | Separate client requirements from backend requirements | End-to-end service integration and latency analysis |
| Cloud AI / Solution Architecture | Compare assigned resources to a defined workload | Cost, scaling, reliability and production design |

Higher capacity can offer more headroom, but it can increase acquisition or operating costs and need not address a different limiting resource. A compatibility defect may require selecting a supported software version rather than more memory. A remote model may reduce local computational requirements but introduce network and service dependencies. A minimum-capacity matrix cannot resolve these choices without a workload, evidence, acceptance targets and cost constraints.

Consider an AI application that sends prompts from a laptop to a remote inference service. The laptop must meet its own client requirements; the service must meet its own model and runtime requirements. A local RAM reading cannot establish remote model fit, and remote GPU capacity does not establish local application responsiveness. The correct architecture comparison begins with separate boundaries and separate requirements. Detailed implementation and sizing are deferred.

### 11.2 Common mistakes and corrections

| Misconception | Correction |
|---|---|
| “My disk has 512 GB, so I have 512 GB free.” | Total and free are different; inspect the target volume. |
| “GB and GiB are interchangeable.” | Their exact multipliers differ; preserve ambiguous original labels. |
| “More disk space makes up for insufficient installed RAM.” | Mandatory resource requirements are separate. |
| “64-bit always means x86-64.” | Bitness alone does not identify an instruction architecture. |
| “An unknown mandatory field can be marked pass.” | If no failure is known, overall minimum stays unknown. |
| “An unknown GPU always fails the workload.” | A GPU is not applicable when explicitly not required. |
| “Meeting recommended capacity guarantees compatibility.” | OS, architecture and other mandatory checks remain necessary. |
| “The family supports 32 GiB, so my device has 32 GiB.” | Possible configurations do not establish actual configuration. |
| “A virtual machine inherits all physical host resources.” | Compare the environment's assigned/visible resources with its own requirements. |
| “A minimum pass proves speed or production readiness.” | Performance and operational acceptance need separate evidence. |

### 11.3 Knowledge assessment — attempt without notes

1. Define a system specification and a workload requirement, giving one example of each.
2. Explain the difference between minimum and recommended capacity.
3. Distinguish installed, usable, used and available RAM. Why can an available estimate differ from free memory?
4. Explain why 500 GB advertised capacity does not establish free storage for a workload.
5. Give the exact byte equivalents of 1 GB and 1 GiB. Which is larger?
6. Compare exactly 8 GB installed RAM against a strict 8 GiB installed requirement. Show your calculation.
7. A display says “8 GB” but the documentation does not establish its unit meaning. What is the safe verdict for an 8 GiB threshold, and why?
8. A device has a supported OS, compatible architecture, 12 GiB installed and 15 GB free. What are the minimum and recommended-capacity decisions under the hypothetical contract?
9. A second device has 4 GiB installed, 25 GB free, supported OS and unknown architecture. Explain the minimum decision and why storage cannot compensate.
10. A device meets both capacity recommendations but its CPU architecture is unknown. No other failure exists. What is the minimum verdict?
11. Why is an unknown GPU not a failure in the original contract? Would that necessarily apply to another workload?
12. A host has 32 GiB and a VM has 4 GiB allocated. Explain why the VM does not meet an explicit 8 GiB allocated requirement.
13. Identify at least eight specification fields you could record, and name two privacy-sensitive identifiers you must omit.
14. Explain why two tools may report different memory values without contradicting each other. How would you cross-check them safely?
15. Explain why a listed minimum pass does not constitute a performance guarantee or hardware purchase recommendation. Identify two later forms of evidence that could be needed.

### 11.4 Answer guidance

1. A specification describes an actual or documented property; a requirement describes a needed condition for a defined workload. For example, 12 GiB installed versus at least 8 GiB installed.
2. Minimum is mandatory; recommended is a separate suggested target. Meeting minimum but falling below recommended is possible.
3. Installed is physical capacity as reported; usable is accessible capacity in the context; used is consumption under the tool definition; available is an estimate or reported amount usable for new work. It can include reclaimable cache, so it need not equal unused/free memory.
4. Files, OS, partitions and reservations can consume or limit storage. Advertised device capacity and target volume free space have different meanings and scopes.
5. 1 GB = 1,000,000,000 bytes. 1 GiB = 1,073,741,824 bytes. One GiB is larger than one GB.
6. Exactly 8 GB = 8,000,000,000 bytes; 8 GiB = 8,589,934,592 bytes. The first is 589,934,592 bytes below the threshold, so it does not meet.
7. Preserve the exact display label; seek documented unit meaning or exact bytes. If unresolved, `unknown`, because the numeral alone cannot distinguish an exact minimum match from a smaller decimal amount.
8. All applicable minimum rows meet; GPU not applicable. Both recommendations are below target. Actual performance is unknown.
9. RAM fails, storage meets (including its recommendation), OS meets, CPU architecture unknown. Overall minimum does not meet. Resource requirements are distinct mandatory conditions, not interchangeable credits.
10. `unknown`, because no failure exists but one applicable mandatory condition is unresolved. Recommendation success does not prove architecture support.
11. GPU is explicitly not required for this exercise. Another workload may require a specific compatible GPU or feature, in which case evidence would be mandatory.
12. The workload's explicitly allocated-memory condition refers to the guest, not host-installed memory. Four GiB is less than eight GiB; the requirement fails.
13. Example fields include model/type, scope, OS/version, CPU model/architecture, physical/logical counts, installed/usable memory, current memory metrics, volume total/free space, storage type, GPU and network status. Omit serial numbers and IP addresses, among other sensitive fields.
14. The tools may report different units, rounding, scope or metrics such as installed versus usable. Record both labels and times, consult documentation or a second permitted view, and keep uncertainty if unresolved.
15. Capacity and compatibility checks are not functional or performance tests. Actual execution, workload input characteristics, timing, resource observations and defined acceptance criteria would provide additional evidence. A purchase decision also requires budget, actual workloads and constraints.

## 12. Mastery verification, remediation and next learning action

### 12.1 Core mastery gate (M)

The roadmap's original mastery requirements are: accurately record at least eight fields or justified unknowns; compare two requirement cases using matched units and correct unknown handling; distinguish minimum from recommended; and explain why the comparison does not guarantee performance. Apply the module's 0/1/2 scale: 0 = not demonstrated or incorrect, 1 = guided or incomplete, 2 = independently and correctly demonstrated. Do not replace a missing mandatory competency with a high score on supplementary questions.

| Core competency | Evidence required for score 2 | Self-score (0/1/2) | Evidence location / retest |
|---|---|---|---|
| Accurate inventory | At least eight distinct accurate fields or justified unknowns with correct labels and scope | | |
| Requirement case comparisons | Two correct independent matrices with matched units, per-row and overall verdicts, appropriate unknown handling | | |
| Minimum versus recommended | Correct independent explanation and separate decisions | | |
| Limits of compatibility | Correct explanation of why performance is not guaranteed | | |

Mandatory safety and evidence integrity pass: no unauthorized inspection, sensitive disclosure, system modification, fabricated values or mislabeled supplied evidence. If a field is unavailable through safe means, retain U rather than violate a boundary. If only supplied data were used, record simulation complete; live inspection pending. The module's later live practical gate remains pending until independently demonstrated on an authorized computer.

### 12.2 Remediation procedure

When a core competency is below score 2, identify the exact mistake before repeating the exercise. If installed and available RAM were confused, return to Section 4 and obtain a fresh explanation with different values. If unit conversion failed, return to Section 5 and calculate exact byte equivalents for a fresh threshold. If unknown handling failed, revisit Section 6 and test both a known failure plus an unknown and an unknown with no known failure. If a scope mismatch occurred, redraw the system boundary and compare the intended environment only. If the conclusion overclaimed performance, rewrite it in terms of the listed requirements and missing evidence.

Retest with changed inputs, without copying a worked answer. Preserve the original attempt and the correction in your notes. Do not fabricate completion or edit earlier evidence to hide a mistake. When necessary, stop and seek an authorized environment or relevant documentation. A safety violation or evidence-integrity issue must be resolved and the affected activity repeated safely before acceptance.

### 12.3 Depth boundaries and future revisit

| Depth | What belongs here |
|---|---|
| M — Master now | Specification/requirement distinction, capacity versus usage, matched units, inventory, independent compatibility matrices, minimum/recommended/unknown and evidence limits |
| A — Awareness | Architecture-specific execution, guest allocations, GPU memory distinctions, availability estimates, workload-dependent resource headroom |
| D — Deferred | Benchmark design, GPU VRAM budgeting, performance profiling, detailed capacity planning, hardware purchasing/sizing, OS and accelerator installation |

Number-system detail belongs to the next foundational module; CPU, memory, storage, network and accelerator internals are covered in their respective modules. Revisit compatibility with an actual software version, supported environment, measured workload and explicit acceptance requirements during later engineering study. Do not purchase hardware based on these invented examples.

### 12.4 Learning notes and transition

Complete the Lesson 11 record in [learning-notes.md](learning-notes.md). Include the environment, eight-field inventory or justified unknowns, two independent requirement cases, original units, a cross-check and the remaining evidence gaps. Use the following self-explanation as a prompt, not a result to copy:

```text
Date and environment:
Specification versus requirement in my own words:
Installed versus usable versus available:
One exact decimal/binary comparison:
Inventory evidence location:
Two independent case records:
Minimum and recommendation decisions:
One limitation and additional evidence needed:
Core scores / safety and integrity / retest date:
```

This is the final numbered theory lesson. After completing its core mastery gate, proceed to [practice-questions.md](practice-questions.md) for cumulative review. Then complete the guided lab, independent lab, project acceptance-criteria review, project and final module review in the established learning sequence. The future files have their own independent evidence and acceptance conditions; this lesson's worksheet is useful preparation, not a substitute.

**Key principle:** A defensible compatibility decision compares a precisely defined requirement with relevant evidence in the correct scope and units. A known mandatory failure is decisive, an unresolved mandatory condition is not a pass, and a listed minimum pass is not proof of actual performance.
