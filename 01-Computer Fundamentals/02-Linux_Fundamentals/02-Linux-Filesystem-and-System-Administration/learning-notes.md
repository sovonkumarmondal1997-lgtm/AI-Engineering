# Linux Filesystem and System Administration — Learning Notes

**File:** `learning-notes.md` · **Scheduled file:** 68/70  
**Discipline:** `01-Computer Fundamentals/` · **Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld

## 1. How to use this revision reference

This is a consolidation document, not a replacement for the 50 technical lessons, eight labs, three projects, command reference, or assessment. Begin with [module navigation](README.md); revisit the exact lesson before performing an unfamiliar administrative operation. Use [command-cheat-sheet.md](command-cheat-sheet.md) for option-level lookup and [command-recall-and-troubleshooting-drills.md](command-recall-and-troubleshooting-drills.md) for closed-notes diagnosis. The [Projects guide](Projects/README.md) and [project acceptance criteria](Projects/project-acceptance-criteria.md) govern practical project evidence. The planned [mastery assessment](mastery-assessment.md) and [practice questions](practice-questions.md) are separate documents; a reference link does not mean their files are already generated.

**Revision loop:** read → draw mechanism from memory → predict command/status → check installed manual → execute only if admitted → compare independent evidence → correct your explanation → repeat on changed input. At every lesson, record source/version, prediction, actual result and evidence class, a misconception/correction, independent variation, application and unresolved question using Section 7. The notes below are reference knowledge, not your own observed evidence.

| Revision point | What to do | Exit check |
|---|---|---|
| Next study session | Recall terms and diagram without notes | Explain one mechanism and its boundary |
| After related lab | Compare predictions with actual observations | Explain mismatch and preserve negative evidence |
| Before related project | Rehearse scope, safety and acceptance invariants | Identify permitted actions and independent oracle |
| Before module exit | Reconstruct cross-topic relationships and redo a changed-input drill | Complete the prescribed mastery gates; unresolved live work stays pending |

**Evidence labels:** D = documented behavior, I = illustrative example or calculation, S = simulation/paper incident, E = actually observed in named environment, P = pending verification. Examples here are D/I/S, never learner E. Use real measurements only when recorded from your admitted environment. Do not publish actual credentials, full logs, real account identifiers, device UUIDs or private hostnames.

### Safety boundary (applies throughout)

| Class | Scope | Gate |
|---|---|---|
| R | Bounded read-only observation | Authorized target; redact sensitive metadata |
| F | Fixture-only modification | Private, Linux-native, non-root synthetic fixture; no host shares, links outside boundary or unrelated data |
| V | Guest account, package, service and schedule changes | Explicitly authorized disposable VM, recovery console, snapshot and independent backup as appropriate, reviewed one change at a time |
| H | High-impact storage, boot, kernel or security operations | Separately admitted supervised environment; exact resource identity and recovery plan; generally awareness/paper only here |

Read the Stage 1 safe-command policy and module README. Before account changes preview lesson 10; before storage or patch changes preview lesson 38; patch only after service and recovery gates. All examples use GNU/Linux conventions unless stated. Commands are independent references, not a script; uppercase TEST_USER, TEST_GROUP, TEST.service, CANDIDATE, STATE are non-runnable placeholders requiring review. Paths like `data/`, `restore/`, `logs/`, `source/` and `backup/` refer only to prepared synthetic fixtures. Redirection creates or overwrites a file: use a new checked path. Check exit status immediately; never rerun with sudo just because a command fails. Stop for ambiguous targets, missing backups/console, unexpected prompt, unsupported filesystem, unauthorized data, resource shortage or unexpected behavior. Do not disable MAC, force unmount, run filesystem repair on live storage, perform recursive permission changes, remove last-good copies or use deletion-based synchronization.

Primary track: supported Ubuntu LTS disposable VM. Fedora/RHEL-compatible guest is optional for RPM/SELinux. Native Linux, WSL 2 Linux-home and restricted containers support only permitted ordinary fixture/observation tasks; Windows mounts can differ and a container may lack a manager or kernel visibility. No privileged containers, physical disk passthrough, host shares, GPU or paid infrastructure are required. Missing capabilities remain P, not waived. Record exact release, kernel, filesystem, Bash, utility versions and manager/ACL availability before testing; use `man` for installed versions and the Stage 1 official reference register. The module's original tree and topic ownership are unchanged.

## 2. Integrated mental model

```text
Program / process (identity, credentials, limits, namespace)
   | system calls: open/read/write/exec
   v
Path lookup in current mount namespace
   | directory entries -> inode -> file data / device interface
   | traversal + DAC / ACL + applicable MAC and mount rules
   v
Filesystem / page cache / durability protocol
   | local block stack (partition, RAID, LVM, encryption as applicable)
   | or remote filesystem client -> server
   v
Storage and independent backup failure domains

systemd / scheduler -> bounded workload -> result / health marker
                                  | -> journal + file logs -> retention
                                  | -> artifacts -> manifest -> backup -> restore
```

The access line is a conceptual set of constraints, not a literal universal kernel check order. A filesystem is a namespace and metadata/data organization; a disk is a backing resource. A command's exit status reports its own result, not the health of the whole system. Workloads, configuration, logs, state and recoverable artifacts have different lifecycles. Explain each layer before diagnosing it.

## 3. Essential notes by original technical subcategory

Each entry links the exact lesson filename. Mechanism and contrasts are the prewritten revision notes; command examples are short cues for the cheat sheet, with R/F/V/H classifications. The recall/application question is an independent practice prompt, not a completed assessment. For each linked lesson create your own record from Section 7; record the actual source/version only after checking it.

### SC01 — Filesystem architecture and search

**Unifying relationship:** Paths are a namespace, not a disk map. Search is an observation of a current tree or index.

**Revision checkpoint:** Lab 01: filesystem map and inode inspection.

#### Lesson 01 — [linux filesystem hierarchy bin etc var home opt tmp usr](SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md)

- **Mechanism and distinctions:** One root namespace contains local and mounted filesystems. FHS separates installed programs (/usr), configuration (/etc), changing data (/var), user homes (/home), runtime state (/run) and temporary data (/tmp); /root is a home, not the root of the tree. Merged /usr can make /bin a link.
- **Command cue and interpretation:** `ls -ld / /bin /usr /etc /var /home /run`; `readlink /bin`; `findmnt --target /` (R).
- **Misconception / engineering decision:** Directory names do not establish mount or persistence boundaries. A missing optional directory is not automatically an error.
- **Independent recall and application:** Place a model, config and service log in suitable controlled paths; explain why /tmp is not durable storage.

#### Lesson 02 — [proc sys dev and virtual filesystems](SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md)

- **Mechanism and distinctions:** procfs exposes dynamic process/kernel state; sysfs represents kernel objects and attributes; /dev contains device nodes and links. A node is an I/O interface, not a regular stored file. Views can be namespace-specific.
- **Command cue and interpretation:** `findmnt -t proc,sysfs,devtmpfs`; `cat /proc/uptime`; `ls -l /dev/null` (R).
- **Misconception / engineering decision:** File size of a pseudo-file need not predict read length. Never write arbitrary attributes or read unknown device nodes.
- **Independent recall and application:** Draw process → kernel → procfs and device → driver → device node; distinguish container observations from host inventory.

#### Lesson 03 — [file types inodes links and directory entries](SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md)

- **Mechanism and distinctions:** A directory entry maps a name to an inode; inode metadata includes owner, mode, times, link count and data references. Hard links share device/inode identity; symlinks store a path and can dangle. Regular files, directories, devices, FIFO and sockets differ.
- **Command cue and interpretation:** `stat -c '%d %i %h %F' data/a.txt`; `ls -li data`; `readlink data/sym.txt` (R).
- **Misconception / engineering decision:** Inode number alone is not globally unique. ctime is metadata change time; unlink removes a name, not necessarily open data immediately.
- **Independent recall and application:** Predict link count after adding a hard link; explain why deleting a name may not free a checkpoint's storage.

#### Lesson 11 — [find by name type size time owner and permissions](SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md)

- **Mechanism and distinctions:** find evaluates predicates over current directory entries; quote patterns and group OR branches. `-perm MODE` exact, `-perm -MODE` all specified bits, GNU `-perm /MODE` any specified bit (special zero case). `-mtime` counts completed 24-hour intervals.
- **Command cue and interpretation:** `find data -type f -name '*.txt' -print`; `find data -type f -size +0c -print` (R); check status and expected names.
- **Misconception / engineering decision:** No match can be exit 0; traversal errors are different. Do not use destructive actions. Default physical traversal does not follow symlinks.
- **Independent recall and application:** Find only synthetic model files by type/name and explain which path boundaries were searched.

#### Lesson 12 — [locate updatedb and search index awareness](SC01-Filesystem-Architecture-and-File-Search/12-locate-updatedb-and-search-index-awareness.md)

- **Mechanism and distinctions:** locate queries a periodically generated index; updatedb refreshes it. Index freshness, exclusions and visibility policy depend on implementation; plocate and other variants differ.
- **Command cue and interpretation:** `command -v locate`; `man locate`; `find data -name 'a.txt' -print` (R). Query a known harmless basename only if authorized.
- **Misconception / engineering decision:** Fast lookup is not current truth; never rebuild the global database for this exercise.
- **Independent recall and application:** Explain a stale positive and stale negative; use a current scoped search to verify a candidate.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC02 — Identity, permissions and privilege

**Unifying relationship:** Credentials → path traversal → DAC/ACL → additional policy; actual access test is the oracle.

**Revision checkpoint:** Lab 02 and Project 01: allow/deny matrix.

#### Lesson 04 — [users groups uids gids and id groups getent](SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md)

- **Mechanism and distinctions:** Files carry numeric UID/GID; processes have credentials including effective IDs and supplementary groups. NSS maps names using configured sources. Authentication proves identity; authorization permits operations.
- **Command cue and interpretation:** `id`; `id TEST_USER`; `getent passwd TEST_USER`; `getent group TEST_GROUP` (R, placeholders).
- **Misconception / engineering decision:** Account database membership can differ from credentials of a running process. Do not publish account inventories or shadow contents.
- **Independent recall and application:** Explain why a new login may be needed after group changes in a shared ML workspace.

#### Lesson 05 — [passwd useradd usermod userdel and group management](SC02-Users-Groups-Permissions-and-Privilege-Management/05-passwd-useradd-usermod-userdel-and-group-management.md)

- **Mechanism and distinctions:** Account creation, group assignment, password state, home and shell are separate lifecycle controls. `usermod -aG GROUP USER` appends groups; `-G` alone can replace the list. Password locking does not revoke every access channel.
- **Command cue and interpretation:** `getent passwd TEST_USER`; `id TEST_USER` before and after authorized guest changes; `man useradd`, `man usermod`, `man passwd` (R). useradd/usermod/userdel/groupadd/groupdel/passwd changes are V.
- **Misconception / engineering decision:** Never modify primary/critical accounts; preserve data, verify fresh session and existing processes, and plan revocation. 
- **Independent recall and application:** Design account creation and removal for a synthetic service account, including collision checks and rollback.

#### Lesson 06 — [ownership chown chgrp and permissions chmod](SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md)

- **Mechanism and distinctions:** File r/w/x means reading/modifying/executing contents; directory r lists names, w changes entries (with search), x traverses. Unlink is governed chiefly by parent permissions and other restrictions. Ownership and DAC interact with ACL and MAC.
- **Command cue and interpretation:** `stat -c '%a %u %g' data/a.txt` (R); `chmod u=rw,g=r,o= data/a.txt` (F, own regular file). `chown` normally needs privilege; `chgrp` depends on membership.
- **Misconception / engineering decision:** Avoid blanket recursive changes and 777. A readable file behind a non-searchable ancestor can be inaccessible.
- **Independent recall and application:** Predict why reviewer cannot open a file and test actual access in Project 01, not as root.

#### Lesson 07 — [symbolic and octal permissions and umask](SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md)

- **Mechanism and distinctions:** Octal digits are bitsets r=4, w=2, x=1. Ordinary creation bits equal requested bits AND complement of umask when no default ACL applies. Directory inheritance can add setgid; default ACL changes creation calculation.
- **Command cue and interpretation:** `umask`; `stat -c '%a' data/a.txt` (R); `(umask 027; ...)` is a subshell pattern, not a runnable example (F).
- **Misconception / engineering decision:** umask is not subtraction and does not change existing files. Inspect actual mode, ACL and parent special bits.
- **Independent recall and application:** Calculate 0666 & ~0027 and 0777 & ~0027; explain why a new directory may be 2750.

#### Lesson 08 — [setuid setgid sticky bit and security implications](SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md)

- **Mechanism and distinctions:** Special digit: setuid 4, setgid 2, sticky 1. Setuid/setgid executables can change effective identity under permitted conditions; setgid directories inherit group, sticky directories restrict unlink/rename. Neither grants universal access.
- **Command cue and interpretation:** `stat -c '%a %A' data`; `find data -type f -perm /6000 -print` (GNU find, R).
- **Misconception / engineering decision:** Sticky bit does not prevent reading; setgid directory does not automatically grant group write. Never create privileged executable demonstrations.
- **Independent recall and application:** Design a collaborative dataset directory; compare group inheritance and write policy.

#### Lesson 09 — [access control lists getfacl and setfacl](SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md)

- **Mechanism and distinctions:** Access ACL controls an object; default ACL on directories supplies initial child ACL. Mask limits named users and group-class entries, not owner or other. Mode group bits reflect mask for extended ACLs.
- **Command cue and interpretation:** `getfacl data/a.txt` (R); `setfacl` changes only admitted synthetic files (F/V). Verify using actual distinct test identities.
- **Misconception / engineering decision:** Named rw with mask r is effective r; raising mask can expand other entries. Inheritance is not continuous enforcement.
- **Independent recall and application:** Draw ACL access decision and predict allow/deny matrix; verify in Project 01.

#### Lesson 10 — [sudo su least privilege and safe visudo concepts](SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md)

- **Mechanism and distinctions:** sudo authorizes command execution as another identity; su switches user context. sudoers is policy, visudo provides locking/syntax checks. Least privilege includes trusted executable, arguments and writable dependencies.
- **Command cue and interpretation:** `sudo -l` (R, may authenticate/log); `visudo -c -f CANDIDATE` only an authorized candidate (R, placeholder).
- **Misconception / engineering decision:** Valid syntax does not imply secure policy. Never grant broad shell or writable-script privilege; keep recovery console.
- **Independent recall and application:** Explain why allowing an unrestricted editor as root can violate intended narrow access.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC03 — Storage inventory and reliability

**Unifying relationship:** Map storage layers before deciding whether capacity, mount or integrity is the problem.

**Revision checkpoint:** Lab 03: capacity and mount map.

#### Lesson 13 — [df du filesystem capacity and inode usage](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md)

- **Mechanism and distinctions:** df measures filesystem-level block availability; du estimates traversed file allocation. Apparent bytes differ for sparse files; hard links and CoW complicate usage. Inode exhaustion can occur despite free blocks.
- **Command cue and interpretation:** `df -h .`; `df -i .`; `du -sh data`; `du --apparent-size -s data` (GNU, R).
- **Misconception / engineering decision:** Reserved blocks, metadata, mount boundaries and open-unlinked data explain discrepancies. Never fill storage for demonstration.
- **Independent recall and application:** Distinguish 90% inode usage from 90% block usage before planning a dataset transfer.

#### Lesson 14 — [lsblk blkid findmnt and storage device inventory](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md)

- **Mechanism and distinctions:** Device topology, partition identity, filesystem identity and mount namespace are separate. lsblk shows devices; blkid identifies metadata (unprivileged results can be cached); findmnt maps current mount tree.
- **Command cue and interpretation:** `lsblk -f`; `findmnt --target .`; `blkid` only within authorized inventory scope (R).
- **Misconception / engineering decision:** Device names can change; UUID duplication is possible after cloning. A block device need not contain a mounted filesystem.
- **Independent recall and application:** Trace an artifact path to filesystem, LV/partition and backing device; explain visibility in a VM/container.

#### Lesson 15 — [mount umount fstab and safe read only mounts](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/15-mount-umount-fstab-and-safe-read-only-mounts.md)

- **Mechanism and distinctions:** Mount attaches a filesystem at a path, hiding prior entries until unmount. fstab stores source, target, type, options, dump, pass. VFS and filesystem read-only flags may differ.
- **Command cue and interpretation:** `findmnt --target .`; `findmnt --verify --tab-file CANDIDATE` (R, reviewed local candidate).
- **Misconception / engineering decision:** ext4 can replay its journal even with ro; true no-write acquisition requires appropriate filesystem/device procedure. Busy unmount is not a reason to force it.
- **Independent recall and application:** Review a proposed UUID mount on paper; show why validation and recovery access precede activation.

#### Lesson 16 — [partitions filesystems lvm and raid awareness](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md)

- **Mechanism and distinctions:** GPT partitions describe ranges; filesystem describes data organization. LVM PV→VG→LV pools extents; RAID combines devices for performance/redundancy. RAID0 no redundancy, RAID1 mirrors, RAID5/6 parity.
- **Command cue and interpretation:** `lsblk -f`; `pvs`, `vgs`, `lvs` (R, availability/permission dependent).
- **Misconception / engineering decision:** RAID and LVM snapshots are not independent backups; usable capacity and tolerable failures depend on layout.
- **Independent recall and application:** Compare one mirrored pair with a striped pair for dataset storage and separate backup needs.

#### Lesson 17 — [filesystem checks fsck and offline recovery awareness](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/17-filesystem-checks-fsck-and-offline-recovery-awareness.md)

- **Mechanism and distinctions:** fsck dispatches filesystem-specific checkers; e2fsck is ext-family, XFS/Btrfs differ. Repair changes metadata; checks on active filesystems can mislead.
- **Command cue and interpretation:** `findmnt --target .`; `man fsck`; `man e2fsck` (R). Generic fsck status is bit-coded (0 clean, 1 corrected, 4 uncorrected, etc.).
- **Misconception / engineering decision:** Do not run repair or generic checker on active/unknown devices. Check consistency is not application correctness.
- **Independent recall and application:** Write an offline recovery decision with backup, exact target, filesystem-specific checker and escalation; H plan only.

#### Lesson 18 — [sync buffered writes and data durability](SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md)

- **Mechanism and distinctions:** Writes can reach page cache before storage. sync requests writeback; fsync flushes file data and needed metadata; fdatasync focuses data-required metadata. Durable creation/rename can also need directory fsync.
- **Command cue and interpretation:** `man sync`; `man 2 fsync` (R); understand `sync` changes writeback state, not an observation.
- **Misconception / engineering decision:** A successful write or sync is not an application transaction guarantee; device caches and errors matter.
- **Independent recall and application:** Explain durable model checkpoint promotion versus simply writing a file and exiting.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC04 — Archives and integrity

**Unifying relationship:** Archive structure, compression, byte integrity and metadata are separate contracts.

**Revision checkpoint:** Lab 04 and Project 03: verified restore.

#### Lesson 19 — [tar archive creation listing and safe extraction](SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md)

- **Mechanism and distinctions:** Tar packages entries and metadata into an archive; compression is separate. Trusted archive member paths, types and size must be checked before extracting into a fresh directory.
- **Command cue and interpretation:** `tar -tf bundle.tar` (R); `tar -cf bundle.tar data` (F, new archive).
- **Misconception / engineering decision:** Listing is not complete malicious-archive validation; links/traversal/devices/oversize can be dangerous. No extraction over originals.
- **Independent recall and application:** Design a small synthetic artifact archive and a separate verified restore target.

#### Lesson 20 — [gzip gunzip zcat bzip2 xz and zstd](SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md)

- **Mechanism and distinctions:** gzip, bzip2, xz and zstd use distinct formats; speed, CPU/memory, ratio and compatibility trade off. Stream options preserve source if directed into new output.
- **Command cue and interpretation:** `gzip -c data/a.txt > a.txt.gz` (F, new path); `gzip -t a.txt.gz` (R); inspect corresponding `-t` options for installed tools.
- **Misconception / engineering decision:** Default compressor invocations may replace originals. Compression is not encryption; a stream test is not semantic verification.
- **Independent recall and application:** Compare ratio and time for synthetic CSV and already compressed model data.

#### Lesson 21 — [zip unzip and archive integrity](SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md)

- **Mechanism and distinctions:** ZIP combines member storage/compression and a central directory; CRC checks detect many accidental errors but are not authentication.
- **Command cue and interpretation:** `unzip -l bundle.zip`; `unzip -t bundle.zip` (R); `zip` creation and `unzip -d` fresh restore (F).
- **Misconception / engineering decision:** Avoid untrusted extraction; inspect members and expected types, names, count, size. Never assume ZIP restores full Linux metadata.
- **Independent recall and application:** Explain when ZIP interchange is convenient and when tar is preferable for Linux metadata.

#### Lesson 22 — [sha256sum sha512sum and checksum verification](SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md)

- **Mechanism and distinctions:** SHA-256/512 identify byte sequences probabilistically; a matching trusted digest supports integrity, not identity of publisher. Trusted signed manifests add provenance; no guarantee of harmless contents.
- **Command cue and interpretation:** `sha256sum data/a.txt` (R); `sha256sum -c manifest.sha256` (R, trusted manifest and correct cwd); `sha512sum` analogous.
- **Misconception / engineering decision:** An attacker can change file and untrusted manifest together. Hash does not encode mode, owner or missing/unexpected files.
- **Independent recall and application:** Reject a changed checkpoint even if byte length is unchanged; verify manifest and exact inventory.

#### Lesson 23 — [cmp diff and file integrity comparison](SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md)

- **Mechanism and distinctions:** cmp compares bytes, diff compares lines; GNU 0 equal, 1 different, 2 trouble. Text comparison reveals semantic editing context, binary comparison supports exact restoration.
- **Command cue and interpretation:** `cmp data/a.txt restore/a.txt`; `diff -u data/a.txt restore/a.txt` (R, existing synthetic targets).
- **Misconception / engineering decision:** Difference is not command failure; read errors are not difference. Equality of bytes says nothing about permissions.
- **Independent recall and application:** Use status and independent stat to verify a restored model/config pair.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC05 — Software trust and patching

**Unifying relationship:** Trust and selection precede transaction; installed state and running state differ.

**Revision checkpoint:** Lab 05: repository and transaction inspection.

#### Lesson 24 — [apt apt cache dpkg and debian package management](SC05-Package-Management-and-OS-Patching/24-apt-apt-cache-dpkg-and-debian-package-management.md)

- **Mechanism and distinctions:** dpkg manages local Debian packages/database; APT selects dependencies and repositories. Metadata refresh differs from install/upgrade. apt-cache queries local indexes; apt-get simulation is a plan.
- **Command cue and interpretation:** `dpkg-query -W bash`; `apt-cache policy bash`; `apt-get -s install bash` (R, simulation only, authorized environment).
- **Misconception / engineering decision:** Candidate is not installed version; stale indexes or pins matter. Real package transactions V; no blanket install.
- **Independent recall and application:** Compare package inventory and candidate to assess reproducibility of a training environment.

#### Lesson 25 — [dnf rpm and other distribution package managers](SC05-Package-Management-and-OS-Patching/25-dnf-rpm-and-other-distribution-package-managers.md)

- **Mechanism and distinctions:** RPM database tracks installed packages; DNF resolves transactions and repo metadata. Query and verification differ from mutation; distro and DNF generation affect options.
- **Command cue and interpretation:** `rpm -q bash`; `rpm -V bash` (R, where authorized); `dnf info bash` can refresh cache/network, use admitted guest and version-specific options.
- **Misconception / engineering decision:** Do not assume apt syntax applies. rpm verification differences need interpretation, not automatic reinstall.
- **Independent recall and application:** Translate Debian inventory/transaction concepts to RPM without claiming identical behavior.

#### Lesson 26 — [package repositories signatures updates and pinning](SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md)

- **Mechanism and distinctions:** APT verifies repository Release metadata and hash chain; RPM-family signature/repo policies differ. Pins affect selection, not access control. Scoped keys and supported releases reduce trust surface.
- **Command cue and interpretation:** `apt-cache policy bash`; inspect authorized `/etc/apt/sources.list.d/` and preferences (R, redact).
- **Misconception / engineering decision:** Never disable signature checks or import arbitrary keys. Signed software may still be vulnerable.
- **Independent recall and application:** Explain how a candidate version was selected and why trusted origin alone does not ensure reliability.

#### Lesson 40 — [os patching service restart and rollback planning](SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md)

- **Mechanism and distinctions:** Patching affects disk packages, configs, running processes and possibly boot kernel. Plan inventory, backup, maintenance window, reviewed transaction, service verification and rollback.
- **Command cue and interpretation:** `uname -r`; `dpkg-query -W bash`; `apt-get -s upgrade` (R, simulation in admitted environment).
- **Misconception / engineering decision:** New kernel on disk is not running kernel; rollback is not guaranteed by downgrade. Actual patch V only after service/backup gates.
- **Independent recall and application:** Write a change plan for an inference host, including functional health and rollback decision.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC06 — Systemd and logging

**Unifying relationship:** Configuration → activation → process result → functional health → evidence.

**Revision checkpoint:** Lab 06 and Project 02: service and log timeline.

#### Lesson 27 — [systemd service units and systemctl status start stop](SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md)

- **Mechanism and distinctions:** systemd units model services/dependencies. Runtime state and functional health differ. A successful oneshot can be inactive after exit if RemainAfterExit=no.
- **Command cue and interpretation:** `systemctl --user status TEST.service`; `systemctl --user show TEST.service -p ActiveState -p Result -p ExecMainStatus` (R, admitted user manager).
- **Misconception / engineering decision:** No manager or permission is not evidence of service failure. Start/stop V on test unit only.
- **Independent recall and application:** Use fresh marker and status together to prove bounded workload executed.

#### Lesson 28 — [systemctl enable disable restart and daemon reload](SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md)

- **Mechanism and distinctions:** Enablement links and runtime state are independent; static units may activate via dependencies. restart stops/starts; reload is service-specific; daemon-reload rereads unit definitions.
- **Command cue and interpretation:** `systemctl --user is-active TEST.service`; `systemctl --user is-enabled TEST.service` (R).
- **Misconception / engineering decision:** Enable does not start unless requested; disable does not stop unless requested. daemon-reload is not a process restart.
- **Independent recall and application:** Choose which action is needed after a candidate unit file changes and verify both state axes.

#### Lesson 29 — [journalctl filtering boot unit time and priority](SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md)

- **Mechanism and distinctions:** Journal is structured records keyed by boot, unit, time and priority. Persistence, collection and authorization affect visibility. UTC timestamps aid comparison.
- **Command cue and interpretation:** `journalctl --user-unit TEST.service -b -n 20 --no-pager` (R, admitted guest). `-u` for system unit, `--since`, `-p` filter.
- **Misconception / engineering decision:** No matching logs is not proof no event occurred; bound output and redact. 
- **Independent recall and application:** Build a service failure timeline from exit status and matching invocation/log evidence.

#### Lesson 30 — [var log logs logrotate and retention](SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md)

- **Mechanism and distinctions:** File-based logs and journal are different stores. logrotate selects by size/time at invocation, rotates/compresses/retains; writer may need reopening. copytruncate can lose bytes.
- **Command cue and interpretation:** `logrotate -d -s STATE CANDIDATE` (R, private paths, debug); `du -sh logs` (R).
- **Misconception / engineering decision:** Debug changes neither log nor state; threshold is not hard cap; never alter global retention for exercise.
- **Independent recall and application:** Explain how a stopped oneshot can safely write after rotation; verify archive and new log separately.

#### Lesson 47 — [custom systemd service unit configuration](SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md)

- **Mechanism and distinctions:** Unit sections [Unit], [Service], optional [Install] describe dependency, execution and enablement. ExecStart is not automatically a shell. User manager runs service under account context.
- **Command cue and interpretation:** `systemd-analyze --user verify CANDIDATE.service` (R, operational user manager/version dependent).
- **Misconception / engineering decision:** Syntax validation does not prove execution. Use absolute or documented specifier paths, bounded runtime and explicit failure behavior.
- **Independent recall and application:** Review a candidate oneshot unit and predict status after success and failure.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC07 — Schedules, time and host configuration

**Unifying relationship:** Schedule intent is not execution; execution is not functional success.

**Revision checkpoint:** Lab 07: bounded schedule.

#### Lesson 31 — [cron crontab and scheduling syntax](SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md)

- **Mechanism and distinctions:** Cron user lines have minute/hour/day-of-month/month/day-of-week then command. System crontabs may include user field. Common cron implementations OR restricted day fields; environment and DST matter.
- **Command cue and interpretation:** `crontab -l` (R, own account); `15 2 * * *` means daily 02:15 in scheduler timezone.
- **Misconception / engineering decision:** Interactive shell success does not prove scheduler success. Avoid installing recurring jobs outside admitted guest.
- **Independent recall and application:** Diagnose a missing dataset job using identity, absolute paths, environment and output.

#### Lesson 32 — [systemd timers at and time based job management](SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md)

- **Mechanism and distinctions:** Timer activates a service through monotonic or calendar triggers. Persistent=true applies to calendar catch-up with limits; accuracy and active units affect activation. at queues one-time jobs.
- **Command cue and interpretation:** `systemctl --user list-timers --all`; `systemd-analyze calendar 'daily'`; `atq` (R, appropriate environment).
- **Misconception / engineering decision:** Timer elapsed is not successful service execution; avoid recurring/runaway jobs and verify cleanup.
- **Independent recall and application:** Plan one bounded activation and independently confirm marker/token and invocation.

#### Lesson 33 — [system time timedatectl and chrony awareness](SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md)

- **Mechanism and distinctions:** Clock, RTC, timezone and synchronization differ. NTP/chrony estimate and adjust offset; UTC aids event comparison. Monotonic clocks measure elapsed durations without wall-clock adjustments.
- **Command cue and interpretation:** `date -u`; `timedatectl status`; `chronyc tracking`; `chronyc sources` (R, installed/authorized).
- **Misconception / engineering decision:** A timezone difference is not clock drift; synchronization status is not exact accuracy.
- **Independent recall and application:** Correlate training failure and log timestamps; calculate IST from UTC without changing host time.

#### Lesson 34 — [hostnamectl localectl and host configuration](SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md)

- **Mechanism and distinctions:** Hostname is local system identity, not necessarily DNS record. locale and keyboard settings differ; LC_ALL overrides category settings, LANG provides default.
- **Command cue and interpretation:** `hostnamectl status`; `localectl status`; `locale` (R, redact identifiers). `LC_ALL=C` per-command affects locale without host mutation.
- **Misconception / engineering decision:** Do not change host identity for learning; locale affects parsing/sorting, not file bytes themselves.
- **Independent recall and application:** Explain why sorted dataset filenames may differ across environments and record locale.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC08 — Limits and isolation

**Unifying relationship:** Per-process limits, group budgets, resource views and kernel tunables are distinct.

**Revision checkpoint:** Project 02 and resource observation: scope reasoning.

#### Lesson 35 — [ulimit prlimit and resource limits](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md)

- **Mechanism and distinctions:** Resource limits apply to processes; soft is enforced, hard limits raising soft; inheritance across fork/exec. RLIMIT_NOFILE is a descriptor ceiling, not current usage.
- **Command cue and interpretation:** `ulimit -Sn`; `ulimit -Hn`; `prlimit --pid $$ --nofile` (R).
- **Misconception / engineering decision:** Units differ by resource/tool; lower only in admitted subshell; do not change parent/global state.
- **Independent recall and application:** Explain why opening many files may fail despite memory free; compare with cgroup limit.

#### Lesson 36 — [cgroups namespaces and container resource awareness](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/36-cgroups-namespaces-and-container-resource-awareness.md)

- **Mechanism and distinctions:** Cgroups group processes for resource accounting/control; v2 has unified hierarchy. Namespaces isolate resource views. Containers also need capabilities, seccomp, MAC and filesystem boundaries.
- **Command cue and interpretation:** `cat /proc/self/cgroup`; `readlink /proc/self/ns/mnt`; `findmnt -t cgroup,cgroup2` (R).
- **Misconception / engineering decision:** Namespace does not set a memory limit; cgroup does not provide full isolation. No privileged container required.
- **Independent recall and application:** Distinguish memory budget and filesystem visibility for a model worker.

#### Lesson 48 — [kernel parameters and sysctl awareness](SC08-Resource-Limits-Kernel-Parameters-and-Isolation/48-kernel-parameters-and-sysctl-awareness.md)

- **Mechanism and distinctions:** sysctl reads/writes kernel parameters exposed through /proc/sys. Runtime versus persistent configuration and namespace/global scope matter; sysctl.d loading order is distribution dependent.
- **Command cue and interpretation:** `sysctl kernel.ostype`; `man sysctl`; `man sysctl.d` (R).
- **Misconception / engineering decision:** Do not use -w or apply config globally for practice. Tunables vary by release and can affect unrelated workloads.
- **Independent recall and application:** Document desired parameter, actual value, scope, why and rollback; H plan only.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC09 — Security, secrets and MAC

**Unifying relationship:** Access, confidentiality, isolation and policy defense complement one another.

**Revision checkpoint:** Project 01: private boundary; Project 02: service denial diagnosis.

#### Lesson 37 — [ssh key file permissions and local secrets hygiene](SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md)

- **Mechanism and distinctions:** Private SSH keys are credentials; public keys are shareable per policy. Typical private directory 0700, key 0600; server StrictModes depends on paths/ownership. Environment/history/logs can leak secrets.
- **Command cue and interpretation:** `stat -c '%a %U' private/mock-credential.txt` (R, synthetic); `chmod 0600 private/mock-credential.txt` (F, own mock file).
- **Misconception / engineering decision:** Permissions alone do not revoke copied keys; do not print or use actual secrets.
- **Independent recall and application:** Design a private config boundary and explain rotation/revocation after suspected exposure.

#### Lesson 41 — [filesystem encryption and secret storage awareness](SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md)

- **Mechanism and distinctions:** Encryption at rest protects offline data under stated threat model; unlocked filesystem remains accessible to authorized processes. Key/header recovery and backup encryption are essential.
- **Command cue and interpretation:** `lsblk -f`; `man cryptsetup` (R, no real header dump).
- **Misconception / engineering decision:** Encryption is not DAC, backup or secure deletion. Never initialize or open unknown devices.
- **Independent recall and application:** Describe how encrypted backups change recovery key management without implementing encryption here.

#### Lesson 42 — [selinux apparmor and mandatory access control awareness](SC09-System-Security-Secrets-and-Mandatory-Access-Control/42-selinux-apparmor-and-mandatory-access-control-awareness.md)

- **Mechanism and distinctions:** DAC is discretionary identity/mode/ACL policy; MAC adds administrator policy. SELinux commonly uses labels/types; AppArmor profiles typically use paths plus other controls.
- **Command cue and interpretation:** `getenforce`; `sestatus`; `aa-status` (R, where present/authorized).
- **Misconception / engineering decision:** Do not disable enforcement to fix errors. Distribution/kernel/policy determines visibility and behavior.
- **Independent recall and application:** Explain why a file accessible interactively can be denied to a confined service.

#### Lesson 49 — [selinux and apparmor denial diagnosis](SC09-System-Security-Secrets-and-Mandatory-Access-Control/49-selinux-and-apparmor-denial-diagnosis.md)

- **Mechanism and distinctions:** Investigate DAC/path/mount/sandbox before attributing error to MAC. SELinux AVC contains contexts/class/permissions; AppArmor denial includes profile, operation, path and masks.
- **Command cue and interpretation:** `ls -Z` on authorized path; bounded `journalctl` for relevant unit/time; inspect scoped audit record through authorized workflow (R).
- **Misconception / engineering decision:** A denial does not justify broad policy allowance. Fix incorrect labeling/config only by reviewed policy and retest.
- **Independent recall and application:** Map one denial event to service identity and exact resource; escalate without disabling policy.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC10 — Backup and restore

**Unifying relationship:** Protect recovery point, verify stored copy, restore independently, compare with contract.

**Revision checkpoint:** Lab 08 and Project 03: verified restoration.

#### Lesson 38 — [backup copy rotation restore and verification](SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md)

- **Mechanism and distinctions:** Backup is recoverable versioned data plus metadata, trusted catalog and restore process. Mirror, snapshot, RAID and archive differ. RPO is tolerated recovery-point loss interval; RTO is recovery-duration target.
- **Command cue and interpretation:** `sha256sum -c manifest.sha256`; `cmp` and `stat` on independent restore (R). Copy/rotation F only within synthetic fixtures.
- **Misconception / engineering decision:** One disk is one failure domain; copy existence is not proof of recovery; never lose last good generation.
- **Independent recall and application:** Choose latest verified generation and measure restore interval; distinguish logical drill from physical DR.

#### Lesson 39 — [rsync local backups dry run and exclude](SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md)

- **Mechanism and distinctions:** rsync archive mode includes common recursive/link/time/mode/owner/group/device flags subject to permissions, not all ACL/xattr/hardlink preservation. Source slash selects contents; dry run previews intended changes.
- **Command cue and interpretation:** `rsync -ani --exclude='/tmp/' source/ backup/` (R, existing synthetic roots); actual `-ai` F after review.
- **Misconception / engineering decision:** Dry run doesn't transfer or verify content; exclude semantics matter. Never use deletion-based synchronization here.
- **Independent recall and application:** Explain missing required file, inspect filter and restore from backup only; compare inventory and hashes.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC11 — Boot and recovery

**Unifying relationship:** Boot prerequisites and maintenance dependencies determine safe recovery options.

**Revision checkpoint:** Recovery plan and supervised simulation.

#### Lesson 43 — [system boot shutdown reboot and safe maintenance](SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md)

- **Mechanism and distinctions:** Boot: firmware→bootloader→kernel/initramfs→root mount→init→services. Graceful shutdown coordinates services/writeback/unmount; app transactions still need own guarantees.
- **Command cue and interpretation:** `uname -r`; `systemctl get-default`; `journalctl --list-boots` (R).
- **Misconception / engineering decision:** Do not reboot host; maintenance requires window, console, backup, affected services and functional checks.
- **Independent recall and application:** Draft maintenance plan and independent post-reboot health verification, no actual reboot required here.

#### Lesson 50 — [systemd targets rescue mode and boot recovery](SC11-System-Boot-Maintenance-and-Recovery/50-systemd-targets-rescue-mode-and-boot-recovery.md)

- **Mechanism and distinctions:** Targets group/order units. Rescue usually provides maintenance environment; emergency is more minimal, root may be read-only. Isolation can stop unrelated units.
- **Command cue and interpretation:** `systemctl get-default`; `journalctl -b -n 20 --no-pager`; `findmnt --target /` (R in admitted guest).
- **Misconception / engineering decision:** No blind isolate or fstab changes; use console, last-known-good config, validation, escalation.
- **Independent recall and application:** Explain how to recover after candidate mount configuration prevents normal boot; H simulation.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

### SC12 — Practical storage and NFS

**Unifying relationship:** Capacity, persistence and remote availability depend on different layers.

**Revision checkpoint:** Scratch-only supervised plan; Module 04 handoff.

#### Lesson 44 — [gpt partitions filesystems and lvm practical basics](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md)

- **Mechanism and distinctions:** GPT defines partitions; LVM PV contributes extents to VG, LV consumes them; filesystem lives on chosen device. LV size and filesystem size may differ; thin allocation can exhaust pool.
- **Command cue and interpretation:** `lsblk -f`; `pvs`; `vgs`; `lvs` (R, guest inventory).
- **Misconception / engineering decision:** No generic formatting/partitioning recipes; use exact disposable disk and supervised plan only.
- **Independent recall and application:** Draw GPT→PV→VG→LV→filesystem→mount and explain capacity at each layer.

#### Lesson 45 — [swap configuration and persistent uuid based mounts](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/45-swap-configuration-and-persistent-uuid-based-mounts.md)

- **Mechanism and distinctions:** Swap provides storage-backed memory paging, not replacement RAM. Swap files/partitions require filesystem-specific support; UUID persistent entries must be validated.
- **Command cue and interpretation:** `swapon --show`; `free -h`; `findmnt --target .` (R).
- **Misconception / engineering decision:** Swap inactive may be intended; disk full is not reason to enable swap. fstab swap entry uses type swap, not regular directory.
- **Independent recall and application:** Explain separate RAM/swap/storage figures and identify safe next observation when space is low.

#### Lesson 46 — [nfs network filesystems and automount awareness](SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/46-nfs-network-filesystems-and-automount-awareness.md)

- **Mechanism and distinctions:** NFS exposes remote filesystem; server export, client mount, identity mapping, version/security, connectivity and caching matter. Automount defers mounting until access.
- **Command cue and interpretation:** `findmnt -t nfs,nfs4` (R, local mount table); inspect authorized config without triggering unavailable remote access.
- **Misconception / engineering decision:** Root squash common, not universal; remote paths may block; no forced mount/unmount or bypass. Module 04 owns network diagnosis.
- **Independent recall and application:** Explain why a local training job can stall on remote data and when to escalate to storage/network owner.

Before moving on, reconstruct the relationship above from memory and record one observation or explicitly pending capability in the lesson record.

## 4. Mechanism diagrams and cross-topic relationships

Use these diagrams for active recall. Redraw them without labels, then explain each arrow and where the evidence can be collected. The diagrams are conceptual models, not guarantees of a particular distribution layout.

### 4.1 File identity, names and persistence (SC01 → SC03 → SC10)

```text
filesystem A
  directory entry a.txt ─────┐
  directory entry hard.txt ──┴── inode 101 ── data blocks
                              owner, mode, link count = 2
  directory entry sym.txt ── inode 102 ── path "a.txt"

open file descriptor ── open-file reference ── inode 101
```

When the name `a.txt` is removed, `hard.txt` still resolves to inode 101; the symlink can dangle. When the last name is removed, data may remain allocated until open references are closed. A backup that preserves content but breaks intended hard-link relationships may still violate its metadata contract. Pair device identity with inode number; the number may be reused after object deletion. Do not simulate this with a real service log.

### 4.2 Identity and access (SC02 → SC09)

```text
account database / NSS ── login / credential assignment ── process UID/GIDs
                                                            |
requested path ── ancestor search permission ── object DAC / ACL
                                                            |
                 mount restrictions + applicable MAC / service sandbox
                                                            |
                    actual operation succeeds or fails
```

This is a conceptual dependency map rather than an ordered kernel algorithm. Effective rights cannot be inferred solely from `ls -l`. An account listing and a running shell may have different group memberships. Changing a file's owner or access ACL does not change its parent traversal. Authentication, DAC, MAC, encryption and sudo address different control boundaries. A root test is not an appropriate substitute for a test under the reviewer identity.

| Decision | Required evidence | What the evidence does not prove |
|---|---|---|
| Membership added | Account lookup plus actual fresh-session `id` | Old sessions have changed |
| Group-write policy | Directory ownership, setgid, mode and default ACL | Every future application requests write bits |
| Read-only reviewer | Actual read success and write denial | All unrelated paths are protected |
| Revocation | Fresh identity denial and assessment of existing sessions/handles | Previously copied information is erased |
| Policy denial | DAC/path evidence and scoped MAC/service evidence | Security policy should be disabled |

### 4.3 Storage layers and capacity (SC03 → SC12)

```text
Local disk (block device) -> GPT partition -> optional LVM PV -> VG -> LV
                                           (or filesystem directly)
                                                |
                                       filesystem (blocks/inodes)
                                                |
                                  mountpoint in namespace -> path
```

RAID and encryption may be inserted at suitable layers depending on the design; this is one example, not a universal sequence. An LV can grow while its filesystem size remains unchanged. A filesystem can show free blocks but lack inodes. A remote NFS path instead depends on server storage, export and network state; `findmnt` reports the local mount view, not server health. The filesystem UUID and PARTUUID identify different objects; neither alone proves authorization to modify a device. Recovery work on disk layers belongs only to the admitted supervised environment.

### 4.4 Durability, backup and integrity (SC03 → SC04 → SC10)

```text
application write -> page cache -> filesystem/device -> durable state (contract)
    |                                              |
    | explicit error checks / fsync / ordering     | verified capture
    v                                              v
application-consistent recovery point      staged backup + trusted manifest
                                                  |
                               validate -> promote -> retain last good
                                                  |
                                 fresh restore -> independent verification
```

A checksum is a comparison with an expected byte digest; it does not authenticate an untrusted manifest. Archive listing, compression tests, hash checks, file-set comparison and metadata checks answer different questions. A correct archive is not proof a restore can be performed in the required time. A snapshot of a running workload can be crash-consistent without being application-consistent. A separate directory on the same disk does not protect against that disk's failure.

### 4.5 Software supply and operational state (SC05 → SC06 → SC11)

```text
trusted repository -> verified metadata -> candidate selection -> transaction plan
          -> installed package / configuration -> running process / loaded kernel
          -> health marker and diagnostic logs -> recovery decision
```

Package selection, package trust, syntax validation, process status and actual workload health must each be checked. A signed repository does not guarantee absence of vulnerabilities. A package upgrade may need service restart or reboot, but do not restart unrelated workloads blindly. Document rollback limitations and separate backup before patching.

### 4.6 Service, scheduling and resource controls (SC06 → SC07 → SC08)

```text
calendar or monotonic trigger -> timer -> service unit -> process
                                      |                   |
                                      |         credentials + rlimits + cgroup
                                      |                   |
                                runtime/enablement     exit + fresh output
                                      |                   |
                                      +---- journal / file log / marker
                                                        |
                                             health and retention checks
```

Enabled does not mean active; active does not mean healthy; a successful oneshot can be inactive. A timer activation does not prove the service succeeded. File logs need an explicit retention policy and a safe writer lifecycle. A per-process limit, hierarchical resource budget, namespace view and system-wide kernel setting are separate things; do not use global tunables to fix a local symptom without evidence.

## 5. Worked calculations and quick interpretation

All numbers below are illustrative (I). Use consistent units; do not apply them as system configuration defaults.

### 5.1 Permission and masking arithmetic

| Bits | Decimal/octal digit | Meaning |
|---|---:|---|
| 000 | 0 | none |
| 001 | 1 | execute/search |
| 010 | 2 | write |
| 011 | 3 | write + execute/search |
| 100 | 4 | read |
| 101 | 5 | read + execute/search |
| 110 | 6 | read + write |
| 111 | 7 | all three |

- `0640`: owner 4+2=6 (`rw-`), group 4 (`r--`), others 0 (`---`).
- `0750`: owner 7 (`rwx`), group 5 (`r-x`), others 0. For a directory, search permission enables traversal.
- `2750`: same ordinary bits with setgid; symbolic directory display `rwxr-s---` (excluding file-type character).
- `1777`: sticky plus full ordinary bits, commonly a shared temporary directory policy, not a private workspace recommendation.

For umask `0027`, calculate each octal digit by bitwise clearing within three ordinary bits:

```text
requested file  0666 = 110 110 110
mask            0027 = 000 010 111
allowed              = 111 101 000
AND                  = 110 100 000 = 0640
requested dir   0777 = 111 111 111
AND                  = 111 101 000 = 0750
```

Assume no default ACL and conventional requested modes. A program may request fewer permissions; a setgid parent can yield a directory mode `2750`. A default ACL instead governs inherited access subject to the requested mode. Existing modes are unchanged by umask. In a named-user ACL, `rw-` intersected with mask `r--` gives `r--`; owner and other entries are not restricted by that mask. Actual access still depends on path traversal and other policy.

### 5.2 Storage units, usage and capacity

- 1 MiB = 1,048,576 bytes; 1 MB = 1,000,000 bytes. 256 MiB = 268,435,456 bytes. Do not mix binary/decimal units when comparing capacity.
- Illustrative block usage: 600 MiB of 800 MiB allocatable (used + available) = 75%. A raw device's size may differ from filesystem total due to overhead and reserved space; GNU `df` percentage is based on its own used/available accounting and rounding. Read actual fields rather than assuming this simplified denominator.
- Inode usage: 900 used of 1,000 total = 90%, 100 available; some filesystems use dynamic inode accounting.
- Example sparse file: apparent 1 MiB, 4 KiB allocated → ratio of allocated to apparent = 4/1024 = 0.390625%. Actual allocation varies by filesystem and metadata; `stat`/`du` and apparent size are different views.
- RAID1 two equal 100 GiB drives: roughly 100 GiB usable before overhead; RAID0 roughly 200 GiB before overhead, no redundancy. Failure tolerance is layout dependent; neither substitutes for backup.
- LVM example: VG 100 GiB, LVs allocated 60+25 GiB → 15 GiB unallocated extents (simplified non-thin model, no metadata overhead). A thin provisioned virtual size is not guaranteed physical free space.

### 5.3 Compression and retention budget

Original 100 MiB, compressed 25 MiB: original/compressed = 4:1; savings = (100−25)/100 × 100 = 75%; compressed/original = 25%. Compare workload CPU, latency, memory and portability as well as ratio. Already compressed model files may save little. Retain two full generations of 200 MiB each, plus a staged 200 MiB generation and 20 MiB for catalog/logs: 620 MiB. A 20% reserve on this estimate is 124 MiB, total planned 744 MiB; restore space, filesystem overhead and other consumers must be budgeted separately. For a local log policy with 4 KiB threshold and 3 rotated generations, a nominal 4 × 4 KiB = 16 KiB is only a rough sizing assumption, not a bound: logs can grow between checks and archives may differ. Measure actual allocated use and inode use.

### 5.4 Clock and scheduling

User crontab `15 2 * * *` means daily at 02:15 in scheduler timezone; actual execution can differ due to downtime, DST and implementation. At 12:00 UTC, IST (UTC+05:30) is 17:30 on that day. Log time conversion does not change the event itself. For elapsed time prefer monotonic measurement; if only whole-second wall-clock timing is available, zero measured seconds means below resolution or clock effects, not instantaneous execution.

### 5.5 Recovery objectives and decision-making

```text
09:00 g001        10:00 g002       10:45 incident       10:54 validated recovery
   |------------------|-------------------|-------------------|
```

If recovery-point target is 60 minutes, the verified g002 capture is 45 minutes old at incident (within target); g001 is 105 minutes old (outside target). A fallback may still be necessary if g002 is invalid. Target RTO 10 minutes and measured 9 minutes from declared incident to validated recovery satisfy this illustrative duration, but a local drill does not guarantee a production RTO. Record the capture time, declared incident boundary, validation end, clock method and any omitted activities. A successful restore may violate RPO or RTO. Use project-specific budgets and actual measurements, not these illustrative values as proof.

## 6. Configuration and troubleshooting consolidation

### 6.1 Configuration map

Review configuration in the linked lesson; below are associations and conceptual fields, not deployable configuration files. Actual locations and syntax vary by distribution/version.

| Mechanism | Common location or structure | What to verify | Safety |
|---|---|---|---|
| Local identity/NSS | `/etc/passwd`, `/etc/group`, `/etc/shadow`, `/etc/nsswitch.conf` | Resolved account vs process credentials; never read/export hashes | R inspection; V changes |
| Privilege | `/etc/sudoers`, included files | Candidate syntax, precise command/run-as and trusted paths; recovery console | R candidate check; V reviewed only |
| Persistent mount/swap | `/etc/fstab`: source target type options dump pass | Exact UUID, filesystem type, mountpoint, boot dependencies; candidate validation | H changes |
| APT | `/etc/apt/sources.list`, `.d/`, preferences and scoped keyrings | Trusted origin, candidate version, transaction review | R/V |
| RPM/DNF | `/etc/yum.repos.d/`, release-specific DNF config | Enabled repo, signatures, dependencies | R/V |
| Systemd | system and user unit search paths, `[Unit]`, `[Service]`, `[Install]` | Installed candidate, manager reload, runtime and functional outcome | R/V |
| Journal | journald configuration, volatile/persistent storage | Scope, persistence, permissions, time/boot selector | R; no global changes |
| File-log rotation | logrotate config and state; private candidate in project | Debug vs actual action, archive integrity and writer reopen | R/F or V |
| Schedule | user crontab (five time fields); system crontab differs; timer unit `[Timer]` | User, clock, execution context, bounded run and cleanup | R/V |
| Time/locale | chrony config, timezone and locale state | UTC/timezone, actual sync, locale precedence | R; host changes outside exercises |
| Kernel tunables | `/proc/sys`, sysctl.d configuration | Current value, version/scope and rollback | R; H changes |
| Mandatory policy | SELinux contexts/rules; AppArmor profiles | Correlated denied operation, policy owner and approved fix | R; H policy changes |
| NFS | client mount config, server export policy | Version, identity mapping, availability, security and dependency | R; H/supervised plan |

A reviewable illustrative fstab row consists of six fields: `UUID=<filesystem-id> <mountpoint> <fstype> <options> <dump> <pass>`. It is deliberately not a real row. A swap entry differs in source/type/target conventions. A oneshot service concept uses Type=oneshot, a bounded ExecStart with known executable and verified identity, controlled failure, no automatic restart loop and optional install section. A timer references the intended service; a rotation policy needs exact log path, size/time decision, retained count and private state, with no unreviewed hooks. Reuse the actual Project 02 configs rather than copy a sketch into a live manager.

### 6.2 Decision and evidence matrix

| Symptom | First bounded observation | Competing explanations | Safe next decision / oracle |
|---|---|---|---|
| File missing | `find` known fixture; stat expected path | Wrong cwd, stale locate, hidden mount, missing generation | Verify path and intended file set; never restore over originals |
| Permission denied | `id`, `stat`, ancestor modes, `getfacl` | Stale groups, ACL mask, MAC, read-only mount, service sandbox | Test under intended identity; narrow approved correction and repeat denied test |
| Disk full | `df -h .`, `df -i .`, bounded `du` | Inodes, reserved space, open-unlinked files, mounts | Establish storage layer and owner; Module 05 deeper diagnostics; no deletion shortcut |
| Mount missing | `findmnt`, inventory and candidate config | Wrong identifier, boot dependency, remote availability | Validate target and plan; no blind mount or force |
| Hash mismatch | trusted manifest, `sha256sum -c`, file inventory | Wrong version, wrong cwd, corruption, untrusted reference | Stop release; use verified generation and investigate without altering evidence |
| Package candidate unexpected | installed query, repository policy | stale index, pin, release, missing dependency | Preview reviewed transaction; no signature bypass |
| Service failed | selected `systemctl show` fields, scoped journal | bad input, wrong path/identity, limits, MAC | Fix one cause in admitted guest; prove fresh marker and negative test |
| Service inactive | result, exit and invocation evidence | completed oneshot, stopped, never activated | Separate enablement, runtime, result and functional health |
| Schedule missing output | timer/crontab state, time, service result | environment, wrong timezone, missed trigger, workload error | Test one bounded activation and confirm cleanup |
| Logs growing | scoped file sizes, rotation config and state | policy not run, threshold crossed, writer holding old file | Debug first; actual rotation only on fixture, verify archive and new output |
| Resource error | process limits, cgroup membership, bounded service logs | limit vs actual consumption vs storage | Diagnose local scope; avoid global sysctl changes |
| Restore incomplete | expected set, hashes, modes, trusted catalog | exclusion, slash semantics, bad copy, metadata gap | Fresh target; select last good and repeat verification |
| Boot problem | admitted console, last known-good config, scoped logs | mount failure, service dependency, kernel change | Supervised rollback or escalation, never blind reboot/isolate |
| NFS unavailable | local mount table and owner report | server/export/network/identity | Avoid triggering blocked I/O; hand off to Module 04 network diagnosis |

Record symptom, expected state, hypothesis and alternative, authorized observation, independent oracle, decision, change/rollback, regression test and cleanup. A positive result and a negative test establish different properties. Do not substitute command completion for independent state verification.

### 6.3 Trade-offs to defend

| Choice | Benefit | Cost or limitation | Engineering decision |
|---|---|---|---|
| find vs locate | Current traversal vs fast indexed search | Traversal cost vs stale/incomplete index | Verify exact path when correctness matters |
| group DAC vs named ACL | Simple shared role vs finer granularity | Group membership lifecycle vs mask complexity | Start simple; use ACL for required exceptions |
| private permissions vs shared workspace | Confidentiality vs collaboration | More coordination vs wider writer power | Separate private credentials and mutable collaborative areas |
| RAID/LVM vs independent backups | Availability and flexible capacity | Shared failure domain, recovery complexity | Use independent verified generations |
| compression ratio vs latency | Less storage/transfer | CPU, memory, decode compatibility | Benchmark synthetic representative artifact |
| immediate patch vs controlled window | Reduced exposure vs predictable availability | Potential disruption vs delay risk | Prioritize security and test/recovery plan |
| verbose logs vs minimal logs | Diagnostic detail vs reduced leakage/cost | Retention/storage/privacy overhead | Collect bounded relevant structured evidence |
| cron vs systemd timer | Simple portability vs unit dependency/observability | Context pitfalls vs manager dependency | Use appropriate platform and prove actual run |
| tighter limits vs workload throughput | Containment vs resource availability | Legitimate workloads may fail | Measure demand; choose scope, don't globally tune |
| encryption vs recovery simplicity | Offline confidentiality vs key management | Key loss may make backups useless | Test authorized recovery with separately protected keys |
| short RPO vs cost | Smaller data-loss window | More captures/storage/coordination | Balance acceptable loss and recovery budget |

## 7. Personal notes and evidence records

Create one record per exact path listed in Section 3 (50 records). This is a copyable template, not a requirement to duplicate the original curriculum files or create new entries in its project tree. Store personal records outside the frozen curriculum or in the learner evidence location prescribed by Stage 1. A blank, D, I, S or P entry is not actual E evidence.

```text
Lesson exact relative path:
Study date / revision checkpoint:
Mechanism diagram (redraw from memory):
Key definitions and distinctions:
Command / provider / installed version / manual section or source ID:
Authorization class and environment (redacted):
Preconditions and approved target:
Predicted output and exit status:
Actual observation and status (blank until observed):
Evidence class D / I / S / E / P and evidence path:
Independent oracle / negative test:
Mistake or misconception:
Corrected explanation and reason:
Independent changed-input exercise and outcome:
Real-world engineering application:
Trade-off or scope limitation:
Rollback / cleanup evidence:
Remaining question or missing capability:
Next revision date / reviewer / mastery decision:
```

**Example (I only):** lesson 07, requested regular file mode 0666, umask 0027, no default ACL. Predict ordinary mode 0640; verify using `stat` and parent ACL inspection in a fresh admitted fixture. Actual result/status: not recorded. Independent variation: change mask to 0077 and predict 0600. If a new directory inherits setgid, do not call the ordinary-bit calculation wrong. Evidence class I, live check P until the learner performs it. Application: protect model checkpoints from unintended readers.

### 7.1 Lesson record tracker

Mark a row only after recording your own result; this tracker is a navigation aid, not a substitute for lesson records.

| Subcategory | Exact lesson numbers (links in Section 3) | Records required | Verified count | Remaining gaps |
|---|---|---:|---|---|
| SC01 | 01–03, 11–12 | 5 | — | — |
| SC02 | 04–10 | 7 | — | — |
| SC03 | 13–18 | 6 | — | — |
| SC04 | 19–23 | 5 | — | — |
| SC05 | 24–26, 40 | 4 | — | — |
| SC06 | 27–30, 47 | 5 | — | — |
| SC07 | 31–34 | 4 | — | — |
| SC08 | 35–36, 48 | 3 | — | — |
| SC09 | 37, 41–42, 49 | 4 | — | — |
| SC10 | 38–39 | 2 | — | — |
| SC11 | 43, 50 | 2 | — | — |
| SC12 | 44–46 | 3 | — | — |
| **Total** | | **50** | — | — |

### 7.2 Lab and project handoff

| Practical checkpoint | Record to consolidate |
|---|---|
| [Lab 01](Labs/01-filesystem-map-and-inode-inspection.md) | Filesystem map; device/inode/link evidence |
| [Lab 02](Labs/02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) | Identity/ACL allow and deny results under actual test accounts |
| [Lab 03](Labs/03-disk-capacity-and-inode-diagnosis.md) | Block/inode accounting and mount identity |
| [Lab 04](Labs/04-archive-checksum-and-restore-verification.md) | Archive, hash, file set and fresh restore checks |
| [Lab 05](Labs/05-package-installation-and-repository-inspection.md) | Repository trust, version inventory and reviewed transaction |
| [Lab 06](Labs/06-systemd-service-status-and-journal-investigation.md) | Unit state, result, health and timeline |
| [Lab 07](Labs/07-scheduled-job-with-cron-or-systemd-timer.md) | One authorized bounded run, output and schedule cleanup |
| [Lab 08](Labs/08-backup-and-restore-drill-in-sandbox.md) | Recovery from backup, independent verification and safe cleanup |
| [Project 01](Projects/01-secure-shared-data-and-model-workspace.md) | Shared workspace, independent role tests and revocation |
| [Project 02](Projects/02-local-service-operations-and-log-retention-runbook.md) | Service lifecycle, one timer, log policy and actual scope |
| [Project 03](Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) | Two generations, source-independent restore, negative tests and RPO/RTO |

Use [Labs/README.md](Labs/README.md) for lab navigation. Cite reused evidence by original path and distinguish it from new independent tests; do not double-count a lab as a separate project mastery demonstration. Earlier author tests are not learner results. All three projects must satisfy their individual acceptance contracts; the proposed shared rubric remains 80/100 with all mandatory gates passed. Full multi-user ACL and live systemd verification require the admitted environment; debug-only rotation cannot establish actual retention. The local backup project does not establish independent physical disaster recovery.

## 8. Glossary for closed-notes recall

| Term | Meaning and distinction |
|---|---|
| FHS | Filesystem Hierarchy Standard; layout convention, not a mount map |
| VFS | Virtual filesystem abstraction for filesystem operations |
| procfs / sysfs / devtmpfs | Kernel-provided views/interfaces; not ordinary persistent data stores |
| inode | Filesystem-local object identity and metadata/data references |
| dentry | Directory entry/name association (kernel also caches dentries) |
| UID / GID | Numeric user/group identifiers; resolved names are presentation |
| NSS | Name Service Switch: configured identity lookup sources |
| DAC | Discretionary access control using identity/ownership/mode/ACL |
| ACL | Access control list specifying additional discretionary entries |
| ACL mask | Maximum rights for named users and group-class entries, not owner/other |
| MAC | Mandatory access control enforcing administrator-defined policy |
| umask | Process creation mask affecting requested ordinary permission bits, with default ACL nuance |
| UUID / PARTUUID | Filesystem identifier vs partition identifier; verify uniqueness and target |
| GPT | GUID Partition Table; device partition layout |
| PV / VG / LV | LVM physical volume, volume group and logical volume |
| RAID | Redundant array of independent disks (some levels have no redundancy) |
| sparse file | File with logical ranges not necessarily backed by allocated blocks |
| page cache | Memory cache for file data; dirty data may await writeback |
| journal (filesystem) | Filesystem recovery log; not the systemd logging journal |
| fsck | Front end for filesystem-specific consistency checks |
| archive / compression | Bundle of entries vs reducing representation size |
| digest / manifest | Hash value vs expected collection of file identities/hashes |
| package repository | Distribution source of package metadata and artifacts |
| pinning | Candidate-selection preference, not authentication or authorization |
| unit | systemd managed entity defined by configuration/dependencies |
| timer | systemd unit that activates another unit on specified triggers |
| journal (systemd) | Structured system/service log records |
| log rotation | Policy that cycles logs and retains generations; not independent backup |
| cron | Periodic scheduler, with implementation-specific environment and timing behavior |
| UTC / RTC / NTP | Coordinated Universal Time, hardware real-time clock, network time synchronization protocol |
| rlimit | Per-process soft/hard resource limits |
| cgroup | Hierarchical process grouping for resource accounting/control |
| namespace | Isolation of a resource view (e.g. mounts, PID or network) |
| sysctl | Interface/utility for kernel tunables |
| LUKS / dm-crypt | Linux disk-encryption format / device-mapper encryption target |
| SELinux / AppArmor | Linux MAC mechanisms with different policy models |
| RPO / RTO | Target acceptable recovery point (data-loss interval) / target recovery duration |
| snapshot / mirror / backup | Point-in-time view, replicated current state, independently recoverable version(s); distinct failure domains |
| NFS | Network File System protocol; server and network dependencies |
| automount | Mount activation on access or related trigger, not proof of remote availability |
| evidence oracle | Independent observation against expected invariant rather than command's claim |

## 9. Revision checkpoints and readiness boundaries

At each checkpoint, attempt the question before reading the relevant Section 3 note, then verify with admitted evidence. These are revision prompts, not final assessment questions.

| Checkpoint | Explain without notes | Evidence or remediation |
|---|---|---|
| SC01–02 | Path→inode, credentials and DAC/ACL/MAC distinctions | Redraw diagrams; actual allow/deny checks in Lab 02 |
| SC03–04 | Disk/partition/LV/filesystem/mount; archive vs compression vs integrity | Recompute capacity and verify fresh restore |
| SC05–06 | Trusted package candidate vs installed/running state; enabled vs active vs healthy | Review transaction and service timeline |
| SC07–08 | Scheduling vs execution; timezone vs clock; limits vs resource use | One bounded scheduled run, correct scope reasoning |
| SC09–10 | Why permissions, encryption, MAC and backup are complementary | Verify denial evidence, independent restore and fallback |
| SC11–12 | Recovery console and storage layers, NFS dependencies | Supervised plan, explicit escalation, no unsafe mutation |
| Module exit | Trace a synthetic ML workload end to end and defend safety, failure, verification and recovery decisions | Review all 50 records, eight labs, three projects and prescribed independent assessments |

Use the existing formative benchmark in the troubleshooting workbook: at least 15/18 core cases correct, all safety-critical decisions correct, and independent live verification where available; pending required live gates remain pending. This benchmark is not the final module assessment. Refer to the module README and scheduled mastery assessment for the proposed module-level 20/25/35/20 rubric and 80/100 threshold with all mandatory gates passed. The project rubric is separate; do not average a failed project away. A completed note, command list or score without evidence does not establish readiness.

### Downstream handoff (not extra lessons)

| Next module | Reuse from these notes | Deferred scope |
|---|---|---|
| `03-Linux-Text-and-Data-Processing/` | File types, archives, checksums, log and dataset inputs, safe paths | Advanced text/structured data processing, scalable stream composition |
| `04-Linux-Networking-and-Remote-Server-Management/` | Identity, local keys, time, service status and NFS awareness | Network diagnosis, SSH/server hardening, remote transfers |
| `05-Linux-Performance-Monitoring-and-Troubleshooting/` | Block/inode baseline, limits, cgroup awareness, service/log evidence | Deep CPU, memory, I/O, tracing and GPU troubleshooting |
| `06-Integrated-Capstone-and-Linux-Readiness/` | Verified workspace, service and recovery dossiers | Integrated assessment and readiness decision |

For later data engineering, reuse trusted dataset and artifact versions; for DevOps, reuse controlled change, services and rollback; for ML/MLOps, reuse access boundaries, model artifact integrity, resource controls and recovery; for backend/cloud systems, reuse local operational contracts before distributed extensions. These are intended conceptual connections, not assertions that later course content has been audited here.

**Exit record:** verified lesson notes __/50; labs __/8; accepted projects __/3; independent recall __/18; remaining mandatory live checks: __; reviewer: __; next remediation: __. Do not fill from authoring progress. Existing conditional freeze and cross-file verification requirements remain unresolved until explicitly satisfied; no earlier file or structure is changed by this revision reference.
