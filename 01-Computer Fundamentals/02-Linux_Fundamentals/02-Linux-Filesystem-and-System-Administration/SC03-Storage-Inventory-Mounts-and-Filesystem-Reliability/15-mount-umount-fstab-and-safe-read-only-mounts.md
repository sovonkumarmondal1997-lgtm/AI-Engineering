# 15 — mount, umount, fstab and safe read-only mounts

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 15 · **Scheduled file:** 15/70  
**Suggested duration:** 3–4 active hours, plus supervised guest time (proposed).  
**Scope:** mount relationships, controlled configuration validation, safe attachment and detachment of a pre-provisioned scratch filesystem. No formatting, partitioning, repair, host mount changes or host fstab editing.

## 1. Purpose and learning outcomes

An ML training job writes a checkpoint into `/mnt/modelstore`. The intended volume has not mounted. The directory exists anyway, so the job writes into the root filesystem. Hours later the root filesystem becomes full. An administrator attaches the intended filesystem and the original checkpoints appear to disappear. Neither the pathname nor a successful write proved the intended storage was in use. Attaching the new filesystem hid the original directory contents; it did not automatically migrate them.

Lesson 13 established how to measure storage consumption; Lesson 14 established how to identify a storage object and reconcile it with its mount. This lesson establishes how attachment works, how to reason about read-only behavior, how configuration affects later boots, and how to detach a filesystem without treating a busy error as permission to bypass safety.

By the end, you must be able to:

- Explain VFS mount relationships, mount points, namespaces, obscured files and multiple views of one filesystem.
- Separate temporary mount state, persistent configuration, filesystem identity and device write protection.
- Interpret `mount`, `umount`, `findmnt` and the six fields of fstab, including UUID references, boot ordering and failure behavior.
- Choose least-privilege mount options based on an authorized workload and explain their limitations.
- Explain why `ro` is not proof of zero writes to underlying storage, including ext4 journal recovery and the risks of skipping it.
- Validate a private candidate mount table, interpret warnings as well as status, independently corroborate active mount state and preserve a rollback path.
- Plan and, in an admitted guest only, demonstrate a scratch read-only mount, controlled busy-unmount diagnosis, normal unmount and recovery verification.
- Produce an evidence-backed mount handoff report without exposing real storage identifiers or credentials.

## 2. Prerequisites, progression and operational admission

| Retrieve prior learning | Required ability |
|---|---|
| [Lesson 01 — filesystem hierarchy](../SC01-Filesystem-Architecture-and-File-Search/01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) | Explain paths, root, `/mnt`, `/etc` and `/proc`. |
| [Lesson 02 — virtual filesystems](../SC01-Filesystem-Architecture-and-File-Search/02-proc-sys-dev-and-virtual-filesystems.md) | Distinguish procfs, sysfs and device nodes. |
| [Lesson 03 — inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Explain open references and path resolution. |
| [Lesson 06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Distinguish access bits from mount restrictions. |
| [Lesson 10 — privilege management](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Apply authorization, scoped delegation and independent validation. |
| [Lesson 13 — capacity](13-df-du-filesystem-capacity-and-inode-usage.md) | Interpret filesystem-level capacity; distinguish `df` and `du`. |
| [Lesson 14 — inventory](14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Reconcile source identity, type, exact target and containing mount. |
| [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Read the backup concepts before privileged storage changes; independently recover configuration and data. |

Retrieve Stage 0 persistent storage and virtualization, and Module 01 quoting, command status and paths. Lesson 38 is scheduled later; the following safety preview is required now, not a replacement for its full material. If that lesson is not available, complete the non-root investigation only; before any privileged extension, have the mentor verify the backup/restore prerequisite using approved equivalent material and a demonstrated restore.

### 2.1 Safety preview: backup, snapshot and recovery

An independent backup is a recoverable version of required data plus metadata, a manifest and a tested restore procedure in an appropriate failure domain. A VM snapshot is a point-in-time rollback mechanism; it can share the same failure domain and may omit separately attached disks. Neither a second filename on the same filesystem nor a snapshot alone establishes independent recoverability. Establish a recovery point before changing any storage state. Preserve the original configuration including owner/mode and any required ACLs or labels. Verify the backup by recovering to an alternate safe location and comparing content and metadata. Obtain console access independent of network and mount-dependent authentication; agree on recovery owner, stop conditions, recovery-time objective (RTO) and acceptable data-loss window (RPO). Do not discard newer writes by reverting a snapshot without assessing their impact. Full backup mechanics belong to Lesson 38.

### 2.2 Safety categories and evidence

- **R — observation:** installed utility help and scoped mount metadata; read an authorized, redacted fstab only. Observation may still encounter unavailable storage or disclose sensitive metadata.
- **F — fixture-only:** ordinary private files/directories, synthetic mount-table candidates, check-only validation of those candidates. No device operands in this guided exercise, no activation. A checker may inspect target metadata, so use only trusted, locally controlled candidates.
- **V — authorized disposable guest only:** instructor-controlled attach of one known clean scratch filesystem, verify, normal detach; optional reviewed guest-only persistence test after proven recovery. Follow the full admission contract in §10.
- **H — prohibited here:** mounting/unmounting on the primary system, host shares or passed-through disks, raw device writes, creating/formatting a filesystem, changing block read-only state, modifying host fstab, global `mount -a`, recursive/force/lazy unmount, repairing a filesystem, journal-replay experiments, disabling protections or escalating after a denial. Do not change namespaces or mount propagation settings as a workaround. Do not use `mount --fake` or `umount --fake` as a safe checker; behavior and bookkeeping vary.

No privileged container, physical disk attachment, cloud resource or GPU is necessary. Do not use production, actual personal datasets, credentials, remote share passwords or unknown device paths. Permission to use a shell is not authorization to mutate storage. A namespace is not an independent failure domain. Abort if authorization, identity, storage state or recovery evidence is missing.

Evidence labels: **D** documented; **I** illustrative; **S** synthetic; **E** actual execution; **P** pending. Record exact command form, sanitized operands, version, environment, timestamp, exit status, expected/actual observation, limitations and corrective action. Do not publish raw mount options (overlay paths, remote addresses or secrets), serials, UUIDs, account paths, mount IDs or host identifiers; alias them consistently. Evidence in this lesson is not a claim that the learner has executed anything.

### 2.3 Learning method

Read §§3–8, draw the architecture without notes, predict the outputs before running §9, compare with local manuals (`man mount`, `man umount`, `man fstab`, `man findmnt`), and record actual statuses. Perform §10 only after explicit guest admission. Finish independent exercises and oral defense; do not advance on conceptual confidence alone.

## 3. How mounting works internally

### 3.1 Filesystem attachment, not a copy

A filesystem is a data/metadata organization interpreted by a filesystem driver. A mount attaches a filesystem root (or subtree) to a location in the process's pathname hierarchy. A directory is only a potential attachment point until that relationship is created. Mounting does not format media, copy files into that directory, increase underlying disk size or transfer ownership. A partition may exist without a filesystem; a filesystem may exist without a mount. Virtual filesystems such as procfs and tmpfs do not require an ordinary disk partition. Network filesystem mounts can refer to a server export rather than a local block device.

When pathname lookup crosses a mounted directory, the VFS resolves subsequent path components relative to the attached filesystem root/subtree. The mount object represents attachment and per-mount flags; the superblock is an in-kernel filesystem instance and tracks filesystem-wide state. Dentries and inodes represent names and objects (Lesson 03). A single filesystem can have several mount views. Do not assume mount count equals disk count. The VFS resolves the mount first, then performs the applicable filesystem access checks for a requested operation. Parent directory search, DAC, ACLs, mount restrictions, capabilities, mandatory policy and filesystem/server semantics all matter.

### 3.2 Obscured names (I)

```text
BEFORE                          AFTER attaching FS-DATA
FS-ROOT                         FS-ROOT
  /mnt/modelstore/                /mnt/modelstore/  [mount crossing]
     root-note.txt                  |   hidden underlying directory
                                    v
                                 FS-DATA root
                                    model.bin
AFTER ordinary unmount: original root-note.txt is visible again.
```

Existing contents beneath a mount point are obscured, not erased. Open references established before a mount may continue referring to the original object; do not use this as a recovery shortcut. Never mount over a nonempty path as a fix for a missing volume. Stop the workload, preserve the underlying data, arrange a separate approved recovery location and check both directory identity and filesystem identity. The guest exercise uses an empty target. Obscuration is a diagram/paper exercise, not a reason to create a risky live overmount.

**Worked example 1 (I):** root has 30 GiB total and 20 GiB used. A missing dataset volume allows a job to write 6 GiB of checkpoints to an ordinary root directory. Ignoring metadata/reserves, root use becomes 26 GiB and 4 GiB remain. Mounting a separate 100 GiB filesystem there does not subtract those 6 GiB from root; root still holds the files. `df -h /mnt/modelstore` now observes the attached filesystem, not the root allocation hidden beneath it. These numbers are simplified, not measurements. Use an independent backup and authorized recovery plan; do not blindly remove the hidden data or force an unmount of an active training job.

### 3.3 Mount namespaces and two layers of options

```text
process A, mount namespace A                 process B, namespace B
/data -> mount A (VFS ro)                    /data -> mount B (VFS rw)
             \                                  /
              +--- filesystem superblock (rw) --+
                             |
                      backing storage
```

This is an illustrative read-only bind-view case; namespace separation does not guarantee independent media, and shared mount propagation can transmit attachment events between namespaces. A bind mount exposes an existing subtree at another path, not a copy. A read-only bind can prohibit writes through that view while another view remains writable. Some historical bind-plus-remount flows are non-atomic. No bind or remount operation is required in this lesson. A mount namespace controls the visible attachment topology for a process; a container may see a different root and options from its host. Do not create a namespace or privileged container to bypass restrictions.

On Linux, `/proc/self/mountinfo` exposes the reading process's mount namespace, with mount ID, parent ID, device pair, root within filesystem, mount point, per-mount flags, optional propagation fields, then `-` followed by filesystem type, source and superblock options. IDs can be reused. `findmnt --kernel` normally reads mountinfo; `VFS-OPTIONS` and `FS-OPTIONS` help distinguish layers. Older versions may not support all columns. A mount ID is not a persistent disk identity. `st_dev` or MAJ:MIN alone cannot distinguish multiple bind views of the same filesystem; use the mount ID plus exact target and current namespace. See Lesson 14 for scope and identity limitations.

## 4. Temporary mounts, persistent configuration and mount commands

### 4.1 Conceptual lifecycle

```text
Authorize -> inventory source and exact target -> backup & recovery gate
   -> select filesystem/options -> attach -> verify identity and read behavior
   -> allow workload only after readiness check -> quiesce and release holders
   -> normal unmount -> verify absence and retained data -> record / rollback
```

A temporary mount usually exists until ordinary detach or shutdown of that mount namespace. It does not inherently create an fstab entry. A persistent mount configuration is desired state used by tools or boot/service managers, not proof of actual attachment. Editing fstab does not instantly remount an existing filesystem. Runtime state can diverge from configuration because the device is absent, an option changed, a mount failed or a service operates in another namespace. A successful attach is not proof of a successful future boot.

### 4.2 Command reference

The following table is reference syntax, not a command sequence. Uppercase operands are explanatory placeholders, never guessed device paths. R commands must remain scoped. V forms require §10 admission and instructor substitution with verified operands; do not paste them on a primary system.

| Syntax | Purpose and operands | Class / result |
|---|---|---|
| `mount --version`, `umount --help` | Local implementation/version or option reference | R; no mount mutation |
| `mount` with no arguments | Traditional mounted-filesystem listing; may expose full options | R; prefer explicit `findmnt` columns |
| `findmnt --target PATH -o TARGET,FSTYPE` | Containing mount of an existing path | R; status 0 match; 1 no match or error |
| `findmnt --mountpoint DIR -o TARGET,FSTYPE` | Match exact mountpoint, not ancestor | R; inspect status and diagnostic |
| `findmnt --kernel --mountpoint DIR -o TARGET,VFS-OPTIONS,FS-OPTIONS` | Active layer options | R; inspect privately and redact |
| `findmnt --fstab --tab-file FILE -o SOURCE,TARGET,FSTYPE,OPTIONS` | Candidate table entries, not active mounts | F; status alone not sufficient validation |
| `findmnt --verify --verbose --tab-file FILE` | Candidate table parsability/usability checks | F; review every warning and error |
| `mount -t TYPE -o OPTIONS DEVICE DIR` | Request filesystem attach at approved target; comma-separated option tokens | V; source/type/target and options must be independently verified |
| `mount -o ro DEVICE DIR` | Request read-only mount; filesystem-specific restrictions and no-write review required | V; `ro` is not evidence of no lower-layer writes |
| `mount DIR` | Resolve the target using applicable configuration | V; may use fstab options; never on unreviewed config |
| `umount DIR` | Request normal detach of exact mounted target | V; busy or error is a stop condition |
| `mount -a` | Requests mounting applicable fstab entries, except `noauto` and other exclusions | H here; not syntax validation |
| `mount -o remount,...` | Request changing existing mount flags; option semantics depend on form/version | H here; can change live service behavior |
| `umount -f`, `umount -l`, recursive/all forms | Force, detach lazily, or operate across many mounts | H here; not safe busy-error fixes |

Use both device and target in the approved temporary mount so the attachment is explicit. On typical privileged util-linux invocations providing both operands avoids using fstab by default, but options-source policies and non-root fstab-based delegation can change that behavior. If an administrator explicitly permits examining the existing local table, `findmnt --fstab -o TARGET,FSTYPE` is a limited configuration view (not a runtime view); redact sensitive target names and do not publish the entire fstab or its options. This optional observation is not required for the private lab. A single operand may resolve from configuration; `-o` option merging can change effective flags. Read the installed man page; do not assume flag order or default options. `mount -r` is equivalent to `-o ro`; `-w` requests read-write. `umount` is spelled without the first n in unmount. Normal exit status zero is a necessary but insufficient check: verify exact target, source, type, flags and expected file data, not only the command's success. Do not assume a nonzero mount exit implies no side effects; inspect state and stop. `mount` can return composite status values and helper-specific results; consult the local manual rather than assuming status 1 means one particular problem. `findmnt` is an observation tool, not a grant of authorization.

### 4.3 Privilege requirements

A normal system-wide block-filesystem mount generally needs appropriate administrative authorization and `CAP_SYS_ADMIN` in the relevant namespace, plus appropriate device/driver access. UID 0 in a restricted container may lack those rights. Specific fstab `user`/`users` entries and userspace filesystem tooling can allow constrained non-root mounts; those are configured delegations, not permission to mount arbitrary media. `user` conventionally allows the invoking user to mount and that user to unmount; `users` permits other users to unmount as well. Their implied security options can be overridden by later options; avoid teaching broad delegation by example. Lesson 10 governs supervised privilege use. No privilege escalation is part of §9.

## 5. Read-only, read-write and mount security options

| Option | Meaning | Trade-off / limitation |
|---|---|---|
| `ro` | Requests read-only access in the selected mount/filesystem context | Not a forensic no-write guarantee; alternate views and recovery can matter. |
| `rw` | Requests read-write | Still subject to permissions, ACL, server/storage restrictions and errors. |
| `nosuid` | Suppresses set-ID and file-capability privilege effects from execution through that mount on Linux | Not a general privilege sandbox; other mechanisms still exist. |
| `nodev` | Do not interpret device-special files on this mount as devices | Does not prevent access to devices through other paths. |
| `noexec` | Restrict direct execution from this mount | Not a complete code-execution boundary; interpreters can read permitted data and execute it as code. Do not test bypasses. |
| `relatime`, `noatime` | Reduce or control access-time updates | Can affect applications relying on access timestamps; not proof of zero writes. |
| `sync`, `async` | Request synchronous/asynchronous filesystem I/O policy where supported | Performance and durability behavior depends on filesystem, application and storage; see Lesson 18. |
| `defaults` | Use conventional defaults as interpreted by kernel/filesystem/tools | Not a secure baseline for all workloads; actual options vary. |
| `noauto` | Exclude ordinary automatic mounting via `mount -a` | Explicit mounting remains possible; systemd automount behavior needs separate review. |
| `nofail` | Treat missing/failing mount as less fatal according to relevant tools/boot manager | Workload may start without intended storage; not an application readiness check. |
| `noload` (ext3/ext4) | Skip loading/replaying the journal | Can expose inconsistent state after an unclean shutdown; not a generic mount option. |

`ro`, `nosuid`, `nodev` and `noexec` combine useful restrictions for trusted, read-only data/model stores when compatible with workload. They do not authenticate the contents, establish their integrity or replace application sandboxing. Do not apply defaults or hardening flags indiscriminately to a root filesystem, package volume or executable workload. Use an authorized requirement matrix, consult exact filesystem and tool versions, and test read, expected denial, and application health.

### 5.1 Why read-only does not mean no underlying writes

```text
Application write through /data     -> VFS ro check -> ordinarily denied
Another mount view of same FS       -> may still be writable
Filesystem mount/recovery path      -> driver may update journal/metadata
Storage controller / device policy  -> separate write-protection boundary
```

A journal records changes needed to restore filesystem consistency after interruptions. Ext4 can replay a dirty journal even when requested `ro`. The recovery writes are below the application-facing read-only interface. The documented ext4 `ro,noload` combination suppresses journal loading/replay; skipping required recovery can expose an inconsistent filesystem, so do not use it to assert integrity. Other filesystem types have different recovery and read-only requirements. An untrusted or damaged filesystem can also be a kernel attack surface. Do not mount an unknown image on your primary system.

For strict evidence preservation, stop and use an approved forensic workflow: trustworthy hardware/hypervisor/storage-layer write protection or a verified protected acquisition, independent copies and integrity verification, correct filesystem-specific no-recovery options, and a qualified reviewer. A kernel block-device read-only flag or a reported `RO=1` is useful evidence of a local policy, not proof that every writer, alias, lower layer, external host or controller is blocked. Do not change it in this lesson. Never intentionally create a dirty journal or recover an original evidence device. A byte hash before and after a controlled image operation could corroborate content equality at sampled times but cannot prove that no writes occurred between samples. The learner's authorized guest mount uses only a known clean disposable filesystem and a reviewed no-write policy; even then distinguish read-only access from forensic guarantees.

**Worked example 2 (I):** A dataset is mounted read-only into a training container but writable into the host's maintenance process. The training process cannot ordinarily open a new output file on its read-only mount; the maintenance process may modify the dataset through its writable mount. The dataset is not immutable across the system. A read-only view plus a verified content manifest, immutable version or storage-level write protection may be required depending on threat model. Do not assume `noexec` makes unsafe serialized model data trustworthy.

## 6. `/etc/fstab` — persistent mount intent

### 6.1 Anatomy of a record

The conventional text file contains whitespace-separated fields, comments beginning with `#` and blank lines. The six fields describe desired state. Fields containing spaces or tabs use the format's escaped representations (`\040`, `\011`), even if visually quoted; shell quoting and fstab escaping are different layers. Use trusted static configuration; never build it from untrusted strings without a proper encoder. The final two fields can have documented defaults when omitted; write all six explicitly for this curriculum. The file is read by several tools, not just `mount`.

Illustrative only — not a valid real UUID and not a candidate to install:

```text
# source        target         type   options          dump pass
UUID=LAB-UUID   /mnt/labdata   ext4   defaults,nofail   0    2
```

| Field | Standard name | Example | Meaning |
|---|---|---|---|
| 1 | `fs_spec` | `UUID=LAB-UUID` | Source specification; a filesystem ID, device path, pseudo source, network source or supported image form. |
| 2 | `fs_file` | `/mnt/labdata` | Target attachment path; swap uses a special value such as `none`. |
| 3 | `fs_vfstype` | `ext4` | Filesystem type; type-specific driver and options must match. |
| 4 | `fs_mntops` | `defaults,nofail` | Comma-separated flags and options, including userspace/boot-manager-specific entries. |
| 5 | `fs_freq` | `0` | Historical dump scheduling flag; zero disables consideration by dump. Not a modern backup policy. |
| 6 | `fs_passno` | `2` | Conventional filesystem check ordering/enabling; zero means do not request this boot-time check, root traditionally 1, others 2 when appropriate. |

The sixth field is not a mount priority, retry count or a universal filesystem repair prescription. systemd's fstab generator treats the pass number largely as a Boolean for enabling checks, with root checked before others; exact dependencies and check tooling vary. Choose according to the filesystem and distro, never request automated repairs in this lesson. A filesystem that needs no conventional fsck may use 0. Swap, NFS, tmpfs and other non-disk mount entries need not follow ext4 conventions.

### 6.2 Source selection and target policy

Retrieve Lesson 14 rather than confusing `UUID` (format-level identity) with `PARTUUID` (partition identity). Device paths like `/dev/sdb1` can change across boot or attachment order. UUID tags often improve resilience to renaming, but cloning or reformatting changes the assumptions: clones can share UUIDs, labels can collide, UUIDs can be changed, and a correct UUID still does not prove a physical device is authorized. Confirm hypervisor attachment, size, topology, signature type, identifier uniqueness, unused state, target ownership and authorization. Never fill in a guessed placeholder. Confirm a mountpoint is an empty, dedicated non-symlink directory, not a service's existing path, not a nested mount, not a system directory. Verify absence of an exact existing mount and submounts; `findmnt --target` alone is not enough. Protect the directory beneath a required volume against fallback writes by the service identity; ensure correct ownership and permissions on the actual mounted filesystem. Do not change a live mountpoint's permissions to fix a missing disk.

### 6.3 Examples, all illustrative

```text
UUID=LAB-UUID /mnt/labdata ext4 defaults,nofail 0 2
UUID=LAB-RO-UUID /mnt/modelstore ext4 ro,nodev,nosuid,noexec,noauto 0 0
UUID=LAB-SPACE-UUID /mnt/model\040store ext4 ro,noauto 0 0
```

These are not deployment-ready records. The second uses explicit manual activation and disables conventional boot checks for an illustrative clean read-only scratch volume; do not generalize pass 0 or copy its flags to a real volume without filesystem-specific review. The third illustrates escaped whitespace only. A real UUID, matching filesystem and approved target are required for meaningful device-based validation. For safe check-only practice §9 uses a pseudo-filesystem with no block-device reference, never mounts it, and creates no real fstab entry. It does not validate a real ext4 device or boot flow.

## 7. Boot availability, validation and rollback

### 7.1 Boot and application failure chains

On systemd-based Linux distributions, a generator translates many fstab records into mount units and dependencies. A required unavailable filesystem can delay startup, fail dependencies or cause emergency-mode behavior, depending on configuration. `nofail` can make the mount wanted rather than required by the relevant target and alter ordering. `noauto` can omit ordinary automatic activation. `x-systemd.automount` changes when a mount is triggered; accessing the path may initiate work or wait. `x-systemd.device-timeout=` and `x-systemd.mount-timeout=` affect appropriate wait limits when supported. These are systemd-specific; do not paste them into every distro or use short timeouts as a substitute for actual recovery planning. Boot ordering and service dependencies differ from classic init, containers and WSL. After an approved fstab change, a systemd installation generally needs `systemctl daemon-reload` to regenerate/reload units; this is a guest-only policy operation here and does not itself prove a mount succeeds. Full service management is downstream.

**Worked example 3 (I):** optional volume configured with `nofail`, boot completes but dataset is absent. A service writes 3 GiB/hour for four hours to the root directory: 12 GiB of fallback growth before overhead. If initial free root capacity was 10 GiB, exhaustion can occur in about 10/3 = 3.33 hours under the constant-rate assumption, before four hours. Solution: enforce a readiness condition that checks expected mount identity, target, mode and manifest before allowing the workload to write. On systemd, a service dependency such as `RequiresMountsFor=` may assist ordering, but still validate actual volume identity and application requirements. Prefer fail-closed behavior for required model stores. A noncritical optional archive may tolerate delayed availability, if explicitly designed for it. Do not equate boot success with application success.

### 7.2 Candidate validation pipeline

```text
Preserve original + prove restore -> draft private candidate -> review six fields
 -> verify target/identity/flags -> findmnt --verify on candidate -> inspect diagnostics
 -> independent reviewer -> one authorized guest mount test -> normal unmount
 -> optional guest deployment and reboot test -> recover / verify rollback
```

`findmnt --verify --tab-file FILE` checks parsability/usability on the installed implementation. It is not a formal proof that all mount options work, a full security review, a future boot test, a filesystem integrity test or actual authorization. Warnings can occur with exit 0. Nonzero, parse error, signal termination, unexpected output or any unresolved warning is a failed admission gate. Check candidate hash/content before and after validation; do not install a candidate from an automatic success path. Do not pass unknown/untrusted configurations to the parser. In particular, severely malformed input can expose tool bugs; use the installed version and locally controlled valid field structure, capture errors, and stop on unexpected termination. Do not use `mount -a`, real `mount`, `--fake` or reboot to discover syntax errors.

Candidate review checklist: exact original and intended diff; trusted source reference; unique target; correct type; comma-separated option syntax and no contradictory flags; proper escaping; expected dump/pass fields; independently verified IDs; filesystem-specific recovery decision; boot-manager semantics; least-privilege workload; independent backup, console and recovery owner. Scope checks to a private file. Checking a candidate is not editing `/etc/fstab`.

### 7.3 Recovery requirements (guest only)

Before any authorized persistent test, preserve exact guest fstab separately (content plus owner, mode, ACL/label if relevant); verify checksum and restored alternate copy. Create a tested guest checkpoint that includes necessary volumes or record separate independent backup coverage. Record original active mount inventory and boot health, target identity and dependency graph. Confirm console access and how to enter the guest's approved rescue environment. Do not assume SSH or root login will remain available after a bad boot. The instructor must approve and apply a narrow change using distro-approved editing procedure, review the entire resulting table, validate, reload manager configuration if needed, and test a single approved entry rather than all entries. Reboot only within the disposable guest after initial success and explicit authorization. If any mismatch occurs, stop the workload; recover the original configuration through the approved console/recovery path, restore metadata, verify checksums, revalidate and test boot/required service health. Snapshot rollback may discard new guest state; decide before using it. Never remount a damaged host root read-write just to edit fstab; host recovery is outside scope. Persistent guest deployment and rollback evidence remain pending until performed.

## 8. Busy filesystems and normal unmount

An attached filesystem can be busy because a process holds an open file, working directory, executable mapping, another mount, or active swap/dependent storage use. Revisit Lesson 03: a reference can outlive a directory name. A process can also hold references in another namespace. An ordinary unmount requires the kernel to release the attachment without abandoning active use; the kernel may refuse with `EBUSY`. A generic nonzero status does not uniquely identify busy state: permissions, wrong target, I/O errors and helper failures are other causes. Read the diagnostic and corroborate holders rather than guessing.

### 8.1 Safe sequence

1. Identify the exact mount target, mount ID, source and namespace. Inspect nested mounts and dependent workloads; do not use a device name to detach an ambiguous multi-mounted filesystem.
2. Obtain workload-owner approval and drain writers, jobs and clients. Complete application-aware flush/checkpoint, preserve required data and verify backup. A generic `sync` is not a substitute for application consistency or an independent backup (Lesson 18).
3. Release your own file descriptors and leave the target (`cd` to a known outside path); close approved processes gracefully, not by indiscriminate killing. Identify other holders with authorized process information, e.g. `fuser -m -M DIR` (where `-M` is supported as a mountpoint safeguard) or `lsof` scoped to a known mount, if installed and permitted. These can be incomplete due to permissions/namespaces and can be costly or hang on some filesystems. `fuser -m` can report the entire containing filesystem, so verify exact mountpoint first; never use its kill option. Do not recursively scan production storage.
4. After confirming no dependent activity, the instructor runs `umount DIR` on the exact dedicated guest target. Capture status and diagnostic. On failure, stop; do not force, retry blindly, change permissions or use lazy detach. Investigate with the owner.
5. Verify exact target no longer matches via `findmnt --mountpoint DIR`, and separately use `findmnt --target DIR` to see the containing parent. Confirm source not unintentionally still mounted elsewhere, and verify retained data through an independent approved mechanism, not a forced reattach. Only then consider deleting an empty, known-owned lab directory or detaching the virtual disk through the approved guest/hypervisor workflow.

`umount -l` removes the namespace attachment while cleanup waits for outstanding references; it does not establish that all I/O stopped or the device is safe to remove. Force options are intended for specific failure conditions (e.g. some unavailable network filesystem cases) and may fail or hang. Neither is a beginner remedy. No forced/lazy/recursive operations or real holder enumeration are required for the normal-user exercise.

**Worked example 4 (I):** shell A has current working directory in the scratch mount; shell B tries normal unmount and receives busy. A exits that directory and closes its known open file; B independently checks other holders and retries once authorized. Do not mark success until the exact mount disappears and the parent lookup is expected. If unmount still fails, stop and escalate. The optional supervised exercise tests this only with the scratch mount.

## 9. Guided controlled non-root laboratory

**Goal:** verify active state versus private desired state, positive candidate validation, warning handling, integrity and cleanup. No mount/unmount, device probing, system fstab access or configuration installation. A `tmpfs` candidate is a trusted synthetic text record, not an allocated RAM filesystem. It uses a 4 MiB illustrative size cap only; no memory volume is created. The test writes a few hundred bytes and requires a local, dedicated writable Linux home directory with at least 16 MiB free (conservative proposed threshold). Do not run in a shared/mutating or network-mounted home. Confirm Bash and installed util-linux support `--tab-file`, `--verify`, `--fstab`, `--mountpoint`, `--target`, `VFS-OPTIONS` and `FS-OPTIONS`. If missing, stop and record P rather than installing packages. Run the following eight blocks sequentially in one fresh Bash session: the first opens an isolated subshell, the last closes it. To avoid an incomplete shell construct when copying interactively, assemble all eight blocks into one trusted local script, read it, use `bash -n` and then `bash SCRIPT`. Never append any unreviewed commands. `set -euo pipefail` stops on unexpected failures; explicit `if` handles expected nonmatches. If a checkpoint fails, preserve private evidence; use the guarded recovery note below, not broad cleanup. No actual system mount is altered.

### Checkpoint 1 — admission and private directory (R/F)

```bash
(
set -euo pipefail
export LC_ALL=C
umask 077
ulimit -c 0
fail() { printf 'STOP: %s\n' "$1" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'ordinary non-root identity required'
awk '/^Cap(Prm|Eff):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status || fail 'nonzero or unknown capabilities'
for tool in id awk findmnt mount umount stat df mktemp chmod mkdir rmdir rm sha256sum grep cut ls; do
    command -v "$tool" >/dev/null || fail 'required utility missing'
done
cd -P -- "$HOME"
[[ $PWD != *[[:space:]\\]* ]] || fail 'use a simple local home path; fstab escaping needed'
[[ $(stat -c %u .) == "$(id -u)" && -w . ]] || fail 'home is not an owned writable directory'
free=$(df -B1 --output=avail . | awk 'NR==2 {print $1}')
[[ $free =~ ^[0-9]+$ && $free -ge 16777216 ]] || fail 'insufficient or unknown headroom'
findmnt --version
mount --version
umount --version
lab=$(mktemp -d "$PWD/mount15-lab.XXXXXXXX")
chmod 00700 -- "$lab"
[[ -d $lab && ! -L $lab && $(stat -c %u:%a "$lab") == "$(id -u):700" ]] || fail 'private directory admission'
lab_id=$(stat -c %d:%i "$lab")
printf 'Private recovery record (do not share): lab=%s identity=%s\n' "$lab" "$lab_id" >&2
mkdir -- "$lab/point"
point="$lab/point"
point_id=$(stat -c %d:%i "$point")
printf 'Private recovery record (do not share): point identity=%s\n' "$point_id" >&2
[[ ! -L $point && $(stat -c %u:%a "$point") == "$(id -u):700" ]] || fail 'point admission'
printf 'PASS 1: ordinary identity and private fixture\n'
```

**Why:** `umask 077` restricts creation; explicit `00700` clears unintended special bits with GNU chmod. `stat` ownership, mode and identity guard against accidental target changes, not a malicious concurrent actor. The cap check requires both permitted and effective sets zero; it is not proof that the environment is generally secure. Core dumps are disabled for this isolated exercise; no system-wide settings change. `df` checks the home mount, not actual quota guarantees. The proposed 16 MiB threshold is deliberately larger than expected writes. Keep the private recovery record emitted on standard error locally until cleanup; do not include it in shared evidence. Record utility versions and successful admission, redacting the actual home path. Do not continue if it fails.

### Checkpoint 2 — active containing mount and options (R)

```bash
parent_id=$(findmnt -nr --target "$lab" -o ID)
point_mount_id=$(findmnt -nr --target "$point" -o ID)
[[ -n $parent_id && $parent_id == "$point_mount_id" ]] || fail 'unexpected mount relationship'
point_type=$(findmnt -nr --target "$point" -o FSTYPE)
vfs=$(findmnt -nr --target "$point" -o VFS-OPTIONS)
fs=$(findmnt -nr --target "$point" -o FS-OPTIONS)
mode_of() {
    case ",$1," in
        *,ro,*) printf 'ro' ;;
        *,rw,*) printf 'rw' ;;
        *) printf 'unknown' ;;
    esac
}
printf 'Containing filesystem type: %s; VFS mode: %s; FS mode: %s\n' "$point_type" "$(mode_of "$vfs")" "$(mode_of "$fs")"
printf 'PASS 2: containing mount identified\n'
```

`-n` removes headings; `-r` makes raw output suitable for this limited comparison. `ID` is scoped to the current namespace. The options are captured but not dumped, reducing disclosure of sensitive backing paths. We only extract `ro`/`rw` tokens; unexpected or unknown flags require explanation, not invented values. In some environments the two layers differ. Expected: point and lab share the same containing mount. This does not identify physical storage or verify read-only protection. Record actual type and modes, not full options.

### Checkpoint 3 — exact point versus containing path (R)

```bash
assert_not_mount() {
    local output rc
    if output=$(findmnt -nr --mountpoint "$1" -o TARGET 2>&1); then
        fail 'fixture unexpectedly mounted'
    else
        rc=$?
    fi
    [[ $rc == 1 && -z $output ]] || fail 'lookup error rather than clean nonmatch'
}
assert_not_mount "$lab"
assert_not_mount "$point"
point_entries=$(ls -Ab -- "$point") || fail 'target listing failed'
[[ -z $point_entries ]] || fail 'target not empty'
printf 'Exact mount lookup: status 1, no output; containing lookup: match\n'
printf 'PASS 3: ordinary empty directory is not itself a mount\n'
```

The exact query normally returns 1 when no mount matches. A command error may also return 1, so require no diagnostic and independently successful containing lookup. This fresh private directory is not an attached filesystem. A permission error is not a clean nonmatch. The empty-target check includes hidden names and escapes nonprinting characters; it is not a race-free guarantee for shared directories. No mount is performed.

### Checkpoint 4 — construct and inspect private candidate (F)

```bash
candidate="$lab/candidate.fstab"
warning="$lab/warning.fstab"
[[ $point != *[[:space:]\\]* ]] || fail 'use a simple fixture path; fstab escaping needed'
opts='ro,noauto,nodev,nosuid,noexec,size=4M'
( set -C; printf 'tmpfs %s tmpfs %s 0 0\n' "$point" "$opts" > "$candidate" )
( set -C; printf 'tmpfs %s tmpfs %s 0 0\n' "$lab/missing" "$opts" > "$warning" )
[[ $(stat -c %u:%a "$candidate") == "$(id -u):600" && $(stat -c %u:%a "$warning") == "$(id -u):600" ]] || fail 'candidate permissions'
for file in "$candidate" "$warning"; do
    awk 'NF!=6 || $1!="tmpfs" || $3!="tmpfs" || $5!=0 || $6!=0 {bad=1} END {exit !(NR==1 && !bad)}' "$file" || fail 'candidate field check'
done
candidate_hash=$(sha256sum -- "$candidate" | cut -d ' ' -f 1)
warning_hash=$(sha256sum -- "$warning" | cut -d ' ' -f 1)
candidate_id=$(stat -c %d:%i "$candidate")
warning_id=$(stat -c %d:%i "$warning")
printf 'Private recovery record (do not share): candidate=%s warning=%s\n' "$candidate_id" "$warning_id" >&2
row=$(findmnt --fstab --tab-file "$candidate" -nr -o SOURCE,TARGET,FSTYPE,OPTIONS)
[[ $row == "tmpfs $point tmpfs $opts" ]] || fail 'candidate parse differs from intended fields'
printf 'Parsed candidate: tmpfs TARGET tmpfs %s 0 0 (dump/pass from independent field check)\n' "$opts"
printf 'PASS 4: private six-field configuration prepared\n'
```

The candidate includes `noauto`, but it is safe here because it is never installed or activated, not because `noauto` guarantees no mounting. `size=4M` is a tmpfs option, not a reserved 4 MiB allocation during parsing. `set -C` prevents overwriting existing regular files; the directory is new and private. Both paths are controlled and have no whitespace or backslashes. The separate field check verifies the dump/pass values, which are not in the selected `findmnt` columns. The warning candidate has an absent target but otherwise valid syntax. Do not construct arbitrary broken tables or supply untrusted device names to a validator.

### Checkpoint 5 — positive check-only validation (F/R)

```bash
if good_log=$(findmnt --verify --verbose --tab-file "$candidate" 2>&1); then
    good_rc=0
else
    good_rc=$?
fi
printf 'Positive validator status: %s\n' "$good_rc"
[[ $good_rc == 0 ]] || fail 'validator rejected candidate'
# Require the installed implementation's explicit clean summary.
[[ $good_log == *'Success, no errors or warnings detected'* ]] || fail 'no confirmed clean summary; inspect private diagnostic'
printf 'Positive candidate: no errors or warnings reported\n'
assert_not_mount "$point"
printf 'PASS 5: positive candidate checked, not activated\n'
```

Expected on util-linux 2.41.5: status 0 and explicit clean summary. Other supported versions may phrase their diagnostic differently; inspect privately and record P if the assertion cannot be mapped accurately. Do not relax it to status-only. The tool checks parsability/usability of the candidate, not full filesystem behavior or future boot dependencies. A clean tmpfs candidate does not validate ext4 UUID resolution or its journal options.

### Checkpoint 6 — well-formed candidate with missing target (F/R)

```bash
[[ ! -e $lab/missing && ! -L $lab/missing ]] || fail 'negative target unexpectedly exists'
if warn_log=$(findmnt --verify --verbose --tab-file "$warning" 2>&1); then
    warn_rc=0
else
    warn_rc=$?
fi
printf 'Warning validator status: %s\n' "$warn_rc"
[[ $warn_rc -lt 128 ]] || fail 'validator terminated abnormally'
[[ $warn_log == *'unreachable target'* ]] || fail 'expected missing-target diagnostic not established'
printf 'Missing-target warning observed; candidate rejected by lab policy\n'
assert_not_mount "$point"
printf 'PASS 6: warning detected independently of status\n'
```

The admission rule rejects this candidate even if the utility returns zero. A warning is an observable difference from the good candidate. Capture the diagnostic privately; publish only the sanitized warning class and status. Never install the negative candidate. A tool crash or unexpected diagnostic is a blocker, not a valid negative-test pass; do not repeat an observed crash on an active configuration.

### Checkpoint 7 — integrity and independent state verification (R)

```bash
[[ $(sha256sum -- "$candidate" | cut -d ' ' -f 1) == "$candidate_hash" ]] || fail 'candidate content changed'
[[ $(sha256sum -- "$warning" | cut -d ' ' -f 1) == "$warning_hash" ]] || fail 'warning content changed'
[[ $(stat -c %d:%i "$candidate") == "$candidate_id" && $(stat -c %d:%i "$warning") == "$warning_id" ]] || fail 'candidate object changed'
[[ $(findmnt -nr --target "$point" -o ID) == "$parent_id" ]] || fail 'mount relationship changed'
assert_not_mount "$point"
point_entries=$(ls -Ab -- "$point") || fail 'target listing failed'
[[ -z $point_entries ]] || fail 'unexpected target contents'
printf 'Candidate checksums unchanged; original containing mount retained\n'
printf 'PASS 7: integrity and runtime/configuration distinction\n'
```

Checksums establish sampled content equality, not absence of every possible transient write. Device/inode comparison detects object replacement within this experiment. Exact lookup and parent ID corroborate that the synthetic target did not become a mount. Ambient namespace changes are possible; this is not a global state audit. No real mount entry has been installed by these commands.

### Checkpoint 8 — guarded cleanup (F)

```bash
[[ -d $lab && ! -L $lab && $(stat -c %d:%i "$lab") == "$lab_id" && $(stat -c %u "$lab") == "$(id -u)" ]] || fail 'lab identity mismatch'
[[ -d $point && ! -L $point && $(stat -c %d:%i "$point") == "$point_id" ]] || fail 'point identity mismatch'
assert_not_mount "$lab"
assert_not_mount "$point"
for file in "$candidate" "$warning"; do
    [[ -f $file && ! -L $file && $(stat -c %u "$file") == "$(id -u)" && $(stat -c %h "$file") == 1 ]] || fail 'unexpected candidate type/owner/link count'
done
[[ $(stat -c %d:%i "$candidate") == "$candidate_id" && $(stat -c %d:%i "$warning") == "$warning_id" ]] || fail 'candidate replacement'
rm -- "$candidate" "$warning"
rmdir -- "$point" "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'cleanup not verified'
printf 'PASS 8: only known fixture files and empty directories removed\n'
)
```

No recursive removal, wildcard deletion or forced cleanup. `rmdir` refuses nonempty directories. If failure leaves a fixture, use the recorded unique path and original identity from the trusted script's private evidence; inspect its ownership and exact mount/containing state, then review known files only, remove exact approved regular non-symlink files and empty directories. If the original identity cannot be established, unexpected content exists or the path is mounted, leave it for the mentor rather than improvising. A failure before identity evidence is retained is a legitimate manual recovery blocker. Never delete a directory based only on a name prefix. Keep only sanitized observations after cleanup.

### 9.1 Expected result table (I/D)

| Checkpoint | Expected | Actual learner evidence |
|---|---|---|
| 1 | Non-root, zero capabilities, private owned fixture | P |
| 2 | Same containing mount for lab and point; mode tokens observed | P |
| 3 | Exact lookup status 1/no output; directory empty | P |
| 4 | Two independent six-field records, parsed good row, mode 600 | P |
| 5 | Clean summary and status 0; no new mount | P |
| 6 | Missing-target diagnostic, reject even if status 0 | P |
| 7 | Hash and identity unchanged; same containing mount | P |
| 8 | Known fixture absent | P |

Do not confuse `PASS 6` with a valid configuration: it means successful detection of an unacceptable candidate. This lab does not simulate actual kernel attachment, enforce `ro` on a scratch filesystem, reproduce EBUSY, or test boot recovery.

## 10. Supervised disposable-VM extension — actual mount and unmount (P)

This is a practical contract with exact command forms for an instructor-led session, not a paste-and-run administrative script. **Do not proceed in a host, ordinary container, WSL installation, production machine, or guest that shares a host disk.** If any admission requirement cannot be met, complete the paper exercise and record P; do not claim live mastery.

### 10.1 Admission record (mandatory)

- Explicit authorization for guest, exact device, target and limited operation; separate instructor approval immediately before state mutation.
- Disposable full Linux VM with console, known recovery mechanism, no host-mounted or passed-through storage, no real data or network-dependent mounts in the experiment. Confirm restore actually works. Snapshot coverage and independent backup of scratch data and original configuration are verified separately.
- Separately attached small pre-provisioned clean ext4 scratch filesystem, known manifest of synthetic files prepared by the instructor, no formatting in this lesson. Confirm clean shutdown/offline preparation through trusted provisioning evidence; absence of a mount does not prove clean state. Prefer a read-only virtual disk attachment at the hypervisor/storage layer; confirm that the guest's reported protection agrees. If the filesystem is dirty, uncertain or needs recovery, stop; do not change block protection or replay the journal.
- Confirm device identity by independently matching hypervisor attachment, capacity, topology, authorized `lsblk` and scoped `blkid` evidence; unique filesystem UUID and type; inspect all relevant mount relationships, holders and aliases. Confirm no other consumer or parent/root/system disk relationship. Use no guessed `/dev/sdX`. Record actual identity privately; use alias FS-LAB in the report.
- Empty dedicated target directory approved and created by instructor, canonical path verified, no symlink component, owner/mode appropriate, no existing exact mount/submount, parent mount identity recorded. No required service uses the target.
- Verify the installed `mount`, `umount`, `findmnt` versions, filesystem-specific option meanings and effective scope. Instructor chooses the exact safe no-write policy; verify block-level protection and documented `ro,noload` behavior on the admitted clean ext4 scratch. Do not assume options work for XFS/Btrfs/NFS. If policy cannot be satisfied, no mount.
- Read Lesson 10 and the backup prerequisite in §2; ensure the authorized operator has only necessary privileges. Agree on expected diagnostics, stop/rollback conditions and data verification. No privilege escalation merely because a command fails.

### 10.2 Eight supervised checkpoints (V, all pending until actual evidence)

| Step | Instructor/learner action and command form | Evidence / stop condition |
|---|---|---|
| G1 | Complete the admission record, verify restore and record `findmnt --target TARGET`, `findmnt --mountpoint TARGET`, scoped inventory of the authorized scratch device. | Exact target absent; confirmed source clean, unused and protected; original parent ID and directory identity recorded. Abort on ambiguity. |
| G2 | Record expected marker path, size and digest from independent provisioned manifest; inspect block read-only state with an approved read-only query such as `blockdev --getro DEVICE` only on the confirmed scratch device. Review filesystem-specific driver/options. | Protection evidence, version, manifest, explicit review. A local RO flag alone is not forensic proof. No `--setro` or `--setrw`. |
| G3 | Instructor requests attach using reviewed form `mount -t ext4 -o ro,noload,nodev,nosuid,noexec DEVICE TARGET` for this known clean, protected ext4 scratch only. Substitute verified operands; do not blindly use this example. | Record exact status and diagnostic. On failure inspect state and stop; never retry with `rw`, drop `noload` or weaken protection. |
| G4 | Verify `findmnt --mountpoint TARGET -o TARGET,SOURCE,FSTYPE,VFS-OPTIONS,FS-OPTIONS` plus `findmnt --target TARGET/KNOWN-MARKER`, scoped identity, `df` capacity and expected file digest. | Target/source/UUID/type and flags match; manifest matches. Raw options remain private. If any mismatch, stop workload and use approved normal detach/recovery. |
| G5 | As ordinary guest learner with approved access, read the known marker. With explicit instructor approval test a single new, absent synthetic filename via a non-overwriting creation attempt **only** on the protected scratch filesystem (no existing file modified). Prefer a controlled `open` with exclusive create; inspect failure reason. | Expected read succeeds and write creation is rejected; distinguish EROFS from EACCES or another cause. If creation succeeds, stop immediately, preserve evidence, no additional writes; recover guest under mentor control. Do not test device writes. |
| G6 | Open a dedicated ordinary shell whose cwd is the scratch target; hold it briefly. Instructor requests ordinary `umount TARGET` once, expects busy diagnostic. Close only the learner's known shell/descriptor and return outside. | Expected busy failure with exact mount still present; unexpected detach/error => stop. No force/lazy options or unrelated process signals. |
| G7 | After verifying known holders released and approval, instructor normally unmounts exact target (`umount TARGET`). Compare exact and containing queries, original directory device/inode, and authorized source mount inventory. | Exact target absent, parent identity expected, directory still empty. If busy, investigate, not force. Verify no other active consumers before virtual disk detach. |
| G8 | Verify retained data using independent approved read-only acquisition/manifest procedure, confirm original configuration unchanged, preserve sanitized evidence, and verify recovery plan. Remove only approved empty dedicated target if no longer needed. | Content/metadata evidence, no unplanned mount changes, actual recovery evidence; unresolved failures remain P. |

For G5, an exclusive-create request avoids overwriting an existing file, but it is still a mutation attempt; it is allowed only for this protected disposable guest and after explicit approval. Do not use a shell redirection to an existing file as a test. The guest owner must control recovery if the expected rejection fails. A read-only mount can still expose data; use only synthetic marker content.

### 10.3 Optional persistent-configuration extension (V/P)

After a successful temporary mount lifecycle and backup/restore gate, create a private candidate containing the **actual** verified guest UUID, approved target, type and reviewed options. Include all six fields; decide `noauto`, `nofail` and pass number intentionally rather than copying defaults. Validate using the installed `findmnt --verify --verbose --tab-file FILE`, inspect diagnostics and independent diff. Check for duplicate target, conflicting definitions and manager-specific dependencies. If and only if instructor explicitly authorizes installation, follow §7.3, preserve original and use approved guest editing/reload workflow. An initial single-entry mount test is required before any boot test. If choosing automatic mount for a controlled reboot test, document why, the expected behavior when volume is unavailable, recovery and readiness gates. Never run global `mount -a`. Test guest boot and mount identity/read health, then restore original table and verify recovery. If missing scratch device prevents successful boot, use the approved console recovery plan, not guesswork on host disks. This extension does not authorize editing the primary system or booting a damaged filesystem.

## 11. Troubleshooting, compatibility and industry applications

### 11.1 Diagnostic matrix

| Symptom | Possible cause | Safe next action |
|---|---|---|
| Directory exists but capacity is root capacity | Expected mount missing | Compare exact and containing queries, stop writer, verify intended source. Do not mount over existing data. |
| Candidate checker succeeds with warning | Target absent or another usability issue | Reject candidate until independently resolved; inspect all diagnostics, not just status. |
| Validator terminates abnormally | Utility/version defect or environment issue | Stop, preserve private minimal reproduction and version; no retry on active table, no automatic deployment. |
| Unknown filesystem / wrong type | Unsupported driver, wrong device or bad signature | Reconcile approved inventory and manual; do not format or guess type. |
| Mount permission denied | Missing authorization/capability, device access, policy | Stop; no arbitrary sudo, privileged container or permission changes. |
| Mounted read-only unexpectedly | Intended policy, lower-layer write protection or error recovery | Record options and device status; owner investigates logs and health. Do not force `rw`. |
| Write fails with EACCES | DAC/ACL/traversal or policy | Check Lesson 06/09 and actual identity; not proof of read-only filesystem. |
| Write fails with EROFS | Read-only filesystem/mount for operation | Corroborate layer flags, expected policy and target. No remount workaround. |
| `umount` reports busy | Holder, cwd, nested mount, swap or dependent service | Identify and release authorized holders gracefully; normal detach only after review. |
| `df`/`findmnt` disagree with admin dashboard | Different namespace, overlay, bind or remote source | Reconcile from actual workload namespace; preserve unknowns. |
| Boot waits on volume | Wrong source, timeout, dependency or missing device | Use guest console, restore known-good config, verify all required mounts and workload readiness. |
| `ro` requested on dirty ext4 | Journal replay may require writes | Stop; no recovery on original media; approved protected acquisition/qualified filesystem review. |

Never infer absence of mount solely from missing output if command failed. Use exact query, independent containing lookup, version and diagnostic. Avoid wide queries on remote/unhealthy storage; they can block. A timeout alone does not prove an operation made no changes. If a write has unexpectedly succeeded or a mount changed unexpectedly, do not continue mutation; preserve evidence and use approved recovery.

### 11.2 Compatibility and engineering trade-offs

| Environment | Practical scope | Caveat |
|---|---|---|
| Native Linux | R/F if local trusted home and tools available | No host V operations; installed options differ. |
| Disposable full VM | R/F and V only after admission | Snapshot may omit attached disk; no passthrough. |
| Restricted container | R/F within exposed namespace | Overlay root, sysfs visibility, missing capabilities; no inference about physical host or mount protection. |
| WSL 2 | R/F only inside suitable Linux-native filesystem | Windows host attachment and WSL startup/configuration differ; no Windows/WSL disk or fstab changes in this lesson. |
| BusyBox/minimal Linux | Limited observation where supported | `findmnt`, GNU `stat` or flags may be unavailable; record P and use admitted compatible guest. |
| NFS/network filesystem | Awareness only | Remote liveness, client/server identity and write durability differ; no mounting or force detach here. |

### 11.3 Production scenarios

**AI/ML infrastructure:** provision model weights and immutable dataset versions to a scoped read-only mount, separate writable checkpoint/cache store, verify identity and manifest before launch. A missing mount must fail readiness rather than silently redirect checkpoints to root. `noexec` does not protect against unsafe model deserialization; verify provenance and application policy. Design capacity and fallback behavior together with Lesson 13.

**Data engineering:** isolate raw inputs from output staging, enforce appropriate permissions and mount scope, validate storage availability before scheduling ingestion. A job may succeed while writing to the wrong volume, so check namespace, expected UUID or volume identity and actual capacity before ingest. Preserve consistent backup and application-aware checkpoint state before detach.

**DevOps/SRE and backend engineering:** treat desired mount configuration as reviewed versioned infrastructure state with staged deployment, explicit dependencies, monitoring and rollback. Separate bootability from readiness, correlate EROFS/EACCES/ENOSPC and mount absence, and avoid broad retries or global mount operations. A storage incident can affect API latency, job recovery and database correctness; mount availability is not evidence of data durability.

**Worked example 5 (I):** 120 GiB data store, 85 GiB versioned weights and 20 GiB planned replacement peak, 5 GiB metadata/operational headroom allowance: nominal 120−85−20−5=10 GiB remaining. A read-only view prevents the inference workload from modifying weights, but a maintenance process still needs controlled write access and atomic rollout/rollback. Capacity estimates do not include every allocator/shared-extent effect; verify actual counters. Separate cache capacity from model-store capacity; require mount identity before deployment. This is a capacity-planning illustration, not a storage benchmark.

## 12. Independent exercises, evidence and mastery

Complete without copying the guided answers. Predict before using the local documentation, execute only in admitted scope, explain discrepancies and submit sanitized evidence. No solution key is supplied for independent tasks; the mentor reviews your own work. For V tasks, if unavailable, submit the plan and mark live execution P.

| # | Independent task | Acceptance evidence |
|---|---|---|
| 1 | Draw device, filesystem instance, VFS mount and pathname hierarchy; show two views of one FS. | Correct labels and layer distinctions. |
| 2 | Model a mount over an ordinary nonempty directory on paper. | Explain visibility before/after, no deletion/copy claim, safe recovery plan. |
| 3 | Compare active containing and exact-target lookups for a fresh private directory. | Actual status/diagnostic and explanation without exposing full options. |
| 4 | Parse a new synthetic six-field fstab line and explain each field, including a space-escaped target. | Six fields, appropriate use of dump/pass, correct escaping. |
| 5 | Design a candidate for a clean read-only scratch model store. | Reviewed type, unique source/target, options, no guessed real identity, backup gate. |
| 6 | Build a different trusted pseudo-source candidate in a private directory and validate without activation. | Content hash, actual diagnostics/status, independent state and cleanup evidence. |
| 7 | Produce a valid-format missing-target candidate and define an admission policy. | Warning and status recorded; rejected regardless of zero status. |
| 8 | Explain how a read-only bind view and another writable mount can coexist. | VFS vs FS-level options; no implied immutability. |
| 9 | A dirty ext4 device arrives with a requirement for zero evidence writes. | Explain journal recovery and inconsistency risk, protected acquisition and qualified approval; no live original mount. |
| 10 | A job writes at 2.5 GiB/hour into a missing volume's fallback root directory, initially 9 GiB free. | Derive nominal time to exhaustion and a fail-closed readiness/monitoring design, with assumptions. |
| 11 | Analyze a busy-unmount scenario with cwd, open files and nested mounts. | Ordered authorized drain, exact verification and normal unmount plan; no force/lazy. |
| 12 | Design an optional vs required guest mount startup and rollback strategy. | Distinguish noauto/nofail, dependencies, boot check, console, independent restore and stop conditions. |
| 13 | Execute §10 with mentor only if admitted, or deliver a detailed pending runbook. | Live identity, read and denial, busy and normal detach, retained data and recovery evidence; pending tasks explicitly marked. |

### 12.1 Evidence template

```text
Mount investigation ID / timestamp / environment / versions:
Authorization scope and reviewer:
Source alias / type / identity evidence / protection evidence:
Target alias / canonical-path and exact-vs-containing check:
Desired table hash / six-field review / approved option rationale:
Command (sanitized) / predicted result / actual status and diagnostic:
Active mount observations (redacted) / VFS vs FS mode:
Read and denial evidence (if admitted):
Busy-holder and ordinary detach evidence (if admitted):
Backup, independent recovery and retained-data evidence:
Cleanup / unresolved warnings / unknowns / next safe action:
Evidence class D/I/S/E/P and independent reviewer:
```

Use a separate row for every checkpoint. Retain only authorized raw evidence privately; no real UUID/serial/credential/host identifier in submitted material. For a missing target, do not silently switch to another volume. Distinguish missing mount, wrong mount and inability to establish identity. Record which capabilities and namespaces were observed, without claiming physical backing from a container. A tool return code alone is not a satisfactory report.

### 12.2 Proposed assessment rubric (20 points)

| Criterion | Points |
|---|---:|
| Architecture and temporary/persistent distinctions | 4 |
| Correct fstab interpretation and independent candidate validation | 4 |
| Read-only, journal and security-option reasoning | 4 |
| Busy-unmount and recovery/boot risk judgment | 4 |
| Evidence, practical results and honest limitations | 4 |

Proposed threshold 16/20 plus all mandatory safety gates; no score can compensate for unsafe target selection, unauthorized system mutation, hidden warning/crash, force/lazy bypass, unverified backup/restore, false evidence or confusion between `ro` and zero writes. Remediate failed concepts and rerun safe checkpoints. A paper-only V exercise can establish planning knowledge, not live mount-operation competency. Record conceptual, R/F and V outcomes separately. Require independent explanation without notes and a reviewer/fresh rerun of the selected practical task. Mastery requires the live scratch mount verification when the roadmap's required practical storage outcome is assessed; unavailable guest evidence remains pending.

### 12.3 Handoff

Continue to [Lesson 16 — partitions, filesystems, LVM and RAID](16-partitions-filesystems-lvm-and-raid-awareness.md) only after the conceptual and safe observation gates pass and any V limitations are explicitly recorded. [Lesson 17 — offline filesystem checks](17-filesystem-checks-fsck-and-offline-recovery-awareness.md) extends recovery decisions; [Lesson 18 — buffered writes and durability](18-sync-buffered-writes-and-data-durability.md) extends application/data persistence. Do not preempt those lessons with formatting, repair or durability experiments. [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) must be retrieved before privileged storage work. Keep the mount map and recovery plan for the module's storage laboratory and integrated capstone. Stop here until instructed to continue.
