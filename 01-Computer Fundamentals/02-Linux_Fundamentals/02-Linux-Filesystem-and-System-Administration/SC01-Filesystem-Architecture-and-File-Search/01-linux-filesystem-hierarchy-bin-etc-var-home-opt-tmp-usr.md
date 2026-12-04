# 01 — Linux Filesystem Hierarchy: `/bin`, `/etc`, `/var`, `/home`, `/opt`, `/tmp`, `/usr`

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC01-Filesystem-Architecture-and-File-Search/`  
**Lesson:** 01  
**Practice environment:** Authorized Linux shell, normal user; read-only inspection.

## 1. Purpose and learning outcomes

A Linux administrator must be able to determine where a program lives, where it obtains configuration, where its changing data is stored, and which storage resource contains a particular path. These distinctions matter when a data pipeline cannot find its input, an inference service loses state after restart, or a filesystem runs out of capacity.

By the end of this lesson, you should independently be able to:

- Draw the unified Linux filesystem namespace and explain the role of its root.
- Identify the conventional roles of the principal system directories and their important subdirectories.
- Distinguish installed software, local configuration, persistent application state, logs, temporary files and runtime objects.
- Explain the Filesystem Hierarchy Standard (FHS) and recognize implementation differences, including merged `/usr`.
- Inspect directory metadata and symbolic links without modifying the system.
- Determine which mounted filesystem contains a path and distinguish that from physical storage topology.
- Propose an appropriate location for an engineering workspace, service configuration, datasets and model artifacts, subject to local policy.
- Produce an annotated filesystem map backed by observations rather than assumptions.

This lesson concerns filesystem **organization**, not filesystem implementation or privileged administration.

## 2. Prerequisites and study method

Reuse Stage 0 `06-Storage-Devices-and-Data-Persistence/` and `10-Filesystems-Files-and-Data-Formats/`: storage devices, persistent data, paths, files and directories. From `01-Linux-Fundamentals-and-Command-Line/`, reuse absolute and relative paths, `pwd`, `ls`, quoting, `stat`, symbolic-link awareness and exit statuses. Consult the safety and environment guidance in `00-Stage-1-Overview/`.

Before starting, explain the difference between a directory and a disk, recognize your current working directory, and identify whether you are in a native OS, VM, WSL distribution or container. If you cannot do this, revisit the relevant prerequisite. Do not assume that a shell is isolated merely because it looks different from the host shell.

Study in this order: mental model → directory purposes → software lifecycle → mount relationships → guided observation → independent investigation → mastery check.

**Safety:** This lesson requires no `sudo`, account changes, package installations, mounts, file moves or system configuration edits. Only inspect known paths. Use synthetic names in notes and redact user, host, mount-source and infrastructure details. No broad filesystem scans or reading real secret files. If a path is absent, inaccessible or potentially backed by an unhealthy network mount, record that limitation; do not force access.

## 3. The unified filesystem tree

### 3.1 What is the root directory?

A filesystem organizes named objects so that programs can access them. Linux presents an accessible hierarchy of paths starting at `/`, called the root directory. Every absolute path starts with `/` and is interpreted relative to the root visible to the calling process.

For example:

```text
/home/learner/workspace/datasets/sample.csv
```

Conceptually, path resolution proceeds from `/` to `home`, then `learner`, then `workspace`, then `datasets`, then the named file. The kernel resolves components, checks traversal authorization, follows applicable symbolic links, and crosses mount points as required. A missing component or denied traversal prevents access. Detailed directory entries and inode identity belong to Lesson 03.

Three different ideas use the word root:

| Term | Meaning |
|---|---|
| `/` | Root directory of the visible hierarchy |
| root user | Administrative identity, conventionally UID 0 |
| `/root` | Conventional home directory for the root account |

Being in `/` does not make you root. A normal user can often inspect some root-level metadata but cannot modify protected locations. `$HOME` refers to the configured home directory for a shell session; it need not be below `/home`.

### 3.2 Representative logical tree

The following diagram is a **conceptual** layout, not an inventory of your computer. Some entries are optional, symbolic links, separately mounted trees, or unavailable.

```text
/                         visible root
├── bin                   essential command path (may link to usr/bin)
├── sbin                  traditional system command path
├── boot                  boot resources
├── dev                   device interfaces
├── etc                   machine-specific configuration
├── home                  conventional regular-user homes
│   └── learner
│       └── workspace
├── lib                   essential libraries (may link into usr)
├── media                 removable-media mount convention
├── mnt                   temporary mount convention
├── opt                   add-on software
├── proc                  kernel/process information interface
├── root                  root user's conventional home
├── run                   runtime state
├── srv                   service payload data
├── sys                   kernel object/device information interface
├── tmp                   short-lived scratch data
├── usr                   installed system resources
│   ├── bin               commands
│   ├── sbin              traditional system commands
│   ├── lib               libraries and package resources
│   ├── share             architecture-independent resources
│   └── local             locally installed software/resources
└── var                   changing system/application data
    ├── cache             regenerable cache
    ├── lib               application state
    ├── log               file-based logs
    ├── spool             queued work
    └── tmp               longer-lived temporary data
```

The tree is not a list of physical disks. A VM, container and host may each present different views of `/`. A container may use a layered filesystem, and processes can see different mount namespaces. Do not use a container's inventory as proof of host topology.

## 4. Filesystem Hierarchy Standard (FHS)

The FHS defines conventions for placing files on UNIX-like systems. It helps distributions, software packages and administrators agree on locations so that tools and documentation remain predictable. It is a standard for organization, not a particular disk format or filesystem driver.

Two useful design dimensions are:

- **Static versus variable:** installed resources normally change at installation or upgrade; variable state changes during ordinary operations.
- **Shareable versus host-specific:** some resources can be shared by compatible machines, while configuration, boot resources or runtime state may depend on a particular machine.

For example, a package's executable and documentation can often be treated as replaceable installed resources, while the site's configuration and accumulated application state have distinct ownership and recovery requirements.

FHS conventions are not proof that a particular path exists or is writable. Modern systemd-based distributions, minimal images, customized enterprise systems and other Linux implementations can organize files differently. Local documentation and observed state determine how to operate an actual system.

## 5. Principal directories and engineering responsibilities

### 5.1 Installed programs and supporting resources

| Path | Conventional role | Example or interpretation |
|---|---|---|
| `/bin` | Historically essential user commands | `ls`, `cat`, `sh` paths; frequently a compatibility link |
| `/sbin` | Historically essential system-maintenance programs | Administrative tools; location does not itself grant privilege |
| `/lib`, `/lib64` | Historically essential shared libraries, architecture-specific loaders and related resources | `/lib/modules` commonly exposes kernel modules; optional architecture variants |
| `/usr` | Distribution-installed software and resources | Not a general user home directory |
| `/usr/bin` | Ordinary command executables | Distribution-managed CLI programs |
| `/usr/sbin` | Traditional system-management commands | May be consolidated with other binary paths |
| `/usr/lib` | Libraries and private package resources | Shared libraries, package helpers; architecture subdirectories vary |
| `/usr/share` | Architecture-independent package resources | Documentation, manual pages, translations |
| `/usr/local` | Administrator-managed local installations | Local commands in `/usr/local/bin`, subject to site policy |
| `/opt` | Add-on software packages | A vendor-managed package tree such as `/opt/exampleapp` |

`bin` is short for binaries in the traditional naming scheme, but command directories can also contain executable scripts and symbolic links. A library provides reusable code to a program rather than necessarily being a command a user invokes directly.

A command found in `/sbin` is not automatically privileged. Authorization depends on the process credentials and requested operation. Do not manually overwrite distribution-owned executables or libraries to install a tool. Package administration is covered later.

### 5.2 Configuration, identity and personal work

| Path | Role | Example or interpretation |
|---|---|---|
| `/etc` | Host-specific system and application configuration | `/etc/hosts`, `/etc/exampleapp/config.yaml` (hypothetical app) |
| `/etc/opt` | Host configuration for add-on packages under `/opt`, where applicable | Vendor application settings |
| `/home` | Conventional location of regular-user home directories | `/home/learner` |
| `/root` | Conventional home of the root account | May be inaccessible to normal users |
| `$HOME` | Current session's home-directory environment value | Preferred starting point for authorized personal lab files |

Configuration files describe how software should behave. They are not the same as the executable or its changing data. A package may supply defaults under `/usr` and use local overrides under `/etc`; exact precedence is application-specific. Configurations can contain secrets, so do not print or copy them merely to learn their locations.

For personal learning use your admitted Linux-native workspace under `$HOME`, not `/usr/bin`, `/etc`, `/root` or a shared data directory you do not own. In WSL, first check that your approved workspace is not a Windows drive mount or shared host directory.

### 5.3 Changing data, logs, runtime files and temporary files

| Path | Role | Expected lifetime / caution |
|---|---|---|
| `/var` | Variable system and application data | Different subdirectories have different retention policies |
| `/var/lib` | Persistent application state by convention | Important state often needs independent backup |
| `/var/log` | Conventional file-based logs | Retention/rotation varies; not every service writes here |
| `/var/cache` | Regenerable application cache | Do not delete blindly; use application policy |
| `/var/spool` | Queued or pending work | May contain work not yet processed |
| `/var/opt` | Variable data for add-on packages under `/opt`, where applicable | Application-managed state |
| `/run` | Current-boot runtime data, commonly on `tmpfs` | PID references, sockets, locks; do not expect persistence after reboot |
| `/tmp` | Temporary working files | Shared access, cleanup and backing storage depend on policy |
| `/var/tmp` | Longer-lived temporary files by convention | Often preserved across reboot, but can still be cleaned |
| `/srv` | Data served by services on the system, as designated by local administration | A site-managed service payload, not necessarily private application state |

Do not confuse `/var/lib` with `/usr/lib`: the former is commonly used for changing application state; the latter for installed resources. Do not assume all logs are ordinary files under `/var/log`; some systems use a journal or an external log collector. `/var/run` is commonly a compatibility link to `/run`.

Treat `/tmp` as neither a durable store nor a private secret store. Even when sticky-directory protection is present, it is not a confidentiality guarantee. A temporary directory may be memory-backed or disk-backed and may be cleaned according to age, boot or administrator policy. Never place the only copy of an expensive model checkpoint there.

### 5.4 Boot, devices, kernel interfaces and attachment locations

| Path | Role | Safety |
|---|---|---|
| `/boot` | Bootloader-related resources; commonly kernel images and initramfs | Do not edit or remove boot files |
| `/dev` | Device nodes and associated entries | Do not read arbitrary devices or write to any device |
| `/proc` | Process and kernel information, typically procfs | Dynamic interface, not an ordinary directory of saved text files |
| `/sys` | Kernel object and device interface, typically sysfs | Some attributes can change kernel state if written |
| `/mnt` | Conventional administrator-selected temporary mounts | A directory's existence does not prove a mount is present |
| `/media` | Conventional removable-media mount location | Desktop distributions may choose different mount paths |

A kernel image installed on disk is not itself the currently executing kernel. `/dev`, `/proc` and `/sys` are introduced here for orientation; their internals and safe observations belong to `02-proc-sys-dev-and-virtual-filesystems.md`. Do not recursively inspect them.

## 6. Why `/bin` and `/usr/bin` may be the same location

Historically, essential programs and libraries lived in the root filesystem so they could support early boot and recovery even when other filesystems had not been mounted. The `/usr` hierarchy held additional installed resources.

On many modern Linux distributions, **merged `/usr`** consolidates these installed files under `/usr` while retaining legacy paths as symbolic links.

```text
Illustrative merged layout:

/bin   --symbolic link--> usr/bin
/sbin  --symbolic link--> usr/sbin
/lib   --symbolic link--> usr/lib

/usr/
├── bin/
├── sbin/
└── lib/
```

The relative link target `usr/bin` in `/bin` resolves from the link's parent `/`, so it points to `/usr/bin`. Other systems may use absolute links or further consolidate command directories. The existence of both names does not imply two copies of every executable. Debian 12, for example, requires a merged-`/usr` layout; do not infer that every Linux system uses precisely its layout.

Do not perform a manual `/usr` migration or replace compatibility links. Use the installed distribution's supported package and upgrade procedures. Lesson 03 explains link identity in more depth.

## 7. How a service uses the hierarchy

Consider a hypothetical local model-scoring service, `exampleapp`. No actual ML programming or service installation is needed for this example.

```text
Installed program + libraries     /usr/bin/exampleapp, /usr/lib/...
              │
              ▼
        Running process  ◄──────  /etc/exampleapp/config.yaml
              │
              ├── reads approved model/data from a managed volume
              ├── maintains state in /var/lib/exampleapp/
              ├── writes logs to journal or /var/log/exampleapp/
              ├── uses runtime socket in /run/exampleapp/
              └── uses bounded temporary scratch space
```

These are **proposed illustrative paths**, not a universal installation recipe. The package's contract, service manager, deployment method, access controls and retention policy decide the actual layout. A service may use a read-only image and externally mounted storage.

| Engineering requirement | Reasoning |
|---|---|
| Upgrade application code without losing data | Separate replaceable code from durable state |
| Reproduce a configuration | Keep controlled, versioned non-secret configuration; manage secrets separately |
| Investigate failure | Locate the relevant approved logs, not all logs |
| Restart a worker | Recreate runtime state; preserve required application state |
| Manage model versions | Use a named, authorized storage location and artifact manifest |
| Rebuild a cache | Verify it is regenerable before discarding it |

The separation supports maintenance, security, backups and troubleshooting. It also reduces the risk that deleting an installation or recreating a container removes important application data. Path naming alone does not provide isolation, permissions, backups or retention guarantees.

## 8. Logical hierarchy versus storage architecture

A **mount point** is a location in the accessible tree where a mounted filesystem is attached. The mounted filesystem can be backed by a partition, logical volume, network server, memory, overlay or other mechanism.

```text
Illustrative view of storage and mount points

virtual disk A ── partition A1 ── ext4 ──> / (root filesystem)
virtual disk B ── partition B1 ── xfs ───> /data (separate mount)
memory-backed tmpfs ────────────────────> /run
kernel procfs ──────────────────────────> /proc

Visible namespace:
/                          root filesystem
├── etc/                   on root in this example
├── home/                  on root in this example
├── data/                  separate mounted filesystem
│   └── models/
├── run/                   runtime mount
└── proc/                  kernel interface
```

The arrows indicate attachment relationships, not a physical wiring diagram. In this illustration, ext4 and XFS are filesystem formats; the corresponding filesystem instances are attached at the indicated paths. `/data` is a locally chosen example, not a mandatory FHS directory. The mounted filesystem's root is visible at its mount point. A directory can exist before anything is mounted there; once a filesystem is mounted at that path, underlying directory contents are ordinarily obscured until it is unmounted. Do not try this on your machine in this lesson.

A directory name cannot tell you whether it belongs to a separate volume. Even a mount record does not necessarily identify a distinct physical disk: bind mounts, overlays and logical volumes complicate the mapping. Mount records describe the current visible mount namespace, not backup independence.

**Operational scenario:** A pipeline expects `/data/models/` on a large volume. The volume is unavailable, but `/data` exists on the root filesystem. Blindly writing there could fill the root filesystem. Inspect the containing mount and verify it matches the deployment contract before allowing the workload to write. If the intended mount is missing, stop and escalate rather than creating directories or remounting storage yourself.

## 9. Guided read-only investigation

### 9.1 Preflight

Run the following individually in an authorized Linux shell. Do not execute on someone else's system without permission.

```bash
id -u
pwd -P
command -v ls
command -v readlink
command -v findmnt
```

`id -u` reports the effective numeric user ID; if it is `0`, stop and use an admitted non-root account. `pwd -P` reports the physical working path rather than retaining symbolic-link components. Confirm the environment and permissions before continuing. The commands below use GNU coreutils and util-linux syntax; minimalist implementations can differ. Use `man ls`, `man readlink`, `man findmnt` or the installed tool's help to check availability. Missing tools are not a reason to install software on your main system.

### 9.2 Inspect known directory entries

Predict which entries are actual directories, possible symlinks or possibly absent.

```bash
ls -ld / /bin /etc /var /home /opt /tmp /usr /run /boot
```

`-l` asks for detailed metadata. `-d` asks for the named directory entry itself rather than listing its contents. The operands are the exact paths to inspect; they contain no wildcard. This command is read-only and normally needs no elevated privilege.

**Illustrative excerpt (not your system's output):**

```text
drwxr-xr-x  1 root root 4096 Jan  1 10:00 /etc
lrwxrwxrwx  1 root root    7 Jan  1 10:00 /bin -> usr/bin
drwxrwxrwt  1 root root 4096 Jan  1 10:00 /tmp
```

The leading `d` represents a directory, `l` a symbolic link; `->` shows the link target. Owner/group and mode fields describe metadata, not a complete effective-access decision. The displayed size of a directory is not the total size of its contents. Permission bit calculations and special bits (including `t`) are taught in SC02; do not change them here.

GNU `ls` exits with 0 for success, 1 for minor problems, or 2 for serious problems such as failure to access an explicitly named operand. Capture the status immediately after a command if required:

```bash
ls -ld /bin
printf 'status=%s\n' "$?"
```

If a multiple-path command reports errors but prints some entries, keep the successful observations and identify the missing or denied paths. Do not treat partial output as a complete inventory.

Inspect additional known entries, one at a time if necessary:

```bash
ls -ld /sbin /lib /media /mnt /srv /proc /sys /dev /root
ls -ld /usr/bin /usr/lib /usr/local /usr/share
ls -ld /var/lib /var/log /var/cache /var/spool /var/tmp
```

The purpose is to inspect metadata, not file contents. An absent or restricted entry is a valid observation; never use sudo to make the table complete.

### 9.3 Investigate a compatibility link

```bash
readlink /bin
printf 'status=%s\n' "$?"
```

Illustrative successful output: `usr/bin`, with status 0. With GNU `readlink` in ordinary link-reading mode, a non-link produces no target and a nonzero status. A failure can also reflect missing or inaccessible paths; distinguish those using the preceding metadata inspection. A non-link `/bin` is not inherently incorrect.

If `/bin` is a link and your installed tool supports canonicalization:

```bash
readlink -f /bin
```

This resolves link components to a canonical path when possible. It does not by itself prove the path is accessible for all purposes. Compare the raw and canonical targets. Do not replace the link.

### 9.4 Identify containing mounts

```bash
findmnt --target / -o TARGET,SOURCE,FSTYPE
findmnt --target /home -o TARGET,SOURCE,FSTYPE
findmnt --target /proc -o TARGET,SOURCE,FSTYPE
```

Use only accessible, known-local paths. If `/home` is absent, not known to be local, or suspected to be on an unavailable network filesystem, skip that query and record why. Apply the same rule to any other path; a metadata lookup can itself block on an unhealthy remote filesystem.

`--target PATH` identifies the filesystem containing the path. `-o` selects explicit columns; `TARGET` is mount location, `SOURCE` describes the mount source, and `FSTYPE` is the filesystem type. The source is not necessarily a block-device path. `findmnt` is observational; it does not mount anything.

For a direct mount-point check:

```bash
findmnt --mountpoint /home -o TARGET,SOURCE,FSTYPE
printf 'status=%s\n' "$?"
```

This looks for an exact mount point rather than the containing mount. An unsuccessful result is not by itself proof of absence: check errors, path existence and the available mount view. In ordinary cases `findmnt` returns 0 when a result is displayed and 1 for errors or no matching filesystem.

**Illustrative output from a hypothetical VM:**

```text
TARGET SOURCE    FSTYPE
/      /dev/vda1 ext4

TARGET SOURCE    FSTYPE
/home  /dev/vdb1 xfs

TARGET SOURCE FSTYPE
/proc  proc   proc
```

If `/home` is on the root filesystem instead, the `--target /home` result may show `TARGET /`. A container may show `overlay` for `/`. Both can be valid. Compare the observed containing mount with the exact mount-point query; neither establishes the physical-device architecture without further inventory.

If `findmnt` is unavailable, use a supplied or instructor-provided mount table for a conceptual exercise. Mark live mount inspection pending; do not infer a mount from `ls` output.

### 9.5 Record and verify

Complete a local observation table for `/bin`, `/etc`, `/home`, `/var`, `/tmp`, `/run`, `/proc` and `/usr`.

| Path | Predicted purpose | Observed entry type or limitation | Containing mount / source type | Interpretation |
|---|---|---|---|---|
| `/bin` | Your prediction | Your observation | Your observation | Your reasoning |
| Other paths | ... | ... | ... | ... |

Extend the safe `findmnt --target` pattern only to known, accessible local paths. Compare your predicted roles with actual directory metadata and mount results. Distinguish documented conventions, illustrative examples and your actual observations. Do not include real identifiers or private paths in a public report.

For each result, record the environment, tool version (if available using `ls --version` and `findmnt --version`), command, status, observed result, independent comparison, and any discrepancy. The independent comparison for links is the metadata entry versus link target; for mounts it is containing-mount versus exact-mount query. These checks test different properties and are not proof of underlying physical devices.

No system changes were required. End the lab by closing the shell or returning to your usual approved workspace. Remove nothing from system directories; retain only redacted notes if desired.

## 10. Platform compatibility and diagnosis

| Environment | What to expect and verify |
|---|---|
| Native Linux | Distribution and local administrator determine layout; verify paths and mounts |
| Disposable VM | Inspect guest paths; guest devices can be virtual, not physical host disks |
| WSL 2 | Linux distribution tree plus possible Windows drive mounts such as `/mnt/c`; use approved Linux-native home, do not inspect Windows host data for this lesson |
| Container | Minimal directory set, overlay or bind mounts, separate namespace; may lack `/boot` content, `findmnt` or system utilities |
| Cloud VM | Guest may use virtual block/network-backed storage; mount source does not prove provider-level failure domain |

The most common diagnostic mistakes are:

| Observation | Incorrect conclusion | Safer next step |
|---|---|---|
| `/bin` points into `/usr` | Linux is broken | Compare link target and distribution conventions |
| `/home` exists | It is a separate disk | Inspect containing mount; check exact mount point |
| `/boot` empty in container | Host cannot boot | Identify the current environment |
| `/tmp` contains a file | It survives reboot | Treat it as temporary unless policy explicitly guarantees retention |
| `ls -ld /root` succeeds | I can enter or read root's files | Metadata visibility is not content authorization |
| Log file missing under `/var/log` | Application never logged | Check documented log destination later |
| Permission denied | Run everything with sudo | Record failure and verify authorization first |

A practical troubleshooting sequence is: identify environment → predict path purpose → inspect metadata → check link resolution where relevant → identify containing mount → compare with expected architecture → stop or escalate if the discrepancy is material. No repair is required for this lesson.

## 11. Independent exercises (attempt without a supplied solution)

1. Draw the visible hierarchy from memory, including the required top-level directories, and annotate the roles of `/usr` and `/var` subdirectories.
2. Explain how a program at a legacy `/bin` path might resolve into `/usr`. Inspect your own environment and explain whether the example applies.
3. Create a **paper design** for a small engineering workspace containing source scripts, a synthetic dataset, model outputs, non-secret configuration, logs and scratch data. Select suitable locations for personal development and an administrator-provisioned service deployment. Justify persistence, ownership boundaries and backup requirements. Do not create system directories.
4. Compare the mount containing `/home` with the root mount. Explain what the comparison establishes and what it cannot establish about physical storage.
5. Investigate an illustrative incident: the deployment contract requires an independent model-data mount, but the containing mount is `/`. Describe your safe go/no-go decision, evidence needed and escalation path.
6. Explain why the hierarchy's names alone cannot establish permissions, data durability or recoverability.

For each exercise, provide your reasoning before consulting references. Where live tools are unavailable, mark the exercise as simulated and repeat the observation in an admitted environment later.

## 12. Mastery gate and downstream handoff

You may mark conceptual readiness for the next lesson only after explaining the following without relying on memorized definitions:

- The three meanings of root.
- The role of every directory in the conceptual diagram, including differences between installed software, configuration, persistent state and temporary runtime data.
- Why FHS is a convention and why observed systems differ.
- The relationship between `/bin`, symbolic links and merged `/usr`.
- Why a directory, mount point, filesystem and physical device are different concepts.
- Why `/tmp` cannot serve as a reliable backup and why system paths must not be modified during this investigation.

For practical readiness, supply an annotated map, at least one actual directory observation, a link observation (or verified non-link), a containing-mount comparison, exit statuses, limitations, and an independently reasoned location-design exercise. Demonstrate safe normal-user operation and no unauthorized changes. A conceptual substitute does not satisfy a blocked live requirement. If any criterion is missing, revisit the relevant section and attempt a different example.

The immediate next lesson, [02 — proc, sys, dev and virtual filesystems](02-proc-sys-dev-and-virtual-filesystems.md), expands the distinction between stored files and kernel-provided interfaces. [03 — File types, inodes, links and directory entries](03-file-types-inodes-links-and-directory-entries.md) develops the object model. Lessons 11 and 12 introduce scoped searching, and [Lab 01](../Labs/01-filesystem-map-and-inode-inspection.md) integrates the observations. Later storage, service and security subcategories build on this map. Links refer to the scheduled curriculum files; they may not yet have been authored.

**Key principle:** inspect the actual environment before making an administrative decision. Directory conventions help you form a hypothesis; metadata, mount information, authorization and independent verification determine what is true on the system.
