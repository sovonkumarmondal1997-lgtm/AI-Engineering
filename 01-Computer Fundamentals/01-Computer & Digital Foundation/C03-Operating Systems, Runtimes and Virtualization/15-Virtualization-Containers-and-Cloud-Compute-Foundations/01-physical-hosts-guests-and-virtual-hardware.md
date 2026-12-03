# Lesson 01 — Physical Hosts, Guests and Virtual Hardware

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `01-physical-hosts-guests-and-virtual-hardware.md`

## 1. Introduction

Imagine that you own one laptop running Windows and want to learn Linux without replacing Windows or buying another computer. One possible solution is to run a complete Linux operating system inside a virtual machine (VM) on that laptop, provided the hardware, software and permissions support it.

The laptop remains one physical computer. The Linux operating system, however, receives a computer-like environment containing processors, memory, storage and network interfaces. It can boot, run applications and shut down independently of ordinary applications on the laptop. Software and, where applicable, processor virtualization features make this possible.

This is the foundation of hardware virtualization. It explains how a single physical server can support several independently managed operating-system environments, and why a cloud server can appear to an engineer to be an ordinary computer even when its underlying hardware is shared.

The central question of this lesson is: **How can a software-defined computer execute real programs using physical computing resources?**

This lesson develops the architectural mental model. You will not install a hypervisor, create a VM, change system settings or provision a cloud resource. The next two lessons develop hypervisor architecture and virtual resource mechanisms in greater detail.

## 2. Prerequisites and learning objectives

Recall the following earlier modules before beginning. You do not need to memorize every detail; you need the indicated foundation.

| Earlier module | Required understanding |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy` | Physical components, hardware/software/firmware, operating systems and abstraction |
| `04-CPU-Organization-and-Instruction-Execution` | CPU instructions, cores, logical processors and instruction set architecture (ISA) |
| `05-Memory-Architecture-and-Hierarchy` | RAM, memory capacity, caches and latency |
| `06-Storage-Devices-and-Data-Persistence` | Persistent storage, files, storage capacity and I/O |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Hardware devices, firmware and OS boot |
| `08-Operating-Systems-and-Process-Management` | Kernel, processes, scheduling and system calls |

Use the unit knowledge from Module 02, filesystem knowledge from Module 10 and basic networking vocabulary from Module 13 when reading the examples. If a term such as NIC or filesystem is unfamiliar, revisit the corresponding foundation rather than expanding this lesson into advanced networking or storage engineering.

### 2.1 Entry diagnostic

Answer in your own words before studying:

1. Which component executes program instructions?
2. What is the difference between RAM and an SSD?
3. What does an operating system kernel do when an application requests a file?
4. Can a computer execute more than one application without having a separate physical CPU for each application?

Check your understanding: a processor executes instructions; RAM provides working memory while an SSD can retain data across power loss; the kernel mediates application access to files and devices; scheduling allows multiple applications to share processors. Revisit earlier lessons if these ideas are unclear.

### 2.2 Learning objectives

By the end, you should be able to:

- Define a physical host, host OS, hypervisor (VMM), guest, guest OS and VM configuration.
- Distinguish physical resources from virtual hardware and identify what ultimately executes a guest workload.
- Draw a native workstation, a one-guest VM arrangement and a two-guest arrangement, identifying the kernel and device boundaries.
- Explain the role of virtual disk images and virtual networks without treating them as additional physical hardware.
- Trace a guest file read from the application through the guest OS and virtual storage to its backing storage.
- Distinguish a VM's lifecycle from the lifecycle of a process running inside it.
- Calculate a simple memory-planning budget and explain why configured capacity is not measured consumption.
- Recognize compatibility, security and resource constraints; avoid unjustified performance or safety claims.

## 3. Begin with a physical computer

### 3.1 Physical hardware and native execution

A physical computer consists of tangible electronic components. Its operating system manages access to those components and supplies services to applications.

```text
          NATIVE EXECUTION ON A WORKSTATION

              Application processes
                       |
                OS services / APIs
                       |
              Operating system kernel
                       |
              Drivers and hardware access
                       |
    +-----------------------------------------+
    |             Physical computer           |
    |  CPU       RAM       SSD       NIC      |
    +-----------------------------------------+
```

The arrows indicate conceptual dependencies, not that every CPU instruction must pass through each layer. Ordinary application instructions execute on the CPU; operations requiring privileged OS services, such as opening a file, involve the kernel.

| Component | Responsibility | Example |
|---|---|---|
| CPU | Executes machine instructions | Arithmetic and program control flow |
| RAM | Holds working data and instructions | Memory used by a running program |
| SSD | Stores data persistently | Operating system files and saved documents |
| Network interface card (NIC) | Connects a computer to a network | Ethernet adapter or Wi-Fi interface |
| Kernel | Manages execution and access to resources | Scheduling, memory management and device access |
| Application | Performs a user or business task | Python program, editor or database |

Firmware initializes the system and supports its boot process. The OS then operates using the physical machine's architecture. This is the native execution baseline that you will compare with virtualization.

### 3.2 Why introduce another abstraction?

An application normally does not need to know the exact physical location of every byte it reads from storage. It works with an interface provided by the OS. The underlying storage system implements that interface.

Hardware virtualization applies a related abstraction at a different boundary. Instead of only giving applications OS services, a virtualization platform presents a machine interface to an operating system. That OS can work with guest-visible processors, RAM and devices without managing the entire physical computer itself.

**Abstraction** means exposing a useful interface while hiding or managing details beneath it. **Virtualization** uses such interfaces to represent computing resources and coordinate their use. These concepts are related, but not every abstraction is a virtual machine.

An analogy: several teams may be assigned separate rooms in one building. Each team has its own workspace, but all rooms depend on the building's electricity and water. Separate rooms do not create extra electricity. This helps illustrate sharing and allocation, but real virtualization relies on CPU, memory and device mechanisms rather than literal physical partitions.

## 4. Core virtualization terminology

### 4.1 Physical host

A **physical host** is the underlying physical machine on which a virtualization environment executes. It provides the actual processors, RAM, storage connectivity and network connectivity needed by the workloads.

A host may be a laptop, workstation or server. The word *host* is context-sensitive: a networking host can itself be a VM, and an execution host for another technology need not be the physical computer. In this lesson, *physical host* always denotes the underlying physical machine.

### 4.2 Host operating system and management environment

A **host operating system**, where the architecture includes one in this role, provides host-side services such as hardware drivers, file management, networking and management processes. In some desktop virtualization arrangements it also runs the user's ordinary applications.

Do not assume that every hypervisor is an application installed above a conventional host OS. Some platforms place the hypervisor directly above the hardware and run a separate privileged management OS or partition. The roles are important; their placement depends on the platform. Lesson 02 examines these architectures.

### 4.3 Hypervisor or virtual machine monitor (VMM)

The hypervisor is the central virtualization component responsible for managing guest execution and resource isolation. The broader virtualization platform can include a management service, device models, host-side drivers and other supporting components.

Together these mechanisms can:

- Establish a guest-visible machine environment.
- Coordinate virtual processor execution using underlying compute resources.
- Maintain and enforce guest memory mappings and access boundaries.
- Present virtual devices and arrange their backing operations.
- Manage or support VM lifecycle and configuration operations.

These responsibilities are not necessarily all implemented inside a single hypervisor executable. A management application may control configuration, while other components implement CPU and device virtualization. The precise division is implementation-dependent.

### 4.4 Virtual machine, guest and guest operating system

A **virtual machine (VM)** in this lesson is a machine-like execution environment provided by a virtualization platform. A full system VM can run an operating system and its applications.

A **guest** is the system or workload environment running inside a VM. A **guest operating system** is the OS installed or booted in that environment. The guest OS has its own kernel, scheduling, address spaces, filesystems and application processes.

For example, in a supported desktop setup, a Windows physical workstation may host a VM running Linux. The physical laptop is the host; Linux is the guest OS; the virtual machine includes the Linux OS's virtual execution environment, configuration and associated resources. Linux applications execute under the Linux guest kernel.

A VM is not simply another application process from the guest's point of view. It presents a machine interface to the guest OS. On the host side, a particular VM implementation may nevertheless use one or more host processes and threads to operate that VM.

### 4.5 Virtual hardware

**Virtual hardware** is the guest-visible representation or interface of a hardware resource. It may be implemented using software device models, hardware-assisted mechanisms, or a combination of mechanisms. It is not an additional physical device created merely by software configuration.

| Virtual component | Guest-visible purpose | Underlying resource or mechanism |
|---|---|---|
| Virtual CPU (vCPU) | Execution context for guest instructions | Scheduled execution on physical processors, or instruction translation in applicable environments |
| Guest RAM | Working memory available to the guest OS | Host memory mappings and memory-management mechanisms |
| Virtual disk | Block storage device for guest files and OS | Host image file, storage volume or other backing storage |
| Virtual NIC (vNIC) | Network interface for guest traffic | Virtual networking and optionally a physical NIC or other network path |
| Virtual firmware | Supports the guest's boot process | Firmware supplied or presented by the virtualization platform |

A VM may use optimized virtualization-aware device drivers rather than a software model of a traditional physical device. Some specialized configurations can also expose physical devices more directly. These are variations, not requirements for the beginner model.

### 4.6 VM configuration, disk image and virtual network

A **VM configuration** describes the machine environment to be provided: for example, processor count, RAM size, virtual disks, firmware mode and networking settings. It does not by itself prove that the VM is running, that a device is compatible, or that sufficient physical resources are available.

A **virtual disk image** is a file in a format that represents storage for a virtual disk. It can contain a guest's partitions, filesystem, OS and application data. Not every virtual disk is backed by a file; storage devices and other backing services are also possible.

A virtual disk image is different from an installation image such as an ISO used to boot an installer. The installer may create the OS files on a separate virtual disk. Do not assume that the two artifacts are interchangeable.

A **virtual network** is a software-defined or otherwise virtualized connectivity arrangement through which virtual network interfaces may communicate. A virtual switch is a component that can connect virtual interfaces and, depending on configuration, a physical network. Not every VM is connected to the internet; internal-only, disconnected and externally connected arrangements are possible. Network configuration and access policy determine reachability.

## 5. Architecture: from one physical computer to multiple guests

### 5.1 A single VM on one physical host

```text
    +------------------- Virtual machine A -------------------+
    | Guest application processes                            |
    |                         |                              |
    | Guest OS: kernel, scheduler, memory and device drivers   |
    |                         |                              |
    | Virtual hardware: vCPU | guest RAM | vDisk | vNIC       |
    +-------------------------|-------------------------------+
                              |
    +-------------------------|-------------------------------+
    | Virtualization platform                                |
    | Hypervisor / VMM and applicable host-side components    |
    | CPU execution, mappings, device backends and management |
    +-------------------------|-------------------------------+
                              |
    +-------------------------|-------------------------------+
    | Physical host: CPU | physical RAM | SSD | physical NIC  |
    +---------------------------------------------------------+
```

This is a logical model of resource boundaries, not a universal installation diagram. It groups the applicable host OS or management environment with the virtualization platform for clarity. The host OS's position and device paths vary; a real implementation need not route every operation through the same software layer.

The guest kernel executes instructions using the CPU execution mechanism available to the VM. It works with its guest-visible devices, while the virtualization platform coordinates access to backing resources. The guest does not gain unrestricted ownership of the physical machine merely because it can boot an OS.

### 5.2 Two VMs sharing one physical host

```text
      +------- VM A -------+       +------- VM B -------+
      | Python application |       | Database application|
      | Linux guest OS     |       | Linux guest OS      |
      | Guest kernel A     |       | Guest kernel B      |
      | vCPU A / RAM A     |       | vCPU B / RAM B      |
      | vDisk A / vNIC A   |       | vDisk B / vNIC B    |
      +---------+----------+       +----------+---------+
                |                             |
      +---------+-----------------------------+---------+
      | Virtualization platform and host-side services   |
      | Manages guest execution and resource boundaries  |
      +------------------------+-------------------------+
                               |
      +------------------------+-------------------------+
      | One physical host: CPU, RAM, storage and NIC      |
      +--------------------------------------------------+
```

Each VM has its own kernel instance. Both guest OSs may be the same distribution and version, but they are not necessarily the same running kernel instance. Each guest manages its own processes and sees its own virtual machine interface.

| Usually separate in this example | Shared or ultimately backed by the same host |
|---|---|
| Guest kernels and their runtime state | Physical processors and their execution capacity |
| Guest process tables and address spaces | Physical memory capacity |
| Guest-visible disks and device interfaces | Physical storage capacity and I/O performance |
| Guest OS configuration | Physical networking resources where used |

Separate guest-visible resources do not necessarily mean separate physical resources. For example, two virtual disk files can reside on one SSD. Explicitly shared storage, device assignment and networking arrangements are possible; the table describes the ordinary separate-guest model, not a guarantee of a particular configuration.

### 5.3 Two real implementation patterns (awareness only)

A Hyper-V system has a hypervisor, a privileged root partition for management and important device services, and child partitions for guest operating systems. It illustrates why the host management OS is not always placed below the hypervisor in a diagram.

A Linux system using KVM with QEMU can use Linux kernel virtualization interfaces for guest processor and memory support, together with userspace machine and device management. QEMU also supports software machine emulation. This illustrates why the term virtualization platform can encompass several cooperating components.

You do not need to operate these products now. Their architectural classification and processor assistance are the subject of Lesson 02; virtualization versus emulation is Lesson 04.

## 6. How a virtual machine works internally

### 6.1 The conceptual startup sequence

Consider an already configured, compatible VM with a bootable guest disk. The following sequence is explanatory, not an instruction to start one:

```text
VM configuration and associated storage
                 |
Virtualization platform prepares the machine environment
                 |
Virtual processors, memory and devices become available
                 |
Guest firmware and boot mechanism load the guest OS
                 |
Guest kernel initializes its resources and starts processes
                 |
Guest applications execute and request guest OS services
```

The guest may boot from a virtual disk, installer media or another supported boot source. Availability and exact ordering depend on the platform and configuration. No additional physical motherboard is required for the ordinary virtual machine.

### 6.2 CPU execution

A guest OS schedules its application threads onto the processors visible to it. Those are vCPUs. The virtualization platform arranges execution on the host's available processing resources. In a supported hardware-assisted setup, many guest instructions can execute directly on a physical CPU under controlled conditions. Other events can require virtualization software to handle them. Foreign-architecture emulation follows a different path.

```text
Guest application thread
          |
Guest OS schedules it on a vCPU
          |
Virtualization execution / scheduling mechanism
          |
Physical CPU executes instructions
```

This diagram describes the scheduling relationship, not a software call for every instruction. A vCPU count does not establish the number of exclusive physical cores assigned to a VM. Two guests can contend for execution time. Lesson 03 will develop the CPU resource model.

### 6.3 Memory access

A guest program uses memory managed by its guest OS. The guest OS works with memory it sees as physical memory within the virtual machine. The virtualization platform maintains additional relationships to the underlying memory resources.

```text
Application virtual address
          |
Guest OS and CPU address-translation mechanism
          |
Guest-physical address
          |
Virtualization address mapping / hardware support
          |
Host-physical memory backing (when resident)
```

The labels identify distinct address concepts, not a guarantee that each access requires a software translation step. The configured guest RAM size is also distinct from a process's virtual address space. Actual resident memory, overhead and memory-management policy are separate questions.

### 6.4 Worked architectural trace: reading a file from a guest disk

Assume a VM has a virtual disk backed by an image file on the physical host's SSD. A guest Python program reads a saved text file. For this example, assume the requested file data is not already available in a cache and the read requires access to the backing storage.

```text
Guest Python application reads a text file
                     |
Guest filesystem and block-I/O mechanisms
                     |
Guest virtual disk driver
                     |
Virtual disk interface and host-side device backend
                     |
Backing image file / host filesystem
                     |
Host storage stack and physical SSD
                     |
Data returns through the relevant layers to the application
```

The guest filesystem identifies the appropriate storage blocks. Its driver issues a device request using the guest-visible disk interface. The virtualization backend maps that operation to the backing storage. The host-side storage stack obtains the requested data and the result is returned to the guest.

The guest's text file and the host's virtual disk image are not the same file at the same abstraction level: the former is a file within the guest filesystem; the latter represents a disk that can contain many guest files. A single host SSD may store multiple disk images.

If the data is cached, a physical SSD read may not be necessary for this particular request. A remote storage-backed disk or a more directly assigned device can have a different path. Do not interpret this diagram as a universal trace of every guest I/O operation.

### 6.5 Network operation

In an ordinary virtual networking arrangement, the guest can send data through a vNIC to virtual networking components. Depending on the network configuration, traffic can stay within the physical host or travel to another network via a physical interface.

```text
Guest application -> Guest network stack -> vNIC
                                            |
                                  Virtual network/switch
                                    /                \
                      Another local VM        Physical NIC
                                             (if permitted)
```

Having a vNIC does not imply internet access, a dedicated physical NIC or permission to contact external systems. Do not test this by scanning a network or modifying virtual network settings. Detailed networking modes and device resources are studied later.

## 7. VM lifecycle versus application process lifecycle

A powered-off VM can have retained configuration and persistent disk data without actively executing guest instructions. Starting it makes its execution environment available and allows the guest OS to boot or resume as appropriate. A guest OS can start and stop many processes during that VM's lifetime.

```text
Simplified VM lifecycle:
  Configured / off -> Starting -> Running -> Shut down / off
                                   |
                                   +-- pause/resume where supported

Example application lifecycle inside a running guest:
  Process starts -> executes / waits -> exits
  Another process can start while the same VM stays running.
```

| Event | Typical meaning in this conceptual example |
|---|---|
| Guest application exits | The application stops; the guest OS and other processes can continue. |
| Guest OS restarts | Guest execution state changes and the OS boots again; persistent disk data may remain. |
| VM is powered off | Guest instructions no longer execute; retained configuration and storage may still exist. |
| VM is paused | Guest execution is suspended; RAM or other allocated resources may remain in use. |
| VM or disk is removed | The effect on stored data depends on the operation and storage configuration. |

A forced stop can interrupt pending writes. Do not test forced shutdown or deletion on an actual VM. VM state and disk persistence are distinct from backup and recovery guarantees. A saved disk image is not automatically a current, consistent backup of a running system.

## 8. Resource sharing, allocation and capacity planning

### 8.1 Separate three quantities

| Quantity | Meaning | Illustrative example |
|---|---|---|
| Physical capacity | Underlying resource available at the stated boundary | Host has 16 GiB usable RAM |
| Configured capacity | Resource size specified for a guest | VM A configured with 4 GiB RAM |
| Actual consumption | Resource usage measured at a specified time and scope | Unknown until observed with appropriate metrics |

A host may also have RAM reserved by hardware or its platform. In the exercises below, usable host RAM is already specified; do not substitute a different advertised capacity. Actual guest-visible usable RAM may be less than its nominal configured size, and dynamic-memory systems can change guest allocation. Keep configuration and observation separate.

### 8.2 Worked example 1 — One guest

A synthetic laptop has 16 GiB usable physical RAM. Assume the following planning inputs:

- Protected host-side memory reserve: 8 GiB, including ordinary host OS and application needs.
- Planned guest RAM: 4 GiB.
- Additional VM-related overhead allowance: 1 GiB, not already counted in the host reserve.

Use a conservative planning model for this exercise:

```text
Planned demand = host reserve + guest RAM + additional overhead
               = 8 + 4 + 1
               = 13 GiB

Remaining planning headroom = usable physical capacity - planned demand
                            = 16 - 13
                            = 3 GiB
```

```text
16 GiB usable physical RAM — hypothetical planning partition
|-------- 8 GiB -------|--- 4 GiB ---|-1-|-- 3 GiB --|
     Host reserve          Guest     OH   Headroom
```

The numerical plan fits under the stated assumptions. This is not a measurement of memory occupancy, and it does not establish that the host can run the guest. Eligibility, real overhead, policy and workload requirements remain unknown. The 1 GiB allowance is invented for teaching, not a universal VM overhead recommendation.

### 8.3 Worked example 2 — Add a second guest

Keep the same host and reserve. Suppose each of two guests has 4 GiB planned RAM and a separate 1 GiB additional overhead allowance. Assume no overlap among these terms.

```text
Guest A plan = 4 + 1 = 5 GiB
Guest B plan = 4 + 1 = 5 GiB
Total planned demand = 8 + 5 + 5 = 18 GiB
Headroom = 16 - 18 = -2 GiB
```

The plan exceeds the conservative budget by 2 GiB. Under this paper model, reject the simultaneous configuration. Do not change real allocations to make the exercise pass.

Two configured 4 GiB guests do not increase the physical laptop's RAM from 16 GiB to 24 GiB. They describe guest-visible capacity, not newly manufactured memory. Some systems permit overcommit or dynamic memory policies, but those have constraints and trade-offs. Do not rely on them in this beginner admission exercise.

### 8.4 Worked example 3 — Separate storage capacities

A synthetic host SSD has 80 GiB currently free. Assume a protected 30 GiB free-space reserve. A planned VM disk has a logical capacity of 25 GiB and a currently occupied image size of 5 GiB in a fictional fixture. Suppose the planning allowance for that backing file's future growth is 25 GiB total, including the 5 GiB already allocated, and other image overhead or auxiliary files are excluded from this simplified exercise.

If the 80 GiB free-space reading is taken **after** the 5 GiB image allocation, the remaining growth allowance is 25 − 5 = 20 GiB. The simplified free-space projection is 80 − 20 = 60 GiB, above the 30 GiB reserve. If the 80 GiB is instead measured **before** the image exists, subtract the full 25 GiB allowance: 55 GiB would remain.

The distinction prevents double-counting. A real image may require metadata, snapshots and other storage, so the logical disk capacity is not a universal upper bound on all physical disk usage. A guest reporting 25 GiB total disk capacity tells you neither the actual host image size nor its remaining physical SSD capacity.

This example introduces backing storage and measurement boundaries. Lesson 03 handles virtual disk resource management in greater detail.

### 8.5 Units and contention

One GiB equals 1,024 MiB; one MiB equals 1,048,576 bytes. Hence 4 GiB equals 4,096 MiB, or 4,294,967,296 bytes. Decimal GB and binary GiB are not identical.

Capacity is not performance. Two VMs may have sufficient RAM yet compete for CPU execution time, storage requests or network bandwidth. The presence of free guest RAM does not establish that host memory is plentiful or that all other resources are unconstrained. A sound engineering decision identifies the measurement scope and the resource being investigated.

## 9. Engineering considerations and industry applications

| Use case | Why a VM may be useful | Limitation or verification question |
|---|---|---|
| Local OS testing | Run an independent guest OS without replacing the ordinary host OS | Is the guest architecture supported and is there sufficient headroom? |
| CI build workers | Separate build environments and toolchains | Are images trusted, resource limits suitable and cleanup controlled? |
| Database sandbox | Keep a test OS and database dependencies separate | What backs the guest storage, and how is test data protected? |
| Cloud training worker | A rented compute environment may supply more appropriate resources | Are the required devices, capacity, access and budget actually available? |
| Legacy software compatibility | A supported guest environment may satisfy older software requirements | Does the software require an incompatible CPU, device or licensing arrangement? |

A VM can improve separation and flexibility, but adds configuration, maintenance and resource-management work. A native local application may be more appropriate if no distinct OS environment is needed. A VM is not always faster, more portable or more secure than other approaches. These decisions depend on the workload and the actual deployment design.

### 9.1 Security and compatibility boundaries

A separate guest kernel and controlled resource access help establish a boundary between environments. However, virtualization does not automatically make malicious software safe. Host-side management interfaces, shared devices, shared folders, networking, vulnerabilities and excessive privileges can affect the strength of that boundary. Use trusted software, least privilege and explicit authorization in later practical work.

A supported processor architecture, virtualization capabilities, OS support, compatible guest drivers, sufficient memory and storage, and permitted access are different checks. A VM configuration file or the appearance of a management window proves none of these on its own. Do not enable firmware features, install software, disable security controls or assume that a physical GPU is visible to a guest. The default exercise requires no such actions.

### 9.2 AI engineering scenario — reasoning about a memory failure

A fictional Python data-preparation job inside a VM reports an out-of-memory failure. The host specification says 16 GiB, while the VM configuration says 4 GiB. A colleague concludes that the Python program can use all 16 GiB.

That conclusion is not justified. The guest has its own memory boundary and OS workload. An application may also be subject to further limits. Establish which environment produced the error, whether the relevant figure is configured or measured, and whether guest or host pressure is involved before drawing a conclusion. Do not infer the verified cause from the error alone or increase the VM's allocation without an approved resource assessment.

This architectural reasoning transfers to data pipelines, model-training workers and inference platforms. Operational diagnosis and GPU memory analysis belong to later modules.

## 10. Common misconceptions and safe diagnostic reasoning

| Misconception | Correct reasoning |
|---|---|
| A VM is a second physical computer inside the laptop. | It is a machine-like environment using backing compute resources. |
| The guest OS directly owns all host hardware. | It normally works through guest-visible interfaces and mediated access; special assignments require specific configuration. |
| A host OS is always below the hypervisor. | Host and management OS placement depends on implementation. |
| Every guest instruction is interpreted by the hypervisor. | Supported hardware-assisted execution can run many instructions directly in controlled CPU modes. |
| Two 4 GiB guests add 8 GiB physical RAM. | Configured virtual capacity does not increase physical capacity. |
| Two virtual disks require two physical SSDs. | Their backing storage can be shared on one SSD or another storage system. |
| Stopping a process shuts down the VM. | Process lifecycle and VM lifecycle are distinct. |
| A VM with a network adapter is always online. | Network connectivity depends on configuration and authorization. |
| The guest shows free RAM, so the host must be healthy. | Measurements describe different environments and do not prove overall host health. |
| A VM is automatically safe for arbitrary untrusted code. | Isolation is a designed and maintained boundary, not an unconditional guarantee. |

When examining a symptom, use this sequence:

1. Identify the environment: physical host, management environment or particular guest.
2. Identify the failing operation: CPU execution, memory access, disk operation, network operation, or application process.
3. Record what is known and label unknowns. Distinguish configuration data from observations.
4. State at least two plausible explanations where appropriate, such as guest application memory demand versus host contention.
5. Identify the minimum safe, authorized evidence that would distinguish them. For this lesson use only paper fixtures; leave real environment inspection to an approved later activity.
6. Avoid claiming a root cause until the supporting evidence exists.

## 11. Guided practical activity — model one host and two guests

**Purpose:** Apply the architectural concepts before the later module-level lab and project. Allow approximately 30–45 minutes; this is suggested study guidance, not a requirement to complete the activity at a particular speed.

**Materials:** Paper or an existing approved private text editor, a calculator if needed, and `learning-notes.md`. No VM software, terminal commands, administrator privileges, downloads, accounts, SSH connections, hardware purchases or cloud spending are required. Do not start or modify an existing VM merely to complete the lesson. Use only fictional identifiers and synthetic resource values.

### 11.1 Draw the environment

1. Draw a physical laptop and label CPU, RAM, SSD and NIC.
2. Add its ordinary OS and an application running natively.
3. In a separate diagram, add a virtualization platform, one VM, its virtual hardware, guest OS/kernel and a guest application. Use the generic model in Section 5, noting that host OS placement is implementation-specific.
4. Add a second guest to the diagram. Give it its own kernel and virtual devices. Draw both back to the same physical host.
5. Circle the physical RAM and SSD and explain why the guests do not create more physical resources.

### 11.2 Reconstruct a disk read

Use this fictional scenario: a guest application reads `sample.txt` stored in a virtual disk backed by an image file on the host SSD. Assume a cache miss requiring backing storage access. Draw the path from application to guest filesystem, virtual disk interface, host-side backing mechanism and SSD. Draw the return direction. Explain how caching could change the actual physical I/O.

### 11.3 Perform a capacity decision

Use the 16 GiB host, 8 GiB host reserve, 4 GiB per guest and 1 GiB per-guest overhead from Section 8. Calculate the one-guest and two-guest planning demand and headroom. Decide which arithmetic plan passes. Record the result as **Calculated from Simulated inputs**. Then state at least three unknowns (such as compatibility, actual overhead and authorization) that prevent treating the arithmetic pass as a live deployment approval.

### 11.4 Distinguish execution state

For each hypothetical event, say whether the guest application, guest kernel and virtual disk data must stop existing:

- One guest application exits normally.
- The guest OS shuts down normally and the VM powers off.
- A VM is paused using a supported feature.

Expected reasoning: an application exit need not stop the guest kernel or remove data. A powered-off guest is not executing, but its persistent disk may remain. A paused VM does not actively execute guest instructions while paused, but its retained state and resource usage depend on the platform. None of the events by itself proves data deletion or successful backup.

### 11.5 Record learning evidence

In `learning-notes.md`, use the lesson journal, architecture sketch and calculation sections. Include the date, lesson identifier, diagrams, input values, arithmetic, decision, uncertainties, and a correction of any initial misunderstanding. Mark the diagrams and example environment as Simulated, calculations as Calculated from Simulated inputs, and actual host behavior as Unknown/blocked unless independently and safely observed elsewhere. Never invent a screenshot or report that a VM has been run.

**Exit check:** no resources created, no system settings changed, no external connections made and no new cloud charges incurred by this paper exercise. This statement concerns the exercise, not a reconciliation of unrelated accounts. If you cannot complete a drawing, revisit the relevant concept and repeat the paper activity.

## 12. Independent practice

Attempt these without referring to the worked solutions. Use only paper or an approved private editor.

**Exercise A — Architecture.** A physical server runs two Linux guests, one executing a web service and the other a batch program. Draw both kernels and their virtual devices. Explain which resources are shared. A colleague calls the two VMs two physically separate servers; correct the statement.

**Exercise B — Memory calculation.** A fictional host has 12 GiB usable RAM and a protected 6 GiB host reserve. Guest A needs 3 GiB RAM and 0.5 GiB additional overhead. Guest B needs 2 GiB RAM and 0.5 GiB additional overhead. All terms are nonoverlapping. Compute the total demand and headroom for Guest A alone and for both guests. What if Guest B instead needs 3 GiB plus its same overhead? Explain whether zero remaining planning headroom guarantees safe operation.

**Exercise C — Disk reasoning.** Two guests each see a 30 GiB virtual disk, backed by separate files on a single host SSD. A teammate says the physical host must contain two 30 GiB physical drives. Explain why the statement is wrong and identify what data would be needed for a storage-capacity decision.

**Exercise D — Diagnosis.** A guest application is slow even though the guest displays free memory. Write two plausible explanations other than insufficient guest RAM. State what evidence would help distinguish them and why you cannot identify the cause from the supplied symptom.

### 12.1 Answer guide — read only after attempting

- **A:** Each full VM has its own running guest kernel instance and guest-visible virtual hardware. Physical resources are ultimately shared or backed by the same host in this scenario. Separate VM boundaries do not mean separate physical servers.
- **B:** Guest A alone: 6 + 3 + 0.5 = 9.5 GiB; headroom 2.5 GiB. Both: 6 + 3 + 0.5 + 2 + 0.5 = 12 GiB; zero headroom beyond the defined reserve. Changed B: 13 GiB; exceeds capacity by 1 GiB. The original two-guest arithmetic fits exactly, but extra headroom beyond the reserve is absent; real overhead, compatibility and authorization remain unverified. Do not declare a deployment safe from this calculation alone.
- **C:** Guest-visible disks are logical storage interfaces. Their files may occupy different amounts of space and can grow. You need actual host free space, current physical allocation, future growth, auxiliary storage and reserve assumptions; the virtual disk sizes alone are insufficient.
- **D:** CPU contention or slow backing storage are possible, among other causes. Relevant time-aligned host/guest CPU and storage observations could help differentiate them in an authorized environment. No such observations were supplied; neither hypothesis is a verified cause.

## 13. Knowledge assessment

Attempt closed-book. The answers are separated so that you can use this section for active recall.

| # | Question |
|---:|---|
| 1 | What is a physical host? |
| 2 | Is a host OS necessarily positioned below every hypervisor? Explain. |
| 3 | What does the hypervisor or VMM help manage? |
| 4 | What is the difference between a guest OS and the full VM environment? |
| 5 | Does a VM's vCPU guarantee an exclusive physical core? |
| 6 | Which kernel manages an application inside an ordinary full Linux VM? |
| 7 | How can two separate virtual disks use one physical SSD? |
| 8 | What is the difference between a guest file and a backing disk image file? |
| 9 | Does the virtual NIC alone guarantee an internet connection? |
| 10 | Does exiting a guest application normally power off the VM? |
| 11 | A 16 GiB host has 8 GiB reserved and two guests of 4 GiB plus 1 GiB overhead each. Calculate the demand and decision. |
| 12 | Convert 4 GiB to MiB. |
| 13 | Why does configured guest memory not establish actual physical memory consumption? |
| 14 | Does a cache hit always require a physical SSD read? |
| 15 | Why is a VM not unconditional protection from untrusted software? |
| 16 | What must you do if actual compatibility or authorization is unknown? |

### 13.1 Answer guide

| # | Expected understanding |
|---:|---|
| 1 | The underlying tangible machine providing computing resources. |
| 2 | No; a privileged management OS or partition can have a different architectural placement. |
| 3 | Guest execution, resource mappings and isolation, in cooperation with other virtualization components. |
| 4 | The guest OS is the operating system within the machine environment; a VM also encompasses guest-visible resources and associated configuration. |
| 5 | No; actual mapping, scheduling and any exclusive allocation depend on the platform and policy. |
| 6 | The VM's own guest Linux kernel. |
| 7 | Two guest-visible devices may have different image files or storage allocations on the same underlying SSD. |
| 8 | The guest file exists in its filesystem; the backing image represents virtual disk storage that can contain many files. |
| 9 | No; reachability depends on network configuration and access controls. |
| 10 | No; the guest OS and other processes can remain running. |
| 11 | 8 + 4 + 1 + 4 + 1 = 18 GiB, exceeding the 16 GiB budget by 2 GiB; deny simultaneous admission in the conservative model. |
| 12 | 4,096 MiB. |
| 13 | Configuration describes a guest-visible amount or policy; residency, overhead and current usage require additional evidence. |
| 14 | No; if the required data is in an applicable cache, physical storage access for that data may be avoided. |
| 15 | Isolation depends on implementation, configuration, privileges, exposed interfaces and vulnerabilities. |
| 16 | Stop live actions, record the unknown and use an approved paper alternative. Do not change the environment to force a result. |

## 14. Mastery verification and transition

Do not mark the lesson mastered just because you read it. Demonstrate the following without notes:

- Draw a native workstation and a full VM architecture; then redraw two guests on one physical host. Label the physical hardware, platform, each guest kernel and virtual devices correctly.
- Trace a guest disk read, including the distinction between the guest filesystem, virtual disk and backing storage. Explain why a cache hit or a different storage backend changes the concrete I/O path.
- Explain how guest CPU instructions ultimately execute on physical compute and why a vCPU is not automatically an exclusive physical core.
- Correct the statement that two VMs create additional physical memory or necessarily have separate physical disks. Calculate a resource budget with changed numbers, explicitly including host reserve and overhead.
- Explain the difference between VM state and application process state, and between configured capacity and actual consumption.
- Explain why unknown compatibility, resource safety, or authorization must block a live operation.

The required conceptual pass is correct assignment of layers, correct resource arithmetic and a clear explanation of shared capacity, overhead and contention. Safety-critical misconceptions must be corrected, even if all other answers are right. Use a different scenario to retest errors. Record mastery as pending until you can independently reproduce the explanation; a simulated exercise does not establish live VM administration capability.

### 14.1 Key takeaways

A physical host supplies the actual computing resources. The virtualization platform presents a machine interface to a guest and coordinates execution and backing operations. A full VM can run a guest OS with its own kernel and processes. Virtual hardware represents resources at the guest boundary, not newly created physical capacity. Shared physical resources remain finite and may become contended. Configuration, measured consumption, compatibility and authorization are separate dimensions of an engineering decision.

### 14.2 Next lesson

`02-hypervisors-type-1-type-2-and-hardware-assistance.md`

The next lesson explains how different hypervisor architectures organize guest execution and management, how supported CPU virtualization features assist execution, and why a simplified hosted-versus-native diagram does not describe every implementation. First finish the independent exercises and record any unresolved prerequisite gaps in `learning-notes.md`.
