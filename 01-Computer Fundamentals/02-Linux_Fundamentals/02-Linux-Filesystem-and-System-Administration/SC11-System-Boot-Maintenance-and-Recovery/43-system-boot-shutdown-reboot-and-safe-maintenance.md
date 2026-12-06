# 43 — System Boot, Shutdown, Reboot and Safe Maintenance

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC11-System-Boot-Maintenance-and-Recovery/`  
**File:** `43-system-boot-shutdown-reboot-and-safe-maintenance.md`  
**Scheduled position:** 46/70 (original lesson number 43)  
**Suggested active study:** 2–3 hours plus independent practice (proposed).

> **Safety contract:** Read-only inspection of your authorized environment is permitted. All actual system reboot or power-state changes are class H operations and require an explicitly authorized, recoverable disposable Linux VM, an independent backup and a working hypervisor console. Never reboot, shut down, suspend or force-reset your primary system, WSL instance, container host, shared training server or production system for this lesson. Do not change the bootloader, firmware, kernel command line, default target, fstab, security policies or real services. No live reboot is needed for the guided synthetic exercise. A script or checklist can advise a human; it must not autonomously trigger a power-state change. Stop on ambiguous identity, unknown workload, missing recovery access, unverified backup, pending write, failed health check or missing approval.

## 1. Purpose, prerequisites and outcomes

Imagine a Linux machine used to prepare datasets and train models. A security update has installed a new kernel, but a training job is still saving a checkpoint. Restarting the machine immediately might interrupt that write, disconnect remote users and cause the next boot to fail if the dataset disk is unavailable. Conversely, indefinitely postponing an important patch may leave a known vulnerability unresolved. Safe administration means understanding both the machinery of boot and the operational decision of when and how to stop and restart it.

A system reboot is not simply a bigger version of restarting an application. It normally changes the kernel lifetime, terminates all ordinary application processes in that operating system, interrupts network sessions and re-establishes hardware and storage interfaces. It has a larger failure domain than restarting one service. The goal of this lesson is to reason about that boundary, gather evidence, plan a controlled maintenance operation and establish that the system is usable afterward. Do not learn by breaking a machine.

### 1.1 Reuse prerequisite knowledge

| Curriculum reference | Reuse here |
|---|---|
| Stage 0 `07-Motherboard-Buses-Devices-and-System-Boot/` | Firmware, boot device, bootloader and hardware initialization. Do not repeat firmware configuration. |
| Stage 0 OS, storage, filesystems and virtualization; Module 01 Bash, streams, exit status, process/job control | Process lifetime, cache vs persistence, terminal sessions, signals, isolated VM, reliable script execution. |
| [Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [mounts and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Confirm expected filesystem and mount before data access; no mount changes here. |
| [Filesystem recovery](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Distinguish clean shutdown, crash consistency and application consistency. |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization versus ability; no blanket administrative shell. |
| [OS patching](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Installed versus running versions, reviewed maintenance window and rollback. |
| [Services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [lifecycle](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [journals](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [retention](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md), [custom units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Service dependency, activation, status, functional checks and bounded log inspection. |
| [Cron](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md), [timers](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md), [system time](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | Workload admission, missed schedules, timestamp correlation. |
| [Cgroups and namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | A container process namespace is not a separate machine boot. |
| [Secret hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [encryption](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | Recovery authentication and protection of unlock material. |
| [Verified backup](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [rsync](../SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | Capture a consistent recovery point and verify an independent restore. |

Entry check: identify host versus guest, explain PID and exit status, show a bounded local file operation, distinguish start from enable, and describe why a backup needs a restore test. Retrieve the original stage admission and mastery records. If missing, revise upstream topics; their filenames alone are not proof that you have mastered them.

### 1.2 Learning outcomes

After studying and practising, you should be able to:

1. Trace a conventional Linux boot from firmware through loader, kernel, optional early userspace, real root filesystem and service manager.
2. Distinguish power on, boot, login, application readiness, shutdown, halt, poweroff, reboot, suspend and service restart.
3. Explain graceful termination, stop ordering, pending writes and the limits of durability guarantees.
4. Interpret `uname -r`, process 1, uptime, systemd state, boot history, target, failed-unit, mount and time observations within their visibility boundaries.
5. Create a maintenance plan with ownership, impact, a window, backup, recovery console, workload drain, decision gates and rollback triggers.
6. Independently verify expected kernel and boot evidence, required mounts, service functionality, data integrity, scheduler behavior and security after maintenance.
7. Explain why a command's successful return or successful SSH login is insufficient evidence of recovery.
8. Choose a safe diagnostic next step when startup, service readiness or data recovery fails without forcing a restart or weakening protections.

**Study sequence:** Read §§2–6, predict outcomes, perform §7's bounded observation and synthetic gates, solve §8 incidents, attempt §11 independently and record §12 evidence. A live reboot competency remains pending until an admitted guest exercise actually succeeds.

**Evidence convention:** D = documented behavior, subject to installed version; I = illustrative configuration, expected output or calculation; S = synthetic incident or simulation; E = your own observed execution in an identified environment; P = pending. Unless marked as your own E record, all displayed output is illustrative. Do not copy examples into the observation column.

## 2. Boot architecture: how Linux becomes a usable system

### 2.1 The meaning of a boot

Bootstrapping means moving from a small initial execution environment to a complete operating system. At power on, ordinary application processes are not yet running. Firmware selects a boot path; executable kernel code is loaded into memory and begins managing hardware and memory. Early userspace may discover and assemble storage, after which the real userspace init process starts services. A boot is complete for the business only when the intended workload can safely operate.

A reset does not necessarily mean removal of electrical power. A warm reboot may keep some device state; a cold start may follow a complete power cycle. VM power events are mediated by the hypervisor; they are not identical to cycling the physical machine. Some systems boot directly from firmware or use network boot. The sequence below is a conventional local Linux path, not the only valid sequence.

```text
Power on or normal reset
  |
  v
Firmware (UEFI or legacy BIOS)
  |  initialize enough hardware; select boot entry/device
  v
Boot loader (for example GRUB or systemd-boot)
  |  select kernel, boot parameters, optional initramfs
  v
Linux kernel
  |  establish memory, scheduler, drivers, virtual filesystems
  v
Early userspace (initramfs, if used)
  |  discover root device; unlock/assemble storage as needed
  v
Real root filesystem available
  |  transition to intended userspace root and init
  v
PID 1 / systemd on a systemd distribution
  |  dependency-driven units, mounts, services, targets
  v
Login or network access + workload-specific acceptance checks
```

### 2.2 Firmware and boot selection

Firmware is software associated with the platform, not a normal Linux daemon. It provides the initial execution environment and enough hardware support to find a boot program. Legacy BIOS systems and UEFI systems use different boot mechanisms. A UEFI setup commonly stores boot entries referencing EFI executables on an EFI System Partition (ESP). The ESP is not necessarily the same as the root filesystem, nor is `/boot` necessarily a separate disk.

Secure Boot, where enabled and properly configured, checks parts of the executable boot chain against a configured trust policy. It does not guarantee that every installed application, configuration or file is safe. An inability to boot after an update may relate to signatures, firmware settings, missing boot entries or device availability; do not disable verification as a troubleshooting shortcut.

In a VM, virtual firmware and virtual storage provide an equivalent logical starting point. A container starts a process using a kernel already running outside its own workload namespace. A WSL distribution may start inside a managed Linux VM rather than through its own conventional firmware and disk boot sequence. Reuse Stage 0's diagram rather than assuming the current shell reveals every layer.

### 2.3 Bootloader, kernel image and kernel parameters

The loader locates a kernel image, chooses the configured entry and supplies command-line parameters. It may also load an initial RAM filesystem image. GRUB and systemd-boot are examples, not universal requirements; a suitably configured firmware can load a kernel directly. Kernel command-line arguments can describe the root filesystem, logging settings and other boot behavior. Do not edit or publish raw command lines; they may reveal sensitive identifiers, internal locations or even improperly supplied secrets.

The kernel begins execution and initializes essential operating-system facilities: virtual memory, interrupt handling, device discovery, process scheduling, driver support and filesystem infrastructure. Many devices become usable only after drivers and userspace initialization complete. A kernel image stored on disk is inert until selected and loaded. Therefore, `uname -r` identifies the currently running kernel release, not the newest package installed on the disk. An update can install a kernel and modules while old processes and the old kernel continue to run until an appropriate transition occurs. Do not compare arbitrary version strings lexicographically to determine security status; use distribution-specific package and security metadata.

### 2.4 Initrd and initramfs

The initial RAM disk (historical initrd) is conceptually a temporary early boot filesystem. Modern initramfs is typically a cpio archive unpacked into the kernel's initial root filesystem. The bootloader/firmware may place the image into memory; the kernel interprets its format. The name of an image file may still contain `initrd` even when its format is initramfs. The exact construction depends on the distribution and boot stack.

Why is early userspace useful? The kernel may need additional storage drivers, device discovery, an encrypted-volume unlock, LVM assembly or network storage access before it can locate the real root filesystem. These steps are difficult to express as a single fixed kernel configuration. Early userspace can carry the tools needed for those tasks. It is not an independent data backup and is not the same as swap.

```text
Kernel starts
  +-- rootfs / early userspace
      +-- storage drivers and discovery
      +-- find intended root device
      +-- optional LUKS unlock / LVM assembly
      +-- mount intended root filesystem
      +-- hand off to real userspace init
```

The actual root must be reachable and compatible with the selected kernel. A mismatch between a kernel and its required modules, a missing disk, an inaccessible key or a misidentified root can stop the process before ordinary services exist. In some systems early userspace uses systemd itself; in others it runs another init program or scripts. Some configurations boot directly without a separate external initramfs. Exact switch-root implementation varies. Do not attempt to rebuild initramfs, modify root parameters or repair an encrypted volume in this lesson.

### 2.5 PID 1 and service initialization

After the real root is ready, the normal init process manages the userspace lifecycle. On systemd systems this is the system manager at PID 1 in the initial operating system PID namespace. PID 1 has special signal and lifecycle behavior; parentless processes may be adopted by PID 1 or an appropriate child subreaper. In a container the visible PID 1 may instead be a supervisor, minimal init or application. Seeing PID 1 is not proof of control over the physical host.

Systemd processes a unit dependency graph. Units describe services, mounts, sockets, timers and other resources. Ordering and requirement dependencies are related but distinct: ordering alone does not automatically cause another unit to start, and a requirement relationship does not always impose ordering. Several independent units can initialize concurrently. `default.target` is normally an alias for the selected normal boot target; commonly `multi-user.target` for non-graphical operation or `graphical.target` for a graphical login environment. Some machines use another target. A target is a grouping and synchronization abstraction, not a script of strictly sequential commands. Detailed target switching and recovery are intentionally deferred to File 50.

```text
                  sysinit / basic initialization
                      /              \
             local prerequisites     independent services
                    |                     |
               data mount             logging / sockets
                    |                     |
               application  <----  required dependencies
                      \              /
                     intended target / workload checks
```

This drawing is illustrative: actual dependencies differ per unit. A target reaching active status does not mean every optional unit succeeded. A service may have entered active state before it can answer a real request. A login prompt proves only that enough of the login path works. The operator must define the functional readiness test.

### 2.6 Distinguishing startup states

| State | What it establishes | What it does not establish |
|---|---|---|
| Firmware screen | Platform has begun initialization | Linux kernel has loaded |
| Bootloader menu | Boot program can present entries | Selected kernel and root filesystem work |
| Kernel messages | At least some kernel code runs | Root mount and userspace are ready |
| Early userspace prompt | Early boot environment may be available | Normal installed root is usable |
| System manager reachable | Some userspace management is operating | All application dependencies healthy |
| Login/SSH succeeds | That access path works | Required data volume and business service ready |
| Application functional acceptance | Specific agreed request and data checks succeeded | Every unrelated service is healthy or no future failure is possible |

If a failure occurs before journal collection is initialized, the relevant evidence may be in a hypervisor console, firmware screen or other authorized diagnostic channel. A missing journal record cannot prove that a boot stage never ran. Never force a reboot just to reproduce a failure on a real machine.

## 3. Shutdown, restart and the operating-system lifecycle

### 3.1 Different operations and blast radius

| Operation | Typical effect | Important distinction |
|---|---|---|
| Logout | Ends a login session and possibly associated processes according to policy | OS remains running; a background job may or may not survive. |
| Service reload | Requests application-specific configuration refresh if supported | Not a full stop/start; behavior depends on service. |
| Service restart | Stops and starts the selected service | Running kernel usually unchanged; dependent clients can be interrupted. |
| Normal reboot | Terminates OS workloads and starts another boot | Often loads selected kernel; not automatically a full power cycle. |
| Halt | Stops OS execution according to platform support | May leave machine powered electrically. |
| Poweroff | Requests platform/VM power-off state after orderly shutdown | Requires later start by appropriate control. |
| Suspend | Pauses execution, normally retaining RAM with power | Not a patch reboot; can interrupt connections. |
| Hibernate | Saves memory image to configured persistent storage, powers down or enters platform state, later resumes | Configuration, encryption and hardware matter; not a clean new boot by definition. |
| Container restart | Stops and starts a container workload | Typically shares the already running kernel. |
| Userspace-only soft reboot / kexec | Specialized transition, not conventional full firmware boot | May preserve kernel or skip firmware stages; do not use here. |

A kernel update generally requires a new kernel to be selected and loaded to make the new running kernel visible, though distribution-approved live patching can address some fixes without a normal reboot. A service restart can make a new application binary or library mapping active but cannot by itself change the running kernel. Check provider/distribution guidance, not just a reboot indicator file copied from another distribution.

### 3.2 What a graceful shutdown tries to accomplish

A graceful shutdown coordinates work rather than abruptly removing power. There are two cooperating levels:

1. **Application-level drain:** stop accepting new work; finish, checkpoint or safely abort outstanding jobs; commit transactions through the application's supported mechanism; ensure writers are not continuing to mutate captured data.
2. **Operating-system shutdown:** after authorization, the manager starts a shutdown transaction, stops units according to their dependencies and policy, terminates remaining processes as needed, unmounts or remounts filesystems where appropriate, releases storage resources and invokes the final platform reboot or poweroff operation.

Typical systemd stop behavior sends a termination signal such as SIGTERM after relevant stop commands, giving the application an opportunity to finish. Configured timeout and kill policy may cause escalation to SIGKILL if a process fails to exit. SIGTERM is a request an application can handle or ignore; SIGKILL cannot be caught by ordinary userspace handlers. Do not send either signal to unrelated jobs for practice. Do not change service timeout settings to conceal an application failure. Correct handling depends on the particular unit and application.

In systemd's late shutdown phase, the manager transitions to a simpler shutdown implementation that attempts to release remaining resources even when normal units are no longer present. Depending on the distribution, an exitrd environment may help detach root storage. Device faults and busy filesystems can prevent expected completion. An orderly request is not a guarantee of an orderly outcome.

```text
Authorized maintenance window
  -> drain application admission and scheduled work
  -> verify checkpoints, transactions and backup
  -> approved manager shutdown transaction
  -> stop units / terminate remaining processes
  -> flush writes, unmount/release storage as possible
  -> final platform transition
  -> if reboot: new boot sequence and independent acceptance
```

### 3.3 Graceful shutdown versus data durability

Consider a model checkpoint. An application may hold data in its own buffer, then write to the operating-system page cache. The filesystem and underlying storage handle persistence. Successful shell output or a closed file does not prove that every byte and required metadata have survived a power failure. A shutdown usually performs coordinated flushing and unmount attempts, but an application may have exited before committing its entire transaction or a drive may fail. Filesystem journal replay can repair structural consistency without recovering an incomplete application checkpoint.

Recall lesson 18: explicit persistence operations such as `fsync` have a defined scope and errors; a newly created name may also need directory persistence. A global `sync` is not an application-aware backup or transaction commit. Do not call it on a shared host just to demonstrate shutdown. A validated application checkpoint and an independently recoverable generation are separate evidence. For a database use its supported quiesce/export/consistent snapshot procedure rather than copying open database files indiscriminately.

### 3.4 Shutdown scheduling and blockers

On many systemd distributions a shutdown request can be immediate or scheduled using compatibility utilities. A scheduled request may warn logged-in users and restrict new logins near the scheduled time. A notification is not authorization, and a scheduled shutdown can run after an operator forgets about it. Cancellation applies to a pending request, not necessarily a shutdown already under way. Multiple administrators may hold independent responsibilities; cancel only a request you own or have explicit authority to cancel. Do not use a real schedule to practise.

Inhibitor locks are a mechanism by which applications can request shutdown/sleep blocking or delay through the platform's policy. An inhibitor can indicate unsaved state or active work, but its absence does not prove that all jobs are safe. Behavior depends on the inhibitor type, authorization, manager version and request path. Do not override a blocker to make a test pass. Ask the workload owner to resolve it or reschedule. Also remember that `tmux`, `screen`, `nohup` and ordinary background execution can help with disconnects but do not preserve a running process across an OS reboot.

### 3.5 Command-reference table (D/I; read-only and non-executable examples separated)

**R: observational only.** In an admitted guest use these commands one at a time after checking the installed help. Some show sensitive information or need permission. Do not export raw output. The absence of an interface is a compatibility observation, not a reason to use sudo.

| Command | Purpose and interpretation | Caution / status |
|---|---|---|
| `uname -r` | Running kernel release | Status 0 for successful query; not newest installed kernel. |
| `ps -p 1 -o comm=` | Visible PID 1 command name | Namespace-specific, not a proof of guest identity. |
| `cat /proc/uptime` | Two values: elapsed uptime seconds and aggregate idle time | Idle time can exceed elapsed on multiprocessor systems; virtualization can alter scope. |
| `uptime` | Human-readable uptime, login-count/load summary where supported | Not CPU utilization or complete workload inventory. |
| `who` / `w` | Session visibility; `w` can include command details | Authorized guest only, redact; absence of sessions does not rule out services, timers, detached jobs. |
| `systemctl get-default` | Configured default target name | May be read from disk without a live bus on some versions; does not establish running target or live manager. |
| `systemctl is-system-running` | Overall manager state (running, degraded, starting, maintenance, etc.) | Nonzero can be meaningful state or query failure; inspect output and local version. |
| `systemctl --failed --no-pager` | List failed units | Empty list doesn't prove functionality; inspect authorized unit separately. |
| `systemctl status lab-example.service --no-pager` | Status of dedicated approved lab service only | Human status may include log lines, exit code differs with unit state; only if such service exists. |
| `systemctl is-active lab-example.service` | Query active state | Status 0 if specified unit is active for normal single-unit query; active not health, oneshot can successfully finish inactive. |
| `systemctl list-timers --all --no-pager` | Inventory visible timer units | Read-only on approved guest; not all schedulers or all future workload arrivals. |
| `systemd-inhibit --list` | List visible inhibitors | Manager/logind-dependent; lack of output is not complete clearance. |
| `journalctl --list-boots --no-pager` | Retained boot IDs, relative indices and first/last record times | Retention/permissions determine coverage. |
| `journalctl -b -n 30 --no-pager` | Bounded current-boot journal | Inspect only authorized lab logs; redaction before sharing. |
| `journalctl -b -1 -p warning -n 30 --no-pager` | Bounded retained previous-boot warning-or-more-severe records | Previous boot may be unavailable; priority filtering omits useful info. |
| `journalctl -b -u lab-example.service -n 20 --no-pager` | Filter authorized service logs in current boot | Status/log evidence is not functional output. |
| `systemd-analyze time` | Report recorded startup time phases | Does not represent complete application readiness, available phases vary. |
| `systemd-analyze critical-chain` | Inspect time-critical activation chain | Concurrent jobs and units without activation timing can make output incomplete. |
| `findmnt --target . -o TARGET,FSTYPE,OPTIONS` | Determine mount containing the current directory | Mount namespace scope; check expected identity locally, not just type. |
| `df -h .` and `df -i .` | Check blocks and inodes on the selected mounted filesystem | Free capacity on wrong mount is irrelevant. |
| `date -u '+%Y-%m-%dT%H:%M:%SZ'` | UTC timestamp representation | Current clock may be inaccurate; confirm synchronization separately. |
| `timedatectl status` | Time/timezone and synchronization state when manager is supported | Not direct proof of exact clock error; consult lesson 33. |

When recording a command status, capture it immediately (e.g. `rc=$?`). A later `printf` or pipeline can overwrite the relevant status. Nonzero is evidence to interpret, not a universal instruction to retry with higher privileges. Do not collect every service, path, boot parameter, session or private log on a production host.

**H: high-impact state-changing commands. The following are text-only command references, NOT an execution block.** They are included to recognize syntax and select a documented procedure. Do not run any of them on your normal machine, WSL, container or shared server. Only an authorized instructor/operator may select the normal guest control in the admitted VM exercise in §7.6 after the full gate passes.

| Syntax (illustrative, systemd implementation) | Typical meaning | Privilege and risk |
|---|---|---|
| `systemctl reboot` | Request normal reboot | Requires applicable authorization, may return once queued, not proof reboot completed. |
| `systemctl poweroff` | Request orderly shutdown and poweroff | Disconnects workloads; guest restart may need hypervisor. |
| `systemctl halt` | Request orderly halt | Machine may remain powered; not equivalent to poweroff. |
| `shutdown -r +10` | Request reboot after ten minutes | Persistent pending action until execution/cancellation; time/behavior implementation-dependent. |
| `shutdown -P now` | Request immediate poweroff | Same high-impact stop rules. |
| `shutdown -c` | Cancel an authorized pending scheduled shutdown | Not a rollback of an already completed reboot or guaranteed cancellation of an active transaction. |
| `reboot`, `poweroff`, `halt` | Compatibility commands, often delegated to service manager | Exact semantics differ across init implementations; check local manual. |

Normal systemd reboot requests may be affected by specialized configured next-root or kexec mechanisms in newer versions. The exercise requires a conventional VM restart path verified by the operator, not a soft reboot or kexec. Never use force flags, repeated force, inhibitor overrides, direct reboot syscalls, magic SysRq, reset switches or virtual power cuts to bypass ordinary shutdown. Do not start shutdown targets directly or call `systemctl isolate` here. Shutdown syntax is provided as recognition knowledge; the guided exercise uses no shutdown command at all.

## 4. Boot and maintenance observations: from output to evidence

### 4.1 Running kernel vs installed package

A baseline record might look like the following **I**:

```text
running release before: 6.1.0-lab-old
approved expected running release: 6.1.0-lab-new
installed kernel package: new image present (distribution query)
boot entry selection: operator confirmed expected entry
```

The strings are invented for teaching. On a Debian-family guest, an approved query of installed kernel-image packages can identify package records; on RPM distributions query the installed kernel package set according to release-specific packaging. Do not assume the package version string is identical to `uname -r`, that image files are bootable, or that selecting the newest-looking string is correct. Use the approved exact expected running release obtained from the distribution/update plan. Running an older kernel after reboot might reflect a configured fallback, unchanged selection, boot failure with automatic recovery or a different environment. Verify the observed boot and investigate rather than installing again immediately.

### 4.2 Uptime, boot ID and journal history

The boot ID exposed by `/proc/sys/kernel/random/boot_id` on ordinary Linux systems is a kernel boot identifier. Record it locally before and after a planned normal guest reboot, then compare for equality without publishing actual IDs. A changed identifier in the same verified guest is useful evidence of a new boot. It does not establish that the correct kernel loaded or the correct workload is functional. Containers or managed environments may present inherited or virtualized identifiers. A new terminal or service restart alone does not normally change the guest's kernel boot ID. A soft reboot can replace userspace without changing the kernel lifetime. Always identify the exact environment before interpreting the evidence.

`/proc/uptime` reports elapsed seconds since boot (including suspend as documented) and aggregate idle time. It is not a reliable measurement of application availability. A much lower uptime is consistent with a new boot, but alone is not conclusive across namespaces, migration, different guests or timekeeping differences. `journalctl --list-boots` shows boot records retained and visible to the caller; the last timestamp of a journal is not necessarily the actual poweroff timestamp. Use current `-b` and previous `-b -1` only when the corresponding boot exists. If the journal is volatile, previous records can be missing. Obtain console and independent application evidence.

### 4.3 Boot timing and dependency reasoning

Systemd may report firmware, loader, kernel, initrd and userspace timing if the platform provides the necessary data. Example **I**: firmware 4 s + loader 2 s + kernel/initramfs 6 s + userspace 8 s = 20 s recorded boot path. If readiness probes complete 15 s later, application readiness occurred about 35 s after the starting reference (assuming the intervals share a consistent timeline). The boot analyzer's measure of startup does not wait for every background task or application transaction.

For concurrent units, do not add the `blame` list. Imagine prerequisite A takes 4 s and independent B takes 7 s, then C requires both and takes 3 s. Ignoring overhead, the critical completion time is `max(4,7)+3 = 10 s`, not `4+7+3 = 14 s`. Some dependencies do not have measured activation intervals, so `critical-chain` is a diagnostic hint, not a complete performance profile. Detailed performance investigation belongs to Module 05.

### 4.4 Worked recovery gate: a service can be active but wrong

**S:** The intended dataset mount should expose a verified schema and manifest. A reboot succeeds and the API service is active. However, the dataset mount failed; the path now refers to an ordinary directory on the root filesystem. The application is returning an empty dataset as if it were valid.

Observe the dependency: storage availability precedes application input validity. `df` might show ample space, but on the root filesystem instead of the approved data volume. Check expected mount identity via `findmnt`, compare the trusted manifest and run a known functional request. Keep the service out of normal admission until those checks pass. Do not write into the exposed directory or use `mount -a` as a speculative fix. If the mount cannot be safely restored, use the approved recovery plan and escalate. File 50 handles boot recovery more deeply; this lesson defines the safety decision.

## 5. Planned maintenance: a reproducible operational process

### 5.1 Preparation and change record

A maintenance window is an approved period in which specified service degradation or downtime may occur. It is not permission to perform unrelated changes. An operator must know what is affected, why the change is needed, who authorized it and how to recover. The following table is a template to fill with your own verified evidence, not a claim about your system.

| Gate | Required record | Stop condition |
|---|---|---|
| Purpose and owner | Exact change, workload owner, operator, reviewer, urgency and scope | Unclear owner or authorization |
| Target identity | VM in hypervisor inventory, guest release, expected disk topology, recovery console | Wrong machine, host share, ambiguous resource |
| Impact | Active services, scheduled jobs, users, remote access and downstream consumers | Unknown active jobs or unacceptable downtime |
| Baseline | Running kernel, target, expected mounts, service tests, data digest, UTC time and local boot ID | Pre-existing unexplained failure |
| Recovery readiness | Tested console and credentials available through approved means; snapshot and independently verified backup | Cannot restore or access guest if network fails |
| Change plan | Approved action, exact version expectation, maintenance time, rollback deadline, notification plan | Unreviewed command, unsupported version or conflicting work |
| Workload drain | No new admission; checkpoint verified; owners confirm outstanding jobs finished or recoverable | Unsafe write, active unapproved task or unresolved inhibitor |
| Resources | Enough free disk/inodes and appropriate host snapshot capacity | Insufficient space or thin-provisioned host risk |
| Post-boot acceptance | Expected boot and kernel; required mounts; service state and functional checks; data, time and security | Any required check fails or evidence missing |

Use a separate console session to recover from network disconnection. Test that it reaches the correct guest before maintenance. Have a second responsible reviewer where the risk demands it. Do not store recovery passphrases, actual API keys or private key material in the runbook. Never assume that a snapshot contains separately attached disks, externally managed databases or network storage. A snapshot and independent backup solve different problems. Preserve both according to the policy and verify recoverability before change.

### 5.2 Inspect workloads and drain work

A user session inventory is only one signal. Services, background jobs, timers, cron tasks, queued jobs and workers may be running even with no interactive logins. A detached `tmux` process might have an important training job. The process owner, workload scheduler or application must confirm readiness; a command such as `who` cannot prove absence of work. Scope any process-list inspection to the authorized environment, and avoid dumping command arguments containing credentials.

For a planned data or model workload, a simple application-level protocol is:

- Stop new job admission through the application's authorized control; tell upstream producers where to queue or retry.
- Wait for a bounded set of existing jobs to finish or invoke their supported checkpoint mechanism. Do not arbitrarily kill a process saving a model.
- Verify the checkpoint's completeness and compatibility, expected metadata, manifest and a small supported restore or resume test. A checksum alone cannot prove resume semantics.
- Record which scheduled jobs are paused, and which missed runs are expected to be skipped or caught up. Cron commonly does not replay missed invocations; systemd calendar timers with persistence can trigger a catch-up activation, not guaranteed per missed run.
- Stop only authorized workloads using the agreed operation, preserve incident evidence and confirm no writes remain to the protected dataset.

The exact stop and resume mechanisms belong to each application. Do not invent a generic drain command or disable real cron, timers or systemd services for this exercise. If an owner cannot confirm readiness, the maintenance is not ready.

### 5.3 Downtime, capacity and recovery calculations

These are **I** calculations. Record your assumptions, units and measurement boundaries.

**Example 1 — maintenance budget.** An approved 30-minute window includes a 5-minute drain, 4-minute change preparation, 3-minute reboot, 8-minute validation and 6-minute recovery reserve. Planned use is `5+4+3+8+6 = 26 minutes`, leaving 4 minutes of slack. The reserve is not available for extra features. If the change preparation unexpectedly takes 10 minutes, the planned total becomes 32 minutes. Do not simply proceed; ask the owner to revise the plan or abort before the recovery reserve is consumed.

**Example 2 — RPO and RTO.** Last verified consistent recovery point is 01:00 UTC, a failure occurs at 01:12, and validated service returns at 01:37. Possible recovery-point loss is 12 minutes if recovery uses that backup and no later replay exists. Elapsed recovery time is 25 minutes. If RPO target is 15 minutes and RTO is 20 minutes, the modeled RPO passes but RTO misses by 5 minutes. A normal maintenance window is not always the same as disaster RTO. The recovery reference may be a planned outage start or incident detection, depending on policy; define it.

**Example 3 — availability.** With 30 days of continuous service (43,200 minutes), one fully unavailable 12-minute maintenance interval and no other downtime, measured availability is `(43200-12)/43200 × 100 = 99.972222...%`. A 99.95% target permits 21.6 minutes under that simple definition. Remaining allowance is 9.6 minutes. Real service-level objectives may exclude agreed planned maintenance or count good requests rather than minutes; do not claim compliance without the actual policy and measurements.

**Example 4 — checkpoint budget.** An 8 GiB checkpoint written at an assumed effective 200 MiB/s needs at least `8192/200 = 40.96 s` of payload write time. Additional time for encoding, flush, validation, other writers and storage contention is not included. If only 20 s are available before shutdown, the checkpoint plan is insufficient under those assumptions. Do not benchmark with a large file for this lesson; use the calculation and actual application metrics in a real maintenance plan.

**Example 5 — storage reserve.** A guest has 6 GiB of available space; the update requires 2 GiB of new persistent data and 3 GiB of temporary workspace concurrently; the policy demands 2 GiB remaining. Required space = 7 GiB, a 1 GiB shortfall. Actual package managers may have different peak requirements; check the update plan and correct volume. Host snapshot space is another limit, not inferred from guest `df`.

### 5.4 Go/no-go and cancellation

Make a human-reviewed decision before any high-impact operation. Approval requires positive evidence for every required gate; unknown is not equivalent to passed. Record the planned action and its alternative. If anything changes between review and execution, revalidate. A successful synthetic gate script never authorizes a real reboot. Avoid unnecessary reboot if the approved patch requires only a service action; defer if the risk of the change exceeds the approved window and security owners agree. Do not postpone urgent fixes indefinitely without documented risk ownership.

After acceptance, the normal shutdown request may disconnect the operator before a response arrives. A returned success code may mean only that the operation was accepted for execution. Do not assume failure because the network disappears; use the prearranged console. If cancellation is required before execution, the authorized owner uses the installed documented procedure and checks that the pending action is removed. Never schedule a shutdown for the purpose of testing cancellation in this course.

## 6. Post-boot acceptance, failure containment and rollback

A restart is not the end of maintenance. It is the midpoint between change and verified operation.

| Verification | Independent evidence | Failure response |
|---|---|---|
| Target and boot transition | Verified same guest, console boot completion, before/after boot ID comparison | Hold work if identity or transition unclear. |
| Kernel / version | Observed `uname -r` matches approved expected release; package plan checked | Investigate selection/fallback; no repeated reboot guessing. |
| System state | Manager state, failed units, relevant current and previous boot logs | Identify affected units; do not clear failures just to make a report look clean. |
| Storage | Expected mount/device identity and options, blocks/inodes, known data marker | No writes to missing/wrong mount; isolate workload from traffic. |
| Time | UTC representation, timezone and synchronization status | Correlation/auth may be unsafe until time issue resolved. |
| Security | Approved policy still active; permissions and credentials intact; trusted patch provenance | Escalate; no disabling security or bypassing authentication. |
| Workload function | Known input produces independently expected output, or verified resume test | Keep admission closed; diagnose dependencies. |
| Data | Expected dataset generation, manifest, selected metadata and application consistency | Preserve evidence; restore into controlled destination only. |
| Scheduled work | Confirm intended scheduler state and missed-run handling; avoid double submission | Reconcile with owners and idempotency rules. |
| Availability | Compare actual elapsed outage and acceptance time with approved limits | Notify owners and act on pre-agreed rollback trigger. |

A functional health check is a meaningful exercise of the service, not just a PID query. For a data pipeline, verify that the expected small synthetic input yields the expected record count and values. For a model service, check a known fixture's predicted output within an approved tolerance and correct model version; not just HTTP success. At this stage no real ML code is required. A boot ID is supporting evidence and not a business success condition alone.

Rollback can include reverting a candidate configuration from a protected copy, restoring a snapshot of the correct guest, restoring data from a verified generation, or a distribution-supported known-good boot procedure executed by an authorized operator. It is not automatically possible to downgrade an arbitrary package or restore an old snapshot without losing newer data. If a database schema changed or external systems received irreversible writes, a VM rollback may introduce split state. Define rollback boundaries and authorization in advance. Keep new work blocked while deciding. Do not choose rescue/emergency targets or force remounts here; consult File 50 and the authorized recovery runbook. When uncertainty remains, maintain the safe state and escalate.

## 7. Guided practical work (bounded and safe)

### 7.1 Admission and resources

This guided activity needs a Linux Bash shell, `uname`, `ps`, `cat`, `sha256sum`, `cmp`, GNU `mktemp`, `chmod`, and small file tools. No network, root rights, GPU, extra storage device or paid cloud is required. The synthetic part is class F fixture-only modification; the observation is class R. Use a non-root account in a known Linux-native private home, never a Windows-mounted path or shared dataset. Confirm the home and actual mount with your instructor/administrator. A fresh directory prevents accidental collisions but is not a sandbox against malicious programs. Estimated data < 4 KiB, one foreground process at a time, no unbounded loop. Each block is intended for a dedicated Bash lab shell; on any unexpected error stop and preserve evidence. Do not concatenate unrelated lessons. If essential tools are absent, use the paper alternative; no unapproved install.

### 7.2 G1 — Observe environment without altering it (R)

First predict what will be available in a guest versus a container. Run the following normal-user commands. Keep results local, redact kernel/boot identifiers as needed when sharing. The script does not query other users or logs.

```bash
# G1: run as a normal user; no system changes.
test "$(id -u)" -ne 0 || exit 1
uname -r || exit 1
ps -p 1 -o comm= || exit 1
if [ -r /proc/uptime ]; then
    cat /proc/uptime || exit 1
else
    printf 'Uptime interface unavailable\n'
fi
command -v systemctl || printf 'systemctl not installed\n'
command -v journalctl || printf 'journalctl not installed\n'
```

Expected (I): release string, visible PID 1 name, two uptime numbers if procfs is available, paths of installed tools. A `systemctl` executable is not proof of a live systemd system manager. In a confirmed admitted systemd guest, use the R table in §3.5 to inspect `systemctl get-default`, `systemctl is-system-running`, `journalctl --list-boots`, `systemd-analyze time`, the approved lab service and data mount. Record exact command status. If the manager is unavailable, do not start it merely to satisfy an observation. Do not run the broad guest-only inventory on a shared host or container. Record unknown for unavailable interfaces and continue with synthetic evidence.

### 7.3 G2 — Create a private synthetic maintenance fixture (F)

The following uses invented evidence tokens, not actual boot IDs or live service readings. A compact checker will make the reasoning explicit. It never executes administrative commands or reads system logs. It does not make an authorization decision on its own.

```bash
# G2: dedicated normal-user Bash shell; confirm physical home first.
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
# Before continuing confirm this is the approved Linux-native private home.
umask 077
LAB=$(mktemp -d -- "$HOME/boot-maintenance-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'id,value\n1,10\n2,20\n' > expected.csv || exit 1
cp -- expected.csv result.csv || exit 1
sha256sum expected.csv > reference.sha256 || exit 1
printf 'Private synthetic fixture ready\n'
```

Observe `stat` on known files if desired; no credentials are present. The manifest protects the reference against accidental modification during this exercise; both files in one workspace are not a trusted independent backup against an attacker. The expected payload comes from the synthetic contract, not from copying the possibly corrupted result after the fact.

### 7.4 G3 — Implement an advisory decision model (F)

The following complete Bash script accepts a phase (`pre` or `post`) and six categorical gate results (`pass`, `fail`, `unknown`). For pre-maintenance, the gates correspond to identity/authorization, backup, console, workload drain, resource/window and approved plan. For post-maintenance, they correspond to boot/kernel, mount/data, service function, time/security, scheduler and owner acceptance. These categories compress real checks for study; each must have underlying evidence. A pre `pass` permits human review only; a post `pass` permits human acceptance review only. Any failed gate takes precedence over unknown; invalid input is a separate usage error. The script does not connect to a service, read files or execute a power-state operation.

```bash
# G3: create a new script in the known fixture, not in a system directory.
cat > maintenance-gates.sh <<'SCRIPT'
#!/bin/bash
if [[ $(id -u) -eq 0 ]]; then
    printf 'Refusing root execution\n' >&2
    exit 64
fi
if [[ $# -ne 7 ]]; then
    printf 'Usage: maintenance-gates.sh pre|post six pass|fail|unknown values\n' >&2
    exit 64
fi
phase=$1
shift
case "$phase" in
    pre|post) ;;
    *) printf 'Invalid phase\n' >&2; exit 64 ;;
esac
failures=0
unknowns=0
for gate in "$@"; do
    case "$gate" in
        pass) ;;
        fail) failures=$((failures + 1)) ;;
        unknown) unknowns=$((unknowns + 1)) ;;
        *) printf 'Invalid gate value\n' >&2; exit 64 ;;
    esac
done
if (( failures > 0 )); then
    printf '%s: HOLD — failed gate\n' "$phase"
    exit 1
elif (( unknowns > 0 )); then
    printf '%s: HOLD — missing evidence\n' "$phase"
    exit 2
else
    printf '%s: READY FOR HUMAN REVIEW ONLY\n' "$phase"
    exit 0
fi
SCRIPT
chmod 700 maintenance-gates.sh || exit 1
bash -n maintenance-gates.sh || exit 1
```

`case` constrains accepted input; `"$@"` preserves the boundaries of the six values; the counter increment is assignment rather than a standalone arithmetic test. The script refuses an invalid phase or count and root identity. It validates all gate values before issuing a recommendation, so a malformed value after a known failure is still a usage error. Status 64 is a proposed script convention, not a universal Linux rule. Exit 1 means a known failed check, 2 insufficient evidence, and 0 that all declared checks passed — not actual authorization or observed reboot. It cannot establish whether the inputs are truthful.

Predict each outcome before running the tests. Deliberate nonzero statuses are expected; run in a dedicated shell without `errexit`, or use explicit `if` handling. The block below uses an explicit status capture for each test.

```bash
# G4: controlled synthetic tests; no real maintenance.
check_case() {
    local expected=$1 rc
    shift
    if ./maintenance-gates.sh "$@"; then rc=0; else rc=$?; fi
    printf 'expected=%s actual=%s\n' "$expected" "$rc"
    [[ $rc -eq $expected ]]
}
check_case 0 pre pass pass pass pass pass pass || exit 1
check_case 1 pre pass pass pass fail pass pass || exit 1
check_case 2 pre pass unknown pass pass pass pass || exit 1
check_case 1 post unknown pass fail pass pass pass || exit 1
check_case 0 post pass pass pass pass pass pass || exit 1
check_case 64 pre pass pass || exit 1
check_case 64 invalid pass pass pass pass pass pass || exit 1
check_case 64 post fail pass pass pass pass bogus || exit 1
```

Interpretation: an unknown backup is a hold, an active unapproved workload is a hold, and a failed post-boot functional check is a hold even if other checks pass. A synthetic all-pass combination only requests review. In a real operation, a human must inspect the underlying evidence, identity, scope and approval. Never append a reboot command to this script or run it as a service that controls a host.

### 7.5 G5 — Simulate post-boot functional data failure and recovery (F)

This activity represents an application output check after a hypothetical boot. No boot occurs. The reference is the fixed expected dataset. First confirm it still matches its manifest; use `cmp` to compare the generated result. If an unexpected file or link is present, stop rather than overwrite it. Only the deliberately disposable result is altered.

```bash
# G5: verify original fixture; deliberately change only the result copy.
[[ $(pwd -P) == "$LAB" && ! -L result.csv && -f result.csv ]] || exit 1
[[ ! -L expected.csv && -f expected.csv && ! -L reference.sha256 && -f reference.sha256 ]] || exit 1
[[ $(stat -c %h result.csv) == 1 && $(stat -c %h expected.csv) == 1 ]] || exit 1
sha256sum --strict -c reference.sha256 || exit 1
cmp -- expected.csv result.csv || exit 1
printf 'id,value\n1,10\n2,21\n' > result.csv || exit 1
if cmp -s -- expected.csv result.csv; then rc=0; else rc=$?; fi
[[ $rc -eq 1 ]] || exit 1
printf 'Deliberate functional output mismatch detected\n'
check_case 1 post pass fail pass pass pass pass || exit 1
sha256sum --strict -c reference.sha256 || exit 1
cp -- expected.csv result.csv || exit 1
cmp -- expected.csv result.csv || exit 1
sha256sum --strict -c reference.sha256 || exit 1
check_case 0 post pass pass pass pass pass pass || exit 1
printf 'Synthetic output recovered; human acceptance still required\n'
```

The actual change is one value from 20 to 21 with equal payload size; a simple size check could miss it. `cmp -s` gives 1 for different files and 2 for trouble in GNU cmp; distinguish them. SHA-256 verification of the reference before and after supports integrity but not authenticity against a malicious actor with control of both reference and manifest. The copy simulates restoration from a fixed known expected value, not an actual independent physical backup. A real functional probe should test a service through the agreed input/output path, not merely compare a stand-in file.

Record the observed exit statuses and the result before recovery. Explain why a service that is active but returning an incorrect result cannot pass acceptance. A human operator decides when to reopen admission after all checks. No credentials or service settings were touched.

### 7.6 G6 — Optional actual guest maintenance (H, operator-supervised only)

This is a runbook, not a pasteable command sequence. If you do not have a properly admitted disposable VM, do not attempt it. Complete the paper exercise and mark live reboot pending. The suggested guest is a supported Linux distribution with systemd, small synthetic test service/data, no host shares, no passthrough disks, no real secrets, no unrelated users and no external production dependencies. Do not purchase cloud services merely to run this lab.

1. Identify the disposable VM in the hypervisor, confirm the guest's name/identity locally, and confirm you are not on the host. Obtain explicit authorization for one normal restart, a time window, approved owner and observer. Check host capacity and access to the separate recovery console; ensure the console is open and tested before proceeding.
2. Record guest release, kernel (`uname -r`), expected target, actual manager state, boot ID locally, required mount identity, timestamp, relevant log markers, and an expected synthetic service response. Review existing scheduled jobs and test workload owners. No secrets or raw identifiers should appear in a shared evidence report.
3. Verify a pre-maintenance snapshot of the intended VM and a readable independently stored backup of required synthetic data/configuration. Document what is and is not covered by each. Test recovery access. If either is unavailable, stop. Do not install updates or change bootloader/target settings for this activity; expected kernel normally remains the same when no kernel change was approved.
4. Prepare the service and data: stop new test work via its authorized application control, finish or checkpoint existing synthetic tasks, record their state, verify the data manifest and check that no pending writes or inhibitors are unresolved. Review authorized active sessions and pending jobs, and communicate the expected temporary disconnect.
5. Human review all pre-gates; ensure the rollback reserve remains. The instructor selects the normal guest restart action from the supported VM guest controls or the installed normal system manager command after verifying its scope and authorization. Do not use hypervisor reset/power-cut controls. No forced action or bypass of inhibitors. If the action unexpectedly affects another environment, stop and escalate rather than retrying.
6. Observe the guest console. Record shutdown/boot progression and any error. A lost network session is expected. Do not issue another restart merely because access is not immediately restored. If boot fails or the rollback deadline is reached, keep the console and evidence, notify the authorized owner and use the approved recovery plan with instructor supervision. Detailed rescue/recovery is the next file.
7. After the guest is reachable, verify the same target guest, boot ID difference locally and running kernel against the approved expectation. Compare manager state, required units, mount identity and options, time synchronization, expected data manifest and actual functional output. Confirm missed-run behavior and scheduler state; no duplicate job submission. If any check fails, keep admission closed; investigate or roll back under the plan.
8. After acceptance review, resume only the authorized synthetic workload, record measured downtime, recovery outcome and owner decision. Clean up approved fixture resources and dispose of the lab guest according to the original stage policy. Do not remove the last verified backup merely because the reboot succeeded. Record whether the actual VM competency passed, failed or remains pending.

### 7.7 G7 — Clean up only the known synthetic workspace (F)

After preserving a redacted evidence summary, confirm you are in the freshly created private lab and that no unexpected files were introduced. Delete only the explicitly named synthetic files; if an extra entry exists, stop and review it. No recursive deletion or global cleanup is necessary.

```bash
# G7: cleanup only the four fixed synthetic files.
[[ $(id -u) -ne 0 && $(pwd -P) == "$LAB" ]] || exit 1
[[ $LAB == "$HOME"/boot-maintenance-lab.* && -d $LAB && ! -L $LAB ]] || exit 1
# Check exact inventory including dotfiles.
shopt -s nullglob dotglob
entries=(*)
[[ ${#entries[@]} -eq 4 ]] || { printf 'Unexpected fixture entries; stop\n' >&2; exit 1; }
for f in expected.csv result.csv reference.sha256 maintenance-gates.sh; do
    [[ -f $f && ! -L $f && $(stat -c %h -- "$f") == 1 ]] || exit 1
done
rm -- expected.csv result.csv reference.sha256 maintenance-gates.sh || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
[[ ! -e $LAB && ! -L $LAB ]] || exit 1
printf 'Fixture cleanup verified\n'
```

Use a canonical physical HOME path in this exercise (if HOME is a symlink, stop and use an admitted physical home; do not loosen the guard). The cleanup removes only synthetic data after review. The snapshot and backup for an actual VM follow their separate recovery policy and are not removed by this script. The shell's `umask` and `shopt` were changed only within the dedicated lab shell; exit that shell after the exercise. If cleanup fails, inspect without recursion and request help rather than expanding deletion scope.

## 8. Troubleshooting: identify the failing layer before acting

### 8.1 Diagnostic strategy

Start from the last independently confirmed state, then identify the earliest dependency that is not confirmed. Do not assume a systemd problem before the kernel reaches normal userspace. Do not assume a boot problem when a single application fails. Compare against the pre-maintenance baseline and exact change record. Distinguish absence of evidence from an observed failure. Preserve time and context, since a later reboot can change evidence or make it unavailable.

| Symptom | Plausible layer | Safe next evidence | Avoid |
|---|---|---|---|
| Guest shows no startup output | Hypervisor/firmware or console selection | Confirm guest identity and supported console; operator verifies guest power state | Resetting unknown VM or modifying firmware |
| Loader cannot find selected image | Bootloader/image or storage | Record console message, compare approved package/boot plan | Editing boot entries by guess |
| Early userspace cannot find root | Driver, storage, encryption or root configuration | Preserve exact console evidence; compare expected disk and key availability through owner | Bypassing encryption, writing device data, generic filesystem repair |
| Manager reports degraded state | Failed required or optional unit | Identify exact failed unit and dependency; filter current-boot logs | Restarting all services or clearing failures for cosmetic purposes |
| SSH fails but console works | Network, authentication or service readiness | Confirm console and approved service state; inspect relevant authorized evidence | Disabling firewalls/MAC, repeated reboot |
| Login works but data missing | Mount identity or application dependencies | Compare expected device/mount and manifest | Writing to an unmounted data path |
| Kernel differs from approved expectation | Selected entry or fallback, wrong guest | Compare boot identity, running release and approved package/selection records | Assuming newest installed version is running |
| Shutdown takes longer than planned | Workload, stop timeout, storage or inhibitor | Console, workload owner and bounded relevant logs | Force poweroff to meet a time estimate |
| Previous boot logs absent | Retention, collection or permission | `journalctl --list-boots` and existing external evidence | Claiming there were no prior errors |
| Service active, wrong response | Application/data/configuration | Known input and expected output, version and mount | Reopening traffic on PID status alone |

Only use guest-specific inspection commands when the environment is admitted. Preserve evidence before an authorized change. Never force a shutdown or bypass access controls. Recovery environments, target isolation and boot repair are File 50 topics.

### 8.2 Worked incident A — a security update and a training checkpoint

**S:** An approved patch will require a new kernel boot. A model-training task is 15 minutes from its next verified checkpoint. The available maintenance window is 20 minutes. Estimated preparation + reboot + validation + rollback reserve is 18 minutes, not including the task.

**Reasoning:** 15 + 18 = 33 minutes, 13 minutes longer than the window. A running kernel could be vulnerable, but abrupt termination risks losing substantial training work and may compromise the checkpoint. A timer deadline does not constitute authorization to kill the job.

**Action:** Present both risks to the responsible owner. Ask whether a supported earlier checkpoint can be completed and verified inside the remaining allowance, whether a safe maintenance window can be expanded, or whether workload relocation is already authorized and available. If none apply, mark the operation hold and arrange a reviewed security remediation plan. Do not assume `sync`, a process exit or the presence of a checkpoint file makes it safe. Do not advise delaying security fixes indefinitely. Record the owner decision and new evidence.

**Acceptance:** New running kernel matches the approved plan, expected checkpoint resumes correctly on the synthetic or authorized workload, correct storage and security policy remain in place, and availability budget is evaluated. A fallback to the old kernel is not patch completion.

### 8.3 Worked incident B — a new boot with the old kernel

**S:** The same guest's boot ID changed and uptime decreased. Approved expected release is `6.1.0-lab-new`, but `uname -r` still reports `6.1.0-lab-old`. An installed package query had shown the new image before maintenance.

**Reasoning:** The boot evidence supports a new kernel lifetime in the verified guest. It does not prove the intended image loaded. The loader may still select an old entry or a newer entry may have failed and an approved fallback may have been selected. The installed image is not proof of compatibility or active execution.

**Action:** Keep the patch acceptance gate failed. Preserve boot history/console logs and compare the approved expected release, package inventory and selection records. Ask the owner or instructor to review the distribution-specific recovery or selection procedure. Do not edit a loader configuration or repeatedly reboot. If operating from a known-good old kernel is the approved temporary recovery, distinguish restored availability from unresolved security remediation.

**Acceptance:** Record both functional availability and security patch status separately. The operation does not close as fully successful until the running version and all required post-boot checks match the change contract or the owner formally accepts a different approved plan.

### 8.4 Worked incident C — a delayed shutdown

**S:** The console reports that a test worker is still stopping. Its owner confirms it handles SIGTERM but may require several minutes to publish a consistent output. The current window is approaching the recovery reserve.

**Reasoning:** A normal request may have initiated a manager stop transaction. The worker might be within a configured timeout or already blocked on I/O. A forced action can skip clean application cleanup or filesystem shutdown. Canceling a scheduled action is not a guaranteed reversal of one already executing.

**Action:** Maintain console access, correlate the exact unit and last expected checkpoint with its owner, and follow the authorized escalation/deadline procedure. Do not override an inhibitor, send signals to unrelated processes, force a reboot or change timeout settings to meet a deadline. If the operation becomes an incident, the owner invokes the separate incident response runbook. Record the actual state rather than falsely claiming a canceled restart.

**Acceptance:** Either the agreed operation safely completes and the data passes its checks, or the controlled incident response restores the intended service and records its impact. Failure to meet the planned window is an operational finding, not a reason to discard evidence.

### 8.5 Worked incident D — apparent service success and failed recovery

**S:** Manager state appears healthy, the lab application is active, and the expected new kernel is loaded. A known request should return `id=2, value=20` but returns `id=2, value=21` instead. A new result is the same size as the expected one. The intended dataset path is present but its source device was not independently verified.

**Reasoning:** Several infrastructure checks pass, yet a business acceptance check fails. The problem may be a wrong dataset generation, wrong mount, an application configuration issue or an incorrect response. No evidence yet proves the cause. A status code alone cannot establish semantic correctness; the equal-size synthetic example in §7.5 illustrates this.

**Action:** Hold admission. Inspect the approved mount identity, data generation and independent reference manifest, then compare the exact expected application output. Preserve the current result. Restore only into a controlled new destination from a known verified backup when the recovery plan calls for it. Review why the wrong input passed infrastructure checks. Do not overwrite the live dataset or reset all services on speculation.

**Acceptance:** Positive functional tests return correct output from the intended generation. Negative tests reject a wrong generation or unauthorized access. Security controls, scheduler state and storage dependencies remain correct. Reopen work only after human acceptance.

## 9. Compatibility, practical boundaries and trade-offs

### 9.1 Environment matrix

| Environment | Suitable exercise | Important limit |
|---|---|---|
| Supported Ubuntu/Debian/Fedora/RHEL-compatible disposable systemd VM | R observations, F synthetic lab; H one authorized normal guest reboot | Confirm guest-specific installed docs, log visibility and recovery console. Snapshot scope and hypervisor capabilities vary. |
| Native Linux workstation | R authorized bounded observations; F private synthetic fixture | No reboot or power-state change for this lesson, even if you own the machine. |
| WSL 2 | R visible kernel/process facts, F Linux-home fixture | A WSL distribution's lifecycle differs from a full standalone machine boot; systemd support depends on setup. The Windows `wsl --shutdown` command stops running distributions and the WSL 2 utility VM; not a lesson operation. |
| WSL 1 | Some shell exercises depending on implemented interfaces | No conventional independently booted Linux kernel. Do not infer full systemd or firmware behavior. |
| Restricted Linux container | R scoped process/uptime views, F normal-user fixture | Host kernel shared; systemd may be absent or installed but not running; do not attempt a reboot or a privileged container. |
| Cloud VM | Conceptual mapping to instance lifecycle only | Cloud reboot, stop/start, termination and replacement may have different data/network consequences and cost. Use approved provider procedures in later modules; no paid resources necessary here. |
| Non-systemd init (e.g. OpenRC, SysV variants) | Boot model, scoped observations and synthetic exercises | Manager syntax, shutdown handling, logging and scheduling differ; consult matching documentation rather than copying systemctl commands. |
| No suitable Linux environment | Paper diagram, command interpretation, simulated decision table | All live competencies remain pending. |

Do not change WSL configuration, request privileged containers, start a new service manager, use a firmware editor or attach physical disks just for the lesson. If access to an admitted VM becomes possible later, repeat the live runbook, not the exact simulated outputs. Use version-appropriate installed documentation. A command path can exist while its dependencies are unavailable.

### 9.2 Operational choices and trade-offs

| Decision | Benefit | Risk / limit |
|---|---|---|
| Full reboot vs targeted service restart | Full boot can activate the intended new kernel and reinitialize the environment | Larger failure domain; if only a service needs restart, a reboot may be unnecessary. |
| Short vs long maintenance window | Short reduces scheduled outage | Underestimated drain/validation makes forced action more tempting; reserve recovery time. |
| Restart promptly vs defer | Prompt security fixes reduce exposure | Unplanned interruption can lose data/work; risk owner must balance and document. |
| Preserve current workload vs stop admission | Preserve work continuity during planning | New jobs can postpone a safe stop indefinitely; use authorized admission control. |
| Snapshot vs separate backup | Snapshot can offer fast guest rollback | May share failure domain, omit external state, consume host resources; independently test backup restoration. |
| Broad logging vs bounded evidence | More logs may aid analysis | Privacy, storage and relevance; retain necessary event context, not secrets. |
| Conservative recovery vs repeated retry | Protects data and evidence | May prolong downtime; use pre-agreed decision thresholds and escalate. |

In later distributed systems and DevOps modules you will learn rolling changes, workload scheduling, high availability and automated canary deployment. Those mechanisms can reduce service outage but introduce coordination, dependency and consistency challenges. This lesson focuses on one Linux host's safe lifecycle, not a distributed orchestration design.

## 10. Engineering applications

| Discipline | Where the lesson applies |
|---|---|
| Software/backend engineering | Distinguish a process restart from system maintenance; protect in-flight requests, transaction state and functional health checks. |
| Data engineering | Prevent a pipeline from writing into an incorrect mount after boot, reconcile missed schedules and verify expected dataset version and schema. |
| DevOps/SRE/platform engineering | Change records, dependency awareness, bounded shutdown, maintenance-window accounting and recovery acceptance; future fleet automation reuses these gates. |
| ML engineering and MLOps | Preserve model checkpoints and experiment metadata; confirm the intended kernel/driver and compatible runtime after maintenance; resume with verified state rather than blindly rerun. |
| Generative AI/agentic systems | Protect model-serving artifacts, queued tasks and idempotency when a host stops; avoid duplicate actions when a scheduled job resumes. No actual LLM calls are needed. |
| AI infrastructure | Validate storage and accelerator availability after planned driver/kernel maintenance; check the specific supported device/runtime rather than assuming a successful boot establishes GPU readiness. |
| Cloud/solution architecture | Translate planned single-machine maintenance into dependency-aware service availability and agreed recovery objectives; distinguish guest reboot from provider-specific replacement. |

A common engineering pattern is **prepare → drain → change → observe → validate → resume**. Do not equate the observability of a command with the correctness of its downstream effect. Reuse the independent verification learned in the backup and service lessons.

## 11. Independent exercises — attempt before reviewing with your mentor

These are proposed lesson-level exercises, not the module's official mastery test. Do not run an actual reboot to answer an exercise. Use paper or synthetic evidence unless the task explicitly refers to an admitted guest. Complete your own reasoning, expected result, observation (if applicable), safety class and verification plan. Solutions are intentionally not supplied.

### Beginner

1. Draw a conventional boot path. Label the component that loads the kernel, the component that interprets the initramfs and the component that activates services. Explain one valid variation of the path.
2. Explain why `/boot`, an ESP and the root filesystem need not be three separate disks or the same filesystem.
3. Compare initramfs, swap, an installed kernel image and a verified backup. Describe the purpose of each without notes.
4. In the synthetic scenario where the bootloader menu appears but early userspace cannot find the real root, state what is proven, what is unknown and what evidence you would request without changing the configuration.
5. Identify what the following are designed to affect: logout, service reload, service restart, normal reboot, halt, poweroff and suspend. Which affect the running kernel lifetime under ordinary conditions?
6. Inspect your admitted shell's `uname -r` and visible PID 1, or use supplied example data. Explain why neither proves that you are authorized to reboot.

### Intermediate

7. For a synthetic 25-minute window, drain 6 min, preparation 4 min, restart 3 min, validation 7 min and reserve 7 min. Calculate the total and state a justified decision.
8. An incident occurs at 10:15 UTC; the last verified backup is 09:55; validated service returns 10:44. Compute the possible recovery-point loss and elapsed recovery time; compare against an RPO of 30 min and RTO of 25 min. State your assumptions.
9. A 6 GiB checkpoint writes at an illustrative 150 MiB/s. Estimate minimum payload write time; explain why it is insufficient as the full drain estimate.
10. Two independent initialization jobs take 6 and 9 seconds. A dependent job takes 4 seconds after both complete. Determine the simplified critical completion time and why summing all durations is misleading.
11. An approved lab guest has an installed new kernel and an old running kernel. Design a before/after evidence record, including a check that prevents falsely claiming patch success.
12. Explain how retained journals, boot IDs, uptime and console observations complement one another. Provide a scenario where absence of previous-boot logs is not proof of a clean shutdown.

### Advanced within foundational scope

13. Write a separate change-plan table for a hypothetical ML worker. Include target identity, owner, dependency, checkpoint validation, user communication, recovery access, window and abort threshold. Mark all data as synthetic.
14. Without copying the guided implementation, design an advisory pre/post decision table with pass, fail and unknown. Include an invalid-input policy and at least six tests. It must contain no system mutation or automatic reboot action.
15. In your own private synthetic fixture, choose a small expected output and construct a same-size wrong output. Detect the mismatch with an independent oracle, preserve the expected original and restore the disposable output. Record status and cleanup. Use no real application or data.
16. A data path exists and the service is active after a hypothetical reboot, but `findmnt` shows an unexpected mount source. Describe a diagnosis and hold decision; include why writing to that path is risky. No real mount changes.
17. A planned 18-minute outage occurs in a 31-day month with 4 additional minutes of unplanned downtime. Under a time-based 99.95% target that includes maintenance, compute the allowance and remaining budget. Explain why an alternative policy could produce a different result.
18. Write an independent post-boot acceptance matrix with at least one negative functional test, one dependency failure, a missing-evidence case and one rollback trigger. Defend why your decision does not rely solely on the advisory script or service status.

## 12. Evidence and mastery verification

### 12.1 Record evidence, not just commands

| Field | Your record |
|---|---|
| Lesson and exact relative path | File 43 |
| Environment and scope | Guest/container/WSL/native/paper; authorized boundary |
| Version information | Kernel, distribution, shell, relevant utility and init version (redacted as appropriate) |
| Preconditions | Identity, admission, fixture, permissions, backup/recovery readiness when applicable |
| Prediction | Expected output or status and rationale |
| Actual observation (E) or simulation (S) | Values/status; no real identifiers or secrets in shared report |
| Independent oracle | Source-derived expected release, known boot relation, fixed expected bytes, manifest, functional response |
| Discrepancy | Failure, unknown, blocked or mismatch |
| Next action | Hold, review, approved correction or escalation |
| Recovery and cleanup | What was preserved; scope and resulting state |
| Reviewer and outcome | Demonstrated, pending, incomplete or needs remediation |

Do not record actual boot IDs, hostnames, usernames, full process command lines, private paths, raw customer logs or recovery credentials in public repositories. A boot ID is useful for local correlation, not a secret authentication token, but it still should be redacted according to the curriculum's evidence policy. The evidence itself should identify how comparisons were made without exposing unnecessary details.

### 12.2 Proposed acceptance criteria

| Competency | Evidence required | Pass condition |
|---|---|---|
| Boot model | Independent diagram and explanation | Correct responsibilities, optional early userspace, manager dependency and readiness distinctions |
| Command interpretation | Bounded actual observations or accurately labeled paper record | Explain what each result proves and limitations; live observations explicitly marked unavailable when applicable |
| Maintenance reasoning | Independent plan and budget calculation | Correct target, authorization, drain, backup, console, window, hold/rollback criteria |
| Advisory logic | Valid and invalid test inputs with exit status | All declared cases behave as expected; unknown/failure never become authorization; no automatic system action |
| Synthetic data verification | Actual mismatch, fixed reference integrity, recovery and cleanup | Wrong result detected; known reference preserved; successful independent comparison after recovery |
| Guest reboot (optional lab, required to demonstrate live reboot capability) | Instructor-approved guest, before/after evidence and functional verification | Normal reboot in intended guest, expected kernel and all required post-boot checks, human acceptance; otherwise pending or failed |
| Security and operational discipline | Boundary and incident reasoning | No unapproved system changes, force flags, policy weakening or missing backup/recovery evidence |

These lesson-level criteria are proposed for practice; the original module assessment and acceptance documents govern final module progression. The synthetic workflow cannot satisfy the live guest reboot competency. Passing the advisory model does not demonstrate Linux shutdown, physical recovery or production operational mastery. If you lack an admitted VM, complete the theoretical and synthetic requirements, note the pending practical gate, and follow the curriculum's authorized alternative/remediation process.

### 12.3 Revision strategy

Explain the boot chain without notes and then inspect your diagram against the lesson. If you confuse an installed version and a running version, revise File 40 and repeat the paper comparison. If you cannot distinguish storage paths from actual mount identity, revisit File 15. If you treat a successful service start as health, repeat File 27 and the synthetic mismatch. If you cannot calculate recovery loss/time, return to File 38. Only mark a skill mastered when you can reproduce it independently, interpret failure correctly, and preserve safety. A missing tool is a limitation, not an excuse for unsafe installation or fabricated evidence.

## 13. Knowledge consolidation and next curriculum connection

The firmware starts the platform; a bootloader or firmware selects and loads a kernel; the kernel initializes fundamental operating-system facilities and may use early userspace to discover the real root. The normal init process activates services according to its dependency model. The desired application state is a higher-level acceptance criterion than boot, login or service activation. A graceful shutdown cooperates with application drain and system-manager stop policy, but cannot guarantee application consistency or complete storage durability. A normal reboot affects the operating-system lifetime; service restart and container restart have different boundaries. Every high-impact operation needs authorization, independent backup, recovery access, defined limits and positive as well as negative verification. Unknown evidence is a reason to hold or investigate, not to increase privileges or bypass safeguards.

The next scheduled lesson is [File 50 — systemd targets, rescue mode and boot recovery](50-systemd-targets-rescue-mode-and-boot-recovery.md). It builds on the boot chain, target concepts, console access, fstab and verified recovery principles. Do not perform target switching or actual boot repair until its safety requirements are understood. Later [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md), [Lab 08](../Labs/08-backup-and-restore-drill-in-sandbox.md), [Project 02](../Projects/02-local-service-operations-and-log-retention-runbook.md) and [Project 03](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) reinforce service diagnosis and restore evidence; see the module [mastery assessment](../mastery-assessment.md) when available. The subsequent Linux networking, performance and integrated capstone modules build upon the safe lifecycle and evidence discipline. Keep this lesson's actual observations distinct from the simulated cases.
