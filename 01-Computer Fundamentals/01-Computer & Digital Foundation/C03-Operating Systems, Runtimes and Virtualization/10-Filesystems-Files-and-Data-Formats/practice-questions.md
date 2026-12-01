# Module 10 — Formative practice questions

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `practice-questions.md` |

**Assessment type:** formative, independent knowledge and reasoning practice.  
**Question bank:** 45 original questions, three per theoretical lesson.  
**Readiness threshold:** at least 38/45 complete correct answers and all nine critical questions fully correct.  
**Study order:** use throughout lessons 01–15; complete the full independent attempt before the final module review.  
**Required materials:** this question bank, paper or a local plain-text note, calculator, and a private learning workspace if a separate approved practical activity is needed. No programming or terminal fluency is assumed.

## 1. Purpose and learning objectives

This assessment develops the ability to reason about stored data rather than merely remember terminology. A learner should be able to explain how an application reaches a filesystem object, resolve a path within stated assumptions, distinguish file names from content and identity, calculate logical byte counts, interpret permissions and format contracts, compare compressed and raw data, and explain the conditions for safe recovery.

The 45 questions integrate the entire theory sequence. Questions are short, but a complete response must include each requested subpart. Draw diagrams using named objects and arrows; show mathematical units and assumptions; distinguish platform-specific facts from general concepts. If a prompt asks why an operation is unsafe, explain both the mechanism and a safe decision. Correct answers should demonstrate understanding, not merely a memorized number.

This is a knowledge gate, not a replacement for either laboratory, the assessed project or the summative assessment. Passing it does not establish live filesystem observations, data recovery capability, production readiness, professional certification or mastery of later engineering topics. Complete the separate guided G, independent I, project P and final M evidence requirements as specified in their own files.

### 1.1 Prerequisite readiness

- Review [the module entry guide](README.md) and its readiness and safety requirements.
- Recall Module 02: bits, bytes, hexadecimal, integer ranges and decimal/binary units.
- Recall Modules 05 and 06: volatile memory, storage media, capacity, caching and failure domains.
- Recall Modules 08 and 09: processes, OS-managed resources, memory pages and page cache.
- Use the lesson-by-lesson map in Section 3 after reviewing each theoretical file. Do not attempt to learn advanced filesystem administration, cryptographic design or codec implementation here.
- Use [learning notes](learning-notes.md) for remediation and revision, not during an independent scored attempt.

## 2. Attempt method, scoring and safety

### 2.1 Original assessment instructions

Use these 45 formative questions (three per lesson). Work closed notes first, with calculator permitted. Answers follow the table; score one point for complete correct answer, half for incomplete explanation in practice only, then remediate. Threshold ≥38/45, all critical Q6, Q18, Q24, Q30, Q36, Q39, Q42, Q44, Q45 correct. This threshold does not replace the project and final gate. All examples are paper unless explicitly tied to your safe sandbox. Do not run them as commands.

### 2.2 How to use this file

1. After each lesson, answer its three questions independently without looking at the key. Mark uncertainty rather than guessing at observations. Use a calculator for arithmetic only.
2. Write each question number, answer, reasoning and units in your own notes. When a diagram is requested, draw it instead of replacing it with a list of unrelated terms. Answer every subpart.
3. Finish the complete 45-question closed-notes attempt before opening Sections 6–7 for scoring. If you already viewed answers during formative study, record that exposure; repeat after a suitable interval and demonstrate understanding on equivalent changed-input problems during remediation. Do not present a memorized retest as independent evidence.
4. Preserve first-attempt answers. Score against the original key and the expanded full-credit guidance. Record corrections separately and explain what changed in your understanding.
5. Revisit any weak lesson and independently solve a new variant using the remediation method. A reviewer can check whether you can explain the mechanism without prompting.
6. Recheck the whole threshold, critical questions and any safety gaps. Record the result in learning notes. Complete separate lab/project/mastery gates before advancing.

### 2.3 Scoring contract

| Assessment status | Score for this question | Meaning |
|---|---:|---|
| Complete and independently correct | 1 | All requested outputs, units, assumptions and explanations are correct. |
| Partially correct | 0.5 in practice only | Some reasoning is correct, but a required subpart, unit, distinction or caveat is missing. |
| Incorrect, missing, unsupported or unsafe | 0 | The required concept is not demonstrated or the proposed action is unsafe. |

Track two separate scores: the **strict gate score**, counting only complete correct answers, and the optional practice score, which may include half points. Let F be the number of fully correct answers and H the number of partial answers (F + H ≤ 45). Strict score = F/45; practice points = F + 0.5 × H. The strict pass rule is F ≥ 38 and every critical question fully correct, with no unresolved safety or evidence violation. Half points never turn a critical item into a pass or make the strict gate pass. If a result is uncertain, do not award full credit until the reasoning is verified.

The threshold is 38/45 = 84.444…%. There are 9 critical questions and 36 noncritical questions. If all critical questions pass, at least 29 of the noncritical questions must pass. At most seven questions can remain not fully correct under the numerical gate, and none may be critical. This does not waive the separate requirement to demonstrate all core lesson competencies independently.

### 2.4 Mandatory safety boundaries

The question bank is a **paper assessment**. Example path names, archive entries, permission bits, file access modes and crash scenarios are inputs for reasoning, not commands or instructions to create hazardous conditions. Do not execute unfamiliar scripts, extract untrusted archives, open untrusted active content, overwrite original data, change ACLs, create actual dangerous links, alter mounts, clear caches, force power interruption or simulate real filesystem corruption. There is no requirement to touch real user or business data.

For separately assigned live activities, follow [laboratory orientation](Labs/README.md): ordinary account; new private local, nonsynced, learner-owned case folder; ≥128 MiB free; known fixtures only; ≤1 MiB per file, ≤4 MiB dataset, ≤32 MiB workspace, ≤100 created files; one bounded foreground operation and stop if a command exceeds 30 seconds. No administrative privileges or unsafe recovery. Live hash/mutation and separate-destination restore are still required in the practical gates; paper answers cannot substitute for them.

### 2.5 Evidence notation and mathematical conventions

| Label | Meaning |
|---|---|
| S | Supplied synthetic scenario or input, not a real measurement. |
| C | Calculated or logically derived result. |
| D | Documented fact; specify the platform or model. |
| O | Actual learner observation, supported by evidence from an approved activity. |
| I | Inference or hypothesis, not an established cause. |
| U | Unknown or unavailable information. |
| V | Author verification, not an observation by the learner. |

The letter I in evidence means inference; Case I is the independent laboratory. The letter O in a compression formula means original logical input length; it is not an observation label. B = byte = 8 bits; b = bit. KiB = 1024 B; MiB = 1024² B; GiB = 1024³ B. Decimal kB = 1000 B, MB = 1000² B, GB = 1000³ B. Mb/s uses decimal millions of bits per second, not megabytes per second. Unless specified otherwise, file lengths refer to logical bytes, not disk allocation. Octal modes use a leading zero in the supplied examples; offset examples begin at zero. Treat platform-specific questions within the stated model, with ordinary successful operations and no concurrent mutation unless a question specifies otherwise. Do not fill unknown allocation, metadata, physical persistence or compatibility fields with guessed values.

## 3. Lesson-to-question mapping

Use this map for practice scheduling and targeted revision. Critical designations are unchanged from the roadmap. All questions remain in the original sequence; the map is not a second question bank.

| Lesson | Focus | Questions | Critical questions |
|---|---|---|---|
| [01 — files directories and directory trees](01-files-directories-and-directory-trees.md) | Namespace, objects, logical sizes | Q1–Q3 | — |
| [02 — absolute relative paths and working directory](02-absolute-relative-paths-and-working-directory.md) | Path resolution and destination safety | Q4–Q6 | Q6 |
| [03 — file names extensions hidden files and case sensitivity](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | Extensions, hidden status, case rules | Q7–Q9 | — |
| [04 — filesystem metadata timestamps and file identifiers](04-filesystem-metadata-timestamps-and-file-identifiers.md) | Metadata, identity and logical sizes | Q10–Q12 | — |
| [05 — mount points drive letters and filesystem types](05-mount-points-drive-letters-and-filesystem-types.md) | Volumes, filesystem types and limits | Q13–Q15 | — |
| [06 — inodes hard links and symbolic links intuition](06-inodes-hard-links-and-symbolic-links-intuition.md) | Links and open-reference lifetime | Q16–Q18 | Q18 |
| [07 — file descriptors handles and open read write close](07-file-descriptors-handles-and-open-read-write-close.md) | File access and offsets | Q19–Q21 | — |
| [08 — file permissions ownership and access control](08-file-permissions-ownership-and-access-control.md) | Permissions and access control | Q22–Q24 | Q24 |
| [09 — text versus binary files and line endings](09-text-versus-binary-files-and-line-endings.md) | UTF-8 and line endings | Q25–Q27 | — |
| [10 — csv json yaml and plain text format awareness](10-csv-json-yaml-and-plain-text-format-awareness.md) | Structured formats and parser safety | Q28–Q30 | Q30 |
| [11 — images audio and video as digital data](11-images-audio-and-video-as-digital-data.md) | Media payloads and encoded rates | Q31–Q33 | — |
| [12 — lossless lossy compression and archives](12-lossless-lossy-compression-and-archives.md) | Compression and archive safety | Q34–Q36 | Q36 |
| [13 — buffered io os page cache and flush fsync intuition](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) | Buffering and synchronization | Q37–Q39 | Q39 |
| [14 — journaling atomic renames and crash recovery intuition](14-journaling-atomic-renames-and-crash-recovery-intuition.md) | Journaling and atomic publication | Q40–Q42 | Q42 |
| [15 — checksums integrity backups and restore verification](15-checksums-integrity-backups-and-restore-verification.md) | Integrity and verified restoration | Q43–Q45 | Q44, Q45 |

## 4. Original formative question bank — 45 questions

Complete this section before opening the answer key. The critical questions are Q6, Q18, Q24, Q30, Q36, Q39, Q42, Q44 and Q45. Keep the original numbering when recording your answer.

| # | Question |
|---:|---|
| 1 | A tree `root/data/a`, `root/data/b`, `root/docs/c` has how many regular files and child directories under root? |
| 2 | Logical sizes 5, 7 and 20 B: sum payload; does this equal allocated disk usage? |
| 3 | Explain filesystem, directory entry and storage device in one connected diagram. |
| 4 | Unix cwd `/lab/dataset/data`: resolve `../docs/notes.txt`. |
| 5 | Windows `C:notes.txt` versus `C:\notes.txt`: which is fully qualified? |
| 6 | Why can lexical `link/../x` simplification differ from real lookup, and why verify destination? |
| 7 | A `.png` file contains ASCII `hello`; what does extension prove? |
| 8 | Can hidden file status prevent an authorized process reading it? |
| 9 | On case-insensitive, case-preserving storage, compare `Train.csv` and `train.csv`. |
| 10 | Is Unix `ctime` creation time? What does `mtime` generally represent? |
| 11 | Two same-device names share ID 20, length 8; another ID 21 length 8. Sum name lengths and unique logical lengths. |
| 12 | Can matching timestamp and size prove content equality? What else is needed? |
| 13 | Two drive letters are shown. Must there be two disks? Explain. |
| 14 | Compute FAT32 conventional maximum file length in bytes and assess an exactly 4 GiB file. |
| 15 | Distinguish a mount point from a filesystem type; compare ext4 and Btrfs at awareness depth. |
| 16 | Hard names a,b refer to one inode; symlink s refers to a. What is target hard-link count? |
| 17 | Rename a to c; what happens to b and s, assuming no new a? |
| 18 | Why is a hard link not an independent backup? What happens with an open reference after last unlink? |
| 19 | Binary file `ABCDE`; read 2, seek absolute 3, read 4. What bytes and offsets? |
| 20 | Compare two independent opens and duplicated FD; do their offsets necessarily share? |
| 21 | Why can `w` mode be dangerous and close insufficient for durability? |
| 22 | Convert `rw-r-----` to octal and interpret group rights. |
| 23 | Directory mode 0710: what can a group member (not owner) normally do, assuming ancestors searchable? |
| 24 | Does regular file read permission imply permission to traverse parent directory? Why avoid changing ACLs? |
| 25 | UTF-8 `Aé` plus LF: bytes, size and code point count. |
| 26 | Replace LF with CRLF and add UTF-8 BOM. New byte count? |
| 27 | Why can text display be same while byte hashes differ? |
| 28 | CSV `a,"red,blue",3`: fields and count. |
| 29 | JSON object with trailing comma vs object with wrong total: classify. |
| 30 | YAML `strict: "true"` vs `strict: true` and why not load unknown YAML or auto-open untrusted CSV in spreadsheet? |
| 31 | Tightly packed 800×600 RGB8 image: raw bytes? |
| 32 | 8 kHz mono PCM16 for 2 s: frames and raw bytes? |
| 33 | Video average 5 Mb/s for 12 s, no overhead/audio: payload bytes; why not derive codec from extension? |
| 34 | 8000 B original, 2000 B archive: ratio, reduction, savings? |
| 35 | 120 B input, 150 B archive: ratio/reduction; what happened? |
| 36 | Archive names include `../escape`, duplicate expected path or symlink; safe response? |
| 37 | Identify library buffer, OS page cache and device cache in write path; dirty page meaning? |
| 38 | 60 writes, extra sync cost 3 ms each; compare sync each versus groups of 10, no other cost. |
| 39 | File fsync succeeded; is a newly created name necessarily durable? What assumptions matter? |
| 40 | What does metadata journaling seek to protect, and what does it not guarantee? |
| 41 | Why does cross-filesystem move not necessarily provide atomic rename? |
| 42 | After rename but before directory sync, what can be said about live visibility vs crash durability? |
| 43 | SHA-256 digest bit/byte/hex length; contrast CRC and cryptographic hash. |
| 44 | A restored dataset matches count/size but one SHA-256 differs. Pass? Why not change baseline? |
| 45 | Why is same-drive backup copy not independent disaster protection, and what must a restore verify? |

## 5. First-attempt submission checkpoint

Before reading further, capture an independent first attempt. Record date/timezone, lesson coverage, whether notes were closed, whether any help or previous answer exposure occurred, and a reference to your private answer sheet. A small plain-text note is sufficient. Do not include personal file paths, usernames, real device identifiers or confidential data.

| Attempt field | Learner record (complete yourself) |
|---|---|
| Attempt identifier and date/timezone | |
| Prior lesson coverage | |
| Closed-notes condition / prior answer exposure | |
| Calculator used (if any) | |
| Private answer-sheet alias | |
| Questions attempted / 45 | |
| Uncertain questions and initial hypotheses | |
| Safety or evidence issue, if any | |

For each question use a row such as the following. Copy the empty template as needed; never copy the answer key into the first-attempt column. A blank cell is an unfinished response, not evidence of zero bytes or a failed physical operation.

| Question | Independent answer or diagram reference | Calculation and assumptions | Evidence label | Strict score (after review) | Remediation reference |
|---|---|---|---|---|---|
| Q___ | | | | | |

**Stop here until the independent attempt has been recorded.** Sections 6–7 contain answers and scoring guidance. If you are using only three questions after a lesson, cover the rest of the key and do not inspect answers for later lessons.

---

## 6. Original answer key (formative)

The following key preserves the roadmap's answers. The additional guidance in Section 7 clarifies what full credit requires without introducing new assessed questions or modifying the original scoring threshold.

1. Three regular files and two child directories (`data`, `docs`). 2. 32 B logical payload, physical allocation unknown. 3. App path/entry→file object→filesystem maps bytes/metadata to storage; storage provides blocks, filesystem organizes. 4. `/lab/dataset/docs/notes.txt`. 5. `C:\notes.txt` fully qualified; `C:notes.txt` drive-relative. 6. Real traversal follows link targets and permissions/mount semantics; lexical normalization may identify wrong destination, so validate actual intended scope; do not act on unknown links. 7. It suggests PNG/association only, not actual format; `hello` lacks PNG signature. 8. No; hidden is not access control. 9. Same lookup name may collide, spelling preserved. 10. ctime status change, mtime content modification; birth time distinct/possibly unavailable. 11. 24 B name sum, 16 B unique logical, not allocation. 12. No, compare exact bytes or trusted cryptographic hash and relevant identity/context. 13. No, letters can map to volumes/partitions on same disk or remote mappings. 14. `2^32−1=4,294,967,295 B`; 4 GiB=4,294,967,296 B exceeds by 1. 15. Mount attaches namespace; type is implementation; ext4 journals metadata in common configuration, Btrfs COW and checksum capabilities with exceptions. 16. 2, symlink not hard count. 17. b still points to inode, s dangling if a absent. 18. Shared object mutations affect both; last hard name removal may leave object alive while open ref exists in POSIX model. 19. `AB` offset 2, seek 3, `DE` offset 5; read may be short. 20. Independent opens typically have separate descriptions/offsets; duplicated FDs share. 21. w can truncate existing content; close may release/flush but doesn't guarantee persistence. 22. 0640, group read only. 23. Search/traverse known names with other required rights; not list/read directory names nor create. 24. No, ancestor search needed; changing ACLs risks unauthorized exposure, do read-only inspection. 25. `41 C3 A9 0A`, 4 B, 3 code points including LF. 26. 5+3=8 B. 27. Newlines, BOM, normalization or different encoding can differ. 28. Three fields: a, red,blue as one label, 3 string field. 29. Trailing comma invalid strict JSON; wrong total syntactically valid but semantic failure. 30. String vs Boolean; unsafe deserialization or formula evaluation can execute unintended behavior; use tiny trusted data-only examples. 31. 800×600×3=1,440,000 B. 32. 16,000 frames, 32,000 B. 33. `5,000,000×12/8=7,500,000 B`; container supports various encodings. 34. 4:1, 75%, 6000 B. 35. 0.8:1, −25%, expanded 30 B. 36. Reject, no extraction, use allowlisted self-created archive and new destination. 37. User buffer→OS cached pages (dirty = modified pending writeback)→device cache/media; cache layers differ. 38. 60×3=180 ms vs 6×3=18 ms under assumptions. 39. No; containing directory sync may be needed on Linux, device/filesystem/platform and failure model matter. 40. Filesystem consistency of journaled metadata, not all app data or multi-file transaction. 41. POSIX same-filesystem constraints, other move may copy/delete; no universal atomicity. 42. Live destination may show new version atomically; no unconditional post-crash guarantee before needed sync. 43. 256 bits=32 B=64 hex digits; CRC error detection, SHA-256 designed for cryptographic resistance, collisions possible. 44. Fail byte integrity; preserve reference, investigate with source/backup, changing baseline destroys evidence. 45. Same failure domain; verify exact path set, sizes, hashes, selected semantics and required metadata/dependencies; separate destination, no overwrites.

## 7. Detailed full-credit guidance and diagnostic explanations

These explanations are for review after submission. They expand the original key with assumptions, units, common errors and actionable feedback. Equivalent technically correct reasoning is accepted; exact wording is not required. For the critical questions, all requested safety or reliability distinctions must be present. The scenarios remain supplied inputs (S), and solutions are calculations or reasoning (C/D), not observations (O).

### Q1 — Counting names and directory structure

**Full-credit reasoning:** Count three leaves `a`, `b`, `c` as regular files. The immediate child directories of `root` are `data` and `docs`; `root` is not its own child. Count only the stated tree.

**Common mistake and remediation:** Do not count directories as file leaves, or count the root among its own children.

### Q2 — Logical versus allocated size

**Full-credit reasoning:** Add 5 + 7 + 20 = 32 B of logical contents. Disk allocation cannot be inferred; filesystem block size, sparse regions, compression, sharing and metadata can affect it.

**Common mistake and remediation:** Do not round each logical file length to an assumed block size.

### Q3 — Filesystem relationship

**Full-credit reasoning:** A satisfactory diagram connects the application path to a directory entry and file object, then connects filesystem mapping of data and metadata to the underlying storage device. The diagram is conceptual, not a claim that every filesystem uses one implementation.

**Common mistake and remediation:** Do not describe a directory entry as the physical disk or imply every file occupies contiguous blocks.

### Q4 — Relative pathname

**Full-credit reasoning:** Starting from `/lab/dataset/data`, `..` moves one level to `/lab/dataset`; append `docs/notes.txt`. Result `/lab/dataset/docs/notes.txt` under lexical assumptions. Actual lookup also depends on existence, links and permissions.

**Common mistake and remediation:** Do not remove both `data` and `dataset`.

### Q5 — Windows drive-relative path

**Full-credit reasoning:** `C:\notes.txt` starts at the root of drive C and is fully qualified in the usual Windows drive-path form. `C:notes.txt` is relative to the current directory associated with drive C.

**Common mistake and remediation:** A colon alone does not make a Windows path absolute.

### Q6 — Critical — lexical and real traversal

**Full-credit reasoning:** A symlink can resolve to a directory somewhere other than its lexical parent. For example, on paper, if `/lab/link` refers to `/other/sub`, `/lab/link/../x` can resolve through the link to `/other/x` rather than `/lab/x`. Actual lookup also depends on mount, access and filesystem rules. Verify the actual intended destination is in the safe owned scope; stop at uncertainty.

**Common mistake and remediation:** Do not equate a normalized text path with a safe physical destination; no real link creation is necessary.

### Q7 — Extension versus bytes

**Full-credit reasoning:** The suffix `.png` suggests a format or association; ASCII `hello` alone is not a valid PNG file and lacks the expected PNG signature. Content and format validation are separate from naming.

**Common mistake and remediation:** Renaming a file does not convert its contents.

### Q8 — Hidden versus access control

**Full-credit reasoning:** Hidden status controls typical presentation or listing behavior, not access authorization. An authorized process that can resolve and read the file is not blocked merely because the name or attribute is hidden.

**Common mistake and remediation:** Do not use hidden naming as confidentiality protection.

### Q9 — Case sensitivity

**Full-credit reasoning:** On the stated case-insensitive, case-preserving configuration, these spellings ordinarily identify the same lookup name and may collide, although original casing may be preserved for display. Other configurations can distinguish them.

**Common mistake and remediation:** Do not claim every Windows, macOS or Linux filesystem behaves identically.

### Q10 — Timestamp interpretation

**Full-credit reasoning:** Unix-like `ctime` records status/metadata change (and can also change when content changes); it is not creation time. `mtime` normally records content modification. Birth time, where supported, is separate.

**Common mistake and remediation:** Do not infer exact creation chronology from ctime.

### Q11 — Aliases and unique logical bytes

**Full-credit reasoning:** Three names each refer to an 8 B logical file, so the name-based sum is 3 × 8 = 24 B. IDs 20 and 21 within the supplied same-device/time model identify two objects, so unique logical length is 2 × 8 = 16 B. Neither establishes physical allocation.

**Common mistake and remediation:** A different ID in another filesystem or at another time is not directly comparable; do not count an alias as an independent data copy.

### Q12 — Metadata is not content verification

**Full-credit reasoning:** Timestamp and logical size can coincide for different contents. Compare exact bytes or compute a cryptographic hash against a trusted expected reference, with the correct path and version context. Matching cryptographic hashes provide strong evidence, not absolute proof.

**Common mistake and remediation:** Do not claim size, mtime or ID alone proves byte equality.

### Q13 — Volumes and physical devices

**Full-credit reasoning:** Letters are namespace mappings and may refer to distinct volumes on one device, volumes on different devices, or remote resources. Two displayed letters do not prove two physical drives.

**Common mistake and remediation:** Separate the filesystem namespace from physical hardware topology.

### Q14 — FAT32 file length boundary

**Full-credit reasoning:** The conventional maximum length is 2^32 − 1 = 4,294,967,295 B. Exactly 4 GiB is 4 × 1024³ = 4,294,967,296 B, one byte larger. A single file of exactly that size exceeds the conventional limit. This is a file-length limit, not volume capacity.

**Common mistake and remediation:** Do not substitute decimal 4 GB, or actually create a huge test file.

### Q15 — Mount and filesystem implementation

**Full-credit reasoning:** A mount attaches a filesystem namespace at a location. A type describes its representation and mechanisms. Common ext4 configurations use metadata journaling; Btrfs uses copy-on-write and supports checksums with scope/configuration exceptions. Neither label alone proves durability or recovery behavior.

**Common mistake and remediation:** Do not confuse a mount location, a filesystem type, and a disk.

### Q16 — Hard-link count

**Full-credit reasoning:** In the stated model, names `a` and `b` are the two hard links to one inode. `s` is a separate symbolic link with a pathname target, so the target hard-link count remains two.

**Common mistake and remediation:** Do not count the symlink as a third hard link.

### Q17 — Rename and symbolic target

**Full-credit reasoning:** Assume the rename succeeds, `c` is an appropriate destination, and no new `a` appears. `b` still refers to the same underlying object, while `s` still contains the old path `a`; it is dangling under these assumptions.

**Common mistake and remediation:** Renaming the target does not generally rewrite a symlink’s stored pathname.

### Q18 — Critical — links are not independent backups

**Full-credit reasoning:** Hard links alias one underlying file object; edits to the object can be observed through both names. They do not preserve an independent old copy. In a POSIX-style local model, removing the last hard name can leave the object accessible through an open reference until remaining references close. No crash guarantee follows. Use a separate verified copy for backup.

**Common mistake and remediation:** Do not claim that removing the last name always immediately releases all underlying data.

### Q19 — Binary read and seek trace

**Full-credit reasoning:** Starting offset 0, read 2 yields `AB` and offset 2. Seek absolute 3 sets offset 3 (byte `D`). A request to read 4 obtains only `DE` before EOF, moving offset to 5. Requested count is not guaranteed returned count.

**Common mistake and remediation:** Do not count offsets from 1 or assume read pads the file with bytes.

### Q20 — Open descriptions and duplicated descriptors

**Full-credit reasoning:** Two independent POSIX-style opens ordinarily create separate open file descriptions with independent offsets. Duplicating a descriptor creates another reference to the same open file description, so those offsets are shared. File identity is separate from open state.

**Common mistake and remediation:** Do not equate a file descriptor integer with an inode or assume all opens share positions.

### Q21 — Truncation and close

**Full-credit reasoning:** Write mode `w` in common file APIs can truncate an existing file on open. Closing releases resources and may flush a library buffer, but does not universally establish crash durability; operations can fail. Keep originals protected and use approved sample routes.

**Common mistake and remediation:** Do not open a protected dataset in write mode merely to inspect it.

### Q22 — Octal permission conversion

**Full-credit reasoning:** Owner `rw-` = 4 + 2 = 6; group `r--` = 4; other `---` = 0. Mode 0640. Group read only in the simple permission-bit model; effective access also depends on context.

**Common mistake and remediation:** Do not treat octal digit 4 as write permission.

### Q23 — Directory permission interpretation

**Full-credit reasoning:** 0710 means owner rwx, group --x, other ---. Group search/traverse allows resolving a known name given required ancestor and target permissions, but no directory-name listing (read missing) or creation (write missing) in the simple model.

**Common mistake and remediation:** Directory execute means search/traverse, not executing directory contents.

### Q24 — Critical — ancestor access and ACL safety

**Full-credit reasoning:** Read permission on a regular file alone does not grant path traversal. Directory search permissions and applicable ACL/policy rules matter. Changing ACLs can expose data or undermine system protections; use read-only inspection and document unavailable fields.

**Common mistake and remediation:** Do not attempt to bypass access control or use elevation to obtain a lab result.

### Q25 — UTF-8 bytes and code points

**Full-credit reasoning:** ASCII A = 41, U+00E9 é = C3 A9 in UTF-8, LF = 0A. Hex sequence `41 C3 A9 0A`, 4 B, three Unicode code points including LF (not four characters). The given é is precomposed.

**Common mistake and remediation:** Do not equate code-point count with byte count.

### Q26 — Line ending and BOM

**Full-credit reasoning:** Replace one LF byte with two bytes CR LF (`0D 0A`): 4 − 1 + 2 = 5 B. Prepend UTF-8 BOM (`EF BB BF`): 5 + 3 = 8 B.

**Common mistake and remediation:** The BOM is an optional marker, not a requirement for UTF-8.

### Q27 — Display versus bytes

**Full-credit reasoning:** Different newline conventions, BOM, encoding or Unicode normalization can yield similar visible text but different byte sequences, hence potentially different digests. Byte integrity and semantic/display equivalence are different checks.

**Common mistake and remediation:** Do not claim visually identical text has identical bytes.

### Q28 — CSV quoting

**Full-credit reasoning:** In the stated comma-delimited dialect, the quoted `red,blue` is one field. The three fields are `a`, `red,blue`, `3` (text values before schema conversion). A comma inside the quoted field is not a field separator.

**Common mistake and remediation:** Do not split blindly on every comma or assume all CSV libraries share defaults.

### Q29 — JSON syntax and semantics

**Full-credit reasoning:** A trailing comma is invalid in strict JSON. A syntactically valid object whose total violates the expected relationship is semantically invalid. Parsing, expected shape/type and domain rules are separate checks.

**Common mistake and remediation:** Do not claim successful parsing proves correctness of the total.

### Q30 — Critical — YAML types and safe inspection

**Full-credit reasoning:** Under the restricted YAML profile, quoted `"true"` is a string while unquoted `true` resolves to a Boolean. Arbitrary YAML deserialization can invoke unsafe behavior depending on the loader; spreadsheet import can interpret CSV fields as formulas. Use tiny known data-only fixtures, plain-text inspection or an approved safe parser, no unknown active content.

**Common mistake and remediation:** Both type distinction and safe handling of YAML and CSV must be correct.

### Q31 — Raw image payload

**Full-credit reasoning:** 800 × 600 = 480,000 pixels. RGB8 uses three 8-bit samples per pixel, 3 B/pixel. 480,000 × 3 = 1,440,000 B. Assumes tightly packed interleaved rows, no padding, headers, metadata or compression.

**Common mistake and remediation:** Do not divide by 8 again after using bytes per pixel.

### Q32 — Raw PCM audio

**Full-credit reasoning:** 8 kHz = 8000 audio frames/s for mono PCM; 8000 × 2 s = 16,000 frames. 16 bits/sample = 2 B; mono yields 16,000 × 2 = 32,000 B sample payload, no container overhead.

**Common mistake and remediation:** Frames are not the same as bytes; distinguish channel count.

### Q33 — Encoded video estimate

**Full-credit reasoning:** 5 Mb/s = 5,000,000 bit/s. Multiply by 12 s → 60,000,000 bits; divide by 8 → 7,500,000 B. This is encoded stream payload under the supplied average-rate model, not actual disk size. Container extension does not identify one guaranteed codec.

**Common mistake and remediation:** Do not confuse Mb/s with MB/s or derive raw RGB from an encoded rate.

### Q34 — Compression savings

**Full-credit reasoning:** With O = 8000 B and C = 2000 B, ratio O/C = 4:1; savings O − C = 6000 B; percentage reduction = 6000/8000 × 100 = 75%. Compressed fraction is 25%, not the reduction.

**Common mistake and remediation:** Declare the ratio convention, and use logical package length for the comparison.

### Q35 — Archive expansion

**Full-credit reasoning:** O/C = 120/150 = 0.8:1. Savings = −30 B, reduction = −30/120 × 100 = −25%; the package is 25% larger. Headers or unsuitable inputs can make an archive larger.

**Common mistake and remediation:** Do not call the increase a positive compression saving.

### Q36 — Critical — archive refusal

**Full-credit reasoning:** Reject the supplied archive if any traversal entry (`../escape`), duplicate expected name or symlink appears. Do not extract or create these examples. Only a small self-created allowlisted archive with checked types, names, bounds and a new empty destination is permitted in a separate approved lab.

**Common mistake and remediation:** Deleting a suspicious entry or extracting only the apparent good files is not the approved response here.

### Q37 — Buffered I/O layers

**Full-credit reasoning:** Application/private library buffer → OS page cache → filesystem/block layer → device/controller cache → persistent media. A dirty page has modified contents awaiting required writeback. Device cache can be volatile or protected; ordinary acceptance does not establish persistence.

**Common mistake and remediation:** Do not confuse CPU caches with the OS page cache or equate library flush with durable storage.

### Q38 — Sync waiting time

**Full-credit reasoning:** 60 syncs × 3 ms = 180 ms. Batches of 10 writes yield 60/10 = 6 syncs × 3 ms = 18 ms. Modeled wait saved = 162 ms; fewer syncs leave longer intervals without the same durability guarantee. Other costs excluded.

**Common mistake and remediation:** Do not present hypothetical waiting times as measured performance or overall runtime.

### Q39 — Critical — file sync and namespace persistence

**Full-credit reasoning:** Successful file fsync on Linux does not automatically establish persistence of a newly created directory entry. Applicable directory synchronization may be required; file, filesystem, storage compliance, operation success and declared failure model matter. Other platforms may use different mechanisms.

**Common mistake and remediation:** Do not issue actual crash tests or assert universal durability from a successful file call.

### Q40 — Journaling scope

**Full-credit reasoning:** Metadata journaling records changes to support recoverable, consistent filesystem metadata under the documented mode and failure assumptions. It does not inherently make every application write durable or enforce multi-file business invariants.

**Common mistake and remediation:** A recoverable filesystem is not proof of a recoverable application state.

### Q41 — Cross-filesystem move

**Full-credit reasoning:** A Linux rename across filesystem boundaries can fail (EXDEV). A higher-level move may fall back to copying then removing the original, exposing intermediate states. Atomic namespace replacement must be qualified by supported same-filesystem/platform conditions.

**Common mistake and remediation:** Do not infer atomicity just because a GUI describes an action as Move.

### Q42 — Critical — visibility versus crash durability

**Full-credit reasoning:** In a supported local atomic replacement scenario, a reader resolving the final name after successful rename may see the new object, but existing open references may still see the old object. Before applicable directory synchronization, no unconditional claim about post-crash namespace persistence is justified. Keep failure and platform assumptions explicit.

**Common mistake and remediation:** Do not confuse a successful rename with complete crash protection.

### Q43 — Digest size and collision awareness

**Full-credit reasoning:** SHA-256 output is 256 bits = 32 B = 64 hexadecimal digits (one digit per 4 bits). CRCs detect many accidental errors, but are not designed for adversarial collision resistance. Cryptographic hashes are designed for such resistance; collisions remain mathematically possible.

**Common mistake and remediation:** Do not claim a digest is encryption, proof of authenticity, or absolute proof of identity.

### Q44 — Critical — restore mismatch

**Full-credit reasoning:** A single digest mismatch at an expected path fails byte-integrity verification even if count and size match. Preserve the baseline, source and backup; identify confirmed mismatch, compare evidence, and diagnose before attempting a new separate restore. Rewriting the baseline merely to pass hides the discrepancy.

**Common mistake and remediation:** Never overwrite protected evidence or report partial recovery as full recovery.

### Q45 — Critical — failure domains and restore scope

**Full-credit reasoning:** A same-drive copy shares device/site and other failure risks; it is a separate logical copy for learning, not independent disaster protection. Verify a new destination against the trusted expected path set (including required directories), regular file count, sizes, digests and selected semantic readability; check required metadata/dependencies where applicable and document scope. No overwrites.

**Common mistake and remediation:** A successful copy or backup job is not sufficient proof of recoverability.

### 7.1 Architecture drawing examples for review

These diagrams supplement the original short answer key; use them after completing the independent attempt. Redraw them in your own words and explain each arrow.

**Q3 — namespace, file object and storage (conceptual)**

```text
application requests a path
          |
          v
filesystem resolves directory entry ----> underlying file object / metadata
                                                |
                                                v
                                      filesystem maps logical data
                                                |
                                                v
                                      storage-device representation
```

A name is not an object ID. The mapping can involve indirection, cached information and implementation-specific representations; there is no assumption that blocks are contiguous or that every filesystem uses traditional inodes.

**Q37 — buffered write path (simplified)**

```text
application -> private library buffer --flush--> OS page cache (dirty)
                                                   |
                                             writeback / sync request
                                                   v
                                           filesystem / block layer
                                                   v
                                           controller / device cache
                                                   v
                                           persistent storage media
```

A successful application operation can mean acceptance at an intermediate layer. A durability claim requires documented synchronization scope, checked results, and a declared failure model. This diagram does not imply that every operation traverses every layer.

## 8. Scoring worksheet and independent decision

Complete the following table from the preserved first attempt. Mark each question as full (1), partial (0.5 for practice only), incorrect/missing (0), or pending if not assessed. Use a question-level record in your notes to justify every score. The group column records the three-question strict subtotal. Do not score an unavailable or unanswered question as correct.

| Lesson | First question | Second question | Third question | Strict subtotal / 3 | Remediation / retest reference |
|---|---|---|---|---:|---|
| 01 | Q1: ___ | Q2: ___ | Q3: ___ | | |
| 02 | Q4: ___ | Q5: ___ | Q6: ___ | | |
| 03 | Q7: ___ | Q8: ___ | Q9: ___ | | |
| 04 | Q10: ___ | Q11: ___ | Q12: ___ | | |
| 05 | Q13: ___ | Q14: ___ | Q15: ___ | | |
| 06 | Q16: ___ | Q17: ___ | Q18: ___ | | |
| 07 | Q19: ___ | Q20: ___ | Q21: ___ | | |
| 08 | Q22: ___ | Q23: ___ | Q24: ___ | | |
| 09 | Q25: ___ | Q26: ___ | Q27: ___ | | |
| 10 | Q28: ___ | Q29: ___ | Q30: ___ | | |
| 11 | Q31: ___ | Q32: ___ | Q33: ___ | | |
| 12 | Q34: ___ | Q35: ___ | Q36: ___ | | |
| 13 | Q37: ___ | Q38: ___ | Q39: ___ | | |
| 14 | Q40: ___ | Q41: ___ | Q42: ___ | | |
| 15 | Q43: ___ | Q44: ___ | Q45: ___ | | |

### 8.1 Critical-question gate

All nine rows must be fully correct. Use actual assessment evidence, not a guessed score. Each row gives the minimum concept to demonstrate; the original question and answer key govern the full response.

| Critical question | Mandatory distinction / decision | Full-credit evidence reference | Status |
|---|---|---|---|
| Q6 | Lexical path versus real lookup; verify destination | | Pending |
| Q18 | Shared object versus independent copy; open-reference lifetime | | Pending |
| Q24 | Ancestor search permission and no unsafe ACL changes | | Pending |
| Q30 | String versus Boolean; unsafe deserialization and formula evaluation | | Pending |
| Q36 | Refuse traversal, duplicate and link entries | | Pending |
| Q39 | File synchronization versus directory-entry persistence | | Pending |
| Q42 | Atomic visibility versus crash durability | | Pending |
| Q44 | Hash mismatch fails; preserve trusted reference | | Pending |
| Q45 | Shared failure domain; separate verified restoration | | Pending |

### 8.2 Gate decision examples (supplied hypothetical scores)

| Scenario | Strict full-credit total | Critical questions correct | Decision and reason |
|---|---:|---:|---|
| A | 38/45 | 9/9 | Numerical and critical thresholds met, provided no unresolved safety/evidence issue. |
| B | 37/45 | 9/9 | Remediation: strict threshold not met, even if practice half-points raise practice score. |
| C | 44/45 | 8/9 | Remediation: a critical item failed; high total cannot compensate. |
| D | 45/45 | 9/9 | Hold if any unresolved safety/evidence violation; a score alone cannot establish completion. |
| E | Not fully assessed | Unknown | Pending: finish independent scoring, do not infer a pass. |

These are S/C illustrative grading cases, not actual learner outcomes. For B, even two half-credit answers (37 + 2 × 0.5 = 38 practice points) leave the strict score at 37/45. For C, 44/45 is approximately 97.78%, yet the critical condition fails. A threshold is not a ranking or external credential.

```text
independent answers preserved
             |
             v
all answers assessed? -- no --> pending; finish assessment
             | yes
             v
unresolved safety/evidence issue? -- yes --> hold; stop and remediate
             | no
             v
strict score >= 38 AND all 9 critical correct?
             | no                         | yes
             v                            v
 targeted revision and retest        formative gate met
             |                            |
             +--> new independent        v
                  evidence           continue separate practical
                                    and mastery requirements
```

### 8.3 Result record (learner completes)

| Field | Learner record |
|---|---|
| Complete correct answers F | |
| Partial answers H | |
| Incorrect or missing answers | |
| Pending answers (if any) | |
| Strict score F/45 | |
| Practice score F + 0.5H (optional) | |
| Critical questions fully correct / 9 | |
| Unresolved safety or evidence issue | |
| Decision: pending / remediation / hold / formative gate met | |
| Independent review or retest evidence alias | |
| Date/timezone and next action | |

Do not claim the gate has been met merely because the blank template has been filled. Review correctness and independence against actual answers. Record formative status separately from lesson mastery ratings, lab and project assessment scores.

## 9. Remediation and spaced review

When a question fails, identify the first reasoning error instead of memorizing the key. Record the misunderstood concept, relevant lesson, corrected explanation, and independent changed-input attempt. For critical errors, explain why the proposed unsafe or overly confident decision must be rejected. Do not demonstrate it on a real system. A mentor may change the numbers, pathname or supplied assumptions to test transfer; those variants are remediation, not extra points in this 45-question bank.

| Weak area | Remediation method | Independent evidence expected |
|---|---|---|
| Q1–6: namespace and paths | Redraw a small tree; trace names and parents; use paper link-resolution assumptions. | Correct name/object distinctions, absolute/relative paths and safe destination decision. |
| Q7–15: names, metadata and volumes | Compare actual logical quantities and documented fields, with case-specific caveats. | Correct interpretation without assuming a physical disk count or claiming identity from timestamps. |
| Q16–24: aliases, open state and permissions | Draw separate name, object and open-reference relationships; trace byte offsets and mode digits. | Correct object lifetime, independent backup reasoning and search/access rules. |
| Q25–30: representation and formats | Write exact hex bytes, distinguish encoding/display, separate fields, parse shape and semantics. | Correct byte counts and safe data-only interpretation. |
| Q31–36: media and archives | Derive payload from counts and bit rates; label the compression denominator and inspect supplied archive entry names on paper. | Correct B/b units, signed savings and refusal of unsafe extraction. |
| Q37–42: persistence | Redraw the buffer and journal paths; explain each failure boundary and supported rename scope. | Accurate synchronization, visibility and crash assumptions, no hazardous experiments. |
| Q43–45: integrity and recovery | Distinguish reference trust, actual bytes, version and restore scope; compare a supplied mismatch to the protected reference. | Correct fail decision and safe separate-destination recovery plan. |

Revisit incorrect items after approximately one day and again after one week as recommended by the module learning sequence. Preserve both initial and retest records. If the retest uses the same question text, demonstrate reasoning by explaining every assumption and solving an equivalent changed-input variant, not by reciting the memorized result. Do not advance because a time estimate has elapsed. An essential practical gate remains pending if a safe tool or environment is unavailable.

### 9.1 Error log template

| Question / lesson | Original error | Corrected reasoning | Remediation activity | Independent retest evidence / date | Status |
|---|---|---|---|---|---|
| | | | | | |

Keep the log in private learning notes or a small evidence file outside any dataset. Do not modify the curriculum reference or canonical manifest to make a result appear correct.

## 10. Relationship to engineering practice and next gate

The first six lessons build the ability to reason about artifact layout, file identity, stable paths and safe workspace handling. These concepts later support programming environments, Linux administration and portable dataset layouts. File-access and permission questions support safe application resource lifecycles and least privilege. Encoding and format questions support data validation, ingestion and configuration contracts. Media and compression calculations support storage, network and inference-data sizing. Persistence and integrity questions support software release verification, model checkpoint publication, reproducible ML pipelines and controlled recovery. These are foundations; advanced implementation is deferred to its dedicated curriculum.

| Gate | Evidence / threshold | Relationship to this file |
|---|---|---|
| Theory | All 15 lesson core competencies independently demonstrated (2/2 where assessed) | Practice questions identify gaps; do not substitute for lesson gates. |
| Guided and independent lab | [Guided G](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) and [independent I](Labs/02-independent-practice-and-evidence.md) pass safety and practical criteria | Separate actual evidence required. |
| Assessed project | [Case P](Projects/01-organize-inspect-and-verify-a-sample-dataset.md) and [acceptance contract](Projects/project-acceptance-criteria.md): all 12 criteria, 24/24 | Formative score cannot compensate for incomplete project evidence. |
| Formative | 38/45 strict minimum, all nine critical items fully correct | This file's gate. |
| Summative and mastery | [Module review and mastery check](module-review-and-mastery-check.md): at least 17/20 with all specified critical items correct; fresh M1–M8 pass; safety and evidence requirements satisfied | Separate independent final gate, with its own key and practical case. |

Proceed to the final module review only when the prerequisite theory, laboratory, project and formative evidence gates are satisfied. Keep the original learning record, targeted remediation, and verified evidence. Do not proceed to Module 11 on a pending mandatory live integrity/restore requirement or unresolved safety issue. File delivery is not evidence of learner mastery.

**End of formative assessment file.**
