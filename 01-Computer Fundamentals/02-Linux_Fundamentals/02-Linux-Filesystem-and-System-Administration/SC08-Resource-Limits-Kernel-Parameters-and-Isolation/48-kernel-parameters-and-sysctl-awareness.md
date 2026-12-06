# 48 — Kernel Parameters and sysctl Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC08-Resource-Limits-Kernel-Parameters-and-Isolation/`  
**File:** `48-kernel-parameters-and-sysctl-awareness.md`  
**Scheduled position:** 39/70 (original lesson number 48)  
**Suggested active study:** 2–3 hours, plus remediation as needed; this is a proposed lesson allocation, not a mandatory time threshold.

> **Safety boundary:** This lesson is about inspecting kernel parameters and reasoning about configuration changes. Do not write to `/proc/sys`, run `sysctl -w`, load a configuration through `sysctl -p` or `sysctl --system`, restart a sysctl loader, modify system configuration, or reboot a machine for this lesson. No elevated privileges, kernel stress, paid cloud resources, or real workload changes are needed. A disposable VM is not permission to ignore these rules. Every change example below is either a paper exercise or an ordinary file created in a private synthetic workspace.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 Why this lesson exists

A Linux server runs programs on top of a kernel that manages memory, processes, files, devices and network communication. Some aspects of its behavior are configurable while the kernel runs. For example, the virtual-memory subsystem has policies governing reclaim and writeback. The networking subsystem has parameters governing packet handling. A system administrator must be able to identify the relevant mechanism, find its current value, understand its scope, and decide whether a change is justified. Knowing a command that can change a number is not the same as understanding the consequences.

Consider a data engineer whose worker cannot open another input file. Increasing every limit on the machine would be a poor response. The failure might arise from a per-process descriptor limit, a leak, a system-wide file-object limit, or an unrelated permission error. A good engineer first identifies the layer and collects evidence. This lesson completes the resource-management subcategory by adding kernel-level controls to the per-process and workload-level controls already learned.

### 1.2 Prerequisite checkpoint

| Prior knowledge | Reuse in this lesson |
|---|---|
| Stage 0 operating systems, memory, storage and virtualization | Kernel/user-space separation; page cache, RAM, swap, VM versus container |
| Stage 1 overview and Module 01 shell foundations | Safe command selection, quoting, exit status, subshells, private workspace, command help |
| [Virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | `/proc` is a live kernel interface, not ordinary persistent storage |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization is distinct from command availability |
| [Buffered writes and durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Writeback versus application durability |
| [Systemd and services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | Boot-time configuration loader versus actual workload health |
| [Journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Scoped diagnostic evidence |
| [Resource limits](35-ulimit-prlimit-and-resource-limits.md) | Per-process soft/hard limits |
| [Cgroups and namespaces](36-cgroups-namespaces-and-container-resource-awareness.md) | Hierarchical workload controls and scope of kernel views |

Before live work, explain why reading a known `/proc` entry differs from editing a file, what `id -u` reports, how to capture `$?`, and why a container may expose a restricted view of its kernel. If you cannot, revisit the relevant prerequisite and repeat a small non-root exercise before proceeding. The stage admission and laboratory policies still apply.

### 1.3 What you should be able to do

- Explain the relationship between user-space `sysctl`, procfs, kernel handlers and kernel state.
- Classify a setting by subsystem, runtime versus persistent intent, unit, permissions and scope.
- Read a fixed set of documented parameters and independently compare each with its `/proc/sys` representation.
- Distinguish a sysctl parameter from a process limit, a cgroup control, a boot argument and an application configuration.
- Interpret swappiness correctly and calculate illustrative writeback, commitment and descriptor-budget examples without changing settings.
- Resolve simple configuration precedence conflicts on paper, distinguishing procps from systemd.
- Design a minimal change proposal with baseline, measurable objective, authorization, verification and rollback plan.
- Diagnose missing parameters, denied access, configuration drift and unexpected workload behavior without bypassing protection.

### 1.4 How to study and record evidence

Read the mental model, predict each command, consult the installed manual, perform the bounded observation, compare with an independent read, then attempt the exercises without copying the guided solution. Evidence labels used here: **D** documented behavior; **I** illustrative values/output; **S** simulated incident; **E** your actual recorded observation; **P** pending evidence. All numbers and example outputs in this lesson are D/I/S unless explicitly recorded by you as E. The supplied code is a reference implementation, not your demonstrated competency. Do not confuse a successful read with successful tuning.

## 2. Kernel parameters and their internal mechanisms

### 2.1 Kernel state versus ordinary configuration

A kernel parameter is a value or control used by kernel code. Some are chosen at build time; some are supplied at boot; some can be read or modified during operation. The term sysctl here means the Linux runtime parameter interface and the procps user-space utility, not all kernel settings. A kernel compiled without a feature may have no corresponding control. Some drivers expose settings through sysfs instead. Application preferences, systemd service properties and environment variables are distinct interfaces.

Think of a building with a central heating controller. A display may show the current temperature, a control may set the target temperature, and the building's wiring determines which devices can be controlled. A configuration document kept in a drawer has no effect until someone reads it and applies it. In Linux the kernel is the controller, procfs exposes selected controls, and a boot-time loader may turn a configuration file into runtime assignments. This analogy does not imply that every displayed value is writable or that every control affects the whole machine.

```text
User space                              Kernel space
+------------------------+              +-----------------------+
| sysctl kernel.ostype   |--- open/read -> procfs /proc/sys      |
| cat /proc/sys/...      |--- open/read -> registered handler    |
+------------------------+              | -> current state      |
                                         +-----------------------+
+------------------------+                          ^
| ordinary .conf files   |                          |
| on persistent storage  | --> authorized loader --+ (write)
+------------------------+

Read path: observe.  Write path: may change live behavior.
Configuration text alone does not change the kernel.
```

The modern Linux `sysctl` utility normally accesses the procfs files under `/proc/sys`. Do not confuse it with the historical `_sysctl` system call interface, which is obsolete and no longer available on modern kernels. Ordinary filesystem system calls such as open, read and write reach procfs through the kernel's virtual filesystem layer. A kernel-registered handler supplies or parses the value. A file shown with zero length can still produce data when read because its contents need not be stored as ordinary disk blocks. Permission checks, namespaces, mount policy and handler-specific validation all affect the operation.

Some controls are read-only facts, such as the operating-system type. Some have both a readable state and a write operation. Some are action triggers rather than normal preferences: writing a value may initiate an operation, and restoring the previous numeric value cannot undo that operation. A few reads also have side effects; for instance the VM statistics refresh interface is not a harmless ordinary scalar read. Do not recursively read `/proc/sys` or discover controls by experimenting with them. Use documented, specifically approved keys.

### 2.2 Key naming and path mapping

A simple key such as `vm.swappiness` maps to `/proc/sys/vm/swappiness`. The first component usually names a subsystem, and the remaining components locate the specific parameter. For simple names, converting dots into slashes is sufficient. For keys containing literal dots in a path component (for example a network interface name with a dot), separator interpretation becomes more subtle. Do not mechanically convert arbitrary user-supplied keys. Consult the exact utility/loader syntax and use a documented full path. The guided script deliberately accepts no arbitrary keys.

| Simple key | Corresponding procfs path | Meaning at awareness level |
|---|---|---|
| `kernel.ostype` | `/proc/sys/kernel/ostype` | OS type, normally Linux |
| `vm.swappiness` | `/proc/sys/vm/swappiness` | Relative cost preference in memory reclaim |
| `vm.overcommit_memory` | `/proc/sys/vm/overcommit_memory` | Memory commitment policy |
| `fs.nr_open` | `/proc/sys/fs/nr_open` | Kernel ceiling on per-process descriptor limits |
| `fs.file-max` | `/proc/sys/fs/file-max` | Limit for allocated system file handles |
| `net.ipv4.ip_forward` | `/proc/sys/net/ipv4/ip_forward` | IPv4 packet forwarding setting |

These are examples, not an exhaustive catalog or recommendations for changes. Availability and visibility vary by environment. A key's prefix alone does not establish its namespace scope, permissions, unit or effect. `kernel.*` is not automatically global; `net.*` is not automatically safe inside a container.

### 2.3 Control layers: choose the right mechanism

| Layer | Example | Question it answers |
|---|---|---|
| Application | Worker count, input batch size | What work does this program request? |
| Process rlimit | `RLIMIT_NOFILE`, `ulimit -Sn` | What per-process limit does it inherit? |
| Workload cgroup | `memory.max`, `cpu.max` | What does the process group account for or enforce? |
| Namespace | Network or UTS namespace | Which view of kernel resources is visible? |
| Runtime sysctl | `vm.swappiness`, `fs.nr_open` | Which particular kernel behavior or bound is configured? |
| Boot configuration | Kernel command-line parameter | What is selected at kernel initialization? |
| Build configuration | Kernel compile-time option | Is a feature available at all? |

A systemd unit can set rlimits and place a service in cgroups; the boot-time sysctl service is a different mechanism. A GPU memory allocation failure cannot be diagnosed solely with CPU virtual memory controls. A host may have abundant RAM but a container can still encounter its own cgroup limit. A process may have ample descriptor capacity while the system is short of file objects. Learn to test competing explanations rather than treating sysctl as a universal tuning interface.

### 2.4 Scope and privilege

The same kernel can serve multiple containers. Many networking parameters are scoped to a network namespace, some IPC parameters to an IPC namespace, and UTS hostname-related controls to a UTS namespace; other controls concern node-wide resources. Scope depends on the exact key and kernel version. A namespaced setting can still affect multiple processes in that namespace or indirectly affect shared resources. Container runtimes may reject unsafe or non-namespaced controls; namespace isolation is not authorization. A full VM normally has a separate guest kernel, but a shared host directory or attached physical resource is not automatically safe.

Read access may fail because a path is absent, hidden, not readable under DAC/MAC, or unavailable in the current mount namespace. Writes require appropriate authority in the applicable scope, writable mount and kernel acceptance. Root inside a user namespace may lack the relevant host capability; a read-only procfs mount can block even otherwise privileged writes. A file mode that appears writable is not proof a write would succeed. Never test write permissions by writing to a live kernel parameter. Never add capabilities, remount procfs or use privileged containers to solve a learning restriction.

## 3. Understand selected parameter families

### 3.1 Virtual memory and swappiness

Recall that RAM can contain anonymous application pages and cached filesystem data. Under memory pressure Linux may reclaim clean file-backed cache and, where configured and appropriate, swap-backed pages. Reclaim involves many decisions and depends on memory pressure, storage latency, cgroup policy and kernel implementation. `vm.swappiness` is a cost preference influencing reclaim; it is not a percentage of RAM, swap space, or a command that immediately moves memory.

Modern Linux kernel documentation describes a range of 0–200. At 100, the cost model treats swap I/O and filesystem paging I/O equally. Lower values represent relatively more expensive swap I/O; higher values represent relatively cheaper swap I/O. A value of zero does not universally disable swap: the kernel can still initiate swapping under the documented low free/file-backed-page condition. A machine with no active swap cannot swap out to a nonexistent swap device just because its swappiness is high. Older kernels and backports may expose different ranges or details; check the documentation for the running kernel.

**Worked example (I):** If an abstract cost model uses relative weights x and 2x with a total of 200, the faster swap-side weight is `2 × 200 / 3 = 133.33`. The kernel documentation uses this kind of reasoning for cases where swap I/O is relatively cheap. This is an illustration of a documented heuristic, not a calculation of an optimum value, not a measured workload, and not an instruction to use 133. The actual decision depends on system measurements and workload behavior. A setting of 60 does not imply that a 16 GiB system uses 9.6 GiB of swap. No such multiplication has the stated meaning.

Read known values and context (R, normal user):

```bash
sysctl vm.swappiness
cat /proc/sys/vm/swappiness
free -h
```

The first two reads show the same control through two interfaces if the value is stable; the third is an overview of memory and swap visible to the environment, not a diagnosis of reclaim. `free` may show a host-oriented view in a container; compare the cgroup evidence from lesson 36. Do not change swap activation or allocate memory to provoke reclaim. Practical swap setup belongs to the later storage lesson.

### 3.2 Writeback and dirty memory

Dirty pages are modified data held in memory that needs writeback. The kernel has thresholds and timing settings influencing when writeback occurs. The following are conceptual references, not tuning prescriptions.

| Key | Unit / interpretation |
|---|---|
| `vm.dirty_background_ratio` | Percentage of relevant available memory at which background writeback starts |
| `vm.dirty_ratio` | Percentage at which a writing process itself begins writeback under the policy |
| `vm.dirty_background_bytes` | Byte-based counterpart to background ratio |
| `vm.dirty_bytes` | Byte-based counterpart to writer ratio |
| `vm.dirty_expire_centisecs` | Age in hundredths of a second before dirty data becomes eligible for writeout |
| `vm.dirty_writeback_centisecs` | Periodic flusher wake interval in hundredths of a second; zero disables periodic writeback, not all writeback |

For each byte/ratio pair only one form is active; setting one can clear the other. The denominator in a ratio is not simply installed RAM; it is the relevant free/reclaimable memory quantity used by the kernel. Do not infer exact dirty bytes from a host RAM label. Limits, per-device behavior and writeback dynamics complicate actual thresholds.

**Worked example (I):** Suppose the relevant available-memory base is explicitly given as 6 GiB. A hypothetical 10% background threshold corresponds to `6 × 1024 × 0.10 = 614.4 MiB`; a hypothetical 20% writer threshold corresponds to `1228.8 MiB`. These are idealized arithmetic values before implementation granularity, not actual thresholds for a particular machine. If a timing parameter reports 500 centiseconds, divide by 100: 5 seconds. That is not a guarantee every write becomes durable within five seconds. Application durability still requires the appropriate synchronization and storage semantics learned in lesson 18.

### 3.3 Memory commitment policy

Virtual address reservations and physical memory use differ. `vm.overcommit_memory` controls how the kernel assesses memory commitments. Documented modes are:

- 0: heuristic policy rejecting obvious overcommit requests.
- 1: permissive commitment policy, without promising physical memory will be available on use.
- 2: stricter commitment accounting, using a configured limit and reserves.

In mode 2 the approximate commitment limit is swap plus a configured share of physical RAM (excluding reserved huge-page memory where applicable), or an explicit amount selected through the alternate `vm.overcommit_kbytes` control. These settings are not a cgroup memory cap and not current physical usage. Mode 2 does not eliminate all out-of-memory events or allocation errors.

**Worked example (I):** In a simplified machine with 16 GiB RAM, no reserved huge pages, 4 GiB swap, ratio 50 and ratio mode active, `16 × 0.5 + 4 = 12 GiB` approximate CommitLimit. A reported Committed_AS of 9 GiB would leave an arithmetic difference of 3 GiB, not a guaranteed 3 GiB successful allocation. Real reserves, allocation type, cgroups and process limits matter. In other overcommit modes, the ratio is not the same enforcement rule. Read documented fields of `/proc/meminfo` if authorized; they are accounting evidence, not promises.

### 3.4 File handles and process limits

`fs.nr_open` constrains the maximum value of the per-process open-file limit; the actual process still has a soft/hard `RLIMIT_NOFILE` pair. `fs.file-max` concerns the kernel's system-level file-handle allocation limit. `fs.file-nr` reports three fields related to allocated file handles, unused allocated handles (normally zero on modern Linux) and the maximum. Do not identify file objects with the sum of all descriptor numbers: duplicated or inherited descriptors can refer to the same open file description. A descriptor is a number in a process; an open file description is a kernel object describing an open instance.

**Worked example (I):** A service with a soft descriptor limit of 1024 uses 180 descriptors before a batch; reserve 100 for unexpected work. A hypothetical per-input estimate of 4 descriptors gives `(1024 - 180 - 100) / 4 = 186` theoretical simultaneous inputs. This is not proof 186 will work: other processes, global file objects, transient descriptor use, application concurrency and memory limits may reduce capacity. Raising `fs.nr_open` alone does not increase that service's soft limit. An `EMFILE` error suggests a per-process descriptor limit; `ENFILE` suggests the system file table, subject to the operation and application error translation. Inspect the actual failing process and error first; never raise both limits blindly.

### 3.5 Network and security parameters

A network parameter can affect connectivity, exposure and interoperability. `net.ipv4.ip_forward` indicates whether IPv4 packets can be forwarded between interfaces in its applicable scope. It is not a firewall, and changing it can also reset related IPv4 configuration defaults as documented by the kernel. A legitimate router and an application server can have different requirements; no value is inherently optimal for all hosts. `net.core.somaxconn` bounds the backlog argument used by listening sockets; it is not the number of active clients and is only one part of connection handling. Detailed TCP behavior is deferred to networking and backend engineering.

Kernel security-related settings may restrict access to debugging information or protect certain filesystem operations. Examples include `kernel.dmesg_restrict` and `fs.protected_hardlinks`; their exact rules depend on kernel documentation and policy. Observe only if authorized. Never disable a security control to make an error disappear. A sysctl cannot replace filesystem permissions, least privilege, SELinux/AppArmor or application authorization. Treat security-related parameters as policy-owned controls, not performance knobs.

### 3.6 Parameter types and units

A scalar may be boolean, a count, bytes, pages, a time interval, a policy enumeration or a percentage with a particular denominator. Some parameters use multi-value lists or strings. Names alone do not define units. For example `0` can mean disabled, a policy mode, an inactive counterpart or a special value; it does not mean the same thing across keys. `vm.swappiness=0` and `vm.overcommit_memory=0` describe completely different policies. Check version-specific documentation before comparing values. Use binary conversions where documentation refers to KiB/MiB/GiB: 1 MiB = 1,048,576 bytes; 1 GiB = 1,073,741,824 bytes. Preserve the original raw value as well as converted units in evidence.

## 4. Command reference and safe observation

The reference below is for common Linux procps-ng `sysctl`, not BSD sysctl or every BusyBox build. Check local `man 8 sysctl`, `man 5 sysctl.conf`, `man 5 sysctl.d`, and `sysctl --help` if supported. If help differs, use the installed implementation's documentation. A command called `sysctl` is not proof it is procps-ng.

| Command form | Meaning | Safety in this lesson |
|---|---|---|
| `command -v sysctl` | Locate utility in current shell | R |
| `sysctl --version` | Identify procps version, where supported | R |
| `sysctl kernel.ostype` | Read one named value with label | R |
| `sysctl -n kernel.ostype` | Read only the value | R |
| `sysctl kernel.ostype vm.swappiness` | Read multiple specific keys | R, only approved keys |
| `cat /proc/sys/kernel/ostype` | Independent read via procfs | R |
| `sysctl -a` | Broad enumeration (implementation skips certain controls) | Not used; excessive output/disclosure, avoid general sweeps |
| `sysctl -w KEY=VALUE` or assignment operand `KEY=VALUE` | Apply runtime write; placeholders only | H, forbidden in this lesson |
| `sysctl -p FILE` | Read configuration and **apply** assignments; default file commonly `/etc/sysctl.conf` | H, not a parser/dry run, forbidden |
| `sysctl --system` | Load and **apply** system configuration | H, not inventory, forbidden |
| `sysctl -e` | Ignore unknown-key errors (procps) | Avoid in diagnostic work; hides evidence |

R = authorized read-only observation; F = ordinary private fixture modification; V = approved guest account/service/configuration operation; H = high-impact operation. This lesson permits R and F only. All command forms containing uppercase placeholders are explanatory, not commands to paste. Some options are compatible only with certain modes; do not use flags copied from unrelated implementations.

### 4.1 Interpreting command output and errors

Illustrative output (I):

```text
$ sysctl kernel.ostype
kernel.ostype = Linux
$ sysctl -n kernel.ostype
Linux
```

The label is useful in human-readable output. The value-only option helps a script compare exact scalar values. Command substitution strips trailing newlines; that is appropriate for the selected scalar parameters, not arbitrary binary or multiline data. Capture the exit status immediately: `status=$?` after the command, before running something else. A successful status usually indicates the requested read succeeded, not that the parameter is desirable. An error may report missing file, access denial or invalid syntax. Do not parse an empty result as zero. Do not assume the same numeric error code in every version; distinguish successful zero from nonzero and record the actual diagnostic.

The following is a bounded, deliberately absent-key negative test (R). It contains no assignment and makes no kernel modification. If a surprising implementation happens to expose the synthetic key, stop and do not claim a negative test.

```bash
sysctl -n kernel.linux_curriculum_nonexistent_48
status=$?
printf 'read status=%s\n' "$status"
```

Expected (I): diagnostic for unknown key and nonzero status. No need to fix it; it is a planned failure. If your interactive shell uses `errexit`, use an `if` condition instead to capture the expected failure. Do not suppress errors with `-e` or pipe to another command in a way that loses the first exit status.

### 4.2 Verify the observation context

```bash
id -u
uname -r
command -v sysctl
sysctl --version
findmnt --target /proc/sys -o TARGET,FSTYPE,OPTIONS
```

Review the actual output locally. Require a non-root account in an authorized Linux environment. `findmnt` should identify the mount containing the path, which might be `/proc` or a separate `/proc/sys` mount. A read-only mount (`ro`) limits writes; `rw` is not permission to write. The mount may be restricted or masked in containers. If the procfs path is unavailable, do not mount it yourself. A supported VM or paper exercise is the alternative. The kernel release identifies the running kernel; distribution release alone does not. Record utility version, environment kind and time; redact kernel details when security policy requires. The commands do not reveal the complete host topology or guarantee every read is authorized.

## 5. Runtime versus persistent configuration

### 5.1 Three different states

| State | Example | What it establishes |
|---|---|---|
| Running value | A read of `/proc/sys/vm/swappiness` | Current visible kernel state at observation time |
| Desired configuration | Text in a `.conf` file | Intended value if selected and successfully applied |
| Effective behavior | Measured service/workload outcomes | Whether the desired engineering result occurs |

A runtime write can take effect immediately without changing the intended persistent configuration. The next boot normally starts with kernel defaults and applies configured policies; it need not preserve a manual runtime override. A persistent file does not magically change the running kernel: a loader must process it. Later boot services, dynamic modules, interfaces, runtime managers or authorized automation can alter settings again. Rebooting is not a universal rollback procedure. A boot loader setting may differ from a runtime setting and may require a different change process. This lesson never reboots or applies configuration.

```text
Boot/default state --> early loader --> runtime policy --> later owner/manager
                           ^                                     |
                           |                                     v
                     desired files                         observed value

A new file changes intended policy only.
A runtime assignment changes current policy only unless separately persisted.
A useful engineering outcome needs its own measurement.
```

### 5.2 Configuration locations and selection rules

On a typical systemd-based Linux distribution, `systemd-sysctl.service` applies `sysctl.d` configuration early in boot. The systemd configuration file directories, in descending priority for identical filenames, are `/etc/sysctl.d/`, `/run/sysctl.d/`, `/usr/local/lib/sysctl.d/`, `/usr/lib/sysctl.d/`. `/etc` is administrator policy, `/run` transient policy, and the `/usr` locations commonly hold vendor or locally installed defaults. Distribution aliases such as `/lib` may exist. Do not edit vendor-owned configuration; a package update can replace it. The file name needs the `.conf` suffix.

Two different ordering mechanisms matter:

1. Resolve duplicate **basenames**: if the same filename occurs in multiple configuration directories, select the file from the higher-priority directory. The lower-priority file is ignored entirely, not merged by line.
2. Sort selected filenames lexicographically across directories. Later assignments to the same simple exact key override earlier ones when the loader applies them successfully. The numeric prefixes are convenient strings, not arithmetic priorities. In particular, `100-example.conf` sorts before `90-example.conf`; use consistently padded names and consult local conventions.

Procps `sysctl --system` documents similar basename and filename selection, also including `/lib/sysctl.d/`, and reads `/etc/sysctl.conf` last. The systemd loader does not directly read `/etc/sysctl.conf`; distribution-provided links or integration may cause the same content to be read indirectly. Therefore always identify the real loader and symlinks on the target distribution rather than assuming one universal precedence chain. Running both loaders may produce different results. An administrator may have intentionally masked a vendor file with a same-name link to `/dev/null`; understand that such a mask prevents the whole file from loading. Do not create one here.

Systemd's syntax also supports globs, explicit key exclusions and a leading minus sign to ignore certain assignment failures. Exact-key assignments have special precedence over glob matches. Some unavailable or inaccessible keys are logged without causing the service to fail; modules and interfaces can appear after boot. The simple paper model below covers only explicit scalar assignments. It is not a complete parser and cannot prove a real boot-time loader will apply a particular value. Never hide errors with a leading minus simply to obtain a clean exit status.

### 5.3 Configuration format and risks

A configuration file uses ordinary text lines of the form `key = value`. Empty lines and full-line `#` or `;` comments are ignored in the documented implementations. Values can contain spaces where the kernel expects lists or strings; these files are not shell scripts. Do not source them with Bash or execute them. Do not assume arbitrary shell quoting or variable expansion works. The exact grammar (especially comments, globs, separators, and error policy) depends on the loader. Keep a proposed file in a private workspace, not a loader search directory.

A safe mock candidate (I, comments only):

```ini
# example only — not a system policy file
# key: vm.swappiness
# current: record the actual authorized observation separately
# proposed: NOT SELECTED; requires workload evidence and owner approval
# rationale: distinguish reclaim policy from memory exhaustion
# scope: verify kernel/version and namespace visibility
# rollback: preserve original policy and verify workload recovery
```

Every line is a comment, so this file contains no assignments. It is a planning artifact, not a valid change request yet. Even a legitimate file syntax check would not guarantee runtime compatibility, authority or performance. In particular `sysctl -p` and `sysctl --system` are not harmless validation modes. Do not use them even against a mock file: build good habits and avoid treating a later edited file as safe to load.

### 5.4 Worked configuration precedence case (S)

Assume all paths below refer to fictional ordinary files, not your system; all numbers are invented solely to illustrate ordering. A fictional key `lesson.policy` has no kernel counterpart. On paper the files contain:

| Location | Assignment |
|---|---|
| `/usr/lib/sysctl.d/20-base.conf` | `lesson.policy = 10` and `lesson.other = 1` |
| `/etc/sysctl.d/20-base.conf` | `lesson.policy = 25` |
| `/run/sysctl.d/60-session.conf` | `lesson.policy = 40` |
| `/etc/sysctl.d/90-local.conf` | `lesson.policy = 55` |
| `/etc/sysctl.conf` | `lesson.policy = 70` |

First eliminate vendor `20-base.conf` because the administrator file has the same basename. Notice that `lesson.other` is lost from the selected files; it was not automatically inherited from the vendor file. Next sort the three remaining names: 20, 60, 90. The systemd-style simple assignment model ends at 55. The procps `--system` model ends at 70 if its final file is present and processed. Neither model establishes a real kernel value. A different file with a higher sort order, an unavailable key, a later runtime change, or a different loader can change the result. This distinction is more important than memorizing the numerical prefixes.

## 6. Guided practical — read-only baseline and independent verification

### 6.1 Admission and bounded setup

Use an admitted non-root Linux shell on an authorized native machine, disposable guest, WSL Linux home or permitted container. Prefer a disposable guest if the stage safety policy requires it. No host-mounted Windows directory, network share or shared dataset. Confirm the physical home path and mount identity; do not proceed if uncertain. Required tools: Bash, procps sysctl, GNU coreutils, util-linux findmnt. Use installed tools only; if missing, use the alternate paper evidence below rather than install packages on your main system. No internet access or elevated privilege is needed for the exercises. Budget: one private directory, a few tiny text files, fewer than ten scalar keys, no workload generation; stop on unexpected output or error.

Open a dedicated Bash shell. All shell blocks in this section use the same shell and fresh fixture. Confirm `pwd -P` is the approved home before running the second block. The first block is observational (R).

```bash
id -u
cd -- "$HOME" || exit 1
pwd -P
findmnt --target . -o TARGET,FSTYPE,OPTIONS
```

The following F-class commands create an ordinary directory and file. `umask 077` restricts new private files in this dedicated shell. `mktemp -d` avoids colliding with existing paths. Stop if any command fails. No system file is created or replaced.

```bash
test "$(id -u)" -ne 0 || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME/sysctl-lesson48.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Created a private lesson fixture. Inspect locally.\n'
```

### 6.2 First prediction and observation

Predict `kernel.ostype` as Linux, but do not predict other numeric values from a tutorial. Read these fixed, documented keys one at a time. R class. If one optional key is missing, record its status and move to the corresponding paper task. If access is denied by policy, do not attempt bypass. For volatile observations, compare times and repeat once only if authorized.

```bash
sysctl kernel.ostype
cat /proc/sys/kernel/ostype
sysctl vm.swappiness
cat /proc/sys/vm/swappiness
sysctl fs.nr_open
cat /proc/sys/fs/nr_open
```

Interpret the exact returned values and capture statuses after each relevant command. In a container, do not assume the reported values describe your physical host or the workload's effective resource limits. Record environment and observation scope. The independent reads use the same kernel interface but different user-space command paths; they corroborate representation, not independent measurements of kernel behavior.

### 6.3 Guarded inspection script

The script below performs only R-class reads; writing the script to your private directory is F-class. Save the exact text as `inspect-sysctl.sh` in the fresh fixture using your editor. It rejects arguments, refuses root, uses a small fixed allowlist of simple keys and exact procfs paths, and reports unavailable or inconsistent observations without treating them as zero. It does not accept user-provided key names, arbitrary paths, configuration assignments or shell expansion from parameter contents. Only documented bounded scalar interfaces are read. A mismatch can arise from a concurrent authorized update; it is evidence of differing observations, not a reason to write anything.

```bash
#!/bin/bash
set -u
export PATH=/usr/bin:/bin:/usr/sbin:/sbin
export LC_ALL=C
if (( $# != 0 )); then
    printf 'STOP: no arguments accepted\n' >&2
    exit 1
fi
if (( EUID == 0 )); then
    printf 'STOP: use an authorized non-root lab account\n' >&2
    exit 1
fi
for tool in sysctl cat; do
    if ! command -v "$tool" >/dev/null 2>&1; then
        printf 'STOP: required tool unavailable: %s\n' "$tool" >&2
        exit 1
    fi
done
keys=(kernel.ostype vm.swappiness vm.overcommit_memory fs.nr_open fs.file-max)
paths=(/proc/sys/kernel/ostype /proc/sys/vm/swappiness
       /proc/sys/vm/overcommit_memory /proc/sys/fs/nr_open
       /proc/sys/fs/file-max)
issues=0
for i in "${!keys[@]}"; do
    key=${keys[i]}
    path=${paths[i]}
    if [[ ! -r $path ]]; then
        printf '%s\tUNAVAILABLE\n' "$key"
        issues=$((issues + 1))
        continue
    fi
    if ! a=$(sysctl -n "$key"); then
        printf '%s\tSYSCTL_READ_FAILED\n' "$key"
        issues=$((issues + 1))
        continue
    fi
    if ! b=$(cat -- "$path"); then
        printf '%s\tPROC_READ_FAILED\n' "$key"
        issues=$((issues + 1))
        continue
    fi
    if [[ $key == kernel.ostype ]]; then
        if [[ $a != Linux || $b != Linux ]]; then
            printf '%s\tUNEXPECTED_VALUE\n' "$key"
            issues=$((issues + 1))
            continue
        fi
    elif [[ ! $a =~ ^[0-9]+$ || ! $b =~ ^[0-9]+$ ]]; then
        printf '%s\tUNEXPECTED_VALUE\n' "$key"
        issues=$((issues + 1))
        continue
    fi
    if [[ $a != "$b" ]]; then
        printf '%s\tMISMATCH\n' "$key"
        issues=$((issues + 1))
    else
        printf '%s\tMATCH\t%s\n' "$key" "$a"
    fi
done
printf 'issues=%d\n' "$issues"
if (( issues != 0 )); then
    exit 2
fi
exit 0
```

Run in the private fixture (R execution of the script; syntax check does not run it). The `if` idiom avoids stopping an `errexit` shell on expected nonzero results. Do not run an unreviewed script or run it with sudo.

```bash
bash -n inspect-sysctl.sh || exit 1
if bash inspect-sysctl.sh; then
    printf 'inspection status=0\n'
else
    status=$?
    printf 'inspection status=%s\n' "$status"
fi
```

Illustrative output (I; numeric values will vary):

```text
kernel.ostype           MATCH   Linux
vm.swappiness           MATCH   60
vm.overcommit_memory    MATCH   0
fs.nr_open              MATCH   1048576
fs.file-max             MATCH   500000
issues=0
inspection status=0
```

Status 0 means all five approved pairs agreed and matched the simple format checks. Status 1 means setup/authorization/argument guard rejected the run. Status 2 means at least one observation was incomplete or unexpected. This script is deliberately not a general sysctl auditing product, does not parse actual configuration, and cannot verify scope beyond the visible interfaces. It does not validate that every number is within a kernel-specific permitted range or that a setting is good for the system. The fixed PATH targets common Linux distributions; if the approved utility is outside those paths, stop and review the environment instead of weakening the script or copying an unknown tool. Command reads may still be denied by policy; the script reports this rather than changing permissions.

### 6.4 Independent oracle and negative test

Compare the exact `vm.swappiness` and `fs.nr_open` rows with fresh direct reads of their known paths. Record both timestamps (a change between reads can explain a discrepancy). Compare the descriptor ceiling with your actual soft/hard limits (do not modify either).

```bash
cat /proc/sys/vm/swappiness
cat /proc/sys/fs/nr_open
ulimit -Sn
ulimit -Hn
```

The values may be different because they represent different levels. If a process inherited a limit above a subsequently lowered kernel ceiling, the relationship is not an assurance about existing descriptors; do not attempt a limit change to investigate. Use an authorized service's actual identity and limits in a later module rather than substituting your shell values.

Test the argument guard using an inert literal argument. Expect status 1 and no key reads. Then run normally again and record the outcome. Do not run as root to test the root guard; inspect the code for that branch. Recovery here means correcting input to the observational script, not restoring kernel state.

```bash
if bash inspect-sysctl.sh unexpected; then
    printf 'STOP: unexpected success\n' >&2
else
    status=$?
    printf 'negative-test status=%s\n' "$status"
fi
if bash inspect-sysctl.sh; then
    printf 'retry status=0\n'
else
    status=$?
    printf 'retry status=%s\n' "$status"
fi
```

If the guard did not behave as predicted, stop and inspect the script. If the normal run reports missing keys, record a partial result, not an overall pass. No need to manufacture missing parameters or a race by changing the environment. The next exercise operates on mock files even if live reads are incomplete.

## 7. Guided practical — configuration reasoning without applying settings

### 7.1 Construct a safe miniature configuration tree

Continue in the private fixture from section 6, after confirming `pwd -P` and `$LAB` refer to the same newly created directory. The following F-class commands create only ordinary files. Their names deliberately differ from real system paths; their fictional keys are not kernel controls. Do not copy them to `/etc`, `/run` or `/usr`, and never pass them to a real sysctl loader. Stop if any name already exists or any command fails.

```bash
mkdir mock-vendor mock-local mock-run || exit 1
printf 'lesson.policy = 10\nlesson.other = 1\n' > mock-vendor/20-base.conf || exit 1
printf 'lesson.policy = 25\n' > mock-local/20-base.conf || exit 1
printf 'lesson.policy = 40\n' > mock-run/60-session.conf || exit 1
printf 'lesson.policy = 55\n' > mock-local/90-local.conf || exit 1
printf 'lesson.policy = 70\n' > mock-legacy.conf || exit 1
printf '# example only\n# key: vm.swappiness\n# proposed: not selected\n# rollback: record baseline and recover under owner policy\n' > candidate.conf || exit 1
```

The text is synthetic. No `.conf` suffix alone has special kernel meaning. In this fixture the directories are never searched by real boot loaders. Use the worked example in section 5 to predict selection, then inspect the exact files using normal text tools (R).

```bash
cat mock-vendor/20-base.conf mock-local/20-base.conf
printf '%s\n' 90-local.conf 20-base.conf 60-session.conf | LC_ALL=C sort
cat mock-local/20-base.conf mock-run/60-session.conf mock-local/90-local.conf
cat mock-legacy.conf
cat candidate.conf
```

The sorted names should appear as 20, 60, 90; the selected assignment sequence should be 25, 40, 55. The final mock legacy file is 70. Observe that the vendor-only second key no longer appears in the selected set. The use of `cat` here is just a teaching demonstration of already chosen files, not automatic loader emulation. No output should be passed to a kernel interface. This activity rehearses the two-step ordering logic and the procps/systemd distinction without needing any real administrative configuration.

### 7.2 Create an annotated change proposal

Write a short note in `candidate.conf` using comments only, or a separate paper record. Preserve the original mock file if you want to compare changes later. Include the actual observed swappiness (if permitted to record it), its unit/semantics, current kernel version, and a specific question you would need to answer before proposing a value. For instance: does the workload actually experience memory pressure and costly swap I/O, or is it failing because of `memory.max`? List the evidence required, the system owner, and why no proposed number is justified by a scalar reading alone. This exercise is intentionally not a recommendation to tune swappiness.

**Paper configuration review checklist:**

| Check | Question |
|---|---|
| Target | Which exact key, subsystem, kernel version and namespace? |
| Baseline | What are the running value, selected configuration and workload behavior? |
| Justification | What observed problem and falsifiable hypothesis motivate the change? |
| Compatibility | Which loader and release documentation establish syntax and meaning? |
| Scope | Who else shares the resource and who owns the policy? |
| Safety | What side effects, missing features or sensitive dependencies matter? |
| Verification | What exact readback and functional test would independently confirm the outcome? |
| Recovery | What prior config, runtime baseline and recovery access would be required? |

The actual outcome today is a complete paper proposal with a **no-apply** decision. If no live observations are available, substitute clearly labeled synthetic baseline data rather than invent a real value.

### 7.3 Cleanup and independent verification

Save only your redacted evidence and paper analysis to a separately approved notes location before cleanup. Confirm the known fixture path, owner and contents. Check that no valuable notes or unrelated files are present. The following F-class cleanup removes only the exact regular files created by sections 6–7, then uses `rmdir`, which refuses nonempty directories. Do not use recursive deletion, a glob, or elevated privileges. If you skipped a creation step, stop and reconcile the inventory rather than blindly running cleanup. Do not run if `$LAB` is missing, points to the wrong location or the current physical directory is not your confirmed fixture.

```bash
test -n "${LAB:-}" || exit 1
test "$(pwd -P)" = "$LAB" || exit 1
ls -la -- . mock-vendor mock-local mock-run
```

After visual inspection, remove only the known generated files:

```bash
rm -- inspect-sysctl.sh mock-vendor/20-base.conf mock-local/20-base.conf \
    mock-run/60-session.conf mock-local/90-local.conf mock-legacy.conf candidate.conf || exit 1
rmdir -- mock-vendor mock-local mock-run || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
if [[ ! -e $LAB ]]; then
    printf 'Fixture removed\n'
else
    printf 'STOP: fixture remains\n' >&2
fi
```

The cleanup cannot reverse kernel changes because no kernel changes were allowed in the first place. Re-read the chosen scalar if permitted, and compare with your baseline. An external actor may legitimately change it between observations; a difference should be recorded and escalated, not reversed. Close the dedicated shell to discard its temporary `umask` and variables. If `rmdir` fails, inspect only your own fixture and preserve any notes; do not force deletion. No system services need restarting and no system configuration needs restoration.

## 8. Operational change control, rollback and recovery awareness

### 8.1 Why a successful write is not a successful change

Suppose a team proposes tuning the kernel to reduce a service's latency. Even if a privileged write returns success, the setting may be normalized, constrained by another layer, replaced by a manager, or ineffective for that workload. Worse, the average latency could improve while p99 latency, memory pressure, security or availability worsens. Administrative success, configuration success, and engineering success are separate acceptance tests.

A safe production change has at least three independent evidence streams: the selected policy source, the observed runtime state, and the measured workload outcome. The change must also preserve critical security and availability invariants. A documented value that appears in a tutorial is not evidence that it is appropriate for your machine. A setting is not justified merely because it was used by a large technology company with a very different workload.

### 8.2 Change workflow (S; planning only)

```text
Observe and identify problem
         |
         v
Establish baseline, exact key, scope, documentation
         |
         v
Compare alternatives: application / rlimit / cgroup / sysctl
         |
         v
Review permissions, dependencies, side effects, recovery
         |
         v
Owner approves controlled test? -- no --> defer and escalate
         |
        yes (future separately authorized work, not this lesson)
         v
One reviewed change, observe readback + workload + guardrails
         |
         v
Criteria met? -- no --> stop, recover, verify recovery
         |
        yes --> review persistence, documentation and ownership
```

For this lesson stop at the review gate. In a later authorized operational exercise, the responsible administrator would need an isolated target, approved change window, verified console access, known-good configuration backup, recoverable snapshot where appropriate, independent data backup where required, and a bounded test with agreed acceptance and abort conditions. The baseline should include relevant dependency keys, not just the intended setting. Some sysctl operations have side effects on other parameters or kernel state. Verify that the environment is isolated and that all affected parties authorize the action. A snapshot of a VM is not an independent backup of external data.

Do not create a real tuning file, alter privileges, reboot or execute a loader for this paper plan. If a future exercise explicitly permits change, use release-specific owner-approved instructions and never generalize a paper value into an executable configuration. Avoid arbitrary `sudo`, `echo` redirection into procfs, bulk application and automated tuning scripts. A narrower app-level or service-level control is often more appropriate than a kernel-wide policy, but must also be authorized and verified.

### 8.3 Rollback is more than restoring a number

Imagine a hypothetical setting changed from A to B. Reading B proves only a new value is visible. Returning to A does not necessarily undo network disruptions, lost connections, killed processes, discarded caches or other state transitions. A configuration file rollback likewise does not necessarily restore live runtime state. A rollback plan must cover both policy and runtime behavior, dependencies, persistent loader selection and recovery of affected services/data. Restoring a known-good baseline should be an owner-authorized procedure, not a learner improvisation. Reboot may reapply a bad persistent setting and can lose ongoing work, so it is not the first response to uncertainty.

**Stop conditions:** unknown target or scope; unknown current owner; unavailable documentation; contradictory measurements; security control involved; no verified recovery access; missing or untested backup; possible impact on unrelated workloads; unexpected error; uncontrolled cost. In such cases preserve the minimum redacted evidence and escalate to the system owner. Never attempt an unauthorized corrective write. For actual backup verification and recovery procedures revisit the later [backup and restore lesson](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md).

### 8.4 Example change-review record (S)

A fictional dataset worker experiences intermittent delays. A colleague proposes changing the swap-reclaim preference. The proposal has no current evidence of swap activity, pressure or process allocation failures. Record the hypothesis: “Reclaim-related I/O contributes to the measured delays.” Collect existing bounded observations such as job duration, resource-limit errors, cgroup memory accounting, swap availability, relevant workload metrics and the existing value. Compare an application-level reduction in concurrency as a possible alternative. Define success as an improvement in the same controlled workload while preserving correctness and resource budget; a numerical threshold must be agreed with the owner and derived from a baseline. Define abort conditions before any test. Decision: no change without evidence and approval. This is an acceptable engineering outcome, not failure to use the command.

## 9. Troubleshooting and compatibility

### 9.1 Evidence-first diagnostic matrix

| Symptom | Plausible causes | Safe next step |
|---|---|---|
| `sysctl: command not found` | Utility absent or PATH differs | Check command resolution and distro inventory; use documented direct read if available |
| Unknown key / no such file | Unsupported kernel, missing feature/module, masked procfs, spelling | Check release and known path; consult installed manuals; do not load modules |
| Permission denied on a read | DAC/MAC, mount restrictions, runtime policy | Confirm authority and scope; stop or obtain authorized evidence, not root |
| Read-only filesystem reported by an existing operation | Procfs mount protected | Record mount flags, do not remount or repeat writes |
| Same key shows different values on two machines | Different scope, defaults, config, release, automation | Record environments and timestamps, compare meanings first |
| Two successive reads differ | Concurrent update, different view or dynamic state | Repeat once with identical context; report discrepancy |
| File exists but expected value absent | Wrong loader, ordering conflict, unsupported key or later override | Examine owner-approved narrow evidence and selected filenames |
| Boot service reports success but setting missing | Some unavailable keys may not fail loader; late module/interface | Inspect authorized narrow logs and runtime state; do not reload |
| More open-file capacity expected but EMFILE remains | Actual service soft limit or descriptor leak | Inspect failing service's rlimit and application behavior, not only sysctl |
| OOM event despite apparently large host RAM | Cgroup memory cap, allocation behavior, pressure | Inspect workload memory limits/events and application demand |
| After networking change, connections fail | Routing, related settings, firewall or scope | Escalate; preserve existing evidence, no experimental forwarding changes |

The messages in the table are representative (I/S), not proof that those errors occurred on your machine. Use one hypothesis at a time, and preserve negative evidence. A missing log is not proof of no failure. In an authorized systemd guest, a read-only `systemctl status systemd-sysctl.service --no-pager` and a bounded `journalctl -u systemd-sysctl.service -b -n 20 --no-pager` can provide context, if logs are available and safe to inspect. These commands do not apply settings. The loader's successful status alone does not demonstrate every intended parameter was present or remained effective. Avoid broad logs and redact hostnames, user information, internal interfaces and any confidential configuration. If manager or journal access is unavailable, record pending evidence.

### 9.2 Simulated incident A — descriptor-limit confusion

Given (S): a service logs EMFILE, its verified soft limit is 256, its hard limit is 4096, and `fs.nr_open` is 1048576. It reports around 250 open descriptors before a new batch. A teammate recommends increasing the kernel ceiling. Reasoning: the observed soft limit and current use suggest a near per-process limit; the much larger kernel ceiling is not the first constraint. Check actual descriptor usage and possible leaks, confirm that the failing operation really returns EMFILE, and review the approved service launch policy. Lower concurrency or fix a leak may be appropriate before changing limits. A service restart or limit alteration is outside this lesson. The incident response deliverable is a reasoned diagnosis and proposed evidence, not a command that changes the system.

### 9.3 Simulated incident B — memory ceiling confusion

Given (S): a container has visible `memory.max` of 512 MiB, `memory.current` snapshot of 490 MiB, and an increase of 1 in `memory.events` `oom_kill` over the incident interval. Host RAM is 16 GiB and `vm.swappiness` reads 60. The naive conclusion is that swappiness limits container memory to 60% of RAM. Correct reasoning: swappiness is a reclaim preference; the cgroup ceiling governs workload memory. The arithmetic difference between charge and visible local ceiling is 22 MiB, not guaranteed available capacity. The counter delta supports an OOM kill in the observed group context, but check hierarchy, time and failing process. Review batch size, memory peak, application behavior and policy ownership. Do not induce OOM or change swap to reproduce this scenario.

### 9.4 Simulated incident C — configuration drift

Given (S): the selected mock files from section 5 predict 55 under the simple systemd model, while an incident report claims current policy 70. The existence of `/etc/sysctl.conf` alone is insufficient proof of cause. Possible explanations include use of procps loader, a distribution-provided link to the legacy file, later automation, different observation namespace or different boot. Collect loader identity, selected exact file and timestamp evidence from the responsible administrator. Do not run either loader to see what happens. Explain how to distinguish desired configuration from runtime state and propose a future readback/health verification plan. No claim is made about a real fictional `lesson.policy` kernel parameter.

### 9.5 Compatibility matrix

| Environment | What to learn safely | Limitation / fallback |
|---|---|---|
| Supported native Linux | Known scalar reads, local manuals, private fixture | Never change main machine for this exercise |
| Disposable Linux VM | Same observations against separate guest kernel; owner-reviewed loader evidence | No actual tuning required; no host shares or physical disks |
| WSL 2 | Inspect the Linux view where available | Kernel, configuration persistence and integration differ; do not change Windows or WSL settings |
| WSL 1 or non-Linux | Concepts and mock configuration | Linux procfs/kernel behavior not guaranteed; use a suitable Linux guest |
| Restricted container | Approved read-only exposed scalar entries | Shared kernel, masked paths, no systemd bus or different namespace; never request privileged mode |
| Managed cloud or enterprise host | Existing authorized diagnostic evidence only | Policy owned by platform; no cost or extra infrastructure needed |
| BusyBox/minimal distro | Check actual `sysctl` help; direct documented procfs read if available | Flags and loader behavior differ; mark procps script pending |
| No Linux environment | Work through paper examples, mock ordering and sample outputs | Live reading and comparison remain pending, not passed |

Distribution versions, kernel build options, backports, mount policies, privileges and container runtime all matter. Do not assume every documented key exists or that every modern feature appears on older kernels. Package names vary; if required software is absent, use the approved package-management lesson and disposable VM policy before installation in a future authorized session. Never install software merely to make a read-only lesson pass. No paid GPU or cloud VM is necessary.

## 10. Engineering applications and trade-offs

| Domain | Example application of this lesson | Boundary |
|---|---|---|
| Software engineering | Determine whether a worker's descriptor failure is application or OS policy | Fix leaks and test app behavior; do not use blanket host tuning |
| Data engineering | Interpret writeback and memory pressure during bounded batch work | Scheduling, data quality and distributed execution come later |
| Backend/distributed systems | Recognize listener backlog and resource constraints | Detailed sockets, congestion and distributed load testing later |
| DevOps/SRE/platform | Explain desired versus observed runtime policy and configuration ownership | Fleet automation and production change management later |
| ML/MLOps | Diagnose CPU memory pressure during preprocessing or artifact loading | Do not confuse RAM, cgroup memory and accelerator memory |
| Generative AI | Reason about inference server processes, caches and workload limits | Model serving architecture and GPU scheduling are downstream |
| Agentic AI | Restrict automated diagnostics to allowlisted read-only observations | An agent must not apply arbitrary kernel changes or execute suggested commands blindly |
| AI infrastructure | Compare local process, workload and node-level controls | No production kernel optimization without workload evidence |
| Cloud computing | Distinguish VM kernel ownership from managed platform policy | Respect tenant isolation and provider restrictions |
| Solution architecture | Document compatibility, resource constraints and rollback ownership | No universal recommended tuning values or unsupported performance guarantees |

**Trade-off reasoning:** Larger resource ceilings may permit legitimate concurrency but increase potential resource consumption and failure blast radius. A reclaim preference suitable for one storage medium may be unsuitable for another. More aggressive background writeback may smooth some latency patterns while affecting I/O contention and throughput. Restrictive security settings may limit diagnostic visibility but protect sensitive information. The correct approach is to preserve policy and select permitted evidence, not weaken controls. Tuning one metric without tracking correctness, latency distribution, resource utilization and cost can shift rather than solve a problem. Use controlled before/after measurements in a later authorized environment; do not perform a benchmark for this lesson.

A useful design principle is **smallest appropriate scope**. If a single job needs fewer workers, adjust the job design rather than global memory policy. If a process has a descriptor leak, fix the leak before raising limits. If an individual workload requires a budget, consider the appropriate cgroup policy in a later authorized exercise instead of global controls. A global setting should be treated as shared infrastructure policy, with a named owner and explicit evidence. The upcoming security lessons build on the same reasoning.

## 11. Independent practice — attempt without complete solutions

These are proposed lesson exercises, not an official numerical assessment threshold. Do not execute real writes. For any independent practical activity, use a fresh fixture and repeat the admission checks. Record predictions before looking at outputs. Do not copy the guided answer and claim independent mastery.

### 11.1 Foundational

1. Draw the path from `sysctl -n kernel.ostype` through user space, procfs and a kernel handler. Explain why a pseudo-file can report a value without ordinary stored bytes.
2. Map `fs.file-max` and `vm.overcommit_memory` to exact simple procfs paths. Explain why this transformation is not safe for arbitrary literal-dot components.
3. Classify these as runtime observation, runtime modification, persistent intent, process limit or group policy: `sysctl vm.swappiness`, a mock `.conf` file, `RLIMIT_NOFILE`, `memory.max`, an assignment operand. Do not run any modification.
4. Explain why 0 has different meanings for swappiness, an inactive byte-based threshold and overcommit mode.
5. Explain two reasons a non-root process in a container might not be able to read a documented key and why root is not the correct default remedy.

### 11.2 Intermediate calculations and reasoning

6. A hypothetical relevant memory base is 10 GiB, and a paper background ratio is 7%. Calculate the idealized threshold in MiB and state why this is not a real measured threshold.
7. Convert a synthetic interval of 275 centiseconds to seconds and explain why it does not establish durability.
8. A paper machine has 24 GiB RAM, no reserved huge pages, 6 GiB swap and a ratio of 40 in strict commitment mode. Calculate the simplified commitment limit and explain two limitations of using it to predict a successful allocation.
9. A process soft descriptor limit is 512, it already holds 100 descriptors, reserve is 72, and a hypothetical task needs 5 descriptors. Calculate the integer upper bound on additional tasks; state why it is not a safe production concurrency setting by itself.
10. In a fictional configuration tree vendor `30-default.conf` defines two keys; local `30-default.conf` defines only one; a runtime `70-test.conf` defines that one again; local `90-final.conf` defines another value. Draw the selection and ordering. Add a legacy file and compare the two loader models. Use fictional keys only.
11. Explain why a `sysctl -p` command is not a syntax checker and why passing a candidate file to it is unsafe even if the current file looks benign.

### 11.3 Independent practical and incident reasoning

12. In an admitted non-root environment, predict and read two different keys from the guided allowlist using labeled and value-only forms. Independently compare known paths, record status and interpret differences. Do not modify the script to accept arbitrary inputs.
13. Reproduce the absent-key or unexpected-argument negative test; show that normal inspection still works afterward. Record actual status; if unavailable, mark the test pending.
14. Use `findmnt` and previous cgroup observations to describe the visibility boundary without claiming to know the full host. Explain what remains unknown.
15. Design a bounded non-applying paper change proposal for a hypothetical high-latency data worker. Include evidence, alternative causes, policy owner, risk, verification, rollback and no-go criteria. Do not propose an arbitrary tuning number.
16. Diagnose a simulated boot configuration that contains a setting but its running value differs. List at least three hypotheses and distinguish evidence of file selection from runtime success.
17. Explain what you would do if a team requests disabling a security-related kernel control to get more diagnostic information. Identify an authorized alternative and escalation decision.
18. Given a fictional service with an ENFILE error and plenty of per-process descriptor capacity, distinguish the system file-object hypothesis from other causes. Identify bounded observations you would request from the owner. Do not generate files to reproduce the failure.

**Hints after attempting:** Use the control-layer table, distinguish percentages from cost weights, carry binary units through calculations, apply duplicate basename selection before filename ordering, and require evidence of an actual runtime state. For every incident, name the owner, scope, unknowns and safe stop condition. Do not obtain full solutions until you have recorded your own attempt.

## 12. Practical evidence and mastery verification

### 12.1 Evidence record template

Copy this template to your approved notes location, not the cleanup fixture. Avoid actual hostnames, sensitive policy details, internal paths or raw identifiers in shared evidence.

```text
Lesson: 48-kernel-parameters-and-sysctl-awareness.md
Scheduled position: 39/70
Environment and version: [redacted, actual]
Authorization and safety class: [R or F; no kernel writes]
Source/manual consulted and version:
Key and documented meaning/unit/scope:
Predicted output and status:
Actual command, timestamp and status:
Independent exact-path read and timestamp:
Interpretation / uncertainty / limitations:
Negative-test result and retry:
Mock config selection and expected loader difference:
Paper change proposal and stop condition:
Cleanup verification:
Evidence class (D/I/S/E/P):
Independent attempt completed? [yes/no]
Reviewer / next remediation:
```

### 12.2 Proposed lesson acceptance gates

| Competency | Required evidence to demonstrate it | If not met |
|---|---|---|
| Kernel interface understanding | Explain runtime values, procfs and handler architecture without notes | Revisit sections 2–3 |
| Scope and safety | Identify three layers and explain why no writes are permitted | Repeat admission and reasoning |
| Command proficiency | Actual non-root scalar reads, status and direct-path comparison | Live gate pending if tools/environment missing |
| Error handling | Actual safe negative test and successful retry | Review command status and guards |
| Configuration reasoning | Independently solve a new mock precedence case | Repeat section 5 with different fictional names |
| Quantitative reasoning | Correct units, assumptions and answers for independent calculations | Revisit worked examples |
| Change control | Complete paper proposal with approval, verification and recovery | Add missing evidence or defer proposal |
| Troubleshooting | Reason through an unseen incident without arbitrary tuning | Revisit diagnostic matrix |
| Data and cleanup safety | No system changes, private fixture cleaned or explicitly retained | Stop, preserve evidence and resolve safely |

Passing means demonstrating every applicable competency with adequate evidence, not accumulating a numeric score. The original module-wide mastery assessment is a later deliverable; these are proposed lesson-level gates. A simulated observation can demonstrate reasoning but not execution proficiency. If there is no permitted Linux environment, complete the theoretical and paper gates, label live evidence P, and arrange an admitted local guest later. Do not purchase resources, weaken security or pretend a command ran. Any unsafe action or false evidence requires remediation before claiming mastery.

### 12.3 Oral explanation checkpoint

Without opening the lesson, explain to a teammate: what sysctl is; how a runtime setting is exposed; why persistent configuration and observed value can disagree; how process limits, cgroups and namespaces interact with it; why swappiness is not a RAM percentage; and how you would stop an unsafe tuning request. Demonstrate a safe observation or clearly state why you cannot. If you can explain the architecture but not the verification steps, repeat the guided practical. If you can run commands but cannot explain their meaning, revisit the mental model. The objective is independent engineering judgment, not command memorization.

## 13. Consolidation and curriculum integration

| Essential concept | Recall prompt |
|---|---|
| `/proc/sys` | A live kernel interface, not a disk-backed configuration directory |
| `sysctl KEY` | Selected read, not permission to modify |
| `sysctl -p` / `--system` | Apply operations, not previews |
| Scope | Exact parameter, kernel version and namespace matter |
| Runtime vs persistent | Current state differs from selected desired policy |
| Precedence | Same-name selection, then filename order; loader-specific legacy file |
| Swappiness | Relative reclaim I/O cost preference, not percentage of memory |
| Resource layers | rlimit, cgroup, namespace and kernel settings serve distinct purposes |
| Verification | Readback plus independent engineering evidence; no false mastery |
| Rollback | Restored value does not necessarily restore prior behavior |

Use the [module command cheat sheet](../command-cheat-sheet.md), [troubleshooting drills](../command-recall-and-troubleshooting-drills.md), and [mastery assessment](../mastery-assessment.md) when available. These are curriculum navigation targets; later scheduled files may not yet exist in your repository. Keep your evidence for integrated assessment. Subsequent storage lessons own actual swap configuration, and Module 05 owns detailed performance measurements and diagnosis. Networking and cloud/platform modules build on this scope awareness rather than repeating kernel tuning theory.

The next subcategory introduces local credential protection and mandatory access controls. Continue to [SSH key file permissions and local secrets hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) only when ready. The next topic does not require any kernel changes. Preserve the original course numbering and do not skip unresolved live evidence simply because the next file has been generated.
