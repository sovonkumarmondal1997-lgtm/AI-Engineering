# 19 — tar archive creation, listing and safe extraction

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC04-Archives-Compression-and-Integrity-Verification/`  
**Original lesson:** 19 · **Scheduled file:** 19/70  
**Suggested duration:** 3–4 active hours (proposed).  
**Scope:** GNU tar fundamentals, format awareness, bounded trusted archive creation and restoration, independent verification and extraction safety. No external archive extraction, system backup, privileged metadata restoration or execution of extracted content.

## 1. Purpose and learning outcomes

Imagine transferring a machine-learning experiment consisting of a small configuration file, evaluation results, dataset samples and a README. Copying the files separately is possible, but the receiver may omit a file, lose the directory structure, or misunderstand which files belong to one experiment. A single archive packages those objects into a transferable byte stream. Packaging is not the same as compression, authentication, backup or application consistency. This lesson starts SC04 by teaching you to create, inspect, restore and independently verify a deliberately small archive.

After this lesson you should be able to:

- Explain a tar member, archive header, payload, padding, stream, and the distinction between archiving and compression.
- Predict the names and object types stored by a recursive archive operation; explain relative and absolute path handling and the effect of `-C`.
- Use GNU tar's create, list and extract operations with explicit archive filenames and safe working directories.
- Interpret a detailed member listing, including regular files, directories, symbolic links, hard links and special entries.
- Explain which metadata may be stored, restored, modified or omitted, and why restoring archived privilege information is not the default goal of a portable bundle.
- Recognize unsafe names, links, duplicate entries, unexpected types, overwrite risks and resource exhaustion; reject unsafe input before extraction.
- Restore a self-created archive into a fresh private directory; verify the expected name/type inventory, bytes, hashes, owner/mode policy and archive integrity independently.
- Explain limitations of tar as a backup mechanism and choose appropriate packaging policies for an engineering workflow.

## 2. Prerequisites, learning sequence and safety admission

| Prerequisite | Retrieve, do not re-study the full topic |
|---|---|
| Module 01 command line and streams | Relative paths, quoting, redirection, stdout/stderr, exit statuses, pipeline failure awareness |
| [Lesson 03 — inodes and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | File types, directory entries, device/inode identity, shared data and symlink targets |
| [Lesson 11 — find](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bounded name/type inventory, quoting and traversal errors |
| [Lesson 06 — ownership and permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Directory access and ownership policy |
| [Lesson 07 — umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Masking and default ACL exceptions |
| [Lesson 08 — special bits](../SC02-Users-Groups-Permissions-and-Privilege-Management/08-setuid-setgid-sticky-bit-and-security-implications.md) | Special metadata is security-sensitive |
| [Lesson 09 — ACLs](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) | ACL inheritance and mode interactions |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Never elevate a simple archive operation |
| [Lesson 13 — capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Headroom, apparent versus allocated size, hard links and sparse files |
| [Lesson 18 — data durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Successful output, atomic publication and durable commitment differ |

Study §§3–8 first. Draw the member stream, predict the sample names and sizes, and consult installed `man tar`, `info tar` if available, and `tar --help`. Perform §9 only after admission. Explain the outputs without notes and attempt §11 independently. Lessons 20–23 own compression, ZIP, checksums and file-comparison depth; this lesson introduces only the commands needed to verify a restore. Do not treat the course tree as proof that prior learner mastery has occurred.

**Safety contract.** R = scoped observation; F = changes to fresh private synthetic fixtures; V = explicitly admitted disposable VM; H = high-impact operations excluded from this lesson. D = documented, I = illustrative/predicted, S = executed or paper simulation (label which), E = actually observed, P = pending. A listing is not a security audit. A successful exit status is not sufficient evidence. No root, `sudo`, host directory extraction, existing directory restoration, device creation, package installation, network transfers, sensitive datasets, or untrusted input. Never execute a restored program merely to test an archive.

The guided lab is an F operation under an ordinary non-root GNU/Linux Bash process, with no permitted/effective capabilities, authorized home storage on a known local filesystem, trusted binaries, no competing writer and no external inputs. Require 16 MiB available and at least 100 available inodes when reported (proposed small-lab margin, not a universal threshold); if inode count is unknown, stop and use a supported environment. Use a private fresh directory with restrictive modes and synthetic names only. No testing of malicious archives: unsafe member examples are paper scenarios. An authorized isolated VM with dedicated bounded storage, resource quotas, no host/shared mounts, no secrets or network and a disposable account is required even to assess unknown archives; refer to §8, not §9, for that conceptual workflow. Decline unknown archives in this beginner lab. Containers and namespaces alone do not prove isolation.

## 3. Archive concepts and internal architecture

### 3.1 What is being packaged?

A filesystem tree consists of named objects, not just bytes. An archive is a serialized representation of selected objects and metadata. A member is an entry in the archive. The stored pathname identifies where a restoring program intends to create an object; it is not necessarily identical to the original absolute path. A tar file can itself be an ordinary file in another filesystem. Its size is the serialized stream length, not automatically equal to the sum of original file lengths or allocated blocks.

```text
Source tree (live filesystem)              Archive byte stream
 data/                       +---->       [header: data/]
   a.txt  (6 bytes)          |            [header: data/a.txt]
   b.csv  (14 bytes)    tar create        [payload: alpha\n + padding]
                              |            [header: data/b.csv]
                              |            [payload: CSV + padding]
                              +---->       [end blocks / record padding]

              Optional compressor is a separate transformation
 tar stream ------------------------> compressed tar stream
              Optional decompressor reverses this transformation
```

A create operation traverses the requested source, reads object metadata, reads regular file contents, encodes the members, and writes the archive stream. It uses filesystem interfaces to open/read/stat and walk directories; it does not normally copy raw disk sectors, preserve the original inode numbers, or capture a transactionally consistent snapshot of a changing tree. Extraction reads member headers and payloads and requests creation and metadata changes in the destination filesystem. Kernel permission checks, mount policy, limits and filesystem support still apply. Each new ordinary file normally receives a new inode. An archive is not a mounted filesystem: a pathname inside it is data interpreted by the archive reader.

### 3.2 Archiving versus compression

| Concept | Input/output | Main objective | Does not prove |
|---|---|---|---|
| Archive | Multiple files/metadata → one structured stream | Packaging and restoration | Reduced size, correctness or authenticity |
| Compression | Bytes → more compact encoding where possible | Reduce transfer/storage bytes | Safe extraction or verified identity |
| Checksum/hash | Bytes → fixed-length digest | Detect difference against trusted expected digest | Authenticity if expected digest is untrusted |
| Encryption | Plaintext → protected ciphertext under a key | Confidentiality, with suitable authenticated scheme | Completeness of source or restore |
| Backup system | Selected state + retention + recovery procedures | Recoverability across defined failure domains | Application consistency without testing |

Tar can be used without compression (`.tar`), or a compressor can encode the tar stream (`.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`). A single gzip stream is not a tar archive merely because it is compressed. Renaming a file does not change its format. Extensions describe conventions, not proof of bytes or trust. A small uncompressed archive can be larger than all original payloads because each header and payload is aligned. Compression can also enlarge tiny or incompressible inputs.

### 3.3 Tar layout and formats

In the traditional tar family, a basic header occupies 512 bytes. It carries a name, mode, UID, GID, length, modification time, type indicator, link target where appropriate and a header checksum. A regular-file payload follows; it is padded to the next 512-byte boundary. A directory or link often carries metadata but no regular-file payload. Two all-zero blocks mark the normal end of archive; the writer may pad the last output record. GNU tar normally uses 20 blocks per record, but blocking factor and formats vary. The reader interprets each header to locate the next one. Some extensions introduce additional records; do not parse tar by treating every 512-byte block as a header.

| Format | Design consideration |
|---|---|
| V7 | Historical basic format with restrictive field sizes |
| USTAR | Standardized header fields and name prefix, limited pathname/number representation; portable for small conventional trees |
| PAX (`--format=posix` in GNU tar) | Extended key/value headers for metadata beyond basic fields; consumer support matters |
| GNU (`--format=gnu`) | GNU extensions, long names and sparse handling; check other readers' support |
| ZIP | Separate archive format with different structures; Lesson 21, not an alternative tar header mode |

The lab explicitly chooses USTAR and a 20-block record for a small ordinary tree. Large numeric IDs, unusual names and metadata may exceed USTAR representation; if creation fails, stop and record the limitation. PAX can carry additional metadata such as extended names; unknown extensions or unusual types must not be treated as ordinary regular files. A header checksum protects header interpretation against some accidental damage; it is not a cryptographic check of all payload bytes. Some readers tolerate missing end markers or trailing data. A successful list is therefore not proof that the entire archive is intact.

### 3.4 Worked example 1 — uncompressed size

Assume exactly one directory and two regular files of 6 and 14 bytes, no extra headers or sparse extension, and a 20-block output record. For a regular member of length L, header plus padded payload occupies `1 + ceil(L/512)` blocks. Directory uses one header. The two terminating blocks are added once.

- Directory: 1 block; first file: 1 + 1 = 2; second file: 1 + 1 = 2.
- End marker: 2 blocks. Total before record padding: 7 × 512 = 3,584 B.
- Full record: 20 × 512 = 10,240 B. One full record is sufficient.
- Combined payload = 20 B; serialized-to-payload ratio = 10,240/20 = 512. This is archive overhead, not compression ratio.

With two files of 512 and 513 bytes, the payload block counts would be 1 and 2, respectively. If output record size changed, the final file size could also change. Do not use this simplified formula for arbitrary PAX extensions, sparse files, multivolume archives or compressed streams. For planning use measured serialized bytes and separate limits for restored logical bytes, allocated storage, file counts and metadata.

## 4. Names, paths and traversal

### 4.1 Relative path model

Suppose `/home/learner/lab/data/a.txt` exists. When your current directory is the fresh lab root, `tar -cf archive.tar data` archives the relative `data/` subtree. Its member `data/a.txt` can be restored under a different directory. The archive file itself belongs beside, not inside, `data/`. Storing the output within the input can produce recursion, incomplete output, warnings or unnecessary risk. Never use a broad input such as `/`, a whole home directory, wildcards or unexamined mount trees for a beginner exercise.

Absolute source path handling: GNU tar normally strips leading `/` characters from archived names and emits a diagnostic in typical absolute-path creation; this does not mean every stored name is safe or short. Avoid relying on normalization. Use intentional relative member names and do not use `-P` (`--absolute-names`). GNU tar normally rejects dangerous parent-directory components during extraction; implementations differ and this is not a comprehensive defense against unsafe links, metadata, duplicate entries or crafted extensions. Reject all absolute paths and any `..` component regardless of reader protections. A literal name beginning with `-` can be an option hazard; quote shell arguments, use `--` before known operands and prefer explicitly named paths. Quoting prevents shell expansion but does not alone prevent tar from interpreting leading option syntax.

### 4.2 `-C` changes directory for subsequent file operations

`-C DIR` (`--directory=DIR`) changes tar's working context for relevant subsequent operands. It is position-sensitive during creation. The invoking shell's working directory does not change. Use explicit absolute paths for archive destinations when working across directories, and confirm the intended member prefix before use. When extracting, `-C restore` selects the destination context; it is not a sandbox and cannot make unknown members safe. Keep paths fixed and known. Avoid multiple directory changes or member transformations in this lesson.

| Illustrative command fragment (not a second lab) | Stored/restored path intention |
|---|---|
| `tar -cf archive.tar data` | Store `data/` and descendants from current directory |
| `tar -cf archive.tar -C data a.txt` | Store `a.txt`, not `data/a.txt` |
| `tar -tf archive.tar` | Print stored member names |
| `tar -xf archive.tar -C restore` | Restore member names relative to `restore` in this known lab |

Both archive names and member operands matter. `-f archive.tar` selects archive source/destination; it does not select an input directory. `-C` is not a file-matching filter. If archive name/member name is wrong, inspect the current directory and exact member list; do not retry with absolute-names or broad search.

### 4.3 Streams and exact member selection

`-f -` uses standard output for creation or standard input for listing/extraction. Conceptually `tar -cf - data` emits the binary archive stream, which should be redirected to an appropriate file or compressor, not displayed on a terminal. Listing writes textual representation to stdout and diagnostics generally to stderr. `-O` (`--to-stdout`) can extract a known regular member's payload without creating a filesystem object. It may concatenate payloads when multiple members match, so choose one exact known name and verify the output. Streaming saves an intermediate file but complicates retry, seek, complete validation and pipeline failure handling. Bash `pipefail` helps reveal producer failures; inspect each stage and avoid publishing a partial stream. No network streams or extraction pipelines from unknown sources in this lesson.

## 5. GNU tar command reference and behavior

Use exactly one primary operation. Traditional syntax such as `tar cf archive.tar data` exists, but the lesson uses dashed options or explicit long options. `-f` consumes its archive argument; avoid unclear option clusters and use `--file=...` when readability matters. `tar --version`, `tar --help` and local manuals establish which implementation is installed.

| Option | Purpose | Risk/qualification |
|---|---|---|
| `-c`, `--create` | Write a new archive from named objects | Can replace an existing archive; ensure new output; recursive directory capture by default |
| `-t`, `--list` | List member names | Does not restore files or establish payload authenticity |
| `-x`, `--extract` | Restore selected or all members | May modify filesystem and metadata; only trusted fresh destination |
| `-f ARCHIVE`, `--file=ARCHIVE` | Specify archive | Explicitly select regular fixture; no device, remote archive or default tape target |
| `-v`, `--verbose` | Show more detail (with list, type/mode, ownership, size, time, name) | Output formatting and quoting vary; not general machine-readable security data |
| `-C DIR` | Change directory context | Not containment; positional for input selection |
| `--format=ustar` | Choose creation format | Reject representation errors, do not silently truncate |
| `--blocking-factor=20` | Specify 20 × 512-byte records | Not a filesystem block size or compression setting |
| `--no-recursion` | Do not descend through named directories | Useful for exact selection; may omit intended descendants |
| `--one-file-system` | Restrict certain recursive traversal across filesystem boundaries | Not a general path-containment control; explicitly named inputs can be separate filesystems |
| `--numeric-owner` | Display/use numeric ownership as applicable | IDs can map differently on another system |
| `-O` | Output extracted payload to stdout | Exact known member only; multiple matches may concatenate |
| `-d`, `--compare` | Compare members to filesystem objects | Includes metadata as applicable; does not prove absent extra files |
| `--no-same-owner` | Do not restore archived ownership | New ownership and group governed by current context/parent |
| `--no-same-permissions` | Apply creation-mask behavior rather than exact archived permissions | Not a complete sanitizer; verify actual modes and inherited ACLs |
| `--no-acls`, `--no-xattrs`, `--no-selinux` | Disable GNU optional archive metadata restoration | Does not remove inherited destination ACLs or existing system policy |
| `-k`, `--keep-old-files` | Refuse replacing existing files | May fail partway, not transactional and not path-safety guarantee |
| `--no-overwrite-dir` | Preserve existing directory metadata | Existing directories are still not an approved restore target |
| `--sort=name` | Order recursive entries by name when creating | Stable ordering alone does not make an archive reproducible |
| `-S`, `--sparse` | Encode sparse file information where supported | Logical restored size may be large; not used in this lab |
| `-z`, `-j`, `-J`, `--zstd` | GNU integration with gzip, bzip2, xz, zstd | Compressor availability/format support varies; Lesson 20 owns execution |
| `-a`, `--auto-compress` | Select compression from suffix for creation | Suffix/implementation assumptions; prefer explicit format in automation |

Do not use `-P`, dereferencing links (`-h`), `--same-owner`, `-p`, `--overwrite`, `--recursive-unlink`, `--unlink-first`, `--remove-files`, `--ignore-failed-read`, external command hooks or automatic repair in the lab. Some of these are legitimate in specialist authorized workflows but violate this beginner scope. Do not place archive files in a world-writable path. Avoid `tar -x` without `-f` and explicit known destination. Clear inherited `TAR_OPTIONS` and `TAPE` in the private subshell; environment-controlled default options and untrusted executable search paths are risks. Use only trusted local executable installations.

### 5.1 Exit status and diagnostic interpretation

| GNU tar status | General interpretation | Required next action |
|---|---|---|
| 0 | Requested operation returned success | Independently verify expected inventory, bytes, metadata and intended scope |
| 1 | Differences with compare, or certain source changes during creation/update | Do not publish as exact source copy; investigate changing files and metadata |
| 2 | Fatal error | Stop, preserve evidence; output may be partial |
| Other | Child process failure, signal, wrapper status or other implementation-specific condition | Inspect actual command, stderr and installed manual |

The lab wraps tar in `timeout 10s` (proposed small-fixture bound); a timeout normally returns 124, and signal-related exits can differ. Treat every unexpected status as failure. A nonzero compare may report expected metadata differences; don't suppress warnings to make a backup appear successful. Even status 0 does not mean the source was a consistent application snapshot, that an archive is trusted, or that no extra destination files exist. The output name may remain after a failed create; never promote it to accepted storage without verification. Record command line, exit code, warnings, version, source/destination, expected and actual member set. Check each command before the next stage. A failed restore may leave a partial tree; keep it isolated and discard/recreate the dedicated destination only after inspection and authorization.

## 6. Metadata, object types and restoration policy

### 6.1 What a member can represent

| Type | Representation | Restoration implication |
|---|---|---|
| Regular file | Header and data bytes | Writes a file's contents and selected metadata |
| Directory | Header, children as separate members | Creates directory; directory modes/time may be finalized after children |
| Symbolic link | Header contains target string | Creates separate link object; target may be absent or outside restore tree |
| Hard link | Header references another archive member | Creates a shared underlying object; order, target and filesystem support matter |
| FIFO | Special entry | May create named pipe; reject in portable data bundle |
| Block/character device | Special entry including device numbers | Privileged/security-sensitive; reject |
| Socket | Often skipped or unsupported by archive writer | Runtime endpoint, not ordinary portable file; reject unexpected entry |
| Extended metadata/sparse record | Implementation/format-specific | Reader interpretation and restored resource usage require additional policy |

GNU tar normally stores a symlink itself, not the bytes reached through it. Dereferencing can expand scope, include outside content, repeat data or traverse cycles. GNU tar normally stores a hard-linked object once and represents subsequent links with link records; selection of individual members may depend on the linked member being restored as well. A restored hard link refers to an object on the destination filesystem, not the original source inode. A symbolic link target is interpreted at use time, often relative to its containing directory; an apparently safe member name does not prove its target safe. The lab archives two local link forms for inspection only; it does not extract them.

```text
Source: linkdata/a.txt --------> inode X (6 bytes)
        linkdata/hard.txt -----> inode X (same payload)
        linkdata/sym.txt -----> inode Y (stores "a.txt")

Tar:    [regular a.txt][6-byte payload + padding]
        [hard link hard.txt -> linkdata/a.txt]
        [symlink sym.txt -> a.txt]

Restoration model (documented; not performed in guided link exercise):
        destination a.txt + hard.txt -> new inode Z
        destination sym.txt -> separate symlink object
```

A directory and a file can share a string prefix without being related to one another. Repeated member names, type changes and link chains can interact during restoration; don't assume the first or last listed name is the one eventually used. Reject duplicate normalized paths, links and special entries in the simple portable-bundle policy. Reject unfamiliar extension semantics instead of guessing.

### 6.2 Metadata layers and policy

Ordinary archive metadata commonly includes owner/group IDs and names, mode and modification time. Some formats and options support higher timestamp resolution, ACLs, extended attributes, SELinux labels and sparse information. Not all metadata transfers by default; not all destination filesystems support it. Tar does not generally reproduce inode number, ctime, current open-file state, process state or complete application semantics. Restoring ownership requires authority, and numeric IDs can mean different principals on another system. Non-root restores normally use the restoring user and do not request archived ownership. Parent setgid directories and ACLs can alter group and permissions. Do not trust archived executable or set-ID bits, capabilities, labels, ownership or timestamps. Never elevate merely to reproduce metadata.

Worked example 2: a basic source file mode 0644 (`rw-r--r--`) with process umask 0077 yields ordinary masked mode `0644 & ~0077 = 0600` (nine permission bits), assuming simple DAC and no inherited ACL or special behavior. A directory mode 0755 similarly yields 0700. This is an illustrative expectation for the specific GNU extraction mode and fixture; the application and filesystem may finalize metadata differently. Check actual `stat` results and reject any unexpected permission or identity. `--no-same-permissions` is not proof of safe metadata. The lab intentionally excludes all special bits and named ACL requests. The archive and restore are private, but a private path is not a sandbox against the same user or concurrent processes.

| Use case | Metadata objective |
|---|---|
| Portable evaluation bundle | Preserve exact required bytes and structure; choose restrictive modes; avoid privileged metadata and links |
| Software release | Verify package provenance, intended executable bits and ownership via controlled deployer; not generic tar extraction |
| Filesystem backup | Define metadata coverage explicitly, including ACLs/extended attributes and independent restore testing; separate authorization |
| Cross-platform handoff | Limit names and types to supported semantics; verify case sensitivity, Unicode/name limits and permissions |

## 7. Verification, consistency and resource planning

### 7.1 Evidence layers

1. **Source admission:** identify exact directory, expected names/types and sizes. Confirm no other writer, no secret data or external mounts. A live changing source is not a snapshot; for databases and ML checkpoints obtain an application-consistent generation before archiving.
2. **Create and inspect:** explicit format and output, check status and stderr, list names and detailed types. For the fixed known fixture, compare names and types to the independently declared contract.
3. **Transfer integrity:** compute SHA-256 over archive bytes and compare against a trusted expected digest when transferring. A digest computed only after receipt proves nothing about origin; signed manifests or trusted channels are separate provenance controls. Archive-level digest and per-file digest serve different purposes.
4. **Restore:** use fresh empty private destination and ordinary user, avoid broad metadata restoration, inspect capacity. Never restore on top of production files. Treat extraction failure as incomplete state; do not deploy it.
5. **Independent verification:** compare actual restored tree including directories and types against expected set; inspect names, lengths, modes, UID/GID and link count; compare both known files byte-for-byte and against independently derived synthetic hashes. Recheck archive digest and source. Use application-specific validation for real artifacts. Record failures; never silently ignore them.

`tar -tvf` describes headers, not trusted data. It may skip payload via seeking and it does not provide a general cryptographic payload check. `tar -df` can compare archive members with source objects but may include expected metadata differences and does not enumerate all extra destination objects. `cmp` returns 0 for identical bytes, 1 for differences and >1 for trouble in GNU usage; SHA-256 digest comparison complements name/type verification. Lesson 22/23 provide deeper manifest and comparison treatment. Hashing a filename list alone does not hash file data; hashing a tar file alone does not verify restored content or correct extraction.

### 7.2 Worked example 3 — headroom

A 400 MiB compressed archive declares 2 GiB regular payload, with an estimated 10,000 member objects. Keeping the archive while restoring requires at least 400 + 2048 = 2448 MiB of logical file capacity before filesystem allocation, directory metadata, temporary files and free-space policy. An illustrative 25% margin on that sum gives 3060 MiB. It does not prove capacity sufficiency: sparse/shared extents, compression, filesystem metadata, quotas, inode limits and duplicate names can change allocation. Use a dedicated storage limit for unknown input, not only an initial `df` reading. A 2 GiB logical file can consume different allocated capacity depending on sparse support. A huge count of tiny entries can exhaust inodes even when byte headroom is ample.

Worked example 4 — transfer cost: a 2 GiB uncompressed bundle transmitted at ideal 20 MiB/s takes 2048/20 = 102.4 s. A 400 MiB compressed bundle takes 20 s at the same assumed rate, excluding compression/decompression time. Savings in transfer bytes = 1 − 400/2048 ≈ 80.47%. If compression plus decompression adds 90 seconds on the critical path, the compressed route would be about 110 s, slower than the raw transfer in this simplified sequential model. Choose based on measured end-to-end time, CPU/RAM, compatibility and egress/storage costs, not a universal compressor ranking.

### 7.3 Worked example 5 — full restore evidence

Suppose the contract names five regular files totaling 1,000 bytes. Four restored files match their trusted references and one is absent. The matched file fraction is 4/5 = 80%, but the correct acceptance outcome is **reject**. A count of five is also insufficient if one expected file is missing and one unexpected file was introduced. A complete set comparison plus per-file byte and metadata policy checks is required. An archive can be perfectly reproducible yet consistently contain the wrong files. Reproducibility requires deliberate ordering, timestamps, ownership, formats and stable input; it is not inherent in `--sort=name`.

## 8. Safe extraction and engineering judgment

### 8.1 Threat model and admission policy

Treat unknown input as a potential request to consume resources or modify objects, not as a harmless document. Extraction is a filesystem-writing operation. Even listing/parsing unknown files exercises a complex parser. The beginner lab does not accept outside archives. The following is a rejection checklist for later supervised assessment, not an implementation of a general safe extractor.

| Paper scenario (never build/extract in this lab) | Risk | Required decision under portable regular-file policy |
|---|---|---|
| Absolute member pathname | Intended write outside destination | Reject |
| Member with `..` path component | Parent traversal | Reject |
| Symlink to an external path; later member below link | Indirect traversal/aliasing | Reject all links |
| Hard-link target outside approved tree | Shared object modification or data exposure | Reject all links |
| Duplicate or case-fold-colliding name | Ambiguous overwrite and verification | Reject |
| Directory replaced by a file or link | Path conflict and order-dependent extraction | Reject |
| Device node, FIFO, socket or unknown type | Unexpected runtime behavior | Reject |
| Special executable mode, unapproved ACL/xattr or ownership | Security-policy change | Reject or require separate specialist metadata policy |
| Excessive member count, path depth or logical size | Inode, memory, CPU, disk or time exhaustion | Reject before extraction; enforce independent bounds |
| Control characters, unusual encoding or names confused by display | Misleading human inspection and parser differences | Reject unless explicitly supported under a precise name contract |

Do not parse a generic verbose tar listing using whitespace splitting, line counts or a regular expression for security. Member names can contain spaces, newlines and escape sequences; GNU tar may quote them, and PAX headers, duplicate names and reader behavior complicate parsing. The fixed ASCII fixture in §9 has a known path grammar and is self-generated with no competing writer; its exact textual checks are NOT an untrusted-archive validator. A later automated ingestion system needs a maintained format-aware library, strict normalized path and type allowlist, collision checks, secure directory-relative file creation without following links, complete resource limits, isolation, fail-closed behavior and independent test coverage. No single `tar` flag or command line provides all these guarantees. Do not try to implement general extraction security in beginner shell code.

### 8.2 Operational workflow for a later authorized team

```text
Obtain authorization + verified provenance + policy
    -> immutable local copy in dedicated isolated environment
    -> bounded inspection with supported parser (no production access)
    -> compare normalized names, types, size and metadata to explicit allowlist
    -> reject on unknown extension, unsafe path, link, collision or limit
    -> fresh empty destination under disposable unprivileged identity
    -> independently enforced disk/inode/CPU/RAM/time limits
    -> supported extraction with restrictive metadata policy
    -> verify complete output + content + policy + application acceptance
    -> separately approved promotion (not automatic execution)
```

No shared host mounts, host credentials, network or privileged capabilities in the inspection guest. Use a clean supported tool version, a read-only immutable copy of received input and a dedicated bounded write area; protect archive integrity between inspection and extraction (avoid time-of-check/time-of-use races). Do not use unknown archives even in a normal private home directory. An empty directory, `--keep-old-files`, `--no-same-owner`, `--no-same-permissions`, `--one-top-level` and default path checks are useful limited safeguards, not a substitute for validation and isolation. Set time/space limits on both parser and extraction. Reject and escalate on anomalies. A failed restore must not be exposed to the application. No broad cleanup or forced overwrites to resolve an unexpected member. Later Lesson 38 owns independent backups and recovery; a same-disk archive plus restore is a packaging exercise, not disaster recovery.

## 9. Guided practical investigation — trusted synthetic archive only

### 9.1 Plan and predict

The entire executable block below is one subshell. Read it first, consult installed help, and write down your predicted results for all eight checkpoints. It makes a fresh private directory beneath your authorized home; names, contents and archive member types are fixed by the code. Do not substitute paths, supplied archives, or real files. No package installation. Use an ordinary trusted local GNU tar implementation with the options documented above. If admission or a command fails, stop. Save the private fixture path/identity printed by the script in your local evidence (redact home path before sharing); inspect without executing content. The script deliberately does not recursively delete after errors. Only a successful run removes exact known names and empty directories. If interrupted, verify the original path and device/inode identity, ownership, known object types and scope before individually removing only the known synthetic entries. If anything is unexpected, retain isolated and ask the lab owner; do not run `rm -rf`. If interrupted, the fixed `tar.stderr` diagnostic file may remain; preserve it for review before removing that exact private file. No chmod of existing user files. All statements after admission modify only this fixture.

Expected (I, not universal output): `data/`, `data/a.txt`, `data/b.csv`; sizes 6 B and 14 B, plain USTAR archive 10,240 B; a requested nonexistent member returns a nonzero error; known archive restores exact names and bytes; source regular files 644 and source directory 755 inside the private root; restored regular file modes 600, directory mode 700; a separate trusted link archive reports types regular/hard/symbolic, no link restoration. The verification command outputs are intentionally compact. Full timestamp/owner listings are local evidence only. Output order may vary; exact names are sorted for the comparison. Use `set -euo pipefail` to stop on unexpected failure; the expected negative case is explicitly captured. The wrapper rejects any unexpected stderr output even if tar returns zero; the intentional missing-member test uses a separate diagnostic capture. GNU tar 1.35 rejects combining `--keep-old-files` with `--no-overwrite-dir`; retain the former and the fresh-destination rule. The `timeout` guard is an additional bound, not a complete resource-control mechanism.

```bash
(
  set -euo pipefail
  export LC_ALL=C
  unset TAR_OPTIONS TAPE
  umask 077
  fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
  pass() { printf 'PASS %s\n' "$*"; }
  tar_lab() {
    local rc=0
    [[ ! -e tar.stderr && ! -L tar.stderr ]] || fail 'diagnostic file exists'
    timeout 10s tar "$@" 2>tar.stderr || rc=$?
    if [[ -s tar.stderr ]]; then
      cat -- tar.stderr >&2
      (( rc != 0 )) || rc=1
    fi
    rm -- tar.stderr
    return "$rc"
  }
  digest() { sha256sum -- "$1" | cut -d ' ' -f1; }
  same_mode() { [[ $(stat -c '%a' -- "$1") == "$2" ]]; }
  identity() { stat -c '%d:%i' -- "$1"; }
  # 1 — admission (R) then private fixture (F)
  [[ $(id -u) != 0 ]] || fail 'non-root required'
  awk '/^Cap(Prm|Eff):/ {n++; if ($2 !~ /^0+$/) bad=1}
       END {exit !(n==2 && !bad)}' /proc/self/status || fail 'capability admission'
  for utility in tar timeout mktemp chmod mkdir stat df awk find sort cmp sha256sum cut grep ln readlink rm rmdir id cat; do
    command -v "$utility" >/dev/null || fail "missing utility: $utility"
  done
  version=$(tar --version)
  [[ $version == *'GNU tar'* ]] || fail 'GNU tar required'
  cd -- "$HOME"
  [[ -d . && -O . ]] || fail 'authorized home required'
  free_k=$(df -Pk . | awk 'NR==2 {print $4}')
  free_i=$(df -Pi . | awk 'NR==2 {print $4}')
  [[ $free_k =~ ^[0-9]+$ && $free_i =~ ^[0-9]+$ ]] || fail 'unknown headroom'
  (( free_k >= 16384 && free_i >= 100 )) || fail 'insufficient headroom'
  lab=$(mktemp -d -- "$PWD/tar-lab.XXXXXXXX")
  chmod 00700 -- "$lab"
  [[ -d $lab && ! -L $lab && -O $lab ]] && same_mode "$lab" 700 || fail 'private directory'
  lab_id=$(identity "$lab")
  printf 'Private fixture (keep locally): %s ; identity %s\n' "$lab" "$lab_id"
  cd -- "$lab"
  mkdir -- data restore linkdata
  chmod 00755 -- data
  chmod 00700 -- restore linkdata
  same_mode data 755 || fail 'source directory mode'
  for d in restore linkdata; do same_mode "$d" 700 || fail 'directory mode'; done
  printf '%s\n' "${version%%$'\n'*}"
  pass '1 environment and fixture'

  # 2 — controlled source contents and expected contract (F/R)
  printf 'alpha\n' > data/a.txt
  printf 'id,score\n1,42\n' > data/b.csv
  chmod 0644 -- data/a.txt data/b.csv
  for f in data/a.txt data/b.csv; do same_mode "$f" 644 || fail 'source mode'; done
  source_gid=$(stat -c '%g' -- data/a.txt)
  [[ $(stat -c '%g' -- data/b.csv) == "$source_gid" ]] || fail 'source group mismatch'
  [[ $(stat -c '%s' data/a.txt) == 6 && $(stat -c '%s' data/b.csv) == 14 ]] || fail 'source size'
  expected_names=$'data/\ndata/a.txt\ndata/b.csv'
  expected_tree=$'d data\nf data/a.txt\nf data/b.csv'
  [[ $(find data -printf '%y %p\n' | sort) == "$expected_tree" ]] || fail 'source inventory'
  a_hash=$(printf 'alpha\n' | sha256sum | cut -d ' ' -f1)
  b_hash=$(printf 'id,score\n1,42\n' | sha256sum | cut -d ' ' -f1)
  [[ $(digest data/a.txt) == "$a_hash" && $(digest data/b.csv) == "$b_hash" ]] || fail 'source bytes'
  source_a_id=$(identity data/a.txt); source_b_id=$(identity data/b.csv)
  pass '2 source inventory and independent expected hashes'

  # 3 — create and measure uncompressed archive (F)
  [[ ! -e archive.tar && ! -L archive.tar ]] || fail 'archive already exists'
  tar_lab --format=ustar --blocking-factor=20 -cf archive.tar -- data
  [[ -f archive.tar && ! -L archive.tar && -O archive.tar ]] || fail 'archive type/owner'
  same_mode archive.tar 600 || fail 'archive mode'
  archive_id=$(identity archive.tar); archive_hash=$(digest archive.tar)
  archive_size=$(stat -c '%s' archive.tar)
  [[ $archive_size == 10240 ]] || fail 'unexpected fixed-format size; inspect installed tool'
  printf 'Payload bytes=20, archive bytes=%s\n' "$archive_size"
  pass '3 archive creation and record accounting'

  # 4 — inspect names, types and expected negative query (R)
  names=$(tar_lab -tf archive.tar | sort)
  [[ $names == "$expected_names" ]] || fail 'member name contract'
  detailed=$(tar_lab --numeric-owner -tvf archive.tar)
  types=$(printf '%s\n' "$detailed" | awk '{print substr($1,1,1)}' | sort)
  [[ $types == $'-\n-\nd' ]] || fail 'unexpected member type'
  printf '%s\n' "$names"
  # Safe negative test: list a nonexistent member of our own archive; no extraction.
  missing_rc=0
  missing_diag=$(timeout 10s tar -tf archive.tar -- data/missing.txt 2>&1) || missing_rc=$?
  [[ $missing_rc == 2 && $missing_diag == *'Not found in archive'* ]] || fail 'unexpected missing-member diagnostic'
  printf 'Missing member status=%s\n' "$missing_rc"
  pass '4 member inspection and negative query'

  # 5 — restore only the known archive into the fresh empty directory (F)
  [[ $(identity archive.tar) == "$archive_id" && $(digest archive.tar) == "$archive_hash" ]] || fail 'archive changed'
  [[ -d restore && ! -L restore && -O restore ]] && same_mode restore 700 || fail 'restore directory'
  [[ -z $(find restore -mindepth 1 -printf '%p') ]] || fail 'destination not empty'
  tar_lab --extract --file=archive.tar --directory=restore \
    --no-same-owner --no-same-permissions --no-acls --no-xattrs --no-selinux \
    --keep-old-files
  actual_tree=$(cd restore && find . -mindepth 1 -printf '%y %P\n' | sort)
  [[ $actual_tree == "$expected_tree" ]] || fail 'restored inventory'
  same_mode restore/data 700 || fail 'restored directory mode'
  for f in restore/data/a.txt restore/data/b.csv; do
    [[ -f $f && ! -L $f && -O $f && $(stat -c '%h' -- "$f") == 1 ]] || fail 'restored object policy'
    same_mode "$f" 600 || fail 'restored file mode'
    [[ $(stat -c '%g' -- "$f") == "$source_gid" ]] || fail 'unexpected restored group in this fixture'
  done
  printf 'Source modes: 644/755; restored: 600/700; fixture group matched\n'
  pass '5 controlled fresh-directory restoration'

  # 6 — independent bytes and metadata, plus a single-member stdout preview (R/F)
  cmp -- data/a.txt restore/data/a.txt
  cmp -- data/b.csv restore/data/b.csv
  [[ $(digest restore/data/a.txt) == "$a_hash" && $(digest restore/data/b.csv) == "$b_hash" ]] || fail 'restore hash mismatch'
  [[ $(identity restore/data/a.txt) != "$source_a_id" && $(identity restore/data/b.csv) != "$source_b_id" ]] || fail 'expected distinct file objects'
  tar_lab -xOf archive.tar -- data/a.txt > preview.txt
  cmp -- data/a.txt preview.txt
  same_mode preview.txt 600 || fail 'preview mode'
  [[ $(digest archive.tar) == "$archive_hash" && $(identity archive.tar) == "$archive_id" ]] || fail 'archive changed during restore'
  printf 'Verified restored payload bytes=%s\n' "$(( $(stat -c '%s' restore/data/a.txt) + $(stat -c '%s' restore/data/b.csv) ))"
  pass '6 bytes, hashes, identity and stdout preview'

  # 7 — trusted link archive, listing only; never restore this archive (F/R)
  printf 'alpha\n' > linkdata/a.txt
  ln -- linkdata/a.txt linkdata/hard.txt
  ln -s -- a.txt linkdata/sym.txt
  [[ $(identity linkdata/a.txt) == "$(identity linkdata/hard.txt)" && $(readlink -- linkdata/sym.txt) == a.txt ]] || fail 'link fixture'
  [[ ! -e links.tar && ! -L links.tar ]] || fail 'link archive exists'
  tar_lab --format=ustar --blocking-factor=20 -cf links.tar -- linkdata/a.txt linkdata/hard.txt linkdata/sym.txt
  [[ $(tar_lab -tf links.tar) == $'linkdata/a.txt\nlinkdata/hard.txt\nlinkdata/sym.txt' ]] || fail 'link member names'
  link_detail=$(tar_lab --numeric-owner -tvf links.tar)
  link_types=$(printf '%s\n' "$link_detail" | awk '{print substr($1,1,1)}' | sort)
  [[ $link_types == $'-\nh\nl' ]] || fail 'link member types'
  [[ $link_detail == *'link to linkdata/a.txt'* && $link_detail == *'-> a.txt'* ]] || fail 'link targets in listing'
  printf 'Link member types: regular, hard link, symbolic link (inspection only)\n'
  pass '7 link member semantics'

  # 8 — verify scope and guarded cleanup (F)
  [[ $(identity .) == "$lab_id" && $(identity "$lab") == "$lab_id" && ! -L $lab && -O $lab ]] || fail 'fixture identity changed'
  same_mode "$lab" 700 || fail 'fixture permissions changed'
  expected_all=$'d data\nd linkdata\nd restore\nd restore/data\nf archive.tar\nf data/a.txt\nf data/b.csv\nf linkdata/a.txt\nf linkdata/hard.txt\nf links.tar\nf preview.txt\nf restore/data/a.txt\nf restore/data/b.csv\nl linkdata/sym.txt'
  [[ $(find . -mindepth 1 -printf '%y %P\n' | sort) == "$expected_all" ]] || fail 'unexpected cleanup inventory'
  [[ $(identity data/a.txt) == "$source_a_id" && $(identity data/b.csv) == "$source_b_id" ]] || fail 'source identity changed'
  [[ $(digest data/a.txt) == "$a_hash" && $(digest data/b.csv) == "$b_hash" && $(digest archive.tar) == "$archive_hash" && $(identity archive.tar) == "$archive_id" ]] || fail 'source or archive changed'
  for d in data restore restore/data linkdata; do
    [[ -d $d && ! -L $d && -O $d ]] || fail 'unexpected directory ownership/type'
  done
  for f in archive.tar links.tar preview.txt data/a.txt data/b.csv restore/data/a.txt restore/data/b.csv; do
    [[ -f $f && ! -L $f && -O $f && $(stat -c '%h' -- "$f") == 1 ]] || fail 'unexpected file ownership/type/link count'
  done
  [[ -f linkdata/a.txt && -f linkdata/hard.txt && ! -L linkdata/a.txt && ! -L linkdata/hard.txt && -O linkdata/a.txt && -O linkdata/hard.txt && $(identity linkdata/a.txt) == "$(identity linkdata/hard.txt)" && $(stat -c '%h' linkdata/a.txt) == 2 && -L linkdata/sym.txt && $(readlink -- linkdata/sym.txt) == a.txt ]] || fail 'unexpected link fixture'
  rm -- linkdata/sym.txt linkdata/hard.txt linkdata/a.txt
  rm -- archive.tar links.tar preview.txt data/a.txt data/b.csv restore/data/a.txt restore/data/b.csv
  rmdir -- restore/data restore data linkdata
  cd -- "$HOME"
  [[ $(identity "$lab") == "$lab_id" && -d $lab && ! -L $lab && -O $lab ]] || fail 'cleanup root identity'
  rmdir -- "$lab"
  [[ ! -e $lab && ! -L $lab ]] || fail 'cleanup incomplete'
  pass '8 guarded cleanup and absence'
)
```

### 9.2 Interpret each checkpoint

| Checkpoint | Input, predicted output and reason | Independent evidence and common failure |
|---|---|---|
| 1 | Non-root Bash, required utilities, local home, private 0700 directory | Inspect version, UID/capability and headroom admission; missing tool or unsupported filesystem → stop, do not install or elevate |
| 2 | Two fixed payloads and one directory | Compare exact type/name contract and hashes generated from literal expected bytes, not just the source files |
| 3 | USTAR with 20-block record | 10,240 bytes in this controlled format; unexpected size or warning → inspect format and reject candidate |
| 4 | Listing plus detailed member types | Three names, two regular files and one directory; missing-member status 2 and explicit diagnostic; inspect raw output locally for unexpected warnings |
| 5 | Own immutable candidate and empty restore root | Compare whole tree, check regular-file type, single links, ownership, expected fixture group and restrictive modes; do not retry with overwrite |
| 6 | Original source, expected literals, restored files and single known member | Byte equality, expected digest equality, distinct inode identity; stdout extraction produces payload only; archive unchanged |
| 7 | Trusted local link fixture | Hard link shares inode, symbolic link contains target string; detailed listing shows `h` and `l`; no extraction |
| 8 | Exact expected synthetic tree | Check root identity, name/type set, file ownership and link counts, source/archive integrity; remove only named files then empty directories |

The expected tree and verbose-type checks are intentionally restricted to the literal synthetic names. Do not adapt them as a validator for arbitrary tar files. The lab checks owner, fixture group and modes, not full ACL/xattr equivalence or every possible metadata attribute. No concurrent writer, link traversal, malicious input, compressed extraction, filesystem snapshot or independent backup test occurs. A local result is not proof of another platform's behavior. For a failed checkpoint, record the actual command and diagnostic, stop, and verify the fixture scope before any cleanup. Avoid collecting real archive contents, credentials, account names or private home paths in submitted evidence.

### 9.3 Optional authorized VM extension (P)

Only after the VM safety gate and later backup prerequisite have been met: repeat the same trusted regular-file exercise on a second supported filesystem and GNU tar version. Use a small dedicated guest disk with independently enforced limits and no host mounts. Compare modes, timestamps, restored data, block allocation and format support. For a separate trusted link-preservation demonstration, a supervisor may design a private same-tree local link fixture with all targets known and contained, compare inode pairs and symlink strings after restoration, and clean up under the same identity. Do not use a root shell or real system metadata. This is an optional verification scenario, not authorization to extract unknown archives or restore capabilities. Record P until executed. Full backup and restore policy belongs to Lesson 38 and Lab 04.

## 10. Troubleshooting, compatibility and engineering applications

| Symptom | Evidence to obtain | Safe response |
|---|---|---|
| `Cannot open` / permission denied | Correct archive path, identity, parent search and read permission, exact diagnostics | Stop and use authorized synthetic fixture, not `sudo` |
| File changed during creation | Source workload state, timestamps/status, explicit change warnings | Capture a stable application generation; rebuild to a new candidate |
| Unexpected member prefix | Creation working directory, `-C` position and stored names | Recreate the archive with deliberate relative paths; do not strip components blindly |
| Unexpected archive size | Format, header extensions, block factor, sparse awareness and logical payload | Recompute assumptions; distinguish bytes vs allocation and compression |
| Unknown format / compressor missing | `tar --version`, installed help and actual known format | Use matching supported reader; do not rename to force interpretation or install unapproved software |
| Unexpected EOF / checksum error | Trusted expected digest, actual size, transfer completion, diagnostic | Quarantine/reject candidate and reacquire from trusted origin; no permissive repair |
| Missing member | Exact stored names and requested path | Correct known selection; do not widen to unsafe wildcard |
| File exists / partial extraction | Fresh destination admission, listing, exit status, unexpected object identity | Stop; preserve evidence and create a new approved private destination |
| Different restored mode/owner | umask, parent GID/default ACL, archived mode, extraction flags and FS policy | Verify explicit intended policy; do not automatically restore elevated metadata |
| Capacity/inode failure | `df -Pk`, `df -Pi`, expected size/count and limits | Reject partial restore; plan a sufficiently bounded separate storage target |
| Bytes match but application fails | Schema/model version, dependencies, configuration, snapshot consistency | Require domain-specific validation; don't claim successful deployment |

GNU tar, bsdtar/libarchive and BusyBox tar differ in flags, quoting, default format, metadata support, diagnostics and safety behavior. Use local version-specific documentation. Debian/Ubuntu/RHEL/Fedora commonly provide GNU tar; minimal containers may not. WSL Linux-native storage generally supports Linux filesystem semantics more directly than Windows-mounted paths; Windows filename rules and metadata mapping differ. On NFS or other remote stores, permissions, consistency and concurrent writers require explicit validation. In a cloud VM, snapshots and object-storage uploads have distinct consistency and durability contracts. A sandbox overlay test doesn't prove behavior on native ext4, XFS, Btrfs, remote or Windows-backed storage. No package installation or real cloud resource required.

### Engineering applications and trade-offs

| Discipline | Example | Design consequence |
|---|---|---|
| Software engineering | Build artifact or source release | Stable inputs, explicit member prefix, provenance, reproducible metadata policy |
| Data engineering | Schema + sample partitions + manifest | Avoid unbounded extraction, verify schema and expected partition inventory |
| DevOps / SRE | Controlled diagnostic bundle | Redact secrets, limit size, retention and authorized readership; never archive entire system indiscriminately |
| Platform engineering | Artifact ingestion worker | Isolate parser, constrain resources, verify allowlist and safely promote immutable outputs |
| ML/MLOps | Portable experiment bundle | Capture config, data/version identifiers, metrics and small validated samples; do not blindly load pickle/model code |
| Generative AI / AI infrastructure | Evaluation artifacts and model manifests | Separate large weights from metadata where beneficial; verify provenance and framework compatibility; never execute unknown contents |
| Backend / distributed systems | Application-consistent export | Coordinate snapshot boundaries, publication acknowledgement and recoverability separately |

Tar is good for serial packaging and preserving tree structure; random access and per-file update can be less convenient, especially with compressed streams. Compression trades CPU/memory for transfer and storage savings. Duplicating input, archive and restored output costs capacity; manifest and restoration tests cost I/O but increase confidence. Preserving every source attribute may conflict with portability or security. Restore only according to purpose, not every available flag. A complete tar stream may still omit changing files or essential dependencies; an independent backup requires separate failure-domain planning, retention and recovery tests.

## 11. Independent practice — submit predictions and evidence before requesting solutions

Use only new private synthetic inputs, ordinary user, approved local filesystem, limits from §2 and exact known cleanup. Do not reuse the guided code as a black box. No actual hostile archive creation or extraction. If a utility is missing, label P. The following tasks intentionally omit solutions.

1. Draw a tar archive stream for one directory, three small regular files and the end marker. Explain the separation between names, headers and payloads.
2. Calculate the record-padded uncompressed size for a directory and files of 0, 512, 513 and 1,025 bytes, assuming basic headers and 20-block records. State every assumption.
3. Predict member names for a relative-directory archive versus an explicit `-C` and individual-member archive. Demonstrate with two known small files in a fresh fixture.
4. Create a trusted archive of two synthetic text files; record format, total size, member list and detailed types. Explain why the archive must be outside the source tree.
5. Inspect a known local symbolic link and a hard link, package them for listing only, and explain how their headers differ. Do not extract the link archive.
6. Given a source file mode 0664, a directory mode 0775 and a mask of 0027, calculate ordinary masked modes and list assumptions about ACLs and policy. Verify a trusted regular-file restore with an appropriately restrictive parent.
7. Independently restore your regular-file archive into a newly created empty private directory. Verify every expected name, type, content hash, byte comparison, owner and mode. Record any mismatches rather than weakening policy.
8. Select a single exact known member to stdout and compare it with the original. Explain why multiple matches or an unknown stream would be different.
9. On paper, classify six unsafe member scenarios from §8.1, including an absolute name, parent component, link, special object, duplicate and excessive logical size. For each, explain why a simple list or `-C` is insufficient.
10. Model resource headroom for an archive and full restore with explicit byte and inode budgets; include temporary file and allocation assumptions. Explain how an independent limit differs from capacity observation.
11. Produce a failure-handling runbook for source changes, missing member, nonzero exit, permission denial, or digest mismatch. No destructive tests; reproduce only a safe missing-member list query on your own archive.
12. Explain why a SHA-256 match with an untrusted supplied digest does not prove origin; why a byte-identical archive does not prove a complete application snapshot; and why a local restore is not disaster recovery.
13. Design a portable experiment bundle contract for a future ML project: required paths/types, allowed metadata, resource ceilings, version fields, verification, promotion and recovery plan. No actual model files or code execution needed.

## 12. Evidence record, mastery gate and curriculum handoff

Use the following template for each guided and independent practical task. Separate D/I/S/E/P clearly. Record real failures; do not invent command output, elapsed time or hashes. Redact private paths and account names. Evidence belongs in learner notes, not source lesson edits.

| Evidence field | Learner entry |
|---|---|
| Environment, versions, filesystem, authority | |
| Task ID, evidence class, safety class | |
| Intended source and archive format, expected name/type contract | |
| Expected bytes, record padding and headroom assumptions | |
| Command, predicted status/output and actual status/diagnostic | |
| Actual stored member inventory and verified restored inventory | |
| Expected vs actual digest, `cmp` status, mode/owner checks | |
| Unexpected warnings, limitations, rejected candidates | |
| Cleanup identity and absence verification, or pending recovery | |
| Explanation of mechanism and engineering trade-off | |

Proposed 20-point mastery rubric (not an industry certification): concepts and stream layout 4; path and option semantics 4; safe admission and rejection judgment 4; independent complete restore verification 6; engineering reasoning and honest evidence 2. Target at least 16/20, **and all safety-critical checks must pass**. Automatic non-pass: extracting unknown/unadmitted input, using root, writing outside fixture, approving unknown members or links, overwriting an existing tree, treating listing/status alone as verification, bypassing failed checks, or fabricating evidence. If tool/environment limitation prevents independent creation and restore, the practical mastery gate remains P, not a failure of theoretical understanding. Retry only in a compatible authorized environment. Explain the process without notes and defend why compression, archive integrity, authenticity, application consistency and recoverability are different.

**Downstream navigation:** [Lesson 20 — compression utilities](20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) builds on the tar stream; [Lesson 21 — ZIP](21-zip-unzip-and-archive-integrity.md) compares archive formats; [Lesson 22 — checksums](22-sha256sum-sha512sum-and-checksum-verification.md) formalizes trusted manifests; [Lesson 23 — comparisons](23-cmp-diff-and-file-integrity-comparison.md) expands byte and textual verification; [Lab 04 — archive checksum and restore verification](../Labs/04-archive-checksum-and-restore-verification.md) integrates the skills; [Lesson 38 — backups](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) establishes independent backup and recovery; [Project 03 — verified dataset backup and disaster recovery](../Projects/03-verified-dataset-backup-and-disaster-recovery-drill.md) applies them. Future links identify scheduled files and do not imply they have already been authored.

Do not advance to independent backup administration based only on completing this lesson. The next scheduled lesson is 20, compression and decompression. Learner mastery depends on your actual evidence and review.
