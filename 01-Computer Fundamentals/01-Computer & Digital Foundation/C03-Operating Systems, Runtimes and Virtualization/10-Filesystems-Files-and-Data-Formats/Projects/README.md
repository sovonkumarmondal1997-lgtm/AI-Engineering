# Module 10 — Assessed project orientation and delivery contract

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `Projects/README.md` |

**Project case:** P — assessed, independent practical project.  
**Study order:** this orientation → project acceptance criteria → project implementation brief → independent submission and review → module mastery.  
**Estimated focused time:** 5–8 hours, including preparation, practical work and assessment. This is a planning estimate, not a deadline or a speed-based acceptance criterion.  
**Entry level:** all fifteen theory gates and both laboratory gates G and I passed, with readiness and safety confirmed. No programming, advanced shell usage, or privileged administration required.

## 1. Purpose and technical context

A fictional engineering team is preparing a tiny dataset for a future data pipeline. Before any pipeline or model can consume its artifacts, someone must establish which files belong to the dataset, where they reside, how to interpret their contents, whether the expected bytes are present and whether the dataset can be restored from a verified copy. This project asks you to perform that foundational engineering work and produce a reproducible, independently reviewable evidence package.

You are not building an AI system in this project. You are establishing a trustworthy **file-handling and recovery process** on small synthetic inputs. A future data engineer or ML engineer needs to know whether a training configuration, checkpoint, data manifest or evaluation sample can be read, verified and recovered; the same reasoning applies here at a deliberately small scale. A dataset that opens in an editor is not necessarily valid; a dataset with correct parsed values may not match a required byte baseline; and a backup that has been copied successfully is not yet a verified restore.

The project extends the guided and independent laboratories. G teaches the workflow with support, I demonstrates independent application to different data, and P assesses integration of all fifteen lessons into a coherent technical deliverable. Your evidence must come from a **fresh Case P**, not from renaming, recycling or relabeling G or I outputs. The module mastery case M is distinct again.

### 1.1 Project objectives

By the end of the assessed project, you must independently be able to:

- Plan and explain a portable directory structure and resolve file paths under clearly stated namespace assumptions.
- Inspect actual available filesystem metadata, identify unavailable information and avoid confusing filenames, file identifiers, allocation and content identity.
- Explain link, descriptor, permissions and file-lifetime mechanisms using safe supplied models.
- Interpret exact bytes, encodings, newline conventions and the restricted CSV, JSON, YAML and plain-text contracts.
- Compute raw multimedia payload sizes, encoded bitrate estimates, capacity and transfer requirements under explicit assumptions.
- Calculate compression savings and determine whether a small trusted archive meets safe extraction requirements.
- Establish a protected actual-source integrity baseline, create and verify a separate backup, detect a controlled byte change in a separate copy, and verify a restore in a new destination.
- Distinguish visibility, atomicity, consistency, durability, integrity and recoverability; reason about failure and recovery without inducing failure.
- Present a report whose evidence, calculations and conclusions a reviewer can independently trace without accessing your personal filesystem.

### 1.2 Scope boundaries

| In scope | Out of scope |
|---|---|
| Organizing the fictional Case P files, actual inspection and paper models | Data ingestion pipeline, database or storage engine implementation |
| Inspecting and validating the restricted teaching profile | General-purpose format parsers, schema registries, deserialization frameworks |
| Small verified copies and optional trusted ZIP | Production backup service, cloud storage setup, enterprise disaster recovery |
| Paper reasoning about access, caches, journals and publication | Permission modification, low-level I/O coding, journal editing, crash experiments |
| Arithmetic capacity and transfer estimates | Creating the large hypothetical dataset, stress tests, real benchmarks |
| Reproducible sanitized documentation | Publishing private system data, claiming production certification or AI model training |

The project is an educational verification package. A correct solution does not establish production backup sufficiency, disaster resilience, security certification or mastery of deferred engineering disciplines.

## 2. Project directory and reading order

```text
10-Filesystems-Files-and-Data-Formats/
└── Projects/
    ├── 01-organize-inspect-and-verify-a-sample-dataset.md
    ├── README.md
    └── project-acceptance-criteria.md
```

This is the original curriculum subtree, not your practice workspace. Do not create data, run commands or change permissions in this directory. Read the files in pedagogical order, not alphabetical order.

| Order | Curriculum file | Responsibility |
|---:|---|---|
| 1 | [Projects/README.md](README.md) | Understand scope, entry gate, environment, evidence contract and project plan. |
| 2 | [Projects/project-acceptance-criteria.md](project-acceptance-criteria.md) | Read all twelve scoring rows and automatic hold conditions before starting. |
| 3 | [Projects/01-organize-inspect-and-verify-a-sample-dataset.md](01-organize-inspect-and-verify-a-sample-dataset.md) | Follow the project brief, independently perform the ten implementation stages and submit evidence. |

The orientation supplies shared rules and planning guidance. The acceptance file defines the authoritative full-credit requirements; the implementation file defines detailed tasks, supplied scenarios and post-submission calculation key. This orientation does not replace either file, change their scoring or grant a pass. If a scheduled file has not yet been delivered, do not begin the assessed practical project without its instructions and rubric.

## 3. Readiness and prerequisite competency gate

Review the [module overview](../README.md), [learning notes](../learning-notes.md), [lab orientation](../Labs/README.md), [guided G laboratory](../Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md) and [independent I laboratory](../Labs/02-independent-practice-and-evidence.md). Retain proof of all prerequisite gates; having downloaded the files is not the same as passing them.

| Competency area | Required prerequisite and evidence |
|---|---|
| Namespace and identity | Lessons 01–06: directory trees, paths, case/hidden status, metadata/IDs, mount/volume concepts, link identity and lifetime. |
| File access and protection | Lessons 07–08: open descriptions, handles, offsets, modes, closing, symbolic/octal permissions and ACL awareness. |
| Digital representation | Lessons 09–11 and Module 02: UTF-8, line endings, strict format profiles, sample/channel/frame calculations. |
| Storage and operating system | Module 06 storage organization, Module 08 process/privilege concepts, Module 09 memory and page-cache intuition; lessons 12–14. |
| Verification and recovery | Lesson 15, actual G and I baseline, changed-copy hash mismatch, separately verified backup and restore. |
| Documentation | Evidence labels, method/tool records, safety log, unknowns, remediation and independent reasoning. |

Complete this self-check without the previous answer keys. Can you explain the difference between a path and an object ID, a directory and a file's permission bits, and a successful read and a durable write? Can you distinguish a valid JSON object with a wrong total from an invalid JSON document? Can you reconstruct a manifest from actual files and explain why a matching size alone is not enough? Can you restore a copy without altering the original? If any answer needs assistance, revisit the appropriate lesson and demonstrate it independently before P.

| Readiness item | Evidence alias or status (learner fills) |
|---|---|
| Module entry gate: at least 12/14, all designated critical questions correct | ___ |
| 15 core theoretical lesson competencies, each independently scored 2; awareness topics explained | ___ |
| Guided G completed, including actual core recovery | ___ |
| Independent I completed, fresh evidence and all required competencies | ___ |
| Formative practice progress recorded; final module threshold remains required | ___ |
| Prior remediation and retest reviewed | ___ |
| Full project specification and acceptance criteria available and read | ___ |
| Fresh workspace and approved tool route available | ___ |
| No unresolved safety or evidence-integrity violation | ___ |

Do not advance based only on time spent. If an essential tool or safe environment is unavailable, mark the relevant gate pending. Do not use another learner's hashes, screenshots or restoration record to fill a gap.

## 4. Environment and operational safety

### 4.1 Required equipment and tools

An ordinary desktop or laptop with a supported operating system, file manager, trusted plain-text editor, calculator or paper, and an available local SHA-256 utility is sufficient. Use the existing platform; there is no requirement to install Linux, a virtual machine, Python packages, archive managers or codec packs. The supplied Python 3.10+ fixture maker in [Labs/README.md](../Labs/README.md) is optional when an appropriate interpreter is already installed; the optional ZIP helper appears in [Lesson 12](../12-lossless-lossy-compression-and-archives.md). Read and understand their purpose, preconditions and limitations before using them. Neither is a production sandbox or an arbitrary untrusted-data processor.

| Route | Permitted approach | Limitation and required evidence |
|---|---|---|
| Full canonical | Fresh P fixture using the existing helper or a trusted exact mentor-supplied copy; all nine regular files. | Match every canonical path, exact length and digest; no silent normalization. |
| Reduced live route | If exact binary/media fixtures or helper unavailable, manually reconstruct the permitted tiny CSV, JSON, YAML and notes in a fresh folder; include other allowed fixtures only if safely available. | Declare exact actual subset; create its own original manifest; label noncanonical encoding/byte differences. All nine canonical paths, media and archive analysis still required on paper. |
| GUI-first | File manager and local editor/viewer; available trusted SHA-256 tool. May be used with full or reduced fixture route. | Record tool and method; unknown metadata or unsupported codecs are U with an approved supplied alternative. |
| Optional terminal | Use documented read-only commands on confirmed known fixtures in the case root. | No advanced shell or administrative operations; do not run against curriculum or unknown locations. |
| Paper-only where allowed | Supplied metadata, links, permissions, crash and archive scenarios, calculations. | Not an exemption from live baseline, controlled mutation, backup and separate verified restore. If these cannot be performed, project remains pending. |

The reduced route must include at least the four named text files and at least two actual content types. It still requires an actual changed-copy digest mismatch and verification of every actual approved path on restore. The route must be declared before creating the protected baseline. It is not a way to conceal a mismatch in a claimed canonical dataset. If your editor adds a BOM or changes line endings, distinguish the expected canonical bytes from the actual reduced-route baseline. An unexplained integrity failure must be investigated, not reclassified retroactively to force a pass.

### 4.2 Workspace preflight

Choose the local private learning parent visually, using a normal account. Confirm it is writable by you, is not synchronized or shared, does not hold personal or critical data, and is not a system, production or existing project directory. Confirm that the intended path and parents do not use unknown symbolic links or reparse points. Prefer a stable filesystem with known local scope; if a VM or container hides the physical backing, record only what the tool exposes. Back up important work separately before beginning.

Use the native storage Properties, Get Info or volume view to check available space and any low-storage warning. You must have at least 128 MiB free and leave that reserve after planned operations. The project is intentionally much smaller; a limit is not a target to fill. Check every source and destination before a creation or copy. A new case root and new destination are essential; do not reuse G or I. If a prompt asks to overwrite, elevate permissions or modify security settings, stop and cancel. Work on one small foreground operation at a time.

The original roadmap resource ceilings are reproduced below without modification. The nine-path dataset row is the canonical contract; the reduced live exception described in §4.1 is allowed only with its explicit evidence and separate baseline.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

### 4.3 Prohibited actions and stop rules

Do not use root, administrator elevation, permission/ownership changes, filesystem mounts/unmounts, partitioning, formatting, disk repairs, raw devices, journal or cache manipulation, recursive deletion, real crash/power-loss tests, unknown scripts or executables, active spreadsheet content, untrusted archives or unsafe deserialization. Do not use a destructive operation to demonstrate recovery. The original and backup must remain unmodified by the mutation exercise. Inspect links on paper rather than creating them in any dataset, backup or restore tree. Do not open unknown binary files as editable text.

Stop on an ambiguous or external path, existing destination, unexpected entries, links or reparse points, storage warning, unexpected process, timeout or access error, or any failed integrity check. Do not attempt to repair the system or bypass its protection. Cancel normally; preserve safe evidence; ask an authorized administrator if system-level assistance is needed. Document partial results and use a new approved destination for an independently verified retry only after resolving the problem.

### 4.4 Approved inspection commands (optional)

The following table is the original cross-platform selection. Use GUI first. Before running a command, verify the case root by `pwd` (Linux/macOS) or `Get-Location` (PowerShell). Only run applicable commands against confirmed regular files in the fresh project case; for a declared reduced route an absent media file must not be inspected. Use only exact allowed fixture paths. Do not recursively scan your home directory. These examples do not write file contents; filesystem access-time metadata can still change on some systems.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

GNU `stat` and BSD/macOS `stat -x` differ. `df -P` does not always expose type; do not infer it. `Get-Volume` may display unrelated volumes; keep identifiers private. Windows ACLs and Unix permission bits are not equivalent. `file` supplies a heuristic type hint, not complete validation. An unavailable field is U, not a reason to elevate privileges. To verify a digest, record the full 64 hexadecimal digits of SHA-256, not a shortened preview; compare hex case-insensitively but preserve exact path spelling. A local file hash concerns bytes, not origin or all metadata properties.

## 5. Case P: dataset contract and architecture

The fictional P dataset is different from G and I. It contains two CSV records identified by `p01` and `p02`; the first label is `train,set`, which requires CSV quoting, and the second is `test`. Their counts are 8 and 11. Derive and reconcile the total independently during the project. JSON and YAML encode associated information under the restricted teaching profile. Media files are shared, byte-identical assets across cases. All files are tiny synthetic fixtures; no external dataset, proprietary model, personal recording or actual training work is involved.

| File family | Intended role |
|---|---|
| `config/config.yaml` | Restricted case and expected column configuration; Boolean strict flag. |
| `data/records.csv` | Two small records, comma delimiter, quote handling, CRLF endings. |
| `data/summary.json` | Compact UTF-8 object with case, row count and total; final LF. |
| `data/signature.bin` | Custom five-byte teaching signature; not a registered format. |
| `docs/notes.txt` | Case note, UTF-8 non-ASCII character, LF. Only a separate copy is mutated. |
| `docs/repeat.txt` | Repeated case-letter-plus-LF pattern for compression reasoning. |
| `media/tile.png` | Tiny 2×2 RGB8 image. |
| `media/tone.wav` | Tiny PCM16 mono WAVE, intentionally silent. |
| `media/clip.mp4` | Tiny H.264 video in MP4 container, no audio. |

### 5.1 Expected namespace and copy roles

```text
fs10-<unique>/                 NEW learner-owned case P (conceptual plan)
├── inbox/                     original supplied fixtures, preserve
├── dataset/                   actual organized source for baseline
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
├── evidence/                  records, protected baseline, report
├── backup/
│   └── dataset/               separate verified copy of actual source
├── mutation/
│   └── notes.txt              only this disposable copy may change
└── restored/
    └── dataset/               new separate destination, initially absent
```

Optional archive artifacts `practice.zip` and `zip-restored/` are outside `dataset/` and are created only after a protected actual baseline, if the approved route supports all inspection requirements. The tree is a supplied expected design, not an observation. Expand and draw your actual tree separately, with the declared actual subset if using the reduced route. Expect four immediate dataset child directories and nine canonical regular files in the paper plan. Do not count the dataset root itself as a child directory. All evidence and manifests stay outside the dataset. Do not put a manifest inside the tree it hashes, or include evidence, backups or restore folders in the dataset byte total.

### 5.2 Protected canonical Case P reference (S/V)

The following exact reference table is supplied for live comparison. It is not a record of your actual file contents, measurements or project completion. The full canonical logical payload is 3,980 B. The manifest root is `dataset/`, the algorithm is SHA-256, paths are case-sensitive comparison strings in sorted order, and lengths are exact logical bytes. Record reference provenance as the supplied module case P contract; do not rewrite these reference values after any mutation.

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

The table's entries describe byte identity relative to this teaching contract. They do not authenticate an unknown origin or establish an actual user's file identity. If a claimed canonical file is absent, unexpected, unreadable, different in size or different in digest, the check fails. Do not continue a canonical recovery workflow until the cause or limitation is recorded and resolved. The optional reduced route has its own original baseline, which is not the same as the canonical manifest.

## 6. Independent implementation plan

The forthcoming project implementation file is the authoritative task specification. Use the following orientation as a plan, not as an answer key or a replacement for its ten steps. Work from your own notes and independent reasoning; compare with the project calculation key only after submission. Time estimates below are suggested planning allocations and may be adjusted; they are not extra acceptance conditions.

| Work block | Focus | Planning allocation |
|---|---|---:|
| A | Read criteria, readiness, preflight and route plan | 30–45 min |
| B | Organize, inspect, path/metadata/permission reasoning | 60–90 min |
| C | Validate format profile, solve media/capacity/archive calculations | 60–90 min |
| D | Baseline, backup, mutation and actual separate restore | 90–150 min |
| E | Reliability reasoning, report, independent review and remediation plan | 60–105 min |
| Total | Approximate focused project time | 5–8 h |

### 6.1 Ten-stage workflow and decision points

| Stage | Work to be completed independently | Required checkpoint |
|---:|---|---|
| 1 | Plan scope, environment, limits, route, evidence, expected tree, backup and restore destinations | Preflight passes before fixture creation. |
| 2 | Organize exact known fixtures; inspect namespace, metadata, filesystem, names and permissions; solve link/descriptor models | Actual and expected inventories are clearly separated; unknown fields labeled. |
| 3 | Inspect encoding, validate CSV, JSON and YAML; reconcile records; classify invalid cases on paper | Syntax, structure and semantics independently checked. |
| 4 | Compute media raw sizes, future capacity and transfer estimates; reason about compression | All assumptions, units and steps explicit; no large dataset created. |
| 5 | Establish actual-source baseline and compare to canonical P reference or declared reduced original | Protected baseline complete, separate from mutations. No unexplained mismatch. |
| 6 | Create and verify new backup; optionally inspect a self-created ZIP or use paper archive analysis | Every actual backup path, size and digest matches; original preserved. |
| 7 | Detect controlled change in a copy of notes; recheck source and backup | Actual changed digest and unchanged protected originals documented. |
| 8 | Restore from verified backup into a new destination | Exact expected actual tree, sizes, hashes and required semantics pass. |
| 9 | Draw I/O, journal and rename models; reason about supplied incident P-R and archive rejection | Separate observations from hypotheses; correct safe mitigation and recovery checks. |
| 10 | Produce sanitized evidence package and self-review against rubric | First attempt preserved, all twelve rows independently reviewable. |

The stage sequence is intentionally causal. You cannot verify the backup against a trustworthy actual-source baseline if that baseline has not been captured. You cannot claim that the source and backup were preserved through the controlled mutation without rechecking them afterward. You cannot declare restored bytes correct just because a copy dialog completed. The integrity decision requires every required check, not a majority of checks.

### 6.2 Reference, backup and recovery architecture

```text
supplied P contract (S/V)         independently predicted tree and counts (C)
              \                            /
               +---- compare actual source (O) ----+
                              |                    |
                              | failure -> STOP, retain evidence
                              v
                 protected actual-source baseline (O)
                              |
                   copy to separate verified backup
                              |
          +-------------------+---------------------+
          |                                         |
   separate note copy                        new restore from backup
   controlled mutation only                   verify exact actual paths,
   detect actual digest mismatch             logical sizes and SHA-256
          |                                         |
          +----- recheck original and backup -------+
                              |
                   semantic checks and report
                              |
                 independent rubric decision
```

A baseline is the reference for the learner's run, not the same concept as a curriculum file freeze. The source and backup are independent logical copies, not guaranteed separate physical failure domains. Same-device recovery demonstrates a controlled restoration process, not resilience to hardware loss. A snapshot, sync, link or RAID does not automatically constitute a complete independent backup. Explain possible independent, versioned and offline/off-device copies at awareness depth; do not set up a real enterprise backup system.

### 6.3 Essential versus optional operations

Actual baseline hashing, separate verified directory backup, controlled mutation, unchanged-source/backup recheck and verified separate directory restore are essential. They cannot be satisfied by paper scenarios, earlier lab evidence, a ZIP alone, or the author's test. Optional ZIP uses the exact approved nine-file set, bounded sizes, inspected entries and a new destination; use the approved helper or a trusted GUI only if all entry checks can be established. A reduced-route learner should use the supplied paper archive scenario when the full archive contract cannot be met. No foreign ZIP extraction, unsafe paths or intentional archive bombs.

Theoretical links, descriptor traces, permission conversion, writeback, fsync and journaling remain paper exercises. Do not run code to prove a crash guarantee, change permissions, manipulate caches, or replace a live file. Model the difference between a rename that is visible and one that is durable under a stated supported filesystem/device/failure contract. See [Lesson 13](../13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) and [Lesson 14](../14-journaling-atomic-renames-and-crash-recovery-intuition.md).

## 7. Mathematical and conceptual preparation

Use the formulas below as a reference sheet, not the answers to the assessed P calculations. Define every variable in your work; distinguish raw payload, encoded file bytes and allocated space. Show intermediate calculations, round only at the final unit conversion and state assumptions. Do not use the size of the theoretical planning workload to allocate or create actual files.

| Quantity | Formula / interpretation | Assumptions |
|---|---|---|
| Logical dataset bytes | Sum the byte lengths of every expected regular-file entry | Declared exact path set; no claim of physical allocation or unique object bytes for arbitrary linked files. |
| Image payload | `W × H × C × d / 8` B | Width W, height H, channels C, bits per channel sample d; tightly packed, no padding or compression. |
| PCM audio frames | `f_s × t` | Sample rate f_s per channel in Hz, duration t in seconds, integral frames. |
| PCM payload | `f_s × C × d × t / 8` B | Packed fixed-rate PCM, C channels, d bits/sample, no headers. |
| Raw video payload | `bytes_per_frame × frames_per_second × t` B | Declared fixed pixel representation and layout, integral frame count, no overhead. |
| Encoded stream estimate | `sum of average stream bitrates × t / 8` B | Bitrate in bit/s, decimal rate units, no uncounted streams or container overhead. |
| Ideal transfer time | `8 × payload_bytes / link_bit_rate` seconds | No protocol overhead, latency, contention or computation; theoretical only. |
| Compression ratio | `O/C : 1` | O original logical bytes, C package bytes, positive values. Here O and C are formula variables, not evidence labels. |
| Savings and reduction | `O−C` B and `(O−C)/O × 100%` | Original size positive; negative result means expansion. |
| Storage units | `MB = B / 1,000,000`; `MiB = B / 1,048,576` | B denotes number of bytes here. One byte equals eight bits; Mb/s is not MB/s. |
| Restore coverage | verified expected files / expected actual files | Partial coverage does not authorize pass; unexpected entries also fail. |

For symbolic and octal modes, use r=4, w=2, x=1 within each owner/group/other triple. Do not add permission classes together; actual access may depend on ACLs, ancestor search rights, privileges and policies. In a file descriptor trace, track the current byte offset, actual read count and EOF, not requested count alone. In a UTF-8 calculation, count encoded bytes, including line endings and any BOM where present, rather than characters as displayed. The digest covers exact bytes; matching displayed content or semantic values does not imply byte equality.

Refer to [Lesson 08](../08-file-permissions-ownership-and-access-control.md), [Lesson 09](../09-text-versus-binary-files-and-line-endings.md), [Lesson 10](../10-csv-json-yaml-and-plain-text-format-awareness.md), [Lesson 11](../11-images-audio-and-video-as-digital-data.md), [Lesson 12](../12-lossless-lossy-compression-and-archives.md) and [Lesson 15](../15-checksums-integrity-backups-and-restore-verification.md) for derivations and worked learning examples. Revisit prior lessons if a prerequisite is missing; do not copy the P solution in advance.

## 8. Evidence and deliverable contract

### 8.1 Evidence classification

| Label | Meaning | Example of correct use |
|---|---|---|
| S | Supplied synthetic input or scenario | P-R incident supplied for analysis, not actual corruption. |
| C | Calculated expectation | Formula-derived payload with inputs and units. |
| D | Documented fact | Platform-specific behavior and its scope. |
| O | Actual learner observation | Exact file bytes and digest from a completed local inspection with method/date. |
| I | Inference | Possible reason for a difference, with uncertainty. |
| U | Unknown or unavailable | Codec field not exposed by available viewer. |
| V | Author verification | Reference fixture checks performed during instructional development; not learner evidence. |

Use these labels for every significant claim, including outputs in tables. A file manager showing a rounded size is not exact byte evidence unless exact size is available. An observed mismatching digest establishes a difference relative to the reference (or an invalid measurement requiring recheck), not the cause of the difference. Never claim a hardware fault, hostile action, successful crash recovery or performance result without evidence. Keep dates in UTC or clearly identified local timezone and redact usernames, absolute personal paths, device and volume identifiers, credentials and raw access-control identities. Evidence should describe relative paths and fictional contents, not expose your personal system.

### 8.2 Suggested learner evidence artifacts

These are suggested **learner-created files inside `evidence/`**, not new curriculum files and not additional files inside `dataset/`. Equivalent sections in one Markdown report are allowed where they convey the same required information; a protected actual `baseline.tsv` remains the three-field manifest contract. Use small plain-text artifacts. Store a protected separate baseline copy outside the dataset and backup content, record provenance separately and do not revise it to hide mismatch.

| Artifact | Minimum content |
|---|---|
| `P-report.md` | Goal, declared scope and route, prerequisites, safety and environment, methods, results, limitations, final decision. |
| `inventory.tsv` | Root and exact expected/actual relative paths, kind, logical bytes, type/encoding hints, metadata references, status/source. |
| `baseline.tsv` | Sorted actual-source path, exact length, full SHA-256; algorithm, scope, provenance and protection method in evidence notes. |
| `backup-comparison.tsv` | Every expected actual path, expected and actual lengths/digests, decision, missing/extra checks. |
| `restore-comparison.tsv` | Same exact per-path comparisons, directory/type checks, semantic/readability results and limitations. |
| `mutation-comparison.tsv` | Original, backup, disposable changed copy, sizes/digests before and after, source/backup recheck. |
| `format-validation.md` | Encoding, newline, syntax/structure/semantic matrix, invalid supplied cases and reasoning. |
| `media-and-capacity.md` | Observed or supplied media fields, raw/encoded math, hypothetical capacity/transfer, compression reasoning. |
| `architecture-diagrams.md` | Tree and path reasoning; links, open-file state, permissions, I/O layers, journal and atomic rename. |
| `incident-and-limitations.md` | P-R incident, evidence vs hypotheses, safe mitigation, recovery checks, platform U fields and scope. |
| `self-review.md` | Rubric evidence pointers, first-attempt score, discrepancies, remediation and retest decisions. |

The roadmap suggests these names; it does not require additional code repositories, slide decks, screenshots or production applications. Do not upload the whole workspace, backups or system dumps. Keep the actual source, backup and restored copies locally available until review, and share only sanitized evidence when explicitly appropriate.

### 8.3 Blank planning and reporting worksheets

Fill the following before working. A blank field is not a pass. Do not copy reference values into O fields.

| Preflight field | Learner record |
|---|---|
| Project case and fresh root alias | ___ |
| Date/time and timezone | ___ |
| Operating system/version or U | ___ |
| Filesystem/volume scope or U | ___ |
| Tool names and versions or U | ___ |
| Confirm normal account, local private path, no unknown links | ___ |
| Actual free space and planned reserve after work | ___ |
| Full or reduced route; declared actual path set | ___ |
| Approved fixture source and reference provenance | ___ |
| Intended evidence, backup, mutation and restored destinations | ___ |
| Stop rules understood; no existing destinations | ___ |
| Readiness/criteria references | ___ |

Record a repeatable action ledger:

| Step/time | Source and destination aliases | Action/tool | Expected (S/C/D) | Actual (O/U) | Decision and limitation |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

`baseline.tsv` contains three tab-separated fields in sorted dataset-relative path order: path, exact logical byte length, lowercase SHA-256. If using a header, declare it in evidence notes and use the same documented convention consistently when comparing (do not treat a header as a file entry). Do not include relative paths outside the approved set or record personal paths. Record algorithm and root outside the table as manifest provenance. Keep every full digest rather than abbreviated values.

| Relative path | Expected length | Expected SHA-256 | Observed length | Observed SHA-256 | Pass/fail/U | Method or evidence alias |
|---|---:|---|---:|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use this blank comparison separately for backup and restore; an inventory must additionally check exact directory set, regular-file type and absent unexpected entries. A digest match for a file at the wrong path does not satisfy the directory-structure requirement. Any required mismatch blocks a successful integrity decision. Separate semantic checks are needed for the CSV/JSON/YAML profile. Media readability is reported if supported, not guessed from filename or thumbnail. Metadata and all recovery dependencies are not fully covered by the content manifest.

## 9. Acceptance, review and progression

Read [project-acceptance-criteria.md](project-acceptance-criteria.md) before beginning. Its twelve full-credit rows are the authoritative project assessment. This section is a navigation aid, not a substitute rubric or a second independent scoring system.

| Criterion number | Assessment area | Main evidence pointer (learner fills) |
|---:|---|---|
| 1 | Readiness and safety | ___ |
| 2 | Directory and path correctness | ___ |
| 3 | Metadata and filesystem | ___ |
| 4 | Links, descriptors and permissions | ___ |
| 5 | Encoding and format validity | ___ |
| 6 | Multimedia and capacity math | ___ |
| 7 | Compression/archives | ___ |
| 8 | Integrity baseline | ___ |
| 9 | Backup and mutation detection | ___ |
| 10 | Restore and verification | ___ |
| 11 | Durability and diagnosis | ___ |
| 12 | Reproducibility and evidence integrity | ___ |

| Score | Meaning |
|---:|---|
| 0 | Missing, wrong or unsafe. |
| 1 | Partially demonstrated or needs help. |
| 2 | Independently correct and verifiable. |

There are twelve rows, each worth two points, for a total possible 24. **Every row must receive 2/2 (24/24 total), with no automatic hold.** A high score cannot compensate for unsafe behavior, fabricated observations or missing essential live recovery. This is a foundational educational criterion, not an external certification. Time spent, report length, attractive formatting and having downloaded files do not establish completion.

Before revealing the P calculation key, complete your first attempt, save the evidence checkpoint and record time and artifact aliases. The canonical manifest is a reference for practical comparison and may be used during verification; the assessed solution explanations are not a substitute for your own calculations. Preserve errors and corrections rather than rewriting history. A reviewer should be able to reproduce the declared path set, inputs, calculations, actions and outputs from sanitized evidence without accessing your computer. Independent review must evaluate the evidence, not assume that author tests or automated Markdown checks establish learner mastery.

| Decision | Meaning and next action |
|---|---|
| Pass | All twelve acceptance rows independently scored 2; live integrity, mutation, backup and restore verified; no unresolved safety/evidence issue. Progress to final module gate only after remaining formative requirements are met. |
| Fail/hold | Required incorrect result, unsafe action, fabricated evidence, altered protected reference, destructive restore, unsafe extraction or failed actual integrity/restore. Stop unsafe operations, retain evidence, remediate and retest safely. |
| Pending | Essential safe environment, tools or independent evidence unavailable. Record blocker and do not claim project completion. |

An automatic hold applies regardless of score for violating ownership/safety, manipulating baseline or backup to conceal mismatch, destructive restore, untrusted extraction, invented evidence or failed actual integrity/restore. For platform-dependent unavailable fields, use the documented equivalent only where the rubric permits. Core actual hash mutation and restore cannot be paper-only. If the required route is unsafe, remain pending rather than forcing a result.

## 10. Troubleshooting and recovery of the learning process

| Symptom | Safe action and reasoning |
|---|---|
| Wrong current folder, ambiguous path, link or unexpected entry | Stop. Verify actual location visually, compare expected path set and object type. Do not remove unknown entries. |
| Low free space, access error or elevation prompt | Stop and choose a safe permitted workspace or supported tool; never weaken permissions. |
| Claimed canonical bytes differ | Record exact mismatch. Check declared case, actual source, encoding/newline and tool. Preserve protected expected reference; do not relabel mismatch as success. |
| Backup comparison fails | Mark failed and do not use it as a verified recovery source. Retain original and evidence; correct cause and use a new approved destination. |
| Changed copy has matching digest | Do not assert detection. Check that the correct disposable copy was saved and hashed, verify byte change and tool; recheck protected originals. |
| Restored file wrong path, length, digest or semantic total | Fail restore, preserve source/backup/reference, inspect actual evidence and safe hypotheses. Retry only from verified backup into a new empty destination after checks; reverify complete tree. |
| Unsupported metadata/codec/archive inspection | Record U and reason; use supplied model or paper archive route where permitted. Live core verification remains mandatory. |
| Learner cannot explain a result independently | Record score 1 or 0 as appropriate, revisit specific lesson, solve fresh variant, document reassessment. |

If a safety incident affects the actual system, stop. Do not attempt unsupervised repair or destructive cleanup. Escalate to the authorized owner or administrator. No recovery procedure in this course authorizes altering important files. Never replace the canonical reference to make an actual error disappear.

When finished, close editors and viewers, retain the protected reference and safe actual copies until assessment is complete, and record retention and cleanup decisions. Optional removal is limited to the exact confirmed disposable case folder through the GUI only after preserving required sanitized evidence and ensuring no important data exists there. If uncertain, leave the folder in place. Do not use recursive deletion commands; do not remove backup before verification and review.

## 11. Engineering relevance and module handoff

The engineering habit being assessed is not memorizing a list of file tools. It is establishing the identity and scope of an artifact, checking assumptions against observations, verifying each transfer boundary, protecting the original evidence, and communicating what was and was not demonstrated. In subsequent software engineering, data engineering, ML and MLOps work, similar habits support model artifact versioning, dataset provenance, configuration deployment, reproducible builds and controlled recovery. Production systems need additional engineering for concurrency, access policies, remote storage, transaction semantics, recovery objectives and reliable automation; those implementations are deliberately deferred.

After project P passes, complete the remaining formative practice and the final independent module review. The module-wide requirements remain: formative threshold at least 38/45 with all designated critical questions correct; knowledge mastery at least 17/20 with the designated critical questions correct; fresh case M practical tasks M1–M8 all pass; all fifteen lesson competencies, G, I and P completed with no unresolved safety/evidence issue. Revisit learning notes after about one day and one week; record remediation and fresh retests. A project pass does not by itself authorize progression to Module 11.

### Next reading

1. Read [Projects/project-acceptance-criteria.md](project-acceptance-criteria.md) completely.
2. Then read and perform [Projects/01-organize-inspect-and-verify-a-sample-dataset.md](01-organize-inspect-and-verify-a-sample-dataset.md) with a fresh Case P and the approved environment.
3. When independently assessed, update [learning-notes.md](../learning-notes.md), complete [practice-questions.md](../practice-questions.md) and proceed to [module-review-and-mastery-check.md](../module-review-and-mastery-check.md).

Do not start the assessed project until its specification and acceptance criteria are available and the readiness gate is met.
