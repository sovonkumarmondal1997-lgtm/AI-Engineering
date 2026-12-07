# Linux Filesystem and System Administration — Module README

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/` (Stage 1)  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Location:** module root — `README.md`  
**Scheduled file:** 65/70  
**Version:** 1.0 — reviewed navigation candidate; unconditional freeze withheld  
**Audience:** beginner progressing from Linux command-line foundations toward engineering readiness.

## 1. Start here — purpose and scope

This module turns command-line fluency into safe foundational system administration. You will learn to understand and inspect filesystem objects, identity and access decisions, storage layers, trusted packages, local services, schedules, isolation controls, security and recovery. The goal is not to memorize root commands. It is to predict system behavior, choose the smallest authorized operation, independently verify the resulting state and recover when a change fails.

Read this README before starting and again before the exit assessment. Read the Stage 1 overview and safety policy first. Then use the learning sequence below, the individual lesson files, [Labs/README.md](Labs/README.md), [Projects/README.md](Projects/README.md) and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md). Review the relevant acceptance criteria **before** execution. Consult installed-version documentation before each state-changing action. Scheduled supporting-file links describe the intended final repository; they do not assert that every target is present or frozen.

### 1.1 Outcomes

After actual independent mastery, you should be able to:

- Explain the directory namespace, virtual filesystems, inode/link relationships and search boundaries.
- Design and test non-root identities, ownership, modes, ACL inheritance and least-privilege access; distinguish policy configuration from effective authorization.
- Inventory storage, interpret allocated blocks and inodes, reason about mount and durability risks, and recognize when recovery requires escalation.
- Create trusted archives, verify checksums and compare restored content; use approved software repositories and maintenance plans.
- Configure and verify bounded local systemd workloads, logs and scheduled jobs; interpret lifecycle, activation and functional health as different observations.
- Inspect resource limits and isolation, protect synthetic secrets and diagnose mandatory access denials without bypassing protections.
- Preserve versioned backups, restore into fresh targets and measure recovery against stated objectives; document limitations honestly.

This is not an enterprise administrator certification, a production SRE deployment, a complete security program or a distributed storage course. No paid cloud account, GPU or real model training is required. Advanced shell text processing, networking and remote operations, detailed CPU/memory/I/O/GPU investigation, enterprise orchestration and distributed recovery are downstream topics. Awareness and plan-only topics do not authorize actual high-impact changes.

## 2. Original module project tree (verbatim)

```text
02-Linux-Filesystem-and-System-Administration/
├── SC01-Filesystem-Architecture-and-File-Search/
│   ├── 01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md
│   ├── 02-proc-sys-dev-and-virtual-filesystems.md
│   ├── 03-file-types-inodes-links-and-directory-entries.md
│   ├── 11-find-by-name-type-size-time-owner-and-permissions.md
│   └── 12-locate-updatedb-and-search-index-awareness.md
├── SC02-Users-Groups-Permissions-and-Privilege-Management/
│   ├── 04-users-groups-uids-gids-and-id-groups-getent.md
│   ├── 05-passwd-useradd-usermod-userdel-and-group-management.md
│   ├── 06-ownership-chown-chgrp-and-permissions-chmod.md
│   ├── 07-symbolic-and-octal-permissions-and-umask.md
│   ├── 08-setuid-setgid-sticky-bit-and-security-implications.md
│   ├── 09-access-control-lists-getfacl-and-setfacl.md
│   └── 10-sudo-su-least-privilege-and-safe-visudo-concepts.md
├── SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/
│   ├── 13-df-du-filesystem-capacity-and-inode-usage.md
│   ├── 14-lsblk-blkid-findmnt-and-storage-device-inventory.md
│   ├── 15-mount-umount-fstab-and-safe-read-only-mounts.md
│   ├── 16-partitions-filesystems-lvm-and-raid-awareness.md
│   ├── 17-filesystem-checks-fsck-and-offline-recovery-awareness.md
│   └── 18-sync-buffered-writes-and-data-durability.md
├── SC04-Archives-Compression-and-Integrity-Verification/
│   ├── 19-tar-archive-creation-listing-and-safe-extraction.md
│   ├── 20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md
│   ├── 21-zip-unzip-and-archive-integrity.md
│   ├── 22-sha256sum-sha512sum-and-checksum-verification.md
│   └── 23-cmp-diff-and-file-integrity-comparison.md
├── SC05-Package-Management-and-OS-Patching/
│   ├── 24-apt-apt-cache-dpkg-and-debian-package-management.md
│   ├── 25-dnf-rpm-and-other-distribution-package-managers.md
│   ├── 26-package-repositories-signatures-updates-and-pinning.md
│   └── 40-os-patching-service-restart-and-rollback-planning.md
├── SC06-Systemd-Services-and-Logging/
│   ├── 27-systemd-service-units-and-systemctl-status-start-stop.md
│   ├── 28-systemctl-enable-disable-restart-and-daemon-reload.md
│   ├── 29-journalctl-filtering-boot-unit-time-and-priority.md
│   ├── 30-var-log-logs-logrotate-and-retention.md
│   └── 47-custom-systemd-service-unit-configuration.md
├── SC07-Scheduled-Jobs-Time-and-Host-Configuration/
│   ├── 31-cron-crontab-and-scheduling-syntax.md
│   ├── 32-systemd-timers-at-and-time-based-job-management.md
│   ├── 33-system-time-timedatectl-and-chrony-awareness.md
│   └── 34-hostnamectl-localectl-and-host-configuration.md
├── SC08-Resource-Limits-Kernel-Parameters-and-Isolation/
│   ├── 35-ulimit-prlimit-and-resource-limits.md
│   ├── 36-cgroups-namespaces-and-container-resource-awareness.md
│   └── 48-kernel-parameters-and-sysctl-awareness.md
├── SC09-System-Security-Secrets-and-Mandatory-Access-Control/
│   ├── 37-ssh-key-file-permissions-and-local-secrets-hygiene.md
│   ├── 41-filesystem-encryption-and-secret-storage-awareness.md
│   ├── 42-selinux-apparmor-and-mandatory-access-control-awareness.md
│   └── 49-selinux-and-apparmor-denial-diagnosis.md
├── SC10-Backups-Synchronization-and-Restore/
│   ├── 38-backup-copy-rotation-restore-and-verification.md
│   └── 39-rsync-local-backups-dry-run-and-exclude.md
├── SC11-System-Boot-Maintenance-and-Recovery/
│   ├── 43-system-boot-shutdown-reboot-and-safe-maintenance.md
│   └── 50-systemd-targets-rescue-mode-and-boot-recovery.md
├── SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/
│   ├── 44-gpt-partitions-filesystems-and-lvm-practical-basics.md
│   ├── 45-swap-configuration-and-persistent-uuid-based-mounts.md
│   └── 46-nfs-network-filesystems-and-automount-awareness.md
├── Labs/
│   ├── 01-filesystem-map-and-inode-inspection.md
│   ├── 02-users-groups-permissions-and-acl-lab-in-disposable-vm.md
│   ├── 03-disk-capacity-and-inode-diagnosis.md
│   ├── 04-archive-checksum-and-restore-verification.md
│   ├── 05-package-installation-and-repository-inspection.md
│   ├── 06-systemd-service-status-and-journal-investigation.md
│   ├── 07-scheduled-job-with-cron-or-systemd-timer.md
│   ├── 08-backup-and-restore-drill-in-sandbox.md
│   └── README.md
├── Projects/
│   ├── 01-secure-shared-data-and-model-workspace.md
│   ├── 02-local-service-operations-and-log-retention-runbook.md
│   ├── 03-verified-dataset-backup-and-disaster-recovery-drill.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── command-cheat-sheet.md
├── command-recall-and-troubleshooting-drills.md
├── learning-notes.md
├── mastery-assessment.md
└── practice-questions.md
```

**Inventory:** 12 technical subcategories, 50 numbered lessons, eight numbered labs, three numbered projects and nine supporting files (including this README): 70 Markdown entries in 14 subdirectories, excluding the module root. Original lesson numbers are identifiers, not an instruction to sort the files numerically.

## 3. Complete file navigation and purpose

The tables follow the original tree. For each lesson, read the detailed file, use its specific prerequisites and examples, and record one independent mastery check. The descriptions below state intended scope; they are not replacements for the individual material.

### SC01-Filesystem-Architecture-and-File-Search/

Build the filesystem mental model and safe search habits.

| Lesson file | Purpose |
|---|---|
| [01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | Map the rooted namespace, standard directory roles and distribution differences; choose suitable locations for data, configurations and logs. |
| [02-proc-sys-dev-and-virtual-filesystems.md](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Distinguish kernel-exposed procfs, sysfs and device interfaces from persistent storage; inspect only known read-only targets. |
| [03-file-types-inodes-links-and-directory-entries.md](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Relate directory entries, inode identity, metadata, file types and hard/symbolic links; explain link removal and open-file lifetime. |
| [11-find-by-name-type-size-time-owner-and-permissions.md](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Choose scoped find predicates for names, types, sizes, times, ownership and permissions; verify matches without destructive actions. |
| [12-locate-updatedb-and-search-index-awareness.md](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | Explain indexed search, staleness and visibility; confirm indexed results against the live filesystem. |

### SC02-Users-Groups-Permissions-and-Privilege-Management/

Manage identity, ownership and least-privilege access.

| Lesson file | Purpose |
|---|---|
| [04-users-groups-uids-gids-and-id-groups-getent.md](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | Resolve UID/GID, primary and supplementary groups, account lookup and process identity; compare NSS results with actual credentials. |
| [05-passwd-useradd-usermod-userdel-and-group-management.md](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | Plan and verify lifecycle changes for disposable accounts and groups without changing real users or exposing credentials. |
| [06-ownership-chown-chgrp-and-permissions-chmod.md](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Interpret owner/group/other modes, path traversal and safe scoped chmod/chown/chgrp operations. |
| [07-symbolic-and-octal-permissions-and-umask.md](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Calculate octal and symbolic modes and bitwise umask; explain the influence of default ACLs on new objects. |
| [08-setuid-setgid-sticky-bit-and-security-implications.md](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | Distinguish setuid, setgid and sticky bits; use safe shared-directory inheritance and recognize privileged-executable risk. |
| [09-access-control-lists-getfacl-and-setfacl.md](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Read and configure access/default ACLs; predict effective mask-limited permissions and test real non-root access. |
| [10-sudo-su-least-privilege-and-safe-visudo-concepts.md](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Separate authorization from authentication, explain sudo/su and validate candidate policy without weakening real sudoers. |

### SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/

Understand capacity, storage layers, mounting and durability.

| Lesson file | Purpose |
|---|---|
| [13-df-du-filesystem-capacity-and-inode-usage.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Reconcile filesystem block usage, file allocation and inode usage; investigate discrepancies within the approved boundary. |
| [14-lsblk-blkid-findmnt-and-storage-device-inventory.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Relate devices, partitions, filesystem identifiers and mount targets using read-only inventory. |
| [15-mount-umount-fstab-and-safe-read-only-mounts.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | Explain mount lifecycle and fstab configuration; plan exact-target read-only access and rollback with filesystem-specific cautions. |
| [16-partitions-filesystems-lvm-and-raid-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | Distinguish partitions, filesystem formatting, LVM and RAID layers and their capacity/failure implications. |
| [17-filesystem-checks-fsck-and-offline-recovery-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | Recognize filesystem-specific offline consistency checks, prerequisites and escalation; no generic repair execution. |
| [18-sync-buffered-writes-and-data-durability.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Explain buffered writes, writeback and the difference between sync and application-level durability. |

### SC04-Archives-Compression-and-Integrity-Verification/

Package and verify data without losing originals.

| Lesson file | Purpose |
|---|---|
| [19-tar-archive-creation-listing-and-safe-extraction.md](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | Create and inspect trusted tar archives and extract into fresh private destinations with path checks. |
| [20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | Compare compression tools, integrity tests, decompression costs and safe streaming of small synthetic inputs. |
| [21-zip-unzip-and-archive-integrity.md](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | Inspect ZIP members and validate archive integrity before controlled extraction. |
| [22-sha256sum-sha512sum-and-checksum-verification.md](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | Generate and verify trusted SHA-256/SHA-512 manifests; distinguish integrity from authenticity. |
| [23-cmp-diff-and-file-integrity-comparison.md](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Compare bytes and text with cmp/diff and interpret difference versus execution error. |

### SC05-Package-Management-and-OS-Patching/

Use trusted distribution packages and controlled maintenance plans.

| Lesson file | Purpose |
|---|---|
| [24-apt-apt-cache-dpkg-and-debian-package-management.md](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | Inspect Debian package metadata, approved repositories and transaction plans; verify authorized package changes in the guest. |
| [25-dnf-rpm-and-other-distribution-package-managers.md](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | Recognize DNF/RPM equivalents and distribution-specific package lifecycle differences without assuming interchangeability. |
| [26-package-repositories-signatures-updates-and-pinning.md](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | Explain authenticated repository metadata, candidate versions, updates and pinning; refuse untrusted repositories. |
| [40-os-patching-service-restart-and-rollback-planning.md](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Plan approved patch transactions, affected consumers, maintenance windows, validation and realistic rollback options. |

### SC06-Systemd-Services-and-Logging/

Operate and diagnose bounded local services and logs.

| Lesson file | Purpose |
|---|---|
| [27-systemd-service-units-and-systemctl-status-start-stop.md](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | Inspect and operate a named laboratory systemd service; distinguish loaded, active and failed states. |
| [28-systemctl-enable-disable-restart-and-daemon-reload.md](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | Distinguish enablement, runtime start/stop/restart and manager daemon-reload; check effects independently. |
| [29-journalctl-filtering-boot-unit-time-and-priority.md](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Filter authorized journal records by unit, boot, time and priority; interpret missing logs without assuming no failure. |
| [30-var-log-logs-logrotate-and-retention.md](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | Distinguish file logs and journal storage; plan bounded rotation and verify retention without changing global policy. |
| [47-custom-systemd-service-unit-configuration.md](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Construct and validate a narrowly scoped laboratory unit with least-privilege execution and bounded behavior. |

### SC07-Scheduled-Jobs-Time-and-Host-Configuration/

Schedule bounded jobs and understand time and host settings.

| Lesson file | Purpose |
|---|---|
| [31-cron-crontab-and-scheduling-syntax.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | Read cron schedules, environment and account context; design one bounded laboratory job and remove it. |
| [32-systemd-timers-at-and-time-based-job-management.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | Distinguish timers and one-time jobs; verify activation and service outcome separately. |
| [33-system-time-timedatectl-and-chrony-awareness.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | Separate UTC/timezone representation from synchronization and clock accuracy; inspect safely. |
| [34-hostnamectl-localectl-and-host-configuration.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md) | Inspect hostname and locale and explain downstream configuration effects without host changes. |

### SC08-Resource-Limits-Kernel-Parameters-and-Isolation/

Understand process constraints, resource control and isolated views.

| Lesson file | Purpose |
|---|---|
| [35-ulimit-prlimit-and-resource-limits.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | Inspect process limits; demonstrate bounded subshell constraints and distinguish soft and hard limits. |
| [36-cgroups-namespaces-and-container-resource-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | Explain cgroup resource accounting/control versus namespaces and container-visible state. |
| [48-kernel-parameters-and-sysctl-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | Inspect approved kernel parameters and distinguish runtime values from persistent settings; avoid host tuning. |

### SC09-System-Security-Secrets-and-Mandatory-Access-Control/

Protect secrets and diagnose mandatory access decisions without weakening controls.

| Lesson file | Purpose |
|---|---|
| [37-ssh-key-file-permissions-and-local-secrets-hygiene.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | Protect synthetic credential files with restrictive permissions; recognize remaining secret-exposure paths. |
| [41-filesystem-encryption-and-secret-storage-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | Explain at-rest encryption and key/secret storage limitations; no real disk encryption experiment. |
| [42-selinux-apparmor-and-mandatory-access-control-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) | Distinguish discretionary permissions from SELinux/AppArmor mandatory policy enforcement. |
| [49-selinux-and-apparmor-denial-diagnosis.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | Investigate scoped SELinux/AppArmor denials while retaining existing security controls. |

### SC10-Backups-Synchronization-and-Restore/

Build independently verifiable backups and restore procedures.

| Lesson file | Purpose |
|---|---|
| [38-backup-copy-rotation-restore-and-verification.md](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Design versioned copies, retention, restore and independent verification; distinguish backup from availability. |
| [39-rsync-local-backups-dry-run-and-exclude.md](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | Use local rsync dry runs and scoped exclusions; verify actual copies and restored content without deletion-based synchronization. |

### SC11-System-Boot-Maintenance-and-Recovery/

Understand maintenance, boot targets and recovery boundaries.

| Lesson file | Purpose |
|---|---|
| [43-system-boot-shutdown-reboot-and-safe-maintenance.md](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) | Plan maintenance, shutdown and reboot with recovery access and before/after evidence; never reboot the host for practice. |
| [50-systemd-targets-rescue-mode-and-boot-recovery.md](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | Explain systemd targets, rescue/emergency context and recovery access; rehearse only authorized guest recovery. |

### SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/

Apply storage concepts only on appropriate disposable resources; recognize remote dependencies.

| Lesson file | Purpose |
|---|---|
| [44-gpt-partitions-filesystems-and-lvm-practical-basics.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | Relate GPT, filesystems and LVM; practice only on positively identified disposable virtual storage when admitted. |
| [45-swap-configuration-and-persistent-uuid-based-mounts.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) | Explain swap and UUID-based mount persistence; validate plans and avoid changing host swap or fstab. |
| [46-nfs-network-filesystems-and-automount-awareness.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md) | Recognize NFS identity, connectivity and automount dependencies; defer remote configuration depth. |

### Labs/

| File | Purpose |
|---|---|
| [01-filesystem-map-and-inode-inspection.md](Labs/01-filesystem-map-and-inode-inspection.md) | Produce an actual filesystem and inode/search map; compare expected link identity and traversal results. |
| [02-users-groups-permissions-and-acl-lab-in-disposable-vm.md](Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | Use disposable guest identities to test positive/negative permission and ACL invariants, inheritance and cleanup. |
| [03-disk-capacity-and-inode-diagnosis.md](Labs/03-disk-capacity-and-inode-diagnosis.md) | Inspect capacity, allocated space, inodes and mount boundaries without intentionally exhausting resources. |
| [04-archive-checksum-and-restore-verification.md](Labs/04-archive-checksum-and-restore-verification.md) | Create trusted small archives, verify manifests, restore separately and detect a controlled mismatch. |
| [05-package-installation-and-repository-inspection.md](Labs/05-package-installation-and-repository-inspection.md) | Inspect repository candidates and perform only the admitted guest transaction with pre/post checks. |
| [06-systemd-service-status-and-journal-investigation.md](Labs/06-systemd-service-status-and-journal-investigation.md) | Operate the named test service, correlate success/failure with scoped journal evidence and recover. |
| [07-scheduled-job-with-cron-or-systemd-timer.md](Labs/07-scheduled-job-with-cron-or-systemd-timer.md) | Schedule one bounded job, verify actual activation and outcome, then remove the schedule. |
| [08-backup-and-restore-drill-in-sandbox.md](Labs/08-backup-and-restore-drill-in-sandbox.md) | Restore a synthetic copy into a fresh target and verify hashes and expected inventory; preserve the source. |
| [README.md](Labs/README.md) | Navigate laboratory admission, execution, evidence and cleanup. |

### Projects/

| File | Purpose |
|---|---|
| [01-secure-shared-data-and-model-workspace.md](Projects/01-secure-shared-data-and-model-workspace.md) | Implement a role-based workspace with actual allow/deny, inheritance, mask and revocation tests. |
| [02-local-service-operations-and-log-retention-runbook.md](Projects/02-local-service-operations-and-log-retention-runbook.md) | Operate a bounded non-root service with independent health, timer, logging and recovery evidence. |
| [03-verified-dataset-backup-and-disaster-recovery-drill.md](Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) | Retain two verified generations and restore independently using rsync and compressed archives; reject corrupt copies. |
| [README.md](Projects/README.md) | Navigate the three projects and their shared evidence and safety workflow. |
| [project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Apply common and project-specific mandatory gates and proposed numerical rubric; record independent reviewer decisions. |

### Module root

| File | Purpose |
|---|---|
| [README.md](README.md) | Central orientation, navigation, dependency and exit guide (this document). |
| [command-cheat-sheet.md](command-cheat-sheet.md) | Version-aware command reference by intent, privileges, safety class, preconditions and verification. |
| [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) | Closed-notes command selection, hypothesis-driven diagnosis and safe independent practice. |
| [learning-notes.md](learning-notes.md) | Mechanism diagrams, predictions, results, errors, remediation, glossary and revision tracking. |
| [mastery-assessment.md](mastery-assessment.md) | Summative conceptual, command, practical and safety-defense assessment with mandatory gates. |
| [practice-questions.md](practice-questions.md) | Formative retrieval questions and answer checks; revisit gaps before mastery. |

## 4. Curriculum context and admission

### 4.1 Upstream knowledge

The preceding `01-Computer & Digital Foundation/` stage supplies number representation, binary masks, hardware and storage, processes and memory, file formats, virtualization, security, troubleshooting and workstation readiness. Reuse these concepts rather than relearning the whole stage. In Stage 1, use [00-Stage-1-Overview](../00-Stage-1-Overview/README.md) and [01-Linux-Fundamentals-and-Command-Line](../01-Linux-Fundamentals-and-Command-Line/README.md) for lab admission, shell navigation, quoting, command lookup, streams, exit statuses, safe file operations, job control, Bash functions, traps and error handling.

| Reference from Stage 1 overview | When to use |
|---|---|
| [Prerequisites and lab setup](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) | Before choosing a VM or changing anything |
| [Learning plan](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/learning-plan.md) | Before allocating study time |
| [Stage transition](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/stage-0-to-stage-1-transition.md) | Resolve upstream readiness gaps |
| [Command and installation matrix](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/command-reference-and-installation-matrix.md) | Before selecting or installing tools |
| [Official reference register](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/official-linux-reference-and-documentation-register.md) | Before verifying a technical claim |
| [Safe-command execution policy](../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md) | Before every live lab or project |
| [Progress and mastery gates](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/progress-tracker-and-mastery-gates.md) | Record real learning progress |
| [Role-wise skill map](../00-Stage-1-Overview/SC03-Progress-Mastery-and-Role-Readiness/role-wise-linux-skill-map.md) | Connect evidence to engineering roles |

### 4.2 Entry diagnostic (all six required before live work)

| Diagnostic | Independent demonstration | Remediation if missing |
|---|---|---|
| Host/guest and identity | Identify the actual environment and non-root identity, not just the shell prompt. | Revisit virtualization and Linux lab setup. |
| Paths and fixture | Create a private synthetic fixture; explain absolute vs relative paths and establish absence of host shares. | Revisit navigation, quoting and file creation. |
| Command selection | Predict quoted arguments and locate the installed help or manual. | Revisit syntax, expansion and help. |
| Outcomes | Distinguish stdout, stderr, status and independently verified success. | Revisit command composition and exit status. |
| Error handling | Write a small safe script with error checks and no secret exposure. | Revisit Bash and secure automation. |
| Safety and rollback | Explain the permitted target, stop condition, backup and recovery plan. | Revisit stage safety policy and recovery concepts. |

Retrieve prior module evidence. Record pass/fail/pending for each diagnostic; a generated file or a prior author test is not learner evidence. A missing VM or unsupported tool means the affected live work stays pending, not waived. Continue safe theoretical study where possible.

## 5. Recommended study sequence

Follow subcategory order and the planned safety previews; never renumber or move a lesson. Read Lab README before the first lab. Preview lesson 10 before account changes in lesson 05. Preview lesson 38's recovery contract before storage changes, mounts or patching; preview service inspection before any patch execution. Lesson 40 is initially a plan; perform an approved actual patch only after relevant service and backup gates are satisfied. Lesson 47 is studied with service units, lesson 48 with limits, lesson 49 with security, and lesson 50 with boot recovery.

| Block | Lesson order (original identifiers) | Suggested active hours | Checkpoint |
|---|---|---:|---|
| Admission + SC01 | 01–03, 11–12 | 5–8 | Lab 01 |
| SC02 | 04, safety preview 10, 05–09, full 10 | 8–12 | Lab 02 |
| SC03 | 13–18 with backup preview | 8–12 | Lab 03 |
| SC04 | 19–23 | 6–9 | Lab 04 |
| SC05 | 24–26, 40 plan only initially | 5–8 | Lab 05 (admitted guest) |
| SC06 | 27–30, 47 | 7–11 | Lab 06 |
| SC07 | 31–34 | 5–8 | Lab 07 |
| SC08 | 35–36, 48 | 4–7 | Bounded limits and isolation observation |
| SC09 | 37, 41–42, 49 | 5–8 | Secret/MAC diagnostic |
| SC10 | 38–39, revisit mount/patch plans | 5–8 | Lab 08 |
| SC11 | 43, 50 | 3–5 | Recovery plan; guest only if admitted |
| SC12 | 44–46 | 5–8 | Scratch storage and NFS awareness |
| Integration | Projects 01–03, practice, recall and mastery | 12–20 | Exit evidence portfolio |
| **Total** | | **78–124** | Setup and remediation extra |

The project guides estimate 12–19 hours for the three projects alone (4–6, 4–6, 4–7). This overlaps the integration block; do not add the whole project estimate twice. The roadmap estimate is a planning range, not a deadline or guaranteed fit; independent reassessment can extend it.

### 5.1 Per-lesson learning loop

1. Read the purpose, prerequisite and safety class; consult only relevant prior lessons.
2. Draw the mechanism and predict the result and status before looking at sample output.
3. Confirm exact syntax against the installed implementation and manual; identify permission, environment and target requirements.
4. Run only the admitted bounded example; record status immediately after the command, and verify independent state.
5. Make a small independent variation using synthetic data; explain what changed and why.
6. Record evidence, errors and cleanup; revisit the original lesson and retry if any invariant fails.

For awareness-only topics, use an annotated design, risk analysis and valid recovery plan instead of unauthorized experiments. If a live requirement is mandatory, a paper exercise is not a replacement.

## 6. Lab environment, tools and resource admission

| Environment | Appropriate activity | Boundary |
|---|---|---|
| Supported Ubuntu LTS disposable VM | Primary full local track, actual systemd, test accounts, packages, supported ACLs | Hypervisor console, snapshot plus separately recoverable backup as appropriate; no host shares or disk passthrough. |
| Fedora/RHEL-compatible disposable VM | Optional distribution-specific RPM/DNF/SELinux comparison | Verify exact release and authorized image; not required as a second environment. |
| Existing native Linux | Non-root private fixture and bounded read-only inspection | No account, service, boot, storage or policy mutations on host. |
| WSL 2 | Authorized Linux-home fixture and supported observations | Windows-mounted filesystem permissions differ; no /mnt/c lab, host/WSL config changes or disk operations; cannot substitute for required guest exercises. |
| Restricted container | Bounded non-root file/backup exercises when supported | No privileged container, host mounts/sockets or assumptions about PID 1, journals, ACLs and devices. |
| No admitted live environment | Mechanism diagrams, documented output, simulated incident and recovery plans | Actual required live gates remain pending. |

Choose a supported distribution version using the existing source register. Record distribution/release, kernel, architecture, filesystem/mount type, identity, Bash and relevant tool version; verify the actual user manager and journal availability for applicable exercises. Do not infer VM isolation from a directory name. A directory is not a sandbox against malicious code. Keep only one guest and one bounded workload active at a time when learning; account for VM images, snapshots, guest package installations and host free space. Thin allocation does not guarantee free host space.

### 6.1 Tools by purpose (inventory, not an installation script)

| Group | Tools or mechanisms | Check first |
|---|---|---|
| Files and search | GNU coreutils, findutils, optional locate implementation | Command availability, provider, traversal boundary |
| Identity and permissions | shadow-utils or distribution equivalent, sudo, acl (`getfacl`, `setfacl`) | Test accounts, filesystem ACL support, authorization |
| Storage | util-linux (`lsblk`, `findmnt`, `blkid`), filesystem-specific tools | Guest/device identity; high-impact work separately admitted |
| Archives and integrity | tar, gzip, bzip2, xz, zstd, zip/unzip, sha256sum/sha512sum, diffutils | Trusted synthetic inputs, format support and space |
| Package management | apt/apt-cache/dpkg or dnf/rpm | Distribution and approved repositories, preview/rollback |
| Service and scheduling | systemd/systemctl/journalctl, cron or at as relevant, logrotate | Correct manager/account, bounded test unit/job |
| Time and resources | timedatectl, optional chrony tooling, ulimit/prlimit, cgroups/namespaces, sysctl observation | Exact version, scope and permission |
| Security | MAC status/diagnostic utilities, encryption awareness | Installed policy and permitted evidence; do not disable protection |
| Backup | rsync, tar, hash utilities | Source/destination identity, exclusion and restore capacity |
| Storage extensions | LVM, swap and NFS-related tools when applicable | Awareness by default; separate approved scratch guest for live storage work |

Use `command -v` to check availability and the local manual to confirm behavior. Install only the necessary package from a trusted distribution repository in an admitted guest; record version, source, dependencies, size and approval. Do not install every optional package or bypass signature verification. No fixed latest version is asserted here. Refer to the individual lesson or project for exact tool requirements.

### 6.2 Project-specific budget and environment (from existing project guides)

| Project | Admission and design limits |
|---|---|
| P01 | Disposable ACL-capable guest; four synthetic identities, two groups, one new shared root; target under 1 MiB payload/evidence per run. Check identity/path collisions and actual group credentials. |
| P02 | Admitted systemd user manager/journal, one non-root account, one service/timer, max planned 20 activations and 15 seconds/workload; under 1 MiB logical data, 16 MiB free and 100 free inodes admission floor; private 4 KiB threshold and three rotated generations. |
| P03 | Private non-root fixture; at least 64 MiB free and 512 free inodes; max 1 MiB payload/generation, 16 MiB and 256 entries whole fixture; retain two verified generations. |

These are project-specific planning limits, not enforced quotas. Measure actual allocated space and inode/entry usage. Apply the stricter project contract, including any admission requirements in the full specification. Do not remove recovery evidence to make a budget appear satisfied. No intentional disk/inode exhaustion or stress testing.

## 7. Safe-command and administrative authorization contract

| Class | Allowed scope | Examples / conditions |
|---|---|---|
| R — observation | Non-root, named authorized resource, bounded output | stat, id, df, bounded du, findmnt, package queries; redact sensitive metadata. |
| F — fixture modification | New private owned synthetic fixture, no symlink or mount crossing | Scoped mode change, archive/copy, bounded subshell resource limit; verify before/after. |
| V — guest administrative change | Authorized disposable guest only, reviewed exact target, recovery access | Test accounts, approved package transaction, named user service or schedule; snapshot/backup as appropriate. |
| H — high impact | Separately admitted guest and dedicated disposable virtual resources where required; plan only unless all conditions satisfied | Partition/format, mount/fstab, LVM/swap, repair, kernel/MAC settings, reboot/rescue; no generic destructive recipe. |

Before V/H, record owner, exact target, scope, expected change and downstream consumer, expected output/status, independent test, resource budget, approved window, rollback and usable recovery access. Check backup readability and failure domains: snapshots may not include secondary storage. Verify both positive and negative invariants. Stop and preserve evidence if a condition is ambiguous or unexpected.

**Stop immediately** for unknown target/identity, unknown mount or host share, unapproved privilege prompt, real secrets/customer data, unknown package source, unexpected output/status, inadequate free resources, unverified recovery path, unsupported feature or an unrelated service/account/device. Diagnose first, do not blindly retry with sudo. No broad recursive chmod/chown, indiscriminate 777, arbitrary service restarts, global journal changes, disabling MAC, trial `mount -a`, forced unmount, generic automated repair, destructive synchronization or deletion of originals. No actual host boot/storage/security changes to prove a lesson.

Use only synthetic files, dummy credentials, known private paths and exact bounded operations. Never paste placeholders such as DEVICE or PACKAGE into a shell. Record credentials/paths privately only when needed; redact sensitive identifiers, full logs and environment dumps in shared evidence. If a guest must be retained for diagnosis, stop schedules and workloads, record retention authorization, protect evidence and complete cleanup before final acceptance where required.

### 7.1 Change record (copy before any admitted mutation)

| Field | Learner entry |
|---|---|
| Attempt ID / date / lesson or project | |
| Environment and approved target | |
| Safety class, authorization and change window | |
| Known baseline and expected result/status | |
| Resource ceiling and consumer impact | |
| Backup, recovery access and rollback method | |
| Independent positive/negative checks | |
| Stop conditions and cleanup plan | |
| Actual result, status and evidence ID | |

## 8. Theory, labs and project integration

The following checkpoints connect mechanisms to evidence; the individual files govern their exact tasks and live requirements. Read [Labs/README.md](Labs/README.md) before the first laboratory. Every lab needs a baseline, a guided attempt, an independent variation, verified outcomes and cleanup. Do not count a reused lab artifact as a second independent demonstration simply because it appears in a project.

| Lab | Primary lesson blocks | Independent evidence checkpoint |
|---|---|---|
| 01 | SC01 | Filesystem map and verified inode/link/search observations |
| 02 | SC02 | Actual test-user allow/deny matrix; ACL mask and inheritance |
| 03 | SC03 | Device/mount map and block/inode capacity reasoning |
| 04 | SC04 | Archive restore and controlled mismatch detection |
| 05 | SC05; service and backup previews | Trusted repository/candidate, approved guest transaction and before/after verification |
| 06 | SC06 | Bounded service success/failure and scoped journal correlation |
| 07 | SC07 | Exactly bounded scheduled activation and outcome, followed by removal |
| 08 | SC10 + SC03/04 | Independent restore and integrity comparison; original preserved |

SC08/09/11/12 also require their relevant independent lesson mastery checks: bounded limits/namespace/sysctl observations, secrets/MAC diagnosis, safe recovery and scratch-storage reasoning. Actual supported MAC evidence and scratch-storage demonstrations are required where the original exercise makes them mandatory; where an activity is awareness-only, demonstrate sound planning rather than mutation. Do not claim a lab covers an entire subcategory without checking individual lesson evidence.

### 8.1 Three independent projects

Follow the original project sequence. The projects reuse concepts, not one another's running accounts, services, timers or storage. Each must run independently from its own clean admitted fixture.

| Project | Required prior blocks/labs (roadmap) | Essential deliverables | Mandatory outcome summary |
|---|---|---|---|
| P01 — Secure shared workspace | SC01–03, SC09; Labs 01–03 | Role/access matrix, account and path map, command log, ACL/status evidence, trusted manifest, revocation and recovery | Real non-root allowed and denied operations match policy; effective mask/inheritance and fresh-session revocation verified; no private disclosure. |
| P02 — Local service operations | SC05–08, SC09; Labs 05–07 | Unit/timer, versions, independent functional marker, success/failure status, sanitized journal, rotation policy, patch/recovery runbook | Bounded non-root execution; fresh success marker, controlled failure, one timer activation, runtime/enablement separate, cleanup. Debug-only rotation is design evidence, not actual rotation. |
| P03 — Backup and recovery | SC03–04, SC10–12; Labs 03,04,08 | Generation catalog, trusted manifests/inventory, copy/archive/restore evidence, measured time and fallback/runbook | Two intact verified generations, fresh rsync and archive restores independent of source, content/extra-file/mode negative tests, last-good recovery. Logical restore does not prove physical disaster survival. |

Read [Projects/README.md](Projects/README.md) for detailed project preparation and [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) for the shared assessment contract. All individual project-specific gates remain authoritative; if a mismatch is discovered, record it and stop affected assessment rather than silently changing requirements. Do not substitute author testing for learner evidence.

## 9. Evidence and engineering documentation

Evidence classification from the roadmap:

| Code | Meaning | Use |
|---|---|---|
| D | Documented behavior, checked against applicable version | Technical explanation, not runtime proof |
| I | Illustrative output, calculation or example | Prediction and reasoning |
| S | Simulated incident/paper scenario | Scenario reasoning; not proof of real incident |
| E | Actual execution in identified authorized environment | Required for mandatory live tests; include independent oracle |
| P | Pending live verification | Explicit blocker; no live pass |

A simulated storage-loss scenario can be S while an actual local restore is E. A successful exit code, screenshot, AI-generated explanation or example output is not sufficient evidence by itself. A nonzero status may be correct for an intentional failure. Record the observed status immediately; distinguish intended denial from unrelated execution errors. Independent verification can use actual non-root access, an expected file set and trusted hash, fresh marker/token, timestamped journal correlation or fresh restore comparison as appropriate.

### 9.1 Evidence record (copy per attempt)

| Field | Entry |
|---|---|
| Exact curriculum path / attempt ID / date | |
| Environment, implementation/version and approved scope | |
| Safety class, source-register ID, authorization | |
| Requirement / predicted result and status | |
| Command/configuration and sanitized actual observation/status | |
| Independent oracle and actual comparison | |
| Evidence class D/I/S/E/P and evidence location | |
| Discrepancy, cause, correction and regression result | |
| Rollback / cleanup evidence | |
| Reviewer, decision, scope and unresolved limits | |

Keep records in an approved evidence location separate from curriculum source and collaborative writers where necessary. Use synthetic artifact names, sanitized logs and reference IDs; retain failed attempts and append new evidence rather than overwriting prior results. Record where a lab artifact is reused and what additional independent test proves project mastery. Suggested dossier labels are organizational aids, not new required curriculum files.

## 10. Supporting files, revision and assessment

Use the cheat sheet as a quick recall aid after understanding a mechanism, not a script to paste. Use the command recall drills without notes first, then verify using installed help and admitted practice. Maintain learning notes after each lesson and lab; revisit them at the next session, after the lab, before a project and before the exit assessment. Attempt practice questions before consulting their answer checks. Remediate gaps with the relevant original lesson, not just memorized answers.

| Assessment component | Proposed roadmap mechanism | Required evidence |
|---|---|---|
| Lesson checks | 50 individual mastery records | Explanation, prediction, independent verification or justified awareness-only task |
| Formative questions | Suggested 80% and all safety questions correct | First attempt, corrections and retry |
| Command recall drills | Suggested at least 15/18 correct and all safety-critical cases correct | Reasoned selection, scope, expected status and verification |
| Labs | 8 individually accepted | Admitted practice, actual required positive/negative evidence and cleanup |
| Projects | 3 individually accepted | Common + specific mandatory gates, independent defense and proposed 80/100 each |
| Module mastery assessment | Proposed 80/100 plus all mandatory gates | Independent concept, command, project/practical and safety defense evidence |

The exact remaining assessment documents are generated separately. Do not claim their final detailed content has been verified merely because the roadmap describes it. Proposed thresholds are curriculum assessment designs, not an industry certification standard. The current project assessment rubric is 25 design/mechanisms, 25 independent functional/negative testing, 20 security/safety/data protection, 15 recovery/cleanup, 15 evidence/documentation. Every project must meet its own gates and score; no average can compensate for a failed or pending project.

### 10.1 Proposed module mastery weighting (distinct from project scoring)

| Dimension | Weight |
|---|---:|
| Closed-notes conceptual questions | 20 |
| Independent command selection and diagnosis | 25 |
| Permissions, service and backup practical artifacts | 35 |
| Safety, rollback and evidence defense | 20 |
| Total | 100 |

The roadmap proposes at least 80/100, all mandatory gates and independent reviewer or fresh rerun. The final mastery document will specify detailed assessment tasks. A missing mandatory live result, unsafe action, false claim or failed access/recovery invariant cannot be offset by marks. Do not perform a hazardous action to satisfy an assessment. Stop, document and remediate or leave the gate pending.

### 10.2 Learner progress register (blank by design)

| Component | Required | Completed / accepted | Evidence ID or pending capability |
|---|---:|---|---|
| Entry diagnostics | 6 | Not assessed | |
| SC01 lessons | 5 | Not assessed | |
| SC02 lessons | 7 | Not assessed | |
| SC03 lessons | 6 | Not assessed | |
| SC04 lessons | 5 | Not assessed | |
| SC05 lessons | 4 | Not assessed | |
| SC06 lessons | 5 | Not assessed | |
| SC07 lessons | 4 | Not assessed | |
| SC08 lessons | 3 | Not assessed | |
| SC09 lessons | 4 | Not assessed | |
| SC10 lessons | 2 | Not assessed | |
| SC11 lessons | 2 | Not assessed | |
| SC12 lessons | 3 | Not assessed | |
| Labs | 8 | Not assessed | |
| Projects | 3 | Not assessed | |
| Formative practice and recall | As specified | Not assessed | |
| Mastery assessment | 1 | Not assessed | |

Record Not started, Pass, Fail, Pending or justified N/A for an explicitly optional/out-of-scope criterion. Never mark a mandatory live gate N/A because the environment is unavailable. This is a learner tracker; curriculum file generation and freeze status are separate.

## 11. Module exit and downstream handoff

Before completing this module, confirm all applicable items independently:

- [ ] All six entry diagnostics and 50 lesson-level records are present, including the distinction between awareness and required live execution.
- [ ] Eight lab records include independent checks, actual required execution, safe rollback and cleanup.
- [ ] All three projects individually meet their specific and shared mandatory gates and proposed score/defense requirements.
- [ ] I can explain identity, modes, ACL masks, path traversal, storage layers, inode/block usage, archive integrity and durability without notes.
- [ ] I can independently select safe service, schedule, log, package and storage observations, distinguish health from status and explain failures before fixing them.
- [ ] I can demonstrate the applicable access-denial, service-failure, archive mismatch and independent backup restoration tests; at least one unexpected safe negative test per project.
- [ ] I can explain resource limits and isolation, preserve secret confidentiality and diagnose MAC without disabling protections.
- [ ] I can justify a safe recovery plan and produce applicable guest/scratch-storage evidence; no unauthorized host operations.
- [ ] I have completed formative practice, recall and independent module mastery assessment with all safety-critical requirements satisfied.
- [ ] I have preserved truthful, sanitized and reproducible evidence, documented unresolved capabilities and verified cleanup.

| Exit report field | Learner entry |
|---|---|
| Coverage (50 lessons / 8 labs / 3 projects) | |
| Assessment score and mandatory gates | |
| Environment and verified scope | |
| Failed/pending requirements and remediation | |
| Evidence IDs and independent reviewer/fresh rerun | |
| Decision (ready / conditional / blocked) | |
| Next permitted learning activity and revisit plan | |

If mandatory live evidence is missing, do not claim overall live readiness. Proceed to a downstream topic only when that topic's prerequisites are satisfied; return to unresolved module gates when an appropriate environment is available. Conditional learning progress is not unconditional module mastery.

### 11.1 Linux stage handoffs

| Next module | What this module supplies | What the next module owns |
|---|---|---|
| `03-Linux-Text-and-Data-Processing/` | Safe files/logs, compressed inputs, integrity and search boundary evidence | Advanced grep/regex, sed, awk, structured formats, bulk processing |
| `04-Linux-Networking-and-Remote-Server-Management/` | Local identity, service/log/time/secrets and NFS awareness | Networking, SSH, secure transfers, firewalls and remote operations |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Capacity, resource controls, service/boot evidence | Detailed process, CPU, memory, I/O, tracing and accelerator diagnosis |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Verified project dossiers, runbooks and recovery evidence | Integrated incident assessment and role readiness |

### 11.2 Engineering discipline handoffs

Python/software engineering uses safe workspaces, configuration and permission reasoning. Data engineering uses dataset inventory, ownership, integrity, scheduling and reproducible restores. DevOps/SRE/platform engineering reuses controlled release/patch plans, service operations, logging and recovery. ML/MLOps and AI infrastructure reuse model/checkpoint protection, storage budgets, resource constraints and artifact recovery. Backend/full-stack/cloud engineering reuses local service and configuration patterns while moving into networking, distributed systems and cloud security in their own curricula. Solution engineering, product strategy, portfolios and agentic workflow work reuse truthful claims, safety admission, cost awareness and independently verified outcomes. These are intended conceptual handoffs, not assertions of verified contents or completion of downstream courses.

## 12. Curriculum status and change control

This README is a navigation candidate aligned to the supplied project tree, original roadmap and available project documents. At its scheduled position, five remaining root supporting files are still scheduled. Consult the roadmap and existing project contracts until their respective detailed files are delivered. Do not interpret a relative link, generated document, author-side validation or a proposed rubric as evidence of learner mastery or final curriculum freeze.

Outstanding roadmap freeze conditions remain: confirm the intended historical source version where required, complete release-specific technical verification, review all individual lesson and laboratory files for consistency, and validate remaining required guest procedures in authorized environments. Project 01 multi-user ACL tests and Project 02 live systemd user-manager/timer/journal tests remain outstanding in the authoring evidence. Project 02 full rotation-generation enforcement is not established; debug-only design evidence cannot be claimed as live rotation. Project 03 local logical recovery does not establish independent physical disaster recovery; the latter is not a mandatory local-project scope extension. Preserve these distinctions and record actual learner evidence separately.

No original files or directory structures are changed by this document. Do not modify an approved file without explicit authorization; record later issues and request controlled correction. A module-wide freeze decision requires the full set of 70 files, applicable individual review gates and the final consistency review. Revisit this README at module exit.
