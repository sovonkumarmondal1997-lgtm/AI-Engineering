# Project 03 — Verified Dataset Backup and Disaster Recovery Drill

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md`  
**Scheduled file:** 62/70  
**Level:** Foundational to integrated Linux administration  
**Suggested effort:** 4–7 active hours (adjust to mastery)  
**Environment:** Authorized Linux-native non-root private fixture; disposable VM preferred. No GPU, paid cloud or real customer data required.

## 1. Project brief and learning objectives

You are responsible for a small local engineering workspace containing a synthetic training dataset, a mock model artifact and a configuration file. A training experiment may become unreproducible if any of these are lost, changed silently or restored with inappropriate permissions. Your assignment is to create two independent *logical generations* of backup data, prove their integrity, restore from the correct generation into a new location and rehearse a recovery decision after detecting corruption. You will also write an operational runbook another engineer can follow.

A backup is a recoverable copy at a known point in time. A successful copy is not by itself evidence of recoverability. A synchronized mirror can faithfully replicate accidental corruption, and a compressed archive may be unreadable or incomplete. A recovery exercise establishes whether a specific backup, inventory, metadata and restore procedure work together.

After completing the project, you should independently be able to:

- Define what must be protected, what can be regenerated and the maximum tolerable loss and recovery delay.
- Inventory source files and metadata, reason about available blocks and inodes and choose a destination and retention policy.
- Use `rsync` with a reviewed dry run and scoped exclusions; create and inspect a compressed archive with `tar` and `gzip`.
- Maintain two verified generations without overwriting or deleting the last known good copy.
- Record expected SHA-256 digests, exact path/type sets, ownership, modes and modification times in a separately retained reference catalog.
- Verify stored and restored data without using the original dataset as the recovery source; detect an extra file, unexpected permissions and deliberate content corruption.
- Select a last known good generation, measure a bounded local recovery time and explain the difference between a procedure drill and genuine disaster recovery.
- Produce reproducible evidence, a change/rollback record and an operational runbook.

**Out of scope:** production deployment, database-consistent snapshots, distributed/object storage replication, live application cutover, encryption key management implementation, advanced filesystems, enterprise backup products, real outages, destructive disk operations, performance benchmarking and compliance certification. No real model is trained or loaded.

## 2. Prerequisites and curriculum handoffs

Reuse, rather than repeat, the following upstream material. The listed file numbers refer to the original module tree, not a new numbering scheme.

| Upstream area | Required skill or evidence |
|---|---|
| `01-Computer & Digital Foundation/` | Storage persistence, files and metadata, OS identities, virtualization, security, recovery and troubleshooting. |
| `00-Stage-1-Overview/` | Approved environment, command safety, tooling/reference register and progress gate. |
| `01-Linux-Fundamentals-and-Command-Line/` | Quoting, paths, Bash, redirection, pipelines, exit status and error handling. |
| SC01 lessons 01–03, 11–12 | Filesystem hierarchy, inode/link awareness and bounded inventory. |
| SC02 lessons 04, 06–10 | Identity, permissions, umask, ACL awareness and least privilege. |
| SC03 lessons 13–18 | Capacity, mounts, block devices, offline repair awareness and durability. |
| SC04 lessons 19–23 | Safe archives, compression, checksums, comparison. |
| SC09 lessons 37, 41–42, 49 | Credentials, encryption awareness, mandatory access control. |
| SC10 lessons 38–39 | Backup design, rotation, restore and rsync. |
| SC11–12 lessons 43–46, 50 | Recovery planning, storage and failure domains; no boot/device changes here. |
| `Labs/03-disk-capacity-and-inode-diagnosis.md` | Capacity evidence. |
| `Labs/04-archive-checksum-and-restore-verification.md` | Trusted archive and negative integrity test evidence. |
| `Labs/08-backup-and-restore-drill-in-sandbox.md` | Bounded copy and restore evidence. |
| `Projects/01-secure-shared-data-and-model-workspace.md` | Reuse access design concepts and trusted manifest separation; do not copy its real fixture or accounts. |
| `Projects/02-local-service-operations-and-log-retention-runbook.md` | Reuse runbook, retention and evidence concepts; no service dependency. |

Entry diagnostic: explain why `rsync source/ destination/` differs from `rsync source destination/`; calculate octal 0600 and 0700; explain why a digest check does not detect an extra file unless the path set is checked; demonstrate a nonzero exit status safely; identify your lab filesystem and its failure domain. If any answer is uncertain, revisit the corresponding lesson and lab, then reattempt. Previously generated files do not prove learner mastery.

## 3. Safety, admission and environment

All commands that modify data in this project are class F (fixture-only). Observation commands are class R. No `sudo`, account creation, mounts, formatting, filesystem repair, systemwide scheduling or package installation is needed by the project. If tools are missing, follow the separate admitted guest package-management lab (class V, official distribution repositories only); do not install tools on an unapproved host. Stop rather than bypassing MAC, ACL or filesystem restrictions.

### 3.1 Admission checklist

- [ ] Identify the exact Linux guest or authorized native environment and non-root UID; obtain owner approval for this private workspace.
- [ ] Confirm the physical home directory is on a Linux-native writable filesystem, not a shared Windows mount, host mount, network share or production location.
- [ ] Confirm a fresh private directory can be made, no untrusted process shares your UID, no concurrent writers or other backup jobs touch the fixture, and no sensitive data is present.
- [ ] Record filesystem type, mount boundary, free bytes and free inodes. Keep a minimum of 64 MiB available to the learner and 512 free inodes before the drill; limit project payload to 1 MiB per generation and entire fixture (including evidence) to 16 MiB and 256 entries. These are conservative lab admission/budget targets, not enforced quotas. Stop if growth is unexpected. Do not fill disk to simulate a failure.
- [ ] Use GNU Bash, GNU coreutils/findutils/tar, gzip, rsync and util-linux `findmnt`. Record versions. A missing or incompatible tool means the affected live gate is pending. Do not use network downloads as a workaround.
- [ ] Confirm a recovery path (discard admitted guest snapshot or safely preserve the fixture and exit), and record that no existing data will be overwritten or removed.

Use one dedicated **Bash** session for the guided phases, in order. Do not paste examples into an unrelated shell or run them with `sudo`. Each block labelled `bash` below is part of the guided sequence; inspect before executing, stop at the first unexpected error, and retain the incomplete generation as non-eligible evidence. `set -e` below is a fail-fast aid, not a substitute for explicit checks; conditions and functions called from conditions have exceptions. Expected nonzero statuses are handled explicitly. If the shell exits, do not resume blindly: inspect the fixture and start a fresh run when safe. All names in the procedure are synthetic and controlled; filenames in the core project are simple ASCII paths without whitespace, newlines, shell metacharacters or leading dashes.

### 3.2 Record the environment (read only)

```bash
# Enter this only after the manual admission checklist passes.
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
test "$(id -u)" -ne 0
cd -- "$HOME"
HOME_PHYS=$(pwd -P)
printf 'Admitted Linux home: %s\n' "$HOME_PHYS"
id
findmnt -T "$HOME_PHYS" -o TARGET,SOURCE,FSTYPE,OPTIONS
df -Pk -- "$HOME_PHYS"
df -Pi -- "$HOME_PHYS"
for cmd in bash rsync tar gzip sha256sum find sort stat cmp diff du df date mktemp mv cp chmod mkdir wc cat findmnt sed awk touch grep id; do
    command -v "$cmd" >/dev/null || { printf 'Missing tool: %s\n' "$cmd" >&2; exit 1; }
done
bash --version | sed -n '1p'
rsync --version | sed -n '1,2p'
tar --version | sed -n '1p'
gzip --version | sed -n '1p'
sha256sum --version | sed -n '1p'
find --version | sed -n '1p'
findmnt --version
free_kib=$(df -Pk -- "$HOME_PHYS" | awk 'NR==2 {print $4}')
free_inodes=$(df -Pi -- "$HOME_PHYS" | awk 'NR==2 {print $4}')
[[ "$free_kib" =~ ^[0-9]+$ && "$free_inodes" =~ ^[0-9]+$ ]]
(( free_kib >= 65536 && free_inodes >= 512 ))
```

The free-space parser is deliberately limited to ordinary one-line GNU `df -P` output. If filesystem inode counts are not available or the parser fails, stop and perform manual admission with appropriate local documentation; do not force the checks to pass. Review the mount and physical path before continuing. `df` describes the filesystem, not exclusively your directory; `du` measures allocated space in the selected directory. A sparse/thin disk may have a different backing storage capacity.

### 3.3 Compatibility boundaries

| Environment | Guidance |
|---|---|
| Ubuntu/Debian or Fedora/RHEL-compatible Linux guest | Preferred with compatible GNU tools, native filesystem and ordinary user account. |
| Native Linux | Only the authorized private fixture; never target existing user data. |
| WSL 2 | Linux home may support the bounded drill; avoid `/mnt/c` and all host-shared paths. No physical isolation claim. |
| Restricted container | Only if ordinary non-root private storage and required utilities exist. A writable container layer may disappear; do not use privileged mode or host mounts. |
| FAT/exFAT, NTFS mount, NFS or object storage | Not a drop-in replacement: modes, owners, timestamp resolution, ACLs and failure semantics may differ. Use a Linux-native fixture or record pending metadata gate. |
| No suitable live environment | Complete design, calculations and paper incident; practical acceptance remains pending. |

## 4. Recovery requirements and architecture

### 4.1 Data contract

| Path inside the source | Meaning | Backup decision | Required file mode |
|---|---|---|---|
| `datasets/train.csv` | Synthetic labeled training rows | Include | 600 |
| `datasets/schema.txt` | Schema description | Include | 600 |
| `models/model.txt` | Mock model version, not executable | Include | 600 |
| `config/run.conf` | Non-secret model/data configuration | Include | 600 |
| `tmp/cache.tmp` | Regenerable synthetic cache | Exclude entire root `tmp/` | 600 in source only |

Included directories must have mode 700. All items are owned by the current non-root user and primary group (or the actual recorded allowed group if inherited). Files are regular files and directories only: no symlinks, hard-linked files, devices, sockets, FIFOs, privileged bits, extended ACLs or xattrs are required. Source writes are paused during each capture. The project preserves relevant POSIX metadata (mode, numeric UID/GID and whole-second mtime for included entries); it does not claim to preserve ctime, birth time, atime, inode numbers, sparse allocation, ACLs, capabilities, security labels or extended attributes. Do not broaden the contract without a new approved design and tests.

### 4.2 Recovery objectives

- **RPO (Recovery Point Objective):** maximum tolerable loss measured in time relative to the incident. Illustrative target 60 minutes. A verified generation representing 10:00 at an incident at 10:45 has an achieved recovery-point age of 45 minutes (meets target). A prior generation at 09:00 has an age of 105 minutes (misses target). Count unrecovered rows/versions as a second business measure. Generation timestamps must refer to the captured data, not just the time an archive file was created. For a changing source, record the quiesced capture window.
- **RTO (Recovery Time Objective):** maximum tolerable interruption. Illustrative target 10 minutes from incident declaration to independently verified recovery and readiness decision. Local copy duration alone is not an achieved production RTO: detection, approval, provisioning, retrieval, verification and cutover all matter.
- **Retention:** keep at least two independently verified generations (g001 and g002). For this bounded project never prune either one. Future proposed policy: retain two verified generations minimum, plus any legal/incident hold, verify a new generation before retiring an older one, document explicit authorization and failure-domain independence. Rotation is a catalog/promotion decision here, not automated deletion.
- **Confidentiality:** private directories, no real secrets, no public uploads. Permissions protect against ordinary other users; root, compromise of your UID and physical/offline access are outside this control. Encryption at rest and separate key custody require their own design. Compression is not encryption.

### 4.3 Architecture and trust boundary

```text
Authorized non-root Linux user (quiesced, synthetic data)
  private run directory (0700)
  ├── source/                   active dataset and regenerable tmp/
  ├── catalog/                  expected manifests + metadata, captured first
  │   ├── g001/                 protected reference (logical trust anchor)
  │   └── g002/
  ├── backups/
  │   ├── g001/                 verified full logical copy + manifests + archive
  │   └── g002/                 second verified full logical copy + archive
  ├── restores/                new paths, never restore over source
  ├── incidents/               disposable clones, not last-good originals
  └── evidence/                dry runs, test outcomes, timings and runbook
```

The catalog is a separately retained reference for comparisons; within this drill it is trusted because the operator captures and retains it before copying, and no untrusted writer is admitted. Same-UID directory permissions are not independent protection from that UID, root or ransomware. Real systems require an independently protected catalog (different identity/storage/immutable or signed records, controlled access) and backups in separate failure domains. A VM snapshot on the same disk or two directories on one filesystem do not survive a physical disk loss. A separate virtual disk may still share host storage; record the true backing failure domain. The lab makes no independent physical disaster-recovery claim.

### 4.4 Capacity plan (worked example)

For a hypothetical 100 MiB dataset, two full copies plus one compressed 60 MiB archive per generation, one full restore and one full corruption-test copy, approximate payload storage = 100 + 2 × (100 + 60) + 100 + 100 = 620 MiB. With 20% planning reserve = 744 MiB. This is an estimate, not a bound; compression can expand small/incompressible files, filesystem blocks/metadata and scratch space add overhead. `100 MiB = 104,857,600 bytes`. Compression ratio (original/compressed) = 100/60 ≈ 1.67:1; reduction = (100−60)/100 × 100 = 40%. A four-file tiny source may consume several filesystem blocks despite its tiny apparent size. Never use a large dataset to test capacity.

## 5. Build a clean source and independent verification tools

### 5.1 Create a fresh private fixture

```bash
LAB=$(mktemp -d -- "$HOME_PHYS/linux-backup-project03.XXXXXXXX")
chmod 700 -- "$LAB"
cd -- "$LAB"
[[ $(pwd -P) == "$LAB" ]]
SRC="$LAB/source"
CATALOG="$LAB/catalog"
BACKUPS="$LAB/backups"
RESTORES="$LAB/restores"
INCIDENTS="$LAB/incidents"
EVIDENCE="$LAB/evidence"
mkdir -- "$SRC" "$CATALOG" "$BACKUPS" "$RESTORES" "$INCIDENTS" "$EVIDENCE"
mkdir -- "$SRC/datasets" "$SRC/models" "$SRC/config" "$SRC/tmp"
printf 'id,value,label\n1,10,0\n2,20,1\n' > "$SRC/datasets/train.csv"
printf 'id: integer\nvalue: integer\nlabel: binary\n' > "$SRC/datasets/schema.txt"
printf 'mock-model-version=1\n' > "$SRC/models/model.txt"
printf 'dataset=datasets/train.csv\nmodel=models/model.txt\n' > "$SRC/config/run.conf"
printf 'regenerable-cache\n' > "$SRC/tmp/cache.tmp"
find "$LAB" -maxdepth 3 -printf '%y %m %p\n'
stat -c '%a %u %g %n' -- "$LAB" "$SRC/datasets/train.csv"
```

No real credentials or model weights are needed. Review the permissions; if a default ACL or mount behavior makes them unexpectedly permissive, stop and choose an admitted compatible fixture. Never repair an unknown ancestor with recursive chmod/chown. `umask 077` normally yields `0666 & ~0077 = 0600` for new regular files, `0777 & ~0077 = 0700` for directories; a program's requested mode, inherited default ACLs and platform may change the result.

### 5.2 Define expected inventory independently

The expected tree is a contract written before copying; deriving expected paths solely from a backup would let missing files disappear from the oracle. The checks below are purposefully limited to known simple filenames; general arbitrary-name tooling requires NUL-safe processing (Module 03). All inventory comparisons use sorted paths relative to the relevant root; root directory itself is not part of the payload contract.

```bash
cat > "$CATALOG/expected-tree.txt" <<'TREE'
d config
d datasets
d models
f config/run.conf
f datasets/schema.txt
f datasets/train.csv
f models/model.txt
TREE
LC_ALL=C sort -c "$CATALOG/expected-tree.txt"
cat > "$CATALOG/source-tree.txt" <<'TREE'
d config
d datasets
d models
d tmp
f config/run.conf
f datasets/schema.txt
f datasets/train.csv
f models/model.txt
f tmp/cache.tmp
TREE
LC_ALL=C sort -c "$CATALOG/source-tree.txt"
cat > "$CATALOG/expected-archive-members.txt" <<'MEMBERS'
config/
config/run.conf
datasets/
datasets/schema.txt
datasets/train.csv
models/
models/model.txt
MEMBERS
LC_ALL=C sort -c "$CATALOG/expected-archive-members.txt"
```

### 5.3 Install reusable checking functions in the dedicated session

`find` reports file type and relative path, and does not follow symbolic links by default. `stat` reports numeric modes and identities; the contract compares whole-second mtime rather than access/change times. `sha256sum --check --strict` verifies manifest lines and data, but by itself cannot detect added paths. `cmp` returns zero on identical content, one on differences, and greater than one on trouble. Explicit returns in these functions are intentional because shell `errexit` is unreliable inside conditionally called functions.

```bash
inventory() (
    cd -- "$1" || exit 1
    find . -mindepth 1 -printf '%y %P\n' | LC_ALL=C sort
)
payload_inventory() (
    cd -- "$1" || exit 1
    find . -mindepth 1 \( -path './tmp' -prune \) -o -printf '%y %P\n' | LC_ALL=C sort
)
metadata() (
    cd -- "$1" || exit 1
    for p in config datasets models config/run.conf datasets/schema.txt datasets/train.csv models/model.txt; do
        stat -c '%n|%a|%u|%g|%Y' -- "$p" || exit 1
    done
)
make_hashes() (
    cd -- "$1" || exit 1
    sha256sum -- config/run.conf datasets/schema.txt datasets/train.csv models/model.txt
)
check_contract_modes() (
    cd -- "$1" || exit 1
    for p in config datasets models; do
        [[ $(stat -c '%a' -- "$p") == 700 ]] || exit 1
        [[ $(stat -c '%u' -- "$p") == "$(id -u)" ]] || exit 1
    done
    for p in config/run.conf datasets/schema.txt datasets/train.csv models/model.txt; do
        [[ $(stat -c '%a' -- "$p") == 600 ]] || exit 1
        [[ $(stat -c '%u' -- "$p") == "$(id -u)" ]] || exit 1
        [[ $(stat -c '%h' -- "$p") == 1 ]] || exit 1
    done
)
# Use only on private admitted roots and trusted reference directories.
verify_payload() (
    local root="$1" ref="$2" label="$3"
    [[ -d "$root" && ! -L "$root" && -d "$ref" && ! -L "$ref" ]] || exit 1
    [[ "$label" =~ ^[a-z0-9-]+$ ]] || exit 1
    # Check type/path set BEFORE reading the payload. No symbolic links allowed.
    inventory "$root" > "$EVIDENCE/$label.tree" || exit 1
    cmp -- "$CATALOG/expected-tree.txt" "$EVIDENCE/$label.tree" || exit 1
    check_contract_modes "$root" || exit 1
    metadata "$root" > "$EVIDENCE/$label.meta" || exit 1
    cmp -- "$ref/metadata.txt" "$EVIDENCE/$label.meta" || exit 1
    (cd -- "$root" && sha256sum --check --strict "$ref/files.sha256") || exit 1
)
```

The helper intentionally normalizes verification failure to status 1; keep the diagnostic output and identify the failing layer rather than interpreting every failure as corrupted bytes. It assumes that the operator owns and controls the roots, ancestors, reference files and all fixture contents, and there are no concurrent modifications. It is not a race-safe verifier for adversarial trees. For the controlled fixture, compare the exact type set first, then modes/metadata, then bytes. Do not trust a manifest from an unknown archive or blindly hash arbitrary manifest paths.

## 6. Create and promote two verified backup generations

### 6.1 Define the capture and copy procedure

`rsync -a` includes recursive copy, symlink preservation, mode/time/owner/group preservation and special-file/device handling (subject to permissions); this project restricts the source to regular files/directories and explicitly checks the relevant metadata. `-a` does not include hard-link topology (`-H`), ACLs (`-A`) or xattrs (`-X`). Do not add options mechanically. `-n` performs a dry run and `-i` itemizes changes. A trailing slash copies contents rather than wrapping the source directory. `--exclude='/tmp/'` is anchored at the transfer root and excludes this one regenerable directory; it does not indiscriminately exclude every name containing tmp.

`rsync` can update existing destinations and by default may skip apparently unchanged files based on size/mtime. We copy into a new destination for each generation and verify all bytes independently. No `--delete`, `--inplace`, remote target, hard-link deduplication, overwrite or retention deletion is used. A dry run does not reserve space, freeze a changing source, or prove that a real transfer will succeed.

First validate the source against the independently declared full tree; verify expected modes and record a source capture start/end in UTC. Then build the trusted generation reference before copying. Use a `.pending` name for staging: a partially copied or unverified generation never becomes eligible for recovery. Promotion is by rename within one private backup directory (same filesystem, no concurrent writers). This is a visibility convention, not a power-loss durability guarantee; no fsync transaction is implemented.

```bash
capture_and_copy() (
    set -euo pipefail
    local gen="$1" ref pending final
    [[ "$gen" =~ ^g[0-9]{3}$ ]]
    ref="$CATALOG/$gen"
    pending="$BACKUPS/$gen.pending"
    final="$BACKUPS/$gen"
    [[ ! -e "$ref" && ! -L "$ref" && ! -e "$pending" && ! -L "$pending" && ! -e "$final" && ! -L "$final" ]]
    mkdir -- "$ref" "$pending" "$pending/payload"
    date -u +%FT%TZ > "$ref/capture-start.utc"
    inventory "$SRC" > "$EVIDENCE/$gen-source.tree"
    cmp -- "$CATALOG/source-tree.txt" "$EVIDENCE/$gen-source.tree"
    payload_inventory "$SRC" > "$EVIDENCE/$gen-included.tree"
    cmp -- "$CATALOG/expected-tree.txt" "$EVIDENCE/$gen-included.tree"
    check_contract_modes "$SRC"
    local apparent_bytes
    apparent_bytes=$(du -sb -- "$SRC" | awk '{print $1}')
    (( apparent_bytes <= 1048576 ))
    # Source is quiesced; only controlled paths are read.
    make_hashes "$SRC" > "$ref/files.sha256"
    metadata "$SRC" > "$ref/metadata.txt"
    cp -- "$CATALOG/expected-tree.txt" "$ref/tree.txt"
    date -u +%FT%TZ > "$ref/capture-end.utc"
    rsync -ani --exclude='/tmp/' -- "$SRC/" "$pending/payload/" > "$EVIDENCE/$gen-dry-run.txt"
    cat -- "$EVIDENCE/$gen-dry-run.txt"
    # Pause for human review in the dedicated shell.
    local decision
    printf 'Review paths, exclude, mount and budget. Type COPY only to approve: '
    read -r decision
    [[ "$decision" == COPY ]]
    [[ -z $(find "$pending/payload" -mindepth 1 -print -quit) ]]
    rsync -ai --exclude='/tmp/' -- "$SRC/" "$pending/payload/" > "$EVIDENCE/$gen-copy.txt"
    verify_payload "$pending/payload" "$ref" "$gen-copy-check"
    # Check that the source did not visibly change during capture/copy.
    make_hashes "$SRC" > "$EVIDENCE/$gen-source-after.sha256"
    metadata "$SRC" > "$EVIDENCE/$gen-source-after.meta"
    inventory "$SRC" > "$EVIDENCE/$gen-source-after.tree"
    cmp -- "$ref/files.sha256" "$EVIDENCE/$gen-source-after.sha256"
    cmp -- "$ref/metadata.txt" "$EVIDENCE/$gen-source-after.meta"
    cmp -- "$CATALOG/source-tree.txt" "$EVIDENCE/$gen-source-after.tree"
    cp -- "$ref/files.sha256" "$ref/metadata.txt" "$ref/tree.txt" "$pending/"
    # Only verified regular files/directories, archive paths relative to payload.
    tar -czf "$pending/payload.tar.gz" -C "$pending/payload" -- config datasets models
    gzip -t -- "$pending/payload.tar.gz"
    tar -tzf "$pending/payload.tar.gz" > "$EVIDENCE/$gen-archive-list.txt"
    LC_ALL=C sort "$EVIDENCE/$gen-archive-list.txt" > "$EVIDENCE/$gen-archive-sorted.txt"
    cmp -- "$CATALOG/expected-archive-members.txt" "$EVIDENCE/$gen-archive-sorted.txt"
    (cd -- "$pending" && sha256sum -- payload.tar.gz > "$ref/archive.sha256")
    cp -- "$ref/archive.sha256" "$pending/archive.sha256"
    # Exercise the archive before publication in a separate fresh destination.
    mkdir -- "$RESTORES/$gen-archive-precheck"
    tar --extract --gzip --file="$pending/payload.tar.gz" --directory="$RESTORES/$gen-archive-precheck" \
        --no-same-owner --same-permissions --keep-old-files
    verify_payload "$RESTORES/$gen-archive-precheck" "$ref" "$gen-archive-precheck"
    [[ ! -e "$final" && ! -L "$final" ]]
    mv -T -- "$pending" "$final"
    date -u +%FT%TZ > "$ref/promoted.utc"
    printf 'Verified generation: %s\n' "$gen"
)
capture_and_copy g001
```

Before typing `COPY`, examine the dry-run itemization: paths should be only the root and seven included entries; `tmp/` must be absent. `rsync` may show a directory metadata update for `./`; output varies by version and time. An empty payload after the dry run is an independently testable invariant. The generated archive comes exclusively from the just-verified controlled payload; it is not an arbitrary external archive. `tar -t` and `gzip -t` alone do not establish archive safety or data correctness; here the exact allowed member set, trusted construction and fresh private extraction target are the security boundary. The `--keep-old-files` flag refuses replacement of existing file members; `--no-same-owner` avoids privileged ownership restoration, while `--same-permissions` preserves archived modes in this known safe fixture. Files are ordinary nonprivileged modes only. Do not use this extraction recipe on untrusted archives (path traversal, symlinks, duplicate names, special modes and decompression bombs require separate admission and inspection). On a group-inheriting filesystem, metadata restoration may differ; stop and document the mismatch rather than weakening policy.

### 6.2 Create the second generation

Change only the owned synthetic fixture; keep g001 untouched. Confirm the first generation and its catalog before creating the second.

```bash
verify_payload "$BACKUPS/g001/payload" "$CATALOG/g001" g001-before-g002
printf '3,30,1\n' >> "$SRC/datasets/train.csv"
printf 'mock-model-version=2\n' > "$SRC/models/model.txt"
printf 'regenerable-cache-v2\n' > "$SRC/tmp/cache.tmp"
capture_and_copy g002
verify_payload "$BACKUPS/g001/payload" "$CATALOG/g001" g001-after-g002
verify_payload "$BACKUPS/g002/payload" "$CATALOG/g002" g002-after-promotion
if cmp -- "$CATALOG/g001/files.sha256" "$CATALOG/g002/files.sha256"; then
    printf 'Expected different generations, got identical manifests\n' >&2; exit 1
else
    rc=$?; [[ "$rc" -eq 1 ]]
fi
```

Do not infer a new generation from a timestamp alone. Here the synthetic row and model version changes must produce different manifests. Retention requires two **verified** generations, not two directories with plausible names. On a failed capture, mark it incomplete, do not reuse its identifier, leave earlier generations intact and start a fresh admitted run after diagnosis.

### 6.3 Record catalog, archive envelope and budget

```bash
verify_generation() (
    local gen="$1" label="$2" ref="$CATALOG/$1" stored="$BACKUPS/$1"
    [[ "$gen" =~ ^g[0-9]{3}$ && -d "$stored" && ! -L "$stored" ]] || exit 1
    [[ -f "$ref/promoted.utc" ]] || exit 1
    for record in files.sha256 metadata.txt tree.txt archive.sha256; do
        [[ -f "$stored/$record" && ! -L "$stored/$record" ]] || exit 1
        cmp -- "$ref/$record" "$stored/$record" || exit 1
    done
    cmp -- "$CATALOG/expected-tree.txt" "$ref/tree.txt" || exit 1
    [[ -f "$stored/payload.tar.gz" && ! -L "$stored/payload.tar.gz" ]] || exit 1
    (cd -- "$stored" && sha256sum --check --strict "$ref/archive.sha256") || exit 1
    gzip -t -- "$stored/payload.tar.gz" || exit 1
    verify_payload "$stored/payload" "$ref" "$label" || exit 1
)
verify_generation g001 g001-final
verify_generation g002 g002-final
for g in g001 g002; do
    printf '%s capture=' "$g"
    cat -- "$CATALOG/$g/capture-end.utc"
    printf 'archive_bytes='
    stat -c '%s' -- "$BACKUPS/$g/payload.tar.gz"
done
du -sk -- "$LAB"
df -Pk -- "$LAB"
df -Pi -- "$LAB"
entries=$(find "$LAB" -mindepth 1 -printf '.' | wc -c)
allocated_kib=$(du -sk -- "$LAB" | awk '{print $1}')
(( entries <= 256 && allocated_kib <= 16384 ))
```

Record a generation catalog: ID, capture start/end, promotion time, payload logical bytes, allocated KiB, archive bytes, expected inventory, manifest location, verification decision and retention status. The project stores both rsync and archive representations for learning; do not double-count them as independent physical backups. The source remains on the same failure domain. If the compressed archive is larger than the payload (common for tiny data), explain why header/padding overhead is expected. Do not prune to satisfy a budget unexpectedly; stop and retain the last known good copies.

## 7. Recovery drill without original-source access

### 7.1 Declare the simulated incident

Scenario S: a process cannot access the original dataset location. Do not delete, corrupt, rename or change the permissions of the original data. Simulate unavailability by assigning an alternate nonexistent path and **do not use the source variable in any restore or verification command**. The original directory remains physically present but is not an input to recovery. The catalog remains available by design; in a real disaster its independent availability is a requirement. Record the UTC incident declaration and a shell elapsed counter (`SECONDS`, whole-second resolution; do not equate zero seconds with zero latency).

Select g002 as the newest verified generation using the trusted catalog and actual validation. A generation ID is not proof of validity; if verification fails, stop and assess g001 rather than restoring damaged data. Restore to fresh destinations only.

```bash
UNAVAILABLE="$LAB/simulated-unavailable-source"
[[ ! -e "$UNAVAILABLE" && ! -L "$UNAVAILABLE" ]]
# No recovery operation below refers to the original SRC.
incident_utc=$(date -u +%FT%TZ)
start_seconds=$SECONDS
verify_generation g002 g002-incident-check
mkdir -- "$RESTORES/incident-g002-rsync"
rsync -ani -- "$BACKUPS/g002/payload/" "$RESTORES/incident-g002-rsync/" > "$EVIDENCE/restore-g002-dry-run.txt"
cat -- "$EVIDENCE/restore-g002-dry-run.txt"
printf 'Review restore target and listed paths. Type RESTORE: '
read -r decision
[[ "$decision" == RESTORE ]]
[[ -z $(find "$RESTORES/incident-g002-rsync" -mindepth 1 -print -quit) ]]
rsync -ai -- "$BACKUPS/g002/payload/" "$RESTORES/incident-g002-rsync/" > "$EVIDENCE/restore-g002-copy.txt"
verify_payload "$RESTORES/incident-g002-rsync" "$CATALOG/g002" restore-g002
printf 'id,value,label\n1,10,0\n2,20,1\n3,30,1\n' > "$EVIDENCE/expected-g002-train.csv"
printf 'mock-model-version=2\n' > "$EVIDENCE/expected-g002-model.txt"
cmp -- "$EVIDENCE/expected-g002-train.csv" "$RESTORES/incident-g002-rsync/datasets/train.csv"
cmp -- "$EVIDENCE/expected-g002-model.txt" "$RESTORES/incident-g002-rsync/models/model.txt"
elapsed=$(( SECONDS - start_seconds ))
printf 'incident_utc=%s\nverified_utc=%s\nlocal_elapsed_seconds=%s\n' \
    "$incident_utc" "$(date -u +%FT%TZ)" "$elapsed" > "$EVIDENCE/recovery-g002-time.txt"
cat -- "$EVIDENCE/recovery-g002-time.txt"
```

The measured interval includes candidate validation, manual review, transfer and independent verification in this exercise; it excludes real disaster detection, provisioning, customer approval and cutover. Record these separately as unmeasured. A real service should not resume until application-level functional tests and authorization pass. The simple CSV/model checks above are the synthetic business oracle, not model inference.

### 7.2 Recover independently from the compressed archive

This tests a second representation without copying from the stored payload directory. Check the archive against the trusted digest before extraction, inspect its member list, and compare the expected exact entries. Tar listing here is valid for our known simple controlled names only. Do not treat it as a general safe archive parser.

```bash
(cd -- "$BACKUPS/g002" && sha256sum --check --strict "$CATALOG/g002/archive.sha256")
gzip -t -- "$BACKUPS/g002/payload.tar.gz"
tar -tzf "$BACKUPS/g002/payload.tar.gz" > "$EVIDENCE/actual-archive-members-unsorted.txt"
LC_ALL=C sort "$EVIDENCE/actual-archive-members-unsorted.txt" > "$EVIDENCE/actual-archive-members.txt"
cmp -- "$CATALOG/expected-archive-members.txt" "$EVIDENCE/actual-archive-members.txt"
mkdir -- "$RESTORES/incident-g002-archive"
tar --extract --gzip --file="$BACKUPS/g002/payload.tar.gz" --directory="$RESTORES/incident-g002-archive" \
    --no-same-owner --same-permissions --keep-old-files
verify_payload "$RESTORES/incident-g002-archive" "$CATALOG/g002" restore-archive-g002
cmp -- "$EVIDENCE/expected-g002-train.csv" "$RESTORES/incident-g002-archive/datasets/train.csv"
```

For general untrusted archives, even matching member names is insufficient because types, symlink targets, duplicates and resource use matter; this extraction is only of an archive constructed from your own verified regular-file fixture, under the same private trust assumption, with verified archive hash. Do not import archive contents from an external party. SHA-256 is a content integrity check against a trusted reference, not proof of authenticity when an attacker can change both data and digest.

## 8. Controlled negative tests and last-good recovery

All negative tests modify only a newly named incident copy. Never alter source, g001, g002, the trusted catalog or previous successful restores to manufacture a failure. Preserve test artifacts and diagnose from the evidence. Negative test success means the verifier rejected the intended defect for the expected reason, not simply that some unrelated command failed.

### 8.1 Detect silent content corruption

Change the mock model bytes but restore the whole-second mtime to match the trusted reference using a timestamp reference from the known good generation. This illustrates why equal size/time metadata is not sufficient. The replacement has equal length (one digit changes). The trusted digest remains unchanged.

```bash
BAD="$INCIDENTS/g002-corrupt"
mkdir -- "$BAD"
rsync -ai -- "$BACKUPS/g002/payload/" "$BAD/" > "$EVIDENCE/corrupt-copy.txt"
verify_payload "$BAD" "$CATALOG/g002" bad-before
printf 'mock-model-version=9\n' > "$BAD/models/model.txt"
touch -r "$BACKUPS/g002/payload/models/model.txt" -- "$BAD/models/model.txt"
metadata "$BAD" > "$EVIDENCE/bad-after-meta.txt"
cmp -- "$CATALOG/g002/metadata.txt" "$EVIDENCE/bad-after-meta.txt"
[[ $(stat -c '%s' -- "$BAD/models/model.txt") == $(stat -c '%s' -- "$BACKUPS/g002/payload/models/model.txt") ]]
# Independent direct hash check: require the specific file's digest to differ.
make_hashes "$BAD" > "$EVIDENCE/bad-actual.sha256"
if cmp -- "$CATALOG/g002/files.sha256" "$EVIDENCE/bad-actual.sha256"; then
    printf 'Corruption unexpectedly not detected\n' >&2; exit 1
else
    rc=$?; [[ "$rc" -eq 1 ]]
fi
if verify_payload "$BAD" "$CATALOG/g002" corrupt-check > "$EVIDENCE/corrupt-result.txt" 2>&1; then
    printf 'Unexpected verifier acceptance\n' >&2; exit 1
else
    rc=$?; [[ "$rc" -eq 1 ]]
fi
cat -- "$EVIDENCE/corrupt-result.txt"
grep -Fx 'models/model.txt: FAILED' "$EVIDENCE/corrupt-result.txt"
```

Expected D/I output includes `models/model.txt: FAILED` and a checksum warning; other hashes should still be OK. Review it. A nonzero exit code caused by a missing tool or wrong reference is not a corruption detection pass.

### 8.2 Detect unexpected file and metadata drift

These are separate copies so that each failure isolates a single defect. The checksum tool alone would accept an extra file because that filename is not in the trusted manifest. It would also accept an unchanged file whose mode has changed.

```bash
EXTRA="$INCIDENTS/g002-extra"
MODE="$INCIDENTS/g002-mode"
mkdir -- "$EXTRA" "$MODE"
rsync -a -- "$BACKUPS/g002/payload/" "$EXTRA/"
rsync -a -- "$BACKUPS/g002/payload/" "$MODE/"
verify_payload "$EXTRA" "$CATALOG/g002" extra-before
verify_payload "$MODE" "$CATALOG/g002" mode-before
printf 'unexpected\n' > "$EXTRA/unexpected.txt"
chmod 400 -- "$MODE/config/run.conf"
(cd -- "$EXTRA" && sha256sum --check --strict "$CATALOG/g002/files.sha256")
(cd -- "$MODE" && sha256sum --check --strict "$CATALOG/g002/files.sha256")
if verify_payload "$EXTRA" "$CATALOG/g002" extra-check; then
    printf 'Extra file unexpectedly accepted\n' >&2; exit 1
else
    rc=$?; [[ "$rc" -eq 1 ]]
fi
if verify_payload "$MODE" "$CATALOG/g002" mode-check; then
    printf 'Mode drift unexpectedly accepted\n' >&2; exit 1
else
    rc=$?; [[ "$rc" -eq 1 ]]
fi
[[ $(stat -c '%a' -- "$MODE/config/run.conf") == 400 ]]
```

The deliberately changed mode is more restrictive (0400), not a confidentiality violation. In real operations inappropriate permissive modes also matter, but do not weaken the lab to demonstrate them. `extra-check.tree` must contain `f unexpected.txt`; the mode test must fail the mode contract, not content integrity. Keep before and after evidence.

### 8.3 Select the last good generation under the incident scenario

Scenario S: the newest *available* generation is the corrupted candidate clone and g002's known-good original is deemed unavailable to the simulated operator. Keep g002 physically intact and do not use it to perform the fallback restore. Since the bad candidate fails, validate g001 against its own catalog and restore it to a new path. The choice intentionally sacrifices the newest row/model version to demonstrate RPO trade-off. In an actual incident, a verified g002 still available would be preferable to g001.

```bash
fallback_start=$SECONDS
verify_generation g001 g001-fallback-check
mkdir -- "$RESTORES/incident-g001-fallback"
rsync -ani -- "$BACKUPS/g001/payload/" "$RESTORES/incident-g001-fallback/" > "$EVIDENCE/fallback-dry-run.txt"
cat -- "$EVIDENCE/fallback-dry-run.txt"
printf 'Review fallback version and destination. Type FALLBACK: '
read -r decision
[[ "$decision" == FALLBACK ]]
[[ -z $(find "$RESTORES/incident-g001-fallback" -mindepth 1 -print -quit) ]]
rsync -ai -- "$BACKUPS/g001/payload/" "$RESTORES/incident-g001-fallback/" > "$EVIDENCE/fallback-copy.txt"
verify_payload "$RESTORES/incident-g001-fallback" "$CATALOG/g001" fallback-g001
printf 'id,value,label\n1,10,0\n2,20,1\n' > "$EVIDENCE/expected-g001-train.csv"
printf 'mock-model-version=1\n' > "$EVIDENCE/expected-g001-model.txt"
cmp -- "$EVIDENCE/expected-g001-train.csv" "$RESTORES/incident-g001-fallback/datasets/train.csv"
cmp -- "$EVIDENCE/expected-g001-model.txt" "$RESTORES/incident-g001-fallback/models/model.txt"
printf 'local_fallback_elapsed_seconds=%s\n' "$(( SECONDS - fallback_start ))" > "$EVIDENCE/recovery-g001-time.txt"
# End the simulation: confirm both original verified generations remain good.
verify_generation g001 g001-last-good
verify_generation g002 g002-last-good
```

Calculate recovery-point age using the declared simulated incident time minus each generation's recorded capture end. GNU `date -d` converts an ISO timestamp to epoch seconds. The following comparison holds the original incident declaration fixed so that it compares the two recovery points against the same incident, rather than confusing recovery delay with data loss.

```bash
incident_epoch=$(date -u -d "$incident_utc" +%s)
for g in g001 g002; do
    capture_epoch=$(date -u -d "$(cat -- "$CATALOG/$g/capture-end.utc")" +%s)
    age=$(( incident_epoch - capture_epoch ))
    (( age >= 0 )) || { printf 'Clock inconsistency; stop and investigate\n' >&2; exit 1; }
    if (( age <= 3600 )); then decision=within-target; else decision=outside-target; fi
    printf '%s recovery_point_age_seconds=%s illustrative_60min_target=%s\n' "$g" "$age" "$decision"
done > "$EVIDENCE/recovery-point-age.txt"
cat -- "$EVIDENCE/recovery-point-age.txt"
```

If time synchronization changed during the experiment, treat the clock measurement as suspect rather than reporting a negative recovery-point age. The actual lab captures may be seconds apart; separately analyze the illustrative 60-minute RPO scenario. Record the one missing row and older model version in the fallback result. Do not claim that an RPO was met simply because recovery succeeded.

## 9. Backup/recovery runbook and operational troubleshooting

### 9.1 Runbook (adapt to your actual evidence)

| Phase | Action | Gate / evidence | Stop / rollback |
|---|---|---|---|
| Prepare | Obtain approval; identify UID, source, destination, mount, free bytes/inodes, data rights, quiescence and budget | Recorded plan, exact paths, independent destination/failure domain | No ambiguous source or unauthorized write. |
| Capture | Freeze writes by agreement; capture expected path set, metadata, hashes and timestamp | Source contract passes; manifest secured separately | Stop on mismatch, unsupported type or changing source. |
| Stage | Create new `.pending` generation; dry-run rsync; review exclusions and exact target | Empty destination remains empty after dry run | Cancel on wrong target or unexpected file. |
| Transfer | Copy only scoped data; compare bytes, modes, owners, group, mtime and path/type set | All required comparisons pass | Incomplete generation remains ineligible. |
| Package | Build compressed archive, test gzip, inspect member set, hash and restore to fresh path | Verified archive and independent precheck | Keep prior generation; no untrusted extraction. |
| Promote | Rename verified staging directory; record promotion and retention | Two verified generations maintained; trusted reference preserved | Do not retire older generation if new one fails. |
| Incident | Declare incident, preserve evidence, stop writes; identify approved recovery destination | Incident timestamp, affected assets and selected recovery point | Do not overwrite original or launch broad recovery. |
| Select | Verify newest available candidate against trusted catalog | Valid envelope, path set, metadata, content | Reject failed candidate; choose older verified version, disclose loss. |
| Restore | Create fresh path, review transfer/extraction, restore and independently verify | Functional oracle, content and metadata match | Preserve failed restore; retry in another fresh path only after diagnosis. |
| Release | Obtain owner approval after functional check; record RPO/RTO and residual risks | In this drill no live cutover; record readiness decision only | If gate fails, remain unavailable and escalate. |
| Close | Retain evidence, review failures, record storage and cleanup | Last-good generations intact; no unrelated state change | Preserve unresolved artifacts until approved disposal. |

### 9.2 Diagnose before remediation

| Symptom | Likely cause | Smallest safe investigation and response |
|---|---|---|
| `rsync` nonzero | Missing path, permission, full filesystem, I/O error or changing source | Record exact status/output, `stat` authorized path, `df -Pk/-Pi`, recheck mount; never promote partial transfer. Rsync status 23 indicates partial transfer due to error, 24 vanished source files; both fail this quiesced contract. |
| Unexpected nested source directory | Missing trailing slash or wrong target | Review dry-run and expected path set; do not reorganize a trusted generation in place. Start a new staging path. |
| Missing data file | Exclusion too broad, source mismatch, incomplete copy | Compare source expected list to scoped dry run and generation inventory. Fix policy in a new capture. |
| Hash mismatch | Changed bytes, wrong generation reference, interrupted transfer | Confirm trusted catalog ID and compare individual digests. Quarantine suspect generation logically; never regenerate reference from it to pass. |
| Hash check passes but inventory fails | Extra/missing type, unintended path or link | Compare tree records; no automatic deletion. Preserve evidence and choose clean recovery. |
| Mode/owner/group/mtime differs | Umask, ACL inheritance, different mount or identity, extraction flags | Inspect `stat`, `id`, local ACL tools when available; compare reference. Do not apply recursive chmod/chown or disable MAC. |
| Gzip test fails | Damaged or truncated compressed data | Verify archive hash; keep suspect copy; use separately verified representation or generation. |
| Archive hash valid but extraction fails | Wrong destination, insufficient space, policy/metadata restrictions | Check destination and capacity; do not extract over existing files; investigate within admitted boundary. |
| `df` and `du` disagree | Filesystem-wide vs subtree scope, sparse files, overhead, open deleted files | Inspect bounded usage and mount context; no filling disk or global scans. |
| Both generations invalid | Common failure domain, compromised catalog or missed capture | Stop; escalate; seek an independently protected copy. Do not claim recovery. |
| Recovery exceeds objective | Retrieval or verification too slow, approvals delayed | Record actual elapsed intervals and bottleneck; revise plan only with owner acceptance. |

### 9.3 Engineering limitations and maintenance policy

- Data captured from a live database or changing training checkpoints can be inconsistent despite valid per-file hashes. Require application-consistent snapshots or a quiescence protocol before adapting this design. Before/after hash checks do not prove absence of transient writes.
- `rsync -a` and tar do not automatically protect extended ACLs, xattrs or all security labels. Adding `-A/-X` or tar ACL/xattr options requires platform support, privilege planning, a metadata-specific oracle and an independent restore test. Do not assume a checksum verifies metadata.
- Use multiple failure domains for important backups: e.g., primary data plus separately managed backup storage and an offline/immutable copy. A network share is not automatically independent or immutable. A VM snapshot is useful rollback but not a complete backup strategy; it may omit external disks or capture inconsistent application state.
- Scheduling and monitoring belong to a separately approved operational design: plan verification frequency, alert ownership, retry limits, failure handling and recovery drills. No cron/systemd modifications in this project. Never schedule deletion by default. Discuss archival retention, legal holds, encryption and key recovery, backup access revocation, cost and restore bandwidth before production.
- A checksum can detect accidental corruption if the reference is trusted. Authenticated provenance, protected storage and key custody are separate controls. Never publish real dataset paths, identities, sensitive samples, keys or logs in a portfolio.

## 10. Independent practical challenge

After preserving the guided evidence, create a new admitted private run and independently repeat the workflow with changed synthetic input (for example a different row value and model version) and an independently declared expected inventory/manifest. Do not modify the guided generations. Plan a retention policy and a different RPO/RTO target; justify it. Introduce one new excluded regenerable file by modifying the expected full source inventory and exclusion policy deliberately; confirm included inventory stays correct. Choose a distinct negative fault (e.g., missing expected file in a disposable clone created without that file, or archive truncation in a disposable separate copy using a small synthetic replacement). Do not delete the original, trusted catalog or last-good generation. Predict the failing layer, verify the rejection, recover using an eligible generation and explain the result without copying the guided transcript. If you cannot reproduce the steps independently, revisit SC03–04/SC10 and Labs 03,04,08.

Optional supervised extension: repeat on a separately provisioned, authorized virtual storage destination already mounted by an administrator. Inspect `findmnt` and the hypervisor/storage topology; record the separate logical/device and shared physical failure domains. No mount, format, LVM, swap, NFS or boot operations are part of this exercise. Do not require paid services or a new disk to pass the local procedure gate. Independent physical disaster-recovery validation remains a separate pending capability.

## 11. Evidence, capacity recheck, cleanup and deliverables

### 11.1 Final evidence and budget

```bash
# Do not include the source in recovery validation; rechecking generations is sufficient.
verify_generation g001 g001-close
verify_generation g002 g002-close
find "$BACKUPS" -mindepth 1 -maxdepth 1 -type d -printf '%f\n' | LC_ALL=C sort > "$EVIDENCE/generations.txt"
printf 'g001\ng002\n' > "$EVIDENCE/expected-generations.txt"
cmp -- "$EVIDENCE/expected-generations.txt" "$EVIDENCE/generations.txt"
du -sk -- "$LAB"
df -Pk -- "$LAB"
df -Pi -- "$LAB"
entries=$(find "$LAB" -mindepth 1 -printf '.' | wc -c)
allocated_kib=$(du -sk -- "$LAB" | awk '{print $1}')
printf 'fixture_entries=%s\nallocated_kib=%s\n' "$entries" "$allocated_kib"
# Stop if above the original agreed budget; record any discrepancy, no deletion to hide it.
(( entries <= 256 && allocated_kib <= 16384 ))
```

The final evidence count includes all restored paths and test clones as well as manifests and logs. Record actual entries and compare against your admitted budget at every phase; if the 256-entry or 16 MiB limit is approached, stop before additional copying and reassess capacity and admission. Do not treat a code threshold as an enforced quota. Keep both generations until the reviewer confirms recovery and cleanup plan.

### 11.2 Evidence contract

Use D (documented behavior), I (illustrative output/calculation), S (simulated incident), E (your observed execution in identified environment), P (pending). Keep the raw local evidence private and produce a redacted reviewer copy. A simulation is not a real disaster and example results are not learner observations.

| Required deliverable | Minimum evidence |
|---|---|
| Backup requirements and design | Data inventory, include/exclude rationale, objectives, threat/failure-domain diagram, identity/mode contract. |
| Admission and versions | Approved environment, non-root identity, mount, storage/inodes, tool versions, limitations and data rights. |
| Generation catalog | IDs, capture/promotion time, manifests, metadata, archive digests, capacity and status, prior generation preserved. |
| Transfer evidence | Reviewed dry runs and actual rsync outputs, empty-target checks and status, exclusions, exact paths redacted. |
| Archive evidence | Gzip test, member list, trusted archive digest, independently restored archive proof. |
| Recovery evidence | New targets, no source input, exact tree/metadata/hash comparisons, CSV/model oracle, elapsed time and RPO/RTO discussion. |
| Negative tests | Before/after clone evidence, checksum failure, extra path rejection, mode drift rejection, fallback generation and unchanged trusted originals. |
| Runbook | Operational sequence, approvals, selection/rollback, stop criteria, retention and maintenance policy. |
| Independent rerun | New synthetic variation, own plan, predictions, actual evidence and remediation. |
| Cleanup and residual risks | Final generation validation, explicit disposal decision, no unrelated changes; unresolved physical failure-domain limitations. |

Suggested record for each test: ID, UTC start/end, command and exit status (capture immediately), expected behavior, actual result, independent oracle and evidence path, discrepancy, corrective action, rerun reference, evidence class, reviewer, pass/fail/pending. Record failures instead of editing historical evidence. Keep version identifiers of reused lab artifacts and distinguish reuse from a new test.

### 11.3 Safe cleanup

There is no destructive cleanup command in this project. After independent review and explicit approval, export only sanitized evidence, then discard the authorized disposable guest using its normal lifecycle (ensure no unrelated guest or data is affected). If working on a native private fixture, retain the known directory and inventory until the owner approves disposal; inspect every exact intended artifact and use individually reviewed removal operations under the stage safe-execution policy. Do not recursively remove an expanded shell variable, use synchronization with deletion, delete the original to demonstrate recovery, or remove a last-good copy to free space. Close the dedicated shell to avoid leaking `umask`, locale and variables into normal work. Record cleanup pending if you retain the fixture. No automatic retention or background jobs were installed.

## 12. Acceptance, mastery and technical defense

The following project-specific gates precede any numerical assessment. All are mandatory for local practical acceptance; an unavailable tool or failed test remains pending or failed, not a pass. This is an individual project rubric aligned to the roadmap's later `Projects/project-acceptance-criteria.md`; that supporting file is not a prerequisite for reading this project and does not yet establish a verified learner result.

| Gate | Required result |
|---|---|
| Admission and safety | Approved non-root fixture, small synthetic data, budget observed, no unauthorized changes or disclosure. |
| Inventory and exclusions | Independently expected exact source and payload path/type sets; regenerable tmp excluded and documented. |
| Two verified generations | Separate g001/g002 logical full copies and archives, distinct manifests, both valid before and after drill; no last-good loss. |
| Transfer and packaging | Reviewed dry runs without changes, actual transfers, trusted archive list/hash/gzip and independent restore. |
| Metadata and integrity | Exact included regular files, expected modes, numeric owner/group and whole-second mtime and SHA-256; no symlinks or unexpected entries. |
| Source-independent recovery | Fresh destination from chosen generation only, catalog available, content and business oracle match, original untouched. |
| Negative and fallback | Specific corrupt content rejected, extra and mode defects rejected, g001 fallback validated and data loss explained, both originals remain verified. |
| Objectives and evidence | Recovery time recorded, RPO/RTO reasoned, no production or physical DR claim, evidence honest and reproducible. |
| Independent rerun and defense | Changed synthetic case independently implemented and explained; reviewer can reconstruct result. |
| Cleanup | Approved disposal or explicitly recorded safe retention/pending cleanup; no hidden background activity or unrelated state change. |

Suggested scoring (after all mandatory gates): design/mechanisms 25; independently reproduced functional and negative tests 25; safety/security/data protection 20; recovery and cleanup 15; evidence/documentation 15. Target at least 80/100. A high score cannot compensate for a failed mandatory gate. Assess each category against specific evidence; missing live evidence is not replaced with a paper simulation. If a gate is pending, complete remediation and retest before recording mastery.

### Technical defense (answer independently)

1. Why does `rsync` mirroring not replace versioned backup retention? What happens if corrupt data is mirrored?
2. Why does the trailing slash matter? What does the root-anchored exclude match?
3. Why is a successful dry run insufficient? What status and evidence prove transfer success?
4. Why are the trusted catalog and backup copies logically separated? What compromise still defeats this design?
5. Why does the SHA-256 check miss extra files and permission drift? Which independent oracles catch them?
6. Why can content corruption pass size/mtime comparison? Explain the controlled negative test.
7. Why does a verified gzip stream not prove correct dataset restoration? Why inspect the exact member list and hash?
8. Which metadata is preserved, and which is outside this contract? Why is non-root ownership restoration limited?
9. Given the 10:00/09:00 recovery points and 10:45 incident, calculate both recovery-point ages and classify against the 60-minute RPO.
10. Explain the difference between measured local restore time and RTO, and the lost row/model version in g001 fallback.
11. Why is the simulation not physical disaster recovery? What independent evidence would establish a separate failure domain?
12. If both candidates fail verification, why should the operator stop rather than generate new manifests from the bad data?

Reviewer: select one unseen synthetic variation, ask the learner to predict failure and identify safe recovery steps without AI-generated commands; then request the actual evidence. Require a fresh run if the learner cannot defend its decisions. Record a mastery decision separately from curriculum file completion.

## 13. Industry application and downstream handoff

Data engineering uses versioned datasets, schema and pipeline checkpoint recovery. ML/MLOps teams must align model artifacts, data versions, configuration, evaluation inputs and reproducibility evidence. DevOps/SRE use runbooks, recovery objectives, retention and recovery drills; platform engineers add independent storage failure domains, controlled access and automated integrity checks. Backend/distributed systems require application-consistent backups and recovery invariants beyond a local filesystem copy. AI infrastructure engineering must balance storage and retrieval costs, checkpoint size, bandwidth, confidentiality and time-to-recovery. None of these production capabilities is established merely by passing this local drill.

Transfer the sanitized generation catalog, runbook, test matrix and limitation record to the later Linux integrated capstone and portfolio as reusable evidence, not as separate claims of independent mastery. The next supporting document is `Projects/README.md`; the module-level acceptance criteria and assessments follow in their original order. Do not change the project tree.
