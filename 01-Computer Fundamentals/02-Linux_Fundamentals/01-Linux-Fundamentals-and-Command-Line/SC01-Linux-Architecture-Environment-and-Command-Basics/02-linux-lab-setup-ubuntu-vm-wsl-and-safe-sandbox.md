# 02 — Linux Lab Setup: Ubuntu, VM, WSL, and Safe Sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

A Linux lab is an authorized computing environment in which you can learn commands, investigate behavior and make recoverable mistakes without putting important data or production systems at risk. A reliable lab is the foundation for all later Linux exercises.

By completing this lesson, you should be able to:

- Explain native Linux, virtual machines (VMs), Windows Subsystem for Linux (WSL 2) and restricted containers, and select a suitable environment.
- Assess hardware, operating system, architecture, storage and virtualization requirements before installation.
- Obtain trusted Ubuntu installation media and verify its authenticity and integrity.
- Set up Ubuntu in an approved VM or through WSL 2, or reuse an existing authorized Linux lab.
- Distinguish host and guest accounts, filesystems and administrative privileges.
- Verify Bash and the availability of required utilities without making unnecessary system changes.
- Create a private, synthetic-data workspace, verify its boundary, record evidence and clean it up safely.
- Establish recovery arrangements and independently decide whether the environment is ready for subsequent lessons.

**Scope:** Local Linux lab admission and preparation, not production administration. No dual-boot setup, physical disk partitioning, firmware modification, network service exposure, advanced container administration, GPU, paid cloud account or hardware purchase is required. Installation is optional if a suitable lab already exists.

## 2. Prerequisites and learning approach

Study [lesson 01](01-linux-distributions-kernel-user-space-and-shell.md) first. Reuse the following Stage 0 knowledge instead of repeating it:

| Stage 0 module | Knowledge needed here |
|---|---|
| `04-CPU-Organization-and-Instruction-Execution/` | CPU architecture and executable compatibility |
| `05-Memory-Architecture-and-Hierarchy/` | RAM as a finite resource |
| `06-Storage-Devices-and-Data-Persistence/` | Persistent files, storage capacity and recovery |
| `08-Operating-Systems-and-Process-Management/` | Kernel, processes and execution context |
| `10-Filesystems-Files-and-Data-Formats/` | Paths, files, metadata and persistence |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Elementary terminal use |
| `14-Computer-Security-Privacy-and-Reliability/` | Authorization, least privilege and backups |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host, guest, hypervisor and container boundaries |
| `18-Developer-Workstation-and-Programming-Readiness/` | Workstation inventory and reproducible setup |

Use the stage-overview requirements before admitting a lab. Consult these files when available:

- [Stage overview](../../00-Stage-1-Overview/README.md)
- [Learning plan](../../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md)
- [Prerequisites and lab setup](../../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md)
- [Stage transition](../../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md)
- [Command and installation matrix](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md)
- [Official documentation register](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md)
- [Safe-command execution policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md)
- [Progress and mastery gates](../../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md)
- [Role-wise skill map](../../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md)

These are intended curriculum paths; if a required admission document is unavailable, do not invent its requirements or mark that gate passed. Study the theory and prepare a provisional plan while obtaining the applicable policy and approval.

**Learning sequence:** identify the host → choose the lab → check authorization and resources → establish recovery → set up or reuse the environment → verify the normal-user shell → create a fresh synthetic fixture → validate its state → document and clean up → independently repeat.

## 3. Understand the environment boundary

### 3.1 Host, guest and sandbox

The **host** is the operating system and machine supplying resources. A **guest** is an operating system executing in a virtual machine. A **hypervisor** manages virtual resources and the guest's execution. A **workspace** is a directory for a particular task. A **security sandbox** restricts what processes can access using enforceable controls.

A private directory is useful for avoiding mistakes, but it is not a security sandbox. A program running as your user can still access other files that your user can access. The same distinction applies to a working directory inside a VM or WSL instance. Do not execute untrusted code just because you are in a lab directory.

```text
Native Linux                   Conventional Linux VM
+--------------------+          +----------------------------+
| Bash and utilities |          | Guest Bash and utilities   |
| Linux kernel       |          | Guest Linux kernel         |
| Physical hardware  |          | Virtual CPU/RAM/disk       |
+--------------------+          +----------------------------+
                                | Hypervisor / host OS       |
                                | Physical hardware          |
                                +----------------------------+
```

```text
Windows with WSL 2
+------------------------------------------------------------+
| Windows host                                               |
|   Windows files and applications                           |
|   +----------------------------------------------------+   |
|   | Managed lightweight VM / Linux kernel              |   |
|   | Ubuntu user space, Bash, Linux filesystem          |   |
|   +----------------------------------------------------+   |
|   Integration paths (mounted drives, interoperability)     |
+------------------------------------------------------------+
```

WSL 2 supplies an actual Linux kernel in a managed VM. It is deliberately integrated with Windows, not intended to be a strong isolation boundary from the host for arbitrary untrusted programs. WSL 1 instead implements Linux system-call compatibility without the WSL 2 Linux-kernel VM architecture. Prefer WSL 2 for this curriculum if the system supports it.

A Linux container ordinarily shares a Linux kernel with its execution host (which might itself be a VM). It can restrict processes and resources, but its isolation depends on configuration. Minimal images may omit manuals, interactive tools or a full init system. Root inside a container is not permission to disregard lab safety.

### 3.2 Environment selection

| Option | Strength | Limitation | When appropriate |
|---|---|---|---|
| Existing native Linux | No extra guest, straightforward terminal access | Mistakes may affect actual user data or OS | Authorized normal user and dedicated synthetic workspace |
| Ubuntu guest VM | Conventional Linux environment; configurable virtual disk and snapshots | Extra RAM, CPU and storage; hypervisor compatibility | Prefer when a separate disposable guest is feasible |
| Ubuntu on WSL 2 | Convenient Windows/Linux development workflow | Host drive access, Windows lifecycle, some environment differences | Windows user with supported WSL 2 and authorized setup |
| Approved restricted container | Useful for many noninteractive command examples | Missing TTY, utilities, init or filesystem semantics | Existing authorized lab; no privileged mode or host mounts |
| Documentation and paper exercises | No runtime or installation needed | Cannot demonstrate live command competence | Device restriction, unavailable tools or pending approval |

**Decision rule:** Reuse an admitted environment first. Choose an Ubuntu LTS release supported by its publisher and the selected virtualization environment. Prefer the same release across related exercises where practical. You do not need all environments; learn the distinctions now, use one for the actual lab.

## 4. Plan the laboratory before installation

### 4.1 Hardware and software inventory

Gather the following using your host's existing Settings/System Information or supported management interface. Do not change firmware, security settings or partitions to collect information.

| Item | Why it matters |
|---|---|
| Host OS and supported version | Determines whether WSL or a chosen hypervisor can run |
| CPU architecture (x86-64/AMD64 or ARM64) | Guest image and virtualization support must match |
| CPU cores and hardware virtualization availability | Determines available virtual CPUs and VM compatibility |
| Physical RAM and current available memory | A VM competes with host applications for memory |
| Free disk space and backup location | Guest images, updates, snapshots and archives can grow |
| Network availability and authorization | Needed for downloads and optional package setup, not basic offline exercises |
| Administrative authorization | Installing virtualization software or enabling features changes host state |
| Recovery and support arrangements | Restore a known-good state if installation or configuration fails |

On Windows, Task Manager's CPU performance panel can report virtualization status. System Information or Settings can identify OS and architecture. A disabled or unavailable feature is a blocker, not an instruction to bypass controls. For a managed device, ask its administrator. On other hosts, check the hypervisor's supported host and guest architecture documentation; an x86-64 ISO is not a native ARM64 guest image.

### 4.2 Resource planning example

These are illustrative allocations, not universal hardware requirements:

| Resource | Example planning choice |
|---|---|
| CPU | 2 virtual CPUs if the host has sufficient capacity |
| RAM | A Desktop guest needs the release-specific recommended memory; a smaller command-line guest may require less |
| Disk | Plan a guest virtual disk large enough for the installed OS, packages and logs; reserve additional host capacity for ISO, snapshots and backups |
| GPU | None needed |
| Network | Disconnected when offline study suffices; NAT if authorized downloads are needed |
| Lesson fixtures | Small text files; no large downloads, datasets or compute jobs in command exercises |

Example: a host with 16 GiB RAM that needs 8 GiB for its own workload could budget 6 GiB for an Ubuntu Desktop guest, leaving 2 GiB additional headroom before accounting for hypervisor overhead. This arithmetic is a planning example, not a promise that the VM or host will perform well. Check actual usage. If the release needs more RAM, the host is already under pressure, or the required disk budget is unavailable, reuse a lighter approved environment instead.

A dynamically allocated 40 GiB virtual disk can initially occupy less than 40 GiB on the host; its data file can grow toward the configured capacity, with additional space required for snapshots and other files. Do not confuse guest free space with host free space. Stop if either is inadequate.

Check current [Ubuntu Desktop requirements](https://ubuntu.com/download/desktop), the selected release's documentation and the hypervisor requirements before allocating resources. Ubuntu Server is a possible command-line alternative; it has a different installer and requirements. Do not apply a Desktop installation walkthrough blindly to a Server image.

### 4.3 Pre-installation go/no-go checklist

Proceed with installation only when all are true:

- The device owner or administrator authorizes the specific operation.
- The installer, image and architecture are supported and obtained through official channels.
- Host RAM, CPU, free disk and network budget are sufficient.
- Important host data is backed up and recovery arrangements are understood.
- The target is a new, correctly identified virtual disk or an approved WSL distribution, not the physical boot drive.
- Host shares, device passthrough and unnecessary network exposure are disabled for the VM.
- You know how to stop the operation and obtain assistance.

If any item is uncertain, do not install. Reuse an existing approved environment or mark live practice pending.

## 5. Obtain trustworthy software and installation media

### 5.1 Official acquisition

For a VM, download a supported Ubuntu ISO from [Ubuntu Desktop downloads](https://ubuntu.com/download/desktop) or the appropriate official Ubuntu release archive. Obtain the hypervisor from its vendor's official download channel (for example, [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)) and follow the supported host installation guide. Verify publisher signatures using the applicable host verification process. Do not install optional extensions merely for this lab.

For WSL, use Microsoft's documented installation route and the Ubuntu distribution from its official publisher. Never install a random repackaged image, execute an unknown installation script, or disable OS protections to force installation.

### 5.2 Authenticity versus integrity

A SHA-256 checksum is a fixed-size digest of file contents. Comparing a calculated digest with an authentic published digest helps detect corruption or tampering. But a checksum downloaded from an untrusted source along with a malicious ISO is not proof of authenticity.

```text
Trusted Ubuntu signing key
         |
         v
Verify signature on SHA256SUMS.gpg + SHA256SUMS
         |
         v
Authentic expected SHA-256 digest
         |
         +---- compare ---- Calculated digest of downloaded ISO
                               |
                         Match: continue checks
                         Mismatch: STOP
```

Follow the [Ubuntu image verification procedure](https://documentation.ubuntu.com/security/software-integrity/image-verification/) to obtain and authenticate the signing key. Verify the fingerprint using a trusted channel, not merely the key's displayed name. Download the matching release's `SHA256SUMS` and `SHA256SUMS.gpg` and retain them with the ISO. Use the exact current instructions for the selected release. The verification keyring must already have been independently authenticated.

Once a trusted keyring called `ubuntu.gpg` and the release files are present in an approved verification directory on a GNU/Linux host with the required tools, the documented verification commands are:

```bash
gpgv --keyring ./ubuntu.gpg ./SHA256SUMS.gpg ./SHA256SUMS
```

Only if the signature verifies successfully under the expected trusted key, continue:

```bash
sha256sum -c --ignore-missing ./SHA256SUMS
```

Confirm that the result explicitly names the intended ISO and reports `OK`. A successful check of a different file is insufficient. `--ignore-missing` skips absent files, so inspect the actual filename. An unavailable tool, unmatched image, unknown key, signature error or checksum mismatch is a stop condition. Do not bypass verification. For Windows or another host, follow the publisher's approved verification method rather than installing extra tools without approval.

These commands are documented examples for actual downloaded artifacts. No ISO, verification key or cryptographic result is supplied by this lesson; your real result must be recorded separately.

## 6. Path A — Ubuntu in a conventional virtual machine

Use this path only if your pre-installation checks pass. The following is a GUI-oriented procedure for an authorized Ubuntu Desktop guest, using VirtualBox as an example. Other hypervisors have different controls. Follow the [Ubuntu VirtualBox walkthrough](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox) and your installed hypervisor's documentation for version-specific screens.

### Step 1 — Prepare the host

1. Confirm the supported hypervisor and guest architecture.
2. Establish the host backup and recovery plan. Save unrelated work.
3. Install the verified hypervisor package using its documented host installer only with authorization. If host drivers, feature changes or restart are required, confirm approval first.
4. If installation reports incompatible virtualization or a managed-device policy, stop. Do not disable security features or modify firmware to work around it.

### Step 2 — Create a new guest

1. Open the hypervisor manager and choose to create a new VM.
2. Give it a non-sensitive name such as `linux-cli-lab`.
3. Select the verified Ubuntu ISO and matching OS/architecture settings.
4. Set virtual CPUs, RAM and virtual disk size using the release requirements and your recorded resource budget.
5. Create a new virtual disk in the approved host folder. Do not attach physical disks or existing valuable virtual disks.
6. Keep shared folders, shared clipboard, drag-and-drop and unnecessary USB/device passthrough disabled. Use no network or authorized NAT; do not enable bridged mode or port forwarding for this lesson.
7. Review every setting before booting. NAT permits outbound connectivity and is not a complete network security boundary.

### Step 3 — Install Ubuntu inside the guest

1. Start only the new VM. The Ubuntu installer should appear inside its window.
2. If the hypervisor uses unattended installation, inspect its destination and account settings first. Alternatively use the manual installer workflow appropriate to the version.
3. Select keyboard, language and time zone as needed. Do not enter personal or corporate data into optional services.
4. Confirm the installer storage target is the newly created virtual disk. An installer option that erases a disk may be destructive; never accept it unless you have independently confirmed that only the new disposable guest disk is affected. If physical or valuable disks are visible, cancel and fix the VM configuration before proceeding.
5. Create a normal user account with a unique password, not a root login. A distribution's initial user may have administrative capabilities through `sudo`; that does not justify using them for ordinary exercises.
6. Complete installation, restart the guest as requested and detach installation media if necessary. If asked to restart the host, first verify why and obtain approval.

### Step 4 — Establish a baseline

1. Sign in as the normal guest user and open the guest terminal application.
2. Verify the environment using section 8. If setup or security updates are required, perform them only as approved maintenance using official repositories.
3. Shut down the guest cleanly, then use the hypervisor snapshot interface to create a clearly named baseline such as `clean-lab-baseline`. Record the guest release, configuration and snapshot date.
4. Confirm no host shares or unnecessary exposure have been enabled. Start the guest again and verify normal login and shell access.

A snapshot preserves a VM state for restoration; it is not an independent backup. Restoring may discard subsequent changes, and snapshot files can be lost with the host disk. Maintain a separate approved backup of important synthetic work before restoring. Never restore or delete snapshots of an unrelated VM.

**Expected result:** A functioning Ubuntu guest, separately identifiable from the host, with a normal-user terminal and a known recovery baseline. A booted guest is not yet an admitted lab: complete sections 8–11.

## 7. Path B — Ubuntu on WSL 2

WSL 2 is suitable for authorized Windows-based Linux command-line practice. The exact prerequisites and available distributions depend on the Windows and WSL version. Follow [Microsoft's installation guide](https://learn.microsoft.com/en-us/windows/wsl/install) and [Ubuntu's WSL 2 guide](https://ubuntu.com/wsl/docs/latest/howto/install-ubuntu-wsl2/). The modern streamlined install route requires a supported Windows 10 build (Microsoft documents version 2004/build 19041 or later for this route) or Windows 11, with applicable virtualization support. A technically compatible but unsupported host release is not an approved default.

### Step 1 — Inspect existing WSL from Windows

Open Windows PowerShell or Windows Terminal with a **PowerShell** profile, not an Ubuntu Bash session. Use the following read-only commands where WSL is available:

```powershell
wsl --status
wsl -l -v
wsl --list --online
```

The first reports configuration, the second installed distribution names and WSL generation, the third available online installations. The online listing requires network access. If WSL is not installed or a command is unsupported, stop and consult the official guide. Do not interpret a missing command as permission to enable features.

If you already have a supported Ubuntu distribution with VERSION 2 and approval for its use, reuse it; do not reinstall or convert it unnecessarily. Keep the distro name exactly as listed.

### Step 2 — Install only if necessary and approved

For a new approved WSL setup, use an elevated PowerShell session only for the documented host installation operation. For example, if `Ubuntu-24.04` is listed and selected as a supported release:

```powershell
wsl --install -d Ubuntu-24.04
```

This is an example selection, not a claim that 24.04 is the newest release. The command can enable Windows components and install a distribution; it needs the authorized host setup, available disk and network, and may request a restart. Do not run it if your lab already exists. Save host work before any authorized restart. Follow the official version-specific alternative if this option is unavailable; do not improvise host configuration changes.

Open Ubuntu after installation and create its Linux username and password when prompted. The password may not visibly echo when typed. Use a unique credential and never put it in a lesson note or command history. The Linux user is separate from your Windows account even though WSL integrates with Windows.

### Step 3 — Verify generation and launch the correct distribution

Return to a normal PowerShell session:

```powershell
wsl -l -v
```

For example, an illustrative listing might contain a row with NAME `Ubuntu-24.04`, STATE `Stopped`, VERSION `2`. Actual names and state vary. If VERSION is 1, stop and plan an approved migration or use another lab; conversion of an existing distro can affect data, require time and fail. Back it up first and follow the official instructions rather than converting automatically.

To launch the example installed distro:

```powershell
wsl -d Ubuntu-24.04
```

Replace the example name with the exact installed name if different. You are now entering Linux; the next command belongs in **Bash**, not PowerShell:

```bash
cd -- "$HOME" && pwd -P
```

Only continue when the displayed physical directory is the authorized Linux home and not a Windows-mounted path. The initial working directory may be inherited from Windows.

### Step 4 — Understand WSL filesystem risks

Windows drive C is commonly exposed under `/mnt/c`. Other host paths may also be mounted or customized. Windows can access WSL files through supported integration interfaces. Keep this curriculum's data under the authorized Linux home, not Windows-mounted drives, and do not edit WSL's backing virtual disk directly from Windows.

```text
Illustrative approved Linux workspace:
  /home/learner/linux-cli.A1B2C3D4/

Host data outside this lesson's permitted boundary:
  /mnt/c/Users/...        (Windows files)
  /mnt/d/...              (another mounted drive, if present)
  /etc/...                (system configuration, no writes)
```

The name `/home` alone is not proof of isolation: check physical path, mount origin, account ownership and administrator-provided boundaries. Linux and Windows filesystems can differ in permissions, links, case behavior and performance. A normal WSL user can still have access to important host files. Avoid invoking Windows executables or altering mount configuration as part of the exercises.

### Step 5 — Plan WSL recovery

WSL distribution export/import is a backup and migration mechanism; it is not a conventional VM snapshot workflow. Use the [WSL command reference](https://learn.microsoft.com/en-us/windows/wsl/basic-commands) if a full distribution backup is authorized. Before exporting, save and close lab workloads; coordinate shutdown of the selected distribution if needed, verify the exact distro and target archive, check free space, protect the archive and verify restorability in a separate approved test instance. Do not overwrite backups or unregister the existing distribution as an exercise. Unregistering removes its data.

Closing a terminal is not guaranteed to stop every Linux workload. Stopping WSL can terminate running jobs, and shutting down all WSL distributions can affect unrelated work. For this lesson, exit your own shell after completing and checking the fixture; do not issue global shutdown or termination commands. Preserve evidence and use approved recovery if setup fails.

**Expected result:** An approved Ubuntu instance listed as WSL generation 2, a normal Linux user, and a known authorized Linux-home workspace.

## 8. Common environment verification (all Linux paths)

### 8.1 Identify the correct shell and user

Run these read-only commands in a dedicated terminal inside the authorized Linux environment. Do not type prompt symbols. Each command should be run and checked individually; stop on an unexpected failure.

```bash
id -u
pwd -P
bash --version
command -v ls
```

| Command | What to look for | Important limitation |
|---|---|---|
| `id -u` | Numeric effective UID other than 0 | Nonzero UID does not prove authorization or absence of administrative capabilities |
| `pwd -P` | Physical current directory | A path alone does not prove mount provenance or isolation |
| `bash --version` | Installed Bash version | Does not prove the current shell is Bash |
| `command -v ls` | The shell's resolution for `ls` | Could be a function, alias or executable; not proof that a package is trustworthy |

Check the current shell and the environment separately:

```bash
printf 'Current Bash version: %s\n' "${BASH_VERSION-not-bash}"
uname -srm
cat /etc/os-release
```

If not already using Bash, start a dedicated Bash session with `bash` from the trusted terminal and repeat the verification. Be aware that startup files can run code; use only a trusted configured account and do not source unknown files. Shell startup details are taught in lesson 22. If `/etc/os-release` is absent, inspect `/usr/lib/os-release` when present and consult the environment's documentation. Do not infer physical host hardware from guest kernel output alone.

**Stop if effective UID is 0.** Return to the normal-user session through your approved environment's login mechanism. Do not try to correct permissions by applying broad `chmod` or ownership changes. If a restricted environment provides only root, the live gate remains pending until an appropriate normal-user lab exists.

### 8.2 Resource and filesystem inspection

After checking authorization, inspect only the lab's Linux home and resource budget:

```bash
printf 'Home: %s\n' "$HOME"
realpath -e -- "$HOME"
df -h -- "$HOME"
free -h
```

The first two reveal the configured and canonical home paths. `df` reports the filesystem containing the specified directory, and `free` reports Linux-visible memory statistics if installed. In a guest these can differ from physical-host capacity. Check both host and guest using their appropriate interfaces. Values depend on the environment; no minimum is inferred from sample output. If `free` is absent, use the approved environment's resource interface instead.

For GNU/Linux with util-linux installed, an additional read-only check is:

```bash
findmnt --target "$HOME"
```

This identifies the mount containing the home directory. It is supporting evidence, not a guarantee that no other host access is possible. Inspect privately; redact user names, mount paths and device identifiers before sharing. For a container or WSL instance, confirm the actual launch configuration or environment inventory with its owner. If the home is a host share, symlink or otherwise outside the admitted boundary, do not proceed with the fixture recipe.

## 9. Utility availability and approved installation

### 9.1 Required versus optional tools

You do not need to install everything at once. Inventory tools before their corresponding lessons, using the stage command-reference matrix.

| Tool family | Examples / role | Package on Ubuntu to investigate if missing |
|---|---|---|
| Shell | `bash`, `help`, `type`, `command`, `printf`, `read`, `test` | `bash` (many are built-ins) |
| Core file and stream utilities | `ls`, `mkdir`, `rmdir`, `touch`, `mktemp`, `cp`, `mv`, `ln`, `rm`, `cat`, `tac`, `head`, `tail`, `stat`, `readlink`, `realpath`, `tee`, `date`, `id`, `uname`, `env`, `printenv`, `stty` | `coreutils` |
| Manual documentation | `man`, `apropos`, `whatis` | `man-db`; relevant manual pages also need to be installed |
| Info documentation | `info` | `info` |
| File identification | `file` | `file` |
| Pagers and location utilities | `less`, `more`, `whereis`, `findmnt` | `less`, `util-linux` (check actual packaging) |
| Calendar, locale, hostname and discovery | `cal`, `locale`, `hostname`, `which` | Provider/package varies by release; inspect official package catalog |
| Terminal display | `clear`, `reset` | `ncurses-bin` (check provider) |
| Terminal multiplexers | `tmux`, `screen` | `tmux`, `screen` |
| Terminal editors | `nano`, `vim` | `nano`, `vim` |
| Static script analysis | `shellcheck` | `shellcheck` |
| Memory inspection | `free` | `procps` |

These package names are candidates for Ubuntu, not a guarantee of availability in every release, configured repository or minimal environment. Built-ins do not require separate executable packages. Alternative tool implementations may accept different options. Some tools (man, Info, tmux, Screen, Nano, Vim, ShellCheck) are needed only later or can initially be studied through documentation; a missing live tool remains a pending practical requirement.

### 9.2 Read-only command availability checks

```bash
command -v bash
command -v mktemp
command -v realpath
command -v stat
command -v man
command -v tmux
command -v shellcheck
```

Run individually and record whether each resolves. A missing result can indicate the tool is not installed or not discoverable in the current shell. Do not assume an absent utility is an OS failure. Command resolution and PATH are taught in lesson 13. Where present, local `--version` or help output can identify implementations; not all commands accept the same flags.

### 9.3 Optional package setup in an authorized Ubuntu lab

APT is Ubuntu's package-management tooling. Repository metadata describes available packages and versions; the package manager checks repository authenticity according to configured trust, resolves dependencies and installs files. Package installation may run maintainer scripts and change system state. It is separate from the normal-user lesson activities.

For example, investigate ShellCheck without changing the system:

```bash
apt-cache policy shellcheck
```

Inspect candidate version and configured sources. This uses locally cached metadata, which may be stale. Check the selected release's official package catalog and repository configuration; never add untrusted package sources or disable signature checks to obtain a missing tool.

Only if a needed package is missing and the owner explicitly authorizes maintenance in a dedicated Ubuntu guest or WSL lab, follow the [Ubuntu package-management guide](https://ubuntu.com/server/docs/how-to/software/package-management/). For example, the approved administrator can refresh package metadata and install the verified package:

```bash
sudo apt update
```

Check success and repository messages before proceeding. This refreshes package metadata and uses network and disk; it is not a full system upgrade. Then inspect the candidate again and, only if it is correct:

```bash
sudo apt install shellcheck
```

Review the proposed changes, dependencies and disk usage before confirming. Do not automatically accept unexpected changes; cancel on questionable sources, removals, permissions or package identity. Verify installation from a normal shell with `command -v shellcheck` and `shellcheck --version`. If either fails, stop and investigate. Do not use `sudo` for the later synthetic exercises.

**Recovery:** Establish a backup or guest baseline before maintenance; if installation fails, record the error and consult administrator-approved recovery guidance. Do not attempt random repair commands, delete package lock files, force an install, remove core packages or repeatedly retry indefinitely. If authorization or network is unavailable, use documentation for that tool and record live verification as pending.

## 10. Build the standard safe laboratory workspace

### 10.1 Safety contract

The module uses an authorized private Linux-home directory, a fresh fixture for each independent example, normal-user execution, small synthetic data and explicitly checked results. This does not isolate malicious programs or protect against another process running as the same user. It is a disciplined workspace convention for benign learning activities.

Before every state-changing operation, verify:

| Question | Required answer |
|---|---|
| Who is executing? | Authorized normal user; effective UID is not 0 |
| Where is the target? | Approved physical Linux-home location; no host share or symlink escape |
| What will change? | Only specifically named synthetic artifacts in the fresh fixture |
| Can it overwrite? | Fresh unique location; inspect before writing |
| Can it consume excessive resources? | Fixed tiny inputs; no unbounded loops, tasks or downloads |
| How will success be verified? | Expected paths, file contents, metadata and status |
| How will recovery work? | Remove only owned known files or restore approved disposable guest after backup |

Follow the stage overview safety classifications. Read-only inspection and controlled fixture writes are the scope of the lesson; administrative changes, recursive deletion and production work are excluded. If the applicable policy is unavailable, the live admission gate is pending.

### 10.2 Create a fresh directory — guided recipe

The following is the standard supervised recipe used in subsequent lessons. Quoting, variables, command substitution, `&&`, filesystem metadata and redirection will be taught formally later. You do not need to memorize their internals today.

Start a **dedicated**, admitted normal-user Bash session. Confirm the actual `HOME` is nonempty, belongs to the authorized user and has been checked using section 8. Verify `mktemp`, `mkdir`, `cat`, `stat`, `realpath`, `rm`, `rmdir` and `pwd` are available and resolve as expected. Do not run this in an unknown shell or a shared/host-mounted directory.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

What happens:

- `umask 077` makes future default file creation in this shell restrictive by masking group and other permission bits. It does not retroactively change existing files and is not a complete access-control policy.
- `mktemp -d` securely creates a new directory with a generated suffix; the template specifies an approved parent and eight `X` placeholders. The quoted path preserves spaces in the home path.
- `lab=$(...)` stores the directory name printed by `mktemp` in a shell variable.
- `&&` runs the next command only if the preceding command succeeds. `cd` changes the current shell's working directory. `pwd -P` displays its physical location.
- `--` is the end-of-options marker for the supporting tools used here, not a universal command syntax.

**Stop unless creation and navigation succeeded and the displayed physical path is exactly the newly created directory beneath your admitted Linux home.** If creation succeeds but navigation fails, the directory may remain; record its location and clean it up only after explicit verification. Do not fall back to a predictable name or continue in the old directory.

Inspect the directory before writing:

```bash
stat -c 'mode=%a owner_uid=%u type=%F' -- "$lab"
id -u
```

On the intended GNU/Linux filesystem the new directory should be owned by your effective user and normally have mode `700` (owner read/write/search, no group/other permissions). If the mode or owner is unexpected, stop and consult the lab owner. These are GNU `stat` options, and other implementations differ. Verify that the new directory is empty and has no unexpected entries; never operate in a previously populated fixture.

### 10.3 Create the module's synthetic inputs

Only after the previous checks pass, run the following lines one at a time, verifying success after each. All paths are relative to the new private lab directory. Do not repeat these write commands in an old fixture: `>` can truncate an existing file before the command writes to it.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Expected structure:

```text
linux-cli.<generated-suffix>/
├── input/
│   ├── .hidden
│   ├── -note.txt
│   ├── sample.txt
│   └── with space.txt
├── logs/
└── output/
```

These files are deliberately chosen for later exercises: simple lines, a space in a filename, a leading dot, and a leading dash. They contain no real customer data or credentials. The command text and names are exact; the generated directory suffix varies.

### 10.4 Verify the actual state

```bash
pwd -P
ls -la -- input
cat -- input/sample.txt
cat -- 'input/with space.txt'
cat -- input/.hidden
cat -- input/-note.txt
realpath -e -- input/sample.txt
stat -c 'mode=%a size=%s' -- input/sample.txt
```

Expected text from the first `cat`:

```text
alpha
beta
gamma
```

The other files should contain `one`, `hidden` and `dash`, each followed by a newline. With these ASCII inputs and a newline after each line, `sample.txt` is 17 bytes: 5 + 1 + 4 + 1 + 5 + 1. The expected permission mode for ordinary new files in this setup is `600` on a conventional Linux filesystem. Listing order, paths, owner and timestamps vary. Verify the real path remains under the new fixture, not just that the command exited successfully.

Record the actual output and discrepancies privately; redact the home path and user identifiers in shared notes. Do not publish the entire environment, history, hostname or unrelated filesystem listings. Do not use `cat` on unknown binary data.

### 10.5 Controlled failure observation

In the fresh fixture, confirm `input/missing.txt` does not exist (including no symlink or unexpected entry). Then run a read-only command targeting that deliberately absent synthetic file:

```bash
cat -- input/missing.txt
printf 'previous status=%s\n' "$?"
```

Expected: a diagnostic and nonzero status; GNU `cat` commonly returns 1 for this failure. The status must be captured immediately. This does not change files. If the file unexpectedly exists, do not delete it simply to make the example fail; stop and investigate the fixture.

The exercise demonstrates that an error message and an exit status are distinct. Detailed command syntax and statuses are covered in lesson 04, and streams in lesson 16.

### 10.6 Cleanup and recovery

Retain a sanitized evidence record outside the temporary fixture in your approved notes location, or write it on paper. Before cleanup, verify the physical working directory is still the exact directory you created, the `lab` variable still identifies it, the parent is authorized, and the file/directory inventory matches the fixture above. No symlink, unexpected item or active job should be present. If anything differs, stop; do not delete unknown content. Use an approved backup or disposable-guest recovery plan if necessary.

Remove only these four individually named synthetic files. Interactive prompts provide an additional safeguard; inspect each prompt and confirm only the known file. Declining a prompt may leave the file behind; verify afterward.

```bash
rm -i -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
```

After independently checking the four files are absent and the subdirectories contain no other entries:

```bash
rmdir -- input output logs
```

If any removal fails, stop rather than switching to recursive or force deletion. Verify the remaining fixture is empty, then leave it and remove that exact empty directory:

```bash
cd -- "$HOME" && pwd -P
```

Only after confirming you returned to the approved parent and `$lab` still denotes your exact now-empty fixture:

```bash
rmdir -- "$lab"
```

Check the named directory no longer exists without searching or deleting unrelated paths. Close the dedicated shell with `exit` when finished, after ensuring no work is pending. This also discards the temporary shell's `umask` setting and variables. Do not delete the user's home, the distro or any VM image as part of ordinary cleanup.

## 11. Lab admission evidence and independent readiness verification

### 11.1 Record a lab admission manifest

Use the stage overview progress tracker and command matrix when available. The following template can be recorded in your approved learning notes. Do not record credentials or actual private paths in public evidence.

| Field | Learner entry |
|---|---|
| Environment type and chosen release | |
| Host/guest boundary and CPU architecture | |
| Authorization and permitted operations | |
| Host and guest CPU/RAM/storage budget | |
| Verified installer/image provenance, or existing lab reuse | |
| Recovery baseline and approved backup location (redacted) | |
| WSL version or VM configuration, where applicable | |
| Effective UID normal-user check | |
| Bash version and current-shell check | |
| Required utilities and versions; optional missing tools | |
| Approved physical workspace and mount provenance (redacted) | |
| Fixture creation and content verification | |
| Deliberate failure status and interpretation | |
| Cleanup verification | |
| Unresolved blockers and remediation | |
| Admission decision and date | |

Evidence labels: **documented expected**, **illustrative**, **simulated**, **observed (learner lab)**. Do not label these example outputs as your observations. For an observed entry retain command, relevant version, expected and actual state, status where relevant, interpretation and next action. An unavailable lab means live practical work is pending.

### 11.2 Independent exercise

After cleaning up the guided fixture, independently plan a fresh workspace under the same approved Linux home. Use a different small ASCII text fixture with at least one filename containing a space. Without copying the guided sequence mechanically:

1. Explain why the selected environment is appropriate and where the host boundary lies.
2. Confirm normal-user execution, Bash and required tools.
3. Create a fresh unique directory with restrictive permissions and verify its physical location.
4. Write only your synthetic inputs, predict their byte sizes and verify their contents.
5. Investigate a deliberate read-only missing-file failure and interpret the status.
6. Clean up only your known artifacts and verify the final state.
7. Complete the manifest and explain any limitations or deviations.

No complete solution is provided for this independent task. If a practical step is unavailable, draw or describe the procedure, identify the blocker and mark the execution evidence pending rather than claiming mastery.

## 12. Troubleshooting and recovery

Use evidence before changing configuration. Identify whether the problem is at the host, virtualization, guest OS, shell, command, filesystem or resource layer.

| Symptom | Likely cause to investigate | Safe first response |
|---|---|---|
| WSL install option unavailable | Unsupported version or disabled feature | Inspect host version; consult official guide or administrator; no bypass |
| WSL distro opens under `/mnt/c` | Windows working directory inherited | Navigate to approved Linux home and verify physical path |
| WSL reports VERSION 1 | Different WSL generation | Stop; plan approved backup/migration or alternate lab |
| VM fails to start | Architecture, virtualization or hypervisor compatibility | Review exact vendor error, host support and permissions; no firmware change |
| VM feels slow | Host memory pressure, oversubscribed CPU or storage | Stop workload; inspect budgets; use lighter approved option |
| Guest installation disk uncertain | Wrong attached storage | Cancel installer; inspect virtual hardware with owner |
| ISO signature/checksum failure | Wrong or corrupt file, untrusted source/key | Do not boot; re-obtain and verify through official process |
| `id -u` is 0 | Root shell | Stop and return to normal-user login |
| `command -v` yields nothing | Missing utility or search-path issue | Check correct shell, official documentation and availability |
| `apt` reports permission or repository error | Authorization, network, trust or stale metadata | Stop; inspect and escalate to approved maintainer |
| `mktemp` fails | Invalid path, permission, storage exhaustion | Stop; inspect home, quota and authorized boundary; no predictable fallback |
| File mode differs | Filesystem/mount permission semantics | Stop and investigate; no blanket permission changes |
| `rmdir` fails | Unexpected remaining entries or directory in use | Inspect exact fixture; do not use recursive deletion |
| Terminal becomes inaccessible | Session/application state | Save evidence, open a new approved terminal or use documented recovery; do not terminate unrelated jobs |

Recovery decision:

```text
Unexpected result
  -> stop writes and preserve sanitized evidence
  -> identify environment and authorized target
  -> inspect version, permissions, path, resources and error
  -> correct one supported cause only if authorized
  -> rerun a bounded synthetic verification
  -> if unresolved: stop, restore approved baseline or seek administrator help
```

A snapshot restoration or distribution import is a separate state-changing maintenance operation. Preserve required newer data before restoring; verify the exact target, recovery source and permissions. Never restore an unrelated environment.

## 13. Engineering applications and trade-offs

| Discipline | Why this lab practice matters |
|---|---|
| Software and backend engineering | Reproduce interpreter and utility behavior without altering production systems |
| Data engineering | Keep test datasets separate from real data and verify filesystem semantics |
| DevOps, SRE and platform engineering | Maintain reproducible baselines, least privilege and recovery evidence |
| ML and MLOps | Record environment versions and run experiments in predictable workspaces |
| AI infrastructure and Generative AI | Avoid unnecessary compute spend, GPU provisioning and secret exposure during development |

A VM often provides clearer guest separation and easy baseline restoration, but costs more host resources. WSL is convenient on Windows, but host integration requires care. Native Linux avoids virtualization overhead, but risks reaching valuable personal data. Containers can be lightweight and reproducible, yet may lack necessary interactive features and require careful boundary configuration. None makes untrusted shell execution automatically safe.

Do not optimize for the most complex infrastructure. Optimize for authorized, reproducible, resource-appropriate learning. Advanced permission management, package administration, remote servers, container deployment and performance tuning belong to later modules.

## 14. Knowledge checks and mastery gate

### Conceptual questions

1. Why is a private directory not a security sandbox?
2. How does WSL 2 differ from WSL 1 and a conventional Ubuntu VM?
3. Why can guest RAM and disk space differ from available host capacity?
4. What does checking a SHA-256 digest establish, and why is a trusted signature also important?
5. What is the difference between a VM snapshot and an independent backup?
6. Why does a nonzero effective UID not establish complete safety?
7. Why should a new package be investigated before installation?
8. Why does a successful `mktemp` not by itself prove that later writes are authorized?
9. Explain how the fixture's 17-byte file size follows from the text and line endings.
10. What would you do if a cleanup command reported a nonempty directory?

### Practical acceptance

| Competency | Required evidence |
|---|---|
| Lab selection and authorization | Explain choice and constraints; approved environment and applicable policies |
| Environment identification | Normal effective UID, shell, kernel and distribution observations |
| Installation/reuse judgment | Provenance and supported configuration if installed, or verified existing setup |
| Resource and boundary management | Host/guest resource budget, mount and physical workspace verification |
| Recovery | Appropriate VM snapshot/backup, WSL backup plan or approved native recovery |
| Command availability | Required tools verified; optional unavailable tools and later gates recorded |
| Workspace creation | Fresh unique location, expected ownership and restrictive permissions |
| Correctness and failure handling | Verified synthetic contents and expected failure evidence |
| Cleanup | Only owned artifacts removed; final state verified |
| Independent learning | Independently recreate a fresh fixture and explain all decisions |

A learner passes only when the applicable admission policies, practical evidence and independent competence are satisfied. Installing Ubuntu, seeing a terminal or reading this lesson does not demonstrate mastery. Missing required tools, authorization, safety policies, normal-user access, recovery arrangements or live evidence leave the relevant gate pending. Do not advance to live examples until the lab is admitted.

## 15. Key takeaways and next lesson

- Reuse an approved Linux lab; choose Ubuntu VM or WSL 2 only when needed and supported.
- Keep host data, guest data and synthetic practice artifacts separate; a directory is not an enforceable security boundary.
- Verify trusted installation sources, the target environment, user identity, versions, resources and actual resulting state.
- Prefer normal-user execution, fresh unique workspaces, bounded fixtures and exact cleanup.
- Record actual evidence honestly and stop on unresolved safety or compatibility issues.

Once the admission gate is satisfied, continue to [03-terminal-shell-console-and-tty.md](03-terminal-shell-console-and-tty.md). You will deepen the distinction between a terminal interface, shell process, console and TTY.
