# 02 — Hardware and Operating System Inventory

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Parent category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**Previous file:** `01-capstone-brief-and-system-context.md`  
**Next numbered file:** `03-digital-data-representation-and-instruction-trace.md`

---

## 1. Purpose and learning outcomes

Before investigating performance, installing software or planning an AI workload, an engineer must establish what computing resources are actually exposed to the environment in which the work will run. A hardware and operating system inventory is a structured, time-stamped description of those resources, their identities, capacities, software context and limitations.

In the previous lesson, you defined the investigation's question, scope, authorization, expected outcomes and evidence plan. Now you will execute the **inventory portion** of that plan. You will establish the initial factual system description that later supports the architecture diagram, resource analysis, incident investigation and workstation capacity plan.

An inventory answers questions such as:

- What processor architecture is exposed to the operating system? How many cores and logical CPUs are reported?
- How much system memory is installed, usable and currently available?
- What storage devices are visible, and how much space is available to the intended workspace?
- What graphics or compute devices are visible? Is their memory dedicated, shared or not yet established?
- Which operating system, version, architecture and execution environment are being investigated?
- What can the available tools actually establish, and what remains unknown?

By the end, you should be able to independently collect a minimized inventory using approved read-only tools, interpret topology and resource units, distinguish physical hardware from virtualized resources, reconcile at least two readings, and make a conditional compatibility assessment without inventing performance or hardware claims.

**Scope:** this is a foundational investigation, not a benchmark, hardware purchase decision, full asset-management audit or production capacity certification. You will not install drivers, open the computer, run stress tests, alter firmware or change OS settings. You need no dedicated GPU, paid software or cloud account.

## 2. Prerequisite review and cross-module integration

Use the following previously studied material to refresh specific concepts. Do not repeat entire modules unless an exercise exposes a gap.

| Upstream module | Knowledge to recall | Application in this lesson |
|---|---|---|
| `00-Stage-0-Overview/` | Safe practice, progression and evidence requirements | Confirm permission and applicable assessment policy |
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, software, firmware, system components | Classify inventory fields |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, decimal and binary prefixes | Normalize capacities |
| `04-CPU-Organization-and-Instruction-Execution/` | ISA, cores, registers and instruction execution | Interpret CPU architecture and topology |
| `05-Memory-Architecture-and-Hierarchy/` | Cache, RAM, storage and memory capacity | Distinguish resources and units |
| `06-Storage-Devices-and-Data-Persistence/` | SSD/HDD, device capacity and persistence | Separate device and filesystem capacity |
| `07-Motherboard-Buses-Devices-and-System-Boot/` | Firmware, enumeration, buses, drivers | Explain how the OS discovers devices |
| `08-Operating-Systems-and-Process-Management/` | Kernel, processes, threads and scheduling | Interpret logical CPUs and OS scope |
| `09-Operating-System-Memory-Management/` | Virtual memory, paging and swap | Interpret RAM and swap separately |
| `10-Filesystems-Files-and-Data-Formats/` | Volumes, filesystems and paths | Identify the workspace filesystem |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Shell, paths, read-only commands | Collect evidence safely |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege, privacy and data minimization | Redact identifiers and respect boundaries |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host, guest, virtual CPU, resource allocation | Establish the reporting scope |
| `16-GPU-and-AI-Accelerator-Architecture/` | CPU/GPU, device memory and shared memory | Interpret graphics inventory |
| `17-System-Performance-Measurement-and-Troubleshooting/` | Capacity, utilization, latency and throughput | Avoid treating inventory as a benchmark |
| `18-Developer-Workstation-and-Programming-Readiness/` | OS and interpreter compatibility, tool versions | Evaluate basic environment feasibility |

### 2.1 Entry diagnostic

Before proceeding, answer without notes:

1. Is a CPU core a software thread? What does a logical processor represent?
2. How many bytes are in 1 GB and 1 GiB?
3. Does a file path identify a physical disk directly?
4. Can a VM report a different CPU count from its host?
5. Does an integrated GPU necessarily have separate VRAM?
6. Can an operating system recognize a device even when the required application cannot use it?

If any answer is uncertain, revisit the corresponding row above. Use the charter from file 01; if it does not permit an inspection, do not perform it. Record the gap rather than assuming mastery.

## 3. How hardware becomes an operating system inventory

### 3.1 From physical components to reported resources

A physical computer includes processors, memory, storage, device controllers and interconnections. Firmware initializes hardware during boot and supplies platform information. The OS kernel discovers hardware through platform-specific mechanisms, interfaces with devices using drivers, and manages exposed resources. User-space tools obtain information through kernel interfaces, OS management APIs and sometimes vendor drivers.

```text
Physical platform
  CPU(s) | RAM | storage | GPU | device controllers
                  |
     Firmware / platform information
                  |
       OS kernel and device drivers
                  |
     OS information interfaces / APIs
                  |
    Approved read-only inventory tools
                  |
         Redacted inventory report
```

This is a conceptual reporting path, not a universal boot sequence or physical wiring diagram. Some information is discovered directly by the OS, some originates in firmware, and some is provided by a driver or virtual hardware interface. Firmware is not invoked for every inventory query. A reported field may be missing, rounded, virtualized, stale or inaccurate; the presence of a field is not proof of perfect measurement.

For example, a disk controller presents a storage device, the operating system exposes partitions or logical devices, and the filesystem reports capacity available to paths. A filesystem tool is therefore answering a different question from a physical-device specification.

### 3.2 Distinguish inventory, configuration, availability and performance

| Term | Question | Example (illustrative) |
|---|---|---|
| Inventory | What exists or is exposed? | Eight logical CPUs reported |
| Configuration | How is the resource organized or constrained? | A VM assigned four virtual CPUs |
| Capacity | How much can the resource hold or provide under its definition? | 16 GiB usable RAM |
| Availability | What is accessible at this moment or under this allocation? | 5 GiB estimated available RAM |
| Utilization | How much of a defined resource is used during a sample? | 35% CPU busy in one interval |
| Performance | What rate or delay does a workload achieve? | 20 operations/s at a specified workload |
| Compatibility | Can this hardware/software combination support an intended operation? | A matching architecture and supported runtime |

A machine with more RAM may not execute a CPU-bound program faster. A machine with more CPU cores may not accelerate a single-threaded workload. An installed GPU may not be exposed to a guest or supported by a compute framework. Inventory defines constraints and helps select the next test; it is not evidence of achieved performance.

### 3.3 Hardware recognition is not application readiness

```text
Device physically present (or virtual device provided)
                  |
         Exposed to the OS?
                  |
          Driver functional?
                  |
  Runtime / application supports the device?
                  |
   Permission and resource allocation sufficient?
                  |
       Actual workload verified separately
```

Each step can be true while the next remains false or unknown. For instance, an OS may display an NVIDIA GPU model, while the intended runtime is absent. Conversely, a GPU query command can be missing on a computer that has a GPU. A successful inventory must not turn those unknowns into a claim of compatibility or nonexistence.

## 4. CPU inventory: architecture and topology

### 4.1 What to record

- **Instruction set architecture (ISA):** the machine-level interface defining instructions and their architectural behavior. Examples are x86-64 and AArch64.
- **Microarchitecture:** how a processor implements an ISA internally. The product model helps identify it, but a model string alone does not establish every capability.
- **Socket or package:** a processor installation/package as represented by platform topology. Physical package and socket terminology varies, especially with soldered devices and virtual machines.
- **Physical core:** a hardware execution core; it may contain resources shared between multiple hardware threads.
- **Logical CPU / logical processor:** a schedulable CPU execution context exposed to the OS. A physical core can expose one or several logical CPUs; a VM generally exposes virtual CPUs instead of direct ownership of physical cores.
- **Clock frequency:** cycles per second, commonly GHz. A reported base, maximum or instantaneous frequency is not instructions per second. Record the definition if the value is needed; do not infer frequency from model alone.

### 4.2 Understand cores and threads

Consider a hypothetical uniform processor package with four cores, each exposing two hardware threads.

```text
One processor package
  Core 0 -> logical CPU 0, logical CPU 1
  Core 1 -> logical CPU 2, logical CPU 3
  Core 2 -> logical CPU 4, logical CPU 5
  Core 3 -> logical CPU 6, logical CPU 7
```

The numbering is illustrative; actual logical CPU identifiers and grouping can differ. The OS schedules software threads onto available logical CPUs. Many software threads may exist even when only eight logical CPUs are visible; scheduling determines which execute at a given moment.

For uniform topology with all logical CPUs online:

`logical CPUs = sockets × cores per socket × threads per core`

Worked example: 1 socket × 4 cores/socket × 2 threads/core = 8 logical CPUs. The counts are dimensionless; the factors describe levels of topology. This formula is useful for checking a reported homogeneous configuration, not for forcing heterogeneous, offline, masked or virtual CPU counts to match. Hybrid processors may have cores with different thread counts. In a synthetic CPU with six cores exposing two threads each and four cores exposing one each, there are 10 cores and 6 × 2 + 4 × 1 = 16 logical CPUs, not 20.

A reported count of eight logical CPUs alone cannot tell you whether the underlying hardware has four cores with two threads, eight cores with one thread, a hybrid layout, or a virtual allocation. It also cannot establish an eightfold speedup. Workload parallelism, shared execution resources, scheduling, memory traffic, clock behavior and power limits all matter.

### 4.3 CPU architecture versus OS and program architecture

Record the architecture of the current OS or execution environment separately from the physical CPU architecture where known. Linux may report `x86_64` or `aarch64`; Windows and other tools may use `x64`, `AMD64`, `ARM64` or other labels. These names often refer to related architecture families, but normalize only after establishing what the field represents. A 64-bit-capable CPU does not guarantee a 64-bit OS, and an emulator or translation layer may run some applications built for another ISA. Application bitness, runtime support and dependencies must be checked separately.

A relevant compatibility statement is: “The reported OS architecture matches the application's documented architecture requirement; interpreter availability, OS version support and runtime behavior remain to be verified.” Do not state that all x86-64 or all AArch64 applications will run.

## 5. System memory inventory

### 5.1 Installed, usable, available and free

```text
Installed physical RAM (if known)
  |-- reserved / not exposed to this OS (platform dependent)
  `-- OS-visible usable RAM
        |-- currently occupied by programs, kernel, caches, etc.
        `-- unoccupied pages

Estimated available RAM can include unoccupied pages and
some reclaimable memory. It is not a separate physical bank.
```

- **Installed memory:** physical RAM fitted to the machine (or a manufacturer/firmware-reported amount). A guest may report virtual memory allocation instead, so do not relabel guest memory as physically installed RAM.
- **Usable or visible memory:** capacity that the OS recognizes as usable system RAM. Platform reservations, hardware mapping and virtualization may make this differ from installed RAM.
- **Free memory:** memory not currently in use according to the tool's definition.
- **Available memory:** an estimate of memory usable for additional work under the platform's accounting rules. On modern Linux, the `available` estimate includes certain reclaimable memory rather than just free pages.
- **Swap/pagefile:** backing space that supports virtual memory management. It is not additional physical RAM. Its configured size and current usage are separate inventory fields.
- **Memory pressure:** the difficulty of satisfying memory demand, not a capacity value. macOS Activity Monitor presents pressure using several signals; a large cache or low free memory alone is not proof of a problem.

Example (synthetic): 16 GiB physically installed and 15.5 GiB OS-visible, 1 GiB free and 5 GiB estimated available. Installed minus visible is 0.5 GiB; the actual cause of that difference is unknown unless additional evidence identifies it. Available minus free is 4 GiB in this example; that difference does not mean a separately installed 4 GiB memory device. Nor does 5 GiB available guarantee any single 5 GiB allocation will succeed. Process limits, address space, contention and other constraints may apply.

### 5.2 Capacity calculation

If total usable RAM is 16 GiB and estimated available RAM is 6 GiB:

`available fraction (%) = estimated available RAM / usable RAM × 100`

`= 6 GiB / 16 GiB × 100 = 37.5%`.

The units cancel. The purpose is to summarize one snapshot using consistent definitions, not to measure application usage. The complement, 62.5%, is not necessarily the percentage occupied exclusively by applications. Time, accounting method, cache, reserves and other workloads affect the value. Do not compare a macOS pressure graph directly with a Linux available-memory percentage as though they measured the same thing.

## 6. Storage device and filesystem inventory

### 6.1 Different layers, different capacities

A physical storage device may be an SSD or HDD. Its controller exposes logical blocks. A partition divides device address space; a volume may be assembled from one or more partitions or other logical storage layers. A filesystem organizes file names, directories, metadata and allocation. The intended workspace is a directory on a filesystem, which may be local, remote, virtual or shared.

```text
Storage device(s) / virtual disk(s)
           |
  Partitions or logical storage layers (optional)
           |
        Volume / filesystem
           |
    Mount point or drive/path namespace
           |
      Authorized workspace directory
```

The diagram is deliberately simplified. A filesystem can occupy a device directly; storage pools and virtual disks need not follow a one-device-to-one-volume model. The same underlying space may appear in multiple logical views. Never add all listed partition and parent-device sizes as if each represented independent capacity.

Record, where safely observable:

| Field | Meaning | Caution |
|---|---|---|
| Device type/model | Broad identity of visible storage | Virtual devices may not expose physical technology |
| Marketed capacity | Manufacturer-rated capacity for exact model, if known | A specification is not a measurement of local free space |
| Exposed block-device size | Logical size reported for a device | May be virtual or thin-provisioned |
| Filesystem capacity | Space represented by the filesystem's accounting | May differ from device size |
| Available filesystem space | Space reported available to the workspace under tool semantics | Quotas, snapshots and reserved space may affect actual writable space |
| Workspace alias | Which filesystem/path the result concerns | Do not publish personal paths or network shares |

Capacity is not latency, throughput or durability. An SSD with 512 GB marketed capacity cannot be assumed to sustain a particular MB/s rate. A filesystem having free space does not prove the current account can write anywhere, nor does it demonstrate the reliability of the storage device.

### 6.2 Decimal and binary units

| Decimal unit | Exact bytes | Binary unit | Exact bytes |
|---|---:|---|---:|
| 1 kB | 1,000 | 1 KiB | 1,024 |
| 1 MB | 1,000,000 | 1 MiB | 1,048,576 |
| 1 GB | 1,000,000,000 | 1 GiB | 1,073,741,824 |
| 1 TB | 1,000,000,000,000 | 1 TiB | 1,099,511,627,776 |

A decimal GB is not a binary GiB. Some displays use `GB` or `G` for quantities scaled by powers of 1024. Preserve the original display label and identify the documented scaling convention before normalizing it. In GNU `df -h`, the human-readable scaling uses powers of 1024; GNU `df -H` uses powers of 1000. Rounded values cannot be converted back into exact original byte counts. Where available and needed, use a byte-reporting option instead of reversing a rounded display.

### 6.3 Worked conversion: marketed 512 GB SSD

**Purpose:** compare the manufacturer's decimal device capacity with a binary capacity display.

Let `D` be capacity in decimal GB and `B` capacity in bytes.

1. Convert to bytes: `B = D × 10^9`.
2. Convert bytes to GiB: `GiB = B / 2^30`.
3. Substitute: `512 × 1,000,000,000 = 512,000,000,000 bytes`.
4. Divide by `1,073,741,824`: `512,000,000,000 / 1,073,741,824 ≈ 476.84 GiB`.

Both 512 GB and approximately 476.84 GiB describe the same assumed byte count. No storage has disappeared because of the unit conversion.

Suppose a filesystem on that device reports 450 GiB total and 180 GiB available. It exposes a smaller capacity than the whole marketed device (about 26.84 GiB difference under these assumptions). Other partitions, metadata, reservations or different storage arrangements may explain the difference; do not assign exact causes without evidence.

`available fraction = 180 / 450 × 100 = 40%`.

The other 60% is not necessarily ordinary user files. Reserved blocks and filesystem accounting can mean total minus available differs from the reported used amount. The 180 GiB value describes current filesystem availability, not the entire device and not a guarantee of space available under every quota.

### 6.4 Reverse conversion

If a byte count equals 16 GiB, the decimal equivalent is:

`16 × 2^30 = 17,179,869,184 bytes`.

`17,179,869,184 / 10^9 ≈ 17.18 GB`.

Use this to compare quantities expressed in different units, not to claim a product sold as “16 GB RAM” always has a particular number of bytes without checking the reporting convention.

## 7. GPU inventory and compatibility awareness

### 7.1 What to identify

A GPU is a processor designed to perform many operations in parallel. A discrete GPU commonly has its own device memory; an integrated GPU commonly uses system memory, sometimes with reserved portions. Unified-memory systems, accelerators and virtual GPU configurations have implementation-specific behavior. These descriptions are typical, not universal.

Record each visible GPU separately: broad vendor/model, integrated/discrete/virtual/unknown, device-memory value and definition if available, shared-memory value or arrangement, driver version if available, and current environment scope. Distinguish a device's reported total memory from allocated or free memory. Avoid collecting device serials, UUIDs, bus addresses or unrelated process lists.

```text
Typical discrete GPU                 Typical shared-memory design

CPU <-> system RAM                   CPU ----+
   |                                         | shared memory system
interconnect                         GPU ----+
   |
GPU <-> device memory
```

The diagrams are conceptual. They do not establish the actual hardware topology or memory sharing rules of your machine. The discrete case can also access some host memory subject to software and hardware constraints.

### 7.2 Why shared GPU memory is not additional RAM

Suppose an illustrative computer reports 16 GiB system RAM and a shared GPU memory limit of 8 GiB. Do not add the two to obtain 24 GiB of physical RAM. The shared GPU memory draws from system resources, and a reported maximum does not imply that the full amount is currently allocated or guaranteed available. Conversely, do not automatically subtract the entire 8 GiB from the OS-visible RAM; determine whether the field is a limit, reservation or current allocation.

If a discrete GPU has 8 GiB dedicated VRAM and the machine has 16 GiB host RAM, the pools have different access and allocation semantics. You cannot assume a 10 GiB device allocation fits by adding them. Offloading or managed memory may be possible with appropriate hardware and software, but that is a separate compatibility and workload question.

### 7.3 Device support versus demonstrated access

An approved local GPU inventory tool may report a driver version and device memory. It does not establish that a particular machine learning library is installed, that a model can fit or that a workload performs well. For NVIDIA's `nvidia-smi`, the CUDA Version field in the ordinary summary describes a CUDA version supported by the driver, not proof that a CUDA toolkit of that version is installed. Later curriculum files address workload feasibility and runtime verification; do not install a toolkit here merely to fill an inventory field.

A missing GPU panel or unsupported query may indicate no exposed GPU, an unsupported driver/device combination, restricted access or an unavailable tool. Record what happened. Do not replace missing data with 0, or assume an integrated GPU lacks all compute capability.

## 8. Operating system and execution-environment inventory

### 8.1 Record the software context

The OS manages resources and provides interfaces to applications. Its product/distribution name, edition (where applicable), release/version, build or kernel release and architecture help establish software compatibility. An OS release and kernel release are different fields. A Linux distribution version identifies a distribution release; `uname -r` reports the running kernel release, which can differ across installations of the same distribution. For Windows, record the displayed edition/version/build where available; on macOS record the macOS version. Do not collect product keys, activation IDs, registered owners or machine names.

Also record the shell or GUI used, relevant tool version where accessible, the current environment alias, and observation time with timezone. A missing version option should be recorded as not observed; it is not a reason to upgrade the tool.

### 8.2 Host, guest, container and remote scope

```text
Physical host resources
     |
     +-- Native host OS and processes
     |
     +-- Virtual machine: guest OS sees allocated virtual devices
     |        `-- Guest applications
     |
     `-- Container environment: processes share relevant host kernel
              and may be constrained by resource policies
```

This diagram compares possible arrangements, not simultaneous configurations required on your device. A remote session observes the remote environment, not the laptop used to connect. A WSL distribution reports a Linux environment; WSL 2 runs a Linux kernel in a managed VM, while WSL 1 uses a different implementation. Do not infer Windows host capacity from its Linux outputs. Containers may expose host-like CPU or memory information even when resource controls restrict workloads.

Example (synthetic): a host has 16 logical CPUs and 32 GiB RAM. A VM reports four vCPUs and 8 GiB memory. The VM's observations do not prove that the host has only four physical cores or 8 GiB RAM. A vCPU is an execution context scheduled by virtualization software, not necessarily a dedicated physical core. A virtual disk's logical size is not necessarily the amount currently consumed on physical storage.

A second supplied example: a container exposes eight logical CPUs but has a CPU bandwidth limit equivalent to two CPU units over its configured period and a 4 GiB memory ceiling. Eight visible logical CPUs do not imply eight CPU-equivalents of sustained execution. The limit is not a reservation or proof of achieved throughput; parent limits, scheduling and contention may further constrain it. For this lesson use the supplied policy or owner-approved configuration summary; do not inspect unrelated cgroups or change resource settings.

Use one of these scope labels on every record: `native host`, `VM guest`, `WSL environment`, `container`, `remote environment (specify type if known)`, or `unknown`. If uncertain, ask the authorized system owner or record the scope limitation. Never attempt to discover host information outside your authorization.

## 9. Guided practical investigation — collect a safe inventory

**Objective:** produce an inventory of the system described by your charter in file 01, with clearly identified sources, units, scope and unknowns. This is a lesson-level guided investigation; Project 1 will require a fresh independent application.

**Required resources:** one authorized computing environment, an existing GUI or terminal and a private notes file or paper. Calculator optional. Dedicated GPU, administrator access, new tools, Internet and paid services are not required.

### 9.1 Admission and stop conditions

1. Read your charter. Confirm permission for local read-only inspection. On a managed device, follow the owner's policy; ownership of an account alone does not authorize all system inspection.
2. Select a new private workspace with synthetic material only; confirm that the intended path is on a permitted filesystem. If saving notes is not authorized, use paper or the supplied profile.
3. Work under an ordinary account. Never use `sudo`, administrator elevation, remote system queries or permission bypass to complete a field.
4. Collect only the relevant fields. Do not export full system reports, all environment variables, full device listings containing identifiers, network configurations, real credentials or screenshots of unrelated windows.
5. If a tool is absent, hangs, errors, reports restricted access or attempts a change, stop that step. Note the error category without private identifiers. Use an approved GUI alternative or mark the field unknown.
6. Do not change firmware, CPU settings, power profiles, drivers, partitions, swap, permissions, security controls or resource quotas. Do not run stress tests or intentionally fill memory/disk. No purchase, account creation or cloud provisioning is required.

### 9.2 Choose only your platform's procedure

Do not execute all three platform sections. The commands are examples for their stated environments. First read local help where necessary, then run commands one at a time. A shell command's zero exit status indicates its reported execution outcome, not that every requested field is complete or correct. Capture native exit status immediately after the command where needed (`echo $?` in a POSIX-like shell; `$LASTEXITCODE` in PowerShell for native programs). PowerShell cmdlet errors should be inspected as cmdlet errors; do not use `$LASTEXITCODE` to certify cmdlet success.

GUI evidence may be transcribed into a table rather than captured in a screenshot. Record displayed labels, version context and time. Menu labels and fields vary by OS release, device and permissions.

### 9.3 Linux — approved terminal route

First verify the workspace locally. Do not publish the actual path.

```sh
pwd
```

Record the path alias `lab-workspace`. Then collect OS architecture, kernel release and distribution information separately:

```sh
uname -m
uname -r
```

For a Linux system with `/etc/os-release`, use an existing text viewer or read only the relevant distribution identity fields:

```sh
grep -E '^(PRETTY_NAME|ID|VERSION_ID)=' /etc/os-release
```

`PRETTY_NAME` is a human-readable distribution name where supplied; `ID` and `VERSION_ID` can identify its family and release. Missing fields do not prove the OS is invalid. Do not run plain `uname -a` for this exercise because it can include a host name.

**CPU:**

```sh
lscpu
lscpu --version
```

From `lscpu`, record architecture, broad model, CPU(s), online CPU count where shown, socket(s), core(s) per socket and thread(s) per core when meaningful. Labels differ by version and platform. Review the output locally and transcribe only the necessary fields. Do not interpret guest topology as physical host topology. A CPU count may include offline CPUs; distinguish total and online fields rather than conflating them.

**RAM and swap:**

```sh
free -h
free -b
free --version
```

`-h` gives rounded human-readable sizes; `-b` requests byte-scaled output. Read the `Mem` row's total, free and available values. The `Swap` row describes swap separately. The meaning of used/cached fields varies with tool version. `free` does not establish physical DIMM installation or per-container allocatable capacity. If installed RAM is not established through authorized information, mark it unknown. Do not read privileged firmware tables to obtain it.

**Storage:**

```sh
df -h .
df -B1 .
df --version
```

The dot denotes the current directory. `df` reports the filesystem that contains the workspace, not the size of the underlying SSD. On GNU `df`, `-B1` requests byte-scaled block statistics; it does not measure the exact bytes of each file. Record capacity and available space, and the command's unit convention. Redact the filesystem source and mount path if they identify the host or a private path. If the workspace is a remote mount and inspection is not permitted, stop rather than query it.

If your charter permits local block-device inspection and `lsblk` is already installed, use the optional read-only query below:

```sh
lsblk -b -o TYPE,SIZE,MODEL
lsblk --version
```

`-b` requests bytes, and `-o` selects only the listed columns. This may show disk, partition, loop or other logical devices; it may show the same storage through several layers. Transcribe only the authorized device's broad model, type and size when the association is known. Blank model fields or unavailable devices remain unknown. Do not guess which device backs an overlay filesystem. Do not run partition editors, filesystem repair tools or commands that read raw device contents.

**GPU:** if the device has a supported NVIDIA driver and `nvidia-smi` is already installed and approved, check its local help, then optionally run:

```sh
nvidia-smi --help-query-gpu
nvidia-smi --query-gpu=name,driver_version,memory.total,memory.used --format=csv
```

Use only supported fields. Record the printed units (commonly MiB for these fields), device name, driver version and memory definition; omit identifiers. On unsupported systems or integrated GPUs, fields may be unavailable. Do not run clock, power, reset, persistence, compute-mode or other configuration-changing options. For other vendors use existing approved graphical system information or an already-supported read-only tool; otherwise leave GPU type/memory unknown. No need to install a vendor utility. If authorized device evidence identifies shared memory, record that arrangement instead of an invented dedicated VRAM number.

**Interpretation:** Linux may expose information about virtual devices or host-like resources inside containers; state that limitation. If the exact physical machine is unknown, retain the OS-scoped observations without extrapolating.

### 9.4 Windows — approved GUI and PowerShell route

For a beginner, the built-in GUI is sufficient for many fields. Use ordinary permissions.

1. Open **Settings → System → About** (or the corresponding About page). Record processor model, installed RAM (and usable amount if shown), system type, Windows edition, version and OS build. Do not copy device name, device ID, product ID or account information.
2. Open **Task Manager → Performance → CPU**. Record displayed sockets, cores and logical processors; distinguish base speed from live speed if noted. A missing topology field is unknown. Do not end any process.
3. Under **Memory**, record total/usable as displayed, available and hardware-reserved fields if present. Keep installed and OS-visible values separate. Do not equate committed virtual memory with installed RAM.
4. Under **Disk**, if available, identify relevant disk type/model and capacity. Use File Explorer's drive properties or Storage settings to obtain capacity and available space for the workspace volume. Do not assume all volumes correspond one-to-one to physical disks. Do not run cleanup or optimization actions.
5. Under **GPU**, when supported, record model, dedicated and shared GPU memory labels, and driver version if displayed. A shared limit is not extra physical RAM. If the panel is missing, do not infer that there is no GPU.

Optional PowerShell confirmation, run locally without remoting or elevation:

```powershell
Get-Location
Get-CimInstance -ClassName Win32_Processor |
    Select-Object Name,NumberOfCores,NumberOfLogicalProcessors
```

Each returned processor instance has its own reported counts. On a system with multiple instances, distinguish per-instance and aggregate counts; do not assume there is only one row. The selected properties avoid identifiers such as ProcessorId. The command reports Windows management-provider data, not an independent physical hardware measurement.

For OS release and architecture, the following selected fields can supplement the GUI if supported:

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber,OSArchitecture
$PSVersionTable.PSVersion
```

Record the displayed architecture and version. Use the GUI's product release field separately if needed. The PowerShell version expression describes the current shell; it does not establish the OS build. A CIM error or missing property means that field is not established using this route; use an authorized GUI reading or note the limitation.

Use the same optional NVIDIA query in a supported PowerShell environment if already installed. Do not assume `nvidia-smi` is installed merely because Task Manager displays a GPU. Use `Get-Command nvidia-smi` locally if necessary to check command resolution; do not publish executable paths.

### 9.5 macOS — approved GUI and terminal route

1. Choose **Apple menu → About This Mac**, or the corresponding About view in System Settings. Record chip/processor family, displayed memory and macOS version. Do not copy the serial number.
2. Use **System Information** (System Report from About or the corresponding system settings view) to inspect the relevant Hardware and Graphics/Displays fields. Record the reported CPU core count and GPU description where available. Do not export a full report, which may include hardware and network identifiers. Do not infer a logical CPU count from a physical-core field.
3. Open **Activity Monitor → Memory**. Record physical memory and selected memory fields with their exact labels. Use the memory pressure indication for context, not as a numeric equivalent of Linux `available`. If no directly comparable available-memory field exists, explicitly say so. Swap used is distinct from physical memory.
4. Use the Storage view in System Settings or the workspace filesystem's displayed information to record available capacity. APFS volumes may share space in a container; available storage can have platform-specific definitions including purgeable space. Do not sum volume free-space figures indiscriminately.
5. For Apple silicon systems, record unified memory when identified by the platform. Do not treat the whole unified-memory capacity as guaranteed dedicated GPU VRAM. On other systems, use the actual graphics fields and document missing values.

Optional terminal confirmation in an approved workspace:

```sh
pwd
uname -m
uname -r
df -h .
```

`uname -m` describes the architecture reported in the current execution context; translation can affect what a process sees. Compare with the physical chip description rather than assuming they are identical. macOS `df` is not GNU `df`; do not assume the Linux `-B1` option or `--version` exists. Inspect local `man df` for the version-specific scaling definition. Use the reported units and preserve rounding. Record the macOS release from About separately from the Darwin kernel release.

### 9.6 Cross-platform comparison

| Information | Linux | Windows | macOS |
|---|---|---|---|
| OS release | `/etc/os-release` selected fields | About / selected CIM fields | About This Mac |
| Kernel/build | `uname -r` | OS build in About / CIM | `uname -r` for Darwin kernel |
| CPU architecture | `uname -m`, `lscpu` | System type, CIM OS architecture | Chip description plus `uname -m` context |
| CPU topology | `lscpu` | Task Manager / selected CIM CPU fields | System Information where reported |
| System RAM | `free -h`, `free -b` (OS-visible) | About and Task Manager | About and Activity Monitor |
| Workspace filesystem | `df -h .`, GNU `df -B1 .` | Relevant drive/volume properties | Storage view / `df -h .` |
| GPU | Approved supported vendor tool | Task Manager or supported vendor tool | Graphics/Displays or approved existing tool |
| Tool version | Local tool version options | PowerShell version; GUI/OS context | OS build and local help/tool context |

Do not force all platforms to provide identical fields. If an OS-specific metric is unavailable, retain the original metric definition and mark the normalized field not observed. Each procedure should be chosen for the actual environment, not the OS you hope to study later.

## 10. Worked inventory example — supplied synthetic profile S1

The following profile is supplied for reasoning. It is **not** a measurement of your computer and has no real manufacturer model. All profile values are `SUP`; derived quantities are `CALC`. No execution output is implied.

| Field | Supplied value | Interpretation / limitation |
|---|---|---|
| CPU logical processors | 8 | Physical core count and sockets not supplied |
| CPU architecture/model | Not supplied | Application ISA compatibility cannot be established |
| Installed physical RAM | Not supplied | Do not infer from usable RAM |
| OS-visible usable RAM | 16 GiB | Not current available memory |
| Available RAM | Not supplied | No memory availability assessment yet |
| Storage device | SSD, marketed 512 GB | Synthetic rated capacity, not observed byte count |
| Workspace volume capacity | 450 GiB | Logical volume, not whole SSD |
| Workspace available space | 180 GiB | Availability at the supplied snapshot; quota unknown |
| GPU | Integrated | Shared-memory arrangement to be considered; no separate VRAM reported |
| Dedicated GPU memory | Not separately reported | Not zero unless established; no assumption of a fixed pool |
| OS version, scope, tool versions | Not supplied | Cannot establish real software or host compatibility |

### 10.1 Reconciliation 1 — storage capacity

As calculated in Section 6, 512 GB = 512,000,000,000 bytes ≈ 476.84 GiB. The difference between the decimal value 512 and binary value 476.84 is a unit issue, not evidence of lost bytes. The difference between 476.84 GiB rated whole-device capacity and 450 GiB volume capacity concerns different storage layers, potentially partitions, metadata or reservations. Exact attribution is unsupported. The 180 GiB value is the available portion of the volume, about 40% of reported total. Report these three distinct quantities without treating them as a contradiction.

### 10.2 Reconciliation 2 — CPU and GPU information

Eight logical CPUs could describe several physical or virtual configurations. Without core/socket counts and scope, the correct physical-core count is unknown. If the integrated GPU uses shared memory, a reported graphics-memory limit must not be added to the 16 GiB usable system RAM. No dedicated amount or actual current graphics allocation is supplied. Thus neither dedicated VRAM capacity nor a precise amount of CPU-available memory can be calculated from this profile.

### 10.3 Basic compatibility decision

Consider a hypothetical CPU-only teaching utility requiring 64-bit OS support, 2 GiB of available system memory and 1 GiB of available workspace storage. These are illustrative requirements, not a real application's published specifications.

| Requirement | S1 evidence | Decision |
|---|---|---|
| Supported 64-bit OS and architecture | Unknown | Pending |
| 2 GiB currently available RAM | Only usable total supplied | Pending |
| 1 GiB workspace storage | 180 GiB reported available | Preliminary capacity screen passes; quota/permission unverified |
| GPU | Not required | Not applicable to this workload |

Overall compatibility remains **unverified**. The available storage check is useful, but a required unknown prevents an unconditional pass. No benchmarking or application execution is authorized by this exercise alone.

## 11. Your inventory record and evidence documentation

### 11.1 Complete your own inventory

Choose a private system alias such as `lab-device-A`; reuse the authorized scope from your charter. Record observation time, timezone, actual OS/shell and tool versions. The alias must not encode your username, employer, machine name or serial number. Use the following table as a template, not completed evidence.

| Field | Value | Original unit / definition | Scope | Source or procedure | Time | Evidence ID / type | Limitation |
|---|---|---|---|---|---|---|---|
| CPU model/ISA | — | model / architecture | — | — | — | — | — |
| Sockets or packages | — | reported topology | — | — | — | — | — |
| Cores | — | physical or exposed topology | — | — | — | — | — |
| Logical CPUs / online CPUs | — | count and definition | — | — | — | — | — |
| Installed RAM | — | bytes / displayed unit | — | — | — | — | — |
| OS-visible RAM | — | bytes / displayed unit | — | — | — | — | — |
| Free / available RAM | — | separate tool definitions | — | — | — | — | — |
| Swap / pagefile (if observed) | — | total or used, label separately | — | — | — | — | — |
| Storage device type/model/size | — | reported device or rated capacity | — | — | — | — | — |
| Workspace filesystem capacity | — | capacity and scale | — | — | — | — | — |
| Workspace filesystem available | — | availability and scale | — | — | — | — | — |
| GPU model/type | — | discrete/shared/virtual/unknown | — | — | — | — | — |
| GPU memory | — | dedicated/shared/used/limit | — | — | — | — | — |
| GPU driver version | — | version | — | — | — | — | — |
| OS product/edition/version | — | name and release | — | — | — | — | — |
| OS build/kernel | — | exact relevant version | — | — | — | — | — |
| OS / execution architecture | — | reported context | — | — | — | — | — |
| Host/guest/container status | — | scope | — | — | — | — | — |
| Relevant tool versions | — | version per tool | — | — | — | — | — |

For multiple devices or fields containing several quantities, expand the corresponding rows. Do not combine values of different types into a single unlabeled number. If you use another approved tool, preserve its definition and unit.

### 11.2 Evidence labels and missing-value discipline

Use the same labels established by the module roadmap and file 01:

| Label | Meaning | Example for inventory |
|---|---|---|
| OBS | Direct observation | GUI displays eight logical CPUs |
| RUN | Actual executed command and outcome | `free -b` completed; sanitized result recorded |
| SUP | Supplied diagnostic or inventory record | S1 reports 16 GiB usable RAM |
| SYN | Authored synthetic scenario | A hypothetical 4-vCPU VM |
| SIM | Controlled simulation/model | An explicitly simulated resource allocation |
| CALC | Derived arithmetic | 512 GB ≈ 476.84 GiB |
| EST | Estimate with assumptions | Planning headroom under stated workload |
| EXP | Expected outcome, not observed | A supported tool is expected to display a CPU count |
| REF | Sourced specification | Documented capacity of an exact hardware model, if obtained |
| REV | Reviewer-confirmed conclusion | Reviewer confirms a scope-limited interpretation |

An observed tool reading is evidence of what the tool reported, not guaranteed proof of physical hardware. Link a `CALC` to its input evidence IDs. A synthetic example never becomes `RUN` because you copy its values into your worksheet. Use `not observed`, `not reported`, `unsupported`, `permission denied`, `not applicable (reason)` or `unknown (reason)` as appropriate. Zero is valid only when evidence establishes a zero quantity under a defined metric.

Record a minimal evidence entry per procedure: ID, type, time/scope, command or GUI field, sanitized output and units, interpretation, limitation/redaction, linked inventory requirement. If a command was run, retain its observed exit status where meaningful. For a GUI, record the panel/label rather than inventing an exit status. No unredacted output needs to be uploaded.

### 11.3 Reconcile at least two readings

For each reconciliation:

1. State the two readings, their evidence IDs and timestamps.
2. Check whether they refer to the same resource and scope.
3. Check whether they use the same unit, rounding convention and metric definition.
4. Normalize units only when the convention is known.
5. Compare equivalent quantities or explain why they are not equivalent.
6. Identify plausible reasons for differences and distinguish supported explanations from hypotheses.
7. State whether the issue is resolved, partially resolved or unknown, and identify a safe next observation if necessary.

Possible pairs: marketed SSD and exposed device size; device size and filesystem capacity; installed versus OS-visible RAM; free versus available RAM; Task Manager topology versus CIM topology; host versus guest CPU count (only when both are authorized); shared GPU memory versus system RAM. A reconciliation may demonstrate agreement rather than disagreement. If a second source is not available, explain the limitation and use S1 for conceptual practice; do not fabricate a second measurement.

### 11.4 Submit a concise inventory report

Your private report should include:

- Investigation objective, authorization basis and scope alias from file 01.
- OS/version and tool context, observation timestamp(s), and the inventory table.
- At least two reconciliation records with calculations where relevant.
- Explicit unknowns, failed or unavailable tool records and safe next observations.
- A simple conditional compatibility check for a small supplied or hypothetical workload; distinguish requirements from observations.
- A brief conclusion explaining what the evidence establishes and what cannot yet be established (performance, workload success, physical host capacity, or actual GPU compute compatibility).
- Redaction and completion checklist. Keep only necessary synthetic notes, confirm no settings were changed and close any panels or terminals opened solely for this lesson. Do not delete existing files or unrelated resources.

Store it in your existing authorized capstone evidence workspace. Suggested artifact names or IDs are documentation aids only; do not change the original curriculum tree. When hardware or live access is unavailable, submit a supplied-profile analysis and mark the live inventory execution objective pending. This route supports conceptual understanding but does not demonstrate actual command or GUI inspection proficiency.

## 12. Troubleshooting and engineering trade-offs

### 12.1 Common misconceptions and safe responses

| Observation or mistake | Correct interpretation / safe response |
|---|---|
| `lscpu` shows 8 CPUs, so there are 8 physical cores | Check topology and environment; record unknown if core count is not established |
| CPU speed is 3 GHz, so it executes 3 billion instructions/s | Cycles and completed instructions are different; workload and microarchitecture determine achieved rate |
| 512 GB SSD displays about 477 GiB, so 35 GB is missing | Normalize units; the same byte count is represented differently |
| 450 GiB filesystem must be a 450 GiB physical disk | Identify storage layers and scope; a filesystem is a logical view |
| RAM is almost all used, so memory is failing | Inspect defined availability/pressure and workload context; no single snapshot proves failure |
| The GPU has 8 GiB shared memory, so add it to RAM | Shared system memory is not a second physical bank |
| GPU utility is missing, so no GPU exists | Tool availability is not hardware availability; use approved alternative or mark unknown |
| OS reports a GPU, so CUDA/ML runtime works | Check documented compatibility and actual runtime later; do not install here |
| VM reports 4 CPUs, so host has 4 cores | Guest allocation and host topology differ |
| Tool output is inconsistent, so change settings | Compare scope, units, time and definitions; document disagreement and escalate if needed |
| Command succeeds but field is blank | Command completion is not complete evidence; record field as not reported |

If a reported field changes between two snapshots, the difference may be real (for instance available RAM or filesystem space), not an error. Use close timestamps and comparable workloads, but do not force the machine into an artificial idle state by terminating other applications or services. When a capacity field changes unexpectedly, verify that you are querying the same environment before proposing a hardware fault.

### 12.2 Trade-offs and industry relevance

| Trade-off | Engineering reasoning |
|---|---|
| Detailed collection versus privacy | A narrow field selection provides relevant context with less exposure than a complete diagnostic export |
| Precision versus convenience | Byte-scaled values support accurate calculations; rounded human-readable values are easier to read but less precise |
| Cross-platform consistency versus semantic accuracy | Normalize units, but retain different metric definitions instead of pretending they are equivalent |
| Capacity versus cost | More capacity can improve feasibility, but an inventory cannot justify an upgrade without workload requirements |
| Hardware capability versus software support | A device can be present yet unavailable to an application; support must be checked across the stack |
| Live evidence versus supplied cases | Live observations establish inspection proficiency; supplied cases allow safe reasoning when hardware is absent |

Real-world software engineering uses OS and architecture inventories to select compatible binaries and runtimes. Data engineering uses memory and storage inventories to screen dataset feasibility. SRE and platform engineering use topology and environment scope to interpret telemetry and investigate configuration drift. AI engineering uses host RAM, device memory, driver and runtime information to screen possible workloads before measurement. These applications use more sophisticated methods later in the curriculum; this lesson establishes the foundational vocabulary and trustworthy initial evidence.

## 13. Independent practice and reasoning exercises

Attempt these without copying the worked examples. Keep calculations, assumptions and explanations. Answers are separated below; use them only after submitting your first attempt for self-review. These are formative exercises, not the final Stage 0 assessment.

### Exercise A — new supplied inventory S2

Synthetic profile: the OS-visible RAM is 24 GiB; a platform record reports 32 GiB installed on the same native host. Eight GiB of RAM is estimated available. A 1 TB decimal SSD has a workspace volume of 800 GiB, with 300 GiB available. The CPU tool reports 12 logical CPUs but no core count. An integrated GPU has a displayed shared-memory limit of 10 GiB and no separately reported dedicated memory.

1. Convert the SSD's rated capacity to GiB, showing the exact byte count and formula.
2. Calculate available filesystem space as a percentage of reported total.
3. Calculate the difference between installed and visible RAM, and the available fraction of visible RAM. Can you identify the actual cause of the difference?
4. Explain whether 12 logical CPUs means 12 physical cores.
5. Explain why the shared-memory limit does not increase the total physical memory to 42 GiB.
6. Identify two missing facts necessary to assess a particular GPU computation library's compatibility.

### Exercise B — topology and virtualization

A hypothetical native host reports two uniform CPU packages, each with six cores and two threads per core, all online. A guest VM reports six vCPUs and 10 GiB usable RAM. A container inside the guest has a supplied memory limit of 3 GiB.

Calculate host logical CPUs. State whether the guest has six dedicated physical cores, and whether an application in the container can assume that all 10 GiB guest RAM is allocatable. State the appropriate scope for each reading and the extra evidence required for an actual workload decision.

### Exercise C — inventory disagreement

A storage specification states 256 GB. A tool displays a 220 GiB filesystem and another reports 90 GiB available. A colleague concludes that the missing space proves SSD failure. Calculate the binary equivalent and availability fraction, then give two plausible non-failure explanations and one safe way to narrow the uncertainty. Do not diagnose a specific fault from these values alone.

### Exercise D — independent live inventory

Use a fresh authorized scope or a fresh observation of the existing authorized environment, without copying your guided table. Choose the appropriate tools and explain each choice. Record at least the CPU architecture/topology, usable RAM, available-memory field or explicit limitation, workspace filesystem capacity/availability, GPU availability/type where established, OS release, environment scope and tool context. Record installed RAM/device sizes where legitimately available or mark unknown with reasons. Produce two reconciliations, one conditional compatibility conclusion and a redacted evidence register. Do not use a live environment if the charter fails. If blocked, practice on S2 and leave the live objective pending.

<details>
<summary>Worked answers for formative exercises A–C (open after your attempt)</summary>

**A.** 1 TB = 10^12 bytes. Divide by 2^30: approximately 931.32 GiB. The volume's available fraction is 300 / 800 × 100 = 37.5%. Installed minus visible is 32 − 24 = 8 GiB. Available fraction is 8 / 24 × 100 ≈ 33.33%. A reservation or OS/platform constraint is plausible, but the supplied fields do not establish the cause. Twelve logical CPUs alone do not establish physical-core count. The 10 GiB shared limit describes possible use of system memory under its accounting rules; do not add it to 32 GiB installed. Compatibility needs the specific GPU model/capabilities and the intended library's supported device, OS, driver and runtime requirements (among other constraints).

**B.** 2 × 6 × 2 = 24 host logical CPUs under the stated uniform topology. The six guest vCPUs are virtual execution contexts, not proof of six dedicated physical cores. The container's supplied 3 GiB ceiling is a stricter constraint than the guest's 10 GiB reported memory; usable capacity can also be reduced by existing consumption and parent policy. Host, guest and container values belong to three distinct scopes. Check actual authorized allocation policy, workload requirements and measured behavior later; no performance conclusion follows from these numbers alone.

**C.** 256 × 10^9 / 2^30 ≈ 238.42 GiB rated capacity. Availability fraction = 90 / 220 × 100 ≈ 40.91%. Different partitions or reserved/metadata space are plausible explanations of the filesystem/device difference. A virtual or layered storage view could also differ from the physical device specification. Compare a permitted device-size reading to the volume's capacity and confirm whether the workspace resides on that device. The actual reason is unknown; no failure is established. Do not modify partitions or run intrusive tests.

**D.** No fixed output exists. Compare your own evidence against the checklist in Section 14. A correct live result must come from actual execution/observation, not these sample answers.

</details>

## 14. Mastery verification and completion checklist

This lesson has a foundational mastery check, not a new numerical stage-level passing threshold. The module's later project rubric and final assessments remain separate. Apply actual upstream policies when available.

### 14.1 Conceptual verification

Without notes, explain:

- How firmware, the kernel, drivers and OS interfaces contribute to inventory reporting.
- ISA versus CPU model, physical core versus logical CPU, and why virtual CPUs are not necessarily dedicated cores.
- Installed, usable, free and available RAM; why swap is not physical RAM.
- Device capacity versus filesystem capacity versus available space; demonstrate a new decimal/binary conversion.
- Dedicated versus shared GPU memory and why shared memory is not additive to system RAM.
- How OS release, architecture, drivers and runtime support affect compatibility.
- Why a snapshot of inventory does not establish utilization, bottlenecks or achieved performance.
- Why missing information must be marked unknown, and how you would obtain it safely if authorized.

Reproduce the S1 calculation (512 GB to approximately 476.84 GiB) independently and explain the 450 GiB volume and 180 GiB available values. Then complete S2 or an equivalent fresh variant. Correct the process and reasoning, not merely the final number.

### 14.2 Practical completion criteria

- [ ] Charter and authorization checked; live or supplied-data route explicitly identified.
- [ ] Correct platform-specific procedures chosen and explained.
- [ ] Inventory fields recorded with scope, time, original units, source/tool and limitations.
- [ ] Core OS, CPU, memory and workspace storage observations collected when live access is authorized; device/GPU details recorded or explicitly marked unavailable with reasons.
- [ ] Physical, virtual, allocated and currently available values not conflated.
- [ ] At least two reconciliations completed using evidence or clearly labeled supplied examples for conceptual practice.
- [ ] Decimal/binary conversions and availability calculations correct under stated assumptions.
- [ ] Conditional compatibility decision identifies all unknown required checks.
- [ ] Evidence register distinguishes OBS/RUN from SUP/SYN/CALC/EXP and other evidence types.
- [ ] No private identifiers, secrets or unauthorized outputs included; no system changes or expenses incurred.
- [ ] Independent reasoning exercise completed and explained; incorrect answers remediated using fresh variants.
- [ ] Any unobserved mandatory live skill recorded as pending, not passed.

Use statuses `demonstrated`, `pending`, `needs remediation` and `not applicable (with rationale)` for individual objectives. Demonstrated conceptual understanding may coexist with pending live inspection skills. A dedicated GPU is not required: an authorized inventory of the exposed environment with an honest GPU limitation and a supplied GPU reasoning case is appropriate. A paper-only route cannot establish actual inspection execution.

### 14.3 Targeted remediation

| Gap | Revisit | Fresh verification |
|---|---|---|
| GB/GiB confusion | Module 02 | Convert a different capacity both directions |
| CPU topology confusion | Modules 04, 08, 15 | Explain a different uniform or hybrid topology and VM scenario |
| RAM accounting confusion | Modules 05, 09 | Interpret a new installed/usable/free/available case |
| Device vs filesystem confusion | Modules 06, 10 | Compare a new permitted workspace reading with a known device record or supplied pair |
| Incorrect GPU assumptions | Module 16 | Explain a new shared-memory and discrete-memory comparison |
| Scope or command errors | Modules 11, 14, 15 and file 01 | Rewrite scope, select permitted tool, demonstrate safe fresh observation |
| Unsupported performance or compatibility claims | Modules 17, 18 | Rewrite the conclusion using requirements and evidence limitations |

Record the specific gap, original evidence, revision, fresh task and reassessment result. If live access is missing, retain the blocker and use the approved alternate route for conceptual practice until an authorized execution opportunity exists.

## 15. Connection to the remaining capstone

Keep your redacted inventory and scope aliases for later files. `03-digital-data-representation-and-instruction-trace.md` will reinforce digital values and architectural execution using controlled examples; your actual CPU ISA does not require you to execute the supplied instruction trace. `04-system-architecture-and-memory-hierarchy-diagram.md` will use your inventory to label known components and mark unknown topology. `07-cpu-gpu-storage-and-resource-bottleneck-analysis.md` will introduce workload and measurement evidence that inventory alone cannot supply. `09-reproducible-python-workspace-verification.md` will test interpreter and environment behavior rather than assume compatibility from OS information.

Project 1 will require an independently investigated system, Project 2 will use supplied incident evidence with safe recovery, and Project 3 will compare workload requirements with hardware capacity and cost assumptions. Your inventory is a starting point for those decisions, not proof of project acceptance. File 10 will integrate the evidence portfolio; files 11–13 will assess knowledge, practical capability and readiness for `02-Linux_Fundamentals/`, the immediate next stage. Formal independent Python programming comes later.

**Completion principle:** an accurate inventory is not the longest possible list of hardware. It is a defensible description of the right environment, with enough evidence to support the next engineering decision and enough honesty to expose what remains unknown.
