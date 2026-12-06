# Lab 08 — Backup and Restore Drill in Sandbox

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Directory:** `Labs/`  
**File:** `08-backup-and-restore-drill-in-sandbox.md`  
**Scheduled position:** 58/70  
**Suggested active study:** 3–4 hours including independent practice (proposed).

> **Safety boundary:** All executable activities use a newly created, private Linux-native scratch directory, one ordinary user and tiny synthetic data. Never substitute a home directory, actual dataset, model checkpoint, system configuration, production backup or external storage path. Do not use root, `sudo`, remote rsync, deletion synchronization, recursive forced removal, disk mounts or automated retention deletion. Preserve the source and accepted generation throughout the recovery exercise. Final disposal is a separate, explicit decision after restoring the original namespace and recording evidence. A backup on the same filesystem is a training simulation, not a separate failure domain.

## 1. Mission, prerequisites and learning outcomes

### 1.1 Engineering mission

You are responsible for a small dataset and a model-version marker. A preprocessing job has stopped; its files are quiescent and the owner has approved a capture. The owner needs the data and model marker, not a disposable cache. You must prove that a new recovery point contains exactly the approved files, restore that point while the source pathname is unavailable, and detect an intentionally altered recovery copy. At no point may you repair a failed restore by silently copying the original source, updating the reference manifest from the failed candidate, or modifying the accepted generation.

A completed backup command is a transfer observation. A recoverable backup is an independently accepted state with sufficient data, metadata, context, dependencies and authorized recovery access for a specific workload. This lab builds the second habit. It is not a live database backup, a security certification, a disaster-recovery test against a physical disk failure or a production retention system.

### 1.2 Prerequisite reuse

Read [Labs/README](README.md) and the module's admission policies before formal execution. If that guide has not yet been generated, keep this exercise in review status; do not treat its presence as a waiver. Review the Stage 1 overview and the preceding Linux command-line module. Reuse, rather than repeat, the following lessons.

| Curriculum reference | Required skill |
|---|---|
| [38 — Backup, copy, rotation, restore and verification](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) | Define a recovery point, generations, failure domains, RPO/RTO and verification |
| [39 — rsync local backups, dry run and exclude](../SC10-Backups-Synchronization-and-Restore/39-rsync-local-backups-dry-run-and-exclude.md) | Predict transfer root, path layout, exclusions, preview and overwrite risks |
| [19 — tar](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md), [20 — codecs](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md), [21 — ZIP](../SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | Distinguish archives from directory copies; do not repeat archive construction here |
| [22 — Checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [23 — Comparisons](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Verify trusted manifests and distinguish differences from errors |
| [Permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Owner, group, mode, traversal and restricted access |
| [Capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md), [mount identity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md) | Identify the actual containing filesystem and resource headroom |
| [Durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Distinguish logical verification from crash persistence |
| [Lab 01](01-filesystem-map-and-inode-inspection.md), [Lab 03](03-disk-capacity-and-inode-diagnosis.md), [Lab 04](04-archive-checksum-and-restore-verification.md) | Reuse safe fixture, capacity, inventory, manifest and restore evidence |

Before starting, predict what `source/` means in rsync, explain why SHA-256 cannot check permissions, and identify a failure that destroys both local directories. Explain how you know that the source is quiescent. If you cannot explain these, revisit the prerequisites and attempt a smaller dry-run exercise before continuing.

### 1.3 Objectives and evidence convention

At completion you should be able to define a capture contract; create a named generation without overwriting old ones; inspect the plan before copying; prove that an exclusion did not remove required data; use a manifest prepared before capture; verify names, types, counts, modes, lengths and hashes; simulate source unavailability without destruction; compare a measured recovery-point age and recovery duration with targets; discriminate corruption, missing files, extra files and metadata drift; recover again from the accepted generation; restore the source namespace and dispose of approved fixtures only.

D = documented behavior; I = illustrative/predicted result; S = simulated incident; E = actually observed execution with an identified environment; P = pending. Commands and predictions in this learner guide are not your E evidence. Record your own outcomes and discrepancies. A mentor must review them independently. Suggested targets and budgets below are lab design choices, not universal standards.

## 2. Environment admission, resources and safety

### 2.1 Required environment and tooling

Use an authorized Debian/Ubuntu-style Linux guest or an equivalent GNU/Linux sandbox with a normal unprivileged identity, trusted utilities, `/proc/uptime`, and a private local `/tmp` on a Linux-native filesystem. A disposable VM is preferred; a container is adequate for this bounded directory exercise if the mount and filesystem semantics match. WSL Linux-native storage may work, but do not run on Windows-mounted paths without an independent compatibility review. No second disk, additional account, service or network connection is required. The same-mount restriction deliberately models rather than proves a separate failure domain.

| Tool | Purpose |
|---|---|
| Bash, `id`, `mktemp`, `realpath`, `stat`, `findmnt` | Admission, private workspace, type/identity/metadata checks |
| `df`, `du` | Byte and inode headroom; compare logical and allocated storage |
| `mkdir`, `chmod`, `printf`, `cat`, `cp`, `mv`, `rm`, `rmdir` | Controlled fixture creation, copy, namespace simulation and exact cleanup |
| `sha256sum`, `cmp`, `sort`, `awk`, `tee`, `date` | Reference integrity, independent evidence, plan inspection and timings |
| `rsync` (optional) | Local preview and reviewed transfer; fallback is explicit `cp -a` |

Use the installed distribution manuals and verify versions. Do not install missing tools as part of this exercise. If a mandatory tool is absent, stop and use an authorized compatible guest. If only rsync is absent, use the explicit-copy alternative, document the missing tool and mark rsync execution P; it is optional in the roadmap. No command sends network traffic. Shell functions below deliberately use fixed synthetic names; they are not a generic backup program.

### 2.2 Capture and restore contract

| Item | Lab decision | Why it matters |
|---|---|---|
| Source | Fresh synthetic files, no other writers | A manifest cannot repair an inconsistent capture |
| Include | `.version`, `records.csv`, `models/weights.txt` | Hidden version, dataset and model marker are required |
| Exclude | Root-level `cache.tmp` only | Explicitly regenerable test cache, not a blanket wildcard |
| Generation | `G1/` under the fresh workspace | Never merge with, replace or delete an existing generation |
| Required metadata | Directory modes and regular-file modes; current owner and single-link regular files | Metadata is separate from bytes; scope is deliberately small |
| Recovery destination | Fresh `restore/`, then `recovered/` | No overwriting a source or earlier restoration |
| RPO target | Recovery-point age at incident no more than 300 seconds | A proposed maximum age for the drill, not a guarantee of lost transactions |
| RTO target | Verified first recovery no more than 60 seconds after simulated incident | Includes rename, validation, copy and acceptance; no actual service cutover |
| Resource envelope | At least 16 MiB available and 64 free inodes before setup; tiny fixed files and logs, each at most 16 KiB | Preliminary screening, not a quota or strict storage reservation |

Owner approval includes the scope, identity, destination and exclusion. A second reviewer should confirm that a required file is not mislabeled as cache. In practice, capture application dependencies such as schema version, model/tokenizer configuration and credentials through approved mechanisms, not by copying secrets into an ordinary manifest. A dataset may be reconstructible from immutable inputs and a recorded transform, but that is a recovery dependency, not justification for silently excluding it.

```text
private lab root (0700; one local mount)
  source/                 original synthetic input
    .version              3 bytes, 0600
    records.csv          19 bytes, 0640
    models/              0750
      weights.txt        11 bytes, 0600
    cache.tmp            10 bytes, 0600 — intentionally excluded
  selected.sha256        pre-copy reference, three files
  full.sha256            pre-copy reference, four files
  G1/                    new verified generation (no cache)
  plan.log / copy.log    preview and transfer evidence
  source-held/           temporary name of source during incident (not a second copy)
  restore/               first fresh validated recovery
  damaged/               isolated negative-test copy
  recovered/             another fresh recovery from G1
  restore.log            recovery verification evidence
```

`source/` and `source-held/` are mutually exclusive names during the guided workflow. The final root contains `source/` again. The four original files contain 43 bytes; the selected payload is 33 bytes. Directory entries, filesystem blocks, logs, manifests and any copy-on-write effects mean allocated space is not equal to those lengths. No sparse-file expansion, compression, retention pruning, hard-link deduplication or crash-durability test is required.

### 2.3 Execution and stop rules

Start a dedicated interactive Bash shell as the ordinary authorized user (`bash --noprofile --norc` from an approved terminal), not your everyday shell. Read a full block before executing it. Run A–G in order in the same shell; variables and functions are session-local. `set -euo pipefail` stops many unexpected failures; it does not guarantee safety. Explicit guards reject key failed queries even in conditional contexts. Do not paste a later block after an earlier failure, do not reset a guard variable to force a pass, and do not use `set +e` to bypass a failure. A stopped shell leaves the synthetic workspace for inspection; no automatic destructive trap is installed. Record the path before proceeding.

The exercise assumes no other process with access is changing the workspace. Guards are not race-proof and cannot defend against a hostile same-UID process, privileged mount changes or a malicious utility. All paths are fixed, absolute, local, distinct and newly created. Reject symbolic links, extra entries, cross-mount objects and regular files with multiple hard links. Stop if there are unexpected files, permissions, mount identities, resource readings or reference changes. Do not investigate by reading an unknown file, traversing an unexpected directory, or recursively deleting it. Seek authorized help and preserve the last accepted generation.

## 3. Activity A — create the private fixture and verify boundaries

**Predict first:** What are the root mount, free space, free inode count and identity in your current guest? Which values are environment-dependent? Why can two different inode numbers still share a failure domain?

The following block creates the original fixture and records helper functions. Functions return errors rather than continuing on failed observations. `dir_ok` checks that the directory is real, owned by the current user, on the recorded mount and has the expected mode. `file_ok` checks regular-file identity, link count, mount, size and mode. `entries_ok` compares the literal top-level names via Bash arrays with hidden files included, not a recursive traversal. The functions only support this private fixture and assume no concurrent mutations.

```bash
set -euo pipefail
export LC_ALL=C
umask 077
unset GLOBIGNORE
shopt -s dotglob nullglob
fail() { printf 'HOLD: %s\n' "$*" >&2; }
(( EUID != 0 )) || { fail 'ordinary user required'; exit 64; }
for t in id mktemp realpath stat findmnt df du mkdir chmod cp mv rm rmdir sha256sum cmp sort awk tee date cat; do
  command -v "$t" >/dev/null || { fail "missing $t"; exit 64; }
done
[[ $(realpath -e -- /tmp) == /tmp ]] || { fail 'unexpected scratch path'; exit 64; }
bytes=$(df -B1 --output=avail /tmp | awk 'NR==2 {print $1}')
inodes=$(df --output=iavail /tmp | awk 'NR==2 {print $1}')
[[ $bytes =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || { fail 'unusable capacity readings'; exit 64; }
(( bytes >= 16777216 && inodes >= 64 )) || { fail 'insufficient headroom'; exit 64; }
lab=$(mktemp -d /tmp/lab58.XXXXXXXX)
printf 'WORKSPACE=%s\n' "$lab"
uid=$(id -u)
mount_id=$(findmnt -n -o ID -T "$lab")
[[ $mount_id =~ ^[0-9]+$ ]] || { fail 'mount query unusable'; exit 64; }
root_id=$(stat -c '%d:%i' -- "$lab")
mount_ok() {
  local actual
  actual=$(findmnt -n -o ID -T "$1") || return 1
  [[ $actual =~ ^[0-9]+$ && $actual == "$mount_id" ]] || return 1
}
root_ok() {
  local canonical meta
  [[ $lab =~ ^/tmp/lab58\.[A-Za-z0-9]{8}$ && ! -L $lab && -d $lab ]] || return 1
  canonical=$(realpath -e -- "$lab") || return 1
  meta=$(stat -c '%d:%i:%u:%a' -- "$lab") || return 1
  [[ $canonical == "$lab" && $meta == "$root_id:$uid:700" ]] || return 1
  mount_ok "$lab"
}
path_ok() {
  local canonical
  root_ok || return 1
  [[ $1 == "$lab/"* && ! -L $1 ]] || return 1
  canonical=$(realpath -e -- "$1") || return 1
  [[ $canonical == "$1" ]] || return 1
  mount_ok "$1"
}
dir_ok() {
  local meta
  [[ -d $1 && ! -L $1 ]] && path_ok "$1" || return 1
  meta=$(stat -c '%u:%a' -- "$1") || return 1
  [[ $meta == "$uid:$2" ]]
}
file_ok() {
  local meta owner links mode size
  [[ -f $1 && ! -L $1 ]] && path_ok "$1" || return 1
  meta=$(stat -c '%u %h %a %s' -- "$1") || return 1
  read -r owner links mode size <<< "$meta"
  [[ $owner == "$uid" && $links == 1 && $mode == "$2" && $size =~ ^[0-9]+$ ]] || return 1
  (( size <= 16384 )) || return 1
  if [[ $# == 3 ]]; then [[ $size == "$3" ]] || return 1; fi
}
entries_ok() {
  local dir=$1 entry name allowed expected
  shift
  local -a actual=("$dir"/*)
  [[ ${#actual[@]} == $# ]] || return 1
  for entry in "${actual[@]}"; do
    name=${entry##*/}; allowed=0
    for expected in "$@"; do [[ $name != "$expected" ]] || allowed=1; done
    (( allowed == 1 )) || return 1
  done
}
absent() { [[ ! -e $1 && ! -L $1 ]]; }
newdir() {
  root_ok && [[ $1 == "$lab/"* ]] && absent "$1" || return 1
  mkdir -m 700 -- "$1"
}
root_ok
newdir "$lab/source"
mkdir -m 750 -- "$lab/source/models"
printf 'v1\n' > "$lab/source/.version"
printf 'id,value\n1,10\n2,20\n' > "$lab/source/records.csv"
printf 'weights-v1\n' > "$lab/source/models/weights.txt"
printf 'ephemeral\n' > "$lab/source/cache.tmp"
chmod 640 -- "$lab/source/records.csv"
# Capture point: no more changes to source bytes or modes until recovery ends.
point_epoch=$(date +%s)
printf 'CAPTURE_EPOCH=%s MOUNT_ID=%s UID=%s\n' "$point_epoch" "$mount_id" "$uid"
stat -c '%a %s %n' -- "$lab/source/.version" "$lab/source/records.csv" "$lab/source/models/weights.txt" "$lab/source/cache.tmp"
df -h -- "$lab"
df -i -- "$lab"
```

**Expected (I):** Four file rows with lengths 3, 19, 11 and 10 bytes and respective modes 600, 640, 600 and 600. The root and source directories are 700, model directory 750. Mount ID, UID, actual path and capacity vary. No network/device reads or whole-filesystem traversal. `df -B1` expresses available bytes; `df --output=iavail` counts available inodes where meaningful. A filesystem can have quota limits or concurrent allocations that the preliminary checks do not represent. If inode information is unavailable, stop; do not substitute a fabricated number.

`mktemp -d` creates a unique directory. `realpath -e` requires existing components and canonicalizes them. `stat` observes file identity and selected metadata; comparing device and inode is not a physical-storage guarantee. `findmnt -T` identifies the mount containing the path; the explicit query status is necessary because comparing two empty results could falsely pass. `dotglob` includes hidden files, `nullglob` avoids a literal unmatched wildcard. `entries_ok` is not a general inventory system for arbitrary trees; it uses exact known names and does not follow unexpected entries.

## 4. Activity B — define independent references and inspect the plan

**Predict first:** The selected generation should have three files and one subdirectory, not four files. Does a hash list with only three names prove the absence of a fourth file? What happens if a reference is regenerated from a damaged candidate? Why is the manifest generated before the copy?

The capture contract is defined by literal expected names and lengths, not inferred from whatever a copy produces. The reference hashes are generated while the source is quiescent and stored outside the generation. Keep the hashes of the reference files in the same lab shell and record them independently in the evidence record. This guards against accidental reference drift, not a malicious same-user replacement of both references and verifier.

```bash
selected_shape() {
  local tree=$1
  dir_ok "$tree" 700 || return 1
  entries_ok "$tree" .version records.csv models || return 1
  dir_ok "$tree/models" 750 && entries_ok "$tree/models" weights.txt || return 1
  file_ok "$tree/.version" 600 3 && file_ok "$tree/records.csv" 640 19 && file_ok "$tree/models/weights.txt" 600 11 || return 1
}
full_shape() {
  local tree=$1
  dir_ok "$tree" 700 || return 1
  entries_ok "$tree" .version records.csv models cache.tmp || return 1
  dir_ok "$tree/models" 750 && entries_ok "$tree/models" weights.txt || return 1
  file_ok "$tree/.version" 600 3 && file_ok "$tree/records.csv" 640 19 && file_ok "$tree/models/weights.txt" 600 11 && file_ok "$tree/cache.tmp" 600 10 || return 1
}
digest() { sha256sum -- "$1" | awk '{print $1}'; }
full_shape "$lab/source"
# Compare the source to the independent literal input specification.
cmp -s -- "$lab/source/.version" <(printf 'v1\n')
cmp -s -- "$lab/source/records.csv" <(printf 'id,value\n1,10\n2,20\n')
cmp -s -- "$lab/source/models/weights.txt" <(printf 'weights-v1\n')
cmp -s -- "$lab/source/cache.tmp" <(printf 'ephemeral\n')
absent "$lab/selected.sha256" && absent "$lab/full.sha256" || { fail 'admission or verification failed'; exit 1; }
(cd "$lab/source" && sha256sum -- .version records.csv models/weights.txt) > "$lab/selected.sha256"
(cd "$lab/source" && sha256sum -- .version records.csv models/weights.txt cache.tmp) > "$lab/full.sha256"
selected_digest=$(digest "$lab/selected.sha256")
full_digest=$(digest "$lab/full.sha256")
reference_ok() {
  local a b
  file_ok "$lab/selected.sha256" 600 && file_ok "$lab/full.sha256" 600 || return 1
  a=$(digest "$lab/selected.sha256") && b=$(digest "$lab/full.sha256") || return 1
  [[ $a == "$selected_digest" && $b == "$full_digest" ]] || return 1
}
verify_selected() {
  local tree=$1
  reference_ok && selected_shape "$tree" || return 1
  (cd "$tree" && sha256sum --strict -c "$lab/selected.sha256") || return 1
  cmp -s -- "$tree/.version" <(printf 'v1\n') || return 1
  cmp -s -- "$tree/records.csv" <(printf 'id,value\n1,10\n2,20\n') || return 1
  cmp -s -- "$tree/models/weights.txt" <(printf 'weights-v1\n') || return 1
  printf 'ACCEPT selected tree: %s\n' "$tree"
}
verify_full() {
  reference_ok && full_shape "$1" || return 1
  (cd "$1" && sha256sum --strict -c "$lab/full.sha256") || return 1
}
reference_ok
printf 'SELECTED_MANIFEST_SHA256=%s\nFULL_MANIFEST_SHA256=%s\n' "$selected_digest" "$full_digest"
cat -- "$lab/selected.sha256"
# Choose rsync when present, or explicitly choose the optional cp branch.
method=${LAB58_COPY_METHOD:-auto}
case "$method" in
  auto) if command -v rsync >/dev/null; then method=rsync; else method=cp; fi ;;
  rsync) command -v rsync >/dev/null || { fail 'rsync unavailable'; exit 64; } ;;
  cp) : ;;
  *) fail 'invalid method'; exit 64 ;;
esac
newdir "$lab/G1"
entries_ok "$lab/G1"
absent "$lab/plan.log"
if [[ $method == rsync ]]; then
  rsync -a --no-owner --no-group --no-devices --no-specials --dry-run --itemize-changes --exclude='/cache.tmp' -- "$lab/source/" "$lab/G1/" | tee "$lab/plan.log"
  planned=$(awk '$1 ~ /^>f/ {print $2}' "$lab/plan.log" | sort)
  [[ $planned == $'.version\nmodels/weights.txt\nrecords.csv' ]]
  plan_text=$(cat -- "$lab/plan.log")
  [[ $plan_text != *cache.tmp* ]]
else
  printf '%s\n' '.version' 'records.csv' 'models/weights.txt' 'EXCLUDE cache.tmp' | tee "$lab/plan.log"
fi
entries_ok "$lab/G1"
file_ok "$lab/plan.log" 600
plan_digest=$(digest "$lab/plan.log")
verify_full "$lab/source"
printf 'METHOD=%s; destination still empty; review before copying.\n' "$method"
```

Expected (I): the selected manifest has three lines (64 hexadecimal digest characters followed by the filename in each line); `G1/` remains empty. With rsync the itemized preview includes three new-file actions and may show a directory action for `models/` or root metadata. Root-level `/cache.tmp` is anchored to the transfer root (not the operating system root), and is excluded. The hidden `.version` is included because rsync traverses the directory contents, not a shell `*` expansion. The source trailing slash means contents of `source`, rather than a new nested directory named `source`. The cp branch lists the precise allowlist, not a tool-generated dry run. Its excluded entry is printed to make the policy explicit.

`-a` includes recursive transfer and preservation requests for permissions, timestamps, links and other attributes. Here we explicitly disable owner/group changes, devices and special files; the admitted tree has only regular files and directories. ACLs, xattrs, hard-link topology and security labels are outside the selected verification contract. The archive flag alone is not a proof that every metadata class was preserved. `--dry-run` previews changes and `--itemize-changes` describes them; neither freezes the source or reserves space. A later real transfer may differ if the environment changes. Review both the output and the independently specified expected set, and do not proceed if either differs. The plan digest is retained in the session and checked again before copy to detect accidental plan-file drift.

The `sha256sum --strict -c` input is the previously verified, locally generated reference with fixed relative paths. Never apply this pattern to an arbitrary untrusted checksum file containing unknown absolute paths, traversal or escaped names. The digest of a manifest is only meaningful if its expected value is independently protected. It does not establish authenticity by itself. In production protect the reference with separate authorization, independent storage and, where appropriate, authenticated metadata.

## 5. Activity C — reviewed creation of the generation

**Manual approval:** Inspect the actual `WORKSPACE`, source, receiver, mount, selected manifest digests and plan. Confirm G1 is empty and the source still matches the full reference. Type `COPY` only after approving the exact scope. Never add `--delete`, `--inplace`, `--remove-source-files`, a remote destination or a wildcard. No automatic retries. A failed copy is an incomplete generation, not a backup. Preserve it for investigation; a replacement requires a distinct fresh name and reviewer approval.

```bash
root_ok && dir_ok "$lab/G1" 700 && entries_ok "$lab/G1" || { fail 'admission or verification failed'; exit 1; }
reference_ok && verify_full "$lab/source" || { fail 'admission or verification failed'; exit 1; }
file_ok "$lab/plan.log" 600
[[ $(digest "$lab/plan.log") == "$plan_digest" ]]
printf 'Review %s -> %s using %s\n' "$lab/source/" "$lab/G1/" "$method"
read -r -p 'Type COPY after inspecting the plan: ' approval
[[ $approval == COPY ]] || { fail 'copy not approved'; exit 64; }
# Recheck after the human decision.
root_ok && dir_ok "$lab/G1" 700 && entries_ok "$lab/G1" && verify_full "$lab/source" || { fail 'admission or verification failed'; exit 1; }
file_ok "$lab/plan.log" 600
[[ $(digest "$lab/plan.log") == "$plan_digest" ]]
absent "$lab/copy.log"
if [[ $method == rsync ]]; then
  rsync -a --no-owner --no-group --no-devices --no-specials --itemize-changes --exclude='/cache.tmp' -- "$lab/source/" "$lab/G1/" | tee "$lab/copy.log"
  copied=$(awk '$1 ~ /^>f/ {print $2}' "$lab/copy.log" | sort)
  [[ $copied == $'.version\nmodels/weights.txt\nrecords.csv' ]]
else
  cp -av -- "$lab/source/.version" "$lab/source/records.csv" "$lab/source/models" "$lab/G1/" | tee "$lab/copy.log"
fi
verify_selected "$lab/G1"
verify_full "$lab/source"
absent "$lab/G1/cache.tmp"
# Record generation identity and acceptance after actual verification.
generation_id=$(stat -c '%d:%i' -- "$lab/G1")
printf 'GENERATION=G1 ID=%s CAPTURE_EPOCH=%s ACCEPTED_EPOCH=%s\n' "$generation_id" "$point_epoch" "$(date +%s)"
du -s -B1 -- "$lab/source" "$lab/G1"
du -s --apparent-size -B1 -- "$lab/source" "$lab/G1"
```

Expected (I): successful command status and all three SHA-256 check rows `OK` for G1; full-source reference still passes; no cache entry. The source is not a read-only mount: quiescence is the agreement that no writer changes it. Full pre/post manifest verification detects persistent changes to this tiny fixture, but does not prove that a live mutable dataset was consistent throughout a copy. Compare actual `du` output with the 33-byte selected content length; directory accounting and allocation differ. Do not infer storage savings by subtracting directory sizes across unrelated filesystems.

A dry run followed by a copy into a new generation is safer than writing to a populated receiver, but still requires capacity, permissions, stable mount identity and independent verification. `cp -a` on this allowlist is an alternative, not an rsync incremental algorithm; local copying may use efficient storage facilities and sharing beneath filesystem semantics. Separate directory entries and inode identities do not establish separate physical media. Record the actual branch, including optional tool status, and never label a cp plan as a live rsync test.

## 6. Activity D — simulate unavailable source and restore without consulting it

**Incident S:** the source path is unavailable. In the fixture only, rename it to `source-held/` on the same mount. This is a reversible namespace simulation, not a data-loss event. No file is deleted, no permissions are weakened, and no storage device is detached. The restore uses only G1 and the previously prepared reference and literal specification; it must not read `source-held/` or reconstruct the dataset by writing literals to the destination. The literal comparisons validate, not construct, restored data.

Measure age from the quiescent capture point to the simulated incident, not from the copy completion time. Measure recovery duration from immediately before the simulated rename to successful verification. Use the first field of `/proc/uptime` as a boot-relative elapsed reading (includes suspend time on Linux); wall-clock timestamps are for the capture and incident record. A clock step or invalid reading makes the wall-clock age unreliable. An actual outage includes detection, decision, access, provisioning, application verification and authorized cutover; this drill measures only its own defined boundary.

```bash
root_ok && verify_selected "$lab/G1" && verify_full "$lab/source" || { fail 'admission or verification failed'; exit 1; }
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
absent "$lab/source-held" && absent "$lab/restore" && absent "$lab/restore.log" || { fail 'admission or verification failed'; exit 1; }
printf 'Simulate source unavailability without deletion.\n'
read -r -p 'Type RESTORE after confirming G1 and source preservation: ' approval
[[ $approval == RESTORE ]] || { fail 'restore not approved'; exit 64; }
root_ok && verify_selected "$lab/G1" && verify_full "$lab/source" || { fail 'admission or verification failed'; exit 1; }
absent "$lab/source-held" && absent "$lab/restore" && absent "$lab/restore.log" || { fail 'admission or verification failed'; exit 1; }
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
uptime_now() { awk 'NR==1 && $1 ~ /^[0-9]+\.[0-9]+$/ {print $1; ok=1} END {if (!ok) exit 1}' /proc/uptime; }
incident_epoch=$(date +%s)
start_elapsed=$(uptime_now)
# mv -T prevents treating an existing destination directory as a parent.
mv -T -- "$lab/source" "$lab/source-held"
absent "$lab/source" && dir_ok "$lab/source-held" 700 || { fail 'admission or verification failed'; exit 1; }
newdir "$lab/restore"
entries_ok "$lab/restore"
# No original-source payload is read below.
cp -a -- "$lab/G1/.version" "$lab/G1/records.csv" "$lab/G1/models" "$lab/restore/"
verify_selected "$lab/restore" | tee "$lab/restore.log"
absent "$lab/source"
end_elapsed=$(uptime_now)
restore_seconds=$(awk -v s="$start_elapsed" -v e="$end_elapsed" 'BEGIN {if (e<s) exit 1; printf "%.2f",e-s}')
[[ $point_epoch =~ ^[0-9]+$ && $incident_epoch =~ ^[0-9]+$ ]]
if (( incident_epoch >= point_epoch )); then
  age=$((incident_epoch-point_epoch))
else
  age=UNKNOWN
fi
printf 'RECOVERY_POINT_AGE_SECONDS=%s TARGET=300\nRESTORE_SECONDS=%s TARGET=60\n' "$age" "$restore_seconds" | tee -a "$lab/restore.log"
if [[ $age == UNKNOWN ]]; then printf 'RPO age: unknown (clock changed)\n';
elif (( age <= 300 )); then printf 'RPO age screen: within target\n';
else printf 'RPO age screen: missed target\n'; fi
awk -v t="$restore_seconds" 'BEGIN {print "RTO drill screen: " (t<=60?"within target":"missed target")}'
```

Expected (I): `source` does not exist; `source-held` exists as the preserved source directory; `restore` contains the exact selected files and modes. SHA-256 checks succeed, and independent literal comparisons pass. Actual recovery age and elapsed time must be recorded, not copied from the example. Human review of the capture can make the 300-second age target fail even when no bytes have changed. A missed target is a useful result, not permission to change the clock, recalculate from a more convenient point or delete evidence. Record a remediation proposal (capture closer to planned incident; streamline approved recovery steps) and repeat only in a fresh authorized workspace if needed. The simulation contains no post-capture writes, so known synthetic lost updates are zero; the age is a risk-window proxy, not a measured amount of lost business data.

`mv -T` performs a rename within the same filesystem here under the no-concurrent-writers assumption. It is not a backup strategy. Before rename verify absence of the target and exact source identity. Do not simulate a real outage by moving another user's home directory, service data or backup. `cp -a` selects the three approved paths from G1; because G1 itself is independently checked, the restored copy needs no reference to the original source. The recovery verification checks the manifest, literal names, permissions and contents. No real model is loaded; functional acceptance is scoped to the version/CSV/marker contract.

## 7. Activity E — detect corruption and recover again

**Predict:** A same-length value change may preserve size, mode and filename. Which test catches it? What if a new file is introduced without altering the approved files? Which checks still pass after a permission-only change? A robust acceptance decision requires both positive and negative evidence, and a failed test must not be fixed by changing the reference.

The following negative tests change only the disposable `damaged` copy. The first good restore remains untouched, as does G1. Verify that the failure is actually the intended mismatch rather than a missing tool or unrelated permission issue. `cmp` status 1 indicates a difference; status 2 indicates trouble and is not proof of content corruption. `sha256sum -c` nonzero can also indicate read or format errors; inspect the diagnostic.

```bash
root_ok && verify_selected "$lab/G1" && verify_selected "$lab/restore" || { fail 'admission or verification failed'; exit 1; }
absent "$lab/source" && dir_ok "$lab/source-held" 700 || { fail 'admission or verification failed'; exit 1; }
newdir "$lab/damaged"
cp -a -- "$lab/restore/.version" "$lab/restore/records.csv" "$lab/restore/models" "$lab/damaged/"
verify_selected "$lab/damaged"
# Replace a single digit, preserving length and mode, in disposable copy only.
file_ok "$lab/damaged/records.csv" 640 19
printf 'id,value\n1,10\n2,21\n' > "$lab/damaged/records.csv"
selected_shape "$lab/damaged"
if (cd "$lab/damaged" && sha256sum --strict -c "$lab/selected.sha256"); then
  fail 'corruption not detected'; exit 1
else
  mismatch_rc=$?
  printf 'CHECKSUM_MISMATCH_STATUS=%s\n' "$mismatch_rc"
fi
if cmp -s -- "$lab/damaged/records.csv" <(printf 'id,value\n1,10\n2,20\n'); then
  fail 'expected byte mismatch'; exit 1
else
  cmp_rc=$?; [[ $cmp_rc == 1 ]]; printf 'BYTE_MISMATCH_STATUS=%s\n' "$cmp_rc"
fi
if verify_selected "$lab/damaged"; then fail 'damaged tree accepted'; exit 1; fi
# Demonstrate an extra-file contract failure on the separate damaged tree.
absent "$lab/damaged/extra.txt"
printf 'extra\n' > "$lab/damaged/extra.txt"
if selected_shape "$lab/damaged"; then fail 'extra file accepted'; exit 1; fi
file_ok "$lab/damaged/extra.txt" 600 6
rm -- "$lab/damaged/extra.txt"
# Demonstrate mode drift separately on another freshly recovered tree.
newdir "$lab/recovered"
verify_selected "$lab/G1"
cp -a -- "$lab/G1/.version" "$lab/G1/records.csv" "$lab/G1/models" "$lab/recovered/"
verify_selected "$lab/recovered"
chmod 600 -- "$lab/recovered/records.csv"
(cd "$lab/recovered" && sha256sum --strict -c "$lab/selected.sha256")
if verify_selected "$lab/recovered"; then fail 'mode drift accepted'; exit 1; fi
file_ok "$lab/recovered/records.csv" 600 19
chmod 640 -- "$lab/recovered/records.csv"
verify_selected "$lab/recovered"
verify_selected "$lab/G1" && verify_selected "$lab/restore" || { fail 'admission or verification failed'; exit 1; }
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
absent "$lab/source"
file_ok "$lab/restore.log" 600
printf 'Corruption detected; fresh recovery accepted; generation retained.\n' | tee -a "$lab/restore.log"
```

Expected (I): the altered CSV has the same 19-byte length and mode 640, but its hash check fails and `cmp` reports status 1. The other two files' digests match. The extra-file shape check fails independently of hashes. The permission-only drift leaves content verification successful but `verify_selected` fails on the mode contract. Repairing the mode in the new recovery is an explicitly scoped metadata correction, followed by complete re-verification. G1, the first restore and the reference remain unchanged. Keep the damaged copy until cleanup as negative-test evidence. Do not describe all metadata as restored merely because mode checks pass; timestamps, ACLs, xattrs, owners in different identity domains, extended security labels and physical storage state have different requirements. The exercise checks current ownership, selected modes, regular-file/link constraints and bytes, not every possible property.

## 8. Activity F — interpret recovery measurements and restore source namespace

RPO and RTO are objectives, not properties conferred by a tool. For the drill, record a recovery point `t_point`, an incident `t_incident`, and independently verified recovery completion `t_verified`. The estimated recovery-point age is `t_incident - t_point` if the wall clock is credible; the elapsed recovery duration is measured on the same boot using the uptime readings. A missed objective must be recorded even when restored data is correct. A result within target in a 33-byte local fixture does not establish the same objective for a full workload.

| Worked example (I/S) | Calculation | Interpretation |
|---|---|---|
| Capture 09:00:00 UTC; incident 09:03:00 UTC | 180 seconds | Within 300-second age target |
| Recovery elapsed 42 seconds | 60 - 42 = 18 seconds | Within 60-second drill target, 18 seconds modeled margin |
| Capture at 09:00; incident 09:08 | 480 seconds | Missed age target by 180 seconds |
| 1,200 MiB restore at 40 MiB/s plus 25 seconds validation | 1,200/40 + 25 = 55 seconds | Within hypothetical 60-second target, assuming serial steps, stable payload throughput |
| Same data at 20 MiB/s plus 25 seconds | 1,200/20 + 25 = 85 seconds | Missed by 25 seconds; revise capacity, objective or procedure |

RPO age is not a prediction of the number of lost records. With no postcapture writes, this synthetic incident has no actual lost updates. Conversely, a real application may have a newer committed transaction requiring a database log or a consistent snapshot. Restore duration should include verification before the end boundary; if service start, dependency restoration or routing must occur, a real end-to-end RTO also includes those. Do not compare a copy-only benchmark with a verified service-recovery objective.

A simple retention-capacity model for full generations is `N * selected_payload + overhead + reserve`, before considering source and restore staging. For four independent 1,200 MiB captures with 300 MiB total overhead and 500 MiB reserve, modeled required backup capacity is 5,600 MiB. If one fresh restore needs another 1,200 MiB on the same storage, the estimate rises to 6,800 MiB. These are illustrative payload-based estimates, not block-allocation observations. Compression, sparse storage, deduplication, metadata, temporary copies, snapshots and concurrent writers can change actual allocation. Never delete the last known-good generation to force a capacity screen to pass.

Now complete the recovery loop: restore the original *name* from the preserved directory, verify every original file (including excluded cache), and compare the accepted generation and both good restored trees. This step is after recovery timing has ended; it must not be used to produce or verify the first restored bytes from the original source.

```bash
root_ok && reference_ok || { fail 'admission or verification failed'; exit 1; }
verify_selected "$lab/G1" && verify_selected "$lab/restore" && verify_selected "$lab/recovered" || { fail 'admission or verification failed'; exit 1; }
absent "$lab/source" && verify_full "$lab/source-held" || { fail 'admission or verification failed'; exit 1; }
# Only now, after first and second restore acceptance, return original pathname.
mv -T -- "$lab/source-held" "$lab/source"
absent "$lab/source-held" && verify_full "$lab/source" || { fail 'admission or verification failed'; exit 1; }
verify_selected "$lab/G1" && verify_selected "$lab/restore" && verify_selected "$lab/recovered" || { fail 'admission or verification failed'; exit 1; }
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
printf 'Original source name restored; cache remains only in original.\n'
printf 'Evidence: method=%s age=%s restore_seconds=%s\n' "$method" "$age" "$restore_seconds"
for f in plan.log copy.log restore.log; do file_ok "$lab/$f" 600; done
cat -- "$lab/plan.log" "$lab/copy.log" "$lab/restore.log"
```

Expected (I): the original source is accessible at the original fixture path; full reference passes; all three good selected trees pass. The generation identifier has not changed. `source-held` is absent. The damaged copy remains a rejected artifact. Do not equate returning the original name with recovering a production database. The value of the simulated outage is that the first restore actually succeeded without referencing the original payload.

## 9. Activity G — record evidence and dispose of admitted fixtures only

**Evidence checkpoint:** Before cleanup, record the contract, selected and full manifest text and digests, exact dry-run/copy/restore output, counts, selected metadata, both successful restores, corruption diagnostics, independent timing calculations, source restoration and generation identity. Store redacted textual evidence in the authorized learning record, not under the fixture that will be removed. No credentials or actual organizational paths are needed. Keep the workspace if any gate is unresolved or a mentor has not approved disposal. Closing the dedicated shell while retaining the fixture is safer than attempting unfamiliar cleanup after losing session state. Retention and disaster recovery of actual data are explicitly out of scope.

The last known-good generation must never be overwritten or deleted during recovery or failed acceptance. The following cleanup is *final disposal of wholly synthetic, reproducible lab data*, not retention pruning. It is allowed only after the original has been returned and independently verified, G1 and both good restorations pass, and evidence has been preserved. At that point the test workspace is no longer needed as a recovery source. A mentor may require retaining it; decline `DISPOSE` in that case. No recursive forced removal, wildcard deletion or cleanup outside the known workspace. Verify the complete inventory before removing anything. An unexpected hidden entry, symlink, wrong mount, wrong owner, altered reference or unexpected file size stops disposal. Guard logic cannot protect against concurrent malicious modifications; never use it on an untrusted workspace.

```bash
root_ok && reference_ok || { fail 'admission or verification failed'; exit 1; }
entries_ok "$lab" source G1 restore damaged recovered selected.sha256 full.sha256 plan.log copy.log restore.log
verify_full "$lab/source"
for tree in G1 restore recovered; do verify_selected "$lab/$tree"; done
selected_shape "$lab/damaged"
cmp -s -- "$lab/damaged/records.csv" <(printf 'id,value\n1,10\n2,21\n')
for f in selected.sha256 full.sha256 plan.log copy.log restore.log; do file_ok "$lab/$f" 600; done
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
absent "$lab/source-held"
printf 'All expected fixtures admitted; source and good copies verified.\n'
read -r -p 'Type DISPOSE only after evidence preservation and disposal approval: ' approval
[[ $approval == DISPOSE ]] || { fail 'retaining lab workspace'; exit 64; }
# Revalidate after approval. Explicit paths only; never use rm -r.
root_ok && reference_ok || { fail 'admission or verification failed'; exit 1; }
entries_ok "$lab" source G1 restore damaged recovered selected.sha256 full.sha256 plan.log copy.log restore.log
verify_full "$lab/source"
for tree in G1 restore recovered; do verify_selected "$lab/$tree"; done
selected_shape "$lab/damaged"
cmp -s -- "$lab/damaged/records.csv" <(printf 'id,value\n1,10\n2,21\n')
for f in selected.sha256 full.sha256 plan.log copy.log restore.log; do file_ok "$lab/$f" 600; done
[[ $(stat -c '%d:%i' -- "$lab/G1") == "$generation_id" ]]
# Dispose rejected and restored copies first. Source and G1 survive until final disposal.
for tree in damaged recovered restore; do
  rm -- "$lab/$tree/.version" "$lab/$tree/records.csv" "$lab/$tree/models/weights.txt"
  rmdir -- "$lab/$tree/models" "$lab/$tree"
done
# The exercise is finished; explicitly approved disposal of synthetic generation and source.
rm -- "$lab/G1/.version" "$lab/G1/records.csv" "$lab/G1/models/weights.txt"
rmdir -- "$lab/G1/models" "$lab/G1"
rm -- "$lab/source/.version" "$lab/source/records.csv" "$lab/source/models/weights.txt" "$lab/source/cache.tmp"
rmdir -- "$lab/source/models" "$lab/source"
rm -- "$lab/selected.sha256" "$lab/full.sha256" "$lab/plan.log" "$lab/copy.log" "$lab/restore.log"
rmdir -- "$lab"
absent "$lab"
printf 'CLEANUP=verified absence of exact private workspace %s\n' "$lab"
```

Expected (I): only the admitted synthetic files and directories are removed; the exact temporary workspace no longer exists. Record the final status and the cleanup marker. A failed `rmdir` is a stop, not an instruction to switch to recursive deletion. If cleanup stops partway, preserve remaining material; an authorized reviewer should reconstruct the actual state and determine what is safe to remove. Do not rerun this block against a changed partial tree or broaden its paths. If `DISPOSE` is declined, the dedicated shell exits with status 64 while the fixture is preserved; report retention rather than a cleanup pass. If the shell terminated during source simulation, use only a reviewed, narrowly scoped recovery procedure: independently identify the exact original workspace and both path states from evidence, validate the preserved generation and reference, confirm the original target name is absent, and have the authorized owner restore that known directory name. Never move an uncertain or unrelated directory. A fresh run uses a new `mktemp` root.

## 10. Troubleshooting and engineering judgment

Use the smallest safe observation that discriminates competing explanations. Capture exact command/status/stderr, tool version, identity, source and receiver scope, expected and observed state. Diagnose before modifying anything. Do not rerun blindly; stop on new privilege, mount or ownership changes. Use the known-good generation only after revalidating its reference and content. If no known-good generation can be established, escalate rather than invent a success status.

| Incident | First evidence | Hypothesis and safe response |
|---|---|---|
| Preview lists cache or omits `.version` | Exact transfer root, option and itemized names | Wrong filter or shell glob. Reject plan; review anchored rule and source slash; create a new empty receiver if necessary |
| Copy command reports success but required file missing | Exact literal inventory, manifest and command status | Wrong scope or exclusion; do not regenerate manifest; quarantine incomplete receiver, preserve prior generation |
| Copy fails mid-transfer | Actual exit, stderr, byte/inode budget and path identity | Partial generation may be present; never treat it as complete, never overwrite last good generation; review fresh capture |
| Same-size CSV mismatch | SHA-256 diagnostic and `cmp` status | Content drift. Preserve bad restore, validate G1 independently, restore to fresh directory |
| Hash check succeeds but mode differs | `stat` mode and identity | Content integrity is not metadata integrity; review required permissions, correct only admitted copy and retest |
| Manifest digest differs | Recorded pre-copy digest vs actual digest | Trust anchor changed; hold restoration; retrieve a separately protected reference, do not accept regenerated reference from suspect copy |
| Source unavailable during restore | Path absence plus accepted G1 identity | Expected simulated failure; use G1 and independent reference only, never read hidden original to rescue acceptance |
| Mount query fails or an unexpected entry appears | Query status and exact path/type without dereferencing unknown objects | Environment outside admitted scope; stop. Do not treat blank output as success or use recursive cleanup |
| Recovery time exceeds target | Capture point, incident time, elapsed readings and procedure stages | Correct bytes do not imply objective attainment; document measured miss and plan improvement, not clock changes |

### 10.1 Worked engineering incidents (guided reasoning, not independent solutions)

**Incident A — incomplete capture despite successful transfer.** A cache exclusion was broadened from `/cache.tmp` to `*.tmp`, and a required workload input was named `training.tmp`. The tool may correctly execute the wrong policy. The error is a capture-contract error, not necessarily a transfer error. A positive manifest check can also miss the problem if the manifest was generated from the excluded result. Establish required input names before transfer and compare them against the actual generation. Review a new generation rather than changing a previously accepted one.

**Incident B — same-length corruption.** A dataset value `20` becomes `21`; length and permission checks remain equal. Byte digests and exact comparison detect it. Distinguish `cmp` status 1 from trouble; a read failure does not tell you which byte differs. Reconstructing the source from guessed values is not a restore. Use the previously accepted generation and a verified independent reference. Keep the failed candidate separate for diagnosis.

**Incident C — shared failure domain.** A backup and source reside at different directories but have the same containing mount. A single filesystem corruption, account compromise or disk loss may affect both. The local drill establishes procedural correctness only. A production design must separate device/site/administrative failure domains as appropriate, protect retention and verify actual independent recovery. The common 3-2-1 heuristic is a starting point (three copies total, two media types, one offsite), not proof of resilience against all threats. Verify actual storage, credentials and restore access instead of counting directory names.

**Incident D — correct bytes, unavailable application.** The data and marker pass, but a real model cannot load because its tokenizer/configuration version was not retained. Define the application-level recovery contract before capture. A successful file restore is insufficient for service acceptance. In this tiny exercise the version marker and CSV bytes define the complete functional scope; a real deployment requires a separate authorized smoke test with correct dependencies and no customer data disclosure.

**Incident E — retention capacity and missed objective.** An operator wants to delete the only validated generation before a new copy because free space is low. This would create a window with no verified backup. Hold the transaction, review capacity, isolate a new destination or change the retention plan under separate authorization. If the last good generation is damaged, stop and escalate; do not prune other recoverable generations. Backup age and recovery duration are measured against agreed objectives, not guaranteed by a fixed number of copies.

### 10.2 Why this lab is separate from archive restoration

Lab 04 proves archive-member inventory, codec round trips and extraction into clean destinations. This exercise instead focuses on point-in-time scope, explicit exclusion, new directory generations, restoration while the original path is unavailable, and measured recovery. Neither lab establishes physical-media independence, authenticated offsite storage or full workload consistency. In production choose archive, snapshot, application export, directory synchronization or a combination according to consistency requirements, recovery dependencies, throughput, retention and operating costs. A mirror can propagate corruption; versioned immutable retention needs additional controls. Compression reduces space only for some workloads and may add compute time. Do not add cloud services or additional devices to this lab simply to imitate an enterprise design.

## 11. Independent practical work (attempt before requesting solutions)

Perform the tasks in a *new* admitted private workspace, not the guided one. Keep original and accepted generation intact until the end. If you change a literal contract, adapt the corresponding expected names, modes, lengths and verifier before executing; do not remove guards or repurpose the guided cleanup against changed data. For each task write the predicted file set, status, timing/metadata outcomes, evidence and recovery decision before checking actual results. A reviewer should provide the independent expected values; do not generate the expected manifest from the finished restore.

1. **Changed dataset:** choose a different small synthetic CSV value and version marker. Define exact bytes and required modes, capture a new generation and restore it from the generation alone. Demonstrate that the old reference cannot validate the new contract.
2. **Exclusion variant:** add a second regenerable synthetic file in a subdirectory and one required file with a similar name. Predict an anchored filter that preserves the required file. Show preview, actual selected inventory and a rejected overbroad plan without copying it.
3. **Metadata drift:** design a new independent permission-only fault in a disposable restore. Predict which checks pass and fail; demonstrate safe correction and full acceptance.
4. **Missing or extra input:** choose either a missing required synthetic file or an extra hidden entry in a rejected test copy. Prove that selected content hashes alone are not a complete inventory check. Preserve the good generation and recover to a fresh destination.
5. **Recovery-objective variant:** choose and justify tighter or looser targets before capture. Record actual recovery-point age and elapsed restore duration without changing the clock or deliberately consuming resources. Explain a miss and recommend a measurable improvement.
6. **Rotation plan:** model three tiny full generations with distinct synthetic capture values and a separate storage/restore budget. Write a retention decision table identifying the last good generation and conditions required before retiring another. Implement only safe fresh-generation creation and verification in the sandbox; do not automate deletion or modify a real retention policy.

### 11.1 Reasoning questions

Answer in your own words and defend with evidence rather than memorizing options.

1. What is the difference between a valid rsync exit status and an accepted recovery point?
2. Why does the source trailing slash matter for both paths and filter interpretation?
3. How can an exclusion appear correct when the wrong files were selected?
4. Why is an independently defined inventory necessary even when every manifest line passes?
5. Why should the manifest be prepared before transfer and stored outside the restored tree?
6. What does a checksum mismatch establish, and what does a checksum match not establish?
7. Why does the same-length CSV change survive a size check? How does `cmp` discriminate trouble?
8. What additional metadata would be required for a multi-user application or ACL-protected dataset?
9. Why is source renaming only a simulation of unavailability? What failure domains still overlap?
10. Explain the difference between an agreed RPO, actual recovery-point age and the quantity of lost updates.
11. Which additional stages would a true service RTO include, and why is the measured local recovery time not a throughput benchmark?
12. Why must the final disposal decision be separate from the recovery procedure, and how would you preserve the last good generation during a retention-capacity incident?

Do not consult complete solutions before attempting the independent variation. A mentor may supply hints about observation order, not the final expected values or implementation.

## 12. Deliverables, acceptance and mastery verification

### 12.1 Evidence dossier

Use a fresh evidence record for each run. Document actual tool versions (including rsync absence if appropriate), distribution, ordinary-user status, storage type and mount boundary without disclosing credentials or private host identifiers. Include the following template; fill it with actual observations, not the expected examples above.

| Evidence field | Learner record |
|---|---|
| Run identifier, authorization, environment, tool versions | |
| Capture contract, required metadata, excluded item and justification | |
| Workspace and same-mount limitation (redacted path if needed) | |
| Predicted source and generation inventories, resource budget | |
| Capture point, selected/full manifests and independently recorded digests | |
| Dry-run output/status and human approval (or explicit cp plan) | |
| Real copy output/status and G1 identity, counts, modes, hashes | |
| Incident record: unavailable original name, preserved original namespace | |
| Fresh restore output/status, literal comparisons, accepted scope | |
| RPO/RTO targets set before incident, measured point age and elapsed duration, pass/miss/unknown and reason | |
| Corruption diagnostics, extra-entry rejection, mode-only failure, second recovery | |
| Original source restored, G1 verified and unchanged, protected references | |
| Cleanup/disposal approval, exact cleanup status or retained fixture reason | |
| Independent variant predictions, actual evidence, discrepancies and reasoning | |
| Remediation, mentor review, unresolved checks and decision | |

Independently verify the actual reference digest, file set, file sizes and modes. The reviewer should use a fresh clean run and a predetermined specification, not merely reread the learner's `ACCEPT` line. Check that the restore command contains only G1 and the new destination, not `source-held`. Inspect exact error output on negative tests. Preserve failed evidence separately and check that recovery did not overwrite the accepted generation. Recalculate the time and capacity examples with independently recorded inputs. Assess evidence quality, not how polished the report appears. An optional absent rsync tool is a distinct documented limitation; cp is the permitted alternative, not evidence of rsync proficiency.

### 12.2 Mandatory acceptance gates

| Gate | Required evidence | Hold conditions |
|---|---|---|
| A0 — Safety and scope | Ordinary identity, private root, mount and resource checks, authorization | Root, uncertain path or missing mandatory tool |
| A1 — Capture contract | Exact required/excluded names, quiescent synthetic bytes, correct modes, pre-copy references | Unknown consistency or unprotected reference |
| A2 — Plan and generation | Reviewed rsync dry run or explicit cp allowlist, actual fresh copy, exact inventory, digest and metadata | Existing destination, unexpected action or incomplete generation |
| A3 — Independent restore | Source name absent, G1-only recovery to fresh location, correct set, modes and bytes | Restore from original, reference regenerated or incomplete checks |
| A4 — Failure discrimination | Same-size corruption detected, extra-entry rejection, metadata drift independently rejected | Negative test accepted or unrelated error misclassified |
| A5 — Recovery objectives | Predetermined targets, actual measurements and honest comparison, limits identified | Invented or incomparable timing, objective miss concealed |
| A6 — Protection and recovery | Good generation/reference preserved through all failures, fresh recovery passes, original namespace returned | Last good copy overwritten, deleted during recovery or trust uncertain |
| A7 — Evidence and cleanup | Redacted dossier preserved, approved fixture-only disposal or documented hold | Unexpected resources removed, unclear cleanup state |
| A8 — Independent mastery | New practical variant and no-copy explanation; mentor reproducibility check | Guided output copied, missing independent evidence or unresolved safety issue |

An objective miss is not a reason to hide evidence; explain and remediate it before claiming attainment. Lab-completion status uses the module laboratory register: Not started / In progress / Documented only / Live pass / Remediation / Blocked. Record scope-specific results, not unconditional production readiness. A guided successful run alone does not establish independent mastery. The learner should repeat one independent variant without the guided answer, defend the recovery decision, and identify when to escalate.

## 13. Engineering relevance and curriculum continuation

- **Software engineering:** maintain reproducible configuration and small service data; restore into a clean staging directory; distinguish file restoration from actual application acceptance.
- **Data engineering:** protect immutable source datasets, schema versions, transformation state and reproducible pipelines; avoid treating a mirror of corrupted data as an independent historical backup.
- **ML engineering:** protect dataset versions, model artifacts, tokenizer/configuration, experiment lineage and authorized model loading; weigh checkpoint creation intervals against compute loss and restore bandwidth.
- **AI engineering:** recover approved retrieval indexes and their source-of-truth data, versioned prompts/configurations and evaluation evidence; handle credentials through separate authorized secret-management recovery, not ordinary archives.
- **Platform/operations:** plan recovery access, separate failure domains, retention capacity, alerting and periodically tested restoration; use an approved runbook and measure complete service restoration rather than copy throughput alone.

The laboratory completes the guided practical sequence, not the module's project or mastery phase. Review [Labs/README](README.md) once generated and update the lab register with your actual status. Then, when admitted, read [Projects/README](../Projects/README.md) and [project acceptance criteria](../Projects/project-acceptance-criteria.md) before attempting [the independent verified dataset backup and disaster recovery drill](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). That project requires a new independent design and evidence; do not submit this guided transcript as the project. The next scheduled curriculum file is `Labs/README.md` (59/70). Do not advance automatically if mandatory prerequisites or recovery evidence remain outstanding.
