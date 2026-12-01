# 02 — Windows, Linux, macOS, and Unix-like Systems

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `02-windows-linux-macos-and-unix-like-systems.md`  
**Lesson:** L02 — Operating system families and platform compatibility  
**Version:** 1.0 — reviewed instructional-design baseline  
**Module outcome:** O01 (contributes to mastery with L01–04)

## 1. Introduction: the same task does not mean the same platform

Imagine that you have three computers. One runs Windows, one runs an Ubuntu Linux distribution and one runs macOS. On each you can edit a text file, open a browser and run an application. Each system manages CPU time, memory, storage, device access and protection. Yet a program built for one computer may not run on another. The menus, utilities and software packages also differ.

Why? A program depends on more than the physical processor. It may depend on a particular executable format, rules for exchanging data between binary components, operating system interfaces, libraries and runtime environment. The OS makes these dependencies manageable within its own platform, but it does not make all platforms interchangeable.

In Lesson 01, you studied the OS as a resource manager, abstraction provider and protection mechanism. Here you will learn how these shared responsibilities appear in different OS families. This knowledge helps you choose suitable software, understand technical documentation, select the correct process-inspection utility and avoid making unsupported assumptions when moving a program between environments.

This lesson is not a ranking of operating systems. There is no universally best family for every computing workload. Your goal is to identify the environment and reason about its requirements.

### 1.1 Learning objectives

After completing this lesson, independently demonstrate that you can:

1. Distinguish a complete OS, an OS family, a kernel, a distribution and a user-space environment.
2. Describe Windows, Linux, macOS and FreeBSD at the level of their kernel, user-space components and application interfaces.
3. Distinguish Unix-like design from formal UNIX certification, and explain what POSIX standardizes.
4. Explain why identical CPU architectures do not guarantee executable compatibility.
5. Check ISA, executable format, ABI, operating system and library/runtime requirements in a structured order.
6. Identify an appropriate process observation tool for each platform and record platform context honestly.
7. Distinguish a native host environment from a guest, compatibility environment or container view without needing to configure any of them.
8. Explain the relevance of these distinctions to software packaging, data engineering and AI infrastructure.

### 1.2 Depth contract

| Depth | Expected knowledge |
|---|---|
| M — Master now | OS family, kernel, distribution and API distinctions; four-family comparison; platform-dependent compatibility failures; appropriate monitoring-tool selection |
| I — Introductory awareness | UNIX and POSIX certification; ABI; executable formats; compatibility mechanisms; native versus guest or container context |
| D — Defer | Binary loaders, detailed system-call ABIs, WSL internals, OS installation, hypervisor/container internals, advanced commands, kernel implementation and driver development |

No programming, administrative access, installation or additional hardware is required. All compatibility cases can be completed on paper. Only use a live machine if you already have authorization.

## 2. Prerequisites and recall

Complete the module entry gate in [README.md](README.md), open [learning-notes.md](learning-notes.md), and complete the independent gate of [01-what-an-operating-system-does.md](01-what-an-operating-system-does.md).

| Earlier module or lesson | Required recall |
|---|---|
| 01 — Computer Systems and Digital Literacy | Hardware, software, firmware, applications and abstraction layers |
| 04 — CPU Organization and Instruction Execution | Instruction set architecture (ISA), machine instructions, x86-64 versus Arm64, 32-bit and 64-bit compatibility |
| 07 — Motherboard, Buses, Devices, and System Boot | Firmware, bootloader, kernel initialization, controllers and device drivers |
| L01 — What an Operating System Does | OS responsibilities, kernel, user space, resource abstraction and protection |

Answer before continuing:

1. Does the processor execute machine instructions or operating system names?
2. Why is a graphical desktop not the kernel?
3. Does a shared ISA imply that two OSs expose the same interfaces?
4. What does firmware hand off to the operating system during boot (at a conceptual level)?
5. Why should applications not arbitrarily access another application's private memory?

**Recall check:** (1) machine instructions; (2) a desktop is a user-space interface, while the kernel is the protected core; (3) no, the operating system interface is a separate dependency; (4) execution is passed through the boot path to the kernel, with platform-dependent boot information; (5) isolation protects data and execution from interference. If you cannot explain these answers in your own words, revisit the relevant module before moving on.

## 3. The vocabulary of operating system environments

### 3.1 Operating system and kernel

A complete operating system provides an environment in which programs run. A **kernel** is its protected core, responsible for fundamental resource coordination and controlled access to hardware and other protected resources. The complete environment normally also includes system libraries, user-space services, management tools and application-facing interfaces. A graphical desktop may be included, but a desktop is not required for an OS to operate.

Different systems implement similar responsibilities differently. For example, scheduling exists across these families, but a particular scheduling algorithm, internal data structure or process-state name need not be shared. The purpose of a mechanism and its implementation are separate ideas.

### 3.2 Family, distribution, release and user space

| Term | Meaning | Example |
|---|---|---|
| OS family | A broad classification based on shared design or implementation heritage | Modern Windows NT family |
| Kernel | Protected core implementing fundamental OS mechanisms | Linux kernel, XNU, FreeBSD kernel |
| Distribution | An assembled and maintained software environment, typically including a kernel, libraries, tools, packaging and configuration | Ubuntu or Fedora Linux |
| User space | Environment in which ordinary applications, libraries and many OS services execute under OS-controlled permissions | Linux user-space utilities, Windows applications, Apple frameworks |
| Desktop environment | User-facing graphical workspace and associated tools | GNOME on a Linux distribution |
| Release/version | A particular published version of an operating system, kernel, library or utility | A distribution release and its separate installed kernel version |
| Platform | The target combination of processor architecture, OS environment, interfaces and supporting software relevant to a program | x86-64 Linux with a compatible runtime |

A distribution is not simply another word for the Linux kernel. Ubuntu and Fedora normally incorporate Linux, but they assemble, configure, package and update software in their own ways. Their installed kernel versions and configurations may differ. Sharing a kernel family is not proof that their installed libraries, utilities or application packaging are identical.

A kernel release is also not the same thing as an OS release. A distribution may update its kernel without changing its distribution release. A program can depend on a particular library even if two machines have similar kernel versions.

### 3.3 Layered model

```text
Complete operating environment (functional model)
+---------------------------------------------------+
| User-facing programs and optional desktop         |
| User-space libraries, runtime, services and tools |
+---------------- protection boundary --------------+
| Kernel: scheduling, memory, I/O and protection    |
+---------------- controlled hardware access -------+
| CPU, RAM, persistent storage and controllers      |
+---------------------------------------------------+
```

The hardware line is not software: the diagram shows the hardware on which the operating environment depends. The upper two software lines plus kernel represent the operating system context and applications, not a claim that every ordinary application is part of the OS distribution. Some drivers and services can be placed in user space, depending on the design. Detailed privilege modes follow in L03; detailed kernel organization follows in L18.

### 3.4 Distribution relationship diagram

```text
 Ubuntu distribution              Fedora distribution
 [libraries/tools/packages]       [libraries/tools/packages]
           |                                  |
 [Linux kernel build A]           [Linux kernel build B]
           |                                  |
 [supported hardware A]           [supported hardware B]
```

Both builds belong to the Linux kernel family. They need not be the same release, configuration or build. The distribution layer includes more than a desktop theme. A shared kernel family is one compatibility factor, not a guarantee that all applications or tools behave identically.

## 4. The four operating system environments

The following table preserves the module's comparison model. The interfaces and tools are examples, not exhaustive lists or mandatory commands.

| Environment | Kernel and user-space context | Example process interface | Observation tool |
|---|---|---|---|
| Windows (modern NT family) | NT kernel/executive, Win32 and other user-space components | CreateProcess, process/thread handles | Task Manager, optional PowerShell Get-Process |
| Linux distribution (e.g., Ubuntu) | Linux kernel plus distribution-specific libraries/tools/services | POSIX-like APIs and Linux interfaces | System Monitor where available, procps `ps`, `/proc` |
| macOS | Darwin-based core with XNU (Mach/BSD/I/O Kit heritage), Apple frameworks and applications | POSIX-like APIs plus Apple-specific interfaces | Activity Monitor |
| Other Unix-like systems | e.g., FreeBSD; distinct kernel/userland | many POSIX interfaces | platform-specific `ps` or monitor |

### 4.1 Windows: modern NT family

Windows provides a general-purpose operating environment for desktop, workstation and server applications. Modern Windows systems are built around the NT kernel and executive, with user-space system components, libraries, services and applications. Win32 is an important Windows application interface family; it is not the entire operating system or the kernel itself.

For a conceptual example, when a Windows application requests a new process using `CreateProcess`, Windows prepares a process and its initial thread. The caller can receive handles and identifiers for those objects. A handle is an OS-managed reference used according to applicable rights; it is not the same as a raw memory address. You do not need to call this interface in this lesson. Process creation is taught in L06 and L16.

Windows Task Manager can display processes and resource information. PowerShell also provides tools such as `Get-Process`, but commands and detailed interpretation are deferred to the appropriate practical lessons. Task Manager itself is a user-space management application, not the scheduler or the kernel.

Typical native Windows executable images use the PE (Portable Executable) format. The word “portable” in PE does not mean every PE binary runs on all processor architectures or other operating systems. Its format supports multiple target architectures; an individual image still has compatibility requirements.

### 4.2 Linux distributions

Linux is the name of a kernel and, in everyday usage, also a broad name for systems built around that kernel. When precision matters, distinguish the Linux kernel from a Linux distribution.

A typical distribution includes a Linux kernel, a user-space library environment, command-line utilities, system services, packaging and update mechanisms, and possibly graphical software. Ubuntu and Fedora are examples. A Linux server may have no graphical desktop and remain a fully functional operating system environment.

Many Linux application interfaces follow POSIX conventions, while other interfaces are specific to Linux. For example, process-management APIs familiar from Unix-like systems coexist with Linux-specific facilities. The `ps` utility on many Linux systems is provided by procps or procps-ng; `/proc` is a kernel-provided interface commonly used for process and system information. Neither the Linux implementation of `ps` nor `/proc` should be assumed identical on every other OS.

A graphical System Monitor may be present, depending on the desktop and installed tools. Its absence does not imply that the kernel cannot manage processes. Typical native Linux executable binaries use ELF (Executable and Linking Format), but Linux supports more than one execution pathway, including scripts handled by interpreters.

### 4.3 macOS: Darwin and XNU

macOS is Apple's complete desktop operating system. Its foundational Darwin components include XNU, a kernel with Mach, BSD and I/O Kit architectural heritage. The complete macOS environment also contains Apple-specific frameworks, user-space services, graphical components and applications. Darwin is not a synonym for the entirety of macOS, and XNU is not the whole desktop OS.

macOS exposes many POSIX-style interfaces alongside Apple-specific APIs. Similar shell or process-management concepts do not mean that macOS uses the Linux kernel or that Linux binaries can execute natively on macOS.

Activity Monitor provides process and resource views. The Apple menu and system information tools identify the installed macOS release. Typical native macOS executable images use Mach-O. Depending on the build and platform, an application may contain machine code for Intel x86-64, Apple silicon Arm64 or both. A universal binary can contain architecture-specific code for both targets; it does not mean the application is automatically compatible with Windows or Linux.

### 4.4 Other Unix-like operating systems: FreeBSD

FreeBSD is a distinct Unix-like operating system with its own kernel and coordinated base user-space utilities. It has BSD heritage and provides many interfaces that are familiar to users of Unix-like systems. It is not a Linux distribution, even though a person using both systems may encounter similar utilities or API names.

FreeBSD may provide a platform-specific `ps` utility and other monitoring tools; a graphical desktop is optional. A specific tool's available options and output fields must be checked against the installed environment. Do not copy Linux-specific command options or metric interpretations merely because the command name is shared.

FreeBSD illustrates an essential distinction: shared interface conventions or historical heritage do not imply the same kernel implementation.

### 4.5 Four environments, similar purpose, different interfaces

```text
               Same application-level goal: edit a text file
                                   |
       +----------------+----------+-----------+----------------+
       |                |                      |                |
 Windows-target      Linux-target          macOS-target      FreeBSD-target
 application         application           application       application
       |                |                      |                |
 Windows libraries   Linux libraries       Apple/POSIX       FreeBSD libraries
 / Win32 APIs        / POSIX-like APIs     APIs/frameworks   / POSIX-like APIs
       |                |                      |                |
 NT kernel           Linux kernel           XNU kernel       FreeBSD kernel
       |                |                      |                |
 Supported CPU       Supported CPU          Supported CPU    Supported CPU
 and hardware        and hardware           and hardware     and hardware
```

This is a conceptual platform comparison, not four exact implementation diagrams. Vertical lines indicate dependence on the appropriate lower-layer interfaces. Each column has protection boundaries even though they are omitted here for clarity. The same broad function is implemented through a platform-specific stack.

## 5. UNIX, Unix-like and POSIX

These three expressions describe related but different ideas. Treat them precisely, especially when reading software documentation.

### 5.1 Unix-like is a descriptive classification

A Unix-like OS follows many design principles, interfaces or conventions associated with Unix systems. Linux distributions and FreeBSD are commonly described in this way. The label describes similarities; it does not prove that the source code, kernel, system utilities or binary interfaces are identical.

### 5.2 UNIX and certification

UNIX is also a registered trademark associated with a formal product certification program. Whether a particular product and version may claim certified UNIX status is a matter of the applicable certification and product listing, not a conclusion that follows from a familiar terminal or API.

Do not infer certification for all versions of a family. Some specific operating system products may have certification; check the relevant product and release if certification matters. No certification status is required to complete this lesson.

### 5.3 POSIX: shared interface conventions

POSIX stands for Portable Operating System Interface. It is a family of standards specifying aspects of application-facing interfaces and operating environment behavior. It helps developers write source code that can be ported across conforming environments. POSIX does not prescribe a single kernel architecture, identical graphical interfaces, identical hardware drivers or a universal executable binary format.

For example, a source program may be written to use a standardized file operation. Two implementations can provide compatible documented behavior through different kernels. The program may still need to be compiled separately for the two platforms, and extensions beyond the standard may need adaptation.

```text
                  Shared source-level interface
                              |
              +---------------+---------------+
              |                               |
         OS implementation A             OS implementation B
         libraries + kernel A            libraries + kernel B
```

The diagram shows the idea of interface portability, not automatic binary portability. A common API can reduce source changes; matching ABI and executable format remain separate requirements.

| Statement | Correct interpretation |
|---|---|
| “This system is Unix-like.” | It shares relevant conventions or design characteristics; formal certification is not established by this statement. |
| “This application uses POSIX interfaces.” | Its relevant source interfaces may be portable subject to the specification, dependencies and supported environment. |
| “This product is certified UNIX.” | Verify the precise product and release in the applicable certification register. |
| “Both systems have a command named `ps`.” | They may provide similar functions, but options, fields, implementations and accounting conventions can differ. |

## 6. Application compatibility: the layers that must agree

### 6.1 Instruction set architecture (ISA)

An ISA defines the machine instructions and architectural behavior that software targets. In Module 04, you learned that x86-64 and Arm64 are different instruction set architectures. A binary containing x86-64 machine instructions generally cannot execute those instructions natively on an Arm64 processor unless the platform has a suitable compatible execution mechanism.

Two processors can both support 64-bit operation and nevertheless execute different instruction sets. The term 64-bit alone is not a compatibility guarantee. Even processors sharing an ISA may differ in optional instruction extensions; checking such detailed requirements is an engineering responsibility beyond this introductory lesson.

### 6.2 Executable format

A compiled executable is not merely an unstructured sequence of instructions. Its format organizes machine code, data and metadata in a way recognized by the OS loading environment. Typical examples are:

| Target environment | Common native executable format |
|---|---|
| Windows | PE — Portable Executable |
| Linux | ELF — Executable and Linking Format |
| macOS | Mach-O — Mach object format |
| FreeBSD | ELF for typical native binaries |

ELF being shared by typical Linux and FreeBSD executables does not establish compatibility. The required ABI, libraries and operating system interfaces can differ. These are common native formats, not a comprehensive list of all accepted file types, scripts or interpreters.

A filename extension can offer a clue, but it is not proof of the internal executable format. Renaming a file does not convert its contents, machine instructions or dependencies.

### 6.3 Application programming interface (API)

An API describes how one software component can request a function or service from another. At the source level, an API may specify a function name, accepted inputs, returned results and documented behavior.

For example, an application may ask a library to open a file. On different operating systems, the library may use different underlying system interfaces to achieve the same high-level result. A similar application task does not imply the same low-level implementation.

### 6.4 Application binary interface (ABI)

An ABI is a set of binary-level conventions that compiled software components must follow to work together. Such conventions can specify how arguments are passed, how return values are represented, how data structures are laid out and which binary interfaces apply.

A beginner-friendly analogy is a written form: two offices might ask for the same information but require it in different fields and formats. Understanding the requested information is not enough; the receiving office must be able to interpret the submitted form. Similarly, compatible source-level intentions do not automatically produce compatible binary-level conventions.

Suppose a compiled caller and a compiled library agree that a function receives two integers. If the binary-level conventions for how those integers are delivered disagree, the pieces cannot safely cooperate as intended. Exact register assignments, stack layouts and system-call ABIs are deferred. The important concept is the agreement between binary components.

| Interface | Level | Main question |
|---|---|---|
| ISA | Hardware execution | Can the processor execute the target machine instructions? |
| Executable format | Binary representation | Can the loading environment recognize the executable image? |
| API | Software service/interface | Can the program request the required functionality? |
| ABI | Binary component interaction | Do compiled components follow compatible binary conventions? |
| Runtime/library dependency | Execution support | Are the required compatible libraries and runtime components available? |

### 6.5 Library and runtime requirements

Libraries provide reusable functionality. A runtime provides supporting machinery that a program needs to execute. For example, a Python script requires a compatible Python interpreter and any imported dependencies. Native extension modules may add their own processor architecture and ABI requirements.

Even with a matching ISA, format and OS family, a missing or incompatible required library can prevent execution. A supported OS release, available permissions, code-signing requirements where applicable and other declared dependencies can also matter.

Therefore, do not conclude that a file is executable merely because its architecture and format appear compatible. Those checks are necessary considerations, not a complete proof of runtime success.

## 7. Worked example: one editor, three different builds

### 7.1 Declared assumptions (MODEL)

A fictional company distributes three native compiled builds of a text editor. All have equivalent intended features. Assume standard native execution, no emulation, translation, compatibility layers or guest systems; assume each build requires the named OS family and architecture and its appropriate libraries. Do not download or execute anything for this case.

| Build | Target ISA | Executable format | Required environment |
|---|---|---|---|
| E-L | x86-64 | ELF | Compatible Linux environment |
| E-W | x86-64 | PE | Compatible Windows environment |
| E-M | Arm64 | Mach-O | Compatible macOS on Apple silicon |

The available machines are:

| Machine | OS | ISA |
|---|---|---|
| H-L | Ubuntu Linux | x86-64 |
| H-W | Windows | x86-64 |
| H-M | macOS on Apple silicon | Arm64 |

### 7.2 Step-by-step compatibility check

1. **Identify the target architecture.** Compare the machine instructions expected by the build with the host ISA. E-L and E-W are x86-64; E-M targets Arm64.
2. **Identify executable format and ABI.** Ask whether the host's native loading and binary conventions match the build. E-L and E-W differ even though their ISA matches.
3. **Identify the OS and required interfaces.** Confirm the actual execution environment provides the required platform services.
4. **Check libraries and runtime.** Confirm dependency versions, required features and permitted execution. The table does not independently establish these dependencies.
5. **Identify any special compatibility mechanism separately.** None is assumed in this model. If one exists, re-evaluate compatibility using its documented capabilities.

Consider trying E-W on H-L. The processor architectures match. However, PE and Windows binary/service requirements do not match this assumed native Linux environment. Native compatibility is not established. Merely changing the file extension cannot resolve the mismatch.

Now consider E-L on H-M. The target ISA differs (x86-64 versus Arm64), and the operating system environment differs. Either incompatibility is enough to reject ordinary native execution under this model. Even a mechanism that translates CPU instructions would not automatically supply the Linux OS interfaces required by E-L.

### 7.3 Decision matrix

`Candidate` means the stated native target matches; remaining dependencies must still be verified. `Mismatch` means at least one declared native requirement fails. It does not rule out every specialized execution environment.

| Build / machine | H-L (Linux x86-64) | H-W (Windows x86-64) | H-M (macOS Arm64) |
|---|---|---|---|
| E-L | Candidate | Mismatch: OS/format/ABI | Mismatch: ISA and OS |
| E-W | Mismatch: OS/format/ABI | Candidate | Mismatch: ISA and OS |
| E-M | Mismatch: ISA and OS | Mismatch: ISA and OS | Candidate |

### 7.4 Simple logical reasoning

Let A mean the ISA requirement is satisfied, F the executable format and ABI requirement is satisfied, O the required OS interfaces are present, and D the declared dependencies are satisfied. For this simplified model, a native compatibility candidate requires:

```text
A AND F AND O AND D
```

`AND` means every named requirement must be true. A false mandatory requirement rules out a match in this model; an unknown requirement means you cannot certify compatibility from available information. This is a requirement checklist, not a mathematical guarantee of application correctness, startup success or performance.

There are 3 builds × 3 machines = 9 candidate pairs to inspect. Under the stated model, 3 match the named architecture and OS target, and 6 have known mismatches. The 3 target matches are conditional, not measured successful executions.

Independent check: count each row of the matrix. Each contains one candidate and two mismatches. Across three rows, 3 × 1 = 3 candidates and 3 × 2 = 6 mismatches; 3 + 6 = 9 pairs. These are CALC results derived from MODEL inputs, not OBS data.

### 7.5 Same source, different executable

```text
Portable editor source (subject to available interfaces)
             |
   +---------+-----------+-----------+
   |                     |           |
 Linux-target          Windows-target  macOS-target
 build toolchain       build toolchain build toolchain
   |                     |           |
 ELF x86-64            PE x86-64     Mach-O Arm64
```

A toolchain is the set of development tools used to produce software. Different target builds may require changes to dependencies, platform-specific code or configuration. A portable source program is a useful starting point for multiple builds, not a promise that one output binary runs everywhere.

## 8. Native, guest and compatibility environments

### 8.1 Host and guest

A host is the underlying environment providing resources to another execution environment. A virtual machine (VM) can run a guest operating system with its own kernel using virtualized hardware. For example, an authorized Windows host may run a Linux guest. Inside the guest, Linux tools normally describe the guest's view, not necessarily the complete physical host.

```text
 Physical machine
       |
 Host environment (example: Windows)
       |
 Virtualization layer (conceptual)
       |
 Guest OS (example: Linux) + guest applications
```

The diagram is simplified; different virtualization arrangements exist. Do not set up a VM in this lesson. The full virtualization treatment is deferred to Module 15.

### 8.2 Windows Subsystem for Linux (WSL)

WSL allows Linux-oriented environments to operate on supported Windows systems. WSL 1 uses a compatibility approach for Linux system calls without the Linux kernel architecture used by WSL 2. WSL 2 uses a real Linux kernel running inside a managed virtual machine. Thus a Linux shell within WSL does not establish that the Windows host's kernel has become Linux.

```text
 Windows host                           Windows host
   |                                      |
 WSL 1 compatibility environment       WSL 2 managed VM
   |                                      |
 Linux user-space view                  Linux kernel + Linux user space
```

These are functional descriptions, not implementation schematics. Do not assume WSL version from the appearance of a terminal. Record the version only if already known through authorized information; otherwise mark it UNKNOWN. Do not install, upgrade or reconfigure WSL.

### 8.3 Compatibility and translation

A compatibility mechanism can provide interfaces expected by an application that differ from those natively provided by the host. Instruction translation can enable machine code for one architecture to run through a suitable supported environment on another architecture. These solve different kinds of mismatch. One mechanism may combine multiple techniques; its actual supported features must be checked.

For instance, an architecture translation environment for supported macOS applications does not establish support for arbitrary Linux or Windows binaries. A binary containing multiple architecture-specific images can avoid some instruction translation needs, but OS interfaces and dependencies still apply.

A container commonly provides an isolated application environment while sharing the relevant host or VM kernel. A Linux distribution name inside a container may identify its user-space image rather than a separately booted kernel. A container image still has architecture and OS-kernel compatibility requirements. Defer namespaces, container runtime implementation and cross-platform container execution to Module 15 and downstream DevOps.

### 8.4 Context labels for observations

| Context | What the observation may describe |
|---|---|
| Native desktop | The installed desktop OS and its accessible resource view |
| VM guest | Guest OS and its assigned or visible resources |
| WSL | Linux-oriented environment; architecture depends on WSL version |
| Container | A scoped application view; host/VM kernel and resource policy may differ from visible user-space identity |
| Remote session | The remote machine's accessible environment, not necessarily your local computer |

If the context is uncertain, label it UNKNOWN. Do not attempt to discover restricted host information, change permissions or inspect other users' workloads.

## 9. Observation tools and the limits of comparison

Each platform provides tools for observing processes and resources. The monitor is an application that displays selected information from the operating system; its names, columns, sampling intervals, accounting and available details depend on its implementation and environment.

| Platform | Suitable existing utility | What to record for this lesson |
|---|---|---|
| Windows | Task Manager | Tool name; one available resource-view label, if authorized |
| Ubuntu or another Linux desktop | Existing System Monitor (where available) | Tool name; label and distribution context |
| macOS | Activity Monitor | Tool name; selected resource-view label |
| FreeBSD | Existing platform-specific monitor or documented `ps` utility | Tool name or SAMPLE selection; do not assume Linux-specific options |

The named command-line utilities are recognition examples, not execution instructions. Detailed use of `Get-Process`, `ps` and process metrics is deferred to L15, the guided lab and the later terminal module. No commands, package installation or additional tooling are required here.

A label such as CPU usage does not by itself tell you whether the number represents one logical CPU's capacity, total machine capacity, a process, a system-wide counter or a particular sampling interval. You will calculate and interpret CPU-time ratios in L15. At present, record the displayed label and context; do not compare numbers from different tools unless the measurement conventions are established.

A large percentage, a particular process count or a familiar interface is not proof that one OS is faster, safer or more efficient than another. Such conclusions require comparable workloads, measurements and conditions.

## 10. Safe practical activity: identify your own platform

**Purpose:** Identify one real or fictional operating environment, select an appropriate monitoring tool and record what is known, assumed and unknown. This is an identification exercise, not a benchmark, installation, process-control experiment or systems administration exercise.

### 10.1 Admission and boundaries

Before opening any tool, confirm all seven conditions from the module safety contract:

- You have authorization to use this environment.
- You know whether it is native, guest, container, remote or unknown, and can identify the existing tool.
- Important applications and unsaved work will not be disturbed; no new workload is necessary.
- You know how to close your own Settings/About or monitor window normally.
- The actions below are read-only inspection or normal window navigation; no process control or configuration change is needed.
- You understand the observation limits; use one short viewing session and no sustained sampling. If observation extends into the module's live sampling procedure, follow its 30-second maximum per run and at most two live runs per activity.
- You have planned to redact sensitive information and store notes privately.

If a condition fails, take the SAMPLE route. Do not install software, elevate privileges, change security settings, alter startup, terminate any process, inspect raw memory, collect command-line arguments or credentials, or perform workloads to generate resource activity. No administrative action is part of this lesson.

### 10.2 Choose exactly one authorized platform route

**Windows:** Open Start, choose Settings, then System and About. Record the Windows family and displayed release/version. If the system type explicitly identifies the architecture, record that too. Do not record device names, product IDs, serial numbers or usernames. If permitted, open the existing Task Manager and identify its name and one resource-view label. Do not select process-control or startup settings; close normally.

**Linux desktop (Ubuntu example):** Open Settings and locate About or the system-information view; exact navigation depends on the desktop release. Record the displayed distribution and release. The kernel family may be known from the distribution; the exact running kernel version may not be visible. Mark unavailable information UNKNOWN. If a System Monitor is already available, identify its name and one resource-view label. No package installation or terminal command is required. If the desktop or monitor is unavailable, use SAMPLE for that field.

**macOS:** Use the Apple menu and About This Mac, or the General/About view in System Settings as available. Record macOS release and processor/chip type only if needed and displayed. Do not copy serial numbers or device identifiers. If already available and permitted, open Activity Monitor through Applications/Utilities or Spotlight and identify the tool name and one resource-view label. Do not click Stop, Force Quit or diagnostic/trace actions; close normally.

**FreeBSD or another authorized Unix-like environment:** Use an existing documented, read-only system-information screen if one is available. Identify the OS and release without searching restricted system files or installing tools. Record the name of the available process monitor, or select the documented `ps` utility conceptually (no command execution required). If the system is headless or unfamiliar, use the paper route rather than improvising commands.

For any VM, WSL or remote session, label host and guest separately using only information you already know or are authorized to see. Do not infer host hardware, kernel version or permissions from a guest display. If an unexpected screen, resource problem or policy restriction arises, stop the activity, close your own window normally if possible and continue on paper. If the environment is unresponsive, seek authorized assistance rather than attempting forceful termination.

### 10.3 Paper route (SAMPLE)

Use this fictional scenario if you cannot observe an authorized environment:

| Field | Fictional input |
|---|---|
| Environment | Native desktop, as stated by fixture |
| OS | Ubuntu 24.04 LTS (example release, not a claim about latest release) |
| Kernel family | Linux, as specified in fixture |
| Exact kernel release | Not provided |
| Architecture | x86-64 |
| Existing monitor | System Monitor, as specified in fixture |
| Visible resource-view label | CPU (fictional example) |

A correct response records the given entries as SAMPLE, the missing kernel version as UNKNOWN, and no live observation. Do not convert the fictional CPU label into a measured utilization value. The example release is only an input to an exercise.

### 10.4 Your five-column comparison record

Fill the following with your own observations, documented facts or supplied model inputs. Add provenance separately for each field if mixed.

| OS | Kernel | User environment | API family | Tool |
|---|---|---|---|---|
| [fill] | [fill] | [fill] | [fill] | [fill] |

Then write a short evidence entry in [learning-notes.md](learning-notes.md):

| Record field | Your entry |
|---|---|
| Date and lesson/evidence ID | [fill] |
| Route and authorization | OBS or SAMPLE; [fill context] |
| Host/guest/WSL/container/native | [fill or UNKNOWN] |
| OS family and displayed release | [fill] |
| Architecture, if displayed | [fill or UNKNOWN] |
| Kernel version, if actually known | [fill or UNKNOWN] |
| Tool name/version and label | [fill or UNKNOWN] |
| Documentation consulted (title/version/section) | [fill] |
| Limitation and cleanup | [fill] |

Use `FACT` for a claim supported by documentation; `MODEL` for stated simplifying assumptions; `SAMPLE` for fictional data; `OBS` for your dated actual observation; `CALC` for derived results; `UNKNOWN` for missing or inaccessible information; `DESIGN` for an educational decision. Keep the provenance of each record separate. An observed OS name does not establish every documented property of that OS's kernel. A displayed system type does not establish every library needed by an application.

### 10.5 Verification

Compare the platform/tool choice and family definitions against the relevant documentation identified in the supplied module roadmap source register (R03–R07). Review the sections for process interfaces and tool identification; the source register itself is not another required curriculum file. Also verify the release-specific information against official documentation when accessible. No external installation is required. If offline, retain the source-check task as pending; the sample analytical exercise may proceed, but source-backed mastery evidence remains pending until verified.

Explain one difference between what you directly saw and what documentation establishes. If you only used a paper example, explicitly record `live observation not exercised`. The purpose is honest platform identification, not a claim that you have tested every operating system.

## 11. Independent practice: choose the correct platform

Work on these exercises before reading the answer guidance. All are MODEL or SAMPLE cases, not instructions to run the binaries or configure a system.

### Exercise A — Classification

Classify each item: XNU, Ubuntu, GNOME, NT kernel, FreeBSD, Win32, Mach-O and POSIX. Identify which are a kernel, distribution, desktop environment, OS, interface family, executable format or standards family. Some descriptions may be broader than the single label; explain the relevant role.

### Exercise B — Compatibility failures

A vendor supplies an x86-64 Linux ELF application. Your authorized Windows machine has an x86-64 CPU. No compatibility mechanism is assumed. Explain why matching the ISA is insufficient, and identify at least two additional categories of requirements. Then consider an Arm64 macOS build on an x86-64 macOS system; what differs in that case?

### Exercise C — Fresh decision matrix

Assume native execution only. Build A targets Arm64 Linux ELF; B targets x86-64 Linux ELF; C targets x86-64 Windows PE. Machine X is Arm64 Linux; Y is x86-64 Linux; Z is x86-64 Windows. All required dependencies are unverified. Draw a 3-by-3 matrix of target matches and mismatches and count them. Explain why a target match is not a tested successful launch.

### Exercise D — Context and monitoring

A screenshot of a fictional terminal identifies Ubuntu user space, but the learner says it is running in WSL on Windows. The WSL version and kernel release are not provided. Which host and environment facts can you record? Which fields remain unknown? Which monitor would you choose to observe the Windows host versus a native Linux graphical desktop (if present and authorized)? Do not claim the Linux desktop monitor is necessarily installed in WSL.

### Exercise E — Draw and explain

Draw the four platform stacks from memory: application, library/API, kernel interface and hardware. Label the protection boundary and at least one difference between two stacks. Explain why portable source code may require different binaries for different targets.

### Answer guidance (consult after attempting)

- **A:** XNU and NT kernel are kernels; Ubuntu is a Linux distribution; GNOME is a desktop environment; FreeBSD is an OS; Win32 is a Windows API family; Mach-O is an executable format; POSIX is a standards family.
- **B:** Linux and Windows normally differ in native executable format, ABI and OS interfaces. Required libraries may also differ. For the second case, the OS family can match while the target ISA does not; dependencies and any translation mechanism require separate verification.
- **C:** A–X, B–Y and C–Z are the three candidates. The remaining six pairs mismatch at least the ISA or OS requirement. There are nine pairs total. Dependencies remain unverified, so these are not OBS results.
- **D:** Windows host and Ubuntu-oriented WSL user space are given SAMPLE facts; WSL version and exact kernel release are UNKNOWN. Task Manager is appropriate for the authorized Windows host; an existing compatible System Monitor may be appropriate for a native Linux desktop. Do not infer access to host resources from a WSL shell.
- **E:** The stack should separate an application and its libraries/APIs from the protected kernel, with controlled hardware interaction. Windows uses the NT family, Linux uses Linux, macOS uses XNU and FreeBSD has its own kernel. Same source-level purpose does not establish ISA, format, ABI or OS-interface compatibility.

## 12. Trade-offs and limitations

| Engineering choice | Potential benefit | Constraint or cost |
|---|---|---|
| Target a native platform directly | Direct access to documented platform features and tooling | Requires maintaining a compatible build and testing it for that platform |
| Use common source interfaces | Can reduce platform-specific source changes | Extensions, binary formats, libraries and behavior outside the common contract may still differ |
| Use a compatibility mechanism | May enable an otherwise unsupported application | Coverage and performance depend on the mechanism, application and workload |
| Use a guest environment | Can provide a different OS context on the same underlying machine | Adds another environment, resource considerations and operational complexity |
| Use a multi-architecture build | Supports more than one target ISA when correct variants are included | More build, dependency and validation work; no automatic cross-OS compatibility |

There is no justified universal claim that Linux, Windows, macOS or FreeBSD is always faster, more secure or more suitable for AI. Security and reliability depend on design, version, configuration, supported hardware, workload, permissions, updates and operational practices. A platform choice should be evaluated against actual requirements rather than reputation alone.

## 13. Industry relevance and downstream boundaries

| Engineering discipline | Why platform distinctions matter |
|---|---|
| Software engineering | Build and distribute correct executable variants; avoid assuming a source-level API guarantees binary portability. |
| Data engineering | Match processing tools and database clients to their runtime, architecture and supported deployment environment. |
| Backend and distributed systems | Keep development, testing and production execution environments compatible; interpret platform-specific failures. |
| DevOps, SRE and platform engineering | Select supported host/guest/container combinations, tool versions and compatible deployment targets; use metrics with consistent meanings. |
| ML and deep learning | Select framework packages, Python runtimes and native extensions that match the OS and architecture. |
| MLOps | Record environment and dependency versions so training and inference artifacts can be reproduced and deployed reliably. |
| Generative AI and Agentic AI | Package model-serving and agent application components for supported execution environments; separate runtime compatibility from model quality. |
| AI infrastructure | Match accelerator drivers, device interfaces, framework/runtime libraries and hardware architecture; verify support before deployment. |

Example: an engineer develops a model-serving application on a macOS laptop and plans to deploy it in a Linux container on a server. The portable application source is only one part of the deployment. The container image architecture, Linux execution environment, compiled dependencies and any accelerator stack must be appropriate to the actual server. A working laptop demonstration does not by itself prove server readiness. The mechanisms for containerization, GPU drivers, CI/CD, model serving and production acceptance belong to later modules and disciplines.

| Boundary | Where to study next |
|---|---|
| Hardware privilege modes and isolation | L03 |
| Application API, library and system-call paths | L04 |
| Process identities, lifecycle and threads | L05–08 and L16 |
| Actual process-inspection commands and resource metrics | L15 and module labs |
| Kernel architecture classification | L18 |
| Terminal and advanced command equivalence | Module 11 and Stage 1 |
| Runtime and executable loading foundations | Module 12 |
| Virtualization, containers and cloud compute | Module 15 |
| GPU and accelerator architecture | Module 16 |

Do not treat these later topics as entry prerequisites. They are downstream connections only.

## 14. Common mistakes and misconceptions

| Misconception | Correction |
|---|---|
| Ubuntu and Linux are exactly the same thing. | Ubuntu is a distribution incorporating the Linux kernel and other components. |
| A graphical desktop is the kernel. | It is a user-space interface and can be absent. |
| macOS is a Linux distribution because it has a Unix-like shell. | macOS has a Darwin-based core with XNU, not the Linux kernel. |
| FreeBSD is a Linux distribution. | It has a distinct kernel and base userland. |
| Unix-like means certified UNIX. | Descriptive similarity is not certification. |
| POSIX requires all systems to have the same kernel. | POSIX concerns standardized interfaces and behavior, not one implementation. |
| An identical command name guarantees identical output. | Options, accounting and versions may differ. |
| Every 64-bit executable runs on every 64-bit CPU. | ISA and other platform requirements still matter. |
| Renaming `.exe` to another extension converts the binary. | Names do not alter format, instructions or ABI. |
| Both files are ELF, so they must run on the same OS. | ABI, OS interfaces and libraries can differ. |
| WSL means the Windows host runs the Linux kernel instead of NT. | WSL is an additional environment; WSL 2 has a Linux kernel in a managed VM. |
| A matching build label proves successful execution. | Dependencies, access and actual behavior still require verification. |
| Two monitors displaying CPU percentages can be compared directly. | First establish scope, denominator, sampling and accounting conventions. |
| The choice of OS family proves security or speed. | Evaluate the actual configuration, support status, workload and evidence. |

## 15. Knowledge assessment and independent mastery gate

### 15.1 Closed-notes assessment

1. Define OS, kernel, distribution and user-space environment. Give a distinct example of each.
2. Reconstruct a five-column table (OS, kernel, user environment, API family, tool) for Windows, a Linux distribution, macOS and FreeBSD.
3. Explain why Ubuntu and Fedora may behave differently despite using Linux kernels.
4. Distinguish Unix-like and certified UNIX; explain POSIX in one paragraph without equating it with one kernel.
5. Draw the application → library/API → kernel interface → hardware model, marking the protected boundary.
6. Explain why an x86-64 Windows binary may not run natively on an x86-64 Linux system. Identify format/ABI and OS-service requirements.
7. Explain why a 64-bit Arm64 binary need not execute natively on a 64-bit x86-64 CPU.
8. Explain how WSL 1 and WSL 2 differ at awareness depth and why neither proves that the Windows host has a Linux kernel instead of NT.
9. Select a suitable tool for Windows, Linux desktop and macOS; explain why CPU labels alone cannot establish a comparable measurement.
10. Interpret an OS/tool observation or sample record. Identify one actual/documented fact, one assumption, and one unknown; do not invent a live observation.

### 15.2 Answer check

Read after independently attempting the questions.

1. A complete OS supplies execution and resource-management services; the kernel is the protected core; a distribution assembles a maintained environment; user space contains ordinary applications, libraries and many services. Examples: Windows, Linux kernel, Ubuntu, and an ordinary desktop application environment, respectively.
2. Windows: NT, Win32 and other components, Task Manager. Linux distribution: Linux plus distribution-specific user space, POSIX-like and Linux interfaces, existing System Monitor or appropriate procps tools. macOS: XNU/Darwin, Apple frameworks, POSIX-like and Apple-specific interfaces, Activity Monitor. FreeBSD: its own kernel/base userland, many POSIX interfaces, platform-specific monitor or `ps`.
3. They may select different library versions, packages, kernel builds, configurations and user-space tools.
4. Unix-like describes similarities; UNIX certification is product/version-specific. POSIX specifies relevant interfaces and environment behavior and does not demand one kernel implementation.
5. The diagram separates user-space application/library components from the protected kernel, with controlled access to hardware. A library call need not always enter the kernel; L04 provides detail.
6. ISA agreement does not imply PE/ELF format or ABI agreement or the availability of Windows interfaces. Required libraries and loader support matter.
7. Arm64 and x86-64 are distinct ISAs; width alone does not establish instruction compatibility.
8. WSL 1 uses a compatibility architecture; WSL 2 uses Linux in a managed VM. The underlying Windows host remains a Windows NT environment.
9. Task Manager, existing Linux System Monitor, Activity Monitor. Measurement interval, scope, denominator and accounting semantics must be known before comparing CPU rates.
10. Answers depend on the record. A displayed release can be OBS; a documented kernel-family property can be FACT; an unverified assumption is not OBS; an inaccessible exact kernel release is UNKNOWN. Sample values remain SAMPLE.

### 15.3 Mandatory completion criteria

Use the module scale: 0 = incorrect or unable, 1 = guided or partial, 2 = independently correct with the required evidence. All rows must reach 2; scores are not averaged to compensate for a failed core criterion.

| Criterion | Score 2 requires | Evidence to retain |
|---|---|---|
| L02-C1 — Classification | Independently distinguish family, kernel, distribution, user space and API; correctly complete all four OS rows | Four-family comparison table |
| L02-C2 — Compatibility | Independently justify at least two possible compatibility failures and solve a fresh case using declared requirements | Compatibility reasoning and matrix |
| L02-C3 — Interface and standards | Explain the UNIX/Unix-like/POSIX distinction without claiming universal POSIX behavior or identical implementations | Written explanation |
| L02-C4 — Platform/tool identification | Correctly identify one OS/tool pair and its context using dated evidence or explicitly labeled SAMPLE; distinguish fact, assumption and unknown | Five-column record and provenance/source check |
| L02-C5 — Architecture and integrity | Correctly draw the layer relationship and explain native/guest or compatibility boundaries; respect safety restrictions and label evidence honestly | Diagram, safety check and one limitation |

All four families and both compatibility failure reasons are mandatory. A source-backed fact must include the documentation title/section in your notes. A safe paper route is valid for analytical mastery, but live tool competency remains not exercised if no live observation was made. Do not claim learner completion until your actual evidence passes all mandatory criteria.

### 15.4 Remediation and fresh retest

- If you confuse kernel and distribution, redraw Ubuntu and Fedora with separate user-space components and Linux kernel builds; then compare FreeBSD to Ubuntu.
- If you confuse ISA and ABI, create a fresh case with two different OSs on the same ISA and explain two independent binary compatibility requirements.
- If you infer certification from Unix-like behavior, restate the POSIX and UNIX distinction and classify a new fictional product with certification status unknown.
- If you choose the wrong tool or cannot determine the context, review the platform table and use a fresh SAMPLE environment. Do not install anything to satisfy the gate.
- If you misuse evidence labels, separate original observations, documented facts and calculations, preserve the correction in your notebook and retest with new inputs.

Record each error category (conceptual, arithmetic, unit, identity, assumption, safety, evidence or tool mismatch), corrective action and fresh independent result in [learning-notes.md](learning-notes.md). A copied answer is not independent mastery.

## 16. Learning record and handoff

Before leaving this lesson, create one L02 notebook entry containing your own definitions, why platform distinctions matter, the five-column comparison, one original diagram, one independently checked compatibility count or reasoning example, one misconception, one source reference, your observation or SAMPLE provenance, an uncertainty/deferred topic and your current mastery score. If the count or example comes from a model, label it CALC or MODEL as appropriate. Keep all live scores and measurements unfilled until you have actually collected them.

You should now be able to recognize similarities in OS responsibilities without confusing their implementations, and reason about a program's target environment before selecting software or a monitoring utility.

**Next scheduled lesson:** [03-kernel-user-space-and-privilege-modes.md](03-kernel-user-space-and-privilege-modes.md). Proceed only after the current mastery gate has been satisfied and explicit instruction to continue has been given. Detailed protection and privilege mechanisms are reserved for that lesson.
