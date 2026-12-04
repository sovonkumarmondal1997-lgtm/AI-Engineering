# Linux Fundamentals — Prerequisites and Linux Lab Setup

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Stage-Transition/`  
**File:** `prerequisites-and-linux-lab-setup.md`  
**Version:** 1.0

## 1. Purpose and expected outcomes

Before learning Linux commands, you must know which computer you are controlling, what resources and permissions you have, and whether your experiments can be performed without affecting important files or services. This guide helps you verify your Stage 0 knowledge, select a suitable Linux environment, prepare a bounded workspace and decide whether it is safe to begin live practice.

A **laboratory** is an explicitly authorized computing environment used for learning and experimentation. A **sandbox** is a bounded place in which the allowed operations and their possible effects are understood and limited. Neither label guarantees isolation; actual configuration and permissions determine the boundary.

By completing this guide, you should be able to:

- Explain and demonstrate essential prerequisite concepts without merely reciting definitions.
- Distinguish host, guest, distribution, kernel, shell, terminal, account and filesystem.
- Choose an affordable environment compatible with your CPU architecture, operating system and learning objectives.
- Install or reuse a supported Linux environment through trusted procedures, subject to approval.
- Verify your identity, system, tools, resources, network boundary and private practice directory.
- Record limitations, stop conditions and a recovery plan before proceeding.
- Distinguish admission for introductory commands from admission for privileged, multi-host or hardware-specific work.

This file implements the laboratory preparation component of the [learning plan](learning-plan.md). The [Stage 0 transition guide](stage-0-to-stage-1-transition.md) owns the detailed transition assessment. The [safe-command execution policy](../SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) governs all subsequent activities. The [command matrix](../SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) owns the full stage-wide tool inventory. The [documentation register](../SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) owns the complete reference catalog. Use the existing module roadmap if a companion file is not yet available; do not treat its absence as permission to bypass safety controls.

**Learning boundary:** No dedicated GPU, paid cloud account, physical disk repartitioning, dual boot, or production access is needed. This guide establishes readiness, not advanced Linux administration or professional competence.

## 2. Prerequisite verification and remediation

### 2.1 What you should already understand

You do not need to have memorized all Stage 0 material. You need to be able to apply the foundations that affect safe Linux operation. Use the following diagnostic before installing anything. Explain each answer in your own words, then compare it with the expected reasoning in the next section.

| ID | Stage 0 module(s) to reuse | Independent diagnostic |
|---|---|---|
| P1 | `01-Computer-Systems-and-Digital-Literacy/` | Identify the operating system, CPU, RAM and storage in a familiar computer; explain what each does. |
| P2 | `02-Number-Systems-and-Digital-Data-Representation/` | Explain why 1 GiB and 1 GB differ; distinguish storage size from transfer rate. |
| P3 | `04-CPU-Organization-and-Instruction-Execution/` | Explain why an x86-64 program/image may not run natively on an ARM64 CPU. |
| P4 | `05-Memory-Architecture-and-Hierarchy/`, `06-Storage-Devices-and-Data-Persistence/`, `09-Operating-System-Memory-Management/` | Explain why a 2 GB file does not necessarily require 2 GB of RAM to process; distinguish persistent disk and memory. |
| P5 | `08-Operating-Systems-and-Process-Management/`, `12-Programs-Languages-and-Runtime-Foundations/` | Distinguish a program stored on disk from a running process, and kernel from user space. |
| P6 | `10-Filesystems-Files-and-Data-Formats/` | Interpret an absolute path and a relative path; explain why a symlink or mount may lead outside a directory boundary. |
| P7 | `11-Terminal-Shell-and-Linux-Fundamentals/` | Distinguish terminal, shell and command; explain the difference between output and exit status. |
| P8 | `13-Computer-Networks-and-Internet-Fundamentals/` | Explain an IP address, DNS name, port and client/server interaction; explain why network testing needs authorization. |
| P9 | `14-Computer-Security-Privacy-and-Reliability/` | Describe least privilege, backups, software provenance and why real secrets must not be used in practice. |
| P10 | `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Explain host, guest, virtual disk and the difference between a VM and a container. |
| P11 | `17-System-Performance-Measurement-and-Troubleshooting/`, `18-Developer-Workstation-and-Programming-Readiness/` | Describe a baseline, capacity limit and reproducible workspace; propose an evidence-first response to a failed command. |
| P12 | `19-Integrated-Capstone-and-Programming-Readiness/`, `00-Stage-0-Overview/` | Locate prior independent practice and assessment records; explain what remains unverified. |

Revisit `03-Digital-Logic-and-Computer-Building-Blocks/`, `07-Motherboard-Buses-Devices-and-System-Boot/` and `16-GPU-and-AI-Accelerator-Architecture/` when relevant. Deep circuit design, firmware configuration and GPU programming are not new admission examinations. Respect the actual Stage 0 exit requirements if they impose stronger prerequisites.

### 2.2 Expected reasoning

| ID | What a satisfactory explanation demonstrates |
|---|---|
| P1 | CPU executes instructions, RAM holds working data, storage preserves data, OS manages resources and provides program interfaces. |
| P2 | 1 GB = 1,000,000,000 bytes; 1 GiB = 1,073,741,824 bytes. A capacity is a quantity, whereas bytes per second measures a rate. |
| P3 | Instruction set architecture matters; compatible virtualization and native images are preferred, while cross-architecture emulation is a separate capability with overhead. |
| P4 | Programs can read in chunks; process memory depends on workload, implementation, caching and OS behavior, not just file length. |
| P5 | A process is an executing instance with resources and state; ordinary applications run in user space and request kernel services. |
| P6 | `/home/learner` is an absolute Linux path; `notes.txt` is interpreted relative to a directory. A link or mounted filesystem can resolve elsewhere. |
| P7 | A terminal is an interaction interface; a shell interprets commands. Success/failure is signaled through the documented exit status, not merely printed text. |
| P8 | IP addresses identify network-layer endpoints; names may resolve to addresses; a transport port helps identify a service endpoint. A failed test alone does not establish root cause. |
| P9 | Use only authorized identities and targets; minimize privileges; verify provenance; preserve recoverable copies; never expose credentials. |
| P10 | A VM provides virtual hardware and a guest OS; conventional Linux containers share a kernel with their execution host. Integration can expose other resources. |
| P11 | Record observations before changing anything, compare with a known baseline and verify results after an approved change. |
| P12 | Reading is not independent practical evidence; distinguish completed, pending, simulated and observed activities. |

### 2.3 Remediation process

1. Record each diagnostic as `Demonstrated`, `Needs revision`, `Blocked` or `Not assessed`, with the reason and evidence.
2. For an incorrect explanation, reopen the relevant Stage 0 lesson rather than repeating the entire stage.
3. Explain the corrected concept using a different example. For a practical skill, reproduce a small authorized exercise without copying its answer.
4. Resolve safety-critical gaps in identity, path boundaries, authorization, isolation, least privilege and recovery before any live practice. Other gaps can be deferred only when they do not block the next activity and a specific revision plan exists.
5. Carry your evidence into the [mastery tracker](../SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md). Do not invent earlier scores or claim mastery from a self-reported completion date.

**Example:** If you cannot distinguish a guest virtual disk from the host's physical disk, stop before starting any OS installer. Revisit virtualization and storage, draw both layers and identify which storage target the installer will see. Reassess before proceeding.

## 3. Understand the environment before choosing it

### 3.1 The layers of a Linux system

```text
Physical computer (host hardware: CPU, RAM, storage, network)
    └── Host OS / virtualization software
          └── Guest virtual machine (virtual CPU, RAM, disk, NIC)
                └── Linux kernel
                      └── Distribution user space: utilities, services, Bash
                            └── Your terminal session and private lab files
```

The diagram is a conventional VM example. On native Linux there is no guest hypervisor layer. WSL 2 uses a Microsoft-managed Linux VM architecture rather than an independently booted desktop VM. A container is an isolated set of processes sharing its execution host's kernel; on Windows/macOS that kernel may itself run in a VM. The terminal may run on the host while the shell runs inside the guest or a remote Linux server.

| Term | Meaning and why it matters |
|---|---|
| Linux kernel | Manages system resources and exposes system call interfaces. Kernel version affects available features. |
| Distribution | Packaged Linux system with user-space utilities, package management and lifecycle choices. Ubuntu is one distribution. |
| Bash | A shell interpreter. A shell builtin is implemented by the shell itself; many other commands are separate executable files. |
| Terminal | Interface for interacting with a shell or console. Windows Terminal is not itself Linux or Bash. |
| Host | Computer/environment providing the underlying resources; protect its real files. |
| Guest | OS running on virtual hardware; ordinary guest root access still has broad power over guest resources. |
| Hypervisor | Software enabling VMs to use physical resources through virtual hardware. |
| Virtual disk | Guest storage backed by a host file or other provisioned storage. Its growth consumes host capacity. |
| Snapshot | A checkpoint of VM state according to hypervisor behavior. It is not necessarily an independent backup. |
| Mount | Makes another filesystem available at a path; a directory inside the lab can therefore expose external data. |

## 4. Select the learning environment

### 4.1 Environment options and trade-offs

| Environment | Benefits | Constraints and admission boundary |
|---|---|---|
| Dedicated disposable Ubuntu VM | Independent guest OS, virtual disk, boot and service experiments, recoverable checkpoints; preferred for broad Stage 1 practice. | Needs CPU virtualization support, memory and disk; shared folders, USB passthrough and network integration weaken separation. |
| Ubuntu on WSL 2 | Convenient Windows-based Bash, file and text practice; good early route without a full desktop guest. | Host integration and mounted Windows files create risk; service support depends on configuration; not equivalent to independent boot, disk, network or hardware experiments. |
| Existing authorized native Linux | Direct hardware visibility and little extra overhead. | The host is the learning system; restrict to private files and observations. Do not perform privileged or destructive experiments on the primary machine. |
| Linux container already available | Lightweight user-space exercises and reproducible tool versions. | Shared kernel and namespace limits; not appropriate for independent boot, real storage administration or broad systemd labs; avoid privileged mode and host mounts. |
| Authorized institutional or remote sandbox | Useful when local capacity is insufficient. | Requires explicit permission, resource limits, verified access, isolation, cleanup and cost approval. Never use an employer production host for practice. |
| Recorded examples or offline simulation | No live risk, GPU or infrastructure cost; useful while setup is blocked. | Evidence is simulated; it cannot establish live competence unless the actual downstream acceptance rules expressly admit that evidence class. |

### 4.2 Decision procedure

1. Already have a supported, authorized Linux system? Use a normal account and private workspace for basic exercises. Do not reinstall it.
2. Windows with adequate resources and an approved hypervisor? Choose a disposable Ubuntu VM if you want a single broad lab environment. If WSL 2 is easier or already installed, use it for early Bash and text exercises.
3. macOS or Linux host with virtualization support? Use a hypervisor compatible with host CPU architecture and release. macOS Terminal alone is not a GNU/Linux environment.
4. Insufficient resources? Prefer a lightweight Ubuntu Server VM without desktop GUI, if compatible; run one lab at a time. Otherwise use an approved shared teaching sandbox or theory/simulation until suitable access is available.
5. Later networking labs require two separate endpoints? Admit a private multi-VM lab or a specifically approved simulation at that time. Do not expose ports publicly to compensate for local constraints.

**Default:** A supported Ubuntu LTS release with Bash and GNU tools. Prefer Ubuntu Server for low-overhead VM work; Desktop is optional if a graphical interface aids learning. The existing roadmap permits WSL 2 for initial command work. The default is a teaching choice, not a mandatory distribution or purchase. Debian or Fedora are possible alternatives if you document package-manager, shell, tool and security-policy differences.

### 4.3 Capability profile for all seven modules

Admission is activity-specific; even a disposable VM is not automatically approved for every operation.

| Module | Suitable initial environment | Additional admission before specific work |
|---|---|---|
| `00-Stage-1-Overview/` | Existing Linux, WSL 2 or VM; theory-only if blocked | Non-root identity, private workspace, safety and recovery decision. |
| `01-Linux-Fundamentals-and-Command-Line/` | WSL 2 or VM; authorized native Linux for bounded practice | Synthetic files, Bash availability, owned jobs and supported terminal/session tools. |
| `02-Linux-Filesystem-and-System-Administration/` | Disposable VM for privileged tasks | Separate synthetic virtual disk, snapshot/backup, known admin authorization, console access; no physical disks. |
| `03-Linux-Text-and-Data-Processing/` | WSL 2 or VM | Synthetic data, bounded sizes, free disk/inodes, tool-specific package approval. |
| `04-Linux-Networking-and-Remote-Server-Management/` | Private VM pair or explicitly approved endpoints | Isolated network, authenticated host identities, approved traffic scope; console recovery for firewall exercises. |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Disposable VM for controlled faults; read-only monitoring elsewhere | Limits and stop conditions; actual device/driver/counter support; GPU recorded metrics route where appropriate. |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Reuse previously admitted environments | Recheck end-to-end workload, multi-host simulation, capstone rubric and exam restrictions. |

The later lesson `02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md` in Module 01 revisits practical environment literacy. Modules 02–05 teach detailed administration, networking and troubleshooting. This guide does not execute those lessons in advance.

## 5. Hardware, software and capacity planning

### 5.1 Inspect the host without changing it

On Windows, open **Settings → System → About**, then Task Manager's Performance pages for CPU, Memory and Disk; check virtualization status where displayed. Open Storage settings or File Explorer to inspect free capacity. On macOS, use About This Mac, System Information and Storage settings. On an existing Linux host, use the observational commands in Section 9. Do not upload screenshots containing device identifiers, personal names, serial numbers or unrelated files.

Record actual host OS edition/release and support status, architecture, CPU core/thread information, installed RAM, available disk on the intended VM storage volume, existing virtualization tools, device ownership and install permission. Verify current platform requirements before changing system features. A managed laptop may prohibit installation or firmware changes.

### 5.2 CPU architecture and compatibility

| Host architecture | Preferred guest/image | Common mistake |
|---|---|---|
| x86-64 (Intel/AMD) | x86-64/amd64 image with compatible virtualization software | Confusing `amd64` with AMD-only support; it also applies to compatible Intel CPUs. |
| ARM64 (e.g., Apple silicon, ARM Windows) | arm64/aarch64 image supported by the chosen guest platform | Downloading an x86-64 ISO and assuming ordinary hardware virtualization translates instructions. |

Hardware-assisted virtualization typically uses CPU features such as Intel VT-x or AMD-V on x86 systems. Host firmware, OS and hypervisor support must all be compatible. Nested virtualization means running another virtualization layer inside a VM and is conditional; do not assume it is supported. An installed hypervisor may interact with other host virtualization features. Follow the vendor's compatibility guidance instead of disabling security controls or changing firmware settings yourself.

### 5.3 Suggested resource profiles (planning estimates)

These are **not universal official minimums**. Select a supported release and check its published requirements. The VM numbers are proposed allocations/capacities for a small learning workload; host free space must also cover downloads, growth, snapshots, backups and host operation. The WSL numbers describe capacity to plan for, not commands to set limits.

| Profile | Host RAM planning | Guest/workload memory | CPU planning | Storage planning |
|---|---:|---:|---|---|
| Low-resource, early WSL 2 or CLI-only reuse | 8 GiB preferable | about 2–4 GiB available to workload | 2 logical CPUs for small work | 15–25 GiB spare for installation, data and growth; verify actual needs |
| One Ubuntu Server VM | 8 GiB preferable; more if host is busy | 2–4 GiB | 2 vCPUs | 20–30 GiB virtual disk plus host headroom |
| Ubuntu Desktop VM | 16 GiB preferable | 6–8 GiB, subject to chosen release | 2–4 vCPUs | 35–50 GiB virtual disk plus host headroom |
| Two lightweight Server VMs | 16 GiB or more preferable | 2–4 GiB each | 2 vCPUs each | 20–30 GiB each plus image/checkpoint/backup headroom |

Some hosts can run smaller profiles, and others need more. Read [Ubuntu Desktop requirements](https://ubuntu.com/download/desktop) and [Ubuntu Server requirements](https://ubuntu.com/server/docs/reference/installation/system-requirements/) for the selected image. A minimum required to install is not a guarantee that multiple labs will be comfortable. Use a supported Windows installation with WSL compatibility confirmed; meeting WSL's technical build requirement alone does not imply the host OS is still supported.

**Worked example (illustrative):** A host with 16 GiB RAM currently uses 6 GiB. A 4 GiB guest would leave approximately 6 GiB for host fluctuations and other tasks before virtualization overhead. Two 4 GiB guests would leave only approximately 2 GiB on the same simplified calculation. These are planning figures, not measured availability. Memory may be shared, reclaimed or dynamically allocated, and overhead varies. Monitor actual host usage before running another guest.

**Storage example (illustrative):** A 30 GiB dynamically allocated virtual disk may consume much less host disk initially but can grow toward its configured capacity. A 5 GiB download, 30 GiB of guest growth, 10 GiB of checkpoints and 10 GiB of exported backups would total 55 GiB under those assumptions. Preserve additional space for the host OS. Dynamic allocation is not a hard limit on all VM-related files. Stop if the actual host free space falls below the recorded reserve.

### 5.4 Minimum admission requirements vs optional improvements

| Required for live shell practice | Recommended | Optional/deferred |
|---|---|---|
| Supported accessible Linux environment; Bash; authorized ordinary account; private writable Linux workspace; sufficient capacity for small files; recovery route | Disposable VM or WSL 2 with known boundaries; current security updates; terminal with readable font; local backup; offline notes | Second VM, additional virtual disks, GUI, terminal editor preferences, GPU monitoring, cloud account, advanced development tooling |

The learner must choose a reserve based on the actual host, release and workload. For early tiny-file practice, an example policy is to keep at least 5 GiB free on the lab filesystem and a separately chosen larger host reserve; this is a conservative teaching threshold, not a vendor requirement. If either reserve cannot be maintained, defer installation or use a smaller approved lab. Do not test limits by exhausting them.

## 6. Safety and authorization preflight

Read this section before any installation. Use the full safe-execution policy when available. Record your decisions; no checklist can turn an unauthorized action into an authorized one.

- Confirm that you own the target or have explicit permission for the exact activity. A personal account on a company computer does not imply permission to change it.
- Back up important host data using an approved mechanism. Confirm how to restore it. Never use your only copy of important files as a lab fixture.
- Confirm the installation source, OS release, architecture, available resources and any administrator approval. Use a supported host and guest release.
- Set a zero-paid-spend default. No paid resource or subscription may be created merely to complete orientation. Network downloads consume bandwidth and disk; confirm those costs too.
- Prefer an ordinary user. Administrative access is reserved for approved setup operations, not normal command execution.
- Disable unnecessary VM integration: shared folders, bidirectional clipboard, drag-and-drop, physical disk and USB passthrough. Treat WSL host integration as a special boundary rather than assuming isolation.
- Keep all sample data synthetic and small. Do not copy customer records, real keys, tokens or personal files into the lab.
- Stop on ambiguous target identity, unexpected privileged prompt, unsupported software, failed integrity verification, insufficient capacity, missing permission or recovery uncertainty.

### Command classes used in orientation

| Class | Example | Admission rule |
|---|---|---|
| A — observation | `id -u`, `uname -srm`, `df -h` on approved target | Ordinary authorized user; protect output. |
| B — bounded write | Create a unique workspace using `mktemp -d` in an approved Linux home | Confirm exact target, normal user and recovery before executing. |
| C — privileged/system-wide | Hypervisor installation, WSL enablement, package installation, service changes | Only explicitly authorized setup or later approved labs; check target, impact and rollback. |
| D — high impact/untrusted | Physical disk formatting, unauthorized firewall changes, unreviewed downloaded scripts | Prohibited in this overview. Discuss only; later authorized disposable environments may have their own rules. |

The approved VM installer can write to a newly created guest virtual disk only after verifying that disk's identity. Never use a host OS disk, shared data disk or physical passthrough device as the installation target. A command that appears read-only may still expose information or cause network activity; assess the target and context, not just the command name.

## 7. Setup route A — Ubuntu virtual machine

Use this route for a broad independent Linux guest, especially if later modules require administration and recovery. Do not also install WSL unless you have a reason.

### 7.1 Obtain software safely

1. Check host OS, architecture and virtualization support. Choose a vendor-supported hypervisor, for example [Oracle VirtualBox](https://www.virtualbox.org/) where compatible. On other architectures use a vendor-supported native virtualization option. Confirm system requirements and applicable license; optional extension packages are not required for these labs.
2. Choose a supported Ubuntu LTS image from [Ubuntu Desktop](https://ubuntu.com/download/desktop) or [Ubuntu Server](https://ubuntu.com/download/server). Confirm architecture before downloading.
3. Use the publisher's [image verification procedure](https://documentation.ubuntu.com/security/software-integrity/image-verification/): obtain the appropriate signed checksum manifest, verify the signature using a trusted Ubuntu signing key verified by the documented method, then compare the image's checksum. A matching hash alone, obtained from the same untrusted source as the image, does not establish authenticity.
4. Record the release, image name, download origin, verification result and hypervisor version. If verification fails, stop and investigate. Do not bypass signature checks or use unofficial preconfigured images with unknown accounts.
5. Install the hypervisor only with approved host administrator rights; follow its own documented installer. Do not disable host security protections to resolve a compatibility warning.

### 7.2 Create the VM

The UI labels below are generic; verify exact controls in the installed hypervisor's manual. The [Ubuntu VirtualBox tutorial](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox) is an example Desktop route; use the Server installer guide for a Server image.

1. Open the hypervisor and create a new guest named `linux-stage1-lab` (a local label, not an original curriculum directory). Select the matching Linux architecture and the verified ISO.
2. Allocate resources using Section 5 and current vendor requirements. Reserve adequate host resources. Create a **new empty virtual disk** of the chosen capacity in an approved host directory; do not select an existing host disk or attach real storage.
3. Confirm guest settings before boot: virtual disk only, no physical passthrough, no sensitive shared folders, no unnecessary clipboard/drag-and-drop integration. Use disconnected networking for offline work, or NAT for approved downloads without inbound port forwarding.
4. Start the guest and boot its installer. Choose language, keyboard and time zone. If an unattended setup option would obscure disk/account selection, choose the manual installer path where supported.
5. At the storage screen, compare the installer-reported disk with the new virtual disk's size and identity. The installer must have access to only the intended disposable guest disk. If another device is present or the target is unclear, stop. Only within this verified VM may you choose the normal guided installation using the entire guest virtual disk. Never follow this instruction on native hardware.
6. Create a normal local account (e.g., `learner`) with a unique password. Do not reuse work or personal service credentials. The installer may grant this account administrative capability; normal shells must remain non-root. Skip optional remote login and unnecessary packages during orientation.
7. Finish installation. Restart the guest when requested and remove/eject the installation ISO from the guest's virtual optical drive if needed. The VM should now boot from its own virtual disk. Log in as the ordinary user.
8. Verify distribution, Bash, identity and capacity using Section 9. Record the network mode and enabled integration features. If approved updates are needed, use the distribution's normal update mechanism with a recovery checkpoint and the vendor's [package-management guidance](https://ubuntu.com/server/docs/package-management/). Do not bulk-install later tools.
9. After a successful clean boot and authorized updates, shut down the guest normally and create a named baseline snapshot (e.g., `stage1-clean-baseline`) if supported. Record the snapshot date and VM configuration. Preserve a separate backup or export if the work must survive loss of the host disk. Restart and perform the admission checks again.

### 7.3 Networking choices

| Mode | Typical effect (check actual hypervisor) | Lab rule |
|---|---|---|
| Disconnected | No configured virtual NIC connectivity | Good for offline practice. |
| NAT | Guest can initiate traffic through host networking; unsolicited inbound traffic normally requires additional configuration | Use for approved updates/downloads; not an egress security boundary. Do not add forwards. |
| Internal network | Participating VMs on the same configured internal network can communicate; normally no host/external access through that network | Prefer for private two-VM exercises when supported; check other adapters and routing. |
| Host-only | Guest and host (and possibly peer VMs) can communicate | Host exposure exists; allow only intended endpoints. |
| Bridged | Guest appears on an external network through the host interface | Avoid in orientation; requires separate network authorization and security review. |

Do not assume NAT, internal networking or a private IP address makes every action safe. Multiple adapters, proxies, routing, shared services and host integration can change reachability. If the lab needs downloads and private multi-host traffic later, explicitly admit each adapter and disable unneeded ones.

## 8. Alternative setup routes

### 8.1 Route B — Ubuntu on WSL 2 (Windows)

WSL 2 is useful for early command practice. Confirm support in [Microsoft's WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install) and [environment guide](https://learn.microsoft.com/en-us/windows/wsl/setup/environment). The standard installation command requires Windows 10 version 2004/build 19041 or later, or Windows 11; use a currently supported host and applicable updates. Other install routes and OS builds have different requirements. Corporate devices may restrict WSL and Microsoft Store.

**Step 1 — inspect first.** In Windows PowerShell, run:

```powershell
wsl --list --verbose
```

This displays registered distributions and their WSL versions when available. If `wsl` is not recognized or the command reports missing support, do not repeatedly reinstall; use the official troubleshooting route. If an existing supported Ubuntu distribution is already version 2, reuse it only if authorized and its files/boundaries are appropriate. Avoid altering an existing work distribution. For version 1, use the vendor's documented migration procedure only after backing up and obtaining approval, or select a VM instead.

**Step 2 — install only when necessary.** The next command changes the host and may require administrator privileges, downloads and restart. Run only after the preflight and explicit approval, in elevated Windows PowerShell as documented by Microsoft:

```powershell
wsl --install -d Ubuntu
```

If WSL is already present and you need another supported release, inspect the available distribution names using `wsl --list --online` (network access required), then use the exact approved distribution name according to Microsoft's guide. Do not unregister or reset an existing distribution to resolve a setup issue. After any required restart, launch Ubuntu from the Start menu or use `wsl -d Ubuntu` if its registered name is exactly Ubuntu. The first launch may initialize files and prompt for a local Linux username/password; password input may not be echoed. Do not paste secrets into screenshots or evidence.

**Step 3 — confirm WSL 2.** In PowerShell, run `wsl --list --verbose` again. The intended distribution should show version 2. Inside Ubuntu, run Section 9 checks. A distribution version, WSL version and Linux kernel version are three different values.

**Step 4 — stay in the Linux filesystem.** Use the ordinary Linux account and its trusted Linux home. Avoid `/mnt/c`, other Windows mounts, shared locations and symlinks into them. Do not call Windows programs through WSL interop during these labs. WSL can reach host files and may have network access; it is not a boundary for high-risk experiments. Windows access to Linux files is available through supported integration paths; never manipulate the backing virtual disk or distribution internal storage files directly from Windows.

**Step 5 — check capabilities, not assumptions.** Systemd support depends on installed WSL version and distribution configuration. Check PID 1 as described in Section 9; defer systemd configuration to a later approved lesson. WSL's networking, boot process, disk exposure, resource visibility and GPU support differ from a standalone VM. Do not enable new mounts, mirrored networking, public ports or device passthrough for orientation.

**Step 6 — recovery plan.** Keep notes and important synthetic lab results backed up outside the distribution, through an approved method. For full distribution backup, Microsoft's [WSL command reference](https://learn.microsoft.com/en-us/windows/wsl/basic-commands) documents `wsl --export` and import; verify destination capacity and the exact distribution name and stop applications consistently before backup. Practice restore only into a separate approved distribution/location; never overwrite or unregister a working environment as an experiment. WSL export is not a universal snapshot of host configuration or mounted external files.

### 8.2 Route C — existing native Linux

1. Confirm ownership/authorization and that the OS remains supported. Do not reinstall or repartition.
2. Open a terminal and inspect identity, OS and shell. Work only as an ordinary account.
3. Verify a private Linux home path, filesystem and free capacity. Create the unique practice directory in Section 10.
4. Record the backup and recovery boundary. Restrict admission to read-only observations and bounded operations on synthetic files. Use a separate disposable VM for system services, users, storage, firewall and recovery changes.

### 8.3 Route D — existing container, approved remote lab or offline study

Do not install a container engine solely for this overview. If a trusted pre-existing container is provided, verify the image source, ordinary user, process/resource limits, network and filesystem configuration. No privileged mode, host root filesystem mounts, container-engine socket mounts or host credentials. Container root may have dangerous authority depending on runtime configuration; a non-root user inside a container is not proof of host isolation. Defer boot, disk and kernel-dependent tasks. Record container-specific observations as such.

For an institutional lab, obtain target, access window, permitted operations, network scope, resource budget and cleanup procedure from its owner. Verify the remote identity and use only the authorized access mechanism; SSH setup is taught later. Do not connect to unknown or public machines as a test.

For offline study, use paper diagnostics, diagrams, synthetic text, documented expected results and recorded metrics. Mark live admission blocked. Resume the environment verification when a suitable lab is available. This is a valid theory-learning route, not automatic live mastery.

## 9. Verify the Linux environment (observational checks)

Perform these checks in the **admitted Linux terminal**, not Windows PowerShell. For now authorization allows only observational checks and the later bounded workspace creation. Run commands one at a time and interpret failures. No command in this section requires sudo. If a utility is missing, record it; do not install anything yet.

### 9.1 Identity, system and shell

```bash
whoami
id -u
pwd
uname -srm
cat /etc/os-release
bash --version
```

| Command | Interpretation | Acceptance or next action |
|---|---|---|
| `whoami` | Effective user name | Expected authorized account; keep actual name private. |
| `id -u` | Effective numeric UID | Must not be 0 for ordinary practice. An unexpected root shell blocks live work. |
| `pwd` | Current working directory | Confirm location; being in a directory does not prove it is safe to write. |
| `uname -srm` | Kernel name, release and machine hardware name | Confirm Linux and expected architecture; kernel version is not distro release. |
| `cat /etc/os-release` | Distribution metadata when present | Record `ID` and `VERSION_ID` where available; absence is a limitation. |
| `bash --version` | Version of the Bash executable invoked | Confirms Bash availability, not necessarily your current interactive shell. |

If you are in an authorized normal Linux terminal and the current shell is not Bash, start `bash` and verify the new shell using the following commands:

```bash
printf 'Bash version: %s\n' "$BASH_VERSION"
printf 'Shell name: %s\n' "$0"
type cd
command -v mkdir
```

A Bash version string supports identification of the running shell; `$0` is its invocation name and not an infallible identity detector. `type cd` normally identifies a Bash builtin. `command -v` shows how the shell resolves a command; it does not guarantee permissions, dependencies or safe use. Review unexpected aliases/functions in an approved environment before relying on commands. Exit a nested Bash shell with `exit` only when you know which session will close.

### 9.2 Memory, processors and storage

```bash
nproc
free -h
df -h "$HOME"
df -i "$HOME"
findmnt --target "$HOME" --output TARGET,FSTYPE,SOURCE
```

| Observation | What it tells you | What it cannot prove |
|---|---|---|
| `nproc` | Processing units available to the invoked process under its implementation/limits | Number of physical host cores or actual throughput. |
| `free -h` | System-visible memory, swap and estimated available memory | Exact future workload needs or all container memory limits. |
| `df -h` | Used/available filesystem capacity for the given path | Free space on the physical host or actual VM checkpoint size. |
| `df -i` | Inode usage on filesystems reporting inode counts | That every filesystem has fixed inode limits or that space alone is adequate. |
| `findmnt` | Filesystem mount covering the target, with requested columns | Ownership, complete isolation or whether every integration feature is disabled. |

Check host capacity separately with the host OS's own tools. On Ubuntu, `findmnt` is normally supplied by util-linux and `free` by procps; if unavailable, use the command matrix and local documentation. `findmnt` output and filesystem type are supporting evidence, not absolute proof of safety. Cross-check resolved path, host configuration and authorization. A missing tool that prevents boundary verification is a blocker for writes until equivalent evidence is available.

**Illustrative observation, not actual execution output:** A guest reports 4 GiB memory and a filesystem with 18 GiB available. Its host reports only 3 GiB free on the volume storing the dynamically allocated virtual disk. Guest writes can still cause the host to run out of capacity. Stop and resolve the host storage shortage rather than trusting guest `df` alone.

### 9.3 Virtualization and service capability

```bash
ps -p 1 -o comm=
command -v systemd-detect-virt
command -v systemctl
```

`ps` inspects PID 1 in your visible process namespace. A reported `systemd` is evidence about that environment's init process, not proof every service works. If available, `systemd-detect-virt` can offer virtualization detection; a nonzero result may mean no supported virtualization was detected. Use the chosen platform's own configuration as primary evidence. Do not use `systemctl` to start, stop or change services here. For WSL, the Windows-side registered version is the important additional check.

### 9.4 Command availability and documentation

Core checks for the early learning route (Bash):

```bash
command -v bash
command -v ls
command -v pwd
command -v cat
command -v id
command -v uname
command -v mkdir
command -v mktemp
command -v findmnt
command -v realpath
command -v stat
command -v man
```

Observe the command status immediately if the lookup is unclear:

```bash
command -v jq
printf 'lookup status=%s\n' "$?"
```

`jq` is conditional for later text/data processing, not an orientation gate. Status zero normally means resolution succeeded; a missing command may result from absent installation or a different PATH. Do not blindly change PATH or install software.

| Capability | Early admission | Later use |
|---|---|---|
| Bash, identity, path and basic file tools | Required or equivalent verified capability | Module 01 |
| Local or official online documentation | At least one usable route | All modules |
| `man`, `info` | Local readers optional if official docs accessible | Module 01 |
| `apt`, `dpkg` / `dnf`, `rpm` | Identify matching distro family; no practice installation now | Module 02 |
| `grep`, `sed`, `awk`, `jq`, `yq` | Inventory if present; defer optional tools | Module 03 |
| `ip`, `ss`, `getent`, `curl`, `ssh` | Conditional checks for network-enabled profile | Module 04 |
| `ps`, `free`, `df`, monitoring tools | Baseline tools as available; later tools deferred | Module 05 |
| `nvidia-smi`, `amd-smi`, `rocm-smi` | Not required | GPU-specific tasks or recorded metrics in Module 05 |

Use `help cd` in Bash and, if installed, `man 1 ls` to inspect help. Exit the usual manual pager with `q`. If `man` is missing, use the official GNU command documentation; the command's existence and its manual's installation are separate questions. Detailed package mapping, versions and installation guidance belong to the command matrix.

### 9.5 Basic connectivity verification (conditional)

Offline orientation is possible. Before any network check, record whether networking is allowed and the exact target. Do not scan networks, test arbitrary ports, send credentials or change firewall rules. The following checks assume iproute2 and glibc-based Ubuntu; absent tools can be recorded without installation.

```bash
ip address show lo
ip route show
getent hosts localhost
```

The first command inspects the loopback interface; the second lists routes; the third queries name-service resolution for localhost (often local configuration, not necessarily DNS). None proves internet reachability. If loopback is missing or resolution is surprising, record the evidence and ask the lab owner; do not reconfigure networking in orientation.

If internet access and the following exact public documentation endpoint are permitted, and `curl` is installed, perform one bounded HTTPS request without credentials:

```bash
curl --disable --head --connect-timeout 5 --max-time 10 https://ubuntu.com/
```

`--disable` as the first option prevents reading curl's default configuration file; it does not disable environment proxies or all environmental behavior. `--head` requests HTTP headers, `--connect-timeout` bounds connection establishment, and `--max-time` bounds the overall transfer. Do not add options to bypass TLS certificate validation or follow redirects to unknown targets. A response can show that an HTTP request reached a responding endpoint or intermediary; it does not establish every service works. A non-2xx status may still indicate connectivity. A timeout may involve routing, DNS, proxy, firewall, TLS or server problems. Check `curl`'s documented exit status and response separately. This is optional; if prohibited, mark external connectivity not tested and use offline docs or approved access.

## 10. Create a private laboratory workspace (bounded write)

This is the first intentionally state-changing Linux command in the verification sequence. Do not run it as root, on a production host, in a Windows mount, or in a directory shared with sensitive data. It is class B in the safety policy.

### 10.1 Verify the destination first

Run separately:

```bash
id -u
printf 'Home: %s\n' "$HOME"
realpath -- "$HOME"
stat -c '%A %U %G %n' -- "$HOME"
findmnt --target "$HOME" --output TARGET,FSTYPE,SOURCE
```

Check that the account is non-root, HOME is a nonempty absolute path to your expected private Linux home, its resolved path and mount are approved, you control the directory, and the permissions/configuration are appropriate. In a trusted environment, check the path against the VM/WSL/host mount configuration; a pathname alone is not sufficient. If ownership, symlink resolution, sharing or available capacity is uncertain, stop. Do not edit permissions to force admission. `stat -c` is GNU-specific syntax here.

### 10.2 Create a new unique directory

Only after Section 10.1 and authorization have passed, run:

```bash
mktemp -d "$HOME/linux-stage1.XXXXXXXX"
```

`mktemp` creates a directory with a unique generated name, using the supplied template. The directory name is printed if successful. Do not replace the placeholder X characters with a guessed name or reuse a pre-existing folder. GNU `mktemp -d` creates the directory with owner-only access permissions, reduced by the current umask; verify actual permissions and environment sharing rather than assuming isolation. If the command fails or prints an unexpected location, stop. Keep the returned absolute path privately. Use it only for this course's synthetic practice. Do not copy any commands that contain real personal paths into public notes.

For clarity, a possible **illustrative** result is `/home/learner/linux-stage1.A1b2C3d4`. Yours will differ; do not type that example as if it were yours.

### 10.3 Navigate and verify without using an invented path

In the same Bash session, use a controlled input procedure to enter the actual path printed by `mktemp`:

```bash
read -r -p 'Enter the actual new lab directory: ' LAB_DIR
printf 'Selected path: %s\n' "$LAB_DIR"
```

The variable holds the exact entered text. Confirm it equals the actual directory just created. If it differs, stop. Then inspect and navigate:

```bash
realpath -- "$LAB_DIR"
stat -c '%A %U %G %n' -- "$LAB_DIR"
findmnt --target "$LAB_DIR" --output TARGET,FSTYPE,SOURCE
```

Verify the resolved path lies strictly inside the approved Linux home, is owned by your ordinary user, is not a shared/host mount and matches the new private directory. If any check fails, stop. Then:

```bash
cd -- "$LAB_DIR"
pwd -P
ls -la
```

If `cd` fails, do not proceed. `pwd -P` should match the approved resolved directory. `ls -la` lists entries including dot entries; a fresh directory should contain no unrelated user data. No files will be deleted in this guide.

### 10.4 Suggested organization and required bounded write/read check

Use the following suggested private working layout. This is a learner's local workspace, not a modification to the official curriculum tree.

```text
linux-stage1.<unique-suffix>/
├── practice/
├── synthetic-data/
├── notes/
└── evidence/
```

After verifying the current directory is exactly the newly created, empty lab directory and that no other process/user is manipulating it, create the four directories and a tiny synthetic file. Execute each line only after the previous step succeeds; do not re-run this on a pre-existing directory or if state differs from expectations.

```bash
mkdir -- practice synthetic-data notes evidence
( set -o noclobber; printf 'Linux lab ready\n' > practice/readiness.txt )
cat -- practice/readiness.txt
```

The subshell's `noclobber` setting reduces accidental truncation of an existing regular file. It is not a universal defense against links, concurrent changes or other file types; the fresh private workspace and verified target are the main safeguards. Expected text: `Linux lab ready`. After each write/read command, before running the next command, use `printf 'status=%s\n' "$?"` to capture the relevant exit status. Expect zero on success and verify the text as well. Record actual results separately. If a command fails, stop and investigate, never apply broad permissions or retry with sudo. The tiny synthetic file can remain as evidence. Leave cleanup of disposable files to the later safe file-operations lesson.

### 10.5 Exit-status check

Run in a normal interactive Bash shell, one line at a time:

```bash
true
printf 'status=%s\n' "$?"
false
printf 'status=%s\n' "$?"
```

Expected values are 0 and 1 respectively. Read `$?` immediately after the command you intend to check. `printf` itself sets a new exit status. A shell configured to terminate on errors may exit after `false`; if that happens, record shell configuration and reopen an approved ordinary interactive session rather than running it blindly again. Nonzero does not always mean system failure: `false` intentionally returns a nonzero status. This is orientation evidence, not the full later command chaining lesson.

## 11. Package installation, updates and trusted tooling

Use installed tools first. A missing optional tool is not a reason to install every package in the roadmap. APT is used by Ubuntu/Debian; Fedora uses DNF/RPM. Package names and availability depend on release, repositories and architecture.

Installation changes system state. If installation or updates are required to admit your lab, identify the exact approved package and version through the distribution's official documentation and repository metadata; estimate space/download cost; confirm administrator authority; review dependencies and prompts; preserve a recovery point; use the vendor's documented package manager; verify package identity and command availability afterward. Stop if signature verification fails or the transaction proposes unexpected removals. Do not use third-party scripts, random archives, unsigned repositories or automatic approval flags merely for convenience. Repository signatures authenticate metadata according to the configured trust policy; they do not make all software risk-free.

Detailed APT/DNF commands and package versions are covered by the designated matrix and Module 02. In orientation no generic bulk-install command is necessary. Essential missing tools can block a particular check; use an approved alternative or complete the vendor-supported minimal setup before attempting live practice.

## 12. Isolation, backups, snapshots and recovery

### 12.1 Know the failure domain

| Failure | What may be lost | Appropriate protection |
|---|---|---|
| Accidental modification in private practice folder | Lab files | Synthetic replaceable data, separate copy of notes/evidence. |
| Guest OS misconfiguration | Guest ability to boot or run a service | Known-good VM checkpoint and console access, separate export if needed. |
| Host disk failure | VM, snapshots and local backups stored on same disk | Independent backup on a different authorized storage location. |
| WSL distribution loss | Distribution filesystem and configuration | Approved distribution export and separate important-file backup; host config/mounts accounted for separately. |
| Network or access error | Reachability/ability to administer | Local console for VM; do not change firewall without recovery access. |

A snapshot can preserve a prior VM state but may depend on the original virtual disk chain and host storage. Restoring it may discard newer guest state. Before restore, identify exact guest and snapshot, preserve needed results, confirm impact and follow vendor instructions. Do not treat a snapshot as an independently recoverable backup of everything. Shared external data may not be included.

### 12.2 Recovery drill design (orientation scope)

- Record baseline VM configuration or WSL distribution identity, storage location, release and the approved backup method.
- Record checkpoint/export date and location privately, ownership, what is included/excluded, and who may restore it.
- Verify backup artifact exists and is readable by the intended operator where supported. This is **not** equivalent to a successful restore.
- For a future restore test, use a separately admitted guest/location and synthetic files, preserve existing state, verify boot/file integrity and record outcomes. Do not cause a failure in the primary machine to test recovery.
- If recovery is unavailable or unknown, block live admission until a recovery boundary appropriate to the allowed activity is documented. For tiny replaceable synthetic files, recreation and independently retained notes may be sufficient; this is not sufficient for higher-risk tasks. The roadmap's live G4 requires a known recovery boundary, and later exercises require stronger recovery evidence.

### 12.3 Stop and cleanup rules

Stop on unexpected system state, low disk/memory reserve, unusual heat, unapproved resource usage, network exposure, suspicious prompts or secrets in output. Do not continue with a dangerous workaround. For a VM, save approved work, close applications, then use the guest OS shutdown interface or the hypervisor's documented graceful shutdown mechanism; confirm the VM is stopped. WSL can be left running depending on session behavior; use the documented per-distribution lifecycle controls only after checking no important work is running. Do not indiscriminately terminate all WSL distributions. Record any retained files, running resources and pending cleanup. No paid resources are needed; if an approved remote environment is used later, verify teardown and any outstanding charges separately.

## 13. Common setup problems and evidence-first troubleshooting

Use the sequence: identify layer → observe → compare expected behavior → choose one authorized remediation → verify → record. Do not try multiple changes at once.

| Symptom | Plausible cause(s) | Safe next check or action | Do not do |
|---|---|---|---|
| WSL reports `0x80370102` | Missing virtualization feature/support or firmware setting | Check approved host feature and virtualization status; consult [Microsoft troubleshooting](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting); request administrator help if required. | Disable security features or modify managed firmware blindly. |
| `wsl --install` shows help / is unavailable | Existing WSL, unsupported command/build, host policy | Confirm host build, WSL availability and documented installation route. | Reinstall/reset working distributions without backup. |
| VM cannot boot the ISO | Wrong architecture, corrupt image, installer medium not attached, incompatible VM | Recheck architecture and verified image; inspect guest settings. | Boot an unknown third-party image or attach a real disk. |
| Installer shows unexpected storage | Wrong guest disk or passthrough device | Cancel installer, inspect configuration and remove unintended attachments through approved setup. | Select a disk by size alone when identity is uncertain. |
| Host becomes sluggish | Insufficient memory, swapping, excessive vCPUs, competing workloads | Shut down guest normally; check host resource baseline; lower allocations within supported requirements or use lighter environment. | Run stress tests or kill unknown host processes. |
| Guest reports disk available but host low | Dynamic virtual disk/checkpoints consume host storage | Inspect host volume, snapshots and backup locations; halt writes, seek authorized cleanup. | Delete snapshot files or virtual disk files manually. |
| `Permission denied` | Wrong identity, ownership, parent permissions, mount policy | Inspect `id -u`, resolved path, `stat` and mount evidence. | Use `sudo`, broad permission changes or recursively change ownership. |
| Wrong shell syntax | Running PowerShell, zsh or another shell instead of Bash | Identify terminal and running shell; start authorized Bash. | Assume all shell commands and syntax are interchangeable. |
| `command not found` | Command absent, PATH or package mismatch | Use `command -v`, `type`, matching docs and command matrix. | Download a random executable or package. |
| `systemctl` fails | PID 1 is not systemd, container/WSL restrictions or service issue | Record `ps -p 1 -o comm=` and environment details; defer service setup. | Force systemd or alter host config during orientation. |
| DNS/HTTPS check fails | Offline mode, name resolution, routing, proxy, TLS, endpoint issue | Check authorized network profile and bounded diagnostics; use offline route if necessary. | Disable TLS validation/firewall or probe random systems. |
| Home resolves to host/shared storage | WSL integration, symlink, mounted directory | Stop writes; find an approved private Linux filesystem or alternative lab. | Assume prefix matching alone establishes safety. |
| GPU/SMART/performance counter not visible | Virtualization, permission, driver or missing hardware | Record actual capability; use recorded metrics where allowed in Module 05. | Install GPU drivers or expose physical devices just for orientation. |
| Backup/checkpoint fails | Capacity, permissions, application state or provider limitation | Preserve current state; review vendor recovery documentation and admit an alternative. | Restore over existing work or claim recovery verified. |

## 14. Evidence records and readiness decision

Keep records privately in the approved learning notes or workspace. These templates are intentionally blank; fill them only with actual observations. A template is not a completed test.

### 14.1 Environment inventory and resource budget

| Field | Actual value / evidence / status |
|---|---|
| Date and learner-controlled lab identifier | Pending |
| Ownership/authorization and permitted actions | Pending |
| Host OS/release/support and CPU architecture | Pending |
| Hypervisor or WSL version (if applicable) | Pending |
| Guest distribution and release | Pending |
| Linux kernel and architecture | Pending |
| Current Bash version and account non-root check | Pending |
| Approved Linux home and private workspace (redact in shared report) | Pending |
| Host free disk and chosen reserve | Pending |
| Guest memory, CPU, filesystem capacity/inode evidence | Pending |
| Network mode, permitted destinations and isolation settings | Pending |
| Tool inventory; required and conditional missing tools | Pending |
| Installation provenance/integrity verification or reuse decision | Pending |
| Backup/checkpoint identity, scope and recovery method | Pending |
| Resource/spend limit (zero paid spend by default) | Pending |
| Environment limitations and activities expressly deferred | Pending |

### 14.2 Practical acceptance checklist

Each row must have a clear result: `Pass`, `Needs remediation`, `Blocked`, `Not applicable` (justify), or `Not assessed`. Use redacted outputs or an independently verified record. These are proposed operational checks aligned to roadmap gates G2, G3, G4, G5, G6 and G8; they do not introduce new curriculum-wide numerical scoring rules.

| ID | Measurable acceptance criterion | Evidence to retain |
|---|---|---|
| A1 | Critical prerequisite concepts and safety scenarios explained correctly; other gaps have a nonblocking remediation plan | Diagnostic P1–P12 and revised explanations |
| A2 | Exact target, permission, permitted operations and host/guest distinction identified | Admission record and environment sketch |
| A3 | Supported compatible architecture/release and sufficient measured resources with reserve | Host and guest inventory; approved setup source or reuse decision |
| A4 | Ordinary user; actual UID not 0; expected Linux kernel/distribution and Bash verified | Redacted identity, OS and shell outputs |
| A5 | Linux home and new private lab directory resolved, owned and verified against integration/mount settings | Redacted path/mount/permission checks and platform config |
| A6 | Small bounded synthetic file created and read correctly, with status understood | Actual redacted output and independent repeat/teach-back |
| A7 | Required command capability present or approved equivalent; help route available | Command inventory and builtin/external documentation example |
| A8 | Network boundary known; loopback/local and external checks performed only if permitted; limitations recorded | Network profile; results or justified not applicable |
| A9 | Known recovery route appropriate to allowed actions; higher-risk work deferred until stronger evidence | Checkpoint/backup plan and scope; actual restore evidence only if tested |
| A10 | Cost/resource limits and stop/cleanup rules explained; no uncontrolled spend or exposure | Resource budget and cleanup plan |
| A11 | All results honestly classified and remaining blockers recorded; independent explanation of why selected environment is suitable | Tracker and readiness decision |

Authorization, safety, target identity, non-root practice, workspace boundary, capacity and recovery are veto conditions for live admission. No average score overrides a failed veto. A network test may be legitimately not applicable to an offline profile; absence of network connectivity is not automatically a failure for offline shell work. A missing capability must block any later task that depends on it.

### 14.3 Decide the admission level

| Decision | Condition and next step |
|---|---|
| Ready for bounded live shell practice | Applicable lab checks pass; safety, authorization, recovery and actual evidence satisfied. Complete the remaining overview gates before claiming module readiness. |
| Theory ready, live blocked | Conceptual progress may continue, but lab admission evidence, hardware, permission or compatible environment is missing. Resolve the blocker before live practice. |
| Remediation required | Critical prerequisite/safety check failed. Revisit and reassess before executing commands. |
| Admitted for a later specialized activity | Separate task-specific review confirms privileged action, virtual disk, service, network, device or workload capability, resource limits and recovery. This guide alone cannot grant that admission. |

Record the actual decision and date in the mastery tracker. Reassess when OS, shell, hardware, virtual disk, networking, permissions, recovery configuration or workload changes. The overview's G1–G8 and later module acceptance criteria still apply; this file alone cannot certify stage completion.

## 15. Independent practice and review

### Scenario A — Windows laptop with limited resources

You have a supported Windows machine with limited RAM, WSL 2 already installed, and no permission to create new VM software. What should you do? Select authorized WSL 2 for early bounded practice, verify actual capacity and Linux home boundary, and defer independent boot/storage/firewall labs. If permission is missing even for WSL use, choose theory-only. Do not purchase hardware merely to complete orientation.

### Scenario B — VM with insufficient host disk

A VM reports abundant guest space, but its host has only a few GiB free. What should you do? Stop new writes, inspect actual host capacity and retained snapshots/backups, obtain approved cleanup or use a smaller environment. Do not delete VM backing files manually. Guest free space is not host free space.

### Scenario C — unexpected root prompt

You are about to create the workspace, but `id -u` returns 0. What should you do? Stop, identify why the session is privileged, exit or switch to the approved normal-account session through the platform's documented method, and repeat identity and path checks. Do not assume root in a VM or WSL is harmless.

### Independent task

Without copying the guided sequence, explain your chosen environment, identify the current account and shell, find matching documentation for one builtin and one external command, interpret a resource observation, and demonstrate a small authorized write/read operation in a new unique workspace. Repeat the preflight each time. Provide actual redacted evidence and explain what would cause you to stop. If the live environment is unavailable, write the planned procedure and mark it simulated/pending; do not substitute fabricated output.

### Review questions

1. What is the distinction between a distribution, kernel, terminal and shell?
2. Why might an ARM64 host need a different image from an x86-64 host?
3. Why does WSL 2 not automatically replace a disposable VM for all later labs?
4. Why can a guest with free disk space still fail to write?
5. What evidence shows your shell is not running with effective root identity?
6. Why is checking a directory path insufficient to prove its isolation?
7. What does a successful `command -v` check prove, and what does it not prove?
8. Why is a signed checksum manifest stronger evidence than a hash from an untrusted website?
9. Why is a snapshot different from a separate backup?
10. Can a failed HTTPS request prove a DNS fault? Why not?
11. Why should you not install every utility before the stage begins?
12. What is the difference between theory readiness and live admission?

Expected reasoning: use the distinctions in Sections 3–14, justify decisions by actual environment and authority, and explain why incomplete evidence blocks only the applicable activity. Revisit the corresponding section if you cannot answer without reading it. Retain the independent check in the progress tracker, not a manufactured pass result.

## 16. Handoff and next learning activity

Keep the prerequisite record, environment inventory, recovery plan, safety decision, command observations, workspace evidence and admission outcome together. Update the learning plan if capacity or approvals limit your study route. Revisit setup before each higher-risk module, not just once at the beginning.

Next scheduled file in the authoring sequence: [stage-0-to-stage-1-transition.md](stage-0-to-stage-1-transition.md). During learning, follow the study order established by the module roadmap and learning plan: prerequisite diagnostic and safety before live setup. Consult the remaining overview files for tool inventory, documentation, full safety policy, tracking and role readiness. Begin live `01-Linux-Fundamentals-and-Command-Line/` exercises only after the applicable overview and environment admission gates are satisfied.
