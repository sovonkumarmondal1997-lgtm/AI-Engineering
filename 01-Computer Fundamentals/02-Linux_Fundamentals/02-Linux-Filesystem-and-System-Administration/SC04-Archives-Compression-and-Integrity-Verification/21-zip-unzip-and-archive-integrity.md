# 21 — ZIP, unzip and archive integrity

> **Curriculum:** `01-Computer Fundamentals/` → `02-Linux_Fundamentals/` → `02-Linux-Filesystem-and-System-Administration/` → `SC04-Archives-Compression-and-Integrity-Verification/`
>
> **Scheduled file:** 21/70. **Original lesson:** 21. **Type:** theory, guided practical investigation and independent assessment. **Suggested study time:** 3–4 hours (planning estimate, not a mastery criterion).
>
> **Evidence convention:** D = documented behavior; I = illustrative model; S = simulation; E = executed observation; P = pending live verification. Predictions are not observations. Record your own evidence before claiming mastery.

## 1. Purpose and learning outcomes

A software release, small dataset, evaluation report or model-delivery bundle often contains several related files. ZIP packages those files into a single portable archive, with individually encoded members and an index describing them. It is useful for exchanging artifacts across operating systems. But opening a ZIP, obtaining a successful integrity test and recovering exactly the intended artifact are three different achievements. This lesson builds on tar packaging and lossless compression without repeating their entire theory. It prepares you for cryptographic checksum manifests, file comparison and verified backups.

After completing the lesson, you should independently be able to:

- Explain the ZIP member, local header, central directory, end record, compression method and per-member CRC.
- Create a new ZIP from explicitly selected files, list members, inspect their metadata and test the complete archive.
- Distinguish stored and compressed members, calculate payload savings and total archive overhead, and explain ZIP64 awareness.
- Choose between ZIP, a compressed tar archive and a single-file compressed stream based on recipient compatibility and metadata needs.
- Validate member names, types, sizes and uniqueness against an explicit expected inventory before extracting a known local archive.
- Extract into a fresh private directory without overwriting existing files, then verify all expected bytes, hashes, object types and metadata.
- Diagnose damaged, truncated, encrypted or unsupported archives without treating partial output as success.
- Explain why CRC, hashes, signatures, encryption and recoverability answer different questions.
- Identify archive traversal, links, name collisions, resource exhaustion and unsafe publication risks; explain when stronger isolation and specialist tools are required.

## 2. Prerequisites, progression and safe admission

| Upstream knowledge | Apply it here |
|---|---|
| Stage 1 overview and Module 01 command line | Quoting, exit status, stdin/stdout/stderr, environment variables, safe file operations and subshells |
| [Lesson 03 — objects and links](../SC01-Filesystem-Architecture-and-File-Search/03-file-types-inodes-links-and-directory-entries.md) | Distinguish names, regular files, symlinks and inode identity |
| [Lesson 11 — find](../SC01-Filesystem-Architecture-and-File-Search/11-find-by-name-type-size-time-owner-and-permissions.md) | Bound inventory to a known directory |
| [Lesson 06 — ownership](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Inspect owner/group and mode |
| [Lesson 07 — umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md) | Creation mask is not a universal restoration policy |
| [Lesson 10 — least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Ordinary account; never elevate merely to unpack files |
| [Lesson 13 — capacity](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Logical bytes, allocated bytes, inodes and headroom |
| [Lesson 18 — durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) | Successful creation is not crash-safe publication |
| [Lesson 19 — tar](19-tar-archive-creation-listing-and-safe-extraction.md) | Reuse archive trust, member admission and safe destination concepts |
| [Lesson 20 — compression](20-gzip-gunzip-zcat-bzip2-xz-and-zstd.md) | Reuse lossless reconstruction and compression ratios |

**Study order:** Read §§3–8, predict the sizes and statuses, consult `man zip`, `man unzip` and `man zipinfo` (if installed), run the single guided block in §9, compare predictions with observed evidence, and attempt §11 without copying the guided procedure. If you cannot explain the difference between a path, an inode and a byte sequence, revisit Lesson 03 before extracting anything.

**Safety classes:** R = observation; F = bounded writes to private synthetic fixtures; V = authorized disposable VM; H = high-impact action, excluded. All guided writes are F. No external ZIPs, real customer data, credentials, executable members, link extraction, privileged operations, package installation, encryption or resource-exhaustion experiments are required. Use only the exact known synthetic inputs created by the lab. Damaged copies are tested, not extracted.

Admission: a trusted GNU/Linux environment with Bash, Info-ZIP `zip`, `unzip`, `zipinfo`, GNU core utilities and `/usr/bin/python3` (standard library only). The supplied Python snippets inspect this known archive and produce controlled corruption; you need not have learned Python yet. Read their explanations; do not turn them into a general archive security service. If Python or another tool is missing, record P and use the supplied example observations for theory. No installations are authorized by this lesson. Use an independently authorized local home with no competing writers or shared production paths. A private directory with mode 0700 is necessary but is not protection against an administrator or another process running as your own UID.

Proposed lab admission: 32 MiB free, 100 free inodes, 256 MiB per-process virtual address space, no effective/permitted capabilities, 1 MiB maximum regular output file size (Bash `ulimit -f 1024` in ordinary non-POSIX Bash), ten-second time limit on each archive/inspection helper, zero core dump size. These limits are instructional guards, not universal standards. They do not bound aggregate storage, number of children, aggregate memory or all CPU consumption. No hostile archive may be supplied even if limits are enabled. Use trusted binaries and verify that your home filesystem and account are authorized for this activity. If unavailable, stop and record P; do not relax controls to force a pass.

## 3. ZIP fundamentals and internal architecture

### 3.1 What ZIP does

A ZIP file is a container for a collection of named members. A member can be a regular file, an explicit directory record, or another object represented according to the originating implementation's metadata conventions. Each ordinary file can be stored without compression or encoded with a method identified by a numeric method code. For most interoperable small ZIPs, use method 0 (stored) or method 8 (DEFLATE). An extension is only a filename convention: `.zip` does not establish the format or validity. ZIP is not gzip. Even when ZIP and gzip both use DEFLATE, their outer structures and access patterns differ.

| Format | Packaging / encoding model | Typical decision |
|---|---|---|
| ZIP | Separate named entries; index near the end; individual method and CRC | Exchange a small, portable multi-file bundle |
| gzip | Encoded byte stream, possibly multiple concatenated gzip members | Compress a single file or stream |
| tar | Sequential archive of filesystem objects, normally not compressed by itself | Package directory trees with Unix metadata awareness |
| tar.gz | gzip-encoded tar byte stream | Transfer Unix-oriented tree with one compression stream |

ZIP can allow a seekable reader to select a member without decompressing every preceding member. This does not mean every ZIP is seekable from every transport or that all readers can stream arbitrary ZIP features. Compressed tar is normally a sequential decoding workflow. ZIP generally cannot exploit repeated text across independently compressed entries in the way a whole-stream compressor can exploit nearby repeated text in a tar stream. Results depend on content, order, window and codec. Do not infer a universal size winner.

### 3.2 The basic on-disk layout

```text
Start of ordinary single-volume ZIP
  + local header A (method, flags, lengths, name, extra fields)
  + stored/compressed bytes A
  + optional data descriptor A
  + local header B
  + stored/compressed bytes B
  + optional data descriptor B
  ...
  + central directory record A (metadata, offsets)
  + central directory record B
  ...
  + optional ZIP64 structures
  + end-of-central-directory record (EOCD, optional comment)
End of ZIP
```

The local header introduces an entry. The central directory acts as the archive's index and holds further information including external attributes and local-header offsets. In ordinary seekable ZIP files, a reader finds the EOCD near the end, locates the central directory, selects an entry and seeks to the corresponding local header and data. Data descriptors permit a writer to finalize sizes and CRC after writing the data, particularly when it cannot seek back. ZIP64 extends fields whose ordinary 16-bit or 32-bit sizes/offsets/counts are insufficient; it can also be used for smaller archives. Split, encrypted, signed, self-extracting and other extended archives can add records and compatibility constraints. Do not execute a self-extracting program just because it contains a ZIP.

| Structure | Minimum fixed length in basic ZIP | Recognizable signature bytes (hex) |
|---|---:|---|
| Local file header | 30 | `50 4b 03 04` |
| Central directory file header | 46 | `50 4b 01 02` |
| EOCD | 22 | `50 4b 05 06` |

Name, extra and comment fields extend those lengths. A signature alone is not proof of a valid archive; bytes matching these patterns can appear in a payload. The basic integer fields are little-endian: a two-byte length `0a 00` represents 10, not 2560. The lesson does not build a full parser. The lab's small helper reads fixed fields only from a self-created, unencrypted, store-only ZIP with verified known layout to make a damaged test copy.

### 3.3 Integrity and I/O path

```text
source files -> open/read (kernel VFS permission checks)
             -> per-member encoder + CRC calculation
             -> ZIP records + index -> buffered filesystem writes
             -> archive close and independently verified publication

archive -> index parser -> member decoder -> reconstructed bytes + CRC check
       -> optional extraction into destination tree
       -> independent inventory + byte/hash + mode verification
```

Creating an archive needs source read/traversal permission and destination write/search permission. Listing needs archive read access; it generally consults metadata, without decoding all file data. Testing must decode the selected members to evaluate their checks; it does not need to recreate their directory tree. Extraction needs additional destination filesystem access and can create or change directory entries, metadata and data. Kernel permissions and other security controls still apply. An output archive is an ordinary file and therefore subject to the buffering and durability distinctions from Lesson 18. CRC does not validate durability.

### 3.4 Worked example 1 — classic field widths

A 32-bit unsigned field represents values 0 through `2^32 - 1 = 4,294,967,295`. That is one byte below 4 GiB. A 16-bit field represents 0 through 65,535. ZIP uses maximum values as sentinel markers in relevant fields for ZIP64 extensions, so do not interpret every maximum as an ordinary valid count/size without checking the format. A dataset with tens of thousands of files or an archive of multi-GiB model shards may require ZIP64 for offsets, entry count or individual sizes. Check the actual producer and consumer support. No large archive is constructed in this lesson.

## 4. Creating archives with Info-ZIP `zip`

### 4.1 Syntax and operands

The general form is `zip [options] ARCHIVE INPUT...`. The first non-option archive operand names the output ZIP; remaining arguments select source paths. Use a working directory that makes the member names predictable. A new archive is created if absent; an existing archive is commonly updated, not automatically replaced with an exact snapshot. Unselected old members can remain. Therefore an artifact build should use a fresh output name and compare the complete inventory before publication. An existing destination is not a harmless default.

In the guided fixture, `data/a.txt` and `data/b.csv` are two known regular files, both directly below `data`. `zip -MM bundle.zip data/a.txt data/b.csv` requests exactly these members, with matching/input-read errors treated as failures. No explicit directory member is required to represent their relative names. The extractor creates necessary parents. Do not pass arbitrary globs from untrusted text; shell globbing can expand differently from ZIP member selection. Quote names at the shell boundary and use a safe working directory. For names beginning with `-`, avoid ambiguous operands by selecting an explicit relative path such as `./name` where the implementation supports it; this lab uses fixed ordinary ASCII names only.

| Option | Behavior / trade-off |
|---|---|
| `-0` | Store entries without compressing data; useful for a controlled format comparison |
| `-1` … `-9` | Choose Info-ZIP compression effort; actual savings vary; it can store data if compression is not useful |
| `-r` | Recursively select a directory tree; scope and link behavior must be checked first |
| `-x PATTERN` | Exclude names matched by the archiver; quote patterns to prevent premature shell expansion |
| `-MM` | Fail if required input patterns do not match or files cannot be read |
| `-X` | Omit many extra metadata fields; Unicode/ZIP64 exceptions remain possible; not a confidentiality scrub |
| `-q` | Reduce normal messages; not a substitute for status and warning inspection |
| `-T` | Test the resulting archive via the applicable tester; not proof of exact intended membership |
| `-y` | On supporting Unix builds, store symlinks as links instead of their referents; not appropriate for the ordinary-file lab |
| `-m` | Move rather than preserve inputs; deletes original files after archive creation as documented. Excluded |

A ZIP command with `-9` need not compress every member. A very short input may remain stored. Creating ZIPs also reads source content over time: an actively changing directory can yield an internally readable but logically inconsistent artifact. Use a quiescent synthetic source or an application-consistent snapshot under an authorized workflow. Keep output outside the source scope; recursive packaging can inadvertently include previous releases, secrets, caches or another archive. No destructive source deletion or archive update is used here.

### 4.2 Configuration and exit status

There is no mandatory system configuration file for these simple commands. Installed features and environment option variables can modify behavior. Info-ZIP uses variables such as `ZIPOPT`, `UNZIP`, `UNZIPOPT`, `ZIPINFO` and `ZIPINFOOPT` (platform-specific variants exist). Inspect version/help before relying on flags. The lab clears the option variables in a subshell. This is not protection against a compromised binary, altered environment or shell function; use trusted installed programs. Zip and UnZip have separate status conventions. Zip 0 normally means success; nonzero conditions include failed input reads and other errors. The `-MM` option makes missing expected sources a hard error. Inspect the specific installed manual for exact status descriptions. Do not assume tar, gzip and ZIP return identical codes.

## 5. Listing, testing, extraction and command semantics

### 5.1 Read-only inspection (on a known trusted local ZIP)

| Command form | What is observed | What is not established |
|---|---|---|
| `unzip -l bundle.zip` | Names, lengths and timestamps; summary | Valid payload or safe destination paths |
| `unzip -v bundle.zip` | Detailed sizes, methods, CRCs and ratios | Cryptographic authenticity |
| `zipinfo -l bundle.zip` | Member types/modes where represented, method and lengths | Enforced target permissions |
| `zipinfo -1 bundle.zip` | A line-oriented filename list | Safe machine parsing for arbitrary names |
| `zipinfo -v bundle.zip` | More verbose archive/entry metadata | A full security audit |
| `unzip -t bundle.zip` | Decode and test selected member data against recorded CRC | Actual restoration, provenance or completeness |
| `unzip -p bundle.zip data/a.txt` | Selected bytes to stdout without extraction to a path | A safe preview of arbitrary binary/terminal-control data |

The `-t` test still consumes decompression resources even if it creates no extracted files. It is not a cheap or safe operation on arbitrary untrusted content. A human listing can be misleading if names include newlines, control characters, duplicate entries or Unicode collisions. A line count or a grep pattern is not a general ZIP admission mechanism. The supplied helper inspects a structured list of members and accepts only the two expected ASCII names of the local fixture. It is deliberately not a general-purpose validator; differing parser interpretations, local/central record discrepancies, archive aliases and races need separate controls.

### 5.2 Extraction semantics

The normal form is `unzip [options] ARCHIVE [member patterns] -d DESTINATION`. Without `-d`, the destination is generally the current directory. A named selection or quoted pattern processes only matching archive entries; the rest might not have been tested or extracted. `unzip -n` skips existing destination files, without prompting; a status 0 may result even if an expected file was skipped. `-o` overwrites without prompting and is excluded. `-j` discards paths and can create collisions; do not use it as a traversal defense. `-a` requests text conversion on relevant entries and can change bytes, so do not use it in a byte-exact delivery workflow. `-p` writes selected contents to stdout; redirect only to a fresh authorized file and avoid multiple-member ambiguity. `-q` reduces output, not error checks.

The following is the **conceptual sequence within the fresh guided fixture only**, not a command to run on an arbitrary ZIP: create the named archive → list and inspect member metadata → check payload integrity → establish a private empty restore directory → extract with `-n` and `-d` → compare every restored file and exact tree. If `unzip -n` reports success but the expected byte comparison fails, stop and reject the restored tree. Extraction is not transactional; a failure can leave already-created files or partial output.

### 5.3 Info-ZIP UnZip status interpretation

| Status | Documented category (ordinary Unix build) |
|---:|---|
| 0 | No reported error or warning for the requested processing |
| 1 | Warning, possibly skipped entries |
| 2 / 3 | General / severe ZIP format error |
| 4–7 | Memory or related initialization/decompression errors |
| 9 | Archive not found or not located as a usable ZIP in some error paths |
| 10 / 11 | Invalid options / no matching members |
| 50 / 51 | Disk full / premature archive end |
| 80 | User interruption |
| 81 / 82 | Unsupported method/decryption or password-related failure |

The exact diagnostic and installed implementation matter. For example, a truncated EOCD may result in 9 rather than 51; do not interpret status 9 alone as proof the pathname is absent. The lab requires zero for positive steps and specific nonzero diagnostics for its deliberately damaged copies. Capture status immediately in a conditional (`if command; then ...; else rc=$?; fi`) so a later `echo` does not replace it. A timeout wrapper can return its own status; distinguish that from an archive tool's status. Never promote an artifact solely on the basis of 0.

## 6. Metadata, cross-platform compatibility and authenticity

### 6.1 Metadata is a separate restoration contract

ZIP entries can record originating system, timestamps, external attributes and optional extra fields. Unix tools may encode mode and file type in upper bits of external attributes. The extractor interprets those according to origin and implementation. Not all systems support or restore Unix ownership, permissions, ACLs, hard-link relationships, sparse extents, extended attributes, SELinux labels, nanosecond timestamps or filesystem-specific features. `-X` removes many extra fields when creating, not all metadata; Unix mode bits can remain. A regular file created by extraction is not the original inode. A directory may be implied by an entry name rather than having an explicit archived directory record.

A restrictive `umask` governs ordinary creation, but an extractor may subsequently set permissions from archived metadata. Do not assume tar's permission flags apply to unzip. In the actual lab, source mode 0644 was restored as 0644 even with `umask 077`. The enclosing lab is 0700, so those files remain within the private boundary. Inspect every restored mode, owner and group and apply an explicit approved policy before exposure. Do not blindly preserve executable, special bits or ownership. The fixture rejects nonregular archived entries; it does not test full Unix metadata preservation. A source with two hard-linked names need not restore as shared inode identity. ZIP can represent links through implementation-specific conventions; neither listing nor `-n` makes arbitrary links safe.

### 6.2 Portability design

| Environment | Key concerns |
|---|---|
| Native GNU/Linux | Info-ZIP version and patches, filesystem permissions, mount and ACL behavior |
| Disposable Linux VM | Suitable for controlled isolation if no sensitive host shares or credentials; enforce resource bounds |
| WSL | Linux-side paths and Windows-mounted paths can have differing case, metadata and permission behavior |
| Containers | Mounted volumes may expose host data; non-root and container namespace alone do not prove isolation |
| macOS/Windows recipients | Case and Unicode normalization, reserved names, invalid characters, timestamp representation, method/ZIP64 compatibility |
| Cloud or remote storage | Transfer completion, object version, scratch capacity, access policies and download/retry consistency |

Choose conservative relative ASCII names with no ambiguous components, common stored/DEFLATE methods and an explicit receiver test. Avoid differing names that collapse under case-insensitive comparison or Unicode normalization. ZIP historically uses DOS date/time fields and optional additional timestamps. Names may use legacy encodings, Unicode flags or extra fields; consumers may interpret them differently. Encrypted ZIP variants differ in password encoding and cryptographic strength; legacy ZipCrypto is not a suitable modern confidentiality control. Do not assume all readers support AES-encrypted ZIP, ZIP64, split archives or newer compression methods. Do not pass plaintext passwords as command-line arguments or log them. This lesson does not create, open or recover encrypted archives. Check supported formats at the receiver and use an approved security mechanism if confidentiality is required.

### 6.3 CRC versus cryptographic authenticity

CRC32 computes a 32-bit error-detection value over a member's original bytes using polynomial arithmetic. The stored value can be compared with a newly computed value after decoding. It detects many accidental transmission/storage changes, including the altered single byte in the guided experiment. It is not designed to resist deliberate replacement, nor does it verify who created the archive. A valid ZIP may have the wrong dataset or extra files even when every recorded CRC matches. A content digest such as SHA-256 is stronger for verifying against an independently trusted expected value, but an attacker who can replace both artifact and untrusted digest can substitute a new pair. A verified signature binds data to a trusted signing identity under the verification policy; even a valid signature does not guarantee the signed files are harmless. Encryption addresses confidentiality, not automatically authenticity or safe extraction.

**Worked example 2 — CRC width.** A 32-bit value has `2^32 = 4,294,967,296` possible values; different byte sequences must sometimes share one. Under an idealized uniform random independent mismatch model the probability of an undetected changed message is `1/2^32 ≈ 2.33 × 10^-10`. This is not a general probability for all real corruptions or adversarial changes. CRC guarantees depend on the error pattern and length. The next lesson owns detailed cryptographic checksum manifests; here use known synthetic bytes as the trusted reference.

| Verification layer | Question answered |
|---|---|
| Archive listing | What members does this parser report? |
| CRC test | Do decoded members match their recorded check values? |
| Exact inventory and trusted digest/byte comparison | Did we obtain the expected artifact contents? |
| Signature with trusted key | Is the asserted origin/integrity binding verified? |
| Metadata inspection | Are restored objects, permissions and ownership acceptable? |
| Application-level validation and backup restore | Does the workload recover and operate as required? |

## 7. Mathematical reasoning and capacity planning

### 7.1 Worked example 3 — ZIP overhead

Assume two regular members named `data/a.txt` and `data/b.csv`, each 10 ASCII bytes long. No explicit directory member, no extra fields, comments, descriptors, encryption or ZIP64. Fixed overhead for each entry is 30 local-header bytes + 46 central-header bytes = 76. The name occurs twice, adding `2 × 10 = 20` bytes per entry. EOCD contributes 22. Total overhead is `2 × (76 + 20) + 22 = 214 bytes`. If original file lengths are 6 and 1,024 bytes and both stored, archive length is `1,030 + 214 = 1,244 bytes`. These assumptions match the observed stored fixture; inspect actual layout before using the formula for another ZIP.

### 7.2 Worked example 4 — member savings versus whole bundle

For the same files, suppose the first is stored as 6 bytes and the second encoded as 27 bytes. Combined member bytes = 33. Member-payload ratio `1,030 / 33 ≈ 31.21:1`; member saving `100 × (1,030 - 33)/1,030 ≈ 96.80%`. But whole archive bytes = `33 + 214 = 247`. Whole-bundle ratio `1,030/247 ≈ 4.17:1`; saving `100 × (1,030 - 247)/1,030 ≈ 76.02%`. State the denominator and scope. A UI saying 96.8% compressed-data saving is not claiming a 96.8% reduction in entire transferred ZIP size. The tiny repetitive fixture intentionally favors compression; actual datasets must be measured.

### 7.3 Worked example 5 — headroom and inodes

Suppose a trusted expected archive is 2 GiB, its extracted payload is 7 GiB, an existing verified destination must remain available (7 GiB), and additional staging/metadata overhead is estimated at 1 GiB. All four components coexist: `2 + 7 + 7 + 1 = 17 GiB`. A policy reserving 20% extra of that estimate needs `17 × 1.2 = 20.4 GiB` (round up for provisioning). Already-used old-generation space is not additional required free space; if already allocated on the target, subtract it when computing incremental headroom. If 50,000 files and 2,000 directories are expected, roughly 52,000 new objects may require inodes on an inode-accounted local filesystem, plus staging and metadata. Hard links, directory implementation, allocation and quotas alter the estimate. Check real free space and inode availability as in Lesson 13. Untrusted advertised uncompressed sizes are not an enforcement mechanism. Do not run this size example.

### 7.4 Worked example 6 — transport planning

Assume a 100 MiB source bundle becomes a 30 MiB ZIP, transfer rate 10 MiB/s, archive creation 2 s, extraction and verification 3 s. Direct transfer time `100/10 = 10 s`; serial ZIP workflow `2 + 30/10 + 3 = 8 s`, a 2 s saving. A faster network or slower decoder may reverse the decision. If full verification requires rereading 100 MiB, include that I/O in the measurement. Do not use tiny fixture timings as infrastructure benchmarks. Real cost includes CPU, memory, storage, transfer, retries and rejected artifacts.

## 8. Safe extraction and engineering workflow

### 8.1 Threat model and path admission

Archive names are data supplied by the producer, not trusted instructions. A path may be absolute, contain parent-navigation components, have platform-specific prefixes, use a backslash separator, collide with another name after normalization or conflict with a parent entry. An apparently relative path can still escape through an existing symlink or another process changing the directory. A link entry may refer outside the desired tree. Duplicate names can be processed differently by separate readers. Special object attributes can affect restoration. Avoid displaying raw untrusted control characters in terminal/log output. Do not execute content, source shell scripts, load pickle/model code or import modules merely because extraction succeeded.

A fail-closed admission policy for a narrow known delivery should compare a structured expected inventory with actual member records, require unique exact names, allow only regular files and explicitly required directories, reject encryption/unsupported methods and ambiguous names, and bound file count, length, path depth and claimed total size. For broader untrusted intake, address both local and central records, normalization across the actual target filesystem, link resolution, parser discrepancies, resource usage during *listing and testing*, and race-free output creation. Use a patched parser and a dedicated isolated worker with no secrets, no host shares, least privilege, restricted network and enforceable CPU, memory, process, disk and inode budgets. A dedicated scratch filesystem or quota plus supervision helps bound aggregate writes. Test admission and extraction with appropriate security review before production. That engineering task is beyond this beginner lesson. Never regard `unzip -n`, a regex, a fresh directory, a checksum or a successful Python `ZipFile` parse as a complete security boundary.

### 8.2 Controlled process

```text
trusted immutable source + expected inventory / trusted manifest
  -> authorized private candidate ZIP
  -> review names, types, sizes, method, duplication and metadata
  -> verify archive bytes unchanged across inspection
  -> test payloads (under resource policy)
  -> new empty private staging directory
  -> extract under non-root identity, no overwrite
  -> independently check exact output inventory, bytes and modes
  -> approve only after required application and durability checks
```

Use separate staging and publication areas; the last known-good release remains intact until verification and approval. If a test, extraction or verification fails, mark the candidate rejected, retain only the authorized evidence and remove its known fixture safely. Do not merge incomplete trees into production. Recovery from an unknown archive belongs to a specialist environment, not the learner workstation. Avoid `zip -F`/`-FF` repair attempts on the only copy; these may not recover all content or metadata. First preserve the original, obtain a verified replacement from its trusted source, and use independent restore verification. `unzip -t` is not a repair procedure. Do not bypass signature or checksum failures simply to make a file open.

### 8.3 Troubleshoot systematically

| Symptom | Plausible reason | Safe next action |
|---|---|---|
| Listing works, test fails | Payload damage or decoding issue | Reject; compare trusted archive digest and obtain replacement |
| EOCD missing | Truncation, wrong format, missing split volume | Check source transfer, format and expected size; do not guess repair |
| Warning status 1 | Unsupported method, skipped member, password issue or other warning | Review diagnostics and expected member set |
| Extraction status 0 but wrong content | `-n` skipped an existing file, wrong selection or wrong artifact | Reject; verify fresh destination and independent hashes |
| Disk full / partial tree | Insufficient blocks, inodes, quotas or output budget | Stop; preserve good generation, verify capacity; do not retry blindly |
| Permissions differ | Platform/extra-field policy, restored mode after creation | Inspect `stat`, parent permissions and ACL policy; correct only approved fixtures |
| File name collision | Case, normalization, duplicate or flattened paths | Reject conflicting input; agree a portable naming policy |
| Password prompt | Encrypted entry or unsupported mechanism | Stop in this lab; use approved secret handling in authorized workflow |

## 9. Guided practical investigation — known ZIP only

### 9.1 Plan, prediction and scope

The script creates exactly two text files (6 and 1,024 bytes), two valid ZIPs, one fresh restore tree, a separate conflict directory, a single-member stdout preview and two damaged copies. Only the self-generated compressed `bundle.zip` is extracted. `stored.zip` is used to locate the uncompressed bytes precisely and alter one byte in a separate copy. A second copy removes its 22-byte EOCD. Neither damaged copy is extracted. No malformed paths, harmful payloads, special file types or compressed bombs are generated. Each step prints PASS only after its stated checks. Actual file sizes and metadata may differ for other implementations. The mode assertion is a version-scoped expected outcome, not a requirement to make files more permissive; if the extractor restores mode 0600, record the discrepancy and investigate without weakening it. The expected statuses for the damaged fixtures are specific to the tested Info-ZIP environment; a different diagnostic is a discrepancy to investigate, not permission to suppress errors.

Use one new Bash session after confirming prerequisites; the entire block is a subshell, so `umask`, limits and directory changes do not persist into your caller. The private path and device:inode pair printed at admission allow recovery if the script stops before cleanup. Do not use a production path, do not substitute a downloaded ZIP, do not remove the timeouts or limits. The helper uses the trusted system Python interpreter with isolated import mode. The final checks compare source content and metadata, archive checksums and output inventory. Python code in this block is supplied infrastructure: `ZipFile.infolist()` supplies structured metadata, `S_ISREG` checks the recorded Unix type, `struct.unpack_from` reads two little-endian lengths at known header positions, and `Path.read_bytes` reads only the tiny self-created fixture. It is not an untrusted-input parser. The expected source bytes are reconstructed separately, then hashed for evidence.

### 9.2 Run the exact guided block

```bash
(
set -euo pipefail
export LC_ALL=C
unset ZIPOPT ZIP UNZIP UNZIPOPT UNZIP_OPTS ZIPINFO ZIPINFOOPT ZIPINFO_OPTS
umask 077
fail() { printf 'STOP: %s\n' "$*" >&2; exit 1; }
[[ $(id -u) != 0 ]] || fail 'ordinary account required'
[[ $(awk '/^CapEff:/{print $2}' /proc/self/status) == 0000000000000000 ]] || fail 'effective capabilities'
[[ $(awk '/^CapPrm:/{print $2}' /proc/self/status) == 0000000000000000 ]] || fail 'permitted capabilities'
for c in zip unzip zipinfo /usr/bin/python3 timeout stat sha256sum cmp find sort awk df mktemp chmod mkdir rm rmdir cat wc; do command -v "$c" >/dev/null || fail "missing $c"; done
cd -- "$HOME"
[[ $(df -Pk . | awk 'END{print $4}') -ge 32768 ]] || fail 'need 32 MiB available'
[[ $(df -Pi . | awk 'END{print $4}') -ge 100 ]] || fail 'need 100 available inodes'
ulimit -c 0
ulimit -f 1024
ulimit -v 262144
lab=$(mktemp -d -- "$PWD/zip21.XXXXXXXX")
chmod u=rwx,go=,g-s -- "$lab"
[[ $(stat -c '%a' -- "$lab") == 700 && ! -L $lab && -O $lab ]] || fail 'private directory check'
lab_id=$(stat -c '%d:%i' -- "$lab")
printf 'Private fixture: %s; device:inode=%s\n' "$lab" "$lab_id"
cd -- "$lab"
run() { timeout 10s "$@" </dev/null; }
printf 'PASS 1: admission\n'
mkdir data
printf 'hello\n' > data/a.txt
for ((i=0;i<64;i++)); do printf 'sensor=42,ok=01\n'; done > data/b.csv
chmod 644 data/a.txt data/b.csv
[[ $(stat -c %s data/a.txt) == 6 && $(stat -c %s data/b.csv) == 1024 ]] || fail 'source length'
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import hashlib
expected = {'data/a.txt': b'hello\n', 'data/b.csv': b'sensor=42,ok=01\n'*64}
for name, data in expected.items():
    if Path(name).read_bytes() != data:
        raise SystemExit('source mismatch')
    print(name, len(data), hashlib.sha256(data).hexdigest())
PY
source_ids=$(stat -c '%d:%i:%s:%h:%a' data/a.txt data/b.csv)
source_hashes=$(sha256sum data/a.txt data/b.csv)
printf 'PASS 2: source\n'
[[ ! -e stored.zip && ! -e bundle.zip ]] || fail 'new archives only'
run zip -q -0 -X -MM stored.zip data/a.txt data/b.csv
run zip -q -9 -X -MM bundle.zip data/a.txt data/b.csv
chmod 600 stored.zip bundle.zip
archive_hashes=$(sha256sum stored.zip bundle.zip)
run unzip -l bundle.zip
run zipinfo -l bundle.zip
printf 'PASS 3: create/list\n'
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import stat, zipfile
expected = {'data/a.txt': 6, 'data/b.csv': 1024}
for name in ('stored.zip','bundle.zip'):
    with zipfile.ZipFile(name) as z:
        infos = z.infolist()
        if len(infos) != 2 or {i.filename for i in infos} != set(expected):
            raise SystemExit('wrong member inventory')
        for i in infos:
            if (i.orig_filename != i.filename or i.create_system != 3 or
                not stat.S_ISREG(i.external_attr >> 16) or i.flag_bits & 1 or
                i.compress_type not in (0,8) or i.file_size != expected[i.filename]):
                raise SystemExit('unexpected member metadata')
            print(name, i.filename, i.file_size, i.compress_size, i.compress_type, f'{i.CRC:08x}')
        if sum(i.file_size for i in infos) != 1030 or z.comment:
            raise SystemExit('unexpected totals/comment')
        if name == 'stored.zip' and any(i.compress_type != 0 for i in infos):
            raise SystemExit('not stored')
    print(name, 'archive bytes:', Path(name).stat().st_size)
PY
run unzip -tq stored.zip
run unzip -tq bundle.zip
printf 'PASS 4: member admission and CRC test\n'
[[ $(sha256sum stored.zip bundle.zip) == "$archive_hashes" ]] || fail "archive digest check"
mkdir restore
[[ -z $(find restore -mindepth 1 -print -quit) ]] || fail 'not empty'
run unzip -nq bundle.zip -d restore
[[ $(find restore -mindepth 1 -printf '%y %P\n' | sort) == $'d data\nf data/a.txt\nf data/b.csv' ]] || fail 'restored inventory'
for f in data/a.txt data/b.csv; do
    [[ -f restore/$f && ! -L restore/$f && -O restore/$f ]] || fail 'not owned regular file'
    [[ $(stat -c %d:%i "$f") != "$(stat -c %d:%i "restore/$f")" ]] || fail 'same inode'
    cmp "$f" "restore/$f"
    [[ $(sha256sum < "$f") == "$(sha256sum < "restore/$f")" ]] || fail 'hash mismatch'
    [[ $(stat -c %a "restore/$f") == 644 ]] || fail 'unexpected restored mode; inspect local policy'
    [[ $(stat -c %g "restore/$f") == "$(stat -c %g restore/data)" ]] || fail 'unexpected restored group'
    printf 'RESTORED %s mode=%s; group agrees with parent\n' "$f" "$(stat -c %a "restore/$f")"
done
run unzip -p bundle.zip data/a.txt > preview.txt
cmp data/a.txt preview.txt
printf 'PASS 5: restore and verify\n'
mkdir -p conflict/data
printf 'keep original\n' > conflict/data/a.txt
conflict_hash=$(sha256sum conflict/data/a.txt)
if run unzip -nq bundle.zip data/a.txt -d conflict; then rc=0; else rc=$?; fi
[[ $rc == 0 && $(sha256sum conflict/data/a.txt) == "$conflict_hash" ]] || fail 'no-overwrite experiment'
printf 'Existing destination kept; exit=%s\n' "$rc"
printf 'PASS 6: no-overwrite\n'
timeout 10s /usr/bin/python3 -I - <<'PY'
from pathlib import Path
import zipfile, struct
source = Path('stored.zip').read_bytes()
with zipfile.ZipFile('stored.zip') as z:
    i = z.getinfo('data/a.txt')
    if i.compress_type != 0 or i.file_size != 6:
        raise SystemExit('wrong fixture')
    off = i.header_offset
    if source[off:off+4] != b'PK\x03\x04':
        raise SystemExit('wrong header')
    n, e = struct.unpack_from('<HH', source, off+26)
    start = off+30+n+e
    if source[start:start+6] != b'hello\n' or source[-22:-18] != b'PK\x05\x06' or source[-2:] != b'\0\0':
        raise SystemExit('unexpected layout')
    damaged = bytearray(source)
    damaged[start] ^= 1
    with open('crc-bad.zip','xb') as f: f.write(damaged)
    with open('truncated.zip','xb') as f: f.write(source[:-22])
PY
run unzip -l crc-bad.zip > crc-list.txt
if run unzip -t crc-bad.zip > crc-test.txt 2>&1; then fail 'CRC accepted'; else crc_rc=$?; fi
if run unzip -t truncated.zip > trunc-test.txt 2>&1; then fail 'truncated accepted'; else trunc_rc=$?; fi
[[ $crc_rc == 2 && $trunc_rc == 9 ]] || fail "unexpected test codes $crc_rc/$trunc_rc; inspect logs"
[[ $(cat crc-test.txt) == *'bad CRC'* && $(cat trunc-test.txt) == *'End-of-central-directory signature not found'* ]] || fail 'unexpected diagnostics'
printf 'CRC status=%s; truncated status=%s\n' "$crc_rc" "$trunc_rc"
printf 'PASS 7: corruption rejection\n'
[[ $(sha256sum stored.zip bundle.zip) == "$archive_hashes" ]] || fail 'archive changed'
[[ $(sha256sum data/a.txt data/b.csv) == "$source_hashes" && $(stat -c '%d:%i:%s:%h:%a' data/a.txt data/b.csv) == "$source_ids" ]] || fail 'source changed'
[[ $(stat -c '%d:%i' -- .) == "$lab_id" && $(stat -c '%d:%i' -- "$lab") == "$lab_id" && ! -L $lab && -O $lab ]] || fail 'fixture identity changed'
files=(data/a.txt data/b.csv stored.zip bundle.zip restore/data/a.txt restore/data/b.csv preview.txt conflict/data/a.txt crc-bad.zip truncated.zip crc-list.txt crc-test.txt trunc-test.txt)
dirs=(data restore/data restore conflict/data conflict)
for d in "${dirs[@]}"; do [[ -d $d && ! -L $d && -O $d ]] || fail "directory cleanup admission"; done
for f in "${files[@]}"; do [[ -f $f && ! -L $f && -O $f && $(stat -c %h -- "$f") == 1 ]] || fail 'file cleanup admission'; done
[[ $(find . -mindepth 1 -printf x | wc -c) == $((${#files[@]}+${#dirs[@]})) ]] || fail 'unexpected fixture entries'
rm -- "${files[@]}"
rmdir -- "${dirs[@]}"
cd -- "$HOME"
rmdir -- "$lab"
[[ ! -e $lab && ! -L $lab ]] || fail 'cleanup incomplete'
printf 'PASS 8: original integrity and cleanup\n'
)
```

### 9.3 Interpret the eight checkpoints

| Checkpoint | Why and what to record | Expected outcome |
|---|---|---|
| 1 Admission | UID/capability checks, tool availability, capacity, private fixture identity and limits | R/F admission; stop if any guard fails |
| 2 Source | Independent expected byte patterns, lengths, hashes and identity/mode baseline | 6 + 1,024 = 1,030 bytes |
| 3 Create/list | Explicit input names, stored versus compressed method, source retention | Exactly two members; no explicit directory record |
| 4 Member admission and CRC | Structured expected names/type/size and recorded method; two format tests | Two valid archives; both pass |
| 5 Restore and verify | Fresh destination, exact tree, regular owned files, distinct inode, byte/hash equality, stdout preview | Both restored files match; modes and owning groups checked; parent created from names |
| 6 Conflict | Existing distinct synthetic file, `-n`, compare its original digest | File retained; status may be zero despite skip |
| 7 Corruption | Copy only, change stored data, remove EOCD, separately test each | Listing can succeed for CRC-bad copy; both tests fail |
| 8 Cleanup | Source and valid archive checksums unchanged; exact expected inventory, ownership and no links | Known files removed, empty directories removed, lab absent |

**Actual author-side observations (E, not learner evidence).** Debian 13.3, Info-ZIP Zip 3.0 and UnZip 6.00 (Debian build), OverlayFS, ordinary non-root account. These are not promised outputs for other versions. Source content and size observations are reproducible within the fixture assumptions.

| Item | `stored.zip` | `bundle.zip` |
|---|---:|---:|
| Member `data/a.txt` uncompressed bytes | 6 | 6 |
| Member `data/a.txt` encoded bytes / method | 6 / 0 | 6 / 0 |
| Member `data/b.csv` uncompressed bytes | 1,024 | 1,024 |
| Member `data/b.csv` encoded bytes / method | 1,024 / 0 | 27 / 8 |
| Total member payload bytes | 1,030 | 33 |
| Whole ZIP length | 1,244 | 247 |
| Recorded CRC `a.txt` | `363a3020` | `363a3020` |
| Recorded CRC `b.csv` | `79eaef47` | `79eaef47` |
| Integrity test status | 0 | 0 |

| Negative or restoration observation | Actual author outcome |
|---|---|
| Existing destination after `-n` | Original marker digest unchanged; exit 0 |
| CRC-damaged copy listing | Status 0; data not established valid |
| CRC-damaged copy testing | Status 2; bad CRC diagnostic |
| Missing EOCD testing | Status 9; EOCD signature not found diagnostic |
| Restored regular-file modes | 0644 under mask 0077; private enclosing directory retained |
| Independent byte comparison and SHA-256 | Both files matched |
| Source and valid archive digests | Unchanged |
| Cleanup | Successful |

### 9.4 Cleanup and interrupted-run recovery

The script does not use recursive removal. It checks the lab's original device/inode and exact expected object inventory before explicitly unlinking known files and removing empty directories. Directory parents are checked before file removal. These checks assume no competing writers and cannot eliminate a hostile same-UID race. In an interrupted run the inventory can be smaller, so the final cleanup check may not apply. Record the printed path and identity. In an authorized new ordinary shell, inspect only that exact path, compare owner, mode and device/inode against the saved values, verify each parent is an ordinary directory and no unexpected names, links or mounts are present. Enumerate with a bounded `find` rooted at that path. Compare with the script's known file/directory lists and remove only individually verified existing entries from the failed fixture, deepest first; use `rmdir` only on known empty directories. If any identity, type, path or inventory is uncertain, do not delete; obtain authorized assistance. Never run broad wildcard or recursive removal against the home directory. If a tool is absent before admission, no fixture should have been created. The real source files outside the lab are never part of the exercise.

### 9.5 No-tool and compatibility fallback

Record which tool/version is unavailable. Work through §7 and the E table on paper, write a prediction and identify the missing proof. Do not fabricate an execution result or mark practical mastery. A compatible authorized VM can be used for the same self-generated exercise after trusted tools are available. Differences in metadata, options and error statuses must be documented, not forced to match by changing safety requirements. No package-management procedure is taught until SC05. Cross-platform recipient testing is a separate gate, not inferred from a Linux-only round trip.

## 10. Engineering applications and trade-offs

| Scenario | Design implication | Verification evidence |
|---|---|---|
| Software delivery | Package fixed release files, portable names and expected methods; exclude secrets | Trusted release digest/signature, member inventory, clean test install in isolated environment |
| Data engineering | Bundle small schema, sample data and manifest; use a suitable large-data format for bulk shards | Record counts, schema, exact expected files and trusted digests |
| MLOps / ML | Distribute evaluation outputs or model metadata; distinguish byte integrity from model suitability | Expected model version, hashes, safe loader policy, application-level validation |
| Generative AI and agent systems | Treat received archives as untrusted data, not instructions; separate intake worker and model/runtime execution | Resource limits, verified artifact manifest and human approval before promotion |
| DevOps/SRE | Stage diagnostic bundle without secrets; avoid partial backups from mutable inputs | Redaction, inventory, restore test, known-good retention |
| Backend/platform/cloud | Bound concurrent extraction and staging resources; retry from a trusted immutable version | Quotas, rejection metrics, audit record, checksum verification and recovery tests |
| Solution/customer delivery | Agree OS, tool/version, method and filename policy before distribution | Receiver-side actual acceptance and documented differences |

ZIP is often appropriate when recipients need a convenient multi-file package, but not always for large immutable datasets, Unix-specific full backups or streaming logs. A tar-based tool can preserve richer Unix metadata if configured and tested; a single stream compressor may be easier for one log; object storage can distribute independently versioned shards. Avoid selecting ZIP solely because a file extension is familiar. Evaluate I/O, storage headroom, interoperability, confidentiality, reproducibility, security and restoration scope. Byte identity of two archives is not necessary for equivalent extracted contents: timestamps, ordering, encoder version, comments and extra fields may differ. Conversely, a valid package with the wrong manifest is not the intended artifact.

## 11. Independent exercises (attempt before requesting solutions)

Use only authorized tiny synthetic fixtures. Do not reuse the guided script unchanged. Do not craft hostile path entries or extract unknown archives. Do not attempt unsupported encrypted ZIPs or deliberately exhaust resources. For tasks that depend on unavailable tools, record P rather than an invented result.

1. Draw the local header/data/central directory/EOCD relationship and explain how an index locates a member.
2. Compare a ZIP containing two files, a gzip stream and a tar.gz bundle. Explain a case where each is appropriate.
3. Calculate basic ZIP overhead for three regular entries, each with an 8-byte name and 100 encoded bytes, assuming no optional fields. Separate metadata and payload.
4. Calculate both payload-only and whole-archive savings for original 2,048 bytes, encoded 512 bytes and overhead 300 bytes. Label all denominators.
5. Create a fresh ZIP from two different self-generated tiny text files. Prove input preservation and record exact names, types, sizes, compression methods and status.
6. Predict what occurs if a required source name is missing with `-MM`; test only within your own fixture and inspect output/path state. Do not publish a failed candidate.
7. Test the entire valid ZIP and independently extract it into a fresh private directory. Verify all expected regular files, bytes, digests, mode and owner. Show exact tree evidence.
8. Use a different separate fixture to evaluate `-n` with an existing marker. Record its original and final hash, tool status, and what status alone misses.
9. Explain why a line-oriented list of names cannot enforce an arbitrary archive path policy. On paper classify duplicate names, parent navigation, link entries and case collisions against a conservative policy.
10. Explain the difference between a valid CRC, an independently trusted SHA-256 value, a valid signature and encryption. Give one failure each cannot detect or prevent.
11. Given a report of successful listing but nonzero test status, develop a diagnosis and recovery plan that preserves the original and rejects incomplete output. Do not try recovery on external data.
12. Estimate storage and inode headroom for a bundle with 4 GiB archive, 10 GiB extracted content, a 10 GiB retained release, 1 GiB additional staging overhead, and 30,000 regular files. State assumptions and incremental versus total capacity.
13. Design an artifact-delivery checklist for a small ML evaluation bundle to a Linux and Windows customer. Explain method/encoding compatibility, identity of the expected manifest, confidentiality controls, safe receiver verification, and when to reject or escalate. Defend it without AI or notes.

## 12. Evidence, mastery gate and curriculum handoff

### 12.1 Evidence record template

```text
Lesson 21 / scheduled 21 of 70
Environment: distribution/kernel, filesystem/mount scope, tool versions
Admission: ordinary UID, capabilities, approved fixture path, resource limits
Expected inventory: names, types, lengths, methods, allowed metadata
Prediction: archive overhead and payload/whole-bundle savings
Execution: command or checkpoint, status, relevant redacted output
Independent check: exact output tree, expected bytes/digests, permissions
Negative test: expected diagnostic and observed status (or P)
Conflict: marker unchanged? did status alone reveal skip?
Original integrity: before/after digests and identity
Cleanup: exact fixture removed or recorded unresolved state
Discrepancy / cause / correction / rerun:
Evidence label: D / I / S / E / P
```

Never paste confidential paths, customer file contents or secret values into a learning report. Capture only synthetic evidence or redacted observations. A screenshot of `unzip -t` is not proof of actual byte restoration. A PASS line in the author's report is not learner execution.

### 12.2 Proposed rubric (20 points)

| Criterion | Points |
|---|---:|
| Explain archive layout, methods and integrity semantics | 4 |
| Correct size and headroom calculations | 4 |
| Authorized creation, inspection, status interpretation | 4 |
| Verified complete restoration and metadata interpretation | 4 |
| Safety, conflict/corruption reasoning, evidence and cleanup | 4 |

Suggested mastery: at least 16/20 and every mandatory gate below. These are proposed instructional thresholds, not certification criteria. Mandatory gates: ordinary authorized scope; no external extraction; correct names/types and inventory; both restored files independently match; appropriate handling of failed test and skip; evidence of input preservation and safe cleanup; oral defense distinguishing CRC, cryptographic authenticity, and actual recovery. Missing live execution, unresolved mismatch, unsafe action or incomplete cleanup means practical mastery remains pending regardless of points. Remediate prerequisites and retry safely rather than modifying evidence.

### 12.3 Handoff

Next: [Lesson 22 — sha256sum, sha512sum and checksum verification](22-sha256sum-sha512sum-and-checksum-verification.md) develops trusted manifests and digest reasoning. [Lesson 23 — cmp, diff and file integrity comparison](23-cmp-diff-and-file-integrity-comparison.md) develops exact and semantic comparison workflows. Reuse the archive and compression concepts in the later module laboratory and verified backup project; do not claim backup recoverability from this same-filesystem fixture. Continue only after the required assessment evidence is recorded. Curriculum author review and personal mastery remain separate.
