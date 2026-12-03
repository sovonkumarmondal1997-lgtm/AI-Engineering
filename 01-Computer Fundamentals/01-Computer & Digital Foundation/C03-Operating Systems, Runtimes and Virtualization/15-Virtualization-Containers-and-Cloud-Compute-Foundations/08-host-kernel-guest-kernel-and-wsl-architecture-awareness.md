# Lesson 08 — Host Kernel, Guest Kernel and WSL Architecture Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `08-host-kernel-guest-kernel-and-wsl-architecture-awareness.md`

## 1. Introduction

In Lesson 02, you examined hypervisors and the boundary between a physical machine and a guest OS. Lesson 04 separated instruction-set compatibility from emulation. Lesson 05 introduced shared-kernel containers, Lesson 06 explained namespace and resource controls, and Lesson 07 established the distinction between a container image and an executing process. This lesson connects those ideas to a common engineering workstation: a Windows computer that also provides a Linux development environment.

Suppose a developer uses a Windows editor, a Bash terminal and a Python-based data-processing service packaged in a Linux container. All three applications appear on the same desktop. But they need not use the same kernel, filesystem or resource boundary. The Windows application may use the Windows kernel, the Linux program may run in WSL 2, and the service may run inside a container in a managed Linux environment. Looking at the desktop alone does not tell you where the software actually executes.

The central question is therefore not merely **Which operating system is installed on this computer?** It is **Which kernel services the particular process, and what execution environment supplies its resources?**

This understanding helps you avoid installing incompatible libraries, interpreting guest memory as physical memory, expecting a Windows driver to behave like a Linux driver, or moving project data to the wrong storage environment. It also prepares you for Linux administration, containerized backend development and AI infrastructure work.

This is an architecture-awareness lesson. It does not teach WSL installation, distribution conversion, hypervisor administration, Docker engine deployment, advanced networking or GPU driver configuration.

## 2. Prerequisites and learning objectives

### 2.1 Prerequisite diagnostic

| Earlier topic | Recall | Readiness question |
|---|---|---|
| Module 08 — Operating Systems and Process Management | User mode, kernel mode, system calls and scheduling | Who enforces access to a file when a process requests it? |
| Module 12 — Programs, Languages and Runtime Foundations | Native executables, libraries, runtime and ABI | Why might a Linux binary be incompatible with Windows even on the same CPU? |
| Lesson 02 — Hypervisors | Guest execution and virtualization boundary | Does a full virtual machine normally use the host OS kernel for guest system calls? |
| Lesson 04 — Virtual Machines versus Emulation | ISA and translation | Is translating an operating system interface the same as translating CPU instructions? |
| Lesson 05 — Containers versus Virtual Machines | Shared versus separate kernels | Which kernel normally services a Linux container's system calls? |
| Lesson 07 — Container Images versus Running Containers | User-space image content, runtime and storage | Does a normal Linux application image boot an independent Linux kernel? |

Supporting recall: Module 09 (virtual memory), Module 10 (filesystems), Module 11 (terminals), Module 13 (networking), Module 14 (security), Lessons 03 and 06 (resource measurement and limits).

Expected responses: the kernel enforces applicable access checks; the CPU ISA alone does not determine OS ABI compatibility; a full VM normally uses a guest kernel; OS interface translation and CPU instruction translation are different; a Linux container normally uses its execution host's Linux kernel; an ordinary application image packages user-space files and does not boot a separate kernel. Revisit gaps before continuing.

Write two initial sentences in `learning-notes.md`: (1) what a kernel does; (2) what you think happens when a Linux command runs on Windows. Keep these initial answers for comparison with your final explanation.

### 2.2 Learning objectives

By the end of this lesson, you should be able to:

1. Identify physical hardware, the physical host OS, execution host, host kernel, guest kernel, user space and a Linux distribution.
2. Trace the system-call destination for a native Windows program, a native Linux program, a WSL 1 Linux program, a WSL 2 Linux program and an ordinary Linux container.
3. Explain why WSL 1 is an OS-interface compatibility mechanism and WSL 2 uses a real Linux kernel in a managed VM.
4. Explain why ordinary WSL 2 distributions may have separate user spaces without each owning a separate kernel or independent physical memory.
5. Draw a Docker Desktop WSL 2 backend and distinguish it from alternative desktop VM backends and a native Linux engine.
6. Identify cross-filesystem access, interoperability, network and device-compatibility boundaries without assuming universal behavior.
7. Interpret `wsl --list --verbose` and `uname -srm` in the correct context, distinguishing distribution type, kernel release and machine architecture.
8. Compare host, VM and container resource reports using explicitly scoped units and evidence.
9. Reason about a local AI development environment's compatibility, storage, isolation and resource fit without configuring or provisioning one.
10. Record observations, assumptions, calculations and blocked checks honestly and verify the concepts independently.

## 3. Kernels, user space and system-call boundaries

### 3.1 The kernel is not the entire operating system

A kernel is the central privileged part of an operating system. It manages execution, memory and access to devices and other protected resources. An operating system also includes supporting services, libraries, utilities and interfaces. A terminal application or shell belongs to user space; it does not replace the kernel.

| Term | Meaning | Example |
|---|---|---|
| Physical host | Computer providing the actual hardware | A laptop with CPU, RAM, SSD and network adapter |
| Host OS | Operating system of the physical host, or the immediate hosting OS when context is specified | Windows on a laptop; Linux inside a VM hosting containers |
| Host kernel | Kernel of the specified hosting environment | Windows NT kernel or a container host's Linux kernel |
| Guest OS | OS executing inside a full VM | Linux in a conventional VM |
| Guest kernel | Kernel of that guest OS | The Linux kernel handling guest system calls |
| User space | Non-kernel execution environment for programs and libraries | Bash, Python, libc and ordinary applications |
| Distribution | A packaged Linux environment containing a selected set of OS components and applications | Ubuntu or Debian; in WSL the distribution supplies user space while WSL manages the kernel for ordinary WSL 2 operation |

The word *host* is relative. The physical Windows computer hosts a WSL 2 VM; the Linux environment inside that VM can be the execution host for a Linux container. Calling both of these the host without qualification creates ambiguity.

### 3.2 How a system call crosses the boundary

A program may request a file read through a high-level library. The library can perform work in user space or invoke a system call when kernel services are required. A system call is a controlled entry into the OS's privileged interface, not permission for the application to execute arbitrary kernel code.

```text
Native Linux example (conceptual)

  Python application / interpreter       user space
            |
  runtime and library functions
            |
  Linux system-call interface  ---------- privilege boundary
            |
  Linux kernel: file access, permissions, cache, I/O
            |
  device and storage stack
            |
  physical storage (or virtual device if this is a guest)
```

The kernel may satisfy a read from cached data; not every request causes physical disk activity. A guest kernel can manage its own file cache and send I/O through virtual devices when necessary. The hypervisor and host-side infrastructure mediate relevant underlying resources. The guest system call is not itself a call to the physical host's OS ABI.

Native Windows applications commonly use Windows APIs and supporting libraries, which invoke Windows kernel services where required. Not every Windows API call is a system call; some operations can finish entirely in user space. The important point is the ultimate OS boundary for protected operations.

### 3.3 Three kinds of compatibility

| Compatibility dimension | Question | Example failure |
|---|---|---|
| Instruction-set architecture (ISA) | Can the processor or supported execution mechanism execute these instructions? | An x86-64-only binary on an Arm64 environment without supported translation |
| OS binary interface (ABI) | Does the execution environment implement the expected executable format, calling conventions and OS interface? | A Linux executable launched as an ordinary Windows process without a compatible mechanism |
| Runtime and application dependencies | Are the necessary libraries, interpreter, versions, permissions and devices available? | A Linux Python wheel requiring a library not present in the environment |

An x86-64 Windows program and x86-64 Linux program may use the same CPU instruction family but target different operating system interfaces. WSL addresses Linux execution on Windows through architecture-specific mechanisms; it does not by itself make every foreign-ISA application or driver compatible. Likewise, a compatible CPU does not guarantee that a particular application can access the GPU.

## 4. Native execution, guest execution and shared-kernel execution

### 4.1 Native Windows and native Linux

```text
Native Windows                     Native Linux

 Windows application                Linux application
 Windows user-space libraries       Linux user-space libraries
         |                                  |
 Windows kernel interface           Linux kernel interface
         |                                  |
 Windows NT kernel                  Linux kernel
         |                                  |
 device stack                       device stack
         |                                  |
 physical hardware                  physical hardware
```

These are simplified OS views, not a claim that every workstation lacks firmware, security hypervisors or other system layers. The relevant application boundary remains the OS kernel providing its services.

### 4.2 Conventional Linux VM on a Windows machine

```text
  Linux guest: application + Linux userspace
                         |
                  Linux guest kernel
                         |
           virtual CPU / memory / disk / NIC
                         |
        virtualization layer + host management/I/O
                         |
                  physical hardware

  Windows host applications use the Windows kernel
  in the host-side environment, not the Linux guest kernel.
```

There are distinct operating system kernels in this arrangement. The guest kernel schedules guest tasks and interprets guest system calls. The virtualization layer coordinates virtual resource access. Specific implementations place the hypervisor and management OS differently; retain the architecture distinctions from Lesson 02.

### 4.3 Ordinary Linux containers on an execution host

```text
  Container A: program and user-space files
        |                                   Container B: program + files
        |                                               |
        +------------------+----------------------------+
                           |
                  Linux execution-host kernel
           (namespaces, cgroups, access controls)
                           |
              physical or virtual hardware
```

Two ordinary Linux containers can use different user-space distributions but still share one kernel. A container runtime sets up the execution environment; it does not become a replacement kernel. Isolation of filesystem or process views is separate from CPU/memory accounting and security policy.

A Linux container can run on native Linux or inside a Linux VM. From inside a container, a system-information command might report a kernel release associated with the VM rather than the physical desktop OS. The command's output must be interpreted relative to the process running it.

### 4.4 Kernel ownership is not exclusive hardware ownership

A guest kernel owns its own OS execution boundary, but does not necessarily own physical CPU cores or RAM exclusively. Containers share a kernel, but may have different resource limits and permissions. The presence of a separate kernel is an architectural property; it is not proof of complete security, dedicated hardware or sufficient performance.

## 5. Windows Subsystem for Linux (WSL)

WSL is a Windows facility for running Linux environments alongside Windows applications. A developer can use Linux user-space tools without manually administering a conventional guest VM. The implementation differs substantially between WSL 1 and WSL 2. A distribution's WSL version is its execution architecture, not its Ubuntu/Debian release number or its Linux kernel version.

### 5.1 WSL 1 — Linux-compatible OS interface

WSL 1 implements a Linux system-call compatibility layer coordinated with Windows. It does not boot a Linux guest kernel for the Linux distribution. When a supported Linux executable requests an OS service, Windows-side subsystem components implement the required Linux semantics, using Windows kernel functionality where applicable. A Linux operation need not map one-to-one to a Windows operation.

```text
 WSL 1 Linux application + Linux user-space libraries
                         |
            Linux-compatible system-call interface
                         |
          WSL 1 compatibility implementation
                  (Windows-side components)
                         |
                   Windows NT kernel
                         |
                  Windows device stack
                         |
                   physical hardware
```

For example, a Linux process creation request must have Linux-compatible semantics. Windows process creation interfaces have different semantics, so a compatibility component may need to coordinate multiple operations instead of simply renaming the call. Some Linux kernel-specific behavior is difficult or impossible to reproduce in this architecture. WSL 1 therefore does not offer the same Linux kernel facilities as a WSL 2 environment.

This form of OS-interface compatibility is distinct from emulating a complete machine or translating a foreign CPU's instruction set. It is not correct to draw a Linux guest kernel beneath a WSL 1 Linux distribution.

### 5.2 WSL 2 — an actual Linux kernel in a managed VM

WSL 2 uses virtualization to provide a Linux kernel in a lightweight VM managed by WSL. Linux processes invoke Linux kernel services rather than relying on Windows-side translation of their ordinary Linux system calls. The managed VM cooperates with Windows for devices, resource management, networking and interoperability.

```text
       Windows physical host
  +-------------------------------------------------------+
  | Windows applications    WSL management / integration |
  |          |                           |                |
  |     Windows kernel                  |                |
  |                                      v                |
  |         +------------------------------------------+  |
  |         | WSL 2 managed Linux utility VM           |  |
  |         | Distribution A: Linux tools and libraries |  |
  |         | Distribution B: Linux tools and libraries | |
  |         |           |                  |           |  |
  |         |           +--------+---------+           |  |
  |         |                    v                     |  |
  |         |            shared Linux kernel           |  |
  |         |            virtual resources             |  |
  |         +------------------------------------------+  |
  |              virtualization / host-side I/O          |
  +-------------------------------------------------------+
                     physical CPU/RAM/SSD/NIC
```

The box represents the physical Windows hosting system and its managed Linux environment. It is not a literal claim that the hypervisor executes above the Windows kernel. Hyper-V-style management and execution components have separate architectural roles.

The ordinary WSL 2 distribution model can provide distinct filesystem and process environments while sharing the managed Linux kernel and VM resources. Distribution A and B are not automatically two independent full VMs. The exact sharing arrangement of specialized or separately isolated environments may differ; this lesson concerns the ordinary WSL distribution model.

### 5.3 Trace a Linux file read in WSL 2

1. The Linux application calls its runtime or library.
2. When a kernel operation is needed, the application invokes the Linux system-call interface.
3. The Linux kernel checks access and resolves the file through the appropriate filesystem and mount.
4. If the file is in the distribution's virtual Linux disk and the data is not cached, the guest storage stack can issue a request to a virtual disk.
5. Host-side infrastructure services the virtual storage request using the underlying Windows storage system and physical storage as required.
6. The requested data returns through the guest kernel and user-space interface to the application.

If the target is a Windows file exposed through a cross-filesystem mechanism, the filesystem integration path differs. The Linux syscall still enters the Linux kernel, but serving that particular file may require host-side components. The exact transport, caching and metadata behavior depend on the backend, version and configuration.

### 5.4 WSL 1 versus WSL 2: architecture comparison

| Dimension | WSL 1 | Ordinary WSL 2 |
|---|---|---|
| Linux guest kernel | No | Yes, in managed VM |
| Linux OS interface | Windows-side compatibility implementation | Actual Linux kernel interface |
| Full VM required for the distribution model | No Linux guest VM for WSL 1 | Managed lightweight Linux VM |
| Kernel-specific features | Limited by implemented compatibility | Broader Linux kernel facilities, subject to kernel build and environment support |
| Filesystem access | Windows-integrated representation; behavior depends on location | Linux distribution filesystem, virtual storage and integrated Windows-file access |
| Resource reporting | Compatibility-layer view | Linux VM/environment view; not necessarily physical host totals |
| Container execution | Not the ordinary backend for a native Linux container engine requiring Linux kernel facilities | Suitable for supported Linux container backends |
| Typical engineering decision | Consider if an existing workload specifically requires this compatibility architecture | Consider for Linux kernel-dependent tools, subject to requirements and authorization |

Neither architecture guarantees that all programs, drivers or devices work. Do not conclude that WSL 2 is faster for every workload. File location, resource pressure, application behavior and backend implementation matter. Choosing or changing a WSL version is outside this lesson.

### 5.5 Distribution version, WSL version and kernel release

The following values describe different things:

- A distribution release identifies its user-space software package set and release lifecycle.
- WSL distribution type `1` or `2` identifies how the distribution executes on Windows.
- The WSL software package itself has a separate version and update lifecycle.
- A Linux kernel release identifies the kernel interface and build being reported.
- Machine architecture identifies a reported instruction-set environment such as `x86_64` or `aarch64`.

Two WSL 2 distributions may have different releases of user-space libraries while reporting the same kernel release. Two separately booted VMs could also happen to have identical kernel release strings. Therefore, identical version strings do not prove that two processes share one kernel instance.

## 6. Docker Desktop and the execution-host kernel

### 6.1 Separate the client from the engine

The Docker CLI is a client program. A container engine coordinates container resources and execution using runtime components. The CLI may run on Windows or Linux, but the engine and the actual workload need not run in the same environment as the client. A CLI can target a remote engine; the presence of a command on a laptop does not prove local execution.

```text
  Client program (Windows or Linux)
                 |
       authorized engine connection
                 |
           container engine
                 |
       runtime and process setup
                 |
       workload in execution environment
                 |
         execution-host kernel
```

Do not query a Docker engine or start Docker Desktop for this lesson. The diagrams describe known configurations, not your current machine.

### 6.2 Windows Docker Desktop with the WSL 2 Linux backend

For the WSL 2 backend, the engine operates in the WSL-managed Linux environment. The Linux containers it starts use that environment's Linux kernel. Windows-side Docker components and optional integration allow a developer to use tools from Windows or from a supported WSL distribution. A user's distribution is not necessarily the same filesystem or process environment as the engine.

```text
 Windows CLI / desktop UI ---- engine connection ----+
 WSL distribution CLI -------- optional integration -+----+
                                                           |
      +----------------------------------------------------v---+
      | WSL 2 managed Linux environment                        |
      | Engine environment: engine --> runtime                 |
      |                            --> Linux container process  |
      | User distribution: Bash, Python, development tools     |
      |                  |                       |             |
      |                  +-----------+-----------+             |
      |                      Linux kernel                      |
      |                      virtual resources                 |
      +--------------------------------------------------------+
                 Windows-side virtualization and I/O
                              physical machine
```

The engine is not assumed to live inside the learner's chosen distribution. Its storage is managed separately; integration provides a route to communicate with it. Do not infer permission to inspect its internal distribution, storage or socket. A Linux container running under this backend does not call the Windows NT kernel directly for its ordinary Linux syscalls.

### 6.3 Other desktop backends and native Linux

Docker Desktop also supports backend choices that vary with product version, operating system, processor and installation mode. A Linux container may run in a dedicated Linux VM distinct from WSL. On macOS, a supported virtualization backend provides a Linux VM for ordinary Linux containers. Docker Desktop for Linux likewise runs its engine in a VM, unlike an ordinary native Linux Docker Engine installation. On Windows, Linux-container VM backends and Windows-container modes must not be conflated.

| Known configuration | Kernel servicing ordinary workload calls | Important boundary |
|---|---|---|
| Native Linux Docker Engine, local target | Native Linux kernel | Container shares the execution host kernel |
| Docker Desktop on Windows, WSL 2 backend | WSL-managed Linux kernel | WSL VM and distribution/engine boundaries |
| Docker Desktop on Windows, separate Linux VM backend | Dedicated VM's Linux kernel | VM distinct from ordinary WSL distribution environment |
| Docker Desktop on macOS, Linux containers | Managed VM's Linux kernel | macOS kernel is not the Linux syscall provider |
| Docker Desktop on Linux | Desktop VM's Linux kernel | Desktop engine is not necessarily the native host engine |
| Windows process-isolated containers | Windows execution host kernel | Windows-specific compatibility and isolation |
| Windows Hyper-V-isolated containers | Kernel in the container's utility VM | A different isolation architecture |

The last two rows are awareness examples, not instructions to configure Windows containers. These exceptions demonstrate why the statement 'all containers share the physical host kernel' is wrong.

### 6.4 Select the correct diagram using evidence

Ask: What OS and ISA does the workload require? Which engine will execute it? What backend or VM is known to host that engine? Which kernel does the running process use? What resources are actually visible and permitted? If the engine target is unknown, the correct answer is unknown, not 'Windows' or 'Linux' based on the terminal appearance. If all you know is that an application image has Linux user-space content, that does not establish where or whether it is running.

## 7. Filesystems and Windows–Linux interoperability

### 7.1 Distinguish a path from the storage it names

A process interprets a path through its operating system and mount environment. The string `/home/learner/work` is a Linux path. The string `C:\Lab\work` is a Windows path. Two different paths may refer to the same underlying file through an integration mechanism, or they may refer to unrelated files. A path string alone does not establish identity, permission or persistence.

An ordinary WSL 2 distribution commonly stores its native Linux filesystem in a virtual disk backed by a file on Windows storage. The Linux kernel can manage Linux filesystem metadata within the virtual disk. Windows can expose selected files to Linux through integration, and Windows applications can access Linux files through supported WSL interfaces. These are different access paths.

```text
 Path A: Linux filesystem in WSL 2

 Linux program
     -> Linux kernel / filesystem
     -> virtual disk
     -> host backing storage

 Path B: Windows filesystem exposed to WSL 2

 Linux program
     -> Linux kernel / mounted integration filesystem
     -> cross-OS file service
     -> Windows filesystem and permissions
     -> host storage
```

The diagrams omit cache hits and backend-specific transports. Both paths eventually depend on physical resources, but they have different metadata, permission and I/O paths. In WSL 1, the native distribution filesystem is represented through the Windows-side compatibility architecture instead of a WSL 2 guest virtual disk.

### 7.2 Common path representations (illustrative only)

| Example path | Interpreted from | What the example represents |
|---|---|---|
| `C:\Lab\work\sample.txt` | Windows | A hypothetical file on a Windows drive |
| `/mnt/c/Lab/work/sample.txt` | WSL Linux shell | A possible view of that same Windows file if the drive is mounted at the usual location |
| `/home/learner/work/sample.txt` | WSL Linux shell | A hypothetical file in Linux user-space storage, assuming no overriding mount |
| `\\wsl.localhost\DemoLinux\home\learner\work\sample.txt` | Windows | A possible supported WSL file-access path to a fictional distribution |
| `/app/sample.txt` | Linux container | A path in that container's mount environment; backing storage must be established separately |

These paths are fictional and are not commands or directories to open. Mount locations, distribution names and available Windows access mechanisms can differ. Do not browse a distribution's raw backing files from Windows or directly edit its virtual disk. Do not access any other user's files or assume Linux permissions override Windows access controls.

### 7.3 Permissions, case sensitivity and file semantics

Windows and Linux have different native access-control models and filesystem conventions. A Windows volume exposed to Linux can present permission bits derived from Windows access rights or stored Linux metadata, depending on the mount configuration. The displayed Unix-style mode alone may not determine the effective permission to read or write a Windows file. Linux privilege does not grant unrestricted authority over Windows resources.

Case sensitivity is another possible difference. For example, `Report.txt` and `report.txt` can represent distinct names on an ordinary case-sensitive Linux filesystem, whereas many Windows directories treat them as the same name. Some Windows filesystems or directories support configurable behavior; avoid universal rules. Line-ending conventions may also affect scripts and text files, but they depend on the tool and file contents rather than the kernel name alone.

When a project works in one environment but fails in another, investigate the actual path, filesystem, permissions, application dependencies and expected file format. Do not fix a permission error by escalating privileges or granting broad access.

### 7.4 File-intensive development workloads

A workflow that reads thousands of small files can be sensitive to metadata operations and filesystem access boundaries. In WSL 2, a Linux build or data-preprocessing task may benefit from keeping its working files in the Linux filesystem rather than repeatedly crossing into Windows storage. Conversely, a Windows-native tool may work better with files in Windows storage. The appropriate location depends on which tool primarily reads and writes the files, backup and retention requirements, available disk space and authorized access.

This is an architectural recommendation to evaluate, not a universal benchmark result. Do not move existing project files, duplicate datasets or create large test files to prove it. In a later approved lab, use an equivalent synthetic workload, matching versions and inputs, repeated trials, a consistent timing method, and account for caching and resource contention.

### 7.5 Interoperability does not move the kernel boundary

In supported configurations, a Windows shell can invoke a Linux command through WSL, and a WSL Linux shell can invoke a Windows executable through interoperability. If a Windows executable is started from a Linux terminal, it can still execute as a Windows process using Windows services. If a Linux command is launched from a Windows terminal through WSL, it uses the selected distribution's architecture.

```text
  Windows terminal -- WSL invocation --> Linux program
                                          -> WSL 1 compatibility path
                                             OR WSL 2 Linux kernel

  WSL Linux terminal -- interoperability --> Windows program
                                              -> Windows kernel
```

The launcher's location does not determine the launched process's OS interface. No cross-OS invocation is required for this lesson; launching a program can start an environment that was previously stopped or access resources beyond the learner's intended scope.

## 8. Networking, devices and compatibility awareness

### 8.1 Networking depends on the execution environment

A process sees networking resources exposed by its OS and namespace. In a VM, virtual network devices and host-side networking can mediate access. In a container, namespace configuration can provide a distinct network view. WSL 2 integrates networking with Windows through supported modes, commonly NAT and, on eligible configurations, mirrored networking. The exact interface, address, local host reachability, DNS behavior and firewall rules depend on the installed versions and settings.

```text
  WSL 2 Linux process
           |
      Linux network stack
           |
   virtual / integrated networking
           |
   Windows-side networking and applicable security policy
           |
       physical network interface (when needed)
```

For a local-only path, traffic might not reach the physical NIC at all. A container may add an additional virtual interface, bridge or forwarding layer before reaching the Linux VM's networking path. Do not assume that every request travels through each component in the diagram.

| Observation in a hypothetical environment | What it establishes | What it does not establish |
|---|---|---|
| A Linux service is listening within its own environment | A process has a local listening endpoint | Accessibility from Windows, a container or another computer |
| Windows can reach an approved local service | That particular path worked under the tested conditions | Global reachability, safety of exposure or future reachability |
| Two environments show similar address information | A reported network view | Identical network namespaces, ownership or permissions |

The address `localhost` refers to loopback in the relevant network context. Integration and forwarding can make a service reachable across boundaries, but such behavior must be verified for the actual mode. No assumption of inbound access, address stability or firewall permission is valid solely because WSL is present.

This module does not authorize starting services, opening ports, performing scans, changing networking modes, modifying firewall rules or altering DNS and proxy configuration. These operations belong to later authorized networking and administration lessons.

### 8.2 Device access and GPU eligibility

In a full VM, a physical device is not automatically exposed to a guest in the same manner as to the physical host. The guest may see virtual devices or a supported device-access interface. WSL 2 can support GPU-accelerated workloads in appropriate hardware and software environments; availability is not established merely by a Linux kernel name or by installing a machine learning library.

For a local AI experiment, independently check the following questions before declaring eligibility:

| Requirement | Reason |
|---|---|
| Supported processor ISA and workload binaries | The application must execute in the intended environment |
| Compatible OS, WSL and backend versions | Integration and available kernel/device features can vary |
| Supported physical accelerator and host driver | The device must be supported by the host and virtualization interface |
| Compatible guest libraries and framework | The application must support the exposed compute interface |
| Explicit device access for the intended container, if used | Availability to the VM does not guarantee availability to every container |
| Sufficient system RAM, device memory and storage | Hardware presence does not establish capacity or workload fit |
| Authorization and trusted software provenance | Compatibility is not permission to install or execute |

Do not install drivers, download GPU packages, run device tests or change a container's access permissions. Module 16 owns detailed accelerator architecture. Later Linux, DevOps and AI infrastructure lessons own authorized deployment and device diagnosis.

## 9. Host, guest and container resource reporting

### 9.1 The scope of a metric matters as much as its value

A resource report is useful only if you know what it measures. The physical host has installed resources and an OS-visible capacity. A VM has guest-visible resources subject to its configuration and the host's available capacity. A container can have further limits and accounting boundaries. A report generated in the container may expose VM-level totals rather than the container's own limit, depending on the tool and environment.

| Metric or quantity | Typical meaning | Common misinterpretation |
|---|---|---|
| Installed physical RAM | Hardware capacity installed in the machine | Entire amount is available to applications |
| Host usable RAM | RAM available to the host OS's memory management | Equal to current free RAM |
| WSL 2 VM memory ceiling | A configured upper bound for VM memory under specified conditions | Fixed amount allocated at all times |
| Linux reported total | Memory visible to that Linux environment | Additional physical RAM separate from the host |
| Linux reported available memory | Estimate of memory that can be made available for applications without swapping | Guaranteed allocatable amount for any container |
| Container memory limit | Resource boundary applying to its group, if configured | Actual current consumption or a reservation |
| Container memory usage | Accounted current use under the relevant controller | Only Python objects or process heap memory |
| Virtual disk filesystem capacity | Space addressable by a filesystem in the guest | Equal to physical disk space remaining on Windows |

WSL 2 memory use can change as workloads run and as memory is reclaimed. Some versions/configurations support additional automatic reclamation behavior. Do not assume that a decrease in guest application memory immediately produces an equal increase in host available memory. Guest cache, host-side accounting, memory pressure and reclamation policy affect the result.

Global VM-level settings can affect ordinary WSL 2 distributions together. Per-distribution settings and container controls may govern different aspects of the environment. Awareness of these configuration layers is useful, but reading or editing configuration files is not necessary for this lesson.

### 9.2 Worked example — 16 GiB Windows host and a WSL 2 memory budget

All values in this and subsequent worked examples are synthetic. Treat them as planning inputs, not measurements, defaults or guaranteed allocations.

Assume:

| Resource | Supplied value |
|---|---:|
| Host usable RAM | 16 GiB |
| Protected non-WSL host demand and headroom | 8 GiB |
| Hypothetical WSL VM memory ceiling | 6 GiB |
| Separate host-side virtualization overhead allowance | 0.5 GiB |

Conservative planning budget:

```text
 Planned host-side demand = protected host demand
                          + WSL VM ceiling
                          + separate host-side overhead allowance
                          = 8 + 6 + 0.5
                          = 14.5 GiB

 Planning margin = 16 - 14.5 = 1.5 GiB
```

The arithmetic fits the assumed host capacity. The 6 GiB is included as part of the 16 GiB budget, not added to the computer as new physical RAM. This is a paper admission check only. Actual memory allocation can be dynamic; other demands, cache, overhead and permissions must still be evaluated.

Now suppose a hypothetical Linux report shows 5,888 MiB total and 2,048 MiB available.

```text
 Guest-visible total = 5888 / 1024 = 5.75 GiB
 Guest available estimate = 2048 / 1024 = 2 GiB
```

The guest reports less than its hypothetical 6 GiB ceiling, and less than the physical host's 16 GiB. These quantities describe different boundaries. The difference is not evidence that RAM disappeared, nor proof of a particular reason for reserved memory. The actual source of any difference needs further evidence.

Assume additionally that one container has a 1 GiB memory limit and 640 MiB of accounted current usage. Its nominal limit-minus-usage difference is:

```text
 1 GiB = 1024 MiB
 1024 - 640 = 384 MiB
```

The container cannot be assumed to have the whole 2 GiB guest-available estimate for itself. The 384 MiB difference is not guaranteed future allocation headroom: accounting can change, ancestors may impose tighter limits and reclaim/OOM behavior may apply. See Lesson 06. The container's demand is within the VM resource boundary, so do not add it to the host budget again when it is already included in the VM ceiling.

### 9.3 Worked example — two distributions share a VM budget

Suppose two ordinary WSL 2 distributions share a managed VM with a 6 GiB planned ceiling. The supplied workload estimates are 2 GiB for A and 3 GiB for B. The VM kernel, shared services and protected in-VM headroom require an additional assumed 1.5 GiB, not counted in either workload figure.

```text
 Total in-VM planned demand = 2 + 3 + 1.5 = 6.5 GiB
 Over planned ceiling       = 6.5 - 6 = 0.5 GiB
```

Reject the simultaneous workload plan. Do not interpret two distribution entries as two independent 6 GiB pools. A separate authorized planning exercise might consider sequential execution or workload reduction, but no processes are stopped and no limits are changed here.

### 9.4 Worked example — virtual disk growth versus physical free space

Assume a Linux virtual disk reports 200 GiB free inside its filesystem. Its backing storage resides on a Windows volume with only 28 GiB physical free space. The current backing file is already accounted for in that physical free-space reading. The learner protects 12 GiB free space on the Windows volume.

A proposed workload requires an estimated additional 18 GiB of physical backing allocation, plus a 2 GiB allowance for other incremental metadata and temporary data.

```text
 Host incremental disk budget = 28 - 12 = 16 GiB
 Planned incremental growth   = 18 + 2 = 20 GiB
 Shortfall                    = 20 - 16 = 4 GiB
```

The plan fails the host disk gate even though 200 GiB appears free in the guest. Guest filesystem free space and backing-file growth do not have a fixed one-to-one relationship under all storage implementations. Estimate growth separately, including snapshots, temporary files and other consumers if applicable. Do not artificially fill the disk, compact or resize a virtual disk, delete backing files or modify existing configuration.

### 9.5 Worked example — CPU reporting

Assume a physical host reports 12 logical processors; a WSL 2 VM reports 6 guest-visible logical processors; a container is subject to a cgroup v2 CPU quota represented by `cpu.max = 50000 100000` (microseconds). As in Lesson 06, the ratio is:

```text
 50000 / 100000 = 0.5 CPU-equivalent time per period
```

The numbers answer different questions: host logical processor count, guest-visible execution capacity and container CPU-time limit. None alone identifies a number of exclusively owned physical cores or establishes throughput. A guest-visible processor count also need not represent the quota seen by an application. Physical core count, scheduling, affinity, effective hierarchy limits and contention remain separate considerations.

## 10. Engineering applications and environment selection

### 10.1 Choose based on requirements, not the appearance of the terminal

Consider a team building a Python service that will eventually run on Linux servers. Developers can use several environments. A Windows-native runtime may suffice for a portable Python script; a supported WSL 2 environment may be appropriate for Linux-specific development tooling; a full VM may be preferable for testing a separate guest kernel or system configuration; a Linux container can provide repeatable user-space packaging when a compatible engine and kernel exist.

| Requirement | Possible conceptual candidate | Gate before selection |
|---|---|---|
| Windows-only desktop API | Windows-native process | Windows version, library and permission compatibility |
| Linux kernel-dependent local development | Existing supported WSL 2 or full Linux VM | OS/ISA, kernel feature, host resources and authorization |
| Reproducible Linux service user space | Approved Linux container environment | Actual engine backend, image platform, trust and limits |
| Independent kernel test requiring a particular supported kernel | Appropriate dedicated guest VM | Guest kernel support, host capacity and approved lab |
| GPU-dependent model training | Eligible local or separately approved remote environment | Accelerator access, VRAM, RAM, software stack and cost |

These are candidates, not installation instructions. A compatible environment is not automatically admissible. If an essential requirement or safety gate cannot be verified, mark the option unknown or rejected.

### 10.2 Reproducible AI development

For a small inference application, record the actual execution OS and processor architecture, runtime and library versions, image identity if applicable, kernel context, resource limits and storage location. Keep project data and model artifacts in an authorized location with a documented backup/retention strategy. Record whether device acceleration is verified, unknown or not required. Avoid recording credentials or machine-identifying details.

The same image content may behave differently with different kernel features, hardware, mounts or resource controls. WSL-based testing is useful but does not automatically establish parity with a production Linux environment. Kernel configuration, network access, storage behavior and operational policies may differ. Production validation belongs to later stages.

### 10.3 Trade-offs and safe decision method

1. Specify the workload's required OS ABI, ISA, libraries, kernel features, storage, network and device access.
2. Identify the execution environment and kernel; do not infer it from the client shell.
3. Check scope-specific memory and disk budgets, including shared layers without double counting.
4. Evaluate data access, trust, authorization and configuration constraints separately.
5. Choose only an admissible candidate; otherwise document what remains unknown and what evidence an authorized future lab would require.

Managed environments reduce some setup and administration effort, but can introduce additional resource, file-access and debugging boundaries. Independent VMs can offer separate kernel control at the cost of additional guest management. Containers package user space and provide isolation mechanisms, but are not a replacement for an OS kernel or a universal security boundary.

## 11. Common misconceptions and diagnostic reasoning

| Misconception | Correct explanation |
|---|---|
| A Bash terminal proves the physical computer runs Linux. | Bash is a user-space program. It may run on a VM, WSL, macOS, a remote system or another supported environment. |
| WSL 1 boots a minimal Linux kernel. | WSL 1 uses Windows-side Linux-interface compatibility rather than a Linux guest kernel. |
| WSL 2 is just a faster translation layer. | Its defining mechanism is a Linux kernel executing within a managed VM. |
| Every WSL 2 distribution is a separate full VM. | Ordinary WSL 2 distributions can share the managed VM and its kernel while keeping selected views separate. |
| A Linux container launched from PowerShell uses Windows syscalls directly. | The client can contact a Linux engine; the Linux container uses its execution-host Linux kernel. |
| An Ubuntu image supplies a separate Ubuntu kernel. | An ordinary container image supplies user-space content, not a booted independent kernel. |
| Identical `uname` output proves shared kernel identity. | Separate kernel instances can report identical release and machine strings. |
| A Linux memory report shows all physical host memory. | It describes the reporting environment and may not reflect tighter cgroup limits. |
| Free guest disk space guarantees backing storage can grow. | Physical host free space and storage allocation are separate constraints. |
| A GPU visible on Windows must be available to all WSL programs and containers. | Supported hardware, drivers, backend, libraries, device access and capacity must be established. |
| A Linux root user can ignore Windows file authorization. | Integrated access remains subject to applicable host permissions and policy. |
| A local-looking CLI always controls local resources. | Client target and execution environment must be identified; a daemon can be remote. |

### Diagnostic workflow: observation → hypothesis → evidence → decision

Start with an authorized, sanitized symptom, not a proposed configuration change. Establish where it occurred, which process or tool reported it, the version/context of the environment, and which resource or OS boundary is relevant. Propose more than one plausible cause when evidence is incomplete. Choose the smallest safe observation that could distinguish those causes. If such observation requires new permissions, expense or configuration changes, stop and mark it blocked.

| Synthetic symptom | Candidate hypotheses | Evidence needed, not an instruction to collect it without authorization |
|---|---|---|
| Linux binary fails to start | Wrong ISA, unsupported executable format, missing library or permissions | Platform metadata, application requirements and sanitized existing error |
| Build is slower in a WSL workflow | Cross-filesystem I/O, cache behavior, memory pressure or unrelated contention | Workload/file location, comparable measurements and resource context |
| Container memory allocation fails | Container/ancestor limit, guest memory pressure, application-specific limit | Relevant scoped limits and sanitized memory-event evidence |
| Windows cannot reach a Linux service | Binding scope, network mode, forwarding, firewall or service not running | Approved service and network configuration evidence |
| Guest has free disk but writes fail | Host backing volume shortage, filesystem quota, permissions or other errors | Host and guest storage reports and sanitized error |
| GPU workload falls back to CPU | Missing device exposure, incompatible driver/runtime or application configuration | Approved compatibility and device-access evidence |

A hypothesis is not a root cause. Do not change a setting merely because a symptom resembles a known issue. Record remaining uncertainty in `learning-notes.md`.

## 12. Guided practical activity — trace kernel ownership and interpret environment reports

**Purpose:** establish the system-call destination, backend boundary and resource scope for a known synthetic configuration. This is lesson-level conceptual practice, not the later module laboratory or a live WSL deployment.

**Materials:** paper or the existing private learning notebook, an ordinary calculator if available, and the supplied fictional records below. The core route requires no terminal, software installation, network access or administrator permissions. Allow approximately 30–45 minutes as an instructional estimate.

### 12.1 Admission and safety

- Use synthetic data by default. Only observe an existing, personally authorized environment when doing so is permitted and safe.
- No new installations, distribution launches, VM starts, conversions, restarts, updates, account sign-ups, driver changes, cloud provisioning or purchases.
- Do not start Docker Desktop, query a daemon, execute an image, access a Docker socket, inspect internal distributions or change any configuration. Do not test networking or GPU access.
- Do not use elevated terminals, change Windows features or firmware settings, modify filesystem permissions, inspect unrelated files or copy identifying system information. If a command is unavailable, prompts for an installation, requires elevated access, or the environment is uncertain, stop and use the supplied evidence instead.
- Label your work **Simulated**, **Calculated**, **Documented**, **Observed** or **Unknown/blocked** as appropriate. A synthetic record is not a command you executed. Do not report an optional observation as performed unless you actually performed it.

### 12.2 Step A — build the architecture map

Use this hypothetical system card:

| Attribute | Synthetic configuration |
|---|---|
| Physical computer | Windows workstation, x86-64 |
| Distribution A | `DemoLinux-A`, WSL 2 |
| Distribution B | `DemoLinux-B`, WSL 1 |
| Docker architecture | An already configured local Docker Desktop WSL 2 Linux engine, assumed for the exercise only |
| Native application | Windows text editor |
| Linux application | Bash and a Linux Python process in distribution A |
| Container workload | Trusted hypothetical Linux x86-64 inference service; not running as part of this exercise |
| RAM, limits and storage | Synthetic values from section 9 |

On paper, draw five lanes: physical hardware, Windows environment, WSL 1 compatibility environment, WSL 2 managed VM, and container user space. Place the Windows editor, Linux programs from A and B, and inference service on their respective execution paths. Mark every system-call destination and both the VM and container boundaries. Use arrows to trace a file read within distribution A and one inside the container.

**Expected reasoning:** the Windows editor uses the Windows kernel; B follows WSL 1's Windows compatibility path; A uses the managed Linux kernel; the inference container uses the Linux execution-host kernel because the synthetic engine backend is known. Host-side storage mediation does not change the Linux syscall destination for A. If the Docker target were unknown, the last conclusion would be blocked rather than inferred.

### 12.3 Step B — interpret a WSL distribution listing

The following is an illustrative record, not actual command output:

```text
  NAME          STATE      VERSION
* DemoLinux-A   Running    2
  DemoLinux-B   Stopped    1
```

Answer: Which distribution uses a Linux guest kernel? Which uses the Windows compatibility architecture? Does `Running` tell you how much memory is allocated? Does the asterisk identify a physical host or a default distribution?

**Answer:** A uses WSL 2; B uses WSL 1. The state indicates whether the listed distribution is running at that observation point, not its resource consumption. The asterisk denotes the default distribution. A stopped distribution should not be launched for this exercise. The listing does not identify the Docker backend, accelerator eligibility, kernel release or network configuration.

### 12.4 Step C — interpret a Linux kernel report

Synthetic example from A's Linux shell:

```text
Linux 6.6.99-example-wsl2 x86_64
```

This deliberately fictional kernel release is formatted like a `uname -srm` report. The three fields represent kernel/operating-system name, kernel release and machine hardware name as reported by the execution environment. It does not represent an actual installed WSL release or prove that the physical host is Linux.

Suppose a second fictional report from an ordinary container under the specified WSL 2 backend displays the same three fields. The known backend supports your shared-kernel interpretation, but the matching text alone would not prove shared kernel identity. A separate VM can report the same build string. The output also does not establish the distribution release, cgroup limits or physical hardware topology.

### 12.5 Step D — compute a resource decision

Reuse the supplied host card in section 9 rather than inspecting the computer. On paper:

1. Calculate the host's conservative RAM budget (8 + 6 + 0.5 = 14.5 GiB); derive the remaining 1.5 GiB planning margin.
2. Convert the fictional guest total of 5,888 MiB to 5.75 GiB and the reported available memory of 2,048 MiB to 2 GiB.
3. Calculate the nominal remaining distance to a container's 1 GiB limit at 640 MiB accounted use: 384 MiB. Explain why this is not guaranteed allocatable headroom.
4. Evaluate the simultaneous workload estimates of section 9.3: 6.5 GiB exceeds the 6 GiB planned ceiling by 0.5 GiB. Reject the plan.
5. Evaluate the disk growth plan of section 9.4: 20 GiB incremental demand exceeds the 16 GiB allowed by 4 GiB. Reject even if the guest reports 200 GiB free.

Record each answer as **Calculated from simulated inputs**. Do not describe a failed resource gate as a failure observed on your own computer. The first arithmetic gate passes but does not authorize any execution.

### 12.6 Step E — optional read-only observation of existing environments

This step is optional. No additional capability is required to complete the paper route. Perform only the applicable rows, using already available, authorized tools. Never launch a stopped distribution just to collect information. If an existing shell is remote, shared, employer-managed, privileged or of unknown ownership, skip it.

| Existing environment | Read-only observation | Meaning and limitation |
|---|---|---|
| Windows with WSL already installed, using ordinary PowerShell or Command Prompt | `wsl --list --verbose` | Lists registered distributions, their state and WSL architecture type. Do not use the list to start or convert a distribution. Redact actual distribution names if identifying. |
| Already-open, authorized Linux terminal (native Linux, existing VM or WSL) | `uname -srm` | Reports system/kernel name, release and machine name. A compatible view is not proof of a particular physical host. |
| Already-open, authorized Linux terminal with the tool already present | `free -m` | Reports memory figures in MiB derived from the reporting environment. May show underlying environment totals rather than a particular container limit. Use only aggregate values. |
| Existing authorized Windows desktop, if already available | Task Manager, Performance, Memory (view only) | Aggregate host-side memory data. Record the displayed metric and unit; do not assume it uses the same accounting as Linux. Do not change settings. |
| macOS with no WSL environment | Existing approved local terminal: `uname -srm` if available, or paper card | Native macOS normally reports Darwin rather than Linux. This cannot establish the identity of a Docker Desktop Linux VM. No WSL installation is applicable. |

For Windows, type only the listed command if WSL is known to be installed; do not follow any setup prompt. For Linux, run commands only in a shell that is already open and authorized. The `-s`, `-r` and `-m` options request the kernel/system name, kernel release and machine hardware name. Avoid `uname -a` for this activity, as extra fields are unnecessary and can expose identifiers. No command that requires network access, privileged access or filesystem changes is included.

If all observations are unavailable, record `Unknown/blocked: optional local observation not performed` and continue with steps A–D. Do not produce a screenshot or fill in missing data with fictional values under the label Observed.

### 12.7 Step F — compare evidence and exit

Use this journal template:

```text
Environment / reporting scope:
Evidence class:
Observation or supplied input (sanitized):
Units / measurement time if observed:
Kernel and execution path (known or hypothesized):
What the evidence supports:
What the evidence cannot establish:
Calculation and assumptions:
Decision / reason for rejection:
Blocked checks / safe alternative:
```

Produce one kernel map, two interpreted synthetic records, five calculations and a written explanation of a rejected candidate. If you performed optional observations, record them separately. Confirm no new VM, container, service, cloud resource or configuration change was made for this exercise. If a personal workspace note was created, retain it privately; no cleanup of infrastructure is required for the paper route.

## 13. Independent practice

Attempt these exercises without consulting the answer guide. Draw the architectures by hand and show all calculations. All scenarios and records are simulated.

### Exercise 1 — Four kernel destinations

A Windows laptop hosts one WSL 1 distribution and one WSL 2 distribution. An application runs directly in Windows, another is a Linux executable in WSL 1, a third runs in WSL 2, and a fourth runs in a Linux container under the known WSL 2 engine. Draw each syscall route. Explain whether the Windows or Linux kernel handles each ordinary OS operation. What changes if the Docker engine instead runs in a separate Linux VM?

### Exercise 2 — Interpret two records without overclaiming

```text
Record A: WSL distribution listing
  NAME          STATE      VERSION
  Practice-A    Running    2
* Practice-B    Stopped    1

Record B: supplied Linux uname output
  Linux 6.8.0-example aarch64
```

Which distribution is the default? Which architecture is running? What does the machine name in B mean? Can you infer B was collected from A or that the physical host is Arm64? State what further evidence is required. Do not launch either distribution to answer.

### Exercise 3 — Memory budget and nested limits

A fictional host has 12 GiB usable RAM and protects 6 GiB for non-WSL host demand. The proposed WSL VM ceiling is 5.5 GiB with an additional host-side overhead allowance of 1 GiB. Independently, a container limit is 768 MiB, with 512 MiB accounted usage, and its Linux execution environment reports 1.5 GiB available. Evaluate the host plan and the nominal container limit-minus-usage difference. May the container assume it can allocate 1.5 GiB? Explain double counting.

### Exercise 4 — Filesystem and storage boundary

A Linux preprocessing tool accesses files through a Windows-mounted path and is slower than expected. A colleague claims the only possible cause is WSL 2. Explain at least three alternative hypotheses and describe the evidence necessary for a fair comparison. Separately, assume 40 GiB host free disk, a 15 GiB reserve, and 27 GiB incremental backing-storage demand. The guest reports 150 GiB free. Evaluate the disk gate without moving files or changing the virtual disk.

### Exercise 5 — AI device and backend eligibility

A machine shows a physical GPU in Windows, but no authorized evidence identifies the Linux container backend, guest device support or application library compatibility. A colleague proposes using a GPU workload immediately. Prepare a decision record covering OS/ISA, kernel, engine target, driver/device access, framework, memory/VRAM, permissions, trust and costs. Is the GPU capability established? What is the safe next decision? No driver installation, GPU test, image execution or cloud provisioning is authorized.

### 13.1 Independent exercise answer guide

| Exercise | Expected reasoning |
|---|---|
| 1 | Native Windows uses Windows kernel services; WSL 1 uses the Windows compatibility implementation; WSL 2 uses the Linux guest kernel; the ordinary Linux container uses the WSL 2 execution-host kernel under the stated backend. A separate Linux VM engine uses that VM's Linux kernel instead. |
| 2 | B is the default distribution; A is running in WSL 2 and B is stopped in WSL 1. The reported `aarch64` machine name identifies the reported execution architecture of record B, not necessarily the physical processor or its source distribution. Provenance linking the observation to the environment is missing. |
| 3 | Host planned demand = 6 + 5.5 + 1 = 12.5 GiB; reject by 0.5 GiB. Container difference = 768 − 512 = 256 MiB, not guaranteed allocatable capacity. The 1.5 GiB report is scoped to Linux and does not override cgroup limits. Do not add container memory to a host VM budget again if included in that ceiling. |
| 4 | Consider cross-filesystem access, cache/warm-up, input differences, resource pressure, tool versions and security scanning policies. Use equivalent authorized synthetic data and comparable evidence. Host incremental budget = 40 − 15 = 25 GiB; demand 27 GiB exceeds it by 2 GiB. Reject regardless of guest free space. |
| 5 | Physical GPU presence is insufficient. Record compatibility, backend, supported device exposure, framework/driver stack, resource capacity, approval and cost as separate checks. Mark GPU eligibility unknown/blocked and do not execute or provision. A paper-only decision or a separately approved future check is appropriate. |

## 14. Knowledge assessment

Answer closed-book, using diagrams for architecture questions. The purpose is to assess reasoning rather than memorization of product settings.

| No. | Question |
|---:|---|
| 1 | Distinguish kernel, user space and distribution. |
| 2 | Why does an x86-64 Linux executable not automatically run as an ordinary Windows executable? |
| 3 | What is a system call, and must every library call cause one? |
| 4 | Which kernel services ordinary Windows native application system calls? |
| 5 | Explain the WSL 1 compatibility path. Does it boot a Linux guest kernel? |
| 6 | Explain the WSL 2 execution path from Linux application to physical resources. |
| 7 | Do two ordinary WSL 2 distributions necessarily boot independent kernels? |
| 8 | Distinguish WSL distribution type, distribution release and kernel release. |
| 9 | Draw a full Linux VM on a Windows machine and identify the guest kernel. |
| 10 | Which kernel serves an ordinary Linux container running on native Linux? |
| 11 | Which kernel serves a Linux container under the known Docker Desktop WSL 2 backend? |
| 12 | Why does the Docker CLI's operating system not establish the engine's operating system? |
| 13 | Which kernel serves a Linux container in Docker Desktop on macOS? |
| 14 | What does `wsl --list --verbose` establish? What does it not establish? |
| 15 | Interpret the three fields in a `uname -srm` record. Does Linux output prove a physical Linux host? |
| 16 | Why can crossing Windows/Linux filesystems affect a file-intensive workload? |
| 17 | Given host usable RAM 16 GiB, reserve 8 GiB, WSL ceiling 7 GiB and overhead 1.5 GiB, does the host budget fit? |
| 18 | A guest reports 250 GiB free, the host has 20 GiB free and protects 9 GiB. Can an incremental 13 GiB backing allocation pass the host disk gate? |
| 19 | A container reports 1 GiB usage under a 1.5 GiB limit. What is the nominal limit-minus-usage difference, and is it guaranteed allocatable headroom? |
| 20 | Is a GPU detected in Windows enough to authorize and establish a GPU-enabled Linux container? What should you do if backend and eligibility evidence are unavailable? |

### 14.1 Answer guide

| No. | Expected answer |
|---:|---|
| 1 | Kernel is the privileged OS core; user space contains applications and libraries; a distribution packages OS components and tools, and in ordinary WSL 2 uses the managed kernel. |
| 2 | ISA compatibility is not OS ABI compatibility; executable format, OS interface, libraries and permissions also matter. |
| 3 | Controlled request for kernel service; a library can also complete work entirely in user space. |
| 4 | Windows NT kernel, via the appropriate Windows interfaces. |
| 5 | Linux-compatible operations are implemented through Windows-side subsystem components; no Linux guest kernel is booted for WSL 1. |
| 6 | Linux application → Linux syscall → managed Linux guest kernel → relevant virtual devices/virtualization and host I/O → physical resources as required. |
| 7 | No; ordinary WSL 2 distributions can share the managed Linux kernel and VM resources while maintaining selected isolated views. |
| 8 | WSL type is execution architecture 1/2; distribution release describes its software environment; kernel release identifies a reported kernel build/version. |
| 9 | The Linux guest kernel is within the full VM above its virtual resources; Windows host applications use their own OS kernel. |
| 10 | The native execution host's Linux kernel. |
| 11 | The Linux kernel of the WSL-managed execution environment. |
| 12 | The CLI is a client; it can communicate with an engine in a different environment or on a remote machine. |
| 13 | The Linux kernel in the managed Linux VM, not the macOS kernel. |
| 14 | Registered distributions, state and WSL type; not actual memory allocation, kernel release, Docker target, GPU availability or network reachability. |
| 15 | System/kernel name, kernel release and machine hardware name as reported; not proof of physical host OS, exclusive hardware or shared kernel identity. |
| 16 | Different access/metadata paths, filesystem semantics, integration overhead and caching may affect I/O; measure a fair comparison before assigning causation. |
| 17 | No: 8 + 7 + 1.5 = 16.5 GiB, exceeding capacity by 0.5 GiB. |
| 18 | No: 20 − 9 = 11 GiB budget; 13 GiB demand exceeds it by 2 GiB. Guest free space does not increase host free space. |
| 19 | 0.5 GiB or 512 MiB; not guaranteed allocatable capacity because usage and effective ancestor limits can change and reclaim/OOM behavior may apply. |
| 20 | No; backend, device exposure, driver, framework, capacity, authorization and cost are independent checks. Mark eligibility unknown/blocked; do not run a test or provision resources without approval. |

Suggested formative self-check: one point for the correct conclusion and one for reasoning per question (40 points). A proposed readiness target is 34/40, with questions 5, 6, 11, 15, 17, 18 and 20 answered correctly in full. This is a lesson-level instructional aid, not a replacement for the original module-level mastery gate. Correct missed answers, record the reason for the mistake and repeat with changed inputs.

## 15. Mastery verification and transition

Before completing this lesson, verify that you can independently do the following:

- [ ] Draw native Windows, native Linux, WSL 1 and WSL 2 system-call routes, identifying which OS kernel provides the service.
- [ ] Draw Windows → managed Linux VM → Linux kernel → Linux user-space processes/containers, and explain the direction in which a syscall travels.
- [ ] Explain WSL 1 interface translation versus WSL 2 guest kernel execution, and distinguish both from foreign-ISA emulation.
- [ ] Explain how different ordinary WSL 2 distributions can share a kernel without sharing every process or filesystem view.
- [ ] Identify the Docker CLI, engine, runtime and execution-host kernel, including a separate desktop VM backend and native Linux Engine.
- [ ] Interpret WSL version and Linux kernel reports without inferring unsupported physical host, runtime or device facts.
- [ ] Explain why cross-filesystem paths, permissions, device compatibility and network reachability depend on environment and configuration.
- [ ] Perform host RAM, shared-VM demand, nested container limit and incremental backing-disk calculations without double counting.
- [ ] Reject an unverified or unsafe execution plan and explain the evidence needed before reconsideration.
- [ ] Correctly label simulated, calculated, documented and observed evidence; mark unavailable observations as blocked rather than fabricating results.

### Closed-book transfer challenge

A fictional engineering team uses a Windows-native editor and two WSL 2 distributions, each running a different release of Linux user-space software. A trusted Linux inference container is intended to run in a known WSL 2 engine. The Windows host has 16 GiB RAM; a Linux report indicates 6 GiB total. A team member concludes that each distribution has an extra 6 GiB of physical memory and every container has its own Linux kernel. Another proposes moving a large dataset into the guest because it reports ample free disk, without checking host free space.

Write a concise correction that identifies the kernel of each process, explains the ordinary shared WSL 2 VM model, distinguishes total reported memory from capacity and limits, and rejects the storage plan until its backing-storage budget is verified. Describe how the reasoning would change for a separate Linux VM backend. Include a note distinguishing a simulated conclusion from actual system validation.

A satisfactory response recognizes the Windows-native and Linux guest boundaries, avoids adding guest-visible RAM to physical RAM, does not mistake a container image for an independent kernel, identifies the host disk reserve and incremental growth check, and states that the separate backend would have a different guest kernel. It does not claim observed resource usage or permission to launch a workload.

Update `learning-notes.md` with the corrected initial definitions, diagrams, calculations and unresolved questions. Complete the independent exercises and knowledge assessment. A missing optional observation does not invalidate the paper-first conceptual learning route, but remains deferred or blocked. No live WSL, container or GPU capability can be claimed without applicable evidence.

The next theoretical lesson is `09-cloud-compute-instances-and-instance-types.md`. It will extend this local architecture model to remote compute and provider-managed resources. Retain the principle: identify the actual execution environment, kernel, resource boundaries and authorization before reasoning about a workload's behavior or selecting infrastructure.
