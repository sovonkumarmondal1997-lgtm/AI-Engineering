# Laboratory navigation, safety and completion register

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Directory:** `Labs/`  
**File:** `README.md`  
**Scheduled position:** 59/70

> Read this guide before any formal laboratory execution. Reopen it before each new environment, privileged phase, recovery drill and independent attempt. This is a navigation and admission contract, not a script, a permission grant, a completed assessment or a replacement for the eight laboratory files. Follow the specific lab's tighter restrictions. Stop and request review when the requirements conflict or the environment does not support them.

## 1. Mission and learning outcomes

The eight laboratories convert foundational Linux administration knowledge into demonstrable engineering skills. Work with small, synthetic inputs. Predict the state, inspect the mechanism, perform the smallest admitted operation, compare actual results with an independent reference, handle a controlled failure, restore the approved state and explain the result without copying an answer. The objective is safe, reproducible administration, not speed of command recall or a claim of production readiness.

After completing the appropriate practical and independent gates, you should be able to:

- Identify filesystems, paths, metadata, storage usage and identity without assuming host visibility.
- Implement and verify a least-privilege access policy using actual distinct test identities in an isolated guest.
- Package and restore data; distinguish content, metadata, inventory and functional verification.
- Review repository trust and a package transaction; verify the actual installation and recovery.
- Investigate a controlled service and scheduled job using actual lifecycle, execution and output evidence.
- Create and verify a recoverable backup generation; measure a bounded recovery and explain its failure-domain limitations.
- Collect honest, redacted evidence, stop on a scope violation, remediate discrepancies, defend independent decisions and preserve recovery options.

The study target is foundational Linux administration for software, data, ML, AI and infrastructure engineering. Advanced storage provisioning, live disaster recovery, production patching, security policy modification and detailed performance engineering are not extra requirements to add to this lab directory. The module's later lessons and projects own their distinct scope.

## 2. Complete inventory and execution sequence

The original filenames and order are fixed. The README is the ninth file in generation order but is the first file to read. Do not renumber or add a ninth practical lab.

```text
Labs/
├── 01-filesystem-map-and-inode-inspection.md
├── 02-users-groups-permissions-and-acl-lab-in-disposable-vm.md
├── 03-disk-capacity-and-inode-diagnosis.md
├── 04-archive-checksum-and-restore-verification.md
├── 05-package-installation-and-repository-inspection.md
├── 06-systemd-service-status-and-journal-investigation.md
├── 07-scheduled-job-with-cron-or-systemd-timer.md
├── 08-backup-and-restore-drill-in-sandbox.md
└── README.md
```

| Lab | Purpose | Main theory | Operation scope | Suggested active hours |
|---|---|---|---|---:|
| [01 — Filesystem map and inode inspection](01-filesystem-map-and-inode-inspection.md) | Map the visible hierarchy and mounts; verify file-object identity, links and bounded search results. | SC01 (01–03, 11–12) | R/F; indexed-search S alternative | 2–3 |
| [02 — Users, groups, permissions and ACLs](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | Implement a four-role shared workspace; prove access, ACL masks, inheritance, sticky behavior and membership refresh. | SC02 (04–10) | R/F rehearsal + V mandatory | 4–6 |
| [03 — Disk capacity and inode diagnosis](03-disk-capacity-and-inode-diagnosis.md) | Separate byte and inode utilization, apparent and allocated lengths, and open-reference retention. | SC03 (13–18) | R/F + S capacity incidents | 3–4 |
| [04 — Archive, checksum and restore verification](04-archive-checksum-and-restore-verification.md) | Create trusted tar and ZIP, compare codec output, restore into fresh paths and verify bytes and metadata. | SC04 (19–23) | R/F; optional codec comparisons | 3–4 |
| [05 — Package installation and repository inspection](05-package-installation-and-repository-inspection.md) | Identify trusted package candidates, simulate dependencies and actually install and smoke-test one approved package. | SC05 (24–26, 40 plan) | R/F/S rehearsal + V mandatory | 4–6 |
| [06 — Systemd service status and journal investigation](06-systemd-service-status-and-journal-investigation.md) | Validate unit candidates, inspect actual user-service and journal evidence, diagnose failure and verify recovery; preview rotation. | SC06 (27–30, 47) | R/F/S rehearsal + V mandatory | 4–6 |
| [07 — Scheduled job with cron or systemd timer](07-scheduled-job-with-cron-or-systemd-timer.md) | Predict schedule, verify actual scheduler-generated marker, prevent duplicate work, disarm and restore baseline. | SC07 (31–34, 47) | R/F/S rehearsal + V mandatory | 3–4 |
| [08 — Backup and restore drill in sandbox](08-backup-and-restore-drill-in-sandbox.md) | Review copy scope, create a generation, restore independently with source name absent, detect corruption, measure recovery and preserve source. | SC10 (38–39) + SC04 | R/F/S; actual local restore | 3–4 |

Suggested active effort: **26–37 hours** across the eight practical labs, including their guided and independent work as stated in the lab headers. This is the arithmetic sum of the proposed ranges, not an extra allocation to add to the roadmap's module-wide estimate. Provisioning, blocked capability remediation and review may add time; Lab 07 explicitly excludes guest provisioning. No purchased GPU, cloud instance, external dataset or paid software is required. Use mastery and safe access rather than a time target to decide when to advance.

### 2.1 Study order versus execution order

Study in the numbered sequence: Lab 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08. Review the corresponding theory before each. Reuse evidence from earlier labs, but create fresh fixtures for each guided/independent attempt. Earlier lab results are not live evidence for a different target. Read the module's [README](../README.md) and Stage 1 overview for prerequisite and safety guidance; if a scheduled supporting file has not yet been generated or is inaccessible, record that gap and seek mentor admission rather than assuming its contents.

The roadmap asks for the privilege preview (lesson 10) before account creation, recovery preview (lesson 38) before live storage changes or patching, and systemd inspection before a patch execution. Lab 05 is a single reviewed utility installation, not a general OS upgrade. Its plan-only patch prerequisite does not authorize patching. A real OS patch must wait for the later service and backup gates. Lab 02 tools may be preinstalled by the mentor using the principles of Lab 05; this does not require premature execution of Lab 05 or installing anything from within Lab 02. Lab 06 may use an approved prebuilt guest, not ad hoc packages on the host.

When one lab is blocked, you may study later documented mechanisms, rehearse safe independent skills and prepare evidence templates with mentor approval. Keep the prerequisite gap visible; no dependent V operation or project admission proceeds until its required gates pass. This is not permission to skip an unfinished lab. In particular, Lab 07 requires Lab 06 or equivalent demonstrated service/journal knowledge, and Lab 08 reuses Lab 01/03/04 verification skills. Do not use a successful independent variant to waive any missing mandatory live gate.

### 2.2 Associated theoretical learning paths

The following navigation includes the actual lesson links from the lab files, including secondary prerequisites. Read the lab's prerequisite table for the specific knowledge to reuse. A link identifies a curriculum location; if the lesson has not been delivered or is unavailable, record P and obtain the relevant material before using it as a prerequisite. The first-column lab links in §2 take you to the executable instructions.

**Lab 01 — Filesystem map and inode inspection**

- [01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md)
- [02-proc-sys-dev-and-virtual-filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md)
- [03-file-types-inodes-links-and-directory-entries](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md)
- [11-find-by-name-type-size-time-owner-and-permissions](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md)
- [12-locate-updatedb-and-search-index-awareness](../SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md)

**Lab 02 — Users, groups, permissions and ACLs**

- [04-users-groups-uids-gids-and-id-groups-getent](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md)
- [05-passwd-useradd-usermod-userdel-and-group-management](../SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md)
- [06-ownership-chown-chgrp-and-permissions-chmod](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md)
- [07-symbolic-and-octal-permissions-and-umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md)
- [08-setuid-setgid-sticky-bit-and-security-implications](../SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md)
- [09-access-control-lists-getfacl-and-setfacl](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)
- [10-sudo-su-least-privilege-and-safe-visudo-concepts](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)
- [42-selinux-apparmor-and-mandatory-access-control-awareness](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md)
- [49-selinux-and-apparmor-denial-diagnosis](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

**Lab 03 — Disk capacity and inode diagnosis**

- [13-df-du-filesystem-capacity-and-inode-usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)
- [14-lsblk-blkid-findmnt-and-storage-device-inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md)
- [15-mount-umount-fstab-and-safe-read-only-mounts](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md)
- [16-partitions-filesystems-lvm-and-raid-awareness](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md)
- [17-filesystem-checks-fsck-and-offline-recovery-awareness](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md)
- [18-sync-buffered-writes-and-data-durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md)
- [44-gpt-partitions-filesystems-and-lvm-practical-basics](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md)

**Lab 04 — Archive, checksum and restore verification**

- [19-tar-archive-creation-listing-and-safe-extraction](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md)
- [20-gzip-gunzip-zcat-bzip2-xz-and-zstd](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md)
- [21-zip-unzip-and-archive-integrity](../SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)
- [22-sha256sum-sha512sum-and-checksum-verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)
- [23-cmp-diff-and-file-integrity-comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)
- [38-backup-copy-rotation-restore-and-verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

**Lab 05 — Package installation and repository inspection**

- [24-apt-apt-cache-dpkg-and-debian-package-management](../SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md)
- [25-dnf-rpm-and-other-distribution-package-managers](../SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md)
- [26-package-repositories-signatures-updates-and-pinning](../SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md)
- [40-os-patching-service-restart-and-rollback-planning](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)

**Lab 06 — Systemd service status and journal investigation**

- [27-systemd-service-units-and-systemctl-status-start-stop](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md)
- [28-systemctl-enable-disable-restart-and-daemon-reload](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md)
- [29-journalctl-filtering-boot-unit-time-and-priority](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)
- [30-var-log-logs-logrotate-and-retention](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md)
- [47-custom-systemd-service-unit-configuration](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

**Lab 07 — Scheduled job with cron or systemd timer**

- [31-cron-crontab-and-scheduling-syntax](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md)
- [32-systemd-timers-at-and-time-based-job-management](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md)
- [33-system-time-timedatectl-and-chrony-awareness](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md)
- [34-hostnamectl-localectl-and-host-configuration](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md)
- [47-custom-systemd-service-unit-configuration](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)
- [29-journalctl-filtering-boot-unit-time-and-priority](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)
- [37-ssh-key-file-permissions-and-local-secrets-hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md)

**Lab 08 — Backup and restore drill in sandbox**

- [38-backup-copy-rotation-restore-and-verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)
- [39-rsync-local-backups-dry-run-and-exclude](../SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md)
- [19-tar-archive-creation-listing-and-safe-extraction](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md)
- [20-gzip-gunzip-zcat-bzip2-xz-and-zstd](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md)
- [21-zip-unzip-and-archive-integrity](../SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)
- [22-sha256sum-sha512sum-and-checksum-verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)
- [23-cmp-diff-and-file-integrity-comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)
- [06-ownership-chown-chgrp-and-permissions-chmod](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md)
- [13-df-du-filesystem-capacity-and-inode-usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)
- [14-lsblk-blkid-findmnt-and-storage-device-inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md)
- [18-sync-buffered-writes-and-data-durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md)


## 3. Entry diagnostic: demonstrate before acting

Before the first practical, retrieve the preceding Stage 1 module's evidence and use the following six demonstrations. Use a mentor-approved environment and a fresh fixture; these are admission prompts, not solved exercises. A failed demonstration means revisit the relevant prerequisite and try a different small case.

| Diagnostic | Required demonstration | If not yet demonstrated |
|---|---|---|
| Host, guest and identity | Identify the execution context and ordinary effective identity; explain what resources are shared with the host | Revisit Stage 0 OS and virtualization concepts and Module 01 environment setup |
| Files and paths | Create a private synthetic fixture only in an admitted location; explain absolute/relative paths, quoting, link resolution and why a host share is excluded | Revisit Module 01 path and file operations |
| Argument prediction | Predict the arguments a quoted command receives; identify an installed command's documentation and version | Revisit shell expansion and command syntax |
| Status and output | Distinguish stdout, stderr, exit status and independent correctness; explain a successful empty result versus a failed query | Revisit pipelines, redirections and exit codes |
| Small script | Write and explain a small bounded script that checks failures, handles predictable paths and does not expose credentials | Revisit functions, conditions, arrays, error handling and safe execution |
| Change and recovery | Explain least privilege, stop condition, independent backup versus snapshot, and the recovery owner | Revisit Stage 1 safety and module lesson 38 preview |

Additional readiness by lab: Lab 01 requires device/inode identity and traversal concepts; Lab 02 requires octal permissions and process versus account credentials; Lab 03 requires storage units and mount boundaries; Lab 04 requires predictable file lists and a digest reference; Lab 05 requires dependency and repository trust concepts; Lab 06 requires unit scope and a known expected marker; Lab 07 requires time-zone/locale and service knowledge; Lab 08 requires capture consistency, exclusions and independent recovery. Predict first; consult documentation to check the prediction, then independently defend the mechanism.

## 4. Select the computing environment and admit it

The primary track is a supported Ubuntu LTS or equivalent supported Debian-family disposable VM. Choose an image whose provenance and release are approved; use a version-specific manual rather than guessing based on a command name. An optional Fedora/RHEL-compatible guest is useful for RPM/DNF comparison only; no second guest is required for this directory's mandatory labs. The guest must be recoverable without relying on the same account or service that is being changed. A VM by itself does not guarantee isolation: confirm host shares, physical passthrough, attached disks, network access, credentials and snapshot coverage.

| Environment | Permitted route | Do not infer |
|---|---|---|
| Dedicated supported Linux VM | R/F, and V only with specific approval, tools, recovery console and baseline | No automatic permission to use root, change devices, or access production |
| Existing native Linux | R/F only for approved local targets in a private Linux-native fixture | Existing administrator access is not permission to alter the host |
| WSL 2 | R/F where GNU tools and Linux-native filesystem semantics match; confirm each lab's exact scratch contract | systemd availability, Windows-mounted POSIX permissions and full VM recovery are not assumed; no V substitution here |
| Isolated ordinary-user container | R/F with documented mount, procfs, capability and filesystem visibility; offline rehearsal | Installed systemd tools do not establish working manager/journal; never use privileged container, host socket or bind-mounted real data |
| Shared/cloud/production environment | No mutation under this curriculum; use only a separately admitted isolated guest | No permission merely because a shell is accessible; no paid infrastructure needed |
| No compatible live environment | D/I/S preparation and paper reasoning; P for unmet live requirements | Simulations and author test results are not learner live evidence |

### 4.1 Operation classification

| Class | Meaning in this directory | Examples | Admission |
|---|---|---|---|
| R | Bounded observation, not intended mutation | Known-path `stat`, `df`, `findmnt`, scoped `id`, selected package query | Normal user, known local target, output bound, redaction |
| F | Modification restricted to newly created private synthetic fixture | Link, rename, small archive, local backup, chmod on owned file | Ordinary user, approved location, exact inventory, no other writer, cleanup plan |
| V | Separately approved disposable-guest operation (may or may not require admin privileges) | Lab 02 test accounts, Lab 05 trusted install, Lab 06 user service, Lab 07 user schedule | Guest identity, authorization, console, recovery baseline, exact change and rollback |
| H | High-impact operations outside these eight labs; prohibited here | Partition/format/LVM, fstab/mount/swap, boot/rescue, filesystem repair, MAC or kernel-policy changes | Do not execute here. Roadmap permits separately scoped supervised high-impact lesson work in appropriate guest/disk only, not a blanket H permission. |

S denotes simulated evidence/activity, not a permission class. The roadmap calls H high impact, while several individual lab files use H for prohibited host/destructive operations. For all eight laboratories the operational rule is the same: no H operation, no change outside the exact permitted R/F/V scope. A V operation need not be root (user services/timers are V here because they change live scheduler state). A root guard cannot detect every privilege or prove authorization. Read-only path traversal may trigger an automount or block on remote storage; obtain target approval before queries, not after resolving unfamiliar paths.

### 4.2 Admission and setup checklist — record for every attempt

1. Identify the exact lab, attempt ID, date, route (offline or live), learner identity alias, owner/mentor, approval window, permitted and prohibited objects. Record the lab version or digest and the applicable manual version.
2. Confirm supported distribution, release, kernel, shell, filesystem, visibility boundaries, package manager and relevant tool availability. Record the actual capability checks and versions; do not assume based on a binary's presence.
3. Confirm the local scratch path specified by the lab, absence of host shares, network/automount paths, nested mounts and competing writers. Record the physical path and mount identity privately. No arbitrary substitutions for `/tmp` or `/var/tmp`; ask for a reviewed adaptation if the environment fails admission.
4. Record resource limits and actual free byte/inode readings where meaningful. Confirm the appropriate per-lab budget in §5 and the lab itself. An unsupported counter is a limitation, not infinity. No disk filling, bulk creation or stress to manufacture evidence.
5. For V, confirm exact approved guest/owner, independent recovery console, known-good snapshot and its coverage, backup readability where needed, no real accounts or services, protected baseline, change plan, expected effects, rollback trigger, and recovery owner. Keep an authorized second console; no host shares or physical passthrough. Stop if the recovery route is unavailable.
6. Confirm prerequisite skills and current learner gate state, reference location and evidence redaction plan. Store evidence in a separate approved private location before cleanup or guest revert; only sanitized selected records may leave the guest through the approved route.
7. Start the lab's own dedicated ordinary-user Bash session and setup block, in order. Do not create a generic fixture and then point the fixed script at it. Record the exact newly created path and identity. A private directory is not a boundary against root, hostile same-UID processes or untrusted binaries.

**Stop immediately** on an unknown path/device/identity, surprising permission prompt, missing mandatory capability, failed admission query, unexpected exit or output, reference mismatch, extra file, symlink or mount identity change, unexplained access, resource-limit violation, network/trust failure, or inability to restore. Keep diagnostic evidence and the last known-good state. Do not bypass a guard or substitute an unsafe command to achieve a green status.

### 4.3 Small read-only preflight rehearsal

This optional preliminary check does not admit any environment. Run it only in an approved ordinary-user Bash session after confirming that `/tmp` is a permitted local path. It uses the GNU/Linux interfaces used by these labs. Record actual status and results privately; a command that fails is a stop condition. The check does not create a fixture or install anything. It checks only shared baseline commands, not every lab's requirements.

```bash
(
    set -u
    uid=$(id -u) || exit 1
    [[ "$uid" =~ ^[0-9]+$ && "$uid" != 0 ]] || exit 64
    for tool in bash stat df find findmnt awk; do
        command -v "$tool" >/dev/null || { printf 'Missing: %s\n' "$tool" >&2; exit 69; }
    done
    printf 'Ordinary-user UID verified; inspect these results privately.\n'
    uname -sr || exit 1
    printf 'Bash: %s\n' "$BASH_VERSION"
    findmnt -n -T /tmp -o FSTYPE,TARGET || exit 1
    df -B1 --output=size,used,avail -- /tmp || exit 1
    df -i -- /tmp || exit 1
)
```

Expected shape: an ordinary-user confirmation, kernel and shell information, containing filesystem/mount, and capacity/inode tables. Actual values depend on the visible environment. The script stops on failed queries; a zero status establishes only successful probes. The learner must evaluate the actual mount, headroom, capability and authorization record with a mentor. Do not run from root or on a remote mount. Do not paste actual device/host identifiers into a public report. If a utility is absent or its syntax differs, consult the installed manual and obtain an approved environment rather than changing the host. Record both successful and failed queries, not only the final status.

## 5. Tools, resource budgets and live capability matrix

This is a planning index, not an installation command list. Read the full utility contract of each lab; record the actual versions of required commands and their optional alternatives. Use the installed manual and distribution documentation; package names vary by release. Select only needed, trusted tools; no arbitrary downloads, external keys or full upgrades. If a mandatory tool is absent, defer to an approved prepared guest, not sudo on the host. Tool presence does not prove compatible flags or functional behavior.

Common GNU/Linux toolkit: Bash, GNU Coreutils (including `id`, `stat`, `mktemp`, `df`, `mkdir`, `rm`, `rmdir` and other lab-specific commands), GNU Findutils, util-linux, awk, and exact local command paths. `cmp` and `diff` are GNU Diffutils on this track. The individual lab contracts are authoritative for the full tool list.

| Lab | Specific tool families / required capability | Optional or alternative | Proposed resource envelope / preflight |
|---|---|---|---|
| 01 | `stat`, `ls`, `ln`, `readlink`, `mkfifo`, `file`, `find`, `findmnt`, Bash and normal POSIX links | locate/updatedb/plocate availability only; index-staleness simulation | <4 KiB regular payload, <24 fixture entries; no device reads or FIFO contents |
| 02 | `id`, `groups`, `getent`, `chmod`, `chgrp`, `sha256sum`, account/group tools, approved sudo/runuser, namei, getfacl/setfacl, POSIX ACL support and four actual test identities | Ordinary-user rehearsal is not alternative to four-account live gates | <16 KiB payload, <40 entries; 4 non-login users, 4 private groups + 1 shared; one approved VM, private `/tmp` rehearsal and approved guest `/var/tmp` |
| 03 | `df`, `du`, `stat`, `truncate`, `lsblk`, `findmnt`, `find`, procfs for one owned descriptor | Unsupported storage counters/open-reference mechanism recorded P; simulated case not live mastery | 16 MiB available, 32 free inodes where meaningful; ≤1 MiB sparse logical length, 16 KiB ordinary file, <2 KiB other strings, <16 entries |
| 04 | GNU tar/gzip/gunzip/zcat, Info-ZIP zip/unzip, SHA-256/SHA-512, cmp/diff, findmnt | bzip2, xz, zstd optional comparisons; unavailable marked P | 16 MiB free, 64 inodes where meaningful; 8,216 B input, raw tar checked ≤32 KiB, output ceiling 64 KiB checked after bounded creation, <64 entries; no untrusted input |
| 05 | APT, apt-cache, dpkg/dpkg-query/dpkg-deb; approved signed repository and supported guest, actual install and smoke test | DNF/RPM paper comparison or separate approved RPM guest; local simulation is rehearsal only | Offline 16 MiB/64 inodes, two tiny packages <32 KiB each; suggested guest 2 GiB free and 1 GiB RAM, review actual network, transaction and snapshot requirements |
| 06 | systemctl, systemd-analyze, journalctl, logrotate; actual user manager and readable user journal for live route | System-scope verifier fallback and synthetic journal only for offline work; previous boot if available | 16 MiB/64 inodes where meaningful; 3 KiB log, small configs, 15 s offline verify/debug timeout, 5 s startup timeout, no actual rotation |
| 07 | systemd-analyze/systemctl/journalctl for timer route; flock, date, timeout; actual scheduler | Dedicated-user cron/crond + crontab instead of user timer; choose one | 16 MiB/64 inodes; tiny files, normally <8 KiB each; one completion, 30 s primary timer, 10 s execution timeout, 90 s observation deadline |
| 08 | `cp`, `stat`, `sha256sum`, `cmp`, `findmnt`, `df`, `du`, `/proc/uptime` and reference verification | rsync preferred; explicit `cp -a` fallback accepted with documented missing rsync; do not label allowlist as dry run | 16 MiB/64 inodes, 43 B source and 33 B selected; small files/logs ≤16 KiB; 300 s point-age and 60 s recovery targets |

The amounts are proposed lab-specific screens, not hard reservations, disk quotas, universal defaults or a guarantee of VM/host headroom. Where the lab says fewer than a limit, do not reinterpret it as permission to expand the fixture to that limit. Snapshot copy-on-write and guest storage can consume host resources; review host budget using authorized interfaces without exposing identifiers. Do not run all labs concurrently. A local sandbox is not an independent backup failure domain. No extra disk is needed for these eight labs; separate approved scratch virtual disks or private multi-VM networks belong to later high-impact lessons, not this directory. Do not attach, partition, format, mount or stress storage to make the labs pass.

### 5.1 Mandatory versus permitted alternatives

| Lab | What can be achieved without live administrative changes | Required actual result for full lab acceptance |
|---|---|---|
| 01 | Ordinary-user map, links and search; permitted stale-index simulation | Actual map, link/inode evidence, bounded searches, failure and recovery, cleanup, independent variant |
| 02 | Permission/umask rehearsal and predicted access matrix | Actual distinct accounts, allowed/denied operations, ACL mask and inheritance, sticky and session comparison, baseline restoration |
| 03 | Actual bounded file/storage counters, modeled capacity cases | Actual object allocation and owned descriptor lifecycle where supported; unmet mandatory observation remains P |
| 04 | Actual tar/ZIP, gzip, restoration and failure tests | Both archives and restoration accepted; optional missing codecs recorded distinctly |
| 05 | Local metadata, package extraction and solver simulation | Approved authenticated repository refresh, actual trusted installation, functional smoke test, removal where appropriate/recovery and baseline evidence |
| 06 | Static verification, direct marker and synthetic log filters, logrotate debug | Actual user-service success/failure/recovery, actual journal and independent functional result; cleanup |
| 07 | Direct script, lock, expression and candidate checks | Actual authorized scheduler-generated result under intended identity, verified cancellation and restored prior state |
| 08 | Actual local backup and restore in sandbox | Fresh accepted generation and independent restore, corruption detected, protected original and good generation, recorded recovery and cleanup; cp fallback allowed |

A simulation is valid evidence for reasoning or an explicitly permitted simulation task. Do not call it an actual observation of the simulated system. For example, executing a filter over fabricated events is E for the filter execution and S for the events. If a permitted optional feature is missing, mark that feature P and explain why the required outcome can still be met. Mandatory live prerequisites never become optional because a tool is unavailable.

## 6. Common execution, safety and cleanup procedure

### 6.1 Before and during a guided attempt

Use the lab's own exact sequence and designated route. Fenced Bash blocks normally share variables and functions in one dedicated session; command examples marked `text` or V are review-only until a mentor admits the corresponding guest operation. A guard may exit that dedicated session on a failure. Read every block, predict the outcome and verify the path and operation class before running it. Do not batch privileged examples. Never paste a placeholder (`DEVICE`, `PACKAGE`, `JOBID`, or a sample path) as an actual target. Capture command status immediately (before other commands change it); handle expected nonzero statuses according to the utility. A command's success does not establish correct content, healthy service, authorization or recovery.

A successful preflight is not a permit to execute arbitrary commands. Specifically:

- No root in ordinary-user labs. Do not grant privileges, read password databases, use actual secrets, create login credentials, alter sudoers, broaden permissions recursively or change MAC enforcement. Test access as the actual ordinary test subject, not as the administrator. Lab 02 account and ACL work is restricted to its approved guest and protected baseline.
- No global searches or device contents; no unrestricted proc/sys inspection. Do not block on FIFO/socket/device content. No filesystem stress, storage modification, real mount or reboot. Keep the file and descriptor experiments tiny and owned.
- Use only newly generated trusted archives, inspected member sets, bounded codecs and empty private destinations; do not use untrusted archives, path traversal demonstrations or extraction into existing directories. A digest from the same untrusted origin is not proof of provenance. Verify inventory and selected metadata as well as bytes.
- Check the supported distribution and approved repository/key scope before any refresh or transaction. Simulated transactions are plans, not installs. No unsigned sources, trust bypass, arbitrary dependency repair, unknown keys, automatic confirmation, full upgrades or unrelated service restart.
- Restrict live systemd changes to the admitted guest user manager and exact lab units. No global service or log config edits, journal vacuum, forced rotation, lingering changes or repeated restarts. A valid unit and a printed marker are separate from actual successful execution.
- Choose one approved scheduler, use explicit identity/environment and bounded execution, observe actual dispatch and disarm the exact schedule. Do not manually generate a scheduled marker, install both alternatives, alter clocks or delete the workspace before checking pending/running jobs and restoring scheduler state.
- Review local copy source and destination, allowlist/exclusion, dry run, reference and new empty destination. No remote transfer, deletion-based sync, overwrite of last good backup or use of actual datasets. A dry run does not reserve the future state; recheck before applying.

If a command returns unexpectedly, stop the phase. Record expected and actual state/status, smallest diagnostic hypothesis, scoped evidence, owner and decision. Do not erase a failure record, retry repeatedly, relax guard conditions or alter the reference until results match. Resume only on a reviewed explanation and safe recovery path. Never equate a static check with a running service, file length with equality or a local backup with disaster recovery.

### 6.2 Guided route and independent route

| Lab | Guided route | Cleanup dependency |
|---|---|---|
| 01 | Seven sequential Bash blocks in one dedicated shell | Restore expected names and links; exact fixture disposal; stale-index simulation leaves no global index |
| 02 | §3 normal-user rehearsal; §§4–9 supervised V steps | Preserve cross-user evidence, restore membership/end sessions; snapshot restore/disposal preferred; manual cleanup only separately reviewed |
| 03 | Seven sequential Bash blocks, modeled incident calculation | Close only the owned lab descriptor, verify expected references and exact fixture absence |
| 04 | Seven sequential blocks, both archives and restoration; optional codecs recorded | Preserve source/archive references through fresh restore; remove only expected names after verification |
| 05 | Offline A–D and G; E/F only in admitted guest | Review removal separately; preserve evidence, restore verified guest baseline; offline cleanup does not erase live obligation |
| 06 | Offline A–D and G; E/F only in admitted guest with working user manager/journal | Stop exact lab units, remove reviewed lab files/reload and verify; preserve failure evidence before restoration |
| 07 | Offline A–D then G; live A–D, E/F then G | Disarm exact timer or dedicated cron entry, verify quiescence and restore previous state before removing referenced workspace |
| 08 | Seven sequential Bash blocks; select approved copy method | Restore original namespace and verify good generation/full source; dispose only approved synthetic copies after evidence and explicit approval |

Guided work teaches the mechanism. Independent work tests whether you can apply it to a fresh case. Complete the lab-specific tasks and reasoning questions without copying guided results. Choose at least one new bounded variant for each lab (or more if the lab/mentor requires it). Record prediction, actual state, independent oracle, negative test and cleanup. Avoid simply changing a filename while leaving all reasoning untested; the variation must require an explanation and independent verification. Do not turn a new variant into a larger or more privileged task.

Suggested variant prompts (not solutions): change one link relationship in Lab 01; adjust a test-role grant in Lab 02; change a bounded apparent/allocated-size case in Lab 03; revise one trusted archive member in Lab 04; reason about a different dependency proposal in Lab 05; change one approved marker condition in Lab 06; predict a new time expression or working-directory failure in Lab 07; alter one required/excluded synthetic path in Lab 08. Get a new approval if the target or state-changing scope changes. Do not reveal independent answers until attempted. Be able to explain command selection, failure and recovery without notes.

### 6.3 End-of-attempt checklist (complete before another lab)

- [ ] Record actual end state, all unexpected outcomes, negative tests and independent checks; retain the failed candidate when safe until diagnosis is reviewed.
- [ ] Preserve redacted evidence privately outside the disposable fixture and before snapshot revert. Do not retain secrets or unbounded logs. Confirm that references were not regenerated from a failed restore.
- [ ] Quiesce only the exact lab consumers, descriptors, scheduled jobs, or services where applicable. No process-wide kill, forced unmount, or unrelated service stop.
- [ ] Check identity, exact paths, ownership/type, link count, mount boundary and expected inventory as required by the lab. Recheck after approval. On unknown entry or failed query, stop and preserve; never use forced recursive removal to make cleanup succeed.
- [ ] Follow the lab-specific cleanup sequence, restore the prior guest configuration or snapshot if required, and verify actual postconditions independently. A snapshot may omit attached storage and external state. Restore/dispose only the correct guest after evidence is preserved. Do not claim package removal is full rollback.
- [ ] Record final cleanup status (verified, held, or pending), unresolved risks, owner and remediation. A retained fixture due to a failed guard is a hold, not cleanup success. No dependent lab that needs the unresolved state may proceed.

## 7. Evidence collection and independent verification

### 7.1 Evidence classes and result types

| Class | Meaning | Record example (illustrative) |
|---|---|---|
| D | Documented behavior, with local version/source | Documentation states a command reports a selected property |
| I | Illustration, calculation or prediction | Predicted three files in a bounded restore |
| S | Simulated incident or fabricated supplied records | Paper full-filesystem incident, fabricated journal |
| E | Actual executed observation in identified environment | Learner's captured status and file-count comparison |
| P | Pending/blocked/unavailable observation | No user manager, no live journal |

Label a calculation with its inputs and units; even when independently calculated, it is not a measured system observation unless its inputs were observed. Record E for local execution of a simulation's code, S for synthetic scenario itself. An author-side test is not your E evidence. Do not paste expected output as actual. Use a stable alias for each redacted UID/GID/inode/device/guest/boot identifier so equality and inequality relationships remain visible; do not alter the actual result to hide a problem. Store unredacted details only in an approved private location if necessary. Never submit passwords, SSH private keys, tokens, real manifests, full environment dumps, full mount tables, account databases, real crontabs or unrelated logs. Avoid publishing credentials in screenshots and shell history.

### 7.2 Evidence dossier template (blank; duplicate per attempt)

This is a record structure, not another curriculum file or a prescribed public upload. Keep it in approved private notes. Evidence IDs refer to records you actually captured; do not invent paths or hashes. Reference the individual lab's full deliverable list.

| Field | Learner entry |
|---|---|
| Lab / attempt ID / guided or independent | |
| Exact lab path / version or digest | |
| Date, time zone and actual clock limitations | |
| Prerequisite evidence IDs and unresolved gaps | |
| Environment alias, OS release, kernel, Bash, filesystem and mount alias | |
| Tool versions, required capability checks, optional unavailable features | |
| Operation class, offline/live route, target and allowed scope | |
| Owner, approval reference, permitted time window and recovery owner | |
| Protected baseline, snapshot/backup coverage and verified recovery route | |
| Resource budget and observed headroom | |
| Synthetic inventory and independent reference ID | |
| Expected state and negative-test prediction | |
| Actual result record IDs and independent verification IDs | |
| Discrepancies, stop decisions and correction/retest IDs | |
| Cleanup/rollback evidence and unresolved issues | |
| Independent variant and defense record | |
| Reviewer, decision date and status | |

For each relevant operation, copy the following row; retain both successes and expected failures. The exact command should be redacted consistently only where necessary; keep enough structure to reproduce the test. Capture stderr separately when meaningful. Use local documentation references for version-dependent interpretation.

| Evidence ID | Phase/class (R/F/V, D/I/S/E/P) | Identity/target alias | Exact command or procedure | Prediction and expected status | Actual stdout/stderr/status | Independent oracle and comparison | Discrepancy/action | Reviewer |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### 7.3 What counts as independent verification?

Independence means checking the claimed outcome against a separately established expectation, not merely rerunning the same operation or accepting its own success message. Use the actual lab's oracle: a pre-copy manifest, known marker, expected member set, process identity, independent arithmetic, expected permissions or protected baseline. Two interfaces may share a kernel or database; matching them is a useful consistency check, not proof of independent underlying hardware or total system integrity. Establish the oracle before the negative test; never edit it to accept a corrupted candidate. Record the scope and what the check does not prove.

| Lab | Core evidence to retain (in addition to admission, negative test, independent variant and cleanup) | Independent check / hold trigger |
|---|---|---|
| 01 | Annotated hierarchy and mount map, device/inode and link-count transitions, exact bounded search sets and statuses, indexed-search observation or simulation | Device+inode equality, expected filename sets, actual payload and restored name; hold on unknown path or false match |
| 02 | Test identity/group inventory, access/default ACL, actual access matrix, mask, inheritance, sticky and old/new session tests | Actual non-root read/append/traverse outcomes, preserved reference, approved membership and baseline; hold on unexplained allow/deny |
| 03 | Filesystem/mount and block/inode capacity table, stat/du values, sparse/dense and link comparison, descriptor lifecycle | Independent unit/math check, correct mount scope, bytes after unlink and descriptor closure; don't claim exact physical reclamation |
| 04 | Trusted source manifest, archive member listings, size/codec table, integrity tests, restored files and metadata | Compare complete expected set, reference bytes, selected metadata, deliberate corruption detection; no extraction of corrupted copy |
| 05 | Redacted release/source/trust evidence, solver plan, approved transaction, actual installed version and executable, before/after inventory | Installed-package query and actual functional smoke test, protected state, removal/revert; simulation alone is insufficient |
| 06 | Candidate config and validation, exact scope, actual success/failure/result and bounded unit/boot/time/priority journal excerpts; logrotate preview | Main result + current invocation + independent marker, good unit preserved, log/state unchanged; no actual manager = P |
| 07 | Candidate, predicted/actual timing, actual scheduled identity, marker, lock/duplicate and failure evidence, cancellation | Fresh scheduler-generated marker compared to UID/time/bytes, no remaining configured/pending/running lab job, prior config restored |
| 08 | Capture contract, generation inventory, reviewed preview or allowlist, pre-copy hashes, restore log, measured point age/duration vs target | Source unavailable by original name, restore from G1 only, exact required set/modes/hashes, corruption rejection and preserved good copy |

## 8. Laboratory completion and mastery register

The six status values below are the roadmap's completion vocabulary. They describe **learner** progress, not file generation or author testing. Start every row at Not started until you record your own activity. Do not infer any learner result from prior delivery or an author review report.

| Status | Decision rule |
|---|---|
| Not started | No learner attempt or admission record yet. |
| In progress | Work admitted and underway; some required gates not yet demonstrated. |
| Documented only | D/I/S work and possibly local rehearsal recorded, but required actual live evidence is absent; identify exact P gates. |
| Live pass | All required applicable actual and reasoning gates, independent practice and verified cleanup accepted by reviewer; explicitly permitted simulated/optional portions recorded separately. Applies also to actual normal-user sandbox labs. |
| Remediation | Attempt produced an unmet criterion, unexpected state or inadequate evidence; record correction and re-test plan; no pass until reviewed. |
| Blocked | Required capability, authorization, safe environment or prerequisite unavailable; record P, owner and safe next step. |

If statuses overlap, record the dominant blocker or remediation and preserve partial evidence. No rounding up, averaging across mandatory gates or changing the status because a deadline has passed. Documented only is a legitimate learning state but not a live pass where actual evidence is required. Optional omissions must be justified by the individual lab and roadmap. Use a reviewer to resolve a disagreement rather than redefining the gate. Never mark an unverified operation as accepted.

### 8.1 Completion register (all eight entries required)

Register the evidence IDs in each row, using §7.2 for detail. The register is intentionally unfilled: no learner evidence has been supplied in this document. Each link leads to the original lab; use the theory index in §2.2 for prerequisite paths.

| Lab | Environment/admission + tool/version record | Guided attempt + evidence | Independent attempt + evidence | Negative test | Cleanup/rollback | Remediation or P gates | Reviewer/date | Status |
|---|---|---|---|---|---|---|---|---|
| [01](01-filesystem-map-and-inode-inspection.md) | — | — | — | — | — | — | — | Not started |
| [02](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | — | — | — | — | — | — | — | Not started |
| [03](03-disk-capacity-and-inode-diagnosis.md) | — | — | — | — | — | — | — | Not started |
| [04](04-archive-checksum-and-restore-verification.md) | — | — | — | — | — | — | — | Not started |
| [05](05-package-installation-and-repository-inspection.md) | — | — | — | — | — | — | — | Not started |
| [06](06-systemd-service-status-and-journal-investigation.md) | — | — | — | — | — | — | — | Not started |
| [07](07-scheduled-job-with-cron-or-systemd-timer.md) | — | — | — | — | — | — | — | Not started |
| [08](08-backup-and-restore-drill-in-sandbox.md) | — | — | — | — | — | — | — | Not started |

For each lab, duplicate the dossier and link it from this register (use the evidence IDs in your private notes). If you attempt a lab twice, keep both attempts; do not replace a failed attempt with a successful one. Record tool versions once per stable environment, but confirm they remain applicable. A mentor should be able to reproduce a bounded independent variation and see both the initial hypothesis and the final evidence.

### 8.2 Individual acceptance-gate register

The following gate identifiers and labels are taken from the eight laboratory files. This compact register preserves their boundaries; the original lab's complete evidence and hold conditions control the decision. Each checkbox starts unchecked. Check a gate only after a reviewer accepts the actual required evidence, and record the evidence ID beside it. A missing mandatory live result is P even if other gates pass. A checkbox does not replace the dossier or reviewer decision.

#### Lab 01 — Filesystem map and inode inspection (8 gates)

- [ ] **A0: safe admission** — Lab README consulted, authorization, normal user, approved local scratch and tools recorded Evidence ID: ______; reviewer: ______.
- [ ] **A1: mapping** — Annotated root map; proc/sys/dev types or explicit supported environment gaps; mount distinction justified Evidence ID: ______; reviewer: ______.
- [ ] **A2: identity** — Actual device/inode relationships and count transitions match predictions; stored target and type confirmed Evidence ID: ______; reviewer: ______.
- [ ] **A3: search** — Both complete expected sets verified, statuses recorded, successful no-match distinguished from failed traversal Evidence ID: ______; reviewer: ______.
- [ ] **A4: index** — Correct stale-name interpretation and implementation limitation; S distinguished from E Evidence ID: ______; reviewer: ______.
- [ ] **A5: recovery** — Original synthetic bytes verified independently, name and count restored Evidence ID: ______; reviewer: ______.
- [ ] **A6: cleanup** — Exact fixture absent; unknown entries trigger hold Evidence ID: ______; reviewer: ______.
- [ ] **A7: independent mastery** — New variant performed, evidence checked, all reasoning defensible without copying guided results Evidence ID: ______; reviewer: ______.

#### Lab 02 — Users, groups, permissions and ACLs (9 gates)

- [ ] **A0 — Admission** — All guest safety, recovery, local filesystem and authorization prerequisites confirmed; `Labs/README.md` read Evidence ID: ______; reviewer: ______.
- [ ] **A1 — Normal-user rehearsal** — Symbolic/octal and umask predictions match actual modes; controlled denial preserves bytes; cleanup verified Evidence ID: ______; reviewer: ______.
- [ ] **A2 — Account provisioning** — Four distinct approved non-login test identities, one shared group, private groups, expected process credentials; no extra privilege Evidence ID: ______; reviewer: ______.
- [ ] **A3 — Baseline workspace** — Verified path and owner/group, setgid/sticky metadata, correct parent search grants and explicit ACL entries; synthetic bytes preserved Evidence ID: ______; reviewer: ______.
- [ ] **A4 — Real role matrix** — Owner allowed, contributor can write, reader read-only, outsider denied; all baseline operations run as actual non-root identities Evidence ID: ______; reviewer: ______.
- [ ] **A5 — ACL mask and inheritance** — Mask-induced reader/contributor denial, owner success, restored intended rights; actual default ACL and group inheritance on new objects Evidence ID: ______; reviewer: ______.
- [ ] **A6 — Sticky and membership** — Actual own-file removal success/other-member removal refusal, fresh/old session distinction, original membership restored Evidence ID: ______; reviewer: ______.
- [ ] **A7 — Least privilege and cleanup** — No unapproved account, privilege, host or policy change; preserved reference; snapshot restoration/disposal or fully audited manual cleanup, independent baseline check Evidence ID: ______; reviewer: ______.
- [ ] **A8 — Independent mastery** — New variant independently implemented with predicted/observed comparison and explanation of at least one unexpected or negative outcome; mentor verifies without relying on guided results Evidence ID: ______; reviewer: ______.

#### Lab 03 — Disk capacity and inode diagnosis (8 gates)

- [ ] **A0 — Safety admission** — Authorized normal user, approved local environment, headroom and tool checks, lab README consulted; no prohibited operations. Evidence ID: ______; reviewer: ______.
- [ ] **A1 — Inventory and scope** — Explicit device columns, path-specific mount identification, environment limits and a correct layer map. Evidence ID: ______; reviewer: ______.
- [ ] **A2 — Capacity and inode math** — Explicit byte and inode tables, independently calculated utilization and reserve interpretation; unsupported statistics recorded. Evidence ID: ______; reviewer: ______.
- [ ] **A3 — Bounded file measurements** — Four names, three objects, correct logical lengths, actual stat/du allocation comparison; sparse behavior verified or documented P. Evidence ID: ______; reviewer: ______.
- [ ] **A4 — Open-reference lifecycle** — Same identity and original bytes after unlink, zero links, own descriptor closed; if not supported, simulation plus P, not live mastery. Evidence ID: ______; reviewer: ______.
- [ ] **A5 — Failure diagnosis** — Missing-path failure and numeric rejection evidence, plus a defensible bytes-vs-inodes-versus-scope hypothesis. Evidence ID: ______; reviewer: ______.
- [ ] **A6 — Recovery and cleanup** — Original synthetic content preserved until planned removal; verified path absence, no extra resources removed or system state changed. Evidence ID: ______; reviewer: ______.
- [ ] **A7 — Independent mastery** — Complete new fixture variant and capacity case without copying results; explain hypotheses, tool choice, limitations and safe escalation without notes. Evidence ID: ______; reviewer: ______.

#### Lab 04 — Archive, checksum and restore verification (9 gates)

- [ ] **A0 — Admission** — Labs README consulted, authorized normal-user local environment, tools and scratch budget verified; no prohibited operations Evidence ID: ______; reviewer: ______.
- [ ] **A1 — Capture contract** — Exactly three intended regular files including hidden version, verified sizes, owner and mode; protected source manifest before capture Evidence ID: ______; reviewer: ______.
- [ ] **A2 — Archive identity and structure** — Both tar and ZIP built from known input, exact member names, inspected types and stored trusted digests; ZIP integrity status observed Evidence ID: ______; reviewer: ______.
- [ ] **A3 — Compression** — gzip round trip matches raw tar; correctly computed ratio and percentages; compare installed optional codecs or record pending Evidence ID: ______; reviewer: ______.
- [ ] **A4 — Restore correctness** — Both new destinations contain only expected regular files; digest/byte comparison, selected metadata and functional marker checks pass Evidence ID: ______; reviewer: ______.
- [ ] **A5 — Failure discrimination** — Truncated compressed copy rejected, same-size corruption detected, missing input distinguished, metadata-only drift detected separately Evidence ID: ______; reviewer: ______.
- [ ] **A6 — Recovery and protection** — Original source and archive digests preserved; failed copy not mistaken for recovery; new retry passes Evidence ID: ______; reviewer: ______.
- [ ] **A7 — Safe cleanup and evidence** — Approved names and mount identities checked; fixture absent; evidence preserved privately, limitations recorded Evidence ID: ______; reviewer: ______.
- [ ] **A8 — Independent mastery** — At least one new practical variant completed without copying the guided answer, reasoning defended and discrepancies corrected Evidence ID: ______; reviewer: ______.

#### Lab 05 — Package installation and repository inspection (9 gates)

- [ ] **A0 Safety admission** — Read lab overview; authorize ordinary-user environment and separate disposable VM; verified recovery access, source and budgets Evidence ID: ______; reviewer: ______.
- [ ] **A1 Environment and repository observations** — Correct distro/manager, installed/candidate distinction, redacted trust assessment Evidence ID: ______; reviewer: ______.
- [ ] **A2 Fixture metadata and integrity** — Both artifact identities, hashes, extracted bytes and types verified; no package record Evidence ID: ______; reviewer: ______.
- [ ] **A3 Solver and failure discrimination** — Correct good plan, named missing dependency, negative digest test, stable database inventory Evidence ID: ______; reviewer: ______.
- [ ] **A4 Live transaction approval** — Supported source, verified metadata refresh, exact candidate and approved dependencies/space, no bypass or unapproved changes Evidence ID: ______; reviewer: ______.
- [ ] **A5 Actual install and functional acceptance** — New installed package record with exact version; expected owned binary and smoke-test output; protected baseline Evidence ID: ______; reviewer: ______.
- [ ] **A6 Controlled removal/recovery** — Reviewed removal when appropriate, verified snapshot restore or authorized disposal; no mistaken rollback claim Evidence ID: ______; reviewer: ______.
- [ ] **A7 Evidence and cleanup** — Redacted complete records, fixture-only cleanup and explicit unresolved issues Evidence ID: ______; reviewer: ______.
- [ ] **A8 Independent mastery** — New practical variation predicted, verified and explained without copying guided results Evidence ID: ______; reviewer: ______.

#### Lab 06 — Systemd service status and journal investigation (9 gates)

- [ ] **A0 — Safety admission** — Approved environment, ordinary user, bounded fixture, recovery access for live route, README consulted Evidence ID: ______; reviewer: ______.
- [ ] **A1 — Static validation** — Good and deliberate-failure units pass selected check; invalid missing executable rejected with matching diagnostic; actual user verification for live route Evidence ID: ______; reviewer: ______.
- [ ] **A2 — Synthetic evidence** — Both direct marker byte comparisons, expected false status, all four query results and invalid-input rejection Evidence ID: ______; reviewer: ______.
- [ ] **A3 — Rotation preview** — Valid debug result, invalid candidate rejected, original log/state and digests preserved, no rotation Evidence ID: ______; reviewer: ______.
- [ ] **A4 — Actual lifecycle** — Approved guest user manager, exact unit, start/stop and actual state/result/enablement evidence Evidence ID: ______; reviewer: ______.
- [ ] **A5 — Actual journal and function** — Bounded actual current-boot unit/time/priority filters, correct marker and result; prior boot if available, otherwise explain Evidence ID: ______; reviewer: ______.
- [ ] **A6 — Actual failure and recovery** — Deliberate failed oneshot, preserved diagnosis, reviewed correction/reload/restart, recovered marker and unchanged good unit Evidence ID: ______; reviewer: ______.
- [ ] **A7 — Cleanup and protection** — Exact offline cleanup and live guest baseline restoration when applicable; no unauthorized changes or secret exposure Evidence ID: ______; reviewer: ______.
- [ ] **A8 — Independent mastery** — Independently designed variant, predicted and observed outcomes, defended reasoning, documented limits Evidence ID: ______; reviewer: ______.

#### Lab 07 — Scheduled job with cron or systemd timer (9 gates)

- [ ] **A0 Safety** — Ordinary user, approved local fixture, resources, authorization and recovery; read Labs README Evidence ID: ______; reviewer: ______.
- [ ] **A1 Schedule reasoning** — Correct fixed-base predictions, timezone, monotonic/calendar and accuracy explanation Evidence ID: ______; reviewer: ______.
- [ ] **A2 Payload** — Five expected negative statuses; current manual marker passes independent byte/UID/time checks Evidence ID: ______; reviewer: ______.
- [ ] **A3 Duplicate safety** — Lock conflict rejected; duplicate leaves hash unchanged; no scheduled marker during rehearsal Evidence ID: ______; reviewer: ______.
- [ ] **A4 Configuration** — Valid pair/candidate reviewed, exact paths and scope, invalid expression or timer rejected Evidence ID: ______; reviewer: ______.
- [ ] **A5 Live execution** — Exactly one demonstrated completion from chosen authorized scheduler, current result and correct identity; no manual substitution Evidence ID: ______; reviewer: ______.
- [ ] **A6 Cancellation/recovery** — Actual schedule disarmed, no future configured activation, no running/pending job, prior configuration restored; offline cleanup not a substitute Evidence ID: ______; reviewer: ______.
- [ ] **A7 Evidence and cleanup** — Clear D/I/S/E/P labels, protected reference, fixture-only cleanup, no unreviewed modifications Evidence ID: ______; reviewer: ______.
- [ ] **A8 Independent mastery** — New variation predicted, tested and defended; reasoning questions answered independently Evidence ID: ______; reviewer: ______.

#### Lab 08 — Backup and restore drill in sandbox (9 gates)

- [ ] **A0 — Safety and scope** — Ordinary identity, private root, mount and resource checks, authorization Evidence ID: ______; reviewer: ______.
- [ ] **A1 — Capture contract** — Exact required/excluded names, quiescent synthetic bytes, correct modes, pre-copy references Evidence ID: ______; reviewer: ______.
- [ ] **A2 — Plan and generation** — Reviewed rsync dry run or explicit cp allowlist, actual fresh copy, exact inventory, digest and metadata Evidence ID: ______; reviewer: ______.
- [ ] **A3 — Independent restore** — Source name absent, G1-only recovery to fresh location, correct set, modes and bytes Evidence ID: ______; reviewer: ______.
- [ ] **A4 — Failure discrimination** — Same-size corruption detected, extra-entry rejection, metadata drift independently rejected Evidence ID: ______; reviewer: ______.
- [ ] **A5 — Recovery objectives** — Predetermined targets, actual measurements and honest comparison, limits identified Evidence ID: ______; reviewer: ______.
- [ ] **A6 — Protection and recovery** — Good generation/reference preserved through all failures, fresh recovery passes, original namespace returned Evidence ID: ______; reviewer: ______.
- [ ] **A7 — Evidence and cleanup** — Redacted dossier preserved, approved fixture-only disposal or documented hold Evidence ID: ______; reviewer: ______.
- [ ] **A8 — Independent mastery** — New practical variant and no-copy explanation; mentor reproducibility check Evidence ID: ______; reviewer: ______.


The register has **70 individual lab gates** (8 + 9 + 8 + 9 + 9 + 9 + 9 + 9). Gate counts are for navigation and tracking, not scoring weights. Record two separate metrics: coverage = number of lab entries with a recorded attempt / 8; live completion = number of reviewer-accepted Live pass entries / 8. Neither metric certifies overall module mastery. A gate count cannot compensate for a critical failed or missing requirement.

### 8.3 Independent mastery and remediation loop

After guided success, create a fresh variant with its own reference and approved scope. Predict the successful result and at least one controlled negative outcome, execute and compare. Defend your reasoning without copying the guided transcript: why these tools and identities, what layer the output represents, what evidence would falsify the conclusion, which parts are simulations, which state was protected and how to stop or restore. A reviewer may ask you to reproduce one small check in a fresh admitted workspace. Do not ask for a full solution before attempting the independent exercise; request a hint or prerequisite explanation if stuck.

If a gate fails, capture the smallest relevant evidence, isolate the discrepancy, identify the affected prerequisite, obtain approval for the smallest safe correction and independently re-test. Record the original failure and the new evidence separately. Missing environment → Blocked/P; incomplete reasoning → In progress or Remediation; a safe paper alternative → Documented only if mandatory live evidence remains missing. Only after the mentor confirms all required gates, verified cleanup and independent work should a row become Live pass.

## 9. Transition to integrated projects and module mastery

Projects are independent implementations, not larger copies of guided solutions. Read the project's own README and acceptance criteria before executing it. The project files and module-level supporting documents are scheduled separately; missing files remain pending, not implied instructions or permission to improvise. Use the linked scope and prerequisites when available.

| Downstream project | Required lab evidence to carry forward | Do not substitute |
|---|---|---|
| [01 — Secure shared data and model workspace](../Projects/01-secure-shared-data-and-model-workspace.md) | Labs 01–03, SC01–03/SC09 as roadmap specifies; verified guest identities, permissions/ACL evidence, bounded storage and rollback | A predicted access matrix or chmod-only rehearsal is not proof of the four-role live policy |
| [02 — Local service operations and log retention runbook](../Projects/02-local-service-operations-and-log-retention-runbook.md) | Service, journal, package preparation and scheduling evidence from Labs 05–07 as applicable; reuse integrity and access controls | Static verification, fabricated journal or manually produced scheduled marker do not certify actual service/scheduler behavior |
| [03 — Verified dataset backup and disaster recovery drill](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) | Archive/capacity/backup evidence from Labs 03, 04 and 08 as applicable; approved consistency, capture and restoration contract | Successful copy status or same-disk copies are not independent disaster recovery |

Use [Projects/README.md](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) for definitive project admission, deliverables and review. Return to the [module README](../README.md), [command cheat sheet](../command-cheat-sheet.md), [command recall and troubleshooting drills](../command-recall-and-troubleshooting-drills.md), [learning notes](../learning-notes.md), [mastery assessment](../mastery-assessment.md) and [practice questions](../practice-questions.md) at the appropriate review point. No supporting document can override the individual lab's safety or live evidence requirements.

Before claiming completion of this directory, verify all eight entries are present and all mandatory applicable learner gates are reviewed, including independent variations, actual live capabilities, negative tests and cleanup. If any remains documented only, remediation or blocked, report that explicitly. Even eight accepted labs do not alone establish module mastery; complete the separate project and mastery requirements. Maintain the original generation sequence and preserve the distinction between learning-material approval, actual practical evidence and learner mastery.
