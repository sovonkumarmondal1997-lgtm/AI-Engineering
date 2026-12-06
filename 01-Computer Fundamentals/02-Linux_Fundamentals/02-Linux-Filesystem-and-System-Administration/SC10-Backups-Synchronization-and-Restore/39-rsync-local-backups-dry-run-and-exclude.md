# 39 — rsync, Local Backups, Dry Runs and Exclusions

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC10-Backups-Synchronization-and-Restore/`  
**File:** `39-rsync-local-backups-dry-run-and-exclude.md`  
**Scheduled position:** 45/70 (original lesson number 39)  
**Suggested active study:** 2–3 hours plus independent practice (proposed).

> **Safety contract:** Run only as an authorized non-root user in a fresh private Linux-native laboratory directory, with synthetic data and known local paths. No real datasets, credentials, system directories, remote endpoints, host shares, root crontabs, storage changes, or deletion-enabled synchronization. Do not copy into an existing backup generation. Inspect and approve each dry run before the corresponding transfer. Preserve source and historical generations; use a disposable scratch mirror for update experiments. A same-filesystem exercise demonstrates mechanics, not an independent backup failure domain. Stop on unexpected paths, permissions, types, capacity, output or exit status.

## 1. Purpose, prerequisites and outcomes

In the previous lesson you created dated copies and verified a restore. Imagine that a 100 GiB dataset changes by only 2 GiB between daily runs. Copying the entire dataset into a working mirror every day can waste I/O and time. A synchronization utility can inspect the source and receiver, select changed files and avoid rewriting unchanged ones. That is the problem rsync addresses. It does not decide which business data is essential, whether a dataset is consistent, which recovery point should be kept, or whether a backup survives a failed drive. These remain engineering responsibilities.

### 1.1 Reuse prerequisite knowledge

| Curriculum reference | Reuse |
|---|---|
| Stage 0 storage, operating systems and virtualization; Module 01 shell | Persistent files, paths, quoting, command resolution, status, redirection, safe Bash scripts and isolated workspaces |
| [File types and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Distinguish names, regular files, symbolic links, hard links and inode identity |
| [File search](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded inventory and filename predicates |
| [Ownership](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | Metadata, effective access and private directory boundaries |
| [Capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md), [storage inventory](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/14-lsblk-blkid-findmnt-and-storage-device-inventory.md), [durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Destination identity, free blocks/inodes and crash-durability limits |
| [Checksums](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md), [comparison](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Independent reference digests and byte comparisons |
| [Package trust](../SC05-Package-Management-and-OS-Patching/26-package-repositories-signatures-updates-and-pinning.md) | Trusted installed tools; no arbitrary downloads |
| [Secret hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md), [encryption](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/41-filesystem-encryption-and-secret-storage-awareness.md) | Protect copies, manifests and recovery credentials |
| [Backup fundamentals](38-backup-copy-rotation-restore-and-verification.md) | Generations, retention, consistency, RPO/RTO and restore testing |

Before live work, demonstrate shell quoting, absolute and relative paths, `stat`, `sha256sum`, immediate exit status and a known private fixture. Retrieve the stage admission evidence. Revisit only missing prerequisites. If rsync or an approved environment is unavailable, use the alternative in §9 and record the live competency as pending.

### 1.2 What you should be able to do

- Describe rsync's sender/receiver comparison and transfer process, including the distinction between quick check, checksum selection and transfer verification.
- Predict destination trees with and without a source trailing slash; identify wrong or overlapping destinations before writes.
- Select and explain archive, dry-run, itemization, exclude and checksum options and interpret representative output and status codes.
- Explain the differences among synchronization, incremental transfer, versioned backup and independent disaster recovery.
- Apply a reviewed exclusion policy to a tiny known dataset, verify inventory, content and selected metadata, and restore from a named generation without modifying the source.
- Diagnose common failures, preserve evidence and plan safe recovery without enabling deletion or weakening security.

Study §§2–6 first, predict each guided result, execute §7 only after admission, then investigate §8 and attempt §11 independently. Use §12 to determine mastery, not merely completion.

**Evidence labels used here:** D = documented behavior (version dependent); I = illustrative example/expected output; S = simulated incident; E = your actually observed execution; P = pending. All example outputs are I unless explicitly observed and recorded by you.

## 2. Synchronization and internal working mechanisms

### 2.1 Source, receiver and desired state

A source is the file tree whose selected contents you intend to copy. A destination is a receiving path. A transfer root is the logical top from which rsync interprets relative path names and filter rules. The source and destination need not be on different machines; this lesson uses two directories in one Linux environment.

rsync is ordinarily directional. A command from A to B does not independently reconcile edits made on both sides. Running it in the reverse direction is a new transfer with different risks. A file that exists only at B normally remains when deletion is not requested, but a source entry can still overwrite or replace an incompatible destination entry as part of an update. Absence of `--delete` is not an overwrite safeguard.

| Mechanism | Intended result | What it does not promise |
|---|---|---|
| `cp -a` of a known tree to a fresh destination | Straightforward archive-style copy | Change-based selection or independent recoverability |
| rsync to an existing working mirror | Update selected changed paths | Historical versions or preservation of receiver-only edits |
| rsync to a new dated generation | Separate selected tree for a named capture | Automatic deduplication, consistent live database capture or offsite protection |
| Protected versioned backup with verified restore | Recover an approved historical state | Zero downtime or zero data loss unless objectives and evidence support that |

Incremental synchronization means that subsequent runs can skip unchanged files; it is not the same as the incremental-backup dependency chain from lesson 38. Copying into a fresh empty generation with ordinary rsync still needs to populate every selected file. More advanced generation deduplication using shared hard links needs separate immutability and deletion analysis and is not part of this lab.

### 2.2 Logical architecture

```text
Known source tree                        Known destination tree
       |                                          |
       v                                          v
Scan selected paths --> file list --> compare receiver metadata
       |                                |
       |                       decide which files need update
       |                                |
       +--> selected bytes ------------> reconstruct/write file
                                        |
                                  requested metadata
                                        |
                                command outcome and report
                                        |
                    independent inventory + trusted hash + restore
```

This is a logical model; modern rsync may build the list incrementally, pipeline work and use multiple local processes. It is not a database transaction. The source can change between its inventory, selection and reading. The receiver can change between preview and execution. If consistency matters, capture from a stable application export or approved consistent snapshot, not an actively changing directory. For ordinary regular files rsync generally builds a replacement temporary file and renames it into place unless options or circumstances change the write method. Individual publication is different from atomic publication of the entire tree. Failure can leave a partially updated tree. A process exit code is not a crash-consistency or fsync guarantee.

### 2.3 Quick check and checksum-based selection

By default, regular-file data selection uses file size and modification time. If both match under applicable timestamp comparison rules, rsync normally skips transferring file contents; requested attribute changes can still occur. This is efficient because metadata inspection avoids reading every byte. It assumes modification time is a useful signal.

| Source vs receiver | Typical default data-selection result |
|---|---|
| 16 bytes vs 12 bytes | Select for transfer |
| Same length, different modification time | Select for transfer |
| Same length and matching modification time, different bytes | May skip data; false equivalence |
| Same bytes, same time, different permissions | May update permissions without data transfer |

`-c` (`--checksum`) changes pre-transfer selection: for equal-size regular files, it compares content checksums rather than relying on modification time. Both sides may have to read large amounts of data. It does not make the source immutable. The checksum algorithm depends on the installed version and negotiated/selected options. Ordinary transferred-file reconstruction also normally has a transfer checksum, which is distinct from `-c` and does not validate files that were skipped. Neither is a substitute for comparing the entire required inventory against a protected external SHA-256 reference or testing the restored application.

### 2.4 Delta transfer versus whole-file transfer

The traditional rsync delta algorithm can use block signatures (weak rolling and stronger checksums) of existing receiver content to discover matching regions, then send unmatched literal bytes and references to matching blocks. It can save network transfer when large files are similar, at the expense of additional computation and reads. Do not infer byte savings from a file count.

For ordinary local-path transfers the default is generally whole-file transfer for each selected file (`--whole-file`, subject to documented exceptions). rsync still skips unchanged files using its selection logic. It normally does not scan the receiver to send only the modified blocks of a selected local file. For example, a 2 GiB checkpoint with just 4 MiB modified may still require copying the full 2 GiB when selected. `--no-whole-file` is an alternative algorithm choice, not a recommended universal optimization; measure I/O, CPU and throughput with a separate authorized workload. Avoid `--inplace` here: a failed update can leave a corrupted receiving file and hard links may expose changes elsewhere.

## 3. Paths, trailing slashes and destination safety

### 3.1 Syntax and interpretation (D/I)

General local syntax: `rsync [OPTIONS] -- SOURCE DESTINATION`. The `--` ends option parsing. Quote shell variables and filter patterns. The following are path illustrations only; run the exact admitted examples in §7 instead. Assume the existing empty directories `backup-one` and `backup-two` and the source `data`:

```text
data/
├── records.csv
└── schema/
    └── format.txt

rsync -a -- data backup-one/       rsync -a -- data/ backup-two/
backup-one/                        backup-two/
└── data/                          ├── records.csv
    ├── records.csv                └── schema/
    └── schema/                        └── format.txt
        └── format.txt
```

The source without slash transfers the directory by name into an existing directory. With the slash it transfers its contents, including hidden entries unless excluded; attributes of the source directory can still be applied to the receiving directory. A destination ending in slash signals directory intent; it is not the same rule as the source slash. A missing destination, a single file and an existing directory can produce different rename/create interpretations. Create the intended empty destination first and confirm it is a directory. Never rely on an accidentally nonexistent path to imply a desired tree.

Avoid `data/*`: shell expansion excludes dotfiles by default and changes the operand set and filter-root assumptions. Use the quoted directory operand with intended slash. Relative paths depend on current working directory; absolute paths and independently verified physical directory identity reduce ambiguity but do not eliminate races or malicious links.

### 3.2 Preflight and stop rules

1. Identify who owns the data, what version is intended, and whether the source is quiescent. Work as the least privileged authorized identity.
2. Verify `pwd -P`, source and destination physical paths, ownership, directory types, and expected mount identities with `findmnt --target`. If the destination is meant to be a mounted backup disk, an existing empty mountpoint is not proof it is mounted; compare intended filesystem/source identifier. Check `df -h` and `df -i` for the destination; use `du` for bounded estimates.
3. Ensure source and destination are different and neither is nested in the other. Reject unexpected symlinks or hard-link aliases, bind mounts and host shares in the exercise. Never use a path named by an untrusted file or arbitrary argument as a backup target.
4. Decide expected files, directories, filters and metadata before copying. The lab uses only known regular files and directories. Do not use link-following options such as `-L` to resolve unknown paths; archive mode copies symlinks as links by default, and restored links may later resolve outside the tree. Do not run this workflow with unknown object types.
5. Preview against the exact target and options (only remove `-n` to execute). Review every item and any error. Confirm the mount, paths, source state, target and budget again. Do not treat a preview as authorization or a dry run as a transaction lock.
6. Verify actual receiver state independently. Preserve previous generations. Abort rather than improvising a destructive repair.

Local transfer only: a colon in some operands can signal remote syntax. Use absolute, controlled local paths that cannot be parsed as remote endpoints. No SSH, remote daemon or network copying in this lesson.

## 4. Archive mode, filtering and command reference

### 4.1 Archive mode and metadata

`-a` is shorthand for `-rlptgoD` in mainstream rsync (except nuances with `--files-from`, not used here). It is not a compressed archive format.

| Component | Requests | Limitations |
|---|---|---|
| `-r` | Recursive tree copy | Bound traversal to the intended dataset |
| `-l` | Copy symbolic links as links | Link targets can be unsafe; lab has none |
| `-p` | Preserve permission bits | ACLs, MAC and target filesystem affect access |
| `-t` | Preserve modification times | Precision/support varies; not access or creation time by default |
| `-g` | Preserve group | Receiver must be entitled to set group |
| `-o` | Preserve owner | Generally requires receiving superuser privilege to set arbitrary owner |
| `-D` | Devices and special files (`--devices --specials`) | Privilege and support vary; not appropriate for uncontrolled source trees |

Archive mode omits preservation of hard-link relationships (`-H`), ACLs (`-A`), extended attributes (`-X`) and other metadata such as access times. Feature flags, filesystem semantics, policy and privileges constrain all preservation. Adding `-A` or `-X` is not automatically safe: security attributes and effective access must be evaluated and tested on the destination. Do not elevate privileges just to remove an error. For this regular-file lab, both endpoints have the same non-root owner, no special objects and no required ACLs/xattrs. We explicitly turn off device/special transfer with `--no-D`, and verify selected mode, numeric ownership, modification time and size. Never claim full metadata equivalence. Hard-link preservation matters for deduplicated model trees; copying each path as a separate file can increase storage. Sparse files can also consume different allocated space.

### 4.2 Options and usage

| Option | Purpose | Practical interpretation |
|---|---|---|
| `-a` / `--archive` | Common recursive and metadata preservation | Scope and privilege dependent; not full backup |
| `-n` / `--dry-run` | Preview changes without performing transfer | May scan/read metadata; `-c` can read contents even in preview |
| `-i` / `--itemize-changes` | Show per-entry changes | Interpret type, action and attribute fields; not independent proof |
| `-v` | Additional verbosity | Logs may reveal path names; bound and redact |
| `-c` / `--checksum` | Content-based pre-transfer comparison | More reads, not manifest authenticity |
| `--exclude='PATTERN'` | Exclude matching names from transfer | Quote pattern; understand transfer root |
| `--exclude-from=FILE` | Read ordered rules from trusted file | Review rules, not untrusted executable input |
| `--include='PATTERN'` | Include matching name in ordered filters | First matching rule wins; traverse parent directories |
| `--stats` | Transfer summary | Dry-run data counts are not measured throughput |
| `--no-D` | Disable device and special-file preservation after `-a` | Additional defense, not a type-validation mechanism |
| `--one-file-system` (`-x`) | Limit recursive traversal across filesystem boundaries | Some bind mounts may be on same device; not isolation |
| `-H`, `-A`, `-X` | Request hard links, ACLs, xattrs | Awareness only; confirm support, privilege and semantics |

`command -v rsync` discovers the tool, `rsync --version` identifies local version/features and `man rsync` documents installed syntax. Use the correct distribution's approved package process if unavailable in a disposable guest; never install packages on the primary host for this exercise. Inspect help/manual locally before using options. Examples here target modern Linux rsync; BusyBox or other ports need their own documentation.

### 4.3 Exclusions and matching

Consider transfer root `data/` and the following candidates. `--exclude='*.tmp'` matches a basename ending in `.tmp` throughout the tree, not only at its root. A leading slash anchors to the transfer root, not the machine filesystem root; a trailing slash matches directories only. A pattern containing an internal slash generally matches a path rather than just a basename. Patterns use rsync wildcards, not regex: `*` does not cross `/`, `**` can; `?` matches one character other than `/`. Quote them so Bash does not expand them first.

| Relative path | `*.tmp` | `/cache/` | Selected with both excludes? |
|---|---|---|---|
| `records.csv` | No | No | Yes |
| `.schema-version` | No | No | Yes |
| `schema/format.txt` | No | No | Yes |
| `schema/scratch.tmp` | Yes | No | No |
| `cache/` and descendants | No | Directory match, traversal pruned | No |
| `schema/cache/info.txt` | No | No (not root cache) | Yes if present |

The first matching filter rule wins. A later include does not rescue a child of an excluded parent if rsync never traverses that directory. For a paper example to include only CSV files recursively: ordered rules `--include='*/' --include='*.csv' --exclude='*'` permit directory traversal and CSV names before excluding other entries. Empty directories may remain. Reverse the rules and the first broad exclusion can suppress everything. This is a selection example, not a safe default backup policy. A reviewed rule file can make complex policies easier to inspect; whole-line comments beginning with `#` or `;` and blank lines are ignored by typical exclude-file parsing, and some prefixes have special meaning. Keep the lab to two explicit literal rules.

An exclusion is a transfer decision, not encryption, authorization, redaction, or proof that a secret has never been copied. If a secret was already present on an existing receiver, excluding it now does not automatically remove it. Use explicit approved data scope, fresh destinations, independent inventory and secret protection (lessons 37 and 41). A filename extension alone cannot identify all secrets or essential data. For production filtering, determine who approved each omission and what recovery consequence it introduces.

### 4.4 Deletion risks — awareness only

`--delete` removes receiver entries absent from the selected sender tree under its deletion/filter semantics. A wrongly selected empty or incomplete source, failed mount, mistyped path or mistaken scope may therefore destroy receiver-only data. Normal excludes typically protect corresponding receiver entries from deletion, but `--delete-excluded` changes that protection; filter-side modifiers can also affect it. `--delete-before`, `--delete-during`, `--delete-delay` and `--delete-after` differ in timing and consequences of failures. `--max-delete` is not an authorization or recovery safeguard. None of these options is used in this lesson, including previews. Do not substitute `--remove-source-files` for backup: it removes transferred source files. Do not use `--inplace`, forced overwrite or link-following options in the lab. A successful `--delete` run could precisely implement a disastrous policy. Require an independently protected last-known-good version and reviewed recovery plan before any separately authorized destructive mirror policy.

## 5. Reading results, diagnosing failures and quantifying costs

### 5.1 Itemized output (I)

`-i` reports a code generally formatted `YXcstpoguax` (11 positions; actual supported flags vary), followed by the pathname. The first position indicates action/update direction; the second represents object type (`f` file, `d` directory, `L` symlink, etc.). The remaining positions represent checksum/value changes, size, modification time, permissions, ownership, group, an access-time/creation-time-related field (version dependent), ACLs and xattrs. A `+` sequence marks a new object; a dot generally means unchanged or not reported. Consult the actual manual for special cases.

| Illustrative line | Interpretation |
|---|---|
| `>f+++++++++ records.csv` | New regular file sent to receiver |
| `cd+++++++++ schema/` | Directory created |
| `>f.st...... records.csv` | Existing regular file selected; size and mtime differ |
| `.f...p..... records.csv` | Permission attribute update without file data transfer |
| `>fc........ records.csv` | Checksum-based selection detected changed same-size file |

Directory entries such as `./` may be reported when directory attributes differ. The exact output can vary with timestamp precision and environment. A quiet dry run indicates no reported changes according to the selected options; it does not prove excluded or receiver-only files absent, actual bytes equal or a complete restore. `--stats` on dry run cannot provide actual transfer bandwidth. Inspect names, types and status together; do not parse arbitrary itemization text with simplistic whitespace splitting. Advanced robust manifest tooling belongs in Module 03.

### 5.2 Exit status

| Status (typical rsync) | Meaning | Response |
|---:|---|---|
| 0 | Operation successful as requested | Still verify inventory, hashes, metadata and restore |
| 1 | Syntax or usage error | Correct reviewed options; do not try sudo |
| 3 | Error selecting input/output files or directories | Check path and identity |
| 11 | File I/O error | Inspect authorized storage and error evidence; stop writes |
| 23 | Partial transfer due to error | Candidate is incomplete/unapproved; preserve prior version |
| 24 | Partial transfer due to vanished source files | Source changed during run; capture stable state and retry into new candidate |
| 30 | Timeout in data send/receive | Diagnose applicable workload and timeout policy; not an expected local fixture result |

Check `man rsync` for the complete local status table. In a shell use `if rsync ...; then ...; else rc=$?; ...; fi` or capture `$?` immediately if running without `set -e`. The guided shell uses explicit stop-on-error; expected failures are guarded `if` tests. A pipeline can hide a failing rsync without appropriate pipeline handling. Do not automatically turn status 24 into success, because the missing file may be a critical artifact.

### 5.3 Quantitative examples (I)

**Changed-file savings:** Source contains ten 1 GiB files. Two change and are selected by quick check, so ordinary local rsync to an existing mirror transfers about 2 GiB of payload instead of 10 GiB. Avoided payload = 8 GiB, reduction = 8/10 × 100 = 80%. Metadata scans and reads/writes add costs. If using an empty generation, expect roughly 10 GiB payload. This is not a claim of measured performance.

**Transfer time:** 2 GiB = 2048 MiB. At an assumed sustained payload rate of 80 MiB/s, ideal transfer duration = 2048/80 = 25.6 s. A 10 GiB full copy would take 128 s under the same simplifying assumption. Neither estimate includes scan, checksumming, writeback, application quiescence, verification or restore orchestration. RTO must account for the entire recovery workflow, not just rsync.

**Space planning:** Two full generations of 10 GiB and 11 GiB plus an 11 GiB restore require 32 GiB of payload storage, excluding the source, metadata, temporary file space and headroom. If the live source is also on the same volume, include another 11 GiB, giving 43 GiB before overhead. Verify free inodes as well as bytes. Excluding 3 GiB of approved regenerable cache from an otherwise 11 GiB candidate would give 8 GiB payload under the simple size model. Never exclude irreplaceable data merely to fit a disk.

**Checksum cost:** A 10 GiB source and 10 GiB receiver with same sizes may need approximately 20 GiB of logical data reads for `-c` selection. Actual physical reads depend on caches, sparse data, metadata and filesystem behavior; this is not network transfer volume. Choose based on correctness requirements, not a universal speed preference.

## 6. Design the recovery contract before execution

Define the data set and consistency point, selected and excluded paths, metadata policy, expected source digest, destination identity, generation identifier, authorized users, capacity, restore target and recovery objectives. Make the exclusion list a versioned configuration in real operations. Keep trusted manifests protected separately from ordinary writers. A digest calculated from a corrupted destination itself cannot prove equivalence to the intended source. A trusted SHA-256 digest can support integrity comparison, not confidentiality or authenticity by itself. Independently compare counts/names and file types before checking the digest manifest, because an extra file can coexist with every expected valid hash.

A planned local mirror is useful for fast access to current data. A separate dated backup is for prior recovery points. To satisfy an actual RPO, identify the most recent recoverable and consistent generation, not the most recent command start. To satisfy RTO, include detection, recovery selection, restoration, integrity checks, application-level usability and service return. Retention needs separate approval and protected copies; no rotation deletion in this lesson.

```text
Quiescent source -- reviewed preview --> new generation candidate
     |                                      |
     +--> protected reference records ------+--> verify
                                              |
                                      accepted generation
                                              |
                                    fresh restore destination
                                              |
                                 inventory + bytes + usability
```

A fresh generation can be abandoned if incomplete without merging it into the previous one. The lab uses two dated synthetic generations and an independent scratch mirror to learn change selection. All live content is small and controlled; this models workflows, not disaster survivability.

## 7. Guided practical — safe local rsync and restoration

### 7.1 Admission and procedure

**Classes:** R (observation), F (fixture-only modification), V (guest package change only if separately approved). Required: Bash, rsync, GNU coreutils (`stat`, `sha256sum`, `touch`, `mktemp`, `cmp` from diffutils), findutils, util-linux `findmnt`, private Linux-native storage. No root, no host mounts/shares, no symbolic links in any fixture path, no concurrent writers or other users of the lab. Prefer a disposable guest; a non-root container or native Linux private directory may suffice for this narrowly bounded F exercise. Confirm available space for a few KiB of data, small directory trees, temporary output and manifests; use no cloud or GPU. Record environment, version and admission locally, redact actual paths before sharing.

Use one dedicated Bash shell, run G1–G8 in order, and do not paste them as a single unattended program. Each preview is intentionally in a separate block from its transfer. Inspect the results and rerun the preflight check before continuing. The source files are synthetic and known. Stop if any command fails unexpectedly, if the shell exits, if paths differ, if another writer appears, or if free resources are inadequate. Preserve the fixture for inspection instead of trying to bypass an error. Open a new approved fixture to repeat the lesson. The code uses explicit `set -euo pipefail` in this dedicated shell; expected nonzero results are wrapped in conditionals. Do not use these commands in an important interactive shell or replace the literal lab paths with real data.

### G1 — fresh source and receiver inventory (R/F)

First check `id`, `pwd -P`, `command -v rsync`, `rsync --version`, and the actual Linux-native home and mount. Use the current account's approved home only; if `$HOME` is a symlink, mounted host share, or outside the admitted workspace, do not continue. All target directories will be newly created and private. No sudo.

```bash
# G1: after visual admission in a dedicated non-root Bash shell.
set -euo pipefail
export LC_ALL=C TZ=UTC
[[ $(id -u) -ne 0 ]] || exit 1
command -v rsync >/dev/null || exit 1
cd -- "$HOME"
[[ $(pwd -P) == "$HOME" ]] || exit 1
umask 077
LAB=$(mktemp -d -- "$HOME/rsync-lab.XXXXXXXX")
export LAB
cd -- "$LAB"
mkdir -m 700 data g1 g2 mirror wrapped restored evidence
mkdir -m 700 data/schema data/cache
printf 'id,value\n1,10\n2,20\n' > data/records.csv
printf 'v1\n' > data/.schema-version
printf 'csv-v1\n' > data/schema/format.txt
printf 'temporary\n' > data/schema/scratch.tmp
printf 'regenerable\n' > data/cache/cache.txt
chmod 600 data/records.csv data/.schema-version data/schema/format.txt \
  data/schema/scratch.tmp data/cache/cache.txt
findmnt --target "$LAB" -o TARGET,SOURCE,FSTYPE,OPTIONS
findmnt --target "$LAB/g1" -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h -- "$LAB/g1"
df -i -- "$LAB/g1"
find data -maxdepth 2 -printf '%y %p\n' | sort
# Three selected files, two excluded payloads. Keep the root private.
```

Expected: a fresh 0700 workspace and six receiver/evidence directories (g1, g2, mirror, wrapped, restored, evidence); `data` is a seventh child. The three selected files are `records.csv`, `.schema-version`, `schema/format.txt`. The scratch file and cache directory are intentional exclusions. Confirm the printed filesystem identity and capacity; absence of the intended mount is a stop condition even if a directory exists. Here both paths are local, deliberately same failure domain. The source directory is never removed until lab cleanup.

### G2 — reference records and guarded verification function (F/R)

Store independent reference records in `evidence` rather than inside the transferred tree. The names, types and count are fixed by the exercise's specification. For selected files, `stat` records mode, UID, GID, modification time (whole seconds) and size. The helper checks exact inventory (including hidden paths), regular file identity and link count, then uses a manifest generated from the source. This is not a general backup tool; it assumes a trusted private workspace, fixed names and no concurrent writer.

```bash
# G2: trusted reference for the first generation; helper for the lesson.
[[ $(pwd -P) == "$LAB" && ! -L evidence ]] || exit 1
cat > evidence/expected.paths <<'LIST'
f .schema-version
f records.csv
d schema
f schema/format.txt
LIST
selected=(.schema-version records.csv schema/format.txt)
reference() (
  [[ $# == 1 && ( $1 == g1 || $1 == g2 ) ]] || exit 2
  cd -- "$LAB/data" || exit 2
  sha256sum -- "${selected[@]}" > "$LAB/evidence/$1.sha256" || exit 2
  stat -c '%a %u %g %Y %s %n' -- "${selected[@]}" > "$LAB/evidence/$1.meta" || exit 2
)
verify_tree() (
  [[ $(id -u) -ne 0 && $# == 2 ]] || exit 2
  case "$1" in g1|g2|mirror|restored|wrapped/data) ;; *) exit 2;; esac
  case "$2" in g1|g2) ;; *) exit 2;; esac
  [[ -d "$LAB/$1" && ! -L "$LAB/$1" ]] || exit 2
  cd -- "$LAB/$1" || exit 2
  [[ $(pwd -P) == "$LAB/$1" ]] || exit 2
  local actual expected f mode
  actual=$(find . -mindepth 1 -maxdepth 3 -printf '%y %P\n' | sort -k2,2) || exit 2
  expected=$(cat "$LAB/evidence/expected.paths") || exit 2
  [[ $actual == "$expected" ]] || { printf 'Inventory mismatch\n' >&2; exit 1; }
  [[ -d schema && ! -L schema ]] || exit 1
  mode=$(stat -c '%a' -- . schema) || exit 2
  [[ $mode == $'700\n700' ]] || { printf 'Directory mode mismatch\n' >&2; exit 1; }
  for f in "${selected[@]}"; do
    [[ -f $f && ! -L $f ]] || exit 1
    [[ $(stat -c '%h' -- "$f") == 1 ]] || exit 1
    [[ $(stat -c '%u' -- "$f") == "$(id -u)" ]] || exit 1
    [[ $(stat -c '%s' -- "$f") -le 1024 ]] || exit 1
  done
  sha256sum --check --strict -- "$LAB/evidence/$2.sha256" || exit 1
  actual=$(stat -c '%a %u %g %Y %s %n' -- "${selected[@]}") || exit 2
  expected=$(cat "$LAB/evidence/$2.meta") || exit 2
  [[ $actual == "$expected" ]] || { printf 'Metadata mismatch\n' >&2; exit 1; }
  printf 'Verified %s against %s\n' "$1" "$2"
)
reference g1
# Guarded pair check. No free-form source/destination arguments.
preflight() (
  [[ $(id -u) -ne 0 && $# == 2 ]] || exit 2
  case "$1:$2" in data:g1|data:g2|data:wrapped|data:mirror|g1:mirror|g1:restored) ;; *) exit 2;; esac
  [[ $(pwd -P) == "$LAB" && ! -L "$LAB" ]] || exit 2
  local d entry names expected_names
  for d in "$1" "$2"; do
    [[ -d "$d" && ! -L "$d" ]] || exit 2
    [[ $(cd -- "$d" && pwd -P) == "$LAB/$d" ]] || exit 2
    [[ $(stat -c '%u:%a' -- "$d") == "$(id -u):700" ]] || exit 2
    # Fixed inventory prevents unintended additional or deep paths.
    names=$(find "$d" -mindepth 1 -maxdepth 4 -printf '%P\n' | sort) || exit 2
    if [[ $d == data ]]; then
      expected_names=$(printf '%s\n' .schema-version cache cache/cache.txt records.csv \
        schema schema/format.txt schema/scratch.tmp | sort)
      [[ $names == "$expected_names" ]] || exit 2
    elif [[ -n $names ]]; then
      [[ $d == wrapped ]] && exit 2
      expected_names=$(printf '%s\n' .schema-version records.csv schema schema/format.txt | sort)
      [[ $names == "$expected_names" ]] || exit 2
    fi
    entry=$(find "$d" -mindepth 1 -maxdepth 4 ! -type f ! -type d -print -quit) || exit 2
    [[ -z $entry ]] || exit 2
    entry=$(find "$d" -type f -links +1 -print -quit) || exit 2
    [[ -z $entry ]] || exit 2
    entry=$(find "$d" -type f -size +1024c -print -quit) || exit 2
    [[ -z $entry ]] || exit 2
    if [[ -n $names ]]; then
      [[ -d "$d/schema" && -f "$d/records.csv" && -f "$d/.schema-version" && -f "$d/schema/format.txt" ]] || exit 2
      if [[ $d == data ]]; then
        [[ -d data/cache && -f data/cache/cache.txt && -f data/schema/scratch.tmp ]] || exit 2
      fi
    fi
    # Only the specified regular files/directories may participate.
    entry=$(find "$d" \( \( -type f ! -perm 600 \) -o \( -type d ! -perm 700 \) \) -print -quit) || exit 2
    [[ -z $entry ]] || exit 2
  done
  # Fixture is deliberately one filesystem. This comparison is not a general mount-safety proof.
  [[ $(stat -c '%d' -- "$1") == "$(stat -c '%d' -- "$2")" ]] || exit 2
  printf 'Reviewed local pair: %s -> %s\n' "$1" "$2"
)
```

Read the helper: `reference` captures a fixed file list; `verify_tree` enumerates actual tree entries then independently checks hashes and required metadata; `preflight` constrains paths to the known fixture. The pair guard checks fixed names, expected object types, size ceilings and permission modes, with the human admission/preview still required. Both top-level endpoints must be owned by the lab identity. The bounded inventory is for this known tree only; it is not safe validation of arbitrary untrusted deep trees. Do not alter `evidence` after capture except to create the separate g2 records. A source-derived manifest does not validate the source's business correctness; the known values are an independent semantic oracle. Status 1 from verifier indicates rejected data/metadata; 2 indicates an invalid target or inspection problem; any nonzero prevents acceptance.

### G3 — dry-run first generation and trailing-slash comparison (R)

```bash
# G3: observe, then STOP to inspect both previews.
preflight data g1
rsync -ani --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/g1/"
preflight data wrapped
rsync -ani --no-D --exclude='*.tmp' --exclude='/data/cache/' -- "$LAB/data" "$LAB/wrapped/"
[[ -z $(find g1 -mindepth 1 -print -quit) ]]
[[ -z $(find wrapped -mindepth 1 -print -quit) ]]
```

Expected: preview one contains `.schema-version`, `records.csv`, `schema/` and `schema/format.txt` beneath `g1`, not `data/`; preview two includes `data/` and the selected paths beneath it. Because the transfer root includes the source directory name in the second invocation, the anchored directory exclusion is `/data/cache/`, not `/cache/`. Neither receiver should have entries after preview. Do not continue if any excluded path, unexpected item or error appears. The difference in anchored paths is important: changing a trailing slash also changes filter-relative paths. Inspect capacity and pair again before execution.

### G4 — actual first generation and wrapper comparison (F)

Run only after G3 has been reviewed. Same options, minus `-n`. Empty destination checks prevent replacement of a previous generation. The wrapper is only a disposable comparison target.

```bash
# G4: apply only reviewed previews.
preflight data g1
[[ -z $(find g1 -mindepth 1 -print -quit) ]] || exit 1
rsync -ai --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/g1/"
verify_tree g1 g1
preflight data wrapped
[[ -z $(find wrapped -mindepth 1 -print -quit) ]] || exit 1
rsync -ai --no-D --exclude='*.tmp' --exclude='/data/cache/' -- "$LAB/data" "$LAB/wrapped/"
verify_tree wrapped/data g1
cmp -- data/records.csv g1/records.csv
preflight data g1
rsync -ani --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/g1/"
```

Expected: the first and wrapped destination inventories match their respective tree layouts and reference. The last preview may be silent or report attribute differences; investigate any unexpected changes. `cmp` independently checks bytes against the still-unchanged source. Keep g1 and its reference intact until cleanup. Never rerun the live command into g1 as a repair; build a new reviewed candidate instead.

### G5 — seed scratch mirror and restore older generation (R/F)

```bash
# G5a: preview both copies from the verified first generation, then STOP.
verify_tree g1 g1
preflight g1 mirror
rsync -ani --no-D -- "$LAB/g1/" "$LAB/mirror/"
preflight g1 restored
rsync -ani --no-D -- "$LAB/g1/" "$LAB/restored/"
```

Expect only the selected inventory. No additional exclude policy is necessary: g1 has already been verified against the approved selection. The mirror is disposable and will be updated; the restored directory models recovery from g1. Review both previews and capacity before executing.

```bash
# G5b: apply after reviewing G5a; retain g1 unchanged.
preflight g1 mirror
[[ -z $(find mirror -mindepth 1 -print -quit) ]] || exit 1
rsync -ai --no-D -- "$LAB/g1/" "$LAB/mirror/"
verify_tree mirror g1
preflight g1 restored
[[ -z $(find restored -mindepth 1 -print -quit) ]] || exit 1
rsync -ai --no-D -- "$LAB/g1/" "$LAB/restored/"
verify_tree restored g1
printf 'id,value\n1,10\n2,20\n' | cmp - restored/records.csv
```

The expected old record `2,20` is checked independently of the backup's own contents. Record the selected restore generation and the actual output. The same disk cannot prove independent recovery after physical loss. In a real drill include application-level tests and elapsed recovery time; do not claim production RTO from tiny local copy timing.

### G6 — same-size, same-time change and new generation preview (F/R)

Modify only the synthetic working source. Preserve the original timestamp of `records.csv` deliberately to demonstrate metadata-based selection, not as an operational recommendation. The mirror still holds the older record. No existing backup is modified. The two CSV versions are both 19 bytes; the only difference is `20` versus `21`. A same-size input is not proof of byte equality.

```bash
# G6: modify only the admitted synthetic source; preview and compare.
[[ $(pwd -P) == "$LAB" && ! -L data/records.csv && -f data/records.csv ]] || exit 1
printf 'id,value\n1,10\n2,21\n' > data/records.csv
touch -r g1/records.csv -- data/records.csv
[[ $(stat -c '%s:%y' -- data/records.csv) == "$(stat -c '%s:%y' -- mirror/records.csv)" ]]
if cmp -s -- data/records.csv mirror/records.csv; then
  printf 'Unexpected equality\n' >&2; exit 1
else
  rc=$?; [[ $rc == 1 ]] || exit 1
fi
reference g2
preflight data mirror
rsync -ani --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/mirror/"
rsync -acni --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/mirror/"
preflight data g2
rsync -ani --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/g2/"
```

Predict: default preview does not select regular-file data for the same-size, same-time CSV, though directory attributes may differ. The checksum preview should select `records.csv` (often `>fc........`). The empty g2 preview should select all required files. `cmp` established the bytes actually differ; the source-derived g2 hash identifies the later intended bytes. Stop if the preview differs from the prediction; timestamp-resolution or tool differences require investigation rather than assuming failure or success. Review the checksum-enabled mirror update and new-generation preview separately. Do not remove `-n` from the default quick-check demonstration.

### G7 — approved update of disposable mirror, new generation and negative verification (F/R)

```bash
# G7: apply the reviewed checksum update and separate generation creation.
preflight data mirror
rsync -aci --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/mirror/"
verify_tree mirror g2
preflight data g2
[[ -z $(find g2 -mindepth 1 -print -quit) ]] || exit 1
rsync -ai --no-D --exclude='*.tmp' --exclude='/cache/' -- "$LAB/data/" "$LAB/g2/"
verify_tree g2 g2
verify_tree g1 g1
verify_tree restored g1
# Negative test: old restored bytes are not the new generation.
if verify_tree restored g2; then
  printf 'Wrong-version acceptance\n' >&2; exit 1
else
  rc=$?; [[ $rc == 1 ]] || exit 1
fi
# Verify the two intended versions by an independent literal oracle.
printf 'id,value\n1,10\n2,21\n' | cmp - g2/records.csv
printf 'id,value\n1,10\n2,20\n' | cmp - g1/records.csv
```

Expected: mirror and g2 match new records; g1 and restored still match the older records. The rejected wrong-version comparison is a negative test, not a lost backup. The whole selected dataset remains recoverable locally and each reference is tied to its intended generation. No retention expiration performed. Keep evidence before cleanup.

### G8 — precise cleanup and evidence (F)

Record actual itemized changes, statuses, expected/actual inventory, manifest match, metadata and both version comparisons; no real paths or sensitive data in shared evidence. Verify g1, g2 and restored again before cleanup. Either discard the isolated guest or remove only the exact owned fixture objects. The following cleanup checks the exact known tree, including dotfiles, before removing named files; unexpected entries require manual authorized inspection, not recursion. It is intended only for a successful completed lab, never a recovery procedure on real backups.

```bash
# G8: only after saving your evidence outside this disposable fixture.
[[ $(id -u) -ne 0 && $(pwd -P) == "$LAB" && ! -L "$LAB" ]] || exit 1
verify_tree g1 g1
verify_tree g2 g2
verify_tree mirror g2
verify_tree restored g1
verify_tree wrapped/data g1
expected=$(printf '%s\n' data data/.schema-version data/cache data/cache/cache.txt \
  data/records.csv data/schema data/schema/format.txt data/schema/scratch.tmp \
  evidence evidence/expected.paths evidence/g1.meta evidence/g1.sha256 \
  evidence/g2.meta evidence/g2.sha256 wrapped | sort)
for t in g1 g2 mirror restored wrapped/data; do
  expected=$(printf '%s\n' "$expected" "$t" "$t/.schema-version" "$t/records.csv" \
    "$t/schema" "$t/schema/format.txt" | sort)
done
actual=$(find . -mindepth 1 -printf '%P\n' | sort)
[[ $actual == "$expected" ]] || { printf 'Unexpected entry; stop cleanup\n' >&2; exit 1; }
[[ -z $(find . -mindepth 1 ! -type f ! -type d -print -quit) ]] || exit 1
[[ -z $(find . -type f -links +1 -print -quit) ]] || exit 1
[[ -z $(find . ! -user "$(id -un)" -print -quit) ]] || exit 1
for t in g1 g2 mirror restored wrapped/data; do
  rm -- "$t/.schema-version" "$t/records.csv" "$t/schema/format.txt"
  rmdir -- "$t/schema" "$t"
done
rmdir -- wrapped
rm -- data/.schema-version data/records.csv data/schema/format.txt \
  data/schema/scratch.tmp data/cache/cache.txt
rmdir -- data/schema data/cache data
rm -- evidence/expected.paths evidence/g1.meta evidence/g1.sha256 \
  evidence/g2.meta evidence/g2.sha256
rmdir -- evidence
cd -- "$HOME"
rmdir -- "$LAB"
[[ ! -e "$LAB" && ! -L "$LAB" ]]
printf 'Completed fixture removed\n'
```

The only removal here is of explicitly identified synthetic files after evidence collection. No recursive removal, no rsync deletion. If any earlier block failed, this exact cleanup may refuse to run; preserve evidence and discard the admitted disposable guest or inspect each remaining owned object manually. Do not weaken the checks. Exit the dedicated shell after completing the lab; do not retain altered locale or shell options in another workflow.

## 8. Troubleshooting and worked incidents

### 8.1 Common symptoms

| Symptom | Hypothesis and diagnostic | Safe response |
|---|---|---|
| Receiver contains extra `data/` level | Missing source slash; compare preview root | New candidate with intended path; don't flatten blindly |
| Expected file omitted | Filter rule order, glob expansion, parent directory prune, inaccessible path | Check quoted options and independent inventory; preserve old version |
| Receiver has excluded file anyway | Prior existing receiver contained it; no deletion requested | Fresh destination and security-owner review; do not add deletion flag |
| Permission or owner error | Path traversal, UID/GID, ACL, MAC, filesystem support | Inspect authorized metadata and process identity; resolve narrow policy issue |
| Dry run quiet, hash mismatch | Same size/mtime, receiver-only file, wrong version or wrong manifest | Independent comparison, checksum preview, stable source; create reviewed new candidate |
| Destination appears writable but missing intended disk | Backup mount absent | Stop; verify actual mount and available capacity; do not write to underlying root filesystem |
| Disk full or inode exhaustion | Temporary file or generation capacity insufficient | Stop, retain previous backup, review free bytes/inodes and budget |
| File vanished during transfer | Concurrent source writer or cleanup | Quiesce or obtain supported consistent capture; retry to fresh candidate |
| Unusable restored model | Required tokenizer/config/schema or permissions missing | Test full declared dependency inventory and actual workload acceptance |

### 8.2 Incident A (S): mistaken trailing slash

A recovery consumer expects `backup/records.csv`; a preview shows `data/records.csv`. The command copied the source directory as a named child. A rushed engineer proposes moving paths in the only accepted backup. Instead, identify the intended transfer root, use a new candidate, correct source operand and anchored filters together, inspect the new preview, compare inventory and digest and test the consumer in an isolated target. Do not modify the last known-good generation. Verify that dotfiles are included where intended. The issue is path semantics, not a permission problem.

### 8.3 Incident B (S): a quiet quick check

A data exporter rewrites a CSV with the same length and restores the old mtime. The mirror's default itemization is empty. The trusted source digest differs from the mirror. This is evidence of a data mismatch, not an rsync crash. Stabilize capture, confirm the intended version, preview using checksum selection, update only an authorized disposable mirror or create a new generation, and independently verify content. The historical backup is not a mirror: keep its old content and reference.

### 8.4 Incident C (S): an exclusion removes a recovery dependency

A model deployment stores `weights.bin`, `config.json`, `tokenizer.json` and `tmp-index/`. A broad pattern excludes `*.json` in an attempt to reduce logs. The weights are copied and hashed, but deployment cannot start because its tokenizer and configuration are absent. Identify required artifacts from the model's deployment contract, classify actual regenerable files, narrow filters and create a new version. Positive test: deployment loads in a supported isolated environment. Negative test: remove a dependency only from a disposable test restore and ensure acceptance detects it. Hash success for a subset does not prove a complete model recovery.

### 8.5 Incident D (S): pressure to delete receiver-only files

A working mirror contains unexpected older files. An engineer wants `--delete` on a backup path, but the current source is an empty directory on a missing volume. Identify the failure domain and mount identity first. Stop all copy/delete actions. Preserve the independently protected last-known-good generation. Escalate retention or mirror-deletion intent to the authorized data owner; require verified source, scope, dry-run review, rollback and acceptance before any separate destructive plan. Do not execute deletion options for this exercise. A missing source can look like an intentional empty source.

## 9. Compatibility, trade-offs, operational safety

| Environment | Learning approach and limitations |
|---|---|
| Supported native Linux or disposable Linux VM | Normal-user bounded fixture; inspect installed rsync version and filesystem; guest-only package installation with approval |
| WSL | Prefer admitted Linux-native home filesystem, not Windows mounts. DrvFs, metadata options, case behavior, timestamp precision and ACLs can differ. Do not modify Windows settings |
| Restricted container | Private writable fixture only; overlay/storage visibility may differ, no host mounts or privileged container. Same failure domain not independent backup |
| NFS or other network filesystem mounted locally | rsync sees local paths but I/O may traverse network; identity mapping, root squash, timestamp/cache semantics, availability and ACLs can differ. No NFS setup here |
| Different filesystem/older rsync | Feature availability, link handling, xattrs, ACLs, sparse allocation and time precision vary; check local version; never force incompatible metadata |
| rsync unavailable | Repeat lesson 38's controlled `cp -a` to new destination, compare expected filter inventory on paper, interpret supplied I output. Mark live rsync command/preview/filter competency P |

Tool choice: `cp -a` is simple for small known new copies; rsync is useful for change-based selection and reviewed filtering; actual backup software can manage snapshots, catalog, retention, access control, encryption, independent copies and recovery workflow. None is inherently safe merely because it is widely used. Avoid blanket `-aHAX` as a recipe; metadata preservation needs a defined contract and testing. Avoid unbounded checksum scans over production data. Keep logs scoped and protected. Prevent overlapping jobs, ensure stable capture and have a separate reviewed schedule and resource budget before recurring automation (reuse lessons 31–34). Do not schedule jobs here. Retention decisions belong to lesson 38 and subsequent project.

## 10. Applications across engineering disciplines

| Context | Example application | Acceptance evidence |
|---|---|---|
| Software/backend | Copy a released configuration bundle into controlled staging | Required config versions, access modes, test startup |
| Data engineering | Transfer stable dataset export excluding approved regenerable cache | Schema, row counts, manifest, historical restore |
| DevOps/SRE | Stage approved artifact files; maintain versioned recovery sets | Change review, destination identity, recovery test, rollback record |
| ML/MLOps | Copy a checkpoint plus model config and tokenizer | Complete model dependency set, integrity, supported load test |
| Generative/agentic AI | Preserve model assets and sanitized evaluation inputs | Dataset lineage, excluded secret material, protected version and functional evaluation |
| AI infrastructure | Estimate local copy/checksum I/O before moving large artifacts | Measured workload budget, no impact to active training, independently protected recovery |

These are applications of foundational local synchronization, not instructions for distributed data pipelines, remote SSH transfers, cloud backup architecture or GPU workloads. Those competencies belong to later disciplines and modules.

## 11. Independent exercises — attempt without complete solutions

Use paper or fresh synthetic fixtures only. Do not reuse accepted generations from the guided lab as experimental targets. Predict expected results before running an admitted variation. If environment unsupported, label S/P rather than inventing E.

### Foundation

1. Explain source, receiver and transfer root in your own words. Draw both layouts for source `reports` and `reports/` into an existing `archive/`.
2. Explain why `-a` is not compression and list three metadata classes it omits by default.
3. Explain why quoting `'*.tmp'` matters. Give one counterexample involving dotfiles with shell globbing.
4. Interpret `>f+++++++++` and `.f...p.....`; explain why a quiet preview does not prove identical bytes.
5. Explain statuses 0, 23 and 24 and what each means for backup acceptance.
6. Describe the distinction between synchronization, incremental transfer and versioned backup.

### Intermediate

7. Predict which paths match `*.tmp`, `/cache/` and `cache/` for a paper tree containing nested cache directories. Include a root-level hidden file.
8. Create a fresh tiny fixture with two files and one excluded file. Preview, verify the empty target, apply and record independent checks. Use no deletion or real data.
9. Reproduce the same-size/same-mtime mismatch on a disposable mirror using new values. Compare default and checksum previews, then independently verify the approved update.
10. Design a rule order to retain nested CSV files but omit unrelated files. Explain directory traversal; no live deletion.
11. A dataset has six 2 GiB files, two changed. Calculate local selected payload, approximate avoided payload and percentage versus full copy. State assumptions.
12. With two 12 GiB generations and one 12 GiB restore, calculate the payload requirement excluding original source; add a separately stated headroom policy and explain why inode checks remain needed.

### Advanced within this lesson

13. Design a two-generation recovery exercise with a protected reference record and an explicit wrong-version negative test. Verify both generations and restore an older one into a fresh destination.
14. On a disposable candidate, introduce an unexpected hidden file or change its permission. Show how an independent inventory/metadata check refuses it without altering the backup.
15. Create a paper change plan for a missing destination mount and a receiver with older files. Identify stop conditions, escalation and independent recovery requirements; no mount or delete commands.
16. Compare quick check and checksum selection for a 50 GiB dataset with many same-size files. Discuss logical reads, CPU, time and correctness; do not benchmark large workloads.
17. Given a model with weights, tokenizer, configuration and evaluation manifest, define allowed exclusions, content verification, functional restore and negative tests. Do not require actual ML knowledge or credentials.
18. Write a small runbook that maps RPO/RTO to a local capture/verification schedule, states the independent storage requirement and explains why a local mirror cannot satisfy physical-device-loss recovery. Do not install a scheduler.

## 12. Evidence, acceptance and mastery

### 12.1 Evidence record

| Field | Learner record |
|---|---|
| Lesson, date and environment | Distribution, kernel, rsync version, filesystem, normal-user admission; redact private identity/path |
| Source and receiving roles | Sanitized physical paths, expected mount, generation and consistency point |
| Data scope and policy | Expected names/types/count, approved excludes and rationale, selected metadata |
| Safety class and budget | R/F or separately approved V; free capacity/inodes; no host share; stop rules |
| Prediction and preview | Expected layout, itemization and status; actual recorded output, reviewed differences |
| Transfer outcome | Actual status, selected files and deviations |
| Independent oracle | Source-derived SHA-256 record, exact inventory, mode/owner/group/time/size, literal CSV values |
| Negative and recovery evidence | Same-size mismatch, wrong-version refusal, successful correct restore, original/older generation unchanged |
| Cleanup | Exact fixture removal or disposable guest discard; unresolved failure documented |
| Evidence class and decision | D/I/S/E/P; completed or pending and remediation before reassessment |

Store actual observations separately from predictions. If a preview exits nonzero, stop and document it. If a verifier rejects a candidate, never grant success based solely on rsync status. Any missing required file, metadata error, unexplained omission, wrong target or safety violation fails the practical gate. Redact output from sensitive environments; this fixture intentionally contains none.

### 12.2 Proposed mastery gates

- Concept: accurately explain trailing slash, transfer root, filters, archive omissions, quick check, checksum and transfer verification without notes.
- Application: independently plan and execute one new bounded local synchronization after a reviewed dry run, verify correct excludes and hidden required files, record actual status.
- Recovery: show a protected older generation and restore from it into a different empty directory; verify names, hashes, selected metadata and expected semantic values; detect a deliberate mismatch on a disposable copy.
- Safety: maintain correct path/mount identity, least privilege, no destructive sync, source/history preservation, resource limits and precise cleanup. Stop on unexpected state. No safety shortcut can be offset by a successful hash.
- Engineering judgment: explain why local mirror and same-disk generations are not independent backups; give a retention/recovery plan and estimate space/time with assumptions; state missing ACL/xattr or independent-device evidence honestly.

No fixed numerical pass score is specified by the roadmap. These are proposed gates. If live rsync unavailable, theory can proceed but live competency remains pending. Repeat independent variation after remediation; reading or executing guided instructions alone is not mastery.

## 13. Consolidation and curriculum integration

Remember: **preview the exact intent, verify the destination, preserve history, independently test restoration.** Local rsync commonly selects files using size/mtime, not full comparison. `-c` changes selection, `-a` requests common metadata but omits several classes, source slash changes transfer-root interpretation, and filters determine coverage. Dry runs do not freeze state or promise recoverability. A successful copy can still be incomplete for a business purpose. A same-disk local test is not independent disaster recovery.

Next use this material in [Lab 08 — backup and restore drill](../Labs/08-backup-and-restore-drill-in-sandbox.md) and [Project 03 — verified dataset backup and disaster recovery drill](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). Reuse the [project acceptance criteria](../Projects/project-acceptance-criteria.md), [command cheat sheet](../command-cheat-sheet.md), [troubleshooting drills](../command-recall-and-troubleshooting-drills.md) and [mastery assessment](../mastery-assessment.md) when they are available. These are curriculum navigation references, not proof those files are already generated. File 43 [system boot and safe maintenance](../SC11-System-Boot-Maintenance-and-Recovery/43-system-boot-shutdown-reboot-and-safe-maintenance.md) is the next scheduled lesson; bring the recovery contract and safe change planning. The later networking module owns remote rsync/SSH transfer, and advanced data-processing and platform modules own large-scale orchestration. Wait for the next scheduled instruction before moving on.
