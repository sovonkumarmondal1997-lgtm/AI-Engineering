# Module 10 — Organize, inspect and verify a sample dataset

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `Projects/01-organize-inspect-and-verify-a-sample-dataset.md` |

**Assessment case:** P — independent assessed practical project.  
**Estimated focused time:** 5–8 hours, including evidence and assessment; not a deadline.  
**Required reading:** [Project orientation](README.md) → [Project acceptance criteria](project-acceptance-criteria.md) → this implementation brief.  
**Completion contract:** all 12 criteria independently earn 2/2 (24/24), mandatory live integrity and restore checks pass, and no unresolved safety or evidence violations. Read the answer key only after first-attempt submission. This file is instructional, not a completed learner report.

## 1. Project brief and technical context

A fictional team is preparing a tiny dataset for a future data pipeline. They need a portable file layout, a documented format contract, a trustworthy integrity baseline, a controlled backup and a verified restore. Your responsibility is to produce a reproducible technical inspection package that a reviewer can understand without accessing your personal computer. The dataset contains two synthetic tabular records, structured configuration, text, binary bytes, and tiny multimedia assets. It is deliberately small so you can reason about each file, verify every byte and identify failures rather than relying on the apparent success of a file copy.

This is **not** a data-engineering pipeline implementation, ML training task, cloud deployment, file conversion job, filesystem driver, backup service, or production disaster-recovery system. Use only the supplied fictional case P. Do not collect personal data, download datasets, install tools, train a model or build parsers. The live deliverable is a separate restored copy matching the protected pre-mutation source within the declared scope, together with accurate mathematical analysis, architecture diagrams and evidence. The original dataset is never deleted to simulate loss. A same-device copy and restore tests a defined functional recovery path, not independent hardware failure tolerance.

### 1.1 Outcomes and prerequisites

Before starting, complete the module entry gate, all fifteen theory gates, and distinct guided G and independent I practical gates. Review any missed formative questions; final formative and summative assessment remain separate module requirements. Use the [module overview](../README.md), [learning notes](../learning-notes.md), [lab orientation](../Labs/README.md), [guided laboratory](../Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) and [independent laboratory](../Labs/02-independent-practice-and-evidence.md) as prerequisite resources. G/I evidence may inform your plan but cannot substitute for fresh P observations.

| Competency | Independent project demonstration |
|---|---|
| Namespace and identity | Draw trees, resolve relative and absolute paths, inspect metadata, distinguish identities, names, links and filesystem boundaries. |
| Access and protection | Trace open/read/seek/close, interpret permission bits, qualify ACL and platform behavior without changing permissions. |
| Digital representation | Explain actual bytes, UTF-8 and newlines, inspect restricted CSV/JSON/YAML, distinguish syntax, structure and semantics. |
| Capacity | Compute raw image/audio/video and encoded bitrate estimates with units; analyze compression, archive overhead and transfer cost. |
| Integrity | Establish complete path/size/SHA-256 baseline from actual source, protect the reference, verify backup and detect a copy-only mutation. |
| Recovery | Restore from a verified backup to a new destination, reconcile exact structure, bytes and selected semantic properties. |
| Reliability | Draw file-access, buffer, journal and publication flows; classify atomicity, visibility, consistency, durability and recoverability. |
| Engineering evidence | Report reproducibly, distinguish observation from inference, preserve failed checks and explain remediation. |

No programming, specialized storage hardware or system administration is a prerequisite. Use a calculator, paper, trusted local file manager and plain-text editor. An existing local SHA-256 utility is required for a live pass; a trusted media viewer, hex viewer, restricted-format parser or archive manager is optional. The approved prewritten Python helper is permitted only if a suitable interpreter is already available. Do not implement code for this project. Use your own calculations and observations; needing conceptual assistance means that competency requires a fresh independent attempt before it can earn 2/2.

## 2. Workspace and evidence contract

### 2.1 Select the practical route

- **Full canonical route:** use the original fixture maker in [Labs/README.md](../Labs/README.md), section 6.2, with `CASE = 'P'`, or mentor-provided exact copies of the nine known assets. Verify the nine canonical file lengths and digests in section 4. The helper creates a fresh `fs10-` directory and `inbox` using exclusive writes. Do not modify any other line or execute unknown code.
- **Reduced route:** if the helper or some assets are unavailable, manually create the known text profile in a fresh directory, at minimum `records.csv`, `summary.json`, `config.yaml`, `notes.txt`. Declare exact included paths before baseline; use only permitted names. If editor newline/encoding bytes differ, establish an independent actual-original manifest rather than claiming canonical equality. All nine canonical paths, media calculations, archive safety and architecture tasks remain required on paper. At least two actual content types, actual mutation mismatch, verified backup and separate live restore remain mandatory. Preserve correct semantic profile. No imaginary hashes for omitted files.
- **No safe live route:** perform safe paper reasoning and mark live core project gates pending. Do not substitute author results or copy a previous lab. Stop and seek authorized assistance when safety or essential tool availability is uncertain.

### 2.2 Mandatory preflight and resource ceilings

Use an ordinary account and a private, learner-owned, local, non-synchronized learning folder on a stable filesystem. Choose it visually first. Confirm available space via native storage properties; keep at least 128 MiB free. Do not use system folders, shared or production data, network mounts, existing project roots, symbolic-link or reparse-point destinations, or confidential data. Back up important work independently before beginning. All modifications are limited to a new project case, not the curriculum files or prior G/I workspaces. Work in one small foreground operation at a time; no elevated privileges, no permission/ownership changes, no mounts, no formatting, no disk repairs, no raw devices, no crash experiments, no cache manipulation, no recursive deletion commands, no active macros, no unknown scripts, no unsafe extraction.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

Stop if a destination exists, a path is ambiguous or outside the case, an unknown entry or link appears, a security prompt appears, a process unexpectedly starts, available space falls below the reserve, a command exceeds 30 seconds, or a limit is violated. Cancel normally; never force an unsafe operation to complete. Preserve safe evidence, protect the original and backup, and ask an authorized administrator if necessary. Do not attempt to repair the real filesystem. If in doubt, leave the case in place. A known failed check must remain a failure until valid independent evidence resolves it.

| Preflight item | Learner record (fill before creating P) |
|---|---|
| Prior theory and G/I gates | |
| OS and version, tool/version (or U) | |
| Local workspace alias; ownership, no links, private/non-synced | |
| Available bytes or MiB, checked time and method | |
| Selected route and exact allowed actual path set | |
| Intended dataset/backup/restore roots, initially absent | |
| SHA-256 tool available; archive/media capability | |
| Workspace/file/resource ceilings understood | |
| Stop, privacy, cleanup and error policy understood | |
| Decision: proceed / pending / stop | |

### 2.3 Evidence classification and method

Use S = supplied synthetic scenario or reference, C = calculated expectation, D = documented fact, O = actual observation by learner, I = inference, U = unknown/unavailable. V identifies author verification, never learner observation. Distinguish case I from evidence label I by context. Record a date and time with timezone, method and exact case-relative path. Do not publish usernames, absolute personal paths, hardware serials, volume identifiers, access-control details or credentials. Use aliases and sanitized excerpts. Preserve first-attempt reasoning even if incorrect; append corrections rather than concealing failures. Do not turn a supplied answer into O or an inference into a root-cause claim. A blank cell is not a pass. Record U and explain the consequence; for essential live tasks U means pending.

| Evidence ID | Task | Input/source class | Method or action | Expected (S/C/D) | Observed (O/U) | Decision and explanation |
|---|---|---|---|---|---|---|
| | | | | | | |

### 2.4 Tool selection and path context

Use GUI file properties first. Open only known tiny text fixtures in plain-text, preferably read-only, mode. Do not save or autoformat originals. Use built-in media properties or trusted player; if a codec is missing, record U and use supplied properties, no download. Check working directory via `pwd` or `Get-Location` before any read-only command. The examples below assume the organized case root, not `dataset/config` or the original curriculum folder. If a command is unavailable, use the documented GUI or supplied alternative. Inspect ACLs read-only and sanitize output; never change permissions. Read [lesson 08](../08-file-permissions-ownership-and-access-control.md) for access-control boundaries.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

For the reduced route, skip a command whose named file is absent, or substitute only an existing declared permitted fixture path if the command is appropriate. GNU `stat` and BSD/macOS `stat -x` differ; `df -P` may only establish mount mapping. A volume/drive letter is not a physical-disk identifier. `file` or a Properties dialog supplies a type hint, not formal format validity. An unavailable timestamp or identifier is U; do not manufacture it. No terminal-specific speed requirement, no benchmark, no real crash.

## 3. Stage 1 — Plan and preflight

**Purpose:** declare the problem, data contract, failure scope and success predicate before touching files. A reproducible procedure is a set of explicit inputs, operations and acceptance checks, not a retrospective success story.

1. Write the project goal in one paragraph in `evidence/P-report.md` after the case exists (plan on paper first). Declare what is out of scope, the intended logical copy/restore scope, and the assumption of a stable learner-owned local filesystem without concurrent writers.
2. Review the [acceptance criteria](project-acceptance-criteria.md); identify evidence for all twelve criteria. Record how each mandatory criterion will be demonstrated on your chosen platform.
3. Plan the exact case-relative tree in section 4; declare full or reduced actual set. Predict canonical file count and total bytes independently from P reference lengths; do not reuse G values. Write the intended source, backup, mutation and restore destinations. Evidence remains outside dataset.
4. Check the preflight record, reserve and limits in section 2.2. If proceeding with Python, use the existing interpreter and exact approved helper with P, following the orientation instructions. Use only one fresh case. If reduced, create the known four or more allowed files in a new inbox using the fixture profile in section 5; do not pretend omitted media exists. Record the exact route and source provenance. Keep the inbox intact.
5. Set up a new `evidence` directory under this case. Do not create `backup`, `mutation`, `restored`, `practice.zip` or `zip-restored` in advance if their existence would violate the later exclusive destination checks. Check the actual root privately and use the alias `fs10-P` in your notes.

Suggested allocation (adapt freely; not an assessment deadline): preflight 30–45 min; organization/inspection 45–75 min; formats and math 60–90 min; live baseline/backup/mutation/restore 60–100 min; diagnosis, evidence and review 75–120 min. Take normal breaks. Completion depends on evidence rather than time.

## 4. Stage 2 — Organize and inspect

### 4.1 Expected structure

The following is an intended tree, not your actual observation. Create the four dataset folders; from inbox, copy only the exact permitted files to their matching destinations. Check every source and destination before copying, reject overwrite prompts, verify each created entry. Keep all evidence and copies outside dataset. For a reduced route, draw both this full planned tree and your actual subset tree; never add unexpected placeholder media.

```text
fs10-<unique>/
├── inbox/                     original known fixtures, protected
├── dataset/                   source tree under verification
│   ├── config/
│   │   └── config.yaml
│   ├── data/
│   │   ├── records.csv
│   │   ├── signature.bin
│   │   └── summary.json
│   ├── docs/
│   │   ├── notes.txt
│   │   └── repeat.txt
│   └── media/
│       ├── clip.mp4
│       ├── tile.png
│       └── tone.wav
├── evidence/                  manifests and reports only
├── backup/                    created at stage 6
│   └── dataset/               verified independent logical copy
├── mutation/                  created at stage 7
│   └── notes.txt               only disposable changed copy
└── restored/                  created at stage 8
    └── dataset/               restored from verified backup
```

Optional `practice.zip` and `zip-restored/` are siblings of dataset, not within it. The dataset root is not counted among its four immediate child directories. An expected regular file must be a regular file, not a symlink, junction, shortcut, directory or device. Reconcile exact names including case and exact directory structure, not just file count. The source root and backup root should be separate actual directories, not aliases. Never follow links or search an arbitrary parent.

### 4.2 Protected canonical P manifest (S)

This is the independent reference supplied with the fixture, not a statement of what your computer contains. SHA-256 digests are lowercase hexadecimal; compare equivalent case of digest representation consistently (path case is a different issue). Byte lengths are logical sizes. Inspect all nine rows on paper and independently sum lengths. During baseline stage, record actual results in a separate table. Do not edit this table to match a changed file.

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `2a6f595429d78a540f4977ace0991ce88dc04b3dd65fda750543e394a4498651` |
| `data/records.csv` | 48 | `6c96b62e8e5c1563bb753421c8303f306650cb78b2b71126b1bdd2bd07dab7bf` |
| `data/signature.bin` | 5 | `096338ad59a5ade950ee4e1ad24678d3545b66cba123928529eaa6fae3992492` |
| `data/summary.json` | 33 | `c75df11216c59f6fe868b700e6bc162aa04f9abcff66d7c302a344c0f2096e9b` |
| `docs/notes.txt` | 9 | `3d9f8aa725015a4d26294c65a18883b41d6aff8336b412d0c69a627d7bf1f401` |
| `docs/repeat.txt` | 512 | `341f804e4c76783721fc432346ec4a6d6baf5339b65966fbec70fc5f1d7f01e1` |
| `media/clip.mp4` | 1591 | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |
| `media/tile.png` | 79 | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | 1644 | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |

### 4.3 Inventory and path worksheet

Create `evidence/inventory.tsv` or an equivalent table. Enumerate only the allowlisted directories, inspect each expected object type and exact logical length, and list relative paths in lexical order using `/` for manifest separators. Compare planned and actual set, sizes, object types, counts, encoding/format and metadata source. Inspect the actual dataset folder visually for unexpected/hidden entries; hidden status is not access control. Do not delete an extra file to make your inventory pass. Report and stop if an unexpected entry appears. Distinguish logical bytes from allocation (clusters/blocks, compression, sparse files, shared storage); do not sum disk allocation to calculate content size. A file entry name is not identical to an object identifier.

| Relative path | Expected kind/size | Observed kind/size | Encoding or type (D/S/O/U) | Metadata reference | Status |
|---|---|---|---|---|---|
| | | | | | |

Solve these paths from the declared working directory `dataset/config`, using a case alias; then explain how actual path lookup may differ due to existence, permissions, links or mount boundaries. Do not create the paths just to prove a lexical result.

| Relative input | Lexical result (learner) | Actual lookup check or U | Reasoning |
|---|---|---|---|
| `../data/records.csv` | | | |
| `../media/clip.mp4` | | | |
| `../../evidence/baseline.tsv` | | | |

Give one illustrative Unix absolute path rooted at `/` and one fully qualified Windows drive path for the same conceptual file. Explain why `C:folder` may be drive-relative whereas `C:\folder` is drive-rooted; a relative path depends on working-directory state. These are paper paths, not instructions to access external files. Compare case preservation and sensitivity, filename portability, hidden status, extension vs byte signature, and lexical normalization vs real resolution. The same written pathname can refer to different objects across mount configurations or time. Avoid relying on filesystem case behavior for collision prevention: use exactly the canonical lowercase names.

### 4.4 Metadata, filesystem, identity and access analysis

Read [lesson 04](../04-filesystem-metadata-timestamps-and-file-identifiers.md), [lesson 05](../05-mount-points-drive-letters-and-filesystem-types.md), [lesson 06](../06-inodes-hard-links-and-symbolic-links-intuition.md), [lesson 07](../07-file-descriptors-handles-and-open-read-write-close.md) and lesson 08 as needed. Inspect one mount/volume mapping for this case and two file metadata records (CSV, notes, or one supplied media file). Do not traverse unrelated volumes. Use the available UI or read-only commands; if a field is unavailable, supply a labeled paper analysis instead. Distinguish modification, access, Unix status-change and creation/birth times; availability and update policy depend on platform, and timestamps are not integrity evidence. Note that even reads may affect access time under some policies. Record exact length, file kind, available permission/owner fields (sanitized), timestamp timezone and identifier scope; do not publish actual sensitive IDs. The file system stores namespace and metadata; a mounted filesystem appears at a location or volume access path, not necessarily one physical device.

| Record | Path alias | Logical B | Modified/access/change/birth (O/U) | Object identity scope (D/O/U) | Permissions (sanitized) | Interpretation/limitations |
|---|---|---:|---|---|---|---|
| A | | | | | | |
| B | | | | | | |

Paper tasks (no actual link creation, mode changes or descriptor code):

1. Draw a hard link, a symbolic link and an independent copy in an inode-style local filesystem model. Show two names referencing one object, a link storing a target path, and a separate file object. Explain what may happen to an open reference when a name disappears, and why a hard link/symlink/shortcut is not an independent backup. Explain filesystem/time scope of object identifiers; different names with matching bytes need not be the same object.
2. Interpret regular mode `0754` and directory mode `0710`. Use weights read=4, write=2, execute/search=1 for each owner/group/other triplet. Explain directory search versus listing and file read/write/execute; consider parent directory access, ACL, privileges and mount/security policies. Do not use `chmod`, change ownership or test prohibited access. Windows ACLs are not equivalent to Unix bits.
3. For the supplied binary sequence `DATA42`, starting at offset 0, trace read 3, seek absolute offset 4, read 4, close. Record returned bytes, requested vs actual counts, offset before/after, EOF and what close releases. Draw application/file object → descriptor or handle → OS open state/offset → underlying file object. Note that duplicated POSIX descriptors can share open description state, and independent opens need not; Windows handles differ. Explain why writes/close do not automatically imply durability.

| Operation (S) | Requested count or offset | Returned bytes | Offset after | Explanation |
|---|---|---|---|---|
| Open read-only | | | | |
| Read 3 | | | | |
| Seek to 4 | | | | |
| Read 4 | | | | |
| Close | | | | |

## 5. Stage 3 — Validate the dataset profile

**Purpose:** verify content at distinct levels, not merely whether an application opens it. The supplied P inputs below are S; use your own parsing/inspection and mark O only for what you actually checked. Open text without saving. Do not upload files to online validators or execute active content. A trusted local parser already available may be used on this narrow known fixture; no package installation. Manual checking of this limited profile is acceptable, not a claim of exhaustive standards conformance.

CSV expected content (comma delimiter, CRLF after every physical row including last, UTF-8 without BOM; the display block alone does not determine line endings):

```csv
id,label,count
p01,"train,set",8
p02,test,11
```

JSON expected compact text, UTF-8 without BOM and one final LF:

```json
{"case":"P","rows":2,"total":19}
```

YAML restricted fixture (UTF-8, LF after each line, spaces, exact mapping and list; Boolean `true` unquoted):

```yaml
case: "P"
columns:
  - id
  - label
  - count
strict: true
```

Plain note is `P: café` plus one LF. Repetitive file is 256 copies of `P` followed by LF (512 bytes). Custom signature is `00 FF 10 80 50` in hexadecimal, exactly five bytes; it is an educational private signature, not a registered standard. Never open a binary file as editable text. If you have a trusted local byte viewer use read-only mode; otherwise record S/U. The `.bin` suffix does not prove those five bytes, and a known prefix does not prove complete validity. For all text, record whether actual encoding and line endings can be established through a trusted read-only hex view or editor status, rather than assuming from visual appearance. `é` is U+00E9, encoded as `C3 A9` in UTF-8; LF is `0A`, CRLF is `0D 0A`. Compute the notes byte count and compare hypothetical CRLF and BOM variants. Note that equivalent-looking text can have distinct bytes (e.g., normalization), and line-ending/whitespace changes may preserve semantics yet change hash.

Check each of three layers:

- **Syntax:** is the representation grammatically valid under the stated restricted profile? CSV quoting must correctly contain comma-bearing labels, JSON must use quoted property names and no trailing comma, YAML indentation and scalar interpretation must follow the contract. A parser accepting a permissive dialect does not establish profile validity.
- **Shape:** expected fields, rows, types and keys? CSV exact header, two data records with integer counts; JSON one object with case, rows, total and correct types; YAML case string, ordered list of columns and Boolean strict. Count physical rows separately from CSV logical records; this fixture contains no embedded line breaks in quoted fields.
- **Semantics:** do independently counted rows and summed counts agree across CSV and JSON? Does configuration match the header and P case? A syntactically valid wrong total is a semantic failure. Do not alter source to correct it.

Record the header, record count, labels, count sum, JSON fields and types, YAML fields and types, newline assumptions and byte evidence. Use `format-validation.md` for the following matrix. Test four paper-only variants: unclosed CSV quote, JSON trailing comma, valid JSON with total 18, and YAML `strict: "true"`. Classify syntax/shape/semantic failures separately, not all as syntax errors. The supplied variants must not be saved in source or executed. Explain why alternate JSON whitespace can change hash but leave parsed values equal. A known invalid variant is not an actual corrupt restore.

| Asset/variant | Syntax | Shape/profile | Semantic agreement | Evidence/method | Decision |
|---|---|---|---|---|---|
| CSV original | | | | | |
| JSON original | | | | | |
| YAML original | | | | | |
| CSV unclosed quote (S) | | | | | |
| JSON trailing comma (S) | | | | | |
| JSON wrong total (S) | | | | | |
| YAML quoted Boolean (S) | | | | | |

## 6. Stage 4 — Multimedia and capacity analysis

**Purpose:** estimate raw payload and transport requirements using a declared representation; distinguish encoded file length, logical raw data and runtime model memory. Use [lesson 11](../11-images-audio-and-video-as-digital-data.md) and [lesson 12](../12-lossless-lossy-compression-and-archives.md). Inspect only the known tiny assets using trusted tools. A thumbnail does not prove full decoding, and unsupported playback is not evidence of corruption. Record O where observed and S/U otherwise. Never install a codec pack or perform a large allocation to prove arithmetic.

| Common asset | Supplied properties verified by author | Observation target (not guaranteed display) |
|---|---|---|
| `tile.png` | PNG, 2×2 raster, 8-bit RGB per channel (three channels), 12 raw pixel bytes, 79 encoded bytes; PNG 8-byte signature `89 50 4E 47 0D 0A 1A 0A` | Dimensions, file bytes, type hint; inspect with trusted built-in viewer |
| `tone.wav` | PCM little-endian 16-bit signed, mono, 8000 samples/s, 800 frames, 0.1 s silence, 1600 sample bytes, 1644 total bytes for supplied header; RIFF/WAVE | Duration, channel count and rate if exposed; silence is intentional |
| `clip.mp4` | MP4, H.264, 16×16, YUV 4:2:0 8-bit, 2 fps, two frames, 1 s, no audio, 1591 encoded file bytes | Video properties and codec if supported, otherwise use supplied fields; no codecs to install |

### 6.1 Independently calculate fixture payloads

Use B=8 bits, MB=1,000,000 B, MiB=1,048,576 B, Mb/s=1,000,000 bit/s. For tightly packed RGB/RGBA, `raw B = width × height × channels × bits/sample / 8`. For PCM, `raw B = samples/s/channel × channels × bits/sample × seconds / 8`; an audio frame has one sample per channel. For fixed-rate video, `raw B = B/frame × frame count`; raw data rate is frame size times fps. For even-dimensional planar YUV 4:2:0, the Y plane has one sample/pixel; each chroma plane has one quarter as many samples. Assume 8-bit samples, no stride padding, no headers, no extra streams. Encoded file size is measured separately, not derived from dimensions alone.

Calculate all three raw payloads from the supplied media properties; show intermediate counts. Compare raw and encoded sizes without claiming that codecs must always make files smaller. A PNG preserves sample values in its lossless representation but re-encoding may change the file bytes. WAV is a container and the particular fixture is PCM; MP4 is a container and the fixture uses H.264. JPEG/MP3 commonly involve lossy encoding, while PNG/FLAC are lossless for their supported representations. Explain why an actual decoded array or tensor can differ from on-disk data because of dtype, dimensions, layout, padding, batch and intermediate allocations.

| Fixture | Declared raw representation | Raw calculation (C) | Encoded reference B (S) | Observed B/properties (O/U) | Interpretation |
|---|---|---|---|---|---|
| PNG | RGB8 | | 79 | | |
| WAVE | PCM16 mono | | 1644 | | |
| MP4 | YUV 4:2:0 8-bit | | 1591 | | |

### 6.2 Future capacity planning (paper only)

A separate hypothetical team plans 1,000 raw 256×256 RGB8 tiles and 200 raw audio clips, each 5 seconds of 16 kHz mono PCM16. No headers, alignment, compression or container overhead. Calculate image bytes per item and for all images; audio sample frames per clip, bytes per clip and for all clips; combined logical B, decimal MB and binary MiB. Estimate ideal serial payload transfer duration on a 20 Mb/s link. This ignores setup, protocols, latency, contention and compression; real transfer is not guaranteed to take this time. Do not create the proposed dataset.

A separate encoded video averages 2.5 Mb/s video plus 96 kb/s audio for 40 seconds. Estimate encoded stream payload in B and MB; container metadata and additional streams are omitted. Average bitrate matters for variable-rate media. `payload B = (video bit/s + audio bit/s) × seconds / 8`. Explain how runtime memory and storage capacity affect a data pipeline differently.

Compression planning: for original logical bytes O=120 MiB and compressed package C=48 MiB, find savings S=O−C, ratio O/C:1, percentage reduction `(O−C)/O × 100%` and compressed percentage `C/O × 100%`. Use the same units for both values. Provide a separate example where archive metadata produces expansion; a negative reduction is legitimate. Do not compare allocated bytes with logical bytes. Compare theoretical planning with actual tiny ZIP in stage 6 or use its paper alternative. All of these are numerical exercises, not benchmarks or observed business costs.

| Calculation | Assumptions and inputs | Steps (with units) | Result (C) | Independent check |
|---|---|---|---|---|
| 1,000 tiles | | | | |
| 200 PCM clips | | | | |
| Combined payload B/MB/MiB | | | | |
| Ideal link transfer | | | | |
| Encoded video | | | | |
| Compression savings/ratio/reduction | | | | |
| Expansion example | | | | |

Save your work in `media-and-capacity.md`. Preserve the first attempt until submission; answer key is at the end. Correct use of units and assumptions is required, not merely a number.

## 7. Stage 5 — Freeze the learner's reference baseline

**Purpose:** create the reference against which backup, mutation and restored bytes are judged. This is a learner evidence baseline, not a curriculum freeze. Study [lesson 15](../15-checksums-integrity-backups-and-restore-verification.md). No digest values are learner observations until actually computed. The canonical table in section 4 is an independently supplied reference, not your newly captured baseline.

1. Confirm the exact planned and actual regular-file path sets and expected directories, with no extras, links or unknown objects. For every included file, inspect exact logical size and compute SHA-256 using the appropriate read-only utility from section 2.4. Repeat for each known path individually; do not hash arbitrary directories or unrelated files. Record path and digest (64 hexadecimal digits), method and date/time. Hashing bytes is distinct from filename, metadata and authenticity. If useful, test exact ASCII bytes `61 62 63` (`abc`, no BOM/newline) in a separate disposable file outside dataset: compare with `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`. Do not assume shell `echo` omits a newline.
2. Full route: compare every measured size and digest against the protected canonical P table. Mark a mismatch as failed and stop; do not redefine the reference. Reduced route: explicitly state missing assets and any editor newline/BOM differences, confirm actual original matches the restricted semantic profile, record the actual-original reference and the difference from canonical expected values. Never relabel noncanonical input as canonical. If the difference is unexplained or source trust is uncertain, stop and investigate.
3. Create `evidence/baseline.tsv` with one row per actual source regular file, sorted by the exact relative path. Use three fields separated by TAB: path, logical byte length (decimal integer), SHA-256 (lowercase hexadecimal). Specify algorithm, text encoding, line-ending convention, inventory root, route, provenance and time separately in `P-report.md` so the digest column is unambiguous. Use UTF-8 without BOM where available; preserve the actual chosen manifest encoding. A header is optional only if clearly declared; consistency is essential. Do not include the manifest in its own inventory, and do not use a manifest of the backup as a replacement for the original. Record exact expected directory set in the tree/inventory as well; files alone do not establish empty directory structure.
4. Copy the verified manifest to a separate new `evidence/baseline-protected.tsv` and confirm it matches the original manifest bytes. Keep both outside dataset and backup, do not edit after baseline. The protected copy is logical separation within the sandbox, not tamper-proof storage. Record actual original `docs/notes.txt` length and digest explicitly for the mutation check.
5. Check every row before continuing. An unkeyed hash with a trusted reference gives strong evidence of matching bytes, not perfect mathematical identity or source authentication. A party replacing both file and unprotected reference can defeat a naive check. CRC32 is useful for accidental errors but not equivalent to SHA-256 for adversarial integrity; encryption provides confidentiality under its own assumptions, and a digital signature can support authenticity given trusted key/identity. Preserve provenance.

The following table is a worksheet, not a substitute for the actual `baseline.tsv`. Keep the expected and measured columns separately so a failed comparison cannot disappear.

| Actual-source relative path | Expected B | Expected SHA-256 | Observed B | Observed SHA-256 | Method/time | Decision |
|---|---:|---|---:|---|---|---|
| | | | | | | |

Gate: every actual expected path, size and digest comparison must pass within the declared route. If a tool is unavailable and no approved local alternative exists, mark pending, not pass. Do not continue to a supposedly verified backup of an unresolved baseline. File metadata or successful parsing cannot substitute for this byte comparison.

## 8. Stage 6 — Create verified backup and analyze archives

**Purpose:** demonstrate that a separately stored logical copy corresponds to the trusted baseline. Backup creation is not yet a demonstrated restore. Use only the declared dataset and a new destination. Do not change the original or protected manifest.

### 8.1 Directory-copy backup (required)

1. Check space and limits again. Confirm that `backup` does not exist (including a link with that name). Create a new `backup` directory using the file manager; confirm it is empty, within the case and not a link. Copy the dataset directory itself into it, producing `backup/dataset/` with its expected child directories and files. Do not use Cut, synchronization, a shortcut, a symlink, or a hard-link alias. Cancel any replace/merge/overwrite prompt.
2. Inspect the entire bounded expected backup tree, including directories. Compare actual exact path set against baseline; reject extra/missing entries and nonregular objects. Compute each backup file's logical length and SHA-256, using the same algorithm and root-relative names. `backup/dataset/data/records.csv` must be compared as `data/records.csv`, not as a differently prefixed key.
3. Enter each comparison in `backup-comparison.tsv`: relative path, baseline B/hash, actual backup B/hash, decision, evidence source. Confirm exact file count and aggregate logical B; do not call the backup verified if one file is missing or unreadable. Stop on failed check, retain both source and failed copy; diagnose only known paths and retry in a new bounded case after review. Do not overwrite evidence.
4. Recheck original note digest. Explain why this backup is independent in logical bytes but shares device/failure domain. RAID may tolerate some drive failures but does not provide historical recovery from all deletions/corruption. Sync may propagate changes; snapshots may share storage. Discuss separate device/location, versioned retention, offline/immutable access and periodic restore tests conceptually; do not configure enterprise systems. Recovery point/time objectives express allowed loss time/recovery time, not measured guarantees here.

| Relative path | Baseline B/hash | Backup observed B/hash | Exact match? | Method and exception |
|---|---|---|---|---|
| | | | | |

### 8.2 Optional trusted ZIP route (separate from required restore)

Perform only after baseline and backup verification, using the approved optional helper in [lesson 12](../12-lossless-lossy-compression-and-archives.md) (original §6.6 workflow) or an existing trusted GUI that exposes sufficient entry metadata. The helper is only for a full canonical case; it creates `practice.zip` exclusively and writes allowlisted names into a fresh `zip-restored` directory. It is not an untrusted archive extractor. Review the documented preconditions and limits, run from the verified case root only, no concurrent changes. Do not use arbitrary `extractall`, shell wildcards, encrypted archives, nested archives, absolute paths, traversal, or links. Do not create malicious archives. Use the paper route if full checks cannot be established. The mandatory directory restore is not waived by ZIP success.

Before extracting, require the exact allowed regular-file set (declared single outer `dataset/` prefix acceptable for GUI if normalized consistently), expected directories only, no duplicates or case collisions, no special objects, no suspicious sizes. Compare uncompressed sizes to baseline, verify total ≤4 MiB and each ≤1 MiB, archive ≤4 MiB, and workspace limits. Check new empty actual destination, not only lexical names; do not traverse reparse points or symlinks. Do not infer resource safety from compressed bytes alone. Read only within declared limits; if a GUI does not expose needed checks use the reviewed helper or paper alternative. Stop on any uncertainty. After extraction, compare actual exact paths, logical lengths and SHA-256 against the independently protected baseline; archive CRC is not a substitute. Do not execute extracted content. Measure actual archive length, calculate O/C and reduction from logical input sum and package logical length; note that ZIP metadata and compression settings affect the result. Do not claim a universal ratio.

Paper alternative (S, unrelated to actual P size): original logical input 10,000 B and package 7,500 B. Calculate ratio, saved bytes and percentage reduction, label C. Explain what further inspection would be required before extraction. No simulated extraction may be described as actual. Reject these paper-only proposed names/entries: `../note`, absolute `/tmp/note`, `C:\note`, duplicate `data/records.csv`, `data/records.csv` plus `DATA/RECORDS.CSV`, symlink, encrypted entry, or archive nested within archive. State why each violates the allowed contract. Distinguish TAR (archive) from GZIP (compressed stream), TAR.GZ (archived then compressed), ZIP (archive with optional compression), lossless from lossy. Recompression of already encoded media may save little or increase total package size. Do not extract the hypothetical examples.

| Archive evidence | Learner value |
|---|---|
| Route: actual trusted ZIP / S paper only | |
| Original logical input sum and package length | |
| Allowed entries, types and expanded-size checks | |
| Destination and resource preflight | |
| Ratio, savings, reduction and assumptions | |
| Exact restored set/size/hash comparison (actual route only) | |
| Why ZIP result is not directory restore or production backup | |

## 9. Stage 7 — Detect a controlled change

**Purpose:** demonstrate that integrity verification detects a changed byte sequence while preserving original and backup. A changed timestamp alone is insufficient. Keep the trusted reference fixed.

1. Confirm the original and backup notes still match baseline. Create new empty `mutation` directory inside the case. Copy only `dataset/docs/notes.txt` to `mutation/notes.txt`. Verify the mutation copy initially matches original by size and digest. Check the path before opening the editor; never edit source, inbox or backup. Do not use a hard link, shortcut or synchronized copy.
2. In plain-text mode append ASCII `!` immediately before the final LF. Save only `mutation/notes.txt`; if the editor changes newline, BOM or appends after LF, record the exact actual bytes or available evidence instead of forcing the expected length. Do not change permissions or use binary editors to modify originals. Intended canonical change is one additional byte, but actual editor output may differ. Compute observed post-change logical length and SHA-256; compare to protected original. The changed-copy mismatch is the expected diagnostic outcome, not a failure of the protected source.
3. Recompute original and backup notes hashes and sizes, and confirm the protected manifest remains unchanged. Record the actual changed-copy comparison and unchanged original/backup checks in `mutation-comparison.tsv`; preserve before/after evidence. If any protected bytes change, automatic hold; do not regenerate the reference. If hash is unchanged after editing, check that the correct file was saved and that actual bytes changed, without modifying protected copies. If essential mismatch demonstration is unavailable, gate pending.
4. Explain why even a same-length byte substitution could produce a different digest. A digest mismatch is evidence of different bytes (given correct hashing/comparison), not proof of malicious action, hardware failure or a particular root cause. Do not conclude that an entire dataset has failed because a deliberately separate mutation copy differs: the expected integrity decision applies to the target path and role. A mismatch at any *expected restored path* is different and fails the restore.

| Object | Expected role | Actual B before | Actual SHA-256 before | Actual B after | Actual SHA-256 after | Decision |
|---|---|---:|---|---:|---|---|
| Source notes | Unchanged | | | | | |
| Backup notes | Unchanged | | | | | |
| Disposable notes | Changed | | | | | |

## 10. Stage 8 — Restore and verify

**Purpose:** show that the verified backup can reproduce the required source data in a new destination, with original and backup protected. A successful copy operation, archive creation or matching total byte count is insufficient. This is a mandatory live activity.

```text
protected reference  ────────────────┐
                                    │ compare each phase
source dataset ──copy──> verified backup ──copy──> fresh restored/dataset
      │                        │                        │
      └──> disposable mutation │                        │
           (expected mismatch) │                        v
                               └──────────────> exact tree + sizes + SHA-256
                                                + selected format semantics
```

1. Recheck free space and the bounded case path. Confirm `restored` is absent and no link/junction occupies that name. Create a new empty `restored` folder; copy the verified `backup/dataset` into it, preserving `restored/dataset/` as the comparison root. Do not restore over source, backup, an existing directory or system files. Cancel prompts for merging or overwriting. No deletion, crash simulation, repair or synchronization.
2. Verify expected directories and exact regular-file set with no extras. Use the baseline relative names, not absolute personal paths. Compute each restored file's logical size and SHA-256, compare independently with protected baseline, and reconcile file count and aggregate byte length. Verify all included actual paths for reduced route, not a cherry-picked subset. A case collision or unexpected object type fails. Confirm original and backup remain unchanged; if uncertain stop and preserve evidence.
3. Validate selected restored content separately: CSV header and two rows with labels/counts, JSON case/rows/total reconciliation, restricted YAML columns and Boolean, note readability, and selected media readability/properties where supported. Use trusted viewers and no saving. A matching hash does not establish that a file was valid initially; the baseline must have passed the original profile. If a media viewer is unavailable label U with S analysis, not a false decode result. Do not require a parser installation. If metadata preservation is in scope, separately compare required properties using supported tools; this project primarily checks structure and bytes, not every owner, ACL, timestamp, storage allocation or external application dependency.
4. Record the verification in `restore-comparison.tsv` with one row per included path, baseline and observed B/hash, type, decision, tool/time and exceptions. Record directory-set equality, total counts, format checks and protected original/backup rechecks. Preserve failed attempts. Pass only when every required check passes; one mismatch, missing/unexpected path or unreadable required file is failure, not partial recovery. If retrying after diagnosis, use a new empty allowed destination or fresh case with the same safety bounds; never erase evidence or overwrite a failed restore. Full assessment follows the acceptance contract.

| Relative path | Expected B | Actual restored B | Expected SHA-256 | Actual restored SHA-256 | Status (pass/fail/U) | Method/time |
|---|---:|---:|---|---|---|---|
| | | | | | | |

| Aggregate/semantic check | Expected (route-specific) | Observed or U | Decision |
|---|---|---|---|
| Expected and actual directory set | | | |
| Regular-file count and exact path set | | | |
| Logical B total | | | |
| All sizes and SHA-256 values | | | |
| Restored CSV/JSON consistency | | | |
| YAML profile | | | |
| Selected media readability, if supported | | | |
| Source, backup and protected reference unchanged | | | |
| Metadata scope and limitations | | | |

Conclude only what evidence supports: e.g., the declared logical copy and restore matched required structure and bytes in this controlled exercise, with specific semantic checks. Do not claim physical disaster recovery, power-loss persistence, production availability, authenticated origin, all application functionality or full metadata fidelity. Recovery quality also depends on version retention, independent failure domains, dependencies and successful recovery procedures.

## 11. Stage 9 — Reliability architecture and incident diagnosis

Use [lesson 13](../13-buffered-io-os-page-cache-and-flush-fsync-intuition.md), [lesson 14](../14-journaling-atomic-renames-and-crash-recovery-intuition.md) and lesson 15. Draw your own diagrams from memory before checking theory. All interruption exercises are paper-only. No real system crash, power loss, journal manipulation, storage benchmark or low-level sync test is required or allowed.

### 11.1 Architecture deliverables

In `architecture-diagrams.md`, include the following diagrams with labels, assumptions and a short explanation of what each arrow means:

| Diagram | Required content and reasoning |
|---|---|
| Dataset namespace and identity | Directory entries, distinct object identity, hard-link alias, symlink target and separate copy; actual/expected tree distinction. |
| File access | Application object, descriptor/handle, OS-managed open state and file offset, underlying bytes; read/seek/close trace from stage 2. |
| Buffered read/write | User buffer → OS page cache (dirty pages/writeback) → filesystem/block layer → device cache → persistent media; cache hit vs miss; library flush vs file synchronization. |
| Journaling and atomic rename | Change/commit/home write/replay intuition; same-directory temporary-file publication with file sync, appropriate atomic rename and necessary directory sync where supported, errors and failure-model limits. |
| Integrity and recovery | Protected baseline, original, verified backup, independent mutation, restored tree and exact checks. |

Classify visibility (accessible to a subsequent reader), atomicity (indivisible under documented operation scope), consistency (filesystem/application invariants), durability (survives defined failure) and recoverability (can restore required scope and verify). Explain integrity and authenticity separately. In a supported local model, a successful buffered write or library flush does not by itself establish durable media persistence; OS/file sync scope, directory entries, device behavior and failure assumptions matter. Linux same-filesystem rename can atomically replace a destination under supported conditions; cross-filesystem rename may fail, a move utility may copy/delete, old open references can remain, platform-specific behavior differs. Metadata journaling does not ensure every application write or multi-file invariant survives. A consistent filesystem can still contain wrong business data. Never generalize a POSIX-style paper pattern to every platform or storage system.

Trace five interruption points for a previously durable old version: before temporary write; during temp write; after temp file sync before rename; after rename before necessary directory sync; after all required syncs succeed under supported semantics. Record possible visibility and permitted persistence inference. Include failure handling: if any required operation fails, no durability claim. A temporary file may remain or be incomplete; do not delete uncertain data. No executable replacement script, no real power interruption.

### 11.2 Supplied incident P-R (S; not actual learner corruption)

Suppose a hypothetical restored `data/summary.json` reports total 18 and its SHA-256 differs from protected reference; all other files match. Keep the expected P source values fixed. On paper:

1. Identify confirmed facts, separate from hypotheses: what does the reported total imply against CSV counts? What does the digest comparison imply? Does matching total file count permit success?
2. State the overall decision for both semantic and byte-integrity layers. Explain why syntax validity alone is not enough and why a wrong total may fit the same byte count.
3. Compare known source JSON, verified backup JSON, baseline and candidate bytes as a proposed read-only diagnostic procedure. Do not attribute cause to hardware, software, tampering or editor without evidence. Record competing hypotheses and additional safe evidence needed.
4. Propose mitigation: stop, protect original and backup/reference, document discrepancy; after confirming a trustworthy source and safe paths, restore from verified backup to a **new** destination only. Rerun complete tree, counts, lengths, hashes and semantic checks, not only the one failed file. Do not update baseline to conceal mismatch. If trusted backup itself is wrong, hold and seek help rather than repair blindly.

Other supplied paper scenarios: archive listing contains `data/records.csv`, `DATA/RECORDS.CSV`, and `../note`; classify collision and traversal and reject without extraction. Someone says "rename succeeded, so power loss is safe"; explain applicable sync and device assumptions, namespace vs crash durability and backup limitations. A copied file opens but hash differs; record failure of byte equality even if format appears usable. A restored path is unexpected but total count matches; reject structure. For each, give confirmed observation, inference, unknowns, safe action and validation plan.

| Scenario | Supplied/observed facts | Failed layer | Hypothesis/unknown | Safe mitigation | Re-verification |
|---|---|---|---|---|---|
| P-R (S) | | | | | |
| Unsafe archive (S) | | | | | |
| Rename/power claim (S) | | | | | |
| Same-count wrong path (S) | | | | | |

Save the incident analysis and limitations in `incident-and-limitations.md`. Real-world engineering parallels include checkpoint publication, data transfer verification, reliable dataset manifests, deployable artifact validation and recoverable model-serving dependencies. This small case proves only the verified scope, not a production architecture.

## 12. Stage 10 — Publish learner evidence and submit

Keep the actual workspace local and private. A reviewer should reconstruct expected inputs, actual route, commands/actions, result tables, assumptions and limitations without requiring your private path, device identifiers, screenshot of unrelated directories, or access to the whole case. Suggested evidence artifacts below are **learner-created**, not extra files in the curriculum tree. One combined Markdown report is acceptable if all sections are identifiable. Record manifest and hash tables as text, not unverifiable screenshots. Preserve raw observations privately and share only sanitized excerpts if appropriate. Do not package the entire workspace or submit confidential data.

| Evidence artifact (under `evidence/`) | Required content |
|---|---|
| `P-report.md` | Scope, plan, prerequisite status, route, environment/timezone, preflight, tree, method, results, limitations and conclusion. |
| `inventory.tsv` | Exact expected vs actual relative names, kinds, sizes, counts, metadata and format evidence. |
| `baseline.tsv` | Sorted actual-source path/size/SHA-256 records with algorithm and root/provenance documented separately. |
| `backup-comparison.tsv` | Every expected path, source reference vs backup lengths/digests, exact set decision. |
| `restore-comparison.tsv` | Every expected restored path, size/digest decision, aggregate and semantic checks. |
| `mutation-comparison.tsv` | Before/after disposable change, changed digest, unchanged original/backup, evidence class. |
| `format-validation.md` | Encoding, byte/newline ledger, CSV/JSON/YAML syntax/shape/semantic matrix and invalid paper variants. |
| `media-and-capacity.md` | Calculations, assumptions, units, actual/supplied media, compression and transfer estimates. |
| `architecture-diagrams.md` | Labeled namespace/identity, access, cache, journal/rename and recovery diagrams, permission/offset reasoning. |
| `incident-and-limitations.md` | P-R and unsafe archive reasoning, other diagnostic examples, known limits and remediation plans. |
| `self-review.md` | Rubric scores, evidence pointers, prior gates, unresolved items, corrections and independent retest record. |

`baseline-protected.tsv` is the additional protected reference copy described in stage 5. Do not put it within dataset. Monitor the maximum 100 created files and workspace 32 MiB across all artifacts, backup, restore and optional archive. For a full case, four dataset copies (inbox/source/backup/restore) plus one note mutation require 37 regular files before evidence or optional ZIP; plan space for evidence and any optional helper within the remaining budget. No large data creation for capacity calculations.

### 12.1 Submission checkpoint (complete before opening the key)

Write the report in your own words. Include working steps and independent second checks for calculations. Mark every observation's provenance. Preserve initial submission (dated file/section) before consulting the answers. The canonical manifest is deliberately available as a verification reference; the answer key below is for **post-submission** review only, not a source of learner observations. An initial failure is useful evidence; correct it through safe targeted reassessment. If no safe live path exists, report pending and do not assert acceptance.

| Submission check | Evidence pointer | Status |
|---|---|---|
| All ten stages documented; prerequisite gates complete | | |
| Full/declared reduced actual set and exact canonical paper plan | | |
| All required math and architecture work independently attempted | | |
| Protected baseline, verified backup, actual mutation and actual separate restore | | |
| Full required structure/byte/semantic checks pass | | |
| P-R and archive diagnosis, failure assumptions and limits | | |
| Safety, stop/cleanup log and sanitized evidence | | |
| First-attempt record preserved before key | | |

## 13. Project acceptance and mastery decision

Use [project-acceptance-criteria.md](project-acceptance-criteria.md) as the authoritative contract. The following original rubric is included for traceability, not a new or modified scoring system. Score 0 if missing, wrong or unsafe; 1 if partial or requiring help; 2 if independently correct and verifiable. All rows must score 2, all required live checks must pass, and no automatic hold may remain. Platform-specific unavailable fields may use supplied equivalent analysis only where allowed; paper-only baseline/mutation/restore does not earn full core credit. This is an instructional design threshold, not professional certification.

| # | Criterion | Full-credit acceptance evidence |
|---:|---|---|
| 1 | Readiness and safety | Prior gates, selected route, space check, bounded fresh workspace, no overwrite/elevation/unsafe archive/critical data, stop/cleanup log. |
| 2 | Directory and path correctness | Exact nine canonical paths in paper plan, live full or declared reduced subset, tree/counts, correct absolute/relative resolution, case and link caveat, no misplaced evidence. |
| 3 | Metadata and filesystem | Two inspected records or documented unavailable fields with supplied analysis, mount/volume distinction, correct timestamps/IDs/size interpretation, sanitized output. |
| 4 | Links, descriptors and permissions | Correct link identity/lifetime, FD trace and file vs directory permissions, ACL platform qualification, no risky changes. |
| 5 | Encoding and format validity | Byte/newline reasoning, CSV quoting and 2 records total 19, JSON/YAML profile and valid/invalid/semantic distinctions, no active-content execution. |
| 6 | Multimedia and capacity math | Correct raw/encoded assumptions, media properties O or S/U, planning sizes, bitrate, transfer and units; no fabricated measurements. |
| 7 | Compression/archives | Correct ratio/reduction and negative savings awareness, safe allowlist and rejection of dangerous paths; live self-created ZIP if safe, otherwise declared paper route. |
| 8 | Integrity baseline | Complete actual-source path/size/hash manifest, protected reference separate from mutations, canonical match or documented reduced original reference, trust limitation. |
| 9 | Backup and mutation detection | Separate verified backup, controlled copy-only mutation, changed hash detected, original and backup unchanged, RAID/sync/backup distinctions. |
| 10 | Restore and verification | Actual separate new destination; exact regular-file tree/expected directories, sizes and digests all pass; selected semantic checks, metadata/functional limits explicitly documented. |
| 11 | Durability and diagnosis | Accurate buffer/sync/journal/rename diagrams and paper crash assumptions; P-R evidence vs hypothesis; safe mitigation and re-verification plan. |
| 12 | Reproducibility and evidence integrity | Clear inputs, actions, tool/OS versions or U, date, output labels, calculation steps, discrepancies, sanitized artifacts, no claimed unsupported observations; self-review with remediation. |

| Criterion number | Score (0/1/2 or pending) | Evidence pointer | Gap/remediation and independent retest |
|---:|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |
| 11 | | | |
| 12 | | | |
| Total /24 | | | |

Automatic hold: unsafe workspace/ownership violation, changing baseline or backup to conceal mismatch, destructive restore, untrusted extraction, fabricated evidence, or failed actual integrity/restore. Stop, protect original data, document and use the orientation safety escalation. A score of 24/24 cannot override a hold. If a row is partial or wrong, revisit the relevant lesson, practice a new equivalent example, safely generate fresh evidence when needed, then independently reassess. Do not use timing as a substitute for competency. An unresolved missing tool that blocks mandatory live work remains pending. Delivery of the curriculum file itself is not evidence of learner completion.

## 14. Troubleshooting and safe cleanup

| Symptom | Safe investigation | Required response |
|---|---|---|
| Fixture helper unavailable or fails | Check selected private parent, already available interpreter, preflight/stop rules; partial case may exist. | Leave partial case untouched; use declared reduced route in a new safe case or pending. |
| Extra or wrong-case name | Compare exact planned path set and object types. | Stop; preserve evidence. Do not delete unknown entry or silently rename it. |
| File size/encoding differs | Inspect known bytes/read-only editor state; consider LF/CRLF, BOM or Unicode representation. | Full canonical mismatch fails; reduced route must declare actual-original bytes and semantic contract before baseline. |
| Media playback unavailable | Check trusted viewer support and supplied fields. | U for unavailable observations, S/C for paper values; no codec download. |
| Hash tool unavailable/access denied | Check intended known path, ordinary account and approved existing alternatives. | Never elevate or change permission; pending if core live checks impossible. |
| Archive lists unknown type or expansion | Check names/types/limits without extracting. | Reject; use paper alternative; mandatory directory restore still required. |
| Changed note digest did not change | Confirm mutation copy path and actual saved bytes; original remains protected. | No pass until independent actual mismatch; never edit original. |
| Backup/restore mismatch | Compare exact path sets, lengths, digest and semantic checks against protected original; retain copies. | Fail/hold; diagnose, retry only in new empty destination or fresh case, recheck all required scope. |
| Unexpected prompt, low space, concurrent changes | Stop normal operation and reassess preflight. | Do not bypass protections; preserve safe evidence and seek authorized help. |

Keep source, backup, restored and evidence until review is complete; never remove backup before restoration is verified. Close viewers and editor. If desired, after confirming the exact disposable case contains only your synthetic data and evidence is retained safely, use normal GUI cleanup of that one case. No recursive deletion commands. If unsure, leave it. Record cleanup decision and date; no requirement to delete anything. Do not clean up unknown objects. A restored dataset can be retained privately within limits. The next assessment uses a fresh case M, not this P workspace.

---

## Appendix A — Post-submission calculation and reasoning key

**STOP:** consult only after preserving the independent first attempt. These answers are S/C/D, never O. Correct your own reasoning and independently retest weak competencies; do not copy these values into observed columns. The project may use its supplied canonical references before submission. The following mathematical results assume exactly the stated profile; actual editor, tools and platform results may differ.

### A.1 Directory, byte and format reasoning

Canonical P: nine regular files, four immediate dataset child directories, sum `59+48+5+33+9+512+1591+79+1644 = 3980 B`. Evidence remains outside dataset. Starting from `dataset/config`, `../data/records.csv` resolves lexically to `dataset/data/records.csv`, `../media/clip.mp4` to `dataset/media/clip.mp4`, `../../evidence/baseline.tsv` to case-level `evidence/baseline.tsv`. Existence, actual lookup, access and absence of links are separate checks. Example aliases `/course/fs10-P/dataset/data/records.csv` and `C:\course\fs10-P\dataset\data\records.csv` illustrate rooted paths, not actual system observations. A case-sensitive namespace can distinguish names that collide elsewhere; hidden is not security. `mtime` is content modification in Unix-like model, `ctime` status change, birth time separate where supported. A mount attaches filesystem namespace, not necessarily a physical disk. Equal bytes do not establish same underlying object.

```text
hard-link names a,b ────────> object X ──> bytes
symlink s ──stores path a──> name a lookup ──> object X (if resolvable)
independent copy c ─────────> object Y ──> separate logical content
```

An unlink may remove a name while an open reference keeps the underlying object alive under POSIX-style semantics. Link behavior varies by platform; none of these aliases is a separate backup. `0754`: owner rwx (4+2+1), group r-x (4+1), others r-- (4). `0710` directory: owner rwx, group --x (search), others ---; group search alone is not list or create permission. Actual access additionally depends on ancestors, ACLs, policy, privilege and mount configuration. Never apply modes for this assessment.

| Operation | Returned bytes/count | Offset after |
|---|---|---:|
| Open | No bytes; new read state | 0 |
| Read 3 | `DAT` (3 B) | 3 |
| Seek to 4 | No bytes; position changed | 4 |
| Read 4 | `42` (2 B; EOF boundary) | 6 |
| Close | Release open reference; no further offset | — |

P note bytes: `50 3A 20 63 61 66 C3 A9 0A` = 9 B (8 code points including LF). CRLF variant 10 B; UTF-8 BOM adds 3 B, so LF+BOM 12 B; intended append before LF 10 B. CSV uses quoted `"train,set"` as one field; two data rows, total `8+11=19`. JSON case P, integer rows 2 and total 19; YAML case string P, three ordered columns and Boolean true. Signature `00 FF 10 80 50`; repetitive file 512 B. CSV unclosed quote and JSON trailing comma violate syntax in the declared profile. JSON total 18 may be syntactically valid and shape-correct but fails semantic agreement. YAML quoted `"true"` is a string, not the required Boolean; syntax may pass but type/profile fails. Whitespace or newline edits may preserve parsed values and change raw digests. A parser's permissiveness is not proof of strict profile compliance.

### A.2 Multimedia, capacity and compression calculations

| Required calculation | Step-by-step result (C) |
|---|---|
| PNG | `2×2×3×8/8 = 12 B`; encoded S 79 B, difference 67 B includes representation/format overhead and compressed payload effect. |
| WAVE | `8000×0.1=800` frames; `800×1×16/8=1600 B`; encoded S 1644 B, header/overhead 44 B for this fixture only. |
| MP4 | `16×16=256` Y samples, `64+64` chroma samples, 384 B/frame; `384×2=768 B`; encoded S 1591 B. |
| Future image payload | `256×256×3 = 196608 B/tile`; `×1000 = 196608000 B`. |
| Future audio payload | `16000×5=80000` frames/clip; `×16/8=160000 B/clip`; `×200=32000000 B`. |
| Combined logical bytes | `196608000+32000000=228608000 B = 228.608 MB ≈218.0176 MiB`. |
| Ideal serial transfer | `228608000×8/20000000 = 91.4432 s`; ignores overhead/contention. |
| Encoded video | `(2500000+96000)×40/8 =12980000 B =12.98 MB`; no additional overhead. |
| Hypothetical compression | `120−48=72 MiB` saved; `120/48=2.5:1`; `72/120×100=60%` reduction; compressed fraction 40%. |
| Paper archive alternative | `10000−7500=2500 B`; `10000/7500=4/3:1≈1.3333:1`; `2500/10000×100=25%`. |
| Expansion example | 100 B original, 140 B package: savings −40 B, ratio ≈0.7143:1, reduction −40% (40% expansion). |

For any actual ZIP use your own measured package length and actual included logical input sum, not another case's result. Header/codec/container metadata and small inputs can increase length relative to raw payload. Runtime arrays may have larger element types, intermediate copies and batch dimensions; disk compressed size is not a memory allocation bound. No real 228.608 MB allocation or network transfer was required.

### A.3 Integrity and recovery reasoning

The canonical P manifest in section 4 is the protected reference. Correct baseline, backup and restored checks require actual observations; no answer key can provide those. The intended mutation `P: café!` plus LF has ten bytes, with the added `21` before `0A`. Compute the actual changed hash rather than copying a predicted one. A mismatch in this independent mutation is expected; unchanged source and backup are required. A digest mismatch on an expected restored path is failure. Matching SHA-256 to a trusted reference strongly supports byte equality, but finite digest space implies possible collisions and an unkeyed hash does not authenticate origin. Compare names, kinds, directories and semantic profile separately. A same-device logical copy is not full disaster recovery. Availability concerns access; integrity concerns content relative to expectation; authenticity concerns origin; durability concerns survival of the defined failure; recoverability concerns restoring and verifying required scope.

P-R: wrong total 18 instead of 19 is a semantic discrepancy, and differing SHA-256 is a byte-integrity discrepancy. Both fail even if JSON syntax, file count and file length appear valid. Root cause is not established. Preserve originals/reference, compare known source and verified backup, identify evidence gaps, stop, restore to a fresh destination only from verified backup after confirming safety, then recheck every expected path, length, digest and semantic condition. Archive duplicate/case collision and traversal violate the allowlist; reject before writing. Links and encrypted/nested or excessive entries are likewise rejected. No actual hostile input or destructive recovery was needed.

### A.4 Reliability reasoning

A user buffer flush may move data to OS cache. Kernel write success may imply visibility under a stated local coherent model while dirty bytes remain volatile. `fsync` requests file-scope persistence under applicable guarantees; creation/replacement may also require containing-directory sync where supported. Windows `FlushFileBuffers` has platform-specific semantics. Device/controller caches and device compliance matter. Filesystem journal replay addresses committed filesystem transactions within implementation scope, not every application invariant. Same-filesystem rename can make destination-name replacement atomic under documented conditions, not necessarily durable or globally atomic across multiple files, not all old open readers switch, and a cross-filesystem move may copy/delete. Atomic namespace publication and durable persistence are separate claims.

| Paper interruption point | Permitted inference under stated supported local model |
|---|---|
| Before temporary write | Previously durable old file expected intact under failure model. |
| During temporary write before rename | Old name expected intact; temporary file may be absent/incomplete. |
| After temp sync before rename | Old name unchanged; temp namespace may not be durable. |
| After rename before required directory sync | Live namespace may show new; no universal post-crash guarantee. |
| After all necessary file/directory syncs succeed and device honors guarantees | New expected durable under declared failure model; still verify recovery and backup. |

An error in write, close, sync or rename prevents a blanket success claim. Do not induce a crash to test this. Application multi-file consistency and external backup dependencies require additional mechanisms deferred beyond this module.

## 15. Exit and module handoff

Independent review must confirm all 12 rows at 2/2, mandatory live verification, and no unresolved hold. Preserve corrections and retest evidence. Revisit weak lessons after one day and one week. The final formative practice bank and module review remain separate gates: [practice questions](../practice-questions.md) and [module review and mastery check](../module-review-and-mastery-check.md). Use fresh Case M for final mastery; do not reuse P evidence as M observations. Do not advance to Module 11 with unresolved core practical or safety gaps. The project is a foundation for future reliable data engineering, AI artifact management and systems reasoning, not a claim of production readiness.
