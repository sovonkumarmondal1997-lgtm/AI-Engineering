# Module 10 — Independent laboratory: practice and evidence

**Curriculum location:** `10-Filesystems-Files-and-Data-Formats/Labs/02-independent-practice-and-evidence.md`  
**Case:** I — independent practice; fresh synthetic input, not a continuation of G.  
**Prerequisites:** all fifteen theoretical lessons, the laboratory orientation, and a passed guided G gate.  
**Estimated study time:** 2–3 focused hours (an estimate, not a deadline).  
**Depth:** independent mastery of the foundational tasks; awareness of platform-specific and production mechanisms; defer implementation of storage engines, parsers and security administration.  
**Related files:** [Laboratory orientation](README.md) · [Guided laboratory](01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) · [Module overview](../README.md) · [Learning notes](../learning-notes.md).

## 1. Purpose and independent learning contract

In the guided lab you followed a demonstrated sequence. Here you must decide how to apply the same filesystem and data-handling mechanisms to a different dataset, make predictions before inspecting it, detect incorrect evidence, and prove that a separate backup can actually be restored. These are foundational engineering skills for reproducible ML datasets, model artifacts, configuration files and service recovery.

A result is not independent just because you repeated a familiar sequence. Case I uses different file bytes, labels, record identifiers, counts and digests. You must derive your own calculations and record your own local observations. Do not copy G's report, manifest, screenshots or numerical results. The canonical I reference is supplied for comparison; it is not an observation and is not a substitute for computing the hashes of your own files.

By the end you must independently:

- construct a correct directory tree, resolve relative paths and distinguish a calculated path from an existing accessible object;
- inspect filesystem properties safely, explain identity scope, links, permissions, open-file position and the limitations of metadata;
- validate encoding, record fields, types, cross-file totals and the difference between syntax, structure, semantics and byte identity;
- calculate raw media payloads, encoded size estimates and compression savings from stated assumptions;
- reject unsafe archive entries without constructing them;
- establish a protected baseline, verify an independent logical backup, detect a controlled mutation and perform a separate-destination restore;
- distinguish visibility, atomicity, consistency and durability and report a mismatched restored digest even when other checks agree;
- provide a reproducible evidence package with a clear pass, fail or pending decision.

### 1.1 Entry diagnostic

Before opening the case, explain the following without consulting G's key: 1 KiB in bytes; root versus current working directory; filename versus underlying object; file size versus allocated size; directory search permission; UTF-8 code points versus bytes; file format versus extension; a SHA-256 digest versus a trusted reference; a backup versus a restore test. If you cannot explain a core item, revisit the associated lesson and reassess. Do not advance merely because the theoretical files are available. Your actual guided G evidence and readiness decision must already be recorded.

| Entry condition | Learner evidence ID / decision |
|---|---|
| 15 theory gates completed | ___ |
| Guided G gate passed, including live hash/mutation/restore | ___ |
| Independent reasoning diagnostic complete | ___ |
| Fresh I case, suitable local environment and available SHA-256 utility | ___ |
| Entry decision | ___ |

## 2. Safety, environment and evidence rules

Read the [laboratory orientation](README.md) §§4–7 before starting. Use an ordinary account in a private, locally writable, non-synced folder on stable storage. Select it visually, verify its actual path and available capacity, and avoid system directories, shared or production storage, existing project roots, network mounts, personal datasets and symlink/reparse-point destinations. No installation, administrative access, permission changes, ownership changes, mounting, formatting, disk repair, raw devices, cache manipulation, actual crashes, deliberate power interruptions or destructive experiments. No recursive deletion, untrusted executables, macros or archives. Stop on ambiguity, unexpected entries, access errors, existing destination, a security prompt, unexpected process, insufficient reserve or a timed-out operation. Do not force access or repair a real filesystem.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

Use one ordinary desktop/laptop, a trusted local file manager and plain-text viewer, a calculator, and an available local SHA-256 utility. Optional: already-installed Python 3.10+ for the original fixture generator, trusted media viewers, and approved archive tooling. Do not download tools or codecs as a prerequisite. GUI-first; read-only commands are optional. The guided file is a reference for safe operations, not for I answers. Record the actual tool, version if accessible, OS, selected route and time/timezone. Use aliases instead of personal paths, account names, volume/device identifiers or confidential access-control details.

| Route | Allowed scope | Required live evidence |
|---|---|---|
| Full canonical | All nine regular files with exact supplied bytes | Every path, size and digest verified; mutation and separate restore |
| Reduced | At least CSV, JSON, YAML and notes; declare exact actual subset and noncanonical differences before backup | Actual independent baseline for approved subset, at least two actual content types, actual mismatch and exact separate restore |
| Paper / blocked | Supplied cases and calculations only | Live hash, controlled mutation and restore remain pending; no lab pass |

For reduced route, use the original orientation's fixture reconstruction rules, record actual path/length/digest for each selected file, and explicitly explain differences such as editor-generated line endings. Do not silently substitute a reduced baseline for the canonical nine-file reference. The full canonical inventory and all paper calculations remain required. An unavailable media/metadata field may be marked U and replaced by its designated supplied exercise. Missing core live verification cannot be replaced by a theoretical calculation. Do not include links, hidden files, evidence reports, backup or restored copies inside `dataset/`.

### 2.1 Evidence notation and preflight

| Label | Meaning | Example of correct use |
|---|---|---|
| S | Supplied synthetic input | A provided path tree or hypothetical interruption point. |
| C | Calculated expectation | 256-bit SHA-256 digest has 32 bytes. |
| D | Documented technical fact | File manager reports a documented property label; note the platform and scope. |
| O | Actual learner observation | Your local utility actually printed a digest for the confirmed file; record method and result. |
| I | Inference | A newline difference may explain a length mismatch; investigate before attributing cause. |
| U | Unknown/unavailable | Access time not exposed or hash not yet computed. |
| V | Roadmap-author verification | Supplied canonical length/digest independently checked by author; never your observed value. |

The letter I denotes inference in the evidence legend and the independent case in the case identifier. The label C denotes calculation, or compressed bytes in a declared compression equation. V denotes author verification; it is not learner observation. An observed SHA-256 value must come from an actual local hash operation on the correct file. A copied digest or a screenshot of an answer key is not O. Preserve failed attempts; record remediation and retest separately. Do not publish actual private paths or ownership records. Screenshots are optional and must be sanitized.

| Preflight field | Actual entry / U |
|---|---|
| Case I, attempt ID, date/time and timezone | ___ |
| G report and gate reference | ___ |
| OS, filesystem and tool versions (if available) | ___ |
| Parent/case aliases and local authorization | ___ |
| Private nonsynced workspace, no uncertain links/reparse points | ___ |
| Actual free space and measurement method (at least 128 MiB) | ___ |
| Planned files and bytes within ceilings | ___ |
| Route and exact intended actual subset | ___ |
| SHA-256 tool and approved viewer available | ___ |
| Archive route (optional) | ___ |
| Safety decision: proceed / hold | ___ |

## 3. Task 1 — plan, prepare and resolve the namespace

**Purpose:** demonstrate that you can reconstruct an intended file layout without inheriting G's working directory or evidence.

1. Write your planned tree by hand before generating any files. The nine dataset-relative names are listed below, but you must construct the expanded tree yourself. Mark what is a directory, regular file, evidence file and separate copy. Predict the number of immediate child directories and regular files and calculate the canonical total from the I manifest after your initial inventory. Keep the manifest available as a reference for actual comparison; do not consult the answer interpretations before your submission.
2. Use the approved original fixture maker in the [laboratory orientation](README.md) §6.2, change only `CASE = 'G'` to `CASE = 'I'`, and run it once from your verified private learning parent with the existing interpreter. Alternatively use the approved reduced route. Verify the unique printed case folder privately. Do not reuse G, P, M or an old I workspace. Do not enter an illustrative absolute path into a real command.
3. Confirm the inbox has the expected known fixtures. Create new `dataset/` and its intended children through the file manager and copy the approved files from inbox, one destination at a time. No overwrite. Create separate `evidence/`. Leave `backup/`, `mutation/`, `restored/` and any archive destination absent until needed. If an unexpected object appears, stop and record it; do not remove it. Keep inbox and dataset content unmodified.
4. Record a sanitized absolute alias and working-folder alias, not your actual home path. If you use a terminal, verify current directory using `pwd` or `Get-Location`; a GUI folder and terminal cwd can differ. Inspect file extensions and expected hidden entries for known files. Do not create case-collision or reserved-name examples on disk. State how case behavior depends on filesystem/configuration and why a hidden file is not permission-protected. If you cannot observe a property, record U.
5. Inventory the exact path and directory sets, object types and logical byte sizes. Compare actual and expected, not rounded UI units. A path printed in the reference does not prove that the object exists. For reduced scope, state which paths are paper-only and why.

| Approved dataset-relative path | Predicted size/reference | Observed bytes/type | Match or U |
|---|---|---|---|
| `config/config.yaml` | ___ | ___ | ___ |
| `data/records.csv` | ___ | ___ | ___ |
| `data/signature.bin` | ___ | ___ | ___ |
| `data/summary.json` | ___ | ___ | ___ |
| `docs/notes.txt` | ___ | ___ | ___ |
| `docs/repeat.txt` | ___ | ___ | ___ |
| `media/clip.mp4` | ___ | ___ | ___ |
| `media/tile.png` | ___ | ___ | ___ |
| `media/tone.wav` | ___ | ___ | ___ |

Actual file count: ___; immediate directory count: ___; total logical bytes: ___; missing paths: ___; unexpected paths: ___; decision and evidence ID: ___.

### 3.1 Independent path worksheet (paper first)

Assume current directory is `dataset/docs` relative to case root, all named parents in the expected tree are ordinary directories, and no links or mount changes occur. Resolve each path component by component. Identify which destination may not exist at this point; if performing actual inspection, record existence separately. The leading `..` steps are not an instruction to traverse arbitrary real paths. Use conceptual aliases only.

| Input path | Starting alias | Case-root-relative target | Exists now? (O/U) | Reason |
|---|---|---|---|---|
| `../data/summary.json` | `dataset/docs` | ___ | ___ | ___ |
| `../media/clip.mp4` | `dataset/docs` | ___ | ___ | ___ |
| `../../backup/dataset/config/config.yaml` | `dataset/docs` | ___ | ___ | ___ |

On paper, give a fully qualified Unix-like path and Windows drive-qualified path for the same logical target. Explain why Windows `C:summary.json` is not `C:\summary.json`, why a lexical normalization cannot prove containment in the presence of links, and why a case-insensitive collision is possible. Review [Lesson 02](../02-absolute-relative-paths-and-working-directory.md) and [Lesson 03](../03-file-names-extensions-hidden-files-and-case-sensitivity.md) only for concepts if needed; record any assistance.

## 4. Task 2 — metadata, filesystem identity and access control

**Purpose:** separate the observed name and bytes from file identity, physical allocation and access policy. Use only the approved local sample objects, e.g. `dataset/data/records.csv` and `dataset/docs/notes.txt`. Do not open unrelated files or follow unknown links.

Select the appropriate read-only route from the orientation. A GUI properties pane is sufficient for fields it exposes. If a terminal is already available and comfortable to use, confirm case root first. Use the following original approved inspection table; only run the known path entries needed for the declared subset. Commands with `dataset` assume case root. No elevation, permissions or mount changes.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

The macOS `df -P` example maps storage but need not expose filesystem type. Windows `Get-Volume` may enumerate other volumes; record only the relevant sanitized facts, stop on access error. The commands in the table are a selection reference: hash operations belong to Task 7, and optional media inspection can wait until Task 4. Do not infer type from the extension alone, mount or volume count from physical disks, or effective permissions from incomplete fields. Use lesson 05's paper mount example if actual type is U. Never test access by changing privileges or deleting files.

| Metadata / scope | Record CSV | Notes / selected sample | Definition / limitation / evidence |
|---|---|---|---|
| Logical size in exact bytes | ___ | ___ | ___ |
| Allocated size, if exposed | ___ | ___ | ___ |
| Type hint and full filename | ___ | ___ | ___ |
| Modification time, label and timezone | ___ | ___ | ___ |
| Birth/creation time if exposed | ___ | ___ | ___ |
| Access/status-change time if applicable | ___ | ___ | ___ |
| File ID/device scope and link count if exposed | ___ | ___ | ___ |
| Owner/group/ACL/mode (sanitized only) | ___ | ___ | ___ |
| Tool and evidence ID | ___ | ___ | ___ |

Filesystem type / scope: ___; mount or drive alias: ___; free space: ___; observation or supplied alternative: ___; limitation: ___. Explain why ctime on Unix is not necessarily creation time, why metadata can change without content change, and why two equal sizes/timestamps cannot establish equality. Reading can itself affect access-time metadata depending on policy.

### 4.1 Required supplied identity problem (S, paper only)

Assume a stable snapshot of ordinary local filesystem objects and no intervening changes. These are synthetic facts, not the file IDs of your machine.

| Name | Device | Object ID | Logical size | Link count |
|---|---|---:|---:|---|
| `x` | D1 | 17 | 20 B | 2 |
| `y` | D1 | 17 | 20 B | 2 |
| `z` | D2 | 17 | 20 B | U (not supplied) |

Draw the name-to-object arrows. Decide which names refer to the same object, how many distinct objects there are, the name-based logical-byte sum and unique-object logical-byte sum. Is physical allocation determined? What happens to the object if one alias is removed in the simplified Unix model? Explain why a hard link is not a backup and contrast a symlink and independent copy. State why a reused numeric ID alone is insufficient and why link count is not the count of open readers. Do not create or remove links to prove the model.

### 4.2 Required permission problem (S, paper only)

Under the simplified Unix discretionary model, no ACL, privileged override, sticky bits or other restrictions; ancestor directories searchable. Interpret ordinary file `0644` and directory `0710`. Show each octal digit as the sum of r=4, w=2 and x=1, produce symbolic mode, then complete the table. Do not add permissions across owner/group/other classes; select the relevant class. These are not settings to apply.

| Object / class | Read or list names? | Write or create entry? | Execute or search? | Explanation |
|---|---|---|---|---|
| File `0644` owner | ___ | ___ | ___ | ___ |
| File `0644` group, non-owner | ___ | ___ | ___ | ___ |
| File `0644` other | ___ | ___ | ___ | ___ |
| Directory `0710` owner | ___ | ___ | ___ | ___ |
| Directory `0710` group, non-owner | ___ | ___ | ___ | ___ |
| Directory `0710` other | ___ | ___ | ___ | ___ |

Explain why group search is not list permission, what additional directory rights and conditions govern removing a name, and why the Windows security descriptor/ACL model is not a direct translation of these bits. No chmod, ACL editing or permission testing is required. See [Lesson 04](../04-filesystem-metadata-timestamps-and-file-identifiers.md), [Lesson 05](../05-mount-points-drive-letters-and-filesystem-types.md), [Lesson 06](../06-inodes-hard-links-and-symbolic-links-intuition.md) and [Lesson 08](../08-file-permissions-ownership-and-access-control.md).

## 5. Task 3 — independently validate data formats and bytes

**Purpose:** determine whether the observed file is structurally and semantically usable, and whether the exact byte representation meets the selected case contract. Read trusted text samples with a plain-text viewer; do not save originals, open unknown CSV in a spreadsheet, execute data, upload files to online validators or load unknown YAML. Do not treat a binary file as editable text. Use a reviewed, already-available local parser only for the tiny trusted samples if comfortable; manual checks are sufficient for the restricted profile, not for arbitrary CSV/JSON/YAML syntax.

The declared profile is UTF-8 without BOM. CSV has header `id,label,count`, two data records with three fields per record, unique nonempty IDs, nonempty labels, canonical nonnegative integer tokens (ASCII digits, no leading zeros except zero itself); CRLF including the last record. JSON is a single object with exactly unique keys `case`, `rows`, `total` (case string I, integers for row count and sum, not Booleans); canonical compact representation with final LF. YAML has string case I, columns sequence `id,label,count`, strict Boolean `true`, spaces for indentation, no tags/aliases, canonical LF after each line. Notes are UTF-8 case text with final LF; repeat text is one case letter plus LF repeated 256 times. The custom five-byte binary starts `00 FF 10 80`; last byte is the ASCII case letter. Media types and sizes have their own supplied contract. The display of a code block does not establish actual bytes or newline convention.

1. Inspect known filenames and expected type hints; state why an extension cannot guarantee format. Record observed encoding/newline fields if exposed and mark U if unavailable. Do not normalize baseline bytes.
2. Read the two CSV data records. In a worksheet, separate each field and note where quoting matters. Count records (exclude header), validate IDs, labels and count tokens, calculate sum. Compare with actual JSON case/rows/total and actual YAML mapping, sequence order and Boolean type. Document each decision independently. For missing media on the reduced route use supplied properties, not made-up observations.
3. Predict the byte length of `I: café` followed by LF; show UTF-8 hex including the final newline, compare with observed exact size. Predict the effect of CRLF, a UTF-8 BOM and the intended single-character mutation separately. Explain why the custom binary cannot be decoded as valid UTF-8. Distinguish encoding from semantic format.
4. Classify the paper-only fault cases below. Do not edit or create bad input files; do not run spreadsheet formulas, unsafe deserializers or foreign content. Explain what additional stage catches a syntax-valid but unsuitable input.

| Record | ID | Label (one field) | Count token | Parsed integer / valid? |
|---|---|---|---|---|
| First | ___ | ___ | ___ | ___ |
| Second | ___ | ___ | ___ | ___ |

| Check | Expected from independent reasoning | Observed O / U | Result and evidence ID |
|---|---|---|---|
| CSV header and three fields per row | ___ | ___ | ___ |
| Data row count and unique IDs | ___ | ___ | ___ |
| Count sum | ___ | ___ | ___ |
| Quoted label | ___ | ___ | ___ |
| JSON keys, types, row count and sum | ___ | ___ | ___ |
| YAML case, column order and strict type | ___ | ___ | ___ |
| Notes code points and byte count | ___ | ___ | ___ |
| CSV CRLF; JSON/YAML/notes LF | ___ | ___ | ___ |
| Repeat line count / bytes | ___ | ___ | ___ |
| Binary signature and last byte | ___ | ___ | ___ |

| Supplied diagnostic input | Syntax / structure / semantic / byte classification | Reason and safe decision |
|---|---|---|
| JSON `{"case":"I","rows":2,"total":10}` | ___ | ___ |
| YAML `strict: "true"` (other fields unchanged) | ___ | ___ |
| JSON trailing comma after last member | ___ | ___ |
| CSV label `south,west` without quotes in a three-field row | ___ | ___ |
| Correct text with different line endings or a BOM | ___ | ___ |

Read [Lesson 09](../09-text-versus-binary-files-and-line-endings.md) and [Lesson 10](../10-csv-json-yaml-and-plain-text-format-awareness.md) if remediation is needed. A syntactically valid JSON result is not necessarily correct in the application contract. A format can be semantically equivalent but have different exact bytes. Keep raw byte, schema and semantic results as separate checks.

## 6. Task 4 — multimedia properties and independent calculations

**Purpose:** interpret the small trusted shared media files and estimate data volume without confusing decoded raw payload and encoded file bytes. With built-in properties or trusted installed viewers, inspect known `media/tile.png`, `media/tone.wav` and `media/clip.mp4` when present. Never install codecs, force playback or assume a thumbnail proves all frames decode. Record tool, actual encoded bytes, exposed dimensions/channels/rate/duration/codec and U for unavailable properties. Silence in the supplied PCM sample is intentional. The supplied common properties are available in the orientation and [Lesson 11](../11-images-audio-and-video-as-digital-data.md). Treat them as S/V rather than O unless your inspection establishes them.

| Common media | Encoded size O/U | Dimensions or sampling parameters O/U | Codec/container or type hint | Calculated raw payload and evidence |
|---|---|---|---|---|
| `tile.png` | ___ | ___ | ___ | ___ |
| `tone.wav` | ___ | ___ | ___ | ___ |
| `clip.mp4` | ___ | ___ | ___ | ___ |

For your independent calculation worksheet, define units explicitly. Use decimal 1 Mb/s = 1,000,000 bit/s, 1 MB = 1,000,000 B, 1 MiB = 1,048,576 B. A byte is 8 bits. Derive the following from the declared assumptions, not from a player's displayed size:

| Problem | Input and assumptions | Working and final answer |
|---|---|---|
| I-M1 | 320×240 RGB8 raster, 3 channels, 8 bits per channel, tightly packed; no headers, padding or compression | ___ |
| I-M2 | 16 kHz, mono, 16-bit packed PCM, 3 s, no headers | ___ |
| I-M3 | Average encoded video-only bitrate 3 Mb/s, 20 s, no audio or container overhead | ___ |
| I-M4 | Common fixture PNG, 2×2 RGB8 | ___ |
| I-M5 | Common fixture WAVE, 8 kHz mono PCM16, 0.1 s | ___ |
| I-M6 | Common fixture clip, 16×16, 8-bit planar YUV 4:2:0, 2 frames; no padding | ___ |

Write the number of pixels, sample frames, total samples, frame bytes or total encoded bits as applicable before dividing by 8 or converting units. A sample frame contains one sample per audio channel; do not multiply by the number of channels twice. For even 4:2:0 dimensions, the two chroma planes each have one quarter as many samples as the luma plane. Explain why raw RGB size is not the encoded PNG size, why WAV is a container and PCM an encoding, and why MP4 and H.264 are not interchangeable. Explain how file-size estimates relate to training-data storage and decoded tensor memory without equating the two.

## 7. Task 5 — compression and safe archive analysis

**Purpose:** compare actual or supplied package size with original logical payload, then demonstrate safety reasoning independent of archive creation. Define O as original positive logical bytes, C as compressed/package positive bytes, S as saved bytes. Compute `S = O - C`, `ratio = O/C : 1`, `reduction = (O-C)/O × 100%` and compressed percentage `C/O × 100%`. If an input length is zero, do not divide by it. Negative savings describe expansion. Do not mistake allocated storage or sum of compressed ZIP entries for the package length.

Paper input: O=5000 B and C=2500 B. Show all four calculations and explain why this number does not predict the compression achieved on Case I. Distinguish ZIP, TAR, GZIP, TAR.GZ, lossless and lossy encoding; explain why copying a compressed image does not introduce generation loss and why an archive may expand. See [Lesson 12](../12-lossless-lossy-compression-and-archives.md).

### 7.1 Safety exercise (paper only)

Suppose an archive listing includes the otherwise expected entries but also a second entry with the same `data/records.csv` name and an entry `../escape`. Decide whether to reject before any extraction. Explain why duplicate names and traversal are unsafe, why compressed size alone is insufficient, and why lexical normalization cannot establish containment through actual symlinks. Also state decisions for a drive-qualified or absolute path, case collision, symlink/special entry, encrypted entry or nested archive. Do not build malicious archives to test rejection.

| Inspection question | Evidence or decision |
|---|---|
| Exact allowed relative paths and entry counts? | ___ |
| Duplicate name present? | ___ |
| Traversal present? | ___ |
| Type, case, absolute path and resource-limit checks? | ___ |
| Destination new and empty? | ___ |
| Overall safe decision and reason? | ___ |

### 7.2 Optional live archive (after protected baseline in Task 7A)

Use only a self-created ZIP of verified Case I files and the original approved helper or trusted GUI route from the orientation/lesson 12. The supplied helper is designed only for the full canonical case and trusted quiescent workspace. Do not run it on a foreign archive or modify it to extract arbitrary entries. Recheck free space and cumulative limits; the archive and extracted copy add to the workspace. Confirm `practice.zip` and `zip-restored/` do not exist. Inspect exact expected names, types and declared sizes before any extracted files are written. Reject extra paths, duplicates, links, traversal, case collisions, encryption or nested archives; abort on incomplete information. Allow at most 9 expected regular files and 10 explicitly expected directory entries, no other types, 4 MiB archive and 4 MiB declared expanded payload, and retain all workspace limits. If a GUI does not show enough information, use the approved helper if already supported, otherwise take the paper route. Only write to a new destination, never over source or backup. Verify exact set, per-file logical size, SHA-256 and selected readable structure against the protected reference. No foreign archive, no benchmark. Required directory restore in Task 7 cannot be replaced by ZIP restore.

Actual archive route: ___; O bytes: ___; C bytes: ___; S bytes: ___; ratio: ___; percentage reduction: ___; exact extracted set and SHA-256 comparison reference: ___; limitations: ___. If optional ZIP omitted, label calculated paper values C/S, not observed O.

## 8. Task 6 — file descriptor, offset and close reasoning

**Purpose:** independently trace open-file state before explaining why close does not imply durability. On paper only, assume a binary regular file with exact six ASCII bytes `xyz123`, no concurrent writes, starting offset 0, and successful operations except where EOF is expected. Read two bytes, seek to absolute byte offset 5, read five bytes, then read one more. Draw byte positions (zero-based), show requested and returned bytes and calculate new offsets. Do not run raw file-descriptor APIs or inspect unrelated process descriptors.

| Action | Starting offset | Requested bytes / seek | Returned bytes or position | Ending offset |
|---|---|---|---|---|
| Open for read | — | — | ___ | ___ |
| Read 2 | ___ | 2 | ___ | ___ |
| Seek absolute 5 | ___ | 5 | ___ | ___ |
| Read 5 | ___ | 5 | ___ | ___ |
| Read 1 | ___ | 1 | ___ | ___ |
| Close | ___ | — | ___ | — |

Explain the distinction between descriptor number, open file description, filesystem ID and library object. Contrast independent opens and duplicated descriptors. Identify EOF versus error or short transfer; explain why closing releases resources but cannot alone guarantee persistence. Windows HANDLE and access/share rules are analogous in purpose, not the identical API. See [Lesson 07](../07-file-descriptors-handles-and-open-read-write-close.md).

## 9. Task 7 — mandatory live integrity, backup, mutation and recovery

This is the essential practical gate. Follow the safety constraints in §2 and independently plan the actions below before executing them. No task may overwrite, merge, remove or change the original dataset or backup. If a required utility is unavailable, the gate is pending; paper results alone cannot complete it. The aim is a logical content restore from a separate copy, not protection from loss of the physical device.

### 9.1 Task 7A — establish protected baseline

1. Confirm the source tree and declared route using Task 1. Compare canonical path and size set; for reduced route document actual declared subset, deviations, provenance and expected semantic content. Any unexpected path, link or access error stops the run. Only regular approved objects. Keep the inbox and original unchanged.
2. From the verified case root, use an existing SHA-256 utility one confirmed path at a time (see orientation §5.2). Example: Linux `sha256sum dataset/data/records.csv`; macOS `shasum -a 256 dataset/data/records.csv`; Windows PowerShell `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256`. For each actual file record the exact path, byte length and observed complete 64-hex-digit digest, method and comparison with the protected reference. Hex letter case may vary; filename spelling must match. Do not hash arbitrary paths or infer digest from size/time. Use the canonical I manifest in Appendix A as the supplied reference. If using reduced scope, capture and protect a separately identified baseline of the actual approved bytes and document why not canonical. Do not recapture after alteration to make a mismatch pass.
3. Write `evidence/baseline.tsv` outside dataset as three tab-separated fields per file: dataset-relative path, exact bytes, SHA-256 (one row per regular file, consistent sorted paths, no header unless explicitly recorded). Record algorithm, case/root alias, scope, provenance and capture tool/time separately. Cross-check each row with actual output. Retain original and baseline unmodified; do not place a self-referential manifest in the tree. A manifest stored in this workspace is logically protected by the workflow, not immune to privileged changes or an attacker. An unkeyed hash does not establish origin.
4. If canonical digest differs, do not call the canonical run passed. Inspect confirmed known bytes or investigate the declared reduced scope separately; preserve evidence. Compare actual path set, exact logical sizes, SHA-256 and required format/semantic checks before marking baseline pass. Optional ZIP only after baseline passes; its evidence is separate.

### 9.2 Task 7B — create and verify separate backup

Confirm `backup/` absent. Create it, copy the whole approved `dataset/` directory into it, producing `backup/dataset/...`. This is a separate logical copy, not a shortcut, symlink or hard link. Do not replace existing destinations. Independently enumerate exact backup paths, directories, types, sizes and hash every approved actual file against baseline; never assume copy dialog success proves content. If count/size/digest differs or a file is inaccessible, stop and preserve evidence. Confirm backup and original still agree before mutation. A copy sharing one physical device is not an independent failure-domain disaster backup.

### 9.3 Task 7C — detect one controlled change

Confirm `mutation/` absent, then create it. Copy only `dataset/docs/notes.txt` to `mutation/notes.txt`. Verify the mutation copy's initial digest equals baseline. Predict the change and write it down before editing. In a trusted text editor open only this disposable copy, insert ASCII `!` before the last LF (or document actual editor behavior if it changes line ending), and save only that copy. Never modify source or backup. Do not intentionally corrupt any file or use binary editing. Compute actual hash and size after change. The expected canonical length increases from 9 to 10 B; if editor rewrites other bytes, record the real size and reason only if established. A different actual digest must be detected. Compare and rehash source and backup, including all actual protected files, confirming their exact path sets and unchanged digests. Stop if any protected byte changed.

| Version | Expected relation | Observed exact bytes / length | Actual SHA-256 | Decision |
|---|---|---|---|---|
| Original baseline note | reference | ___ | ___ | ___ |
| Backup note before mutation | equal | ___ | ___ | ___ |
| Mutation copy before edit | equal | ___ | ___ | ___ |
| Mutation copy after edit | different | ___ | ___ | ___ |
| Original after mutation | equal | ___ | ___ | ___ |
| Backup after mutation | equal | ___ | ___ | ___ |

Record the evidence for all-file protected-source and backup rechecks separately. A timestamp change is not a sufficient test. If digest did not change, check saved mutation copy, exact path and algorithm; no original modification. If mismatch is unexpected, distinguish observed difference from hypothetical cause; do not claim hardware corruption or malicious activity without evidence.

### 9.4 Task 7D — restore from backup into new destination

Confirm the backup passed, available space is still safe, and `restored/` absent. Create a fresh empty `restored/` and copy `backup/dataset/` into it, giving `restored/dataset/...`. Do not delete originals to simulate disaster. Re-inventory the restored tree independently; compare exact directory and regular-file sets, file count, exact logical total, per-file lengths and actual SHA-256 values against protected baseline. No extra/missing/linked/inaccessible objects. Compare dataset-relative names across roots, not the different absolute paths. Then read known restored CSV, JSON, YAML and notes with the approved viewer, recompute counts and sum, validate types and selected media readability where supported. A successful hash does not establish that a bad baseline was semantically valid. Note metadata preservation scope separately. Keep original and backup intact. Record mismatches and unknowns rather than a fake pass.

| Dataset-relative path | Baseline size/hash evidence | Backup size/actual SHA-256 | Restored size/actual SHA-256 | Match/error |
|---|---|---|---|---|
| `config/config.yaml` | ___ | ___ | ___ | ___ |
| `data/records.csv` | ___ | ___ | ___ | ___ |
| `data/signature.bin` | ___ | ___ | ___ | ___ |
| `data/summary.json` | ___ | ___ | ___ | ___ |
| `docs/notes.txt` | ___ | ___ | ___ | ___ |
| `docs/repeat.txt` | ___ | ___ | ___ | ___ |
| `media/clip.mp4` | ___ | ___ | ___ | ___ |
| `media/tile.png` | ___ | ___ | ___ | ___ |
| `media/tone.wav` | ___ | ___ | ___ | ___ |

For reduced route explicitly mark non-selected rows S-only, not verified. For actual rows retain full digests or a reference to a recorded full actual digest, not abbreviations alone. Record directory set, file count, logical total and extra/missing lists for each root, selected restored semantics, actual date/time/tool, comparison decision and evidence pointer. Restore succeeds only if every required actual path, size, digest and selected semantic check passes. Optional unsupported fields are U, required inaccessible files block pass. A same-device restore does not establish physical disaster recovery, preservation of all metadata, application consistency beyond tested requirements or crash durability. See [Lesson 15](../15-checksums-integrity-backups-and-restore-verification.md).

## 10. Task 8 — incident reasoning (supplied scenario, no modification)

A restored directory has the right number of regular files and directories, all expected paths, and correct logical sizes. One JSON SHA-256 digest differs from its protected reference, but the CSV sum and restored JSON total still agree. Treat this as S, not an incident on your machine. Do not create a corrupt file, replace backup or overwrite evidence.

Answer before reading the key: Which layers of verification passed? Which failed? Is complete recovery permitted to pass? Can the exact cause be inferred from the digest? What evidence should you retain? Which bounded safe observations would distinguish formatting/encoding differences, a wrong reference or a different copy? If investigation requires a new restore, how will you avoid merging or overwriting earlier data? Explain why updating the baseline to match the restore would destroy the original comparison contract. Your report must retain the mismatch and actual verification scope even if the business total still matches.

| Incident checkpoint | Result and evidence |
|---|---|
| Namespace/count/size | ___ |
| Byte integrity | ___ |
| Selected semantic consistency | ___ |
| Possible cause (I), not verified attribution | ___ |
| Safe action and protected artifacts | ___ |
| Overall decision / escalation | ___ |

## 11. Task 9 — durability and filesystem recovery (paper only)

Draw your own write-layer diagram, from application/library buffering to OS cached pages, filesystem/block layer, device/controller cache and persistent media; label volatile layers and where a library flush, OS writeback and file synchronization operate. Draw the read path for a page-cache hit and miss. Distinguish a successful write, visibility to other readers and persistence under a declared failure model. No actual synchronization, cache manipulation or physical crash test is required.

Next draw the simplified journal and atomic replacement sequence for a previously durable old version: unique temporary file in same directory, write/check, flush, file sync, close/check, appropriate same-filesystem rename, necessary directory sync and verification. State assumptions and distinguish the filesystem journal's metadata consistency from application data correctness. What can be inferred at the point after file sync but before rename? After rename but before directory sync? After successful required sync? Why is cross-filesystem copy/delete not an atomic rename? Explain why even a supported atomic replacement does not update several related files as a single transaction. Do not implement this pattern in the lab or overwrite anything. Review [Lesson 13](../13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) and [Lesson 14](../14-journaling-atomic-renames-and-crash-recovery-intuition.md) as remediation only if needed.

| Conceptual event | Visibility | Durability inference under explicit assumptions | Limitation |
|---|---|---|---|
| Bytes in private user buffer | ___ | ___ | ___ |
| Successful write to kernel cache | ___ | ___ | ___ |
| Successful file sync, before name publication | ___ | ___ | ___ |
| Same-filesystem rename, before directory sync | ___ | ___ | ___ |
| Required file and directory sync succeeds | ___ | ___ | ___ |

Your actual backup/restore comparison demonstrates the tested content and readability only. It does not show physical recovery from power loss, an OS crash or hardware failure. Record this limitation explicitly.

## 12. Evidence package and independent submission checkpoint

Use `evidence/I-report.md` or equivalent personal notes. These are learner-generated evidence filenames inside the case, not additional curriculum files. Keep the report separate from dataset and baseline. A reviewer should be able to identify what you calculated, what you observed, what you inferred, and why you reached each decision without seeing your private system.

| Evidence artifact | Minimum required content | Evidence ID / status |
|---|---|---|
| I preflight and route | Fresh case alias, resource limits, tools, actual preflight and G gate reference | ___ |
| Tree and inventory | Full canonical paper layout, actual declared subset, exact names/types/sizes | ___ |
| Path and naming worksheet | Three assigned relative paths, existence distinction, case/hidden rules | ___ |
| Metadata/permission note | Actual exposed fields, U and supplied alternative, identity and mode calculations | ___ |
| Format and byte validation | I record/field/type checks, sum reconciliation, encoding and invalid examples | ___ |
| Multimedia and compression worksheet | All six media tasks and package arithmetic, explicit units/assumptions | ___ |
| Archive safety decision | Paper rejection of duplicates and traversal; optional live record if attempted | ___ |
| Descriptor trace | Exact offsets/content/EOF and lifecycle reasoning | ___ |
| `baseline.tsv` | Actual approved paths, lengths, full SHA-256 values; provenance separate | ___ |
| Backup, mutation and restore | Complete actual comparisons, changed copy, unchanged protected copies, exact restored semantics | ___ |
| Incident and durability diagrams | Rejection of wrong digest, layered write/read and crash-recovery reasoning | ___ |
| Remediation and limitations | Original errors, hypotheses, retest, unsupported observations and final status | ___ |

Before revealing Appendix B, finish the independent worksheet and first-attempt report. Record date/time, evidence IDs and a submission checkpoint. Preserve the first attempt (do not overwrite mistakes to make it look correct). Only then compare the supplied key, mark any differences and document corrected reasoning and subsequent independent attempts. The canonical digest manifest may be used during live verification, but the answer interpretations and author test results must not be copied into learner evidence.

### 12.1 Competency gate

Score each core competency 0 = missing, incorrect or unsafe; 1 = partially correct or dependent on assistance; 2 = independently correct and verifiable. The following nine rows map to the roadmap tasks, plus a separate safety/evidence row. This is a local lab checklist, not the later project rubric or module-wide exam score. Every row must independently score 2; do not average away missing critical steps.

| Core competency | Required proof | Score (0/1/2) / evidence |
|---|---|---|
| I1 | Fresh I tree, correct assigned path resolutions and inventory, no guessed existence | ___ |
| I2 | Identity scope, unique-byte reasoning, correct permission reasoning, sanitized platform note | ___ |
| I3 | Correct CSV/JSON/YAML, encoding and fault classifications, independent total | ___ |
| I4 | All multimedia calculations with assumptions, properties distinguished from observations | ___ |
| I5 | Compression arithmetic and archive rejection; optional ZIP verified if attempted | ___ |
| I6 | All descriptor offsets and EOF correct, close/durability explained | ___ |
| I7 | Actual protected baseline, verified separate backup, actual mutation mismatch, unchanged source and backup, separate restore of every declared actual item and semantic checks | ___ |
| I8 | Same-size digest mismatch correctly rejected; no speculative cause asserted | ___ |
| I9 | Durability layers, file vs directory sync, atomicity and recovery limits | ___ |
| I10 | Safety, actual evidence, limitations and independent first attempt recorded | ___ |

A safety violation, fabricated result, altered protected baseline, missing core live hash/mutation/restore or unverified required path blocks progression regardless of score. Optional unsupported metadata or codec fields can be U with the supplied alternative, but actual core live recovery must pass. If assistance was required, score 1 on that item until a fresh small variation or new safe I case demonstrates independent mastery. Record an immediate review and schedule self-review after about 24 hours and one week using the learning notes. Do not claim a completed learner gate based on author results.

| Decision | Conditions |
|---|---|
| Pass | All core competencies independently correct (2 each), actual restore verified, no unresolved safety/evidence issue |
| Fail | Incorrect required reasoning, actual mismatch in protected or restored data, unsafe action or fabricated observation; remediate before advancing |
| Pending | Necessary safe tool/workspace or actual core check unavailable; do not declare completion |

## 13. Troubleshooting, remediation and cleanup

| Symptom | Safe next action |
|---|---|
| Wrong case, existing directory or ambiguous path | Stop; preserve existing work, confirm authorization and choose a fresh case I when safe |
| Low reserve or workspace limit exceeded | Stop; do not clean unknown folders or force work; use paper until safe |
| Unexpected hidden entry, link or unrecognized file type | Stop and record; no following, deleting or repair |
| Tool cannot show metadata or media fields | Record U and complete supplied alternative; never elevate |
| CSV field count wrong or YAML type wrong | Recheck quotes/profile on known data read-only; preserve baseline; explain classification |
| Size/digest differs from canonical | Verify case, exact path, bytes, encoding and algorithm; report discrepancy; no silent baseline rewrite |
| Mutation digest did not change | Check selected copy and save, compare actual bytes; never edit original or backup |
| Required backup/restore item missing, extra, inaccessible or mismatched | Fail/pending as appropriate; preserve baseline, backup and result; investigate before a fresh separate attempt |
| Archive list lacks safe details or unexpected entries occur | Reject before extraction; use paper or approved self-created helper only |
| Operation exceeds 30 s or unexpected process starts | Stop using normal cancellation; report; do not try aggressive system intervention |

Return to the corresponding lesson, redo the relevant calculation or paper scenario, and if live work must be repeated use a new uniquely named bounded case after resolving the issue. Preserve evidence and distinguish initial from corrected attempt. Do not rerun successful checks solely for a screenshot. Close trusted viewers and retain sanitized report, baseline and comparisons as needed. Do not delete original or backup until verification and evidence retention are complete. If cleanup is appropriate, visually confirm the exact disposable case folder and that no important files exist inside; use GUI only, never recursive deletion commands. If uncertain, leave the folder untouched. No recovery experiment on the operating system or real data is required.

---

## Appendix A — protected canonical Case I reference (S/V)

Use this table during baseline verification. These are supplied reference bytes and independently verified digests, not actual learner measurements. Copying them into the observed columns is prohibited. All nine files are required in the canonical route; for reduced route protect the separately recorded actual reference and keep this paper inventory intact.

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `10d5ca1645e1481862b5636f64b3744005435bc8ece56d2cd75e08b14384960a` |
| `data/records.csv` | 49 | `41a156cc22befbaa991a53dd2722f55152f194c00e13068aa0a30cbf95755bbe` |
| `data/signature.bin` | 5 | `a8163c2d76eaafc619e704620314c522a1e5b400f418b8c2d8b66fa81ca289ad` |
| `data/summary.json` | 33 | `b8233d7e3bd527270b5f4939979db4f55009b4833cc2450869b6522d53ed432f` |
| `docs/notes.txt` | 9 | `4465897290d2cced1a6cf14b24cc0e68fa0d8bfb9b0bb93e4529753ab7951a5f` |
| `docs/repeat.txt` | 512 | `a1069f2c01ca164c83ea44dd4c3ed2a067e9b925f8fed6b3b9cee5a7caf835ad` |
| `media/clip.mp4` | 1591 | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |
| `media/tile.png` | 79 | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | 1644 | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |

Canonical full-case sum: 3,981 logical bytes. The digest comparison refers to exact bytes; directory structure and file type must also be verified. Common media have identical digests across cases by design. Case I differs from Case G in six other files. Do not replace any of the canonical reference values when the local result differs.

## Appendix B — independent answer key (only after submission)

Stop here until you have recorded your first independent attempt in §12. The following original roadmap interpretations are preserved; extra explanations and calculations are provided to support remediation, not to supply your observation evidence.

**I answer key (after independent attempt).** Paths: `dataset/data/summary.json`, `dataset/media/clip.mp4`, `backup/dataset/config/config.yaml` relative to case root. Same device + same ID within stated stable local snapshot x and y alias; z differs because device differs, so three names total 60 logical name bytes, two objects 40 unique logical bytes, allocation unknown. Regular `0644` owner read/write, group/other read; directory `0710` group search only (known names subject to other permissions), others none, owner rwx. Two CSV records sum `4+7=11`; total 10 semantically invalid; YAML quoted Boolean is string, profile invalid. Raw image `320×240×3=230,400 B`; audio `16000×1×16×3/8=96,000 B`; video estimate `3,000,000×20/8=7,500,000 B`. Package S=2500 B, ratio 2:1, 50% reduction; reject both duplicate and traversal entries. FD trace `xy` offset 2, seek 5, `3` offset 6, next 0 bytes EOF; closing reference does not guarantee persistence. I hash values in §6.3, original note 9 B, intended mutation 10 B; actual comparisons required. Wrong digest with same semantic sum is still byte-integrity failure; investigate formatting/encoding or changed content, not automatically corruption or attack; no verified cause without evidence.

### B.1 Namespace, identity and mode calculation details

Expanded canonical tree:

```text
case-I/                 (illustrative alias, not a real location)
├── inbox/              nine supplied fixtures before organization
├── dataset/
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
├── evidence/
├── backup/            created later
│   └── dataset/       same approved structure
├── mutation/          created later; notes.txt only
└── restored/          created later
    └── dataset/       same approved structure
```

There are nine regular files and four immediate child directories inside dataset. Sum: 59+49+5+33+9+512+1591+79+1644 = 3981 B. This is payload, not actual allocation. The third target in Task 1 points outside dataset but inside case root; backup does not exist during initial planning. For the first two paths, move from docs to dataset, then descend into data or media. The third moves from docs to dataset to case root and descends into backup/dataset/config. A syntactically resolved path does not prove existence or permissions. A Windows drive-relative name uses drive context; `/CASE-I/dataset/data/summary.json` and `C:\CASE-I\dataset\data\summary.json` are illustrative absolute aliases, not paths to run commands against.

```text
x ─┐
   ├──> (D1, ID 17) -> 20 logical bytes
y ─┘         nlink=2
z ────> (D2, ID 17) -> 20 logical bytes
```

Three names ×20 B =60 B name-sum; two distinct objects ×20 B =40 B unique payload, with allocation unknown. Removing one hard name leaves the other under the stated Unix assumptions. Open references may also retain a nameless object; symbolic links contain target paths and may dangle. A hard link shares mutation and failure domain with the original, not an independent backup. The ID comparison is scoped to a stable filesystem/device and time interval; IDs can be reused.

`0644` = `-rw-r--r--`: owner 4+2=6, group 4, others 4. `0710` = `drwx--x---`: owner 4+2+1=7, group 1, others 0. Group directory search allows lookup of a known name subject to all required permissions, but not listing names by ordinary mode. Entry creation/removal generally requires directory write and search, plus relevant constraints; file read/write bits have different meanings. No actual access test is needed. Windows ACLs may evaluate individual entries, inheritance, token and requested rights; do not infer effective access from simplified Unix triples.

### B.2 Format and byte calculations

Canonical text inputs (rendered blocks, actual endings explicitly specified):

```csv
id,label,count
i01,north,4
i02,"south,west",7
```

CSV has CRLF after all three records including the header and last record. The comma inside quoted `south,west` is part of a single field. Data rows = 2 and count sum = 4+7 = 11. JSON compact canonical bytes correspond to the following plus one LF:

```json
{"case":"I","rows":2,"total":11}
```

YAML canonical text with LF after each line:

```yaml
case: "I"
columns:
  - id
  - label
  - count
strict: true
```

The JSON `total:10` example is syntactically and structurally acceptable but semantically wrong. YAML `strict: "true"` is valid YAML but a string, failing the Boolean contract; JSON trailing comma is invalid strict JSON; unquoted `south,west` yields an extra field. Valid encoding does not prove correct schema. Changing newline or BOM may change exact bytes even if application semantics remain equal; canonical no-BOM/newline rules still fail. A CSV parser returns fields; integer types and cross-file sum need explicit application checks.

UTF-8 `I: café\n`: hex `49 3A 20 63 61 66 C3 A9 0A` = 9 B, 8 code points including LF. CRLF increases length by one to 10 B; adding BOM to the original LF form yields 12 B; BOM plus CRLF yields 13 B. `I: café!\n` is 10 B, bytes `49 3A 20 63 61 66 C3 A9 21 0A`. `repeat.txt` has 256 copies of `I\n`, 512 B. The custom binary `00 FF 10 80 49` is 5 B and includes `FF`, which is invalid in UTF-8. A valid decode alone would not prove file type. The expected canonical SHA-256 of the intended 10-byte mutation is `a46bd5fbc68ee74e25bdaf1457e396d53fb406ad898260044e5d5ca594b0cd13`; other editor changes may yield a different value. Actual digest mismatch is required.

### B.3 Media and compression solutions

Assumptions match each problem; raw sizes exclude headers/padding/compression unless specified. `raw raster bytes = width × height × channels × bits per sample / 8`; `PCM bytes = sample rate × channels × sample bits × seconds / 8`; `encoded bytes ≈ average bit rate × seconds / 8` when overhead excluded.

| Problem | Calculation | Result |
|---|---|---|
| I-M1 | 320×240=76,800 pixels; 76,800×3×8=1,843,200 bits; /8 | 230,400 B |
| I-M2 | 16,000×3=48,000 frames, 48,000 samples mono, ×16 bits /8 | 96,000 B |
| I-M3 | 3,000,000×20=60,000,000 bits; /8 | 7,500,000 B (7.5 MB) |
| I-M4 | 2×2×3×8/8 | 12 B raw, 79 B encoded PNG |
| I-M5 | 8,000×0.1=800 frames; 800×1×16/8 | 1600 B raw, 1644 B WAVE |
| I-M6 | 256 Y +64 U +64 V=384 B per frame; ×2 | 768 B raw, 1591 B MP4 |

The MP4's decoded pixel format in this supplied case is 8-bit YUV 4:2:0; do not assume RGB or extrapolate to other clips. Encoded lengths include format/container overhead and compression, and may be larger than raw for tiny examples. Higher bitrate, sample rate, bit depth or resolution can increase costs under fixed assumptions; actual storage and decoded runtime memory depend on representation and processing.

Paper package: O=5000 B, C=2500 B. Savings S=5000−2500=2500 B; ratio O/C=2:1; reduction=(2500/5000)×100%=50%; compressed percentage=50%. Reject both duplicate and `../escape` entries before extraction; reject other disallowed types, names and resource-limit violations. ZIP groups entries and may compress; TAR is an archive; GZIP is a compressed stream; TAR.GZ combines them. Lossless successful decode reconstructs original bytes, lossy encoding does not generally guarantee this. Actual Case I archive length is implementation-dependent.

### B.4 Descriptor and failure reasoning

Byte indices: 0:x, 1:y, 2:z, 3:1, 4:2, 5:3. Read two from 0 returns `xy`, offset 2. Seek to 5 sets position 5. Read five from 5 returns `3` (one available byte), offset 6. Read one more returns zero bytes at EOF, offset stays 6. Close releases the reference; it does not establish persistence. Independent opens can have separate offsets; duplicated descriptors can share an open description/offset. File ID is not a descriptor number.

The incident in Task 8 passes path/count/size and the particular semantic sum but fails byte integrity; reject recovery within the required scope. Possible benign explanations include field reordering, whitespace or encoding changes; wrong source/reference or corruption is also possible. Digest alone cannot establish cause. Retain protected reference, source, backup, restored bytes and logs; inspect exact known file and reference, verify algorithm and path, report discrepancy, repeat only in fresh safe destination if warranted. Do not overwrite or delete protected files, and do not update the baseline to mask a difference.

```text
application -> library buffer -> OS page cache (dirty pages)
            -> filesystem/block layer -> controller/device cache
            -> persistent medium (supported failure model)
read hit: application <- OS page cache
read miss: application <- OS cache <- storage stack
```

Library flush transfers buffered bytes toward OS; a coherent local reader may see data before persistence. File sync covers file data and relevant metadata under documented supported semantics, not necessarily a newly created name. Before rename the old name remains unchanged under the model; after rename and before directory sync the live name may point to new bytes but post-crash namespace cannot be asserted. Successful required file and directory sync supports durability only with declared filesystem/device/failure assumptions. Journaling can recover committed metadata without guaranteeing all application content or multi-file consistency. No actual power-loss test or device failure was performed in this lab. An atomic same-filesystem name replacement is not a universal cross-filesystem or Windows guarantee, nor is it a backup.

### B.5 Author verification (V), not learner completion

The canonical Case I fixture generator was exercised in a fresh temporary Linux workspace. Original dataset, separate directory backup, separate directory restore and optional ZIP restore each matched all nine canonical paths and exact file lengths and SHA-256 digests using Python hashlib and GNU sha256sum. The controlled disposable note mutation matched the intended 10-byte sequence and changed digest; original and backup were reverified unchanged. CSV and JSON checks reconciled the two records and total; restricted YAML exact bytes were checked. An in-memory reordered JSON object had equal size and parsed values but a different digest, confirming why the incident cannot pass byte integrity. Six Linux read-only inspection examples ran successfully in the isolated workspace. Optional ZIP size was 2199 B on this test, not an expected result on your machine. No learner OS, files or personal data were used. No actual crash or dangerous archive creation occurred. This verification is not native Windows/macOS testing or manual GUI validation, and does not certify production recovery or standards conformance. Independently perform the required live steps and record your own evidence.

## 14. Laboratory exit and next phase

Complete the [lab orientation](README.md) exit record, update [learning-notes.md](../learning-notes.md) with your actual results and revisit schedule, and keep G and I reports separate. If both laboratory gates and core theory requirements pass, the next phase is [Projects/README.md](../Projects/README.md), then the project acceptance criteria before Case P. The later formative questions, project and module mastery gates remain separate. Passing author verification of this file is not passing the learner's lab. Do not start Case P until independent I is verified. If the next curriculum file is not yet available, retain the evidence and wait for its separate development.
