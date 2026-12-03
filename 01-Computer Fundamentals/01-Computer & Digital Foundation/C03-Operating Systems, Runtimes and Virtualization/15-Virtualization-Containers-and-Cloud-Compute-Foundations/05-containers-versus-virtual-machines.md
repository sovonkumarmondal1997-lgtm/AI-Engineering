# 05 — Containers versus Virtual Machines

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**Previous lesson:** `04-virtual-machines-versus-emulation.md`

## 1. Introduction

Imagine that two developers are working on Python applications. The first application requires one version of a library; the second requires an incompatible version. Installing both into the same Python environment causes dependency conflicts. A separate virtual machine for each application could solve the problem, but each machine would also need an operating system and virtual hardware. Is there a way to separate the applications without booting a separate guest operating system for each one?

An application container is one possible answer. It provides an execution environment for an application and its processes, normally with a separately prepared filesystem and controlled access to selected operating system resources. In the ordinary Linux-container architecture, those processes still use the same Linux kernel as other processes in their execution host. A full virtual machine, in contrast, presents a virtual computer on which a guest operating system runs its own kernel.

These mechanisms solve different problems. Packaging a Python API consistently is not the same as providing a different kernel, and neither is equivalent to obtaining permission to execute arbitrary untrusted code. A cloud VM can itself host many containers. Containers and VMs are therefore complementary technologies, not necessarily alternatives at the same layer.

**Central principle:** A full VM virtualizes a machine interface; an ordinary application container creates a controlled process environment using operating system facilities. Both ultimately consume physical resources.

## 2. Prerequisites and learning objectives

### 2.1 Recall before beginning

| Earlier study | Readiness question |
|---|---|
| Module 08 — Operating Systems and Process Management | What is a process? What is a system call? Which component schedules threads? |
| Module 09 — Operating System Memory Management | Why do ordinary processes have separate virtual address spaces? |
| Module 10 — Filesystems, Files and Data Formats | What is a filesystem path? How does a permission differ from a filename? |
| Module 12 — Programs, Languages and Runtime Foundations | What does an executable need from its operating system and libraries? |
| Module 14 — Computer Security, Privacy and Reliability | Why are authentication, authorization and isolation different? |
| Lessons 01–02 | Which kernel runs inside a full VM? What does the hypervisor do? |
| Lesson 03 | What distinguishes configured resources from utilization? |
| Lesson 04 | Why does matching an instruction set not prove complete binary compatibility? |

If any answer is unclear, revisit the appropriate lesson. No Docker installation, cloud account or running VM is required here.

Write two initial sentences in `learning-notes.md`: one describing a VM and one describing a container. Do not worry if your definitions are incomplete. At the end, revise them using the architecture and resource distinctions learned here.

### 2.2 Learning objectives

By the end of this lesson, you should be able to:

- Distinguish a native process, an application container and a full virtual machine.
- Explain the responsibilities of a kernel, user-space libraries, a container image, a container engine and a runtime.
- Draw the execution paths of native Linux processes, two ordinary Linux containers, two full VMs and Linux containers inside a desktop-managed VM.
- Explain how process views, resource controls and permissions contribute to container isolation, without confusing them with a separate kernel.
- Identify the kernel, instruction-set, user-space, device and security requirements of a workload.
- Compare startup, resource usage, isolation, portability, data persistence and operational burden using explicit assumptions.
- Calculate a conservative resource budget and distinguish its result from measured performance.
- Select, reject or defer an execution environment based on requirements and evidence; explain why neither a VM nor a container is automatically safe for untrusted workloads.

## 3. Begin with a native process

### 3.1 What happens when an application runs?

Consider a Python program that reads a local text file and calculates the number of lines. Python runs as a process. It executes machine instructions on a CPU and uses operating system services for opening and reading the file. It cannot simply decide that it owns the entire computer or read arbitrary physical memory.

The operating system kernel provides the underlying mechanisms for scheduling, virtual memory, filesystem access, networking and device access. System calls are controlled entry points through which user-space software requests kernel services. Many high-level library calls eventually make one or more system calls, but not every function call requires entering the kernel.

```text
Application code
       |
Python interpreter and user-space libraries
       |
       | system calls as needed
       v
Operating system kernel
       |
Physical CPU / RAM / storage / network devices
```

The kernel schedules the process alongside other runnable tasks. It enforces address-space boundaries and checks permissions when the process requests protected resources. The CPU also executes ordinary user-space instructions directly; the diagram does not mean that every instruction is interpreted by the kernel.

### 3.2 Why separate applications?

A native process already has some isolation. Two applications normally have distinct virtual address spaces and may execute under different user accounts. They can nevertheless encounter incompatible shared libraries, use the same filesystem paths, compete for the same resources, or interfere through authorized shared resources.

A Python virtual environment can separate many Python package dependencies without requiring machine virtualization. It does not provide a separate kernel, and it is not designed as a complete system-level security sandbox. If that is enough for a trusted local script, creating a container or VM might add unnecessary complexity.

The choice begins with the actual problem:

| Problem | Potential solution to investigate |
|---|---|
| Conflicting Python packages only | Separate Python environments |
| Need consistent user-space libraries and process environment | Application container |
| Need a different supported OS kernel or kernel configuration | Full VM or suitable physical system |
| Need to execute high-risk untrusted software | Separately approved security architecture and threat assessment |

These are candidate directions, not permission to install or run anything.

## 4. What is an application container?

### 4.1 Definition and purpose

In this lesson, an **application container** means a process or set of processes started in a prepared environment with controlled resource views, access and, where configured, resource usage. The ordinary Linux implementation relies on Linux kernel mechanisms. It is not a miniature physical computer and does not ordinarily boot a separate kernel for each container.

A container can package the application's executable, interpreter, libraries and supporting files. It also has runtime settings, which can define the initial program, permitted resources and filesystem layout. The packaging helps reproduce the application environment across compatible execution hosts. It does not remove all dependencies on the host.

### 4.2 Essential terminology

| Term | Meaning | Example or distinction |
|---|---|---|
| Container image | A packaged filesystem and configuration artifact used to prepare an application environment | A Python interpreter, its libraries and application files packaged together |
| Container | An instantiated execution environment with runtime configuration and state | A running API process using the packaged files |
| Container engine | Higher-level software that manages images and container lifecycle operations | Docker Engine is one example |
| Container runtime | Software responsible for preparing and controlling the process environment | An OCI-compatible low-level runtime is one possible component |
| Execution host | The environment whose kernel services the container processes | Physical Linux host or Linux guest VM |
| User space | Programs and libraries outside the kernel's privileged execution domain | Python, shell, library code |
| Kernel | Privileged OS component implementing system services and resource management | Linux kernel shared by ordinary Linux containers on an execution host |
| Root filesystem | The filesystem tree presented as the application's root | May contain Linux user-space directories and libraries |

The term runtime can mean a programming-language runtime (for example, Python) or a container runtime. They are not interchangeable. A Python runtime executes Python programs. A container runtime prepares and manages an operating system process environment in which Python may run.

Docker is one ecosystem for managing containers; a container does not require the Docker brand in its definition. The Open Container Initiative (OCI) defines interoperable image and runtime specifications, but individual engines and platforms can organize their internal components differently.

### 4.3 Image versus running process — preview

An image is not a running process. It can be used as an input to prepare multiple independent container instances. Each instance may have its own runtime state, and it may be stopped, restarted or removed according to the engine's lifecycle model. A stopped container need not lose its writable state merely because its main process exited. Removing the container is a different operation.

```text
Packaged image (files + configuration)
                  |
        +---------+---------+
        |                   |
        v                   v
   Container A          Container B
   Process state A      Process state B
   Mutable state A      Mutable state B
```

The same image does not require both instances to share their mutable application state. Explicitly configured shared storage or services can allow them to exchange data. Detailed layers, tags, digests and lifecycle behavior belong to Lesson 07.

## 5. How containers work internally

### 5.1 The usual Linux-container execution architecture

Consider a physical Linux machine running two trusted applications in separate ordinary containers. The engine and its supporting runtime components prepare the environments; the kernel implements the actual process scheduling, memory management, filesystem operations and resource controls.

```text
      Container A                 Container B
+-----------------------+   +-----------------------+
| Python API process    |   | Data utility process  |
| Libraries and files A |   | Libraries and files B |
| Configured views A    |   | Configured views B    |
+-----------+-----------+   +-----------+-----------+
            |                           |
            | Linux system calls        |
            +-------------+-------------+
                          v
                 Shared Linux kernel
        (scheduling, memory, files, networking,
               resource and access controls)
                          |
                   Physical hardware

Engine/runtime: prepare, start, manage and stop the process
                environments using OS facilities.
```

The engine is part of the management and setup path. It does not need to receive and forward every application instruction or every syscall. Once the process is running, ordinary Linux system calls enter the Linux kernel. The exact management components and auxiliary processes vary with implementation.

The two containers can have different user-space distributions. For example, an application may use Ubuntu-based user-space libraries and another may use Alpine-based user-space libraries. Neither ordinary container needs to boot a separate Ubuntu or Alpine kernel. Both must be compatible with the Linux kernel and supported CPU execution environment available to them.

### 5.2 A conceptual startup sequence

The following is a simplified responsibility-oriented sequence, not an exact API trace or an instruction to run a container:

1. An authorized operator requests an execution environment for a trusted, compatible image and supplies the required runtime settings.
2. The container engine and supporting components resolve the artifact and prepare its filesystem. Different platforms use different methods for obtaining and assembling it.
3. The runtime arranges selected process, mount and network views; applies requested resource controls and access restrictions where supported; and prepares the process environment.
4. The runtime starts the designated application process with the configured executable, arguments, user identity and other settings.
5. The application executes ordinary CPU instructions and requests operating system services through the shared kernel.
6. Lifecycle management records changes such as process exit and handles cleanup of runtime resources according to the implementation and requested operation.

No separate full guest OS boot is intrinsic to this ordinary container model. Some application containers run multiple processes or even a user-space init program. That does not imply a separate guest kernel. Conversely, sandboxed container technologies can introduce additional kernel-like or VM boundaries; do not generalize the diagram to every container-labelled product.

### 5.3 Trace a file read

Suppose an application reads a synthetic file `/app/input.txt` that is already present in its prepared filesystem. The Python library and interpreter request a file operation. The Linux kernel resolves the path according to the process's filesystem view, checks the applicable access controls, and serves the read from cache or the backing filesystem/storage as necessary. The returned bytes become available to the process.

```text
Container process: read /app/input.txt
           |
           v
Linux syscall interface
           |
           v
Shared Linux kernel
  - process filesystem view
  - path resolution and access checks
  - filesystem and cache handling
           |
           v
Backing storage if physical I/O is needed
```

Two container processes can both see a path called `/app/input.txt`, yet the path can refer to different underlying files because of the filesystem view prepared for each process. If both are deliberately given access to the same storage, their operations can affect shared data. A separate path view is not proof that data is private or backed up.

### 5.4 Isolation building blocks — introductory intuition

| Mechanism | Question it helps answer | What it does not establish by itself |
|---|---|---|
| Linux namespaces | What view of selected OS resources does this process have? | How much CPU or memory it is allowed to consume |
| Linux cgroups (control groups) | How are groups of processes accounted for and subject to supported resource controls? | A separate guest kernel or complete access control |
| Filesystem permissions and mount configuration | Which files and paths may be accessed under this configuration? | That all network or device access is denied |
| Capabilities, syscall filtering and security policies | Which privileged operations or access requests are allowed? | That software has no vulnerabilities |

The runtime may configure, create, join or inherit resource views depending on the requested environment. Isolation is not identical across every runtime configuration. A namespace can provide a separate process ID view, for example, but the kernel still schedules all those processes. A cgroup limit can reduce a workload's permitted consumption, but it is not a security sandbox or a guarantee of reserved hardware. Lesson 06 develops these mechanisms in greater depth.

## 6. Compare a native process, a container and a full VM

### 6.1 Full virtual machine architecture

Recall from Lessons 01–03 that a full VM presents virtual hardware such as processors, memory and devices. The guest operating system has its own kernel instance. That kernel schedules guest processes, manages guest memory and handles the guest's system calls. The virtualization layer and host-side components coordinate access to the actual physical hardware.

```text
        Virtual Machine A           Virtual Machine B
      +-------------------+       +-------------------+
      | Application A     |       | Application B     |
      | Guest userspace A |       | Guest userspace B |
      | Guest kernel A    |       | Guest kernel B    |
      | Virtual hardware A|       | Virtual hardware B|
      +---------+---------+       +---------+---------+
                |                           |
                +-------------+-------------+
                              v
                  Virtualization layer and
                  host-side device services
                              |
                       Physical hardware
```

This is a generalized full-VM model. It is not a diagram of every hypervisor's host operating system placement. For example, Hyper-V uses a root partition and child partitions; KVM/QEMU combines Linux kernel virtualization interfaces and user-space machine/device support.

If Application A requests a file read, it invokes the guest kernel's system call interface. The guest may satisfy the request from cache or issue a request to its virtual disk. The virtualization and backing-storage mechanisms then handle the underlying I/O as needed. Guest applications do not normally call the physical host kernel's syscall interface directly just because their VM uses host resources.

### 6.2 One comparison in a single view

```text
Native Linux process       Ordinary Linux container       Full virtual machine
--------------------       ------------------------       --------------------
Application                Application                    Application
User-space libraries       Packaged user-space files      Guest user space
Process environment        Configured process environment Guest kernel
Linux kernel               Linux execution-host kernel    Virtual hardware
Physical hardware          Physical hardware*             Virtualization layer
                                                          Physical hardware

* In this column the Linux engine is native to the physical host.
  If the engine is inside a VM, the Linux kernel is a guest kernel
  and additional virtualization layers belong below it.
```

Each option provides some degree of separation. The boundary of the native process is not identical to that of a configured container, and the boundary of either is not identical to a guest machine.

| Question | Native process | Ordinary Linux container | Full VM |
|---|---|---|---|
| What runs the application? | OS process | OS process(es) in configured environment | Guest OS process(es) |
| Which kernel handles application syscalls? | Current OS kernel | Linux execution-host kernel | Guest kernel |
| Is a separate machine interface required? | No | No, not in the ordinary model | Yes |
| Can the workload choose an independent kernel? | Not per process | Not per ordinary container | Within supported guest/platform constraints |
| Where are libraries obtained? | Current environment | Prepared user-space files and configured mounts | Guest filesystem/environment |
| Are resources physically independent? | No | No | No, unless specifically backed by dedicated resources |

### 6.3 Why kernel ownership matters

Suppose an engineering team needs to test software that depends on a particular kernel feature not supported by the current execution host. Packaging different user-space files in a container does not install that missing feature into the shared host kernel. A compatible VM with the required guest kernel may be a better candidate, provided its architecture, virtual device support, authorization and capacity are suitable.

A separate guest kernel also allows a team to reboot a test guest without intentionally rebooting the other guests on the physical system. However, that independence is limited by shared infrastructure: a host failure, resource exhaustion or a problem in common backing storage can affect several guests.

## 7. Linux containers on Windows, macOS and Linux desktops

### 7.1 Why the physical desktop OS may not be the container host

Linux binaries depend on a Linux-compatible syscall interface. A native Windows kernel or macOS kernel does not simply become a Linux kernel when a Linux image is supplied to a desktop container application. A common solution is to run a Linux environment inside a managed virtual machine, then use that Linux kernel as the execution host for Linux containers.

Docker Desktop is a concrete example. Its Linux-container execution architecture can include a managed Linux VM on Windows and macOS. On Windows, the backend can use WSL 2 or Hyper-V as appropriate for the supported configuration. Docker Desktop for Linux also uses a VM, unlike an ordinary native Docker Engine installation on Linux. No installation, backend change or service start is required for this lesson.

```text
                Physical desktop computer
                            |
               Host operating environment
                (Windows / macOS / Linux)
                            |
          Platform virtualization + integration
                            |
                   Managed Linux VM
           +--------------------------------+
           | Container A     Container B    |
           |    |                |          |
           |    +---- Linux -----+          |
           |          kernel                |
           | Runtime and engine components  |
           +--------------------------------+
```

The Linux kernel belongs to the managed VM. It is both a guest kernel relative to the physical desktop and the execution-host kernel relative to the ordinary containers inside that VM. The host/guest words depend on the boundary being described.

### 7.2 Windows containers are a separate case

The preceding discussion is specifically about Linux containers. Native Windows containers use Windows container mechanisms. Windows container platforms can support different isolation modes, including process isolation and Hyper-V isolation, with distinct kernel boundaries and compatibility requirements. Do not conclude that all containers on Windows necessarily share one Linux kernel or that every container on Windows runs in the same VM model.

Lesson 08 explains WSL 1 versus WSL 2 and kernel ownership in more detail. For now, recognize that WSL 2 uses an actual Linux kernel in a managed VM. A Linux shell or an application window on Windows is not by itself evidence of which backend is active.

### 7.3 Nested resource boundaries

A desktop's physical RAM must support the host OS, the virtualization/integration overhead and the managed Linux VM. Inside the VM, Linux and its containers compete for the VM's available resources. A container memory limit applies within that environment; it does not expand the VM's resources or make physical RAM unlimited.

```text
Physical host capacity
    |-- host workload reserve
    |-- virtualization overhead (outside VM)
    `-- managed VM memory budget
          |-- guest kernel + engine + services
          |-- container A resource demand
          `-- container B resource demand
```

When estimating capacity, count the shared VM budget once at the physical-host level. Within the VM, account for its own component demand. Do not add the same container demand again outside the VM if the VM budget already includes it. Do not assume that the VM budget is a fixed or observed allocation: it may be a planning figure or a configured maximum depending on the platform.

## 8. Portability, persistence and lifecycle

### 8.1 What containers make portable

Containers can make application packaging and configuration more reproducible because applications carry much of their user-space environment. They do not eliminate compatibility requirements. A correct environment selection checks at least the following:

| Compatibility dimension | Example |
|---|---|
| OS kernel family and interfaces | A Linux application image normally needs a compatible Linux execution environment. |
| ISA and binary architecture | An x86-64 binary does not run natively on Arm64 merely because it is packaged. |
| Required kernel features | Some software needs kernel capabilities that are unavailable or prohibited. |
| User-space dependencies | Native extensions may require particular library and ABI compatibility. |
| Devices and accelerators | GPU availability depends on hardware, driver, runtime and approved device exposure. |
| Runtime configuration | Required data, permissions, network services and environment settings may differ. |

For an Arm64 execution host, prefer an appropriate compatible Arm64 image if one exists and is authorized. A multi-platform image can offer separate variants. A supported emulation mechanism may enable certain foreign-architecture binaries, but compatibility and performance must be evaluated separately. This is a connection to Lesson 04, not a request to install an emulator.

A virtual machine image also has portability limits: compatible ISA, supported virtual devices, firmware, hypervisor features, disk format and applicable licensing can matter. Moving an artifact does not guarantee that the whole workload will operate correctly.

### 8.2 Example: a Python API

Suppose a trusted Python inference API needs a specific interpreter and libraries. It uses an ordinary supported Linux kernel and CPU-only model execution. It does not require direct access to an unusual device or a special kernel module.

A compatible container image can package the interpreter, libraries and application code. Its runtime environment must still provide permitted access to model artifacts, input/output data and any approved services. There is no need to assign a separate guest kernel solely to separate these user-space packages. If a managed desktop Linux VM is used, that VM still forms part of the execution environment and resource budget.

Reproducibility is stronger when code, dependencies, model version, data assumptions and runtime settings are recorded. Packaging does not guarantee identical numerical predictions across different hardware, library versions, precision choices or nondeterministic workloads.

### 8.3 What happens to data?

Many container systems provide a container-specific writable filesystem layer over packaged image content. A process can write temporary outputs there. Removing the container can remove its associated writable layer; a normal stop/start is not the same as removing and recreating the container. Persistent data should be managed through an explicitly designed storage mechanism with a separate lifecycle, access controls and backups.

```text
Container process
      |-- read packaged files from prepared image content
      |-- write temporary files to container-specific writable state
      `-- use approved persistent storage at configured paths
                (separate retention and backup decisions)
```

A full VM may store persistent files on a virtual disk backed by a host file or a storage service. Shutting down a guest does not ordinarily erase the virtual disk. Deleting a VM and its associated storage, or using explicitly temporary storage, can change this behavior. Check the actual lifecycle policy rather than relying on the word VM.

**Persistence is not a backup.** A persistent volume or virtual disk can still be corrupted, accidentally deleted or made inaccessible. Data retention, access controls and recovery testing are separate responsibilities. Do not mount real directories or create storage for this lesson; use paper diagrams only.

## 9. Security boundaries and engineering trade-offs

### 9.1 Different isolation mechanisms

A conventional VM introduces a separate guest kernel and machine virtualization boundary. This often provides a useful separation between workloads with different trust requirements. Ordinary containers rely directly on their common kernel and its configured controls. If a kernel vulnerability or misconfiguration permits boundary violations, the impact may extend beyond the affected container.

A VM is not inherently immune to boundary failures. Hypervisors, device models, management interfaces, shared storage and networking can contain vulnerabilities or be configured unsafely. Physical or virtualization layers do not replace authorization or software security.

Think about three distinct questions:

- **Isolation:** Which resources and execution boundaries separate workloads?
- **Authorization:** Who is permitted to access which resources or perform which actions?
- **Trust:** What evidence supports running this code, artifact or workload under the proposed controls?

A successful runtime start is not proof of all three. For high-risk untrusted code, a separate approved threat assessment is required. Even a proposed VM must be evaluated for its configuration, connectivity, privilege, patching, data exposure and residual risks.

### 9.2 Threat-model intuition

A threat model describes what must be protected, from whom, through which boundaries and under what assumptions. It helps an engineer choose controls rather than treating a technology label as a guarantee.

| Asset or risk | Foundational control or decision |
|---|---|
| Host or guest secrets | Do not embed credentials in artifacts or grant unnecessary access. |
| Untrusted image or executable | Verify provenance and obtain authorization; do not execute unknown artifacts. |
| Shared kernel failure | Evaluate the impact on all affected workloads; choose isolation suitable for trust requirements. |
| Excessive permissions | Apply least privilege; avoid privileged execution or unnecessarily exposed devices. |
| Resource exhaustion | Plan headroom and resource controls; do not intentionally stress a shared host. |
| Shared storage | Restrict access; plan persistence, retention and backups. |
| Unwanted network exposure | Do not expose ports or alter network policy without permission. |
| Management interface access | Restrict who can control workloads; do not expose or mount the Docker socket. |

A container-management interface may be highly privileged. Having access to it can allow broad changes to the environment controlled by the engine. A command typed on a laptop can also target a remote daemon depending on configuration. For this module, do not query or change a daemon, inspect unrelated resources, or start the runtime merely to complete an exercise.

### 9.3 Compare trade-offs without universal rankings

| Dimension | Native process | Ordinary container | Full VM |
|---|---|---|---|
| Startup work | Start application process | Prepare process environment, then start application | Initialize virtual machine, guest OS and application (or resume an existing state) |
| Resource overhead | Usually little additional packaging infrastructure | Can avoid per-workload guest kernel and OS services; engine, storage and networking still cost resources | Often includes guest OS and virtualization overhead; actual amount varies |
| Compatibility | Bound to current OS/runtime | Portable user space within compatible execution environments | Independent supported guest OS and virtual hardware |
| Isolation | Ordinary OS process protections | Configured shared-kernel controls | Separate guest kernel and hypervisor boundary |
| Persistence | Application and filesystem design | Writable layer and separate persistent storage policy | Guest filesystem, virtual disks and separate storage policy |
| Maintenance | Maintain native environment | Maintain image, runtime, host kernel and configurations | Maintain guest OS, virtualization platform and application |
| Operational burden | Simple for small trusted tasks | Convenient for packaged services, but needs lifecycle and security management | Useful for full-system requirements, with guest and platform management |

A container often requires less startup work than booting a new full guest OS, but a running or resumed VM may be immediately available while a large container image is still being prepared. A native engine and a desktop engine with a managed VM have different overheads. Disk/network I/O, hardware acceleration, application initialization and caching can change performance. No architecture label proves a particular latency or throughput.

## 10. Worked resource and performance examples

All inputs in this section are **synthetic planning assumptions**, not actual system specifications or benchmark results. Use the same units consistently.

### 10.1 Memory budget: two workloads

A hypothetical host has 16 GiB of usable RAM, with 8 GiB protected for its existing OS and applications. Two trusted CPU-only applications each require a planned 2 GiB of application memory. Compare three designs:

| Assumption | Two local VMs | Two native Linux containers | Two containers in one managed Linux VM |
|---|---:|---:|---:|
| Protected host reserve | 8 GiB | 8 GiB | 8 GiB |
| Per-workload application budget | 2 GiB each | 2 GiB each | 2 GiB each, inside VM |
| Additional per-VM guest services | 1 GiB each | Not applicable | Accounted inside managed VM |
| Outside-VM virtualization overhead | 0.5 GiB each | Not applicable | 0.5 GiB total |
| Shared native-engine overhead | Not applicable | 0.5 GiB | Not applicable |
| Shared managed VM budget | Not applicable | Not applicable | 5.5 GiB, including both apps and 1.5 GiB internal overhead |

Define planning demand as the sum of the protected host reserve and additional resource budgets at the same host boundary.

**Option A — two separate VMs**

- Guest budget per VM: 2 + 1 = 3 GiB.
- Additional host-side overhead per VM: 0.5 GiB.
- Host planning demand: 8 + 2 × (3 + 0.5) = 15 GiB.
- Remaining planning headroom: 16 − 15 = 1 GiB.

**Option B — two ordinary containers on native Linux**

- Application budget: 2 × 2 = 4 GiB.
- Shared engine allowance: 0.5 GiB.
- Host planning demand: 8 + 4 + 0.5 = 12.5 GiB.
- Remaining planning headroom: 16 − 12.5 = 3.5 GiB.

**Option C — two containers in a managed Linux VM**

- Inside the VM: 2 + 2 + 1.5 = 5.5 GiB.
- At the physical host: 8 + 5.5 + 0.5 = 14 GiB.
- Remaining planning headroom: 16 − 14 = 2 GiB.

All three pass this simplified arithmetic bound. They are not automatically authorized, compatible or performant. The native-container option has a smaller planned demand under these particular assumptions, not necessarily on every machine. Do not compare different host OSs as if the reserve and overhead are identical in reality. Do not mistake the illustrative application budget for an enforced memory limit.

If the host instead has 12 GiB available in total but all other assumptions stay unchanged, all three plans exceed that capacity. This does not prove that a real machine cannot run the applications using another approved configuration; it means these specific budgets do not pass the planning check. Do not shrink headroom simply to force a pass.

### 10.2 Disk budget: separate images versus separate VM disks

Synthetic host free disk: 50 GiB. Preserve 20 GiB free for the host. Compare two application environments with 1 GiB temporary writable demand each.

- VM option: two backing allocations of at most 12 GiB each, including their application data. Total planned demand = 20 + 2 × 12 = 44 GiB; remaining beyond reserve = 6 GiB.
- Native container option: 4 GiB packaged content total after assumed sharing, 2 × 1 GiB writable demand, 3 GiB planned persistent storage and 2 GiB engine/metadata allowance. Total planned demand = 20 + 4 + 2 + 3 + 2 = 31 GiB; remaining beyond reserve = 19 GiB.

The container case assumes a known combined footprint. Image-layer sharing, storage drivers, temporary files and persistent data growth can change it. A compressed transfer size is not sufficient evidence of unpacked storage requirements. VM snapshots and dynamically growing disks can also change physical use. The two totals are illustrative planning bounds rather than measurements.

### 10.3 Startup time versus workload execution time

Suppose an already available image and an already configured VM have the following entirely fictional task timings:

| Phase | Container | Full VM |
|---|---:|---:|
| Prepare/start execution environment | 3 s | 25 s |
| Initialize application and dependencies | 12 s | 12 s |
| Execute the task | 80 s | 80 s |
| Total elapsed time | 95 s | 117 s |

Under these assumptions the elapsed-time reduction relative to the VM case is (117 − 95) / 117 × 100 ≈ 18.8%. The task execution phase is identical in the fixture. Calling the application itself 18.8% faster would be incorrect. If both environments were already warm, the result could change. If the container needed a large image transfer, the result could change again.

To make a real comparison, define an equivalent workload, dataset, software version, CPU/memory allocation, architecture, storage path, warm/cold state, repeated measurement procedure and acceptance metric. Record each phase separately. Do not run benchmarks or resource stress tests for this lesson.

## 11. Industry applications and decision methodology

### 11.1 Software, data and AI engineering

| Scenario | Candidate approach and reasoning | Additional checks |
|---|---|---|
| Local trusted Python script with only dependency conflicts | Native process in a separate Python environment | Library and interpreter compatibility |
| Reproducible CPU-only inference API | Trusted compatible application container | Model/data access, resource budgets, API security and supported runtime |
| Testing two kernel versions | Appropriate VMs with distinct guest kernels | Architecture, device support, available capacity and permission |
| CI worker for a build pipeline | VM-backed worker that runs trusted containers | Build provenance, worker isolation, artifact and secret handling |
| Database for a development test | Container or VM depending on requirements | Explicit durable data policy, backup and resource constraints |
| GPU inference | Container on a compatible approved accelerator host or VM | Hardware, driver/runtime compatibility, device access and memory |
| Multi-tenant AI platform | Layered isolation architecture selected through threat assessment | Tenant identity, authorization, network/data boundaries and residual risk |

These examples describe architecture choices, not production deployment instructions. Detailed image builds, orchestration, GPU configuration and cloud deployment belong to subsequent curriculum areas.

### 11.2 Select by mandatory requirements first

A useful decision record starts with the workload, not the technology. Ask:

```text
Define workload and required kernel/OS/ISA
                  |
                  v
Is the candidate compatible? ---- no/unknown ---> Reject or defer
                  |
                 yes
                  v
Is the trust boundary suitable and authorized? -- no/unknown --> Reject or defer
                  |
                 yes
                  v
Do resource, storage, network and cost constraints pass?
                  |                       |
                 yes                  no/unknown
                  |                       v
                  v                 Reject or defer
Compare eligible candidates by convenience,
reproducibility, maintenance and measured performance
```

Unknown mandatory conditions cannot be counted as passes. A simple option should be preferred when it meets the requirements, but a lightweight option that cannot provide the required kernel or isolation boundary is not a valid substitute.

### 11.3 Common misconceptions and diagnostic reasoning

| Claim or symptom | Better explanation or next evidence question |
|---|---|
| “A container is a small VM.” | Ordinary containers are process environments, not independently booted guest kernels. Some specialized products add VM isolation. |
| “Ubuntu and Alpine containers must have different kernels.” | Different user-space files can run on the same compatible Linux kernel. |
| “My container is slow, so containers are slow.” | Investigate workload, resource limits, backing storage, CPU compatibility, VM backend and initialization separately. |
| “It ran on another machine, so the image is portable everywhere.” | Check OS, architecture, dependencies, driver and runtime configuration. |
| “The container is isolated, so I can give it any secret.” | Isolation is not authorization or proof of trustworthy code. |
| “Restarting and removing a container are identical.” | The operations have different lifecycle consequences; check storage policies. |
| “A VM's guest has free RAM, so the physical host must be healthy.” | Guest metrics and host metrics describe different boundaries. |
| “The smaller image guarantees lower peak RAM.” | Image storage and process memory are different quantities. |
| “Docker Desktop has no VM overhead because it runs containers.” | Inspect the actual backend architecture; Linux containers may share a managed Linux VM. |

In an authorized investigation, distinguish an observed symptom from a diagnostic hypothesis. A high CPU percentage or a slow request does not establish the cause. Request appropriate sanitized evidence from the owner, such as the intended platform, workload resource requirements, configured limits, storage path type and the measurement interval. If evidence is missing, mark the cause unknown rather than changing settings.

## 12. Guided practical activity — compare execution environments

**Purpose:** Practice drawing kernel boundaries, evaluating workload fit and calculating conservative resource budgets. This is a lesson-level exercise, not the later guided lab or assessed project.

**Materials:** Paper or an existing plain-text editor in your approved private workspace, and a calculator if available. Use synthetic inputs only. Estimated activity time: 35–50 minutes.

**Safety contract:** No downloads, software installation, Docker/VM starts, daemon queries, firmware changes, privileged operations, host mounts, exposed ports, network connections or cloud provisioning. Do not inspect actual keys, environment variables, private logs, unrelated containers or employer systems. Do not run any workload or benchmark. All outputs below are worked paper examples, not live evidence.

### 12.1 Draw four architecture stacks

Draw and label:

1. One native Linux process on a physical Linux host.
2. Two ordinary Linux containers on a native Linux execution host.
3. Two full VMs on a physical host, each with its own guest kernel.
4. Two Linux containers within one managed Linux VM on a Windows desktop.

For each, identify the application, user-space dependencies, kernel servicing its syscall, virtualization layer if any, physical hardware and the components shared across workloads. Draw a separate arrow for setup/lifecycle management so that it is not confused with the syscall path.

**Expected result:** In stack 2 both containers use the same native Linux kernel; in stack 3 each VM has its own guest kernel instance; in stack 4 both containers share the Linux guest kernel inside the managed VM, not the Windows kernel.

### 12.2 Classify three workloads

| Workload | Requirement | Expected candidate or rejection |
|---|---|---|
| A — trusted Python API | Linux user-space libraries, supported ordinary Linux kernel, matching ISA, CPU-only | Compatible container is a candidate; VM also possible if independently suitable. |
| B — OS compatibility test | Independently selected guest kernel, supported ISA and no network | Appropriate VM is a candidate; ordinary shared-kernel container rejected. |
| C — unfamiliar executable from an unverified source | Unknown origin, permissions and potential effects | No authorized execution candidate; separate review required. |

For each, explain why the native process, ordinary container or VM does or does not meet the requirements. For workload C, do not choose a VM solely because it is a VM. Explain what is unknown and why it blocks execution.

### 12.3 Compare a changed resource fixture

Synthetic physical host: 14 GiB usable RAM; preserve 7 GiB. One trusted app requires 3 GiB planned memory.

- Native container: 0.5 GiB additional runtime allowance.
- Full VM: 1.5 GiB guest services plus 0.5 GiB outside-VM overhead.
- Desktop container: managed VM budget 5 GiB, including the app; additional outside-VM overhead 0.5 GiB.

Calculate each independently. Do not assume all options run simultaneously.

| Design | Planned physical-host demand | Remaining beyond reserve and additional budgets |
|---|---:|---:|
| Native container | 7 + 3 + 0.5 = 10.5 GiB | 3.5 GiB |
| Full VM | 7 + 3 + 1.5 + 0.5 = 12 GiB | 2 GiB |
| Desktop container | 7 + 5 + 0.5 = 12.5 GiB | 1.5 GiB |

A 14 GiB planning capacity fits all three fixture totals. The desktop app's 3 GiB is already counted within the 5 GiB managed VM budget. Do not double-count it. None of these numbers verifies actual usage, availability or authorization.

### 12.4 Trace data and security boundaries

Draw a temporary report in a container's writable state and a durable report in an explicitly managed storage resource. Predict what could happen if the container is removed. Name the backup and access questions that still need answers. Next, draw a shared kernel and identify why a shared kernel vulnerability can be relevant to both containers.

### 12.5 Record evidence

In `learning-notes.md`, record:

```text
Lesson: 05 — Containers versus Virtual Machines
Date:
Evidence class: Simulated (workloads and diagrams)
Evidence class: Calculated (arithmetic based on synthetic inputs)
Candidate and rejected alternatives:
Kernel ownership:
Capacity budget and units:
Trust and compatibility assumptions:
Unknown conditions:
Correction to my initial definitions:
Live resources created: none (if the paper exercise alone was followed)
```

If an actual operation occurred outside the exercise, do not claim that nothing was created; stop and record the situation accurately. Do not claim actual cloud balances, measured performance or security validation. No local observation is mandatory to achieve the conceptual learning objectives.

## 13. Independent practice

Complete these activities without reading their answer guide first. All scenarios are hypothetical; no actual software or infrastructure should be created.

### Exercise 1 — kernel ownership

A physical Windows workstation uses a managed Linux VM. Inside that VM there are two ordinary Linux containers, each with a different user-space distribution. A separate full Linux test VM also runs on the physical workstation.

Draw the three kernel ownership relationships. Identify which two applications share a kernel and why different user-space distributions do not establish kernel independence.

### Exercise 2 — reject an incompatible environment

A test requires an independently selected guest kernel and a compatible x86-64 execution environment. The only available ordinary container host is Arm64 with a Linux kernel that lacks the required feature. No approved alternate hardware or emulation path has been established.

Explain why packaging different libraries does not fix either requirement. State the candidate category to investigate and the correct decision until compatibility and authorization are confirmed.

### Exercise 3 — memory admission

A synthetic host has 12 GiB RAM and a protected reserve of 6 GiB. Two workloads require 2 GiB each.

- Native container design: shared overhead 0.5 GiB.
- VM design: each workload needs 1 GiB guest services plus 0.5 GiB host overhead.
- Desktop container design: shared Linux VM budget 5 GiB, including both workloads and internal services; outside-VM overhead 0.75 GiB.

Compute planned demand and remaining headroom for all three. Which fail the arithmetic bound? Which remain only candidates? Explain the result if a separate guest kernel is a mandatory requirement.

### Exercise 4 — persistent data and trust

Two instances of a trusted image each generate a report in their private writable state. The instances are removed and replaced. Explain the possible effect on those reports, how a separate persistence policy changes the design, and why the policy is not equivalent to a backup.

A colleague then proposes running an unverified image with the host filesystem and management socket available to it. Explain why the proposal must be rejected for this exercise, independent of its resource cost.

### Exercise 5 — fair comparison

Synthetic cold-start timings for two execution environments:

| Phase | Container | VM |
|---|---:|---:|
| Environment preparation | 40 s | 8 s |
| Application initialization | 10 s | 10 s |
| Workload execution | 60 s | 60 s |

Compute totals and the percentage by which the VM total is lower than the container total in this scenario. Explain why the result is not a universal VM performance advantage. Name at least four conditions to control in a real comparison.

### Independent practice — answer guide

1. The two ordinary Linux containers share the managed VM's Linux kernel. The independent full Linux test VM has a distinct guest kernel. Windows has its own kernel at the physical desktop boundary. A different user-space distribution does not create another kernel instance.
2. The shared kernel cannot be replaced merely by substituting the container filesystem. Arm64 and x86-64 native machine instructions also differ. An appropriately supported full VM or other approved compatible environment is a candidate category, but no currently admissible option is established. Defer and identify the missing evidence; do not change the host or install anything.
3. Native containers: 6 + 2 × 2 + 0.5 = 10.5 GiB, remaining 1.5 GiB. VMs: 6 + 2 × (2 + 1 + 0.5) = 13 GiB, exceeds capacity by 1 GiB. Desktop containers: 6 + 5 + 0.75 = 11.75 GiB, remaining 0.25 GiB. Both container designs pass arithmetic only. If each workload requires an independently selected kernel, the ordinary shared-kernel candidates do not satisfy it and the proposed two-VM design fails memory admission. No admissible design is established.
4. The reports can be lost when the writable state is removed. Explicitly managed persistent storage can retain the reports under its own lifecycle policy, but still needs access control, retention and backup/recovery planning. Unverified code with broad host or management access is not authorized; refuse the proposal rather than attempting to test its boundary.
5. Container: 40 + 10 + 60 = 110 s. VM: 8 + 10 + 60 = 78 s. Relative reduction = (110 − 78) / 110 × 100 ≈ 29.1%. Only the synthetic total changed; task execution is equal. Control workload/data, hardware and ISA, software versions, resource allocation, warm/cold state, storage and network conditions, and repeated measurement procedures.

## 14. Knowledge assessment

Attempt the questions closed-book. Then consult the answer guide. Suggested self-assessment: two points per question (one for correct conclusion, one for correct reasoning); aim for at least 34/40, with every safety-critical question answered correctly. This is a lesson-level practice target, not a replacement for the module's final assessment criteria.

| No. | Question |
|---:|---|
| 1 | What is an application container in the ordinary Linux model? |
| 2 | What is the difference between a container image and a running container? |
| 3 | How does a Python runtime differ from a container runtime? |
| 4 | Why can separate native processes still encounter dependency conflicts? |
| 5 | Which kernel services system calls from two ordinary Linux containers on one native Linux execution host? |
| 6 | Which kernel services a full VM's application system calls? |
| 7 | Does every ordinary user-space instruction require the kernel to execute it on the application's behalf? |
| 8 | What is the difference between namespaces and cgroups at an introductory level? |
| 9 | Why is a PID namespace not a guarantee of unlimited or dedicated memory? |
| 10 | Can two containers with different Linux user-space libraries use the same kernel? |
| 11 | What additional architectural layer may exist when running Linux containers using Docker Desktop on Windows/macOS? |
| 12 | Why can a container image not automatically make foreign-ISA instructions natively executable? |
| 13 | Which option is a candidate for testing an independent supported guest kernel, and why? |
| 14 | Why is a pinned or trusted image not sufficient to guarantee identical workload behavior everywhere? |
| 15 | Does removing a container necessarily retain reports in its writable layer? |
| 16 | Is a persistent volume the same as a backup? |
| 17 | A host has 16 GiB RAM, an 8 GiB reserve, two 2 GiB app budgets and 1 GiB shared overhead. What is planned demand and remaining headroom? |
| 18 | Why must resource-fit arithmetic not be treated as measured performance or permission to run? |
| 19 | Why is an ordinary container not a complete security sandbox for arbitrary untrusted software? |
| 20 | Why is running an unverified workload in a full VM not automatically an approved alternative? |

### Answer guide

| No. | Expected reasoning |
|---:|---|
| 1 | It is a process environment with prepared files, configured views and controls, using the Linux execution host's kernel in the ordinary model. |
| 2 | An image packages content and configuration; a container instantiates an environment with lifecycle and runtime state. |
| 3 | A language runtime executes the program; a container runtime prepares and controls its operating system process environment. |
| 4 | Processes may share libraries, filesystem paths and other resources; address-space isolation does not separate all dependencies. |
| 5 | The same Linux kernel instance belonging to that execution host. |
| 6 | Its own guest OS kernel; the virtualization layer supports the guest's virtual machine interface. |
| 7 | No. Ordinary user-space instructions execute on the processor; kernel entry is required for particular system services/events. |
| 8 | Namespaces organize selected resource views; cgroups account for and can control groups' resource use. |
| 9 | PID visibility is a separate mechanism from resource accounting and limits; underlying memory is finite. |
| 10 | Yes, when both user-space environments are compatible with the shared kernel and execution architecture. |
| 11 | A managed Linux VM whose actual Linux kernel serves the Linux containers; exact backend depends on platform/configuration. |
| 12 | Packaging does not change the machine instruction set; use compatible binaries or separately supported translation/emulation. |
| 13 | An appropriate full VM, because its guest kernel can be selected independently within platform constraints. |
| 14 | Kernel features, CPU/ISA, devices, configuration, data and nondeterministic operations can differ. |
| 15 | No. Removing it can remove its writable layer; durable outputs require a defined storage policy. |
| 16 | No. Persistence does not establish independent recoverable copies or successful recovery. |
| 17 | 8 + 2 × 2 + 1 = 13 GiB; 16 − 13 = 3 GiB remaining beyond planned demand. |
| 18 | Values are assumptions and do not establish actual consumption, contention, security, compatibility or authorization. |
| 19 | It relies on a shared kernel and configured controls; bugs, excessive permissions, exposed interfaces and misconfiguration can undermine the boundary. |
| 20 | VM isolation also has limitations; workload trust, permissions, configuration, resource/cost constraints and applicable security assessment are still required. |

Questions 15, 16, 18, 19 and 20 are safety/evidence-critical. If any is incorrect, revise the corresponding explanation and repeat a changed-case test before claiming conceptual mastery.

## 15. Mastery verification and transition

### 15.1 Closed-book mastery check

Draw the native process, ordinary Linux containers and full VMs without copying the diagrams. Then add a managed Linux VM under the container stack and explain which kernel is a guest relative to the physical desktop and a host relative to the containers.

Verify that you can:

- Explain the startup and syscall paths without describing the runtime as a universal instruction interpreter.
- Explain why an ordinary container shares a kernel while a full VM has its own guest kernel.
- Separate packaging, resource controls, isolation and authorization.
- Identify a workload for which a container is an appropriate candidate and a different-kernel workload for which it is not.
- Explain why unfamiliar software cannot be run solely because a VM or container is available.
- Correctly calculate the guided and independent resource examples, without double-counting nested VM demand.
- Distinguish temporary container state from deliberately managed persistent data.
- Explain why a planning calculation or synthetic timing fixture is not a benchmark.

Record which conclusions you can justify, which errors you corrected, and which concepts require another review. If a prerequisite or a mandatory safety distinction remains unclear, revisit it. Completing the paper exercises demonstrates conceptual reasoning only; it does not establish live container administration or production security competence.

### 15.2 Corrected mental model

A native process is a program executing within an existing OS environment. An ordinary application container is a configured process environment with packaged user-space content and operating system controls, sharing the execution host's kernel. A full virtual machine is a virtual computer with its own guest kernel. Containers can run inside VMs. All of them depend on finite physical resources and appropriate trust, compatibility and authorization decisions.

### 15.3 Next lesson

`06-namespaces-cgroups-and-container-resource-isolation-intuition.md`

The next lesson develops the two Linux mechanisms introduced here: namespaces for selected resource views and cgroups for resource accounting and control. It will build on the process and shared-kernel architecture established in this lesson.

Do not proceed until you can independently explain the kernel boundaries and solve the comparison exercises correctly.
