# 50 — systemd Targets, Rescue Mode and Boot Recovery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC11-System-Boot-Maintenance-and-Recovery/`  
**File:** `50-systemd-targets-rescue-mode-and-boot-recovery.md`  
**Scheduled position:** 47/70 (original lesson number 50)  
**Suggested active study:** 2–3 hours plus independent practice (proposed).

> **Safety contract:** Observe only authorized systems. Target switching, recovery-console transitions, live boot configuration edits and reboot are class H operations; they require explicit approval, an isolated disposable VM, working console access, a recoverable snapshot and independently verified backup. Never deliberately break the boot of your primary machine, Windows/WSL environment, shared server or container host. Do not bypass recovery authentication, disable security controls, change the bootloader, force remounts or repair mounted filesystems. The guided lab below changes only synthetic files in a private directory; it never invokes a live target transition, mount, service reload or reboot. An unavailable recovery tool or ambiguous device identity means stop, not improvise.

## 1. Purpose, prerequisites and learning outcomes

Imagine a dataset preparation server that normally starts without a desktop. Following a configuration change, it enters a maintenance prompt and the scheduled jobs no longer run. The immediate temptation is to reboot repeatedly or comment out every line in the storage configuration. Both actions can conceal the real failure. If a dataset filesystem is absent, a service might even begin writing into the underlying directory on the root filesystem. The next restart could reveal a full root volume or two inconsistent copies of the dataset.

This lesson teaches you to identify the desired operating state, understand the dependencies that lead to it, locate the failed prerequisite, distinguish repair from bypass, and prove that the normal workload has recovered. It builds directly on lesson 43, which owns the firmware-to-userspace boot sequence and safe shutdown procedure. Here the emphasis is on the systemd portion of boot and evidence-based recovery. You will not learn advanced bootloader repair, password recovery, kernel debugging or enterprise disaster recovery in this lesson.

### 1.1 Prerequisite reuse

| Reference | Required knowledge |
|---|---|
| Stage 0 OS, storage, boot and virtualization modules | PID 1, device and filesystem layers, root filesystem, guest vs host, snapshots. |
| Module 01 shell and Bash | Quoted paths, file comparisons, streams, command exit status, conditional execution and private fixtures. |
| [Least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authentication, authorization, explicit privilege and lockout prevention. |
| [Inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [mounts and fstab](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Device vs filesystem UUID, mount point, six fstab fields, validation. |
| [Filesystem recovery](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | Filesystem-specific offline inspection, evidence preservation. |
| [Durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Why successful writes and snapshots are not universal recovery guarantees. |
| [Checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Trusted expected bytes, comparison statuses, metadata checks. |
| [Patching](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Maintenance window, versions, dependencies, rollback constraints. |
| [Service units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [lifecycle](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [journal](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [custom units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Unit types, status vs enablement, manager reload, dependency inspection, bounded logs. |
| [Time](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | UTC, clock accuracy and timestamp correlation. |
| [Namespaces](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | A process namespace is not proof of a separate machine boot. |
| [Secret hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [encryption](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md), [denial diagnosis](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | Preserve credentials, unlock material and confinement. |
| [Backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Independent recoverable reference, selected generation, RPO/RTO. |
| [System boot and maintenance](43-system-boot-shutdown-reboot-and-safe-maintenance.md) | Boot phases, workload drain, guest admission and post-boot acceptance. |

Entry diagnostic: without executing a privileged command, explain the difference between a disk, filesystem and mount; identify your environment and visible PID 1; distinguish enabled from active and active from healthy; explain how you would restore a known configuration without losing evidence of the failure. Retrieve upstream admission and assessment records. If any prerequisite is missing, revisit it before proceeding to live work. A file existing in the curriculum does not establish learner mastery.

### 1.2 Outcomes

After learning this file, you should be able to:

- Explain targets as dependency grouping and ordering units, not processes, scripts or mutually exclusive runlevels.
- Distinguish the configured default target, active targets, target activation and application readiness.
- Predict the effects of `Wants=`, `Requires=`, `After=`, `Before=` and `Conflicts=` within a small dependency graph.
- Compare `multi-user.target`, `graphical.target`, `rescue.target` and `emergency.target`, including their limitations.
- Explain why isolating a target can stop services and disconnect users.
- Correlate current and retained previous boot evidence with service, device, mount and configuration failures.
- Validate a known candidate configuration offline, preserve the failed copy, and verify recovery without modifying real boot settings.
- Prepare an authorized guest-only recovery plan, identify stop conditions and demonstrate functional, data and security acceptance.

**Method:** study §§2–6, predict the outputs of §7, perform the bounded exercises, work through the incidents, attempt the independent questions in §11 and record evidence in §12. Allow more time if the dependency model or fstab fields are unfamiliar.

**Evidence convention:** D = documented behavior, subject to version; I = illustrative output/configuration/calculation; S = simulated incident; E = actual observation in an identified environment; P = pending. All sample outputs below are I/S unless you independently capture them. Offline verification is not a boot test. A simulation can teach recovery judgment but cannot establish live recovery proficiency.

## 2. Systemd targets and the dependency model

### 2.1 What is a target?

A unit represents something the systemd manager knows how to manage. A service represents a workload; a socket represents a communication endpoint; a mount represents a filesystem attached at a path; a timer triggers another unit. A target represents a named collection of dependencies and an ordering milestone. Unlike a service, the target itself does not execute a program. It can become active when its activation transaction reaches the corresponding state. There is no target-specific `[Target]` section. Unit-wide directives go in `[Unit]`; optional installation relationships go in `[Install]`.

Think of a railway station checklist. The station-opening target depends on lights, ticket facilities and essential communications. Some tasks are optional; some must succeed before the station opens. The target is the coordination point, not the worker turning on the lights. The analogy stops here: systemd is a transaction and dependency manager, not a person executing a single ordered checklist. Independent jobs can run concurrently. A failure may propagate through hard requirements or be tolerated through weak requirements. Multiple targets may remain active at the same time.

### 2.2 Requirement is not order

| Directive in unit A | Meaning regarding B | Important limitation |
|---|---|---|
| `Wants=B` | Pull B into the activation transaction as a weak requirement. | B failing generally does not by itself make A fail. |
| `Requires=B` | Pull B in as a stronger requirement; explicit deactivation of B also propagates to A. | Without ordering, A and B may start concurrently; failure to activate B prevents A starting when A also orders itself after B. Not a universal ongoing health check. |
| `After=B` | If both have jobs, order A's startup after B's startup job. | Does not itself start B. During shutdown, ordering is reversed where both are stopped. |
| `Before=B` | Inverse startup ordering of `After=`. | Does not pull in B. |
| `Conflicts=B` | Starting one conflicts with the other running. | Requirement to stop is distinct from ordering of stop/start. |
| `WantedBy=B` in `[Install]` | When enabled in the relevant manager, typically creates a wants link under B. | It does not start A immediately merely because the file contains the directive. |
| `RequiresMountsFor=/some/path` | Adds requirements and ordering for mount units needed to reach that path. | If there is no configured separate mount for that path, it does not invent the intended missing filesystem. Verify identity. |

Targets normally complement their own `Wants=`/`Requires=` with ordering after those units unless default dependencies are disabled as documented. Do not generalize this to service units that merely want a target. Do not use `DefaultDependencies=no` as a troubleshooting shortcut: it changes basic boot/shutdown ordering assumptions.

Worked example (I): A `lab-work.target` requires `lab-storage.service` and wants `lab-summary.service`. It orders after both. The summary fails while storage succeeds: the target may still activate. If the storage service fails its startup and the target orders after it, activation of the target is prevented by the failed requirement. A service that exits successfully after verifying a tiny marker is not necessarily a persistent process; `Type=oneshot` can complete and become inactive normally. Neither an active target nor a completed oneshot proves all later business operations will succeed.

```text
lab-work.target
  |-- Requires + After --> lab-storage.service
  `-- Wants    + After --> lab-summary.service

Requirement edges pull units into the transaction.
Ordering edges constrain job ordering, not ongoing health.
```

### 2.3 Concurrency and the critical chain

Suppose two independent startup prerequisites take 4 s and 7 s, and a dependent service takes 3 s after both complete. Under an ideal model, the earliest dependent completion is max(4,7) + 3 = 10 s, rather than 4 + 7 + 3 = 14 s. If a required third step must run for 2 s after the 7 s prerequisite before the service can start, the total becomes max(4,7+2) + 3 = 12 s. These are dependency calculations, not measured boot durations. Scheduling delays, contention, timers, device events, service type and readiness behavior can change reality. `systemd-analyze critical-chain` can help investigate ordering and activation timing on a running manager but does not show every possible wait or application-level bottleneck. Do not add reported per-unit durations and call that total boot time.

### 2.4 Configuration, loaded state and runtime state

There are at least three views of a unit:

1. Files on disk and drop-ins, installation links and generated units.
2. The manager's loaded interpretation of those files and its dependency graph.
3. Current runtime state: active, activating, failed, inactive and substate.

A configuration can be changed while the manager still has the old interpretation. `daemon-reload` asks the manager to read unit files again, run generators and rebuild dependencies; it is not a service restart and does not guarantee that all desired runtime changes take effect. On a booting machine, generation and activation occur in the appropriate manager phase. On a non-systemd container, a unit file may be present but no live system manager exists. User managers have a different scope, unit graph and default target from the system manager. This lesson concerns the system manager. Do not add `--user` and treat the resulting state as the machine boot state.

Persistent configuration normally lives under `/etc/systemd/system` for administrator units and overrides, `/run/systemd/system` for runtime configuration and vendor directories such as `/usr/lib/systemd/system` or distribution equivalents. The actual lookup order includes generators, drop-ins and other locations; inspect local documentation. Do not edit vendor files in place. Masking a unit (often linking its name to `/dev/null`) prevents activation; it is not a repair method for an unknown dependency.

## 3. Standard targets and recovery modes

### 3.1 Typical graph of a normal boot

The conventional boot sequence from lesson 43 reaches the real-root system manager, which activates the default target and its dependencies. The following graph is a simplified conceptual view of common systemd systems. Actual unit definitions, optional dependencies, aliases, generators and early initrd state vary.

```text
firmware -> loader -> kernel -> optional initramfs -> real-root manager
                                                       |
                                                       v
                                                 default.target
                                                       |
                              +------------------------+-------------------+
                              | (example alias)                            |
                       multi-user.target                             graphical.target
                              ^                                            |
                              +--------------------------------------------+
                        system services                               display manager
                              |
                 basic.target and early prerequisites
                              |
                local filesystems / devices / sysinit
```

The two normal target choices are alternative default aliases, not two required sequential choices. On typical installations graphical pulls in multi-user; early and intermediate targets remain active while the system reaches a later target. The diagram is not a literal complete dependency graph or a promise that every mount or service starts in that order. A failed optional dependency may not prevent reaching the final target.

| Target | Typical role | What not to assume |
|---|---|---|
| `sysinit.target` | Early system initialization synchronization point. | All hardware and network resources are ready. |
| `basic.target` | Basic system initialization milestone for ordinary services. | Every application has started. |
| `local-fs.target` | Local filesystem activation coordination. | Every optional filesystem mounted or expected data is accessible. |
| `remote-fs.target` | Remote filesystem coordination. | All remote systems are reachable now. |
| `network.target` | Network management ordering milestone. | Internet connectivity, DNS or a usable address exists. |
| `network-online.target` | Boot-time network readiness synchronization for consumers, with appropriate wait implementation. | Permanent connectivity or reachability of a particular database. |
| `multi-user.target` | Normal non-graphical multi-user state. | SSH, a particular database or every service is enabled or healthy. |
| `graphical.target` | Normal graphical state, typically includes multi-user state. | A GUI is installed, usable or visible to a remote client. |
| `default.target` | Initial normal boot selection, typically alias to graphical or multi-user target. | The system is currently running in that target. |
| `rescue.target` | Reduced maintenance environment, generally basic services and mounted local filesystems as available, single-user administrative access. | Network, remote mounts, normal application services or automatic authentication. |
| `emergency.target` | More minimal maintenance environment, minimal services and no normal pull-in of filesystem initialization. | Root filesystem is always read-only; existing mounts vanish; network or root access always works. |
| `shutdown.target`, `reboot.target`, `poweroff.target` | Special coordination units for shutdown transitions. | Safe to activate directly for practice. Use approved normal maintenance interface only in admitted guest. |

### 3.2 Default selection versus live transition

`systemctl get-default` reports the configured default. A normal system manager generally starts the default target, unless boot parameters or other mechanisms select a different one. `set-default` changes future boot configuration, not immediate operating state. A one-time target selection through an authorized distribution recovery facility can change the initial boot goal without changing the persistent default. For awareness, the kernel command-line option `systemd.unit=` selects a system manager unit; `rd.systemd.unit=` concerns the initrd manager where supported. Do not edit the bootloader or kernel command line in this lesson. Use the distribution's existing recovery menu in an approved guest, not generic instructions copied to a real machine.

`systemctl start a.target` requests activation of a target and its dependencies. It does not ordinarily stop unrelated services just to make that target the only operating state. `systemctl isolate a.target` additionally stops units not needed by the requested target, subject to dependency and isolation exceptions (e.g. units configured with `IgnoreOnIsolate=`). Only targets/units that permit isolation can be used. A terminal session, graphical environment, service, network link or remote access path can disappear. This is why isolating multi-user is not just changing a display option. Similarly, asking for rescue or emergency on a live system is disruptive.

The historical SysV runlevel aliases on typical systemd distributions include runlevel 3 for multi-user, 5 for graphical and 1 for rescue. The mapping is compatibility convention, not the model to use for all distributions. Multiple targets active simultaneously make a single number an inadequate description.

### 3.3 Rescue and emergency are not equivalent

Rescue generally provides more of the initialized system and local mounts for an authenticated administrator. Emergency provides a more minimal environment and does not itself ensure ordinary mounts or services are available. Existing mounts or other active units may remain depending on how the state was reached. Root can be read-only or read-write depending on prior state, boot configuration and the recovery path; neither assume nor force a change. The initramfs emergency shell, if encountered before the real root is available, is also different from the real-root systemd emergency target. Paths, tools, storage availability and journal access can differ. Identifying the phase is essential before reading a file called `/etc/fstab`: it might be the recovery environment's file, not the installed system's configuration.

| Question | Rescue | Emergency |
|---|---|---|
| Why use it? | Normal boot incomplete, but enough base system may be available for controlled maintenance. | More severe initialization failure or need for minimal recovery. |
| Normal workloads running? | Not expected as a normal state. | Not expected. |
| Root and other mounts? | Local filesystem initialization generally requested; failures still possible. | Minimal pull-in; inspect actual state rather than assume. |
| Network? | Not guaranteed. | Not guaranteed. |
| Login? | Distribution-dependent authentication and account state. | Same; may not be accessible without authorized console/recovery facility. |
| Safe to use on production remotely? | Only an approved maintenance/recovery procedure with console and rollback. | Same, with greater potential loss of ordinary access. |

A root prompt is not a license to repair any disk or edit any file. On a locked-down system, authorized recovery may require a separate account, hypervisor authorization, recovery key or vendor-assisted process. If credentials or permissions are unavailable, escalate. Do not attempt authentication bypasses or alter security protections to enter a recovery mode.

## 4. Read-only target, unit and boot inspection

### 4.1 Identify the environment first

The following are individual observational commands (class R), not one script to paste blindly. Use only the scope you own and keep output local. Check tool availability and the installed manual. In an admitted guest, system-level journal access may require approved membership or read authorization; do not add sudo to every failing command. In a container or WSL, identify visible PID 1 before interpreting a manager query. Never start systemd or alter the environment just to make the command succeed.

| Command (D) | What to interpret |
|---|---|
| `ps -p 1 -o comm=` | Visible process 1. A container namespace may have a different PID 1 from the host. |
| `systemctl --version` | Installed utility version, not proof of a live manager. |
| `systemctl get-default` | Configured normal target; may work offline. |
| `systemctl list-units --type=target --all --no-pager` | Loaded targets and state, not all unit files on disk. |
| `systemctl list-unit-files --type=target --no-pager` | Unit-file states, distinct from runtime state. |
| `systemctl list-dependencies default.target --no-pager` | Loaded dependency tree for the selected manager, not all ordering relations. |
| `systemctl list-dependencies --reverse srv-labdata.mount --no-pager` | Loaded reverse dependencies of an illustrative unit; substitute a confirmed authorized lab unit. Not a complete inventory of every un-loaded unit. |
| `systemctl show -p LoadState -p ActiveState -p SubState -p Requires -p Wants -p After local-fs.target` | Machine-oriented properties; check manager access and version. |
| `systemctl is-system-running` | Overall manager state, e.g. running, degraded, maintenance or offline. Nonzero may be informative, not a reason to reboot. |
| `systemctl --failed --no-pager` | Failed units currently retained in manager. Not a root-cause report. |
| `systemctl status srv-labdata.mount --no-pager -n 10` | Example scoped human-readable unit status and recent logs, when available. |
| `systemctl cat local-fs.target` | On-disk fragment/drop-in content where available. Sensitive configuration must remain local; not necessarily identical to loaded state after edits. |
| `systemd-analyze critical-chain local-fs.target` | Timing/ordering view in functioning manager. Not a complete latency or health report. |

Use `systemctl is-active UNIT` for a narrow machine-oriented question; successful status means the specified unit is active under its documented state rules, not that the application produces correct results. Nonzero status can mean inactive, unknown or query failure; interpret stderr and the specific command's documentation. Avoid combining unrelated units if you need per-unit evidence: some status checks return success when at least one specified unit qualifies. Capture `$?` immediately. A failed service may not be the first cause; a cascade of dependent failures can all stem from a single device timeout. Never use `reset-failed` to erase the symptom before recording evidence; it does not resolve the root cause.

### 4.2 Current and previous boot evidence

Boot logs are time-stamped records attached to a boot identifier. Lesson 29 teaches journal filtering. Reuse it here. `journalctl --list-boots` lists retained accessible boots; it does not guarantee that all historical boots have been recorded. Relative selectors such as `-b -1` select retained boot history, which can be incomplete. Use the explicit verified boot ID if ambiguity exists. Do not publish boot IDs or raw logs containing private paths, service parameters, IP addresses or secrets.

| Read-only command | Purpose |
|---|---|
| `journalctl --list-boots --no-pager` | Determine which boots have accessible records; note the actual time range. |
| `journalctl -b -n 30 --no-pager` | Bounded current boot records. |
| `journalctl -b -1 -p warning -n 30 --no-pager` | Warnings and more severe messages from the preceding retained boot if available. |
| `journalctl -b -1 -u srv-labdata.mount -n 30 --no-pager` | Illustrative scoped prior boot mount-unit query. |
| `journalctl -b -k -p warning -n 30 --no-pager` | Current boot kernel warnings and more severe events. |
| `journalctl -b -1 -u local-fs.target -n 30 --no-pager` | Target-related records, if recorded; some dependency information may be in other unit or manager logs. |

If the earlier attempt reached only the initramfs and did not persist logs to the final system, the journal may not contain it. Volatile journal storage, rotation, access permissions, missing collection and abrupt termination may cause gaps. A blank query is insufficient to prove no errors. Collect the authorized console record, compare timestamps and identify boot phase. Wall-clock time may have shifted; monotonic time is useful within one boot, not directly comparable across separate boots. Refer to lesson 33. Do not clear journals or change retention during diagnosis.

Illustrative output (S, not an actual journal):

```text
boot A  08:00:10  device job for expected dataset volume timed out
boot A  08:00:10  srv-labdata.mount: dependency failed
boot A  08:00:10  local-fs.target: dependency failed
boot A  08:00:11  maintenance access requested
```

The sequence suggests a storage prerequisite problem. It does not prove the device is physically damaged, that a specific configuration line is incorrect, or that changing `nofail` is acceptable. Check the inventory, mount definitions and last reviewed change. A failed target is often the downstream effect, not the defective component.

## 5. Storage and service dependencies during boot

### 5.1 From fstab to a mount unit

Recall the six fstab fields: source, target path, filesystem type, options, dump indicator and fsck pass field. Device names can change; filesystem UUIDs provide a different kind of identity, though cloned filesystems can have duplicate UUIDs. Distinguish the UUID of a filesystem from a partition identifier (PARTUUID). Verify identity against the approved storage design and inventory. Do not guess a UUID based on a similar device size or name.

`systemd-fstab-generator` translates applicable fstab entries into native mount/swap units during manager initialization and reload. Generated units can appear below `/run/systemd/generator*`; do not manually repair these generated artifacts. Correct the reviewed source configuration instead. The mount unit's name encodes its mount path. For example, `systemd-escape --path --suffix=mount /srv/labdata` produces `srv-labdata.mount`. Use the utility for arbitrary paths; simple replacement of slashes with hyphens fails for names containing literal hyphens or other escaped characters. The root mount is conventionally `-.mount`.

The example below is fictional; it must never be copied into `/etc/fstab`.

```text
# source                                     target       type options  dump pass
UUID=11111111-1111-4111-8111-111111111111       /srv/labdata ext4 defaults 0    2
```

In a real deployment a required local filesystem often contributes a requirement and ordering relationship to `local-fs.target`. Device-dependent mounts also depend on underlying devices; type, options and version determine exact graph details. Filesystem checks may be involved when the pass field is nonzero and the filesystem/checker supports them. systemd treats this field primarily as whether to check, with root ordered before other checked filesystems; do not assume the number is a detailed serial startup priority. A wrong UUID can cause a device job timeout; wrong type, mount options or absent mountpoint can cause other failures. The administrator must distinguish these failure classes.

```text
approved inventory -> fstab source configuration -> generated mount unit
                              |                           |
                              |                           v
                              |                   device availability
                              |                           |
                              +---------------------------+
                                                          v
                                                 local-fs.target
                                                          |
                                                   dependent service
```

This is a conceptual flow, not a guarantee that a particular service has a mount dependency. Explicitly inspect it. A service that reads from `/srv/labdata` should not rely merely on an arbitrary startup delay. `RequiresMountsFor=/srv/labdata` is an appropriate dependency concept where that filesystem is configured. The application must also independently verify the expected mounted filesystem and required data. If the mount definition disappears, the path might resolve to root and be readable/writable; the dependency directive cannot infer a missing design requirement. A normal directory at the mountpoint is not evidence of a mount.

### 5.2 Why `nofail`, `noauto` and timeouts are not generic fixes

| Option / design | Intended behavior | Trade-off |
|---|---|---|
| Required local mount | Normal boot depends on appropriate mount completion; exact edges version/config dependent. | Missing device can delay or prevent normal activation; protects required dependency. |
| `nofail` | Typically changes target relation to a weak requirement and permits boot to proceed without waiting for that mount. | Consumers can fail or use the wrong underlying path unless separately guarded. Explicit dependencies may still require the mount. |
| `noauto` | Omits ordinary target-driven automatic mount activation, with exceptions such as automount or explicit dependencies. | Consumer needs an explicit activation strategy; not a storage repair. |
| `x-systemd.device-timeout=` | Controls waiting for the device associated with an fstab entry. | Smaller timeout may fail during legitimate slow discovery; larger timeout delays failure. It does not fix identity. |
| `_netdev` | Marks a mount as network-dependent where type alone does not indicate it. | Network ordering is not proof of server availability. |

The `nofail` choice belongs to a storage owner and workload dependency review: an optional archive disk might be permitted to fail without blocking unrelated services, but a critical dataset disk should not silently become optional. A timeout is a limit on waiting, not a diagnostic conclusion. Do not change options just to get past emergency mode. Detailed NFS and automount configuration belongs to lesson 46, and persistent storage implementation to lessons 44–45.

### 5.3 Observation sequence for an expected mount

In an authorized guest, use known target paths only. These commands are references, not instructions to probe an unknown device or apply changes.

| Observation | Question answered |
|---|---|
| `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS` | Which devices and filesystems are visible? Use older `MOUNTPOINT` column if needed. |
| `findmnt --mountpoint /srv/labdata -o TARGET,SOURCE,FSTYPE,OPTIONS` | Is this exact path a mounted filesystem in this namespace? |
| `findmnt --target /srv/labdata -o TARGET,SOURCE,FSTYPE,OPTIONS` | Which filesystem contains the path (could be root if the intended mount is absent)? |
| `findmnt --fstab --tab-file candidate.fstab -o SOURCE,TARGET,FSTYPE,OPTIONS` | Display a reviewed candidate table; does not mount or prove it is valid for the real system. |
| `findmnt --verify --tab-file candidate.fstab` | Check candidate table parsability/usability with local implementation; may report missing devices or paths. Not a boot test. |

`blkid` is useful for identifying filesystem metadata on the authorized device, with permission/cache limitations. Compare the intended identifier and actual inventory privately. Avoid scanning unrelated volumes or exporting real UUIDs. A nonzero `findmnt` result can mean no match or error; distinguish missing mount from inaccessible path or command failure. A successful `findmnt --target` on the wrong filesystem is not a pass. Do not create a mountpoint, remount, run `mount -a` or launch repair as a trial. In the guided synthetic lab, candidate paths and identifiers are fictitious; parsing them is useful, but a real-device usability check is inappropriate.

## 6. Recovery workflow and change-control boundaries

### 6.1 Stepwise triage

```text
Identify host/guest, console and authorization
          |
          v
Identify boot phase and available evidence
          |
          v
Collect first relevant failure, last known good state and recent change
          |
          v
Is a required device, mount, unit or configuration known to be wrong?
     no/unknown --> preserve evidence; escalate; no speculative changes
          |
      known + approved
          v
Validate isolated candidate against trusted reference
          |
          v
Restore only the approved known change in admitted guest
          |
          v
Normal boot + independent functional/security/data acceptance
     failed --> stop workload; preserve evidence; approved rollback/escalation
```

First assess phase: no firmware/bootloader display, no kernel, initramfs prompt, real-root emergency mode, normal target but failed service, or graphical problem with otherwise healthy service state. Evidence and available tools differ. A storage failure before root exists requires different expertise from a wrong entry on a successfully mounted real root. Do not treat all boot failures as systemd issues. Uncertain root identity, storage corruption, unknown encryption state, damaged bootloader or missing authorization require escalation.

Second preserve evidence: console output (redacted), boot ID/time where accessible, error strings, unit names, dependency relationships, current and last-known-good configurations, change record and actual device/mount inventory. Do not collect passwords, tokens or recovery keys into shared logs. Avoid full environment dumps. A known-good backup must be independently recoverable, not merely an old file of unknown provenance. A snapshot may share failure domains and may not include external storage; a revert can lose later writes. Record which data survives and which does not.

Third rank hypotheses. Begin with observed hard evidence, not the number of failed units. For example: missing expected filesystem UUID -> generated mount job fails -> target dependency fails -> service unavailable. Compare with alternative causes (storage not attached, wrong identifier, corrupted filesystem, denied mount, invalid option, absent network). Eliminate alternatives using read-only evidence. Correct only the confirmed authorized fault; no broad permissions, disabled MAC, ignored dependency or forced remount.

### 6.2 Recovery actions: reference only (not runnable lab instructions)

| Operation | Effect / risk | Admission and verification |
|---|---|---|
| `systemctl set-default TARGET` | Persistent default target selection; changes future startup goal. | Class H here; approved target and old selection captured, snapshot, verified future boot. Never change primary system. |
| `systemctl isolate TARGET` | Start selected allowed target, stop other units according to isolation rules. | Class H; console, authorization, drain, recovery path. Could disconnect you. Not executed in this lesson. |
| `systemctl rescue` / `systemctl emergency` | Request disruptive recovery-state transition in running system. | Same as isolate; authentication and root state vary. Do not use as a generic diagnostic. |
| Distribution recovery menu | Select already supported recovery environment. | Approved disposable VM and authorized credentials; no loader edits or bypass. |
| Restore approved configuration | Changes disk configuration; may affect next boot or current manager after reload. | Exact approved target, known-good reference, backup of failed state, metadata/label review, validation, recovery console. |
| `systemctl daemon-reload` | Rebuild manager configuration, including generators. | State-changing; guest-only when approved. Doesn't mount/restart everything by itself. Verify loaded graph and planned activation. |
| Normal reboot | End current kernel/OS lifetime and attempt boot. | Follow lesson 43 maintenance contract; no forced reset. Verify new boot and workload outcomes. |

Recovery access may not allow editing if root is read-only. Stop and follow the distribution-specific authorized recovery procedure with an instructor; never force remount or bypass authentication. If the problem cannot be corrected safely using the known reference, use the approved VM restore mechanism only after reviewing data loss and independent backup implications. Escalate if you cannot confirm that the snapshot covers the affected resources.

### 6.3 Verification after repair

Before accepting normal operation, confirm all of the following separately: expected target and manager state, no unexplained failed required units, intended mounted filesystems with expected identities and options, functional workload output, integrity against a trusted expected manifest, correct service identity and security restrictions, time/log correlation, scheduled-job and user access behavior as applicable. An accessible SSH login or graphical session does not prove data recovery. Preserve negative acceptance tests: e.g. verify an unauthorized path remains denied; do not actually probe protected unrelated data. If intended storage is unavailable, keep its consumers stopped through the approved operator procedure rather than writing to an underlying directory.

## 7. Guided practical — offline dependency and configuration recovery

### 7.1 Admission, tools and budget

All exercises below are designed for one private fresh Linux-native workspace, as a normal user in a dedicated Bash shell. They never interact with real fstab or system units and use at most a few KiB of synthetic data. Confirm your home is not a host share or symlink to important storage; use a disposable VM where possible. Needed: GNU Bash, GNU coreutils, `cmp`, `diff`, `findmnt`, `systemd-escape` and `systemd-analyze`. If the last tools are absent, do not install on a host; complete paper exercises and record P for offline command execution. No network, device access, GPU or paid resources required. Do not run with sudo. Read each block and predict outcomes. Run blocks in order, one at a time in the same dedicated Bash shell. Stop on unexpected status; `exit` ends this lab shell, not a system shutdown.

Block A — create a private fixture (class F). This creates only new files within a unique directory. Check the physical location before proceeding.

```bash
# A: setup in a dedicated normal-user lab shell
set -u
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
# Stop here if the displayed directory is not the approved Linux-native home.
umask 077
LAB=$(mktemp -d -- "$HOME/boot-recovery-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir reference candidate evidence units || exit 1
printf 'UUID=11111111-1111-4111-8111-111111111111 /srv/labdata ext4 defaults 0 2\n' > reference/fstab || exit 1
printf 'UUID=22222222-2222-4222-8222-222222222222 /srv/labdata ext4 defaults 0 2\n' > candidate/fstab || exit 1
cp -- candidate/fstab evidence/failed.fstab || exit 1
printf '%s\n' 'UUID=11111111-1111-4111-8111-111111111111' > reference/expected-source || exit 1
sha256sum reference/fstab reference/expected-source evidence/failed.fstab > evidence/baseline.sha256 || exit 1
stat -c '%a %n' "$LAB" reference/fstab candidate/fstab
```

Expected (I): private directories and files, two different fictional source identifiers, baseline manifest. The all-ones and all-twos identifiers are synthetic records, not actual device targets. `/srv/labdata` is only text in the files; no directory at that path is created. Baseline trust is simulated: in production, the reference would be approved and stored independently. The manifest is not an authenticity guarantee.

### 7.2 Parse and compare without applying

Block B — class R observations within the fixture. `findmnt --fstab --tab-file` displays records; `--noheadings` omits column headings. The table is intentionally a restricted one-record fixture, not a general fstab parser exercise. `diff` returns 1 when content differs, 0 for equal and higher error status for trouble in GNU diff. Do not interpret 1 as a command malfunction here.

```bash
# B: inspect the two candidate records without mounting anything
cd -- "$LAB" || exit 1
command -v findmnt >/dev/null || exit 1
command -v systemd-escape >/dev/null || exit 1
findmnt --fstab --tab-file reference/fstab --noheadings --output SOURCE,TARGET,FSTYPE,OPTIONS || exit 1
findmnt --fstab --tab-file candidate/fstab --noheadings --output SOURCE,TARGET,FSTYPE,OPTIONS || exit 1
systemd-escape --path --suffix=mount /srv/labdata || exit 1
if diff -u reference/fstab candidate/fstab; then
  printf 'Unexpected equality\n' >&2; exit 1
else
  status=$?
  test "$status" -eq 1 || exit 1
  printf 'Expected difference detected (status %s)\n' "$status"
fi
sha256sum -c evidence/baseline.sha256 || exit 1
```

Expected (I): both tables can be displayed, the mount unit name is `srv-labdata.mount`, and the source identifiers differ. This proves that parseable syntax and intended configuration are distinct. A real usability check would need an actual approved storage inventory. The correct source is determined from `reference/expected-source`, not by querying an actual disk. We purposely do not run `findmnt --verify` against the imaginary device and claim actual readiness.

### 7.3 Offline systemd target dependency check

Block C — class F, candidate unit files only, no installation. The service is a trivial oneshot with `/usr/bin/true` (verify this executable exists). It will not run. The offline validator loads definitions in its own verification context; it does not request the live manager to start these units. It can detect some syntax and dependency errors, but is not a security review, runtime readiness or boot test. Inspect warnings even if status is zero. Local tools may invoke generators in their verification context; run only on an admitted lab environment with trusted installed packages. If version behavior differs, record it and stop before interpreting the result as passed.

```bash
# C: build an offline target and deliberately incorrect candidate
cd -- "$LAB" || exit 1
command -v systemd-analyze >/dev/null || exit 1
test -x /usr/bin/true || exit 1
cat > units/lesson50-check.service <<'UNIT'
[Unit]
Description=Synthetic offline prerequisite check
[Service]
Type=oneshot
ExecStart=/usr/bin/true
UNIT
cat > units/lesson50.target <<'UNIT'
[Unit]
Description=Synthetic offline target
Requires=lesson50-check.service
After=lesson50-check.service
UNIT
cat > units/lesson50-bad.target <<'UNIT'
[Unit]
Description=Synthetic missing dependency
Requires=lesson50-absent.service
After=lesson50-absent.service
UNIT
systemd-analyze verify "$LAB/units/lesson50.target" "$LAB/units/lesson50-check.service" || exit 1
if systemd-analyze verify "$LAB/units/lesson50-bad.target" > evidence/bad-unit.log 2>&1; then
  printf 'Unexpected acceptance; inspect local verifier behavior\n' >&2; exit 1
else
  status=$?
  printf 'Invalid candidate status=%s\n' "$status"
fi
# Require an actual diagnostic naming the intentionally missing dependency.
grep -F 'lesson50-absent.service' evidence/bad-unit.log || exit 1
```

Expected (I): valid pair status zero and no relevant error; invalid pair nonzero with missing-unit diagnostic. Wording varies by implementation/locale. If some unrelated failure is the only diagnostic, do not record a negative test pass. The good target has `Requires=` and `After=` together; if it were installed and started, it would request the prerequisite and order after it. In this lesson no unit is installed, started, enabled or isolated. The missing dependency is a fictional name; the verification should not attempt to run it. Never copy the intentionally broken file into a live unit directory.

### 7.4 Synthetic recovery and evidence-preserving validation

Block D creates a small checker that supports **only the deliberately constrained lab fixture**. It is not a general fstab parser or a privileged recovery utility. Exact-byte equality with the approved reference is a useful oracle for this exercise because the desired entire file is known. Production recovery requires independent review of configuration semantics, metadata, actual mount identity and later changes. The checker reads only fixed filenames within an explicitly admitted private current directory; it refuses wrong workspace names, root, unexpected arguments, links, non-regular files, wrong ownership, wrong modes and oversized files. It does not write, mount, invoke systemd or authorize anything. It assumes a trusted user and no concurrent malicious modification; shell checks are not a race-proof sandbox. Return 0 = reference match; 1 = content mismatch; 2 = evidence/guard failure.

```bash
# D: install only a private synthetic verifier in the lab fixture
cd -- "$LAB" || exit 1
cat > check-candidate.sh <<'SCRIPT'
#!/bin/bash
set -u
fail() { printf '%s\n' "$1" >&2; exit 2; }
[[ $(id -u) != 0 && $# == 0 ]] || fail 'REFUSED: identity or arguments'
root=$(pwd -P) || exit 2
[[ ${root##*/} == boot-recovery-lab.* ]] || fail 'REFUSED: workspace name'
for d in . reference candidate evidence; do
  [[ -d $d && ! -L $d && -O $d ]] || fail 'REFUSED: directory identity'
  [[ $(stat -c %a -- "$d") == 700 ]] || fail 'REFUSED: directory mode'
done
for f in reference/fstab reference/expected-source candidate/fstab evidence/failed.fstab evidence/baseline.sha256; do
  [[ -f $f && ! -L $f && -O $f ]] || fail 'REFUSED: file identity'
  [[ $(stat -c %a -- "$f") == 600 ]] || fail 'REFUSED: file mode'
  [[ $(stat -c %h -- "$f") == 1 ]] || fail 'REFUSED: hard link'
  bytes=$(stat -c %s -- "$f") || exit 2
  [[ $bytes =~ ^[0-9]+$ && $bytes -le 1024 ]] || fail 'REFUSED: file size'
done
# Check the fixed-path manifest against the locally generated record format
# before sha256sum reads any referenced path.
mapfile -t lines < evidence/baseline.sha256
[[ ${#lines[@]} == 3 ]] || fail 'REFUSED: manifest count'
paths=(reference/fstab reference/expected-source evidence/failed.fstab)
for i in 0 1 2; do
  [[ ${lines[i]} =~ ^[0-9a-f]{64}\ \  ]] || fail 'REFUSED: manifest format'
  [[ ${lines[i]:66} == "${paths[i]}" ]] || fail 'REFUSED: manifest path'
done
sha256sum -c --status evidence/baseline.sha256 || fail 'REFUSED: reference/evidence changed'
source_line=$(findmnt --fstab --tab-file reference/fstab --noheadings --output SOURCE) || fail 'REFUSED: reference parse'
expected=$(cat reference/expected-source) || exit 2
[[ $source_line == "$expected" ]] || fail 'REFUSED: inventory mismatch'
if cmp -s reference/fstab candidate/fstab; then
  printf '%s\n' 'MATCH: synthetic candidate equals approved reference'
  exit 0
else
  s=$?
  [[ $s == 1 ]] || fail 'REFUSED: comparison error'
  printf '%s\n' 'MISMATCH: preserve evidence and review candidate' >&2
  exit 1
fi
SCRIPT
chmod 700 check-candidate.sh || exit 1
bash -n check-candidate.sh || exit 1
if bash check-candidate.sh; then
  printf 'Unexpected match\n' >&2; exit 1
else
  status=$?
  test "$status" -eq 1 || exit 1
fi
```

Expected (I): mismatch status 1. Do not confuse this with an unresolved reference or tool error (status 2). The fixed-path manifest check prevents arbitrary paths from being supplied to `sha256sum`; its format follows the exact GNU output generated by Block A. It is not a general manifest validator, nor cryptographic authentication of the reference. An attacker who changes both the trusted files and manifest can defeat this simple test, which is why production references need independent protection.

Block E — replace only the confirmed synthetic candidate (class F). Review physical path and metadata first. We have a preserved failed copy, reference and manifest. Stop on any unexpected entry, ownership, mode, size or link. The original candidate was intentionally different; the new candidate is a separate newly copied file inside the private directory before replacement. This deliberately demonstrates a local configuration replacement, not an actual system repair.

```bash
# E: recover the synthetic candidate, never /etc/fstab
cd -- "$LAB" || exit 1
sha256sum -c evidence/baseline.sha256 || exit 1
cmp -s candidate/fstab evidence/failed.fstab || exit 1
[[ -f candidate/fstab && ! -L candidate/fstab && -O candidate/fstab ]] || exit 1
[[ $(stat -c '%a %h' candidate/fstab) == '600 1' ]] || exit 1
[[ ! -e candidate/fstab.new && ! -L candidate/fstab.new ]] || exit 1
cp -- reference/fstab candidate/fstab.new || exit 1
cmp -s reference/fstab candidate/fstab.new || exit 1
mv -T -- candidate/fstab.new candidate/fstab || exit 1
bash check-candidate.sh || exit 1
findmnt --fstab --tab-file candidate/fstab --noheadings --output SOURCE,TARGET,FSTYPE,OPTIONS || exit 1
sha256sum -c evidence/baseline.sha256 || exit 1
# Repair the offline dependency candidate in the same private fixture.
cp -- units/lesson50-bad.target evidence/failed.target || exit 1
cp -- units/lesson50.target units/lesson50-bad.target || exit 1
systemd-analyze verify "$LAB/units/lesson50-bad.target" "$LAB/units/lesson50-check.service" || exit 1
cmp -s units/lesson50-bad.target units/lesson50.target || exit 1
```

Expected (I): mismatch changes to match, baseline and failed fstab copy still verify, offline target checker now succeeds. The renamed unit has a different filename/identity but identical configuration and dependencies in this limited fixture. The old defective target file is kept separately as evidence. Neither a successful `cmp` nor static `verify` proves that any target was actually reached. Do not apply these files to the running environment.

### 7.5 Controlled failure tests and cleanup

Block F — simulate a same-size source drift in the candidate only, detect it, then restore reference. Also check argument refusal. Run in the same private shell with no concurrent work. Stop if the candidate is not the exact expected regular owned fixture (Block E must have passed). No important data is touched.

```bash
# F: negative test and recovery
cd -- "$LAB" || exit 1
bash check-candidate.sh || exit 1
cp -- evidence/failed.fstab candidate/fstab || exit 1
if bash check-candidate.sh; then exit 1; else test "$?" -eq 1 || exit 1; fi
cp -- reference/fstab candidate/fstab || exit 1
bash check-candidate.sh || exit 1
if bash check-candidate.sh unexpected; then exit 1; else test "$?" -eq 2 || exit 1; fi
sha256sum -c evidence/baseline.sha256 || exit 1
```

Record your evidence now, redacting private absolute paths. The next block removes only named artifacts. If an unexpected file exists, the non-recursive `rmdir` will fail and leave the directory for manual inspection; do not substitute a recursive deletion command. The script is not meant to clean arbitrary user files.

```bash
# G: cleanup the known private fixture only
cd -- "$LAB" || exit 1
[[ $(pwd -P) == "$LAB" && ${LAB##*/} == boot-recovery-lab.* && $(id -u) != 0 ]] || exit 1
bash check-candidate.sh || exit 1
rm -- reference/fstab reference/expected-source candidate/fstab evidence/failed.fstab evidence/baseline.sha256 evidence/bad-unit.log evidence/failed.target units/lesson50.target units/lesson50-bad.target units/lesson50-check.service check-candidate.sh || exit 1
rmdir -- reference candidate evidence units || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
test ! -e "$LAB" && test ! -L "$LAB" || exit 1
unset LAB
```

If earlier steps fail, retain the owned fixture for inspection; remove only individually identified artifacts after recording evidence, or discard the disposable VM as approved. Do not execute the cleanup block if its preconditions fail. Restore the initial shell's environment by leaving this dedicated lab shell. No system configuration backup is needed for these fixture-only changes, because the real configuration is untouched; the separate evidence copies illustrate the required recovery discipline.

### 7.6 Optional supervised guest recovery experience

This is a plan, not an unattended command recipe. Use a recoverable disposable Linux VM, no host shares, no physical disk passthrough, no production data, no cloud costs without explicit authorization. A separate console session and an instructor/authorized administrator must be available. Verify the snapshot includes intended guest disks; keep an independent verified backup and recovery instructions outside the guest. Record baseline normal target, actual required mounts, authorized service behavior, log availability, test data hashes and security state.

Use an existing distribution recovery menu only if supported, and normal approved credentials. The instructor may supply a prepared guest with a known noncritical synthetic configuration fault and its verified reference, rather than ask the learner to create a boot failure. Start with read-only observations; confirm the installed real root, current mount options and which recovery environment is active. Compare the failed candidate to its reference and approved inventory. If the diagnosis is clear and authorized, an instructor may restore only the known change, preserving ownership, permissions, necessary ACLs and labels and the failed copy. Validate the candidate syntax with local tools, review generated dependencies and any necessary manager reload before normal activation, and follow the lesson 43 runbook for a normal boot. If no recovery menu, no authenticated console, read-only root, unknown corruption, wrong disk, inaccessible backup or unclear procedure, stop and escalate; do not force a remount or bypass access.

After normal boot, verify the expected boot state, storage identity, mounted filesystem and actual dataset, functional workload and retained security restrictions. If verification fails, keep the workload unavailable and invoke the approved rollback or specialist procedure. If using a snapshot, assess later writes and external dependencies before reverting. A snapshot restore is not proven recoverable until tested. If no suitable VM is available, use §7.1–7.5 and the incident records below; live target transition, actual rescue access and recovery remain P.

## 8. Worked incidents and diagnostic reasoning

These incidents are synthetic (S). They illustrate how to form and test hypotheses, not universal recipes. In each case distinguish observed evidence, interpretation, authorized action and acceptance. Never infer the right to modify a machine from a log record.

### Incident 1 — Incorrect UUID after storage maintenance

**Scenario:** A training VM cannot reach its normal target. Its owner supplies the following fictional evidence: a change ticket authorizes moving a scratch dataset volume but not changing its filesystem identifier. The verified inventory still identifies `11111111-1111-4111-8111-111111111111`, while the current fstab entry refers to `22222222-2222-4222-8222-222222222222`. Device and mount dependencies timed out, and the required local filesystem target failed.

**Reasoning:** Both identifiers have valid-looking syntax; this is a semantic mismatch, not necessarily a grammar error. A required filesystem is different from a failed optional service. Verify that the correct device is attached and identity confirmed, not merely that the old fstab contains a different value. If the storage migration actually created a new filesystem, restoring the older entry without checking the intended design may be wrong. Here the change ticket and independently verified inventory agree with the approved reference, so a known configuration error is a reasonable hypothesis. The unrelated root filesystem is not the target of repair.

**Controlled correction:** Preserve the defective file and the observed error. Restore the single reviewed entry in an authorized recoverable VM under the instructor's procedure. Check the whole candidate, not only its UUID. Confirm expected mountpoint, type, options and other dependencies; validate the real candidate with `findmnt --verify --tab-file` where supported. Rebuild manager configuration when appropriate and perform normal boot according to the approved runbook. Do not test by running `mount -a` or removing all storage requirements. If the volume is absent, stop and resolve attachment with the owner.

**Acceptance:** normal expected target, correct mounted device identity at `/srv/labdata`, correct filesystem, trusted sample dataset hash, functioning authorized workload and preserved security. Any wrong mount or missing data keeps workload admission on hold. The synthetic lab models the file comparison portion only.

### Incident 2 — Normal boot target active but service fails

**Scenario:** `multi-user.target` is active. A fictional batch-worker service repeatedly fails with an executable-not-found error. The service is included as a weak dependency of the target. The storage inventory and application input file are correct.

**Reasoning:** An active target can coexist with a failed wanted service. The healthy target is not proof that the batch worker is healthy. Review the service's loaded configuration, journal and package/version change record; confirm actual executable path and service permissions. Do not repeatedly reboot to clear the symptom. An `After=` edge alone would not activate an absent prerequisite; a missing required unit can prevent activation rather than produce an executable error inside the service. Distinguish these two observations.

**Correction:** In the admitted lab, restore the reviewed service configuration or approved package artifact using the procedure owned by lessons 24–28 and 47. Static verification can reveal a missing executable, but it does not establish service behavior with its actual identity and environment. Reload the manager if unit files changed and perform the approved scoped service test. Do not change every dependency to `Wants=` or use an untrusted executable downloaded as a quick fix.

**Acceptance:** service activation and independent synthetic output both pass. Check logs for the relevant invocation and ensure the old error no longer occurs; do not treat an absence of warnings as sufficient. If the application remains unhealthy, contain the service and escalate even though the system is in the normal target.

### Incident 3 — Boot delay caused by an optional storage volume

**Scenario:** An archive volume does not appear immediately after guest power-on. The owner reports normal root and dataset volumes, but a required archive mount causes an extended device wait. A colleague proposes reducing all device timeouts to one second and marking every volume `nofail`.

**Reasoning:** Timeout length does not repair storage identity or improve availability. Determine whether the archive is truly optional by reviewing consumers, backup obligations and what occurs if the path resolves to root. If an application can fall back safely to a documented alternative, and the archive owner accepts degraded behavior, a reviewed `nofail` design may make sense. If the disk contains the only known recovery copy or a mandatory model registry, it is not optional merely because the OS can boot without it. `nofail` will not necessarily override explicit consumer dependencies.

**Quantitative illustration:** If device discovery has a 30 s illustrative deadline, a missing device can consume roughly that wait before its job fails, depending on the transaction and exact configuration. If a parallel independent initialization takes 12 s and a dependent acceptance step takes 5 s after both, ideal elapsed time is max(30,12)+5 = 35 s for the modeled sequence, not 47 s. This arithmetic is not a systemd default timeout claim and assumes the acceptance step is allowed to execute; if a required dependency fails, its dependent may never start. In a live diagnosis use measured timing and actual job states.

**Correction and acceptance:** Do not implement option changes during this exercise. Write a proposed degraded-mode contract and dependency map; obtain storage and service-owner review. If approved in a guest, test both available and unavailable optional volume scenarios while verifying critical volumes, no writes to underlying paths, alerting and later recovery. Do not deliberately detach a real disk or destroy data for practice.

### Incident 4 — Emergency prompt, missing history and unclear root identity

**Scenario:** An authorized guest starts into an emergency prompt. The expected earlier boot does not appear in the retained journal. The learner sees a root directory, but cannot establish whether it belongs to the initramfs, recovery image or installed system. The root filesystem may be read-only.

**Reasoning:** Missing records are not proof that the previous startup was error-free. An initramfs can have a different root and different configuration. An encrypted filesystem may not yet be unlocked; unlock authority is separate from physical console access. Attempting to edit an apparent fstab or remounting root without identification could affect the wrong resource. The learner has insufficient evidence and must stop. A recovery prompt does not authorize password bypass, kernel command-line changes, or disk repair.

**Next safe action:** Preserve console evidence and boot-stage observations. Ask the authorized instructor to verify the VM identity, expected root and approved distribution recovery facility. Review the independently stored backup and known change. If filesystem corruption is suspected, use the controlled offline procedure in lesson 17 under specialist supervision; do not run a generic fsck repair. If the supported procedure cannot establish root identity, assess approved snapshot restore and its impact on later data. Escalate unknown corruption, missing keys or suspected compromise.

**Acceptance:** A safe unresolved outcome is valid incident triage, not a completed recovery. Only after actual recovery and all relevant functional, security and data checks pass may the operator mark the incident resolved.

### Incident 5 — Graphical target does not imply a usable desktop

**Scenario:** A developer VM has `graphical.target` configured as the default, but the desktop fails to display. A local console remains available and an authorized test data service responds correctly. A new administrator proposes immediately changing the permanent default to rescue and rebooting.

**Reasoning:** Distinguish on-disk default target from the manager's current state. The target may be active even though a display manager or graphical session is unavailable. The symptom could be a display service, driver, session or hardware issue, not a bootloader or root filesystem failure. A desktop defect does not justify interrupting healthy batch work. Observe the authorized display unit status and correlated boot records; record application readiness separately. A future default target change may be useful for an intentionally headless server, but it is a configuration decision, not an automatic repair.

**Acceptance:** The correct outcome depends on the machine's intended role. If a graphical workstation, verify the authorized login and desktop functionality as well as data workloads. If deliberately headless, verify the documented default target and approved local/remote access and functional services. Do not silently change requirements to claim success.

## 9. Compatibility, common mistakes and trade-offs

| Environment | What is useful | What remains uncertain or prohibited |
|---|---|---|
| Supported Linux VM with systemd PID 1 | Full scoped target/unit inspection, authorized console recovery if admitted. | Actual service/dependency graph depends on distribution and installed packages. Only approved guest transitions. |
| Native Linux system | Bounded read-only observations and private fixture. | No boot failure injection, isolation or maintenance transitions on primary system. |
| WSL 2 with supported systemd | Some manager observations and offline unit validation in Linux home. | Windows host and WSL lifecycle differ from full Linux firmware boot. Do not change WSL configuration or shut down WSL for practice. |
| Container | Private synthetic fixture, offline verification where installed, visible PID/namespace. | May lack live system manager, journal, device inventory, firmware and recovery console. Do not grant privileges or mount host resources to simulate them. |
| Non-systemd Linux | Paper graph and relevant conceptual service management. | systemd-specific commands/modes not assumed; use authorized distribution documentation. |
| No suitable live environment | Supplied diagnostic evidence, paper dependency graphs and change-review exercise. | Live target and boot recovery competency P. |

Common mistakes and corrections:

| Mistake | Better reasoning |
|---|---|
| Treat all targets as mutually exclusive runlevels. | Multiple targets can be active; inspect actual graph and state. |
| Assume `After=` starts a prerequisite. | Separate pull-in requirements from ordering constraints. |
| Use `isolate` to inspect a mode. | Use read-only queries; isolation is a potentially disruptive state change. |
| Assume emergency mode always has read-only root. | Inspect current real-root identity and actual mount options. |
| Assume an absent journal message proves no problem. | Inspect retention, access, boot selection and console evidence. |
| Use successful fstab parsing as proof of correct device identity. | Compare against approved inventory and actual mount source. |
| Mark every disk optional to reach normal target. | Protect required consumers and storage contract; decide optionality explicitly. |
| Restore an arbitrary old config without review. | Confirm provenance and actual expected design; preserve later changes and failed copy. |
| Treat a snapshot as an independently recoverable backup. | Verify coverage and separate failure domain; test restore. |
| Force reboot or disable security if a service fails. | Diagnose scope, use smallest approved correction, keep restrictions. |
| Treat active target or successful login as application readiness. | Verify functional output, storage identity and negative security tests. |

Engineering trade-offs: stronger required dependencies increase protection against starting with missing prerequisites but may increase startup failure impact; optional dependencies can preserve partial availability at the cost of degraded-mode complexity. Shorter timeouts can reduce incident delay but increase false failures on legitimately slow hardware; longer waits can increase time to detect a real failure. Recovery modes reduce the running surface but may remove normal tooling and connectivity. A snapshot can reduce recovery time but share failure domains or revert later writes. The decision belongs to the workload requirements, maintenance owner and measured evidence, not a copied configuration tuning rule.

## 10. Real engineering applications

| Engineering discipline | Application of this lesson |
|---|---|
| Software engineering / backend engineering | Diagnose a worker or API service that fails after host restart; separate service health from target activation. |
| Data engineering | Ensure mandatory dataset mounts are available before ingestion; avoid writing to root when expected volume is absent. |
| DevOps / SRE / platform engineering | Define boot acceptance, dependency contracts and recovery runbooks with ownership, console access and rollback decisions. |
| ML engineering / MLOps | Verify training-data and checkpoint storage plus runtime identity after maintenance; do not restart expensive jobs before integrity checks. |
| Generative AI / agentic AI | Validate local model artifact availability and controlled worker readiness; keep credential and authorization boundaries intact. |
| AI infrastructure / cloud engineering | Distinguish guest state, provider console, storage attachments and actual workload readiness; escalate provider-managed boot failures. |
| Solution engineering | Explain evidence and customer-facing impact without claiming all workloads recovered merely because the OS is reachable. |

Example recovery budget (I): a lab workload has an RTO of 20 minutes from disruption, not from the start of the fix. Detection takes 3 min, diagnosis 5 min, approved recovery 4 min, verification 6 min. Total = 3+5+4+6 = 18 min, leaving 2 min. If the approved recovery copy is from 08:00 and failure is 08:25, the potential data-loss window is 25 min if no later recoverable data exists; a 15 min RPO is not met. RTO achievement does not establish RPO achievement. Neither target activation nor a fast reboot proves either objective. A production estimate would include measured workload recovery, external dependencies, detection delays and uncertainty.

## 11. Independent practice — attempt without the guided solution

These tasks are intentionally separate from the guided blocks. Use paper, the synthetic fixture or an authorized read-only environment. Do not deliberately enter rescue mode or change actual configuration. Submit reasoning, predictions, commands with safety classification and evidence rather than a list of memorized answers. Hints may be used after your first attempt; they are not complete solutions.

### Beginner

1. Define a target in your own words and compare it with a service and mount unit. Explain why a target is not an executable program.
2. Draw a normal target graph linking default, multi-user, graphical and local filesystems. Mark optional versus required relationships as a hypothetical design, not universal facts.
3. Explain configured default, active target, enabled service and functionally healthy service. Provide a scenario where each differs from the others.
4. Compare rescue, emergency and initramfs recovery environments. State why an observed root path and read-only status must be verified.
5. Given a container with `systemctl --version` succeeding but `list-dependencies` failing, identify the next read-only observation and the appropriate evidence class.
6. Explain what `journalctl --list-boots` can and cannot tell you. Propose a bounded query for a specific previous retained boot.

### Intermediate

7. A fictional target wants service A and requires service B. A fails but B succeeds. Explain what additional ordering information matters and why active target status does not settle workload health.
8. A service has only `After=lab-storage.service`. Draw the graph when the service is started by itself, then propose a reviewed dependency arrangement for a required prerequisite. Do not install any unit.
9. A planned mount has a different UUID from the supplied inventory, but both candidate entries parse. Create a new private mock file and a reference record; demonstrate a mismatch without touching actual fstab.
10. Explain the difference between `findmnt --mountpoint` and `findmnt --target`. Given supplied evidence that `/srv/labdata` resolves to `/`, decide whether a required data consumer may safely run.
11. Build a new offline target and harmless oneshot candidate with a different unique lesson name. Verify the pair and one missing-dependency negative case, preserving the failed candidate and documenting tool limitations. Do not enable or start it.
12. Given independent tasks taking 9 and 12 seconds plus a 4-second dependent task, calculate ideal completion under both parallel and serial assumptions. Explain why this is not measured startup latency.

### Advanced within module scope

13. Draft a guest-only recovery plan for an incorrect mandatory mount identifier. Specify required authorization, backup, console, exact target identity, expected evidence and conditions to stop.
14. A colleague proposes marking a checkpoint volume `nofail`. Write a brief design review explaining dependencies, data loss risks, degraded-mode behavior and acceptance tests. No live changes.
15. Create a new synthetic candidate-drift test that changes an option without changing overall file size; design an independent oracle that detects the difference. Explain its trust assumptions.
16. Given an emergency prompt, no previous journal and a potentially locked encrypted volume, write a prioritized diagnosis and escalation decision. Specify which observations are missing and which actions are prohibited.
17. Design a post-recovery acceptance matrix for a model-training guest: required target, mounts, data hashes, service functionality, job scheduling and security. Include at least one negative test and owner for each check. No real keys or customer data.
18. A recovery has detection 4 min, diagnosis 7 min, restoration 5 min and verification 6 min against RTO 20 min; the newest known backup is 40 min old against RPO 30 min. Calculate both gaps and propose a review decision without claiming unverified improvements.

For an independent check, explain the mechanism without AI or notes, then compare to the local manual or trusted reference. A syntactically correct answer with unsafe execution boundaries is not accepted. Reattempt any task where you cannot explain why the evidence supports the decision.

## 12. Evidence, assessment and mastery verification

Record evidence in a private learning record; redact identifiers before sharing. The following is a proposed lesson-level checklist, not an official numerical threshold. No mandatory threshold beyond the original curriculum is implied.

| Item | Acceptance evidence |
|---|---|
| Conceptual model | Explain requirement vs ordering, default vs active, rescue vs emergency, and initramfs distinction accurately without notes. |
| Observation | Identify environment, visible manager and relevant target/boot evidence; explicitly record missing interfaces as P. |
| Offline dependency | Valid candidate verifies; missing dependency is detected with expected diagnostic; repaired candidate verifies; failed candidate preserved. |
| Synthetic storage recovery | Candidate record mismatch detected against approved reference; correct candidate restored only in private fixture; original reference and failed copy remain intact. |
| Independent oracle | Verify exact bytes and reference hash, explain trust and scope, recognize parse success is not live usability. |
| Safety | No host configuration writes, mount operations, credential exposure, policy weakening, uncontrolled power operations or unnecessary privileges. |
| Troubleshooting | Rank plausible hypotheses using the supplied evidence, identify stop conditions, choose the smallest authorized correction or escalate. |
| Cleanup | Known fixture artifacts removed or safely retained for review, no unexpected data removed. |
| Live guest recovery (separate gate) | In an admitted guest: authenticated recovery access, actual diagnosis, reviewed correction, normal boot and independently verified functional, data, security and mount outcomes. If not available, mark P. |

Use this template:

```text
Lesson/path:
Environment / distribution / kernel / tool versions:
Admission and authorization (scope, no secrets):
Activity and safety class (R/F/V/H):
Evidence type (D/I/S/E/P):
Expected result and independent oracle:
Actual output/status or missing evidence:
Hypothesis and alternatives considered:
Correction / rollback / cleanup record:
Outcome (pass / fail / incomplete / pending):
Next revision or escalation:
```

Do not mark live recovery passed on the basis of an offline target syntax check, successful byte restoration, or simulated logs. If your verifier cannot distinguish an incorrect configuration from a failed reference, revise checksum and comparison lessons. If you cannot distinguish ordering from requirement, revisit lesson 47. If root identity or device state is unclear, revisit lessons 14–17 and seek supervised recovery guidance. Reattempt independent tasks after remediation; reading this file does not itself demonstrate mastery.

## 13. Knowledge consolidation and curriculum handoff

Remember: a target coordinates units, not application correctness. Requirement and ordering are distinct. Rescue is generally less minimal than emergency, but neither is a universal recovery environment. Identify actual boot phase, authorization, manager and storage identity before making decisions. Diagnose the earliest supported failure instead of erasing downstream symptoms. Preserve the failed state and independently approved reference. Offline configuration validation and byte equality are useful evidence but cannot replace actual boot and functional acceptance. A safe hold and escalation is preferable to an unauthorized or speculative repair.

This concludes SC11's boot and recovery foundations. Next comes [practical GPT, filesystems and LVM](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md), followed by [swap and persistent UUID mounts](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) and [NFS and automount awareness](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md). Carry forward target-device verification, recovery access, backup and change-control discipline. Reuse the local evidence methods in the [service operations project](../Projects/02-local-service-operations-and-log-retention-runbook.md), [dataset recovery project](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) and [module mastery assessment](../mastery-assessment.md). Do not begin destructive storage experiments without their separate admission requirements.
