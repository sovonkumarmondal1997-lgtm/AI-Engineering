# 02 — `/proc`, `/sys`, `/dev` and Virtual Filesystems

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC01-Filesystem-Architecture-and-File-Search/`  
**Lesson:** 02 (scheduled file 02/70)  
**Practice environment:** authorized Linux shell, normal user; read-only system inspection and one private synthetic file.

## 1. Purpose and learning outcomes

A Linux filesystem is not merely a collection of documents stored on a disk. Some paths expose processes, kernel state, hardware information or device input/output through familiar filesystem operations. This is why a Linux engineer can investigate system behavior using ordinary commands such as `ls`, `cat` and `stat` without writing a kernel program.

Imagine a model-serving worker that cannot access a GPU, or a training job that reports more memory than it can actually allocate. Before attempting a fix, you need to determine what the operating system exposes, what the application can access, and whether you are observing a host, guest or container. This lesson establishes the mental model needed for that investigation; it does not teach GPU configuration or advanced performance analysis.

By the end, you should be able to:

- Distinguish ordinary persistent files from kernel-generated interfaces, device special files and memory-backed storage.
- Explain the role of the Virtual File System (VFS) and the separate meaning of a virtual or pseudo-filesystem.
- Describe the organization of `/proc`, `/sys` and `/dev` and the purpose of representative entries.
- Explain how a process, kernel object or device is represented through these interfaces.
- Distinguish character and block devices, and interpret major and minor device numbers at a foundational level.
- Explain how devtmpfs and udev cooperate on typical Linux systems without assuming they are present everywhere.
- Perform bounded, non-privileged observations, interpret results and identify limitations.
- Recognize why writing to kernel interfaces or opening arbitrary device nodes can be dangerous.
- Use independent checks to support conclusions and record unresolved observations accurately.

## 2. Prerequisites and learning approach

Reuse Stage 0 storage, operating-system processes, filesystems, hardware devices, memory and virtualization concepts, particularly `06-Storage-Devices-and-Data-Persistence/`, `08-Operating-Systems-and-Process-Management/`, `10-Filesystems-Files-and-Data-Formats/` and `15-Virtualization-Containers-and-Cloud-Compute-Foundations/`. Reuse the earlier command-line module's quoting, `cat`, `ls`, `stat`, shell variables, exit status and path safety skills. Review [Lesson 01 — Linux filesystem hierarchy](01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) for the single rooted tree and the distinction between a directory and its containing mount. Follow the lab-admission rules of `00-Stage-1-Overview/`.

Before continuing, answer these questions in your own words:

1. What is a process, and what is the kernel responsible for?
2. How does an absolute path differ from a relative path?
3. Why can two paths belong to different filesystems even though both begin with `/`?
4. Does a successful `ls` establish that the file's contents are readable?
5. Are you using a native Linux installation, a VM, WSL or a container? How do you know?

If you cannot answer, revisit the relevant prerequisite rather than memorizing the commands below. Study the architecture, predict the observations, run the guided exercise, compare predictions with evidence, then attempt the independent exercises. Use the installed manual where a utility differs from the examples.

## 3. A filesystem as an interface

### 3.1 Ordinary files and kernel-provided objects

An ordinary file can contain bytes such as source code, an image or a model checkpoint. On a persistent filesystem those bytes and metadata can be stored on a storage device. A successful write is not necessarily durable until the relevant storage and application guarantees are satisfied (covered in Lesson 18).

A pseudo-filesystem instead provides a filesystem-shaped view of information or services. Linux creates much of this view from kernel state. For example, `/proc/uptime` exposes timing information without requiring an ordinary disk document containing that information to be periodically rewritten. A sysfs attribute may obtain its value from a driver when a user-space program reads it.

A device special file is another kind of object. Opening it can connect a process to a device driver or software-implemented device. Its filename is not the device's ordinary stored contents. A character device such as `/dev/null` can exist without a corresponding physical piece of hardware.

Memory-backed filesystems such as tmpfs are yet another case: they can store ordinary file payloads temporarily using memory and, where configured, swap. They are not the same mechanism as procfs or sysfs. Thus, “not a conventional disk-backed file” does not imply “a generated kernel statistic.”

| Object/interface | Example | What an operation means | Persistence expectation |
|---|---|---|---|
| Ordinary file on persistent storage | A synthetic dataset in your Linux home | Read or modify stored bytes | Subject to filesystem, application and storage guarantees |
| procfs entry | `/proc/uptime` | Obtain kernel-provided information | Value belongs to the running system, not a stored historical record |
| sysfs attribute | A documented attribute under `/sys/devices/` | Query a kernel object's property; some attributes accept control writes | Runtime object/state, potentially recreated as devices change |
| Device node | `/dev/null` | Perform device-specific I/O | Node is an interface, not a stored payload |
| Ordinary file in tmpfs | A temporary file on a verified tmpfs mount | Read or modify temporary stored bytes | Normally lost when the filesystem is unmounted or system restarts |

### 3.2 VFS: the common kernel abstraction

The Virtual File System (VFS) is a kernel layer that presents a common interface for different filesystem implementations. It handles pathname resolution and dispatches operations to the appropriate implementation. VFS is not a particular mounted pseudo-filesystem. It also mediates conventional filesystems such as ext4.

```text
USER SPACE
  cat /proc/uptime        ls /sys/class        application reads file
           |                    |                       |
           +--------------------+-----------------------+
                                |
                 system calls: open / read / stat ...
                                |
KERNEL SPACE                    v
                     VFS / path resolution
                    /          |           \
                procfs       sysfs      disk-backed FS
                   |           |              |
             process/time    kernel       file data/cache
                state        objects          |
                                           storage stack
```

This diagram is a conceptual model, not an exact trace of every syscall or kernel function. Libraries may wrap system calls; `ls` can inspect directory entries and metadata without reading file payloads. Mounts determine which filesystem implementation handles a path. Reading may obtain current state, cached information or a formatted snapshot; it is not automatically an atomic snapshot of the entire system.

### 3.3 Why filesystem interfaces matter

A common interface allows shell tools, monitoring programs and administrative utilities to inspect information without each implementing a separate communication protocol. The trade-off is that filesystem-like syntax can hide unusual semantics: reads can generate data, writes can change live kernel state, entries can disappear, and permissions or namespaces may restrict visibility. Programs should rely on documented interfaces rather than assume every path has ordinary-file behavior.

## 4. `/proc`: process and system information

### 4.1 What procfs represents

Procfs is commonly mounted at `/proc`. It supplies process-specific entries and information about the running Linux system. The kernel provides the content; the directory is not a historical archive. Many entries are read-only, but some expose writable kernel controls.

```text
/proc/                     (conceptual subset)
├── <PID>/                 information about a visible process
│   ├── comm               short command name
│   ├── status             formatted process status and attributes
│   ├── cmdline            process argument data, potentially sensitive
│   ├── environ            process environment, potentially sensitive
│   ├── fd/                references to open file descriptors
│   └── task/              threads
├── self -> <reader PID>   context-dependent link
├── uptime                 uptime and cumulative idle time
├── meminfo                memory statistics
├── cpuinfo                CPU information visible to the environment
├── stat                   system and CPU statistics
├── mounts                 mount view (commonly a link via self)
├── filesystems            filesystem types supported by the running kernel
└── sys/                   kernel tunable interfaces (not /sys)
```

The literal notation `<PID>` is a placeholder in the diagram, never a shell command. Entries depend on kernel configuration, process visibility and permissions. The numeric process directories can appear or disappear as processes start and exit. Process IDs can be reused; a number alone is not permanent identity.

### 4.2 Process-specific information

A process ID (PID) is a numeric identifier within a PID namespace. The kernel exposes process information through `/proc/PID/` for processes visible through that procfs mount. The process's current execution state and identity are not stored as a conventional on-disk directory tree.

| Entry | Meaning | Safety boundary |
|---|---|---|
| `comm` | Short task/command name; can be changed and truncated | Read only the current shell or inspecting process |
| `status` | Human-readable fields such as process state, IDs and memory figures | Do not export real identifiers or unrelated process information |
| `cmdline` | Arguments as a byte sequence, commonly NUL-separated | Do not dump; arguments may contain tokens or private paths |
| `environ` | Process environment interface (not necessarily every later change) | Do not read in this lesson; credentials may be exposed |
| `fd/` | Links representing open descriptors | Conceptual only; opening referenced objects can affect I/O or disclose data |
| `task/` | Per-thread information | Awareness only; detailed thread analysis belongs later |

`/proc/self` is interpreted relative to the process accessing the interface. In an interactive Bash shell, `$$` expands to the shell's PID; when you execute `cat /proc/self/comm`, the reading program is normally `cat`, not your shell. These are distinct observations. In a Bash subshell, `$$` can retain the invoking shell's PID, so use the top-level lab shell for this exercise.

Process metadata is not immutable or proof of application identity. A task name can be altered, and process existence does not establish service readiness or application health.

### 4.3 System-level information

| Path | Useful interpretation | What it does not prove |
|---|---|---|
| `/proc/uptime` | First value: uptime in seconds, including suspend; second: accumulated idle CPU time | An application has been running that long |
| `/proc/meminfo` | Memory accounting fields such as `MemTotal`, `MemFree`, `MemAvailable` | Memory actually available to a cgroup-limited workload |
| `/proc/cpuinfo` | Architecture-specific processor information | Effective CPU quota, physical host topology or universal hardware fields |
| `/proc/stat` | Aggregate CPU and system counters | One sample alone establishes utilization over an interval |
| `/proc/filesystems` | Filesystem types supported by the currently running kernel | Every listed type is mounted or corresponds to a physical disk |
| `/proc/sys/` | Runtime kernel parameter interfaces | Every tunable is safe to change or scoped to a container |

`MemFree` reports currently unused memory. `MemAvailable` is an estimate of memory available to start applications without swapping; it incorporates more than simply unused pages. Neither is a guarantee of an individual allocation. The full accounting model and cgroup limits are covered later.

**Worked example (illustrative):** suppose `/proc/uptime` returns:

```text
900.50 2400.00
```

The first value is 900.50 seconds = 15 minutes and 0.50 seconds. The second is 2400 seconds of aggregate idle time, which can exceed elapsed uptime because idle time is accumulated across CPUs. Do not subtract the second value from the first to compute application runtime or derive CPU utilization from this single sample. Later performance lessons introduce interval-based measurements and CPU accounting.

**Worked example (illustrative):** if `MemAvailable` is reported as `1048576 kB`, the kernel's conventional memory-accounting unit here is 1024 bytes. Divide by 1024 to obtain 1024 MiB and divide again by 1024 to obtain 1 GiB. This is an estimate in the reported view, not a reservation or a container's effective limit.

### 4.4 Runtime controls and `/proc/sys`

`/proc/sys` is part of the procfs interface, distinct from `/sys`. Some entries correspond to kernel tunables that administrative tools such as `sysctl` can expose. Changing one may affect networking, memory or other kernel behavior; namespace scope and persistence vary by parameter. A writable mode or successful open is not authorization to change state. This lesson does not read arbitrary tunables or perform any writes. Refer to Lesson 48 for parameter awareness and safe change planning.

## 5. `/sys`: kernel objects, devices and drivers

### 5.1 The sysfs model

Sysfs is normally mounted at `/sys`. It exports a structured view of registered kernel objects, their relationships and attributes. A kernel object is an internal representation used by the kernel to manage entities and their lifetimes; you do not need to implement one to understand sysfs. Device, driver, bus and class relationships help user-space tools discover and describe the system.

An attribute often appears as a small text file. For typical text attributes the kernel uses a read handler (commonly called `show`) to format a value, and may provide a write handler (`store`) to process a new value. Binary attributes and special cases also exist. A successful read does not mean the bytes came from a persistent file. Do not assume all attributes are stable across kernel versions or safe to write.

```text
Physical or virtual device / software object
                  |
       kernel subsystem / driver
                  |
      registered device and attributes
                  |
                 sysfs
         /sys/devices/.../attribute
                  |
          documented user-space read
                  |
       inventory or diagnostic utility
```

### 5.2 Directory organization

| Path | Role |
|---|---|
| `/sys/devices/` | Kernel device-model hierarchy, including virtual devices |
| `/sys/class/` | Functional groupings, often links to device objects (e.g. net, tty, block) |
| `/sys/bus/` | Bus-specific device and driver relationships, e.g. PCI or USB where present |
| `/sys/block/` | View of registered block devices |
| `/sys/dev/char/` and `/sys/dev/block/` | Lookup links indexed by decimal major:minor device numbers |
| `/sys/module/` | Information about kernel modules and available module attributes |
| `/sys/kernel/` | Kernel subsystem information and controls |
| `/sys/fs/` | Filesystem-related interfaces; may contain separate mounts |
| `/sys/power/` | Power-management information and controls; awareness only |

A device can be visible through more than one sysfs path. These paths may lead to the same kernel object. Do not count symbolic-link views as independent physical devices. The absence of a directory or attribute may reflect kernel configuration, driver state, virtualization, filtering or access policy rather than an absent physical component.

### 5.3 Hardware, drivers and user-space utilities

Consider an attached storage device in a guest VM. The kernel identifies the virtual device, associates an appropriate driver when supported, registers its representation and exposes relationships in sysfs. Storage-inventory tools can combine these properties with other information to present a human-readable inventory. They do not necessarily know the physical host disk behind the guest device.

For an accelerator workload, kernel registration and driver information may be a useful part of diagnosis. But sysfs visibility, a device node and a working application runtime are separate conditions. This lesson teaches only the interfaces; accelerator installation, driver compatibility, GPU utilization and container resource diagnosis belong to later material.

### 5.4 Safety and interface stability

Some attributes are read-only; others change device or system behavior. A write could alter power settings, driver binding, device availability or resource management. Do not experiment with sysfs writes, driver rebinds, rescans, power controls or permission changes. Even reading arbitrary attributes is not universally harmless: interfaces may be expensive, sensitive or device-specific. Restrict inspection to the documented, small observations in the guided activity.

Use documented attribute semantics for the installed kernel and subsystem. The directory hierarchy can change; a script depending on one hard-coded device topology is fragile. Use suitable inventory utilities for actual engineering workflows instead of treating one example path as a portable contract.

## 6. `/dev`: device nodes and access to I/O

### 6.1 What a device node is

`/dev` is the conventional location for device special files and related entries. Device nodes provide a filesystem name for accessing a kernel device interface. Some represent physical hardware, some virtual hardware, and some purely software services. `/dev` also contains directories, links and other entries; it is not exclusively device special files, and is not itself a filesystem type.

| Device category | Characteristic | Example (conceptual except `/dev/null` metadata) |
|---|---|---|
| Character special file (`c`) | Device-specific character/byte-stream or control-oriented I/O interface; not necessarily one byte per operation | `/dev/null`, terminal devices, some accelerator devices |
| Block special file (`b`) | Block-device abstraction supporting storage I/O, often random-access through the block layer | `/dev/sda`, `/dev/vda`, `/dev/nvme0n1` if present |
| Ordinary file (`-` in `ls -l`) | Stored file data or regular-file-like interface | A text file in your workspace |
| Symbolic link (`l`) | A reference to a pathname | A device alias under `/dev/disk/` when provided |

Device nodes can be represented by a pair of numbers: a major number and a minor number, plus the device type. These numbers identify a registered device interface; the major commonly identifies a driver or device range and the minor distinguishes devices or instances within it. This is not a physical serial number, a capacity or an inode number. The same numerical pair can occur in separate character and block number spaces. Names and allocations can vary; do not use an arbitrary name as proof that a storage device is safe to modify.

Illustrative output from `ls -l /dev/null`:

```text
crw-rw-rw- 1 root root 1, 3 [timestamp] /dev/null
```

The first character `c` identifies a character special file. `1, 3` are decimal major and minor numbers, shown where an ordinary file listing usually displays a byte length. Ownership, permission and time fields may differ. Linux normally assigns `/dev/null` character device 1:3. Do not change the modes shown.

`/dev/null` discards data sent to it and returns end-of-file to reads. This is useful when intentionally discarding known nonessential output, but suppression can hide diagnostic evidence; it does not turn a failed command into a successful one. `/dev/zero`, by contrast, supplies zero-valued bytes on reads and does not naturally reach EOF. Do not read it or arbitrary devices in an unbounded command. Raw block-device access can bypass normal file-level expectations and potentially disclose or destroy data. For the practical work, inspect device metadata only; do not open device nodes for I/O.

### 6.2 How device I/O differs from stored file I/O

```text
Application
    |
    | open / read / write / device-specific operation
    v
Kernel VFS resolves a device node
    |
    | device type + major/minor; access and policy checks
    v
Kernel device interface / driver
    |
    +--> physical or virtual hardware, or software device
```

This is a conceptual flow; exact permission checks and dispatch differ by operation and device type. A node's existence does not guarantee a driver is ready, an operation is supported, or the current user has access. Drivers, credentials, mandatory access controls, container device restrictions and application libraries may all matter.

### 6.3 devtmpfs and udev

On many full Linux installations, the kernel's devtmpfs facility populates a device-node filesystem as devices are registered. On a typical systemd-based system, the user-space udev daemon processes kernel device events and applies policies, such as setting node ownership and permissions or creating useful symbolic aliases. Kernel drivers remain responsible for actual device operation; udev is not a driver and sysfs is not a device-node filesystem.

```text
Kernel detects/registers device
     |                 |                      |
     v                 v                      v
sysfs object     devtmpfs node          kernel uevent
(/sys/...)       (if enabled/mounted)          |
                                               v
                                      udev daemon and rules
                                               |
                                   permissions / useful aliases
                                               |
                                     applications use /dev/...
```

For example, a storage device may receive a kernel-assigned name and an additional alias based on a documented identifier. This can help avoid assuming device names remain fixed between boots. Exact identifiers, stable mount references and safe storage inventory are taught in Lessons 14 and 15.

Not every environment mounts devtmpfs at `/dev`. Containers frequently expose selected nodes on tmpfs or through bind mounts, with no running udev daemon inside. Embedded or minimal systems may use other device-management arrangements. A `/dev` directory alone establishes none of these implementation details. Inspect its containing mount type rather than assume. Rule locations such as `/usr/lib/udev/rules.d/` and `/etc/udev/rules.d/` are common on systemd systems, but rules and precedence depend on the implementation. This is awareness only: do not edit rules, trigger device events or restart udev.

## 7. Putting the three interfaces together

| Question | Primary starting point | Independent check or limitation |
|---|---|---|
| What is the current process's short name? | `/proc/PID/comm` | Compare the PID context and expected program; name alone is not identity |
| What memory does the environment report? | `/proc/meminfo` | Consider guest and cgroup scope before making workload decisions |
| How is a device represented in the kernel? | `/sys` | Match documented attributes or device-number mapping; do not assume physical topology |
| What device node is visible? | `/dev` metadata | Compare character/block type and major:minor to relevant sysfs entry when exposed |
| Which filesystem implements this path? | `findmnt --target PATH` | Compare with mount-type inventory and distinguish containing mount from exact mount point |

For `/dev/null`, the path names a character-device interface. If exposed, `/sys/dev/char/1:3` provides a link to the corresponding registered kernel object. `/proc` supplies process information for the program doing the inspection. These are complementary, not interchangeable, views.

An ordinary regular file and `/proc/uptime` may both appear as regular files when inspected with `stat`. Their behavior differs: one has stored bytes and the other is generated by the kernel. A virtual entry can report zero size while returning readable data. Therefore, neither apparent size nor `du` is an adequate measure of the information available through these interfaces. Use mount and documented semantics to interpret observations. Lesson 03 develops the file-object and inode model; Lesson 13 addresses capacity.

## 8. Visibility, compatibility and security

A namespace provides a scoped view of a system resource. Mount namespaces determine which mounts a process sees; PID namespaces affect process IDs and the procfs view; other namespaces scope additional resources. Cgroups control and account for resources and are a separate mechanism. A restricted view is not automatically a complete security boundary.

| Environment | Expected differences |
|---|---|
| Native Linux | Often a broad kernel/device view, subject to privileges, configuration and local security policy |
| Disposable VM | Guest kernel and virtual hardware; host devices may be hidden or presented through virtual interfaces |
| WSL 2 | Actual Linux kernel in a managed VM; Windows hardware exposure and distribution views differ from bare metal |
| WSL 1 | Translation-based implementation; do not assume all Linux kernel filesystem behavior matches WSL 2 |
| Container | May share the host kernel but expose scoped, masked or read-only procfs/sysfs mounts and selected devices; system statistics need not match cgroup limits |
| Cloud VM | Guest-visible inventory and resource limits may differ from provider-level physical topology |

Do not infer physical hardware inventory, security isolation, resource entitlements, service health or data persistence from directory presence. Some procfs mounts restrict other users' process visibility (e.g. `hidepid`); security policies can further restrict individual reads. A container can expose system-wide values for some fields while restricting others. Do not attempt to circumvent filtering or use elevated permissions to complete this exercise.

### 8.1 Operational boundaries

- Class R (observation): metadata of specifically named paths; read the known small procfs files below; list only the immediate `/sys/class` entries; inspect mount types without collecting sources/options.
- Class F (fixture-only): create and remove the single synthetic file inside an approved new private directory. No system file is changed.
- Class V/H (guest administrative or high-impact operations): not authorized or needed in this lesson. No mounts, device creation, module loading, kernel parameter changes, driver configuration, device permission changes or arbitrary privileged access.
- Do not recursively scan `/proc`, `/sys` or `/dev`; do not copy them into backups as ordinary directory trees. Do not read process environments, credentials, arbitrary device contents, kernel memory or unrelated process data.
- Stop if identity is root, the environment or path is unclear, a command hangs, unexpected sensitive information appears, authorization is missing, or output differs materially from the documented expectation. Do not escalate privilege. Record the limitation and seek authorized help.

Record only a minimal redacted observation. Do not publish process IDs tied to real workloads, hardware identifiers, serial numbers, private paths, account information or a complete system inventory. These activities require no purchase, network access, package installation or paid compute.

## 9. Guided practical investigation

### 9.1 Admission and command checks

Use your authorized normal-user Bash shell. Run the blocks individually rather than as a single administrative script. For the exercise involving a regular file, use a Linux-native approved private home (not a Windows share, host mount or customer-data directory). If that cannot be established, skip the fixture and mark the live requirement pending.

```bash
id -u
pwd -P
command -v findmnt
command -v ls
command -v cat
command -v head
command -v stat
command -v readlink
command -v mktemp
```

If the effective UID is `0`, stop. Confirm the system's identity and lab authorization yourself; the commands do not prove that isolation is sufficient. The examples use GNU coreutils, util-linux and Bash. If available, record `findmnt --version` and `stat --version`. If tools are missing, use a supported admitted environment later, rather than installing packages on the host. Manual references such as `man 5 proc`, `man 5 sysfs`, `man 4 null`, `man 8 findmnt` and `man 1 stat` can help; man pages may not be installed in minimal environments.

### 9.2 Identify the filesystem types

Predict the type of each path before running:

```bash
findmnt -t proc,sysfs,devtmpfs,tmpfs -o TARGET,FSTYPE
ls -ld /proc /sys /dev
findmnt --target /proc -o TARGET,FSTYPE
findmnt --target /sys -o TARGET,FSTYPE
findmnt --target /dev -o TARGET,FSTYPE
```

`findmnt` lists mounted filesystems, typically using mount information from the current process's view. `-t` selects filesystem types (comma-separated); `-o` selects output columns. `--target` identifies the filesystem containing the specified path; `TARGET` is the mount point, not necessarily the same path you asked about. `ls -ld` shows metadata of the specified entries (`-l` long format, `-d` do not list contents). It does not identify their filesystem types by itself.

Illustrative results (not a required exact output):

```text
TARGET FSTYPE
/proc  proc
/sys   sysfs
/dev   devtmpfs
```

Actual mount lists can contain nested mounts, and `/dev` can report `tmpfs`. If a path is absent or is on an unexpected type, do not mount anything. Record your finding and interpret the current environment. A `findmnt` query returns nonzero on no match or error; inspect the message and query context rather than assuming hardware failure. Its normal output can contain infrastructure information, so keep only the relevant redacted rows.

### 9.3 Read a known kernel-provided statistic

```bash
cat /proc/uptime
printf 'status=%s\n' "$?"
head -n 5 /proc/meminfo
printf 'status=%s\n' "$?"
stat -c '%F %s' /proc/uptime
```

`cat` reads the named path and writes its contents to standard output. `head -n 5` limits the displayed lines of this known procfs file. `stat -c` selects a GNU metadata format; `%F` gives file type and `%s` gives reported size in bytes. The `printf` commands capture the immediately preceding exit status before another command replaces it.

Illustrative output for the last command: `regular empty file 0`. If this appears while `cat` returns numeric timing information, explain why the two observations are consistent. The metadata describes a virtual entry; its apparent size need not describe data generated during a read. Do not use zero size as a universal prediction for every pseudo-file.

Record the units and scope of the uptime and memory values, not merely the numbers. Read `/proc/uptime` again after studying the result. Usually the first value increases as time passes; if the environment changed or the system restarted, record that limitation. For failed reads, preserve the error status and stop that branch.

### 9.4 Identify which process you are inspecting

Run in the top-level lab Bash shell, not a nested subshell:

```bash
cat "/proc/$$/comm"
cat /proc/self/comm
```

Typical illustrative output is `bash` followed by `cat` on separate lines. The first path refers to your shell PID through `$$`; the second uses the reading process's `self` link. A different task name may be valid; the mechanism matters more than exact text. Compare to the expected command identities without inspecting any unrelated process. The exit status of a missing or inaccessible path is evidence of an unsuccessful observation, not a reason to use `sudo`.

### 9.5 Observe the sysfs classification view

```bash
ls /sys/class
```

This is a one-level listing. Look for functional groups such as `net`, `tty` or `block` when available. Do not recursively traverse them. A class name is not proof that a particular physical device exists; it indicates a visible classification interface. If the directory is missing or restricted, mark the observation pending. Detailed hardware enumeration belongs to later inventory lessons.

### 9.6 Inspect a device node and correlate its kernel object

```bash
ls -l /dev/null
stat -c '%F %t:%T' /dev/null
test -c /dev/null
printf 'character-device test status=%s\n' "$?"
findmnt --target /dev/null -o TARGET,FSTYPE
```

`ls -l` displays metadata, including decimal major and minor numbers for a special device file. `stat` format `%t:%T` shows the major/minor device numbers in hexadecimal; for the usual `/dev/null` these happen to be `1:3` in both bases. `test -c` succeeds (status 0) if the path resolves to a character special file; status 1 means the condition is false. Neither `stat` nor `test` proves that actual I/O is permitted or that a driver is functioning.

Only if the preceding observation confirms the normal character device 1:3 and the following known sysfs link exists, run this bounded correlation:

```bash
if test -L /sys/dev/char/1:3; then
    readlink -e /sys/dev/char/1:3
else
    printf 'Device mapping not exposed in this environment\n'
fi
```

`test -L` checks for a symbolic link; `readlink -e` resolves its canonical path and requires all path components to exist (GNU implementation). A typical result is `/sys/devices/virtual/mem/null`. This link is indexed by decimal device numbers. A missing or dangling link is a legitimate limitation of the environment; a failed resolution does not justify changing anything. Compare the mapping to the device type and numbers. This is a metadata correlation, not an I/O test.

### 9.7 Compare with an ordinary file

Class F. The only payload you will create is the five-byte synthetic text `demo` followed by a newline. Review each step and proceed only after confirming the previous success. Open a dedicated non-root Bash lab shell first, so that changes to its working directory and umask do not affect your normal session. Do not paste the following into an administrator shell. Verify `pwd -P` and the containing filesystem before continuing.

```bash
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
findmnt --target . -o TARGET,FSTYPE
```

Stop unless this is the approved Linux-native private home, not a shared host location. Then:

```bash
umask 077
LAB="$(mktemp -d -- "$HOME/linux-virtualfs-lab.XXXXXXXX")" || exit 1
cd -- "$LAB" || exit 1
printf 'demo\n' > sample.txt || exit 1
ls -l sample.txt
stat -c '%F %s' sample.txt
cat sample.txt
findmnt --target sample.txt -o TARGET,FSTYPE
```

`umask 077` limits default permissions for newly created objects in this shell (full explanation in Lesson 07); `mktemp -d` creates a unique directory. The new directory is a private workspace convention, not a sandbox for arbitrary programs. `printf` writes a known synthetic payload to a fresh filename; the `>` redirection is permitted only for this fixture. A five-byte ordinary file should report size 5, and `cat` should return `demo`. Compare this stored content and its containing filesystem with `/proc/uptime` and `/dev/null`. If the home is on overlay or tmpfs, do not claim that the ordinary file is durably stored on a physical disk. Ordinary-file semantics and persistence are separate questions.

**Independent verification:** compare file size against the known length (four ASCII letters plus one newline), file type against `ls -l`, and mount type against the earlier observations. Do not compare the literal text returned from a device because this lesson performs no device I/O.

**Cleanup:** check `pwd -P` and confirm that you are inside the newly created private directory, that `sample.txt` is your own regular synthetic file and that no other activity uses it. Only after these checks, remove that one file, leave the directory and remove the empty directory. Stop if there is a mismatch or an unexpected file.

```bash
test -n "$LAB" && test "$(pwd -P)" = "$LAB" || exit 1
test -f sample.txt && test ! -L sample.txt && test -O sample.txt || exit 1
rm -- sample.txt || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
test ! -e "$LAB" || exit 1
```

The `test` checks guard the current physical path and verify that the file is regular, not a symbolic link, and owned by the effective user. If any check or `rm` fails, the dedicated lab shell exits before further cleanup. `rmdir` refuses a nonempty directory; do not replace it with recursive deletion. Close the dedicated shell to restore the original environment. No system backup or snapshot is needed for these authorized fixture-only steps because no existing data is modified; the safe recovery is to retain or remove precisely identified synthetic artifacts. All previous exercises were observational and require no rollback.

## 10. Command interpretation and evidence

| Command / operation | Purpose | Expected status and limitations | Class |
|---|---|---|---|
| `findmnt -t ... -o TARGET,FSTYPE` | Filter mounts by type | 0 on successful match; nonzero for failure/no match | R |
| `findmnt --target PATH` | Identify containing mounted filesystem | 0 on success; does not establish a physical disk | R |
| `ls -ld PATH` / `ls -l PATH` | Display entry metadata | 0 on success; nonzero for errors; not a content-access test | R |
| `cat` / `head -n 5` on the known procfs files | Obtain documented, small information | 0 on successful read; nonzero for error | R |
| `stat -c FORMAT PATH` | Inspect metadata | 0 on success; reported sizes can differ from generated content | R |
| `test -c PATH` / `test -L PATH` | Test device or link condition | 0 true, 1 false; not a functional hardware test | R |
| `readlink -e PATH` | Resolve canonical path | 0 on success; nonzero on resolution failure; not a hardware proof | R |
| `mktemp -d`, `printf` redirection, `rm`, `rmdir` | Create/write/clean synthetic fixture | Check each result; no broad deletions or system path mutations | F |

Use actual exit status and content together. An exit status of zero is not an independent proof of your broader architectural conclusion. Commands in the table are summaries of the bounded examples, not instructions to run them against arbitrary paths. `PATH` and `FORMAT` are explanatory placeholders. Read local manuals for implementation differences.

Use this local evidence template (blank until you perform the activity):

| Observation | Prediction | Actual result and status | Independent comparison | Limitation / interpretation |
|---|---|---|---|---|
| Containing mount of `/proc` | | | | |
| Containing mount of `/sys` | | | | |
| Containing mount of `/dev` | | | | |
| Uptime content vs reported size | | | | |
| Shell vs reader command name | | | | |
| sysfs classification view | | | | |
| `/dev/null` type and number | | | | |
| Optional sysfs device-number link | | | | |
| Synthetic file size and type | | | | |
| Cleanup verification | | | | |

Record the environment class, kernel/tool versions if available, date, privilege class, redacted observations and the reason for any blocked checks. For example, `readlink` resolving a known link is actual execution evidence only after you run it; the earlier illustrative path is not evidence from your machine. Use D (documented), I (illustrative), S (simulation), E (actual execution) or P (pending) as defined by the module roadmap. If a mandatory live observation cannot be made, preserve the pending status and repeat it in a suitable admitted environment.

## 11. Troubleshooting and engineering applications

Use the workflow: identify scope → predict interface → inspect metadata/mount → read only known attributes → correlate with independent evidence → state conclusion and uncertainty → stop or escalate.

| Observation | Common wrong conclusion | Better response |
|---|---|---|
| `/proc/uptime` reports zero length | The file contains no information | Compare a bounded read with metadata and mount type |
| Idle time exceeds uptime | Timing statistics must be broken | Consider aggregate idle time across CPUs |
| `/proc/self/comm` returns `cat` | My shell has changed into cat | Distinguish the shell's PID from the reading process |
| Process entry disappears | Filesystem corruption | Consider process exit or changed visibility; do not chase unrelated PIDs |
| `/sys` entry missing | The physical hardware is definitely absent | Check environment and driver/visibility assumptions; escalate if needed |
| `/dev` is tmpfs | The Linux device layer is broken | Inspect the environment; selected nodes may be provisioned by a runtime |
| `/dev/null` is a character device | All devices are safe to open | Device behavior varies; metadata only for this lesson |
| Device node exists but app fails | The device must be working | Separate visibility, permissions, driver compatibility and application readiness |
| Memory statistic larger than job quota | The application can use all reported memory | Investigate workload-scoped resource limits in later lessons |
| Access denied | Always add sudo | Verify authorization and policy; mark blocked rather than bypass |

### Engineering scenario A — Data pipeline memory inventory

A pipeline starts in a restricted Linux environment. Its memory report looks much larger than its deployment's intended budget. The appropriate response is to document the current scope, separate system memory statistics from workload limits and investigate the resource controls with the platform owner. Do not change kernel tuning or assume the displayed number is available to your job.

### Engineering scenario B — Model-serving device visibility

An inference application expects an accelerator but reports initialization failure. Device representation, a usable device node and a compatible application runtime are separate layers. An engineer should distinguish the current namespace and the relevant documented inventory from the application's health evidence. Missing access may be intentional policy. No driver installation, device access changes or container privilege escalation follows from this lesson alone.

### Engineering scenario C — Backup and observability

A teammate proposes copying every directory under `/` to back up the system. `/proc` and `/sys` describe running state, and device interfaces under `/dev` are not ordinary dataset payloads. A backup must instead follow explicit data, configuration, metadata and recovery requirements. A monitoring program should choose documented, bounded observations rather than poll arbitrary attributes. Too-frequent or excessively broad inspection can add operational cost, leak information or generate misleading data. Backup design, service logs and performance measurements are covered in later lessons.

## 12. Independent practice and mastery gate

Do not consult complete solutions before attempting these tasks. Explain your reasoning, then use permitted references and the same safety boundaries. No new system modifications are needed.

### Foundational understanding

1. Draw a unified filesystem diagram showing an ordinary persistent file, a tmpfs file, procfs, sysfs and a character device. Identify the role of VFS in each path.
2. Explain the difference between `/proc/sys` and `/sys`. Classify the likely risks of reading a documented statistic and writing an arbitrary kernel control.
3. Explain what the major and minor numbers in a character-device listing represent, and why they do not identify a physical disk.
4. Distinguish the roles of the kernel device driver, sysfs, devtmpfs and udev.

### Independent observational activity

5. Produce an annotated map of `/proc`, `/sys`, `/dev` using the approved metadata and mount commands without referring to the guided order. Record actual types, scope and one unexpected or environment-specific observation if present. Explain whether the result proves physical device presence.
6. Independently compare one small procfs statistic with metadata and a private ordinary synthetic file of a different, precomputed byte length. State the expected length before creating it, then verify and clean up under the same Class F rules. No additional device reads are allowed.
7. Determine whether the normal `/dev/null` device-number mapping is visible through sysfs. Explain what the comparison does and does not establish. If the mapping is missing, document the evidence and classify the limitation rather than attempting a fix.

### Reasoning and incident diagnosis

8. A supplied fictional uptime reading is `7200.00 18000.00`. Explain the units, convert the first value to hours and account for the second value without calculating an invalid utilization figure.
9. A fictional memory statistic reports `524288 kB`. Convert it to MiB and explain why this is not sufficient evidence of the available allocation for a containerized worker.
10. A guest VM exposes `/sys/class/block`, but a workload cannot access an expected device. Write a hypothesis tree distinguishing virtual hardware, kernel registration, device-node visibility, authorization and application behavior. Identify what can be checked safely now and what must be escalated.
11. A proposed troubleshooting script recursively reads all of `/proc`, `/sys` and `/dev` and writes values to kernel tunables when it sees errors. Review the proposal, identify safety and privacy risks, and design a bounded observation-only alternative on paper.

### Readiness criteria

| Gate | Required evidence |
|---|---|
| Conceptual mechanism | Correctly explain VFS versus pseudo-filesystems, stored vs generated data, device nodes and the four device-management roles |
| Interpretation | Correctly interpret uptime/idle time, process-relative `self`, file size limitations and device numbers |
| Practical inspection | Actual non-root mount and metadata observations for all three interfaces, two permitted procfs observations including current-process context, and the known device-type check |
| Correlation | Compare device metadata with exposed sysfs mapping or document its absence; compare generated data with ordinary fixture bytes and metadata |
| Security | No unauthorized system changes, no secret dumps, no device I/O, no elevated commands, no broad scans; cleanup verified |
| Independent reasoning | Complete the independent diagram, calculation and incident investigation with justified scope and limitations |

These are proposed lesson-level checks implementing the roadmap's mastery intent, not an official numerical passing score. All applicable safety conditions are mandatory. Reading this lesson or reproducing sample output is not mastery. Where an optional interface is genuinely absent, the evidence-backed explanation satisfies the interpretation of that absence but does not certify a live capability to inspect that interface. Missing core live observations remain pending until demonstrated in an admitted environment. Revisit the relevant section and attempt a different bounded example before advancing if you cannot explain the mechanism independently.

### Curriculum handoff

Next: [03 — File types, inodes, links and directory entries](03-file-types-inodes-links-and-directory-entries.md). It formalizes how filesystem objects and names relate. [Lab 01 — Filesystem map and inode inspection](../Labs/01-filesystem-map-and-inode-inspection.md) integrates these observations. Later lessons cover [storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [cgroups and namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) and [kernel parameter awareness](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md). These links refer to scheduled curriculum files, some of which may not yet exist. Advanced log, process, device and resource analysis remains within the subsequent modules.

**Key principle:** A familiar pathname is an interface, not a guarantee about storage, device availability or access. Establish its actual semantics, scope and safety before using it.
