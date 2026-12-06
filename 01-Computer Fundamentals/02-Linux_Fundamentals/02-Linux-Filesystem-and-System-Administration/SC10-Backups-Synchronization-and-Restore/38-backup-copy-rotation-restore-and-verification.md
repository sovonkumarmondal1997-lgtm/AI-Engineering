# 38 — Backup, Copy, Rotation, Restore and Verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC10-Backups-Synchronization-and-Restore/`  
**File:** `38-backup-copy-rotation-restore-and-verification.md`  
**Scheduled position:** 44/70 (original lesson number 38)  
**Suggested active study:** 2–3 hours plus independent practice (proposed, not a curriculum threshold).

> **Safety boundary:** All executable work uses only new, tiny synthetic files in a private Linux-native directory under an authorized non-root identity. Do not copy personal data, live databases, real models, entire home directories, system configuration or credentials. Do not mount disks, run as root, change system services, delete original data, overwrite an existing backup, automate retention deletion, or use cloud services for this exercise. The local fixture models separate destinations but does not provide an independent failure domain. A real recovery plan requires independently protected storage and verified recovery access. Stop if paths, privileges, available capacity or ownership are uncertain.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 Why this lesson exists

A data engineer spends a day cleaning a dataset. A machine learning engineer spends a week training a model. A platform engineer maintains configuration that lets a service start correctly. Losing the corresponding files may mean losing far more than the storage space they occupied: engineering time, compute expenditure, reproducibility, customer service and trust may also be lost.

Imagine that an engineer copies a dataset into a directory called `backup`. The copy finishes successfully. The next morning an accidental transformation overwrites the working dataset. The copy is useful if it still holds the old version and can be read. Now suppose the drive fails and both directories were on it. Both copies disappear. Finally, suppose the copy was actually saved on an independent drive, but the metadata or decryption keys needed to restore it were never retained. The bytes exist but recovery may still fail.

The central lesson is that **a backup is a recoverable state, not merely a second set of bytes**. Recovery is a complete operation: identify the desired version, obtain the appropriate data and metadata, restore to a safe destination, verify correctness and authorize use. This lesson establishes that reasoning before the next lesson on `rsync`, before boot and maintenance, and before any high-impact storage administration.

### 1.2 Prerequisite reuse

| Curriculum reference | Knowledge reused here |
|---|---|
| Stage 0 storage, filesystem, OS, security and virtualization foundations | Persistence, files, failure boundaries, processes, least privilege and disposable guests |
| Module 01 command-line and Bash | Paths, quoting, redirection, loops, exit status, safe workspace, `cp`, `mkdir`, `rm` and `rmdir` |
| [File types and inodes](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Hard links, symbolic links, ownership and metadata are different from file contents |
| [Ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) and [umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Private directories and restricted copies |
| [ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Effective access and metadata preservation requirements |
| [Capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Free blocks, allocated versus apparent size, inode constraints |
| [Storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) and [LVM/RAID awareness](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/16-partitions-filesystems-lvm-and-raid-awareness.md) | Determine where a copy actually resides and what failures it shares |
| [Durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Copy success is not a crash-durability guarantee |
| [Tar](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [compression](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) and [ZIP](../SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | Archive containers, compression and safe extraction; no need to repeat those labs |
| [Checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) and [file comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Independent byte verification, manifest trust and comparison status |
| [Cron](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md), [timers](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) and [time](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | Schedule semantics, missed runs, UTC and clock reliability |
| [Secrets hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) and [encryption](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | Protect backup bytes and recover authorized access without exposing keys |

Before the exercise, explain what a regular file, directory and symlink are; how to identify a mount; what `cp -a`, `sha256sum`, `cmp` and `stat` are intended to do; and why a private directory is not a complete security boundary. Retrieve the stage overview admission and previous practice evidence. If needed, revisit the linked lessons before running the commands. Do not infer mastery from having generated or read a file.

### 1.3 Learning outcomes and study sequence

By the end, you should be able to:

- Distinguish copying, synchronization, archiving, replication, snapshots, RAID and independently recoverable backups.
- Explain full, incremental and differential backup strategies, including recovery dependencies and limitations.
- Design a versioned retention and rotation plan with a protected last-known-good recovery point.
- Explain the 3-2-1 heuristic and model device, host, site and identity failure domains.
- Calculate data-loss windows, recovery duration and storage needs using explicit assumptions; distinguish RPO/RTO targets from achieved results.
- Use GNU `cp -a` safely for a small, quiescent dataset; preserve required content and selected metadata; avoid merging into existing destinations.
- Create and protect a reference manifest; restore from a selected generation to a fresh directory; verify coverage, bytes, metadata and usability independently.
- Diagnose failed or incomplete backups and restorations without deleting the source or weakening security controls.
- Produce a reproducible recovery record and identify when real independent-storage, application-consistency or security evidence remains pending.

Study in order: mental model → failure domains → strategies and economics → command behavior → guided execution → verification → incident scenarios → independent assessment. **Evidence convention:** D = documented behavior, I = illustrative configuration/calculation/output, S = simulated incident, E = actual observed execution in an identified environment, P = pending live verification. All sample incident times, sizes, states and outputs below are I/S unless you actually observe them. Your own measured results may differ.

## 2. Backup fundamentals and internal mechanisms

### 2.1 Data, recovery points and generations

A recovery point represents a state of information that may be recovered. A generation is a named version of a backup, ideally accompanied by a trustworthy record of its capture time, included resources, scope, consistency method, checksum inventory, metadata policy, storage location and completion state. Use UTC timestamps plus a unique identifier; a name alone cannot prove completeness, ordering or freshness. A backup catalog maps those identifiers to recoverable artifacts and their dependencies.

A backup procedure typically has these phases:

```text
Workload and dependencies
    -> identify required state and authorized scope
    -> establish a consistent recovery point
    -> read files / application export / snapshot
    -> write a new generation to protected destination
    -> record inventory, checksums and metadata
    -> verify, record success and publish completion
    -> retain / protect generations according to policy

Recovery request
    -> select known-good point and required dependency chain
    -> prepare clean isolated target and authorized access
    -> restore bytes and required metadata
    -> verify inventory, integrity and application usability
    -> approve cutover separately, or stop and investigate
```

When a normal process copies a regular file, it resolves its pathname, opens it for reading and creates/writes a destination file through the OS. The VFS and filesystem map logical file content to storage. Linux may cache writes, and implementations may use efficient copying or copy-on-write facilities. The destination may be another inode on the same filesystem or a different filesystem; neither implies independent physical media. A successful copy status indicates the command reported success, not that the data is an application-consistent snapshot, survives power failure, or is sufficient for future recovery.

### 2.2 Compare protection mechanisms

| Mechanism | Main purpose | What can still go wrong? |
|---|---|---|
| Copy | Create another instance of selected bytes | Overwrites previous version; shared failure domain; missing metadata or dependencies |
| Synchronization | Bring a destination toward a source state | Source deletion/corruption can propagate; a mirror may have no old versions |
| Archive | Package files and metadata; sometimes long-term retention | An archive on the failed disk is unavailable; unsafe extraction and format support matter |
| Replication | Maintain another copy, often for availability | Logical corruption may replicate; lag and failover consistency vary |
| Snapshot | Capture a point-in-time view of storage | May share origin blocks, pool, controller, account or host; may become invalid or expire |
| RAID | Combine devices for capacity/performance/redundancy according to level | Does not prevent deletion, ransomware, controller/site failure or operator mistakes |
| Versioned backup | Recover an earlier usable state from protected copies | Still needs trustworthy catalog, independent protection, restoration and testing |

A replication system can be part of a backup architecture if it retains independently protected versions and supports verification. Do not classify every replica as a backup or every snapshot as useless: snapshots are valuable for creating a consistent capture point, reducing interruption, and fast rollback in supported designs. A hypervisor snapshot may omit attached disks or external databases. Snapshot rollback can lose changes made after the point. Independent copies and recovery procedures still matter.

### 2.3 Failure domains

A failure domain is a set of resources affected by the same event. Two directories on one disk share disk failure. Two drives in one host may survive one drive failure but share the power supply, OS, operator and malware. Separate hosts on the same site may share a flood, fire, network or administrative account. Two cloud storage locations can share an account or key-management dependency. Independence is a property of threats, not a property of names.

```text
                 Same administrator credential?  <- identity failure domain
                            |
Site A                     Site B
  Host A                    protected repository
  +-----------+             +-------------------+
  | source    |   copy -->  | historical points |
  | disk 1    |             | recovery access   |
  +-----------+             +-------------------+
  | local copy|                      ^
  | disk 1    |                      |
  +-----------+                separate access,
      ^                        retention and tests
      shared device failure
```

This is why the guided lab's copies are not a disaster-recovery system. A file comparison can show that one local restored dataset matches a reference. It cannot establish resilience to a device, account or site loss.

### 2.4 Consistency at capture time

A quiescent source is one whose relevant writers are stopped or coordinated for a capture period. In our lab no service writes to the dataset. In real workloads, copying files one at a time while writers are changing them can produce a combination of old and new files that never existed as a coherent application state. Even if every copied file has a valid digest, the combined dataset may be wrong.

- **File-level consistency:** the captured individual file contents and required metadata meet the stated policy. It does not automatically imply consistency between files.
- **Crash-consistent capture:** resembles the storage state after abrupt interruption at a point. An application may need journal or transaction-log recovery; success depends on supported recovery mechanisms.
- **Application-consistent capture:** the application participates or an explicitly supported mechanism ensures required transaction/state consistency. A documented database-native export or coordinated storage snapshot may be appropriate.

Example: a dataset contains `records.csv` and an index file that names valid row offsets. Copying the data before a writer commits a new version and copying the index afterward may produce mismatched offsets. Capturing both under a stable version boundary avoids this race. A production database backup must use the database's supported backup/recovery method and capture all required logs and related volumes. Do not copy a running database's data directory with the following lab commands.

### 2.5 Completeness and durability are separate

The expected inventory is the list of objects that should be present. A checksum manifest is a collection of expected file digests, usually with relative pathnames. A metadata manifest records required attributes such as file type, modes, ownership, timestamps, link relationships, ACLs or extended attributes. Integrity verification tests whether bytes match a trusted expectation. Application verification tests whether the recovered state can actually be used. These are independent questions.

A checksum file generated from an incomplete backup can accurately describe the wrong subset. A digest written alongside data is not authentication if the same attacker can replace both. Keep trustworthy reference metadata and completion records protected from unauthorized alteration, preferably under a separate identity or signed/authenticated trust mechanism where justified. For this lab the reference is generated from the known, stable synthetic source and kept separately within the workspace. That is a simulation of reference separation, not tamper-proof storage.

A production backup engine must also account for storage errors, writeback, durable catalog publication and recovery after interrupted jobs. Lesson 18 explains why flushing file data and synchronizing directory entries are distinct, and why application transaction consistency is more than a storage flush. We do not test power-loss behavior. Never use a successful shell status or a successful immediate readback as proof of crash durability.

## 3. Backup strategies, retention and rotation

### 3.1 Full, incremental and differential

A full backup captures all objects in the defined scope. An incremental backup captures changes relative to the appropriate previous backup point; a differential backup commonly captures changes since the last full backup. These are conceptual descriptions, not universal product semantics. Real products differ in whether changed blocks, files, deletions, synthetic fulls, deduplication and catalogs are recorded. Consult the specific tool and restore contract.

Worked model (I): a 100 GiB dataset is fully backed up Sunday. Each successive day changes 5 GiB of previously unchanged data, with no deletions or size changes. Ignore metadata, compression and deduplication. Keep Sunday through Wednesday.

| Day | Full each day | Incremental chain | Differential since Sunday |
|---|---:|---:|---:|
| Sunday | 100 GiB | 100 GiB | 100 GiB |
| Monday | 100 GiB | 5 GiB | 5 GiB |
| Tuesday | 100 GiB | 5 GiB | 10 GiB |
| Wednesday | 100 GiB | 5 GiB | 15 GiB |
| Total | 400 GiB | 115 GiB | 130 GiB |

To restore Wednesday in the simple model: full strategy uses Wednesday full; incremental uses Sunday full and Monday, Tuesday, Wednesday changes in order; differential uses Sunday full and Wednesday differential. If the Tuesday incremental is missing, Wednesday may be unrecoverable. Differential restores typically need fewer generations than long incremental chains, but repeated changes can make them larger. The model assumes distinct changed regions; actual differential sizes can shrink, grow or vary with workload and tool.

Full backups are simple to reason about but can impose more I/O, time and storage. Incrementals trade backup cost for dependency and catalog complexity. Differentials trade intermediate storage for a simpler conceptual restore chain. Many modern backup tools support combinations and synthetic fulls; their recovery metadata must be protected along with the payload. This lesson implements two small full copies only; do not improvise an incremental format with timestamps, since deletions, metadata changes and missed updates may not be represented.

### 3.2 Retention and rotation

Retention answers how long a recovery point must remain available. Rotation is the policy of creating and retiring generations over time, not blindly overwriting the same directory. A policy can retain daily, weekly and monthly points to cover both recent mistakes and delayed detection. A simple policy might keep seven daily, four weekly and three monthly points. If one recovery point satisfies both daily and weekly tiers, it need not be counted twice for unique-generation estimates. Legal holds, privacy deletion obligations, audit requirements and product-specific dependency rules can override simple age-based expiration. Consult the data owner.

A basic state model:

```text
new candidate -> copied -> inventory verified -> restore tested / eligible
       |             |            |
       +---------- failed or incomplete: quarantine, investigate

eligible -> retained until policy and dependency checks approve expiration
```

Never label a partial copy as complete. Never retire the only known-good version simply because a new one exists. Review the required recovery points, dependency chain, restore evidence, hold status, capacity and authorization before expiry. Failed runs should alert an owner; age alone must not hide that the latest usable point is old. Rotation of backups is different from rotating logs (lesson 30): log retention is not necessarily a recovery strategy for the workload.

Paper example (I): keep the last three verified full generations. Monday, Tuesday and Wednesday pass; Thursday fails validation. Thursday is incomplete, so the eligible set remains Monday–Wednesday. Friday passes validation. If all obligations permit, Monday becomes an expiry candidate, not an automatic deletion. If Tuesday and Wednesday require a Monday base in an incremental scheme, Monday is not eligible for deletion until dependent points are expired or replaced by a verified alternative. The guided lab never executes retention deletion.

### 3.3 The 3-2-1 heuristic and cyber resilience

A useful starting design is three total copies (working copy and two backups), across two distinct media types or suitably independent storage systems, with at least one located offsite. For critical data also consider offline or protected immutable generations, restricted backup administration, separate recovery identities, integrity checks and restoration drills. Offline and offsite are not synonyms: an online offsite repository can still be affected by shared compromised credentials. Immutability is a product/policy property over an enforced retention period, not a filename or a mode bit. Administrative and key-recovery dependencies must be considered. 3-2-1 is a heuristic, not a guarantee or a mandatory certification threshold.

A learner can reason about these domains without purchasing hardware or cloud storage. In the actual exercise, source, backup and restored directories are deliberately small and on the same filesystem. Mark real offsite, offline, immutable and cross-device verification pending. Never connect real backup media merely to perform an exercise.

## 4. Recovery objectives and quantitative planning

### 4.1 RPO: how far back can you afford to go?

Recovery Point Objective (RPO) expresses the recovery point required by the organization, commonly described as a maximum tolerable interval of lost changes. It is a business/service requirement, not a statement that the backup software ran. Measured recovery-point age is the time difference between an incident reference time and the capture time of the latest known-good usable point appropriate for that incident.

```text
00:00 verified capture                 15:00 incident
|--------------------------------------|
             possible lost changes: 15 h
```

If daily backups are captured at 00:00 and the failure occurs at 15:00, the latest successful point is 15 hours old. If the target RPO is 6 hours, this is a 9-hour miss. The exact quantity of lost records depends on workload activity; a 15-hour interval does not imply every record in that interval is lost if other authoritative logs can be replayed. If the current day's backup failed and yesterday's 00:00 point is the latest usable one, the age is 39 hours. A schedule is therefore not evidence of actual recovery age.

A job captured at 00:00 that finishes at 00:20 and is verified at 00:25 still represents the 00:00 state in this model. Using completion time to calculate RPO would falsely subtract 25 minutes. Record both times. During a job in progress, the new generation may not yet be recoverable. If corruption began days before discovery, the newest point may also be bad; select an older clean point and explicitly report the larger recovery gap.

### 4.2 RTO: how quickly must the capability return?

Recovery Time Objective (RTO) expresses the required maximum recovery duration under the agreed scope. Define the event that starts the clock and the acceptance condition that stops it. A useful operational target is service usable again, not merely files copied. A measured exercise that only times copy plus verification is a component measurement, not proof of production RTO.

Illustrative serial recovery budget:

| Component | Time |
|---|---:|
| Detection and decision | 12 min |
| Provision clean target and obtain authorized recovery access | 18 min |
| Retrieve and restore data | 45 min |
| Verify integrity and metadata | 15 min |
| Application checks and approved service cutover | 20 min |
| Total | 110 min |

For a two-hour RTO, 110 minutes fits with a 10-minute margin. A missing key that adds 30 minutes produces 140 minutes, missing the target by 20 minutes. Overlapping work changes the actual critical path; do not add unrelated concurrent tasks as though all are serial. RTO does not imply zero downtime, and RPO does not imply zero lost changes.

### 4.3 Transfer estimates

Use consistent units. One GiB is 1024 MiB. If an uncompressed 120 GiB backup is restored at sustained effective throughput of 80 MiB/s:

```text
120 * 1024 = 122880 MiB
122880 / 80 = 1536 s
1536 / 60 = 25.6 min
```

A separate full verification read at effective 160 MiB/s takes 768 s = 12.8 minutes. If the stages are serial, payload copy plus verification takes 38.4 minutes. This is a model, not a benchmark; small files, metadata work, encryption/decompression, storage latency, shared I/O, network and retries may dominate. If the network is quoted in decimal megabits per second, convert bits to bytes and MB to MiB before calculating. A link rate is not an achieved restore throughput. Avoid using tiny-file lab times to extrapolate a multi-terabyte recovery rate.

### 4.4 Capacity, inode and staging budget

For a simple no-deduplication estimate of seven 20 GiB full generations, budget 140 GiB. During creation of the next 20 GiB generation before any old point is expired, need 160 GiB. Add one 20 GiB test restore: 180 GiB. With an illustrative 20% extra reserve on this subtotal, budget 216 GiB, plus any unmodeled existing data and filesystem overhead. A 20% reserve *of total capacity* would instead require 180/0.8 = 225 GiB. State which definition you use.

If each generation contains 80,000 regular files, eight generations require 640,000 regular file inodes under a naive independent-copy design, plus directories and manifests; a test restore adds another 80,000. Filesystem support, hardlinks, deduplication and sparse allocation can change the actual count or allocated bytes. Check both free blocks and inode availability. `df` reports filesystem-level capacity; `du` estimates path allocation. Reflinks, sparse files, filesystem overhead, reserved blocks, quotas and compression complicate the model. An apparent-size total is not a promise that a copy fits. Avoid intentional exhaustion experiments.

## 5. Choosing destinations and protecting backups

### 5.1 Inventory and dependency planning

Start with an inventory of authoritative data, derived artifacts and reconstructable outputs. For an ML pipeline, decide whether training data, feature definitions, checkpoints, model weights, tokenizer, inference configuration, experiment metadata, code commit, package lockfiles, environment and evaluation reports are needed for a given recovery. Some caches may be cheaply regenerated; others require data, licenses or external endpoints no longer available. Exclusions require review, not guessing based on extension. Never use a full real home-directory copy as a shortcut.

For each data class record: owner; criticality; exact scope; dependencies; capture consistency method; expected size and growth; retention; RPO and RTO; location and failure domain; permitted identities; encryption and recovery key access; restore tool/version; evidence and test cadence. Separate business recovery targets from measured technical performance.

Select a destination by independently verifying device or repository identity, mount, actual free blocks, inodes, quota, availability and permissions. A directory intended to be a mounted backup volume can become an ordinary local directory if the mount is missing. Writing there can fill the root filesystem and produce a dangerously misleading success. In a real runbook, verify the expected filesystem identity or repository, not just path existence. A different mountpoint or `stat` device number is not conclusive proof of an independent physical failure domain. Do not mount or change any devices in this lesson.

### 5.2 Security and recoverability

A backup often concentrates sensitive historical information. Minimize scope and access, encrypt sensitive copies according to policy, and separate normal writer and recovery/retention administration where feasible. Protect keys and required recovery materials through approved mechanisms, with tested authorized recovery access that does not rely solely on the failed host. Backing up encrypted bytes does not automatically include key material; copying an unlocked filesystem may produce plaintext at the destination. Backup encryption and retention are not authorization substitutes. An old backup may preserve credentials that were revoked; restoration must not re-enable them. Never include actual tokens or secrets in manifests, logs or submitted evidence.

Protect backup catalogs and integrity records from modification. A read-only mode on a file owned by the backup writer is not immutability, since that owner may change the mode or replace the file through a writable parent. In production use storage-level policies and independently administered protection where appropriate. Also make sure recovery does not depend on an account, MFA device or identity provider that is itself unavailable during the incident. Use an approved emergency-access process, not bypassing controls.

Consider confidentiality and privacy retention obligations, data residency, access audits, cost of egress/retrieval, and the possibility of restoring malware or obsolete credentials. In a security incident preserve evidence and coordinate with incident owners; restore known-good data into a clean environment with restricted connectivity. A valid checksum does not certify that a historical file is safe to execute. Our fixture contains only fabricated regular files, no executable payloads.

## 6. GNU copy and verification command reference

Commands below are GNU/Linux examples; use installed `man` or `--help` as appropriate. R = read-only observation, F = changes only owned fixture. Do not copy arbitrary directories; every executable example in section 7 uses a new private workspace. In real production paths even read operations may need authorization.

| Command / option | Purpose and important behavior | Class |
|---|---|---|
| `cp SOURCE DEST` | Copy a file; may overwrite an existing destination. Existing directory changes interpretation. Check both arguments before any write. | F |
| `cp -a -- SOURCE NEW_DEST` | GNU archive mode, recursive copy with preservation attempts and no dereference of source symlinks by default. If destination exists as a directory, source basename may be placed inside it. Use a confirmed absent target. | F |
| `cp -a --reflink=never -- SOURCE NEW_DEST` | Use GNU copy without requesting a reflink. Still not a separate-device backup. Used in lab for clarity. | F |
| `cp -a -- SOURCE/. EMPTY_DIR/` | Copy contents, including hidden entries, into a directory. Avoid uncontrolled merge; verify directory is empty and safe first. | F |
| `cp -p -- FILE NEW_FILE` | GNU preserve mode, ownership and timestamps where possible; not recursive, not a complete backup policy. | F |
| `sha256sum -- FILE1 FILE2` | Produce digests and file names. File names are relative to current directory in this form. Hash bytes, not metadata. | R |
| `sha256sum -c MANIFEST` | Read and verify listed paths; success requires appropriate parsing and successful checks. Do not feed untrusted path manifests into a shell or use them outside intended scope. | R |
| `cmp -s -- FILE1 FILE2` | Byte comparison, quiet; GNU status 0 same, 1 different, 2 trouble. Capture immediately. | R |
| `stat -c '%a %u %g %Y %s' -- FILE` | Numeric mode, owner UID, GID, mtime seconds and byte length. This is a selected metadata policy, not all metadata. | R |
| `df -h .`, `df -i .` | Filesystem capacity and inode use; may not account for all applicable quota or platform constraints. | R |
| `du -sh data` | Allocation estimate for bounded directory; output depends on filesystem. | R |
| `findmnt --target .` | Identify mount containing current path; never assume this proves device independence. | R |
| `mkdir`, `mktemp -d`, `umask 077` | Establish private new fixture; never reuse unknown directory. | F |
| `rm -- FILE`, `rmdir -- DIR` | Remove exact owned known fixture files or empty directories only after inspection. No recursive deletion recipe. | F |

GNU `cp -a` is effectively `-dR --preserve=all` with reduced diagnostics for some preservation failures. It attempts to preserve relevant attributes but exact support and permission requirements vary. A normal user may not be able to reproduce arbitrary ownership or some extended attributes. ACL translation, security labels, xattrs, timestamps, special files, sparse extents and hard-link relationships need explicit policy and independent validation. Source symlinks normally remain symlinks in archive mode; the target data may be missing or unsafe when restored. Hard links within a copy can be preserved, whereas a hard link from the backup to the live source is not an independent copy. The lab intentionally restricts to two regular files with link count one and a known directory layout; it is not a general-purpose recursive backup tool. Never copy virtual filesystems or devices using this exercise.

Command return status matters. `cp` and `sha256sum` return zero for success and nonzero on failure (consult local versions). `cmp` distinguishes difference from operational error. A command after an operation overwrites `$?`, so capture it immediately or use an `if` condition. Avoid masking a failed comparison by printing an unconditional success message. GNU `cp --backup` can save a previous destination version during overwrites, but it does not implement independent backup policy, data consistency or tested retention. Do not rely on that option as your backup design. Avoid `-f`, broad recursive scope, destructive sync and overwriting existing backup generations.

## 7. Guided practical — two dated generations and verified recovery

### 7.1 Objective, tools and constraints

You will create two versions of a synthetic two-file dataset, verify both saved generations against separately captured references, simulate the original location being unavailable by selecting a new empty directory, restore the older generation and prove that its expected historical state is usable. Then introduce a mismatch only in a disposable restoration, detect it, and recover again from the untouched backup. This exercise models versioning and a recovery workflow, not independent media, authentic manifests, application-consistent database backup, cloud backup, secure erasure or crash recovery.

Required: Bash, GNU Coreutils (`cp`, `sha256sum`, `stat`, `cmp`, `mkdir`, `mktemp`, `chmod`, `touch`, `wc`, `rm`, `rmdir`), and optionally `findmnt` for mount evidence. No new package installations. Budget: two tiny text files per data version; fewer than 100 filesystem objects and less than 1 MiB of logical payload plus ordinary filesystem overhead. Allow ample free blocks and inodes for metadata; stop if limited by quota. No network, GPU, paid service or privileged operation. Use a fresh non-root dedicated Bash shell in an approved Linux-native home (not a host share or Windows-mounted path). All mutating commands below are class F only. Do not run these commands against your actual backup repository.

**Before starting:** identify the guest/host and current user using `id`; confirm home path and mount by observation; check capacity and inodes. No shared writable parents or concurrent writers. Do not run if the environment's default ACL or filesystem behavior prevents establishing a private directory. No symlinks to external paths, no arbitrary names or input supplied by another user. These are controlled examples, not security-hardened multi-user backup code. If any check fails, stop and inspect locally; do not elevate privilege or fix unrelated permissions. Keep the entire lab shell session open until cleanup. The blocks labeled G1–G8 are the guided sequence, not unrelated examples. Commands with `exit` are intended for this dedicated shell, not your normal login shell.

### 7.2 G1 — create and inspect a fresh workspace

Open a dedicated Bash shell manually (`bash`); do not enter the following block as root. Inspect the physical home and mount first and confirm it is authorized, private, Linux-native and not a host share. `findmnt` is optional; if it is missing and you cannot establish a safe boundary, use a disposable VM instead. The next block is a bounded preflight and setup. `set -e` is used in the dedicated shell to stop at unexpected command failures; expected nonzero checks below are handled explicitly in conditionals. It is not a universal error-handling guarantee.

```bash
# G1: run only after visually confirming the approved home and mount.
set -euo pipefail
[[ $(id -u) -ne 0 ]] || { printf 'Non-root only\n' >&2; exit 1; }
cd -- "$HOME"
pwd -P
df -h .
df -i .
if command -v findmnt >/dev/null 2>&1; then
    findmnt --target . -o TARGET,FSTYPE
fi
umask 077
LAB=$(mktemp -d -- "$PWD/backup-lab.XXXXXXXX")
cd -- "$LAB"
LAB=$(pwd -P)
[[ $(stat -c '%a:%u' -- .) == "700:$(id -u)" ]]
mkdir -m 700 data generations reference recovered
printf 'backup-lesson-38\n' > .lesson-marker
printf 'Fixture created in a private workspace.\n'
```

Expected (I): a new private directory with mode 0700 and four empty child directories (one for working data, one for historical generations, one for reference records, one for restorations). The marker is a local teaching convention, not an authentication mechanism. `LAB` holds the physical path; never guess it later. If `stat` differs from expectations, stop. Do not weaken a default ACL or access policy to proceed. Optional `getfacl` on the exact lab root may supplement the mode check if already installed; do not install anything just for this exercise. A mode check alone does not prove every possible access constraint.

### 7.3 G2 — capture the first generation and reference records

We use fixed illustrative UTC identifiers, not current time: `2026-01-01T000000Z` and `2026-01-02T000000Z`. They are names for the simulated recovery points. Real catalogs would record actual capture, completion, verification and source identity separately. The file list is known by design. Write exact payloads, set their intended metadata and ensure no writers are changing them. Freeze the synthetic source while capturing reference records and copying. The shell's `umask` is 077, so new manifest files are private under ordinary creation semantics. Use deterministic timestamps to make the metadata comparison reproducible.

```bash
# G2: first dated generation, under the current fresh LAB only.
[[ $(pwd -P) == "$LAB" && ! -e generations/2026-01-01T000000Z && ! -L generations/2026-01-01T000000Z ]]
printf 'id,value\n1,10\n2,20\n' > data/records.csv
printf 'schema=v1\n' > data/schema.txt
chmod 600 data/records.csv data/schema.txt
TZ=UTC touch -t 202601010000.00 -- data/records.csv data/schema.txt
(
    cd data
    sha256sum -- records.csv schema.txt
) > reference/g1.sha256
(
    cd data
    stat -c '%n|%a|%u|%g|%Y|%s' -- records.csv schema.txt
) > reference/g1.meta
cp -a --reflink=never -- data generations/2026-01-01T000000Z
printf 'First candidate copied; verification is still required.\n'
```

The source directory itself is the copy operand; the destination is an absent generation pathname under a known directory. Do not pre-create the generation pathname: that would change GNU `cp` destination semantics and could lead to nesting. Archive mode preserves the required metadata where supported. `--reflink=never` is included for predictable teaching behavior, not to prove physically independent media. The manifest is computed from the known source, not from the new copy. The metadata reference uses relative basenames, mode, UID, GID, seconds since epoch for modification time, and byte length. This scope deliberately excludes atime, ctime, directory timestamps, ACLs, extended attributes and security labels. A successful copy is still only a candidate.

Expected sizes (I): `records.csv` has **19 bytes** (`id,value` is 8 characters + newline = 9, `1,10` is 4 + newline = 5, `2,20` is 4 + newline = 5; 9 + 5 + 5 = 19); `schema.txt` has 10 bytes (`schema=v1` = 9 + newline). Total payload 29 bytes. Verify independently with `wc -c` or `stat`. The generation directory's mode should be 0700 in this fixture. File count and mode are separate from the content digest.

### 7.4 G3 — write the bounded verification program

The program is not a generic backup engine. It accepts exactly a generation selector (`g1` or `g2`) and location (`backup`, `restore`, `recovery`), maps these to fixed paths inside the lab, checks the known layout, and verifies both digest and selected metadata records. The reference files are assumed trusted and unchanged for this isolated exercise; a real manifest needs independently protected provenance. The program never reads arbitrary paths from a manifest, never writes data, and does not accept user-supplied pathnames. It computes a fresh digest using the two fixed basenames and compares the resulting manifest text. It checks that directory and regular-file entries are not symbolic links, the regular files have link count one, expected owner and mode, and the exact two-file inventory including hidden entries. It checks the parent directories in this fixed layout. A same-user attacker able to change the lab concurrently could bypass ordinary check/use sequences; do not use this script on untrusted or concurrently modified data.

```bash
# G3: write the complete verifier in the newly created lab.
[[ $(pwd -P) == "$LAB" && ! -e verify.sh && ! -L verify.sh ]]
cat > verify.sh <<'SCRIPT'
#!/usr/bin/env bash
set -u -o pipefail
export LC_ALL=C
fail() { printf 'FAIL: %s\n' "$1" >&2; exit 1; }
usage() { printf 'Usage: bash verify.sh g1|g2 backup|restore|recovery\n' >&2; exit 2; }
[[ $(id -u) -ne 0 ]] || usage
[[ $# -eq 2 ]] || usage
case "$1" in
    g1) gen=2026-01-01T000000Z ;;
    g2) gen=2026-01-02T000000Z ;;
    *) usage ;;
esac
version=$1
case "$2" in
    backup) parent=generations; target="$parent/$gen" ;;
    restore) parent=recovered; target="$parent/$version-first" ;;
    recovery) parent=recovered; target="$parent/$version-retry" ;;
    *) usage ;;
esac
[[ ${PWD##*/} == backup-lab.* ]] || usage
[[ $(pwd -P) == "$PWD" ]] || usage
[[ -f .lesson-marker && ! -L .lesson-marker ]] || usage
[[ $(stat -c '%s' -- .lesson-marker) == 17 ]] || usage
[[ $(cat -- .lesson-marker) == backup-lesson-38 ]] || usage
uid=$(id -u) || fail identity
private_dir() {
    [[ -d $1 && ! -L $1 ]] &&
    [[ $(stat -c '%a:%u' -- "$1") == "700:$uid" ]]
}
small_file() {
    local size
    [[ -f $1 && ! -L $1 ]] || return 1
    [[ $(stat -c '%a:%u:%h' -- "$1") == "600:$uid:1" ]] || return 1
    size=$(stat -c '%s' -- "$1") || return 1
    [[ $size =~ ^[0-9]+$ ]] && (( size <= 4096 ))
}
private_dir . && private_dir "$parent" && private_dir reference && private_dir "$target" || fail 'directory policy'
small_file "reference/$version.sha256" && small_file "reference/$version.meta" || fail 'reference policy'
# Include dotfiles; a second directory or unexpected name must fail.
shopt -s nullglob dotglob
entries=( "$target"/* )
[[ ${#entries[@]} -eq 2 ]] || fail 'inventory count'
for name in records.csv schema.txt; do
    small_file "$target/$name" || fail 'payload file policy'
done
# Fixed file order and relative names match the trusted reference.
actual_digest=$(cd -- "$target" && sha256sum -- records.csv schema.txt) || fail 'digest read'
actual_meta=$(cd -- "$target" && stat -c '%n|%a|%u|%g|%Y|%s' -- records.csv schema.txt) || fail 'metadata read'
expected_digest=$(cat -- "reference/$version.sha256") || fail 'reference digest read'
expected_meta=$(cat -- "reference/$version.meta") || fail 'reference metadata read'
[[ $actual_digest == "$expected_digest" ]] || fail 'content mismatch'
[[ $actual_meta == "$expected_meta" ]] || fail 'metadata mismatch'
printf 'PASS %s %s: two files, bytes and selected metadata match\n' "$version" "$2"
SCRIPT
bash -n verify.sh
bash verify.sh g1 backup
```

The marker length is 17 bytes (`backup` 6, hyphen 1, `lesson` 6, hyphen 1, `38` 2, newline 1). The script's exit conventions are local: 0 means the specified fixed-tree checks passed; 1 means a policy, read or verification failure; 2 means inadmissible invocation. A zero result is not proof of full metadata preservation, immutability, secure storage or disaster recovery. Bash command substitution removes trailing newlines, so the manifest comparisons verify the expected record contents rather than exact trailing newline formatting; file-byte digests still cover every byte of each payload. The two reference files are bounded and private, but not independently authenticated. Keep them unchanged.

Expected output (I): `PASS g1 backup: two files, bytes and selected metadata match`. Independently verify using the standard tool with the locally generated trusted manifest and the intended working directory:

```bash
# G4: standard manifest verification and known source comparison.
[[ $(pwd -P) == "$LAB" ]]
(
    cd generations/2026-01-01T000000Z
    sha256sum -c ../../reference/g1.sha256
)
cmp -s -- data/records.csv generations/2026-01-01T000000Z/records.csv
cmp -s -- data/schema.txt generations/2026-01-01T000000Z/schema.txt
stat -c '%n %a %s' -- data/records.csv data/schema.txt
```

Expected (I): both checks report OK; both comparisons succeed; the file sizes and modes match your predictions. Mark this generation as verified for the exercise's selected scope. No real immutable storage is established. `sha256sum -c` verifies listed data only; it does not reject an unexpected extra file, which is why the exact inventory check is separate.

### 7.5 G5 — create a later generation without replacing the first

Now simulate an authorized update to the synthetic working source. Keep the old reference and old backup unchanged. The new recovery point contains one changed value and a new row. The schema file is unchanged. This is an intentional modification of fabricated data, not a data-loss experiment.

```bash
# G5: new source version, separately named candidate.
[[ $(pwd -P) == "$LAB" && ! -e generations/2026-01-02T000000Z && ! -L generations/2026-01-02T000000Z ]]
printf 'id,value\n1,10\n2,25\n3,30\n' > data/records.csv
TZ=UTC touch -t 202601020000.00 -- data/records.csv
(
    cd data
    sha256sum -- records.csv schema.txt
) > reference/g2.sha256
(
    cd data
    stat -c '%n|%a|%u|%g|%Y|%s' -- records.csv schema.txt
) > reference/g2.meta
cp -a --reflink=never -- data generations/2026-01-02T000000Z
bash verify.sh g2 backup
bash verify.sh g1 backup
if cmp -s -- generations/2026-01-01T000000Z/records.csv data/records.csv; then
    printf 'Unexpected equality between historical and current records\n' >&2
    exit 1
else
    status=$?
    [[ $status -eq 1 ]] || exit 1
    printf 'Historical and current versions differ as expected\n'
fi
```

Expected (I): the newer records file is 24 bytes and the schema 10 bytes, total 34 bytes. Both generations independently pass their own manifests; the old records differ from the current source. Never compute the old reference anew from the current version, as that destroys the intended comparison. A backup's purpose may be to differ from the current source.

Rotation reasoning: imagine a retention policy of two verified daily generations. Both are presently eligible to retain. If a third candidate failed verification, neither should be retired. No automated deletion is implemented. Record this as a paper decision; in real operation protect last-known-good and any dependencies.

### 7.6 G6 — restore the old generation without using the original source

Pretend the source path is unavailable by choosing `recovered/g1-first` as the target. Leave `data` exactly where it is. The restoration reads only the historical backup and its separate reference records; do not use the current source to reconstruct old bytes. The destination must be absent. Check authorization and capacity before running. This models a logical restore to a separate path, not a physical loss of source media.

```bash
# G6: restore into a new location; measure this bounded component only.
[[ $(pwd -P) == "$LAB" && ! -e recovered/g1-first && ! -L recovered/g1-first ]]
bash verify.sh g1 backup
TIMEFORMAT='Copy + verification elapsed: %3R seconds'
time {
    cp -a --reflink=never -- generations/2026-01-01T000000Z recovered/g1-first
    bash verify.sh g1 restore
    (
        cd recovered/g1-first
        sha256sum -c ../../reference/g1.sha256
    )
}
# Independent application-level oracle: known expected dataset semantics.
printf 'id,value\n1,10\n2,20\n' | cmp -s - recovered/g1-first/records.csv
printf 'schema=v1\n' | cmp -s - recovered/g1-first/schema.txt
printf 'Restored historical dataset matches the known expected records.\n'
```

Expected (I): both payload hashes and selected metadata match g1, and the independent known-content comparisons succeed. The elapsed time printed by Bash varies by machine and load; record it as an E measurement only if you run it. This is a small local copy + verification component and excludes incident detection, provisioning, recovery identity, transfer from independent storage, application startup and cutover. It is not the RTO of a real workload. Use the known logical record values to verify usability: the old value of record 2 is 20, not the later value 25, and record 3 is absent. The independent byte oracle is derived from the original exercise specification, not regenerated from the restored files.

### 7.7 G7 — negative test and recovery from an untouched generation

Introduce a one-character semantic change only in `recovered/g1-first/records.csv`, using a same-length payload and restoring the expected mtime for a stronger test. This is a disposable restored copy, not the original data or saved backup. Confirm the target is a regular owned file in the private workspace, then verify that content checks detect the mismatch even though selected metadata can still agree. Do not perform such an exercise on important data.

```bash
# G7: deliberate mismatch only in a disposable restored file.
[[ $(pwd -P) == "$LAB" && -f recovered/g1-first/records.csv && ! -L recovered/g1-first/records.csv ]]
[[ $(stat -c '%u:%h' -- recovered/g1-first/records.csv) == "$(id -u):1" ]]
printf 'id,value\n1,10\n2,21\n' > recovered/g1-first/records.csv
TZ=UTC touch -t 202601010000.00 -- recovered/g1-first/records.csv
if bash verify.sh g1 restore; then
    printf 'Unexpected verification success; stop\n' >&2
    exit 1
else
    status=$?
    [[ $status -eq 1 ]] || exit 1
    printf 'Expected mismatch detected (status %s)\n' "$status"
fi
# Both stored generations must still pass; use a NEW target for retry.
bash verify.sh g1 backup
bash verify.sh g2 backup
[[ ! -e recovered/g1-retry && ! -L recovered/g1-retry ]]
cp -a --reflink=never -- generations/2026-01-01T000000Z recovered/g1-retry
bash verify.sh g1 recovery
printf 'id,value\n1,10\n2,20\n' | cmp -s - recovered/g1-retry/records.csv
printf 'schema=v1\n' | cmp -s - recovered/g1-retry/schema.txt
printf 'Recovery from untouched first generation verified.\n'
```

Expected (I): the altered restore reports `FAIL: content mismatch` and status 1. Both backup generations remain valid; a second independent destination passes. The first corrupted restore remains available for comparison/evidence until cleanup. This design avoids replacing a failed target and avoids altering a known-good reference. In production, quarantine a failed or suspicious restore; do not automatically use it. If a backup fails too, preserve it, consult incident ownership and select another verified recovery point or escalate; never regenerate the manifest from suspicious bytes to silence a failure.

### 7.8 G8 — evidence, inventory and exact cleanup

Before cleanup, record your own redacted output: environment versions, expected and actual modes/sizes, source and destination failure-domain limitation, g1/g2 manifest comparison, distinct historical/current content result, restore time, negative test and recovered version. Record whether cleanup succeeded separately. The following exact cleanup is for a completed guided fixture only, after visual confirmation of `LAB` and all paths. It removes only explicitly created synthetic files and empty directories. No wildcards or recursive deletion. If you performed extra independent variations, remove only those separately identified synthetic additions first. If the fixture differs, stop and inspect; do not force removal or run against another directory. In a disposable VM, discarding the known lab snapshot is an alternative after preserving non-sensitive evidence.

```bash
# G8: cleanup only the completed guided fixture, after evidence is saved.
[[ $(pwd -P) == "$LAB" && ${LAB##*/} == backup-lab.* && $(cat .lesson-marker) == backup-lesson-38 ]]
# Preflight all owned regular fixture paths before deletion.
files=(
  data/records.csv data/schema.txt
  generations/2026-01-01T000000Z/records.csv generations/2026-01-01T000000Z/schema.txt
  generations/2026-01-02T000000Z/records.csv generations/2026-01-02T000000Z/schema.txt
  recovered/g1-first/records.csv recovered/g1-first/schema.txt
  recovered/g1-retry/records.csv recovered/g1-retry/schema.txt
  reference/g1.sha256 reference/g1.meta reference/g2.sha256 reference/g2.meta
  verify.sh .lesson-marker
)
dirs=(data generations reference recovered generations/2026-01-01T000000Z generations/2026-01-02T000000Z recovered/g1-first recovered/g1-retry)
for path in "${dirs[@]}"; do
    [[ -d $path && ! -L $path && $(stat -c '%u' -- "$path") == "$(id -u)" ]] || exit 1
done
for path in "${files[@]}"; do
    [[ -f $path && ! -L $path && $(stat -c '%u:%h' -- "$path") == "$(id -u):1" ]] || exit 1
done
# Check exact tree membership including hidden entries, before any removal.
(
    shopt -s dotglob nullglob
    root_entries=( ./* )
    [[ ${#root_entries[@]} -eq 6 ]]
    for dir in data generations reference recovered generations/2026-01-01T000000Z generations/2026-01-02T000000Z recovered/g1-first recovered/g1-retry; do
        children=( "$dir"/* )
        if [[ $dir == reference ]]; then
            [[ ${#children[@]} -eq 4 ]]
        else
            [[ ${#children[@]} -eq 2 ]]
        fi
    done
)
rm -- "${files[@]}"
rmdir -- generations/2026-01-01T000000Z generations/2026-01-02T000000Z recovered/g1-first recovered/g1-retry
rmdir -- data generations reference recovered
cd -- "$HOME"
rmdir -- "$LAB"
[[ ! -e $LAB && ! -L $LAB ]]
printf 'Fixture cleanup verified.\n'
```

Expected (I): exact known files removed, empty directories removed, `LAB` no longer exists. This removes only disposable files, not production backups; it is not secure erasure, and data may remain recoverable in underlying filesystem snapshots or media. If interrupted or if a check fails, do not force cleanup. Stop and preserve the known path for controlled inspection. Exit the dedicated Bash session after finishing; the original shell environment and umask are unaffected if you used the separate shell.

## 8. Worked troubleshooting and operational recovery scenarios

Use a diagnosis sequence: authorize → identify target and version → preserve source and known-good recovery point → collect scoped observations → compare against independent expectations → identify cause → propose smallest safe correction → verify function and negative cases → document and hand off. Never change policy or delete data merely to get a green status.

### 8.1 Failure table

| Symptom | Plausible causes | Evidence to collect | Safe response |
|---|---|---|---|
| `cp` reports no space left | Blocks, inodes, quota, wrong mount, staging overhead | `df -h`, `df -i` for authorized target, expected identity, approved quota record | Stop generation; keep last verified point. Plan capacity, not uncontrolled deletion. |
| `cp` reports permission denied | Source read, directory traversal, destination create, ACL, MAC or mount restriction | `id`, `stat`, relevant scoped ACL/log evidence and owner approval | Diagnose with lessons 42/49. Do not `sudo` or relax modes indiscriminately. |
| Copy exits nonzero midway | I/O error, interrupted job, capacity issue, unsupported metadata | Exit status, bounded error log, partial inventory, repository health | Mark incomplete; retain old generations. Retry in a fresh authorized candidate. |
| Backup directory present but wrong version | Unreliable clock, naming error, rerun into existing dir, stale mount | Capture and completion records, generation ID, manifest and known-good history | Select correct point; never trust directory name alone. |
| Hash verification fails | Changed source during capture, corrupted backup, wrong reference, wrong cwd | Trusted manifest provenance, exact version, checksums and writer state | Preserve artifacts, inspect mismatch, restore another known-good point. |
| Hashes pass but a file is missing | Manifest did not include all required data | Independent expected inventory and dependency list | Mark incomplete even if verification of listed files passed. |
| Bytes match but service fails | Mode, owner, ACL, label, missing dependencies, incompatible app version, consistency issue | Metadata policy, application logs and documented restore contract | Do not cut over. Recreate authorized metadata/dependencies and retest. |
| Restore slow | Media retrieval latency, many small files, decryption, I/O contention, provisioning delay | Timings by stage and applicable resource evidence | Recalculate RTO, test realistic volume under approved conditions. |
| Latest backup potentially compromised | Attacker can alter source, backup and reference; long detection lag | Protected catalog, independently trusted records, incident timeline | Coordinate security response; isolate clean restore target; select known-good historical point. |
| Backup encrypted but cannot unlock | Lost or unavailable key, missing token/identity, service dependency | Authorized key inventory and recovery-access rehearsal record | Escalate through approved recovery process; never bypass encryption. |

### 8.2 Worked incident A — the empty mount directory (S)

A scheduled backup job writes to `/backup` on an illustrative Linux server. The expected independent volume is disconnected. The directory remains present and the job writes to the root filesystem. Later, the root filesystem fills and the job reports failure. The operator sees several directories named with timestamps and assumes there are usable independent backups.

Reasoning: path existence is not mount identity. Check the expected repository/device and mount using bounded read-only inventory, then inspect its capacity and job records. The job's new directories on root do not establish off-host durability. Stop the schedule through an authorized change process; preserve the last known-good independent point; assess and remediate the wrong destination; make a fresh verified copy only after identity and resource gates pass. Do not delete system files or mount devices blindly. Record an explicit failed job and effective recovery-point age.

### 8.3 Worked incident B — two valid file hashes, invalid combined state (S)

A writer changes a data file and associated version metadata while backup copying is in progress. The copy contains data version 7 and metadata version 8. Hashes generated after copying match the two saved files, but a reader rejects the combination. The problem is a capture consistency failure, not necessarily corruption during transport. A better design coordinates the writer, uses a stable version or supported snapshot/export, and records the version relationship. The independent functional check should test that the data and metadata correspond, not simply verify that the copied files can be read. Restore from a known coherent generation; do not change the manifest to hide the inconsistency.

### 8.4 Worked incident C — clean latest job, inadequate recovery point (S)

A malicious or erroneous transformation altered data at 10:00 Monday and remained unnoticed until Thursday at 10:00. Daily backups at midnight continued to pass technical copy checks. If the latest clean known-good point is Monday 00:00, then at Thursday discovery it is 82 hours old (three days plus ten hours). Relative to the onset of corruption it is ten hours old. Report both reference times and the precise meaning of possible loss. Later backups may be useful forensic evidence but are not automatically safe recovery points. Preserve them according to incident policy; do not overwrite or erase them. The recovery plan must decide how valid changes after Monday can be reconstructed from trustworthy records. Retention must cover delayed detection, not just yesterday's recovery point.

### 8.5 Worked incident D — apparent success, unusable model deployment (S)

A team restores a model weight file that passes SHA-256 verification, but serving fails because the tokenizer/configuration and matching runtime version were not retained. This is a scope and dependency failure. The model hash is correct; the deployment artifact set is incomplete. Inventory required components, validate a clean environment using a supported runtime and approved synthetic inference input, and check both expected success and denied access where applicable. Keep the system out of traffic until the functional and security gates pass. Record the total measured recovery duration rather than only the copy time.

## 9. Compatibility, safety and operational trade-offs

| Environment | Suitable use | Limitation or stop condition |
|---|---|---|
| Supported disposable GNU/Linux VM | Preferred for realistic filesystem observations and the tiny non-root fixture | No host shares or physical disk passthrough; use approved snapshot/backup policy |
| Native Linux private home | Same bounded fixture, after confirming authorization and capacity | Do not modify host mount, backup configuration or user accounts |
| WSL 2 Linux-native home | GNU commands may work for the synthetic fixture | Windows-mounted paths can differ in Linux permission and metadata semantics; host-backed virtual disk shares failure domains |
| Restricted container | Tiny non-root fixture if writable and private; read-only mount inventory | Overlay and quota behavior may differ; container destruction may remove writable layer; no independent backup claim |
| BSD/macOS or BusyBox-only environment | Conceptual study or use an approved GNU/Linux VM | Options such as GNU `--reflink=never` and `stat -c` may not exist; don't blindly translate syntax |
| NFS/network filesystem | Awareness only until module networking/storage topics and authorization | Identity mapping, ACLs, network errors, metadata semantics and remote availability vary; do not connect a real share |
| No authorized suitable environment | Paper calculations, simulate outputs, design a runbook | Live copy/restore and metadata competencies stay pending |

Cost and reliability are linked. More frequent backups reduce the potential loss interval when capture and verification succeed, but consume resources and increase storage/catalog load. Compression may save space or transfer time but costs CPU and may yield little on already compressed data. Deduplication may save storage but adds recovery dependencies and trust considerations. Faster local storage may improve RTO but offers limited failure-domain independence. Offsite archival media may be cheaper to store yet slower to retrieve. Encryption protects confidentiality against defined threats but adds key-recovery requirements. Estimate from measured representative workload evidence, not a universal performance ranking.

A production backup schedule needs bounded concurrency, sufficient time windows, overlap prevention, alerting on missed or failed jobs, stable capture semantics and tested recovery. Reuse cron and timer knowledge; do not install a live scheduled backup in this lesson. Automating an unsafe command makes it unsafe repeatedly. Never implement retention by unreviewed age-based recursive deletion. Treat retention and actual restore testing as first-class operations, not optional cleanup.

## 10. Applications across engineering disciplines

| Discipline | Example of what must recover | Independent verification and trade-off |
|---|---|---|
| Software engineering / backend | Release artifacts, code revision, schema migrations and configuration | Rebuild or deploy approved version; ensure data/schema compatibility; distinguish source control from database backup |
| Data engineering | Raw authoritative datasets, ingestion offsets, transforms and lineage | Check record counts, schema and partition/version mapping; reproducibility versus capture cost |
| DevOps / SRE / platform | Infrastructure configuration, state and critical service data | Restore into clean environment; verify dependencies, access and service health; keep protected copies independent of primary admin |
| ML / DL engineering | Training inputs, model checkpoints, tokenizer, optimizer state, random seed and environment | Resume or load approved checkpoint with matching metadata; weigh recompute cost against retention |
| MLOps / GenAI | Registry metadata, evaluation datasets, prompts/configs, embedding/index versions and model artifacts | Validate consistent versions and expected inference/retrieval behavior; don't include provider tokens in backups |
| AI infrastructure | Workload definitions and checkpoint stores | Verify accelerator/runtime compatibility after recovery; limit I/O interference with training |
| Cloud and distributed systems | Multi-component data and configuration, application-supported export and replication state | Check cross-component consistency and access; account for region, identity and key dependencies |
| Solution engineering | Customer-owned recovery objectives and runbooks | Demonstrate scope and evidence against agreed acceptance criteria, report residual risk honestly |

For each example identify whether a component is reproducible, irreplaceable or regulated. A backup of one component is not an assurance that the complete workload is recoverable. Do not perform these advanced workloads in this foundation lesson; use the reasoning to prepare for later projects.

## 11. Independent exercises (attempt before reviewing with a mentor)

Do not copy the guided solution mechanically. Use a fresh synthetic workspace for practical variations; apply the same preflight and cleanup policy. No real data, privileges, devices or destructive experiments. These tasks intentionally do not supply full solutions.

### Foundation

1. Explain in your own words the difference between a copy and a verified recovery point. Name at least four independent properties a backup needs.
2. Draw a disk/host/site failure-domain diagram for a source, two same-disk copies and one separately administered remote copy. Identify which failures affect each.
3. Explain why RAID, a snapshot and replication can be valuable but not sufficient for backup. Give one event each does not necessarily protect against.
4. Given three total copies on the same laptop, assess the 3-2-1 heuristic and identify the missing protections.
5. Describe why `cp -a SOURCE DEST` can produce different directory layouts depending on whether DEST exists. Explain a safe absent-target precondition.
6. Explain why an expected inventory and byte-digest manifest are separate from file metadata and application correctness.

### Intermediate

7. A verified point was captured at 02:00, completed at 02:40, and the incident occurred at 11:30. Calculate recovery-point age and gap against a six-hour RPO. Explain why completion time is not capture time.
8. A recovery takes 9 minutes detection, 21 minutes access/provisioning, 62 minutes restore, 14 minutes verification and 18 minutes application checks, all serial. Calculate total and compare with a two-hour target. Identify assumptions.
9. Model a 60 GiB Sunday full plus three days of distinct 8 GiB changes for full, incremental and differential retention. List each dependency chain for restoring day three. Consider missing day-two incremental.
10. Estimate peak capacity for five 12 GiB full generations, one in-progress candidate, one test restore and 15% extra reserve. Explain allocated space and inode caveats.
11. Design a paper rotation plan that retains seven daily and four weekly points without retiring the last verified copy. Include a failed latest run and a hold.
12. Independently create a two-file synthetic dataset, capture a reference and backup, change the working version, then restore the first version into a new location. Use independent expected values, not a newly calculated reference from the restored copy.

### Advanced within the lesson's scope

13. In a fresh copy of the guided fixture, test the verifier with an unexpected hidden extra file, missing file, or changed mode in a disposable restore (one condition at a time). Predict exit status, retain evidence, then restore a new verified target. Do not alter backup/reference files.
14. Plan an application-consistent capture for a fictional pipeline producing data and matching metadata. Specify capture boundary, versions, dependencies, manifest trust and functional check without deploying the pipeline.
15. Explain how a same-account ransomware incident could invalidate both backups and expected digest records. Propose protected retention and recovery access with no new software or real credentials.
16. Given a copy job that passed but restored content is incomplete, construct a hypothesis tree including wrong capture scope, incorrect working directory, untrusted manifest, and unavailable independent media. Define discriminating tests.
17. Write a recovery runbook for a synthetic model artifact set: target identity, scope, RPO/RTO, known-good selection, restore, positive/negative tests and cutover decision. Include at least two stop conditions and a rollback plan.
18. Defend the limits of the guided evidence without notes. Explain what live evidence would be needed to claim resilience to device loss, site loss, key loss, compromised credentials, and actual workload recovery objectives.

## 12. Evidence, acceptance and mastery verification

### 12.1 Evidence record template

| Field | Your entry |
|---|---|
| Lesson / date / environment | Distribution, kernel, Bash and Coreutils versions; authorized non-root context; redact identity/path |
| Boundary and prerequisites | Private Linux-native workspace; capacity and inode checks; no host share; source quiescent |
| Capture scope | Two known files, required version, capture/completion/verification distinction |
| Independent oracle | Expected inventory, original-source digest and selected metadata reference, known content |
| Expected and actual results | Both generation checks, old/current difference, restore checks, elapsed copy + verify time |
| Negative evidence | Which disposable restore changed, expected vs observed failure status and reason |
| Recovery evidence | New target, verified known-good version, independent functional/byte comparison |
| Security and resource evidence | No real secrets, no root, no uncontrolled writes, no backup deletion, same-device limitation |
| Cleanup and discrepancies | Actual cleanup status, any failure, unresolved verification and reviewer |
| Evidence class and progression | D/I/S/E/P, actual observation separate from illustration; mastery decision and remediation |

### 12.2 Proposed lesson-level acceptance gates

These are proposed teaching gates, not new mandatory numerical curriculum thresholds. Assess each independently. Reading is not mastery.

| Gate | Required evidence for demonstrated competency |
|---|---|
| Conceptual | Explain backup versus mirror/snapshot/RAID; reason about failure domains and consistency |
| Quantitative | Correct RPO/RTO, strategy capacity and transfer calculations with units and assumptions |
| Safe execution | Authorized non-root private fixture, bounded source/destination, no overwrites of generations or original-data deletion |
| Historical recovery | Two different retained versions, older version restored to fresh target with reference captured before copy |
| Integrity and completeness | Independent inventory, two content checks, selected metadata agreement and known application-like content expectation |
| Negative and recovery | Detect a deliberate mismatch in disposable restore, protect good backup, retry in new path, verify restoration |
| Security and judgment | Explain reference trust, backup access, encryption/key recovery, policy-based retention and limits of same-disk copies |
| Independent demonstration | Complete a variation unaided, capture evidence and explain discrepancies rather than follow an answer key |
| Cleanup | Only owned synthetic files removed, no unexpected objects or external state changes; record any incomplete cleanup |

A failed mandatory safety gate stops practical execution. A mismatch must remain recorded until explained and resolved; do not overwrite evidence with an unconditional pass. If the environment cannot meet the required assumptions, use paper exercises and mark corresponding live competency P. Demonstrated local synthetic restoration is not demonstrated independent-media disaster recovery or application-specific RTO. Real backup and restore verification must be authorized, representative and use appropriate protected storage and workload-specific validation.

### 12.3 Self-check before proceeding

Without notes, answer: What is the difference between a backup's capture time and its verified completion time? Why can an intact manifest describe an incomplete backup? Why do two local paths not prove separate failure domains? What prevents retirement of a last known-good generation? Why are integrity and functional acceptance separate? How would you respond if a restore failed with valid hashes but wrong ownership? If you cannot explain these clearly, repeat the relevant theory and independent exercise before proceeding. Retrieve review evidence from the stage overview and apply the established mastery process; do not claim an unconditional pass based only on the examples.

## 13. Consolidation and curriculum integration

A reliable backup strategy combines known scope, consistent capture, versioned retention, protected destinations, trustworthy metadata and independent restoration tests. Copies and snapshots are mechanisms; recoverability is an outcome requiring evidence. RPO expresses required recoverable state, RTO expresses required recovery duration; the actual age and actual recovery duration must be measured within explicit scope. `cp -a` can preserve many filesystem attributes where supported but does not provide completeness, independent media, application consistency, authentication or durable commit by itself. A successful restore should be judged by expected inventory, bytes, required metadata and usability, with both positive and negative tests. Stop when authorization, target identity, integrity, consistency or safe recovery is unresolved.

Next: [39 — rsync local backups, dry-run and exclude](39-rsync-local-backups-dry-run-and-exclude.md). Reuse this lesson's destination and integrity contract; the next lesson owns synchronization semantics, dry runs and filtering. Later [Lab 08](../Labs/08-backup-and-restore-drill-in-sandbox.md) and [Project 03](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) integrate backup, archives, rsync, metadata, recovery documentation and independent acceptance. This lesson also supports [safe boot and maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) and the high-impact storage lessons, where a verified independent backup and authorized recovery plan are prerequisites. The local fixture is not permission to carry out those operations on your primary machine.
