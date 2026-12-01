# 02 — Windows PowerShell, Linux Shells and WSL or VM Options

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `02-windows-powershell-linux-shell-and-wsl-or-vm-options.md`  
**Version:** 1.0  
**Depth:** M — independent foundational mastery; A — awareness; D — deferred implementation.

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](01-terminal-shell-console-and-command-line-interfaces.md) · [Next lesson](03-safe-terminal-usage-sandbox-and-command-help.md)

## 1. Introduction: which environment actually runs your command?

Suppose two engineers type `ls` in terminal windows. One sees a list produced by GNU Coreutils on Linux; the other receives file objects from a PowerShell command on Windows. The names look alike, but the instructions are being interpreted by different shells and may invoke different programs. Their options, output, errors and behavior need not be identical.

This is why learning a shell is not just learning a collection of commands. You must know which operating system, interpreter, utility implementation and filesystem are involved before you can predict what a command does.

The goal of this lesson is to choose a safe, existing learning environment and understand the differences between those environments. You do not need to replace Windows, buy a new computer, install another operating system or become a system administrator.

### 1.1 Why engineers need this distinction

An application developed on Windows may eventually run in a Linux container. A teammate may use macOS. A build server may use a minimal Linux image with a different shell and utility set. An automation written for Bash may fail when passed to PowerShell, even though both accept text commands. Knowing the environment helps you interpret failures, avoid corrupting data, reproduce experiments and select compatible tools.

## 2. Prerequisites, learning objectives and boundaries

| Prerequisite | Recall before proceeding |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Operating system, application, hardware and local versus remote machine. |
| `08-Operating-Systems-and-Process-Management/` | Kernel, program, process, system call, parent and child, streams. |
| `10-Filesystems-Files-and-Data-Formats/` | Filesystem, absolute and relative paths, file identity, permissions, links, text encoding and line endings. |
| Lesson 01 | Terminal versus shell, built-in versus external command, argument versus option, output versus exit status. |

Recall from Module 02 that LF (line feed) is a newline byte in ASCII-compatible UTF-8 and CRLF contains carriage return plus line feed. Recall from Modules 05 and 06 that RAM and storage are different resources; a virtual machine needs a share of both. These are supporting concepts, not new architecture lessons.

### 2.1 Entry check

Answer in your own words before reading the explanation:

1. Can a single terminal application host two different shells?
2. What does the operating system kernel do for an executing program?
3. Why might a relative path refer to a different file in a different environment?
4. What is the difference between a built-in and an external utility?
5. Why is text printed on the screen insufficient proof of task success?

Check: yes; the kernel manages resources and provides operating system services; the path is resolved against a location and filesystem namespace; a built-in is provided by the interpreter while an external utility is a separate program; output must be checked against input identity, expected results and status. Revisit the relevant prerequisite if an answer is unclear.

### 2.2 Outcomes

After studying this lesson, you can:

- Identify the OS, distribution (if applicable), terminal application, shell and utility family separately.
- Distinguish Windows PowerShell 5.1 from PowerShell 7.x and Bash from Linux and from a POSIX-style shell.
- Explain why aliases and similarly named utilities do not guarantee identical behavior.
- Trace the difference between Unix-style byte streams and PowerShell object pipelines, including native command boundaries.
- Explain native Linux, WSL 1, WSL 2 and an ordinary Linux VM using labeled diagrams.
- Compare usability, compatibility, isolation, CPU/RAM/storage overhead, filesystem visibility and permissions.
- Select one approved primary or fallback route, record versions safely, and explain at least two command non-equivalences.
- Recognize which learning outcomes require later live Bash evidence.

| Depth | Scope |
|---|---|
| M | Route selection, layer distinctions, version and command identity, safe observations, pipeline distinction, path and permission risks, independent explanation. |
| A | WSL architecture, VM resource costs, POSIX portability, macOS/BSD tool differences, native command interoperation. |
| D | WSL/VM installation or conversion, hypervisor internals, advanced shell programming, system service configuration, network administration, container isolation and production hardening. |

This lesson precedes `03-safe-terminal-usage-sandbox-and-command-help.md`. It does not create a workspace. All filesystem-based examples use supplied paper fixtures until the appropriate approved workspace exists. Do not execute examples on personal files merely because the command is read-only.

## 3. Separate the layers: OS, distribution, terminal, shell, utility

### 3.1 Operating system and kernel

An operating system provides an environment for running programs and managing hardware resources. The kernel is the privileged core responsible for tasks such as scheduling processes, managing memory, handling device access and enforcing relevant access checks. User programs request services through operating system interfaces, including system calls.

Linux is the name of a kernel and, in everyday conversation, also a common shorthand for operating systems built around that kernel. A Linux distribution assembles the kernel with user-space programs, libraries, configuration, package tooling and a maintenance policy. Debian, Ubuntu and Fedora are examples of distributions. Their package managers, release schedules and installed utilities can differ. A kernel version alone does not identify the distribution or tool versions.

### 3.2 Terminal application and shell

A terminal emulator displays text input/output and connects to an interactive program, commonly a shell. Windows Terminal, macOS Terminal and graphical Linux terminal applications are terminal applications. Bash, Zsh and PowerShell are command interpreters. A shell parses commands and invokes built-ins or other programs. It does not directly replace the kernel or device drivers.

A terminal profile can launch different interpreters. Opening Windows Terminal does not by itself tell you whether you are in PowerShell, Command Prompt or a Linux shell through WSL. Similarly, a macOS Terminal window can host a different shell from the default.

### 3.3 Utilities

A utility is a program that performs a particular task, such as listing directory contents or reading lines from a file. A utility can be an external executable or be implemented inside a shell. GNU Coreutils supplies many familiar utilities including `ls`, `head`, `tail`, `sort` and `wc`. GNU grep and GNU Findutils are separate projects. The `ps`, `top` and `free` tools in the reference environment come from procps-ng. Not every Linux installation includes all these implementations. A small embedded or container environment may provide other implementations or omit some tools entirely.

| Layer | Linux example | Windows example | macOS example |
|---|---|---|---|
| Hardware | CPU, RAM, SSD | CPU, RAM, SSD | CPU, RAM, SSD |
| OS/kernel | Debian with Linux kernel | Windows / Windows NT kernel | macOS / Darwin-based OS |
| Terminal application | Existing Linux terminal emulator | Windows Terminal | Terminal |
| Shell | GNU Bash | PowerShell | Zsh or selected Bash |
| Command implementation | GNU `ls` executable | `Get-ChildItem` cmdlet | BSD-derived `ls` utility |
| File objects | Linux filesystem objects | Windows FileSystem provider objects | macOS filesystem objects |

These are examples, not mandatory combinations. PowerShell can run on Linux and macOS; a Linux shell need not be Bash. The term BSD refers to Berkeley Software Distribution and related Unix-derived systems and software.

```text
Simplified native execution model (interactive foreground command)

 Human input -> terminal emulator -> selected shell
                                         |
                                  parse and resolve
                                    /           \
                          built-in/cmdlet      external executable
                                    \           /
                          OS interfaces / kernel services
                                         |
                          filesystem, CPU, memory, devices
                                         |
                         output/status -> shell -> display
```

This is a teaching abstraction. Built-ins, PowerShell cmdlets and external processes have different execution contexts; some PowerShell commands can run in-process, and terminal I/O and kernel interfaces are platform-specific.

## 4. Unix-like shells: Bash, Zsh and POSIX-style behavior

### 4.1 What makes these shells useful?

Unix-like shells accept commands, perform shell-language parsing, resolve command names and connect programs with input/output facilities. They can operate interactively or interpret scripts. Their language includes quoting, variables and operators, which will be taught progressively in later lessons.

- **Bash:** Bourne Again SHell, a GNU shell with a large set of features beyond the common POSIX shell language. It is the primary shell for this module.
- **Zsh:** Z shell, another Unix-like shell with its own options, completion and expansion behavior. It is the default shell on modern macOS, but individual configurations can differ.
- **POSIX-style shell:** a shell implementing the relevant standardized command language. POSIX means Portable Operating System Interface. It provides a common baseline for portability, not a guarantee that every Unix-like tool or extension behaves identically.
- **`sh`:** a conventional shell command/interface name. Its actual implementation varies; it might be a separate shell or another shell invoked in a compatibility mode. Do not assume it is Bash.

Bash supports features such as arrays, `[[ ... ]]` conditional syntax, `shopt` (shell option control) and `PIPESTATUS` (an array containing recent foreground pipeline stage statuses). These names are awareness-only here. They are not required by the portable POSIX shell language. Even Bash running in POSIX mode should not be treated as proof that a script has no extensions or runs everywhere. Read the actual interpreter contract and test the required target environment.

| Question | Bash 5.x | POSIX-style shell | Zsh |
|---|---|---|---|
| Can run familiar external programs? | Yes, if installed and accessible | Yes, if installed and accessible | Yes, if installed and accessible |
| Same command-language grammar in every detail? | No; Bash extensions exist | Standardized baseline, implementation details may vary | No; its own extensions and defaults |
| Does using this shell identify the OS? | No | No | No |
| Required by module? | Primary live reference | Awareness, not a second implementation track | Alternative read-only/conceptual route |

Do not switch the system's default shell or edit a shell startup file to match this course. An available version may be older than the reference version; record that difference instead of installing an update.

### 4.2 GNU versus BSD-derived and platform-specific utilities

The shell passes arguments to the resolved utility. The utility decides what supported options mean. GNU `ls` and macOS `ls` both list files, and commonly support `-l` for details and `-a` for hidden entries, but they do not share every option or output convention. GNU-style `--version` and long options cannot be assumed on macOS. Linux can also contain non-GNU utilities. Use local manuals for the actual implementation.

`LC_ALL=C` selects the C locale for a command in Bash when used as a temporary environment assignment. Locale means conventions for text ordering, character interpretation and formatting. The module uses this locale for deterministic GNU examples. A PowerShell session uses its own comparison and culture behavior; the same syntax is not a PowerShell locale-setting command. Lesson 12 explains environment assignments in more detail.

The correct sequence is not “the command name looks familiar, so run it.” It is **identify the interpreter → identify the command implementation → inspect the installed version and help → compare the relevant semantics → use an approved sample → verify**.

## 5. Windows PowerShell and modern PowerShell

### 5.1 What PowerShell is

PowerShell is a command shell, scripting language and automation environment. A cmdlet is a PowerShell command commonly named in a Verb-Noun style, such as `Get-ChildItem` or `Get-Content`. Many cmdlets accept named parameters and return structured .NET objects. .NET is the runtime and library ecosystem on which PowerShell is built. Objects have properties (named information) and methods (operations associated with the object). This lesson uses properties conceptually and does not require programming them.

Windows PowerShell 5.1 is the Windows-only edition built on .NET Framework. PowerShell 7.x uses modern .NET and is available for supported Windows, Linux and macOS environments. Both can exist on the same Windows computer. Their executable names are typically `powershell.exe` and `pwsh` (`pwsh.exe` on Windows). Exact installation, module compatibility, encoding defaults and native argument handling depend on version and platform. Do not migrate, install or update during this lesson.

| Dimension | Windows PowerShell 5.1 | PowerShell 7.x |
|---|---|---|
| OS support | Windows | Cross-platform on supported OS versions |
| Runtime | .NET Framework | Modern .NET |
| Command model | Cmdlets, objects, functions, aliases, external programs | Same general model, evolved features and compatibility |
| Executable name | `powershell.exe` | `pwsh` / `pwsh.exe` |
| Compatibility | Windows-specific modules and legacy behavior | Some modules and native/encoding behavior differ; verify individually |
| Role here | Existing Windows fallback | Existing fallback; not a replacement for Bash mastery |

Command Prompt (`cmd.exe`) is another Windows interpreter, not PowerShell. Do not enter a PowerShell command in Command Prompt or paste Bash syntax into PowerShell merely because the terminal window looks the same.

### 5.2 Cmdlets, providers and aliases

A PowerShell provider presents a resource as a navigable namespace. The FileSystem provider represents files and directories; other providers may represent different resources. `Get-Location` reports the current PowerShell location, not necessarily a physical filesystem directory. A file command must be used in the FileSystem provider and target a known approved file. `Get-ChildItem` lists child items in the selected provider; `Get-Content` reads contents in that provider.

An alias is a short alternate name resolved by the shell. In some PowerShell sessions `ls` resolves to `Get-ChildItem` and `cat` to `Get-Content`. These aliases are not promised on every platform or configuration. On Linux PowerShell, `ls` may instead resolve to a native executable. Functions and aliases can shadow other commands. Use `Get-Command` to inspect the actual resolution and specify the documented command name, rather than assuming an alias.

Example (paper trace only): typing `ls -la` in Bash normally supplies a combined pair of short options to the GNU `ls` program. Typing the same expression into PowerShell might resolve to `Get-ChildItem`, whose parameter grammar is different; it may reject the parameter or behave differently in another configuration. The intended PowerShell listing uses `Get-ChildItem` with its own documented parameters. Do not test unsafe analogies on a real directory.

The two languages also differ in variable, quoting and error-handling syntax. Bash `$$` represents the invoking shell's PID in the normal top-level session; PowerShell `$PID` refers to the process hosting the current PowerShell session. These expressions are not interchangeable. Bash `$?` reports a numerical exit status; PowerShell `$?` reports a Boolean success indicator for the last command, and `$LASTEXITCODE` holds a native program's exit code (or applicable script exit code). A cmdlet does not necessarily set `$LASTEXITCODE`. Detailed streams and status handling are taught in Lesson 09.

## 6. Pipelines: byte streams versus structured objects

### 6.1 Unix-like model

Recall that a stream is an ordered flow of information. In the ordinary Unix process interface, a pipe connects one process's standard output (stdout) to another process's standard input (stdin) as bytes. The shell interprets `|` as a pipeline operator. The operating system manages the pipe buffer, and each utility interprets the bytes according to its own input contract. The pipe does not automatically attach filename, numeric type or log-field metadata to the data. A program may choose to emit text, binary records or another serialized format.

```text
Unix-like teaching model

 Program A --> stdout bytes --> OS pipe --> stdin bytes --> Program B
              e.g. 61 70 69 0A             e.g. interpret UTF-8 as "api" + LF

 Program A stderr --------------------------> separate destination (normally terminal)
 Program B status --------------------------> shell status handling
```

Here `61 70 69 0A` are hexadecimal byte values (ASCII-compatible UTF-8 for `api` and LF). The pipe has no inherent knowledge that `api` names a service. The second program must decide how to interpret the input. A successful second command does not prove that the first command succeeded. Lessons 09 and 10 teach status checking and pipe construction.

### 6.2 PowerShell object model

In an ordinary pipeline between PowerShell cmdlets, the next command receives objects (where supported) and can use properties directly. For example, `Get-ChildItem` can emit file or directory objects with properties including names and, for files, length. `Measure-Object` can count the objects it receives. The final display is a representation of results; it is not the underlying pipeline object itself.

```text
PowerShell cmdlet pipeline (simplified)

 Get-ChildItem -> FileInfo / DirectoryInfo objects -> Measure-Object
                  [Name, other properties]           -> measurement object (Count)
                                                              |
                                                        display formatting
```

For a text file, `Get-Content` ordinarily emits one string object per line without the line terminator. The actual behavior depends on provider and options, such as reading raw content. A string is still an object; its presence does not imply that original bytes or separators are preserved. If native executable programs participate, the process-level streams still exist and PowerShell must bridge between its object model and native I/O. Native binary handling, encoding, redirection and errors depend on version and the connection type; PowerShell 7.4 introduced changes to native stdout byte preservation in certain redirection and native-to-native pipeline contexts. Do not assume every PowerShell pipeline preserves arbitrary bytes or that every pipe passes rich objects across executable boundaries.

### 6.3 Worked reasoning: same count in one case, different operation

Use these supplied bytes, not a file on your computer. `\n` below denotes the single LF byte, not two literal characters. Input is ASCII-compatible UTF-8 with no BOM (byte order mark).

| Paper input | Byte sequence | GNU `wc -l` | Default FileSystem `Get-Content` objects | `Measure-Object` Count |
|---|---|---:|---:|---:|
| `api\nworker\n` | 61 70 69 0A 77 6F 72 6B 65 72 0A | 2 | 2 | 2 |
| `api\nworker` | 61 70 69 0A 77 6F 72 6B 65 72 | 1 | 2 | 2 |
| empty file | no bytes | 0 | 0 | 0 |

The first row contains two LF bytes and two text records. The second contains only one LF byte but still two text records, the last being unterminated. `wc -l` counts LF/newline characters, whereas `Measure-Object` without a property or line-count option counts emitted objects. These counts answer different questions. This is a calculated paper comparison [C/S]; PowerShell behavior is a documentation-supported expectation [D], not a recorded learner observation.

Engineering lesson: define the metric before using it. If your data pipeline requires newline-terminated records, an object count alone does not validate that requirement. If you need the number of file objects rather than lines in a displayed table, parsing the display is also the wrong method.

## 7. Native Linux, WSL and virtual machines

### 7.1 Native Linux

Native Linux means the computer is running a Linux-based OS directly as its host OS (rather than the learner's Linux environment being hosted by Windows or another OS). Linux processes use the host kernel and available hardware via OS interfaces. An already available supported native Linux system is the most direct route for the selected Bash/GNU curriculum. This does not make every system path safe, or guarantee GNU utilities are installed. Work as an ordinary user, not root.

```text
Physical hardware
       |
Linux host kernel + distribution
       |
Terminal application -> Bash -> GNU or other installed utilities
       |
Approved private local filesystem (only after Lesson 03)
```

### 7.2 Windows Subsystem for Linux (WSL)

WSL is Microsoft's facility for running Linux environments alongside Windows. It is not simply a terminal appearance or a Bash alias. Windows remains the host OS. The Linux distribution supplies user-space programs, while the way Linux interfaces are provided depends on the WSL architecture.

**WSL 1:** provides a compatibility implementation of Linux system-call interfaces over Windows rather than running the Linux kernel inside the WSL 2 managed VM. Compatibility is not complete; some Linux programs and kernel-dependent features can behave differently or be unsupported. It can have advantages for certain workloads accessing Windows files, but that does not authorize host-mounted file practice.

**WSL 2:** uses an actual Linux kernel inside a lightweight managed virtual machine. Linux user-space programs interact with the Linux kernel. Microsoft manages much of the VM lifecycle and integration with Windows. This provides broader Linux system-call compatibility, not identical behavior to every physical Linux deployment. CPU, RAM, disk and filesystem access still depend on configuration and workload. WSL 2 distributions can share the underlying managed VM architecture; do not assume each distribution constitutes an independent security VM.

```text
Simplified WSL 1 model                 Simplified WSL 2 model

Windows host                           Windows host
    |                                      |
Linux user-space distro                Managed VM infrastructure
    |                                      |
Bash + utilities                       Linux kernel
    |                                      |
Linux API compatibility layer          Linux user-space distro
    |                                      |
Windows kernel services                Bash + Linux utilities
    |                                      |
Hardware                                Virtual resources -> host hardware

Both can provide Windows integration and host filesystem access.
Arrows show conceptual dependency, not every internal component.
```

A Windows terminal profile can launch an existing WSL distribution. When that happens the shell inside the distribution is a Linux interpreter, even though the terminal UI belongs to Windows. A different profile might launch Windows PowerShell. Identify the running interpreter and distribution; never infer them from the window title alone.

### 7.3 A conventional Linux virtual machine (VM)

A virtual machine presents virtualized computing resources to a guest OS. The physical machine and its OS are the host; the OS in the VM is the guest. A hypervisor is software or a system layer managing virtual machines and the mapping of virtual resources to physical hardware. You do not need to understand hypervisor implementation now.

```text
Physical machine: CPU / RAM / SSD
               |
Host environment + virtualization layer
               |
Virtual CPU / memory / disk / network device
               |
Guest Linux kernel + distribution
               |
Terminal -> Bash -> installed utilities
               |
Guest private local filesystem

Possible integration edges (configuration dependent):
Guest <--> shared host folders / clipboard / mounted devices / network
```

An ordinary Linux VM can offer greater configurability and separation than an integrated WSL environment, but the guest is not automatically isolated from all host files, networks or clipboard contents. A hypervisor configuration, shared folders, device passthrough, network connectivity and permissions determine the actual boundary. A VM snapshot may help recover a guest state, but is not a substitute for an independent backup, authorization or privacy controls. Do not change hypervisor settings without the owner's approval.

### 7.4 Resource trade-offs

Native execution avoids the additional guest-OS layer of a VM. WSL 2 and conventional VMs consume memory, storage and compute resources for their Linux environments. The exact usage is workload and configuration dependent. For example, on a hypothetical host with 8 GiB of RAM, a guest actively consuming 2 GiB accounts for part of the physical memory budget; subtracting 2 from 8 gives 6 GiB before host OS use and other allocations are considered. This is an illustrative budget [C], not a recommendation for VM allocation or a measurement of your computer. A dynamic memory system may change allocations. Do not change memory limits, create a VM or run a stress test to confirm this lesson.

A virtual disk also occupies host storage, which can grow depending on its format and usage. A guest's reported free space is not proof that the host has enough free space. Later Module 15 teaches virtualization and resource isolation; Module 17 teaches performance diagnosis.

## 8. Filesystem and permission boundaries

### 8.1 Paths describe a namespace

| Paper path | Environment | Meaning |
|---|---|---|
| `/home/learner/cli11.example/data/labels.txt` | Linux | An illustrative absolute Linux path; not a real target to type. |
| `C:\Users\learner\cli11.example\data\labels.txt` | Windows | An illustrative drive-qualified Windows path. |
| `/mnt/c/Users/learner/...` | WSL with default-style C-drive mount | A path into the Windows host's filesystem, not a private Linux fixture. |
| `/Users/learner/...` | macOS | An illustrative macOS home-directory path. |
| `data/labels.txt` | Approved sample workspace | A relative path resolved from the current filesystem location. |

`/` is a directory separator and Linux root when alone; `\` is the conventional Windows path separator (many Windows PowerShell filesystem commands also accept `/` in suitable paths). A colon after a Windows drive letter denotes its drive. The ellipsis in the table means omitted path components; these paths are conceptual only. `ROOT` in this curriculum denotes the recorded private physical workspace, not a literal directory name or the OS root.

Under WSL 2 the Linux filesystem and mounted Windows drives are distinct environments with different access and performance characteristics. WSL can expose Windows drives, commonly under `/mnt/c` and similar mount points. Linux files may also be accessible through supported Windows integration. The curriculum requires an approved private Linux filesystem, not a Windows drive mount, network drive or shared folder. WSL 1 also supports Windows filesystem integration. Never inspect personal host directories to prove this point; reason from the diagram instead.

### 8.2 Permissions are enforced by the actual environment

Linux commonly uses owner/group/other mode bits, with additional possible access-control rules. Windows uses its own identity and access-control system, including ACLs (access control lists). An ACL describes permissions associated with identities. WSL access to a mounted Windows filesystem can depend on Windows permissions, mount options and optional Linux metadata. Linux permission bits displayed for a Windows-mounted file are not necessarily equivalent to a native Linux filesystem mode; they do not override Windows authorization. macOS supports Unix-style permissions and additional ACLs. `chmod` and Windows `Get-Acl` are not interchangeable operations.

Case sensitivity, file naming restrictions, link behavior, path resolution and encoding can differ by filesystem and settings. For example, native Linux filesystems commonly distinguish `Report.txt` from `report.txt`; Windows filesystems commonly provide case-insensitive lookup by default, with exceptions; macOS volumes can be case-sensitive or case-insensitive. Never create a collision to test this on personal data.

### 8.3 Safety boundary versus convenience

A disposable directory is a teaching boundary, not an enforced security sandbox. A command with permission to traverse outside it may do so. A VM can have shared folders, a clipboard bridge, mounted host devices and network access. WSL can invoke Windows programs and access host mounts according to configuration and permissions. Therefore:

- Use only an approved ordinary-user environment, existing native Linux, existing WSL 2 Linux home filesystem or existing approved Linux VM.
- Avoid shared, synced, host-mounted, network and production locations. Do not access confidential files or other users' data, even for a read-only demonstration.
- Do not change WSL automounts, VM settings, ACLs, Windows security policies, shell startup files, partitions, firmware or the default shell here.
- If you cannot verify the workspace boundary or the required privileges, choose paper exercises and document the missing evidence. Lesson 03 provides the safe workspace setup.

## 9. Choose a learning route

| Route | Usability | Compatibility with primary exercises | Isolation / resource consideration | Decision |
|---|---|---|---|---|
| Existing native Linux | Direct if already familiar | High with Bash 5.x and verified GNU utilities | Direct host access; no separate VM guest | Preferred when already available and approved |
| Existing WSL 2 | Convenient on Windows | High for matching Linux user-space tools; check actual environment | Managed VM overhead; Windows mounts and interop expose host resources | Preferred Windows route if already available and approved |
| Existing WSL 1 | Convenient if already installed | Some foundational commands may work; verify compatibility | Compatibility architecture, not WSL 2 VM; host access | Awareness or approved provisional route; do not convert |
| Existing approved Linux VM | Separate guest OS | High if correct Bash/GNU environment | Configurable separation; guest CPU/RAM/storage and integrations | Valid primary route if already available |
| Windows PowerShell 5.1 or 7.x | Convenient for Windows learners | Conceptual and read-only alternatives; different language | Native Windows access, no Linux isolation | Fallback; later live Bash evidence required |
| macOS Terminal | Convenient on Mac | Many familiar operations; BSD and shell differences | Native host access; Bash may be older than 5.x | Fallback unless exact approved Linux environment separately available |
| No compatible terminal | Paper exercises accessible | Conceptual traces only | No live command exposure | Record U and arrange authorized live practice later |

```text
START: Is an existing approved environment available?
  |-- Yes: native Linux with verified Bash/GNU? -> primary route
  |-- Yes: Windows with existing approved WSL 2? -> primary route (Linux filesystem only)
  |-- Yes: approved Linux VM with verified Bash/GNU? -> primary route
  |-- Other existing environment (WSL 1, PowerShell, macOS)?
  |       -> document differences; use approved observations and paper traces
  |       -> arrange compatible live Bash practice later if necessary
  |-- None or unknown permissions? -> paper route; do not install or elevate
  |
  v
Record OS, shell, utility family, version, scope, constraints and pending evidence.
Do not proceed to file exercises before Lesson 03 safety preflight.
```

Do not assume the most complex environment is best. Choose the smallest approved environment that meets the learning goal. No purchase or system reconfiguration is required to study this lesson.

## 10. Command cards: identify your existing environment safely

### 10.1 Common contract for every example

The following command cards are optional read-only observations (R), or paper-only examples where labeled. A read-only observation does not intentionally modify files or configuration, although normal OS access bookkeeping, shell history or command resolution caches may change. No elevation, downloads, installs, network connections, arbitrary scripts or mutation commands. Use an already running ordinary-user terminal with trusted standard commands, in a known approved local location, and do not navigate to another location. No sample files are needed in Section 10. No credentials or complete environment, history, process list, username, hostname or private path should be collected. Record only sanitized information. If a command cannot be identified safely, record U and defer until Lesson 03.

Reference Linux profile: Debian GNU/Linux 13, GNU Bash 5.2.37, GNU Coreutils 9.7, GNU grep 3.11, GNU Findutils 4.10.0 and procps-ng 4.0.4; primary learning environment is interactive Bash 5.x with these utility families, not necessarily these exact versions. All version strings below are examples of the reference profile, not your actual versions or statements of the latest releases. Linux kernel and filesystem version vary. Windows cards target Windows PowerShell 5.1 or PowerShell 7.x on Windows unless stated otherwise; macOS cards target the installed zsh/Bash and native tools; results are version- and configuration-dependent. No package manager or repository is required; do not modify one. Locale matters for formatted output; match C locale for deterministic fixture work later.

Budget: use one bounded observation at a time, stop if it takes 10 seconds, requests authorization or installation, exposes private data, produces unexpected output or seems to be running a different program. No broad scans, no unbounded process creation or resource stress. An interrupt such as Ctrl+C applies to an owned foreground command; it is a request, not a guarantee. Do not run any example in an elevated session. If environment identity is uncertain, use paper traces instead. Command blocks omit prompt symbols; do not enter them. No cleanup of files is needed, and no persistent configuration is permitted.

Record `[C/S]` for predicted or supplied results, `[D]` for documented expectations, `[O]` only for your own observations, `[V]` for separately verified reference behavior, `[I]` for hypotheses, and `[U]` for unavailable evidence. Never copy an example output into the observed field. For numerical command status in Bash, use the Lesson 01 immediate-status technique before another command runs. For PowerShell, distinguish `$?` and `$LASTEXITCODE` and read the actual error. Do not reuse a stale status.

### 10.2 Linux / existing Bash: version and command family (R)

**Task:** identify an installed Bash program and the `ls` implementation. Requires an already approved Linux Bash session with trusted GNU utilities. A Bash version command can report the installed program even if the current interpreter is different, so also verify the session type. Working directory: approved current local location; no file operand.

```bash
printf '%s\n' "$BASH_VERSION"
```

`printf` formats output; `%s` is a string placeholder, `\n` is a newline, `$BASH_VERSION` is Bash's version variable and double quotes retain its value as one argument. In an actual Bash session this normally prints a version string. It is not a universal shell identification test and should not be run in PowerShell. If the value is empty or unexpected, stop and document it. Expected output [S] in the reference Bash begins `5.2.37`. Successful printing normally returns 0, not proof that every command is compatible.

```bash
bash --version
```

`bash` resolves to the named program; `--version` requests version information. In the reference profile the first line identifies GNU bash version 5.2.37. Output includes additional informational lines. This checks the invoked executable, not necessarily the currently running shell. If unavailable or overridden, do not install it. Compare the version with your session observation.

```bash
type -a ls
```

`type` is a Bash built-in that describes how a command name is interpreted; `-a` reports all recognized locations/types for `ls`. It may expose private paths, aliases or functions; if a trusted standard configuration is not established, treat this as paper-only. Sanitize output to type and implementation. If the result identifies an unexpected alias or function, stop rather than execute it.

```bash
ls --version
```

Only use this if `ls` has been identified as the trusted GNU executable. `--version` reports its version, e.g. `ls (GNU coreutils) 9.7` [S] in the reference profile. If the utility does not support the option, consult the applicable local documentation after Lesson 03; do not treat the error as a reason to install or replace it.

Optional distribution identity: use the existing OS's approved system information panel to record the distribution and release, or read known non-sensitive distribution metadata later under the appropriate supervision. Do not inspect arbitrary system directories. The default/login-shell environment variable `SHELL` is not proof of the currently executing interpreter.

### 10.3 Windows PowerShell: version and resolution (R)

**Task:** distinguish the PowerShell version and actual `ls` resolution. Requires a trusted existing PowerShell 5.1 or 7.x session on Windows, ordinary user, no input files, current approved location. Commands below are PowerShell, not Bash. Values and formatting vary.

```powershell
$PSVersionTable.PSVersion
```

`$PSVersionTable` is an automatic variable describing the running PowerShell environment. `.PSVersion` selects its version property. The output is a version object, often formatted with major, minor and other version components. A major version of 5 and minor 1 indicates Windows PowerShell 5.1 in the Windows route; a major version of 7 indicates PowerShell 7.x. Record the exact version you observe, not a sample.

```powershell
Get-Command ls -All
```

`Get-Command` discovers command information; `ls` is the command name argument and `-All` requests all matching commands, not merely the default resolution. Expected [D]: one or more command information objects if the name exists, with type, name and other properties; an error if unavailable. Do not assume the result is an alias or a GNU executable; record its actual type without revealing paths. Discovery can depend on installed modules, command configuration and platform. If an unknown command appears, do not invoke it.

```powershell
Get-Command Get-ChildItem
```

Checks the named listing command without listing files. In a standard PowerShell environment it resolves to the FileSystem-capable cmdlet (the cmdlet supports multiple providers). If missing or shadowed, stop and defer. No claim that this reports every command of that name without `-All`.

```powershell
Get-Location
```

Reports the current provider location. It is not identical to Bash `pwd -P` (physical path resolution). Do not disclose your private path. If you are not in an approved FileSystem location, no fixture commands are permitted. Read the error instead of trying elevated permissions. On success, `$?` normally reports `True` immediately after the cmdlet; errors can affect it, and the native exit code is a separate concept.

### 10.4 Existing WSL: listing installed distributions (R)

**Task:** determine whether an already installed WSL distribution uses version 1 or 2. Requires Windows, an existing WSL installation and an approved ordinary-user Windows PowerShell session. Do not run the following command inside the Linux shell or if WSL is unavailable. No fixture file, no distribution launch, no installation.

```powershell
wsl --list --verbose
```

`wsl` resolves to the trusted Windows WSL command-line program; `--list` requests installed distributions; `--verbose` requests additional information including state and WSL architecture version. Confirm command identity with the local approved environment first. Output commonly has NAME, STATE and VERSION columns, with a default-distribution marker. Paper example [S]:

```text
  NAME              STATE      VERSION
* ExampleDistro     Stopped    2
```

This example does not identify an installed distribution. A `2` in VERSION identifies the WSL architecture, not the distribution release or Bash version. `Stopped` describes its state; do not start or reconfigure it solely for this observation. If the command is absent, errors or offers installation, stop, decline and use the fallback. Native `$LASTEXITCODE` can record the immediate process status; it is not a substitute for checking the VERSION column. Redact actual distribution names if necessary. No cleanup or system changes required.

### 10.5 Existing macOS: shell version (R)

Use only a known trusted macOS Terminal session. The default shell is commonly zsh, but inspect the existing profile rather than assume. No files or system changes.

```zsh
zsh --version
```

If your selected shell is zsh, this queries the installed zsh executable. The result identifies a version and may include platform information. The query alone does not prove zsh is the current interpreter. If your selected shell is Bash, instead use the Bash version query described earlier. Do not assume macOS ships Bash 5.x or GNU Coreutils. A command not found or unfamiliar version is a recorded compatibility gap, not an installation task. Use the existing macOS system information and Activity Monitor interfaces if approved; no host-wide collection or screenshots of private system data.

## 11. Reference command comparison (paper now; approved fixtures later)

The following tables compare intended operations, **not mechanically equivalent commands**. Each file-based row is paper-only during Lesson 02. For later optional use, complete Lesson 03, establish the appropriate case G root and verify the exact named regular files/directories, ownership, absence of links, data bounds and actual command implementation. The primary examples assume Debian/GNU Bash profile from Section 10; PowerShell rows assume FileSystem provider on Windows 5.1 or 7.x with the same trusted LF fixture, and macOS rows assume existing native BSD-derived tools under the selected shell. The native PowerShell/macOS alternatives require local help and compatibility verification; no installation or mutation is part of this comparison. Status: GNU tools ordinarily use 0 on success, with command-specific nonzero errors (grep distinguishes no match from error); PowerShell cmdlets emit objects and errors, with Boolean success context, not a universal GNU-style status. Observe and record actual statuses later under the corresponding lesson. If output is unexpected, stop and check identity, location, input, version, locale and permissions. Limits: one observation at a time, max 20 displayed fixture lines, ≤16 KiB per file, ≤64 files/2 MiB total, ≤3 search levels, stop after 10 seconds; no recursion, no host scans, no privilege elevation. No intended file changes, so no file cleanup required.

### 11.1 Identity, navigation and inspection

| Task | Bash/Linux | Windows PowerShell | macOS |
|---|---|---|---|
| Shell version | `bash --version` | `$PSVersionTable.PSVersion` | `zsh --version` or `bash --version` |
| Current location | `pwd -P` | `Get-Location` | `pwd -P` |
| Resolve ls | `type -a ls` | `Get-Command ls -All` | `type ls` |
| List fixture directory | `ls -la -- data` | `Get-ChildItem -LiteralPath 'data' -Force` | `ls -la data` |
| First two lines | `head -n 2 -- logs/events.log` | `Get-Content -LiteralPath 'logs/events.log' -TotalCount 2` | `head -n 2 logs/events.log` |
| Last two lines | `tail -n 2 -- logs/events.log` | `Get-Content -LiteralPath 'logs/events.log' -Tail 2` | `tail -n 2 logs/events.log` |

Explanation:

- `pwd` prints the working directory; `-P` requests a physical path rather than a logical link-based path. `Get-Location` reports a provider location. `type` inspects the shell's command resolution; available output and options vary in zsh and Bash.
- `ls` lists entries; `-l` requests detailed metadata, `-a` includes hidden entries (including `.` and `..` in typical GNU output); `--` terminates options for these GNU utilities. The operand is `data`, the known fixture directory. In PowerShell `-LiteralPath` passes the path without wildcard expansion by the cmdlet; `-Force` here includes normally hidden items, not an authorization bypass. Output formatting and hidden-item semantics differ, including the treatment of `.` and `..`.
- `head` and `tail` print the beginning or end; `-n 2` selects two lines. PowerShell `-TotalCount 2` and `-Tail 2` select at most two line objects from the beginning/end of the text file. The file is the explicit relative operand; single quotes preserve the literal PowerShell argument. A string object's rendering is not a byte-for-byte preservation guarantee.

### 11.2 Search, count and sort

| Task | Bash/Linux | Windows PowerShell | macOS |
|---|---|---|---|
| Case-sensitive literal search | `grep -Fn -- 'ERROR' logs/events.log` | `Select-String -LiteralPath 'logs/events.log' -Pattern 'ERROR' -SimpleMatch -CaseSensitive` | Verify native `grep -Fn 'ERROR' logs/events.log` with local manual |
| Count fixture records/newlines | `wc -l < logs/events.log` | `Get-Content -LiteralPath 'logs/events.log' \| Measure-Object` | `wc -l < logs/events.log` |
| Sort text lines | `LC_ALL=C sort data/numbers.txt` | `Get-Content -LiteralPath 'data/numbers.txt' \| Sort-Object` | `LC_ALL=C sort data/numbers.txt` in compatible shell |

Explanation:

- `grep` searches lines; `-F` means fixed string (no regular-expression interpretation), `-n` adds line numbers, `--` ends options, `'ERROR'` is the literal pattern, `logs/events.log` is the sample input. GNU grep status 0 means at least one match, 1 means no matches, 2 indicates error in ordinary use. `Select-String` produces match information objects; `-Pattern` selects the pattern, `-SimpleMatch` requests literal matching, and `-CaseSensitive` requests case sensitivity. Match object formatting, culture/Unicode comparison details and error conventions need not match GNU grep.
- `wc -l` counts newline characters. `<` is Bash input redirection, supplying the file to stdin; it does not modify the input. In the PowerShell expression, `|` sends the line string objects from `Get-Content` to `Measure-Object`, which counts incoming objects. Do not replace one with the other without specifying the desired metric.
- `sort` compares text lines using the selected locale. `LC_ALL=C` is a command-local environment assignment in Bash, not a permanent change. `Sort-Object` sorts PowerShell objects; here the inputs are strings, not automatically numbers. Ordering can depend on culture and case rules. Never assume text sort is numeric sort. Lesson 08 teaches this distinction.

### 11.3 Own-process, resource and permission observation

| Task | Bash/Linux | Windows PowerShell | macOS |
|---|---|---|---|
| Inspect own shell process | `ps -p "$$" -o pid,ppid,stat,comm` | `Get-Process -Id $PID` | `ps -p $$ -o pid,ppid,state,comm` only if locally supported; otherwise Activity Monitor |
| Filesystem capacity | `df -h .` | `Get-PSDrive -PSProvider FileSystem` (reference only; may enumerate drives, use a scoped approved alternative/GUI for live work) | `df -h .` |
| Memory availability | `free -m` | Task Manager Memory panel | Activity Monitor Memory panel; `vm_stat` awareness only if available |
| File access metadata | `ls -l -- data/labels.txt` | `Get-Acl -LiteralPath 'data/labels.txt'` | `ls -l data/labels.txt` |

Explanation:

- `ps` reports a process snapshot. `-p` selects the PID (process identifier), `$$` is the Bash shell PID in the ordinary top-level session, `-o` specifies output fields: PID, parent PID, state and command name. macOS field names and options differ. `Get-Process -Id $PID` selects the PowerShell process by its own identifier and returns a process object. Do not inspect other processes or command lines. This is paper-only until the authorized resource lesson; record sanitized identities later, not raw process or system details.
- `df` reports capacity of the filesystem containing `.` (current directory); `-h` selects human-readable sizes with implementation-defined display conventions. It is not directory size. `Get-PSDrive -PSProvider FileSystem` lists drives associated with the provider, not the same kernel filesystem accounting; it may reveal or touch remote/provider resources, so do not run it for this lesson. `free -m` reports memory/swap using mebibyte units under procps-ng; a mebibyte is 2^20 bytes. It is not a measure of GPU memory. Task Manager and Activity Monitor have their own categories and units. Never equate these metrics without checking definitions, host/guest scope and observation time.
- `ls -l` displays Unix-style file metadata; `Get-Acl` returns security descriptor information, potentially including account identities. Do not print or collect actual personal ACLs; use the paper comparison and later sample-only observations. `-LiteralPath` avoids wildcard processing by the cmdlet. Neither command changes permissions. Mode bits and ACLs are different data models. Detailed interpretation is Lesson 13.

These resource commands are not required for Lesson 02 execution; they prepare you to recognize platform differences when you reach Lessons 13–15. A Mac usually has no procps-ng `free` utility by default; use supported native tools, not a package installation to force the Linux example to work.

## 12. Worked case G: compare outcomes without running filesystem commands

The module's guided case G is the authoritative sample data. Here is its complete eight-line synthetic log, using ASCII-compatible UTF-8, LF line endings and a final LF. It is supplied data [S], not a log from any real service.

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

The five fields are time, severity, service, illustrative status code and latency in milliseconds. The vertical bars inside the file are data delimiters, not shell pipe operators. This fixture contains no embedded newline fields, quoted delimiters or private data. Do not substitute real logs or manually create files before the sandbox lesson. The supplied `data/numbers.txt` has four LF-terminated records:

```text
2
10
2
1
```

### 12.1 Predict the results

Using the Section 11 reference commands as paper traces:

| Task | Expected result [C/S] | Why |
|---|---|---|
| First two lines | 09:00 INFO api; 09:01 ERROR worker (complete lines below) | Position in the log |
| Last two lines | 09:06 ERROR worker; 09:07 WARN db | Last two records |
| Literal uppercase ERROR | Lines 2, 5, 7 | Exact case-sensitive literal occurrence |
| GNU newline count | 8 | Eight records each ending with LF |
| PowerShell default line-object count | 8 [D/C] | Eight strings expected; not an identical operation |
| GNU C-locale string sort | 1, 10, 2, 2 | Text comparison, not numerical magnitude |
| Numeric ordering for contrast | 1, 2, 2, 10 | Compare numbers; no new command required here |

Expected GNU `head` result:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
```

Expected GNU `tail` result:

```text
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

Expected GNU `grep` output (line number and colon preceding each matching line):

```text
2:09:01|ERROR|worker|503|80
5:09:04|ERROR|api|500|45
7:09:06|ERROR|worker|502|60
```

Expected GNU C-locale `sort` output:

```text
1
10
2
2
```

Expected PowerShell `Select-String` semantic result [D/C]: three match information objects corresponding to lines 2, 5 and 7. Do not promise the exact screen formatting; it depends on the object display and path. For `Sort-Object`, the inputs are strings; the exact order must be verified for the local culture/comparison semantics rather than inferred from GNU output. For this exercise compare string-vs-number intent, not platform-universal sort order. No PowerShell, macOS or WSL execution is implied by these predictions.

### 12.2 Independently cross-check

Read the supplied log manually and number each record starting at 1. Underline the uppercase `ERROR` strings. Count eight LF terminators according to the fixture contract. Compare the four number strings character by character: `1` sorts before `10` because it is the shorter prefix; both begin with `1`, which precedes `2` in the C locale. Check that the input values are preserved and no data has been dropped. All of this is manual evidence [C/S], not live observation. Later use the actual case G files and verify per-command output and status in the appropriate lesson.

## 13. Practical activities and diagnostic reasoning

### Activity A — environment inventory (M)

Choose one route from Section 9. First write a prediction: OS, distribution if applicable, terminal application, active shell and expected utility family. If your environment is approved, perform only the corresponding Section 10 read-only checks, one at a time. If not, use the following paper profile and mark actual observations U.

| Field | Example profile [S] | Your evidence (fill in learning-notes.md) |
|---|---|---|
| Host OS | Windows | |
| Execution route | Existing WSL 2 | |
| Guest/distro if applicable | Debian GNU/Linux 13 | |
| Terminal application | Windows Terminal | |
| Active shell | Bash 5.2.x | |
| Utility family/version | GNU Coreutils 9.7 | |
| Filesystem boundary | Approved Linux-local private home, setup pending Lesson 03 | |
| Privilege and authorization | Ordinary user, approved environment | |
| Locale | C locale required for later reference output | |
| What is unverified? | Actual shell, tools and boundary until checked | |

Deliver an own-words explanation of the layers and at least one actual version observation [O] if available. Use U for unavailable evidence. Never fill the right-hand column with invented system details. A route record is not a learner's proof of Bash proficiency.

### Activity B — compare two non-equivalences (M)

Write the intended task, the two command families and why their behavior is not automatically identical. Choose two different pairs, for example `ls` alias vs GNU executable; `wc -l` vs object count; `Get-Location` vs `pwd -P`; `ls -l` vs `Get-Acl`. Use the supplied examples to predict differences, then explain how you would verify them in a later approved case. Do not run fixture-dependent commands now.

### Activity C — architecture trace (M/A)

Draw the host, execution environment, interpreter, utilities and filesystem boundary for a Windows host with an existing WSL 2 distribution. Draw the corresponding WSL 1 path and ordinary VM path. Label which has a Linux kernel, where Windows files may be exposed and which route you would select. Explain why no system changes are required at this point.

### Activity D — diagnose before trying again (M)

| Symptom or scenario | Reasoned response |
|---|---|
| `ls -la` fails in a Windows Terminal tab. | Determine active shell and command resolution; it may be a PowerShell alias. Do not blindly change flags or launch an elevated shell. |
| `ls --version` is rejected on macOS. | GNU-specific version option may not exist. Check installed utility and local manual. Do not install GNU tools to make this test pass. |
| WSL listing shows VERSION 1. | Recognize WSL 1; record compatibility limitation and use approved paper/fallback practice if needed. No conversion. |
| WSL working location is under `/mnt/c`. | Host-mounted Windows filesystem; do not use it for sample writes or scans. Stop and choose approved Linux-local workspace later. |
| VM guest can see a shared host folder. | Configuration crosses intended boundary; do not access it. Ask authorized owner for an approved environment or use paper. |
| `Get-Content` and `wc -l` counts differ by one. | Check trailing newline, input identity, encoding, line-object behavior and statuses; the two metrics differ. |
| Bash executable version is correct but current interpreter is different. | Installed executable identity is not session identity. Record both and use only the designated route. |
| WSL tool offers installation or a command needs admin privileges. | Decline. Record U, use conceptual alternative; setup and administration are deferred. |
| Resource observations differ between guest and host. | They can represent different accounting domains; do not claim a memory leak or shortage from one observation. |

In your journal, record one predicted failure, possible cause [I], safe verification step and stop condition. Do not deliberately induce a failure on the host or access an unknown file.

## 14. Engineering relevance, trade-offs and misconceptions

| Discipline | How this lesson transfers |
|---|---|
| Software Engineering | Reproduce development commands across developer machines and CI runners; separate shell language from utility behavior. |
| Data Engineering | Identify record-count semantics, encoding and locale differences before comparing file transformations. |
| Backend Engineering and Distributed Systems | Distinguish the host OS from a service runtime environment; interpret logs and process observations in the right context. |
| DevOps, SRE and Platform Engineering | Specify supported execution environments, versions and permission boundaries rather than assuming scripts run everywhere. |
| Machine Learning and Deep Learning Engineering | Record the interpreter, host/guest execution scope and dependencies for reproducible experiments. |
| MLOps and ML Platform Engineering | Define command and artifact contracts across training and deployment environments; avoid hidden tool differences. |
| Generative AI and LLM Engineering | Choose a compatible inference/development environment and preserve correct input/output interpretation. |
| AI Agent and Agentic AI Engineering | A tool action needs an explicit interpreter, command implementation, argument contract, authorized filesystem and resource boundary; same-name commands are not equivalent. |
| AI Infrastructure Engineering | Interpret CPU, memory and storage measurements in the correct host/guest scope; reserve GPU and cloud resource work for later modules. |
| Full-Stack AI Engineering | Keep local shell tooling compatible with build and deployment targets without imposing a single host OS on everyone. |
| AI Solution Engineering and Architecture | Document compatibility assumptions, evidence, operational constraints and risks before recommending a customer deployment. |

A familiar CLI can be convenient without being portable. Native Linux is direct for GNU examples but still requires permission checks. WSL offers Windows integration but that integration creates host-access boundaries to manage. A VM offers configurable separation at additional resource and management cost. PowerShell object pipelines can avoid fragile text parsing within compatible cmdlets, but are a different execution contract from Unix byte-oriented tools. Choosing an environment is an engineering decision based on requirements, not an argument about which OS is universally better.

Common misconceptions to correct:

- “Windows Terminal is PowerShell.” A terminal can host several interpreters.
- “Linux is Bash.” Bash is a shell; Linux is a kernel/OS family shorthand.
- “Every Linux command works everywhere.” Shell syntax, utilities, versions and filesystem semantics differ.
- “`sh` must be Bash.” The implementation may be different.
- “A PowerShell alias is the GNU program.” Resolution and parameters differ.
- “Objects on screen are the raw pipeline data.” Formatting is a view of the object; the pipeline contract is distinct.
- “All PowerShell pipes always pass rich objects.” Native executable boundaries have stream and conversion rules.
- “WSL 2 is a secure sandbox by default.” Host integration and permissions may expose host resources.
- “A VM always isolates files.” Sharing and network configuration matter.
- “Using a fallback is a failure.” Conceptual work is valid when labeled; live Bash competency remains a separate requirement.

## 15. Knowledge assessment and mastery gate

Attempt the questions without reading the answers. Explain the reason for each conclusion, not just the correct term.

### 15.1 Formative assessment

1. Explain the five layers of a typical terminal-based command execution environment.
2. What is a Linux distribution, and why is a distribution version not the same as a Bash version?
3. Distinguish Windows PowerShell 5.1 and PowerShell 7.x without assuming one replaces the other.
4. Why is Bash not interchangeable with every POSIX-style shell or zsh?
5. What might `ls` resolve to in PowerShell? How would you check?
6. What crosses a conventional Unix process pipe? What crosses an ordinary cmdlet-to-cmdlet PowerShell pipeline?
7. A file contains `api\nworker` with no final LF. Explain the two counts in Section 6.3.
8. How do WSL 1 and WSL 2 differ at the kernel/compatibility-layer level?
9. Why is an existing VM not automatically an isolated security boundary?
10. Why is `/mnt/c` not an approved Linux-local fixture location for this module?
11. Why might `ls --version` or `free -m` be unsuitable on macOS?
12. What should you do if WSL is absent or a command requests elevation?
13. Which exact fields must be recorded when comparing results across environments?
14. Explain why a displayed file count is insufficient proof of a correct data transformation.

### 15.2 Answer guide

1. Hardware, OS/kernel, terminal emulator, shell, resolved command/program (with filesystem/resources and output paths). Distinguish dependencies from the chronological user-input flow.
2. Kernel plus user-space programs, libraries, configuration and package/maintenance policy. Bash is a separately versioned shell.
3. 5.1 is Windows-only on .NET Framework; 7.x is modern cross-platform PowerShell on .NET, with compatibility and behavior differences.
4. Bash has extensions, zsh has separate language behavior, and POSIX defines a baseline, not every implementation or option.
5. An alias, function, cmdlet through an alias or native executable depending on configuration. `Get-Command ls -All` inspects candidates; do not infer from a name.
6. Bytes through ordinary Unix process streams; objects in normal PowerShell cmdlet pipelines, with native-command boundary caveats.
7. GNU `wc -l` counts one LF; normal PowerShell line reading emits two string objects, so object count is two. Both require matching input assumptions.
8. WSL 1 implements Linux compatibility interfaces over Windows; WSL 2 runs a Linux kernel in a managed VM.
9. Shared folders, clipboard, mounted devices, network and actual permissions may cross the boundary.
10. It normally refers to a mounted Windows drive, not the approved private Linux filesystem; host data may be exposed.
11. Native tools may be BSD-derived, GNU options may not exist and procps-ng `free` is not normally present.
12. Stop; do not install, elevate or change system configuration. Choose approved paper/fallback route and record unavailable evidence.
13. OS, distro/release where relevant, active shell/version, resolved command/utility version, filesystem/provider, cwd role, input identity/encoding/line endings, locale, privileges, expected and observed results/status, limitations.
14. Count semantics and input identity matter; verify the actual task invariant and status and distinguish formatted output from objects/bytes.

### 15.3 Mandatory roadmap mastery assessment (3/3)

| Gate | Independent task | Pass condition |
|---|---|---|
| 1 | Explain WSL 1, WSL 2, native Linux and a conventional Linux VM; select an existing safe WSL 2 route on Windows without installing or converting anything, or choose an appropriate fallback. | Correct kernel and host/guest distinction, explicit host filesystem and sharing risk, no privileged changes. |
| 2 | Compare byte streams and object streams using the unterminated-line example, and explain two distinct command non-equivalences. | Accurate counts, native boundary caveat, command semantics and error differences; no universal equivalence claim. |
| 3 | Identify your own route, shell/version and utility family using authorized read-only observation, or document unavailable observations and provide a safe documented/paper route analysis. | Correct layer classification, suitable evidence labels, safe boundary and explicit live-practice gaps; do not mark unobserved live competence as passed. |

Score each according to the module's 0–2 rubric: 0 cannot explain/do; 1 needs guidance; 2 independent explanation with reasoning and appropriate evidence. All three tasks must pass independently (3/3, each score 2) for conceptual Lesson 02 mastery. Every safety requirement is mandatory. An approved paper route can demonstrate conceptual route-selection reasoning, but live Bash tasks are separately pending until observed in the correct environment. Do not mark full Module 11 or dedicated Linux stage readiness from this lesson alone.

If a task fails, revisit the relevant section, write the misconception in `learning-notes.md`, retry with a fresh paper scenario or a safe authorized observation, and record the outcome. Do not bypass a safety boundary to improve the score.

### 15.4 Completion checklist

- [ ] I distinguish OS/kernel, distribution, terminal, shell and utility.
- [ ] I explain PowerShell 5.1 vs 7.x and Bash vs POSIX-style shells and zsh.
- [ ] I can inspect command identity in the selected environment or document why I cannot.
- [ ] I can compare byte and object pipelines and explain two non-equivalences.
- [ ] I can explain WSL 1 vs WSL 2 vs native Linux vs a conventional VM.
- [ ] I understand Windows mounts, shared folders, clipboard and access-control risks.
- [ ] I selected an approved route without installation, elevation or configuration changes.
- [ ] I completed the paper case G predictions and distinguished them from observations.
- [ ] I recorded my route, versions, evidence, constraints and pending practical tasks.
- [ ] I passed the three conceptual mastery tasks independently and did not fabricate live evidence.

## 16. Summary and next learning step

Remember that shell commands depend on the execution environment. Windows PowerShell, PowerShell 7, Bash and zsh are interpreters, not operating systems. GNU and BSD-derived utilities may use familiar names without identical options. PowerShell's object pipeline and the conventional Unix byte-stream model solve related tasks through different contracts. Native Linux, WSL and VMs offer different compatibility, resource and access boundaries; none excuses unsafe file operations.

For the remainder of Module 11, the primary reference is an already available approved GNU Bash 5.x Linux environment. Keep your fallback and pending evidence explicit. Do not modify the computer to satisfy a study exercise. Later, the dedicated `02-Linux_Fundamentals/` stage expands Linux administration, scripting, package management, networking and operational troubleshooting; Module 15 addresses virtual machines and containers in greater depth.

Complete the Lesson 02 entry in [learning-notes.md](learning-notes.md). Then proceed only when instructed to [03 — Safe terminal usage, sandbox and command help](03-safe-terminal-usage-sandbox-and-command-help.md). That lesson establishes the safe workspace before filesystem operations begin.
