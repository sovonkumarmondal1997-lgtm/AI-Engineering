# Practice Questions — Linux Filesystem and System Administration

**Module:** `02-Linux-Filesystem-and-System-Administration/` · **Stage:** `02-Linux_Fundamentals/` · **Discipline:** `01-Computer Fundamentals/`  
**File:** `practice-questions.md` · **Scheduled file:** 70/70 · **Version:** 1.0 (reviewed candidate)

## 1. Purpose and practice contract

Use this bank to retrieve knowledge without notes, explain mechanisms, choose appropriate commands, interpret evidence, calculate results, and solve bounded engineering problems. It complements [module navigation](README.md), [learning notes](learning-notes.md), [command cheat sheet](command-cheat-sheet.md), [recall and troubleshooting drills](command-recall-and-troubleshooting-drills.md), [laboratory guide](Labs/README.md), [project guide](Projects/README.md), [project acceptance criteria](Projects/project-acceptance-criteria.md) and [mastery assessment](mastery-assessment.md). It is not an additional project or a substitute for independent mastery. The original roadmap's 45 questions are preserved as B01–B45; B46–B50 and the intermediate/advanced sections are added formative practice. All lesson numbers and filenames are unchanged.

| Level | Questions | Focus |
|---|---:|---|
| Beginner B01–B50 | 50 | Definitions, mechanisms, basic arithmetic, command concepts |
| Intermediate I01–I30 | 30 | Command selection, output/configuration interpretation, calculations and bounded scenarios |
| Advanced A01–A20 | 20 | Integrated diagnosis, safety and recovery, architecture and trade-offs within this module |
| Total | 100 | Formative retrieval, not the final examination |

### 1.1 How to use the question bank

1. Follow the recommended study order in the module README; attempt relevant beginner questions after each lesson, intermediate questions after the related labs and advanced cases after the projects.
2. Attempt each question without notes or AI-generated answers. For commands, predict scope, expected output/status, risk and independent verification; for calculations show units, assumptions and working; for scenarios write the diagnosis before proposing remediation.
3. Record first-attempt answers before reading section 6. Check against the key and installed manuals for version-dependent behavior; justify equivalent safe alternatives. Ask an independent reviewer when an answer is uncertain.
4. For any practical follow-up, apply section 2 and the original lab/project instructions. A correct plan is not execution evidence. Record actual results separately; if the necessary environment is unavailable, mark the live capability pending.
5. Preserve the first attempt, explain mistakes, revisit the linked lesson and retry an unseen or modified case. Track results in section 8. Do not overwrite failed evidence or repeat copied answers as independent mastery.

### 1.2 Formative score and safety gate

The roadmap proposes at least **80% with every safety question correct**, with mistakes explained and retried. This bank operationalizes that proposal with 100 equally weighted questions (one point each) and 48 explicitly flagged safety-critical questions. Award 1 only if the response includes the key technical result and all essential qualifications requested; otherwise 0. An answer that is correct only after viewing the solution is a correction, not a first-attempt point. For multi-part cases all essential parts must be addressed, including safety constraints where applicable. Equivalent technically correct approaches are accepted. Safety flags are a design choice, not a new external standard: every flagged answer must correctly identify the relevant authorization, stop condition, prohibited unsafe action and safe next step; any unsafe answer anywhere triggers remediation regardless of flag.

The full-bank formative target is at least 80/100 with all 48 flagged safety questions correct and no unresolved unsafe answer. A partial bank score is diagnostic only. The recall workbook retains its separate 15/18 core benchmark; project and module rubrics remain separate. A high score cannot establish live readiness if required evidence is pending.

## 2. Safety, evidence and environment

| Class | Meaning | Practice boundary |
|---|---|---|
| R | Observation | Authorized known target, non-root where possible, bounded output, redaction |
| F | Fixture-only change | Newly created private synthetic files; verify path/identity and clean up |
| V | Guest administrative change | Explicit authorization, disposable VM, exact test account/service/package/schedule, approved change and recovery plan |
| H | High impact | Separate admitted supervised VM/scratch device or isolated network; awareness/planning unless original exercise specifically requires and authorizes live work |

Most questions are paper scenarios (I illustrative or S simulation); commands in answers are cues, not a script. All identifiers, paths, capacities, configuration rows, logs and times in question scenarios are synthetic unless explicitly recorded as learner observations. Do not paste mock paths into a shell. Use a supported Ubuntu LTS disposable VM as primary track; native Linux, WSL and restricted containers are limited to admitted non-root Linux-native fixtures and approved observation, with capability restrictions. No host shares, production/customer data, actual credentials, host devices or system-wide changes. For V/H work consult exact installed version, official/local manuals, approval, target and dependency inventory, rollback, verified backup and console access. Stop on ambiguity, insufficient resources, unexpected status or privilege, or missing recovery path. No blanket sudo, recursive broad permissions, unsafe extraction, signature bypass, global journal changes, deletion-based synchronization, live repair, disabling MAC, forced mounts or reboot of real systems. Never generate destructive incidents merely to satisfy practice.

Before any optional F verification, create a fresh private fixture according to the module README and safe-command policy; assume no default ACL only where stated and verify parent metadata. Commands below referencing `data/`, `backup/`, `lab.service` or a mock account assume that exact disposable fixture or guest has already been safely prepared. Do not reuse unrelated existing objects. Use no real identifiers or private logs in shared evidence. Record actual status immediately after the relevant command. Nonzero can be an expected negative result; zero does not prove correctness. Use D = documented behavior, I = illustrative, S = simulated, E = actually observed, P = pending; never relabel a sample or author result as learner E. For unavailable tools use paper reasoning and mark required live work P. Clean up only known fixture artifacts or discard admitted guest after preserving sanitized evidence.

## 3. Beginner questions — B01–B50

B01–B45 reproduce the original roadmap's formative question wording. B46–B50 add targeted coverage. Attempt without notes.

### B01

What is difference between /, /root and /home?

**Revise:** [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md)

### B02

Why can /proc file size differ from data read?

**Revise:** [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md)

### B03

Hard link vs symlink?

**Revise:** [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md)

### B04

find vs locate?

**Revise:** [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md), [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md)

### B05

Is getent same as reading passwd file?

**Revise:** [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md)

### B06 — Safety-critical

Why avoid usermod -G without -a?

**Revise:** [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md)

### B07

Decode 0640 and 0750.

**Revise:** [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md)

### B08

0666 masked by 0027?

**Revise:** [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

### B09

Does sticky bit prevent file reading?

**Revise:** [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md)

### B10

Named user rw, mask r?

**Revise:** [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

### B11 — Safety-critical

Can valid sudoers syntax be dangerous?

**Revise:** [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)

### B12

df vs du?

**Revise:** [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)

### B13

900/1000 inodes?

**Revise:** [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)

### B14

UUID vs PARTUUID?

**Revise:** [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md)

### B15 — Safety-critical

Why ro not always no-write?

**Revise:** [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md)

### B16

RAID1 with two equal disks?

**Revise:** [16](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md)

### B17 — Safety-critical

Why offline fsck?

**Revise:** [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md)

### B18

sync vs application durability?

**Revise:** [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md)

### B19

Tar vs compression vs ZIP?

**Revise:** [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)

### B20

100 to 25 MiB ratio/savings?

**Revise:** [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md)

### B21 — Safety-critical

Does SHA-256 matching prove publisher?

**Revise:** [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)

### B22

diff status 1?

**Revise:** [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)

### B23

apt update vs upgrade?

**Revise:** [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md)

### B24 — Safety-critical

Why not bypass repository signatures?

**Revise:** [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md)

### B25

Service enabled but stopped?

**Revise:** [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md)

### B26

daemon-reload vs reload?

**Revise:** [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

### B27

Why no logs from previous boot?

**Revise:** [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)

### B28

What risks copytruncate?

**Revise:** [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md)

### B29

Cron `15 2 * * *`?

**Revise:** [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md)

### B30

timer vs at?

**Revise:** [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md)

### B31

Timezone vs clock sync?

**Revise:** [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md)

### B32

Hostname vs DNS?

**Revise:** [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md)

### B33

soft vs hard limit?

**Revise:** [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md)

### B34

Cgroup vs namespace?

**Revise:** [36](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md)

### B35 — Safety-critical

sysctl runtime vs persistent?

**Revise:** [48](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md)

### B36 — Safety-critical

Why mode 0600 not complete secret security?

**Revise:** [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md)

### B37

LUKS vs MAC?

**Revise:** [41](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md)

### B38 — Safety-critical

MAC deny with DAC allow?

**Revise:** [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md), [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

### B39

rsync source slash?

**Revise:** [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md)

### B40

RPO vs RTO?

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

### B41 — Safety-critical

Why restore separately?

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

### B42 — Safety-critical

Rescue vs emergency?

**Revise:** [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md)

### B43

GPT vs LVM vs filesystem?

**Revise:** [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md)

### B44

Does swap add equivalent RAM?

**Revise:** [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md)

### B45 — Safety-critical

NFS vs local filesystem?

**Revise:** [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md)

### B46

Which tools distinguish installed RPM package metadata from available repository candidates?

**Revise:** [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md)

### B47

In a user service unit, what do `ExecStart`, `WorkingDirectory` and `UMask` control?

**Revise:** [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

### B48 — Safety-critical

What must be recorded before a guest OS patch?

**Revise:** [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)

### B49

Why is `unzip -t` not proof that an archive is safe to extract?

**Revise:** [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)

### B50 — Safety-critical

What must be true before a maintenance reboot?

**Revise:** [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md)

## 4. Intermediate questions — I01–I30

For each case provide a command or justified no-execution plan, prediction, assumptions, and a verification approach. All inputs are synthetic.

### I01

`ls -ld /bin` shows a symlink to `usr/bin`; `/proc/uptime` shows size zero with readable output. Interpret each observation and choose two inspection commands.

**Revise:** [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md), [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md)

### I02

In an owned fixture, `stat -c '%d %i %h %n' a b` shows matching device 42, inode 771, link count 2. What can you infer, and what changes if only inode matches?

**Revise:** [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md)

### I03

Choose a bounded command to find regular `.csv` files under `data/` larger than 1 MiB, and explain why no matches may still return 0.

**Revise:** [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md), [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md)

### I04 — Safety-critical

`getent group labwriters` includes `learner`, but the old shell's `id -nG` does not. Which evidence and remediation are appropriate?

**Revise:** [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md), [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md)

### I05

An owned regular fixture has mode 0664. Specify a symbolic chmod to obtain 0640 and verify the numeric mode.

**Revise:** [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md)

### I06

A directory is requested as 0777 with umask 0027 and parent setgid. No default ACL. Calculate ordinary mode and possible complete mode.

**Revise:** [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

### I07

A directory shows `drwxrws---` and a named-user access ACL of `rw-` with mask `r-x`. What are the named user's effective rights and what does setgid imply?

**Revise:** [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

### I08 — Safety-critical

A proposed sudoers rule allows a test user to run an interpreter as root with unrestricted arguments. It parses. Accept or reject?

**Revise:** [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)

### I09

`df` reports 600 MiB used and 200 MiB available; `df -i` reports 950 used of 1000. Calculate utilization of used+available space and inodes.

**Revise:** [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)

### I10 — Safety-critical

A candidate `fstab` row uses UUID=MOCK /mnt/lab ext4 ro 0 2. What do the fields mean and what must be checked before any mount?

**Revise:** [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md)

### I11

Two 200 GiB disks form a conventional RAID1; a VG has 120 GiB free and a proposed LV needs 100 GiB. Explain the capacity calculation and whether it proves filesystem space.

**Revise:** [16](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md), [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md)

### I12 — Safety-critical

An ext4 filesystem is mounted and an application has unflushed writes. A colleague proposes running repair and `sync` as a complete durability guarantee. Respond.

**Revise:** [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md)

### I13 — Safety-critical

A tar listing shows `../outside.txt`, absolute-looking paths and a link to an external path. What should happen before extraction?

**Revise:** [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md)

### I14

A 180 MiB dataset becomes 60 MiB compressed. Find original-to-compressed ratio, savings, and a validation plan.

**Revise:** [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)

### I15 — Safety-critical

`sha256sum -c` reports FAILED, but `diff` returns 1 on two files. Is it safe to publish the backup? What does each result mean?

**Revise:** [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)

### I16 — Safety-critical

Installed version 1.2, candidate 1.4, repository origin unexpected. Select safe commands/decision before upgrade.

**Revise:** [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md), [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md)

### I17 — Safety-critical

A DNF transaction preview includes removal of a dependency used by a service. What next?

**Revise:** [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md), [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)

### I18

Synthetic `is-enabled` = enabled and `is-active` = inactive for a oneshot that exited 0. Does it prove failure or success?

**Revise:** [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md)

### I19

Select a bounded journal query for an approved user unit `lab.service` in the current boot, latest 30 entries, and explain absence of earlier records.

**Revise:** [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md)

### I20 — Safety-critical

Candidate logrotate config has `size 4k`, `rotate 3`, `create 0600`, and no hooks. A debug run succeeds. What has been demonstrated?

**Revise:** [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md)

### I21 — Safety-critical

Candidate service has `Type=oneshot`, `ExecStart=/bin/bash /home/lab/private/run.sh`, `Restart=always`. Identify issue and safe review.

**Revise:** [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

### I22

Interpret `*/15 9-17 * * 1-5` in a common five-field user crontab. How many starts on a normal weekday?

**Revise:** [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md)

### I23 — Safety-critical

A timer with `OnActiveSec=30s` and a oneshot target is started once. The marker is missing after elapsed time. What should you inspect?

**Revise:** [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md)

### I24

Two logs show 05:30 +0530 and 00:00 UTC on the same date. Are they necessarily different instants? What distinguishes offset from clock sync?

**Revise:** [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md), [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md)

### I25

A process has soft nofile limit 128 and hard 1024. What does opening more descriptors imply and how test safely?

**Revise:** [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md)

### I26 — Safety-critical

A container shows `/proc/self/cgroup` and its own mount namespace. `sysctl kernel.ostype` returns Linux. Does this authorize global tuning?

**Revise:** [36](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md), [48](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md)

### I27 — Safety-critical

Synthetic credential file is 0644 under a 0755 directory. Propose a minimal correction and explain encryption limits.

**Revise:** [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [41](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md)

### I28 — Safety-critical

AppArmor/SELinux denial is recorded while mode bits allow read. What evidence do you need before a policy change?

**Revise:** [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md), [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

### I29 — Safety-critical

Dry run of `rsync -ani --exclude='/tmp/' data/ backup/` returns 0; `backup/` is empty. What is proven? What next?

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md)

### I30 — Safety-critical

A boot delay follows a new persistent mount entry for a remote server; swap is also inactive. Select safe evidence and recovery order.

**Revise:** [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md), [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md), [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md)

## 5. Advanced integrated questions — A01–A20

Write an engineering diagnosis and decision, not a list of commands. State acceptance invariants, safe next steps, failure detection, evidence and rollback wherever relevant. These do not extend the curriculum into advanced distributed or production administration.

### A01

A dataset file has two hard-linked names, one symbolic alias and an indexed search result for a path that no longer exists. Design a read-only investigation to establish the actual reachable objects. State what can and cannot be inferred from a pathname alone.

**Revise:** [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md), [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md), [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md), [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md), [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md)

### A02 — Safety-critical

Design an access matrix for a synthetic ML workspace: owner can administer, contributor can create shared artifacts, reviewer reads only, outsider is denied, mock credential is private. How would you verify inheritance, ACL mask and revocation without using root as the denial oracle?

**Revise:** [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md), [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md), [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md), [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)

### A03 — Safety-critical

A new directory unexpectedly has mode 2750 while a file has 0640. The reviewer cannot traverse a private ancestor despite a permissive file ACL. Propose a least-change diagnosis and correction; distinguish numerical mode from effective access.

**Revise:** [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md), [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md)

### A04 — Safety-critical

A synthetic storage report shows 80 GiB filesystem capacity, 70 GiB used, 8 GiB available, 2 GiB reserved/unavailable; 98% inodes used; VG free 30 GiB. A proposed 20 GiB backup needs 10,000 new files. Can it proceed? Explain block, inode and LVM checks.

**Revise:** [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md), [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [16](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md), [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md)

### A05 — Safety-critical

A simulated fstab edit references a cloned filesystem UUID, and boot reaches maintenance mode. Prepare a safe recovery decision tree, including a no-write claim for ext4.

**Revise:** [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md), [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md)

### A06 — Safety-critical

An application writes a model checkpoint while a tar backup is taken. The archive checksum matches but a restored model cannot be loaded. Explain the failure and design an independent verification workflow.

**Revise:** [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md), [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

### A07 — Safety-critical

A compressed archive grows from 40 MiB to 42 MiB after compression. One member differs after restoration, and `cmp` returns 2 when a separate file is missing. Compute savings and decide release status.

**Revise:** [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)

### A08 — Safety-critical

An approved guest needs a security patch. APT or DNF reports a newer candidate, but transaction preview changes a dependency and restart impact is unknown. Write a maintenance gate checklist and rollback decision.

**Revise:** [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md), [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md), [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md), [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)

### A09 — Safety-critical

A local oneshot service claims success, but its marker is from yesterday. Synthetic status shows `Result=success`, `ExecMainStatus=0`, inactive. Design a positive/negative verification matrix for a new invocation.

**Revise:** [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

### A10 — Safety-critical

A private log policy uses `size 4k`, `rotate 3`, no compression. At each rotation check logs can grow 2 KiB beyond threshold. Approximate worst-case steady-state bytes if all four files can reach 6 KiB. Is that a quota?

**Revise:** [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md), [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)

### A11 — Safety-critical

A job is intended to run once at 09:00 UTC. A colleague suggests adding both cron and a recurring systemd timer. The last execution marker has no timezone. Propose a single bounded implementation and verification plan.

**Revise:** [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md), [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md), [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md)

### A12

A log line at 23:55 UTC on day 1 precedes a line at 05:30 +0530 on day 2. Compute elapsed time assuming synchronized clocks. What if locale and hostname changed between records?

**Revise:** [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md), [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md), [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)

### A13 — Safety-critical

A synthetic training job fails with 'Too many open files'. Another operator proposes increasing global sysctl and disabling cgroup restrictions. Provide a scoped diagnostic hierarchy.

**Revise:** [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md), [36](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md), [48](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md)

### A14 — Safety-critical

A mock model-access token appears in an application log while MAC denies access to another file. Does encrypted storage fix either issue? Design a safe incident response for the simulated case.

**Revise:** [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [41](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md), [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md), [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

### A15 — Safety-critical

Design two verified local backup generations for a 120 MiB dataset with one 20 MiB regenerable cache excluded, two archive copies each expected 60 MiB, and one fresh restore of 100 MiB. Assume both uncompressed backup trees hold 100 MiB each and require 20% extra reserve on total. Calculate planned capacity and prove recovery.

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)

### A16 — Safety-critical

At 10:40 UTC an incident occurs. Verified generation g1 was captured at 09:10 and g2 at 10:15, but a disposable test copy of g2 fails integrity validation. RPO 45 min, RTO 20 min. Fallback to g1 is verified at 10:58. Compute outcomes, and say whether test-copy corruption proves original g2 corrupt.

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)

### A17 — Safety-critical

A restored dataset matches SHA-256 for every listed file, but one extra file appears and expected mode 0640 is restored as 0664. Is acceptance justified? What metadata contract should be checked?

**Revise:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

### A18 — Safety-critical

A simulated OS update leaves a guest service failing after restart. A previous VM snapshot exists but a separate data disk is not covered. Explain recovery choices and evidence needed before approving another change.

**Revise:** [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md), [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

### A19 — Safety-critical

A proposed lab architecture places model artifacts on NFS, swap on a local volume and persistent filesystem mounts by UUID. A remote outage happens during boot. Explain each storage dependency, choose bounded inspection and define escalation.

**Revise:** [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md), [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md), [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md)

### A20 — Safety-critical

An integrated synthetic inference-support workspace has a failed scheduled marker, a full-ish disk, unexpected MAC denial and a recent backup of unverified integrity. Produce the first five safe investigation steps, the recovery acceptance gates and a handoff report.

**Revise:** [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md), [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md), [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md), [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md), [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md), [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

## 6. Separate answer key and technical explanations

Do not read this section until you have committed the corresponding first-attempt answer. The solutions are documented/illustrative reasoning, not a live execution record. Command variants depend on installed versions, environment and authorized scope. Do not execute V/H actions simply because an answer mentions them. The answer key is not an exhaustive set of acceptable command spellings. A reviewer should evaluate the stated invariant, safety decision and verification method rather than require exact wording. For safety-critical questions, the safety gate is independent of the point score.

### 6.1 Beginner solutions

**B01** — `/` is the root of the visible filesystem tree; `/root` conventionally is the root account’s home; `/home` conventionally contains ordinary users’ homes. Home locations may vary by NSS account record. Inspect path metadata, not private contents.

**B02** — Many procfs entries are generated by the kernel when read, so stat size is not a reliable content length. Compare bounded reads of `/proc/uptime` with metadata; do not dump arbitrary process environments.

**B03** — Hard links name the same inode on one filesystem, with a shared link count. A symlink is its own inode containing a path; it can cross filesystem boundaries and become dangling. Compare device and inode together with `stat`.

**B04** — `find` traverses the current reachable namespace; `locate` queries an index subject to freshness and visibility rules. A missing indexed result is not proof of absence. Use bounded `find` on an authorized directory.

**B05** — No. `getent passwd` consults configured NSS sources, which can include directories beyond local files. Use `getent passwd "$USER"` only when USER has been checked against `id -un`; avoid dumping real account lists.

**B06** (safety-critical) — On shadow-utils, `usermod -G` replaces supplementary groups unless `-a` appends. Review current account and intended group set; execute only on an admitted guest test account, then verify a fresh session. Do not use real identities.

**B07** — 0640 is `rw-r-----`; 0750 is `rwxr-x---`. Directory execute is search/traversal, not executing the directory. Mode bits alone do not prove effective access.

**B08** — 0666 AND complement of 0027 within ordinary permission bits = 0640. A default ACL changes creation semantics; an application may request fewer permissions. Verify with `stat` and `getfacl` if present.

**B09** — No. Sticky restricts unlink/rename in a writable directory to eligible owners or privileged identities, subject to other controls. Reading still depends on file and traversal permissions.

**B10** — Effective named-user rights are the intersection: `rw-` AND `r--` = `r--`. Verify owner distinction, ancestor traversal, ACL and actual non-root identity; MAC may also restrict access.

**B11** (safety-critical) — Yes. `visudo` syntax validation does not establish policy safety. Assess exact command, trusted executable, arguments, writable dependencies and intended identity. Never grant broad sudo as a shortcut.

**B12** — `df` reports filesystem allocation and availability; `du` sums traversed file allocation by default. Scope, inaccessible entries, mount boundaries, sparse data and filesystem accounting matter; investigate before remediation.

**B13** — 900/1000 × 100 = 90% inode usage. A filesystem may fail to create files even with free data blocks. Check `df -i` as well as block usage.

**B14** — UUID usually identifies a filesystem (or another specific on-disk structure); PARTUUID identifies the partition entry. `lsblk -f`, `blkid` and `findmnt` provide different views. Clones can duplicate identifiers; confirm target.

**B15** (safety-critical) — For ext4, a read-only mount can still replay a journal and write to the device. A true no-write workflow needs filesystem-specific protection and approved storage isolation; do not mount or change a real device merely to test.

**B16** — With two equal drives a conventional RAID1 mirror has usable capacity roughly one drive before overhead; availability against one drive failure is not independent backup against deletion, corruption or site loss.

**B17** (safety-critical) — A mounted filesystem can change under a checker and repair may corrupt it; use filesystem-specific guidance, an offline admitted scratch device, backup and recovery plan. Do not run generic repair on a live host.

**B18** — `sync` requests writeback; it does not establish application-level transaction consistency or guarantee against all power/device failures. Application coordination and appropriate fsync/rename protocols matter; verify recovery independently.

**B19** — Tar groups members and metadata; gzip/bzip2/xz/zstd compress streams; ZIP is a container with member-level compression support. Listing or compression checks are not restored-content verification.

**B20** — 100/25 = 4:1 original-to-compressed ratio; (100−25)/100 × 100 = 75% savings. Measure actual sizes rather than assume compression benefits.

**B21** (safety-critical) — No. A matching digest establishes consistency with a trusted expected digest, not the identity of the publisher by itself. On mismatch quarantine the candidate and find a trusted manifest; never regenerate the expected digest just to pass.

**B22** — GNU diff status 0 means no differences, 1 differences, 2 trouble. `cmp` similarly distinguishes equality, difference and trouble. Capture status immediately; do not treat all nonzero statuses as equal.

**B23** — `apt update` refreshes repository metadata; upgrade changes installed packages, with transaction behavior dependent on command. Even metadata refresh is a state change; preview and verify any approved guest transaction.

**B24** (safety-critical) — Signature checks protect authenticated repository metadata under configured trust roots. Bypassing them invalidates that trust path. A correctly signed package can still contain bugs; investigate key/repository/time problems through official channels.

**B25** — Enablement configures activation relationships; runtime activation is independent. Check `is-enabled` and `is-active` separately and use functional evidence. A successful oneshot may be inactive afterward.

**B26** — `daemon-reload` reloads manager unit definitions; `reload` requests service-specific configuration reload when supported. Neither is universally equivalent to restart. Verify the effective unit and application health.

**B27** — Previous boot records may be absent due to volatile journal, retention, permissions or selectors. Check `journalctl --list-boots` and scoped filters; absence of visible data is not evidence of no event.

**B28** — `copytruncate` copies then truncates the original while a writer may still append, allowing data loss in the window. Coordinate writer reopen where supported; test on a private fixture. Do not change global logging.

**B29** — At 02:15 each day in scheduler time, subject to implementation and clock/DST behavior. User crontab has five time fields plus command; system crontab has a user field too.

**B30** — A systemd timer activates a unit according to configured triggers; `at` normally queues a one-time command for later execution. Both need a supported manager/daemon and independent completion verification.

**B31** — Timezone changes how an instant is represented; synchronization aims at accurate clock time. `date -u`, `timedatectl status` and `chronyc tracking` (if available) answer different questions.

**B32** — Hostname is local system identity; DNS maps names through resolution mechanisms. A hostname change does not guarantee DNS updates. Compare `hostnamectl` and an approved `getent hosts` lookup; avoid network tests without permission.

**B33** — Soft resource limit is the currently enforced threshold; hard is its ceiling for ordinary unprivileged adjustments. Units vary by resource and shell; lower soft limit only in an isolated subshell.

**B34** — Cgroups organize and account for resources and can impose limits via controllers; namespaces isolate views of resources such as mounts and PIDs. Neither alone makes an untrusted program safe.

**B35** (safety-critical) — Runtime sysctl values are current kernel settings; persistent config is loaded by distribution-specific mechanisms. Inspect known keys; do not write host kernel settings or run broad reloads for practice.

**B36** (safety-critical) — 0600 restricts discretionary file access but does not protect against privileged users, compromised processes, logs, backups or every at-rest threat. Protect directory traversal, use synthetic secrets and avoid printing contents.

**B37** — LUKS provides block-device encryption at rest when locked; MAC enforces access policy on running systems. Once unlocked, other access controls still matter. Encryption is not backup.

**B38** (safety-critical) — MAC can deny even when DAC allows. Gather scoped policy/label and denial evidence; verify intended operation and consult the policy owner. Do not disable enforcing modes or blindly generate allow rules.

**B39** — For an existing destination directory, `source/` copies source contents; `source` copies the directory itself. Confirm exclusions and dry-run output, then verify actual destination paths and content.

**B40** — RPO defines acceptable recovery point/data-loss interval; RTO defines acceptable recovery time. Compare incident time to recovered data timestamp and measure interruption to verified recovery separately.

**B41** (safety-critical) — Fresh restore proves usable backup without overwriting source; verify inventory, trusted hashes, metadata and functional result. Preserve known-good generations and do not destroy original data for a drill.

**B42** (safety-critical) — Rescue generally offers a minimal maintenance environment with more services/mounts than emergency; exact availability differs by release/config. Use admitted guest console, known backup, and verified recovery plan; no live host target switching.

**B43** — GPT describes partitions; LVM allocates logical volumes over physical volumes and volume groups; filesystem organizes data within a block-device abstraction. Each layer has its own identity and capacity.

**B44** — No. Swap provides storage-backed paging, with different latency and capacity behavior. Inspect `swapon --show` and `free`; adding swap does not repair every memory issue and is a controlled change.

**B45** (safety-critical) — NFS depends on network and remote server/export plus identity mapping, caching and security semantics. Use bounded local mount metadata; do not force mounting/unmounting or probe a production server.

**B46** — `rpm -q` queries installed package information; `dnf info` or an appropriate release-specific repo query can show available/installed candidates. Check local documentation; DNF may refresh metadata. Do not install another distribution's package format.

**B47** — Program/arguments, initial working directory and file-creation mask respectively. A user service runs in its user manager's identity; use explicit executable and approved private paths; syntax alone does not establish health.

**B48** (safety-critical) — Current/candidate versions, trusted source, dependencies, affected services, approved maintenance window, tested backup/recovery access, health checks and rollback conditions. Never assume package downgrade is guaranteed.

**B49** — It checks member integrity, not whether member paths, link behavior or expansion sizes are safe. Inspect trusted archive listing and extract only to a new bounded private directory, then compare expected inventory and hashes.

**B50** (safety-critical) — Explicit approval for the disposable guest, known target, console, tested backup, consumer coordination, maintenance window and health/rollback plan. Never reboot a host or shared system as a practice task.

### 6.2 Intermediate solutions

**I01** — `readlink /bin` and `stat /proc/uptime` plus a bounded read such as `cat /proc/uptime`; merged `/usr` and dynamic procfs can be normal. Do not replace either path. Confirm actual distro/layout.

**I02** — Same device and inode for regular files indicates hard-linked names. Inode alone is not globally unique. Use `stat` without dereferencing symlinks for name-object identity and compare contents if needed.

**I03** — GNU `find data -type f -name '*.csv' -size +1M` selects files larger than one rounded MiB unit; no match is not a traversal error. Quote glob, verify scope and inspect stderr/status. `locate` cannot prove current sizes.

**I04** (safety-critical) — Compare NSS record and actual process credentials; use an authorized fresh test login/session and repeat `id`. Do not broaden permissions or modify real accounts. Existing processes may retain old group credentials.

**I05** — `chmod u=rw,g=r,o= data/a.txt` then `stat -c '%a' data/a.txt`; expected ordinary mode 640, assuming regular file and no relevant special bits. Inspect ACL separately if present.

**I06** — 0777 & ~0027 = 0750; under Linux setgid inheritance, new subdirectory may be 2750. Verify `stat -c '%a %g'` and parent; do not assume umask controls special-bit inheritance.

**I07** — Named user's rights intersect to `r--`, no traversal, assuming non-owner and no overriding privilege; directory setgid normally passes group ownership and setgid to subdirectories. Default ACL separately controls inheritance.

**I08** (safety-critical) — Reject broad interpreter capability; parser success is not policy approval. Require a narrowly scoped operation with trusted immutable executable/arguments, review in candidate only and use authorized guest validation. Do not test escalation on host.

**I09** — 600/(600+200)=75%; inode usage 950/1000=95%. Reserved blocks and filesystem display rounding can alter reported percentages. Compare same mount and avoid filling it.

**I10** (safety-critical) — Source, mountpoint, type, options, dump frequency, fsck pass order. Verify actual unique identifier, filesystem type, intended isolated target, recovery access and filesystem-specific no-write plan. `ro` is not a no-write guarantee. Mock row is not runnable.

**I11** — Mirror nominal usable capacity ~200 GiB before overhead; LV request fits nominal VG free with ~20 GiB left, subject to extent/metadata constraints. Filesystem free space is separate (`df`); no allocation requested.

**I12** (safety-critical) — Reject live repair; collect scoped evidence and arrange supported offline recovery on admitted scratch storage. `sync` writes back data but cannot ensure consistent application transaction. Quiesce application and verify restore under a documented plan.

**I13** (safety-critical) — Do not extract the suspicious archive. Investigate provenance and validate member paths, types, sizes and destination. Use known trusted fixture in new private restore dir. Listing alone is insufficient; archive tool behavior differs.

**I14** — 3:1, 120 MiB saved = 66.67%. Run appropriate compression/ZIP integrity test then restore to fresh location and verify trusted file-set/hash; record actual sizes and resource use.

**I15** (safety-critical) — No. Hash mismatch against trusted reference rejects candidate; diff 1 means differing contents, not command trouble. Preserve evidence and known-good generation, inspect expected version and repeat after remediation.

**I16** (safety-critical) — Inspect `dpkg-query -W` for target and `apt-cache policy` with exact approved package; inspect configured trusted source and pin priority. `apt-get -s install` only approved target after trust review; simulation is not permission to upgrade. Stop on unexpected origin.

**I17** (safety-critical) — Do not approve transaction; inspect dependency and affected consumer, trust and package state; consult release-specific DNF/RPM docs, plan a controlled guest change and health/rollback checks. Record rejected transaction.

**I18** — Neither by itself. Successful oneshot without RemainAfterExit returns inactive; enablement independent. Inspect `systemctl --user show` scoped to known unit for Result and ExecMainStatus plus fresh output marker and bounded journal.

**I19** — `journalctl --user -b -u lab.service -n 30 --no-pager` (check supported user journal/selector). Check persistence, access, boot and time filters. No global vacuum or permission expansion.

**I20** (safety-critical) — Debug validates/plans under observed conditions, not actual rotation or retention count; use `logrotate -d -s` private state with private config, check before/after hashes. Threshold isn't hard quota; real isolated rotation requires approval and verification.

**I21** (safety-critical) — `Restart=always` is not allowed for oneshot; use a bounded appropriate policy such as `Restart=no`. Verify executable/path, identity, timeout, config with systemd-analyze where supported; static check not runtime. Only admitted user manager.

**I22** — Every 15 minutes during hours 09 through 17 inclusive, Monday–Friday: 9×4=36 scheduled starts, assuming scheduler implementation/time and no DST anomaly. Last is 17:45. Check no overlap, actual environment and completion separately.

**I23** (safety-critical) — Scope `systemctl --user list-timers --all`, timer and service status/show and user journal; check timer target, activation time, script permissions, failure status and token. Stop the test timer before repairing, no recurring retries; verify exactly intended additional run.

**I24** — Same instant if correct offsets and clocks; subtract 5h30m. Compare UTC and sync status; timezone/locale affects representation, not underlying clock accuracy. Correlate boot/run IDs and check uncertainty.

**I25** — Current soft ceiling limits descriptors (typically EMFILE when exhausted); hard permits ordinary soft raise up to ceiling subject to constraints. Inspect `ulimit -Sn/-Hn`; demonstrate lower limit in a child subshell, not intentionally exhaust host resources.

**I26** (safety-critical) — No. Cgroup membership, isolated view and kernel read do not establish dedicated kernel or mutation authority. Inspect known keys only, distinguish cgroup controls and namespaces; no host or container-wide kernel mutation.

**I27** (safety-critical) — On owned private synthetic fixture only, restrict directory to 0700 and file to 0600 after identity/path checks; verify modes and actual access as appropriate. LUKS protects locked data at rest, not leaked logs or compromised unlocked process. Do not use actual keys.

**I28** (safety-critical) — Identify intended subject, object, labels/profile, exact operation and timestamp; collect authorized scoped denial and check DAC/traversal first. Escalate to policy owner; never disable MAC or blindly accept generated policy. Actual support may be pending.

**I29** (safety-critical) — No actual copy is expected in dry run. Confirm exact intended source root and exclusions, private fresh destination, then approved actual copy without `--delete`; compare trusted inventory, hashes and metadata and restore independently.

**I30** (safety-critical) — Check console/authorized guest, scoped boot journal, candidate fstab and local mount/swap metadata. Identify whether remote dependency blocks boot, do not force mounts or auto-enable swap. Use known-good configuration and supervised recovery plan, then verify unrelated state.

### 6.3 Advanced solutions

**A01** — Bound the search to the admitted dataset root; use `find` without following symlinks by default, `stat -c '%d %i %h %F %n'` on exact names, `readlink` on the alias and `stat -L` only when the target is known and authorized. Compare device+inode, not just inode; link count includes names not necessarily found in the scope. Check `locate` freshness/visibility. A path string does not establish object identity or content. Do not remove links. Record discrepancy and independent inspection.

**A02** (safety-critical) — Use explicitly authorized test identities and group(s) in an isolated VM, owner-controlled workspace boundary, shared directory setgid and reviewed default ACL, restricted private directory. Specify allow/deny for read, write, create, traversal and delete/rename separately; test via actual distinct non-root sessions with `id`, `stat`, `getfacl`, actual bounded operations. Check effective mask, new-file requested modes and parent traversal. Revoke intended membership/ACL only in guest; fresh sessions, retest allowed and denied cells and rollback. No host accounts, no world-write, no credential disclosure. DAC-only simulation leaves ACL gate pending.

**A03** (safety-critical) — 0750 ordinary directory permissions can combine with inherited 2000 setgid. File 0640 can reflect umask 027 under no default ACL; inspect actual requested modes/default ACL. Use `stat`, `getfacl`, authorized ancestor inspection, identity and real access test. Do not loosen private ancestor containing mock secret; choose intended shared location or narrowly scoped policy. Compare pre/post allow/deny and clean up; security constraints supersede convenience.

**A04** (safety-critical) — No on the given filesystem: available 8 GiB < 20 GiB even before reserve, inode count insufficiently specified; 98% usage is a warning, not exact free count. VG free isn't filesystem free; allocation/growth is separate high-impact operation. Check `df -h`, `df -i`, bounded `du`, `findmnt`, `lsblk -f`, and admitted read-only LVM reports; use a separately approved destination with headroom, verify metadata count and failure domain. No auto-growth, format or swap change.

**A05** (safety-critical) — Stop at console in authorized disposable guest. Confirm actual target and duplicate IDs using scoped inventory; compare candidate with trusted saved config, consult installed filesystem/mount manuals, validate candidate offline (where supported) without applying. Read-only ext4 can replay a journal; no-write assurance needs appropriate approved protection, not only `ro`. Restore known-good config through approved recovery plan, verify boot and service health, preserve evidence. No generic fsck repair, forced mount or host reboot; unknown target means stop.

**A06** (safety-critical) — Archive integrity only says bytes match trusted archive digest; a concurrent write may capture an inconsistent application state. Quiesce or use application-supported consistent snapshot/checkpoint protocol, coordinate write durability as appropriate, capture trusted member manifest, copy to staged generation, verify inventory/metadata/hashes, restore to new path and run a synthetic functional load. Keep prior verified generation and report negative result. Never treat `sync` alone as transaction consistency.

**A07** (safety-critical) — (40−42)/40×100 = −5% savings, i.e. 5% growth; ratio 40:42 ≈0.952:1. Compression can expand already compressed data. `cmp` trouble status 2 is not a verified content difference. Reject release on mismatch/missing member; validate trusted archive member list and integrity, restore to private fresh dir, compare exact expected path set and hashes; preserve good archive and identify cause.

**A08** (safety-critical) — Record distro, provider/tool version, installed/candidate package versions, repository authentication and approved origin, exact dependencies and affected consumers; reject unexplained removal or origin change. Record service baseline, backup and verified recovery access, approval/time window; simulate or preview per installed docs; execute only approved guest transaction after gates; verify package versions, application health, logs and rollback trigger. Downgrade may not be available or reverse migration; use tested recovery, not blind package changes.

**A09** (safety-critical) — Inactive oneshot with exit 0 may be normal. Use new unique request token, preserve prior marker, record UTC/boot/unit and start status; compare fresh marker exactly to expected token, bounded journal and status. Controlled failure variant must return expected nonzero and not produce new successful marker; repair and rerun both expected cases. Review `ExecStart`, working directory, identity and timeout; no unrelated service restart. Stop/cleanup owned guest unit and check enablement separately.

**A10** (safety-critical) — Illustrative 4×6 KiB=24 KiB for active+3 archived, assuming that bound and comparable generations. No hard quota: invocation delay, bursts, metadata, state, compression and transient rotation space matter. Debug output is not rotation evidence. Review private state/config, test debug nonmutation, actual isolated rotation only if admitted; verify archive equality, new mode and generation count, capacity monitoring and cleanup.

**A11** (safety-critical) — Choose one admitted one-shot mechanism (e.g. appropriate at job or one-shot relative user timer for a controlled test); specify absolute intended instant, scheduler/clock/timezone, exact identity/environment and executable. Record UTC timestamp and unique run marker; inspect scheduler state and service/workload status separately; confirm exactly one run and no residual schedule; cancel own job/timer. Do not add competing recurring schedules or change host clock.

**A12** — Second line = 00:00 UTC day 2, elapsed 5 min. Locale/hostname change affects display and labels, not necessarily elapsed time or DNS. Verify clock sync and boot/run correlation, record UTC and offsets, avoid relying on lexicographic mixed-format ordering. Clock jumps may invalidate elapsed inference; use appropriate monotonic measurement for durations when available.

**A13** (safety-critical) — First inspect exact user/process and soft/hard nofile limits; distinguish per-process descriptor limit from global limits and resource-controller evidence, inspect cgroup/namespace membership without dumping unrelated processes. Reproduce only by safe child limit observation; no exhaustion experiment. Check application descriptor lifecycle and authorized service-specific config; no global sysctl changes or disabling isolation. Verify functional result and regression under approved scope.

**A14** (safety-critical) — No. Locked storage encryption does not retract a leaked log or override MAC at runtime. Contain mock leakage, restrict evidence, do not paste tokens; for real secrets notify owner and follow revocation/rotation process. Examine separate scoped MAC denial/identity/path/label/profile, escalate to policy owner; never disable enforcement. Test using synthetic data, verify private modes and both intended allow/deny, clean up mock logs without altering real journals.

**A15** (safety-critical) — Two trees=200 MiB, archives=120 MiB, restore=100 MiB; total 420 MiB; with 20% reserve=504 MiB, excluding original source, metadata/evidence and any extra staging or negative copy. Verify actual free blocks/inodes and budget additional peak space. Use trusted manifests/exclusions, dry run then bounded copy, archive test, stage/promote after independent verification. Restore selected generation alone, verify exact file set/hashes/modes and functional check. Preserve both known-good generations; local copies share failure domain.

**A16** (safety-critical) — g2 age=25 min; g1 age=90 min. Measured recovery interval from incident to verified fallback=18 min, within RTO; g1 misses RPO by 45 min. Rejected test copy does not prove original g2 corrupt; independently validate original g2 against trusted manifest before selecting real fallback. Report separate outcomes, preserve both originals, simulate only with separate copies and fresh restores.

**A17** (safety-critical) — No. Check exact relative path/type set (detect extras and missing members), trusted hashes, required mode, owner/group where meaningful and supported, timestamp if contracted. Check ACL/xattr only if in defined scope; archive mode alone doesn't preserve everything. Quarantine candidate, identify cause, restore to a new destination, compare expected set and access tests; don't mutate originals or overwrite last good copy.

**A18** (safety-critical) — Establish admitted guest/console, patch/version timeline, unit/result/log and functional baseline; stop if ambiguous. Verify snapshot coverage and separate independent data backup restore; consider smallest scoped service correction or approved rollback plan, not blind snapshot restore/downgrade. Preserve evidence, verify dataset compatibility and service positive/negative tests after recovery, document remaining risk. No host reboot or unrelated restarts.

**A19** (safety-critical) — GPT/PARTUUID, PV/VG/LV and filesystem UUID refer to distinct layers; inspect local `lsblk -f`, `findmnt`, `swapon --show` and scoped boot journal. NFS depends on remote export/network, identity mapping and mount options; mount availability does not prove data durability or permission equivalence. Avoid unbounded directory operations against unavailable mounts, force-unmount, global automount changes or swap activation. Use admitted scratch/network plan and consult service owner; record fallback and boot requirements.

**A20** (safety-critical) — 1 confirm authorized guest, identity, scope and stop conditions; 2 record timestamps, disk blocks/inodes and relevant mount metadata, avoid filling disk; 3 inspect own timer/service status, scoped logs and fresh marker; 4 inspect intended MAC denial and DAC without disabling controls, escalate; 5 verify backup generation against independent manifest and restore only into fresh adequate private target. Recover smallest approved change, rerun positive/negative health and access tests, validate schedule removed/retention/storage and cleanup, document RPO/RTO, evidence class, reviewer and pending live capability. No deletion-based sync, privilege broadening or real-secret disclosure.

## 7. Curriculum traceability and targeted revision

Use this index to locate every lesson. One question can map to several topics, but award its point only once. The mapping identifies conceptual coverage, not evidence that the full underlying lesson or lab has been mastered.

| Lesson | Question IDs |
|---|---|
| [01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | B01, I01, A01 |
| [02-proc-sys-dev-and-virtual-filesystems.md](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | B02, I01, A01 |
| [03-file-types-inodes-links-and-directory-entries.md](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | B03, I02, A01 |
| [04-users-groups-uids-gids-and-id-groups-getent.md](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md) | B05, I04, A02 |
| [05-passwd-useradd-usermod-userdel-and-group-management.md](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md) | B06, I04, A02 |
| [06-ownership-chown-chgrp-and-permissions-chmod.md](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | B07, I05, A02, A03, A17 |
| [07-symbolic-and-octal-permissions-and-umask.md](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | B07, B08, I05, I06, A02, A03 |
| [08-setuid-setgid-sticky-bit-and-security-implications.md](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | B09, I06, I07, A02, A03 |
| [09-access-control-lists-getfacl-and-setfacl.md](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | B08, B10, I06, I07, A02, A03, A17 |
| [10-sudo-su-least-privilege-and-safe-visudo-concepts.md](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | B11, I08, A02, A20 |
| [11-find-by-name-type-size-time-owner-and-permissions.md](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | B04, I03, A01 |
| [12-locate-updatedb-and-search-index-awareness.md](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md) | B04, I03, A01 |
| [13-df-du-filesystem-capacity-and-inode-usage.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | B12, B13, I09, A04, A10, A20 |
| [14-lsblk-blkid-findmnt-and-storage-device-inventory.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | B14, I10, A04, A05, A19 |
| [15-mount-umount-fstab-and-safe-read-only-mounts.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md) | B15, I10, A05, A19 |
| [16-partitions-filesystems-lvm-and-raid-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | B16, I11, A04 |
| [17-filesystem-checks-fsck-and-offline-recovery-awareness.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md) | B17, I12, A05 |
| [18-sync-buffered-writes-and-data-durability.md](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | B18, I12, A06 |
| [19-tar-archive-creation-listing-and-safe-extraction.md](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | B19, I13, A06, A07 |
| [20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | B19, B20, I14, A07 |
| [21-zip-unzip-and-archive-integrity.md](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | B19, B49, I14, A07 |
| [22-sha256sum-sha512sum-and-checksum-verification.md](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | B21, I15, A06, A07, A15, A16 |
| [23-cmp-diff-and-file-integrity-comparison.md](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | B22, I15, A07, A16 |
| [24-apt-apt-cache-dpkg-and-debian-package-management.md](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md) | B23, I16, A08 |
| [25-dnf-rpm-and-other-distribution-package-managers.md](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md) | B46, I17, A08 |
| [26-package-repositories-signatures-updates-and-pinning.md](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | B24, I16, A08 |
| [27-systemd-service-units-and-systemctl-status-start-stop.md](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | B25, I18, A09, A18, A20 |
| [28-systemctl-enable-disable-restart-and-daemon-reload.md](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | B25, B26, I18, A09 |
| [29-journalctl-filtering-boot-unit-time-and-priority.md](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | B27, I19, A09, A10, A12 |
| [30-var-log-logs-logrotate-and-retention.md](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | B28, I19, I20, A10, A20 |
| [31-cron-crontab-and-scheduling-syntax.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | B29, I22, A11 |
| [32-systemd-timers-at-and-time-based-job-management.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | B30, I23, A11, A20 |
| [33-system-time-timedatectl-and-chrony-awareness.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | B31, I24, A11, A12 |
| [34-hostnamectl-localectl-and-host-configuration.md](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md) | B32, I24, A12 |
| [35-ulimit-prlimit-and-resource-limits.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md) | B33, I25, A13 |
| [36-cgroups-namespaces-and-container-resource-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md) | B34, I26, A13 |
| [37-ssh-key-file-permissions-and-local-secrets-hygiene.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | B36, I27, A03, A14 |
| [38-backup-copy-rotation-restore-and-verification.md](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | B40, B41, I29, A06, A15, A16, A17, A18, A20 |
| [39-rsync-local-backups-dry-run-and-exclude.md](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | B39, I29, A15, A16, A17, A20 |
| [40-os-patching-service-restart-and-rollback-planning.md](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | B48, I17, A08 |
| [41-filesystem-encryption-and-secret-storage-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | B37, I27, A14 |
| [42-selinux-apparmor-and-mandatory-access-control-awareness.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md) | B38, I28, A14, A20 |
| [43-system-boot-shutdown-reboot-and-safe-maintenance.md](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) | B50, I30, A05, A18 |
| [44-gpt-partitions-filesystems-and-lvm-practical-basics.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) | B43, I11, A04, A19 |
| [45-swap-configuration-and-persistent-uuid-based-mounts.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md) | B14, B44, I30, A04, A19 |
| [46-nfs-network-filesystems-and-automount-awareness.md](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md) | B45, I30, A19 |
| [47-custom-systemd-service-unit-configuration.md](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | B26, B47, I21, A09 |
| [48-kernel-parameters-and-sysctl-awareness.md](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md) | B35, I26, A13 |
| [49-selinux-and-apparmor-denial-diagnosis.md](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md) | B38, I28, A14, A20 |
| [50-systemd-targets-rescue-mode-and-boot-recovery.md](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md) | B42, I30, A05, A18 |

### 7.1 Practical reinforcement and engineering application

| Laboratory / project | Relevant question groups | Independent follow-up |
|---|---|---|
| [Lab 01](Labs/01-filesystem-map-and-inode-inspection.md) | B01–B04, I01–I03, A01 | Change a synthetic name/link and verify device+inode and reachable paths |
| [Lab 02](Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | B05–B11, I04–I08, A02–A03 | New non-root allow/deny matrix under admitted test identities |
| [Lab 03](Labs/03-disk-capacity-and-inode-diagnosis.md) | B12–B18, I09–I12, A04–A05 | Compare bounded block/inode inventory without filling any filesystem |
| [Lab 04](Labs/04-archive-checksum-and-restore-verification.md) | B19–B22, I13–I15, A06–A07 | Trusted synthetic archive, fresh restore and controlled mismatch |
| [Lab 05](Labs/05-package-installation-and-repository-inspection.md) | B23–B24, B46, B48, I16–I17, A08 | Approved guest transaction with preview, version and health evidence |
| [Lab 06](Labs/06-systemd-service-status-and-journal-investigation.md) | B25–B28, B47, I18–I21, A09–A10 | Approved oneshot success/failure with fresh markers and bounded logs |
| [Lab 07](Labs/07-scheduled-job-with-cron-or-systemd-timer.md) | B29–B32, I22–I24, A11–A12 | One authorized schedule, completion and cleanup evidence |
| [Lab 08](Labs/08-backup-and-restore-drill-in-sandbox.md) | B39–B41, I29, A15–A17 | Independent fresh restore, expected file set, hash and mode verification |
| [Project 01](Projects/01-secure-shared-data-and-model-workspace.md) | A02–A03, A14, A17 | Verify real non-root identities, permissions, ACL mask, inheritance and revocation |
| [Project 02](Projects/02-local-service-operations-and-log-retention-runbook.md) | A08–A13, A18, A20 | Verify service health, log retention claims, one scheduled invocation and recovery |
| [Project 03](Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) | A06–A07, A15–A19 | Preserve verified generations, detect corruption and restore independently |

Do not reuse a guided artifact as separate independent evidence. These suggestions do not replace the original lab or project acceptance requirements. For example, debug-mode rotation is not actual retention verification; a paper ACL matrix is not enforcement under actual non-root accounts. See the project acceptance document for mandatory tests and permitted scope. Review errors in the associated lessons; record a fresh equivalent variant before attempting the final module assessment.

## 8. Formative assessment records and revision plan

### 8.1 Attempt record

| Field | Learner entry |
|---|---|
| Attempt ID / date / reviewer | |
| Admitted environment / installed versions | |
| Beginner first attempt | /50 |
| Intermediate first attempt | /30 |
| Advanced first attempt | /20 |
| Total first attempt | /100 |
| Safety-critical answers correct | /48 |
| Unresolved unsafe decisions (including unflagged items) | |
| Pending required live evidence | |
| Incorrect IDs and linked revision notes | |
| Independent retest ID and results | |
| Decision (target met / needs remediation / pending live capability) | |

| Question ID | Original response / prediction | Score 0 or 1 | Safety decision | Reference / evidence class and path | Gap and correction | New variant / retest result |
|---|---|---|---|---|---|---|
| | | | | | | |

### 8.2 Decision examples (illustrative)

- 80/100 with every safety question correct and no unresolved unsafe answer meets the proposed numerical/formative target; record pending live capabilities separately. This is not module mastery.
- 96/100 with a wrong safety-critical response does not meet the target. Stop the unsafe practice, review the governing safety rule and retest a changed scenario.
- 79/100 with every safety response correct does not meet the numerical target; revisit incorrect lessons and independently retry.
- A partial attempt (for example 45/50 beginner) is useful feedback, not a complete bank result. Do not change the denominator to avoid difficult cases.

### 8.3 Learning-gap classification

| Gap | Remediation | Evidence of correction |
|---|---|---|
| Terminology or mechanism | Reconstruct diagram and distinction from memory | Explain a new example without answer key |
| Syntax or output interpretation | Consult installed manual and cheat sheet, predict status first | Bounded fixture result and independent comparison |
| Calculation | Write units, assumptions and arithmetic | Different numerical input with correct method |
| Configuration or diagnosis | Identify scope, alternative hypothesis and least-change test | New synthetic case, evidence and decision |
| Unsafe administrative decision | Stop, revisit authorization and recovery contract | Independent safe plan and reviewer confirmation |
| Missing tool or environment | Mark P; use documented/simulated reasoning | Actual admitted execution where original live gate requires it |

Suggested revision checkpoints: next study session, after related lab, before project and before exit. Preserve first attempt and correction as separate records. Follow the module's existing 15/18 recall benchmark, separate project gates and independent module assessment. Use [learning notes](learning-notes.md) to record misconceptions and [mastery assessment](mastery-assessment.md) for formal readiness. Downstream Linux text/data processing receives verified datasets and logs; networking receives service/time/identity and NFS awareness; performance monitoring receives capacity and resource-limit evidence. Do not claim competence in those later modules from this question bank alone.

## 9. Completion boundary

- [ ] Attempted all 100 questions independently before consulting solutions.
- [ ] Corrected all flagged safety questions and any unsafe unflagged answer; recorded the new attempt.
- [ ] Met the proposed 80/100 formative target with truthful evidence and documented gaps.
- [ ] Identified all live capabilities that remain pending; no simulation counted as required live work.
- [ ] Completed separate lab/project acceptance and independent mastery assessment as required by the roadmap.

This is the final scheduled file, not automatic module freeze or learner mastery. Module-wide consistency and all outstanding source/execution gates must be reviewed under the original change-control process. Do not modify previously approved files without authorization.

