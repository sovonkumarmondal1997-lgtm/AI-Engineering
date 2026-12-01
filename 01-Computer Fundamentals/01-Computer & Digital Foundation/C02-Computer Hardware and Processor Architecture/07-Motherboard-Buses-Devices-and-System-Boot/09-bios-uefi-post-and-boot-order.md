# 09 — BIOS, UEFI, POST and Boot Order

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `09-bios-uefi-post-and-boot-order.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours within the startup and trust block, plus remediation as needed.

## 1. Introduction: how can a computer start before its operating system runs?

Suppose you have a processor, RAM, a storage device containing an operating system and a working power source. The processor can execute machine instructions, but it still needs an initial instruction source, a usable memory environment and a way to locate the operating system. The operating system (OS) cannot be responsible for every step of preparing the environment in which it has not yet begun executing. A small amount of platform-specific startup machinery must establish that environment.

**Firmware** is software closely associated with hardware, commonly stored in nonvolatile memory such as flash or ROM (read-only memory). Unlike ordinary application code, platform firmware has responsibilities that begin during startup, before the normal OS environment is available. It prepares enough hardware, describes or discovers resources and initiates the next stage of boot. The exact implementation depends on the processor and platform.

**Booting** means bringing a computer from an initial or reset state toward a usable software environment. Boot is not one instruction, one program or one guaranteed sequence of events. It is a chain of transitions between components that have different responsibilities. At each transition a prerequisite can be missing, an image can be unsuitable, or a policy can forbid execution. Understanding these boundaries lets you reason about startup failures without touching a firmware setting.

The **Basic Input/Output System (BIOS)** is the historical PC firmware environment. The **Unified Extensible Firmware Interface (UEFI)** defines interfaces and services that a modern firmware implementation can provide to boot software, including mechanisms for choosing and loading executable images. A modern setup screen may be called “BIOS” even when the machine boots through UEFI. A label in a user interface is not an architectural proof.

The **Power-On Self-Test (POST)** is the conventional name for startup checks and initialization associated with power-on. POST is not necessarily a distinct time interval or a single standard diagnostic suite. Boot order is the firmware's preference among boot choices, not the order in which applications or OS services run.

This lesson builds on [device discovery and drivers](08-device-drivers-and-device-discovery.md). The device-discovery logic you learned there has firmware-side analogues, but the firmware does not have to initialize every OS driver or application. The objective here is to understand the transition from reset to firmware-mediated boot selection. The next lesson develops OS loading and startup in detail.

## 2. Entry readiness and learning objectives

Read the [module README](README.md) and update the [learning notebook](learning-notes.md). Recall the CPU instruction-execution model (module 04), RAM and addressability (05), persistent storage (06), and this module's [motherboard connectivity](01-motherboard-chipset-soc-and-component-connectivity.md) and device discovery lessons.

| Entry question | Recall to verify independently |
|---|---|
| What makes RAM different from persistent storage? | Ordinary DRAM loses working contents without retention power; persistent storage retains information across normal power loss. |
| What is a CPU instruction address? | An address identifying an instruction under the applicable processor execution model. |
| What does reset mean? | An architecture-defined transition to an initial execution state; not necessarily removal of all power. |
| What does a controller do? | Manages a device's operation and exposes an interface to other components. |
| What is firmware? | Hardware-associated code; distinguish platform firmware from device firmware. |
| Does enumeration imply usable operation? | No; binding, initialization, authorization and operation require additional evidence. |
| Is an NVMe SSD the same thing as a filesystem? | No; NVMe is a storage communication interface/protocol; a filesystem organizes stored information. |

Score each entry 0 (unable/incorrect), 1 (guided/incomplete) or 2 (independently correct and explained). Relearn and retest every unmet prerequisite with a fresh example. Do not prefill a result; pending means unassessed.

After completing this lesson, independently:

1. Explain the bootstrapping problem and distinguish power/reset, early firmware execution, platform initialization, startup checks, boot policy and OS loading.
2. Identify BIOS and UEFI as firmware environments/interfaces, not operating systems, and draw both conventional example paths.
3. Describe how firmware discovers enough storage and other resources to locate a boot target, distinguishing firmware drivers from OS drivers.
4. Explain an EFI application, an EFI System Partition (ESP), a firmware boot entry and a boot order without manipulating any of them.
5. Trace a specified boot policy with missing, authorized or rejected images, including fallback and terminal failure boundaries.
6. Distinguish GPT from MBR partitioning, and both from the firmware's actual boot mode.
7. Interpret selected firmware-mode observations without implying the whole boot chain is healthy or secure.
8. Classify failure-stage evidence and unknowns, including SoC and virtualized platform differences.

| Depth | Required study |
|---|---|
| M — master now | Explain firmware initialization, POST, boot selection and OS-loading boundaries; draw legacy and UEFI paths; trace conditional policy; interpret evidence safely. |
| I — introductory | NVRAM variables, ESP, UEFI applications and boot services, network boot and fallback, architecture-compatible images. |
| D — defer | Reset-vector values, flash layouts, firmware phase implementations, hardware register programming, GPT/MBR manipulation, key management, recovery procedures and boot profiling. |

## 3. Safety, model labels and notation

All diagrams and boot-policy traces are paper-only. They are never instructions to reboot, enter firmware setup, choose a boot target on hardware, change boot policy or repair a machine. The optional status inspection described later is separate from the synthetic models and takes place only in an already-running, authorized OS.

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

| Label | Meaning in this lesson |
|---|---|
| SYN | Supplied fictional platform, policy or event description. |
| CALC | Result derived from a stated arithmetic or logical model; not measured. |
| VENDOR | Actual published specification tied to an exact product and revision. |
| OBS | Learner's genuine, sanitized observation from a permitted running environment. |
| UNKNOWN | A fact not established by the available evidence, including an omitted field. |
| DOC | A documented mechanism, not evidence that a particular implementation executed it. |

Use arrows for the named direction of control transfer or information, not for literal wires unless a diagram explicitly depicts physical wiring. A branch is a conditional path. “Reached” means a stage actually occurs in the supplied trace; “not reached” means that the modeled run stopped before it; “unknown” means the evidence cannot establish whether it occurred. Do not conflate not reached with a broken component. A condition in a diagram is not a real configuration command. All numbers in illustrative traces are artificial.

## 4. Firmware and the bootstrapping problem

### 4.1 Volatile working state versus nonvolatile instruction source

CPU registers and caches are working state; main memory must be initialized before ordinary software can rely on it. If all startup instructions existed only in uninitialized RAM, the processor could not obtain a reliable starting sequence. Platforms solve this with architecture-defined reset behavior and some initially available startup code. The initial instruction source may be on-chip ROM, flash mapped through the platform, or another implementation-defined mechanism. A reset vector is the architecturally defined initial execution location or a mechanism to obtain it. It is not one universal address across architectures. At this stage some platforms use small on-chip storage or special early execution mechanisms before DRAM is available.

The firmware image and persistent OS files have distinct responsibilities. Even when both are stored in nonvolatile media, one is startup code associated with the platform, and the other belongs to the OS installation. A board's flash device is a common firmware-storage location in PCs, not the same thing as the entire EFI System Partition on a disk. Platform firmware may have multiple components and may use additional trusted processors or hardware initialization engines. A device can also have its own firmware, for example a controller's internal code; that is not automatically the platform firmware.

| Component or concept | Role | Not equivalent to |
|---|---|---|
| CPU initial state | Architecture-defined starting execution context | A running OS process |
| Platform firmware | Pre-OS hardware preparation, policy, services and handoff | Entire operating system |
| Device firmware | Logic/code associated with a particular device | OS device driver |
| RAM | Working state for executing software | A persistent copy of OS files |
| Persistent storage | Retains OS files and other data | Already executing kernel |
| Bootloader | Software that prepares or starts an OS or another loading stage | Firmware boot order |
| Kernel | Privileged core of an OS | Every application and service |

### 4.2 Power-on, reset and cold startup

A **cold startup** here means an initial startup from the modeled powered-off condition. A warm reset can reinitialize a system without removal of all power. Resume from a sleep or hibernation state is different again. The platform defines which initialization steps are necessary, which state can be retained, and how to restore control. Do not apply a cold-start diagram to every reset or resume. The electricity and power-management details belong to lesson 12; no electrical experiment is required here.

In a common PC-style system, power delivery and reset coordination allow the processor to enter a defined state. Startup code establishes a working context, initializes essential components such as memory, and enables access to enough platform I/O. Firmware may communicate with the memory controller, configure interconnect resources, read device metadata and initialize a display or console. These steps need not occur in exactly the order shown. Some systems start with no display, perform memory training in stages, or initialize hardware only when needed. Firmware might delegate work to hardware-specific code. Do not infer a specific reset address, clock, memory test, rail voltage or component ordering from a generic diagram.

```text
Conceptual bootstrap dependency graph (not an electrical schematic)
Power/reset mechanism -- permits defined starting state --> CPU
Initial instruction source -- supplies startup code --> CPU
CPU executing firmware -- prepares essential resources --> memory + I/O
Firmware + usable I/O -- locate/prepare next image --> boot software
Boot software -- prepares/enters OS --> later startup (lesson 10)
```

A dependency arrow does not say a component is exclusively controlled by the preceding one, nor that no parallel initialization exists. It states why the next modeled transition needs the earlier capability. For example, firmware may need to initialize the memory controller before it can load a large boot application into RAM, but it already has some architecture-dependent way to execute startup code before that transition.

## 5. POST and hardware initialization

### 5.1 What POST establishes — and what it does not

POST refers to power-on checks and setup that help establish a sufficiently functional startup environment. It can include checking or initializing CPU/platform resources, training memory, establishing firmware console capability, and examining relevant I/O devices. These are examples, not a required exhaustive list. A quick boot setting, a server controller, a laptop or a SoC may change the sequence or the amount of checking. Firmware may report a status via text, a diagnostic light, an audible pattern or an out-of-band management interface. Each indicator has meaning only under the exact vendor's documentation; never assume a universal beep code.

The absence of an error report is not proof that every device is healthy. POST can pass while a drive fails later, an OS driver is unavailable, or an application has insufficient permissions. A blank display can have several causes. A successful firmware check only supports the particular tested conditions, not a full hardware stress test. Conversely, an OS error after startup is not automatically a POST failure.

### 5.2 Three different activities

| Activity | Question being answered | Typical participant | Evidence limitation |
|---|---|---|---|
| Hardware initialization | Can enough resources be used by startup code? | Firmware and platform hardware | Does not imply every device is fully configured for the OS. |
| Startup checks / POST | Are the applicable startup checks satisfied? | Platform-specific firmware | Exact tests and reported results vary. |
| Boot selection | Which eligible next image should be attempted? | Firmware boot policy / manager | Selection does not establish image launch, kernel entry or service readiness. |
| OS initialization | Can the OS configure its required resources and start software? | Loader, kernel and later user space | A later phase, not another name for POST. |

Initialization and checking often overlap. A check may discover a failure during initialization; a device might be initialized only after the boot manager decides it is relevant. For the rest of this lesson, the paper model has a checkpoint named “hardware ready enough.” Its meaning is that the model allows boot selection to begin, not that all physical components passed every possible test.

### 5.3 Firmware-level discovery versus OS discovery

Review lesson 08. Firmware can discover PCIe functions and resource information, initialize a storage or network interface using suitable firmware drivers and supply platform descriptions that the OS can later consume. UEFI's handle/protocol abstractions describe resources and interfaces available to UEFI applications and drivers. On a PC, the OS may use ACPI (Advanced Configuration and Power Interface) tables and other mechanisms for its own initialization. On some SoCs, hardware descriptions such as Device Tree serve related but different roles. Firmware and OS drivers are not the same binaries or necessarily interchangeable.

A firmware driver that permits reading a boot image from a storage controller does not guarantee that an OS has the driver required to mount its root filesystem. Similarly, a GPU may be usable as a simple firmware display while a later OS-specific acceleration driver is absent. A firmware menu may show a boot entry referring to storage that is no longer present. Distinguish the configuration record, discovery of a device, availability of an image and success of an actual operation.

```text
Firmware side                                 OS side (later)
platform resources                            platform descriptions / bus discovery
        |                                                    |
firmware drivers / protocols                   OS bus subsystem and OS drivers
        |                                                    |
access boot target -> launch boot software ---> kernel establishes OS interfaces
```

The line between the sides is conceptual. Some services continue after the OS starts. The firmware need not enumerate all hardware, and the OS may discover or configure devices again.

## 6. Legacy BIOS and UEFI: different boot mechanisms

### 6.1 Conventional legacy BIOS disk example

In a historical PC-compatible legacy BIOS disk path, firmware initializes enough hardware, chooses a boot device and reads initial bootstrap code from that disk, commonly the Master Boot Record (MBR). In the conventional MBR partitioning scheme, the first logical block contains a legacy bootstrap region and partition metadata; the classic sector layout is associated with 512-byte sectors. The bootstrap code transfers control to later boot software. Detailed sector layouts, addresses and instructions are deferred. Other legacy paths exist, such as network or removable media; the example does not define all BIOS behavior.

The CPU executes bootstrap instructions, not a filesystem by itself. A legacy loader may eventually locate files and load a kernel, but the firmware's first step in this particular path is sector-oriented rather than selecting an EFI application by a file/device path. BIOS services used early in boot differ from the drivers and services of a running OS. A legacy BIOS firmware and the MBR partitioning scheme are associated historically but are not logically the same thing.

### 6.2 Modern UEFI interface

UEFI specifies an interface between firmware and boot software. Firmware implementations use it to provide a standardized execution environment for UEFI images and protocols for devices, memory and other services. UEFI is not the complete internal design of every motherboard firmware. Processor initialization code, hardware training, reset behavior and vendor policy can vary while implementing the same interface.

An **EFI application** is executable software targeting the UEFI environment. OS loaders are a common example. Its machine architecture and executable format must be appropriate to the firmware's supported image-loading environment, not merely to the fact that a CPU is 64-bit capable. A compatible Linux kernel with an EFI boot stub can itself be launched as an EFI application; therefore “every UEFI boot requires a separate GRUB executable” is false. GRUB is one possible bootloader, not a firmware requirement.

UEFI boot services are available in the pre-OS boot environment. They include mechanisms for discovering interfaces, managing memory and loading images. At the handoff to the OS, the appropriate loader/kernel component ends boot services through the UEFI-defined transition. Some runtime services can remain available to the OS; firmware does not disappear. Lesson 10 examines the handoff and the kernel/user-space distinction. Do not call UEFI image-loading services from a live environment for this lesson.

### 6.3 Original roadmap startup diagram

```text
Conventional cold PC startup (illustrative, not a timing specification)
Power/reset -> platform firmware -> hardware initialization/checks
                                    -> firmware boot policy
                                        | UEFI path
                                        +-> select boot entry -> load EFI image
                                        | legacy BIOS path (example)
                                        +-> select disk -> bootstrap code (MBR)
                                          -> OS loading stage (lesson 10)
```

Read both branches as alternatives, not sequential mandatory actions. The final OS-loading line represents a conceptual convergence after a successful boot choice. If a branch cannot load or launch the required code, stop the model at that boundary; do not draw downstream software as reached. This diagram shows a conventional example and omits implementation details such as additional firmware stages and recovery policy.

### 6.4 Comparison

| Dimension | Legacy BIOS disk example | UEFI disk example |
|---|---|---|
| Early execution | Platform-specific firmware initialization | Platform-specific firmware initialization |
| Boot selection | Legacy policy chooses a disk or another supported target | Firmware boot manager resolves a boot option under policy |
| Example first executable | Disk bootstrap code in MBR | Compatible UEFI application (often a file on an ESP) |
| Partitioning association | Common historical pairing with MBR | Common modern pairing with GPT |
| OS handoff | Legacy loader-specific process | UEFI-defined services and handoff boundary where applicable |
| Image authorization | Not equivalent to standard UEFI Secure Boot | May enforce UEFI Secure Boot policy when configured |
| Network startup | Possible on capable legacy platforms | Possible on capable UEFI platforms |
| Universal claim? | No; legacy implementations and media paths vary | No; UEFI standardizes interfaces, not every firmware behavior |

Graphical setup, a mouse, fast startup, a large drive and 64-bit CPU support do not, on their own, identify the boot mode. Some firmware implementations support compatibility mechanisms for legacy startup; others do not. The actual mode in an observed OS session is a separate fact from the hardware's capability. Changing modes is outside scope and can disrupt boot and security protections.

## 7. Boot media, partitioning and boot entries

### 7.1 Distinguish the objects involved

A storage device (e.g. an NVMe SSD) provides a logical storage interface. A partition table describes regions on that device. A filesystem organizes files within a region. A boot image is executable code stored or made available through an appropriate path. A firmware boot entry is a configuration object that describes how the firmware should locate and launch a boot target. These are different abstraction layers.

The **GUID Partition Table (GPT)** is a partitioning scheme; GUID means globally unique identifier. The **Master Boot Record (MBR)** can refer to the legacy first-block structure and is associated with a traditional partitioning scheme. A GPT disk typically has a protective MBR for compatibility with older tools; that does not by itself show that legacy BIOS bootstrap code was executed. A UEFI-capable firmware may support various bootable media formats and policies. Many contemporary OS installations pair UEFI with GPT, and specific OS installation requirements may mandate that pairing. Do not promote it to a definition of either technology.

The **EFI System Partition (ESP)** is a specially designated partition intended to hold UEFI-readable boot files and related resources. A typical PC ESP uses the FAT (File Allocation Table) filesystem format, often FAT32. It is not the firmware flash, not a universally required partition for every possible UEFI boot target (network boot is an alternative), and not necessarily the OS root filesystem. Several installed OS loaders can coexist on an ESP subject to policy and installation choices. A boot entry can be missing or stale even if the ESP exists; an executable may be missing even if the entry exists. No ESP needs to be mounted or inspected in this lesson.

```text
SYN: example UEFI disk path (logical, not a real disk layout)
Firmware boot option -- device/file path --> NVMe controller -> SSD
                                              |
                                        GPT partition map
                                              |
                                   EFI System Partition (FAT)
                                              |
                                      compatible EFI image
                                              |
                                       OS-loading boundary
Separate OS partition/root filesystem may be used by later software.
```

The arrows indicate lookup/dependency, not a claim that the firmware executes a partition table. The firmware or firmware driver accesses a storage protocol; partition and filesystem logic locate the executable. The boot manager may load the image into memory and invoke it after applicable checks. The CPU executes the loaded code. A running application later uses OS filesystem interfaces, not necessarily firmware file protocols.

### 7.2 Boot entries, BootOrder and BootNext

UEFI defines nonvolatile configuration variables (commonly called NVRAM variables). NVRAM means nonvolatile random-access memory in conventional terminology; the variables may be backed by flash or another implementation-defined store. In the standardized boot manager model, a `Boot####` variable describes a load option, where #### is a four-digit hexadecimal identifier. The option includes attributes and information such as a description and device path, plus optional data. The identifier is not a PCIe address, a physical disk location or a priority by itself. `BootOrder` lists identifiers in an intended preference order. The `BootNext` variable can designate a next-boot choice that takes precedence for one boot, before the normal list is considered under the applicable specification and policy. Active attributes, recovery behavior, platform-defined policy and actual device availability also matter. Do not read actual variables, change them or use these names as commands.

A firmware boot manager is the mechanism that selects and attempts firmware-level options. An OS boot manager can be an EFI application selected by the firmware, and may in turn present its own OS choices. The two menus are conceptually different. On a Windows UEFI system, Windows Boot Manager is an example of a firmware-launched EFI application. On a Linux UEFI system, GRUB or systemd-boot can serve as an OS loading/selection component, and other paths exist. An entry's display name is not proof of its target or its authorization state.

| Item | SYN illustration | Meaning |
|---|---|---|
| Option identifier | Boot0012 | An identifier of a boot option, not a priority number. |
| Option description | Local OS | Human-facing name, not proof of content or identity. |
| Device/file locator | Target A | Logical location to resolve; abstract in this lesson. |
| BootOrder | [0012, 0004] | In this model attempt option 0012 before 0004 if eligible. |
| BootNext | 0004 | Optional one-time preference under the stated model. |
| Applicable authorization | allowed/rejected/unknown | Policy check independent of preference. |

The example order is not numerical sorting: hexadecimal `0012` (decimal 18) precedes `0004` (decimal 4) because the supplied list says so. No actual firmware variable values are involved. The learner needs to understand the distinction between the identifier and the list position, not implement a variable parser.

### 7.3 Removable media, network boot and fallback

A supported platform can use a standardized removable-media path or a network-loading mechanism rather than a stored entry targeting a local ESP. Preboot eXecution Environment (PXE) is one example of network startup technology; firmware network drivers and supporting infrastructure must be available. The details depend on the device, policy, network and protocol. In a production environment, these paths can support managed provisioning, but they require authorization and suitable configuration. No network requests, external media insertion or firmware menu selection are part of this lesson.

Fallback means selecting another eligible path when the current attempt cannot proceed under the applicable policy. UEFI defines boot manager and recovery behavior, but actual available options and outcomes depend on configuration and implementation. Recovery is not synonymous with bypassing authorization. An enforcing policy must not be modeled as launching a rejected image. The educational examples explicitly declare whether alternatives are eligible and allowed. If none can launch, the modeled path terminates at firmware boot failure, while actual platforms may provide other authorized recovery behavior. Never convert a synthetic fallback sequence into a troubleshooting procedure for a real computer.

## 8. Formal paper model for boot-policy reasoning

### 8.1 State and transition contract

The following small state model is a reasoning aid, not runnable firmware. It models only a cold start reaching one authorized boot application or a specified terminal failure. Its input is a finite ordered list of eligible entries, with a supplied result for each attempted entry. Each entry outcome is one of MISSING (cannot locate image), REJECTED (policy does not allow launch), or LAUNCH (the fixture explicitly says loading/launch succeeds). The model does not assume that finding or authorizing a file necessarily means it launches in reality; LAUNCH is a stronger supplied condition. If the result is not reported, mark UNKNOWN and stop the inference, rather than converting unknown to failure or success.

Assume startup initialization must be sufficient before selection. When an attempt fails and the fixture permits trying another eligible entry, proceed in the supplied order. Otherwise stop. Do not attempt an entry after a successful launch. If the list is exhausted, terminate with firmware-stage failure in this model. A real boot application may return control or fail later; such behavior is beyond the scope of this simple terminal-at-launch contract. Record later OS stages only when separately stipulated by the fixture.

```text
                    power / reset
                          |
                    early firmware
                          |
                 sufficient initialization?
                       /        \
                     no          yes
                     |            |
               early stop       boot policy
                                  |
                             eligible choice?
                               /       \
                             no         yes
                             |           |
                     firmware stop    locate image
                                        /     \
                                   missing     found
                                      |          |
                                      |     authorization/load
                                      |        /       \
                                      |   rejected     launch succeeds
                                      |       |             |
                                      +-------+             v
                                           |          boot application
                                 fallback allowed and        |
                                    options remain?       later OS stage
                                     /         \
                                   yes         no
                                    |           |
                                next choice   firmware stop
```

The “authorization/load” box combines conditions solely to simplify the diagram; a permitted image may still fail to load or execute. A real load failure can be represented as a separate failure result with an explicitly stated fallback policy. No stage is claimed to be a hardware timestamp.

### 8.2 Six ordered checkpoints

For the successful conventional UEFI example, use six coarse checkpoints: C1 power/reset; C2 platform firmware begins; C3 hardware initialized sufficiently (including applicable startup checks); C4 firmware policy selects an eligible target; C5 image is found, permitted under the stated policy and launched; C6 the OS-loading stage begins (or compatible direct-kernel path begins). C5 and C6 can overlap when the EFI application is itself a kernel with a stub; the list is a reasoning abstraction, not an absolute timeline. It ends at the loader boundary, not at successful user login.

| Checkpoint | Required evidence in a paper trace | What it does not prove |
|---|---|---|
| C1 | Model says power/reset event occurred | Stable rails or a successful startup |
| C2 | Early firmware execution stipulated | Every platform resource initialized |
| C3 | Sufficient initialization/checks completed | Full hardware health or OS driver availability |
| C4 | Eligible entry selected | Target file exists or is authorized |
| C5 | Image launch explicitly stipulated | Kernel starts, root available, services ready |
| C6 | OS loading stage entered | Whole OS ready or trustworthy |

If a trace terminates at C3 failure, C4–C6 are not reached in that modeled run. If the evidence is merely silent about C3, you cannot prove C4 was not reached. Inference follows known dependencies and supplied terminal conditions, not an assumption that missing reports are failures.

## 9. Original worked case: A missing, B valid

The original roadmap uses a synthetic UEFI policy with A = local NVMe boot application and B = authorized alternative. The firmware initializes enough hardware to select a target. Entry A's image is missing; B is valid and the policy permits fallback. For this exercise, “valid” and the supplied expected path mean that B is permitted and successfully loaded/launched. Neither entry names a real device or an actual firmware setting.

| Step | Input or event (SYN) | Derived conclusion (CALC) | Next modeled action |
|---:|---|---|---|
| 1 | Power/reset | Startup begins | Firmware executes |
| 2 | Hardware sufficiently initialized | Boot policy can be applied | Select A |
| 3 | Image A missing | A cannot launch | Check fallback eligibility |
| 4 | B eligible; fallback permitted | B becomes next attempted entry | Resolve B |
| 5 | B valid and authorized; launch stipulated | B executes | Enter OS-loading boundary |
| 6 | No downstream OS evidence in this short example | Kernel/root/services unknown | Stop inference |

```text
reset -> firmware -> sufficient initialization -> choose A
                                                     |
                                                A missing
                                                     |
                                             fallback permitted
                                                     |
                                                choose B
                                                     |
                                      B found / authorized / launched
                                                     |
                                         later OS-loading boundary
```

Do not say A is revoked: missing and rejected are different outcomes. Do not say that B is a network entry, USB device or a second NVMe drive; its medium is not supplied. Do not infer a healthy OS from launch. There are two attempts, one failed attempt and one launch in this finite scenario. These are counts of decisions, not probabilities of reliability. In an alternative where A and B both fail and no eligible option remains, there are two failures and no launch. In a separate case where RAM initialization fails before selection, there are zero boot-entry attempts. These alternatives illustrate how fault position changes the trace even when the final user-visible symptom might be similar.

### 9.1 Case G continuity: guided lab boot field

This excerpt is the original guided fixture's boot specification. It is SYN and not a report from any real PC.

| Field | Supplied model assumption |
|---|---|
| Boot | UEFI, Linux/systemd; entry A missing, B authorized, policy permits fallback to B, kernel and optional initramfs available, root available, services ready |

G explicitly supplies facts that the shorter A/B example does not: later kernel, root and service readiness. The expected path is firmware initialization → A missing → authorized B launched → loader/kernel and optional initramfs path → root available → services ready. The exact boot duration is unspecified. The firmware stage succeeds after one fallback. Do not infer encryption or an integrity verdict; those facts belong to separate security evidence. The guided lab will reuse the full case; this lesson covers only the boot aspect, not its other calculations.

### 9.2 Case I continuity: independent variation context

The independent SoC fixture explicitly uses UEFI (not a claim that all SoCs use it). A valid entry is selected and the loader starts the kernel. The supplied failure is that the required root filesystem is unavailable, with no service-ready evidence. That is a later failure boundary, not a missing firmware image. Do not conclude the internal storage uses PCIe; the interface was unspecified. Do not equate the failure with a broken storage device, a bad driver or a particular configuration error. The complete independent lab remains a later task; this note only identifies the relevant conceptual distinction.

### 9.3 Case P continuity: two different boot paths

The original project inputs below are supplied policy descriptions, not the learner's completed project.

| Input | Synthetic data, not vendor specs |
|---|---|
| Boot path P1 | UEFI checks complete, policy tries primary EFI loader; signature accepted; OS loader verifies kernel; kernel and optional initramfs start, root available, real-root services ready |
| Boot path P2 | UEFI checks complete, policy attempts only same entry, image revoked according to active policy; no eligible fallback; no launch of rejected loader; downstream status unknown/not reached in this run |

In P1 the authorized loader executes, and later stages are explicitly reported to succeed. In P2 enforcing policy rejects the revoked image; the fixture specifies no eligible fallback. Do not draw execution of the rejected loader, kernel entry or later services in P2. A possible recovery/escalation boundary can be drawn separately, without action instructions. This is the distinction between the firmware's authorization decision and subsequent OS loading; detailed Secure Boot and measured boot semantics are taught in lesson 11. The original project and fresh final assessment must still be performed independently; no learner completion is implied here.

## 10. Fault boundaries and evidence-limited analysis

A useful first diagnostic question is “what is the last stage supported by evidence?” not “what can I change to make it work?” In this module you reason on supplied descriptions, then identify the next evidence that an authorized specialist would need. You do not induce a fault, change a configuration or repair a machine.

| SYN report | Supported failure boundary | Not established |
|---|---|---|
| Firmware explicitly reports essential memory initialization failed and stops | Early firmware / platform preparation; boot selection not reached in this model | Which DIMM, channel, firmware or power component caused the failure |
| Firmware reports no eligible boot image after all allowed attempts | Boot-selection/image-resolution boundary | That the SSD is physically absent or all hardware is healthy |
| Firmware rejects image under enforcing policy; no alternate is permitted | Image authorization boundary; rejected loader not launched | That the storage is broken, or that a security bypass is appropriate |
| Loader explicitly reports required kernel file missing | OS-loader boundary; no kernel entry for this attempt | That the firmware failed its checks |
| Kernel starts but explicitly reports root unavailable | Kernel/early user-space boundary | Root cause; service readiness |
| Root available, service fails | Later service startup boundary | That firmware or kernel necessarily caused the service failure |
| Blank screen with no stage evidence | UNKNOWN | A specific failure phase or component |

The phrase “no bootable device” may originate in firmware when it cannot resolve a bootable target, but similar user descriptions can refer to several layers. In a real report, preserve the exact message source, context and stage if known. In this lesson do not request logs, restart to reproduce a message or expose personal data. Ask an authorized owner/IT specialist for a sanitized, relevant observation if necessary; the paper fallback is sufficient.

### Worked fault localization

Suppose a report says “Boot option 4 found; EFI application launched; kernel status not supplied.” The first two clauses establish that the relevant boot manager progressed to image launch. Kernel start is UNKNOWN. It is not appropriate to state “kernel failed” or “all services ready.” If a later explicit loader error is supplied before kernel entry, the supported boundary changes to loader failure. It still does not explain why the missing file occurred. A cause and a stage are different conclusions.

Suppose a separate report says “Required RAM initialization failed; firmware stopped.” Under the declared cold-start model the first image cannot have launched. A boot entry could remain configured, but its existence is unrelated to whether the boot manager reached selection. You may classify the stage as early initialization without identifying the defective physical component.

## 11. Platform and operating system variants

UEFI is a standard interface, not a synonym for x86. Some Arm and other platforms implement it; some use their own boot environments. The CPU instruction-set architecture and firmware image format/architecture determine whether a particular boot executable is suitable. One cannot infer an operating system or firmware mode from a CPU label alone.

| Example platform | Conceptual path | Qualification |
|---|---|---|
| Conventional legacy x86 PC | Firmware initialization → disk bootstrap example → OS loader | Other legacy media and policy paths exist. |
| UEFI PC running Linux | Firmware boot manager → EFI loader or compatible EFI-stub kernel → later OS startup | GRUB, systemd-boot and direct EFI stub are alternatives; initramfs may be used. |
| UEFI PC running Windows | Firmware boot manager → Windows Boot Manager EFI application → OS loader → kernel | OS startup terminology differs from Linux/systemd. |
| Synthetic UEFI SoC | On-chip startup mechanisms → sufficient platform initialization → UEFI boot policy → suitable boot application | UEFI explicitly stipulated for this model only. |
| Apple silicon Mac | On-chip Boot ROM begins a platform-specific chain of verified startup → applicable boot objects and OS | Do not label it as a generic PC BootOrder/MBR path. |
| Virtual machine | Virtual platform firmware (if supplied) → guest boot path | Report refers to guest environment, not physical host firmware. |
| Container | Normally shares a host kernel; no conventional independent firmware-to-kernel boot of its own | A container's visible system files do not establish host boot mode. |

```text
Generic comparison of successful handoffs (not a universal sequence)
PC BIOS example:    legacy firmware -> disk bootstrap -> OS loading
PC UEFI example:    firmware boot manager -> EFI application -> OS loading
Apple silicon:      Boot ROM -> platform-specific validated stages -> OS loading
```

The last line is a high-level analogy, not a claim that Apple silicon follows UEFI BootOrder, exposes identical firmware variables, or uses a PC-style ESP. Apple silicon begins from Boot ROM and verifies platform-specific boot objects and policy. Intel-based Macs also have model-specific behavior (including distinctions for systems with an Apple T2 Security Chip). Do not use PC setup or recovery instructions on either platform. Advanced security architecture is deferred.

## 12. Boot policy, security and readiness: keep three questions separate

A firmware may implement Secure Boot, an image authorization mechanism. If enforcing, images are checked according to the active trust/revocation policy before the applicable execution step. UEFI boot capability is not equivalent to Secure Boot enforcement. A boot option being first in the order does not permit bypassing policy, and a rejected image may be followed only by eligible authorized alternatives if policy allows. A successfully authorized EFI image does not establish that every later OS application is authorized or that it contains no vulnerabilities.

The Trusted Platform Module (TPM) can support platform measurements and key protection; measured boot records evidence rather than being the same authorization decision. Neither presence of a TPM nor an EFI directory proves an integrity verdict, encryption or complete system security. This distinction is introduced only to prevent false inference; lesson 11 studies these mechanisms in detail. Do not view keys, change Secure Boot state, suspend encryption, clear a TPM or enter any security management utility for this lesson.

| Question | Evidence needed | Separate from |
|---|---|---|
| Which boot option is preferred? | Explicit policy/order under a known scope | Whether the image is allowed |
| Can the EFI image launch? | Applicable resolution, compatibility, authorization and launch result | Whether OS startup completes |
| Is the OS/service operational? | Later stage and operation evidence | Firmware mode alone |
| Is the whole platform trustworthy? | Appropriate threat model and independent evidence beyond boot mode | A single status field or successful boot |

## 13. Safe inspection of a running environment (optional)

The primary activity is the synthetic case. If your existing computer and permissions permit, you may inspect a few non-sensitive fields without changing anything. Do not use the exercise to investigate another person's or an organization's machine without authorization. Use only the operating system already running. No reboot, setup entry, driver installation, boot manager utilities, full system report, boot logs, ESP mounting or raw NVRAM inspection is permitted. The ordinary-user constraints in section 3 apply. If a utility is absent or requires elevation, stop and use paper; there is no penalty.

### 13.1 Windows

On a permitted Windows desktop, use Start search for **System Information** (`msinfo32`). View System Summary. If already exposed, manually note only the BIOS Mode and Secure Boot State fields, with OS family and whether the environment is physical/virtual/unknown. Do not export, save or share the report, machine name, serial, service tag, product keys or unique identifiers. Close the utility after inspection. If it prompts for elevation or either field is unavailable, record UNKNOWN and stop instead of seeking another method to obtain it.

BIOS Mode may say UEFI or Legacy. That is evidence of the reported mode for the current environment, not a guarantee of every hardware capability or every previous startup step. A Secure Boot State value of On is evidence of the exposed status; Off is a reported negative state, not a diagnosis or instruction to turn it on. Unsupported or an omitted field must be recorded as reported and interpreted cautiously; do not collapse them into Off. Actual enforcement, firmware health, TPM state and encryption have separate evidentiary requirements. Never enter setup to confirm or change a value.

### 13.2 Linux

If the shell is familiar and the machine is authorized, a single existence test of the exposed EFI directory is permitted. It does not read EFI variables, modify files or mount a filesystem. This is the exact roadmap conditional:

```sh
if test -d /sys/firmware/efi; then
  printf '%s\n' 'EFI directory visible in this environment'
else
  printf '%s\n' 'EFI directory not visible; boot mode not established'
fi
```

`test -d` checks whether the named directory exists in the current filesystem view. `if`, `then`, `else`, and `fi` select a printed message according to that test. `printf '%s\n'` prints the supplied string followed by a newline. The command changes no hardware setting and does not establish the contents of variables or the presence of an enforcing policy. If the shell is unfamiliar, skip it. Presence is evidence of an exposed EFI environment on an applicable Linux system, not a complete boot trace. In a restricted OS, VM or container, a missing directory does not prove legacy BIOS. Even in a normal native OS, absence alone is weaker than a documented, corroborated boot-mode determination. No further probing, elevation, reading efivars, bootloader commands or mounting is authorized. Record only the short sanitized result.

### 13.3 macOS and other platforms

Apple menu → System Settings → General → About, or existing System Information, can provide a broad chip/processor family if visible. Do not export a report or record serial numbers. Use a platform-specific documented startup model appropriate to that family. Do not try to map an Apple silicon machine to PC UEFI menu terminology from this status view. No Startup Security Utility, Recovery Mode, restart or firmware operations. If the family is unknown, record UNKNOWN and use the synthetic example. For other systems, paper is sufficient; do not invent a new inspection command.

### 13.4 Evidence worksheet

| Field | Learner record (leave blank until performed) |
|---|---|
| Date / scope / OS family | ___ |
| Environment physical / VM / container / unknown | ___ |
| Mode paper SYN or optional OBS | ___ |
| Exact selected field and non-sensitive value | ___ |
| Supported conclusion | ___ |
| What remains UNKNOWN | ___ |
| Safety limits honored / no changes | ___ |
| Independent explanation / score pending until assessed | ___ |

If working on paper, label the following sample SYN: “BIOS Mode: UEFI; Secure Boot State: not reported.” You can conclude that the fictional report states UEFI. You cannot infer Secure Boot On or Off. No actual machine field has been observed. Store your own explanation in the notebook, not a raw screenshot. One existing utility pass and one optional repeat for a non-sensitive field is the maximum; each inspection attempt under two minutes and total optional live activity for the module under fifteen minutes. Stop on abnormal conditions, permission error or unexpected prompt. Do not try to fix anything.

## 14. Guided paper-based activities

Use a pen and paper or Markdown in your existing learning notes. A simple calculator is optional, and all identifiers and conditions below are invented. No programming, hardware commands or reboot needed. Predict first, then read the corresponding answer or worked reasoning. Keep your initial and corrected attempts. The four activities assess different reasoning skills.

### Activity 1 — Build two startup diagrams

Draw six checkpoints C1–C6 from memory for a conventional UEFI disk path. Add a branch for early initialization failure and one for no eligible image. Draw a second legacy BIOS disk path with initial bootstrap code instead of EFI image launch. Mark where each reaches later OS loading. Label platform-dependent steps, control transfer, required prerequisite and possible failure. Explain why a legacy diagram must not show a UEFI BootOrder variable as a mandatory step. Compare the maps to section 6.3 after drawing. Then close the reference and redraw from scratch.

### Activity 2 — Trace a new ordered policy

SYN: hardware sufficiently initialized. Entries X, Y and Z are eligible in that order. X cannot be located; Y is rejected under enforcing policy; Z has an authorized image and successful launch explicitly stipulated. Fallback allowed after each failed attempt. Predict attempted entries, outcome for each, number of attempts, launches and last reached checkpoint. Now change only the policy: no fallback after Y is rejected. Predict again. Compare the two traces and explain why Z being valid does not make it reachable in the second scenario. No kernel, root or service status supplied. Answer: first run X→Y→Z, three attempts, two failures, one launch, OS-loading boundary reached (downstream unknown); second run X→Y, two attempts, two failures, zero launches and Z not attempted. This is a decision count, not a measured timing or a real firmware policy.

### Activity 3 — Disambiguate storage, policy and authorization

SYN: a report says a GPT disk exists, an ESP exists, and an entry name is present. It says nothing about actual boot mode, executable presence, authorization or launch. Create a four-column table of facts, inferences, unknowns, and evidence that would settle each unknown. Answer: GPT and ESP and entry name are given; no launch or mode follows from these facts alone. A suitable report of current mode would address mode; an authorized diagnostic report of image resolution and launch would address that attempt; policy status would address its own scope. Do not obtain such reports by modifying the real system. Explain why a partition scheme is not firmware, and why an entry name is not a boot image.

### Activity 4 — Analyze three failure boundaries and one observation

SYN case U: essential RAM initialization failed and startup stopped; case V: EFI loader launched but explicitly could not locate the kernel; case W: all eligible firmware options failed before image launch. Order the failure stages and identify one unknown root cause per case. Then classify a synthetic Linux container report with no exposed EFI directory. Answers: U is early firmware; W is firmware boot selection/image resolution or authorization (specific reason unknown); V is loader. In V firmware progressed to launch; kernel not reached. U/W do not prove a defective RAM module or storage device. Container directory absence does not establish host legacy BIOS. Draw each terminal node without a downstream execution arrow. Rebuild one diagram from a blank page and explain it aloud or in writing.

## 15. Engineering applications, trade-offs and limitations

Firmware correctness and appropriate boot policy are prerequisites for bare-metal server provisioning. A machine must be capable of entering a controlled OS environment before its application services are deployed. Infrastructure teams often maintain documented firmware and platform compatibility baselines, approved boot paths and authorized recovery workflows. They do not treat an inventory flag as proof of system health. Firmware releases, controller compatibility, security policy and device-specific initialization all influence which systems can boot and which hardware can later be used.

UEFI provides a standardized interface with extensible services and image-based boot choices, which can help interoperable OS deployment. It also introduces policy, executable compatibility and configuration dependencies. Legacy boot paths retain compatibility value in some older deployments but do not expose the same standardized UEFI mechanisms. These are architectural trade-offs, not a recommendation to change a machine's mode. Network boot can support provisioning at scale but depends on authorized network infrastructure, suitable firmware support and policy; local boot reduces some external dependencies but can fail if the local image or storage path is unavailable.

In a hypothetical service platform, a node that never reaches a bootloader and a node that reaches a kernel but cannot start its data service require different evidence and different specialists. A service orchestration tool cannot fix missing firmware initialization simply by restarting an application container. A GPU runtime problem on a fully booted machine can arise in driver or runtime compatibility (lesson 08), not necessarily firmware boot selection. A successful OS startup is still not evidence that a GPU, network interface or application is ready. Later modules will develop hardware acceleration, OS initialization, resource management and system reliability in detail.

| Engineering discipline | Why this foundation matters | Deferred practice |
|---|---|---|
| Software/backend engineering | Separate pre-OS, OS and application failure layers | OS and service debugging |
| Data engineering | Distinguish boot storage availability from data-path readiness | Filesystems and distributed data operations |
| DevOps/SRE/platform engineering | Establish bootable hosts before scheduling workloads; track evidence boundaries | Authorized provisioning and fleet lifecycle operations |
| AI infrastructure | GPU hosts require suitable platform, OS, driver and runtime layers | Accelerator compatibility and infrastructure deployment |
| ML/MLOps/LLM engineering | A running inference environment depends on lower layers but boot success alone is insufficient | Runtime health, reproducibility and deployment validation |
| Security engineering | Boot policy and later trust checks are separate from application security | Platform trust, attestation, defense-in-depth |

### Common mistakes and corrections

| Mistake | Correct reasoning |
|---|---|
| BIOS is the operating system. | It is a legacy PC firmware environment. |
| UEFI is a particular motherboard chipset. | It specifies firmware/boot interfaces; hardware and implementation vary. |
| POST always performs the same tests in a fixed order. | Checks and initialization are platform-specific and may overlap. |
| A passing POST proves every device works. | Only applicable checks and startup conditions are established. |
| A firmware storage driver proves the OS driver is ready. | Different software environments and lifecycle requirements apply. |
| UEFI means GPT, and GPT means UEFI. | Partition scheme and current firmware boot mode are separate facts. |
| The ESP is where all firmware resides. | The ESP holds boot-related files; platform firmware commonly resides elsewhere. |
| Every EFI boot needs a separate bootloader. | A compatible kernel with EFI stub can be an EFI application. |
| BootOrder is the order services start. | It is a firmware option preference, not OS service dependencies. |
| Boot0001 must precede Boot0004. | Priority follows the supplied list, not numeric order alone. |
| Finding an image proves it ran. | Authorization, compatibility and loading/launch still matter. |
| Missing and revoked are the same failure. | One is a location/availability issue; the other a policy rejection. |
| Fallback always happens. | Only if the applicable policy and eligible alternatives allow it. |
| UEFI mode proves Secure Boot On. | Mode and enforcement are separate evidence. |
| No EFI directory in a container means physical host BIOS. | The container's view cannot establish that claim. |
| A loaded EFI application guarantees services are ready. | Later loader/kernel/root/service stages require separate evidence. |

## 16. Independent knowledge assessment

Answer without reading the key. For every diagram label the platform, arrows and failure conditions. For every conclusion give the evidence and at least one limitation. Write in your own language, not copied phrases.

1. Explain the bootstrapping problem. Why is nonvolatile startup code useful, and why is the OS not responsible for all early initialization?
2. Distinguish power-on, reset, firmware initialization and POST. Why is POST not a universal list of tests?
3. Draw a six-checkpoint conventional UEFI startup path, including a failed initialization branch and a failed boot selection branch. Identify where the loader starts.
4. Draw a conventional legacy BIOS disk startup path. Compare its initial executable with a UEFI disk example. Name one non-disk alternative without prescribing actions.
5. Distinguish GPT, MBR, ESP, EFI image and platform firmware storage. Does a GPT disk prove boot mode? Why?
6. A synthetic policy lists Boot0012 before Boot0004, both eligible. What is attempted first? If a one-time BootNext of 0004 is stipulated and launch succeeds, what is attempted? What remains unknown afterward?
7. In a SYN case firmware checks complete; A is missing; B is authorized and launches; fallback permitted. List attempts and failures, last reached boundary, and one unknown. If no eligible B remains, change the conclusion.
8. Report one: RAM initialization fails and firmware stops. Report two: firmware launches loader, which cannot find kernel. Report three: all eligible boot options fail before launch. Classify boundaries and explain why none identifies a specific broken component.
9. Explain how a firmware driver can find a boot image while an OS driver can still fail later. Distinguish firmware boot services from OS interfaces.
10. A running Windows report says BIOS Mode UEFI and omits Secure Boot State. What can be concluded? A Linux container lacks the EFI directory; what does this establish about host boot mode?
11. Compare a synthetic UEFI SoC with an Apple silicon startup abstraction. Why is a universal PC-style sequence inappropriate?
12. Explain one infrastructure use case and two trade-offs of firmware boot policy. Explain why a successful image authorization does not prove full security or service readiness. State at least five forbidden operations for this lesson.

### Reference answers — open after independent attempt

1. A CPU needs a defined starting state and usable startup instructions before ordinary OS code can execute. Persistent startup code supplies a starting mechanism even when normal RAM or storage interfaces are not yet initialized. The platform initializes enough hardware, then loads later software. Initial code location and memory preparation are platform-specific.
2. Power-on supplies the conditions for startup; reset establishes an architecture-defined initial state; firmware initializes resources; POST describes relevant startup checks and preparation. These can overlap and vary by platform. No universal check list or timing follows from the acronym.
3. C1 reset/power → C2 firmware → C3 sufficiently initialized → C4 select eligible option → C5 resolve/authorize/launch image → C6 OS-loading boundary. A failed C3 terminates before policy; no eligible successful target terminates before launch. Compatible direct-kernel EFI application may overlap C5/C6. Later kernel/root/service readiness separate.
4. Reset → legacy firmware and sufficient checks → select disk → execute initial bootstrap code (common MBR example) → later OS loader. UEFI example selects and launches a compatible EFI executable, often located on an ESP. Network boot is an alternative on suitably supported platforms. The examples are not universal or commands.
5. GPT and MBR are partitioning structures/schemes; ESP is a designated partition with a UEFI-readable filesystem; EFI image is executable boot software; platform firmware often resides in flash or another nonvolatile source. GPT is commonly paired with UEFI but alone proves neither the current mode nor successful launch.
6. Boot0012 is first in normal order; numeric order of identifiers does not define priority. The stated one-time BootNext case tries 0004 first, and if its launch succeeds the simplified model stops trying entries. Kernel, services and actual security verdict are unknown unless explicitly supplied.
7. A then B; two attempts, one failed resolution, one launch. The boot-application/OS-loading boundary is reached; kernel or service readiness is unknown. If B is not eligible and no other eligible fallback exists, A is the only attempt; no launch, firmware-stage stop. No later stage is reached in that model.
8. Early firmware/platform preparation, OS-loader failure, firmware boot-selection/image-launch boundary respectively. None of those stage descriptions supplies the underlying cause or component-level diagnosis. Do not attempt real repair.
9. Firmware has its own drivers/protocols to access resources for boot. The OS later initializes its own drivers and subsystems; support and configurations can differ. UEFI boot services end at the appropriate handoff; runtime services can persist. Successful firmware I/O does not establish later OS operation.
10. The supplied Windows report supports reported UEFI mode, while Secure Boot status is UNKNOWN. The Linux container report establishes only absence of the directory in its current view, not host legacy BIOS. No setting change is permitted.
11. The fictional SoC is stipulated to support UEFI. Apple silicon begins with on-chip Boot ROM and a platform-specific verified boot chain. Both solve the bootstrap problem, but their internal stages and policies need not match a PC firmware model.
12. Example: bare-metal host provisioning depends on locating a valid authorized OS image; flexible boot options add policy/configuration dependencies, and network boot adds infrastructure dependence. Authorization is a policy decision about an image, not an end-to-end security or service-health verdict. Examples of forbidden operations: reboot for experiment, firmware setting changes, changing boot order, flashing firmware, mounting/editing ESP, clearing TPM, disabling Secure Boot, modifying a loader or running privileged commands. Any five correctly identified, and all prohibitions respected in practice.

## 17. Fresh mastery check and remediation

Do not use the prior G or I trace as your answer. Independently draw both conventional paths and solve the new synthetic cases below. The actual module-wide fresh assessment is reserved for the final review file.

**Case R (SYN):** Cold UEFI model, essential initialization completes. Policy orders Q then R then S. Q is rejected under enforcing policy; R's image cannot be located; S is eligible, authorized and launches. Policy allows fallback on both failed attempts. No kernel or service report. For each step, identify the checkpoint reached, condition, attempted identifier, outcome, next transition and unknowns. Change the policy to stop after Q rejection, and separately change the initial condition to memory initialization failure. Compare counts and terminal states. Draw an independent legacy BIOS disk example using its own initial executable. Label where actual OS loading would begin.

**Case E (SYN):** A guest OS reports UEFI and no Secure Boot status; a separate container does not expose an EFI directory. A third independent report says a boot application launched but the required kernel file is unavailable. Classify the evidence, stage and limits. Explain why no claim about physical host mode, policy enforcement or a defective SSD follows. Do not inspect a real guest or container for this task.

| Competency | Independent score 2 requires | Evidence / score |
|---|---|---|
| M1 Firmware and POST | Explain bootstrap, reset, firmware and POST; state platform-specific boundaries and no universal test order. | ___ / Pending |
| M2 Architecture diagrams | Draw both example paths, six checkpoints and conditional exits without confusing ESP, firmware, bootstrap and loader. | ___ / Pending |
| M3 Policy and fault reasoning | Solve all three R variants; classify three original fault boundaries and distinguish missing from rejected. | ___ / Pending |
| M4 Evidence and compatibility | Interpret E and safe observations; distinguish mode, authorization and readiness, including guest/container/SoC limitations. | ___ / Pending |
| M5 Safety and independent transfer | Reconstruct a diagram and explanation independently, identify forbidden operations and maintain honest labeled records. | ___ / Pending |

Scoring: 0 = incorrect/unable; 1 = guided/partial; 2 = independently correct and explained. Pending = not assessed. All five competencies must be 2; a high total cannot offset an unresolved item. Safety and evidence-integrity vetoes must separately pass. If you used the answer key to complete an attempt, do not assign independent mastery until you solve a materially fresh case without it.

### Fresh case reference key (after attempt)

R normal: Q rejected → R missing → S launches. Three attempts, two failed, one launch, OS-loading boundary; later OS state unknown. With stop-after-Q policy: one attempt, rejection, zero launches, no R/S attempts. With early memory initialization failure: zero attempts, no launch, early firmware boundary. The legacy diagram uses disk bootstrap in the given example instead of the EFI application path. R does not authorize an actual rejected image. E: guest mode reported UEFI within guest scope, enforcement unknown; container absence only describes its view; third report supports loader-stage failure before kernel start, not a specific failed physical disk. A missing kernel file has different possible causes; do not diagnose from the statement alone.

If M1 fails, revisit sections 4–5 and write a fresh bootstrap dependency explanation. If M2 fails, redraw both paths without notes and label exactly which entity executes the next code. If M3 fails, choose a new finite ordered list with one authorized but unattempted alternative, and trace allowed versus prohibited fallback and early failure. If M4 fails, create new report statements with one omitted field, one explicit negative and one explicit positive; identify which facts follow. If M5 fails, stop all optional observation; review safety, correct evidence labels and use a fresh paper-only attempt. For any veto violation, stop, disclose it and follow authorized owner/IT guidance; do not attempt to reverse the change yourself. Reassessment requires independent correct reasoning and clear vetoes, not simply editing an answer.

## 18. Learning summary and handoff

Firmware solves the initial startup dependency problem. POST and initialization establish a sufficient environment but do not guarantee complete hardware health. Legacy BIOS and UEFI are different boot environments; a conventional legacy disk bootstrap differs from UEFI launching an EFI application. GPT/MBR describe partitioning, ESP is a designated filesystem-containing partition, and firmware boot entries describe possible targets. Boot preference is distinct from eligibility, authorization, successful execution and downstream readiness. Platform-specific mechanisms and the observed environment constrain every conclusion. A safe engineer preserves unknowns and does not change boot or security settings simply to confirm a diagram.

Record your own explanation, both diagrams, a policy trace, a fault-boundary table, one misconception and its correction, source identifiers used from the roadmap register, evidence classification, remaining uncertainty and independent score in [learning-notes.md](learning-notes.md). Revisit after 1–3 days, and before the later performance/troubleshooting module. Complete the relevant exercises and mastery gate before proceeding. The full guided lab will integrate the G boot diagram with device I/O, security and power. The next theoretical file is [10-bootloader-kernel-initialization-and-system-startup.md](10-bootloader-kernel-initialization-and-system-startup.md). It extends the loader handoff through kernel initialization, optional early user space, root filesystem and service startup; do not perform live boot modifications.
