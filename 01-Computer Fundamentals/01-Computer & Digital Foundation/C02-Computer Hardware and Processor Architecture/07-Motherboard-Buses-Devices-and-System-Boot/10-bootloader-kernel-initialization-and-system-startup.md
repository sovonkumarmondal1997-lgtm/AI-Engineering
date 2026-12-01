# 10 — Bootloader, Kernel Initialization and System Startup

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `07-Motherboard-Buses-Devices-and-System-Boot/`  
**File:** `10-bootloader-kernel-initialization-and-system-startup.md`  
**Version:** 1.0 — qualified instructional release  
**Suggested focused study:** 2–3 hours within the startup and trust block; extend for independent practice and remediation.

## 1. Introduction: from a selected boot image to a usable computer

In the preceding [firmware lesson](09-bios-uefi-post-and-boot-order.md), you learned how a computer begins executing firmware, initializes enough hardware and chooses a boot path. But finding a boot application is not the same as running an operating system (OS). Consider an imaginary PC with a working processor, random-access memory (RAM) and a nonvolatile storage device containing Linux. The firmware starts a compatible boot application. That application needs to prepare an OS execution environment, arrange access to the required software images and transfer control to the OS. The OS itself must then establish the resources that programs and services require.

A **bootloader** is software that prepares and starts another boot stage or an operating system kernel. A **kernel** is the central privileged part of an operating system: it manages processor execution, memory, device access and other shared resources. A **service** is software that provides a function to the system or other programs, often in the background. These are different responsibilities, even if one executable combines some of them.

The main question of this lesson is: **what needs to be true before a computer can progress from firmware to kernel execution, and from kernel execution to a usable service?** A server with a running kernel may have an unavailable root filesystem. A laptop may show a login screen while a GPU driver or network service fails to initialize. Neither of these facts alone indicates a firmware defect. The purpose of understanding startup stages is to locate a problem at the boundary supported by evidence, not to jump to a diagnosis or attempt a repair.

This is an architectural reasoning lesson. You will construct boot diagrams, trace conditional paths, distinguish documented mechanisms from synthetic events and calculate elapsed times from stipulated durations. You will not modify a bootloader, configure system services, develop a kernel or reboot a machine to collect data.

## 2. Readiness, objectives and boundaries

Use the [module README](README.md) and maintain the [learning notebook](learning-notes.md). Recall module 04 (CPU instructions and execution), module 05 (memory and caches), module 06 (storage and persistence), and lessons [08](08-device-drivers-and-device-discovery.md) and [09](09-bios-uefi-post-and-boot-order.md) in this module.

| Entry question | Reference recall (cover before answering) |
|---|---|
| Why is persistent storage not a substitute for ordinary RAM? | Persistent storage retains data; RAM supplies working memory for the modeled execution environment. They have different access mechanisms. |
| What is an executable image? | Data representing program instructions and associated information in a format a suitable loader or execution environment understands. |
| What is the distinction between a driver and a controller? | A driver is software; a controller is hardware logic providing a device interface. |
| Does device discovery establish a successful data transfer? | No; binding, initialization, permission and operation need evidence. |
| What does a UEFI boot manager select? | An eligible boot option under firmware policy, often leading to a compatible EFI executable. |
| What does it mean to transfer control? | Arrange the next component's execution according to an applicable interface, not simply copy a file. |
| How do you add elapsed time for two consecutive intervals? | Add them if they have matching units, do not overlap and cover the intended time boundary. |

Score each 0 (unable/incorrect), 1 (guided/incomplete) or 2 (independently correct and explained). Revisit preceding material and attempt a new example for every entry below 2. Do not assign a score before attempting the task.

After studying, independently:

1. Draw a typical UEFI Linux boot path with at least six stages, marking the optional initramfs path and distinguishing firmware, loader, kernel and user space.
2. Explain the input, responsibility and output of each major stage, including how a boot image in storage becomes executable code in memory.
3. Describe the firmware-to-OS handoff and the difference between boot services and runtime services at an introductory level.
4. Explain the roles of CPU and memory initialization, essential drivers, root filesystem discovery and the first user-space process.
5. Compare Linux/systemd with a Windows UEFI startup path and recognize that Apple silicon has a platform-specific chain.
6. Compute serial and parallel elapsed-time models with units, dependencies and assumptions, and identify the critical path in a small acyclic graph.
7. Locate four kinds of startup failure using explicit evidence, distinguish a symptom from a root cause, and preserve unknowns.
8. Explain the relevance of startup dependencies to server provisioning and AI service readiness without performing real configuration changes.

| Depth | Required treatment |
|---|---|
| M — master now | Explain six or more boot stages, draw a successful and a stopped path, calculate serial and parallel time, interpret evidence, distinguish kernel entry and service readiness. |
| I — introductory | Kernel command line, boot parameters, ExitBootServices, initramfs, root filesystem, PID 1, dependency-based startup, Windows and Apple variants. |
| D — defer | Kernel implementation, binary format internals, bootloader commands/configuration, exact handoff ABI, kernel parameters, root filesystem repair, service administration, boot-time profiling, boot recovery and advanced security internals. |

## 3. Mandatory safety, evidence and notation

All learning activities in this file are paper-only. You may use pen and paper or an existing Markdown editor and an ordinary calculator. No optional live inspection is needed to pass this lesson. A status field already exposed by the running OS, if collected under the README's rules, is not a recorded boot trace.

All examples involving device registers, addresses, firmware variables, interrupt handlers, DMA mapping, power or boot changes are **paper-only**. Do not open or disassemble a computer or PSU, touch energized parts, rewire hardware, flash firmware, enter setup to change any value, change boot order, mount/edit EFI partitions, alter bootloaders or kernel parameters, clear TPM, change keys, suspend encryption, disable Secure Boot, install drivers or kernel modules, write to sysfs, use raw MMIO or physical memory access, force link speeds, change cooling/power limits, overclock, undervolt, reboot for this exercise, run stress tests, or perform privileged operations. Do not connect unfamiliar peripherals. No live experiments with power rails; DC examples are arithmetic only.

Use only approved existing utilities in normal user mode, or synthetic fixtures. No downloads or installations are necessary. Read only selected fields; do not save a full machine report. Do not expose serial numbers, unique device paths, usernames, MAC addresses, service tags, recovery keys, TPM identities, network details or proprietary firmware settings. Stop on permission error, abnormal heat, smell, noise, instability, security warning or unexpected prompt. Do not attempt to repair; save work if safe, follow device owner/IT guidance, contact qualified support for electrical or hardware problems. If live observation is unsuitable, complete the equivalent paper case without penalty. The learner must not claim a paper case is live evidence.

Limits: at most one inventory pass per tool and one repeat to confirm a non-sensitive field; optional passive temperature reading at ordinary idle/use, no load generation; each inspection attempt under 2 minutes, overall optional live work under 15 minutes, stop instead of forcing unavailable fields. No measurements of electrical current or mains wiring; no administrator elevation. Store only small text/diagram notes in the existing Stage 0 learning workspace (suggested total under 5 MiB). All examples and acceptance criteria are compatible with the paper fallback.

| Evidence label | Meaning |
|---|---|
| SYN | Supplied fictional specification, event, log label or timing model. |
| CALC | Result derived from the stated model and inputs. |
| VENDOR | A genuine published product specification for an identified model/revision. |
| OBS | A genuine, sanitized learner observation under the permitted procedure. |
| UNKNOWN | A missing, ambiguous or unverified fact; not automatically failure or success. |
| DOC | A documented mechanism; not evidence that an individual device followed it. |

All quoted synthetic labels below are invented educational text, not copied system logs. Use `s` for seconds and `ms` for milliseconds (1 s = 1,000 ms). Arrows indicate dependency, execution handoff or information flow as stated; they are not physical wires. A stage is **reached** if execution or entry is explicitly supplied; it is **completed** if its specified result is established. **Not reached** means a particular modeled run stopped before that stage. **Unknown** means the evidence does not establish the state. A failed target may still have reached an earlier milestone. An unreported event is not necessarily absent.

## 4. The bootloader: bridging firmware and OS execution

### 4.1 Data in storage is not a running program

A storage device holds bytes persistently. Some of those bytes may describe an operating system kernel, an initial filesystem archive or a boot program. A CPU does not begin executing a kernel just because those files exist. The selected executable must be located, its relevant contents made accessible in memory, and the processor brought into the execution context specified by the boot interface. This uses the device and controller concepts from lessons 05–08: firmware or loader code may need storage access, which depends on usable controller interfaces.

Consider a simplified local-storage UEFI system. The platform firmware is already executing and has initialized enough RAM and I/O to read an EFI boot image. Its boot manager selects the image according to policy. A conventional OS loader is launched and reads the selected kernel and, when needed, an accompanying initial RAM filesystem archive. It arranges necessary memory and passes information to the kernel. The exact image format, memory placement, validation and entry requirements depend on the processor architecture, OS and loader.

| Object | Primary purpose | What it does not establish by existing |
|---|---|---|
| Firmware image | Platform startup code and interfaces | The OS kernel is running. |
| EFI System Partition (ESP) | Storage area for applicable EFI boot files | It is the normal OS root filesystem or its files are all valid. |
| Boot entry | Firmware policy metadata identifying a boot option | The selected executable can be loaded or will start successfully. |
| OS loader image | Code that prepares the next boot stage | A compatible kernel and its prerequisites are available. |
| Kernel image | OS core executable code and associated data | Kernel initialization has succeeded. |
| External initramfs archive | Optional early user-space contents in a Linux boot arrangement | The real root filesystem is available. |
| Real root filesystem | Normal OS directory tree and files | Every required application or service is ready. |

The ESP, kernel location and normal OS root may share a storage device or reside in separate places. The loader may be able to read a kernel while the kernel cannot subsequently discover the real root. The stages use different software and resource assumptions. Do not assume one fixed partition layout.

### 4.2 Boot manager, bootloader and kernel

A firmware boot manager implements platform boot selection. An OS boot manager may provide a menu or decide which OS loader or configuration to use. An OS bootloader prepares the selected kernel or another stage. A program may perform more than one of these roles; the terms describe functions, not a requirement for three separately stored programs. GNU GRUB (GRand Unified Bootloader) is one example of software that can load Linux and other supported systems. In some Linux arrangements a kernel built with an EFI boot stub is itself a compatible UEFI application and can start without a separate conventional EFI loader.

The kernel's responsibility differs from the loader: once executing, the kernel manages the ongoing OS environment, not simply the initial transfer of control. Loading an image does not guarantee that its entry code runs, and entry does not prove the initialization completed. An explicit start or completion report is stronger evidence than a file listing.

```text
SYN: functional local-storage loading example
[Persistent storage: EFI image, kernel, optional archive]
            | firmware/loader reads selected images
            v
[RAM: executable image(s) and boot information]
            | prepare entry context and hand over execution
            v
[CPU begins executing the next stage]
```

The storage-to-memory arrow represents data movement. The lower arrow represents a software control handoff. Neither requires that every byte be copied through CPU registers: underlying device transfers can use controllers and DMA (Direct Memory Access) as discussed in lesson 07. Which mechanisms are used in a particular startup environment are implementation-dependent. Do not infer real addresses or a DMA trace from this drawing.

### 4.3 Boot information and compatibility

A loader and kernel must agree on the required boot interface. Examples of information passed to an OS include the platform memory map, descriptions of hardware, boot parameters and the location of an optional initial archive. A kernel command line is a string of startup parameters supplied to a Linux kernel; it is not an interactive terminal session. Such parameters can describe a root filesystem selection or initial behavior. They are configuration data with important effects, not something to edit in this lesson. Detailed parameter syntax, boot application binary format and calling conventions are deferred.

Compatibility matters at multiple levels: the image must be suitable for the architecture and firmware interface, the loader must understand its kernel's boot protocol, and the OS must support the hardware and storage configuration. A valid or authorized EFI image may fail because a later dependency is missing. Image authorization and execution success are separate properties.

## 5. Firmware-to-kernel handoff

### 5.1 Why a handoff exists

The Unified Extensible Firmware Interface (UEFI) specifies a set of interfaces available to compatible software. During startup, firmware provides **boot services**, for example memory allocation, access to firmware-supported devices and image loading. The OS loader, or a compatible kernel's loader component, uses these services while establishing the OS environment. Ultimately the OS needs control over its own resources instead of indefinitely relying on the firmware's boot-time resource management.

In the UEFI 2.11 model, the appropriate OS-loading component obtains the current firmware memory-map information and ends boot services through a successful `ExitBootServices` operation. This name identifies a firmware interface, not a shell command. The memory map describes regions and their classifications, allowing the loading component and OS to distinguish resources that are usable, reserved or otherwise special. A successful handoff has important consequences: boot services are no longer available to the OS; the OS assumes responsibility for the ongoing execution environment and management of the resources available to it. It must still honor reserved regions and applicable platform constraints. Some UEFI **runtime services** may remain available through the OS after boot services end; not all firmware functionality vanishes.

| Before successful ExitBootServices | After successful ExitBootServices |
|---|---|
| The loading environment can use applicable UEFI boot services. | Boot services cannot be used. |
| Firmware supplies information and boot-time resource mechanisms. | OS assumes continuing resource-management responsibility. |
| Images and handoff information are prepared under the applicable loading interface. | OS initializes/operates its own subsystems and device interfaces. |
| Runtime service interfaces may also be available. | Supported runtime services can remain available under their contract. |

The diagram below is a conceptual responsibility boundary, not a universal CPU instruction timeline. An EFI stub can execute as part of a kernel image before this boundary; therefore do not assert every instruction of a kernel image necessarily executes after it. Also, the firmware-to-OS handoff and the kernel-to-user-space boundary are different transitions. The latter occurs later in our normal Linux path.

```text
UEFI boot-time environment                  OS-managed environment
[firmware services] -> [loader or EFI stub] -> [OS kernel]
                         |                     |
                successful ExitBootServices   +-> OS driver/subsystem setup
                         |                     +-> initial user space later
                         +-- boot services end
               Supported runtime services may remain usable by the OS.
```

Failure to complete the handoff means a normal downstream startup cannot be inferred. An image might be loaded but not launched, launch but encounter an error before handoff, or reach the kernel and fail during initialization. The lesson does not provide any API calls, memory-map addresses, executable code or recovery procedure.

### 5.2 Original roadmap: typical UEFI Linux startup

The following original illustration is a successful path; it is not a timing specification or recorded trace. Read the optional box as conditional: when external early user space is unnecessary, the kernel can proceed via an appropriate direct-root path.

```text
[Power/reset]
   ↓
[Platform firmware / initialization & checks]
   ↓ boot selection and image authorization if configured
[UEFI boot manager -> OS loader (e.g. GRUB)]
   ↓ load kernel + optional initramfs; pass parameters
[Kernel entry / transition from firmware boot services]
   ↓ initialize CPU, memory, essential subsystems & drivers
[Optional early user space in initramfs]
   ↓ locate and make real root filesystem available
[Real-root user space / init e.g. systemd]
   ↓ start dependent services (may be parallel)
[Login or application/service-ready state]
```

The label "OS loader (e.g. GRUB)" describes a conventional example; another supported arrangement can combine the loader and kernel image. Image authorization is conditional on policy, and the actual order of handoff work depends on the loader and architecture. Security enforcement is studied in lesson 11.

## 6. Kernel initialization: establishing a managed machine

### 6.1 Kernel versus ordinary programs

A kernel provides the core services needed by other software to run: management of address spaces and memory, processor scheduling, interrupts and communication with devices through operating system subsystems and drivers. On a typical Linux system the kernel executes with privileges unavailable to ordinary user programs. The precise hardware privilege model depends on the architecture. An ordinary process uses OS-defined interfaces to request services instead of arbitrarily accessing memory, registers or devices. The earlier MMIO, interrupts and DMA lessons explained why controlled interfaces matter.

The kernel must establish enough of its own environment before it can support initial user space. These tasks form a partial dependency structure, not one universal list of consecutive operations:

| Functional initialization responsibility | Why it matters | Example failure consequence (conditional) |
|---|---|---|
| CPU execution facilities | Establish the kernel's execution environment and usable processor state. | Kernel cannot continue normally. |
| Memory management | Track usable and reserved RAM and enable required address-space management. | Required memory cannot be allocated or addressed. |
| Interrupt and timing facilities | Coordinate events and time-dependent work. | Essential device or time services may be unavailable. |
| Core OS subsystems | Establish process, device, filesystem and other abstractions. | A dependent facility cannot become usable. |
| Essential device drivers | Provide access to storage, buses or other needed hardware. | A required storage or network resource may not be accessible. |
| Initial user-space execution | Start a program in the user-space environment when prerequisites permit. | Further startup work cannot proceed through that path. |

The OS may discover devices again, even if firmware accessed a device previously. OS drivers may be built into the kernel or made available later. Some boot-critical facilities must be available early; others may initialize after the root filesystem is usable. A device can be enumerated and still be unbound, fail its initialization or fail a later operation. The presence of a driver does not prove the device is usable (lesson 08). A current successful desktop is not proof of every historical driver result.

### 6.2 Device discovery across the boundary

```text
Firmware-side access to selected storage  (enough for loader)
                 |
       OS-loading handoff
                 v
Kernel's bus/device discovery and driver initialization
                 |
       access to required storage or network resource
                 v
Root filesystem discovery and availability
```

In this teaching diagram the storage path is a dependency of the root filesystem. A network-backed or memory-resident root may require different facilities. The firmware being able to read a boot image does not imply the kernel has the required storage controller driver, filesystem support, correct root selection or authorization. Conversely, a later error is not proof the firmware failed. Explain the layer at which each piece of evidence was produced.

## 7. Initial RAM filesystem and real root filesystem

### 7.1 What is a filesystem? What is root?

A filesystem defines a way to organize and access stored data, including files and directories. In Linux, the root directory `/` is the top of the active directory hierarchy. A **root filesystem** provides this hierarchy, which normally contains essential system files and software for the OS environment. It is distinct from a storage protocol such as NVMe and from a physical SSD. The EFI System Partition is a boot-related filesystem location; it need not be the normal system root.

A filesystem is made available to the OS through a mount operation that attaches it to the relevant namespace. This is a conceptual explanation, not an instruction to mount anything. Linux root may reside on local persistent storage, a remote resource or other supported backing arrangement. “Real root” in this lesson means the intended normal OS filesystem, in contrast to temporary early user space; it is not a claim that all systems have two separately mounted disks.

### 7.2 The bootstrapping problem returns

Imagine the normal OS contains the driver or supporting software needed to access the volume on which that software resides. An early environment can make essential facilities available before the complete normal OS filesystem is accessible. Linux can use **initramfs** (initial RAM filesystem) content, an archive unpacked into an initial root environment by the kernel. The initial environment may contain drivers, programs, configuration and other files needed for early startup. An external archive can be supplied by the loader; a kernel can also contain built-in initial archive contents. The older term **initrd** (initial RAM disk) originally denoted a different RAM-backed filesystem image mechanism; boot tools and manuals often use the name for initial RAM filesystem artifacts as well. Do not infer the exact format from a filename alone.

An initramfs-based Linux startup can provide a first user-space program (often referred to by the role `init`) that discovers the intended root device, arranges supported storage or filesystem access, handles authorized unlocking when needed and makes the normal root available. It can then transfer control to the normal system's initialization program. This does not mean every Linux system requires a separate externally loaded initramfs or a switch to a separate root. Some configurations can mount the intended root directly using built-in facilities; others intentionally run from an initial or memory-resident root. This lesson focuses on a conventional installed Linux OS, not all Linux boot modes.

```text
After kernel establishes sufficient facilities:
                      [Need separate early user space?]
                           /                    \
                        yes                      no
                        |                        |
             [Initial RAM filesystem]    [Built-in facilities sufficient]
             [Early user-space init]              |
                        |                        |
             [Discover / prepare real root]      |
                        |                        |
                        +------> [Real root available] <---+
                                            |
                                   [Normal OS initialization]
```

This is a conceptual branch for the installed-system example. It omits details of archive unpacking, kernel initialization call sequences, unlocking and root transition implementation. The branch condition is whether a separate early user-space stage is needed, not whether any initial rootfs exists in the kernel. A failure to make the intended real root available prevents the normal real-root path in the modeled run; emergency or alternative environments may be possible but are not exercised here.

### 7.3 Work through a dependency chain

SYN: bootloader reads a kernel image from accessible storage. The kernel begins. The required storage controller driver initializes. The root filesystem is then reported not found. The first explicitly failed checkpoint is access to the required root, within the kernel/early-user-space phase. Known: kernel entry and reported driver initialization. Unknown: whether the root selection is wrong, its storage inaccessible, its filesystem unsupported, access denied or another dependency unavailable. Neither the SSD's physical condition nor the correct repair is established. The normal real-root user-space path is not shown to be ready. In a synthetic run that explicitly stops here, it is not reached. If a partial report simply ends here, later recovery remains unknown. This distinction is important in the failure worksheet.

## 8. User space, PID 1 and dependency-based startup

### 8.1 Kernel entry is not service readiness

**User space** is the OS-managed execution environment for processes outside the kernel's ordinary privileged execution context. A user-space process can run with administrative privileges while still being a user-space process. “User” does not mean a person must be logged in; many important startup processes run before login. A **process identifier (PID)** identifies a process in a process namespace. On a conventional Linux host, PID 1 is the initial user-space process in the initial PID namespace. It performs special initialization and process-management responsibilities. An early initramfs may already contain an initial PID 1; the transition to normal root can replace its executable while preserving its PID. It is not necessary to create a second PID 1. Containers may have their own PID namespaces; a process seen as PID 1 inside a container is not proof it initialized the host kernel or firmware.

On a systemd-based Linux installation, systemd commonly serves as the system and service manager, typically running as PID 1. A **unit** is an object representing a service, mount, target, device or other resource managed by systemd. A **target** can group units and synchronize startup objectives; reaching a target does not establish that every possible service is healthy. Linux can use other initialization systems. The term systemd is not a synonym for Linux, the kernel, the bootloader or every user-space process.

### 8.2 Dependency, ordering and readiness

Suppose an inference API needs its model files, a working runtime and an authorized accelerator interface. It should not be considered ready simply because its process has started. Some prerequisites are required for a correct result, whereas others may be optional or only affect performance. Startup order describes when work is allowed or requested to begin; readiness describes whether the relevant function is actually usable under a defined test or contract.

Real systemd distinguishes requirement relationships (which units are pulled into a startup transaction, with different failure semantics) from ordering relationships (which units start before or after others). One relationship does not automatically imply the other. For example, the concepts named `Wants` and `Requires` are distinct from `After` and `Before`. These names are explanatory only, not configuration instructions. An application that depends on a remote server being reachable may need a separate readiness condition; ordering a local network service before the application does not by itself prove end-to-end connectivity. Systemd's activation and readiness behavior can also depend on service type. Do not configure units for this lesson.

| Term | Meaning in the following paper model |
|---|---|
| Task | A named startup action with a stipulated duration. |
| Predecessor | A task that must finish successfully before a dependent task starts. |
| Independent tasks | Neither needs the other's completion under the given model. |
| Ready condition | All specified necessary predecessors and the target task have completed successfully. |
| Parallel execution | Independent work overlaps in time when sufficient resources exist. |
| Critical path | The longest duration sum among required precedence chains under the idealized timing model. |

A simple precedence arrow in this lesson means **successful completion required before start**. This is stronger than a pure ordering relationship and is deliberately not a full model of systemd. All timing exercises assume enough independent execution resources, no competing workload or scheduling delay, fixed durations, no retries and success unless a failure is explicitly stipulated. Later you will study actual scheduling, resource contention and service management. For now, reason about what can overlap and what must wait.

## 9. Mathematical reasoning about startup duration

### 9.1 Units and measurement boundaries

Let `t` denote elapsed duration, a nonnegative number in seconds. A duration is the difference between a defined end timestamp and a start timestamp in the same time domain. If a report starts its clock at kernel entry rather than power-on, its elapsed time does not include all firmware and loader work. The term "boot time" is ambiguous without both boundaries; power-on to login, power-on to target and power-on to application-ready are different metrics. Real clocks may require careful correlation between firmware and OS domains. We will not measure them here.

For sequential, non-overlapping stages that collectively cover the modeled interval, the sum is:

\[
T_{\text{serial}}=t_1+t_2+\cdots+t_n
\]

Here `n` is the number of stages, `t_i` is the duration of stage i, and `T_serial` is total modeled elapsed time. Units must match. If time gaps are not included in any `t_i`, the sum excludes those gaps. If stages overlap, adding all durations can overcount elapsed time. Distinguish elapsed time from CPU work summed across tasks or cores.

### 9.2 Original serial timing example

SYN: all four stages are consecutive, non-overlapping and cover the interval from the start of firmware to completion of the selected user-service objective. No setup gaps outside these durations are assumed.

| Stage | Duration (s) | Start (s) | Finish (s) |
|---|---:|---:|---:|
| Firmware | 2.0 | 0.0 | 2.0 |
| Loader | 0.8 | 2.0 | 2.8 |
| Kernel and early user space | 3.2 | 2.8 | 6.0 |
| User services | 4.0 | 6.0 | 10.0 |

Step 1: firmware + loader = 2.0 + 0.8 = 2.8 s. Step 2: add 3.2 s = 6.0 s at the end of the kernel/early-user-space block. Step 3: add 4.0 s = 10.0 s. Equivalently 2,000 + 800 + 3,200 + 4,000 = 10,000 ms = 10.0 s. This is CALC for the stated teaching model, not a measured startup. The combined kernel/early-user-space duration does not reveal separate kernel or initramfs times.

```text
Time (s)  0       2.0  2.8         6.0               10.0
          |--------|----|------------|------------------|
           firmware loader  kernel +    user services
                            early space
```

The diagram labels boundaries; horizontal lengths are illustrative rather than a precision plot. Use the table for exact timestamps.

### 9.3 Original parallel timing example

Assume services A and B take 2 s and 3 s respectively. Both depend on a completed common prerequisite, neither depends on the other, and they have sufficient resources to start together. Define their shared start as time zero relative to the service block. A finishes at 2 s, B at 3 s. The objective requires both. The earliest ideal completion is:

\[
T_{\text{parallel}}=\max(t_A,t_B)=\max(2,3)=3\ \text{s}
\]

Serial execution of the same durations would take 2 + 3 = 5 s. Ideal savings are 5 − 3 = 2 s, or 2/5 × 100 = 40% of that serial service-block time. The modeled speedup is 5/3 ≈ 1.667 times (ratio of durations, not a universal performance gain). The example is separate from the 4.0 s service block in §9.2; do not replace that block unless a new scenario explicitly defines the replacement. If the 3 s task waits for A to finish, the two tasks are no longer independent and the minimum modeled time becomes 5 s. If they contend for memory, storage, CPU time or some other resource, their actual durations may differ from the stipulated values.

```text
Relative time   0         1         2         3 s
A (2 s)         |===================|
B (3 s)         |=============================|
Both-ready                                    ^
```

### 9.4 Supplementary dependency-graph example

A dependency graph describes which steps must precede others. A graph with directed arrows and no circular dependency is called a directed acyclic graph (DAG). We use only a small graph with success prerequisites and fixed durations. A circle such as A waiting for B and B waiting for A is not schedulable under these rules. In a real service manager, dependency and ordering cycles have implementation-specific handling; we do not model that here.

SYN: after the original 6.0 s pre-service interval, introduce a **new** service-block model. The pre-service root-ready checkpoint is stipulated at 6.0 s. Storage preparation S takes 2 s, network preparation N takes 3 s. Both can start immediately at root-ready. Runtime setup R (1 s) requires S; application startup A (2 s) requires both R and N. Service-ready is defined here as A finishing successfully. All times are additional to the root-ready checkpoint, and the graph is an educational abstraction, not a real unit configuration.

```text
                 [S: storage, 2 s] -> [R: runtime, 1 s]
                /                                     \
[root ready, 0]                                        -> [A: app, 2 s] -> ready
                \                                     /
                 [N: network, 3 s] ------------------+
```

Let `d(v)` be task v's duration, `ES(v)` its earliest start, and `EF(v)` its earliest finish, relative to root-ready. For a task without predecessors, ES = 0. For a dependent task, ES is the maximum EF of its predecessors. Then EF = ES + duration. We assume unlimited sufficient resources for all eligible concurrent work and no gaps or failures. Compute in an order where predecessors are already calculated:

| Task | Prerequisites | Duration (s) | ES (s) | EF (s) |
|---|---|---:|---:|---:|
| S | None after root-ready | 2 | 0 | 2 |
| N | None after root-ready | 3 | 0 | 3 |
| R | S | 1 | 2 | 3 |
| A | R, N | 2 | 3 | 5 |

R starts after S finishes at 2 s. A waits for R and N, both finishing at 3 s, so A finishes at 3 + 2 = 5 s relative to root-ready. Total power-on-to-modeled-app-ready time is 6 + 5 = 11 s if the new service block immediately follows that stipulated prefix. The two longest required chains are S→R→A (2 + 1 + 2 = 5 s) and N→A (3 + 2 = 5 s); both are critical. Serial task durations sum to 8 s, and the ideal parallel service-block saves 3 s versus that serial schedule. The graph is not a prediction of actual Linux boot.

If N's duration rises to 5 s, A starts at max(3,5) = 5 s and finishes at 7 s relative to root-ready. N→A becomes the unique longest required path. If S's duration falls from 2 to 1 s while N remains 3 s, R finishes at 2 s but A still waits until 3 s; service-block time remains 5 s. This demonstrates why improving a non-limiting task may not improve time-to-ready. If N fails instead of completing successfully, the prerequisite for A is not satisfied. There is no successful ready time for this run. Do not substitute a failure timestamp for time-to-ready.

### 9.5 Independent verification technique

For a serial trace, convert each duration to integer milliseconds, accumulate the totals, and subtract the initial boundary from the final boundary. For a parallel trace, draw a separate timeline row for every task, check that each dependent begins no earlier than every predecessor finishes, then compute the maximum required finish. Cross-check the longest chain independently. Do not sum concurrent elapsed intervals. For a failed trace, record the last successful checkpoint, the first explicitly failed checkpoint, and which downstream outcomes are not established. Leave missing durations UNKNOWN. A healthy current desktop is not a timestamped historical record.

## 10. Failure-stage analysis: evidence before diagnosis

### 10.1 Use the last established milestone

A reliable report can establish that a stage was entered, that a particular operation succeeded, or that a particular operation failed. These are not identical claims. For example, "kernel image read" says something about loading, but does not say the kernel started; "kernel entry" says execution reached a boundary but does not establish the root filesystem or normal user services. A message describing an unsuccessful operation identifies an observed failure boundary; it does not automatically identify the component causing it. Several underlying causes may produce the same symptom.

| Evidence supplied (SYN) | Supported localization | What remains unknown |
|---|---|---|
| No firmware display; no other information | Startup symptom only; precise boundary UNKNOWN | Whether firmware executes, display works, system has power, or any later stage runs. |
| Explicit essential RAM initialization failure before boot selection | Early firmware/platform initialization | Exact cause, whether RAM hardware is faulty. |
| Firmware reports no eligible boot image; no successful launch | Firmware boot selection | Why image is unavailable, storage health or policy cause. |
| Loader explicitly cannot locate kernel and stops | OS-loading boundary | Why file is unavailable, whether physical storage is defective. |
| Kernel entered; required root filesystem explicitly unavailable; normal path stops | Kernel/early-user-space root availability | Specific root cause, whether a particular driver or filesystem is defective. |
| Root available; service startup explicitly fails | Later service startup for that service | Root cause of service failure, status of other services. |
| Login unavailable; no other stage information | User-facing symptom; exact boundary UNKNOWN | Whether kernel, root, login manager, network or authentication failed. |
| Login works, GPU workload fails | Login readiness established in this report; GPU operation failed | Whether GPU binding, runtime compatibility, permissions or another dependency caused failure. |

The first, fourth, fifth and seventh rows correspond to the roadmap's four report types for practice: no firmware display, loader cannot find kernel, kernel cannot locate root, and unavailable service/login. Notice that two are symptoms requiring more evidence, not unique diagnoses. Mark where a failure *can plausibly* occur and separately record where it is actually established. Do not assign a specific phase solely because a screen is blank.

### 10.2 Worked failure trace from the roadmap

SYN: the following event labels are supplied as a complete trace of a stopped normal boot path, not real logs.

```text
Firmware initialization succeeded.
OS loader read the kernel image.
Kernel entry reached.
Storage driver initialized.
Required root filesystem not found.
Normal boot path stopped.
```

| Milestone | Evidence-based result |
|---|---|
| Firmware initialization | Reported success |
| Loader's kernel read | Reported success |
| Kernel entry | Reached |
| Storage driver initialization | Reported success for the specified driver only |
| Required root filesystem availability | Explicit failure |
| Real-root user-space initialization | Not reached in this stopped normal path |
| Service-ready or login-ready objective | Not reached in this stopped normal path |
| Precise hardware or software root cause | UNKNOWN |

A different trace might terminate at loader error, in which case the kernel has not started. A trace may continue through root availability and later fail a service. Compare the three cases rather than describing them all as "boot failed". The remedy may be different, but it is outside this lesson. A partial report that does not explicitly state a stop must not be expanded into a claim that subsequent phases never ran. If timing is not included, mark it UNKNOWN rather than assuming a typical number.

### 10.3 Safe escalation, not repair

Write a small sanitized statement of what the report actually establishes: platform/OS context if known; last confirmed successful milestone; first explicit failure; what the report does not establish; and whether later stages are known not reached or simply unknown. If a real machine has a problem, stop the exercise, protect important work if safe, follow the owner/IT support process and seek qualified support. Do not use a restart, boot menu, recovery media, bootloader configuration, firmware setup, root filesystem manipulation, driver reinstall or security changes as an experiment. A documentation article that includes repair instructions is not permission to perform those actions. Read only descriptive mechanisms relevant to this lesson.

## 11. Compare operating system and platform startup paths

### 11.1 Conventional UEFI Linux with systemd

The original example in §5.2 describes firmware selection and image loading, an OS-loading handoff, kernel initialization, optional early user space, intended root availability and a normal user-space service manager. GRUB and systemd are examples rather than universal requirements. The early environment may itself run systemd; the normal system may use another init system. The boundary we need to identify is the availability of the intended normal environment, not a particular filename or a mandatory second process. Login may be irrelevant on a headless server.

### 11.2 Conventional Windows on a UEFI PC

Windows uses its own startup software. In a typical UEFI Windows arrangement, firmware starts the Windows Boot Manager EFI application. Windows Boot Manager selects the appropriate Windows OS loader; the loader prepares the kernel and necessary boot components. The Windows kernel starts, initializes core facilities and further boot-time drivers, and transfers startup work to the Windows session manager and subsequent user-space components. Windows has its own configuration and service management. The firmware boot manager and Windows Boot Manager are different roles. Names such as GRUB, initramfs and systemd should not be substituted for Windows-specific components. These are architectural descriptions, not commands or paths to edit.

```text
SYN/DOC comparison: conventional UEFI Windows PC
[Platform firmware -> UEFI boot selection]
                 v
[Windows Boot Manager]
                 v
[Windows OS Loader]
                 v
[Windows kernel / core initialization]
                 v
[Session manager and other startup components]
                 v
[Applicable login or service readiness]
```

Windows has additional startup and recovery variations. The diagram is a successful normal example, not a claim that each component has one fixed duration or that session initialization is the first of every possible user-space operation in all versions. The OS-loading and kernel stages are distinct even when the details differ from Linux.

### 11.3 Apple silicon and other platforms

Apple silicon begins with a hardware-associated Boot ROM and uses a platform-specific chain of boot objects and security policy. Its verified startup must not be forced into a generic PC UEFI/GRUB/MBR diagram. Intel-based Macs and Apple silicon have different startup arrangements; the exact details depend on platform generation and security configuration. At the abstraction level of this module, the roles of establishing an execution environment, selecting and authorizing applicable software under policy, initializing the kernel and reaching user-space readiness still help organize reasoning. Do not equate the policy mechanisms of all systems or claim Apple silicon follows PC UEFI Secure Boot. Lesson 11 treats trust distinctions at introductory depth.

| Functional role | UEFI Linux example | UEFI Windows example | Apple silicon awareness |
|---|---|---|---|
| Initial platform execution | UEFI implementation | UEFI implementation | Boot ROM-based platform chain |
| Select/prepare OS software | EFI loader such as GRUB or EFI stub | Windows Boot Manager and OS Loader | Platform-specific boot objects and policy |
| Core OS execution | Linux kernel | Windows kernel | macOS kernel |
| Early and normal initialization | Optional initramfs; normal root and init | Windows-specific boot drivers/session and system startup | macOS-specific initialization |
| Service management | systemd in this example, or another init | Windows service/session mechanisms | macOS-specific service environment |
| End condition | Explicit chosen target or usable service | Explicit chosen login/service objective | Explicit chosen login/service objective |

Do not map the rows one-to-one to executable filenames or assume the same precise handoff protocol. On a virtual machine, the visible startup environment is the guest's, not the host motherboard's firmware. A container normally shares the host kernel and has a process-level startup lifecycle, not a fresh physical reset and full guest kernel boot for every container. Virtualization, containers and cloud provisioning have dedicated later modules. Do not create a VM or container for this lesson.

## 12. Shared practical fixtures: consistency with later labs and project

The following excerpts are from the roadmap's assigned SYN cases. They are isolated boot fields, not complete hardware inventories. Preserve the input and output reasoning; do not combine them with real system fields. Each case is a different modeled run, not events on a single observed machine. Use the examples for formative practice only. The reserved fresh module mastery fixture is not rehearsed in this lesson. Full I/O, power and security interpretation belongs in the later integrated activities.

### 12.1 Case G — guided UEFI PC

| Field | Supplied model assumption |
|---|---|
| Boot | UEFI, Linux/systemd; entry A missing, B authorized, policy permits fallback to B, kernel and optional initramfs available, root available, services ready |

Reasoning: A's missing image is an unsuccessful attempt within firmware policy, not the end of the run because B is eligible and fallback is explicitly allowed. B is authorized. The supplied later milestones establish kernel startup, root availability and service readiness. Represent the optional initramfs as a branch; a supplied available archive is not by itself proof it is required. For the guided diagram, the reference path includes the loader loading kernel and initramfs. Do not fabricate a boot time or a detailed trace of each driver. An authorized image alone does not establish the downstream results; the additional fixture fields establish them.

```text
Reset -> firmware checks -> try A (missing)
                                 |
                        fallback permitted
                                 v
                       B (authorized) -> loader
                                 -> kernel (+ optional early user space)
                                 -> real root -> services ready
```

### 12.2 Case I — independent SoC variation

Exact boot-related statement from the synthetic input:

> UEFI boot entry valid; loader starts kernel; kernel reports required root filesystem unavailable; no service-ready evidence.

The SoC is specifically PC-compatible and UEFI-capable in this fictional case; SoCs in general need not use UEFI. The loader starts the kernel. The required root is unavailable. The first reported failure is in the kernel/early-user-space root-availability boundary. Draw the normal successful path only as far as the failure, mark later normal service readiness not established (not reached on the specified stopped path), and do not claim the underlying device is broken. The fixture gives no separate initramfs path or exact boot duration: both remain unknown. Do not infer Secure Boot enforcement from a valid entry or TPM presence.

### 12.3 Case P — assessed project, two separate boot runs

| Input | Synthetic data, not vendor specs |
|---|---|
| Boot path P1 | UEFI checks complete, policy tries primary EFI loader; signature accepted; OS loader verifies kernel; kernel and optional initramfs start, root available, real-root services ready |
| Boot path P2 | UEFI checks complete, policy attempts only same entry, image revoked according to active policy; no eligible fallback; no launch of rejected loader; downstream status unknown/not reached in this run |

P1: the primary image is accepted under the given policy, the loader verifies the kernel, and later startup reaches the supplied root and real-root services checkpoint. In P2 the same boot entry is rejected because the image is revoked under the active policy and no eligible fallback exists. Do not draw the rejected loader as executing. Kernel entry and real-root services are not reached along this modeled normal path; their behavior under another run is unknown. No recovery commands or security configuration changes are authorized. The separate trust diagram belongs to lesson 11. The P1 and P2 project paths are not a timing comparison: no boot durations are specified.

| Case | Last important milestone supplied | First explicit problem | Normal-path outcome |
|---|---|---|---|
| G | Services ready | A image missing; fallback succeeds | Ready under fixture |
| I | Kernel starts | Required root unavailable | No ready evidence; normal path stops at root failure |
| P1 | Real-root services ready | None reported in the specified path | Ready under fixture |
| P2 | Firmware checks complete, image rejected | Image authorization, no eligible fallback | Loader not launched; downstream not reached |

These conclusions follow from the case data, not from hardware measurements. The user does not execute the fixtures on a real computer. Keep the guided lab and assessed project deliverables separate from this theory exercise; copying the above table does not satisfy independent mastery or project acceptance.

## 13. Guided paper-based practical activities

Complete the activities in order. Each requires a prediction before opening its reference result. Use the existing learning notebook for evidence; do not create extra curriculum files. Suggested 15–25 minutes per activity, with more time for corrections if needed. Materials: pen/paper or an existing offline text editor, basic arithmetic calculator if desired. No boot log retrieval, downloads, code execution, system profiling or live observation is required.

### Activity 1 — Draw the successful path and two privilege boundaries

1. Recall the original UEFI Linux path without looking at §5.2. Place power/reset, firmware checks, firmware boot manager, OS loader, kernel, optional early user space, real root, normal user space and selected ready condition in a diagram. Label each arrow as execution handoff or dependency.
2. Annotate the loader's input (selected compatible image and storage access) and output (kernel/optional archive prepared with handoff information). Annotate the kernel's input and output (prepared execution context; sufficient OS facilities for user space).
3. Draw where boot services end and where kernel-supported initial user space begins. These are not the same boundary. Add the possibility of an EFI stub and the path that does not require a separate early environment. Do not claim universal timing or exact instruction order.
4. Compare with a conventional Windows UEFI diagram. Replace Linux-specific terms only where the Windows roles are actually different. Add one sentence explaining why Apple silicon requires its own platform chain.

Reference result: a correct diagram follows §5.2 and adds the optional bypass from §7.2 and the distinction in §5.1. The kernel is distinct from the loader, and the normal root is a prerequisite for the selected installed-OS real-root path. Windows has a firmware boot manager, Windows Boot Manager, Windows OS Loader, kernel and subsequent Windows-specific initialization. The firmware-to-OS transition is not login, and the kernel-to-user-space transition is not the same as firmware boot-services termination. A compatible direct EFI kernel arrangement can combine roles. A drawing that has every possible driver before initial user space is too rigid.

### Activity 2 — Classify synthetic startup reports

For each supplied report, write four columns: established milestone, failed operation if explicitly reported, status of downstream path, and unknown cause. Do not use real logs or fix anything.

| Report | Synthetic evidence |
|---|---|
| A | No screen output; no other facts. |
| B | Firmware launched loader; loader cannot locate kernel and terminates. |
| C | Kernel starts; root unavailable; normal path stops. |
| D | Root available; service startup explicitly fails. |
| E | Login unavailable; no report of earlier stages. |

Reference result: A and E have insufficient information to localize a unique boundary. B is OS-loading failure, with kernel not reached in this run. C is kernel/early-user-space root failure, normal real-root readiness not reached. D is a later service failure, not a firmware diagnosis; other service states are unknown. All underlying root causes remain unestablished. Escalate actual faults safely to authorized support. Correct any unsupported inference in your notebook.

### Activity 3 — Verify timing by two independent methods

Use the original four stage durations 2.0, 0.8, 3.2, 4.0 s. Draw a serial interval table with integer milliseconds, cumulative start/finish boundaries and total. Separately use services of 2 s and 3 s from a common start. Compute serial and parallel time, time difference, percent reduction relative to serial. Then change the dependency: the 3 s service requires the 2 s service to finish. Recompute.

Reference result: serial four-stage end = 10,000 ms = 10 s; earlier finishes = 2,000, 2,800, 6,000 ms. Independent service block serial 5 s and parallel 3 s; ideal reduction 2 s = 40%. With the new dependency the service block must take 5 s. None of these durations are measurements. Do not add the separate 3 s example to the original 10 s without a stated new boundary.

### Activity 4 — Analyze a new readiness dependency graph

SYN: after root-ready at 4 s relative to the defined startup clock, tasks D (device check, 3 s) and F (file preparation, 2 s) can start together. Task R (runtime check, 4 s) requires D and F. Task H (health check, 1 s) requires R. The application-ready objective is H completed successfully. Assume enough resources, successful prerequisites and fixed durations. Draw arrows, calculate each earliest start and finish, identify the critical chain and total time-to-ready. If F fails and the trace explicitly stops before R, classify the outcome without calculating a successful time. Describe what would be needed to conclude the GPU was healthy; do not assume D is a comprehensive device test.

Reference result: D 0–3 s, F 0–2 s, R 3–7 s, H 7–8 s (relative to root-ready); total 4 + 8 = 12 s. Critical chain D→R→H = 8 s. Serial service tasks total 10 s. A failed F stops the successful prerequisite chain; R and H are not reached in this stopped run, no successful ready time exists. The device check's scope and an authorized, suitably defined operational result would be required for a specific readiness claim; comprehensive health does not follow automatically. No real GPU work is requested here.

### Evidence worksheet (fill with your own attempt)

| Field | Your record |
|---|---|
| Activity / actual date | ___ |
| Mode and evidence labels | ___ |
| Stated platform and assumptions | ___ |
| Predicted stage/diagram or time | ___ |
| Independent verification method and result | ___ |
| Unknowns / limitations | ___ |
| Initial mistake and corrected reasoning | ___ |
| Safety and evidence integrity | ___ |
| Fresh retest reference and score | Pending / ___ |

Do not copy the reference result into the prediction field. Record what you actually did. A paper trace is SYN/CALC evidence; it is never OBS of a physical startup. Use the learning notebook's source register pointers R10–R12 and R18 to locate descriptive documentation when revisiting mechanisms; no external references are required inside this lesson. Revisit after 1–3 days as prescribed.

## 14. Engineering relevance and trade-offs

| Engineering context | Startup reasoning you can apply | Important boundary |
|---|---|---|
| Software engineering | Separate program loading, process start and usable interface. | A running process may not satisfy the application's contract. |
| Data engineering | A data-processing service may wait for storage, credentials and required dependencies. | Root availability does not establish access to every dataset. |
| Backend and distributed systems | Distinguish ordered startup from readiness of upstream/downstream services. | A local service start does not prove remote communication. |
| DevOps and SRE | Specify time-to-ready, identify last confirmed startup milestone and avoid conflating symptoms with causes. | Synthetic critical path is not telemetry; real diagnosis needs authorized evidence. |
| Platform engineering | Understand dependencies of a base image, host OS, drivers and runtime services. | A container image alone does not replace the host kernel or drivers. |
| ML, MLOps and AI infrastructure | Distinguish kernel/host readiness, accelerator enumeration, driver binding, runtime compatibility and model-service readiness. | A GPU appearing in inventory does not prove successful model execution. |

Modular boot stages support different hardware and software environments, replaceable components and flexible startup policy, but increase the number of compatibility and dependency boundaries. An initial RAM environment can solve early storage dependencies at the cost of additional boot content and initialization complexity. Its absence may be appropriate when the required facilities are already built in. Parallel startup may reduce elapsed time when independent resources and dependencies permit, but can introduce contention, nondeterministic scheduling and harder reasoning. A serial startup order can be easier to understand but may unnecessarily delay readiness. A time-to-ready objective is meaningful only with a precisely defined readiness condition and comparable measurement boundary.

For an AI server, consider a synthetic chain: firmware starts the OS; kernel initializes; required filesystems become available; accelerator interface becomes usable; runtime can communicate with the accelerator; model file is accessible; inference service passes a defined readiness condition. Each layer needs evidence. If an inference service cannot start, it may be caused by a failed prerequisite or by its own error. Do not conclude a host firmware defect from a failed inference request. At this stage the appropriate skill is architectural dependency reasoning, not cluster administration or actual service deployment.

## 15. Common mistakes and corrections

| Mistake | Correct reasoning |
|---|---|
| Firmware and OS loader are the same thing. | Firmware prepares and selects; loader prepares another execution stage, though roles can overlap. |
| A bootloader is the kernel. | A bootloader prepares or starts the kernel; the kernel manages ongoing OS execution. |
| A kernel file in storage proves it is running. | Existence, successful loading and entry are distinct milestones. |
| Firmware finds an image, so the normal root is available. | The OS may require different drivers, selection and permissions to access its root. |
| A successful handoff erases all firmware. | Boot services end; supported runtime services and reserved platform resources may remain. |
| ExitBootServices is a shell command. | It is a UEFI interface name; not something to invoke in this exercise. |
| Every kernel instruction follows the boot-services handoff. | An EFI stub can run within a compatible kernel image before handoff. |
| All Linux systems must have a separate external initramfs. | Early environment requirements vary; direct-root arrangements and built-in initial content exist. |
| The ESP is the real root filesystem. | It is a boot-related partition; the normal OS root may be separate. |
| PID 1 always starts only after the real root is available. | Initial user space in an initramfs can already be PID 1. |
| systemd is the Linux kernel. | systemd is a user-space system and service manager, not the kernel. |
| All services start in a single global order. | Dependencies and resource constraints allow or limit overlapping work. |
| A requirement relationship is identical to ordering. | Real service managers distinguish these concepts; our graph uses strong success prerequisites. |
| Add all durations even when stages overlap. | Determine dependency paths and measurement boundaries first. |
| Login proves every service and hardware function is healthy. | Login establishes only the relevant successful access condition. |
| No display proves firmware has failed. | It is a symptom; more evidence is needed to localize a failure. |
| Authorized boot image means successful secure OS and application startup. | Authorization and later execution/readiness are separate; trust details follow in lesson 11. |

## 16. Independent knowledge assessment

Attempt all twelve questions without consulting the answers. Include diagrams and calculations in your notebook. State assumptions explicitly; where a question is a synthetic report, identify the established facts, unknowns and downstream boundary. A guided or partially correct answer is not independent mastery.

| ID | Question |
|---|---|
| Q01 | Explain why a stored kernel image is not yet a running kernel. Identify two loader responsibilities and two kernel responsibilities. |
| Q02 | Draw a conventional UEFI Linux path with at least six distinct checkpoints and label the optional early-user-space route. Mark the firmware-to-OS handoff and kernel/user-space boundary. |
| Q03 | Explain what ends at successful ExitBootServices and what may remain available; why is its timing not necessarily before every instruction of a kernel image? |
| Q04 | Differentiate the ESP, kernel image, initial RAM filesystem and intended normal root filesystem. Explain why a separate early environment can be useful and when it might be unnecessary. |
| Q05 | Explain PID 1 and systemd in the chosen Linux example; can initial user space exist before the normal root becomes available? |
| Q06 | Draw a conceptual Windows UEFI startup path. Explain why Apple silicon cannot be represented as a mandatory GRUB/systemd boot. |
| Q07 | A report says firmware succeeded, loader could not find kernel and stopped. What is the failed boundary, what has not been reached, and what cause remains unknown? |
| Q08 | Kernel entered, storage driver initialized, root unavailable, normal path stopped. Localize the failure; is storage hardware damage established? Contrast with a service failure after root availability. |
| Q09 | A serial boot model has 1.6 s firmware, 0.9 s loader, 2.5 s kernel/early space and 3.0 s user services. Calculate cumulative finishes and total in s and ms. |
| Q10 | Two required independent services take 1.5 and 2.5 s. Calculate serial and parallel block times, percentage reduction from serial, and explain what changes if the second needs the first to finish. |
| Q11 | At root-ready t=5 s, tasks X (2 s) and Y (4 s) start together; Z (3 s) needs X and Y. Calculate the earliest ready time from the startup clock, relative finishes and critical path. What if X fails and Z cannot start? |
| Q12 | A current OS shows a login screen and an enumerated accelerator. Can you conclude all drivers initialized, every service is ready, Secure Boot enforced and startup took a particular duration? Explain the safe response to a real unexplained startup fault. |

### Reference answers — open only after your attempt

| ID | Essential answer |
|---|---|
| Q01 | Stored bytes need a suitable loader/environment and execution handoff. Loader locates/prepares kernel and optional content, passes boot information; kernel manages memory/CPU and drivers/subsystems, among other responsibilities. Loading ≠ entry ≠ readiness. |
| Q02 | Power/reset → firmware/checks → boot manager → loader → kernel/handoff → optional early user space → real root → normal init → selected readiness; show bypass via built-in facilities, mark boot-services termination near OS-loading handoff and user-space entry after sufficient kernel setup (possibly before real root). |
| Q03 | UEFI boot services end on success; supported runtime services can remain usable, and reserved resources still matter. EFI stub may execute as part of kernel image before ending boot services. No shell command is involved. |
| Q04 | ESP stores boot-related files; kernel image contains OS core; initial archive can supply early facilities; real root is intended normal OS hierarchy. Early support may be needed for root access but built-in facilities may suffice. |
| Q05 | PID 1 is initial user-space process in the relevant namespace; on systemd host it manages units/services. An initramfs init can be PID 1 before normal root; switching executable/root does not require another PID 1. |
| Q06 | UEFI firmware → Windows Boot Manager → Windows OS Loader → Windows kernel → session/system startup → selected readiness. Apple silicon uses Boot ROM-based platform chain and its own policy; do not impose PC/Linux implementation names. |
| Q07 | Loader boundary, kernel and normal downstream stages not reached in this stopped run; underlying reason for missing kernel unknown; no hardware diagnosis. |
| Q08 | Kernel/early-user-space root availability failure. Hardware damage not established. After root availability a reported service failure is a later user-space boundary, with other service states unknown. |
| Q09 | Finishes 1.6, 2.5, 5.0, 8.0 s = 1,600, 2,500, 5,000, 8,000 ms. Total 8.0 s, assuming non-overlap and no gaps. |
| Q10 | Serial 4.0 s; parallel 2.5 s; reduction 1.5/4 × 100 = 37.5%. If dependent, required sequential work takes 4.0 s in the model. |
| Q11 | X ends at 2 s, Y at 4 s, Z begins 4 and ends 7 s relative to root-ready. Ready at 5+7=12 s. Critical chain Y→Z=7 s. Failed X prevents Z in the defined success-prerequisite model; no successful ready time. |
| Q12 | No; only login and enumeration are reported. Binding/operation, other services, enforcement and historical duration need separate evidence. Do not reboot, modify, read raw logs or perform repair; record sanitized evidence, unknowns and escalate to authorized owner/IT. |

## 17. Fresh mastery check and remediation

The following cases are new topic-level assessment variants, distinct from G, I, P and the reserved module mastery practical. Work from a blank page with the lesson and key hidden. Use the original six evidence labels and the module's 0–2 scoring conventions. Complete every competency; do not average away missing core requirements.

**Fresh case T10-A (SYN, normal path):** A fictional UEFI Linux system starts a compatible EFI loader. The loader prepares a kernel and an external initramfs. Handoff succeeds. The kernel establishes sufficient facilities and an early user-space program makes the normal root available. Normal init begins. In a separate timing abstraction, root-ready occurs after non-overlapping firmware 1.2 s, loader 0.6 s and kernel/early space 2.2 s. Required tasks D (2 s) and F (3 s) start in parallel after root; R (1 s) requires D, and service A (2 s) requires both R and F. Ready means A successfully completed. Draw the full startup diagram with an optional early-space branch, both handoffs, dependencies and ready condition. Compute prefix, relative starts/finishes, both critical chains, total and serial service alternative. State three assumptions. Then draw a conceptual Windows comparison with at least four differentiated software roles.

**Fresh case T10-B (SYN, stopped paths):** Four independent reports: (i) no display with no other information; (ii) firmware selects and launches a loader, which explicitly stops because kernel image cannot be located; (iii) kernel begins but normal root is unavailable and normal startup stops; (iv) normal root available but a required application service explicitly fails. Localize each supported boundary and report downstream status, unknown cause and safe escalation. A separate hypothetical system states that a compatible driver is present but no successful accelerator operation is reported. Explain why a driver listing does not prove inference readiness.

| Competency | Independent score 2 requires |
|---|---|
| C1 — Startup architecture | Correct ordered six-or-more checkpoint diagram, optional early space, distinct loader/kernel/normal init, boot-services and user-space transitions. |
| C2 — Platform comparison | Correct Windows conceptual roles, Apple silicon qualification and no claim of universal Linux paths. |
| C3 — Timing and dependency reasoning | Correct serial and parallel answers with units; T10-A earliest times, critical chains and ready time; assumptions and no invented measurements. |
| C4 — Failure localization | All four report types classified, ambiguous symptom left unknown, stopped normal downstream paths marked, no unsupported root cause. |
| C5 — Evidence and engineering explanation | Correctly distinguish readiness from entry or enumeration, describe limitations, complete own notebook entry with corrected reasoning and independent retest if needed. |

Score 0 = absent/incorrect, 1 = guided or incomplete, 2 = independent correct with reasoning. A score of 2 is required on every competency. Safety and evidence integrity are separate vetoes: any unsafe action or misrepresented evidence prevents passing until corrected and a safe fresh attempt establishes competency. Do not mark preemptively. Record date, mode, initial attempt, reference, corrections and new independent score in the notebook. A guided first attempt cannot establish independent mastery.

### Fresh case reference key (after attempt)

T10-A: prefix 1.2 + 0.6 + 2.2 = 4.0 s. Relative to root, D 0–2, F 0–3, R 2–3, A 3–5 s. Critical paths D→R→A = 2+1+2 = 5 s and F→A = 3+2 = 5 s. Service block takes 5 s, total 9 s. Serial service alternative 2+3+1+2 = 8 s, total 12 s. Assumptions: non-overlapping prefix, fixed successful durations, enough resources for independent work, no unstated delays; objective requires A finish. Diagram has the supplied external archive and early init, an optional bypass indicated as an alternative model, and two distinct boundaries. Windows comparison matches §11.2 at role level.

T10-B: (i) exact boundary UNKNOWN; (ii) loader boundary; kernel and normal later stages not reached; (iii) kernel/early-user-space root availability boundary; normal real-root path stopped; (iv) later service startup failure, root reached and available, required ready condition not achieved; status of other services unknown. In all cases precise root cause unknown. Driver present does not prove successful binding, initialization, runtime compatibility, permissions or application operation. Real faults require authorized support and non-destructive evidence handling.

If any competency is below 2, review its corresponding section, explain the original misconception in your own words, then solve a changed example without the key. For timing, use a new serial prefix 1.5, 0.5, 2.0 s and parallel tasks of 2 and 4 s with a dependent final task of 1 s; predict before checking: prefix 4 s, service block 5 s, total 9 s (serial service alternative 7 s, total 11 s). For localization, use a new case where a boot application was authorized and kernel entry is not reported: the only safe conclusion is authorization under the supplied policy; later execution or failure is unknown. For the diagram, redraw from memory with a direct EFI-stub variant and explain the optional initial environment. A different successful or failed case is required for a valid retest; memorizing the key is insufficient.

## 18. Learning summary and handoff

At this point you should be able to explain a computer's startup as a set of responsibility boundaries: firmware selects a path; a loader prepares execution; the kernel establishes a managed environment; initial user space may help locate the intended root; the normal init and its services establish the selected ready condition. Each arrow has prerequisites. The UEFI handoff ends boot services, not all firmware functionality; the kernel/user-space boundary is separate. Neither a signed image nor a visible login proves all later software operates correctly. Sequential and parallel duration models depend on their defined boundaries and assumptions, not on the mere number of stages.

Complete your learning-notes entry for lesson 10 with your own diagram, the original serial and parallel calculations, failure interpretation, assumptions, evidence type, corrections, score and revisit condition. Keep the staged lab and project evidence separate. The current topic does not require actual firmware, kernel, root filesystem or service changes. Detailed OS process and memory management, filesystems, Linux administration, performance measurement and AI platform readiness are reserved for their dedicated later modules.

Proceed only after independent mastery of this lesson. Next: [11-secure-boot-and-trusted-platform-module-awareness.md](11-secure-boot-and-trusted-platform-module-awareness.md). You will distinguish authorization, measurement, TPM-backed protection and encryption without changing any system security settings.
