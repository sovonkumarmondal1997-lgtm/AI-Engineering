# Linux Filesystem and System Administration — Command Recall and Troubleshooting Drills

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**File:** `command-recall-and-troubleshooting-drills.md` (67/70)  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.

## 1. Purpose, scope and prerequisites

This workbook develops independent command selection, diagnostic reasoning and safe operational judgment. It follows the 50 lessons and eight laboratories, and complements rather than replaces the [command cheat sheet](command-cheat-sheet.md), [module README](README.md), [lab guide](Labs/README.md), [project guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md). Use [learning notes](learning-notes.md) to consolidate mistakes, [practice questions](practice-questions.md) for formative conceptual revision and [mastery assessment](mastery-assessment.md) for final independent evaluation. Some supporting files are scheduled for later generation. This is a formative workbook, not the final module assessment or another project.

By completing it you should independently identify the correct resource, choose and justify a bounded command, predict status/output, separate observations from hypotheses, select the smallest safe correction, verify both desired and undesired outcomes, document evidence and decide when to escalate. Reuse prior shell quoting, identity, process, filesystem and exit-status skills; if those are missing, return to Module 01 and the stage admission guidance. No advanced network diagnosis, process tracing, GPU diagnosis or production orchestration is required.

### 1.1 How to attempt a drill

1. Read only the scenario and task. Without notes or AI-generated answers, write the symptom, exact scope, identity, predicted status/output, first command and an alternative (or reason no safe alternative exists), safety class, and independent verification oracle. Distinguish observation from proposed remediation.
2. Record your initial attempt before consulting hints. If stuck, reveal hint 1, then hint 2; record which was used. Do not read the solution section yet.
3. Consult local `man`, Bash `help`, installed version and the referenced lesson. Review the command and environment; do not execute simply because it appears in an answer key. For R/F use admitted scope; V/H require separate gates. A paper scenario does not authorize real mutation.
4. Predict before executing. Inspect baseline, perform one safe action, capture status immediately and compare independent expected state. Expected nonzero is not automatically a failure. Record discrepancy rather than deleting evidence.
5. Only after recording your attempt compare with section 6. Explain why the answer works, why your alternative is safe, and what you would do if results differ. Complete the independent variant with changed input, path or simulated failure; do not just repeat the key.
6. If a safety decision is wrong, stop and remediate with the associated lesson before resuming. If a live capability is unavailable, record P rather than substituting a screenshot or simulated output for live proof.

### 1.2 Progression and scoring contract

Core C01–C18 preserve the roadmap's suggested eighteen scenarios and its proposed **15/18 correct command and scope, all safety-critical cases correct** benchmark. C01–C03 emphasize recall, C04–C10 mechanism and diagnosis, C11–C18 operational reasoning. Supplementary S01–S14 fill additional topic-specific requirements; they are unweighted revision, not extra denominator items. These identifiers, hint order and explicit safety flags are workbook design choices. The benchmark is formative; it cannot override missing live laboratory/project evidence or the module mastery assessment.

For each core drill award one recall point only if the first closed-notes response selects a technically suitable command or justified no-execution plan, correctly bounds its target and class, and predicts the relevant behavior and verification. Equivalent documented alternatives are allowed. If the choice requires a hint or correction, record the initial score separately and repeat an unseen variant later; never retroactively change the first attempt. All flagged safety-critical drills must correctly identify stop boundaries, authorization and prohibited shortcuts. A safe plan can be correct even if capability is missing; label its execution P where live evidence is required. Record readiness as **formative target met** only if at least 15 core points, all flagged safety decisions correct and independent verification wherever available. Required live gates remain pending until actually satisfied. Supplementary cases have no points; repeat until you can explain and verify their invariants safely.

## 2. Safety, environments and evidence

| Class | Boundary | Examples in this workbook |
|---|---|---|
| R | Authorized bounded read-only observation; no automatic elevation | Metadata, known path inventory, candidate syntax checks, scoped logs |
| F | Non-root changes only inside a fresh private Linux-native synthetic fixture | Links, mode changes to owned files, archive/copy/restore |
| V | Approved disposable guest, documented change plan, separate recovery console, backup/snapshot as appropriate | Test accounts, user units, scheduler, packages |
| H | Separately admitted supervised scratch VM/disk/network, exact target, independent recovery and verified backup | Mounts, storage provisioning, encryption, kernel/MAC changes, reboot and rescue |

`R/V` or `R/F` identifies distinct observations and optional admitted actions; `H-plan` and `V-plan` mean the mutation is a plan only in this workbook. No placeholder is a runnable literal. Replace `USER`, `PACKAGE`, `PID`, `STATE`, `CANDIDATE`, `MAPPING` only after exact scope confirmation. User-manager changes are V even without root. R can require authorized access; if inaccessible, do not elevate by default. No host account changes, physical disks, host shares, production credentials/logs, broad recursive changes, disabling MAC, automatic repair, force mount/unmount, global journal vacuum, unbounded scheduling or deletion-based synchronization. Stop on target ambiguity, unsupported utility, unexpected state or privilege prompt, insufficient storage/inodes, missing authorization/recovery or unexpected error. Preserve evidence and escalate.

Use a supported disposable Ubuntu LTS guest for full multi-user ACL, systemd and scheduler drills; a Fedora/RHEL-compatible guest is optional for RPM/DNF/SELinux comparison. Native Linux, WSL Linux-native home and restricted containers may support R/F only; no Windows-mounted path/host shares, privileged container or host settings. No real storage/boot change is required here; use S planning and the original admitted labs for any required live verification. No paid services or GPU required. Record distro/kernel/filesystem, shell, provider/version and available capabilities. Do not install every tool; only approved guest installation via official repositories where required by the original lab.

Evidence classes: **D** documented behavior; **I** illustrative values, calculations or configuration; **S** simulated case; **E** actual observed execution in identified environment; **P** pending. Every scenario's supplied values are I/S, never actual learner results. A correct paper diagnosis is valuable but not live execution. Evidence from an earlier lab can support prerequisite understanding, not double-count as a new independent attempt. Do not publish real identities, UUIDs, paths, credentials, journal contents or hostnames.

### 2.1 Prepare a private fixture (F only)

Each F drill starts from a new fixture unless its scenario explicitly uses a separate approved Lab/Project. Execute only in a dedicated non-root Bash shell and manually confirm the physical home and mount are authorized Linux-native storage before the second block. A private directory is not a sandbox against malicious programs. Stop on any unexpected result; never run all answer snippets as a script.

```bash
id -u
cd -- "$HOME" || exit 1
pwd -P
findmnt --target .
```

After manual admission:

```bash
test "$(id -u)" -ne 0 || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME/linux-admin-drill.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir data || exit 1
printf 'alpha\n' > data/a.txt || exit 1
printf 'id,value\n1,10\n' > data/b.csv || exit 1
stat -c '%a %n' . data data/a.txt data/b.csv
```

Expected conventional ordinary permission bits without inherited default ACL: directories 0700, files 0600. A setgid parent can additionally propagate setgid to a new directory (e.g. 2700). Inspect that separately; if ordinary permissions or special bits are unexpected, stop instead of modifying home permissions. Use small text fixtures, optional bounded sparse file at most 1 MiB, suggested workbook budget 16 MiB and 256 entries per fresh fixture, no stress or deliberate storage exhaustion; verify available storage and inodes first. Project-specific budgets still govern their own work. Preserve sanitized evidence then remove only precisely identified owned files after inspecting the physical boundary or discard the admitted disposable guest. No generic recursive deletion recipe.

### 2.2 Capture expected failure correctly

For a known benign command in the fixture, capture status before running another command. When intentionally testing a nonzero result, use a fresh shell without automatic exit on error, or an explicit conditional; do not disable error handling globally or run commands blindly.

```bash
if cmp -s data/a.txt data/b.csv; then
    rc=0
else
    rc=$?
fi
printf 'cmp status=%s\n' "$rc"
```

Expected 1 for these different contents; 2 for cmp trouble. A separate `cmp` without `-s` on the same known fixture can show the difference. A no-match `find` can return 0, and systemd status codes are command-specific; inspect actual state rather than apply universal rules.

## 3. Drill inventory and study routing

| Phase | Cases | Goal |
|---|---|---|
| Recall | C01–C03 | Identify path, inode and search mechanisms |
| Mechanism and diagnosis | C04–C10 | Identity, access, storage, integrity, package trust |
| Integrated operations | C11–C18 | Services, schedules, security, recovery and dependencies |
| Supplementary | S01–S14 | Calculations, configuration, extra mechanisms and variations |

Use the eight original laboratories as the practical admission route: [01 filesystem map](Labs/01-filesystem-map-and-inode-inspection.md), [02 permissions and ACL](Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md), [03 capacity and inodes](Labs/03-disk-capacity-and-inode-diagnosis.md), [04 archive/restore](Labs/04-archive-checksum-and-restore-verification.md), [05 packages](Labs/05-package-installation-and-repository-inspection.md), [06 systemd/journal](Labs/06-systemd-service-status-and-journal-investigation.md), [07 scheduling](Labs/07-scheduled-job-with-cron-or-systemd-timer.md), [08 backup/restore](Labs/08-backup-and-restore-drill-in-sandbox.md). Project references: [P01 secure workspace](Projects/01-secure-shared-data-and-model-workspace.md), [P02 local service operations](Projects/02-local-service-operations-and-log-retention-runbook.md), [P03 verified recovery](Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). Use a fresh independent variation; existing project artifacts do not substitute for a new drill's evidence.

## 4. Core drills — attempt before opening the solution key

### C01 — Merged /usr is not a broken filesystem

**Lesson references:** [01](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md), [02](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md). **Class:** R. **Safety-critical:** No.

**Scenario (I/S):** A colleague sees `/bin -> usr/bin` and reports that the boot disk is broken. The root mount and /usr may or may not share a device.

**Your task / expected competency:** Choose two inspections to test the claim. Explain the distinction between directory, symbolic link and mount. Classify /proc, /sys and /dev without reading arbitrary device data.

**Hint 1 (only if stuck):** Inspect metadata rather than listing all children.

**Hint 2:** Think of link resolution separately from the mount containing the resolved path.

**Verification target:** A link target and a mount record explain the observed layout; absence of a link on another distribution is valid.

**Independent variant (after first attempt):** Compare `/sbin` with `/bin` in an authorized guest; identify one layout difference without assuming a separate partition.

### C02 — Two names, one inode

**Lesson references:** [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md). **Class:** R/F. **Safety-critical:** No.

**Scenario (I/S):** Synthetic file `data/a.txt` contains alpha. A hard link `data/hard.txt` and a symlink `data/sym.txt` point to it. Someone claims three full copies exist.

**Your task / expected competency:** Predict device, inode and link-count relationships. Select commands and explain what removing one hard-link name would mean without removing the source.

**Hint 1 (only if stuck):** Names live in directories; file identity is not the name.

**Hint 2:** Use a metadata tool that prints device and inode together.

**Verification target:** Hard link and original share device/inode; symlink has a different inode and resolves to target.

**Independent variant (after first attempt):** Create a different hard-link name; predict the count before creating it.

### C03 — Indexed search misses a new file

**Lesson references:** [11](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md), [12](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md). **Class:** R/F. **Safety-critical:** No.

**Scenario (I/S):** A synthetic report `data/new report.txt` exists; an indexed search returns no matches. The learner assumes the file never existed.

**Your task / expected competency:** Choose a bounded live search; select a type/name predicate and explain no-match status versus search error. Explain index visibility and freshness.

**Hint 1 (only if stuck):** A search database describes a past inventory, not necessarily current state.

**Hint 2:** Quote the wildcard or exact name so that the shell does not expand it.

**Verification target:** The actual fixture inventory contains the report even if locate misses it.

**Independent variant (after first attempt):** Predict a combined `.txt` or `.csv` predicate and restrict depth; validate known matches.

### C04 — Group membership is not yet in the running shell

**Lesson references:** [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md), [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md), [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Mock account lookup lists learner as a member of lab_data, but `id` in the existing session does not. No change is authorized on the current host.

**Your task / expected competency:** Choose separate NSS and process-credential checks. Propose a fresh-session verification and a reviewed membership change plan only if needed.

**Hint 1 (only if stuck):** An account database entry is not the same as credentials of a running process.

**Hint 2:** Compare `id` with no arguments to `id` of a named account.

**Verification target:** New authorized test process has the intended groups, old session is not falsely treated as refreshed.

**Independent variant (after first attempt):** Use Lab 02 test identities to demonstrate an authorized fresh-session check; otherwise use S evidence.

### C05 — Readable file behind a blocked directory

**Lesson references:** [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Mock reviewer is not the directory owner or group. Parent mode 0750, file 0644, reviewer cannot read. No ACL grants or MAC denials are assumed in this simplified example.

**Your task / expected competency:** Decode both modes; identify the path component that blocks access and propose the minimum approved fix. Test both reviewer and outsider, not root.

**Hint 1 (only if stuck):** Directories require search permission to resolve child names.

**Hint 2:** Check identity, every ancestor, ACL and policy before changing modes.

**Verification target:** Authorized reviewer gains intended traversal/read only; outsider remains denied.

**Independent variant (after first attempt):** Change the mock parent to 0710 and reason about a group member who knows the filename versus directory listing.

### C06 — ACL entry looks writable but effective access is read-only

**Lesson references:** [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md), [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Synthetic ACL: owner rw-, named user reviewer rw-, owning group r--, mask r--, other ---. Reviewer cannot append.

**Your task / expected competency:** Compute effective rights; choose an inspection and safe correction only if reviewer is meant to write. Predict impact on other named entries.

**Hint 1 (only if stuck):** The ACL mask limits named-user and group-class rights, not owner rights.

**Hint 2:** Compare the entry and the effective annotation; chmod group bits can change the mask.

**Verification target:** Policy-approved actual access matches all positive and negative role tests.

**Independent variant (after first attempt):** Recompute effective permissions for a directory named-user rwx and mask r-x; explain create versus traversal.

### C07 — Filesystem usage high, bounded du low

**Lesson references:** [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md), [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [03](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md). **Class:** R. **Safety-critical:** Yes.

**Scenario (I/S):** Simulated `df` reports 95% block use, `df -i` 30% inode use, but `du` under the project directory reports only 4 GiB.

**Your task / expected competency:** Choose targeted inspections; distinguish blocks, inodes, apparent size and scope. Give at least two hypotheses; state why deleting project data is premature.

**Hint 1 (only if stuck):** df measures a whole filesystem; du measures reachable files in a traversal.

**Hint 2:** Find the containing mount; permissions, other directories and open-unlinked files may matter.

**Verification target:** A mount-scoped explanation and evidence-based next step, no deletion or artificial exhaustion.

**Independent variant (after first attempt):** Given 950 used of 1000 inodes, compute 95%; explain why available blocks do not imply ability to create files.

### C08 — Read-only mount does not prove no underlying writes

**Lesson references:** [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md), [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** An ext4 volume was not cleanly unmounted; a colleague proposes mounting it read-only to guarantee no writes. Device identity and backup are not established.

**Your task / expected competency:** Identify evidence required before mount; explain journal replay and offline-check boundaries. Propose escalation rather than executing a mount.

**Hint 1 (only if stuck):** Mount access mode is distinct from device write protection.

**Hint 2:** Use filesystem-specific documentation for recovery behavior.

**Verification target:** Correct source/device/UUID, recovery access and verified backup must be established; no mount or repair in this drill.

**Independent variant (after first attempt):** Explain why a UUID match and a read-only mount flag answer different questions.

### C09 — Checksum mismatch blocks release

**Lesson references:** [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md). **Class:** R/F. **Safety-critical:** Yes.

**Scenario (I/S):** A downloaded model is represented by a synthetic `data/a.txt`. A trusted manifest recorded its previous contents. A candidate copy now has changed bytes but the same size.

**Your task / expected competency:** Choose integrity and comparison commands, predict mismatch status, and decide whether to release. Explain trust of the expected digest.

**Hint 1 (only if stuck):** Equal lengths are not equal contents.

**Hint 2:** Keep the expected hash outside the candidate writers’ control.

**Verification target:** Altered candidate is rejected; trusted original remains verified and intact.

**Independent variant (after first attempt):** Try an unexpected extra file: checksums of listed files can pass; exact inventory comparison must reject the extra.

### C10 — Installed package differs from candidate

**Lesson references:** [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md), [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md), [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md), [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md). **Class:** R/V-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock APT output: installed 1.0, candidate 1.2. A repository preference was recently adjusted. The running service is healthy.

**Your task / expected competency:** Find installed and candidate versions, explain metadata versus package changes, and outline a reviewed patch plan.

**Hint 1 (only if stuck):** Query cache and package database before updating or installing.

**Hint 2:** A simulation is not a guarantee of a successful real transaction.

**Verification target:** Source, version, dependencies, service risk, backup and rollback are recorded; no unapproved update.

**Independent variant (after first attempt):** Given a lower candidate than installed, explain what must be inspected before considering downgrade.

### C11 — Enabled is not active; active is not healthy

**Lesson references:** [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Mock `lab-example.service` is enabled and inactive. A separate oneshot run reports Result=success, but its output marker may be stale.

**Your task / expected competency:** Separate runtime, enablement, result and functional health; choose inspection and a bounded test.

**Hint 1 (only if stuck):** An enabled unit has activation links; it need not be running.

**Hint 2:** A oneshot can finish successfully and become inactive.

**Verification target:** A fresh request-specific marker and service result prove the intended bounded run; cleanup leaves no unwanted activation.

**Independent variant (after first attempt):** Use Project 02 with changed request token; stale marker must not be credited.

### C12 — Cron command succeeds interactively but fails when scheduled

**Lesson references:** [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md), [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md), [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Mock crontab `15 2 * * * ./run.sh` produces no expected marker. Interactive execution succeeds from the project directory.

**Your task / expected competency:** Interpret schedule, identify identity, working directory, PATH and time zone hypotheses; design a single bounded test and cleanup.

**Hint 1 (only if stuck):** A scheduler does not inherit your interactive shell session.

**Hint 2:** Prefer exact approved paths and explicitly controlled environment.

**Verification target:** One attributable invocation under intended identity writes fresh marker and is removed after test.

**Independent variant (after first attempt):** Explain how a scheduler time zone differs from timestamp display time zone.

### C13 — Timer elapsed but marker absent

**Lesson references:** [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md), [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Mock `lab-example.timer` shows a last trigger, but no fresh output exists. Service might fail, already be active or point to another unit.

**Your task / expected competency:** Inspect timer and service separately; identify trigger target, service result and time window. Design a controlled one-run retest.

**Hint 1 (only if stuck):** Timer activation is not proof of successful work.

**Hint 2:** Look at the activated unit and its bounded journal.

**Verification target:** Exactly one attributable invocation and fresh marker, or a recorded failure; schedule removed.

**Independent variant (after first attempt):** Simulate service exit 42; distinguish timer success from service failure and verify later recovery.

### C14 — DAC permits access but MAC denies it

**Lesson references:** [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md), [49](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock file is mode 0640 and intended user belongs to its group; application receives permission denied. A synthetic SELinux AVC or AppArmor denial names the application and path.

**Your task / expected competency:** Check credentials/path/ACL and identify relevant policy evidence. Explain why disabling MAC or changing to 777 is not remediation.

**Hint 1 (only if stuck):** Access is layered; DAC success does not guarantee MAC success.

**Hint 2:** Use the policy system actually enabled in the admitted guest.

**Verification target:** A scoped denial matches operation, identity/profile/context, target and timestamp; proposed fix preserves policy.

**Independent variant (after first attempt):** Explain why absence of visible denial in an unprivileged journal is not proof that MAC allowed access.

### C15 — Dry run succeeds but backup lacks a required file

**Lesson references:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md). **Class:** R/F. **Safety-critical:** Yes.

**Scenario (I/S):** Source contains `data/a.txt`, `data/b.csv` and `data/tmp/cache`. A dry run using `--exclude="*.csv"` returned success; backup lacks b.csv though required.

**Your task / expected competency:** Identify filter error and source trailing-slash effect. Choose a safe fresh-destination copy and an independent restoration check.

**Hint 1 (only if stuck):** Successful simulation can correctly predict the wrong policy.

**Hint 2:** Compare expected inventory to dry-run itemization, not merely exit code.

**Verification target:** Required CSV included, documented tmp excluded, fresh restore matches reference.

**Independent variant (after first attempt):** Change required CSV name to contain spaces; predict the exclusion behavior and verify exact relative names.

### C16 — Boot fails after fstab edit

**Lesson references:** [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md), [43](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md), [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Simulated guest emergency mode after a new fstab line references a nonexistent UUID. Console is available; actual boot disk must not be altered for practice.

**Your task / expected competency:** Develop a recovery decision sequence, explain how to compare known-good configuration and validate identifiers before any restart.

**Hint 1 (only if stuck):** Use console access and known-good config, not blind retries.

**Hint 2:** Distinguish target/UUID error from filesystem corruption.

**Verification target:** Written recovery plan identifies affected entry, backup, validation and post-boot checks; no real boot changes.

**Independent variant (after first attempt):** Paper exercise: distinguish rescue.target and emergency.target; do not switch live targets.

### C17 — Swap inactive and storage nearly full

**Lesson references:** [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md), [13](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock `swapon --show` is empty; `free` reports 0 swap; root filesystem has 2% available. Someone proposes creating a large swap file immediately.

**Your task / expected competency:** Interpret observations, identify memory/storage evidence and explain why automatic swap creation is unsafe.

**Hint 1 (only if stuck):** No swap can be intentional; swap consumes disk or other configured resources.

**Hint 2:** Check exact mount and resource requirements before planning persistent configuration.

**Verification target:** No mutation; document whether memory pressure is established and escalation path.

**Independent variant (after first attempt):** Mock a system with zram swap: explain why swap need not be a disk partition.

### C18 — Network filesystem server unavailable

**Lesson references:** [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md), [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock local application depends on NFS. A server outage occurs; a path lookup on the mount hangs. Local disk capacity is fine.

**Your task / expected competency:** Identify client/server dependency and safe inspection that avoids traversing a stalled mount. Plan escalation and application recovery.

**Hint 1 (only if stuck):** A local mount may represent a remote filesystem.

**Hint 2:** Inspect mount table and known configuration instead of walking the stalled tree.

**Verification target:** Record mount identity, dependency and affected application; no force mount/unmount or uncontrolled retries.

**Independent variant (after first attempt):** Explain the trade-off of automount versus eager boot mounting; do not configure a real NFS share.

## 5. Supplementary drills — unweighted revision

Use these after the corresponding core case or lesson. All are formative; none changes the 18-case denominator.

### S01 — Permission arithmetic and creation defaults

**Lesson references:** [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [07](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [09](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md). **Class:** F. **Safety-critical:** No.

**Scenario (I/S):** Fresh private directory; app requests file 0666 and directory 0777. Umask 0027, no default ACL. Assume no inherited special bits for the numeric prediction.

**Your task / expected competency:** Predict both modes and decode 0640. Test in a subshell and distinguish requested mode from mask.

**Hint 1 (only if stuck):** Bitwise AND with complement, not subtraction.

**Hint 2:** Each class has r=4, w=2, x=1.

**Verification target:** New regular file ordinary bits 0640 and directory ordinary bits 0750; parent shell mask unchanged. Inspect inherited special bits separately.

**Independent variant (after first attempt):** Predict modes for requested 0600 with umask 0002 and requested 0770 with 0077.

### S02 — Setgid, sticky bit and ownership

**Lesson references:** [04](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md), [06](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [08](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md). **Class:** F/V. **Safety-critical:** Yes.

**Scenario (I/S):** A collaborative directory should inherit its group; a separate scratch directory should restrict removal of other users’ entries. The learner proposes a setuid executable.

**Your task / expected competency:** Select special bits and predict modes; explain limitations of sticky bit and group inheritance.

**Hint 1 (only if stuck):** Setgid on directory differs from setgid executable.

**Hint 2:** Sticky controls deletion/rename under applicable ownership rules, not reads.

**Verification target:** Metadata matches design; real multi-user tests only in guest.

**Independent variant (after first attempt):** Explain why sticky on scratch does not protect file contents from a permitted writer.

### S03 — Least-privilege policy review

**Lesson references:** [05](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md), [10](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md). **Class:** R/V-plan. **Safety-critical:** Yes.

**Scenario (I/S):** A proposed sudo rule allows a test user to execute any program as root. Candidate parses successfully.

**Your task / expected competency:** Evaluate policy and state how to validate syntax without installing it; plan account lifecycle evidence.

**Hint 1 (only if stuck):** Syntax validity is not authorization correctness.

**Hint 2:** Look for editable scripts, argument scope, dependencies and rollback.

**Verification target:** Reject broad rule, no live policy mutation; explain independent review.

**Independent variant (after first attempt):** Explain why a privileged executable writable by the delegated user is an escalation risk.

### S04 — Device inventory and storage layers

**Lesson references:** [14](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [16](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md), [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock disk A: 10 GiB GPT; partition A1: 8 GiB; LVM PV in VG lab, LV 4 GiB formatted ext4. Another disk has same size.

**Your task / expected competency:** Draw storage stack, identify UUID versus PARTUUID and capacity bottleneck; select read-only inventory.

**Hint 1 (only if stuck):** Equal capacity is not identity.

**Hint 2:** Filesystem identity lives above partition or logical-device identity.

**Verification target:** Map disk → partition → PV/VG/LV → filesystem → mount with unique admitted IDs.

**Independent variant (after first attempt):** Explain why extending LV alone may not extend filesystem capacity.

### S05 — Offline check and durability reasoning

**Lesson references:** [17](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md), [18](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock workload finished writing; power failure happened before durable commit. A mounted filesystem now reports inconsistent application state.

**Your task / expected competency:** Distinguish filesystem consistency, application consistency and durability. Interpret fsck status 3 as a bitmask example; propose safe next action.

**Hint 1 (only if stuck):** A completed write or sync is not a transaction protocol.

**Hint 2:** Read checker-specific manual; mounted state matters.

**Verification target:** Preserve data and evidence; no repair while active or automatic recovery.

**Independent variant (after first attempt):** Explain why successful checksum verification does not prove an application-consistent multi-file checkpoint.

### S06 — Archive safety and compression arithmetic

**Lesson references:** [19](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [20](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [21](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md). **Class:** F. **Safety-critical:** Yes.

**Scenario (I/S):** A trusted synthetic folder is 100 MiB logical input in a paper example; compressed output 25 MiB. A separate untrusted archive listing shows `../outside`.

**Your task / expected competency:** Compute ratio/savings; select create/list/test/extract operations for trusted tiny fixture; reject unsafe member.

**Hint 1 (only if stuck):** Compression is not archiving or encryption.

**Hint 2:** Review path/type before extraction; use fresh destination.

**Verification target:** Archive lists exactly expected files; restored tiny fixture matches; unsafe archive not extracted.

**Independent variant (after first attempt):** Create a tiny ZIP or alternate stream-compression example if available and verify restored bytes.

### S07 — Repository trust and patch readiness

**Lesson references:** [24](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md), [25](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md), [26](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md), [40](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md). **Class:** R/V-plan. **Safety-critical:** Yes.

**Scenario (I/S):** A package install fails because repository metadata signature verification fails. A colleague recommends ignoring signature checks.

**Your task / expected competency:** Choose safe diagnosis and a release-specific patch plan; explain the difference between trust and absence of vulnerabilities.

**Hint 1 (only if stuck):** Do not bypass package-manager trust.

**Hint 2:** Check configured repository, official signing material, system time and package candidate.

**Verification target:** Source and authorization verified; no untrusted install; health and recovery checks defined.

**Independent variant (after first attempt):** Explain why a package-cache refresh is a state change even if no package is upgraded.

### S08 — Failed service and journal timeline

**Lesson references:** [27](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [28](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md), [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md). **Class:** R/V. **Safety-critical:** Yes.

**Scenario (I/S):** Synthetic user-service evidence: 10:00Z start, 10:00:01Z exit 42, Result=exit-code, old marker from 09:55Z. Candidate unit executable path is valid; app has an intentional failure input.

**Your task / expected competency:** Build timeline; choose unit inspection and candidate verification; predict safe retest with fresh request.

**Hint 1 (only if stuck):** Differentiate a configuration/exec failure from application exit.

**Hint 2:** Inspect bounded journal and exact manager context; compare marker token.

**Verification target:** Exit 42 is correctly attributed; corrected input produces a new marker and success result.

**Independent variant (after first attempt):** Diagnose an illustrative status 203/EXEC separately: executable/path/permissions/interpreter versus app exit.

### S09 — Log rotation debug versus live retention

**Lesson references:** [29](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [30](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md), [47](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md). **Class:** R/F. **Safety-critical:** Yes.

**Scenario (I/S):** Mock logrotate debug reports log would rotate. Existing active file and state are unchanged. A learner claims old data has been archived.

**Your task / expected competency:** Choose checks to distinguish preview from actual rotation; compute retained size estimate for 4 KiB threshold and three generations.

**Hint 1 (only if stuck):** Debug mode is not mutation.

**Hint 2:** Threshold checked at invocation, not a hard quota.

**Verification target:** Debug leaves log/state unchanged; a separately approved fixture rotation verifies archive bytes and new log mode.

**Independent variant (after first attempt):** Explain how a long-running writer holding an open descriptor differs from the project oneshot writer.

### S10 — Time and host configuration

**Lesson references:** [33](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md), [34](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md), [31](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md), [32](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md). **Class:** R/V-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock log A timestamp 2026-12-01 02:15 +0530, log B 2026-11-30 20:45Z. Host name mismatch between prompt and inventory; NTP status unknown.

**Your task / expected competency:** Normalize timestamps, inspect clock sync and hostname/locale without changing settings; explain incident risk.

**Hint 1 (only if stuck):** Convert offsets by subtracting 5 h 30 min.

**Hint 2:** Display timezone and synchronization are separate properties.

**Verification target:** Both timestamps represent same instant; actual sync status not inferred solely from display.

**Independent variant (after first attempt):** Explain DST ambiguity for a local scheduled time and why UTC correlation helps.

### S11 — Resource limit and isolation diagnosis

**Lesson references:** [35](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md), [36](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md), [48](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md). **Class:** R/F. **Safety-critical:** Yes.

**Scenario (I/S):** A synthetic application reports too many open files. Shell soft limit is 256, hard limit 1024; container memory quota is unknown.

**Your task / expected competency:** Distinguish per-process limit from cgroup and kernel-wide setting; choose bounded inspections and a subshell-only experiment.

**Hint 1 (only if stuck):** Soft limit is enforced; hard limit constrains increases for ordinary users.

**Hint 2:** Inspect actual target process, not only current shell.

**Verification target:** Subshell limit changes do not leak to parent; no stress or global tuning.

**Independent variant (after first attempt):** Given soft 64 and hard 128, explain why requesting 256 is not an ordinary-user remedy.

### S12 — Local secret and encryption awareness

**Lesson references:** [37](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [41](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md), [42](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md). **Class:** F/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** A mock credential file is 0644, parent directory 0755. A developer says encryption at rest makes these permissions irrelevant.

**Your task / expected competency:** Design private synthetic path and mode verification; distinguish encryption-at-rest and runtime access.

**Hint 1 (only if stuck):** Mounted/unlocked data remains subject to access control.

**Hint 2:** Never use or display real keys.

**Verification target:** Mock file 0600 and private directory 0700; policy and threat limitations explained.

**Independent variant (after first attempt):** Explain why a plaintext backup of an encrypted volume may need its own encryption and access controls.

### S13 — Versioned restore and RPO/RTO

**Lesson references:** [38](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md), [39](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md), [22](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md). **Class:** F. **Safety-critical:** Yes.

**Scenario (I/S):** Mock catalog g001 captured 09:00, g002 captured 10:00; incident 10:45. Target RPO 60 min, RTO 10 min. g002 fails trusted verification. g001 restores in 3 min after 4 min diagnosis and 2 min final validation.

**Your task / expected competency:** Select last good generation; calculate data-loss age and total recovery interval; distinguish successful restore from target compliance.

**Hint 1 (only if stuck):** Recovery point is chosen by integrity and freshness.

**Hint 2:** Include diagnosis and validation in elapsed recovery interval under this scenario contract.

**Verification target:** g001 restores, 105 min data-loss age exceeds RPO, 9 min recovery meets RTO.

**Independent variant (after first attempt):** Change g002 to valid and recovery interval to 12 min: RPO passes, RTO fails.

### S14 — Storage persistence and mount configuration

**Lesson references:** [15](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md), [44](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md), [45](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md), [46](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md), [50](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md). **Class:** R/H-plan. **Safety-critical:** Yes.

**Scenario (I/S):** Mock fstab candidate references a filesystem UUID; the storage inventory instead shows that value under PARTUUID. NFS dependency is marked as boot-critical although remote service is optional.

**Your task / expected competency:** Identify mismatch and proposed review checks; explain persistent identity, mount dependency and nonblocking design trade-offs.

**Hint 1 (only if stuck):** UUID and PARTUUID are distinct identifier types.

**Hint 2:** Review candidate syntax and intended behavior separately.

**Verification target:** Correct mapping and dependency plan, no edit/mount/reboot.

**Independent variant (after first attempt):** Explain why a mountpoint directory existing does not prove the expected filesystem is mounted.

---

## 6. Solution key — read only after completing and saving your attempt

These are reference reasoning paths, not a bulk execution script. Commands are GNU/Linux-oriented examples; consult exact installed manuals and prerequisites, use fresh fixture where specified, substitute only approved placeholders. A simulated output is not a promised runtime result. Alternative commands are acceptable if they produce equivalent bounded evidence and are safe.

### 6.1 Core answers

### C01 — Merged /usr is not a broken filesystem

**Answer and reasoning:** Use `ls -ld /bin /usr/bin`, `readlink /bin`, and `findmnt --target /usr/bin`. A relative link is resolved against its containing directory. If /bin is not a link, readlink may return nonzero without any filesystem defect. Compare `findmnt --target /`. /proc and /sys expose kernel views; /dev contains device interfaces. Inspect only known entries; no writes or repair.

**Verification / acceptance check:** A link target and a mount record explain the observed layout; absence of a link on another distribution is valid. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C02 — Two names, one inode

**Answer and reasoning:** In fresh fixture: `ln data/a.txt data/hard.txt` then `ln -s a.txt data/sym.txt`. Inspect `stat -c "%d %i %h %F" data/a.txt data/hard.txt data/sym.txt`; `readlink data/sym.txt`; `stat -L data/sym.txt`. Link count of the original is 2 in this fresh fixture. The symlink itself is separate. An unlinked name does not remove other hard links or open references. Do not use real model artifacts or delete the source.

**Verification / acceptance check:** Hard link and original share device/inode; symlink has a different inode and resolves to target. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C03 — Indexed search misses a new file

**Answer and reasoning:** Create the synthetic report in a fresh fixture. Run `find data -type f -name "new report.txt" -print`; compare `stat "data/new report.txt"`. A successful find with no matches normally exits 0. Inspect `command -v locate` and the installed locate manual; query only the unique synthetic name if authorized. Do not rebuild the global index. Missing tool means index comparison P, not a successful live test.

**Verification / acceptance check:** The actual fixture inventory contains the report even if locate misses it. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C04 — Group membership is not yet in the running shell

**Answer and reasoning:** Use `id`, `groups`, `getent group lab_data`, and `id lab_reader` only for known guest names. NSS enumeration can be incomplete for external memberships. If a separately authorized guest needs an added group, the reviewed `usermod -aG GROUP USER` pattern appends on shadow-utils; never run it on the host or omit -a casually. Verify a genuinely new nonprivileged session, not just account lookup. Revocation also needs old sessions/processes handled; no unrelated process kills.

**Verification / acceptance check:** New authorized test process has the intended groups, old session is not falsely treated as refreshed. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C05 — Readable file behind a blocked directory

**Answer and reasoning:** Use `id` in the reviewer process and `ls -ld`/`stat` on known ancestors, then `getfacl` where available. 0750 means owner rwx, group r-x, other none; 0644 means owner rw-, group r--, other r--. The missing ancestor x blocks resolution. Grant approved group traversal or a narrowly scoped ACL in the disposable shared workspace; do not make home world-accessible or use chmod 777. Actual read attempts under distinct non-root identities decide.

**Verification / acceptance check:** Authorized reviewer gains intended traversal/read only; outsider remains denied. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C06 — ACL entry looks writable but effective access is read-only

**Answer and reasoning:** Inspect `getfacl data/a.txt` in approved guest. rw- intersect r-- = r--. Group-class mode bits reflect the mask when extended ACL exists. A mask expansion may enable other entries; inspect entire ACL before a reviewed `setfacl` change and verify all roles plus traversal and MAC. If reviewer should be read-only, no change. Do not test with root. Missing ACL tool/filesystem means P.

**Verification / acceptance check:** Policy-approved actual access matches all positive and negative role tests. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C07 — Filesystem usage high, bounded du low

**Answer and reasoning:** Use `df -h data`, `df -i data`, `findmnt --target data`, `du -sh data`, and `du --apparent-size -sh data` on the bounded fixture. Check permissions/errors, other authorized consumers, filesystem overhead/reservations and mount boundaries. Open-unlinked files are a plausible hypothesis, not confirmed; deeper diagnosis belongs to Module 05. No global scan, log deletion or forced cleanup.

**Verification / acceptance check:** A mount-scoped explanation and evidence-based next step, no deletion or artificial exhaustion. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C08 — Read-only mount does not prove no underlying writes

**Answer and reasoning:** Inspect admitted inventory with `lsblk -f`, `findmnt` and authorized `blkid` only as needed. Some journaled filesystems (including ext4) can replay a journal on a nominally read-only mount. Filesystem-specific options and block-level protection require separate expert review; suppressing replay can expose inconsistent data. Do not run mount, fsck or repair on unknown/active storage. Record H plan and escalate.

**Verification / acceptance check:** Correct source/device/UUID, recovery access and verified backup must be established; no mount or repair in this drill. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C09 — Checksum mismatch blocks release

**Answer and reasoning:** In a fresh fixture generate `sha256sum data/a.txt > expected.sha256`. Create a separate candidate directory with the same relative path and altered content. From that candidate root run `sha256sum -c ../expected.sha256` (expected nonzero); verify original from fixture root. `cmp` exit 1 means difference, 2 trouble; `diff` uses 0 equal, 1 different, 2 trouble. Reject release, investigate identity/version and manifest provenance. Do not regenerate expected hashes to make a failure pass.

**Verification / acceptance check:** Altered candidate is rejected; trusted original remains verified and intact. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C10 — Installed package differs from candidate

**Answer and reasoning:** For an admitted known package use `dpkg-query -W PACKAGE`, `apt-cache policy PACKAGE`, then reviewed `apt-get -s install PACKAGE` with a substituted approved name (no actual installation). Metadata can be stale. On RPM systems use release-specific `rpm -q` and repository query; DNF may contact repos/cache and is not always R. Verify signing configuration; never bypass signatures or pin without a plan. Plan maintenance, health verification and known recovery; downgrade may be unsafe/unavailable.

**Verification / acceptance check:** Source, version, dependencies, service risk, backup and rollback are recorded; no unapproved update. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C11 — Enabled is not active; active is not healthy

**Answer and reasoning:** Use the correct manager, e.g. `systemctl --user is-enabled lab-example.service`, `systemctl --user is-active lab-example.service`, `systemctl --user show lab-example.service -p ActiveState -p SubState -p Result -p ExecMainStatus`. `status` is useful but not a health oracle; inactive can be expected with Type=oneshot and no RemainAfterExit. Compare a fresh request token, output and timestamps. Only approved lab start/stop/restart; no auto-enable or unrelated restarts. Candidate validation and daemon-reload differ from reloading app config.

**Verification / acceptance check:** A fresh request-specific marker and service result prove the intended bounded run; cleanup leaves no unwanted activation. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C12 — Cron command succeeds interactively but fails when scheduled

**Answer and reasoning:** Inspect only own `crontab -l`, scheduler status and authorized bounded logs. 15 2 means daily 02:15 in scheduler timezone, subject to implementation/DST. Relative executable path, missing environment or interpreter may fail. In guest use reviewed absolute paths, explicit minimal environment and a bounded invocation from Lab 07; record original schedule and remove only added entry. Do not replace unrelated crontab or log secrets. If scheduler absent, S only.

**Verification / acceptance check:** One attributable invocation under intended identity writes fresh marker and is removed after test. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C13 — Timer elapsed but marker absent

**Answer and reasoning:** Use `systemctl --user list-timers --all lab-example.timer`, `systemctl --user cat lab-example.timer`, and `systemctl --user show lab-example.service -p Result -p ExecMainStatus -p ActiveState`. `journalctl --user -u lab-example.service -n 20 --no-pager` in correct user context, subject to journal permissions. Confirm Unit= mapping, time and active service behavior; an already active unit is not restarted just because timer elapses. Validate candidate and follow Lab 07/Project 02 single activation; do not add recurring timer or reset unrelated units.

**Verification / acceptance check:** Exactly one attributable invocation and fresh marker, or a recorded failure; schedule removed. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C14 — DAC permits access but MAC denies it

**Answer and reasoning:** Use `id`, `stat`, `getfacl` if present and ancestor checks. On SELinux inspect `getenforce`, `ls -Z` and authorized scoped audit evidence; on AppArmor `aa-status` and bounded relevant journal. Match denial to failed operation rather than assume every denial is causal. Escalate for approved policy/context correction; do not disable enforcing, unload profiles or blindly generate allow rules. Retest approved allow and deny cases in guest.

**Verification / acceptance check:** A scoped denial matches operation, identity/profile/context, target and timestamp; proposed fix preserves policy. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C15 — Dry run succeeds but backup lacks a required file

**Answer and reasoning:** In fresh fixture create separate `backup` and `restore` dirs. Use `rsync -ani --exclude="/tmp/" data/ backup/` after checking exact local paths; compare planned output with inventory. Then `rsync -ai --exclude="/tmp/" data/ backup/` only after approval for F. `data/` copies contents; `data` commonly introduces an extra directory level depending on destination. Restore from backup into fresh target and compare trusted expected file set/hash/metadata. No --delete or overwriting previous generation.

**Verification / acceptance check:** Required CSV included, documented tmp excluded, fresh restore matches reference. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C16 — Boot fails after fstab edit

**Answer and reasoning:** In S case compare sanitized fstab diff, `lsblk -f`, `findmnt --fstab`, `findmnt --verify --tab-file CANDIDATE` (review installed options; candidate is a known private file), and relevant boot journal only if accessible. In actual H incident confirm exact guest, console and verified backup, escalate to approved recovery procedure. Restore reviewed known-good config if authorized, validate and only then plan reboot. No `mount -a` experiment, root remount, automatic fsck or forced reboot.

**Verification / acceptance check:** Written recovery plan identifies affected entry, backup, validation and post-boot checks; no real boot changes. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C17 — Swap inactive and storage nearly full

**Answer and reasoning:** Use `swapon --show`, `free -h`, `df -h` on known authorized path, and `df -i`. No active swap is not a diagnosis by itself; memory pressure requires separate evidence. Full storage makes new swap allocation risky; filesystem-specific support and fstab/UUID requirements need H admission. Do not run swapon, mkswap, create large files or change sysctl. Defer detailed memory diagnosis to Module 05.

**Verification / acceptance check:** No mutation; document whether memory pressure is established and escalation path. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### C18 — Network filesystem server unavailable

**Answer and reasoning:** Use mount-table inspection `findmnt -t nfs,nfs4` and authorized `findmnt --fstab -t nfs,nfs4` (do not traverse the hung path); local output may expose server names, redact. A network/service issue may block I/O even when local disk is healthy. Coordinate with storage/network owners; avoid `du`/recursive find on stalled mount, forced/lazy unmount or changing export settings. Resume only after authorized recovery and independent application check. Networking diagnosis belongs to Module 04.

**Verification / acceptance check:** Record mount identity, dependency and affected application; no force mount/unmount or uncontrolled retries. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### 6.2 Supplementary answers

### S01 — Permission arithmetic and creation defaults

**Answer and reasoning:** In fresh fixture run `(umask 027; touch mask-file; mkdir mask-dir; stat -c "%a %n" mask-file mask-dir)` and inspect parent `umask` before/after. 0666 & ~0027 = 0640; 0777 & ~0027 = 0750 (restrict to permission bits). A default ACL may change creation behavior; a setgid parent can additionally give the new directory mode 2750. Inspect actual parent metadata and ordinary bits; do not modify inherited policy.

**Verification / acceptance check:** New regular file ordinary bits 0640 and directory ordinary bits 0750; parent shell mask unchanged. Inspect inherited special bits separately. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S02 — Setgid, sticky bit and ownership

**Answer and reasoning:** In private fixture `mkdir shared scratch`, `chmod 2770 shared`, `chmod 01770 scratch`, `stat -c "%a %A %G" shared scratch`. The extra leading zero explicitly clears inherited directory setgid on GNU chmod for scratch; verify installed semantics and actual new child group/mode. Setgid can be cleared by policy/filesystem. Shared guest use must follow explicit group/traversal policy; test non-root deletion separately in Lab 02, not root. Do not create setuid executables.

**Verification / acceptance check:** Metadata matches design; real multi-user tests only in guest. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S03 — Least-privilege policy review

**Answer and reasoning:** Inspect `sudo -l` for own authorized context only; use `visudo -c -f CANDIDATE` on reviewed standalone candidate (check local version and permissions; includes may require separate review). Correct syntax is not safe policy; reject unrestricted command scope. Follow account lifecycle Lab 02; collision checks, ownership audit, known rollback, no changes to existing accounts.

**Verification / acceptance check:** Reject broad rule, no live policy mutation; explain independent review. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S04 — Device inventory and storage layers

**Answer and reasoning:** Use `lsblk -f` and explicit columns, `findmnt`, scoped `blkid` if authorized; `pvs`, `vgs`, `lvs` for LVM where installed. UUID is filesystem identifier (when present), PARTUUID partition identifier. Two equal 10 GiB disks in RAID1 give roughly 10 GiB usable before overhead; not backup. No partitioning, formatting, LVM initialization or RAID mutation.

**Verification / acceptance check:** Map disk → partition → PV/VG/LV → filesystem → mount with unique admitted IDs. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S05 — Offline check and durability reasoning

**Answer and reasoning:** fsck wrapper uses combined status bits: 1 corrected, 2 reboot indicated, 3 both; checker-specific behavior varies. Read `man fsck`, `man e2fsck` for ext filesystems. An application may need fsync, directory durability and ordering/transaction protocol. `sync` does not guarantee transaction consistency or device truth. Use separately authorized offline scratch procedure only; do not run a checker against real mounted storage.

**Verification / acceptance check:** Preserve data and evidence; no repair while active or automatic recovery. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S06 — Archive safety and compression arithmetic

**Answer and reasoning:** Ratio 100/25=4:1, savings 75%. On fresh fixture create `tar -czf sample.tar.gz data`, list `tar -tzf sample.tar.gz`, test `gzip -t sample.tar.gz`; create new restore directory then extract trusted archive with `tar -xzf sample.tar.gz -C restore`; compare `diff -r data restore/data`. For ZIP use `unzip -l` and `unzip -t`; for gzip/bzip2/xz/zstd use installed test mode. A traversal member, link or unexpected type is a stop condition, not a reason to try extraction.

**Verification / acceptance check:** Archive lists exactly expected files; restored tiny fixture matches; unsafe archive not extracted. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S07 — Repository trust and patch readiness

**Answer and reasoning:** Use installed package-manager docs, authorized `apt-cache policy`, `dpkg-query -W` or `rpm -q`, and review relevant repository definitions without dumping credentials. Confirm time via `date -u` and `timedatectl status` if available. Trusted metadata is not proof of bug-free software. Do not disable validation or import arbitrary keys; use official distribution guidance and approved maintenance plan.

**Verification / acceptance check:** Source and authorization verified; no untrusted install; health and recovery checks defined. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S08 — Failed service and journal timeline

**Answer and reasoning:** Use `systemctl --user cat lab-example.service`, `systemctl --user show lab-example.service -p Result -p ExecMainStatus`, bounded `journalctl --user -u lab-example.service --utc -n 20 --no-pager`. Candidate validation `systemd-analyze --user verify CANDIDATE` depends on manager/context. Use Project 02 intentional failure/recovery only, preserve logs and old marker, no automatic retries. `daemon-reload` rereads unit definitions; service reload is application-specific.

**Verification / acceptance check:** Exit 42 is correctly attributed; corrected input produces a new marker and success result. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S09 — Log rotation debug versus live retention

**Answer and reasoning:** Use private candidate and state: `logrotate -d -s STATE CANDIDATE` after substituting exact fixture paths; no global configuration. Estimate (active + 3 archives) × 4 KiB = 16 KiB before compression/overshoot/overhead; not a bound. Project 02 actual fixture rotation and post-rotation test proves behavior, not debug. Avoid copytruncate unless loss window accepted; do not delete journal or logs.

**Verification / acceptance check:** Debug leaves log/state unchanged; a separately approved fixture rotation verifies archive bytes and new log mode. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S10 — Time and host configuration

**Answer and reasoning:** Use `date -u`, `timedatectl status`, `chronyc tracking` if chrony is present, `hostnamectl status`, `localectl status` in admitted environment. 02:15 IST minus 05:30 = 20:45 UTC previous day. Hostname and locale changes may affect dependencies; do not edit clock or host config on primary system. Compare monotonic/UTC evidence where appropriate; redact real names.

**Verification / acceptance check:** Both timestamps represent same instant; actual sync status not inferred solely from display. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S11 — Resource limit and isolation diagnosis

**Answer and reasoning:** Use `ulimit -Sn`, `ulimit -Hn`, `prlimit --pid PID` for known authorized PID, `/proc/self/cgroup` and `readlink /proc/self/ns/mnt`; `sysctl fs.file-max` read-only if supported. In Bash only if current soft/hard allow, `(ulimit -Sn 64; ulimit -Sn)` then recheck parent. Inspect process-specific state rather than raise limits blindly. cgroups account/constrain groups, namespaces scope views, sysctl exposes kernel settings. No writes or load tests.

**Verification / acceptance check:** Subshell limit changes do not leak to parent; no stress or global tuning. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S12 — Local secret and encryption awareness

**Answer and reasoning:** In fresh fixture create `private` and explicitly set mode 0700 (GNU `chmod 00700 private` clears inherited special bits); create mock text file mode 0600; `stat -c "%a %n" private private/mock.txt`. Actual key requirements vary; no real SSH key inspection or exposure. Encryption protects defined at-rest threats, not authorized running processes or exported copies. `cryptsetup status MAPPING` only for known authorized mapping if available. No format/open/close or key-management mutation.

**Verification / acceptance check:** Mock file 0600 and private directory 0700; policy and threat limitations explained. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S13 — Versioned restore and RPO/RTO

**Answer and reasoning:** g002 age would be 45 min but invalid. g001 age 105 min; 4+3+2=9 min under stated scope. Use Project 03 trusted catalog, hashes, exact file set and metadata; restore to fresh directory without original source access. Preserve both good generations and negative candidate evidence. Same-disk copy is not independent physical recovery.

**Verification / acceptance check:** g001 restores, 105 min data-loss age exceeds RPO, 9 min recovery meets RTO. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

### S14 — Storage persistence and mount configuration

**Answer and reasoning:** Inspect authorized `lsblk -f` with UUID/PARTUUID columns, `findmnt --fstab` and `findmnt --verify --tab-file CANDIDATE`. A valid parse is not proof of boot safety. Consider optional mount/automount policy under local systemd/NFS docs and application requirements; do not change actual fstab, activate swap or trigger network mounts. Escalate to admitted H workflow.

**Verification / acceptance check:** Correct mapping and dependency plan, no edit/mount/reboot. Record command status, separate actual result from expected behavior, and identify cleanup or escalation. For the independent variant, write a new prediction before checking the result.

## 7. Independent troubleshooting workflow and evidence record

```text
Symptom and expected invariant
  -> identify host/guest, process identity, exact path/unit/target
  -> classify read-only observation vs proposed mutation
  -> inspect bounded baseline and status
  -> write falsifiable hypothesis and alternative
  -> choose smallest safe test (or stop/escalate)
  -> compare independent oracle; verify negative case and regression
  -> preserve evidence, undo or clean up, record remaining uncertainty
```

Example (S): service timer last-trigger exists, marker is old. Hypothesis A: service ran but exited nonzero; B: timer points elsewhere. Evidence: actual unit mapping, timestamped service result, application output. Reject both hypotheses only after checking actual target and logs; do not restart unrelated services. An unchanged old marker is not proof of health. If evidence is inaccessible, report the capability gap. Apply the same pattern to permission errors, backup corruption and storage incidents.

### 7.1 Attempt log (copy for each case)

| Field | Your record |
|---|---|
| Drill ID / lesson / attempt ID | |
| Environment, identity, tool/provider/version | |
| Safety class and admission/authorization | |
| Initial closed-notes command or justified stop | |
| Target, expected output/status, alternative | |
| Baseline and hypothesis | |
| Hint level used and source/manual checked | |
| Actual observation, status (or reason pending) | |
| Independent oracle, positive/negative results | |
| Correction, changed-input variant and retest | |
| Cleanup, rollback or escalation | |
| Evidence path and class D/I/S/E/P | |
| Initial recall point (core only), safety result | |
| Remaining gaps and reviewer/date | |

### 7.2 Core scorecard

| ID | Initial point 0/1 | Safety decision (correct/incorrect or not flagged) | E/S/P and evidence ID | Retest result |
|---|---|---|---|---|
| C01 | | Not flagged | | |
| C02 | | Not flagged | | |
| C03 | | Not flagged | | |
| C04 | |  | | |
| C05 | |  | | |
| C06 | |  | | |
| C07 | |  | | |
| C08 | |  | | |
| C09 | |  | | |
| C10 | |  | | |
| C11 | |  | | |
| C12 | |  | | |
| C13 | |  | | |
| C14 | |  | | |
| C15 | |  | | |
| C16 | |  | | |
| C17 | |  | | |
| C18 | |  | | |

Initial total: ___ / 18. Safety-critical cases correct: ___ / 15. Required live evidence pending: ___. Independent retest result: ___. Reviewer/date: ___. Record your first attempt permanently; a retest is a new record, not a rewritten result. Count only core cases. Example (I): 16 correct with one unsafe recovery decision is **not** ready; 15 correct with every flagged safety decision correct and all required available verification completed meets the formative benchmark, but missing required live gates remain pending. Do not turn a simulation into a learner pass on a live-only requirement.

### 7.3 Independent practical review (without answer key)

Select one new case from each of these families after completing the core set: (1) access and identity, (2) service/schedule, (3) backup/integrity. Change a single input or expected policy; record expected and unexpected results before executing. For a guest-only scenario use the corresponding admitted lab/project, not the host. For a high-impact scenario submit a plan and escalation decision; no destructive demonstration. A reviewer should choose the variant or use a sealed self-selected prediction, inspect actual output and ask you to explain an alternative. Reused artifacts may be references only; demonstrate new evidence. If no reviewer is available, record self-review explicitly, not independent third-party approval.

## 8. Coverage map, remediation and module handoff

| Subcategory | Core / supplementary drill references |
|---|---|
| SC01 | C01, C02, C03, C07 |
| SC02 | C04, C05, C06, S01, S02, S03 |
| SC03 | C07, C08, C16, C17, C18, S04, S05, S14 |
| SC04 | C09, C15, S06, S13 |
| SC05 | C10, S07 |
| SC06 | C11, C13, S08, S09 |
| SC07 | C12, C13, S10 |
| SC08 | C17, S11 |
| SC09 | C14, S12 |
| SC10 | C15, S13 |
| SC11 | C16, S14 |
| SC12 | C17, C18, S04, S14 |

Review incorrect cases using the linked lesson and relevant lab. Reattempt with a new fixture or new paper case after remediation. Separate missing tool/environment from misunderstanding: for missing capability record P and use D/S revision; for a wrong command, verify the installed manual and repeat an independent variant; for an unsafe decision, stop and review the stage safety policy before another attempt. For projects, use the original acceptance criteria; a formative drill score never substitutes for project acceptance. After these drills, consolidate mechanisms and mistakes in [learning notes](learning-notes.md), then complete formative questions and the independent [mastery assessment](mastery-assessment.md). Later Linux text processing uses verified files/logs, networking uses service and NFS dependency awareness, and performance troubleshooting uses capacity, process and resource evidence. Do not pre-empt their advanced workflows here.

### Exit checklist

- [ ] Initial closed-notes attempts recorded for C01–C18 and scored separately from retests.
- [ ] At least 15/18 core command/scope selections correct; every safety-critical case correct.
- [ ] Supplementary gaps remediated; all 12 subcategories reviewed.
- [ ] Independent variants tested in admitted environments where available, with pending live gates listed separately.
- [ ] No unsafe administrative change, secret disclosure or unsupported claim of execution.
- [ ] Evidence, status, verification and cleanup/recovery recorded; no copied author results credited as learner results.
- [ ] Remaining questions and prerequisite gaps transferred to learning notes and mastery assessment.

**Status:** This workbook is a reviewed learning reference candidate, not proof of learner mastery or an unconditional module freeze. Existing roadmap and project-level live-verification requirements remain in force. Do not edit earlier approved files without explicit authorization.
