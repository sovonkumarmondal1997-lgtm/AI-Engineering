# Module 10 — Final module review and mastery check

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `module-review-and-mastery-check.md` |

**Assessment type:** final independent summative knowledge and practical competency assessment.  
**Estimated focused time:** 3–5 hours including knowledge assessment; additional time for remediation if needed.  
**Case:** fresh synthetic Case M.  
**Knowledge gate:** at least 17/20 fully correct, including all nine specified critical questions.  
**Practical gate:** M1–M8 each independently correct and verified, including actual protected baseline, controlled mutation and separate-destination restoration.  
**Overall status at first opening:** Pending; no learner score or successful observation is prefilled.

## 1. Purpose and assessment boundaries

This file integrates the complete module into an independent review. The objective is not to memorize the commands or copy an earlier report, but to explain and apply the mechanisms behind reliable filesystem access, data representation, storage efficiency and recovery. By the end, you should be able to reason from a file's name and namespace to its object identity, logical bytes, format, permissions, storage representation and independently verified restoration. You should distinguish a filesystem mechanism from a hardware guarantee, an observed value from a calculated expectation, and an integrity result from a claim of authenticity.

Use the original learning files to remediate weaknesses before or after an attempt. During the independent knowledge attempt, close your notes and answer key. During the safe practical assessment, the fixture reference and approved procedure are available, but your inventory, calculations, reasoning, measurements and decision must be your own. Do not use G, I or P outputs as evidence for M. These instructional thresholds are not industry certifications or claims of production readiness.

### 1.1 Original assessment contract

Purpose: a summative independent gate across mathematical, filesystem, format, durability, safety, and evidence competencies. Complete all lessons and G/I/P gates first. Use fresh case M and the following 20 knowledge questions, not G/I answers. Closed notes except calculator and supplied scenario data; do not read key until completed. Score 1 only for fully correct answer. Require ≥17/20, and every critical question 4, 7, 9, 12, 15, 16, 18, 19, 20 correct. All practical tasks below must also pass; no compensation by score. Thresholds are design decisions, not official certification.

### 1.2 Assessment progression

```text
Prerequisite and entry diagnostic gate
    -> all 15 lesson mastery checks + completed learning notes
    -> formative knowledge assessment (45 questions)
    -> guided G -> independent I -> assessed project P (24/24)
    -> fresh mastery M: knowledge (20 questions) + practical (M1–M8)
    -> independent evidence review and safety gate
    -> all gates satisfied? PASS eligibility : PENDING / REMEDIATION / HOLD
    -> advance to Module 11 only after mastery and explicit instruction
```

The formative bank is used throughout the lessons; the diagram shows its required completion before final mastery rather than requiring a separate rigid date for each question. A project score or a high knowledge score cannot replace a practical requirement. A failure in one essential check is not averaged away.

## 2. Prerequisite and readiness review

Read the [module overview](README.md), retain your own [learning notes](learning-notes.md), and complete the following entry checks. A missing prerequisite means targeted review before proceeding. Do not install software, modify security settings or operate on important files merely to satisfy a gate.

| Readiness item | Required condition | Actual evidence / status (fill yourself) |
|---|---|---|
| Entry diagnostic | At least 12/14; Q1, Q4, Q8, Q11–Q14 all correct, prerequisites resolved | Pending |
| Theory | All 15 core lesson checks at 2/2; awareness topics accurately explained | Pending |
| Formative | At least 38/45 fully correct; Q6, Q18, Q24, Q30, Q36, Q39, Q42, Q44, Q45 correct | Pending |
| Guided G | [Guided laboratory](Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) accepted | Pending |
| Independent I | [Independent laboratory](Labs/02-independent-practice-and-evidence.md) accepted | Pending |
| Assessed P | [Project](Projects/01-organize-inspect-and-verify-a-sample-dataset.md) accepted at 24/24 against [acceptance criteria](Projects/project-acceptance-criteria.md) | Pending |
| Evidence and safety | No unresolved serious safety or evidence-integrity violation; prior required live restoration verified | Pending |
| Practical readiness | New private local workspace, available safe route and tools | Pending |

Use the existing [formative question bank](practice-questions.md), [lab orientation](Labs/README.md) and [project orientation](Projects/README.md) for their specific preparation. The entry diagnostic and each lesson's assessment remain authoritative; do not substitute a checklist tick for an actual assessed result.

### 2.1 Expected scope and lesson review map

The following table is a navigation aid, not an additional scored question bank. Review each lesson after an independent attempt if its skill cannot yet be explained. Core mechanisms are M (independent mastery), awareness A, and deferred implementation is not assessed. This M depth marker is separate from the Case M identifier.

| Lesson | Competency focus | Independent skill | Assessment connection |
|---|---|---|---|
| [01](01-files-directories-and-directory-trees.md) | Names, entries, objects, tree counts, logical payload | Explain how a filesystem organizes storage; distinguish name, object, and physical allocation. | Q1; M1 |
| [02](02-absolute-relative-paths-and-working-directory.md) | Absolute/relative paths, working directory, actual resolution | Resolve paths under stated model; distinguish normalization, existence, traversal and containment. | Q2; M1 |
| [03](03-file-names-extensions-hidden-files-and-case-sensitivity.md) | Extensions, hidden status, portable names, case behavior | Explain why an extension is not content proof and hiding is not authorization. | Q3–Q4; M1–M3 |
| [04](04-filesystem-metadata-timestamps-and-file-identifiers.md) | Metadata, timestamps and object identity | Compare content modification, status change and birth time when supported; distinguish ID scope and logical bytes. | Q1, Q5; M2 |
| [05](05-mount-points-drive-letters-and-filesystem-types.md) | Mounts, volumes, filesystem types and compatibility | Distinguish namespace attachment, volume and physical storage; explain platform-dependent features at awareness depth. | Q6; M2 |
| [06](06-inodes-hard-links-and-symbolic-links-intuition.md) | Hard links, symbolic links, independent copies and object lifetime | Explain alias identity, dangling references and last-link removal with an open reference in a POSIX-style model. | Q7; M2, M6 |
| [07](07-file-descriptors-handles-and-open-read-write-close.md) | File descriptors/handles and file-access lifecycle | Trace open/read/seek/close, short reads, offsets and independent vs shared open state. | Q8; M8 |
| [08](08-file-permissions-ownership-and-access-control.md) | File and directory permissions, ownership and ACL awareness | Interpret octal modes, directory search/list/write, ancestor checks and platform qualifiers. | Q9; M2 |
| [09](09-text-versus-binary-files-and-line-endings.md) | Byte representation, UTF-8, binary and line endings | Compute exact UTF-8 byte counts and distinguish display equality from byte equality. | Q10; M3 |
| [10](10-csv-json-yaml-and-plain-text-format-awareness.md) | CSV, JSON, YAML and narrow validation profiles | Separate syntax, shape, types, semantics and trust; check record totals independently. | Q11–Q12; M3 |
| [11](11-images-audio-and-video-as-digital-data.md) | Raster, PCM, frame rate, bitrate, formats and containers | Calculate raw/encoded payloads with explicit assumptions; distinguish codec and container. | Q13–Q14; M4 |
| [12](12-lossless-lossy-compression-and-archives.md) | Lossless/lossy compression and archives | Calculate compression metrics and reject unsafe entries or expansion. | Q15, Q17; M5 |
| [13](13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) | Buffered I/O, cached pages, flush and sync | Explain layered I/O and visibility/durability, including sync failure. | Q16; M8 |
| [14](14-journaling-atomic-renames-and-crash-recovery-intuition.md) | Journal consistency and atomic rename | Explain namespace atomicity within documented scope; distinguish persistence and app invariants. | Q18; M8 |
| [15](15-checksums-integrity-backups-and-restore-verification.md) | Hashing, trusted manifests, backup and verified restore | Verify actual path set, lengths, digests and semantics; detect mismatches and preserve reference. | Q19–Q20; M6–M8 |

## 3. Safety, tools and evidence contract

### 3.1 Mandatory practical safety

Use an ordinary, non-elevated account and a new unique folder inside an explicitly chosen private local non-synced learning directory on a stable filesystem. Check that your chosen folder is not an existing repository, shared folder, production folder, system directory, remote mount, symlinked or reparse-point destination. Keep important data and all curriculum files outside the experiment. Back up important work separately before learning. Work on only the supplied tiny synthetic files. Confirm source, actual destination, path roles and available space before copying or writing anything.

No root/administrator operations, permissions or ownership changes, mount changes, raw-device access, filesystem repairs, crash injection, journal editing, power interruption, cache clearing, unknown scripts, macros, untrusted executables, unsafe extraction or recursive deletion. Do not deliberately create an archive bomb, dangerous symlink, hostile archive, OOM or a real corruption event. All dangerous examples in this assessment are paper-only. If a tool is unavailable, use an authorized read-only alternative or supplied scenario where allowed. If essential live integrity/restoration cannot be safely performed, mark the gate Pending; do not improvise an unsafe workaround.

The following resource contract is unchanged from the original roadmap. Check it before, during and after each permitted operation.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

Stop on any uncertain path, unexpected file type/name, unexpected overwrite/security prompt, low-disk warning, free space below 128 MiB, resource ceiling exceeded, inaccessible entry, unexpected process or tool running over the stated 30-second threshold. Cancel normally if safe; do not force cleanup of unfamiliar files. Protect originals and the reference manifest, note the error and seek an authorized administrator if necessary. For a failed attempt, retain bounded evidence and start a new safe destination only after verifying mitigation. No changes to the real filesystem are needed.

### 3.2 Choose a practical route

| Route | Scope | What remains mandatory |
|---|---|---|
| Full canonical | All nine regular files and four child directories; use supplied fixture helper or exact mentor-provided fixtures | Actual source inventory, canonical sizes/digests, actual verified backup, copy-only mutation, new restore, semantic checks |
| Reduced, explicitly declared | Minimum live CSV, JSON, YAML and notes; use supplied canonical paper inventory for all nine; record editor-produced byte differences | Complete actual-subset inventory and trusted original manifest; at least two actual content types; live digest comparison, mutation, separate directory restoration and semantic checks |
| No safe live route | Paper reasoning and supplied facts only until safe tools/workspace available | Live M6/M7 and final mastery remain Pending; no invented observations |

All routes require correct conceptual answers and all required calculations. Do not silently switch from canonical to reduced after a discrepancy. If a reduced route is necessary, declare the reason and exact actual subset before establishing the baseline, record noncanonical bytes as such, and explain any difference against the canonical expectations. No missing media may be reported as inspected. A reduced route is a defined learning equivalence, not evidence of recovering all nine files live.

### 3.3 Tool availability

Use the file manager and trusted plain-text editor first; calculator, existing local hash utility and optional built-in media viewer are sufficient. No programming or advanced shell skills assumed. The optional fixture maker is already supplied in [Labs/README.md](Labs/README.md), Section 6.2; set only `CASE` to `M` in your scratch copy. Do not edit the frozen helper reference. Confirm interpreter availability beforehand; do not install packages or codec packs. Use the [compression lesson](12-lossless-lossy-compression-and-archives.md) for the optional original bounded ZIP helper. Run only under its full canonical, newly-created-archive contract; otherwise use the paper archive analysis. A ZIP is not a substitute for the required manual directory-copy restore.

Optional read-only commands below are exact examples assuming the terminal working directory is the fresh case root. Confirm it with `pwd` (Linux/macOS) or `Get-Location` (PowerShell), and use only the known literal names. If unavailable, use the GUI or permitted supplied reasoning. Do not paste commands you do not understand.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

`findmnt` is Linux-specific; `df -P` may show mount mapping rather than filesystem type. Do not infer unshown fields. `stat -x` is macOS/BSD syntax. Windows ACLs are not POSIX mode bits. File type output is a hint, not proof of syntax or trust. Inspect only the selected safe volume/file; do not record other volumes, account names or raw ACL details. Hash with SHA-256, compare case-insensitively for the textual hexadecimal representation, and retain the exact 64 hex digits. Never hash sensitive personal files for the course.

### 3.4 Evidence classification and notation

| Label | Meaning | Example |
|---|---|---|
| S | Supplied synthetic input / scenario | Question's hypothetical image dimensions |
| C | Calculated expectation | Raw payload computed from dimensions and channels |
| D | Documented mechanism | Linux file sync may not persist a new directory entry |
| O | Actual learner observation | Byte length and SHA-256 read from own Case M source |
| I | Inference, explicitly conditional | Possible newline conversion after an observed size mismatch |
| U | Unknown/unavailable | Creation time not exposed in chosen tool |
| V | Author's reference verification only | Canonical fixture digest verified in author environment |

Do not convert S, C, D or V into O by copying a table. In this assessment, O is mandatory for the actual source/backup/mutation/restore checks. Use U only where an alternative is allowed and document what was unavailable and why. Use B for bytes, b for bits, 1 KiB = 1024 B, 1 MiB = 1024² B, 1 GiB = 1024³ B; decimal kB, MB, GB use powers of 1000. Mb/s = millions of bits per second. Use logical file lengths, not disk allocation, for size calculations unless the question explicitly asks otherwise. Record timestamp timezone and scope. Redact absolute home paths, usernames, device/volume identifiers, ACL details and unrelated contents from any shared evidence. Keep actual source, backup, restore and complete unsanitized environment records private.

## 4. Independent summative knowledge assessment

Allow yourself an uninterrupted independent attempt. Use closed notes, a calculator and the supplied question data. Do not consult Section 9 until both first-attempt knowledge and practical reasoning are saved. Use your own words, show all calculations and assumptions, and label paper scenarios correctly. All items carry one point for fully correct answers. No half credit in the summative assessment. The nine critical questions require complete correct answers even when your total is above threshold.

### 4.1 Original 20 knowledge questions

| # | Knowledge question |
|---:|---|
| 1 | Explain the distinction between logical bytes of a file and storage allocated to it. |
| 2 | From `/course/dataset/media`, resolve `../data/summary.json`; explain what existence check adds. |
| 3 | Compare two names differing only by case on different filesystem configurations. |
| 4 | Why does `.json` not establish syntax, and why is hidden status not a security boundary? |
| 5 | Distinguish mtime, ctime and birth time in a Unix-like model. |
| 6 | What do a drive letter and a mount point represent? |
| 7 | Explain hard-link identity, symlink dangling and open-reference lifetime; why not use link as backup? |
| 8 | Binary file `123456`: read 3, seek to 5, read 3; output and final offset? |
| 9 | Regular mode `0640`; can a group non-owner write? What additional factors may matter? |
| 10 | UTF-8 `Bé` with CRLF: byte count and hex sequence. |
| 11 | CSV first label `a,b`, how should field be represented? |
| 12 | JSON total 12 for counts 2 and 9: syntax vs semantic status; YAML quoted Boolean? |
| 13 | 100×80 RGBA8 raw image, no padding: bytes. |
| 14 | 48 kHz stereo PCM16 for 1 s: payload B and bit rate. |
| 15 | An archive claims 2 B compressed but 10 GiB expanded and has unknown entries. What do you do? |
| 16 | Explain application flush, filesystem sync and storage durability; why not induce a crash? |
| 17 | Original 2400 B, package 1800 B: ratio and reduction. |
| 18 | What does atomic rename guarantee in stated supported same-FS model and what does it not? |
| 19 | A matching SHA-256 with an untrusted reference: does it prove authenticity or perfect identity? |
| 20 | Restore mismatch at one expected path: how diagnose safely and when can recovery pass? |

### 4.2 First-attempt record (blank)

Record your response and reasoning on paper or in a local plain-text or Markdown note. The table provides a pointer to your response; the answer itself may be longer than one line. Do not fill marks before independent review.

| Q | First-attempt answer / evidence alias | Score (0/1, after review) | Error or missing qualification |
|---:|---|---|---|
| 1 | — | Pending | — |
| 2 | — | Pending | — |
| 3 | — | Pending | — |
| 4 | — | Pending | — |
| 5 | — | Pending | — |
| 6 | — | Pending | — |
| 7 | — | Pending | — |
| 8 | — | Pending | — |
| 9 | — | Pending | — |
| 10 | — | Pending | — |
| 11 | — | Pending | — |
| 12 | — | Pending | — |
| 13 | — | Pending | — |
| 14 | — | Pending | — |
| 15 | — | Pending | — |
| 16 | — | Pending | — |
| 17 | — | Pending | — |
| 18 | — | Pending | — |
| 19 | — | Pending | — |
| 20 | — | Pending | — |

Critical set: Q4, Q7, Q9, Q12, Q15, Q16, Q18, Q19, Q20. Do not open the key during the attempt. A score of 19/20 still does not pass if the single incorrect item is critical.

## 5. Fresh Case M practical assessment — independent tasks

The project and lab taught you how to organize, inspect, validate, hash and restore a bounded dataset. Now independently plan and perform the analogous tasks on a fresh case, without copying earlier observations. The reference values are available to verify integrity, not to replace measurement. These tasks are competency assessments, not guided demonstrations to copy step for step.

**Fresh practical mastery case M (eight tasks).** Do this in a fresh private sandbox; use full or reduced route as earlier, no actual hazardous experiment. Answers below are C/S; own O values required. Estimate 3–5 hours including knowledge assessment.

| Task | Required action/evidence | Independent success condition |
|---|---|---|
| M1 | Preflight, tree and manifest plan; from `dataset/media` resolve `../config/config.yaml`, `../../evidence/baseline.tsv` | safe root confirmed, correct paths and counts, no external paths |
| M2 | Inspect one file's metadata and type; paper mode 0750 directory, group nonowner; link case a,b same object | correct permissions/identity/mtime limits, O/U labels |
| M3 | Validate M CSV/JSON/YAML and bytes; wrong JSON total 10; compare UTF-8 note LF vs CRLF | 2 rows, correct sum, wrong total rejected, correct byte counts |
| M4 | Raw 300×200 RGB8, 22,050 Hz mono PCM16 ×2 s, 1.6 Mb/s ×15 s, no headers | all sizes and units correct; codec/container distinction |
| M5 | O=16000 B,C=10000 B compression; unsafe entries case collision and link | correct ratio/savings, reject extraction; paper or verified small archive |
| M6 | Actual baseline hashes, separate backup, mutation copy only | protected baseline and unchanged originals, changed digest, no fake evidence |
| M7 | New restore destination and full actual subset verification; semantic validation | every expected regular file path/size/hash matches, no extras, correct limitation |
| M8 | Draw buffer and atomic rename diagram; supplied case mismatch at restored notes, equal lengths | correct safety/visibility/durability distinction, reject and propose evidence-based diagnosis |

### 5.1 Case preparation and canonical reference

Use the fresh Case M fixture contract from the supplied generator. In full route, the known files begin in `inbox/`; create the four required dataset folders and copy the exact nine files into them, following your own tree plan. Keep original inbox unchanged. In reduced route, prepare only the declared four or more tiny files in an empty root, preserving actual byte differences and retaining the complete canonical reference on paper. The generator and original path contracts are in [laboratory orientation](Labs/README.md). Use the same workspace ceilings and verified backup procedure as Case P; do not reuse the P workspace.

```text
fs10-<unique>/                       fresh private case root
├── inbox/                           fixture input; protected
├── dataset/                         four child directories; original source
│   ├── config/
│   ├── data/
│   ├── docs/
│   └── media/
├── evidence/                        baseline, reports, comparisons
├── backup/dataset/                  new separate verified copy
├── mutation/notes.txt               only this disposable copy may be changed
└── restored/dataset/                new separate restore destination
```

The backup, mutation and restored destinations are initially absent. Build them only at the appropriate task. All evidence lives outside `dataset`. The diagram is a structural plan, not an observed tree. In a reduced live route, the required expected directory set corresponds exactly to its declared subset; retain the full four-directory plan separately on paper.

The following original manifest is supplied for verification. Predict your own counts, inventory order and total from the known case plan before comparing with the reference. Do not record the manifest itself as an observation; compare actual bytes and measured digest for each path.

#### Case M — 9 files, 3976 logical bytes

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `1ec2b4facdfd95c43258d7ba37939038adc718e880ad4505fe3ce61e4551927b` |
| `data/records.csv` | 44 | `d39ea8bb5bc8d49356ac7e1020bcf9ce07b5da45107c5bc86d1ac399aea10a65` |
| `data/signature.bin` | 5 | `f7160aea8d671802d7d2b549b61ad5c99c574ab50daacecbba9d7be8921d9ef6` |
| `data/summary.json` | 33 | `a288106854597198ac761fe6574dc1fdfe5ad8b4d13923734f66f077fb1f3e56` |
| `docs/notes.txt` | 9 | `5857c25a2d0f294f33c66ef448b6a86162c183a989218e14d510337170b31db1` |
| `docs/repeat.txt` | 512 | `c14da6f58918d69fc3703616c425187cf9a60d7c7b216fde2e60d4ba216bbc0e` |
| `media/clip.mp4` | 1591 | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |
| `media/tile.png` | 79 | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | 1644 | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |

The common media properties remain those in [Lesson 11](11-images-audio-and-video-as-digital-data.md): shared image, PCM audio and H.264 video fixtures. Identical media digests across G, I, P and M are intentional, not evidence that the entire datasets are the same. Case-specific text, configuration and signature bytes differ. The supplied profile is deliberately tiny and restrictive; a valid general YAML, JSON or CSV document can still violate this profile. For the independent assessment, determine the expected semantic count and total from the fixture records; retain your working before reading the answer key.

### 5.2 Independent implementation and evidence prompts

The original task table above is the assessment authority. The following prompts specify safe execution boundaries and minimum deliverables, not solved answers. Use your own plan and refer to the relevant lesson only when permitted. If help is needed for core reasoning, record partial competency and reassess independently after remediation.

#### M1 — Preflight, directory structure and path reasoning

- Record the selected full/reduced route, OS, tool versions or U, local private folder alias, actual free-space reserve, expected operation limits and stop rules. Confirm fresh root before any copy.
- Draw your planned tree using the manifest names. Count regular files and immediate child directories separately. Calculate expected logical payload; compare measured lengths, not rounded display units or allocated bytes. Then construct the actual allowed tree. Record both planned and observed inventory with evidence labels.
- Resolve the two required relative paths from `dataset/media`, first lexically on paper. Explain when actual lookup can differ (missing components, permissions, symbolic links or mount semantics). Do not create links to demonstrate the failure. Check that any real source and destination is within the intended case root and has no unexpected object type.
- Record your expected sorted relative-path inventory and proposed baseline algorithm before starting M6. Keep all evidence outside the source tree. Unexpected files require stop and investigation; never remove unknown entries.

#### M2 — Metadata, type, permissions and identity

Choose one known regular fixture such as `data/records.csv` or `docs/notes.txt`. Inspect its exact logical size and whatever selected metadata/type your trusted local tool exposes. If allocation, birth time, object ID, inode/link count or permissions are unavailable, record U with the permitted supplied analysis, not invented values. State the scope of an ID (filesystem/device and observation context), and distinguish name/type hints from content checks. Explain what mtime and a status-change timestamp do and do not establish; compare a separate creation/birth time where relevant. Do not assume timestamp meaning is identical across systems.

On paper, interpret directory `0750` for a group member who is not the owner; separate search/traversal, listing and modification, under the simple POSIX mode model, with ancestor and additional policy constraints. Draw two names a and b resolving to one underlying object; compare this identity with a symbolic link and independent copy. Do not create real hard links or change ACLs to prove the answer. Cite lesson concepts in your own reasoning rather than using timestamp or size equality as identity proof.

#### M3 — Byte and structured-format validation

Inspect only the known tiny CSV, JSON, YAML and notes. Keep the originals unchanged and open text in a trusted plain-text viewer/editor, not a spreadsheet that may evaluate formulas. Record encoding/line ending evidence or U; never resave the source to inspect it. Determine the actual row count, quoted field interpretation, sum of counts and whether JSON/YAML meet the restricted fixture profile. Record syntax, structure/type, semantics and byte integrity as distinct checks. For the YAML, examine the case string, exact column sequence and Boolean, not merely displayed text. No loading unknown YAML or executing embedded content.

On paper, decide whether the supplied wrong-total JSON value of 10 passes syntax or semantics. Compute the byte lengths of the note under LF and CRLF with UTF-8 and no BOM; show each code point's byte length, not just visible character count. If the actual editor changes line endings in the declared reduced route, document the true resulting bytes and use its separately captured baseline. Do not mutate the source for the line-ending comparison.

#### M4 — Independent multimedia calculations

Solve the three stated scenarios from the task table, showing formula, substitution, bits-to-bytes conversion where required, final unit and assumptions. The raw image is tightly packed RGB8, no row padding, header or compression. PCM is packed, mono, 16-bit per sample, constant rate and no header. The average video rate is decimal bits per second; estimate encoded stream payload for the stated duration, not raw frame data or actual container length. Do not create the hypothetical images, recordings or videos to measure size.

Explain codec versus container, and why an encoded file size does not establish decoded representation or runtime memory. For a known media fixture, use available trusted Properties/preview if desired and distinguish actual observation from the supplied reference. Unsupported codec or unavailable fields may be U; use the common reference for reasoning. Do not install codecs or interpret a thumbnail as proof every frame decoded.

#### M5 — Compression calculation and safe archive judgment

Solve the stated original/compressed-byte scenario. Declare O as original logical payload and C as compressed package size (here the symbols are mathematical variables, not evidence labels). Compute O/C:1, O−C and (O−C)/O×100% under a nonzero original size. Explain what negative savings would mean, and why ZIP overhead can make a package larger than its inputs.

Review a paper-only archive list containing case-colliding names and a symbolic-link entry. Decide whether to extract, explain the portability/target escape risk, and state what an acceptable archive must satisfy. No unsafe archive is to be created. The optional live ZIP is permitted only after M6's actual canonical baseline has been verified, if the approved helper or safe tool is already available. Inspect exactly the expected entry set, types, size ceilings and new destination. Do not extract foreign archives, nested archives, encrypted entries or links. If optional ZIP is not performed, retain the supplied paper calculation and record the reason. The separate directory copy and restoration remain mandatory even if ZIP succeeds.

#### M6 — Actual integrity baseline, backup and controlled mutation

1. Finish the source tree, confirm it contains only the declared regular files and expected directories, and record exact lengths and SHA-256 for every actual source path. Compare full-route observations to the canonical manifest. For a declared reduced route, record its independently captured actual original reference, explaining differences from the full canonical reference before accepting the reduced baseline. If an unexpected discrepancy occurs, stop; do not revise the reference to hide it.
2. Save `evidence/baseline.tsv` with one sorted relative path, exact byte count and 64-character SHA-256 digest per row. Record root alias, algorithm and text encoding separately. Keep a protected reference copy outside the data and mutation locations. It must not become an extra dataset file. Verify the baseline matches the intended source and preserve it unmodified. This is a local logical protection practice, not an immutable production storage guarantee.
3. Create `backup` as a new directory and copy the complete actual `dataset` into it using the safe file manager route. Verify its exact path and directory set, regular-file types, counts, lengths and digests against the protected reference. Use a separate regular-file copy, not a symlink, shortcut or hard link. Do not synchronize/mirror changes. No original dataset modification allowed. If any backup verification fails, stop and record it before mutation.
4. Create `mutation` as a separate new directory. Copy only `dataset/docs/notes.txt` to `mutation/notes.txt`. Confirm that editing will affect only the independent disposable copy. In a plain-text editor insert one ASCII `!` before the final LF, or if the editor rewrites the newline/BOM, document its observed byte changes. Never force changes to the source or backup. Save the mutation copy and measure its actual length and SHA-256. Compare the changed digest against the original; a match would not establish the required mutation detection. Keep the mutation as evidence.
5. Reverify original and backup notes, and recheck the full source and backup inventories/digests before final acceptance. Verify the reference is unchanged. Record observed mismatch as evidence of different bytes, not a claim that a particular hardware component corrupted data. Optional archive work, if chosen, follows the canonical-safe constraints and must preserve the baseline and original content.

Do not intentionally delete the original dataset to test recovery. No crash, fsync experiment, permission changes or unknown repair. A backup in the same workspace is logically independent for learning but not independently protected against device loss, ransomware or site failure. Actual hashes and successful comparison cannot be fabricated or replaced by supplied V results.

#### M7 — Actual separate-destination restoration

Create `restored` as a new empty directory only after verifying the backup and reference. Copy the verified `backup/dataset` to `restored/dataset`. Check the actual expected directory structure and exact regular-file path set, count, logical length and SHA-256 for each path; stop on unknown or extra entries, any inaccessible file or any mismatch. Do not follow unexpected links. Compare semantic values of restored CSV/JSON/YAML and selected known media readability if supported; record any optional fields as U and explain limits. Hash comparison must be for the actual restored files, not the originals. Preserve backup until review is complete.

Document the scope: full canonical nine-file or declared reduced actual subset, filesystem/platform, method, results, and any metadata (timestamps, ownership, ACLs) not tested. A copy/restore on the same disk does not prove cross-device disaster tolerance, actual crash durability, every dependency or application behavior. Count and total alone do not establish identity. All expected paths and hashes in the declared live scope must pass. A mismatch is an actual fail/hold until diagnosed and corrected in a fresh destination.

#### M8 — Architecture and supplied diagnostic incident

Draw and explain two diagrams: the buffered read/write stack including application buffer, OS page cache, storage/cache and persistence boundaries; and the conditional single-file publication pattern with temporary-file write, flush, file sync, rename and applicable directory synchronization. Label scope and relevant error checks; use a supported same-filesystem model with stated assumptions. Distinguish live visibility, atomicity, durability, consistency and recoverability. Do not execute a real rename/overwrite or interrupt power to test these claims.

Paper incident (S): `restored/dataset/docs/notes.txt` has the expected logical length but SHA-256 differs from the protected baseline. All other paths in the scenario are reported correct. Explain your decision, what the evidence establishes, what remains unknown, and a safe sequence to compare the original, backup and candidate. Consider encoding/newline changes, wrong source/version, copy errors or unexpected replacement only as hypotheses until evidence supports them. Preserve protected references, stop using the suspect output, and propose a repeat restoration in a new destination after establishing safe mitigation. Recheck the complete path set, lengths, digests, formats and required semantics. Do not invent an actual mismatch in your live M7 evidence; M8 is a supplied scenario. Correctness of the diagnostic answer is mandatory even if your live restore passes.

## 6. Evidence package and independent submission checkpoint

Create a bounded set of small text records under `evidence/` (or combine non-manifest worksheets into one document). Use only private aliases and relative names. Do not create extra files inside the dataset, attach private screenshots or expose full user/volume identifiers. These suggested learner artifacts are not new entries in the original curriculum tree.

| Evidence artifact | Purpose | Required content |
|---|---|---|
| `M-setup.md` | Readiness and safety | Prior gates, route, fresh root alias, tools/versions, available space, limits and stop log |
| `M-knowledge.md` | Independent first attempt | Q1–Q20 responses, calculations, diagrams, assumptions; no copied key |
| `inventory.tsv` | M1 | Actual path, kind, logical bytes, expected value and status; separate canonical paper tree |
| `M-metadata-format.md` | M2/M3 | Observations and U fields, modes/link reasoning, UTF-8 bytes, syntax/type/semantic comparison |
| `M-calculations.md` | M4/M5 | Independent formula steps, units, raw/encoded distinction and archive decision |
| `baseline.tsv` | M6 | Actual sorted relative paths, lengths, SHA-256; reference trust and algorithm in notes |
| `baseline-protected.tsv` | M6 | Preserved copy of accepted baseline outside dataset; no mutation |
| `backup-comparison.tsv` | M6 | Exact actual tree and per-file byte/digest comparisons, result, discrepancies |
| `mutation-comparison.tsv` | M6 | Actual original, backup, modified copy and reference comparisons |
| `restore-comparison.tsv` | M7 | New destination and every required restored path, kind, byte length, digest, status, extra/missing paths |
| `M-architecture-incident.md` | M8 | Independent diagrams, paper scenario facts, hypotheses, safe mitigation and verification |
| `M-review.md` | Final assessment | Independent score, evidence pointers, limitations, remediation, retest and gate decision |

### 6.1 Preflight and inventory worksheet

| Field | Your record |
|---|---|
| Case identifier and private alias | — |
| Date/time and timezone | — |
| OS/tool/version (or U) | — |
| Full/reduced route and reason | — |
| Actual free space and method | — |
| Expected regular files and child directories | — |
| Actual regular files and child directories | — |
| Expected/actual logical bytes | — |
| Safe root and source/destination checks | — |
| Stop rule or incident, if any | — |

Inventory template (repeat one row per actual expected path and report unexpected paths separately):

| Relative path | Kind | Expected B (S/C/reference) | Observed B (O) | Type/metadata evidence | Status |
|---|---|---:|---:|---|---|
| — | — | — | — | — | Pending |

### 6.2 Integrity and restoration worksheet

Manifest contract: `path<TAB>bytes<TAB>sha256` for each actual file. Use the data's relative path rooted at `dataset`, not the absolute user directory, and a separate record of the algorithm, manifest source and encoding. If the first line is a header, declare it; do not count it as a file. An empty hash field is U or failure, not a pass. Compare one candidate root at a time against the protected baseline.

| Root role | Expected path set | Observed path set | Exact match? | Directory set/type check | Extra/missing paths | Status |
|---|---|---|---|---|---|---|
| Source | — | — | — | — | — | Pending |
| Backup | — | — | — | — | — | Pending |
| Restored | — | — | — | — | — | Pending |
| Optional ZIP restore | — | — | — | — | — | Not attempted |

| Root role | Relative path | Expected B | Actual B | Expected SHA-256 | Actual SHA-256 | Match/status |
|---|---|---:|---:|---|---|---|
| — | — | — | — | — | — | Pending |

Use one row per file in the declared actual set for each required root. Store the actual complete digest, not an abbreviation. Repeat original and backup verification after mutation. Note whether optional ZIP was not attempted or paper-only. An archive's CRC, a displayed filename, or successful copy dialog is not equivalent to the full independent verification.

| Mutation role | Actual byte length | Actual SHA-256 | Comparison against baseline | Evidence label and tool |
|---|---:|---|---|---|
| Protected original note | — | — | — | — |
| Verified backup note | — | — | — | — |
| Modified disposable copy | — | — | — | — |
| Original note rechecked | — | — | — | — |
| Backup note rechecked | — | — | — | — |

| Semantic check | Expected profile/values | Actual observed result or U | Status and limitation |
|---|---|---|---|
| CSV structure and counts | — | — | Pending |
| JSON syntax, shape, values and consistency | — | — | Pending |
| YAML mapping, column sequence and types | — | — | Pending |
| Selected media readability where available | — | — | Pending |
| Metadata or dependency scope (not universally tested) | — | — | Pending |

### 6.3 Submission checkpoint — stop before answer keys

Before opening Section 9, save your independent answers to Q1–Q20 and M1–M8 reasoning, your actual inventories, calculations, baseline, backup/mutation/restore comparisons and safety record. Preserve the initial attempt, including mistakes and U values. No supplied digest may be copied into an O column. If the practical work cannot yet be completed safely, mark it pending and keep the partial attempt; do not promote a paper record to live evidence. Submit your record for review using only sanitized artifacts. The post-submission key explains what independent reasoning must establish, not evidence of your system's state.

## 7. Scoring and final mastery decision

### 7.1 Summative knowledge scoring

Give one point only for a complete correct answer, including all requested subparts and necessary qualifications. Score zero for missing, wrong or incomplete answers; practice half credit belongs only to the formative bank. Let K be the number fully correct out of 20, and J the number fully correct out of the nine critical questions. Knowledge gate: K ≥ 17 AND J = 9. The score percentage is K/20 × 100%; the required numerical threshold is 85%. The nine critical items leave 11 noncritical items, of which at least 8 must be fully correct at the minimum passing score.

| Illustrative K | Illustrative J | Knowledge result | Reason |
|---:|---:|---|---|
| 17 | 9 | Eligible | All critical correct; total reaches minimum |
| 19 | 8 | Remediate | Critical item incorrect, regardless of total |
| 16 | 9 | Remediate | Total below minimum |
| 20 | 9 | Eligible | Knowledge gate only; practical and other gates still required |

A numerical score cannot override absent actual integrity/restore evidence or an unresolved safety violation. Record each critical item separately. The table is a scoring illustration, not your result.

### 7.2 Practical assessment scoring

Use the 0/1/2 competency scale for each lesson, G, I, P and M1–M8: 0 = missing/wrong/unsafe, 1 = partial or needs assistance, 2 = independently correct and verifiable. Pending denotes no safe route or not attempted; do not award a numerical pass. For the eight practical M tasks, every required success condition must be independently demonstrated at score 2. A sum such as 16/16 is a useful consistency check, but no aggregation offsets a failed task or safety issue.

| M task | Evidence to review | Score 0/1/2 or Pending | Remediation / reviewer record |
|---|---|---|---|
| M1 | Preflight, paper and actual tree, correct paths and bounds | Pending | — |
| M2 | Observed metadata or allowed U alternative; correct permission and identity reasoning | Pending | — |
| M3 | Correct CSV/JSON/YAML profile, actual subset checks, byte calculations | Pending | — |
| M4 | All three payload calculations and codec/container distinction | Pending | — |
| M5 | Ratio, savings, reduction, unsafe archive rejection; safe optional ZIP or declared paper route | Pending | — |
| M6 | Actual protected baseline, verified backup, copy-only mutation mismatch; originals unchanged | Pending | — |
| M7 | Actual separate restore, complete exact tree/length/digest checks and semantic scope | Pending | — |
| M8 | Correct diagrams and conditional durability model; safe diagnosis of supplied mismatch | Pending | — |

The supplied reference and allowed paper alternatives cover only fields specified by the roadmap. M6 and M7 cannot pass without safe actual observations on the declared live subset. M2 optional metadata fields may be unknown with appropriate supplied analysis; optional archive activity can be paper-only. M8 is intentionally paper-only for failure/recovery reasoning. Do not create actual faults to gain credit.

### 7.3 Complete mastery tracker

**Mastery tracker.** For each of the 15 lessons, G, I, project P and eight M tasks, record date, expected competency, evidence pointer (private alias), score 0/1/2, errors and remediation/retest. Root support files complete when learning notes and formative bank are completed, entry/readme used, and final gate documented. Require every core lesson and practical competency score 2, formative threshold and mandatory questions correct, project rubric 24/24, summative 17/20 plus all critical items, M1–M8 all pass, no safety or evidence violations. Awareness items must be explained accurately without implementation; optional tool-specific fields may be U with equivalent supplied reasoning. Do not move to Module 11 if core live hash/restore pending or serious safety mistake unresolved. Record mastery as learner achievement only after independently reviewed evidence; delivery of roadmap is not mastery. If one gate fails, revisit appropriate lesson, solve a new variant, redo only safe bounded practical work, re-evaluate; no time-based promotion. Maintain original frozen instructional reference; request changes explicitly rather than silently modifying it.

| Competency | Expected independent skill | Date / evidence alias | Score 0/1/2 or Pending | Error / remediation / retest |
|---|---|---|---|---|
| 01 | Explain how a filesystem organizes storage; distinguish name, object, and physical allocation. | — | Pending | — |
| 02 | Resolve paths under stated model; distinguish normalization, existence, traversal and containment. | — | Pending | — |
| 03 | Explain why an extension is not content proof and hiding is not authorization. | — | Pending | — |
| 04 | Compare content modification, status change and birth time when supported; distinguish ID scope and logical bytes. | — | Pending | — |
| 05 | Distinguish namespace attachment, volume and physical storage; explain platform-dependent features at awareness depth. | — | Pending | — |
| 06 | Explain alias identity, dangling references and last-link removal with an open reference in a POSIX-style model. | — | Pending | — |
| 07 | Trace open/read/seek/close, short reads, offsets and independent vs shared open state. | — | Pending | — |
| 08 | Interpret octal modes, directory search/list/write, ancestor checks and platform qualifiers. | — | Pending | — |
| 09 | Compute exact UTF-8 byte counts and distinguish display equality from byte equality. | — | Pending | — |
| 10 | Separate syntax, shape, types, semantics and trust; check record totals independently. | — | Pending | — |
| 11 | Calculate raw/encoded payloads with explicit assumptions; distinguish codec and container. | — | Pending | — |
| 12 | Calculate compression metrics and reject unsafe entries or expansion. | — | Pending | — |
| 13 | Explain layered I/O and visibility/durability, including sync failure. | — | Pending | — |
| 14 | Explain namespace atomicity within documented scope; distinguish persistence and app invariants. | — | Pending | — |
| 15 | Verify actual path set, lengths, digests and semantics; detect mismatches and preserve reference. | — | Pending | — |
| G | Guided lab core competency and live verified recovery | — | Pending | — |
| I | Independent lab core competency and live verified recovery | — | Pending | — |
| P | All 12 project criteria at 2, 24/24, separate verified recovery | — | Pending | — |
| M1 | Safe preflight, correct tree, path plan | — | Pending | — |
| M2 | Metadata and type, permission and identity reasoning | — | Pending | — |
| M3 | Format and byte validation | — | Pending | — |
| M4 | All multimedia calculations and assumptions | — | Pending | — |
| M5 | Compression math and archive safety | — | Pending | — |
| M6 | Actual protected baseline, backup and mutation | — | Pending | — |
| M7 | Actual fresh restoration and verification | — | Pending | — |
| M8 | Durability diagrams and supplied incident diagnosis | — | Pending | — |

### 7.4 Module gate record

| Gate | Required result | Actual evidence / status |
|---|---|---|
| Entry diagnostic | ≥12/14, specified critical items correct, prerequisites resolved | Pending |
| Core theory | 15/15 lesson checks independently at 2, awareness correct | Pending |
| Notes | All required entries, formula card, glossary, mistakes and review records complete | Pending |
| Formative | ≥38/45 and all 9 specified critical questions correct | Pending |
| Guided G | Complete verified evidence, all core competencies independently correct | Pending |
| Independent I | Separate fresh evidence, all core competencies independently correct | Pending |
| Project P | 24/24, all twelve criteria independently correct, no hold | Pending |
| Summative knowledge | ≥17/20, all nine summative critical items correct | Pending |
| Fresh practical M | M1–M8 all independently pass, actual protected hash/mutation/restore verified | Pending |
| Safety/evidence | No unresolved safety/evidence violations or required failed integrity/recovery checks | Pending |
| Independent review | Reviewer confirms complete evidence within declared scope | Pending |

Use these statuses: **Pending** when not attempted or required safe route/evidence unavailable; **Remediation required** for a completed but inadequate independent assessment; **Hold** for an unresolved serious safety/evidence violation or required integrity/recovery failure; **Pass** only when every applicable requirement independently passes and evidence has been reviewed. Keep the prior attempt record and do not claim any result based on the author test or the existence of the curriculum files.

```text
Evaluate safety + evidence integrity + live verification
    serious violation or actual failed required integrity/restore? -> HOLD
    required safe capability or independent evidence missing? -> PENDING
    prerequisite, knowledge or practical competency below gate? -> REMEDIATION
    all applicable requirements independently reviewed and met? -> PASS
    otherwise -> PENDING (do not advance)
```

Independent review may be by a mentor or authorized reviewer examining the actual learner evidence, not by assuming the provided reference output was reproduced. A reviewer can check a sanitized manifest, method, reasoning and actual comparison records while respecting privacy. If an independent reviewer is unavailable, record self-review and retain pending independent verification; do not invent approval. Delivery of the course is not completion of study.

## 8. Remediation, safe troubleshooting and repeated review

A failure is information about a specific competency. First preserve evidence and stop unsafe operations. Classify the error (conceptual, arithmetic, path, tool, interpretation, safety, evidence or live recovery), locate the corresponding lesson, explain the mechanism, solve a fresh variant, and retest independently. If an actual backup or restore differs, preserve original and protected baseline; compare actual path set, lengths, bytes/digests and semantic values using a safe route. Do not repair real storage, reformat, change permissions or blindly overwrite a failed restore. Retry only in a new destination once safe mitigation has been established. Retain original failed attempt with its date and status.

| Failure pattern | Appropriate remediation | Independent retest |
|---|---|---|
| Wrong relative path or case assumptions | Lessons 02–03; redraw lexical and actual lookup separately | Resolve a new paper path under a stated model and identify when lookup fails |
| Wrong timestamp/object identity inference | Lessons 04–06; compare names, object IDs, timestamp scope | New paper link/metadata example; do not modify real ACLs or links |
| Offset or mode error | Lessons 07–08; trace state and file/directory access | New binary sequence or paper permission example |
| UTF-8 or semantic validation error | Lessons 09–10; count actual bytes, separate syntax/types/semantics | New non-ASCII and restricted-profile paper example; inspect safe fixture if applicable |
| Raw/encoded size or compression error | Lessons 11–12; write units, assumptions and formulas | New image/audio/bitrate and compression examples without generating large files |
| Unsafe archive reasoning | Lesson 12; revisit allowlist, expansion and fresh destination | Paper rejection of novel unsafe list; no creation/extraction of unsafe sample |
| Visibility/durability confusion | Lessons 13–14; redraw cache layers and sync/rename boundaries | New paper interruption point, explicit failure assumptions |
| Integrity/restore mismatch | Lesson 15, lab and project contracts; preserve baseline and all copies | Live fresh bounded case, full verification in new destination after cause/mitigation established |
| Fabricated evidence or serious safety error | Stop, document and seek authorized review; revisit orientation safety | Independent supervised safe procedure and valid observations; unresolved violation keeps hold |

Review again after approximately one day and one week; use fresh variants rather than memorizing keys. These revisits reinforce learning, not time-based automatic promotion. If you require help to solve a competency, mark it partial until you can independently reproduce it. No assessment threshold is changed during remediation. No gate is passed by attempting a dangerous activity.

Cleanup: retain protected source, backup, restoration and evidence until the independent assessment has finished. Close viewers. If you decide to remove the disposable workspace afterward, confirm exact folder alias and ownership, confirm no important files or unsaved evidence remain, use normal GUI handling of only that exact disposable case folder; if uncertain, leave it intact. No recursive deletion command. Do not remove backups to simulate failure. Keep only sanitized records for later curriculum use.

## 9. Post-submission reference key and reasoning review

**Stop here if the first independent attempt has not been preserved.** The following original keys and expanded guidance are for comparison after submission. They are not learner observations. For practical tasks requiring real evidence, the key describes the success condition rather than assigning a result. References to §6.3 in the original key mean the original roadmap's canonical manifest; the Case M manifest is reproduced in Section 5.1 of this file.

### 9.1 Original summative answer key (unchanged)

**Summative key.** 1 logical content length vs actual allocated storage affected by overhead/sparse/compression/sharing. 2 `/course/dataset/data/summary.json`; lookup may fail, permissions, symlinks etc. matter. 3 distinct on case-sensitive, may collide on case-insensitive even preserving original case. 4 suffix suggests format; validate bytes/syntax; hidden is display not access control. 5 mtime content change, ctime status change, birth time separate if exposed. 6 Windows volume namespace access / Unix-like namespace attachment, not physical disks. 7 hard names same underlying object, symlink target path may disappear, last name unlink may retain object through open reference under POSIX, not independent backup. 8 `123`, offset 3, seek 5, `6`, offset 6. 9 no by simple bits, actual ACL, ancestor permissions, privilege/policy or mount constraints. 10 5 B `42 C3 A9 0D 0A`. 11 quote `"a,b"` within CSV, double internal quotes if present. 12 syntax may be valid, total should 11; YAML quoted Boolean is string, profile mismatch. 13 32,000 B. 14 192,000 B; 1,536,000 bit/s. 15 reject; no extraction, size and entries violate bounds. 16 user buffer flush to lower layer, OS sync request under documented scope, device/filesystem and failure model necessary; crash threatens data/system, use supplied paper scenarios. 17 4:3≈1.3333:1, 25% reduction, 600 B savings. 18 atomic destination-name replacement when applicable; not all open readers switch, not universal or necessarily crash durable. 19 no; trust reference, finite hash collisions, unkeyed hash not authenticity. 20 preserve original and backup, mark fail, compare exact paths/size/bytes/hash/format/metadata if required, identify hypothesis and further evidence, only restore to fresh destination; pass only after all required checks succeed.

### 9.2 Expanded full-credit criteria for Q1–Q20

Use the following explanations to diagnose omitted reasoning. Accept equivalent independent wording that conveys all required concepts and qualifications. Numerical answers must include units when asked. Do not use the explanations to award a point to an incomplete first attempt.

**Q1 — Logical versus allocated storage.** Logical length is the byte count presented by the file abstraction; allocated physical/logical filesystem blocks may be rounded or affected by sparse extents, compression, sharing and metadata overhead. Logical payload sums do not determine consumed disk space. Full credit requires both definitions and a reason allocation can differ.

**Q2 — Path resolution.** Starting `/course/dataset/media`, one `..` returns to `/course/dataset`, and `data/summary.json` produces `/course/dataset/data/summary.json` lexically. Actual resolution also checks components, traversal rights, existence and link/mount behavior. A lexical result is not proof that the file exists or is safely contained. Do not operate on the example absolute path.

**Q3 — Case behavior.** On a case-sensitive namespace two spellings can be distinct; case-insensitive lookup may resolve the same name or prohibit a second name even if the stored spelling is preserved. This depends on filesystem and configuration; case preservation is separate from case sensitivity. Do not assume from OS branding alone.

**Q4 (critical) — Extensions and hidden status.** An extension is a naming convention and possible application association, not validation of file bytes, syntax, schema or safety. Hidden status is a display attribute/convention, not access control; an authorized process can still access the file. Both distinctions required.

**Q5 — Times.** In the Unix-like model mtime is content modification time, ctime is status/metadata change time (not creation), and birth time is a distinct creation timestamp where exposed. Times may have different precision, update behavior and tool support; they do not establish content equality or identity.

**Q6 — Namespace attachment.** A mount point is a place where a filesystem is attached to a namespace; a Windows drive letter is a namespace access mapping to a volume or other supported location. Neither implies a unique physical device; one disk can have multiple volumes, and mappings can be remote. Keep filesystem type and device separate.

**Q7 (critical) — Links and lifetime.** Hard names can refer to the same object in the applicable filesystem scope; mutation through one name affects the shared object. A symbolic link contains a target path and may dangle if the target name disappears. Under a POSIX-style model, the last hard name may disappear while a process retains an open reference; reclamation follows applicable reference lifetime. Neither link is an independent backup. All requested subparts and scope must be correct.

**Q8 — Offset trace.** File length = 6 bytes. Start offset 0. Read 3 yields `123`, offset 3; absolute seek 5 sets offset 5; read 3 yields only `6` because one byte remains, offset 6. A read may return fewer bytes than requested. A file offset is a position between bytes, not a one-based index.

**Q9 (critical) — Mode 0640.** Owner digit 6 = read+write; group digit 4 = read only; other digit 0 = no rights by simple bits. A group non-owner ordinarily cannot write by these mode bits. Actual access also depends on ACLs, ancestor traversal, identity/privilege, policy, filesystem and mount constraints. Do not modify permissions to test.

**Q10 — UTF-8 and CRLF.** `B` is one byte `42`; `é` (U+00E9) is two bytes `C3 A9`; CR and LF each use one byte `0D 0A`. Total 1+2+1+1 = 5 B, sequence `42 C3 A9 0D 0A`, assuming no BOM and precomposed character. A rendered glyph is not necessarily one byte.

**Q11 — CSV quoting.** Under the supplied comma-delimited profile, write `"a,b"` as one quoted field. Without quotes the comma separates fields. Double an embedded quote according to the profile. Do not infer CSV trust from field syntax or auto-open untrusted text in a spreadsheet.

**Q12 (critical) — Syntax versus semantics.** For counts 2 and 9, the intended total is 11. A JSON object containing total 12 may be syntactically valid but fails the specified semantic consistency check. A quoted YAML `"true"` is a string in the restricted profile, not Boolean `true`. Both distinctions matter to a data contract.

**Q13 — Raster payload.** Width × height × channels × bits/channel ÷ 8 = 100×80×4×8÷8 = 32,000 B. Assumes tightly packed RGBA8, no row padding, metadata, headers or compression. It is not an encoded image file size or allocated disk usage.

**Q14 — PCM.** 48,000 samples/s/channel × 2 channels × 16 bits/sample = 1,536,000 bit/s. Over 1 s, payload = 1,536,000 ÷ 8 = 192,000 B. Frame count 48,000; sample count across channels 96,000. No headers or padding. Bitrate and byte payload must both be correct.

**Q15 (critical) — Unsafe archive.** Reject extraction: declared 10 GiB expansion exceeds the small workspace/4 MiB expansion ceiling, and entries are unknown. A tiny compressed size does not bound expanded bytes. Use only allowlisted self-created trusted data, exact entry validation, resource checks and new safe destination. Do not create or extract the example.

**Q16 (critical) — Buffering and durability.** Application/library flush transfers buffered bytes to a lower layer; a filesystem sync requests persistence under its documented scope. OS page cache, device cache, filesystem configuration, hardware compliance, failure model and checked errors matter. File sync may not persist a new directory entry; appropriate directory synchronization may be needed. A deliberate crash or power loss is unsafe and not required. Use paper scenarios rather than claiming observed durability.

**Q17 — Compression metrics.** Original O=2400 B, package C=1800 B. Ratio O/C:1 = 4/3:1 ≈1.3333:1; savings 2400−1800=600 B; reduction 600/2400×100=25%. Package percentage is 75%, not the reduction. Compare logical original and archive byte lengths, not allocation.

**Q18 (critical) — Atomic rename.** Within a supported same-filesystem model, atomic destination-name replacement means applicable lookup observers do not see a transient missing destination solely due to replacement. Already-open readers may retain old objects. No universal cross-filesystem or multi-file transaction guarantee, and atomic live visibility is not unconditional post-crash durability. Appropriate file/directory sync, supported platform semantics and checked errors matter.

**Q19 (critical) — Untrusted reference.** A cryptographic hash comparison supports byte-integrity evidence only with a trustworthy reference; it is not absolute identity proof because finite digests allow collisions. An unkeyed hash does not prove origin or authenticity, especially when file and manifest can both be replaced. Protect and establish provenance of references; signatures with verified identity/key are a later mechanism. Do not infer encryption from hashing.

**Q20 (critical) — Recovery decision.** Reject a mismatch regardless of matching file count or length. Preserve original, backup and trusted baseline; compare expected and actual path sets, types, lengths, digests, exact bytes where appropriate, syntax, semantics and required metadata. Separate observed facts from hypotheses; investigate without destructive repair. If safe retry is possible, restore from a verified source into a fresh destination. Pass only after all required checks succeed; never alter expected hashes to match a suspect file.

### 9.3 Original Case M practical key (unchanged)

**M practical key.** M1 path `dataset/config/config.yaml` and case-level `evidence/baseline.tsv`; 9 canonical files and 4 dataset directories. M2 group r-x search/list, not create; hard alias same object within filesystem/time; timestamps not identity. M3 counts 2+9=11; total 10 wrong; note 9 B with LF and 10 B with CRLF; canonical manifest §6.3. M4 image `300×200×3=180,000 B`; audio `22050×16×2/8=88,200 B`; video `1,600,000×15/8=3,000,000 B`. M5 ratio `16000/10000=1.6:1`, savings 6000 B, reduction 37.5%; reject dangerous archive. M6 actual source/backup reference match, mutation digest differs; M7 actual restored tree matches. M8 visible file not necessarily durable; equal size but differing digest is failure; preserve protected baseline, inspect exact bytes from source/backup and retry only in a separate destination after establishing cause/mitigation; no real crash.

### 9.4 Expanded practical answer guidance

**M1.** Lexically, `dataset/media/../config/config.yaml` resolves to `dataset/config/config.yaml`; `dataset/media/../../evidence/baseline.tsv` resolves to case-level `evidence/baseline.tsv`. Nine canonical regular files occupy four immediate child directories. Add 59+44+5+33+9+512+1591+79+1644=3,976 B of logical payload. The actual root and measured values must come from the learner, not this calculation. Actual lookup requires confirmed path scope, existence, safe objects and rights.

**M2.** `0750` means owner rwx, group r-x and other --- in the simple model. A group non-owner can normally list/search the directory (subject to ancestor and other controls) but cannot create or remove entries because write is absent. Access to a known child depends on child permissions and applicable policy. Hard aliases a and b share one object within scope, not two independent backups. Timestamps are properties, not identity proof; unshown metadata is U, not a guessed value.

**M3.** Case M's CSV fields contain the label `a,b` as a quoted single field, two data rows with counts 2 and 9. Sum = 11; total 10 may parse but fails semantics. JSON should be an object with case M, rows 2 and total 11; the narrow YAML profile requires case M, the specified column sequence and Boolean `true`. In precomposed UTF-8 `M: café` has 8 B (ASCII M, colon, space, c, a, f = 6; é = 2), LF adds 1 → 9 B; CRLF adds 2 → 10 B. Canonical signature bytes are `00 FF 10 80 4D`. Actual editor outputs may differ in the declared reduced route; do not guess bytes, and do not modify the source to match a prediction.

**M4.** Raw raster: 300×200×3×8/8=180,000 B. PCM: 22,050×2 seconds=44,100 audio frames; mono 16 bits/sample = 2 B/frame; payload 88,200 B. Encoded video: 1,600,000 bit/s×15 s÷8=3,000,000 B. The first two are raw sample payloads, the last an estimate based on average encoded bitrate. All omit headers/overhead as stated. Codec defines encoding/decoding; container packages streams and metadata; extension alone cannot prove codec. Runtime memory needs decoded format, dimensions, layout, data type and other overhead.

**M5.** O=16,000 B, C=10,000 B: O/C=1.6:1, savings=6,000 B, reduction=37.5%, compressed percentage=62.5%. Reject case-colliding names or symlink entries even if compressed size is small. If optional safe ZIP was performed, compare actual package size separately against its original dataset size; it need not equal the hypothetical example. A paper alternative does not replace the mandatory directory-copy restoration.

**M6.** Canonical reference values are in Section 5.1. Verify actual source and backup per file, not a copied manifest. For the intended exact mutation of `M: café` followed by LF, inserting `!` before LF adds one ASCII byte (9 B to 10 B), and the changed content must have a different digest in this case. Actual editor behavior may differ. Recheck original and backup and preserve the baseline. No score 2 without observed actual comparison records and unchanged protected references.

**M7.** The exact declared actual scope must be restored to a newly created separate location. Every expected regular file and directory must match, no extras, per-path logical byte lengths and SHA-256 all equal to trusted baseline. For full canonical scope, the supplied total is 3,976 B across nine files. Correct restored content profile and semantic checks must also pass. The actual result is unknown until measured. Report metadata/functional/failure-domain limits rather than claiming a production recovery guarantee.

**M8.** A valid conditional conceptual diagram may show:

```text
application/library buffer --flush--> OS page cache (possibly dirty)
                                 --writeback/sync--> storage stack/device cache
                                          --applicable guarantees--> persistence
```

A supported single-file publication model may show:

```text
previous durable target -> write new unique temp file in same directory
 -> check writes/flush -> sync temp file and check result -> atomic rename
 -> required directory sync (where supported) -> verify content/recovery scope
```

Both are paper models, not executable instructions. File synchronization, directory synchronization and device compliance have different scopes; no universal or cross-platform crash guarantee. In the supplied equal-length digest mismatch, reject the restore; same byte count is not proof of byte equality. Confirm original and backup against the protected reference; compare suspect bytes and semantic fields; classify observed mismatch versus possible cause; if safe and a verified source exists, retry into a new separate destination only after establishing mitigation. Reverify every expected file and required semantics. No physical crash is needed. Do not represent supplied incident as an actual failure or change baseline to make it pass.

## 10. Final reflection and downstream curriculum handoff

Use the following final reflection to explain transferable engineering reasoning, not to add more mandatory implementation tasks. File names and tree layout support reproducible dataset ingestion; validated encodings and structured data contracts support reliable software and data pipelines; media size calculations support capacity planning; safe compression and archiving support artifact delivery; permissions and isolation support secure automation; buffered I/O and atomic publication explain reliability boundaries; trusted manifests, versioned copies and restore verification support reproducibility and model/artifact integrity. These foundational competencies do not replace production storage engineering, cryptographic design, advanced Linux administration, ML training, distributed consistency, or disaster-recovery architecture.

| Downstream topic | Evidence to retain / concept to reuse | Deferred implementation |
|---|---|---|
| Module 11 — Terminal, Shell and Linux Fundamentals | Safe workspace, paths, names, permissions, selected hash operations | Shell syntax, navigation, pipes, safe file manipulation |
| Module 12 — Programs, Languages and Runtime Foundations | File objects, bytes, open/read/close, format contracts | Programming interfaces and runtime details |
| Module 13 — Computer Networks and Internet Fundamentals | Size/rate units, local vs remote storage assumptions, verification | Network protocols and transfer diagnostics |
| Module 14 — Computer Security, Privacy and Reliability | Trust, least privilege, integrity vs authenticity, safe recovery | Cryptography, policy, advanced auditing |
| Module 15 — Virtualization, Containers and Cloud Compute Foundations | Mount/volume and persistence assumptions | Container/cloud storage lifecycle and isolation |
| Module 16 — GPU and AI Accelerator Architecture | Raw/encoded vs decoded sizes and data transfer | GPU/VRAM-specific models |
| Module 17 — System Performance Measurement and Troubleshooting | Logical versus allocated bytes, cache and evidence discipline | Controlled performance measurement |
| Modules 18–19 — Developer readiness and integrated capstone | Portable inventory, protected manifests, reproducible recovery evidence | Workstation and integrated system engineering |
| Later Linux / data / AI engineering | Structured ingestion, dataset integrity, checkpoint publication and recovery | Production pipeline, distributed storage, ML and MLOps implementation |

### 10.1 Final learner decision record

| Item | Your independently reviewed record |
|---|---|
| Attempt identifier and date | — |
| Knowledge fully correct /20 | Pending |
| Critical knowledge fully correct /9 | Pending |
| Practical tasks independently correct /8 | Pending |
| Formative score /45 and critical /9 | Pending |
| Project score /24 | Pending |
| All core lesson and G/I/P/M competencies at 2 | Pending |
| Required live hash/mutation/restore evidence verified | Pending |
| No unresolved safety/evidence violations | Pending |
| Optional U fields and allowed alternatives | — |
| Remediation/retest record | — |
| Independent review date / private evidence alias | Pending |
| Final gate decision | **Pending** |

The original instructional tree has a separate existence/completeness status from your learning progress. This file is the final scheduled assessment of Module 10. Do not proceed on the basis of file creation, elapsed time, a supplied answer, a successful author verification, or a partial score. Only after the complete module mastery gate passes and you explicitly choose to proceed, continue with `11-Terminal-Shell-and-Linux-Fundamentals/` in the roadmap. Keep the finalized instructional references unchanged unless a revision is requested. Revisit weak competencies using the appropriate lesson, fresh safe samples and independent evidence.
