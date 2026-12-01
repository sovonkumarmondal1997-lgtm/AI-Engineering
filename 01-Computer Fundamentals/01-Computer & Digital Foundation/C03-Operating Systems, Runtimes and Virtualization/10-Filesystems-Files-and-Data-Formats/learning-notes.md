# Module 10 — Learning Notes and Evidence Ledger

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `learning-notes.md` |

## 1. Purpose and how to use this notebook

This is your personal study and evidence notebook, not a replacement for the fifteen lessons or a completed assessment. Read [README.md](README.md) first. Keep the reference version intact; use a private working copy or an equivalent private notebook to fill the blanks. The blank fields and unchecked boxes are intentional. None indicates completed learner work. Do not run practical tasks on the curriculum tree. Record your own reasoning, not a transcription of the lesson or its answer key.

For each session: recall prerequisites without notes → study the lesson → explain it in one sentence in your own words → redraw its mechanism from memory → predict a result and state assumptions → solve a worked variation → cross-check by another method → do the approved paper or live activity → record discrepancies → attempt a fresh closed-notes question → score and remediate. Revisit each block after 24 hours and one week (record actual dates). Use [practice-questions.md](practice-questions.md) after each lesson. Do not advance on time spent alone.

All examples in this reference are illustrative or calculated, not your observations. The relative links refer to the original planned files as they are delivered; missing lesson targets do not authorize creating other files. No programming, advanced terminal use or administrative privileges are assumed.

### 1.1 Depth, evidence and scores

| Symbol | Meaning |
|---|---|
| M (depth) | Independently master the specified competency. |
| A (depth) | Explain accurately at awareness depth. |
| D (depth) | Defer detailed implementation to a later module. |
| S | Supplied synthetic input, scenario or reference observation. |
| C | Calculated expectation, with derivation and assumptions. |
| D (evidence) | Documented fact; identify relevant platform, specification and version when known. |
| O | Actual observation you personally obtained, with method and date. |
| I | Inference supported by evidence, not a measurement. |
| U | Unknown, unavailable or not yet observed; explain why. |
| V | Roadmap author's verification, not yours. Never relabel V as O. |

G, I, P and M in the case field mean guided, independent, assessed project and fresh mastery respectively; I as an evidence label means inference, and M as a depth label means mastery. Keep these fields separate. Use ISO dates (`YYYY-MM-DD`) and UTC or an explicitly named local timezone. Never include full real paths, usernames, credentials, device/volume IDs, raw confidential ACLs or private data in evidence; use consistent aliases.

| Score | Meaning | Next action |
|---:|---|---|
| 0 | Cannot demonstrate correctly, or required evidence missing. | Relearn the prerequisite or concept. |
| 1 | Partial or correct with prompting; not yet independent. | Correct reasoning and attempt a fresh variation without help. |
| 2 | Correct independent demonstration with required evidence and limitations. | Record evidence and continue if all required checks pass. |

Use `Pending` for an unattempted task or unavailable essential live evidence. A score is not a substitute for safety, exact integrity checks or independent review. Optional platform fields may be U with an equivalent supplied reasoning exercise; essential live hash and restore cannot be waived.

## 2. Readiness and safe environment record

Fill this before starting lesson 01; repeat the live preflight before every case or live activity.

| Field | Your entry |
|---|---|
| Study start date / timezone | — |
| Modules 00–09 gate evidence or targeted remediation | — |
| README entry diagnostic score (out of 14) | — |
| Critical questions 1, 4, 8, 11–14 all correct? | — |
| Entry gate: ≥12/14, all critical correct, prerequisite gates or remediation | Pending |
| OS and version, filesystem if known | — |
| Chosen route (GUI; optional existing terminal/helper) | — |
| Trusted existing tools and versions; inaccessible fields U | — |
| Private local non-synced sandbox alias (never actual path) | — |
| Available free space, method and label | — |
| Planned full or reduced practical route and reason | — |
| Preflight decision / date | Pending |

### 2.1 Safety checklist (repeat per case)

- [ ] Ordinary account; private locally writable workspace; no system folders, shared/network locations, synced folders, original curriculum tree or important data.
- [ ] Separate backup of important work exists; fresh unique case folder confirmed, no ambiguous paths, links/reparse points or existing destinations.
- [ ] At least 128 MiB free; no low-disk warning; known tiny synthetic inputs only.
- [ ] Full dataset exactly nine allowlisted regular files, each ≤1 MiB and total ≤4 MiB. Reduced route at least CSV, JSON, YAML and notes; document actual subset and noncanonical baseline if bytes differ. Nine canonical paths still required in paper inventory.
- [ ] Case workspace ≤32 MiB logical contents, ≤100 created files; one foreground operation at a time, no benchmark or stress test; stop if operation exceeds 30 s, using ordinary cancellation.
- [ ] No administrator/root, installation requirement, permission/ownership changes, mount changes, formatting, raw devices, crash simulation, journal edits, repair, cache clearing, recursive deletion, unknown scripts or active content.
- [ ] Archive optional: one trusted self-created ZIP, compressed ≤4 MiB, declared expanded ≤4 MiB, ≤9 expected regular files plus ≤10 expected directory entries; no encryption, links, nested archives, traversal, absolute/drive/UNC paths, duplicate or case-colliding names. Inspect first; extract only to new empty destination, otherwise use directory-copy route.
- [ ] Original dataset, protected baseline and backup remain unchanged during mutation/restore; restore to separate fresh destination.
- [ ] No uploads to public validators; plain-text inspection only of known fixtures, no unknown CSV spreadsheet evaluation or unsafe YAML loading.
- [ ] Stop on privilege prompt, ambiguous path, unexpected process, insufficient space, exceeded resource limits or uncertain entry type. Record blocker and use supplied paper alternative only where allowed. No imaginary live evidence.

These are procedural limits, not an enforced OS resource sandbox. Refer to the module roadmap §5 and README for the full contract. No new curriculum file is prescribed by any evidence alias in this notebook.

## 3. Reusable lesson entry format

Complete the fields for every lesson in §4. Use one row per distinct practical measurement in §7; cite its evidence alias in the lesson. Keep the initial prediction and failed attempts, then add corrections. A diagram can be drawn on paper and referenced by a private alias. A paper calculation is C, not O.

| Field | Illustrative entry for lesson 09 (S/C only) |
|---|---|
| Lesson/date | 09 / actual date to be filled |
| One-sentence mental model | UTF-8 maps Unicode scalar values to byte sequences; line endings change bytes. |
| Drawn mechanism | code points → UTF-8 encoder → stored bytes → decoder → displayed text |
| Assumption/platform | case G, UTF-8 without BOM, final LF |
| Prediction and method | `G: café` + LF: 7 ASCII bytes including LF + 2 bytes for é = 9 B. |
| Evidence | C: `47 3A 20 63 61 66 C3 A9 0A`; O: not supplied; U: actual editor newline display unknown. |
| Discrepancy/error | Example error: omitting LF; correct by listing every byte. Not a learner error record. |
| Engineering transfer | Record encoding, dialect and hash before ingestion. |
| Retest and score | Fresh CRLF variation: attempt independently; score pending. |

## 4. Fifteen lesson entries — complete in order

The prompts below guide your own notes, not a second copy of the lessons. Master the lesson-specific checks in the roadmap and lesson file before scoring 2. Paper scenarios are not commands. Live work is limited to the approved route and sandbox.
### 01 — [01-files-directories-and-directory-trees.md](01-files-directories-and-directory-trees.md)

**Recall and mechanism prompt:** Draw a named tree with root, parent, child, nested directory and regular file. Explain directory entry → object → storage mapping; name a special object at A depth.

**Independent check prompt:** Count regular files and directories separately; total 46 + 79 + 120 B; redraw the nine-path dataset and four child directories.

**Boundary to explain:** Logical size versus allocated space; tree of names versus object graph.

**Engineering transfer prompt:** Dataset ingestion scope and separate evidence directory.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 02 — [02-absolute-relative-paths-and-working-directory.md](02-absolute-relative-paths-and-working-directory.md)

**Recall and mechanism prompt:** Trace absolute and relative lookup from a stated working directory; label . and .., Unix root and Windows drive context.

**Independent check prompt:** Resolve six lesson cases and link counterexample. Explain `C:notes.txt` versus `C:\notes.txt`; state why normalization does not prove existence or containment.

**Boundary to explain:** Actual link/mount/permission traversal vs lexical simplification; verify actual destination privately.

**Engineering transfer prompt:** Configuration paths and container working directories.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 03 — [03-file-names-extensions-hidden-files-and-case-sensitivity.md](03-file-names-extensions-hidden-files-and-case-sensitivity.md)

**Recall and mechanism prompt:** Draw filename → extension hint → byte signature → validation; explain hidden status and case preservation/comparison.

**Independent check prompt:** Compare two case variants under stated sensitive/insensitive rules; design portable names and classify misleading extension.

**Boundary to explain:** Hidden is not security; suffix is not a format guarantee.

**Engineering transfer prompt:** Cross-platform dataset and build portability.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 04 — [04-filesystem-metadata-timestamps-and-file-identifiers.md](04-filesystem-metadata-timestamps-and-file-identifiers.md)

**Recall and mechanism prompt:** Separate contents, directory entry, scoped identity, length, timestamps, ownership and permissions.

**Independent check prompt:** Interpret supplied/observed metadata; compare mtime, ctime, birth and access time; compute name-summed vs distinct-object logical bytes.

**Boundary to explain:** Timestamp precision/update behavior and IDs vary; equal length/time not integrity.

**Engineering transfer prompt:** Audit, lineage and file inventory.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 05 — [05-mount-points-drive-letters-and-filesystem-types.md](05-mount-points-drive-letters-and-filesystem-types.md)

**Recall and mechanism prompt:** Sketch device → partition/volume → filesystem → namespace/mount; label Windows drive/volume access and Unix mount.

**Independent check prompt:** Compare NTFS, FAT32, exFAT, ext4, XFS, Btrfs, APFS at A depth; calculate FAT32 2^32 − 1 B boundary.

**Boundary to explain:** Drive letter is not physical disk; features depend on implementation/configuration.

**Engineering transfer prompt:** Storage compatibility and mounted volumes.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 06 — [06-inodes-hard-links-and-symbolic-links-intuition.md](06-inodes-hard-links-and-symbolic-links-intuition.md)

**Recall and mechanism prompt:** Draw directory names a and b → one inode-like object; symbolic link s → target path. Trace rename/unlink and open-reference lifetime under POSIX assumptions.

**Independent check prompt:** Predict hard-link count, dangling symlink and last-name removal with open reference; distinguish shortcut and independent copy.

**Boundary to explain:** Identity scoped to filesystem/time; hard links share content, not backup.

**Engineering transfer prompt:** Artifact aliases and backup isolation.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 07 — [07-file-descriptors-handles-and-open-read-write-close.md](07-file-descriptors-handles-and-open-read-write-close.md)

**Recall and mechanism prompt:** Draw application file object → descriptor/handle → kernel open state → file object; show offsets and operations.

**Independent check prompt:** Trace read/seek/short read on known bytes, compare duplicated and independently opened descriptors; explain read/write/append/read-write modes.

**Boundary to explain:** Write mode can truncate; close releases resources but does not guarantee durability.

**Engineering transfer prompt:** Backend file handling and resource leaks.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 08 — [08-file-permissions-ownership-and-access-control.md](08-file-permissions-ownership-and-access-control.md)

**Recall and mechanism prompt:** Draw ownership/identity → policy and ancestor traversal → effective access; compare Unix bits and Windows ACL awareness.

**Independent check prompt:** Convert symbolic to octal and back (0640, 0750, 0710); contrast directory search/list/create with file read/write/execute.

**Boundary to explain:** Ownership not identical to effective rights; never change permissions for the exercise.

**Engineering transfer prompt:** Least-privilege services and sensitive datasets.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 09 — [09-text-versus-binary-files-and-line-endings.md](09-text-versus-binary-files-and-line-endings.md)

**Recall and mechanism prompt:** Draw character/code point → encoding → bytes → decoder; compare text and binary, LF/CRLF and BOM.

**Independent check prompt:** Count UTF-8 bytes for a fresh non-ASCII example including newline; distinguish code points from bytes and visible text.

**Boundary to explain:** Display equality does not establish byte equality; avoid saving or normalizing baseline.

**Engineering transfer prompt:** Ingestion encoding and reproducibility.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 10 — [10-csv-json-yaml-and-plain-text-format-awareness.md](10-csv-json-yaml-and-plain-text-format-awareness.md)

**Recall and mechanism prompt:** Compare plain text, CSV, JSON and YAML; sketch input → parse/syntax → structural/semantic validation.

**Independent check prompt:** Use trusted restricted profiles; trace quoted CSV field, JSON total, YAML Boolean versus string; identify invalid syntax vs wrong business value.

**Boundary to explain:** CSV dialects/YAML parser versions; no untrusted active-content loading.

**Engineering transfer prompt:** API payloads, config and data quality.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 11 — [11-images-audio-and-video-as-digital-data.md](11-images-audio-and-video-as-digital-data.md)

**Recall and mechanism prompt:** Draw raster pixels/channels, audio sample frames, video frames/bitrate; distinguish container and codec.

**Independent check prompt:** Calculate raw image, PCM and video sizes under stated assumptions; estimate encoded payload by average bitrate; distinguish measured encoded lengths.

**Boundary to explain:** Raw payload excludes headers/padding/compression unless specified.

**Engineering transfer prompt:** Computer vision, speech and multimodal AI storage.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 12 — [12-lossless-lossy-compression-and-archives.md](12-lossless-lossy-compression-and-archives.md)

**Recall and mechanism prompt:** Draw lossless exact reconstruction vs lossy approximation; archive packaging vs compression.

**Independent check prompt:** Compute ratio, savings and reduction including expansion case; inspect allowlist and reject traversal/collisions/links on paper.

**Boundary to explain:** Already-compressed input may expand; archive is not necessarily compressed or safe.

**Engineering transfer prompt:** Dataset packaging, bandwidth and backups.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 13 — [13-buffered-io-os-page-cache-and-flush-fsync-intuition.md](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md)

**Recall and mechanism prompt:** Draw application buffer → OS page cache/dirty pages → filesystem/device cache → media (conceptual).

**Independent check prompt:** Explain read cache hit, writeback, flush vs sync, and compare sync cost per write vs grouped requests under stated assumptions.

**Boundary to explain:** Visibility, returned success and persistence differ; CPU cache is a distinct layer.

**Engineering transfer prompt:** Checkpoint and ingestion reliability.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 14 — [14-journaling-atomic-renames-and-crash-recovery-intuition.md](14-journaling-atomic-renames-and-crash-recovery-intuition.md)

**Recall and mechanism prompt:** Sketch metadata journal/recovery and temporary-file replacement timeline under a stated local filesystem model.

**Independent check prompt:** Predict live-name visibility vs crash durability before/after relevant sync; explain same-filesystem scope, open readers and cross-FS moves.

**Boundary to explain:** Journaling not an application transaction; no real crash experiment.

**Engineering transfer prompt:** Safe publication of model/config artifacts.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

### 15 — [15-checksums-integrity-backups-and-restore-verification.md](15-checksums-integrity-backups-and-restore-verification.md)

**Recall and mechanism prompt:** Draw trusted manifest → original/backup/mutation/restore comparisons; distinguish integrity, authenticity and recovery.

**Independent check prompt:** Explain SHA-256 lengths, compare exact path sets, sizes, hashes and semantics; plan live mismatch and separate restore in cases.

**Boundary to explain:** Do not modify baseline; same-drive logical backup not independent disaster protection.

**Engineering transfer prompt:** Reproducible datasets, model artifacts and recovery drills.

| Field | Your own entry |
|---|---|
| Study date / prerequisite recall | — |
| One-sentence mental model | — |
| Drawn mechanism (diagram or private alias) | — |
| Assumptions, OS/filesystem and depth | — |
| Prediction and method / calculation steps | — |
| Evidence label(s) and ledger row ID(s) | — |
| Discrepancy, initial error and corrected reasoning | — |
| Engineering transfer and trade-off | — |
| Fresh independent retest and result | — |
| Score 0/1/2 or Pending; review date | Pending |

## 5. Personal glossary — meaning, example, distinction and misuse

Use these short reference anchors only after attempting your own definition. For each term, explain it in your own words, redraw or replace the example, and record any misconception in §8. Examples are simplified, not implementation diagrams or observed measurements. POSIX-like examples are scoped accordingly; Windows identifiers/handles and ACLs have different semantics.

| Term | Plain meaning | Example or mental picture | Distinguish from | Misuse to avoid |
|---|---|---|---|---|
| filesystem | Rules and structures organizing filesystem objects and storage | file object → logical byte mapping → storage | file format | Assume it defines CSV syntax |
| namespace | Context in which names resolve | root → dataset → data | physical disk | Assume one namespace equals one device |
| path | Name sequence interpreted by lookup rules | `dataset/data/records.csv` | file ID | Assume a normalized string proves containment |
| cwd | Current working directory used by many relative operations | cwd `/lab`, path `data/a` | GUI folder or process root | Assume every application has the same cwd |
| mount | Attachment of filesystem to namespace | `/mnt/data` as illustrative mount point | partition or filesystem type | Change mounts during the lab |
| volume | Logical storage unit presented for use | one disk may host two volumes | physical device | Infer two disks from two letters |
| inode | Metadata and identity structure in applicable Unix-like filesystems | directory entry → inode → data mapping | filename or universal file ID | Assume all filesystems use inodes |
| directory entry | Association of name with filesystem object | `a` → object 17 | contents | Assume a directory duplicates file payloads |
| metadata | Information describing an object | length, mtime, owner | file bytes | Treat matching length as integrity proof |
| link count | Number of hard links in applicable model | a,b → same inode; count 2 | number of symbolic links or open refs | Count symlink as target hard link |
| FD | File descriptor, process-local integer reference in Unix-like APIs | 3 → open file description | inode or file name | Assume FD 3 always means same file |
| HANDLE | Windows-style opaque reference to an OS-managed object | file HANDLE → open object | POSIX FD or persistent identifier | Treat as a filename |
| access mode | Requested operation rights on an open | read-only vs append | filesystem permission policy | Assume write open always preserves contents |
| ACL | Access Control List; entries describing applicable access rules | identity → allowed/denied rights | simple Unix mode bits | Assume one model is universal |
| Unicode | Standard assigning code points and related text properties | é is U+00E9 | UTF-8 byte encoding | Assume all code points occupy one byte |
| UTF-8 | Variable-length encoding of Unicode scalar values | é → `C3 A9` | glyph or Unicode code point | Count displayed characters as bytes |
| BOM | Byte Order Mark, optional signature in some text encodings | UTF-8 `EF BB BF` | newline | Assume required in every UTF-8 file |
| LF | Line feed control code | hex `0A` | CRLF | Ignore final LF in size |
| CRLF | Carriage return followed by line feed | hex `0D 0A` | LF | Assume identical byte hashes |
| dialect | Specific formatting conventions for a data format | CSV comma with double quotes | universal schema | Split quoted commas as separate fields |
| syntax | Rules for structurally valid representation | JSON braces and quoted keys | meaning | Treat syntax pass as data-quality pass |
| semantics | Meaning and intended constraints of data | counts 3+5 should total 8 | syntax | Accept wrong total because parser accepts JSON |
| pixel | Individual raster picture element | 2×2 image has 4 pixels | byte | Assume always one byte |
| channel | Component of a pixel or audio stream | RGB: three color channels | pixel or sample frame | Forget stereo multiplier |
| sample | One quantized signal value for a channel | one PCM16 sample uses 2 B | sample frame across channels | Confuse sample rate with bitrate |
| PCM | Pulse-code modulation, quantized sample representation | mono PCM16 | container WAV | Assume all WAV files are uncompressed PCM |
| frame | One image in video, or all channel samples at an audio sample instant | 30 video frames/s; stereo PCM frame has two samples | byte | Mix audio and video frame definitions |
| bitrate | Bits per second | 5 Mb/s = 5,000,000 bit/s | bytes/s or file size | Forget divide by 8 |
| codec | Encoding/decoding method or implementation | H.264 video | MP4 container | Infer codec solely from extension |
| container | Packaging for encoded streams/metadata | MP4 may hold video and audio | codec | Assume extension guarantees stream compatibility |
| archive | Package of files/directories and possibly metadata | TAR, ZIP | compression | Assume all archives are compressed |
| compression | Represent data with fewer bits where possible | lossless reconstructs exact input | archiving or encryption | Assume every input shrinks |
| page cache | OS cache of file data in memory | cached read can avoid device I/O | CPU cache or application buffer | Assume write in cache is durable |
| dirty page | Modified cached page awaiting writeback | write → dirty → writeback | clean cached page | Assume modified page already persisted |
| flush | Push buffered data toward a lower layer, per interface | library buffer → OS | filesystem sync guarantee | Assume all flush calls guarantee disk survival |
| fsync | POSIX-style synchronization request for an open file, with documented scope | Linux file sync; directory sync may also be needed | close or atomic rename | Assume all device/failure models guaranteed |
| journaling | Log selected changes for filesystem consistency/recovery | journaled metadata update → replay | application transaction/backup | Assume all application bytes protected |
| atomicity | Operation has all-or-nothing visibility within specified scope | supported same-FS rename replacement | durability | Assume all open readers switch or all crashes safe |
| durability | Survival under a stated failure model | persisted data after specified crash | visibility | Treat successful write as proof |
| integrity | Agreement with trusted expected contents/structure | verified manifest comparison | authenticity | Treat timestamp as proof |
| authenticity | Evidence of genuine origin/authority | trusted signature verification at A depth | unkeyed hash comparison | Treat matching untrusted hash as origin proof |
| hash | Fixed-length digest calculated from bytes | SHA-256 → 32 B | encryption or signature | Claim collisions impossible |
| manifest | Expected file-path and integrity record | relative path, size, SHA-256 | directory listing alone | Overwrite reference to hide mismatch |
| backup | Recoverable separate copy/version | verified logical copy for lab | RAID or hard link | Claim same failure domain protects against disasters |
| restore | Recover and verify contents in intended destination | fresh destination → compare paths/size/hash/semantics | merely creating backup | Overwrite original or declare success on count only |

Personal glossary review record (repeat for every term): term / date / own definition / own example or sketch alias / distinguishing concept / misconception corrected / score: —

## 6. Formula and reasoning card

All calculations below are C examples, not measurements. State units, assumptions and formula before substituting. `B` = byte, `b` = bit, 1 B = 8 b. `×` multiplies, `÷` divides; exponents denote powers. Decimal rates use powers of 1000; binary capacities use powers of 1024. Logical lengths are not allocated disk use. Avoid rounding intermediate steps.

| Quantity or rule | Formula / assumptions | Worked check (C) |
|---|---|---|
| Unit conversion | 1 KiB = 1024 B; 1 MiB = 1024² B; 1 GiB = 1024³ B; 1 kB = 1000 B; 1 MB = 1000² B; 1 GB = 1000³ B | 4 KiB = 4096 B; 24 b = 3 B |
| Logical payload | Sum logical byte lengths of specified regular files; state whether counting names or unique objects | 46 + 79 + 120 = 245 B, allocation unknown |
| Path resolution | Mark absolute/relative → establish start context → traverse components → check actual target; `.` current, `..` parent under actual rules | cwd `/lab/dataset/data`, `../docs/notes.txt` → `/lab/dataset/docs/notes.txt` if ordinary accessible directories, no links/mount complications |
| FAT32 conventional file-size bound | 2³² − 1 B | 4,294,967,295 B; exactly 4 GiB exceeds by 1 B |
| Unix-like mode weights | r=4, w=2, x=1 per owner/group/other triad; add present weights separately | `rw-r-----` = 6,4,0 → `0640`; group read only by mode bits |
| File offset | New offset = old offset + actual bytes transferred for ordinary sequential read; seek changes position | `ABCDE`, read 2 → `AB`, offset 2; seek 3, read up to 4 → `DE`, offset 5 |
| UTF-8 byte length | Sum encoded scalar-value byte lengths + exact newline/BOM bytes | `Aé` + LF: `41 C3 A9 0A` = 4 B; CRLF + UTF-8 BOM = 8 B |
| Raw raster | width × height × channels × bits/channel ÷ 8, tightly packed equal channel depth, no headers/padding | 800 × 600 × 3 × 8 ÷ 8 = 1,440,000 B |
| Audio sample frames | sample rate f_s (frames/s per channel) × duration t (s) | 8000 × 2 = 16,000 frames |
| PCM bitrate | f_s × channel count × bits/sample | 48,000 × 2 × 16 = 1,536,000 b/s |
| PCM raw size | bitrate × t ÷ 8, packed PCM, no headers/padding | 48 kHz stereo PCM16 for 1 s = 192,000 B |
| Raw video size | width × height × effective bits/pixel × fps × seconds ÷ 8; fixed format, no audio/overhead | 16 × 16 × 12 × 2 ÷ 8 = 768 B for 2 tightly packed 8-bit YUV 4:2:0 frames |
| Encoded payload estimate | (average video bitrate + average audio bitrate) × seconds ÷ 8; excludes container overhead | 5 Mb/s video × 12 s ÷ 8 = 7,500,000 B with no audio |
| Ideal transfer time | payload B × 8 ÷ rate in bit/s (no protocol overhead) | 2,500,000 B at 20 Mb/s → 1 s |
| Compression ratio | original length O ÷ compressed length C, C > 0, report O:C as normalized ratio | 8000 ÷ 2000 = 4:1 |
| Storage savings | O − C | 8000 − 2000 = 6000 B |
| Percentage reduction | (O − C) ÷ O × 100%, O > 0 | 75%; 120 → 150 B gives −25% (expansion) |
| Simplified sync overhead | count of sync operations × assumed per-sync cost; all other cost ignored | 60 × 3 ms = 180 ms; groups of 10 → 6 × 3 ms = 18 ms; not measured |
| SHA-256 digest length | 256 bits ÷ 8 = 32 B; 4 bits per hexadecimal digit | 64 hex digits; not the file size |

In the compression rows, O and C are mathematical size variables, not evidence labels. For media, RGB means red, green, blue; RGBA adds alpha; fps means video frames per second. PCM frame count is distinct from individual channel sample count. Fractional or padded layouts, variable bitrates, headers, metadata and multiplexing can change the real file length. Ratio is undefined if C=0; percentage reduction undefined if O=0. Treat logical file-size sums and ideal transfer/sync estimates as scoped predictions, never benchmarks. No instruction here changes access permissions or requests filesystem synchronization.

### 6.1 Your formula revision record

| Date | Lesson/formula | Variable definitions and units | Assumptions | Fresh calculation | Independent check | Error/retest |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

## 7. Evidence ledger — one row per measurement or reasoning result

Record predictions before inspecting. Use a stable evidence ID (e.g. `G-09-01`, an alias only). Record one row per file property, hash, check or calculation, not an aggregate row standing in for missing measurements. Link private artifacts by alias; never copy protected reference hashes into the observed column. Separate a source reference (S/C/D/V), actual observation O, inference I and unknown U. For paper-only work, put `U/not observed` in the actual field and record reasoning separately. Preserve the original and corrected results.

| Evidence ID | Lesson / case / date-timezone | OS / filesystem / tool version or U | Sanitized path or artifact alias | Action and read/write scope | Expected + label + reference | Actual result + label | Match/fail/U | Assumption / limitation / next step |
|---|---|---|---|---|---|---|---|---|
| EX-09-01 (illustration) | 09 / G / not attempted | U | `dataset/docs/notes.txt` | Paper UTF-8 count only | C: 9 B, UTF-8 no BOM LF | U: not observed | Pending | Need actual safe inspection; no claim of measurement |
| — | — | — | — | — | — | — | — | — |

### 7.1 Canonical case and inventory contract

Use the roadmap §6 fixtures and manifests. The following are supplied case expectations, not measured outputs.

| Case | Expected records | Counts / expected total | Canonical file count / bytes |
|---|---:|---|---|
| G | 2 | 3 + 5 = 8 | 9 / 3977 B |
| I | 2 | 4 + 7 = 11 | 9 / 3981 B |
| P | 2 | 8 + 11 = 19 | 9 / 3980 B |
| M | 2 | 2 + 9 = 11 | 9 / 3976 B |

Shared case media are identical by design. Six other files differ by case. A reduced live route must still meet the allowed minimum (CSV, JSON, YAML and notes) and actual live hash/mutation/restore requirements. Record canonical paper inventory separately from the actual subset; do not invent hashes for unavailable files. Keep protected baseline outside dataset, and never adjust it to conceal a mismatch.

```text
dataset/
├── config/
│   └── config.yaml
├── data/
│   ├── records.csv
│   ├── signature.bin
│   └── summary.json
├── docs/
│   ├── notes.txt
│   └── repeat.txt
└── media/
    ├── clip.mp4
    ├── tile.png
    └── tone.wav
```

The case-level inbox, backup, evidence, mutation and restored directories are separate from `dataset/`. This is the fixture tree, not an addition to the curriculum tree. Count 9 regular files and 4 child directories under dataset. For each case, duplicate this table in your working notes or use an equivalent separate private ledger; enter expected values from the proper case manifest and actual results independently.

| Relative path from dataset | Expected length / digest (S/C/V) | Actual length / digest (O or U) | Type and semantic check | Evidence ID / disposition |
|---|---|---|---|---|
| `config/config.yaml` | — | — | — | — |
| `data/records.csv` | — | — | — | — |
| `data/signature.bin` | — | — | — | — |
| `data/summary.json` | — | — | — | — |
| `docs/notes.txt` | — | — | — | — |
| `docs/repeat.txt` | — | — | — | — |
| `media/clip.mp4` | — | — | — | — |
| `media/tile.png` | — | — | — | — |
| `media/tone.wav` | — | — | — | — |

### 7.2 Integrity and recovery comparison log (per case)

Use the prescribed lab/project procedures, not this record template as a substitute for them. Before mutation and restore, confirm approved workspace, bounds, original tree and trusted baseline. Record actual hashes from the selected local SHA-256 tool, compare case-insensitively for hex digits and exactly for path spellings. The controlled change occurs only on a disposable copy of notes; the original and verified backup must remain unchanged. Restore to a fresh separate destination and compare exact file and directory sets, sizes, digests and selected semantics. A same-workspace backup is a logical learning copy, not independent disaster protection. Never delete the original to simulate disaster.

| Checkpoint | Reference / expected outcome | Actual evidence ID(s) / result | Decision |
|---|---|---|---|
| Canonical or declared reduced route | Declared path set and original source agreement | — | Pending |
| Protected baseline | Outside dataset, correct paths/lengths/digests, unchanged | — | Pending |
| Backup | Exact expected structure and bytes | — | Pending |
| Mutation copy | Controlled change, digest differs from original reference | — | Pending |
| Original and backup recheck | Both remain unchanged | — | Pending |
| Separate destination | New destination, no overwrite, no extra/missing files | — | Pending |
| Restored bytes | All actual expected files match length and SHA-256 | — | Pending |
| Restored semantics | Selected CSV/JSON/YAML and applicable metadata/functional checks | — | Pending |
| Limitations | Same failure domain, unverified metadata, missing tools or U | — | Pending |

If a required comparison fails, mark fail and hold progression; retain baseline, investigate the discrepancy safely, and retry only in a new permitted destination after remediation. Matching bytes support integrity within tested scope, not authenticity or crash survival.

### 7.3 Case progress register

| Case | Required deliverables | Evidence alias / score / date / blockers |
|---|---|---|
| G — [guided lab](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) | Preflight, inventory/path trace, metadata and permissions, format and byte checks, media/compression math, protected hash manifest, verified backup/mutation/restore, durability diagram | Pending |
| I — [independent practice](Labs/02-independent-practice-and-evidence.md) | Fresh case and independent reasoning, distinct inventory and observations, failure scenarios, actual mismatch and restore, remediation | Pending |
| P — [assessed project](Projects/01-organize-inspect-and-verify-a-sample-dataset.md) | Fresh case, reproducible evidence package, all 12 rubric criteria at 2 (24/24), actual restore and P-R supplied scenario labeled S | Pending |
| M — [fresh mastery](module-review-and-mastery-check.md) | Eight independent practical tasks and separate knowledge gate; fresh case, not copied G/I/P | Pending |

Read [Labs/README.md](Labs/README.md) before G and [Projects/README.md](Projects/README.md) plus [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) before P. Case P-R is a paper scenario, not observed corruption. Optional ZIP metrics are observed only if safely measured; use the assigned paper example otherwise. Never claim archive or crash testing based on calculation.

## 8. Mistakes, remediation and spaced recall

Keep errors visible. Classify the root cause: prerequisite gap, unit error, wrong platform assumption, invalid scope/namespace, incorrect format interpretation, unsupported durability claim, unsafe action, missing observation or other. Explain why your initial reasoning failed and how the correction was checked. If a safety boundary was breached, stop and protect data; no unsafe recovery action for the sake of a score. An unresolved serious safety or evidence problem blocks progression.

| Error ID / date | Lesson or case | Original reasoning / result | Cause and consequence | Corrected reasoning / reference | Fresh variant / safe method | Actual retest result and score / date |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

After each block, explain mechanisms closed notes and solve a new variation. Record actual revisit dates (target 24 hours and one week after block completion). If either revisit is incomplete, schedule a new attempt in your notes; do not mark success based on a planned date.

| Block | Closed-notes explanation / fresh calculation | First review date / score | +24 h actual date / result | +1 week actual date / result | Remediation ID |
|---|---|---|---|---|---|
| 01–06 namespace/identity | — | — | — | — | — |
| 07–08 access/protection | — | — | — | — | — |
| 09–11 bytes/formats/media | — | — | — | — | — |
| 12 compression | — | — | — | — | — |
| 13–15 durability/integrity | — | — | — | — | — |
| G/I/P/M integration | — | — | — | — | — |

## 9. Mastery tracker and module exit record

For each lesson and case, score 0/1/2 using §1.1 only after reviewing independent evidence. Do not award 2 merely because an example was copied. Keep lesson-specific checks in each actual lesson and case acceptance requirements authoritative.

| Competency | Date | Evidence ID / expected skill | Score | Error / remediation and retest |
|---|---|---|---|---|
| 01 | — | Count regular files and directories separately; total 46 + 79 + 120 B; redraw the nine-path dataset and four child directories. | Pending | — |
| 02 | — | Resolve six lesson cases and link counterexample. Explain `C:notes.txt` versus `C:\notes.txt`; state why normalization does not prove existence or containment. | Pending | — |
| 03 | — | Compare two case variants under stated sensitive/insensitive rules; design portable names and classify misleading extension. | Pending | — |
| 04 | — | Interpret supplied/observed metadata; compare mtime, ctime, birth and access time; compute name-summed vs distinct-object logical bytes. | Pending | — |
| 05 | — | Compare NTFS, FAT32, exFAT, ext4, XFS, Btrfs, APFS at A depth; calculate FAT32 2^32 − 1 B boundary. | Pending | — |
| 06 | — | Predict hard-link count, dangling symlink and last-name removal with open reference; distinguish shortcut and independent copy. | Pending | — |
| 07 | — | Trace read/seek/short read on known bytes, compare duplicated and independently opened descriptors; explain read/write/append/read-write modes. | Pending | — |
| 08 | — | Convert symbolic to octal and back (0640, 0750, 0710); contrast directory search/list/create with file read/write/execute. | Pending | — |
| 09 | — | Count UTF-8 bytes for a fresh non-ASCII example including newline; distinguish code points from bytes and visible text. | Pending | — |
| 10 | — | Use trusted restricted profiles; trace quoted CSV field, JSON total, YAML Boolean versus string; identify invalid syntax vs wrong business value. | Pending | — |
| 11 | — | Calculate raw image, PCM and video sizes under stated assumptions; estimate encoded payload by average bitrate; distinguish measured encoded lengths. | Pending | — |
| 12 | — | Compute ratio, savings and reduction including expansion case; inspect allowlist and reject traversal/collisions/links on paper. | Pending | — |
| 13 | — | Explain read cache hit, writeback, flush vs sync, and compare sync cost per write vs grouped requests under stated assumptions. | Pending | — |
| 14 | — | Predict live-name visibility vs crash durability before/after relevant sync; explain same-filesystem scope, open readers and cross-FS moves. | Pending | — |
| 15 | — | Explain SHA-256 lengths, compare exact path sets, sizes, hashes and semantics; plan live mismatch and separate restore in cases. | Pending | — |
| G | — | Guided evidence and live integrity/restore | Pending | — |
| I | — | Independent case and live integrity/restore | Pending | — |
| P | — | Project rubric and evidence package | Pending | — |
| M1 | — | Preflight, namespace and manifest plan | Pending | — |
| M2 | — | Metadata, permission and link reasoning | Pending | — |
| M3 | — | Format validation and encoding | Pending | — |
| M4 | — | Media calculations | Pending | — |
| M5 | — | Compression and archive safety | Pending | — |
| M6 | — | Actual protected baseline, backup and mutation | Pending | — |
| M7 | — | Actual new restore and full subset verification | Pending | — |
| M8 | — | Durability and supplied mismatch diagnosis | Pending | — |

### 9.1 Assessment register

| Gate | Required threshold | Actual result / evidence | Status |
|---|---|---|---|
| Entry diagnostic | ≥12/14; Q1, Q4, Q8, Q11–14 all correct; prerequisites or remediation | — | Pending |
| Theory | All 15 core lesson competencies at 2; awareness accurately explained | — | Pending |
| Formative questions | ≥38/45; Q6, Q18, Q24, Q30, Q36, Q39, Q42, Q44, Q45 correct | — | Pending |
| Guided G / Independent I | All required evidence and independent core competencies, including actual hash and restore | — | Pending |
| Project P | All twelve criteria at 2; 24/24; no automatic hold | — | Pending |
| Summative knowledge | ≥17/20; Q4, Q7, Q9, Q12, Q15, Q16, Q18, Q19, Q20 correct | — | Pending |
| Mastery practical M | M1–M8 all pass, required core scores 2; essential live steps verified | — | Pending |
| Notes and evidence | All fifteen entries, assumptions, glossary, formulas, corrected errors, G/I/P/M evidence and actual scores complete | — | Pending |
| Safety and evidence integrity | No unresolved safety/evidence violation or failed required integrity/restore check | — | Pending |

These thresholds are instructional design decisions, not professional certification. Formative half credit for incomplete explanations is permitted only in the formative bank; critical items must be correct. Summative scoring is one point per fully correct answer. No score offsets missing live evidence or failed required criteria. See [module-review-and-mastery-check.md](module-review-and-mastery-check.md) for the final assessment.

### 9.2 Final self-review

- [ ] All fifteen lesson entries are my own explanations with mechanisms, calculations or checks, assumptions, evidence, transfer and independent retests.
- [ ] Glossary reviewed for every required term; formula card independently checked using fresh variations.
- [ ] Actual observations and supplied/reference facts clearly separated; failed attempts retained and corrected; private information omitted.
- [ ] G, I, P and M evidence complete, including protected reference, actual changed digest, preserved original and verified fresh restore.
- [ ] All prerequisite, formative, project and summative gates satisfied without compensation or unsupported claims.
- [ ] Review dates and remediation recorded; unresolved optional fields marked U with allowed alternatives.
- [ ] Independently reviewed required evidence before claiming mastery; no outstanding serious safety or integrity issue.

Final decision (Pending / Hold / Pass): **Pending**  
Learner date and evidence alias: —  
Independent review date and evidence alias: —  
Remaining limitations and corrective actions: —

Do not advance to `11-Terminal-Shell-and-Linux-Fundamentals/` while essential live hash/restore or serious safety/evidence issues remain unresolved. On passing this module, carry forward your understanding of paths, file operations, permissions, encoding, data organization and verification; detailed terminal administration belongs to the next module.
