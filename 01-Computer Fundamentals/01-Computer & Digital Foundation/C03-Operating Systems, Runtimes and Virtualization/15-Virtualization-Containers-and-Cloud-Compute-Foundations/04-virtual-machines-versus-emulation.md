# 04 — Virtual Machines versus Emulation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`  
**Previous lesson:** `03-virtual-cpus-memory-disks-and-network-adapters.md`

## 1. Introduction

Imagine that you have an Arm64 laptop and a virtual disk containing an operating system compiled for x86-64 processors. Both computers are 64-bit, and the laptop has sufficient memory. Can you simply create a virtual machine and boot that disk at native CPU speed?

Not necessarily. The guest operating system contains machine instructions intended for a different instruction set. Ordinary hardware-assisted virtualization does not translate these instructions into the host instruction set. A suitable full-system emulator may instead reproduce the target machine in software, including its CPU behavior. Alternatively, an Arm64 version of the operating system may allow a supported hardware-accelerated VM on that laptop.

This lesson explains why these options differ, what actually executes on a processor, and how an engineer chooses a compatible execution environment. It also explains why a virtual machine may contain emulated devices even when the guest CPU is hardware-accelerated.

**Central principle:** A VM describes a virtual computer environment; emulation describes a mechanism for reproducing the behavior of a target system or component. The terms are related, not mutually exclusive.

## 2. Prerequisites and learning objectives

### 2.1 Recall before beginning

| Prior knowledge | Recall question |
|---|---|
| Module 04 — CPU Organization and Instruction Execution | What does an instruction set specify? |
| Module 12 — Programs, Languages and Runtime Foundations | How does an executable differ from source code? What is an interpreter? |
| Lesson 01 — Physical hosts, guests and virtual hardware | Where does a guest kernel execute, and which hardware resources are shared? |
| Lesson 02 — Hypervisors and hardware assistance | What happens when an event requires the hypervisor to regain control? |
| Lesson 03 — Virtual resources | How does a guest-visible disk relate to physical storage? |

If these questions are difficult, revisit the relevant lesson before continuing. You do not need to know assembly programming, install a hypervisor, or write an emulator.

### 2.2 Learning objectives

By the end of the lesson, you should be able to:

- Define an instruction set architecture (ISA), distinguish it from microarchitecture, and identify x86-64 and Arm64 as different architecture families.
- Explain why an identical word size does not establish binary compatibility.
- Trace native execution, compatible hardware-assisted guest execution, and software-based CPU translation.
- Explain full-system emulation and distinguish it from user-mode binary translation and language-level virtual machines.
- Describe QEMU's machine model, Tiny Code Generator (TCG) and use of supported hardware accelerators such as KVM.
- Explain why emulated devices and virtualization-aware devices may exist inside hardware-accelerated VMs.
- Interpret synthetic platform metadata and select or reject a candidate execution environment based on explicit requirements.
- Explain performance trade-offs without treating illustrative timing values as measured benchmarks.

Study in order: understand the CPU compatibility boundary, draw the execution paths, compare alternatives, complete the paper-based activity, then solve the independent exercises and assessment.

## 3. Why processor architecture matters

### 3.1 The instruction set architecture

An **instruction set architecture** is the programmer-visible contract of a processor. It describes, among other things, machine instructions and their effects, registers, supported data operations, addressing rules, and architectural execution state. Operating systems also depend on privileged operations, exceptions and memory-management facilities provided by an architecture.

A machine instruction is represented by bits. A processor decodes the bits according to the rules of its own instruction set. The same sequence of bytes does not have to mean the same operation on another architecture. It might represent a different instruction, part of another instruction, or an invalid instruction.

A simplified mental model is:

```text
Source program
      |
      v
Compiler and target-specific build tools
      |
      v
Machine instructions + executable metadata
      |
      v
Compatible operating system loader and runtime
      |
      v
Processor that implements the required instruction set
```

The CPU does not interpret a high-level language simply because the file was written in that language. A compiler can produce native machine instructions; an interpreter or virtual machine may instead execute another representation of the program. The interpreter itself still needs a compatible execution environment.

### 3.2 ISA versus microarchitecture

| Term | Meaning | Example |
|---|---|---|
| ISA | The architectural rules software expects | x86-64, A64 instruction set used in AArch64 execution state |
| Microarchitecture | A processor design implementing architectural rules | Different processor generations implementing compatible instruction sets |
| CPU feature or extension | Additional architectural capability | AVX2 on supporting x86 processors; optional vector capabilities on Arm |
| Platform | A broader execution environment | CPU architecture, OS, firmware, devices, runtime and software dependencies |

Two processors can implement the same ISA using different pipelines, caches, execution units and performance optimizations. They may also expose different optional features. Therefore, matching the ISA family is an important starting point, not a guarantee that every binary will work.

A binary that requires a particular optional instruction extension may fail on a CPU that lacks it. It may also fail inside a VM if the virtual CPU does not expose the required feature, even when the physical processor supports it.

### 3.3 x86-64 and Arm64

You will encounter several naming conventions:

| Common label | Context |
|---|---|
| `x86-64`, `x86_64`, `amd64`, `x64` | Common names for the 64-bit x86 architecture in different tools and ecosystems |
| `Arm64`, `arm64`, `aarch64` | Common software/platform labels associated with 64-bit Arm execution |
| `linux/amd64` | Linux software artifact intended for the AMD64/x86-64 architecture |
| `linux/arm64` | Linux software artifact intended for Arm64 |

The labels are not CPU model names. For example, `amd64` does not mean the software only works on AMD-branded CPUs. Likewise, `arm64` does not identify a specific Arm processor design.

Both x86-64 and Arm64 support 64-bit computing, but they use distinct instruction encodings, architectural registers and rules. A shared word size does not provide a shared instruction set.

Consider a fictional program with the mathematical task `7 + 5`. Both architectures can perform the addition and produce 12. A compiler emits instructions appropriate for the selected target. The result may be identical even though the instruction sequence is different.

```text
                     Same source-level task
                         7 + 5 = 12
                       /             \
            x86-64 target           Arm64 target
                   |                     |
             x86-64 binary           Arm64 binary
                   |                     |
          compatible x86 CPU      compatible Arm CPU
```

This diagram assumes that the operating system, runtime and other dependencies are also compatible.

### 3.4 ISA is not the only compatibility boundary

An application binary interface (ABI) specifies conventions that compiled software uses to interact with other software, including function calls, data layout and platform interfaces. Executable format, operating system facilities, dynamic libraries and runtime versions also matter.

For example, an x86-64 Windows application and an x86-64 Linux application may target the same ISA but use different executable formats, system interfaces and libraries. Matching the CPU is not enough to run one directly on the other's ordinary native execution environment.

An engineer should check the following layers separately:

| Layer | Question |
|---|---|
| CPU ISA and features | Can the intended CPU execution mechanism provide the required instructions? |
| Machine model and firmware | For an OS image, can the machine boot it with the expected architecture and devices? |
| OS and kernel interface | Does the required operating system or system-call environment exist? |
| Executable format and ABI | Can the appropriate loader and libraries interpret the binary? |
| Dependencies | Are the required libraries, drivers and runtime versions present? |
| Resources and authorization | Is there enough capacity, and is the environment approved? |

This separation is particularly useful when working with Python packages containing compiled native extensions. A Python source file may be portable while its binary dependencies are not.

## 4. Native execution and hardware-assisted virtualization

### 4.1 Native execution

In ordinary native execution, compatible machine instructions execute on the physical processor under the operating system's control. The OS schedules threads, manages address spaces and mediates access to devices. Native execution does not mean an application bypasses the kernel or receives unrestricted hardware access.

```text
Application compiled for host ISA
          |
          v
Host process / host OS services
          |
          v
Physical CPU, memory and devices
```

### 4.2 Compatible hardware-assisted virtual machine

A hardware-assisted VM exposes virtual processors, memory and devices to a guest OS. When the guest's instructions and CPU mode are supported by the physical architecture and virtualization mechanism, suitable guest machine instructions can execute directly on the physical processor in a controlled guest context.

The hypervisor configures the execution state, memory mappings and event-handling rules. Certain operations or events transfer control to the virtualization layer. After appropriate handling, guest execution can resume. The guest runs its own kernel; its application does not become an ordinary host application simply because both use the same ISA.

```text
Guest application
        |
Guest operating system and kernel
        |
Guest vCPU (compatible ISA)
        |
Hardware virtualization + hypervisor controls
        |
Physical CPU executes suitable guest instructions
```

Memory translation, scheduling and I/O mediation remain necessary. Hardware assistance does not eliminate virtualization overhead, guarantee exclusive processor ownership or establish absolute security.

### 4.3 What hardware assistance does not do

Ordinary hardware-assisted virtualization is designed to provide controlled execution of a compatible instruction set. It is not a general-purpose translator from one unrelated ISA to another.

For example, an Arm64 processor cannot execute an arbitrary x86-64 guest kernel merely because hardware virtualization is supported. An appropriate software translation or emulation mechanism is needed if that foreign instruction set must be reproduced. The alternative is to use a compatible Arm64 OS build or a suitable x86-64 execution host.

Do not confuse the following questions:

- Does the physical processor support virtualization?
- Does the operating system or hypervisor expose that capability?
- Does the guest use a compatible architecture and supported CPU features?
- Does the guest OS support the selected virtual machine platform?

All of these can independently affect eligibility. Nested environments, OS permissions and administrative policy can add constraints.

## 5. Emulation: reproducing a target machine

### 5.1 Definition and intuition

**Emulation** is the reproduction of the externally relevant behavior of a target system or component by another implementation. A system emulator provides a modeled computer on which software written for that target can potentially run.

Think of a translator who receives instructions written in a language understood by the target machine and produces equivalent actions for the actual machine. This is only an analogy: a CPU emulator must preserve technical behavior, such as register values, flags, memory access, exceptions and the effects of control flow, not simply translate words.

Emulation does not necessarily require a different ISA. Software CPU emulation can also be used on a host with a compatible ISA, for example when acceleration is unavailable or when a particular modeled environment is needed.

### 5.2 Full-system emulation

A full-system emulator models enough of an entire target computer to boot and run a compatible guest operating system. The modeled machine may include:

| Component | Responsibility |
|---|---|
| Target CPU model | Implements the guest instruction semantics and architectural state |
| Guest memory model | Represents guest-accessible RAM and address mappings |
| Interrupt and timer models | Reproduce the events expected by the guest |
| Storage controllers | Present guest-visible devices backed by appropriate host storage |
| Network adapters | Present guest-visible communication devices, when configured |
| Firmware / boot environment | Supplies the necessary starting environment for compatible guest software |

Not every emulator supports every CPU model, board, device, operating system or hardware feature. Compatibility must be checked for the actual target machine model and the installed emulator version.

```text
Example: x86-64 full-system emulation on an Arm64 host

+-------------------------------------------------------+
| x86-64 guest application                              |
| x86-64 guest OS and kernel                            |
| Modeled x86-64 CPU, memory, disk and network devices   |
+---------------------------+---------------------------+
                            |
               System emulator / CPU translation
                            |
                 Arm64 host executable code
                            |
                     Host OS and hardware
```

The x86-64 guest sees its target architecture. The actual physical processor executes Arm64 instructions belonging to the emulator or code generated by it. The guest's x86-64 machine instructions are reproduced through the emulation mechanism, rather than being directly decoded as x86-64 instructions by the Arm64 processor.

### 5.3 Interpretation versus dynamic binary translation

A CPU emulator can implement instructions in different ways. Two important conceptual approaches are:

**Interpretation:** decode a guest instruction, perform its modeled effect, update guest state and repeat. The interpreter is a native host program. It may incur repeated decoding and dispatch costs.

**Dynamic binary translation:** translate blocks of guest machine instructions into executable host instructions at run time. The translated code can be reused when execution reaches a suitable previously translated block. The translator must still preserve guest semantics.

```text
Guest instruction bytes
         |
         v
Decode using guest ISA rules
         |
         v
Represent the operations and guest state effects
         |
         v
Generate compatible host machine code
         |
         v
Execute on host processor
         |
         v
Update modeled guest state / continue execution
```

The diagram illustrates a translation path, not the exact number of passes or operations for every emulator. An implementation may also use native helper functions and specialized paths for complex instructions or device behavior.

### 5.4 A small semantic translation example

Suppose a teaching model has a guest register `G1` containing 7 and another register `G2` containing 5. Its fictional instruction means:

```text
G1 <- G1 + G2
```

The emulator must make the guest-visible result 12. If the target instruction also updates status flags, the correct flag effects must be reproduced. It may use one or multiple host operations, including helper routines. The guest registers need not correspond permanently to particular physical host registers.

This is pseudocode, not real x86 or Arm assembly. Do not assume each guest instruction corresponds to exactly one host instruction. Overflow, memory access, exceptions, atomic operations and ordering rules can complicate translation substantially.

### 5.5 Translation blocks and reuse

A dynamic translator can group guest instructions into a translation block. It generates host code for that block and may retain it for later use. If a block executes repeatedly with suitable architectural state, reusing the translation can reduce repeated translation work.

If the code changes or relevant execution state no longer matches the assumptions, reusing a cached translation without adjustment could produce wrong behavior. The emulator needs appropriate invalidation and state-handling mechanisms.

For this foundational lesson, understand the relationship between guest code, translation, host code and guest state. You are not expected to implement a compiler, emulator or translation cache.

## 6. QEMU and KVM: how the mechanisms fit together

### 6.1 QEMU is more than a single CPU execution mechanism

QEMU can provide models of computers and devices for different target architectures. Its system execution configuration can use software CPU translation or a compatible accelerator. The available choices depend on the target, host operating system, CPU capabilities, build and configuration.

**TCG (Tiny Code Generator)** is QEMU's dynamic translation backend. It can reproduce supported target CPU behavior through generated host code. TCG is relevant for foreign-ISA execution and can also be used for compatible-ISA software execution where appropriate.

**KVM (Kernel-based Virtual Machine)** provides Linux kernel interfaces for virtualization. Userspace software such as QEMU can use these interfaces to create a VM, set up virtual CPUs and memory, request vCPU execution and handle events that require userspace involvement.

KVM is not itself a general-purpose cross-ISA binary translator. Its supported hardware-assisted paths require compatible execution capabilities.

### 6.2 Compare two example configurations

```text
A. QEMU + KVM (compatible guest and host ISA)

 Guest OS + applications
          |
 QEMU machine and device models
          |                     \
          |                      Device I/O handling
          v
 Linux KVM + hardware assistance
          |
 Physical CPU executes eligible guest code

B. QEMU + TCG (software CPU emulation)

 Guest OS + applications
          |
 QEMU machine and device models
          |                     \
          |                      Device I/O handling
          v
 TCG translates target instructions into host code
          |
 Physical CPU executes generated host code
```

These are simplified responsibility diagrams. In configuration A, a vCPU may run through the KVM path without going through QEMU userspace for each instruction. Some events are handled in the kernel, while others require the userspace virtual-machine monitor. The device path may use additional kernel or userspace components. In configuration B, the host CPU also executes native parts of QEMU such as helpers and device models.

| Question | QEMU + supported KVM | QEMU + TCG |
|---|---|---|
| Guest CPU execution | Hardware-assisted where eligible | Software reproduction of target CPU behavior |
| Cross-ISA full-system execution | Not provided by ordinary KVM acceleration | Possible for supported target and host combinations |
| Guest kernel | Separate guest kernel | Separate guest kernel in system mode |
| Machine and devices | Modeled or provided through supported virtualization mechanisms | Modeled through supported emulator mechanisms |
| Performance | Often favorable for compatible CPU-intensive workloads | Translation may add substantial cost; actual impact varies |
| Compatibility gate | Hardware, KVM availability, supported guest CPU and machine | Supported target CPU, machine model, guest OS and host resources |

The QEMU name alone does not prove that TCG is being used. A virtual machine window alone does not prove hardware acceleration. Identify the actual configured and active execution backend when interpreting evidence.

### 6.3 Device emulation can coexist with hardware acceleration

Suppose an accelerated x86-64 guest uses a virtual disk controller that behaves like a supported physical controller model. The guest's existing driver sends requests to that virtual controller. A device model processes the requests and arranges host-side storage operations.

```text
CPU execution path:
  Guest instructions -> hardware-assisted vCPU -> physical CPU

Storage request path (one illustrative implementation):
  Guest driver -> modeled disk controller -> host-side I/O -> physical storage
```

The guest CPU path can be accelerated while the disk controller is emulated. CPU emulation and device emulation are separate decisions.

A virtualization-aware device, such as a supported Virtio device, instead provides an interface designed for virtual environments. It can avoid some costs of imitating legacy hardware, but it needs compatible guest drivers and a suitable backend. Neither device approach guarantees a particular performance improvement for all workloads.

You do not need to configure devices, drivers, passthrough or accelerator flags at this stage.

## 7. System emulation, user-mode emulation and language virtual machines

The term virtual machine is used at several abstraction levels. Always identify what is being reproduced and which kernel provides services.

### 7.1 Full-system versus user-mode emulation

A full-system emulator models a computer sufficiently to run a guest OS. That guest kernel handles its applications' system calls. In contrast, a user-mode emulator can run a supported foreign-architecture application using a compatible host OS environment without booting a separate guest kernel. It translates the program's instructions and mediates its interactions with the host kernel, including supported system calls.

```text
Full-system emulation              User-mode emulation
---------------------              -------------------
Foreign application                Foreign application
Foreign guest kernel               User-mode translator
Modeled target machine             Host kernel interface
System emulator                    Host OS and CPU
Host OS and CPU
```

User-mode translation does not automatically provide a foreign OS kernel, arbitrary device drivers or every expected system interface. For example, translating a Linux application from one ISA to another does not by itself provide Windows application compatibility. A compatible OS environment, loader, libraries and supported system calls still matter.

Apple's Rosetta is a product-specific example of application-level translation of supported Intel code on Apple silicon. It should not be treated as a general-purpose x86 PC emulator. Some configurations can combine application translation with an Arm64 Linux VM. That combination illustrates that multiple execution mechanisms can coexist: a hardware-assisted Arm64 guest kernel and translated x86-64 application code inside the guest. Feature support is version- and platform-dependent; no particular translation capability is assumed on your computer.

### 7.2 Language-level virtual machines and interpreters

A language virtual machine provides an execution model for programs expressed in a language-specific intermediate representation. It does not necessarily present a virtual CPU capable of booting an independent OS.

Consider CPython as an example. The implementation compiles Python source into its own bytecode and executes that code through its runtime. CPython bytecode is not an x86-64 or Arm64 hardware instruction set. The CPython executable and its native extensions must themselves be compatible with the environment in which they run. Bytecode details may vary by Python implementation and version.

```text
Python source
     |
CPython compilation to bytecode
     |
CPython execution machinery and runtime
     |
Operating system services
     |
Physical CPU (or the execution mechanism of its VM)
```

The Python runtime can itself be installed in a native OS, a hardware-assisted VM or an emulated machine. These layers answer different questions: how Python executes a program and how the surrounding machine executes native instructions.

### 7.3 Comparison of execution models

| Execution model | What executes or is reproduced? | Separate guest kernel? | Typical purpose |
|---|---|---|---|
| Native process | Compatible application machine code | No additional guest kernel | Ordinary application execution |
| Hardware-assisted full VM | Compatible guest CPU context and virtual machine resources | Yes | OS isolation and controlled virtual environments |
| Full-system emulation | Target CPU semantics and machine behavior | Yes, when booting a guest OS | Foreign-ISA OS or modeled hardware testing |
| User-mode emulation | Supported application instruction and OS-interface behavior | No additional guest kernel required by the translator | Application-level cross-ISA compatibility |
| Language runtime | Language program representation and runtime behavior | No additional guest kernel required by the language runtime | Language execution and portability |

The kernel column describes the additional kernel required by each mechanism, not whether the entire system is running inside another VM.

## 8. Compatibility investigation without executing unfamiliar software

### 8.1 Identify the environment, not just the device name

Use the following preflight sequence whenever you must choose a way to execute an artifact:

1. Identify the current execution environment and its ISA. A terminal may be inside a VM, container, WSL environment or translated process.
2. Identify the artifact's intended ISA and OS. For a full OS image, identify its machine model and boot requirements too.
3. Determine whether the task needs an entire guest OS or only an application.
4. Check the available execution mechanism and its support for the exact target architecture and required CPU features.
5. Check executable format, runtime, libraries, firmware and devices where applicable.
6. Check host memory, storage, CPU capacity, data rights and permission. A technically plausible option is not automatically authorized.
7. Record the candidate, rejected alternatives, unknowns and the evidence needed before execution.

### 8.2 Optional read-only environment observations

The core route is offline using supplied synthetic metadata. You may read aggregate information from an existing approved environment only if it is already available, the operation is permitted and you understand which environment you are inspecting.

| Existing environment | Example read-only observation | What it can tell you | What it cannot establish by itself |
|---|---|---|---|
| Linux shell | `uname -m` | Architecture name reported by the current execution environment | Physical CPU ownership, all supported ISA features or active VM backend |
| macOS shell | `uname -m` | Architecture reported in that shell's environment | Whether every process runs natively or every foreign binary is supported |
| Windows | Settings > System > About; inspect System type | Reported OS/processor architecture information | Full guest compatibility or whether a particular hypervisor is available |
| Existing approved Linux lab | An instructor-supplied sanitized `file` result for a known executable | Reported file format and architecture | Trusted provenance or successful execution |

Do not run an executable to discover its architecture. Do not inspect unrelated files or start a VM, container, WSL distribution or emulator solely for this lesson. If the tools are unavailable or the environment is unclear, use the paper fixtures. Do not change BIOS/UEFI settings, install translation handlers, enable virtualization features or access a remote machine.

### 8.3 Interpret image platform metadata

An image intended for a platform often carries an architecture label. For example, an OCI image index can describe several platform-specific image manifests. An environment can select a suitable variant when the software and platform support it.

The following deliberately incomplete JSON is an illustrative platform metadata excerpt, not a valid complete OCI image index, registry response or real image:

```json
{
  "manifests": [
    {"platform": {"os": "linux", "architecture": "amd64"}},
    {"platform": {"os": "linux", "architecture": "arm64"}}
  ]
}
```

Interpretation:

- For an approved Arm64 Linux execution environment, the `linux/arm64` variant is an initial native compatibility candidate.
- For an approved x86-64 Linux execution environment, the `linux/amd64` variant is an initial native compatibility candidate.
- If an Arm64 Linux environment has access only to an AMD64 image, a supported translation mechanism might allow some workloads to run, but metadata alone does not establish that such a mechanism exists.
- A Linux label does not mean the image contains a full bootable Linux machine. An application container image and a bootable VM disk serve different purposes. Lesson 05 and Lesson 07 explore those boundaries.
- A matching platform label neither proves trusted provenance nor verifies the architecture of every executable or library in the image. Artifacts can be mislabeled or incomplete.

Do not pull, build or run an image for this lesson. Interpret the supplied excerpt on paper and defer actual image engineering to its appropriate module.

## 9. Engineering trade-offs and worked performance calculations

### 9.1 When to choose each mechanism

| Requirement | Candidate | Reason / caveat |
|---|---|---|
| Run an ordinary supported application on the existing OS | Native execution | Avoid unnecessary machine or translation layers; verify dependencies |
| Test a separate compatible OS kernel | Hardware-assisted VM | Provides a guest machine boundary; verify virtual hardware and acceleration |
| Boot an OS designed for a different supported ISA | Full-system emulator or compatible physical/remote host | Ordinary same-ISA hardware assistance cannot provide the required translation |
| Run only a foreign-ISA user-space application | Supported user-mode translation or a native build | A separate guest OS may be unnecessary; check ABI and system-call support |
| Test behavior of a modeled embedded device | Appropriate system emulator | Verify that the required device behavior is modeled sufficiently |
| Run a portable Python script | Compatible Python runtime | A full VM is not required solely to interpret Python code |

For a new AI workload, a supported native build or compatible accelerated environment is generally the first candidate for performance-sensitive execution. Emulation is valuable for functional testing or compatibility when equivalent hardware is unavailable. Neither route is automatically preferable without considering the workload, security, accuracy and available resources.

### 9.2 Why emulation may cost more CPU time

Dynamic translation performs additional work such as decoding guest instructions, generating host code, managing translated blocks and preserving architectural behavior. Device modeling and system-call handling can add other costs. Reuse of translated blocks can reduce some repeated work. Hardware-assisted virtualization also has costs from scheduling, memory translation, event handling and I/O.

The magnitude of overhead is workload-specific. A task that mostly waits on storage may respond differently from a compute-intensive task. A target instruction may need multiple host operations, and an optional feature may be unavailable or costly to reproduce. Do not infer a universal slowdown factor or assume an accelerated VM is always faster in an unmatched test.

### 9.3 Worked example: elapsed-time ratio

**Synthetic values only; not benchmark results.** Imagine identical logical work produces the same verified output under two candidate environments. For arithmetic practice, suppose the elapsed times are:

| Environment | Illustrative elapsed time |
|---|---:|
| Compatible accelerated VM | 20 seconds |
| Full-system emulator | 50 seconds |

Define the elapsed-time ratio as:

```text
Elapsed-time ratio = emulator elapsed time / accelerated VM elapsed time
                   = 50 s / 20 s
                   = 2.5
```

In this fictional example, the emulator takes 2.5 times as long. The time increase relative to the accelerated VM is:

```text
Time increase (%) = (50 - 20) / 20 x 100
                  = 150%
```

For exactly one completed equivalent job, throughput is the reciprocal of elapsed time in this simplified sequential case:

```text
Accelerated VM throughput = 1 / 20 = 0.05 jobs/s
Emulator throughput       = 1 / 50 = 0.02 jobs/s
Throughput reduction      = (0.05 - 0.02) / 0.05 x 100
                          = 60%
```

A 150% increase in elapsed time is not a 150% reduction in throughput. Always identify which quantity and reference denominator you are using. Real throughput under concurrent workloads may not be the reciprocal of individual latency.

### 9.4 Worked example: translation reuse intuition

Consider a deliberately simplified fictional translation block, executed 100 times. Assume its first translation costs 0.4 ms, each execution costs 0.1 ms, and the same generated block can safely be reused for all iterations.

```text
Translate once and reuse = 0.4 + 100 x 0.1 = 10.4 ms
Translate each time      = 100 x (0.4 + 0.1) = 50 ms
Difference               = 50 - 10.4 = 39.6 ms
```

This toy model isolates the idea of amortizing a translation cost. It ignores lookup, invalidation, compilation variability, interrupts, guest memory access, operating system scheduling and other real implementation details. It is not a model of total QEMU execution time and does not predict native execution speed.

### 9.5 Fair comparison and practical safety

If performance evaluation becomes necessary in a later authorized module, establish equivalent work, correct outputs, dataset size, software versions, guest CPU features, resource limits, storage and network settings, warm-up conditions and repeated measurements. Record the host and target architecture and backend. If environments differ materially, describe the result as a comparison of complete configurations rather than attributing the entire difference to emulation.

Do not run stress tests or acquire paid capacity for this lesson. Synthetic arithmetic is sufficient to understand the concepts. Functional success in an emulator is evidence about that modeled environment; it does not establish production performance, hardware fidelity or full compatibility with a real deployment target.

## 10. Industry applications and common mistakes

### 10.1 Applications in AI and software engineering

| Engineering scenario | Appropriate reasoning |
|---|---|
| CI testing of software for two processor architectures | Use matching native runners where practical; emulated tests can supplement them, with limitations documented. |
| Python package installation on Arm64 | Check the package's native extensions, wheel compatibility, interpreter version and OS ABI; do not assume source-language portability guarantees installation. |
| Data pipeline built on an x86 workstation but deployed on Arm servers | Verify the runtime and all compiled dependencies for the target, not just the Python scripts. |
| Legacy operating system or embedded research | Evaluate a supported machine model and boot requirements; emulation may preserve otherwise inaccessible functionality. |
| Model serving on a GPU | Confirm accelerator availability, drivers, runtime libraries and architecture. CPU emulation does not automatically supply a compatible physical GPU or GPU execution environment. |
| Comparing inference latency | Keep architecture and backend visible in the evidence; do not use emulated results as native hardware benchmarks. |

### 10.2 Misconception correction

| Misconception | Correction |
|---|---|
| All 64-bit processors execute the same binaries. | Word size and ISA are different properties. |
| Hardware virtualization support translates arbitrary machine code. | Ordinary acceleration controls compatible guest execution; foreign ISA translation is a distinct mechanism. |
| Every VM is a software CPU emulator. | A VM can use hardware acceleration, software emulation or a supported combination of mechanisms. |
| Emulation only occurs when host and guest ISAs differ. | Compatible-ISA software emulation and device emulation are also possible. |
| QEMU is always slow because it always emulates the CPU. | Its CPU backend and workload determine the relevant execution mechanism and cost. |
| An emulated disk implies an emulated CPU. | Device and CPU execution paths can differ. |
| A Python interpreter is equivalent to a full system VM. | It provides a language runtime, not necessarily a virtual machine that boots an OS. |
| An emulator makes unknown programs safe. | Compatibility and isolation are not authorization or security guarantees. |
| An architecture match proves an application will work. | ABI, OS, features, dependencies and other constraints still matter. |

### 10.3 Safe diagnostic reasoning

A symptom is a reported observation. A hypothesis is a possible explanation. A verified cause requires sufficient evidence. The examples below are fictional, not actual diagnostic results.

| Symptom | Possible hypotheses | Safe next evidence | Stop condition |
|---|---|---|---|
| VM fails to boot | Wrong ISA, firmware mismatch, unsupported machine, corrupt image | Approved image metadata, expected target architecture, supplied boot diagnostics | Unknown image provenance or request to modify firmware |
| Application reports an executable format error | Architecture mismatch, invalid format, unsupported binary | Known artifact metadata and intended OS/ISA | Unfamiliar executable or request to disable protections |
| Compatible guest shows poor speed | Software backend, CPU contention, storage bottleneck | Existing authorized backend information and comparable observations | No permission to inspect or stress the system |
| Translated application fails | Unsupported instruction, missing library, unsupported OS interface | Supplied error record and dependency requirements | Unknown binaries, secrets in logs, unsafe workarounds |
| AI package cannot access GPU | Device absent, incompatible driver/runtime or backend limitations | Approved capability record and dependency compatibility | Request for privileged device access or unapproved cloud spend |

Do not conclude that a slow VM is using TCG without evidence. Do not conclude that an executable format error is always an ISA mismatch. Preserve uncertainty when evidence is incomplete.

## 11. Guided practical activity — classify and compare execution environments

**Purpose:** Practice selecting a technically plausible mechanism and identifying conditions that must be verified before execution. This is a lesson-level offline activity, not the module's later guided lab or assessed project.

**Tools:** Paper or an existing private text editor, and a calculator. No emulator, VM, Python installation, image download, cloud account, network access, administrator privileges or configuration change is required. All cards and outputs below are synthetic.

### 11.1 Record the baseline

Assume a fictional Arm64 laptop has 16 GiB usable RAM and 80 GiB free storage. Protect 8 GiB RAM and 30 GiB disk for the host. An approved hypervisor is assumed to support a compatible Arm64 guest, but no foreign-ISA emulator or user-mode translator has been verified. No usable accelerator is assumed. Cloud spending authorization is zero.

Record these as supplied hypothetical assumptions, not observations of your machine.

### 11.2 Classify five workload cards

| Card | Workload requirements | Candidate and initial decision |
|---|---|---|
| A | Arm64 Linux OS test, separate guest kernel, 4 GiB RAM plus 1 GiB host overhead, 25 GiB maximum disk | Compatible accelerated VM is a candidate. Check firmware, image provenance, devices and remaining approval. |
| B | x86-64 Linux OS image, separate x86-64 guest kernel, same planned resource bounds as A | Appropriate full-system emulation is a candidate in principle. No emulator has been verified, so actual execution is blocked. Ordinary Arm64 hardware acceleration alone is insufficient. |
| C | Arm64 Linux user-space program with compatible dependencies; existing Arm64 Linux execution environment assumed | Native process within that environment is the simplest candidate; separate guest not inherently required. |
| D | x86-64 Linux user-space executable, no x86 kernel requirement | Supported user-mode translation or native Arm64 build might be viable. Actual translation capability and dependency support are unknown. Do not execute. |
| E | Portable Python source with no native external dependencies, existing compatible interpreter assumed | Language runtime is the relevant mechanism; no full-system emulator required solely for the source file. |

For A and B, draw the CPU path, guest kernel and one device path. Explain why both paths can provide a guest OS, but the CPU execution mechanism differs.

### 11.3 Check the capacity plan

For A, use the supplied planning amounts:

```text
RAM:  8 GiB host reserve + 4 GiB guest + 1 GiB overhead = 13 GiB
      13 GiB <= 16 GiB, leaving 3 GiB planned headroom.
Disk: 30 GiB host reserve + 25 GiB maximum allocation = 55 GiB
      55 GiB <= 80 GiB, leaving 25 GiB planned headroom.
```

The planning arithmetic passes under the assumptions. CPU contention, actual overhead, image compatibility and operational authorization remain separate checks.

For B, the same arithmetic passes only under its stipulated hypothetical bounds. An actual emulator may have different memory, CPU and storage requirements. Do not transfer the accelerated VM's resource assumptions to a real emulator without evidence. No actual emulated workload is admitted by this arithmetic.

### 11.4 Interpret the synthetic image metadata

Use the JSON excerpt in section 8.3. Circle the candidate native platform for an Arm64 Linux environment. Then cross out the Arm64 variant on a second paper copy and explain what evidence is needed before using the remaining AMD64 variant.

Expected reasoning: verify a trusted artifact, supported translation mechanism, compatible OS interface, native library dependencies and resources. If these cannot be established, reject or defer execution. A metadata label does not prove safety.

### 11.5 Produce the evidence record

In `learning-notes.md`, record:

```text
Lesson: 04 — Virtual Machines versus Emulation
Evidence class: Simulated / Calculated
Host and execution environment:
Target ISA, OS, and required kernel:
Candidate mechanism:
CPU execution path:
Device path:
Resource arithmetic:
Rejected alternative and reason:
Remaining compatibility or authorization checks:
What would invalidate the candidate:
Actual operations: paper calculations and diagrams only
```

If you separately made a permitted read-only observation, label it Observed and identify its limited scope. Do not record private paths, device identifiers, credentials or unrelated system data. No live resources should be created; no teardown of actual resources is needed for the paper route.

## 12. Independent practice

Solve without reading the answer guide. All inputs are fictional.

### Exercise 1 — CPU architecture and optional features

An x86-64 host supports hardware virtualization. An x86-64 guest is planned, and an application inside it requires AVX2. The virtual CPU feature list is unavailable. Can the application be declared compatible? Identify two further checks.

### Exercise 2 — CPU versus device paths

A supported QEMU/KVM guest uses hardware-assisted CPU execution and an emulated storage controller. Draw both paths and explain why the controller does not establish the CPU backend. Identify what evidence could establish the actual backend without running an additional VM.

### Exercise 3 — Environment selection

A team has an Arm64 workstation. It needs to (a) test an x86-64 guest kernel, (b) run an x86-64 Linux user-space utility that does not require a different kernel, and (c) execute a Python source file using a compatible interpreter. Classify the three mechanisms independently and state one additional requirement for each.

### Exercise 4 — Numerical reasoning

A synthetic accelerated VM completes an equivalent job in 30 seconds, while a synthetic emulator takes 75 seconds. Calculate the elapsed-time ratio, percentage increase in elapsed time, sequential single-job throughput of each environment, and percentage throughput reduction relative to the accelerated VM. Explain why this does not predict QEMU performance.

### Exercise 5 — Capacity and fail-closed decisions

A fictional host has 12 GiB usable RAM and 60 GiB free disk. It protects 6 GiB RAM and 25 GiB disk. A proposed full-system emulator requires 5 GiB guest RAM, 2 GiB planned overhead and 20 GiB maximum disk allocation. Calculate both capacity gates. A remote compatible machine is proposed as an alternative, but authorization is zero. State the decision without changing the supplied allocations.

### Independent practice — answer guide

| Exercise | Expected answer |
|---|---|
| 1 | ISA family match is not sufficient. Verify that the guest vCPU exposes AVX2 and that the guest OS, application ABI and dependencies are compatible. Acceleration eligibility must also be established. |
| 2 | CPU: guest instructions -> KVM/hardware-assisted context -> physical CPU. Device: guest driver -> controller model -> host storage. Existing authorized configuration and sanitized runtime/backend diagnostics can distinguish configured from active backend. Do not assume the configuration alone proves actual behavior. |
| 3 | (a) Supported full-system emulation or a compatible x86-64 host; verify target machine/firmware. (b) Supported user-mode translation or native build; verify OS interface and libraries. (c) Language runtime; verify interpreter version and dependency requirements. None of these is automatically authorized. |
| 4 | Ratio 75/30 = 2.5; time increase (75-30)/30 x 100 = 150%. Throughput 1/30 ≈ 0.03333 jobs/s and 1/75 ≈ 0.01333 jobs/s; reduction = 60%. Values are synthetic; actual configurations and workload characteristics determine measured results. |
| 5 | RAM 6+5+2=13 GiB >12 GiB: reject. Disk 25+20=45 GiB <=60 GiB: arithmetic pass, but does not override RAM failure. Remote alternative blocked by zero spend authorization. No admissible executable candidate under the supplied conditions. |

If you make a mistake, record the initial answer, explain the cause and repeat with changed inputs. Do not erase the failed attempt or claim mastery solely from reading the solution.

## 13. Knowledge assessment

Answer closed-book. Give both a conclusion and a reason. A proposed scoring method is two points per question: one for the correct conclusion and one for the correct explanation. This assessment supports the lesson and does not replace the module-level practice questions or project acceptance criteria.

| No. | Question |
|---:|---|
| 1 | Define ISA and distinguish it from microarchitecture. |
| 2 | Why does a 64-bit Arm CPU not automatically run x86-64 binaries? |
| 3 | Does an ISA match guarantee that a native binary will run? |
| 4 | How does a compatible hardware-assisted guest execute suitable instructions? |
| 5 | Why might the hypervisor regain control during guest execution? |
| 6 | Define full-system emulation and identify three modeled components. |
| 7 | Can a compatible-ISA guest be software-emulated? Explain. |
| 8 | Distinguish interpretation from dynamic binary translation. |
| 9 | Why is a guest instruction not necessarily equivalent to one host instruction? |
| 10 | What is a translation block, and why can it be reused only under appropriate conditions? |
| 11 | What is QEMU TCG? |
| 12 | What is KVM's role when QEMU uses it? |
| 13 | Can an accelerated VM use an emulated storage controller? Explain both paths. |
| 14 | Distinguish full-system and user-mode emulation using their kernel boundaries. |
| 15 | Is CPython's bytecode execution equivalent to booting a guest OS? |
| 16 | Which platform metadata variant is a native candidate on Arm64 Linux, `linux/amd64` or `linux/arm64`? What remains unverified? |
| 17 | An unknown image has the correct architecture label. Is that sufficient permission to execute it? |
| 18 | A synthetic job takes 10 seconds in A and 25 seconds in B. Calculate the elapsed-time ratio and percentage time increase relative to A. |
| 19 | A compatible guest runs slowly. Is this enough to diagnose software CPU emulation? |
| 20 | An x86-64 guest OS must run on an Arm64 host, but the only available mechanism is ordinary Arm64 hardware assistance. What decision should you make? |

### Answer guide

| No. | Expected answer |
|---:|---|
| 1 | ISA defines architectural software-visible behavior; microarchitecture implements that behavior in a processor design. |
| 2 | They use distinct instruction sets and encodings, despite comparable word size. Translation or a compatible target build/environment is necessary. |
| 3 | No. CPU features, ABI, OS, loader, libraries and runtime compatibility still matter. |
| 4 | The hypervisor sets controlled guest state and supported hardware executes eligible guest instructions directly. |
| 5 | Events or operations configured for interception, interrupts or other virtualization handling may require control to return. Not every instruction causes an exit. |
| 6 | Models a target computer capable of booting compatible guest software; examples include CPU, memory and storage controllers. |
| 7 | Yes. Software emulation is not restricted to foreign-ISA systems. |
| 8 | Interpretation performs modeled instruction effects through a dispatch loop; dynamic translation generates host code from guest instructions at run time. |
| 9 | Guest semantics, registers, flags and exceptions may require several host operations or helpers. |
| 10 | A unit of guest code translated for particular assumptions; reuse can avoid repeated translation but must respect code and relevant state changes. |
| 11 | QEMU's software dynamic translation backend for supported targets. |
| 12 | Linux kernel virtualization interfaces through which QEMU can configure and run compatible guest CPU contexts using supported hardware capabilities. |
| 13 | Yes. CPU path is hardware-assisted; the device model separately mediates guest I/O. |
| 14 | Full-system mode includes the guest OS/kernel; user-mode emulation uses the compatible existing OS interface and does not itself boot a guest kernel. |
| 15 | No. CPython executes its language representation through a runtime; it does not thereby model a whole computer. |
| 16 | `linux/arm64` is an initial candidate. Verify artifact trust, executable ABI, dependencies, features and actual execution environment. |
| 17 | No. Architecture metadata does not establish provenance, security, resources or authorization. Do not execute unfamiliar code. |
| 18 | 25/10 = 2.5; (25-10)/10 x 100 = 150% increase. These are illustrative values only. |
| 19 | No. Verify actual backend and evaluate alternative hypotheses such as resource contention or I/O bottlenecks. |
| 20 | Reject ordinary acceleration as insufficient. Consider a supported full-system emulator, a compatible OS build if the exact ISA is not required, or a separately authorized compatible machine. If none is verified and authorized, defer. |

Proposed practice pass: 34/40 or above, with questions 2, 13, 14, 17 and 20 correct. These are critical distinctions and safety decisions. Retest mistakes using different scenarios. This is a lesson-level recommendation, not a replacement for any authoritative curriculum gate.

## 14. Mastery verification and transition

Before considering this lesson conceptually mastered, check that you can do the following independently:

- [ ] Define ISA, distinguish architecture from processor implementation, and explain why 64-bit word size is insufficient for compatibility.
- [ ] Draw native, compatible accelerated VM and foreign-ISA full-system emulation paths without confusing the guest and physical CPU.
- [ ] Explain interpretation, dynamic translation and translation-block reuse in your own words.
- [ ] Describe KVM and TCG as different execution mechanisms available in appropriate QEMU configurations.
- [ ] Draw a hardware-assisted CPU path alongside an emulated device path.
- [ ] Classify the same-ISA accelerated guest, foreign-ISA full machine and Python interpreter cases, and identify a remaining compatibility condition for each.
- [ ] Distinguish application-level translation from booting a foreign guest OS.
- [ ] Interpret the synthetic platform metadata and deny execution if required support or trust is unknown.
- [ ] Complete the guided activity and all independent exercises with correct reasoning and units.
- [ ] Explain the limitations of the illustrative performance calculations and avoid claims of measured speed or verified operational capability.

Record your unresolved questions and corrected misconceptions in `learning-notes.md`. If you cannot explain a mechanism, redraw its architecture and attempt a different compatibility scenario before advancing. No optional live inspection is required to demonstrate the intended conceptual learning outcomes. Any unobserved operational capability remains unverified.

**Key takeaway:** The guest's architectural requirements determine whether ordinary hardware-assisted execution is possible or translation is needed. A virtual computer can mix CPU and device mechanisms, while user-mode translators and language runtimes solve narrower execution problems. Check compatibility, resources, provenance and authorization independently.

**Next lesson:** `05-containers-versus-virtual-machines.md` introduces the shared-kernel execution model of ordinary containers and compares it with full virtual machines. Carry forward the distinction between an application execution environment and a separately booted guest kernel.
