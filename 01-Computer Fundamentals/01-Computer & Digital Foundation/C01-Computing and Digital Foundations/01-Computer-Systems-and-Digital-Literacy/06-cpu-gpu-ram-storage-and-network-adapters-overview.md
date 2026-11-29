# 06 — CPU, GPU, RAM, Storage and Network Adapters: Overview

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `01-Computer-Systems-and-Digital-Literacy/`  
**Version:** 1.0 | Beginner | Local-first | Functional depth

## 1. Introduction, prerequisites and learning objectives

When you open a document, edit an image or request information from an AI service, several resources cooperate. Some perform operations, some retain information, and others enable communication. A computer that has plenty of storage may still lack the working memory needed for a task. A fast GPU may not help software that never uses it. A fast network adapter does not guarantee a fast response from a remote server.

This lesson teaches you to reason about those differences before studying how each resource is engineered internally. You will learn to identify the CPU, GPU, RAM, storage and network adapter, understand their functional relationships, and document what your system actually reports. You are not selecting a new computer, measuring production performance or implementing an AI model.

### 1.1 Prerequisite readiness

Review lessons 01–05 and the Stage 0 overview as necessary. You should already be able to distinguish computation from information representation, input from output, hardware from software, system types from workloads, and a motherboard from a processor or SoC. You should know how to create a disposable note in an authorized workspace and distinguish an actual observation from a prediction.

Before proceeding, explain in your own words:

1. Why an application needs hardware to execute its instructions.
2. Why a saved note and its temporary working state are different.
3. Why a processor and motherboard are not interchangeable terms.
4. Why a diagram of one architecture is not proof of another architecture's wiring.
5. Why an inventory field that cannot be verified should be marked unknown.

If you cannot answer, revisit the preceding lesson that owns the concept. Use the preceding lesson’s conceptual maps as teaching models and independently verify any real hardware claims.

### 1.2 Observable learning objectives

After completing this lesson, you should independently be able to:

- Explain the five main resource roles and their cooperation in a computer.
- Distinguish CPU model, architecture, physical cores, logical processors and clock information at awareness depth.
- Explain why GPU acceleration depends on suitable operations, software support and data movement; distinguish shared from dedicated memory at introductory depth.
- Distinguish working memory from persistent storage and installed capacity from current usage.
- Explain network adapter roles and why a local link rate does not establish application throughput.
- Classify workload scenarios by a primary relevant resource and a plausible second constraint, without claiming an unmeasured bottleneck.
- Collect a safe, evidence-backed resource inventory, retain original labels and units, explain uncertainty, and interpret a monitor snapshot without calling it a benchmark.

**Learning route:** Read the functional model, study one resource at a time, trace their cooperation, complete the six guided scenarios, inspect one authorized system, then independently solve fresh scenarios and explain your evidence. Complete the mastery gate before advancing as a learner.

## 2. The five-resource mental model

### 2.1 What a resource is

A resource is something a workload can use to accomplish its task: processing capacity, working memory, stored information space or communication capacity. A workload is a task or set of tasks performed by a computer, such as editing a document, receiving requests or processing a dataset. Different workloads need different mixtures of resources.

Imagine a library worker preparing a report. The worker performs operations, the desk holds active material, the shelves retain material for later, and a delivery channel brings in or sends out information. A specialized group of workers might efficiently repeat the same operation on many pages. This is an analogy for CPU, RAM, storage, networking and suitable GPU computation. It is not a literal model of hardware execution: real computers have multiple cooperating controllers and memory levels, and operations may overlap.

### 2.2 Original resource overview

| Component | Role | What to record now | What not to infer |
|---|---|---|---|
| CPU | Executes general-purpose instructions; coordinates many workloads | Model, architecture if shown, reported core/logical processor counts | Clock alone determines speed |
| GPU | Graphics and suitable parallel compute workloads | Model, integrated/discrete/unknown, memory type if documented | All tasks run faster on a GPU |
| RAM | Active working memory, typically volatile | Installed/usable total and displayed usage, with units | Free disk space is available RAM |
| Storage | Persistent retention of programs and files | Drive type if evidenced; total/free capacity | Capacity equals throughput or reliability |
| Network adapter | Sends/receives network traffic | Wired/wireless/virtual type, connection status | Advertised link rate equals internet speed |

Read each row in three stages: first understand the role, then identify what you can actually observe, then explain what you must not infer. The five categories are functional roles, not necessarily five separate removable devices. A SoC can integrate processing and controller functions; a GPU may be integrated; a network interface may be virtual. The correct answer to an unavailable specification is an explicitly justified unknown, not an invented value.

### 2.3 Essential terms

| Term | Plain-language meaning | Example |
|---|---|---|
| Compute | Performing operations on information | Adding numbers or resizing an image |
| Capacity | Amount of a resource that can be held or provided under a stated definition | Installed RAM, volume size |
| Usage | Amount or proportion currently used, under a stated measurement | Memory used at one time |
| Utilization | A metric indicating activity relative to a defined resource/time basis | CPU busy percentage |
| Throughput | Quantity of completed work or transferred information per unit time | Files processed per second |
| Latency | Time taken for an operation or response, with defined start/end | Time from request to response |
| Bandwidth | A rate capacity or transfer capability in a stated context | A network link's nominal bit rate |
| Bottleneck | A constraint limiting a specified workload's outcome | A measured slow stage of a pipeline |
| Headroom | Remaining margin relative to a specified capacity or limit | Free space above a known requirement |

The same word can have different technical definitions in different tools. Always retain the metric label and context. Utilization is not itself a measure of useful work, and capacity is not the same as throughput.

## 3. CPU — Central Processing Unit

### 3.1 What it does and why it matters

The CPU executes general-purpose instructions. It supports arithmetic, comparisons, decisions and coordination of many kinds of tasks. Operating-system and application instructions run on CPU resources in ordinary general-purpose systems. A CPU is not the entire computer: it needs access to instructions, data and other resources. A CPU can also be one part of an SoC.

For example, when a calculator app receives `12 + 8`, application instructions arrange the operation, interpret the inputs and present the result. This simple workload needs no special GPU computation. The display may still use a graphics subsystem to show the interface, so saying the arithmetic is CPU-oriented does not mean every other resource is inactive.

### 3.2 How it works at the current depth

A program contains instructions represented in a form the execution environment can use. In a typical system, needed instructions and active data are made accessible through a hierarchy of memory. The processor obtains instructions, interprets their operations, performs the required work, and makes results available for later operations. Some operations depend on earlier results; others can overlap or run in parallel. The OS helps manage program execution and access to resources.

```text
Stored program / data
         |
         v
Active instructions and data in memory hierarchy
         <----> CPU: operations and control
                          |
                          v
               Results for subsequent use
```

This describes logical execution, not a physical transaction for every instruction. Modern processors use internal storage and optimizations; Module 04 owns instruction execution and Module 05 owns memory hierarchy.

### 3.3 Model, architecture, cores and logical processors

| Field | Meaning at awareness depth | What it does not prove |
|---|---|---|
| Model | Product identifier reported for a processor | Exact application performance |
| Architecture | Instruction-set family or system architecture, depending on the label | Compatibility with all software |
| Physical core | Hardware processing core | One application will use all cores |
| Logical processor | Execution context visible to the OS | One independent physical core per logical processor |
| Clock frequency | Cycles per second, often expressed in GHz | Instructions completed per second or total speed |
| CPU usage | Activity metric over a sampling interval | Cause of a slowdown or completed work |

One core may expose more than one logical processor through simultaneous multithreading. Some cores or systems expose only one; some reported resources belong to a virtual environment. For a supplied example, six physical cores and twelve logical processors are two separately reported counts. Do not claim twelve physical cores. Nor should you infer the exact relationship for every core merely by dividing the numbers; heterogeneous designs and allocation policies can differ.

A higher clock value alone cannot prove one processor is faster than another. Work performed per cycle, instruction behavior, memory access, thermal and power limits, parallelism and software all matter. An advertised maximum frequency also need not equal the frequency during a particular workload.

### 3.4 Engineering examples and limits

A backend service may use CPU resources for request validation, application logic and preparing data. A data pipeline may need CPU work to parse files or transform records. An AI workload can use the CPU to prepare inputs, schedule operations and, in many cases, perform inference or even training itself. None of these examples establishes that a specific task is CPU-bound. A CPU-oriented program can spend much of its time waiting for storage or network responses.

**Check your understanding:** If an application reports low overall CPU utilization, can you conclude it is fast? No. It might wait for a remote service, or use only a subset of execution resources, among many possibilities. A performance conclusion needs a defined workload, outcome metric and further evidence.

## 4. GPU — Graphics Processing Unit

### 4.1 What it does

A GPU is a processor designed for graphics and other suitable parallel computations. Parallel computation means that multiple operations can proceed at the same time when dependencies and resources allow. GPUs contain many execution resources organized differently from general-purpose CPUs. They can provide high throughput for workloads that expose appropriate parallel work.

For example, changing the brightness of many independent image pixels is conceptually a task with many similar operations. An implementation that supports the GPU may perform many of these operations concurrently. But opening a tiny configuration file or following a chain of dependent decisions may not benefit from GPU execution. CPUs can also perform parallel operations; the distinction is one of architecture and workload suitability, not an exclusive ability.

### 4.2 Conceptual CPU–GPU cooperation

```text
Application running on CPU
        |
        | select supported operations and prepare inputs
        v
GPU-accessible data ----> GPU computation ----> result
        ^                                        |
        +---------- reuse or transfer as needed -+

CPU may perform other work while GPU work executes.
```

A GPU does not automatically accelerate every application. The software must support the device and choose compatible operations. Depending on the system, data may need to be transferred, prepared, synchronized or made accessible. These activities take time. An integrated memory design can change the transfer mechanism but does not eliminate all access, contention or coordination costs. GPU programming, execution units, memory bandwidth calculations and accelerator sizing belong to Module 16.

### 4.3 Integrated versus discrete graphics and memory

| Concept | Meaning | Caution |
|---|---|---|
| Integrated GPU | Graphics processor integrated into a broader processor/SoC design | Often uses system memory; architecture varies |
| Discrete GPU | Separately implemented graphics processor | Often uses dedicated device memory; may also access system RAM |
| Dedicated device memory | Memory dedicated to a graphics/compute device in a particular architecture | Not equivalent to general-purpose installed RAM |
| Shared system memory | System memory accessible or allocated to graphics use | Not additional physically installed RAM |
| Unified memory design | Architecture providing a shared memory pool or access arrangement across processing units | Exact physical organization and reporting must be verified |

VRAM is a commonly used term for graphics/device memory. A tool's labels such as dedicated GPU memory, shared GPU memory and total graphics memory may refer to different kinds of allocations or limits. Do not treat all reported graphics memory as dedicated physical VRAM. A maximum shared-memory value is not necessarily currently consumed memory. A discrete GPU is not always a removable expansion card, and an integrated GPU is not necessarily incapable of useful computation.

**Worked supplied example (S):** A device reports 16 GiB installed system RAM and a maximum of 8 GiB shared GPU memory. It does not follow that the device has 24 GiB of installed system RAM. The shared value describes potential GPU access to part of system memory under the reporting model. The installed physical system RAM remains 16 GiB in this supplied example. Actual shared usage and availability require separate observations.

### 4.4 Why this matters for AI

Model training adjusts model parameters through computation; inference uses a model to produce outputs from inputs. Many implementations use operations that can benefit from parallel processing. However, the model, software stack, supported hardware, memory requirements, data movement and workload size determine whether a GPU is useful or necessary. Small tasks can be executed on CPUs, and a remote AI service may execute models on resources not present on your local computer.

Do not install accelerator toolkits, run model training or purchase a GPU for this lesson. You only need to explain the role and record what your authorized machine reports, or mark it unknown.

## 5. RAM — Random Access Memory

### 5.1 Working memory and persistence

RAM is the ordinary main working memory of a computer. It holds active program instructions, information and intermediate results needed during execution. Common system RAM is volatile: retained state generally depends on power. A saved file in persistent storage serves a different purpose. A computer can temporarily have information in multiple places, such as a stored document, a working copy and cached data.

When you open a note, the application and OS use working memory to maintain active state. Editing changes the application's working information. Saving requests that a representation of the document be retained in storage. Reopening the saved note confirms its content is retrievable under the observed conditions; it does not prove the precise byte-transfer sequence or crash durability. This follows the evidence distinction introduced in lesson 02.

### 5.2 Installed, usable, used and available

| Label | Interpretation | Caution |
|---|---|---|
| Installed RAM | Physical main-memory capacity reported by a device or specification | Not necessarily all accessible to the OS |
| Usable or OS-visible total | Capacity accessible under the current environment/report definition | May differ due to reservations or virtualization |
| Used memory | Current accounted consumption under tool-specific definitions | May include caches and other categories |
| Free memory | Memory currently unused according to the tool | Not necessarily the amount available for new work |
| Available memory | Tool-specific estimate or measure of memory obtainable for work | Definitions vary; not universally total minus used |
| Memory pressure | Indicator of how constrained memory resources are, under OS-specific semantics | Not an identical metric across all OS tools |

An OS can reuse some memory that is currently occupied by caches; therefore a small free-memory figure alone does not prove a problem. Avoid adding or subtracting overlapping categories without understanding the tool's definitions. Some systems use storage-backed virtual-memory mechanisms; they do not physically increase installed RAM. Module 09 explains these mechanisms in depth.

**Worked supplied example (S):** A report explicitly defines 12 GiB usable memory as a simple partition into 7 GiB used and 5 GiB free. The arithmetic is consistent: 7 + 5 = 12 GiB. It does not tell you installed RAM, the size of reclaimable caches or actual application performance. The partition is a teaching fixture, not a formula to impose on every OS display.

### 5.3 Why memory capacity matters

If a program needs more active data than can be conveniently held within its available memory, it may process smaller portions, release data, use storage-backed mechanisms, slow down or fail, depending on the program and system. Opening several large documents can increase memory requirements. More RAM may help if insufficient memory is the relevant limitation, but does not automatically make a network-bound application faster.

In data engineering, active data and intermediate results use memory. In ML, model parameters, inputs and intermediate calculations require memory. Different processing devices may use different pools of memory, with different access constraints. Numerical model sizing is deferred.

## 6. Storage — Persistent information retention

### 6.1 What it does and how it differs from RAM

Storage retains programs, operating-system information and files for subsequent access. Common persistent devices include solid-state drives (SSDs) using nonvolatile flash memory and hard disk drives (HDDs) using magnetic storage. Storage can be local, externally attached, or accessed through a remote service. It is not guaranteed permanent: devices fail, files can be deleted, and a save operation does not itself create a backup.

At a conceptual level, a program requests access to a file through software interfaces. The OS and device-control mechanisms locate or update the represented information using appropriate storage resources. Buffers and caches can affect the timing of physical access. Module 06 studies storage devices and persistence; Module 10 studies filesystems.

### 6.2 Capacity, free space and performance

| Field | Meaning | What it cannot establish alone |
|---|---|---|
| Drive type | Technology category when verified (SSD/HDD/other) | Exact read/write speed or health |
| Total capacity | Size of the named drive, volume or other storage scope | Amount free for new files |
| Free space | Unused space in the stated scope | Effective space after quotas/reservations or file overhead |
| Read/write throughput | Measured transfer rate under a defined workload | Latency or reliability under all workloads |
| Reliability | Ability to retain and provide information under specified conditions | Inferred from capacity or a single successful read |

A physical drive may contain multiple logical volumes. A file manager may report only the volume in which a file resides. A virtual environment may report allocated virtual storage rather than the host's physical disk capacity. Always record the scope before interpreting values.

**Worked supplied example (S):** A volume reports 200 GB total and 70 GB free, using a simple defined accounting scheme. The implied occupied amount is 130 GB. A 20 GB example file would fit within the reported free space on a capacity-only basis; that is not a guarantee that quotas, permissions or other requirements permit the write. A second drive's free space cannot automatically be added to this volume's free space for the same file.

### 6.3 Engineering applications

Data pipelines persist input datasets, intermediate outputs and results. An ML training workflow may save a checkpoint: a retained representation of selected training state for later use. A service may store configuration, records or logs. More storage capacity may support larger retained datasets, but does not prove that reads and writes can meet an application's performance goals. Never test available capacity by filling a disk or deleting existing files.

## 7. Network adapters — Communication with other systems

### 7.1 What an adapter does

A network adapter, also called a network interface or NIC in many contexts, enables a system to send and receive network traffic. A wired Ethernet interface, a wireless Wi-Fi interface and a virtual network interface are different examples. The adapter may be built into a system, attached externally, or presented by a virtualization layer. A network adapter is not the internet itself: a connection to another device or service also depends on the network path and software communication mechanisms.

```text
Local application <-> OS networking facilities <-> local adapter
                                                     |
                                                network path
                                                     |
                                         remote adapter <-> remote system
```

The diagram is conceptual. It does not prescribe the number of devices, links or protocols along a real path. A local application may communicate with a service on the same machine without sending traffic through a physical external adapter. Detailed addressing, protocols and routing are deferred to Module 13.

### 7.2 Link rate, throughput and connection state

| Observation | What it means | What not to conclude |
|---|---|---|
| Adapter type | Wired, wireless, virtual or another documented type | Current internet performance |
| Connection status | A tool reports an interface connected/disconnected or similar state | All destinations are reachable |
| Advertised or negotiated link rate | Capability or current connection rate at a defined link | End-to-end application throughput |
| Traffic rate | Observed information transfer over a stated sampling interval | Maximum capacity or service latency |
| Response time | Time across a defined request/response operation | That the adapter caused a slow response |

A network path can be constrained by other links, competing traffic, protocol overhead, endpoint processing or remote storage. A connected Wi-Fi interface does not establish successful access to every remote service. An idle adapter can still be functional; a busy adapter is not necessarily a fault.

**Units refresher:** lower-case `b` means bit; upper-case `B` means byte; 8 bits = 1 byte. A hypothetical 100 Mb/s link corresponds to 12.5 MB/s before considering overhead, assuming decimal prefixes. It is a conversion of a nominal rate, not a measured file-download rate. If an application transfers 20 MB of payload in 4 seconds, its observed average payload rate for that transfer is 5 MB/s, or 40 Mb/s. Those numbers are supplied arithmetic, not an internet speed test.

### 7.3 Engineering applications

A remote dataset may arrive over a network; a client may send an API request to an AI service; a service may return generated output; a distributed training system may communicate between machines. These examples differ in their communication patterns and requirements. You will study the mechanisms later. For now, identify the adapter type and status without scanning networks, transferring personal files, measuring internet speed or changing network settings.

## 8. How all five resources cooperate

### 8.1 Original conceptual resource diagram

```text
        [CPU] <---- active data ----> [RAM]
           |                           |
     optional [GPU] <-> GPU/shared memory
           |
  [storage: saved files]      [network adapter] <-> network
```

The original map shows resource relationships, not literal dedicated wires. Its abbreviated lines do not mean that storage is attached only to a GPU, or that a network interface is disconnected from the system. Memory controllers, cache, I/O controllers, interconnections and software mediation have been simplified. A clearer complementary view follows.

```text
                         Application / OS
                                |
                         compute and I/O requests
                                |
                    +-----------+-----------+
                    |  CPU <--> working RAM |
                    +-----------+-----------+
                                |
                    conceptual system facilities
                 /              |                \
         optional GPU      persistent storage     network adapter
         and accessible    programs and files     <--> other systems
         memory
```

The facilities represent multiple platform-dependent mechanisms, not a single physical bus. The CPU and GPU may access different or shared memory resources. The CPU may initiate work while other hardware carries out transfers. The earlier motherboard lesson helps you avoid confusing conceptual interaction with wiring.

### 8.2 Worked trace: opening and editing a local image

1. A user selects an existing practice image; the interface receives the input.
2. Software arranges to read the represented image from storage; needed data becomes accessible in working memory.
3. The CPU executes application logic. Supported image operations may use a GPU, but this must be established by the application and environment, not assumed.
4. A display presents the result. Working state can differ from the saved original.
5. Saving under a new filename requests persistence of the changed image. Network access is not necessarily involved in a local-only task.

If the operation is slow, a cause could involve decoding, resource contention, a storage delay or an unsupported execution path, among other possibilities. No single-resource conclusion follows just from knowing that an image was edited.

### 8.3 Worked trace: processing a large dataset

```text
Local storage OR remote source via network
                     |
               access/read data
                     v
               active working data
                     |
                CPU processing
                     |
       optional supported GPU computation
                     |
           result -> display / file / network
```

A dataset can be processed in pieces; the diagram does not imply all of it must be loaded at once. For a remote source the network and remote endpoint may matter, while for a local source storage access may matter. CPU parsing, working-memory capacity and optional accelerator support are separate concerns. If the input stage cannot supply data quickly enough, adding compute may not improve end-to-end throughput. This is a hypothesis until workload observations support it.

### 8.4 Worked trace: a hosted AI request

Your laptop or phone may display an interface, prepare a request and send information via its network adapter. A remote service receives the request and carries out computation using its own available resources. The response returns and is displayed locally. The service may use CPUs, GPUs or other processors; you cannot infer exact resources, data-retention policies or physical location from the response alone. This is a bridge to client/server concepts in lesson 10, not an API implementation exercise.

## 9. Capacity and usage: interpret before calculating

### 9.1 Keep unlike quantities separate

| Quantity | Common unit examples | Interpretation |
|---|---|---|
| RAM or storage capacity | GB, GiB | Amount of represented information |
| Frequency | Hz, GHz | Cycles per second |
| Network rate | Mb/s, Gb/s | Bits transferred or supported per second |
| File payload rate | MB/s | Bytes per second under a defined measurement |
| Utilization | % | Activity relative to a defined basis |
| Latency | ms, s | Time for a defined operation |

`1 GB = 1,000,000,000 B`; `1 GiB = 1,073,741,824 B`. Some interfaces use labels whose underlying convention is unclear. Copy the original displayed value and unit. Convert only when the unit meaning is known, and retain both original and converted values if you do. Never equate a percentage of activity to a quantity of memory or a clock rate to throughput.

### 9.2 Snapshot versus benchmark

A snapshot is an observation of a metric at or around a particular time. A monitor may itself calculate a short sampling-interval average. A benchmark is a measurement of a specified workload under defined conditions with an evaluation metric and an appropriate repeatable procedure. A snapshot without a controlled workload and outcome measurement cannot establish a benchmark result.

For instance, a supplied monitor snapshot reports CPU utilization of 25%, memory used of 6 GiB and no visible GPU activity in a given graph. It does not prove the system has spare capacity for every task, that the GPU never executes anything, or that a model will run. It describes specific metrics at a stated time and scope. The graph may represent only particular GPU engines or a limited sampling interval.

To investigate a genuine limitation later, engineers define the workload, record environment and metrics, form a hypothesis, reproduce an outcome and test alternatives while controlling relevant variables. That method belongs to Module 17. At this stage, explain the difference rather than running performance tests.

## 10. Guided learning — six original workload scenarios

For each task, identify the resource most directly related to the stated operation and one additional resource that could limit it. Do not treat this as a ranking of real bottlenecks. The primary role depends on what the task actually does; a defensible alternative with a clear assumption can be correct.

### 10.1 Attempt before reading the worked reasoning

| Scenario | Primary relevant resource | Second plausible resource | Why / assumption |
|---|---|---|---|
| Arithmetic task | | | |
| Repeated image operations | | | |
| Opening many documents | | | |
| Saving large files | | | |
| Transferring a file | | | |
| Displaying graphics | | | |

For transferring a file, assume a transfer between two computers. For displaying graphics, assume a graphics-capable system and actual rendering, not a particular GPU model. For repeated image operations, state whether GPU-compatible software is assumed.

### 10.2 Worked reasoning (study after attempting)

| Scenario | Plausible primary resource | Secondary resource | Reasoning and caveat |
|---|---|---|---|
| Arithmetic task | CPU | RAM | CPU executes ordinary arithmetic instructions; data access can matter; tiny arithmetic is not necessarily a bottleneck |
| Repeated image operations | GPU if supported, otherwise CPU | RAM or device-accessible memory | Many independent operations may suit parallel execution; unsupported software may run on CPU |
| Opening many documents | RAM for concurrent active state | Storage | Working data may need memory; opening also requires retrieval; actual memory use varies |
| Saving large files | Storage | RAM or CPU | Persistent writes matter; buffering or preparing the file also consumes resources |
| Transferring a file | Network adapter/path | Storage | Communication is central to the stated remote transfer; reading and writing files can also limit it |
| Displaying graphics | GPU/graphics subsystem | RAM or GPU-accessible memory | Graphics rendering and display support depend on architecture; CPU-based rendering is possible |

An engineer would ask what observable result is unsatisfactory, which operation occurs, how the implementation works, and what resource metrics are available. The fact that a resource is relevant does not establish it is saturated or deficient.

### 10.3 Correct two reasoning mistakes

**Mistake A:** “A large dataset is loading slowly, so buy a faster GPU.” The load may be constrained by reading, network transfer, parsing or working memory. The GPU may not participate in that stage. The safe next step is to identify the actual input source and later collect workload-specific evidence, not buy equipment.

**Mistake B:** “My device has plenty of free storage, so an application cannot run out of RAM.” Storage and active memory are distinct. Some systems use storage-backed memory mechanisms, but they do not turn free disk space into additional installed RAM. Check which resource the application requires and which quantity the system reports.

## 11. Guided practical investigation — read-only resource inventory

### 11.1 Objective, prerequisites and environment

Collect a small evidence-backed resource inventory and a brief resource-usage snapshot on one authorized Windows, macOS or Linux system. This is a lesson-level exercise, not the full guided or independent laboratory. The full labs occur after lesson 11.

You need the safe private workspace from module 00, built-in system settings or a familiar monitor, and a text editor. Use `Labs/README.md` for the safety contract and the module root README's resource register to locate relevant documentation. No downloads, terminal commands, administrator credentials, GPU tools, hardware purchase, remote login or paid services are required. Do not change any hardware, network, firmware, driver, storage or security settings. Never stop background processes, run a stress test or expose personal identifiers.

If a tool requests elevation, cancel. If an installed monitor is unavailable, use another authorized read-only view or record U. Do not install a tool to force completion. If you have only supplied evidence, complete the reasoning exercises and mark live inspection pending; the supplied evidence cannot substantiate a live observation.

### 11.2 Step 1 — establish scope and safety

Record the neutral identifier, local date/time, OS family and version if visible, and whether the environment is a physical host, VM, WSL or unknown. A guest can report virtual or allocated resources; WSL does not provide a complete physical Windows host inventory. Use only the permitted account. Review the evidence classification below before copying any value.

| Code | Evidence type | Use in this exercise |
|---|---|---|
| O | Observed | A permitted tool actually reported a value |
| D | Documented | An official source supports the stated fact |
| I | Inferred | An interpretation, not directly observed |
| S | Supplied/simulated | A provided example, not a live result |
| U | Unknown | A field not established, with reason and next safe step |

Do not share screenshots or full system reports. O supports the claim that the tool reported something within its scope, not that every report is infallible. Record only selected fields. Remove usernames, hostnames, serial numbers, asset tags, private paths, MAC/IP addresses, Wi-Fi names, device identifiers, credentials, license keys and unrelated application or personal information before sharing.

### 11.3 Step 2 — choose one platform path

| Field | Windows | macOS | Ubuntu desktop (other Linux distributions vary) |
|---|---|---|---|
| CPU model and architecture | Settings → System → About; Task Manager → Performance → CPU for available counts | Apple menu → System Settings → General → About; System Report if available | Settings → About; available hardware information |
| RAM | About for installed RAM; Task Manager → Performance → Memory for labeled usage | About/System Report for installed memory; Activity Monitor → Memory for usage | About for memory; System Monitor if available |
| GPU | Task Manager → Performance → GPU if displayed; selected System Information details if authorized | About/System Report graphics information when available | About graphics details or installed hardware-information view if available |
| Storage | Settings → System → Storage or File Explorer → This PC | System Settings → General → Storage or Finder volume information | Files drive properties or existing System Monitor/Disks information view only |
| Network | Settings → Network & internet; Task Manager network views or authorized adapter list | System Settings network information or selected System Report network fields | Settings → Network or Wi-Fi; type and status only |

Paths and labels vary by OS release, device and permissions. Some Windows System Information fields, including driver status, may be unreliable without elevation; do not elevate to obtain them. Use an authorized alternative or record unknown. In macOS, memory pressure and available storage have tool-specific meanings. Do not treat a category such as available space as a different category such as strictly free space. On Linux use existing tools only; do not change partitions, mounts or device configuration. No shell operation is necessary.

### 11.4 Steps 3–7 — inspect each resource

**CPU:** Record model and architecture if shown. Record the exact counts labeled cores and logical processors separately; if the monitor reports only logical CPUs, do not reconstruct physical counts. Record a clock value only with its displayed label if you choose to record it.

**GPU:** Record model if visible, integrated/discrete/unknown and the documented memory type or original metric labels. A system can have multiple GPUs; keep separate rows or annotate which one the tool reports. Do not add shared GPU memory to installed RAM. An absent GPU tab is not sufficient evidence that no GPU exists.

**RAM:** Record installed total and OS-visible total when shown, then record used/free/available metrics separately with the display's units. Do not force them to sum when the tool accounts for overlapping categories or rounding. If an item is not shown, write U with reason.

**Storage:** Select the practice workspace's storage scope if it is identifiable without exposing a private path. Record total and free/available space exactly as labeled. Record drive technology only if evidenced; do not guess SSD from speed or form factor. Distinguish a volume report from a physical-drive report.

**Network adapter:** Record one relevant adapter type and connection status (or a justified U). If a rate is visible without exposing sensitive information, preserve its label and unit. Do not assume a virtual interface is physical or a connected interface proves internet access. No network speed test is required.

### 11.5 Step 8 — briefly observe ordinary activity

If authorized, open the built-in resource monitor. Record one ordinary snapshot: time, scope, and any available CPU, RAM, GPU, storage or network activity labels and values. If a metric is missing, leave it unknown. Optionally open a fresh disposable practice note with your editor and type a short line, save it, reopen it and verify the content. You may record a second ordinary snapshot, but there is no requirement for metrics to visibly change. Close only the practice note normally. Do not launch a demanding program, intentionally fill memory/disk, or alter background work.

A difference between snapshots may result from unrelated activity, timing, caching or rounding. Do not attribute it causally to the practice note without evidence. Record the snapshot and what it can and cannot establish. If the monitor is unavailable, document the restriction rather than substituting a fabricated number.

### 11.6 Step 9 — record and verify the inventory

| Field | Displayed value and unit | Scope | Evidence class | Tool/source and date | Interpretation/limitation |
|---|---|---|---|---|---|
| CPU model / architecture | | | | | |
| Physical cores / logical processors | | | | | |
| GPU model / type | | | | | |
| GPU memory label / value | | | | | |
| Installed / usable RAM | | | | | |
| RAM used / free / available (separate labels) | | | | | |
| Storage type | | | | | |
| Storage total | | | | | |
| Storage free / available | | | | | |
| Network adapter type / status | | | | | |
| Link rate (optional) | | | | | |

Use more rows where necessary to avoid mixing labels or different times. Check one meaningful stable field against an authorized second view or exact-model documentation if available. A family-level maximum or advertised option is not proof of the installed configuration. If the second view is unavailable, document the attempt and keep the unresolved claim qualified. The later labs specify their own cross-check requirements; this check is practice for those requirements.

| Snapshot time | Resource / metric exact label | Value and unit | Scope / source | Evidence class | Limitation |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

**Expected outcomes:** Some tool-reported fields should be accessible. Actual values depend on your machine, OS, permissions and current activity. There is no expected fixed CPU usage, memory usage or network rate. Record actual outcomes only after performing the exercise.

### 11.7 Troubleshooting and safe alternatives

| Situation | Appropriate response | Avoid |
|---|---|---|
| Missing GPU panel | Check another permitted view or document U | Installing drivers to make a panel appear |
| RAM values differ | Compare installed/usable labels, scope, units and date | Silently changing the report to match |
| Storage technology unclear | Document U or check exact-model source | Opening the machine or assuming from speed |
| Virtual adapter visible | Record virtual or uncertain scope | Claiming a physical connection |
| Monitor not accessible | Cancel if restricted; note limitation | Elevating permissions |
| Sensitive values visible | Transcribe only necessary sanitized fields | Exporting/sharing the entire report |
| Usage varies | Retain separate timestamps and metric labels | Declaring a benchmark or averaging unlike metrics |

**Deliverable:** Record your scope, five resource categories with verified fields or justified unknowns, labeled capacity and usage observations, one architectural explanation, and why the observed snapshot does not establish performance. Put the record in the existing `learning-notes.md` lesson 06 entry; do not create new mandatory curriculum files. All learner results remain blank until performed.

## 12. Independent practice and competency transfer

Close the guided answers. Consult documentation for a specific field if needed, but explain each answer yourself. Use fresh scenarios and a fresh observation session. The following examples are supplied fixtures (S), not measurements of your system.

### 12.1 Four fresh workload interpretations (mandatory mastery practice)

For each case, state the primary relevant resource, at least one plausible second constraint, and what you would need to verify before asserting a bottleneck.

| Case | Scenario | Your explanation |
|---|---|---|
| A | A text-processing application categorizes thousands of local records. No accelerator support is established. | |
| B | A supported parallel image application applies the same operation to many pixels; input data must be accessible to its GPU. | |
| C | A user holds several large documents open, while saving a new large export to a nearly full volume. | |
| D | A client retrieves a large file from a remote service over a connected network interface. | |

**Answer guidance (after attempting):** A: CPU executes the program; storage and RAM also matter. B: GPU compute is relevant, with memory capacity/access and transfer overhead as possible constraints. C: RAM is relevant to active documents and storage to persistence; distinguish the two operations rather than choose a universal winner. D: network path and adapter are relevant, while local or remote storage and service processing may matter; connection status alone is not throughput. Other defensible classifications require explicit assumptions. None is a proven bottleneck.

### 12.2 Interpret supplied inventory without inventing facts

| Field | Supplied report (S) |
|---|---|
| Scope | Virtual guest |
| CPU | 4 logical processors; physical core count unknown |
| GPU | Not reported |
| RAM | 8 GiB guest-visible total; 3 GiB used under supplied label |
| Storage | One guest volume: 100 GB total, 35 GB free |
| Network | Virtual interface connected; link rate not reported |

Explain why the host's physical core count, installed RAM and drive capacity cannot be derived from this record. Identify the known guest resource counts and unknown GPU status. Explain why 35 GB free is not working memory. Do not infer an available-memory value by subtracting the used figure unless the metric definitions support it. A connected virtual interface does not prove a usable internet path.

### 12.3 Independently repeat the inventory

On an authorized machine, begin a fresh observation session. Choose permitted inspection views without copying the earlier worksheet values. Capture the five categories, preserving original units, scope, time and evidence classes. Include one new ordinary usage snapshot if the tool is available. Explain one uncertainty and its safe resolution or next step. If you cannot inspect a live machine, record `supplied reasoning complete; live inspection pending`. Do not award independent live competency based solely on the fixture.

## 13. Engineering applications, trade-offs and misconceptions

### 13.1 Cross-discipline relevance

| Discipline | How the mental model is reused later |
|---|---|
| Software Engineering | Reason about program execution, active state, saved files and dependencies |
| Data Engineering | Locate input, parsing, transformation, intermediate memory and output stages |
| DevOps/SRE | Document infrastructure resources and distinguish inventory from monitoring and diagnosis |
| Backend Engineering | Relate request processing, persistent state and remote communication |
| Machine Learning Engineering | Distinguish preparation, model computation, memory needs and checkpoint retention |
| AI Infrastructure Engineering | Understand accelerator support, host/device memory, communication and resource constraints |
| Full-Stack AI Engineering | Distinguish client resources from remote inference-service resources |
| Cloud AI Services | Recognize allocated versus host resources; later reason about capacity and cost |
| Solution Architecture | Match resources to explicit workload requirements and verify assumptions |

### 13.2 Trade-offs: more is not automatically better

Extra processing resources may be valuable if software can use them. More memory may improve headroom for active data, but has cost and power implications. Greater storage capacity may allow more information to be retained, but says little about I/O rate or reliability. Higher communication capacity may help transfers, while other parts of the path can remain limiting. Integration may reduce certain transfer costs but introduce shared-resource constraints. Each choice depends on measured needs, compatibility and the complete system.

For an AI application that reads documents, transforms text and calls a hosted model, an expensive local GPU is not automatically necessary. The local workload might primarily use CPU, memory, storage and network resources, while the provider executes inference elsewhere. Conversely, a local supported model may require substantial compute and memory. No numerical sizing, pricing or recommendation follows from these examples.

### 13.3 Misconception correction

| Misconception | Correction |
|---|---|
| CPU means the entire computer | CPU is one execution resource within a system |
| GPU is only for gaming | Suitable graphics and non-graphics parallel operations may use GPUs |
| GPU is always faster | Software support, parallelism, memory and overhead matter |
| Logical processors equal physical cores | OS-visible contexts can share physical cores or be virtualized |
| Clock frequency proves speed | Actual work per cycle, workload and other resources matter |
| Shared GPU memory adds to installed RAM | Shared memory can use existing system RAM; do not count it twice |
| Free disk space equals available RAM | Storage and working memory are distinct |
| Larger storage proves higher throughput or reliability | Capacity is not a performance or reliability measurement |
| Link rate equals internet/application speed | End-to-end performance depends on the complete path and endpoints |
| A high usage number proves a fault | Define the workload and gather supporting evidence |
| One snapshot is a benchmark | A benchmark needs a defined, repeatable workload and metric |
| A missing field proves absent hardware | Missing evidence is not proof of absence |

## 14. Knowledge assessment and answer guidance

Attempt without notes. Give reasons rather than single-word labels. These questions are formative; they do not impose a new numerical passing threshold.

1. Explain the CPU's role without calling it the whole computer.
2. Why can a GPU help repeated image operations but not every program?
3. Distinguish a physical core and a logical processor.
4. Why does a higher CPU clock not guarantee better application performance?
5. A report lists 16 GiB installed RAM and 8 GiB maximum shared GPU memory. Is there 24 GiB installed RAM?
6. Distinguish RAM from persistent storage using a note-editing example.
7. Why might usable RAM differ from installed RAM?
8. Why should you not always compute available memory as total minus used?
9. A drive is large. What does that establish and what does it not establish?
10. Why should a volume's free space not be described as the entire physical drive's free space?
11. Explain what a network adapter does and why a connected interface does not guarantee an internet service response.
12. Convert 80 Mb/s to a nominal rate in MB/s using decimal units. Does that prove file-download throughput?
13. Why is a single monitor snapshot not a benchmark?
14. Give two resources that may matter when loading a large dataset and the evidence needed before diagnosing a limitation.
15. What should you do if a resource tool requests administrator access or a report contains personal identifiers?

### Answer guidance

1. It executes general-purpose instructions and helps coordinate workload operations; it works with memory and other resources.
2. Similar independent operations may suit parallel computation, but implementation support, dependencies, data movement and costs matter.
3. A physical core is hardware; a logical processor is an execution context exposed to software and may share a core or be virtualized.
4. Cycles per second do not establish useful work per cycle, memory effects, software behavior or sustained frequency.
5. No. The shared figure describes potential use of existing system memory; the supplied installed total remains 16 GiB.
6. Active state uses working memory; saved content can be retrieved from persistent storage. Reopening does not prove crash durability.
7. Reservations, hardware configuration or environment allocations can affect OS-visible capacity.
8. Usage, free and available have tool-specific accounting; caches, overlap and rounding may matter.
9. It establishes a stated capacity if the scope is known; throughput, latency, free space and reliability require separate evidence.
10. One volume may cover only part of a device, span resources or belong to a virtual environment.
11. It enables sending/receiving traffic; the path, software and endpoint also matter.
12. 80 divided by 8 = 10 MB/s nominal; actual throughput requires measurement.
13. It is a time-scoped observation, not a controlled workload with repeatable outcome measurements.
14. Storage and RAM, for example, or CPU and network depending on input location and processing. Define the task and collect relevant workload evidence before diagnosis.
15. Cancel elevation, use an authorized alternative or mark U. Record only required sanitized values and never share a raw report.

## 15. Mastery verification, scope boundaries and next action

### 15.1 Depth ownership

| Depth | Requirement now or later owner |
|---|---|
| M — master now | Explain all five resource roles, RAM/storage distinction, capacity/usage distinction, interpret four resource scenarios, complete evidence-backed inventory |
| A — awareness now | Core count and logical processor labels, GPU memory terminology, interface rates |
| D — Module 04 | CPU organization and instruction execution: pipelines and detailed execution mechanisms |
| D — Module 05 | Memory architecture and hierarchy: cache and locality |
| D — Module 06 | Storage devices and data persistence: device internals and I/O |
| D — Module 09 | OS memory management, paging and pressure mechanisms |
| D — Module 13 | Computer networks and Internet fundamentals: protocols and network metrics |
| D — Module 16 | GPU and AI accelerator architecture: execution and memory internals |
| D — Module 17 | System performance measurement and troubleshooting: profiling and workload-specific measurement |

Module numbers here denote Stage 0 modules, not this module's numbered lesson files. Detailed buses and device interaction remain in Module 07; software/runtime support receives deeper treatment in Module 12. No new prerequisite or passing score is introduced.

### 15.2 Original lesson mastery gate

Score each competency 0 (cannot explain or perform), 1 (guided), or 2 (independent and can explain the result). Do not mark a score until actually demonstrated. Safety and honest evidence are separate mandatory gates. The four independent scenario interpretations in Section 12 satisfy the original scenario assessment only when reasoned correctly and independently.

| Required core competency | Required evidence | Actual score / date / evidence |
|---|---|---|
| Five resource roles | Independent explanations of CPU, GPU, RAM, storage and network adapter | |
| RAM versus storage | Accurate temporary/persistent distinction and example | |
| Capacity versus usage | Accurate interpretation of labels, units and time/scope | |
| Four scenario classifications | Primary relevance, secondary constraint and justified uncertainty for each | |
| Evidence-backed inventory | All five categories investigated; reported values or justified unknowns, correct scope, safe observation | |

- [ ] I can explain the original and complementary conceptual diagrams without treating them as wiring diagrams.
- [ ] I completed the six guided scenarios and independently interpreted the four fresh scenarios.
- [ ] I recorded capacity separately from usage, with original labels and units.
- [ ] I understand why shared GPU memory is not additional installed RAM and why a link rate is not measured application throughput.
- [ ] I can explain why an ordinary resource snapshot does not constitute a benchmark.
- [ ] I independently completed the required inventory or explicitly recorded that live inspection is pending.
- [ ] Every required core competency reached score 2, with actual evidence recorded.
- [ ] Safety and evidence integrity passed; no unresolved violation or fabricated observation.

If live inspection is unavailable, the practical gate remains pending even if supplied reasoning is correct. A justified unknown about an optional field on an investigated system is different from not performing the investigation. If any core competency remains below 2, identify the specific error, revisit the relevant section, repeat with a different case or observation, and record the fresh result. Do not average scores to conceal an unmet requirement.

### 15.3 Learning notes and remediation record

Use the canonical thirteen-field template in `learning-notes.md`, lesson 06. Record the exact source and version/date for externally checkable claims using the module README register (not guessed source details). Include the concept in your own words, three terms, one diagram, expected and actual results with evidence classes, uncertainty, a corrected misconception, independent variation, deferred-depth owner and score. Use official documentation for exact-model specifications when available. Keep sensitive local details private.

| Gap / misconception | Evidence of gap | Focused remediation | Fresh retest / actual outcome |
|---|---|---|---|
| | | | |

### 15.4 Summary and next learning action

The CPU performs general-purpose operations; the GPU performs graphics and suitable parallel computation; RAM supports active working information; storage retains information for later access; the network adapter enables communication. These functional boundaries cooperate and can share resources. Installed capacities, current metrics, advertised capabilities and observed performance are different kinds of claims. Engineering reasoning starts by identifying what is known, how it was established, and what remains uncertain.

The next lesson is `07-peripherals-ports-connectors-and-device-types.md`. It builds on the understanding of resource roles and motherboard interfaces to explain how peripheral devices connect and why connector shape does not prove supported capabilities. Proceed only after satisfying this lesson's actual mastery criteria and the prescribed learning sequence.
