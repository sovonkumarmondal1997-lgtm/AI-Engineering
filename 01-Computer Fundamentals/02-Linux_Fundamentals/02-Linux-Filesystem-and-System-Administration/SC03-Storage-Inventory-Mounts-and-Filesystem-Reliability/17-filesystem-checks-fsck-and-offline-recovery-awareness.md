# 17 — Filesystem checks, fsck and offline recovery awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/`  
**Original lesson:** 17 · **Scheduled file:** 17/70  
**Suggested duration:** 3–4 active hours (proposed).  
**Scope:** understand consistency, select a checker, interpret evidence, plan offline recovery and verify restored content. No actual repair, corruption injection, filesystem creation, device probing or mount-state change in the ordinary laboratory.

## 1. Purpose and learning outcomes

A model-training server loses power while writing a checkpoint. On restart, the operating system reports filesystem errors. An engineer sees an apparently successful filesystem check and assumes the checkpoint is usable. That is a dangerous conclusion: a directory entry may point to a valid inode and allocated blocks while those blocks contain an incomplete model. The storage layer may be structurally consistent, yet the application transaction is incomplete.

This lesson teaches you how to separate structural integrity, physical media health, byte integrity and application correctness. You will learn why a filesystem check is an investigation or recovery tool rather than a routine command to run indiscriminately.

By the end, you should be able to:

- Explain filesystem invariants and distinguish logical corruption from hardware failure, capacity exhaustion, permissions and application errors.
- Explain how the generic `fsck` dispatcher selects filesystem-specific tools, and interpret its bit-coded exit status.
- Select the appropriate ext2/3/4, XFS or Btrfs diagnostic workflow without transferring repair flags or assumptions across filesystems.
- Explain why an active or merely read-only-mounted filesystem is not necessarily an offline target.
- Design an authorized recovery sequence that preserves evidence, original data and independent backups before any approved repair.
- Verify the intended device and mount state, checker availability, exit status, restored byte integrity and application health independently.
- Produce an incident report that clearly distinguishes observed, simulated, documented and unknown evidence.

Mastery is awareness and safe operational judgment. It does not authorize unsupervised production repair.

## 2. Prerequisites, sequence and admission

| Prerequisite | Retrieve and apply |
|---|---|
| Stage 0 storage and operating-system foundations | Blocks, caching, device interfaces, filesystem data structures and persistent storage |
| [Lesson 03 — inodes and directory entries](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Names, inode identity, link count and allocation |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization, administrative scope and recovery gates |
| [Lesson 13 — capacity](13-df-du-filesystem-capacity-and-inode-usage.md) | Distinguish block/inode exhaustion from corruption |
| [Lesson 14 — inventory](14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Confirm device, filesystem type, UUID and mount evidence; recognize ambiguity |
| [Lesson 15 — mounts](15-mount-umount-fstab-and-safe-read-only-mounts.md) | Exact mountpoint, namespace visibility, busy unmount, journal-replay limitations |
| [Lesson 16 — storage stack](16-partitions-filesystems-lvm-and-raid-awareness.md) | Correct layer for the checker, redundancy, snapshots and backup |
| [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Forward prerequisite: backup, independent storage and verification; full lesson must be completed before any administrative recovery exercise |

First study §§3–8; predict the models and status codes. Then perform §9 only in an admitted ordinary Linux environment. Complete the independent exercises before viewing any instructor solution. §10 is a supervised optional extension, not part of the ordinary exercise. Its admission conditions override a desire to finish quickly.

### 2.1 Safety classes

- **R — observation:** installed tool discovery, help/version, and approved current mount metadata. Avoid broad inventory or log collection on unauthorized systems; even reads can be expensive, leak identifiers or access unavailable storage.
- **F — fixture-only:** private ordinary files, Bash arrays, checksum comparison and `fsck -N` planning against one explicitly named synthetic non-filesystem regular file. The plan does not execute a checker. No block-device operands in §9.
- **V — authorized disposable guest only:** instructor-led check-only operation on a separately provisioned, verified unmounted scratch filesystem with an independently recoverable backup and explicit device allowlist. No primary or host-backed data and no automated repair.
- **H — excluded:** running a checker on host/root/production storage, filesystem formatting, deliberate corruption, actual repair, automatic affirmative flags, journal/log clearing, forced or lazy unmount as a workaround, device failure injection, forced RAID assembly, modifying fstab or kernel parameters, overwriting original evidence, and trying guessed alternate superblocks. Do not use a live system as a training target.

No cloud service, paid tool, GPU, elevated shell, package installation or privileged container is needed for §9. If the utility is absent, record P rather than installing or escalating. Never assume a pathname, UUID or a blank signature alone establishes authority. A container can show only partial topology and current namespace visibility. If an actual incident concerns failing hardware, stop repeated scans and seek the storage owner's incident procedure.

Evidence labels: **D** documented; **I** illustrative; **S** synthetic executed model; **E** actual observation/operation in a named environment; **P** pending. The exercises intentionally mix E and S, never silently upgrade simulations into device tests. Report sanitized outputs, version, exact command, exit status, expected and actual observations, discrepancy and remediation. Do not publish real serials, UUIDs, user paths, sensitive logs or dataset payloads.

## 3. What filesystem consistency means

### 3.1 Relationships, not merely bytes

A filesystem stores persistent records describing files, directory entries, allocated/free space and other structures. The exact format depends on the implementation. The following diagram is an abstract example, not an ext4 disk-layout specification.

```text
                 Directory entry: model.bin
                              |
                              v
                       Inode/object 42
                   type, length, links, extents
                              |
                       blocks 80 and 81
                              |
             allocation map: 80=used, 81=used
                              |
                       readable payload
```

A consistency invariant is a relationship which must hold for the structures to be interpreted correctly. Examples: a directory entry references an existing valid object; referenced storage is allocated; reference counts reflect the format's ownership model; allocation summaries agree with the underlying allocation records. A real filesystem has many more rules, including reserved objects, special directories, shared extents and journal state. Do not apply the simplified rules to raw disk structures.

| Abstract invariant | Example violation | Consequence |
|---|---|---|
| Valid directory reference | Name refers to nonexistent object | Name cannot be resolved reliably |
| Allocation accounting | Referenced block marked free | Allocator could reuse live storage |
| Reference count | Recorded count disagrees with valid references | Object may be lost or retained incorrectly |
| Exclusive extent ownership in a non-sharing model | Two unrelated objects claim one exclusive extent | Possible data ambiguity or loss |
| Tree structure | Invalid B-tree pointer | Lookup or traversal fails |
| Metadata checksum, where supported | Calculated checksum disagrees with stored value | Detected damaged metadata; correct replacement may be unavailable |

A checker reads metadata using knowledge of its on-disk format. It compares related structures, finds contradictions and, in a repair mode, may rewrite metadata. It does not know which of two contradictory records represents the user's intended content. Repairs can reconnect an orphan, discard an invalid entry or reconstruct an accounting structure. The resulting filesystem may be consistent while some files are permanently lost.

### 3.2 Worked example 1 — allocation and reference consistency (I)

In a simplified non-sharing filesystem, object A references blocks 8 and 9 and object B references block 12. Allocated-data-block set is {8, 12, 15}. Thus the referenced set is {8, 9, 12}. Missing allocation = referenced minus allocated = {9}; allocated but unreferenced in this model = {15}. Two directory entries reference A but its recorded link count is 1. Expected count = 2. These are three candidate contradictions, not three guaranteed independent repair actions. Real filesystems can have metadata blocks, reserved space, open orphan objects and shared extents, so an apparent difference must be interpreted using their actual rules.

### 3.3 Journaling and crash consistency

Journaling records updates so completed filesystem transactions can be replayed after interrupted operation. Ext4 usually journals metadata by default; XFS also uses a metadata log. Btrfs uses copy-on-write transaction structures. Journaling is not a backup, does not make every file-content write durable, and does not understand application transactions. A dirty journal or log can simply indicate an interrupted shutdown rather than irreversible corruption. A full structural check and journal replay are different operations; replay can write to the filesystem. Ext4 can replay even on a read-only mount, as Lesson 15 explains. Skipping replay on an unclean filesystem can expose an inconsistent view; it is not an automatic recovery recommendation.

### 3.4 Four independent integrity layers

```text
Device / transport health     Can blocks be read reliably?
             |
Filesystem structure          Are metadata relationships coherent?
             |
File byte integrity           Do bytes match a trusted expected digest?
             |
Application consistency      Can the expected dataset/model/transaction be used?
```

A positive observation at one layer is not a proof at the next. A checker cannot repair a physically failing SSD; a healthy SSD does not prove valid filesystem metadata; a successful hash match does not prove correct schema or provenance if the reference is untrusted. A valid checkpoint format does not prove that it represents the last committed training step.

## 4. Causes, symptoms and incident triage

| Possible cause | Candidate symptoms | Initial safe response |
|---|---|---|
| Unexpected shutdown or power loss | Recovery message, dirty log | Preserve event chronology; check filesystem-specific recovery policy |
| Media/controller/transport failure | I/O errors, resets, timeouts, disappearing device | Stop repeated scans; escalate for media acquisition and hardware assessment |
| Incorrect storage-layer change | Missing LV, wrong device geometry, incomplete array | Reconcile the storage stack and device identity with the owner |
| Kernel, firmware or filesystem defect | Metadata validation errors, filesystem shutdown | Capture versions and evidence; consult vendor support |
| Full blocks or exhausted inodes | ENOSPC, failing file creation | Use Lesson 13; not automatically corruption |
| Permission or mandatory policy denial | EACCES, EPERM | Inspect identities, ACL and policy; do not run fsck as a permissions fix |
| Wrong mount or missing volume | Empty expected dataset directory, unexpected root usage | Use Lessons 14–15; do not initialize the apparently empty volume |
| Partial application write or wrong version | Parser failure, checksum mismatch, invalid checkpoint | Validate content and restore known-good data; checker may find no error |

The same symptom can have multiple causes. Record exact error text, time, workload impact, changes, observed storage identity, namespace and source of observation. Kernel I/O errors and metadata checksum failures are different kinds of evidence. Neither alone identifies the root cause. Log access and storage diagnostics must be authorized; do not run broad probes of real devices in this lesson.

**Worked example 2 (I):** `df` reports 60% block use but 100% inode use and a job cannot create a new file. The first hypothesis is inode exhaustion, not broken metadata. Confirm the correct mount, inode accounting and application error before proposing remediation. A checker is not a space-cleanup tool.

**Worked example 3 (I):** An ext4 filesystem reports no structural errors but a trusted dataset manifest expects 10,000 records and the file contains 9,998. Structural success does not resolve the application-level loss. Quarantine the incomplete dataset and verify a known-good restore; do not treat the check as permission to train on it.

## 5. Generic fsck: dispatcher and command behavior

### 5.1 Internal flow (D/I)

`fsck` is a userspace front end. It selects one or more filesystem-specific checker programs, commonly named `fsck.TYPE`, according to explicit type or available filesystem configuration/identification. The checker, not the dispatcher, knows the format-specific metadata. Without an explicit filesystem operand, the generic tool can inspect configured filesystems from fstab. Never use a bare `fsck` for exploratory learning.

```text
 Explicit authorized target + verified filesystem type
                          |
                   fsck dispatcher
                          |
           fsck.<type> executable available?
                    /               \
                 no                  yes
             report failure       plan or execute
                                   according to flags
                                         |
                              format-specific findings
                                         |
                               status + diagnostic text
```

Read the installed `man 8 fsck` and `man 8 e2fsck` where available. The installed release and distribution manual take priority over a generic example. If manuals/checkers are absent, use documentation and record the missing practical evidence. `fsck --version` and `fsck --help` are informational commands. The following table is a syntax reference, not an instruction to check real devices.

| Form | Meaning and limitations | Class |
|---|---|---|
| `fsck --version` | Report dispatcher version | R |
| `fsck --help` | Inspect recognized options | R |
| `fsck -N -t ext4 FILE` | Plan dispatch for one explicit ext4 target; do not execute checker; missing executable may make plan fail | F only for §9 regular-file placeholder |
| `-t TYPE` | Restrict/select filesystem type; does not establish correct identity or signature | D |
| `-N` | Show intended action without executing checker; not a metadata check | D |
| `-M` | Skip mounted filesystems according to available detection and may return 0 for skipped targets | D; not an admission safeguard by itself |
| `-A` | Process filesystems from fstab; broad scope | H, do not run |
| `-V` | More verbose dispatcher information; not a no-write guarantee | D |
| Filesystem-specific options after `--` | Passed to checker; semantics are not uniform | D; use exact checker documentation |

The lowercase `-n` option of a specific checker is not equivalent to uppercase `-N` of generic fsck. A successful plan shows only that the dispatch planning step succeeded. A missing checker is an operational limitation, not evidence that a filesystem is corrupt. Do not create a fake system checker or modify PATH to make a failed plan look successful.

### 5.2 Exit statuses and bitwise interpretation

The util-linux generic fsck uses condition bits. Multiple conditions may be combined, including across checked filesystems. The table applies to generic fsck, not every filesystem-specific program; e2fsck documents the same numerical condition bits, with its own wording for status 2 (corrections made and reboot indicated).

| Value | Binary (8 bits) | Generic fsck condition |
|---:|---|---|
| 0 | 00000000 | No errors reported by the operation |
| 1 | 00000001 | Filesystem errors corrected |
| 2 | 00000010 | Reboot indicated |
| 4 | 00000100 | Filesystem errors left uncorrected |
| 8 | 00001000 | Operational error |
| 16 | 00010000 | Usage or syntax error |
| 32 | 00100000 | Check canceled by user request |
| 128 | 10000000 | Shared-library error |

64 is not a defined condition in this generic table. Unknown bits, unexpected exits, timeouts and signals require separate investigation. In shells, a signal-related status can numerically overlap a bit-coded status; do not decode it as an ordinary checker result without confirming the execution context. Do not infer that a zero status means the intended check ran: dry runs, skipped targets and no-op wrappers can all be successful without checking metadata. Capture status immediately, avoiding pipelines that replace the checker status with a later command's status. On `set -e` shells, use an explicit `if command; then rc=0; else rc=$?; fi` where nonzero results are expected. Do not run a repair to manufacture a status 1.

**Worked example 4 (I):** generic status 5 = 1 + 4 = binary 00000101. Some errors were corrected and some remain. Test `(5 & 4) != 0` to detect unresolved errors. Treat as a hold and escalate. Do not automatically retry repair. Status 12 = 4 + 8, so both uncorrected error and operational failure are indicated. A single equality test such as `status == 4` would miss this combined case.

**Worked example 5 (I):** status 0 from a planning command and status 0 from a completed full check are different evidence. Always record tool, mode, target, scope, skipped stages and diagnostic text.

## 6. Filesystem-specific checking and recovery

| Filesystem | Relevant checker | Documented diagnostic form (conceptual only) | Important limitations |
|---|---|---|---|
| ext2/3/4 | `e2fsck` (`fsck.ext4` is commonly the dispatch name) | `e2fsck -n DEVICE` | Read-only/no affirmative corrections; results on mounted filesystem invalid; dirty journal can affect interpretation |
| XFS | `xfs_repair` | `xfs_repair -n DEVICE` | No-modify inspection on unmounted filesystem; dirty log can prevent checking; `fsck.xfs` is not a full check |
| Btrfs | `btrfs check` | `btrfs check --readonly DEVICE` | Prefer offline; all relevant member devices and features matter; memory/I/O can be significant; repair not routine |

These placeholders are not shell commands to copy. Only the ext4 check-only form is admitted in §10, after all explicit instructor gates. Never substitute a host path. Read the installed manuals before selecting any checker. Other filesystems (FAT, NTFS, network filesystems, ZFS) have different implementations and operational contracts; consult their supported platform and owner. Overlayfs, tmpfs and procfs do not become ext4 because an underlying layer might be ext4. Do not point an ext4 checker at a mount directory, whole disk containing a partition table, RAID member of an assembled filesystem, encrypted ciphertext or LVM physical volume merely because it is a block device.

### 6.1 ext2/3/4 and e2fsck

For an ext-family filesystem, e2fsck understands inode and block allocation, directory structure, reachability, reference counts and summaries. Its familiar full-check passes address these relationships in a format-specific order. A journaling filesystem can sometimes require only recovery of the journal, depending on state and policy; a full check is not implied by every invocation. The `-f` option requests a check even if marked clean; it does not itself make the operation read-only. The `-n` option used alone requests read-only handling and negative repair responses. Do not combine it with bad-block-list update options; such combinations have distinct behavior. The tool accepts a suitable block device or file containing a filesystem, but a random blank file is not a valid test filesystem.

The manual allows a limited mounted read-only-check exception under specific flag combinations, but states that results on a mounted filesystem are invalid. This curriculum requires an offline target even for checking. A read-only mounted view, a snapshot without proven consistency, or absence from one namespace is insufficient. Interactive and automatic repair options are outside this lesson. A repair can create recovered entries, for example under `lost+found`, but a recovered name is not proof of original content or semantics.

### 6.2 XFS

XFS uses allocation groups and a metadata log. `fsck.xfs` can exit successfully without performing a metadata scan, because normal journal recovery belongs to the mount path. `xfs_repair -n` is the format-specific no-modify assessment, not a generic fsck flag. It cannot replay a dirty log itself; the manual describes exit status 2 for that situation. Do not mount an original damaged volume to replay its log as a learning experiment. A storage specialist determines whether and how to replay on a recoverable working copy. Log clearing can discard pending metadata changes and is deliberately excluded. No-modify mode can miss some allocation-map inconsistencies. Its status 1 may mean corruption detected, not corrected; do not use the generic bit table for it. Consult the exact XFS tool version. Online XFS scrub capabilities are a separate, release-specific workflow.

### 6.3 Btrfs

Btrfs has checksummed metadata and ordinarily checksummed data (some configurations omit data checksums), copy-on-write trees, subvolumes and possibly multiple devices. The structural checker and scrub serve different purposes. A scrub verifies readable checksummed data/metadata and may use valid redundant copies to correct damage in a repair-capable mode. A scrub is not a structural fsck; it has its own status and operational requirements and is normally performed on a mounted filesystem. Even a read-only scrub request can cause ancillary filesystem writes on a writable mount; consult exact documentation. `btrfs check --readonly` explicitly requests a non-modifying structural investigation and is preferably offline. Do not force checking a mounted filesystem or use repair/rescue switches without specialist direction. Do not assume checksums provide recovery when no good independent copy exists.

### 6.4 Cost and operational trade-offs

A full scan may read extensive metadata, cause sustained I/O, consume memory and prolong downtime. Running repeated checks on degrading media can reduce the chance of successful acquisition. Read-only means no intended repair writes to the target, not zero resource cost or proof of no writes elsewhere. An image of a failing device can contain unreadable or inconsistent sectors; acquisition needs specialist handling. No performance or recovery-duration guarantee is inferred from this lesson's small synthetic examples.

## 7. Offline recovery architecture and evidence preservation

Offline means the selected filesystem is not in active use or attached through any relevant mount or writer, with ownership and exclusion established at the appropriate layer. A database shutdown is necessary for quiescence but does not by itself unmount a filesystem. An unmounted filesystem can still be accessed directly by another process or host. A read-only mount can remain an attachment; other writable views may exist. Do not rely on `findmnt` in one namespace or `fsck -M` alone to establish global exclusion.

```text
 Incident intake and owner authorization
                    |
 Identify full stack and impact, preserve evidence
                    |
      Suspected failing physical media?
           yes /                \ no
   acquisition specialist       authorized quiescence
   preserve image and log        and independent backup
               \                 /
                v               v
        Preserve original + verified working copy
                         |
        Prove correct offline target and tool version
                         |
                  Check-only assessment
                         |
             Review findings; STOP if uncertain
                         |
        Separate change approval / expert recovery
                         |
     Verify structure + restored bytes + application
                         |
        Controlled return to service or rollback
```

### 7.1 Recovery admission record (I)

Before any guest operation, document owner, ticket, target alias, device path resolved by the instructor, independent identifier and size, storage layer, filesystem type, expected mount state, other namespaces/hosts, open/direct users, tool version and support, evidence location, backup and restore-test result, planned mode, stop conditions, recovery access and reviewer approval. Device names can change. UUIDs can be duplicated by cloning. A path existing is not sufficient. Confirm source and destination independently; never place the only rescue copy on the failing storage. Preserve original metadata/logs before any action that might alter them.

A block image is a copy of an address range, not automatically an application-consistent backup. A metadata-only image can aid diagnosis but cannot substitute for the data. Snapshots share a failure domain unless independently exported; they can run out of capacity. A verified independent backup and recoverable working copy serve different roles: one protects recovery, the other permits bounded investigation. The full backup/restore process is in Lesson 38. On suspected media failure, acquisition tools such as GNU ddrescue and their map records are specialist concepts; do not issue imaging commands without an approved recovery procedure and independently verified destination.

### 7.2 Planning arithmetic

**Worked example 6 (I):** A logical filesystem image represents 40 GiB. Two independent full-size copies (preserved acquisition and working copy) require about 80 GiB before filesystem overhead, logs and restored data, assuming non-sparse full images. With an illustrative 20% overhead allowance for those copies, plan 96 GiB, plus any separately required restored payload and existing usage. Compression/sparse savings must be measured, not assumed. At a sustained hypothetical 50 MiB/s, reading 40 GiB takes 40 × 1024 / 50 = 819.2 seconds (about 13.65 minutes), excluding retries and writes. Real degraded-media acquisition may be much slower; do not use this as an SLA.

### 7.3 When to stop and escalate

Stop when ownership or identity is ambiguous, mount status cannot be independently established, backups cannot be verified, media shows repeated I/O failures, storage is shared with uncoordinated writers, required checker is missing or unsupported, dirty-log handling is unclear, diagnostics disagree, the operation is canceled, or an unexpected write/status occurs. Preserve evidence and consult the storage owner/vendor. A maintenance window alone is not authorization for repair. Do not reboot a production system based solely on a bit flag; the incident owner plans the recovery action.

## 8. Post-check and post-recovery verification

A check-only run does not repair. A repair does not guarantee recovery. A successful restore does not prove application correctness. Use separate acceptance criteria:

| Gate | Evidence |
|---|---|
| Scope | Correct independently verified target, checker, version and mode; no unplanned devices |
| Offline state | Before/after approved namespace/host exclusion evidence and no unintended attachment |
| Structural integrity | Appropriate checker completed, findings and exit interpretation reviewed; unresolved conditions recorded |
| Byte integrity | Trusted preincident or backup manifest, hash comparison of restored files; missing/unexpected files investigated |
| Application integrity | Schema, expected record counts, checkpoint serialization/version, transaction replay and a bounded smoke test |
| Security and service readiness | Ownership, access policy, mount configuration and application dependencies checked; owner approves restart |
| Recovery | Independent backup still recoverable, rollback available, incident evidence retained |

**Worked example 7 (I):** A manifest lists 200 files. 198 match, one is missing and one has a different digest. Match coverage is 198/200 × 100 = 99%. This is not a successful complete restore: two required objects are unverified. Byte match is only one criterion, and the reference must come from a trusted backup or preincident record. Never regenerate the expected manifest from the questionable restored data and call that verification.

An ML checkpoint requires more than a valid file hash: compare the expected model architecture, tensor dimensions, optimizer state, training step and dataset version using trusted tooling and safe loading mechanisms. A database needs its own consistency/recovery validation; a filesystem checker cannot enforce application transaction semantics. Do not deserialize arbitrary untrusted artifacts to test them. The next lesson explains the writeback and durability mechanisms behind these distinctions.

## 9. Guided laboratory — no real filesystem check

**Mode:** R/F; local ordinary GNU/Linux with Bash, util-linux fsck/findmnt and coreutils. Run the single Bash block as a new ordinary non-root Bash process in an authorized sandbox. It exits on unexpected conditions and stops subsequent checkpoints; no elevated identity, real devices or system mount changes. Do not run from a shared host account or untrusted home. The private directory must have no other writers or default ACL allowing others access; the mode alone is not proof of isolation from same-UID processes. If interrupted, use the printed private path and identity to locate the fixture; inspect exact contents and remove only its known files after confirming ownership, identity, no symlinks and no mounts. No recursive deletion or wildcard removal. If uncertainty remains, stop and ask the instructor.

Predict the seven checkpoint outcomes before running. The status-code decoder models documented normal results only. The `fsck -N` target is a text file intentionally NOT a filesystem; no actual checker is invoked, and no claim about its metadata consistency can follow. A missing checker is an expected possible P outcome, not a reason to switch to another device.

```bash
(
set -euo pipefail
export LC_ALL=C
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'non-root required'
capfields=0
while read -r key val rest; do
    case "$key" in CapEff:|CapPrm:) [[ $val =~ ^0+$ ]] || fail 'capabilities present'; capfields=$((capfields+1));; esac
done < /proc/self/status
[[ $capfields == 2 ]] || fail 'capability evidence unavailable'
for c in fsck findmnt stat mktemp chmod sha256sum cmp cp rm rmdir df id; do
    command -v "$c" >/dev/null || fail "missing required utility: $c"
done
cd -- "$HOME" || fail 'home unavailable'
[[ -d . && -w . && -O . ]] || fail 'authorized writable owned home required'
printf 'Dispatcher: '; fsck --version
for c in fsck.ext4 e2fsck fsck.xfs xfs_repair fsck.btrfs btrfs; do
    if command -v "$c" >/dev/null; then printf '%s available\n' "$c"; else printf '%s unavailable (P)\n' "$c"; fi
done
printf 'Containing filesystem: '; findmnt -n -o FSTYPE --target .
printf 'PASS 1: admission and availability (E)\n'

# Checkpoint 2: private ordinary files, not a filesystem image.
read -r available < <(df -B1 --output=avail . | { read -r header; read -r value; printf '%s\n' "$value"; })
[[ $available =~ ^[0-9]+$ ]] && (( available >= 16777216 )) || fail 'less than 16 MiB reported available'
umask 077
lab=$(mktemp -d "$PWD/fsck-awareness.XXXXXXXX") || fail 'fixture creation failed'
chmod 00700 -- "$lab"
[[ -d $lab && ! -L $lab && -O $lab && $(stat -c %a -- "$lab") == 700 ]] || fail 'unsafe fixture'
identity=$(stat -c '%d:%i' -- "$lab")
printf 'Recovery record: %q identity=%s\n' "$lab" "$identity"
cd -- "$lab"
set -o noclobber
printf 'not a filesystem\n' > placeholder.txt
printf 'sample,score\n1,42\n' > known-good.csv
printf 'sample,score\n1,41\n' > candidate.csv
set +o noclobber
declare -A original_ids
for f in placeholder.txt known-good.csv candidate.csv; do
    [[ -f $f && ! -L $f && -O $f && $(stat -c '%a:%h' -- "$f") == 600:1 ]] || fail 'unsafe ordinary fixture'
    original_ids[$f]=$(stat -c '%d:%i' -- "$f")
done
placeholder_identity=$(stat -c '%d:%i' -- placeholder.txt)
placeholder_hash=$(sha256sum -- placeholder.txt); placeholder_hash=${placeholder_hash%% *}
printf 'PASS 2: private fixture (E)\n'

# Checkpoint 3: dispatch PLAN only. Never remove -N or substitute a real device.
if plan=$(fsck -N -t ext4 "$lab/placeholder.txt" 2>&1); then rc=0; else rc=$?; fi
printf 'Plan status: %s\n' "$rc"
if (( rc == 0 )); then
    printf 'Planning returned success; actual checker execution remains P.\n'
elif (( rc == 8 )); then
    printf 'Planning returned operational error; actual checker execution remains P.\n'
else
    printf 'Unexpected plan status %s; inspect private diagnostic and stop.\n' "$rc" >&2
    fail 'unexpected planning result'
fi
# Redact the exact private directory from the diagnostic.
printf '%s\n' "${plan//"$lab"/LAB}"
[[ $(stat -c '%d:%i' -- placeholder.txt) == "$placeholder_identity" ]] || fail 'placeholder identity changed'
check_hash=$(sha256sum -- placeholder.txt); [[ ${check_hash%% *} == "$placeholder_hash" ]] || fail 'placeholder content changed'
printf 'PASS 3: plan result recorded and fixture unchanged (E; checker P)\n'

# Checkpoint 4: synthetic exit-condition decoding, not actual checker results.
for status in 0 1 2 4 5 8 12 16 32 128 64; do
    printf 'synthetic status=%d corrected=%d unresolved=%d operational=%d unknown=%d\n' \
      "$status" "$(( (status & 1) != 0 ))" "$(( (status & 4) != 0 ))" \
      "$(( (status & 8) != 0 ))" "$(( status & 64 ))"
done
(( (5 & 1) == 1 && (5 & 4) == 4 && (12 & 8) == 8 && (12 & 4) == 4 )) || fail 'status model mismatch'
printf 'PASS 4: bitwise status model (S)\n'

# Checkpoint 5: simplified allocation and reference model; no real disk metadata.
referenced=(8 9 12); allocated=(8 12 15)
contains() { local needle=$1 x; shift; for x in "$@"; do [[ $x == "$needle" ]] && return 0; done; return 1; }
missing=(); unexplained=()
for b in "${referenced[@]}"; do if ! contains "$b" "${allocated[@]}"; then missing+=("$b"); fi; done
for b in "${allocated[@]}"; do if ! contains "$b" "${referenced[@]}"; then unexplained+=("$b"); fi; done
[[ ${missing[*]} == 9 && ${unexplained[*]} == 15 ]] || fail 'allocation model mismatch'
recorded_links=1; observed_links=2
(( observed_links - recorded_links == 1 )) || fail 'link model mismatch'
printf 'Missing allocation=%s; unexplained allocation=%s; link discrepancy=%d\n' "${missing[*]}" "${unexplained[*]}" "$((observed_links-recorded_links))"
printf 'PASS 5: simplified structural model (S)\n'

# Checkpoint 6: demonstrate content verification and a non-overwriting copy.
expected=$(sha256sum -- known-good.csv); expected=${expected%% *}
actual=$(sha256sum -- candidate.csv); actual=${actual%% *}
[[ $expected != "$actual" ]] || fail 'expected content difference not found'
if cmp -s -- known-good.csv candidate.csv; then fail 'unexpected content match'; else cmp_rc=$?; fi
[[ $cmp_rc == 1 ]] || fail 'comparison error rather than difference'
[[ ! -e restored.csv && ! -L restored.csv ]] || fail 'restore destination exists'
cp --no-clobber -- known-good.csv restored.csv
[[ -f restored.csv && ! -L restored.csv && -O restored.csv ]] || fail 'restore object invalid'
restored=$(sha256sum -- restored.csv); restored=${restored%% *}
[[ $restored == "$expected" ]] && cmp -s -- known-good.csv restored.csv || fail 'restore mismatch'
[[ $(stat -c '%d:%i' -- known-good.csv) != $(stat -c '%d:%i' -- restored.csv) ]] || fail 'not a distinct file object'
original_ids[restored.csv]=$(stat -c '%d:%i' -- restored.csv)
printf 'Candidate digest mismatch confirmed; restored bytes match reference.\n'
printf 'PASS 6: synthetic restoration and integrity (E on ordinary files; recovery scenario S)\n'

# Checkpoint 7: guard exact fixture cleanup; no recursion.
[[ $(stat -c '%d:%i' -- .) == "$identity" && $(stat -c '%d:%i' -- "$lab") == "$identity" && ! -L $lab ]] || fail 'fixture identity mismatch'
[[ $(stat -c '%a' -- .) == 700 && -O . ]] || fail 'fixture permissions changed'
if findmnt --mountpoint "$lab" >/dev/null; then fail 'fixture became a mountpoint'; else mrc=$?; fi
[[ $mrc == 1 ]] || fail 'mountpoint lookup failed unexpectedly'
for f in placeholder.txt known-good.csv candidate.csv restored.csv; do
    [[ -f $f && ! -L $f && -O $f && $(stat -c %h -- "$f") == 1 ]] || fail 'cleanup object unsafe'
    [[ $(stat -c '%d:%i' -- "$f") == "${original_ids[$f]}" ]] || fail 'cleanup object identity changed'
done
rm -- placeholder.txt known-good.csv candidate.csv restored.csv
cd -- "$HOME"
[[ $(stat -c '%d:%i' -- "$lab") == "$identity" && ! -L $lab ]] || fail 'cleanup identity mismatch'
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'fixture remains'
printf 'PASS 7: cleanup verified (E)\n'
)
```

### Expected behavior and verification guidance

| Checkpoint | Expected observations | What is NOT established |
|---|---|---|
| 1 | Non-root, no effective/permitted capabilities; dispatcher and environment recorded; specific checker availability can differ | No actual storage health information |
| 2 | Exactly three initial files, private directory, regular non-filesystem placeholder | No filesystem created; no real disk target |
| 3 | Status 0 plan or status 8 operational limitation; placeholder identity and SHA-256 unchanged | No metadata checked; no zero-write guarantee for all other objects |
| 4 | 5 includes corrected/unresolved; 12 includes unresolved/operational; 64 flagged unknown | Not actual checker output |
| 5 | Missing block 9; unexplained block 15; reference-count difference 1 | No real allocation metadata altered |
| 6 | Candidate mismatch, restore match and distinct inode | Same-filesystem fixture is not independent backup, crash proof or application validation |
| 7 | Exact path absent after cleanup | No claim about secure physical erasure |

Record all checkpoint markers and tool versions; share only sanitized diagnostics. If the dispatcher returns operational failure, retain the raw message privately and record the actual observed checker availability and status. Do not infer the precise OS-level cause solely from one error string. If an unexpected status or checksum change appears, stop; preserve the fixture until reviewed. The proposed 16 MiB admission threshold is merely a conservative training guard for tiny ordinary files, not a filesystem-checker resource requirement. It is not a capacity reservation. No need to run real `fsck`, mount, formatting or imaging commands to complete this ordinary lab.

## 10. Optional supervised disposable-VM extension (P until executed)

This is a check-only acceptance plan, not a provisioning or repair recipe. Do not use an existing personal machine, host device, production volume, root filesystem or arbitrary `/dev` path. The instructor must provide a guest containing a pre-provisioned ext4 scratch filesystem with only synthetic data, a trusted manifest, independent backup/restore result and a console/recovery path. A VM snapshot is additional rollback protection, not the independent backup. Complete Lesson 38's practical backup prerequisites and Lesson 10 before this extension. No intentionally corrupted image is required. Filesystem creation and storage setup are outside this lesson (Lesson 44 owns practical provisioning).

| Step | Instructor-supervised acceptance checkpoint |
|---:|---|
| 1 | Verify guest isolation, authorization, device allowlist, synthetic data, storage capacity and independent backup recoverability; record exact version and expected ext4 type |
| 2 | Reconcile explicit source identity and storage layer using Lesson 14; confirm unique intended target and no other members or host mappings requiring coordination |
| 3 | Quiesce writers and use the approved ordinary unmount procedure from Lesson 15; independently verify relevant mount namespaces and direct/device users; stop if busy or ambiguous |
| 4 | Record checker version and exact installed manual; document read-only behavior, journal state limitations and stop conditions; no automatic repair |
| 5 | Instructor only: the documented single-target `e2fsck -n DEVICE` form, substituting only the independently admitted unmounted scratch target; capture stdout, stderr, status and duration; do not add repair flags |
| 6 | Interpret result using e2fsck's own status table; check for skipped stages, dirty journal, unexpected writes or operational errors; no automatic retry, repair or log replay |
| 7 | Reconfirm target identity and offline state; preserve report and independently verified backup. If the result is uncertain or nonclean, stop with guest isolated |
| 8 | Restore known-good synthetic dataset from independent backup to a separately admitted safe destination; compare trusted manifest, expected record count and approved smoke test; verify original evidence remains intact |

The exact guest device path, approval, mount checks and checker status must be recorded locally by the instructor. `e2fsck -n` does not by itself establish offline state or correct device identity; check-only is not a substitute for backup. If the backup restoration is not admitted or cannot be verified, the guest checkpoint remains pending. No real repair is authorized even in this extension. A clean check on a prepared scratch filesystem demonstrates the procedure and evidence capture, not successful repair of corruption. Actual XFS/Btrfs offline tests and any specialist repair are outside this exercise.

## 11. Troubleshooting, compatibility and engineering applications

| Observation | Reasoning and safe decision |
|---|---|
| `fsck -N` status 8 | Planning limitation: inspect diagnostic and executable availability; do not equate with corruption |
| `fsck -M` status 0 | It may have skipped a mounted target; independently confirm actual checker execution |
| `fsck.xfs` status 0 | No-op compatibility path may be involved; use appropriate supported XFS assessment through owner |
| `e2fsck -n` reports dirty journal | Offline no-write view may not reflect recovered state; preserve evidence and escalate |
| `xfs_repair -n` status 2 | Dirty log may prevent inspection; no log clearing; expert decides on working copy |
| Read-only Btrfs structural check finds errors | Preserve original, review supported diagnostic/recovery path; do not use repair by default |
| I/O errors increase during reads | Stop repeated checking; escalate media/transport acquisition |
| Mount query shows overlay | Current namespace does not prove physical backing; use authorized host/platform evidence |
| Restored hash matches but application fails | Check trusted expected version, schema, dependency and transaction state; not a filesystem proof |

**Native Linux / VM:** the instructor can usually establish device and mount ownership if it is a dedicated guest with scratch storage. Tools and supported features vary across Debian/Ubuntu, Fedora/RHEL and other releases. **WSL:** Windows-managed volumes and virtual disks have separate host ownership and recovery rules; do not use Linux block-device assumptions against them. **Containers:** block nodes and mounts may be hidden; no privilege escalation, host namespace inspection or device attachment for the lesson. **Cloud and network filesystems:** coordinate provider snapshots, volume lifecycle and recovery support; remote server-side consistency is not established by client-side fsck. **Shared storage:** coordinate every writer and host, not only the current shell. A checker installed in a container does not authorize host recovery.

| Engineering role | Application | Evidence beyond a checker |
|---|---|---|
| Software/backend | Interrupted service storage or database transaction | Database recovery logs, transaction validation, smoke tests |
| Data engineering | Truncated partition/dataset or stale mount | Manifest, schema, row count, lineage, reproducible pipeline rerun |
| ML engineering | Incomplete model checkpoint | Trusted digest, safe format validation, architecture and step verification |
| DevOps/SRE | Storage incident and controlled recovery | Change ticket, mount/device identity, backup restore drill, health checks |
| Platform/AI infrastructure | Shared model store, RAID/LVM-backed volumes | Correct layer, provider health, independent replicas/backups and SLO impact |

Trade-off: taking a service offline reduces availability but improves the reliability and safety of structural assessment. A working copy consumes additional capacity and time but protects original evidence. Automated repair may reduce intervention, but is inappropriate when the correct target, state and consequences are uncertain. Define recovery time and recovery point objectives with service owners; neither is demonstrated by a local check. Prefer a validated replacement/restore plan over improvised repair when appropriate.

## 12. Independent exercises, evidence and mastery gate

Do not copy the worked-example answers. Submit predictions, reasoning, actual safe evidence or P with a concrete missing prerequisite. Do not run additional device checks.

1. Draw the storage stack for a filesystem on an LV on a RAID mapping. Label the correct conceptual checker target and explain why checking a RAID member is wrong.
2. Given abstract referenced blocks {3, 4, 10, 11} and allocated blocks {3, 8, 10, 11}, identify discrepancies and explain two reasons the model is not a real repair recipe.
3. Explain why a clean journal replay and a complete model checkpoint are independent outcomes.
4. Decode synthetic generic statuses 3, 20, 36 and 129. Include conditions requiring escalation and explain why signal context matters.
5. Compare a dry-run status 0, a skipped mount status 0 and a completed checker status 0 in an evidence table.
6. For a dirty XFS log and a no-modify assessment that cannot proceed, identify the owner-approved next decision and explicitly reject unsafe shortcuts.
7. Compare Btrfs structural check and scrub, including redundancy and checksum limitations.
8. Design a recovery admission record for an ext4 scratch volume with duplicate UUID evidence; determine what would block execution.
9. Plan the minimum illustrative storage for a 72 GiB full image, a second full working copy, a 24 GiB restored dataset and 15% headroom on the total. Explain assumptions.
10. A synthetic manifest contains 450 expected objects: 442 match, 5 missing, 3 mismatched. Calculate match coverage and propose acceptance conditions.
11. Run §9 independently in an admitted environment, vary only the in-memory status or allocation records after predicting results, and submit sanitized evidence. Do not change the dry-run operand or create any device.
12. Produce a one-page incident decision record for rising I/O errors on a shared model volume. Explain how to preserve evidence and coordinate all writers without repair.
13. Defend a proposed return-to-service decision where structural checking succeeded but a database or checkpoint smoke test failed. Explain what would be required before reopening traffic.

### Evidence template

```text
Incident / exercise ID:
Scope and explicit authorization:
Environment / versions / evidence type (D I S E P):
Target alias and independently confirmed layer (or not applicable):
Expected mount state / observed state / limits:
Backup and restore-test evidence (or P):
Exact command and mode, sanitized inputs:
Predicted outcome / actual output / status:
Skipped stages, uncertainty or discrepancy:
Content and application validation:
Stop / escalation / recovery decision:
Reviewer and follow-up verification:
```

### Proposed mastery rubric (20 points)

| Criterion | Points |
|---|---:|
| Structural and application integrity distinctions, causes and symptoms | 4 |
| Dispatcher, status-bit interpretation and filesystem-specific tool selection | 4 |
| Offline identity, authorization, backup and evidence-preservation plan | 5 |
| Safe practical execution or accurately classified pending evidence | 3 |
| Independent restore validation, escalation and engineering communication | 4 |

Proposed theory/ordinary-lab gate: at least 16/20, correct all safety-critical decisions, explain the mechanism without notes, and distinguish simulation from actual execution. No marks can compensate for unsafe target choice, repair of an active/primary filesystem, bypassing authorization, missing backup gate, or claiming a no-op status proves integrity. Guest competency remains P until the supervised extension is actually completed and reviewed; a pending guest is not failure of an honestly documented awareness exercise. If ordinary lab utilities are absent, document the blocked evidence rather than marking its execution complete. Repeat only the safe portion after correction. Learner mastery is not established by the author-side tests.

**Handoff:** proceed to [Lesson 18 — sync, buffered writes and data durability](18-sync-buffered-writes-and-data-durability.md) after the current awareness gate. [Lesson 22 — checksum verification](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) develops manifest integrity; [Lesson 38 — backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) provides full restoration practice; [Lesson 44 — practical GPT/filesystem/LVM](../SC12-Practical-Storage-LVM-Swap-and-Network-Filesystems/44-gpt-partitions-filesystems-and-lvm-practical-basics.md) owns actual provisioning. Do not advance to administrative recovery before its prerequisites and approval are satisfied.
