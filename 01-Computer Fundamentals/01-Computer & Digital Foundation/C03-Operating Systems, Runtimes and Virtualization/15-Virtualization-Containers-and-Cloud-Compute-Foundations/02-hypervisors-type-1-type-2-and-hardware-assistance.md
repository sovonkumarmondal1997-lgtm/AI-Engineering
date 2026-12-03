# Lesson 02 — Hypervisors, Type 1, Type 2 and Hardware Assistance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**File:** `02-hypervisors-type-1-type-2-and-hardware-assistance.md`

## 1. Introduction

In Lesson 01, you learned that one physical computer can provide several virtual computers. Each virtual machine (VM) can have its own operating system, applications, virtual processors, memory and devices. Nevertheless, the underlying physical hardware remains finite and shared.

A natural question follows: **If two operating systems both expect to control a processor and memory, what prevents one from interfering with the other?**

A hypervisor, together with appropriate host-side software and hardware mechanisms, provides the controlled execution environment in which guest operating systems can run. It makes a physical computer appear to guests as multiple machine environments without granting every guest unrestricted control over the actual machine.

This lesson explains the hypervisor's responsibilities, the two classical architecture categories, how modern processors assist virtualization, and how two important real-world architectures — Microsoft Hyper-V and Linux KVM with QEMU — organize these responsibilities.

This is a foundations lesson. You will reason about architecture, not install or configure hypervisors, enable firmware features, implement CPU virtualization, or start cloud resources.

## 2. Prerequisites and learning objectives

### 2.1 Required foundations

| Earlier lesson or module | Knowledge to recall |
|---|---|
| Lesson 01 — Physical Hosts, Guests and Virtual Hardware | Host, guest, virtual machine, guest kernel, virtual devices and shared hardware |
| `04-CPU-Organization-and-Instruction-Execution` | CPU instructions, instruction sets, processor state, cores and hardware threads |
| `05-Memory-Architecture-and-Hierarchy` | Physical memory, addresses and memory capacity |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Firmware, boot process and physical device access |
| `08-Operating-Systems-and-Process-Management` | Kernel, processes, system calls, scheduling and user/kernel separation |
| `09-Operating-System-Memory-Management` | Virtual addresses and page-based memory protection; revisit as needed |
| `14-Computer-Security-Privacy-and-Reliability` | Least privilege, authorization, isolation and security boundaries; revisit as needed |

Before beginning, answer these questions without notes:

1. Which component executes machine instructions: an operating system or the physical CPU?
2. Why does a normal application use a kernel to request access to a device?
3. Can two guest operating systems share one physical machine without sharing the same guest kernel?
4. Why does an instruction set matter when selecting software for a processor?

Expected reasoning: the physical processor performs instruction execution; the kernel manages controlled access to resources; full VMs can run distinct guest kernels; and a binary must be executable by the available architecture or a suitable translation mechanism. If you cannot explain these ideas, revisit the relevant earlier lesson.

### 2.2 Learning objectives

By the end, you should be able to:

- Define hypervisor, virtual machine monitor (VMM), guest execution context, management component and hardware-assisted virtualization.
- Draw and distinguish the classical Type 1 and Type 2 architectures.
- Explain why those categories are useful but insufficient to describe every modern virtualization stack.
- Explain guest privilege, controlled execution, VM entry and VM exit at an intuitive technical level.
- Recognize Intel VT-x and AMD-V as x86 hardware virtualization technologies, not universal requirements for every architecture.
- Trace a guest instruction, a protected memory operation and a virtual-device request through the relevant layers.
- Draw Hyper-V root/child partitions and Linux KVM/QEMU responsibilities correctly.
- Assess whether virtualization is a plausible option using hardware, OS, permission, nested capability and resource checks.
- Explain the performance and security trade-offs without claiming universal superiority or guaranteed isolation.

## 3. What is a hypervisor?

A **hypervisor**, also called a **virtual machine monitor (VMM)** in many contexts, is software that provides and controls machine-level virtualization. It allows guest operating systems to execute within environments whose processor state, memory and other resources are mediated by the virtualization platform.

The terminology can vary between products. Some use *hypervisor* for the privileged CPU and memory control layer, while *VMM* or *virtualization platform* includes userspace device models, management software and supporting host services. In this lesson, use **virtualization platform** when referring to the whole stack and **hypervisor** when discussing the core execution-control function. Do not assume every product places all these functions in a single component.

### 3.1 Why a normal operating system is not enough

Consider a conventional computer:

```text
Application A                 Application B
      |                             |
      +-------- OS kernel ----------+
                     |
         Physical CPU / RAM / devices
```

The kernel manages processes, memory and devices. Applications ordinarily cannot modify protected system state directly. For example, an application requests file access through its operating system rather than assigning itself unrestricted control of the disk controller.

Now consider two full VMs:

```text
VM A                          VM B
App A                         App B
Guest kernel A                Guest kernel B
Virtual hardware A            Virtual hardware B
          \                     /
           Virtualization platform
                     |
         Physical CPU / RAM / devices
```

Each guest kernel expects to manage its own machine. The virtualization platform must ensure that the guest's view of that machine does not become uncontrolled access to the real host. A guest may manage its own process tables and memory mappings, but it does not thereby acquire authority over another guest's resources.

### 3.2 Main responsibilities

| Responsibility | Explanation | Example |
|---|---|---|
| Machine abstraction | Present a guest-visible machine model | A guest detects a virtual network adapter. |
| CPU execution control | Run and coordinate guest processor contexts | A virtual CPU executes when scheduled on a physical logical processor. |
| Memory protection | Establish and maintain authorized backing mappings | Guest A's RAM accesses resolve to memory permitted for A. |
| Device mediation | Provide emulated, synthetic or otherwise assigned devices | A guest disk request is serviced by a backing-storage component. |
| Interrupt and event delivery | Present appropriate events to the guest | A virtual device signals completion to a guest driver. |
| Isolation | Enforce supported execution and resource boundaries | A guest cannot simply select another guest's memory by guessing its address. |
| Lifecycle and administration | Cooperate with management components to create, start, stop and inspect VMs | An authorized operator starts a previously configured VM. |

These are responsibilities of the overall platform. The exact division among hypervisor, host kernel, device models, hardware and management components depends on the implementation.

### 3.3 Control operations versus workload operations

Creating a VM, selecting its configuration and stopping it are management operations. Running the guest's application instructions or servicing a virtual disk request are workload operations. Both are necessary, but they are not the same execution path.

A graphical manager may issue a start request; it does not need to interpret every guest CPU instruction. Closing the graphical window does not necessarily stop the VM. The effect depends on what the manager actually requests and how that product operates.

## 4. Type 1 and Type 2 hypervisor architectures

The classical taxonomy describes the placement of the virtualization layer relative to a conventional host OS and physical hardware. It is a starting point for architectural reasoning, not a guarantee of performance or security.

### 4.1 Type 1 — native or bare-metal architecture

In the classical Type 1 architecture, the hypervisor occupies the hardware-facing virtualization layer rather than running above a separate conventional host OS. Guest environments execute under its control. The platform can still include privileged management software, drivers and management operating systems or domains.

```text
        VM A                   VM B
   +-------------+        +-------------+
   | Application |        | Application |
   | Guest OS    |        | Guest OS    |
   | Virtual HW  |        | Virtual HW  |
   +------+------+        +------+------+
          |                      |
   +------+----------------------+------+
   | Type 1 hypervisor                  |
   | CPU / memory execution boundaries  |
   +-----------------+------------------+
                     |
   +-----------------+------------------+
   | Physical hardware                  |
   +------------------------------------+

Management and I/O services exist alongside this core
architecture; their location depends on the implementation.
```

Conceptual startup sequence:

1. Physical firmware initializes the machine and selects its boot path.
2. The virtualization platform initializes its hardware-facing hypervisor layer.
3. Required management and device-service components become available.
4. An authorized management operation creates a guest machine configuration.
5. The platform initializes the guest execution environment and virtual devices.
6. The guest follows its own boot process and loads its kernel.

This sequence is deliberately generic; the real boot loaders, partition startup ordering and management interfaces are product-specific.

**Why use this architecture?** It is commonly employed where a system is intended to provide virtualized compute for several workloads, for example in a data center or a cloud infrastructure fleet. Centralized resource administration and separation of guest OS environments are useful. However, hardware support, management services, patching, monitoring and recovery still matter.

Microsoft Hyper-V is an important example of the Type 1 model. Its privileged root partition is explained in Section 7. A management OS in that partition does not turn the hypervisor into a classical hosted Type 2 implementation.

### 4.2 Type 2 — hosted architecture

In the classical Type 2 architecture, virtualization software operates in the environment of an already running conventional host OS. The platform relies on host OS services, such as scheduling, memory management and drivers. Modern hosted products may also use host kernel modules or built-in hypervisor APIs for important execution functions.

```text
       +--------------------------+
       | Guest application        |
       | Guest OS                 |
       | Virtual hardware         |
       +------------+-------------+
                    |
       +------------+-------------+      +---------------+
       | Hosted virtualization    |      | Other host    |
       | software                 |      | applications  |
       +------------+-------------+      +-------+-------+
                    |                            |
       +------------+----------------------------+-------+
       | Conventional host OS and its services           |
       +-----------------------+-------------------------+
                               |
       +-----------------------+-------------------------+
       | Physical CPU / RAM / storage / network          |
       +-------------------------------------------------+
```

This diagram shows the classical software dependency, not the literal path of each CPU instruction. With hardware acceleration, guest instructions may execute directly on the physical processor in a controlled guest mode. They do not necessarily pass through each drawn software box one instruction at a time.

Conceptual startup sequence:

1. The physical computer boots its normal host OS.
2. Authorized virtualization software is started within that environment.
3. The software uses supported host interfaces and acceleration facilities, if available.
4. Virtual devices and memory backing are prepared for the guest.
5. The guest OS boots and begins running its own processes.

**Why use this architecture?** It is convenient for software development, demonstrations and compatibility testing on general-purpose workstations. The host's normal applications can continue to run, subject to available capacity. The guest environment depends on the host software stack and its resource conditions.

### 4.3 Comparison

| Dimension | Classical Type 1 | Classical Type 2 |
|---|---|---|
| Core architectural relationship | Hypervisor at the hardware-facing layer | Virtualization software above a conventional host OS |
| Management | May use separate privileged management components | Often uses host applications, services and drivers |
| Typical use | Virtualization hosts, enterprise fleets | General-purpose developer workstations and local testing |
| Hardware-assisted execution | Possible | Possible |
| Guest kernel | Separate guest kernel in a full VM | Separate guest kernel in a full VM |
| Resource contention | Guests and management components may compete | Guests, host applications and supporting services may compete |
| Performance | Depends on implementation and workload | Depends on implementation and workload |
| Security | Depends on architecture, configuration, management and vulnerabilities | Depends on the same factors, including host OS exposure |
| Operational burden | Depends on platform administration and integration | Depends on host and virtualization software maintenance |

Do not confuse *bare-metal hypervisor* with *bare-metal workload*. A bare-metal hypervisor can host virtualized workloads. A workload running natively on a physical machine without the usual guest virtualization layer is a different deployment choice, covered later in the module.

### 4.4 Why the taxonomy has limits

A desktop GUI tells you how an operator interacts with software, not how the CPU executes the guest. A modern desktop virtualization application may invoke an existing hypervisor through an API. A kernel-integrated platform may split responsibilities between privileged kernel code and a userspace process. Some architectures include a privileged management partition even though the core hypervisor is hardware-facing.

When a stack does not fit one drawing cleanly, describe the actual architecture rather than debating its label. Ask:

- Which component controls guest-mode CPU execution?
- Which component owns or manages the guest's memory mappings?
- Which components provide virtual devices and physical I/O?
- Which OS supplies general management and scheduling services?
- Which boundary is enforced by hardware, and which is enforced by software policy?

A technically accurate answer to these questions is more useful than an unsupported product classification.

## 5. Why hardware assistance is needed

### 5.1 Privilege and the virtualization problem

An instruction set architecture (ISA) defines the machine instructions and architectural state a processor exposes to software. Earlier modules distinguished user-space applications from privileged kernel code.

A native operating system kernel must perform operations ordinary applications cannot perform freely: modifying certain memory-management settings, controlling privileged processor registers or coordinating interrupt handling. A guest kernel must also be able to perform equivalent operations on its **virtual machine**.

Simply executing an arbitrary guest kernel with unrestricted host-level privileges would violate isolation. Conversely, treating every guest instruction as an ordinary unprivileged application instruction would not transparently implement all expected machine behavior.

The platform needs a way for guest software to execute useful work while constraining its authority. Historical virtualization approaches used techniques such as instruction interpretation, binary translation and software-managed memory virtualization. Modern hardware virtualization extensions provide additional architectural facilities specifically for controlled guest execution.

### 5.2 Hardware-assisted virtualization

**Hardware-assisted virtualization** uses processor features and cooperating virtualization software to support guest execution, interception and resource protection. The hardware does not create or manage a complete VM on its own; a platform configures it and supplies the rest of the machine environment.

| Technology | Meaning at this learning stage |
|---|---|
| Intel VT-x | Intel x86 processor virtualization extensions; VMX execution facilities support controlled guest execution. |
| AMD-V | AMD x86 hardware virtualization technology; Secure Virtual Machine (SVM) mechanisms support controlled guest execution. |
| SLAT | Second-level address translation, a hardware facility assisting translation from guest-physical to host-physical addresses. |
| EPT | Intel Extended Page Tables, an example of second-level translation. |
| NPT | AMD Nested Page Tables, an example of second-level translation. |

These are x86 examples. Other architectures, including Arm, have their own virtualization mechanisms. An Arm-based system should not be rejected merely because it does not advertise Intel VT-x or AMD-V. Instead, verify its architecture-specific capabilities and the supported virtualization software.

CPU virtualization, memory translation and I/O virtualization are related but distinct. Intel VT-d and AMD I/O virtualization technologies concern device-related memory access and isolation; CPU support alone does not prove that a particular device can be directly assigned to a guest. Detailed device assignment is outside this lesson.

### 5.3 Guest privilege is not host privilege

On x86 systems, applications and operating system kernels ordinarily operate with different privilege levels. For a familiar simplified example, user applications commonly execute at ring 3, and kernels at ring 0.

Intel VMX adds a separate distinction between VMX root operation and VMX non-root operation. These are not simply alternate names for rings 0 and 3. The guest can operate its own kernel and user-space privilege levels while executing within the controlled non-root environment.

```text
Illustrative Intel VMX model (not a complete CPU specification)

VMX root operation             VMX non-root operation
+---------------------+        +-----------------------+
| VMM / host control  |        | Guest user programs   |
|                     |        | (commonly ring 3)     |
| Host-side privileged|        |-----------------------|
| execution context   |        | Guest kernel          |
|                     |        | (commonly ring 0)     |
+----------+----------+        +-----------+-----------+
           |                               |
           +-- VM entry  ----------------->|
           |<------------------ VM exit ---+
```

A guest kernel's ring 0 privilege applies within the guest execution environment; it is not unrestricted authority to change the host's configuration. Hardware controls selected operations, and the VMM establishes the execution and memory constraints.

AMD SVM has analogous controlled guest execution and exit concepts with its own terminology and control structures. Do not assume Intel register names or VMX terminology describe every processor.

Also distinguish **VMX root operation**, a processor execution concept, from the **Hyper-V root partition**, an architectural management environment, and from the Linux **root user**, an OS account. They are three different uses of the word root.

## 6. How hardware-assisted execution works internally

### 6.1 From a configured VM to executing instructions

A virtual CPU (vCPU) represents a guest-visible processor execution context. Its state includes values such as registers, the instruction pointer and control state required for its architectural behavior. It is not a new physical processor.

A simplified execution cycle is:

```text
Initialize guest state and execution controls
                     |
                     v
Schedule a vCPU on an available host processor
                     |
                     v
Enter controlled guest execution (VM entry)
                     |
                     v
CPU executes eligible guest instructions
                     |
          Selected intercepted event?
               /                  \
              No                  Yes
              |                    |
       Continue guest         VM exit to control
          execution           context / handler
                                   |
                         Handle or dispatch event
                                   |
                       Resume guest when appropriate
```

On an Intel VMX-capable implementation, a VM entry switches to non-root execution according to configured guest state and controls. A VM exit transfers control back to root operation and makes exit information available to the controlling software. Other architectures provide equivalent goals with different mechanisms.

The handler might complete the requested operation, modify the guest's virtual state, arrange a virtual interrupt, report a guest fault, dispatch a request to a device model or stop the guest. The platform resumes execution when appropriate. Scheduling may also pause or deschedule the vCPU for host resource management.

The CPU performs the architectural state transitions; virtualization software supplies policies and handles the relevant events. Neither the management GUI nor the guest application chooses its own unrestricted host privileges.

### 6.2 Worked trace: ordinary arithmetic

Suppose a guest application calculates `7 + 5`. The following pseudo-instructions illustrate the idea and are not executable assembly:

```text
LOAD 7
ADD 5
STORE RESULT
```

With compatible hardware-assisted execution, ordinary arithmetic can run on a physical CPU while the vCPU is executing in guest mode. The processor performs the addition. The result is 12. Memory accesses remain subject to applicable translation and permission checks.

The hypervisor does not need to interpret every addition in software. It configures and controls the guest's execution environment. Some instructions, memory accesses, interrupts or other events can instead trigger handling by the virtualization layer, depending on architecture and configured controls.

### 6.3 Worked trace: selected intercepted operation

Imagine a guest attempts an operation involving a controlled virtual device register. Assume this particular access is configured to be intercepted and requires a software device model.

| Step | Responsible component | What happens |
|---|---|---|
| 1 | Guest kernel/driver | Issues a request to the guest-visible virtual device. |
| 2 | Physical CPU and virtualization controls | The selected operation causes a guest execution exit. |
| 3 | Virtualization software | Examines the event and determines the appropriate handler. |
| 4 | Device service/model | Implements the permitted virtual device behavior. |
| 5 | Virtualization software | Updates virtual state and arranges completion or an interrupt if needed. |
| 6 | Physical CPU | Resumes guest execution when scheduled and appropriate. |

Not every device operation follows this exact path. Some operations are handled in the kernel, some use optimized communication queues and notifications, and others may involve authorized assigned hardware. Even a hardware-accelerated VM can use software-emulated devices.

### 6.4 Memory assistance: two address boundaries

Recall that a normal process can use virtual addresses. A guest OS also expects to manage virtual addresses for its processes, but the guest's notion of physical RAM is itself virtualized.

```text
Guest process virtual address (GVA)
                |
     Guest OS page-table translation
                v
Guest physical address (GPA)
                |
     Platform-controlled second-stage translation
                v
Host physical address (HPA)
                |
          Physical RAM
```

In a common hardware-assisted paging model, EPT or NPT helps implement the second translation. The guest kernel manages its own first-stage mappings, while the virtualization platform controls the second-stage mappings and their permissions. The processor can carry out address translation using the applicable page tables and translation caches; this diagram does not imply a software call for every memory access.

The following addresses are invented for a conceptual exercise. The table shows one address resolution for each of two guests; it is not a dump from a real page table.

| Guest | Guest physical address | Host physical address |
|---|---|---|
| A | `0x1000` | `0x9000` |
| B | `0x1000` | `0xD000` |

Both guest kernels may refer to the same numerical guest physical address while their accesses resolve to different host memory. Matching address numbers do not automatically mean shared physical memory. A platform can also deliberately create authorized shared-memory mappings for selected uses, so separation depends on mapping policy rather than the number itself.

Do not confuse second-stage memory translation with nested virtualization. NPT is a memory translation technology; nested virtualization means running a hypervisor inside a VM. The next lesson extends the virtual CPU and memory discussion.

### 6.5 Why hardware assistance does not eliminate overhead

Hardware assistance can avoid software interpretation of many compatible guest instructions. Nevertheless, execution may still involve scheduling delay, state transitions, additional translation work, device handling and host resource contention. Different workloads spend different amounts of time in these activities.

A deliberately simplified **synthetic single-vCPU time model** illustrates the effect of exits. Assume all modeled exit costs are non-overlapping extra execution time and the baseline work takes 40 ms. This is not a benchmark.

- Case A: 2,000 exits, each with an assumed average incremental cost of 2 microseconds.
- Case B: 500 exits at the same assumed cost.

Because 1 ms = 1,000 microseconds:

```text
Case A extra time = 2,000 × 2 µs = 4,000 µs = 4 ms
Case A total      = 40 + 4 = 44 ms

Case B extra time = 500 × 2 µs = 1,000 µs = 1 ms
Case B total      = 40 + 1 = 41 ms

Extra time avoided = 44 - 41 = 3 ms
Reduction in total modeled time = 3 / 44 × 100 ≈ 6.82%
```

Do not interpret 2 microseconds as a universal exit cost, or 6.82% as an expected optimization gain. Actual exit costs vary, parallel work can overlap, and changing exits can change other workload behavior. The exercise teaches how to reason about an additional cost relative to a stated baseline.

## 7. Real architecture example — Microsoft Hyper-V

### 7.1 Root and child partitions

Hyper-V is an example of a hardware-facing hypervisor with a privileged **root partition** and one or more **child partitions**. A partition is an isolation environment in which an OS runs. The root partition manages important machine-level operations, while child partitions host guest operating systems.

```text
             Hyper-V conceptual architecture

+---------------------------+   +-------------------------+
| Root partition            |   | Child partition         |
| Windows management OS     |   | Guest OS and apps       |
| VM management services    |   | Guest kernel and drivers|
| Device-service components |<->| Virtual device clients  |
| Physical device drivers   |   | Virtual hardware view   |
+---------------------------+   +-------------------------+
         |        VMBus for supported synthetic I/O
         |                      |
+--------+----------------------+-------------------------+
| Hyper-V hypervisor                                       |
| Partition isolation and virtual processor mechanisms     |
+-----------------------------+----------------------------+
                              |
+-----------------------------+----------------------------+
| Physical hardware                                        |
+----------------------------------------------------------+
```

The drawing is a responsibility map. It does not mean the hypervisor directly implements every device driver or that every I/O request travels through the same channel. The root partition manages physical I/O devices in the normal architecture, while the hypervisor provides fundamental execution boundaries. Specific scheduling and device arrangements can differ by platform and configuration.

### 7.2 Example: synthetic disk I/O

A synthetic device is a virtualization-aware device interface rather than a software replica of a particular legacy physical controller. For a supported Hyper-V synthetic storage path, a virtual service client (VSC) in the child communicates with a virtual service provider (VSP) in the root partition using VMBus. Root-side services coordinate the backing operation.

```text
Guest application
  -> Guest filesystem and storage stack
  -> Guest synthetic storage client (VSC)
  -> VMBus communication
  -> Root-side storage service (VSP)
  -> Backing storage stack / device
  -> Completion communicated to guest
```

VMBus supports communication between partitions. Shared-memory mechanisms and other optimizations can help efficient I/O. Other device paths, including emulated devices, exist; the diagram represents a selected synthetic path, not every Hyper-V storage request. A cache may also satisfy a read without a physical disk access.

### 7.3 Why Hyper-V is not a classical hosted hypervisor

A learner may see a Windows desktop, open a Hyper-V management GUI, and conclude: “Windows is underneath Hyper-V because it looks like a normal host OS.” The GUI is not evidence of the architecture. With Hyper-V active, the management Windows OS occupies the privileged root partition above the hardware-facing hypervisor. It is not a conventional host OS running underneath that hypervisor in the classical Type 2 drawing.

Remember that Type 1 does not mean absence of every operating system or management service. It describes the placement of the core hypervisor.

## 8. Real architecture example — Linux KVM and QEMU

### 8.1 Separate the components

**KVM (Kernel-based Virtual Machine)** provides virtualization capabilities and interfaces through the Linux kernel. On supported systems it uses architecture-specific hardware virtualization facilities to support guest execution.

**QEMU** is software that can model a whole machine, including guest-visible devices. In system virtualization it can cooperate with KVM as an acceleration backend on compatible Linux systems. QEMU can also use software CPU emulation through TCG (Tiny Code Generator) and can use other supported acceleration backends on appropriate platforms. Therefore, QEMU and KVM are related technologies, not synonyms.

```text
               Linux KVM + QEMU, simplified

 Guest-visible machine (logical view)
 +------------------------------------------+
 | Guest applications                       |
 | Guest OS and its own kernel               |
 | Virtual CPU, RAM, disk and NIC            |
 +------------------------------------------+
        |                            |
        | CPU execution control      | virtual device operations
        |                            v
        |               +---------------------------+
        |               | QEMU userspace process    |
        |               | Machine/device models     |
        |               | VM setup and coordination |
        |               +-------------+-------------+
        |                             | KVM API / host services
        v                             v
 +--------------------------------------------------------+
 | Linux kernel                                           |
 | KVM virtualization facilities + scheduler + drivers    |
 +---------------------------+----------------------------+
                             |
 +---------------------------+----------------------------+
 | Physical hardware / CPU virtualization facilities       |
 +--------------------------------------------------------+
```

The guest-visible machine box is a logical representation, not an ordinary host process executing in a sequential software pipeline. The guest instruction stream runs on hardware when accelerated. QEMU coordinates execution through KVM and provides userspace functionality; KVM and other kernel components may handle additional events and I/O. Host memory and scheduling services also participate.

### 8.2 Conceptual KVM interface workflow

For recognition only, a userspace VMM on Linux can use the KVM device interface (`/dev/kvm`) to create a VM and vCPUs, establish memory backing and request guest execution. The actual interface contains API operations and capability checks. The following names are technical vocabulary, not commands to type:

| API operation | Conceptual purpose |
|---|---|
| `KVM_CREATE_VM` | Establish a VM object. |
| `KVM_CREATE_VCPU` | Add a guest processor context to that VM. |
| `KVM_RUN` | Request execution of a configured vCPU. |

A selected event can return execution control to the userspace VMM with information about the reason. Other VM exits may be handled within KVM without returning to userspace. This distinction matters: a hardware VM exit is not necessarily a QEMU-level exit.

You do not need to program this API, inspect device files, or have permissions to access `/dev/kvm` for this lesson. API and kernel internals belong to later advanced systems study.

### 8.3 QEMU with acceleration versus software emulation

```text
Path A: compatible guest + QEMU + supported KVM backend
        -> controlled execution on the physical CPU
        -> selected device/event handling in the platform

Path B: QEMU + software CPU emulation (TCG)
        -> translate guest instructions to host execution
        -> machine/device behavior implemented in software
```

A machine model can use hardware CPU acceleration and software device models together. The next lessons distinguish virtual devices and emulation more carefully. For now, recognize that the same QEMU name does not establish which CPU execution backend is active.

### 8.4 Is KVM Type 1 or Type 2?

KVM is commonly described as a Type 1 hypervisor because the Linux kernel participates directly in hardware-facing virtualization. Yet a full KVM/QEMU deployment also includes a conventional Linux host OS, its scheduling and I/O services, and userspace components. The classical two-box diagrams do not convey this division well.

The technically useful answer is: **KVM is a kernel-integrated virtualization architecture, with QEMU commonly supplying the userspace machine model and coordination.** It is not merely a software interpreter running as an ordinary desktop application. Avoid making a product label more important than identifying its actual execution and management paths.

## 9. Compatibility and nested virtualization

### 9.1 Compatibility is a chain of conditions

A processor having virtualization support does not prove a particular VM can start. Check each independent condition.

| Gate | Question to ask | Why it matters |
|---|---|---|
| Physical CPU / ISA | Is the architecture supported by the intended platform and guest? | Hardware acceleration is not a general cross-ISA translator. |
| CPU facilities | Are the required virtualization and memory-translation features supported? | Required execution controls differ across platforms. |
| Firmware exposure | Are the relevant features enabled and available to the platform? | Supported hardware can still be inaccessible. |
| Host OS and platform | Does the OS edition, version and configuration support the intended virtualization software? | CPU compatibility alone cannot establish OS support. |
| Existing virtualization layer | Is there an active hypervisor or an API/backend dependency? | Some combinations require a compatible backend or cannot coexist. |
| Current environment | Is this a physical host or itself a guest? | A guest may not receive virtualization extensions. |
| Guest compatibility | Does the chosen guest OS/image support the virtual hardware and ISA? | A VM may be created but unable to boot its guest. |
| Resources | Is adequate capacity available after host reserves? | An eligible machine can still lack memory, storage or CPU capacity. |
| Authority | Is the action explicitly permitted on this system? | Technical feasibility is not authorization. |

For example, conventional supported x86 Hyper-V configurations require appropriate processor features, including SLAT, available firmware virtualization support, a supported OS and adequate memory. This is a product-specific example, not a universal checklist of exact requirements for all platforms. Verify the particular supported configuration when a later authorized practical task requires it.

### 9.2 Nested virtualization

Nested virtualization allows a VM to host another virtualization environment when the outer platform exposes suitable virtualized hardware capabilities to the inner hypervisor.

```text
Physical hardware
       |
L0: outer hypervisor
       |
L1: guest VM with an inner hypervisor
       |
L2: nested guest VM
       |
Nested guest OS / applications
```

L0 remains responsible for underlying virtualization control. L1 receives a supported virtualized view of the capabilities it needs; L2 executes within the nested arrangement. Actual handling of nested operations is more complicated than this drawing and depends on CPU and hypervisor implementation.

A common mistake is assuming that a cloud VM on an x86 host must be able to run its own hardware-accelerated hypervisor. The outer platform may not expose the required features to the VM. Even if nested execution is supported in principle, OS, instance type, configuration, permissions and resources must be suitable.

This lesson does not require nested virtualization. Do not enable it, rent a cloud VM to test it, or change existing security settings. Record the capability as unknown unless it is established by authorized evidence.

## 10. Engineering considerations and applications

### 10.1 Performance and security trade-offs

Hypervisor placement is only one architectural factor. Guest CPU execution, memory mapping, device handling, physical contention, host management work and workload behavior can all affect performance. Comparing a CPU-bound numerical workload with an I/O-heavy database can produce very different results even on the same platform.

A VM is also not an absolute security boundary. Its guest may contain vulnerabilities; the hypervisor, management services, emulated devices and host-side software can contain vulnerabilities; and misconfigured shared resources or permissions can defeat intended separation. A privileged management environment deserves particular protection because it may influence many guests.

A separate guest kernel is useful for OS isolation, but never assume that a guest is safe for arbitrary untrusted code or has independent physical hardware. Isolation should be evaluated against a defined threat model. This lesson does not authorize adversarial testing.

### 10.2 Industry applications

| Scenario | Why hypervisor knowledge matters |
|---|---|
| Software engineering | Test an application against a different guest OS without replacing the main workstation OS. |
| CI/CD | Understand why separate VM-based build workers can offer distinct guest environments yet still share a host's capacity. |
| Data engineering | Recognize whether a database test worker's I/O crosses virtual-device and backing-storage boundaries. |
| Cloud computing | Interpret rented virtual compute as an execution environment backed by provider infrastructure. |
| MLOps | Separate guest compatibility and dependency concerns from the underlying compute and device availability. |
| AI infrastructure | Investigate whether CPU virtualization, resource contention or a device-specific capability is relevant to a training or inference deployment. |

**Example:** An AI team observes slow preprocessing in a VM. The team's first hypothesis is that virtualization is responsible. That is not a verified cause. An overloaded host, insufficient guest memory, data parsing, slow storage or an incompatible execution backend may also contribute. Record the symptom, distinguish hypotheses and compare relevant observations before attributing the bottleneck to hypervisor overhead. Controlled performance measurement belongs to Module 17.

## 11. Common misconceptions and diagnostic reasoning

| Misconception or symptom | Correct interpretation | Safe next step |
|---|---|---|
| “A GUI proves Type 2.” | Management interface does not establish execution architecture. | Draw the actual privileged layer and identify device services. |
| “Type 1 cannot have a management OS.” | A privileged management partition or domain can exist above the core hypervisor. | Explain Hyper-V root and child responsibilities. |
| “VT-x means all VMs can run.” | Hardware support is only one compatibility gate. | Check the other documented prerequisites conceptually. |
| “A guest kernel in ring 0 controls the entire physical host.” | Guest privilege is constrained by guest execution controls and memory mappings. | Distinguish guest privilege from virtualization authority. |
| “A VM exit means the VM shut down.” | It is an execution-control transition, not necessarily a lifecycle event. | Explain entry, exit, handling and possible resume. |
| “Every VM exit goes to QEMU.” | Kernel-level handlers may resolve exits without returning to userspace. | Identify CPU, KVM and userspace roles separately. |
| “QEMU always emulates the CPU.” | It supports software emulation and compatible accelerators. | Treat the active backend as a separate fact. |
| “NPT is nested virtualization.” | Second-stage address translation and running an inner hypervisor are different capabilities. | Draw the memory and nested execution diagrams separately. |
| “Hardware assistance makes all workloads as fast as native.” | It does not eliminate all virtualization costs. | Avoid quantitative claims without matched evidence. |
| “Virtualization is enabled, but my VM will not start.” | OS support, firmware exposure, competing platform features, resource pressure or guest compatibility may be involved. | Record the exact symptom and use approved diagnostic evidence; do not change settings. |

### 11.1 A safe diagnostic workflow

```text
Observe a symptom in an authorized environment
  -> Record environment and evidence class
  -> Identify the failing layer or unknown prerequisite
  -> List plausible explanations
  -> Check approved information without changing the system
  -> Distinguish verified facts from remaining hypotheses
  -> Stop or defer if permission or compatibility is unknown
```

A virtualization capability report is not a full functional test. On an already active virtualization host, diagnostic output may describe the existing hypervisor instead of listing all underlying capability flags. Inside a guest, reported CPU features describe what the outer platform exposes, not necessarily all features of the physical processor.

Do not disable Hyper-V, Memory Integrity, Credential Guard, other security controls or firmware protection to make software work. Do not enter firmware setup or install kernel modules. Resolve operational configuration only in a later authorized activity.

## 12. Guided practical activity — compare execution architectures

**Purpose:** Develop architectural reasoning using two annotated architecture drawings, a CPU event trace and a compatibility decision. This lesson-level activity is not the module's later guided laboratory or assessed project.

**Materials:** Paper or an existing approved text editor, a calculator and `learning-notes.md` if you maintain it in your private workspace. Use only the supplied synthetic cards. No VM, additional software, administrator access, remote connection or cloud spending is required.

### 12.1 Draw two classical architectures

1. Draw a physical machine containing CPU, RAM and devices.
2. Draw a Type 1 hypervisor above that machine and two distinct guest environments above it. Place management and I/O functions in a separate annotated area; explain that their exact location varies.
3. Draw a separate Type 2 diagram with a conventional host OS, hosted virtualization software and a guest.
4. Label the guest kernel, the physical hardware and the relevant execution-control layer in both drawings.
5. Explain why a line between software boxes is not proof that each instruction passes through all of them.

**Expected result:** Two distinct drawings showing where the core virtualization layer sits, with a separate kernel for each full VM.

### 12.2 Draw the two actual implementations

Reproduce the Hyper-V and KVM/QEMU diagrams from memory before comparing against Sections 7 and 8.

- Hyper-V: label the hypervisor, root partition, child partition, management services and the VSC/VSP communication path for synthetic I/O.
- KVM/QEMU: label Linux kernel, KVM facilities, QEMU userspace, guest OS and physical processor. Explain how acceleration and device modeling can coexist.

Correct any drawing that places the Hyper-V root partition below the hypervisor or describes KVM as a standalone userspace CPU interpreter.

### 12.3 Trace a synthetic sequence of events

Assume compatible x86 hardware acceleration and a particular intercepted virtual device access.

| Event | Your predicted handling | Worked answer |
|---|---|---|
| Guest adds two numbers | Write your reasoning first. | Eligible arithmetic executes on the processor in guest mode. |
| Guest accesses the selected intercepted device register | Write the layer transition. | Guest execution exits to the virtualization control context. |
| Virtual device model completes request | Identify responsible component. | Handler supplies the required virtual-device behavior; userspace involvement depends on platform. |
| Guest resumes | Identify execution location. | Scheduled physical processor resumes the controlled guest context. |
| Guest process issues a normal syscall | Decide whether every syscall implies an exit. | The guest OS can handle an ordinary syscall within its own environment; it is not automatically a VM exit. |

This is a fictional event trace, not a log captured from a real processor.

### 12.4 Evaluate three compatibility cards

All cards are invented. A positive compatibility finding in this activity does not authorize real execution.

| Attribute | Card A | Card B | Card C |
|---|---|---|---|
| Current environment | Physical x86-64 workstation | x86-64 guest VM | Physical Arm64 workstation |
| Intended guest ISA | x86-64 | x86-64 nested guest | Arm64 |
| Relevant facilities | Required CPU features available by assumption | Outer hypervisor does not expose required inner acceleration features | Architecture-specific virtualization facilities and backend supported by assumption |
| OS and guest support | Assumed compatible | Inner hypervisor requires missing features | Assumed compatible |
| Capacity | Assumed sufficient | Unknown | Assumed sufficient |
| Live activity authorization | None | None | None |

**Worked decision:** A is a technically plausible candidate on the given assumptions; B cannot use the proposed nested hardware-accelerated route as specified; C is a plausible candidate and is not required to provide VT-x or AMD-V. All three are denied for live execution because the lesson authorizes no live changes or VM launches.

### 12.5 Optional local awareness activity

If you already have an approved personal workstation and an existing system information screen, you may read a displayed processor architecture or virtualization status field without changing anything. For example, an existing Windows Task Manager CPU performance view may show a virtualization indicator. It is only a limited observation, not evidence of all Hyper-V prerequisites or nested capability. On Linux or macOS, use already available, approved system information if its meaning is understood; there is no obligation to run a command.

Do not collect screenshots that show serial numbers, private paths, hostnames or other identifiers. Do not open management consoles on shared or employer-controlled systems, inspect unrelated guests or start a stopped VM. If no approved environment or relevant field exists, use the synthetic cards and record the optional observation as deferred.

### 12.6 Evidence and exit

Record your two classical diagrams, two implementation diagrams, event trace, compatibility decisions and one corrected misconception in your private notes. Use **Simulated** for the supplied cards and event trace, **Calculated** for mathematical results and **Observed** only for direct authorized observations. Label unavailable live checks as **Unknown/blocked**. The factual architectural diagrams are conceptual models, not captured deployment evidence.

No installation or new resource is needed. If you followed the paper route, record that no live resources were created during the activity; do not claim that you audited an existing cloud account or tested real virtualization performance.

## 13. Independent practice

Complete these exercises without copying the guided answers. Check only after you finish.

### Exercise 1 — classify a platform by responsibilities

A system boots a privileged virtualization layer first. An OS above it manages devices and creates child guest environments. A desktop management interface connects to that OS. Draw the architecture, classify the classical model and explain why the interface is not decisive.

### Exercise 2 — guest privilege and memory boundaries

Guest A and Guest B each refer to address `0x2000` in their guest-physical memory view. In the fictional configuration, A maps it to `0xA000`, and B maps it to `0xE000`. Explain why the guest address does not prove shared physical memory. Explain what changes if the platform deliberately maps both to an authorized shared page.

### Exercise 3 — controlled execution

Assume an ordinary guest addition runs in guest mode and a selected instruction causes an intercepted event. Draw the execution states before and after the event. Explain why a guest kernel's privilege does not imply control of the physical host, and why a VM exit need not shut down the VM.

### Exercise 4 — modeled overhead

Assume a baseline of 60 ms and 1,500 non-overlapping exits adding 4 microseconds each. A hypothetical second configuration has 750 exits at the same modeled cost. Calculate both totals, the reduction in milliseconds and the percentage reduction relative to the first configuration. Explain why the result is not a benchmark.

### Exercise 5 — nested capability and architecture

A team wants to run a hardware-accelerated hypervisor inside an existing VM. Physical hardware support is documented, but the outer platform's exposure of virtualization facilities and the team's permissions are unknown. List the missing gates, make an admission decision and propose a safe learning alternative.

### Independent answer guide

| Exercise | Expected reasoning |
|---|---|
| 1 | Classical Type 1 architecture with a management environment above the hardware-facing layer. A GUI identifies an administrative interface, not execution-layer placement. |
| 2 | The same guest numerical address maps to different physical addresses in the supplied scenario. Authorized shared backing can intentionally allow both guests access to a shared page; the mapping and its permissions determine access. |
| 3 | Eligible arithmetic executes directly in the controlled context. The selected event transfers control to a handler; guest execution may later resume. Guest kernel privilege is limited to its virtual environment. |
| 4 | First extra cost = 6 ms; first total = 66 ms. Second extra cost = 3 ms; second total = 63 ms. Reduction = 3 ms; relative reduction = 3/66 × 100 ≈ 4.55%. Assumptions are fictional and omit other costs. |
| 5 | Missing exposure, backend/platform/guest support, resources and authorization. Do not launch or reconfigure anything; draw the L0/L1/L2 model and record the unknowns. |

If an answer is incorrect, explain the mistake in your own words and repeat it using new inputs. Do not mark an operational capability as demonstrated based on paper practice.

## 14. Knowledge assessment

Answer closed-book. Give a reason, not just a term.

| No. | Question |
|---:|---|
| 1 | What is a hypervisor, and why is virtualization more than CPU execution? |
| 2 | What is the defining placement difference between classical Type 1 and Type 2 architectures? |
| 3 | Can Type 1 have a management OS? Explain. |
| 4 | Does a desktop management GUI prove a Type 2 architecture? |
| 5 | Can a hosted virtualization product use hardware acceleration? |
| 6 | What are Intel VT-x and AMD-V? Are these names universal processor requirements? |
| 7 | How is guest kernel privilege different from unrestricted host authority? |
| 8 | What are VM entry and VM exit in the Intel VMX model? |
| 9 | Must every guest arithmetic instruction or syscall cause a VM exit? |
| 10 | What is the purpose of second-level address translation? Name the Intel and AMD examples. |
| 11 | Does a VM exit always return to userspace or terminate a VM? |
| 12 | Explain the Hyper-V root and child partitions. |
| 13 | Explain VSC, VSP and VMBus in a selected Hyper-V synthetic I/O path. |
| 14 | Explain the division of responsibilities between KVM and QEMU. |
| 15 | Can QEMU operate without KVM? Does hardware CPU acceleration rule out software device models? |
| 16 | Distinguish nested virtualization from nested page tables. |
| 17 | Why can physical CPU support be insufficient to start a nested VM? |
| 18 | A fictional baseline is 20 ms. Add 800 exits of 5 µs each. What is the modeled total? |
| 19 | Does a Type 1 classification prove better performance and absolute security? |
| 20 | What should you do when an exercise appears to require disabling host security or changing firmware? |

### Answer guide

| No. | Expected answer |
|---:|---|
| 1 | A core virtualization-control layer, cooperating with other platform components to provide machine interfaces, CPU and memory boundaries, devices and lifecycle support. |
| 2 | Type 1 is hardware-facing; classical Type 2 uses a conventional host OS beneath hosted virtualization software. |
| 3 | Yes. Privileged management software can run in a partition or domain above the hypervisor. |
| 4 | No. A GUI indicates administrative interaction, not where guest execution is controlled. |
| 5 | Yes. Hosted software can use supported kernel facilities or hypervisor APIs. |
| 6 | x86 hardware virtualization technologies from Intel and AMD; other ISAs have different facilities. |
| 7 | The guest kernel manages guest resources while the outer platform restricts hardware authority and access. |
| 8 | Entry transfers to controlled non-root guest execution; exit transfers from that execution to the root control context. |
| 9 | No. Eligible instructions can execute in guest mode; ordinary guest syscalls can remain inside the guest. Intercepts and events depend on controls. |
| 10 | Translate guest-physical addresses to authorized host-physical backing; EPT and NPT are examples. |
| 11 | No. Kernel handling, userspace handling or other actions may follow, and guest execution may resume. |
| 12 | Root is the privileged management environment; child partitions host guest OSs under the hardware-facing hypervisor. |
| 13 | The guest virtual device client communicates via VMBus with a root-side virtual service provider that helps service the backing operation. |
| 14 | KVM supplies kernel virtualization interfaces and execution mechanisms; QEMU supplies userspace machine/device models and coordinates with the backend. |
| 15 | Yes; QEMU can use software CPU emulation or other supported backends. Hardware CPU acceleration and device emulation can coexist. |
| 16 | Nested virtualization runs a hypervisor inside a guest; nested page tables assist memory translation. |
| 17 | Outer feature exposure, platform/OS compatibility, resources and permissions are independent requirements. |
| 18 | 800 × 5 µs = 4,000 µs = 4 ms; total = 24 ms. |
| 19 | No. Performance and security depend on implementation, configuration, workload, resource contention and threat model. |
| 20 | Stop, record the blocker and use a paper alternative. Do not change firmware or disable protections. |

## 15. Mastery verification and transition

The mastery check is about explanation and reasoning, not installation. Without notes:

- Draw the classical Type 1 and Type 2 models, then redraw the Hyper-V and KVM/QEMU stacks using component-specific responsibilities.
- Explain why the Hyper-V management OS does not make its core hypervisor a hosted Type 2 layer, and why KVM is not a purely userspace hosted emulator.
- Trace compatible arithmetic and an intercepted event, including the role of the physical CPU and possible handling or resume.
- Explain the difference between guest privilege, host control and second-stage memory translation.
- Explain why a GUI or a CPU feature flag is insufficient evidence of the actual execution architecture or nested capability.
- Correct a false claim of guaranteed performance or isolation. Repeat the synthetic overhead calculation using a new baseline of 50 ms, 1,200 exits at 3 µs and then 600 exits at 3 µs. The reference totals are 53.6 ms and 51.8 ms; the difference is 1.8 ms, approximately 3.36% of the first total.
- Make a fail-closed admission decision when required support, permissions or resource capacity is unknown.

**Conceptual completion requirement:** all four diagrams assign the relevant layers correctly, the hardware-assistance explanation is accurate, and the compatibility decision and arithmetic are correct. Safety-critical misconceptions must be corrected. Use a changed case to verify correction before recording mastery. The assessment is not evidence of practical hypervisor administration or measured performance.

### 15.1 Key takeaways

A hypervisor controls guest execution and cooperates with other platform components to present virtual hardware. Classical Type 1 and Type 2 describe different architectural placements, but modern implementations can combine several mechanisms. Hardware-assisted virtualization enables eligible guest instructions to execute under processor-enforced constraints while selected events transfer control for handling. Guest privilege remains bounded, and acceleration does not guarantee zero overhead. Hyper-V uses root and child partitions; KVM and QEMU divide kernel-level virtualization and userspace machine-model responsibilities. Always establish compatibility and authorization independently of architectural classification.

### 15.2 Next lesson

`03-virtual-cpus-memory-disks-and-network-adapters.md`

The next lesson expands the resource paths introduced here: vCPU scheduling, guest memory, virtual disks, virtual NICs, backing resources, capacity and contention. Finish the independent exercises and document unresolved gaps in `learning-notes.md` before moving forward.
