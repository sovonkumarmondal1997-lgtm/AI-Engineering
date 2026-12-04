# 01 — Linux Distributions, Kernel, User Space, and Shell

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

Linux is not just a collection of terminal commands. Before learning commands, you need a mental model of the environment in which they execute. This lesson connects your existing computer and operating-system knowledge to practical Linux engineering.

By the end, you should be able to:

- Distinguish the Linux kernel, a Linux distribution, system libraries, utilities, applications, and a shell.
- Explain kernel space, user space, and the role of system calls.
- Identify common Linux distribution families and explain why their software ecosystems differ.
- Trace a simple command from the terminal to the shell, a program, and the kernel.
- Identify the running kernel, distribution metadata, and Bash version separately using read-only commands.
- Explain why Linux environments may behave differently in native systems, VMs, WSL 2, and containers.
- Apply these distinctions when investigating software deployment and AI workload compatibility.

**Scope:** This is an architecture and command-line orientation lesson. Installation, terminal internals, detailed command grammar, process management, permission administration, and advanced shell scripting are taught later. No installation, cloud account, GPU, or paid service is needed.

## 2. Prerequisites and study method

Recall the following from `01-Computer & Digital Foundation/`:

| Prior module | Knowledge to reuse |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Hardware, operating systems, software and abstraction |
| `08-Operating-Systems-and-Process-Management/` | Processes and the kernel's responsibilities |
| `09-Operating-System-Memory-Management/` | Protected address spaces and virtual memory |
| `10-Filesystems-Files-and-Data-Formats/` | File paths, storage and text files |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Introductory terminal use |
| `12-Programs-Languages-and-Runtime-Foundations/` | Programs, executables and interpreters |
| `14-Computer-Security-Privacy-and-Reliability/` | Least privilege and authorized access |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host and guest systems |

Use `00-Stage-1-Overview/` for lab admission, safety and progress requirements. If you cannot yet distinguish an OS from an application, revisit those Stage 0 concepts before continuing.

**Learning order:** Read the architecture → draw the layers → predict command behavior → run read-only examples if admitted → compare results → explain discrepancies → complete independent exercises. You may study this lesson on paper before setting up a lab; setup is the next scheduled lesson. Mark any unexecuted practical tasks pending.

## 3. What Linux is

In its precise technical sense, **Linux is a kernel**: the central component of an operating system that manages computing resources and provides controlled interfaces for programs.

In everyday engineering discussions, "Linux" often means an entire operating environment built around the Linux kernel. Ubuntu, Debian and Fedora are examples of Linux distributions.

Consider the difference:

| Term | Meaning | Example |
|---|---|---|
| Hardware | Physical or virtual computing resources presented to software | CPU, RAM, disk, network interface |
| Kernel | Privileged operating-system core | Linux kernel |
| Distribution | Integrated collection of kernel-related and user-space software, packages, configuration and maintenance policies | Ubuntu |
| Shell | Command interpreter and scripting environment | Bash |
| Terminal emulator | Interface for displaying text and sending keyboard input to a terminal session | GNOME Terminal |
| Application | Program providing a user or business function | Python interpreter, database server |

An analogy: the kernel is like the manager of a shared workshop, controlling access to equipment. A distribution supplies the workshop, tools, operating procedures and maintenance arrangements. The shell interprets your work instructions. This is an analogy only: actual access control is implemented by hardware and software mechanisms, not a human manager.

Linux is widely used in software development, servers, cloud platforms, containerized workloads, embedded systems and AI infrastructure because of its mature tooling, automation capabilities, broad hardware and software ecosystem, and flexibility. Linux is not mandatory for all engineering; Windows and macOS are also viable development environments, depending on the workload.

## 4. Linux distributions

### 4.1 Why distributions exist

A kernel alone is not a complete general-purpose working environment. A distribution integrates software so that users can boot or otherwise enter an environment, run applications, manage software and receive maintenance.

A conventional installable distribution commonly provides:

- A Linux kernel package and compatible boot components.
- System libraries, including a C library used by many programs.
- User-space commands, shells and background services.
- Package-management tools, software repositories and dependency information.
- Configuration defaults, installation or image-building tools, documentation and update policies.
- Optional graphical environments and applications.

Not every image includes every component. A minimal container image, for example, may contain only a subset of a distribution's user space and use the kernel supplied by its runtime environment.

### 4.2 Distribution families

| Distribution | Relationship and ecosystem | Typical reason to consider it |
|---|---|---|
| Debian | Independent distribution; DEB packages and APT/dpkg tooling | Predictable, maintained general-purpose environment |
| Ubuntu | Derived from Debian; DEB/APT ecosystem | Common development and server environment; suitable for this curriculum's lab |
| Fedora | Separate RPM-based distribution family from Debian/Ubuntu; DNF tooling on conventional package-managed editions | Alternative Linux ecosystem and development environment |

A package is a managed software unit, often containing executable files, libraries and metadata. A repository provides packages and associated metadata; a package manager helps install, update and track them. Detailed package management belongs to the subsequent system-administration module.

Distribution selection depends on application support, architecture, security maintenance, release lifecycle, available documentation, organizational policy and required dependencies. Do not choose based only on popularity. Do not assume a package name, installation command or library version from one distribution applies to another.

### 4.3 Three independent version dimensions

| Dimension | Example of a value (illustrative) | What it describes |
|---|---|---|
| Distribution release | Ubuntu 24.04 LTS | User-space distribution release |
| Kernel release | 6.8.0-example | Running kernel release string |
| Shell version | Bash 5.2 | Version of a particular shell implementation |

These illustrative values are not an observed configuration or a recommended version combination. Vendors may backport fixes to maintained versions; a larger version number alone does not establish security or suitability.

Updating a shell does not automatically update the kernel. Updating a kernel package does not necessarily change the running kernel immediately. A distribution release number is not the kernel version.

## 5. The architecture of a Linux system

### 5.1 Layered mental model

```text
USER SPACE (ordinary application execution)

  Human
    |
    v
  Terminal emulator <------ text input/output ------> Shell (e.g., Bash)
                                                       |
                                                       v
                                               External utility/application
                                                       |
  Other applications and background services ----------+
                       |
                       v
          Libraries / runtime interfaces (when used)
                       |
             controlled kernel interfaces
  =====================|========================= protection boundary
                       v
KERNEL SPACE (privileged kernel execution)

  Process scheduling | memory management | filesystems
  networking         | access checks      | device drivers
                       |
                       v
HARDWARE OR VIRTUAL HARDWARE

              CPU | RAM | storage | network | devices
```

The diagram is a simplified logical model, not a literal sequence for every operation. The shell, terminal and applications are all user-space programs and can each use kernel interfaces. Applications can run without a shell or terminal. A program may call a system call directly, through a library, or through another runtime. Not every library call enters the kernel.

### 5.2 What the kernel does

| Responsibility | Beginner explanation | Engineering connection |
|---|---|---|
| CPU scheduling | Decides which runnable tasks receive CPU execution time | Multiple data-processing jobs share CPUs |
| Memory management | Maps process addresses to memory and enforces access boundaries | Training processes and web services use memory |
| Filesystems and storage I/O | Resolves and manages file operations through filesystem and device interfaces | Reading datasets and writing checkpoints |
| Networking | Implements network communication mechanisms | APIs, model serving and remote data access |
| Device management | Coordinates device access, including drivers | Storage, network and supported accelerator devices |
| Process lifecycle | Supports creating, executing, waiting for and terminating processes | Starting a training worker or backend service |
| Security enforcement | Evaluates applicable credentials, access controls and isolation constraints | Preventing unauthorized file and resource access |

The kernel does not understand a model's statistical accuracy, choose your Python algorithm, or interpret Bash syntax. Those responsibilities are implemented by user-space software.

### 5.3 Kernel space versus user space

Modern processors provide hardware mechanisms for restricting privileged operations and memory access. Linux uses these mechanisms to separate ordinary program execution from privileged kernel execution.

| User space | Kernel space |
|---|---|
| Applications, shells, libraries and services execute here in ordinary user mode. | Kernel code and many device drivers execute with privileged access. |
| Programs generally cannot access arbitrary kernel memory or directly perform privileged hardware operations. | Kernel manages and protects system resources. |
| A program requests OS services through controlled interfaces. | Kernel evaluates requests and returns results or errors. |
| A fault normally affects the relevant process, subject to shared resources and other consequences. | A serious kernel fault can disrupt the wider system. |

**Important:** User space is not the same as a normal-user account. A program run by the root account still normally executes in user mode; its credentials permit additional operations that the kernel authorizes. Root is not equivalent to unrestricted kernel-mode execution.

Memory protection and process isolation reduce risks but are not absolute guarantees. Vulnerabilities, excessive permissions and incorrect configuration can weaken protections.

## 6. System calls: how programs request kernel services

A **system call** is a controlled entry point through which a user-space program requests a kernel service. Many applications use a library or runtime wrapper instead of invoking the low-level interface themselves.

### 6.1 Worked example: reading distribution metadata

Imagine an external program reading `/etc/os-release`.

```text
Application code
   |
   v
Library/runtime function (if used)
   |
   v
System call request
   |
   v
Kernel: resolve path -> check access -> obtain file data
   |
   v
Return bytes or error to user-space program
   |
   v
Program decides how to display or handle the result
```

A program may use interfaces such as `openat` to open a file, `read` to obtain bytes, and `write` to send output. The exact calls depend on the implementation, runtime and kernel; this is a conceptual example, not a measured system-call trace.

The kernel can satisfy a read from cached data without a physical storage access. Successful file access does not imply every requested byte came directly from a disk.

### 6.2 What is not a system call?

- `cat` is a command typically implemented by a user-space utility.
- `printf` may be a shell built-in or an external utility.
- `print()` in a programming language is a language/runtime operation.
- Adding two small integers may be performed entirely in ordinary CPU instructions without making a system call for that operation.

Distinguish the command or API you use from the kernel mechanism that may support it. The CPU still executes the program in both cases.

## 7. User-space components

| Component | Purpose | Example |
|---|---|---|
| System library | Provides reusable interfaces and functionality | glibc or musl |
| Utility | Performs an operation useful to users or scripts | `cat`, `uname` |
| Shell | Interprets commands and shell syntax | Bash |
| Runtime/interpreter | Executes code in a programming language or runtime environment | Python |
| Service | Performs ongoing work for other applications or users | Database server |
| Terminal emulator | Presents an interactive text interface | GNOME Terminal |

Libraries and executables may depend on specific architectures, library interfaces or versions. Some programs use dynamically loaded libraries; others are linked differently. Do not assume all programs use glibc or that all files in a distribution are kernel components.

On a general-purpose Linux system, a user-space service manager or init system can coordinate background services. Its identity and availability vary across distributions and containers. Service administration is outside this lesson.

## 8. The shell

### 8.1 Purpose

A shell is a user-space program that interprets a command language. It can execute commands interactively and run scripts without a human typing each instruction. It provides a way to compose tools and make decisions based on results.

A terminal is the interface, not the command interpreter. A shell can operate without a terminal, such as in an automated build job. A terminal can host different shells and other text-based programs.

### 8.2 Representative shell implementations

| Shell or interface | What to know now |
|---|---|
| Bash | Bourne-style shell with many scripting extensions; this module's main shell. |
| `sh` | Conventional interface/name for a Bourne/POSIX-style shell; the executable behind it can vary. |
| Dash | Lightweight POSIX-style shell used as the system shell on Debian. |
| Zsh | Shell with interactive features and scripting capabilities; not identical to Bash. |
| Fish | Interactive-oriented shell with its own syntax; do not assume Bash scripts run in it. |

You do not need to install or change any shell for this comparison. Bash is not the Linux kernel. Its syntax is not a universal Linux syntax, and its extensions are not automatically available in `sh`.

### 8.3 How a command executes

Suppose you type:

```bash
uname -s
```

A typical foreground execution in Bash follows this conceptual sequence:

1. The terminal supplies input to the shell.
2. Bash recognizes a command name and an option (`uname` and `-s`).
3. Bash performs applicable parsing and expansion, then resolves the command. It could be a function, built-in or external executable; this example assumes an ordinary external `uname`.
4. The shell arranges the command's input/output and ordinarily starts a child execution context for the external program.
5. The kernel loads the requested executable into that process. Creating a process and replacing its program are distinct operations.
6. The program obtains system information through the OS interface and writes its output.
7. The kernel supports the output reaching the terminal or other configured destination.
8. Bash receives the foreground command's termination status and becomes ready for another instruction.

The kernel does not parse `uname -s` as a shell command. Bash handles the command language; `uname` interprets its option. Not all commands follow the child-process path: a built-in may run inside the shell itself, and some execution forms replace a process rather than creating another.

```text
Typed text -> Bash parsing -> command resolution
                                  |
                    +-------------+-------------+
                    |                           |
               Shell built-in             External program
                    |                           |
                    +-------------+-------------+
                                  |
                          OS services as needed
                                  |
                      Output and completion status
```

Detailed expansion and command resolution are covered in later lessons. Output and exit status are different: text is information emitted by a command, whereas status is a numeric outcome used by the shell. A zero status is not proof that a broader engineering objective was achieved.

## 9. Guided practical investigation (read-only)

### 9.1 Safety and admission

Use an existing authorized Linux environment and a known Bash session as a normal user. Follow the stage-overview admission policy. If you have no admitted Linux environment, do not install anything for this lesson; use the illustrative outputs and complete the live exercises after lesson 02.

All commands below inspect information or produce terminal output. They require no elevated privileges, network traffic, modification of files, or process termination. Use only trusted local commands. Do not copy prompt symbols or illustrative output into the shell. Do not publish private host details, identifiers, paths, or screenshots of unrelated activity.

Before starting, confirm with your lab owner or your own established lab record that the environment is authorized, then check:

```bash
id -u
```

A numeric nonzero effective user ID is expected for this exercise; if it is zero, stop and use the admitted normal-user session. If a command is missing or fails, stop that activity and record the limitation. A nonzero ID is not by itself proof of authorization or isolation.

### 9.2 Experiment A — Separate kernel name, release and architecture

**Predict:** Which of these commands will tell you whether the kernel is Linux? Which describes a hardware architecture rather than a distribution?

Run each separately:

```bash
uname -s
uname -r
uname -m
```

| Command | Expected kind of result |
|---|---|
| `uname -s` | Kernel name |
| `uname -r` | Running kernel release |
| `uname -m` | Reported machine hardware architecture |

Illustrative output, in the same order:

```text
Linux
6.8.0-example
x86_64
```

The version string above is intentionally illustrative. Your actual values may differ. `x86_64` is an architecture label, not a CPU model or GPU inventory. On an ARM64 Linux environment you may see `aarch64`.

### 9.3 Experiment B — Identify the distribution

```bash
cat /etc/os-release
```

`cat` prints file contents. `/etc/os-release` normally contains distribution or operating-system identification data.

Illustrative excerpt:

```text
NAME="Ubuntu"
VERSION_ID="24.04"
ID=ubuntu
```

Interpret `NAME` as a readable OS name, `VERSION_ID` as a release identifier if present, and `ID` as a machine-oriented identifier. Fields can be absent; do not invent their values. If `/etc/os-release` does not exist, try the documented fallback:

```bash
cat /usr/lib/os-release
```

If neither is available, record the distribution identity as unverified and consult the environment documentation. Do not create or edit either file and do not source unfamiliar files as shell code.

**Reasoning:** `uname -r` describes the running kernel. The metadata file describes the user-space OS environment. Their values need not resemble each other.

### 9.4 Experiment C — Identify Bash

In the known Bash session:

```bash
printf '%s\n' "$BASH_VERSION"
```

Illustrative output:

```text
5.2.15(1)-release
```

Here `printf` formats text, `%s` prints a string, and `\n` adds a newline. `$BASH_VERSION` is a Bash-provided variable. Double quotes preserve its value as an argument; detailed expansion and quoting are covered in later lessons.

A blank or unexpected value outside the intended session does not establish that Bash is absent. Use the environment's instructions to enter an authorized Bash session. `bash --version` can inspect the installed executable's version if available, but does not prove that the calling shell is Bash.

### 9.5 Experiment D — Built-in versus external utility

```bash
type printf
type -P uname
type -P cat
```

Illustrative output on one possible system:

```text
printf is a shell builtin
/usr/bin/uname
/usr/bin/cat
```

Bash's `type` describes how a command is resolved; `-P` performs a PATH search for an executable file. A path can differ across environments. A `type -P` result does not establish what would execute if an alias or function overrides the bare name. If the first result is unexpected, record the configuration difference instead of changing it. Learn the full search rules in lesson 13.

This demonstrates that a command may be implemented inside the shell or supplied as a separate executable. Both can use OS services.

### 9.6 Record and verify

Fill in this table using your actual results. Do not enter the example values as observed evidence.

| Observation | Command | Predicted kind of output | Actual sanitized result | Interpretation |
|---|---|---|---|---|
| Kernel name | `uname -s` | Name | | |
| Kernel release | `uname -r` | Release | | |
| Architecture | `uname -m` | Architecture | | |
| Distribution | `cat /etc/os-release` (or fallback) | OS metadata | | |
| Bash | `printf '%s\n' "$BASH_VERSION"` | Version string | | |
| Built-in/external distinction | `type` examples | Classification/path | | |

Mark each result observed, expected-only or pending. In lesson 04 you will formally learn `$?` for checking exit status; here, note any error messages and do not treat missing output as success. No cleanup is required because the commands do not intentionally create files; keep any notes in the approved learning workspace.

## 10. Environment differences and engineering trade-offs

| Environment | Kernel relationship | What to watch for |
|---|---|---|
| Native Linux | Linux kernel runs directly on the machine | Installed drivers, supported architecture, local configuration |
| Linux VM | Guest Linux kernel runs on virtual hardware | Guest results do not identify the host; resources may be constrained |
| WSL 2 | Linux kernel runs in a managed utility VM on Windows | Windows and Linux paths differ; Linux observations describe the WSL environment |
| Linux container | Processes normally share the kernel of the Linux host/runtime VM | Distribution metadata may differ from the host; utilities can be missing |

For example, a Debian-based container on an Ubuntu Linux host can report Debian metadata while reporting the host Linux kernel release. This does not mean the container boots its own kernel. On Windows or macOS a Linux container runtime may use a Linux VM.

None of these basic commands proves complete isolation, availability of a GPU, installed driver compatibility, or a workload's performance. Verify those requirements separately in later modules.

A full VM often provides a more conventional Linux lab but consumes additional resources. A container can be lightweight yet lack a complete interactive environment. WSL 2 can make Linux command-line learning convenient on Windows, subject to host and guest boundaries. Prefer an existing authorized setup; choose the environment in lesson 02.

## 11. Engineering applications

| Field | Example | Why this lesson matters |
|---|---|---|
| Software/backend engineering | A compiled service fails to launch on another machine | Check architecture, interpreter and library requirements rather than blaming Linux generally. |
| Data engineering | A pipeline script succeeds locally but fails in a different image | Distinguish shell syntax, utility availability and OS packages. |
| DevOps/SRE/platform engineering | A deployment worker behaves differently in CI | Identify image, kernel, shell and execution context before investigating. |
| Machine learning/MLOps | Training fails on an accelerator-enabled worker | Check user-space framework and runtime compatibility separately from kernel and device drivers. |
| Generative AI and AI infrastructure | An inference container uses a different distribution from its host | Distinguish container libraries and runtime from host kernel/device support. |
| Cloud and distributed systems | A service runs on different CPU architectures | Match executable architecture and supported dependencies; measure rather than guess performance. |

### Worked incident: a Bash script fails under `sh`

An engineer wrote a script using Bash-specific syntax and ran it using a `sh` implementation that does not support that syntax.

The system may be healthy; this is an interpreter compatibility issue. Correctly identify the required shell and supported syntax before changing the kernel, replacing the distribution or escalating privileges. Detailed fixes belong in the Bash and portability lessons.

### Worked incident: a GPU is not accessible

A model service runs inside a Linux container but cannot access an accelerator. The distribution name alone cannot tell you the cause. Possible layers include application configuration, user-space libraries, device-driver compatibility, and runtime device access. At this stage, identify the relevant layers and report the uncertainty; do not modify drivers or device permissions.

## 12. Common misconceptions and troubleshooting

| Misconception or symptom | Correct interpretation and safe next action |
|---|---|
| “Ubuntu is the kernel.” | Ubuntu is a distribution built around Linux; inspect kernel and distribution separately. |
| “Bash is the terminal.” | Bash interprets commands; the terminal provides an interface. |
| “All commands are kernel code.” | Commands can be shell built-ins or user-space programs. |
| “Root means kernel mode.” | Root is a credential; its processes normally run in user mode. |
| “Kernel and distro numbers must match.” | Different components have separate versions. |
| `cat` reports a missing os-release file. | Inspect the documented fallback; if absent, record uncertainty. |
| `uname` reports a different kernel than anticipated. | Check the environment type and running kernel; do not infer the host from guest output. |
| Bash version is blank. | Verify you are in the intended Bash session; do not edit shell startup files. |
| `type -P` yields no path. | The executable may be unavailable or not in the search path; do not install random packages. |
| “My command produced output, so everything worked.” | Check status and actual state separately; learn detailed status checks in lesson 04. |

Troubleshooting sequence: stop on unexpected results → confirm environment → identify the responsible layer → inspect only relevant information → check trusted local documentation → reproduce a small safe case → record unresolved differences. Never begin with privilege escalation.

## 13. Independent practice

Complete without copying the guided answers. Consult documentation when needed, but explain results in your own words.

### Beginner

1. Draw five labeled components: hardware, kernel, user-space library, shell and terminal. Explain the role of each.
2. Distinguish a distribution release, kernel release and shell version.
3. Describe the difference between a program and a running process.
4. Explain why a Linux server can work without a graphical desktop.

### Intermediate

5. Trace a command that prints a file, identifying who parses it, who reads data, and who displays the output.
6. In an admitted lab, collect the kernel name, running release, architecture, distribution ID and Bash version. Explain the source of each result.
7. Find one shell built-in and one external executable using safe inspection. Explain why they differ.
8. Given two hypothetical environments with identical distribution metadata but different kernel releases, identify what can and cannot be inferred.

### Advanced within this lesson

9. Draw a user-space/kernel boundary for a Python application reading a dataset. Identify where a library may wrap a system call.
10. Explain why a Debian container on a Linux host may have different OS metadata but the same kernel release as its host.
11. A teammate recommends updating Linux because a script contains syntax unsupported by its selected shell. Evaluate that reasoning and identify a safer first diagnostic.
12. Compare a VM, native Linux and WSL 2 for a beginner command-line lab. State your assumptions and safety constraints without installing anything.

### Independent failure investigation

Choose an invented distribution metadata path on paper and predict what a missing-file error would mean. In a permitted lab, verify a deliberately nonexistent **read-only** path only after confirming it is not a real file in the lab; do not create it or change any system file. Alternatively, analyze the hypothetical failure on paper and mark the live portion pending.

No complete answer key is provided here. Keep an explanation and your own evidence for review.

## 14. Mastery and progression gate

| Required competency | Evidence of mastery |
|---|---|
| Architecture understanding | Correctly labeled diagram, with user and kernel execution separated |
| Version separation | Correct classification of each observed or illustrative value |
| System-call reasoning | Explain a read operation, permissions and result without treating the command as kernel code |
| Shell understanding | Distinguish shell, terminal, built-in and external executable |
| Distribution judgment | Explain ecosystem and compatibility differences without unsupported assumptions |
| Practical inspection | Independently run the required read-only examples in the admitted lab and interpret results |
| Safety and evidence | No privilege escalation or state changes; no sensitive information disclosed; untested results marked pending |

**Proposed lesson check:** All conceptual competencies should be demonstrated correctly; all required live observations must be independently completed before marking the practical portion mastered. A missing environment blocks live mastery, not theoretical learning. Revisit the relevant section and repeat an independent example if an explanation is incomplete.

Do not claim practical mastery simply because you have read the lesson or copied an example. Preserve your results for `Labs/01-terminal-navigation-and-help-scavenger-hunt.md` and the later module assessment.

## 15. Key takeaways and next lesson

Linux is the kernel; a distribution integrates an operating environment around it. Applications and shells normally execute in user space and request kernel services through controlled interfaces. The terminal is an interface, not the shell. The distribution, kernel and shell have independent identities and versions.

Next: [02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md](02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) — establish an authorized, reproducible local Linux environment. The next file is part of the planned curriculum; if it is not yet available, do not invent setup procedures or bypass the admission gate.
