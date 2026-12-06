# Lab 04 — Archive, checksum and restore verification

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/04-archive-checksum-and-restore-verification.md`  
**Scheduled file:** 54/70  
**Type:** R — read-only inspection; F — bounded private fixtures; S — simulated engineering incidents.  
**Suggested effort:** 3–4 hours including independent work and evidence review.

## 1. Mission, prerequisites and learning outcomes

An ML engineer is preparing a dataset and metadata bundle for another engineering team. The receiving team needs the exact dataset, its schema information and its version marker, not just a file that can be opened by an archive manager. A transfer may truncate an archive, an incorrect version may have a valid checksum, a restoration may omit hidden files, or a file may contain correct bytes but incorrect permissions. Your task is to produce two portable archives from a known fixture, measure lossless compression, demonstrate verified restoration, detect controlled corruption and document the acceptance decision. No network transfer is needed.

Read [Labs/README.md](README.md) before formal learner execution. If not yet available, admission remains pending. The mentor may separately approve a self-contained isolated author test. Apply the techniques from [Lab 01](01-filesystem-map-and-inode-inspection.md), [Lab 02](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md) and [Lab 03](03-disk-capacity-and-inode-diagnosis.md): regular files versus links, ownership and mode, bounded scope, and available storage. Do not assume mastery from the presence of those files.

| Associated theoretical lesson | Application in this laboratory |
|---|---|
| [19 — tar archive creation, listing and safe extraction](../SC04-Archives-Compression-and-Integrity-Verification/19-tar-archive-creation-listing-and-safe-extraction.md) | Member names, archive structure, explicit input scope, safe restoration |
| [20 — gzip, gunzip, zcat, bzip2, xz and zstd](../SC04-Archives-Compression-and-Integrity-Verification/20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | Identical input, stream-mode compression, testing and byte-exact decompression |
| [21 — ZIP and archive integrity](../SC04-Archives-Compression-and-Integrity-Verification/21-zip-unzip-and-archive-integrity.md) | ZIP members, testing, extraction without replacement |
| [22 — SHA-256 and SHA-512](../SC04-Archives-Compression-and-Integrity-Verification/22-sha256sum-sha512sum-and-checksum-verification.md) | Trusted reference manifests, artifact-level and payload-level verification |
| [23 — cmp and diff](../SC04-Archives-Compression-and-Integrity-Verification/23-cmp-diff-and-file-integrity-comparison.md) | Byte equality, text differences and distinct failure statuses |

Recall Stage 0 storage, binary units, and Module 01 shell quoting, redirections, arrays, pipelines, command substitution, exit statuses and ordinary file operations. The Bash functions below are guided automation: read the conditions line by line, predict the result, and execute only after understanding each operand. No programming language beyond foundational Bash is required. Python, network access, GPU and cloud accounts are unnecessary.

After this lab, you should be able to:

1. Define the exact capture contract before creating an archive, including hidden files, regular-file types, file counts, sizes and selected metadata.
2. Create and inspect a trusted GNU tar archive and an Info-ZIP archive with relative member names, without changing the source dataset.
3. Compress the same small tar stream using gzip and available optional codecs; test and decompress them to new files and independently prove equality.
4. Calculate compression ratio, compressed fraction and percentage space saving, including negative savings when overhead exceeds any compression benefit.
5. Create SHA-256 and SHA-512 manifests relative to an explicit directory and distinguish source-payload verification from archive-byte verification.
6. Restore only a known local archive to a fresh private destination, and verify completeness, bytes, file types, link counts and a declared metadata policy.
7. Demonstrate why archive-format integrity, digest equality, byte equality, provenance, and correct permissions answer different engineering questions.
8. Detect a truncated compressed copy, a same-size content change, and a metadata-only change; preserve the original and recover into a separate destination.
9. Produce a concise evidence package, classify limitations and clean up only the approved synthetic fixture.

## 2. Environment admission and safety contract

| Requirement | Boundary |
|---|---|
| Environment | Authorized isolated Linux environment, ordinary-user shell; preferably disposable VM or isolated container. No production, shared writable host mounts, remote shares or concurrent fixture writers. |
| Permissions | No root or elevated capabilities; no `sudo`, no user or group configuration. |
| Scratch space | Mentor-approved local `/tmp`, no automount path or nested mounts; at least 16 MiB reported available bytes and 64 available inodes where inode counts are meaningful. |
| Required utilities | Bash; GNU tar, gzip, gunzip, zcat; Info-ZIP zip/unzip; GNU Coreutils (sha256sum, sha512sum, stat, df, mkdir, mktemp, cp, chmod, touch, truncate, sort, cat, rm, rmdir, id); GNU Diffutils cmp/diff; GNU Findutils find; util-linux findmnt; awk. |
| Optional codecs | bzip2, xz, zstd. Missing codec means P (pending comparison), not a failed mandatory gzip round trip. Do not install packages here; use a mentor-prepared environment. |
| Resource budget | Three input files totaling 8,216 bytes, tar archive expected 20,480 bytes with GNU tar default record padding for this fixture, checked against 32 KiB; fewer than 64 fixture entries; output file ceiling 64 KiB checked after bounded creation. No arbitrary input, recursion outside fixture or parallel compression; xz and zstd single-threaded. |
| Allowed changes | New synthetic regular files, private directories, fixed metadata, copies, compressed streams and extraction of archives just created in this session. |
| Prohibited | No external archives, downloads, real model weights, personal or secret files, device files, link-following extraction, absolute archive names, overwrite flags, existing destination merge, executable archive content, decompression bombs, or deleting actual data. |
| Recovery | Stop on unexpected state; preserve trusted source and archive references, restore to a new empty destination, remove only known names after inspection. No recursive forced deletion. |

A private directory plus fixed input selection greatly reduces risk but is not a security sandbox. Root checks are not capability checks. These exercises assume a private, quiescent fixture and trusted installed binaries. Do not point the functions at a different directory or use them to certify arbitrary hostile input. Even listing an untrusted archive invokes a parser and may consume resources or expose parser vulnerabilities. Real untrusted archive ingestion requires a separate, hardened, nonprivileged isolation boundary, patched utilities, independently authenticated inputs where feasible, rejection of unexpected paths and types, quotas and bounded time/memory/output, and an explicit extraction policy. Never extract an archive solely because its filename looks familiar or a digest from the same untrusted source matches.

Use a dedicated Bash shell with no other work. All seven fenced Bash blocks are sequential and share variables; execute them in order. The first enables strict error handling. If a check fails unexpectedly, stop; do not continue manually past a failed guard. A failed noninteractive shell may leave its fixture for inspected recovery. Do not recreate objects in an old path. `set -C` (noclobber) protects ordinary output redirections to existing regular files; it does not constrain other tools, paths or races. Explicit `>|` is reserved for deliberate fixture modification in Activity F. Clear environment options affecting archive behavior. A different shell or implementation may not support these options; consult local manual and ask the mentor before adapting.

**Evidence labels:** D = documented mechanism; I = illustrative expected state; S = simulated case; E = actual observation in a named environment; P = pending or unavailable. Every predicted size, status or result below is I/D until you observe it. Record actual commands, exit status, relevant output, independent oracle, discrepancies and cleanup. Keep a small evidence sheet outside the scratch tree in an approved private location before cleanup. Never publish actual home paths, machine names, user names, secrets or production manifests.

### Verification architecture

```text
Declared version and member contract
              |
        Synthetic source ------------------> protected payload manifest + metadata
              |                                           |
       +------+-------+                                   |
       |              |                                   |
    raw tar         ZIP archive                           |
       |              |                                   |
    gzip stream       |                                   |
       |              |                                   |
  identity + format checks (recorded artifact digest)     |
       |              |                                   |
   fresh tar       fresh ZIP                              |
   destination     destination                            |
       +------+-------+-----------------------------------+
              |
    independent names / bytes / metadata / functional checks
              |
    accept, or preserve failed copy and recover separately
```

The protected references travel along a separate logical path from the archive being evaluated. Here they reside in the same private fixture, so the separation is logical rather than a claim of physically independent storage.

## 3. Activity A — prepare the capture contract and synthetic source (R/F)

### 3.1 Predict before execution

Archive creation is a capture operation. The input is a set of named filesystem objects at a particular version; the output is a serialized representation. In this lab the capture contract consists only of these three files. We deliberately avoid recursive archiving so a new temporary file cannot silently become part of the artifact.

| Filename | Expected bytes | Expected mode | Purpose |
|---|---:|---:|---|
| `.version` | 5 | 0600 | Hidden version marker, `v001` and newline |
| `records.csv` | 19 | 0640 | Header and two records, `id,value` / `1,10` / `2,20` |
| `pattern.txt` | 8192 | 0600 | 1024 identical eight-byte lines, `ABCD123` and newline |

The total is 8216 bytes. Every file has a link count of one, belongs to the test identity, and receives the same deliberately chosen modification time (Unix epoch seconds 1700000000). The CSV contains a header and two rows. The repeated pattern makes codec differences visible without using large inputs. No hidden file contains real configuration. The fixture is a quiescent dataset: no service writes during capture. The mode 0640 on `records.csv` is deliberate; the outer directory is 0700. The manifest checks content, while metadata is checked separately.

```bash
set -euo pipefail
set -C
export LC_ALL=C TZ=UTC
umask 077
unset TAR_OPTIONS GZIP BZIP BZIP2 XZ_OPT XZ_DEFAULTS ZSTD_CLEVEL ZSTD_NBTHREADS ZIPOPT UNZIP UNZIPOPT ZIPINFO ZIPINFOOPT
[[ $EUID -ne 0 ]] || { printf 'Refuse root execution\n' >&2; exit 64; }
for tool in tar gzip gunzip zcat zip unzip sha256sum sha512sum stat df mkdir mktemp cp chmod touch truncate sort cat rm rmdir id cmp diff find findmnt awk; do
    command -v "$tool" >/dev/null || { printf 'Missing required tool: %s\n' "$tool" >&2; exit 64; }
done
capacity=$(df -B1 --output=avail,iavail /tmp | awk 'NR==2 {print $1,$2}')
read -r free_bytes free_inodes <<< "$capacity"
[[ $free_bytes =~ ^[0-9]+$ && $free_inodes =~ ^[0-9]+$ ]] || exit 64
(( free_bytes >= 16777216 && free_inodes >= 64 )) || { printf 'Insufficient scratch capacity\n' >&2; exit 64; }
lab=$(mktemp -d /tmp/linux-lab54.XXXXXXXX)
identity=$(stat -c '%d:%i' -- "$lab")
mount_id=$(findmnt -n -o ID -T "$lab")
[[ $mount_id =~ ^[0-9]+$ ]] || exit 64
names=(.version records.csv pattern.txt)
expected_names=$(printf '%s\n' "${names[@]}" | sort)
lab_guard() {
    local now mid
    [[ $EUID -ne 0 && $lab =~ ^/tmp/linux-lab54\.[A-Za-z0-9]{8}$ && -d $lab && ! -L $lab && -O $lab ]] || return 64
    now=$(stat -c '%d:%i %a' -- "$lab") || return 64
    [[ $now == "$identity 700" ]] || return 64
    mid=$(findmnt -n -o ID -T "$lab") || return 64
    [[ $mid == "$mount_id" ]] || return 64
}
private_dir() {
    local d=$1 mid
    lab_guard || return 64
    case "$d" in "$lab/source"|"$lab/tar-restore"|"$lab/zip-restore"|"$lab/retry") ;; *) return 64;; esac
    [[ -d $d && ! -L $d && -O $d && $(stat -c %a -- "$d") == 700 ]] || return 64
    mid=$(findmnt -n -o ID -T "$d") || return 64
    [[ $mid == "$mount_id" ]] || return 64
}
lab_guard
mkdir -- "$lab/source"
printf 'v001\n' > "$lab/source/.version"
printf 'id,value\n1,10\n2,20\n' > "$lab/source/records.csv"
for ((i=0; i<1024; i++)); do printf 'ABCD123\n'; done > "$lab/source/pattern.txt"
chmod 640 -- "$lab/source/records.csv"
touch -d @1700000000 -- "$lab/source/.version" "$lab/source/records.csv" "$lab/source/pattern.txt"
private_dir "$lab/source"
stat -c '%n | %s bytes | %a | links=%h | uid=%u | gid=%g | mtime=%Y' -- "$lab/source/"{.version,records.csv,pattern.txt}
printf 'Workspace: %s\n' "$lab"
```

`df` inspects the filesystem containing `/tmp`, not every storage device. The minimum availability check is a planning screen, not a reservation or guarantee. `mktemp -d` creates a fresh unpredictable directory; no preexisting directory is reused. The root guard runs before any fixture creation. The functions check the directory identity, owner, mode, exact admitted names and mount identity. A privileged actor or concurrent writer could defeat simple shell checks; this is why a controlled environment is a prerequisite. The private source path is the only source for all subsequent archive creation.

Verify the three lengths, modes and expected link counts before proceeding. `stat -c %s` reports logical byte length, not allocated blocks. The group on the synthetic file is recorded rather than assumed from a username. `touch -d @...` sets fixed timestamps without changing the clock. Do not confuse mtime (last modification) with ctime (metadata change) or creation time. Deliberately fixed even-second mtime assists ZIP comparison, but ZIP formats and extraction tools may round, reinterpret or ignore timestamps; we will declare a narrower ZIP metadata contract.

## 4. Activity B — establish independent reference records (F)

The manifest must come from the source *before* archive creation. A checksum calculated solely from the restored copy cannot prove that the restore is the intended original. A manifest of content has a different scope from the archive digest and from metadata. We save both a SHA-256 and SHA-512 manifest and keep their expected hashes in the shell for later checks. They remain outside the restore directory. The literal expected names and source bytes provide an independent oracle in addition to the tool-generated digests.

```bash
check_tree() {
    local d=$1 n got size mid
    private_dir "$d" || return 64
    got=$(find "$d" -mindepth 1 -maxdepth 1 -printf '%f\n' | sort) || return 2
    [[ $got == "$expected_names" ]] || { printf 'Inventory mismatch\n' >&2; return 1; }
    for n in "${names[@]}"; do
        [[ -f $d/$n && ! -L $d/$n && -O $d/$n ]] || return 1
        [[ $(stat -c %h -- "$d/$n") == 1 ]] || return 1
        mid=$(findmnt -n -o ID -T "$d/$n") || return 2
        [[ $mid == "$mount_id" ]] || return 1
        size=$(stat -c %s -- "$d/$n") || return 2
        case "$n" in .version) [[ $size == 5 ]] || return 1;; records.csv) [[ $size == 19 ]] || return 1;; pattern.txt) [[ $size == 8192 ]] || return 1;; esac
    done
}
check_tree "$lab/source"
cmp -s "$lab/source/.version" <(printf 'v001\n')
cmp -s "$lab/source/records.csv" <(printf 'id,value\n1,10\n2,20\n')
cmp -s "$lab/source/pattern.txt" <(for ((j=0;j<1024;j++)); do printf 'ABCD123\n'; done)
(cd "$lab/source" && sha256sum -- "${names[@]}") > "$lab/source.sha256"
(cd "$lab/source" && sha512sum -- "${names[@]}") > "$lab/source.sha512"
(cd "$lab/source" && stat -c '%n %s %a %u %g %Y' -- "${names[@]}") > "$lab/source.meta"
ref256=$(sha256sum -- "$lab/source.sha256"); ref256=${ref256%% *}
ref512=$(sha256sum -- "$lab/source.sha512"); ref512=${ref512%% *}
refmeta=$(sha256sum -- "$lab/source.meta"); refmeta=${refmeta%% *}
protect_refs() {
    local n sum want
    lab_guard || return 64
    for n in source.sha256 source.sha512 source.meta; do
        [[ -f $lab/$n && ! -L $lab/$n && -O $lab/$n && $(stat -c %h -- "$lab/$n") == 1 && $(stat -c %s -- "$lab/$n") -le 2048 ]] || return 2
        sum=$(sha256sum -- "$lab/$n") || return 2
        case "$n" in source.sha256) want=$ref256;; source.sha512) want=$ref512;; source.meta) want=$refmeta;; esac
        [[ ${sum%% *} == "$want" ]] || { printf 'Reference integrity failure\n' >&2; return 2; }
    done
}
verify_payload() {
    local d=$1 n
    protect_refs || return $?
    check_tree "$d" || return $?
    check_tree "$lab/source" || return $?
    (cd "$d" && sha256sum --strict -c "$lab/source.sha256" && sha512sum --strict -c "$lab/source.sha512") || return 1
    for n in "${names[@]}"; do cmp -s -- "$lab/source/$n" "$d/$n" || return $?; done
}
verify_tar_meta() {
    local d=$1 got want
    protect_refs || return $?
    check_tree "$d" || return $?
    got=$(cd "$d" && stat -c '%n %s %a %u %g %Y' -- "${names[@]}") || return 2
    want=$(cat -- "$lab/source.meta") || return 2
    [[ $got == "$want" ]] || { printf 'Metadata mismatch\n' >&2; return 1; }
}
verify_payload "$lab/source"
verify_tar_meta "$lab/source"
cat -- "$lab/source.meta"
```

The manifest filenames are relative to the source directory. A check against a restored directory must change working directory **inside a subshell** so that relative names resolve there, not against the original. A successful `sha256sum -c` can cover only names present in its manifest: an extra file is not detected unless a separate inventory comparison exists. A trusted manifest can detect accidental and adversarial byte changes with cryptographic strength, but authenticity requires a trustworthy channel for the expected digest (or a signature validated using an independently trusted key). SHA-512's larger digest is not a reason to distrust SHA-256 for this exercise. Neither is encryption. The reference hashes stored in this shell detect accidental reference drift, not malicious interference with the shell itself.

The checker uses simple filenames that cannot include embedded newline or slash. It does not parse arbitrary archive names or adversarial manifests. `check_tree` rejects unexpected names, nonregular files, links and changed lengths before reading contents. The independent literal reference comparison earlier establishes the intended dataset; comparing two copies without this step could reproduce the wrong version. The source remains quiescent. `verify_tar_meta` compares UID, GID, mtime and mode for regular files; directory metadata, atime, ctime, birth time, inode identity, ACLs, xattrs, security labels, sparse extents and hard-link relationships are outside this contract. A restore creates new filesystem objects, so equal inode numbers are not an acceptance requirement.

## 5. Activity C — create and inspect both archives (F/R)

A tar archive contains member headers and data blocks, with padding and end records. Tar by itself is not compression. ZIP combines member packaging with optional compression per member and maintains a central directory. A compressed tar wraps the entire tar stream in a compressor format; it is not interchangeable with ZIP. File extensions are conventions, not proof of format. For this fixed lab, choose USTAR and explicit member names; all names and lengths fit. Archive output belongs outside the source to avoid accidentally including itself.

```bash
lab_guard
verify_payload "$lab/source"
verify_tar_meta "$lab/source"
[[ ! -e $lab/bundle.tar && ! -L $lab/bundle.tar && ! -e $lab/bundle.zip && ! -L $lab/bundle.zip ]]
tar --format=ustar -cf "$lab/bundle.tar" -C "$lab/source" -- "${names[@]}"
(cd "$lab/source" && zip -q -X "$lab/bundle.zip" "${names[@]}")
[[ $(stat -c %s -- "$lab/bundle.tar") -le 32768 && $(stat -c %s -- "$lab/bundle.zip") -le 32768 ]]
sha256sum -- "$lab/bundle.tar" "$lab/bundle.zip"
tar_ref=$(sha256sum -- "$lab/bundle.tar"); tar_ref=${tar_ref%% *}
zip_ref=$(sha256sum -- "$lab/bundle.zip"); zip_ref=${zip_ref%% *}
check_artifact() {
    local n=$1 sum want
    lab_guard || return 64
    case "$n" in bundle.tar) want=$tar_ref;; bundle.zip) want=$zip_ref;; bundle.tar.gz) want=$gzip_ref;; *) return 64;; esac
    [[ -f $lab/$n && ! -L $lab/$n && -O $lab/$n && $(stat -c %h -- "$lab/$n") == 1 && $(stat -c %s -- "$lab/$n") -le 65536 ]] || return 1
    sum=$(sha256sum -- "$lab/$n") || return 2
    [[ ${sum%% *} == "$want" ]] || return 1
}
check_artifact bundle.tar
check_artifact bundle.zip
members=$(tar -tf "$lab/bundle.tar" | sort)
[[ $members == "$expected_names" ]]
tar -tvf "$lab/bundle.tar"
zip_members=$(unzip -Z1 "$lab/bundle.zip" | sort)
[[ $zip_members == "$expected_names" ]]
unzip -l "$lab/bundle.zip"
unzip -t "$lab/bundle.zip"
```

`-c` creates, `-t` lists, `-f` selects an archive and `-C` changes the directory used for subsequent operands. `--` terminates option parsing; do not archive arbitrary absolute paths. The `zip -X` option omits most extra fields; it is not an encryption or sanitization option. A fresh output filename matters because ZIP normally updates an existing archive. `unzip -Z1` (ZipInfo mode) prints member names, while `unzip -l` shows sizes and dates. Use the verbose tar listing to check that each record is a regular file with the expected mode; the tar member name list alone does not validate type. Review the ZIP verbose metadata if the implementation supplies it, but only extract the locally generated ZIP whose exact content digest has already been fixed. There are no external archives in this lab. We trust the creation history, source type checks and recorded digest, not a claim that text listing alone makes arbitrary archives safe.

Expect exactly three names including `.version`; no `source/` prefix because archive inputs are selected relative to that directory. `tar -t` is a structural reading/listing operation, not a cryptographic payload verifier. ZIP's integrity test decompresses and checks member CRCs; this detects many accidental errors but cannot authenticate sender or dataset version. After inspection, record the sizes and archive digests in your evidence sheet. A digest of tar bytes depends on archive ordering, headers, metadata and padding. A different valid archive containing identical file bytes need not have the same whole-archive digest. The two archive formats are allowed to differ in representation while preserving the source contract.

## 6. Activity D — lossless compression and quantitative comparison (F)

### 6.1 Define the denominator first

Compare codecs using *the identical uncompressed tar stream* of length U. If a compressed stream has length C, ratio = U/C (write as x:1), compressed fraction = 100 × C/U percent, savings = 100 × (1 − C/U) percent. A 100 MiB stream compressed to 25 MiB gives 4:1, 25% retained, 75% saved. A tiny 10-byte stream growing to 30 bytes gives 0.333:1 and −200% savings (200% growth). Never divide by zero; an empty raw input has no meaningful percentage saving. Compare ZIP separately using original payload total as a different denominator; its metadata overhead is part of its size. Do not directly rank a ZIP built from members against codecs wrapping a tar stream as though they processed the same representation.

### 6.2 Run the comparison

Use standard-output mode (`-c`, `-dc`) so input files survive. GNU gzip `-n` omits original filename and timestamp fields; reproducibility still depends on version, flags and input bytes. gzip `-t` validates stream integrity; it does not prove identity to the expected tar. `gunzip -c` and `zcat` decompress the same known small stream. Optional bzip2, xz and zstd have different formats, algorithms, decoder availability and cost trade-offs. Do not benchmark on this tiny fixture or interpret sizes as general codec rankings. XZ and Zstandard are explicitly single-threaded, and low/default levels are used to bound work. No arbitrary compressed input is accepted.

```bash
lab_guard
check_artifact bundle.tar
gzip -n -c -- "$lab/bundle.tar" > "$lab/bundle.tar.gz"
gzip_ref=$(sha256sum -- "$lab/bundle.tar.gz"); gzip_ref=${gzip_ref%% *}
check_artifact bundle.tar.gz
gzip -t -- "$lab/bundle.tar.gz"
gzip -dc -- "$lab/bundle.tar.gz" > "$lab/gzip.roundtrip"
cmp -- "$lab/bundle.tar" "$lab/gzip.roundtrip"
cmp -s "$lab/bundle.tar" <(gunzip -c -- "$lab/bundle.tar.gz")
cmp -s "$lab/bundle.tar" <(zcat -- "$lab/bundle.tar.gz")
codec_row() {
    [[ $# == 3 ]] || return 64
    local label=$1 raw=$2 compressed=$3
    [[ $raw =~ ^[1-9][0-9]{0,6}$ && $compressed =~ ^[1-9][0-9]{0,6}$ ]] || return 64
    awk -v label="$label" -v u="$raw" -v c="$compressed" 'BEGIN {printf "%s %d %d %.4f:1 %.4f%% %.4f%%\n",label,u,c,u/c,100*c/u,100*(1-c/u)}'
}
raw=$(stat -c %s -- "$lab/bundle.tar")
codec_files=()
printf 'codec input_bytes output_bytes ratio retained saved\n'
codec_row gzip "$raw" "$(stat -c %s -- "$lab/bundle.tar.gz")"
for codec in bzip2 xz zstd; do
    if ! command -v "$codec" >/dev/null; then printf '%s: PENDING (not installed)\n' "$codec"; continue; fi
    check_artifact bundle.tar
    case "$codec" in
        bzip2) "$codec" -1 -c -- "$lab/bundle.tar" > "$lab/bundle.tar.bz2"; compressed=bundle.tar.bz2;;
        xz) "$codec" -1 -T1 -c -- "$lab/bundle.tar" > "$lab/bundle.tar.xz"; compressed=bundle.tar.xz;;
        zstd) "$codec" -1 -T1 -q -c -- "$lab/bundle.tar" > "$lab/bundle.tar.zst"; compressed=bundle.tar.zst;;
    esac
    [[ $(stat -c %s -- "$lab/$compressed") -le 65536 ]]
    codec_files+=("$compressed" "$codec.roundtrip")
    "$codec" -t -- "$lab/$compressed"
    "$codec" -dc -- "$lab/$compressed" > "$lab/$codec.roundtrip"
    [[ $(stat -c %s -- "$lab/$codec.roundtrip") == "$raw" ]]
    cmp -- "$lab/bundle.tar" "$lab/$codec.roundtrip"
    codec_row "$codec" "$raw" "$(stat -c %s -- "$lab/$compressed")"
done
codec_row zip-payload 8216 "$(stat -c %s -- "$lab/bundle.zip")"
check_artifact bundle.tar
check_artifact bundle.tar.gz
check_artifact bundle.zip
```

Record versions, options and actual sizes. The raw tar may be larger than the input payload because the chosen format has headers and padding. It can compress extremely well because the pattern repeats. The `codec_row` function performs a bounded arithmetic calculation using positive decimal byte counts and floating-point `awk` formatting; it is not a benchmark. In each case compare the decoded bytes directly against the same original tar. A successful compressed-stream test may still validate the wrong input, so the byte comparison is mandatory. A pipe to a consumer is not itself an independent proof of producer success: process substitution does not automatically propagate its exit status. The primary gzip file-based decode is separately status-checked and compared; the two aliases are supplemental observations. For production, use an explicit staged file or a pipeline with checked component statuses rather than relying only on process substitution.

For resource accounting, all inputs are known at creation. The number of compressed outputs is fixed and each decoded output is the original small tar. The post-write size checks are not hard decompression limits; they must not be used as a general defense against hostile input. If a source or archive changes unexpectedly, stop before decompression. CPU, storage, memory, interoperability and decoding costs matter for choosing an engineering format. A smaller artifact can be more expensive to create or slower to decode. Already compressed media or model artifacts may show little gain. A real comparison needs representative data and repeatable timing, not this toy pattern.

## 7. Activity E — restore into new private destinations (F/R)

The recovery contract has five gates: (1) trusted archive identity, (2) exact expected members and accepted types from the creation history, (3) unused destination, (4) complete restored bytes and inventory, and (5) metadata contract. A restore into the source directory could mask missing files with preexisting data or overwrite the only good version. Use a separate fresh directory for tar and ZIP. Avoid `-P`, `--overwrite`, `--recursive-unlink` and overwrite options; do not rely on a refusal option to make unknown content safe. The ZIP `-n` option refuses overwriting existing files (may skip); we require emptiness first and verify after extraction.

```bash
lab_guard
check_artifact bundle.tar.gz
check_artifact bundle.tar
check_artifact bundle.zip
protect_refs
gzip -t -- "$lab/bundle.tar.gz"
cmp -- "$lab/bundle.tar" "$lab/gzip.roundtrip"
[[ $(tar -tf "$lab/bundle.tar" | sort) == "$expected_names" ]]
[[ $(unzip -Z1 "$lab/bundle.zip" | sort) == "$expected_names" ]]
unzip -t "$lab/bundle.zip"
mkdir -- "$lab/tar-restore" "$lab/zip-restore"
private_dir "$lab/tar-restore"
private_dir "$lab/zip-restore"
# Both mkdir operations must create new directories; also confirm they are empty.
tar_empty=$(find "$lab/tar-restore" -mindepth 1 -maxdepth 1 -print)
zip_empty=$(find "$lab/zip-restore" -mindepth 1 -maxdepth 1 -print)
[[ -z $tar_empty && -z $zip_empty ]]
tar -xzf "$lab/bundle.tar.gz" --keep-old-files --same-permissions --no-same-owner -C "$lab/tar-restore"
(umask 027; unzip -n "$lab/bundle.zip" -d "$lab/zip-restore")
verify_payload "$lab/tar-restore"
verify_tar_meta "$lab/tar-restore"
verify_payload "$lab/zip-restore"
# ZIP policy: restore only normal regular files owned by the test user, with exact safe modes.
# ZIP mtime and group are recorded, not contractual across implementations.
for n in "${names[@]}"; do
    case "$n" in records.csv) want=640;; *) want=600;; esac
    [[ $(stat -c %a -- "$lab/zip-restore/$n") == "$want" ]]
    stat -c '%n %s %a %u %g %Y' -- "$lab/zip-restore/$n"
done
[[ $(awk 'END {print NR}' "$lab/tar-restore/records.csv") == 3 ]]
[[ $(cat -- "$lab/tar-restore/.version") == v001 ]]
diff -u -- "$lab/source/records.csv" "$lab/tar-restore/records.csv"
printf 'Both restores passed payload and selected metadata verification\n'
```

GNU tar `-xzf` extracts through gzip; `--keep-old-files` prevents replacing existing files; `--same-permissions` requests recorded mode restoration, and `--no-same-owner` explicitly prevents trying to set archived ownership. The exact modes are safe for the source contract; do not use `--same-permissions` blindly on an arbitrary archive. On other systems metadata may be unsupported or constrained. The ZIP test uses a subshell with `umask 027` so it does not change the parent shell's 077; the approved outer directory remains 0700. If the ZIP implementation produces different modes, record failure, inspect its version and policy, and do not silently adjust modes to fabricate a pass. A later approved workflow could normalize restored modes as a separate documented correction. This lab records but does not require ZIP preservation of exact mtime or GID. Neither workflow preserves every possible metadata class.

The verification checks exact names, type, link count, owner, file length, two digests, byte equality, selected mode and (tar) modification time and group. Finally, a simple application-level test confirms the expected CSV row count and version. In a real data pipeline, a byte-exact restore should also satisfy schema, semantic constraints, version registry and downstream functional acceptance; a complete backup may require transaction-consistent capture, separate storage and restore exercises. Here the fixture is intentionally quiescent and local, so no database consistency, independent backup medium, physical durability or recovery SLA is established. A successful `diff` output is empty with status 0; do not infer success from empty output alone.

## 8. Activity F — controlled failures, diagnosis and fresh recovery (F)

Plan each negative test before executing. Record which property is intentionally changed, which gate must fail and which protected source must remain unchanged. Only a disposable *restored copy* or a new bad compressed copy will be changed; do not change the reference manifests, original archives or source. We distinguish a format test failing from a byte comparison mismatch and from a metadata-only defect. The helper `expect_status` captures the status inside a conditional; it does not disable strict error handling globally. GNU `cmp` and `diff` return 0 for equality, 1 for differences, and 2 for trouble (e.g., missing input). `gzip -t` returns nonzero on a detected truncated stream, but a failure code is not a diagnosis by itself: collect the diagnostic and compare with the intentionally truncated size.

```bash
expect_status() {
    local want=$1 rc
    shift
    if "$@"; then rc=0; else rc=$?; fi
    printf 'expected=%s actual=%s\n' "$want" "$rc"
    [[ $rc == "$want" ]]
}
lab_guard
check_artifact bundle.tar.gz
cp -- "$lab/bundle.tar.gz" "$lab/bad.gz"
truncate -s 12 -- "$lab/bad.gz"
if gzip -t -- "$lab/bad.gz"; then printf 'Unexpected acceptance of truncated stream\n' >&2; exit 1; else printf 'Truncated stream rejected: status=%s\n' "$?"; fi
expect_status 1 cmp -s -- "$lab/bundle.tar.gz" "$lab/bad.gz"
# Same-length modification of the disposable tar restore only.
private_dir "$lab/tar-restore"
verify_payload "$lab/tar-restore"
printf 'id,value\n1,10\n2,21\n' >| "$lab/tar-restore/records.csv"
[[ $(stat -c %s -- "$lab/tar-restore/records.csv") == 19 ]]
expect_status 1 verify_payload "$lab/tar-restore"
expect_status 1 cmp -s -- "$lab/source/records.csv" "$lab/tar-restore/records.csv"
expect_status 1 diff -u -- "$lab/source/records.csv" "$lab/tar-restore/records.csv"
expect_status 2 cmp -s -- "$lab/source/records.csv" "$lab/tar-restore/absent.csv"
# Metadata-only drift on a different, byte-correct restored copy.
private_dir "$lab/zip-restore"
verify_payload "$lab/zip-restore"
chmod 600 -- "$lab/zip-restore/records.csv"
verify_payload "$lab/zip-restore"
expect_status 1 test "$(stat -c %a -- "$lab/zip-restore/records.csv")" = 640
chmod 640 -- "$lab/zip-restore/records.csv"
[[ $(stat -c %a -- "$lab/zip-restore/records.csv") == 640 ]]
# Keep the failed tar restore intact until evidence is collected; recover in a fresh directory.
check_artifact bundle.tar.gz
verify_payload "$lab/source"
verify_tar_meta "$lab/source"
mkdir -- "$lab/retry"
private_dir "$lab/retry"
tar -xzf "$lab/bundle.tar.gz" --keep-old-files --same-permissions --no-same-owner -C "$lab/retry"
verify_payload "$lab/retry"
verify_tar_meta "$lab/retry"
expect_status 1 cmp -s -- "$lab/tar-restore/records.csv" "$lab/retry/records.csv"
printf 'Fresh restore verified; failed copy retained for evidence\n'
```

Expected results: compressed copy truncated to 12 bytes fails the stream test; equal-length content change causes digest and byte mismatch; line difference shows only `2,20` versus `2,21`; missing file produces a trouble status, not an ordinary difference; metadata-only mode change leaves payload digests valid but violates the declared mode. The source and saved archives must still pass their original checks. The retry directory is a new restore, not a repair of the corrupted copy. Do not extract the truncated archive or try to repair it. Real corrupted archives should be quarantined and a known-good version selected; attempts to salvage partial content require separate authorization and incomplete-coverage labeling. The negative test proves detection within the tested scope, not resistance to all corruption.

### 8.1 Reason about failure domains

A correct archive of an incorrect source is still incorrect for the intended dataset version. A correct file restored to an unauthorized user or over-permissive mode is a security failure. A correct manifest obtained from the same corrupted or untrusted delivery channel is not sufficient provenance. A successful restore on the same disk does not protect against disk loss. For production, preserve an independently protected version, verify the capture time and expected content, restrict access, document restoration scope, and test recovery in another failure domain when required. Reuse the backup and recovery principles from [lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) and later [Lab 08](08-backup-and-restore-drill-in-sandbox.md); those own retention and disaster recovery, rather than expanding this archive lab into a backup platform.

## 9. Activity G — preserve evidence and clean up (F/R)

Before deleting anything, record the version and size table, source manifest lines, member listings, expected versus actual file metadata, the successful and failed statuses, and your recovery decision. Keep evidence in a private approved destination outside the fixture. Verify protected source and archive digests again. The only directories are `source`, `tar-restore`, `zip-restore` and `retry`, all created in this session. A cleanup must not infer that a pathname beginning with `/tmp` is safe. Validate root identity, exact admitted directory names, mount identity, entries and regular-file types; refuse unexpected objects. Remove only explicitly listed files, then empty directories. Do not use `rm -rf` or wildcard deletion. If an unexpected object exists, preserve it, stop and seek review. Do not erase unknown files just to make a checker pass.

```bash
cleanup_lab54() {
    local d n seen expected mid
    lab_guard || return 64
    # Enumerate immediate children; all known directory interiors are checked separately.
    expected=$(printf '%s\n' source tar-restore zip-restore retry source.sha256 source.sha512 source.meta bundle.tar bundle.zip bundle.tar.gz gzip.roundtrip bad.gz "${codec_files[@]}" | sort) || return 2
    seen=$(find "$lab" -mindepth 1 -maxdepth 1 -printf '%f\n' | sort) || return 2
    [[ $seen == "$expected" ]] || { printf 'Unexpected root inventory; refuse cleanup\n' >&2; return 1; }
    for d in source tar-restore zip-restore retry; do
        check_tree "$lab/$d" || return $?
        for n in "${names[@]}"; do
            mid=$(findmnt -n -o ID -T "$lab/$d/$n") || return 2
            [[ $mid == "$mount_id" ]] || return 1
        done
    done
    for n in source.sha256 source.sha512 source.meta bundle.tar bundle.zip bundle.tar.gz gzip.roundtrip bad.gz "${codec_files[@]}"; do
        [[ -f $lab/$n && ! -L $lab/$n && -O $lab/$n && $(stat -c %h -- "$lab/$n") == 1 && $(stat -c %s -- "$lab/$n") -le 65536 ]] || return 1
        mid=$(findmnt -n -o ID -T "$lab/$n") || return 2
        [[ $mid == "$mount_id" ]] || return 1
    done
    verify_payload "$lab/source" || return $?
    verify_tar_meta "$lab/source" || return $?
    verify_payload "$lab/retry" || return $?
    verify_tar_meta "$lab/retry" || return $?
    check_artifact bundle.tar || return $?
    check_artifact bundle.zip || return $?
    check_artifact bundle.tar.gz || return $?
    for d in source tar-restore zip-restore retry; do
        for n in "${names[@]}"; do rm -- "$lab/$d/$n" || return 2; done
        rmdir -- "$lab/$d" || return 2
    done
    for n in source.sha256 source.sha512 source.meta bundle.tar bundle.zip bundle.tar.gz gzip.roundtrip bad.gz "${codec_files[@]}"; do rm -- "$lab/$n" || return 2; done
    rmdir -- "$lab" || return 2
    [[ ! -e $lab && ! -L $lab ]]
}
cleanup_lab54
printf 'Private fixture removed; evidence retained separately\n'
```

The cleanup verifies data before deletion of the synthetic source. The intentionally failed tar restore still has its three regular names and correct lengths, so it can be removed after evidence retention without falsely calling its bytes valid. If a cleanup action fails partway through, stop and inspect; this function assumes the full known inventory at entry and is not a transactional or idempotent recovery script. A mentor must reconcile any partial cleanup using the original path and explicit inventory. The optional codec array contains only fixed values assigned in Activity D; missing tools do not create unexpected paths. Do not alter this array to target other resources. If a mount or source check fails, no deletion should be attempted. Exit the dedicated shell once the fixture is verified absent.

## 10. Troubleshooting and engineering judgment

Use the smallest bounded observation that can distinguish two plausible causes. Do not automatically retry a failing extraction into the same destination. The matrix below contains expected failure hypotheses, not measured production incidents.

| Symptom | Possible cause | Next safe observation | Hold or recovery decision |
|---|---|---|---|
| `tar -tf` succeeds but checksum fails | Payload damage or wrong archive identity | Compare recorded artifact digest and trusted capture record | Do not extract; use a separately verified generation |
| `gzip -t` fails | Truncation, format mismatch or read failure | Check status, size and exact source path | Quarantine the disposable bad copy; do not attempt extraction |
| ZIP test passes but source manifest fails | Correct ZIP structure with wrong content | Check exact version, manifest origin and member scope | Reject dataset; do not regenerate manifest from failed restore |
| Hidden marker missing | Wildcard input omitted hidden name | Compare literal member set and captured contract | Recreate in new archive after review; do not overwrite original |
| Digest check reports missing files | Wrong working directory, missing member or wrong source manifest | Check `pwd`, exact destination and relative filenames | Repeat in correct fresh destination, preserve failure evidence |
| Digest check passes but extra file exists | Manifest covers only its listed files | Compare expected name set to bounded inventory | Reject completeness contract; investigate unexpected file |
| File hashes match, mode differs | Extraction policy, umask or format metadata limitations | Compare `stat` with approved metadata reference | Record mismatch; authorized normalization requires separate proof |
| `cmp` returns 2 | Input unavailable or I/O trouble | Check exact operands and diagnostics | Treat as unresolved, not ordinary content inequality |
| Compression output larger than input | Format overhead, low redundancy or already compressed data | Compare exact denominator and output length | Accept if requirements permit; do not claim savings |
| Extraction reports existing file | Reused destination or unexpected member collision | Stop and inspect the admitted target | Preserve existing files; use a new empty directory |
| Workspace guard fails | Wrong path, mode, mount identity or unexpected environment | Record error and inspect metadata only | Stop, ask mentor; do not override guard or run with sudo |
| Restore bytes match but workload fails | Missing dependencies, schema/version issue or application configuration | Check authorized functional validation | Keep workload stopped until acceptance criteria pass |

### Four worked engineering cases (S)

**Case 1 — model artifact delivery.** A team receives a ZIP with exactly the model shards requested but no version marker. The ZIP's test reports success. Hypothesis: the capture omitted a hidden file or the wrong version was packaged. First compare the approved inventory, not the apparent ZIP size. Reject the release because completeness fails even when CRC validation passes. Obtain a new authorized bundle and compare its version and manifest against a separately trusted release record. Do not create a new manifest from the incomplete ZIP and claim it is the reference. This matters for model-registry promotion, where an artifact may be structurally valid but semantically wrong.

**Case 2 — compression budget.** A batch export is 120 MiB before compression, 30 MiB after. Ratio = 120/30 = 4:1; retained fraction 25%; savings 75%, or 90 MiB. If transmission is limited to a steady 10 MiB/s of payload bandwidth and there is no overlap, uncompressed transfer takes 12 s and compressed transfer 3 s, saving 9 s of modeled transfer time. If compression and decoding together cost 11 s, the serial total is 14 s instead of 12 s; size improved but total latency worsened. These are assumptions, not a benchmark. Choose according to the actual requirement: network throughput, storage spend, CPU budget, delivery latency and supported decoder. Keep the original until acceptance.

**Case 3 — restored configuration confidentiality.** A file with expected mode 0600 is restored as 0644. SHA-256 and byte comparison pass. This is a metadata-policy violation even if its parent is presently private. The file may later be moved. Do not test using real credentials; inspect the selected synthetic mode and destination context, then plan a narrowly authorized correction and independently repeat the metadata and content checks. An unchanged hash does not establish permission compliance. For real credentials follow the rotation and revocation policies rather than assuming a mode correction undoes exposure.

**Case 4 — two different archives, identical files.** A release builder changes tar ordering or gzip header metadata, and the overall compressed digest changes. Both extracted datasets may match the same file manifest. This is not automatically a defect if the release contract only requires payload identity and the new representation is authorized. If the contract requires the exact signed archive bytes, it fails. Compare the intended acceptance level; do not update the expected artifact digest merely to bypass a failed check. Reproducible packaging is a separate design goal that also depends on toolchain, flags, timestamps, ownership and ordering.

### Platform compatibility and limitations

This lab targets GNU tar and gzip, Info-ZIP and GNU/Linux utilities; BSD tar, BusyBox, Windows ZIP tools and some network filesystems differ in options and metadata handling. Some filesystems cannot represent POSIX modes or exact modification timestamps. `--same-permissions`, `--no-same-owner`, `--keep-old-files`, `-T1`, `--strict`, GNU `stat` formatting and `find -printf` are implementation-specific details; check local manuals and versions rather than guessing equivalents. ZIP metadata has historical DOS time and platform-specific extensions; use the recorded policy, not an assumption that every extractor preserves owner, group or timestamps. A missing optional codec is a pending comparison, not a reason to download software or change host package configuration. If required tar or ZIP tools are missing, stop until a mentor provides an appropriate environment.

This lab does not demonstrate an adversarial archive sandbox, malicious-path rejection by a general parser, encrypted archive recovery, archive signatures, database consistency, external storage, physical durability, multi-user ACL preservation, compressed random access or performance under concurrency. Do not infer those capabilities from local results. In real ML and data systems use native application formats where appropriate (for example, columnar storage and built-in model serialization) and do not assume wrapping them in another compressor is beneficial. For software engineering, exact inventory plus digest and release metadata form an artifact acceptance contract; for DevOps, a verified restore and protected reference manifest strengthen operational runbooks.

## 11. Independent practical work and reasoning (no solutions supplied)

Complete the guided activities and get feedback first. Start each independent task in a new approved small workspace, with a written expected inventory and separate reference. Predict outcomes before executing. Use only generated regular files and no more than the guided budget. Do not modify original guided artifacts; ask the mentor to approve the independent setup and cleanup. The learner must produce commands and evidence, not merely restate the steps above. Do not use the fixed guided checker unchanged for a different fixture: revise its contract deliberately and obtain review.

1. **Filename and version variant.** Choose one new simple relative filename and a different version marker. Plan the expected member set, generate the two archive formats, and demonstrate completeness and byte equality. Explain why a shell wildcard might miss the hidden file. Deliver your predicted set and actual listings, including the independent inventory check.
2. **Compression variant.** Replace the repeated synthetic pattern with a small nonsecret, less repetitive input of the same length. Compare the available stream codecs on exactly the same tar bytes, then calculate ratio, retained fraction and savings independently. Explain why sizes alone do not justify a performance recommendation.
3. **Metadata variant.** Choose a safe private file mode and a distinct even-second modification timestamp. Define a metadata contract before capture. Restore to separate directories and record any format-specific difference. Show that a mode-only deviation is not detected by the file digest.
4. **Manifest completeness failure.** In a disposable restored copy add one harmless new named file. Predict the outcomes of the manifest check and your independent inventory check. Demonstrate the discrepancy without modifying the trusted reference or accepting the extra file.
5. **Wrong version failure.** Construct two known small datasets with a same-length changed record. Build a valid archive of each. Test the newer one against the older trusted manifest without ever overwriting either. Explain format validity versus intended version correctness and select the correct generation.
6. **Recovery handoff.** Create a short engineering handoff with exact approved scope, tool versions, measured sizes, integrity gates, restore evidence and rollback instructions. Give another learner only the synthetic artifact and an independently delivered reference; have them restore into a fresh authorized local directory. If a second learner is unavailable, use a separate admitted shell and label the limitation. Never use untrusted input or send credentials.

### Reasoning questions

1. What exactly does a tar header describe, and why is raw tar often larger than the sum of member lengths?
2. Why do stream compression and a ZIP archive with several members have different compression denominators?
3. Why does `gzip -t` pass for a valid compressed stream of the wrong source?
4. Why does `sha256sum -c` depend on the working directory when names are relative?
5. Why is independently authenticated reference material necessary even when a cryptographic digest matches?
6. Can a manifest check return success with an unexpected extra file? Which separate evidence is necessary?
7. What evidence distinguishes a changed payload, a missing file and a metadata-only mismatch?
8. Why should extraction never target the only source copy or a populated destination?
9. What is the difference between `cmp` status 1 and status 2, and how should automation respond?
10. When is preserving original mode necessary, and why can an unconditional permission-preservation option be unsafe?
11. Why are file ownership, inode identity, access ACL and mtime distinct metadata properties?
12. What additional evidence is needed to turn a local archive restoration into a defensible independent disaster-recovery test?

Do not reveal complete independent solutions until you have attempted them. Request feedback on predictions, command safety, observed evidence and explanations. A correct conclusion reached from invalid evidence is not mastery.

## 12. Evidence, acceptance and mastery verification

### 12.1 Required deliverables

Submit an evidence report that includes environment type, distribution, shell/tool versions and privilege/authorization state (redact real identifiers); preflight and workspace scope; literal expected file inventory and metadata; source manifests and recorded archive digests; tar and ZIP listings and ZIP test output; codec table for identical tar input; both restore results; controlled failures with exit codes; independent byte and metadata checks; retry and original reference preservation; cleanup result; and your independent exercise and answers. The evidence is a learner-owned report, not a transcript of sensitive host information. No full production filesystem listing is appropriate. Record unsupported features and pending optional tools rather than fabricating output.

| Evidence ID | Command / action | Predicted status or state | Actual status and selected output | Independent oracle | Discrepancy / recovery |
|---|---|---|---|---|---|
| E1 | Admission and source inventory | Three names and declared modes | Fill after execution | Literal contract and stat | Fill |
| E2 | Source SHA-256/SHA-512 | All 3 checked | Fill | Literal source bytes | Fill |
| E3 | Tar and ZIP creation/listing | Exactly 3 members each | Fill | Expected name set, trusted archive digests | Fill |
| E4 | Codec round trips | Equal raw tar bytes | Fill | cmp and size table | Fill |
| E5 | Fresh tar/ZIP restore | Payload, modes, tar mtime/ownership | Fill | Original manifest, stat, cmp | Fill |
| E6 | Negative tests | Expected nonzero codes and preserved reference | Fill | Known mutation and comparison | Fill |
| E7 | Fresh retry | Correct version and metadata | Fill | Original source references | Fill |
| E8 | Cleanup | Fixture absent | Fill | Path/identity check | Fill |
| E9 | Independent variant | Predeclared contract | Fill | Learner-designed independent verification | Fill |

Use a separate compression table with columns: codec/version, options, input bytes, compressed bytes, ratio, retained %, saved %, stream integrity status, round-trip status, and limitations. Report ZIP as a separate payload-denominator row. Optional codec missing: write P and explain why. Do not record measured time as meaningful performance data unless your independent design actually controls the measurement; this lab's fixture is too small for an engineering benchmark.

### 12.2 Acceptance gates

| Gate | Required evidence to accept |
|---|---|
| A0 — Admission | Labs README consulted, authorized normal-user local environment, tools and scratch budget verified; no prohibited operations |
| A1 — Capture contract | Exactly three intended regular files including hidden version, verified sizes, owner and mode; protected source manifest before capture |
| A2 — Archive identity and structure | Both tar and ZIP built from known input, exact member names, inspected types and stored trusted digests; ZIP integrity status observed |
| A3 — Compression | gzip round trip matches raw tar; correctly computed ratio and percentages; compare installed optional codecs or record pending |
| A4 — Restore correctness | Both new destinations contain only expected regular files; digest/byte comparison, selected metadata and functional marker checks pass |
| A5 — Failure discrimination | Truncated compressed copy rejected, same-size corruption detected, missing input distinguished, metadata-only drift detected separately |
| A6 — Recovery and protection | Original source and archive digests preserved; failed copy not mistaken for recovery; new retry passes |
| A7 — Safe cleanup and evidence | Approved names and mount identities checked; fixture absent; evidence preserved privately, limitations recorded |
| A8 — Independent mastery | At least one new practical variant completed without copying the guided answer, reasoning defended and discrepancies corrected |

All mandatory gates must pass; optional codec comparison may remain P where unavailable, with mentor-recorded limitation. The author-side test of a guided lab is not the learner's own execution or mastery. Safety violations, root execution, untrusted extraction, alteration of an original reference to conceal a failure, or fabricated observations are stop conditions. A successful script exit is insufficient unless expected bytes, metadata, inventory and recovery are independently verified. The learner should be able to explain the distinction between the four kinds of verification without notes: structural integrity, artifact digest, restored payload equality and declared metadata/functional acceptance.

## 13. Engineering continuation

Reuse archive and comparison results for the later [backup and restore drill](08-backup-and-restore-drill-in-sandbox.md) and [verified dataset backup and disaster recovery project](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md). The later work owns rotation, independent recovery objectives and failure domains. Keep the current lab focused on archive representation, content identity and safe extraction. The next scheduled laboratory is [Lab 05 — Package installation and repository inspection](05-package-installation-and-repository-inspection.md); it will extend the idea of integrity into trusted package provenance, dependency planning and supervised installation. Do not start it until the present laboratory evidence and safety boundaries have been reviewed.
