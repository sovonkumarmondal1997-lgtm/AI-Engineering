# Module 10 — Laboratory orientation, safe setup and evidence requirements

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `Labs/README.md` |

**Recommended sequence:** read this orientation → guided case G → independent case I → remediate and replay when required → assessed project P.  
**Estimated focused time:** 2–4 hours for G and 2–3 hours for I (5–7 hours combined, including preparation and evidence collection). These are planning estimates, not deadlines or performance targets.  
**Starting level:** all 15 theoretical lessons completed and the module entry gate satisfied. No programming or advanced shell administration is required.

## 1. Purpose and technical context

The theoretical lessons explain how files are named, stored, accessed, interpreted and recovered. The laboratory phase connects those ideas into a repeatable engineering workflow. You will organize a tiny synthetic dataset, inspect its filesystem properties and data formats, calculate expected sizes, compare actual byte-level integrity values, preserve a separate backup, detect a deliberate change in a disposable copy and verify recovery into a new destination.

This is not a storage benchmark, an operating system administration exercise, a real incident recovery, or a machine learning training task. The dataset is fictional. It exists to teach disciplined handling of files before larger datasets, model checkpoints, configurations and service artifacts become part of your engineering work.

A successful result requires both correct reasoning and verifiable evidence. A plausible-looking directory tree, a file extension, a matching file size, a successful copy operation or a screenshot of a file manager cannot independently establish that a dataset is intact. Similarly, a verified restore in one local workspace does not demonstrate resilience to hardware failure or prove crash durability.

### 1.1 Objectives

After completing G and I, independently demonstrate the following:

- Plan a safe directory hierarchy, distinguish root from current working directory, resolve paths and inspect only expected objects.
- Identify filename and format hints, case and hidden-file limitations, metadata, permission and filesystem information without modifying security settings.
- Trace inode/link and open-file behavior using supplied models rather than destructive experiments.
- Validate the restricted CSV, JSON, YAML and plain-text contract and explain how encoding and newlines influence bytes.
- Calculate raw multimedia payload sizes, distinguish actual encoded sizes, and reason about compression and archive safety.
- Trace buffered I/O, journal recovery and atomic publication on paper; distinguish visibility, atomicity and durability.
- Create a trusted reference ledger, compute actual SHA-256 digests, detect an actual controlled mismatch, preserve originals and verify a separate restoration.
- Explain unsupported fields and unresolved observations without inventing measurements or treating reference outputs as your own.

## 2. Lab directory and study progression

```text
10-Filesystems-Files-and-Data-Formats/
└── Labs/
    ├── 01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md
    ├── 02-independent-practice-and-evidence.md
    └── README.md
```

This is the curriculum directory, not an experimental location. Read these files in the order below; never execute practical commands against the curriculum directory or modify its reference files.

| Entry | Role | Evidence |
|---|---|---|
| `Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md` | Follow guided G, predict then inspect | inventory, paths, format checks, math, hash mismatch, backup/restore |
| `Labs/02-independent-practice-and-evidence.md` | Fresh I with new data and diagnostic cases | independent trace, calculation sheet, safe actual restore, remediation log |
| `Labs/README.md` | safety, setup, entry and exit gates | completed setup and observation route checklist |

| Study phase | What to do | Progression condition |
|---|---|---|
| Orientation | Review this file, select a route and plan a fresh case. | Entry checklist is complete; safety constraints understood. |
| G — guided | Follow [the guided lab](01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md); predict before inspecting. | All required checks and actual recovery evidence pass with appropriate support. |
| I — independent | Follow [independent practice](02-independent-practice-and-evidence.md) in a fresh case; do not copy G answers or observations. | Required calculations, decisions and live verification independently correct. |
| Remediation / replay | Revisit failed lessons; use a new permitted small variant or fresh case as appropriate. | Correct errors and repeat the relevant gate without concealing failures. |
| Project P | Read [project orientation](../Projects/README.md) and the [acceptance criteria](../Projects/project-acceptance-criteria.md). | Both G and I complete; no unresolved safety or essential evidence blocker. |

Case P and fresh mastery case M are later assessments, not additional lab tasks. Their results cannot be inferred from G and I. Optional replay is not an extra curriculum file and does not waive required independent practice.

## 3. Entry requirements and prerequisite check

Review the [module entry guide](../README.md), the prerequisite diagnostic, and your [learning notes](../learning-notes.md). The module entry diagnostic requires at least 12/14, with questions 1, 4, 8 and 11–14 correct, plus preceding module gates or documented targeted remediation. All 15 core lesson competencies should be independently correct (score 2); awareness topics require accurate explanation, not implementation. Delivery of the lesson files does not mean the learner has completed them.

| Lesson | Required readiness for laboratory work | Safe evidence type |
|---|---|---|
| [01 — Files and trees](../01-files-directories-and-directory-trees.md) | Count regular files separately from directories; distinguish logical bytes from allocation. | Tree and inventory; actual observation for chosen case. |
| [02 — Paths](../02-absolute-relative-paths-and-working-directory.md) | Resolve ordinary relative paths under stated assumptions; confirm real working directory before acting. | Paper trace plus safe root confirmation. |
| [03 — Names](../03-file-names-extensions-hidden-files-and-case-sensitivity.md) | Distinguish suffix, signature, validated format; predict case collisions; hidden is not access control. | Paper collision reasoning and known-name inspection. |
| [04 — Metadata](../04-filesystem-metadata-timestamps-and-file-identifiers.md) | Interpret timestamps and logical size; file ID scope and reuse. | Observed fields or supplied alternative; unknown fields U. |
| [05 — Mounts](../05-mount-points-drive-letters-and-filesystem-types.md) | Distinguish volume, filesystem, device and mount; understand capacity limits. | Read-only platform note or supplied mapping. |
| [06 — Links](../06-inodes-hard-links-and-symbolic-links-intuition.md) | Explain hard-link aliasing, dangling symbolic links, independent copies and open-reference lifetime. | Paper diagram; no link creation required. |
| [07 — File access](../07-file-descriptors-handles-and-open-read-write-close.md) | Trace offsets, access modes and resource release. | Paper trace; no low-level descriptor programming. |
| [08 — Permissions](../08-file-permissions-ownership-and-access-control.md) | Interpret owner/group/other, symbolic and octal modes, directory search and ACL caveats. | Read-only inspection or supplied matrix. |
| [09 — Encoding](../09-text-versus-binary-files-and-line-endings.md) | Count UTF-8 bytes, explain LF/CRLF/BOM and binary data. | Byte ledger and text inspection. |
| [10 — Formats](../10-csv-json-yaml-and-plain-text-format-awareness.md) | Interpret fields, types, quotation and restricted schema; distinguish syntax from semantics. | Actual small-file inspection plus supplied invalid cases. |
| [11 — Media](../11-images-audio-and-video-as-digital-data.md) | Calculate image/audio/video sizes; distinguish codec from container. | Calculations; trusted viewer or supplied metadata. |
| [12 — Compression](../12-lossless-lossy-compression-and-archives.md) | Compute ratio and reduction; reject unsafe entries; inspect only a trusted archive. | Paper safety exercise; optional bounded ZIP. |
| [13 — Buffering](../13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) | Draw layers; distinguish library flush and storage synchronization. | Paper model; no forced synchronization experiment. |
| [14 — Recovery](../14-journaling-atomic-renames-and-crash-recovery-intuition.md) | Explain metadata consistency, atomic rename and directory persistence limitations. | Paper interruption timeline; no crash experiment. |
| [15 — Integrity](../15-checksums-integrity-backups-and-restore-verification.md) | Explain trusted hashes and backup limits; verify mutation and separate restore. | Actual baseline, backup, mutation and recovery evidence essential. |

### 3.1 Readiness record (fill yourself)

| Item | Learner entry |
|---|---|
| Prior module readiness / remediation reference | — |
| Module entry diagnostic score and critical answers | — |
| Fifteen lesson competency scores / evidence pointer | — |
| Unresolved prerequisite gaps | — |
| Chosen live route and reason | — |
| Paper fallback topics | — |
| Decision (ready / hold) and justification | — |

If a concept is weak, revisit that lesson and solve a new small example before performing the corresponding action. If the practical environment is unsafe or hash and restore tools are missing, continue only paper-based work and record live gate pending. No requirement to install tools, buy hardware, change accounts or request elevated access.

## 4. Required environment and platform selection

The ordinary desktop/laptop environment is sufficient. Use a normal account with authorization to create a private local learning folder. A file manager, plain-text editor, calculator and a trusted local SHA-256 utility are required for live verification. A suitable built-in media viewer and archive inspection tool are optional. An existing Python 3.10+ interpreter can run the supplied helper; Python programming is not required. No GPU, server, cloud account, network service or specialized storage infrastructure is needed.

### 4.1 Choose one route before beginning

| Route | Use when | Required result | Fallback / limitation |
|---|---|---|---|
| Full canonical, GUI plus approved utility | Nine exact supplied fixtures are available and the file manager can safely inspect the workspace. | Nine expected regular paths; exact canonical size and SHA-256 agreement; actual backup/mutation/restore. | Use paper for optional hidden, mount, link or unsupported media fields. |
| Full canonical, existing Python fixture helper | Trusted Python 3.10+ already exists; preflight passed; can run exact supplied helper in private parent. | Fresh inbox with nine canonical files; organize and independently verify them. | If helper fails, stop and use existing canonical fixtures or reduced route; do not install packages. |
| Reduced live | Full fixtures cannot be produced safely, but an approved text editor and local hash/copy tools are usable. | At least CSV, JSON, YAML and notes; declare actual subset, at least two actual content types, own protected reference if noncanonical; actual mutation and verified restore. | All nine paths and media properties remain required in paper work; no claim that missing files were inspected. |
| Paper only (pending live gate) | Safe local folder, permissions, needed utilities or resources are unavailable. | All applicable supplied reasoning and calculations; actual fields marked U. | Cannot pass the essential live integrity, controlled change and recovery gate. |

A terminal is optional; you do not need to complete a Linux shell course first. The same route may use a GUI for most steps and one approved terminal hash command. Pick one OS-specific route, not all three. An application may have a different working directory from the file manager, so verify the actual context in which an optional command runs.

### 4.2 Mandatory safety: workspace and preflight

Before each case (including any replay), complete every applicable check. If unsure about a link, mount, synchronization status or authorization, stop and use the paper route rather than attempting to prove safety by modifying the system.

- [ ] Back up important work separately before the lab. The lab backup is not that important-data backup.
- [ ] Choose an explicitly authorized, private, locally writable, non-synced parent on a stable filesystem, using the file manager.
- [ ] Do not choose the curriculum directory, an existing project root, a system directory, a shared/production location, a network mount, a confidential dataset folder or a location through a symlink, junction or other reparse point.
- [ ] Confirm the actual location privately, and use a fresh unique case root (`fs10-<unique>`); do not reuse G for I or reuse a failed destination.
- [ ] Verify at least 128 MiB free space on the selected filesystem, no low-disk warning, and enough headroom to retain that amount throughout the case. A reading of exactly 128 MiB does not supply headroom for additional writes.
- [ ] Confirm tools are already available and trusted, including an actual SHA-256 route for live work. Do not install packages, codecs or viewers solely for this lab.
- [ ] Confirm allowed synthetic input, planned names, regular object types, directory boundaries and no link-based destinations.
- [ ] Confirm new, empty destinations at the appropriate step; never accept an overwrite/merge prompt, and never follow an unknown link.
- [ ] Record the route, relevant tool versions, date/timezone, folder alias, space preflight and resource ceilings; redact sensitive details before sharing.
- [ ] Confirm you understand the stop conditions and can use normal cancellation without privileges.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

The ceilings apply to the complete current case, not merely to the dataset directory. Include any optional archive and recovered archive copy in the workspace budget. Keep a running count of created files and logical contents; do not consume the free-space reserve. MiB = 1,048,576 B. The 128 MiB reserve equals 134,217,728 B. The 32 MiB workspace ceiling is 33,554,432 B. These are course constraints, not recommended production capacity or an automatic resource enforcement system.

### 4.3 Prohibited actions and stop conditions

Do not run as root/admin; change permissions, ownership or access policies; mount/unmount, format, resize, repair or inspect raw devices; alter journals or cache policies; clear OS caches; intentionally cause power loss, system crashes, disk failure, out-of-memory events or security incidents. Do not create malicious archives, stress test a device, execute unknown scripts or use untrusted active content, macros or deserializers. Do not use recursive deletion or bulk commands against uncontrolled paths. Do not upload personal or arbitrary files to online format validators or hash services.

For links, the default is paper. If a mentor has supplied a separately confirmed disposable `link-demo` inside the case, Lesson 06 allows optional read-only inspection of the link facts. Do not traverse unknown targets or include links in dataset, archive, backup or restored trees. Optional link demonstrations never require link creation, permissions changes or elevation.

Stop on any ambiguous or external path, unexpected object or file count, security prompt, pre-existing destination, low space, link/reparse uncertainty, unexpected process, unreadable required file or exceeded ceiling. Run only one small foreground operation at a time; cancel normally if an individual command/helper runs beyond 30 s. Do not interrupt the operating system or force power loss. If the system or workspace itself may be affected, preserve safe notes and seek an authorized administrator rather than repairing it yourself. Do not rerun over a partially created folder. Reattempt only after a new safe destination and cause/mitigation are established.

## 5. Safe inspection tools and command context

### 5.1 GUI-first workflow

Use Windows File Explorer Details/Properties, macOS Finder Get Info (Disk Utility view only) or your Linux file manager Properties. Observe extensions and hidden status only where already accessible. Check logical size in bytes, not merely rounded KB or size on disk; note what a label means. Observe available timestamps, permission display and filesystem information. If an OS omits a field, use U with a reason; do not change security or system settings to obtain it. A VM/container may expose a virtual filesystem; do not infer physical disk count or manufacturer from its view.

For known trusted tiny text files, use an installed plain-text viewer/editor in read-only or no-save mode. Do not use spreadsheet evaluation to inspect CSV. Do not load unknown YAML or run executable content. Use installed trusted media property views or player for the supplied tiny media only. Do not install a codec pack if playback is unsupported. Never interpret a thumbnail as proof that every frame is readable.

### 5.2 Optional read-only terminal actions

Use only after the dataset has been organized by the lab. Navigate visually to the new case root and open an ordinary terminal there. Confirm with `pwd` on Linux/macOS or `Get-Location` in PowerShell. These inspection commands assume the current directory is the case root, not `dataset/`, `inbox/`, or the curriculum directory. Replace an example path only with an already confirmed allowed path in the same case. Do not paste a command that you cannot explain. Do not use wildcard or recursive scanning of unrelated paths.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

These commands query information; reading file contents can still affect access-time metadata under some filesystem policies. PowerShell and GUI displays may expose sensitive values; redact output. `Get-Volume` may show unrelated volumes; do not record them and cancel on access error. `df -P` may show mount mapping without filesystem type. `file` reports a heuristic, not a full format validation. `stat -x` is BSD/macOS syntax; it is not the GNU `stat` option. A displayed POSIX mode or an ACL entry alone need not establish effective access. If native tooling differs or a command is unavailable, use the approved GUI or supplied alternative; do not add unsafe flags or elevate.

### 5.3 Actual SHA-256 readiness

Before the live integrity phase, identify the specific local tool and verify that it reports SHA-256, not SHA-1, MD5 or CRC32. On the chosen route, compute each file digest separately for the known exact path. The hash output represents file bytes, including BOM and line endings if present. Record the 64 hexadecimal digits, logical byte count, sanitized relative path, tool/version and date. Case of hexadecimal letters may differ; compare all 64 digits, not a prefix. Path spelling must match exactly.

`baseline.tsv` is the course's three-column ledger; it is not automatically the native input format for a utility such as `sha256sum --check`. Do not feed it into a utility expecting another manifest syntax. Compare each result explicitly. Avoid relying on shell `echo` for known bytes because it may append a newline. A hash copied from a provided table is an expected value, not an actual hash. If you cannot compute a real digest, stop the live integrity gate rather than recording a reference as observed.

## 6. Shared case contract and preparation

G = guided; I = independent; P = assessed project; M = final mastery. G and I use distinct fictional data, fresh inboxes and independent evidence. The six non-media files differ by case; the three shared media are intentionally identical. The two later cases are not part of the laboratory exit gate.

| Case | Purpose | Canonical file count | Logical bytes (S/C/V reference) |
|---|---|---:|---:|
| G | Guided | 9 | 3977 |
| I | Independent | 9 | 3981 |
| P | Project (later) | 9 | 3980 |
| M | Mastery (later) | 9 | 3976 |

```text
fs10-<unique>/                     fresh directory
├── inbox/                         initial nine fixtures
├── dataset/                       copy or move only the listed files here
│   ├── config/config.yaml
│   ├── data/records.csv
│   ├── data/signature.bin
│   ├── data/summary.json
│   ├── docs/notes.txt
│   ├── docs/repeat.txt
│   ├── media/clip.mp4
│   ├── media/tile.png
│   └── media/tone.wav
├── evidence/                      inventory, manifest, calculations, notes
├── mutation/                      separate disposable copy of notes.txt
├── backup/                        separate verified dataset copy or ZIP
└── restored/                      initially absent; new destination for recovery
```

The slash-containing leaves in the supplied tree abbreviate a child directory then a file. For your inventory, expand these into four actual dataset directories (`config`, `data`, `docs`, `media`) and nine regular files. There are no links, hidden files, manifests or unplanned objects in the canonical dataset. All evidence stays outside dataset. `restored/` is initially absent, not a pre-existing directory to overwrite. The case-level paths are illustrative; only your verified private location is actionable. Record safe aliases, never the full home path.

### 6.1 Allowed path and content plan

| Exact relative path from dataset | Expected interpretation | Inspection route |
|---|---|---|
| `config/config.yaml` | Restricted YAML mapping and sequence, UTF-8, LF, no BOM | Trusted plain-text viewer and profile checks |
| `data/records.csv` | Header plus two CSV records, CRLF, UTF-8, no BOM | Plain-text viewer, quoting-aware reasoning |
| `data/signature.bin` | Five custom teaching bytes, not a registered signature | Supplied byte sequence; do not edit as text |
| `data/summary.json` | Compact JSON object, unique names, LF, UTF-8, no BOM | Plain-text viewer and semantic reconciliation |
| `docs/notes.txt` | Case-specific note with `é` and LF | UTF-8 length, safe text inspection |
| `docs/repeat.txt` | 256 repetitions of case letter plus LF | Supplied count and byte length |
| `media/clip.mp4` | Tiny MP4 with H.264 video, no audio | Trusted installed viewer or supplied metadata |
| `media/tile.png` | Tiny RGB PNG raster | Trusted installed viewer or supplied metadata |
| `media/tone.wav` | Tiny PCM WAVE silence | Trusted installed viewer or supplied metadata |

The reduced route must retain at least `data/records.csv`, `data/summary.json`, `config/config.yaml`, `docs/notes.txt`. Declare the actual expected subset before any copy or hash action. Create only the permitted additional files if their exact bytes are safely available. If editor-created bytes differ from the canonical reference, preserve the discrepancy and declare a separate noncanonical baseline with explicit provenance and expected path set. Do not silently relabel the original canonical table. Reduced-route restoration must cover every expected actual file and required directory, not just a conveniently selected file; paper inventory still covers all nine. At least two actual content types and actual format checks are required, even if multimedia is supplied on paper.

### 6.2 Optional original fixture maker (prewritten; Python 3.10+ already installed)

This helper comes from the shared roadmap. It produces the fictional file bytes without network access or external packages. It creates one new unique directory beneath the current private learning parent, one `inbox/` and nine files with exclusive creation. It is not a general-purpose tool for other directories or data. It assumes you have already completed the manual authorization, local-path, nonsync, link, free-space and workspace checks. The script's free-space check is only a minimum check at its start; you are responsible for maintaining headroom and the other ceilings. Do not run it against the curriculum directory, in an untrusted parent, or with elevated rights.

1. Save the following exact code as UTF-8 plain text in a separate learner-owned scratch folder, named `make_fs10_fixture.py`; not in `dataset/` and not in the curriculum. Do not copy the Markdown fence markers into the script. Read the comments to understand the limited action. Base64 values encode fixed tiny media, not executable programs.
2. Choose the case as instructed by the relevant lab. For G keep `CASE = 'G'`; for the later independent lab change only that assignment to `CASE = 'I'` in your scratch copy. Do not change the canonical media, fixture values or path logic.
3. Visually confirm a fresh, authorized local learning parent, distinct from the curriculum. Open a normal terminal there and verify the working directory. The helper creates a unique child of that current directory. If the script is kept in a separate scratch directory, use the confirmed absolute path to that script as the argument, not an arbitrary example location. If it is saved directly in the approved scratch parent, use `python3 make_fs10_fixture.py` on Linux/macOS or `py -3 make_fs10_fixture.py` in Windows PowerShell when the respective trusted launcher is already installed. An already available equivalent Python 3.10+ command is acceptable; no installation needed. The script itself remains outside the generated case.
4. Run once for the chosen case. If there is an error, stop; the helper does not automatically clean up a partially created inbox. Record the error, inspect only the permitted case location, and retry only in a safe fresh case after resolving the blocker.
5. Keep the printed actual location private. Note a safe alias. Verify actual file names, sizes and digests in the relevant lab rather than treating a successful helper printout as proof of integrity. The helper does not create the organized dataset, backup, evidence ledger or restored tree. Those are the laboratory actions you must perform.

```python
# FS10 fixture maker: use only in an explicitly chosen private local folder.
# No downloads, no elevated privileges, no external packages, no overwrite.
import base64, csv, hashlib, io, json, shutil, tempfile, wave
from pathlib import Path

CASE = 'G'  # G = guided; I = independent; P = project; M = mastery
SPECS = {
    'G': ('g01', 'red,blue', 3, 'g02', 'cafe', 5, 'G: café'),
    'I': ('i01', 'north', 4, 'i02', 'south,west', 7, 'I: café'),
    'P': ('p01', 'train,set', 8, 'p02', 'test', 11, 'P: café'),
    'M': ('m01', 'a,b', 2, 'm02', 'holdout', 9, 'M: café'),
}
PNG = 'iVBORw0KGgoAAAANSUhEUgAAAAIAAAACCAIAAAD91JpzAAAAFklEQVR4nGPkEpFjYGBgYmBgYGBgAAAC5gBAXKUgWwAAAABJRU5ErkJggg=='
MP4 = 'AAAAIGZ0eXBpc29tAAACAGlzb21pc28yYXZjMW1wNDEAAAMwbW9vdgAAAGxtdmhkAAAAAAAAAAAAAAAAAAAD6AAAA+gAAQAAAQAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgAAAlt0cmFrAAAAXHRraGQAAAADAAAAAAAAAAAAAAABAAAAAAAAA+gAAAAAAAAAAAAAAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAABAAAAAABAAAAAQAAAAAAAkZWR0cwAAABxlbHN0AAAAAAAAAAEAAAPoAAAAAAABAAAAAAHTbWRpYQAAACBtZGhkAAAAAAAAAAAAAAAAAABAAAAAQABVxAAAAAAALWhkbHIAAAAAAAAAAHZpZGUAAAAAAAAAAAAAAABWaWRlb0hhbmRsZXIAAAABfm1pbmYAAAAUdm1oZAAAAAEAAAAAAAAAAAAAACRkaW5mAAAAHGRyZWYAAAAAAAAAAQAAAAx1cmwgAAAAAQAAAT5zdGJsAAAAvnN0c2QAAAAAAAAAAQAAAK5hdmMxAAAAAAAAAAEAAAAAAAAAAAAAAAAAAAAAABAAEABIAAAASAAAAAAAAAABFUxhdmM2MS4xOS4xMDEgbGlieDI2NAAAAAAAAAAAAAAAGP//AAAANGF2Y0MBZAAK/+EAF2dkAAqs2V7ARAAAAwAEAAADABA8SJZYAQAGaOvjyyLA/fj4AAAAABBwYXNwAAAAAQAAAAEAAAAUYnRydAAAAAAAABa4AAAAAAAAABhzdHRzAAAAAAAAAAEAAAACAAAgAAAAABRzdHNzAAAAAAAAAAEAAAABAAAAHHN0c2MAAAAAAAAAAQAAAAEAAAACAAAAAQAAABxzdHN6AAAAAAAAAAAAAAACAAACywAAAAwAAAAUc3RjbwAAAAAAAAABAAADYAAAAGF1ZHRhAAAAWW1ldGEAAAAAAAAAIWhkbHIAAAAAAAAAAG1kaXJhcHBsAAAAAAAAAAAAAAAALGlsc3QAAAAkqXRvbwAAABxkYXRhAAAAAQAAAABMYXZmNjEuNy4xMDMAAAAIZnJlZQAAAt9tZGF0AAACrQYF//+p3EXpvebZSLeWLNgg2SPu73gyNjQgLSBjb3JlIDE2NCByMzEwOCAzMWUxOWY5IC0gSC4yNjQvTVBFRy00IEFWQyBjb2RlYyAtIENvcHlsZWZ0IDIwMDMtMjAyMyAtIGh0dHA6Ly93d3cudmlkZW9sYW4ub3JnL3gyNjQuaHRtbCAtIG9wdGlvbnM6IGNhYmFjPTEgcmVmPTMgZGVibG9jaz0xOjA6MCBhbmFseXNlPTB4MzoweDExMyBtZT1oZXggc3VibWU9NyBwc3k9MSBwc3lfcmQ9MS4wMDowLjAwIG1peGVkX3JlZj0xIG1lX3JhbmdlPTE2IGNocm9tYV9tZT0xIHRyZWxsaXM9MSA4eDhkY3Q9MSBjcW09MCBkZWFkem9uZT0yMSwxMSBmYXN0X3Bza2lwPTEgY2hyb21hX3FwX29mZnNldD0tMiB0aHJlYWRzPTEgbG9va2FoZWFkX3RocmVhZHM9MSBzbGljZWRfdGhyZWFkcz0wIG5yPTAgZGVjaW1hdGU9MSBpbnRlcmxhY2VkPTAgYmx1cmF5X2NvbXBhdD0wIGNvbnN0cmFpbmVkX2ludHJhPTAgYmZyYW1lcz0zIGJfcHlyYW1pZD0yIGJfYWRhcHQ9MSBiX2JpYXM9MCBkaXJlY3Q9MSB3ZWlnaHRiPTEgb3Blbl9nb3A9MCB3ZWlnaHRwPTIga2V5aW50PTI1MCBrZXlpbnRfbWluPTIgc2NlbmVjdXQ9NDAgaW50cmFfcmVmcmVzaD0wIHJjX2xvb2thaGVhZD00MCByYz1jcmYgbWJ0cmVlPTEgY3JmPTIzLjAgcWNvbXA9MC42MCBxcG1pbj0wIHFwbWF4PTY5IHFwc3RlcD00IGlwX3JhdGlvPTEuNDAgYXE9MToxLjAwAIAAAAAWZYiEABT//uzafgU3DFb59dMhveABgQAAAAhBmiFsQS/+4A=='

def payloads(case):
    a, label_a, n, b, label_b, m, note = SPECS[case]
    buf = io.StringIO(newline='')
    writer = csv.writer(buf, lineterminator='\r\n')
    writer.writerow(['id', 'label', 'count'])
    writer.writerow([a, label_a, n]); writer.writerow([b, label_b, m])
    wav = io.BytesIO()
    with wave.open(wav, 'wb') as w:
        w.setnchannels(1); w.setsampwidth(2); w.setframerate(8000)
        w.writeframes(b'\x00\x00' * 800)  # 0.1 s silence, PCM16
    return {
        'records.csv': buf.getvalue().encode('utf-8'),
        'summary.json': (json.dumps({'case': case, 'rows': 2, 'total': n+m},
                                    separators=(',', ':'))+'\n').encode('utf-8'),
        'config.yaml': (f'case: "{case}"\ncolumns:\n  - id\n  - label\n  - count\nstrict: true\n').encode('utf-8'),
        'notes.txt': (note+'\n').encode('utf-8'),
        'signature.bin': b'\x00\xff\x10\x80'+case.encode('ascii'),
        'tile.png': base64.b64decode(PNG, validate=True),
        'tone.wav': wav.getvalue(),
        'clip.mp4': base64.b64decode(MP4, validate=True),
        'repeat.txt': (case+'\n').encode('ascii')*256,
    }

if __name__ == '__main__':
    parent = Path.cwd().resolve()
    if shutil.disk_usage(parent).free < 128*1024**2:
        raise SystemExit('STOP: insufficient free space')
    data = payloads(CASE)
    if len(data) != 9 or max(map(len, data.values())) > 1024**2 or sum(map(len, data.values())) > 4*1024**2:
        raise SystemExit('STOP: fixture limits')
    sandbox = Path(tempfile.mkdtemp(prefix='fs10-', dir=parent))
    inbox = sandbox/'inbox'; inbox.mkdir()
    for name, value in data.items():
        with (inbox/name).open('xb') as f:
            f.write(value)
    print('New sandbox:', sandbox)  # keep this path private
    print('Case:', CASE, 'files:', len(data), 'bytes:', sum(map(len,data.values())))
```

If no trusted interpreter or canonical mentor-provided fixtures are available, use the reduced route. The actual text reconstruction inputs, canonical manifests and case-specific validation requirements are provided in the roadmap and relevant lab instructions. Do not reconstruct binary/media from guesses, invent missing hash values, or download unrelated replacements. The full-route reference tables are not substitute observations. The original helper includes P and M input definitions for later assessments; do not generate those cases during orientation or use their answers to complete independent tasks.

## 7. Common laboratory architecture and procedure boundaries

The following sequence is a shared overview, not a replacement for the step-by-step lab files. G introduces the guided actions; I repeats them independently with new data and new diagnostic tasks. Predict every expected result first, then observe using the chosen safe tool, and compare without editing a reference to force agreement.

```text
Case-specific trusted inputs -> fresh inbox -> exact planned dataset tree
                                                  |
                           inspect paths, metadata, formats and bytes
                                                  |
                                   verify protected baseline
                                      /                    \
                           separate backup             separate mutation
                                  |                      copy of note
                           verify backup                  |
                                  |                 detect changed digest
                           new restored/dataset          |
                                  |                      |
                       compare entire restored set    recheck originals
                                  \______________________/
                                            |
                              evidence + limits + gate decision
```

| Phase | Goal and action | Why it matters | Evidence / boundary |
|---|---|---|---|
| Plan | Predict directory tree and path resolution before actual organization. | Detect accidental wrong paths and collision risk. | Paper trace, confirmed root; lexical path alone is not proof of actual existence. |
| Organize | Copy allowed inbox files into exact child directories, using new destinations. | Preserve source and build reproducible dataset structure. | Exact tree, counts and logical sizes; no overwrite, no extra objects. |
| Inspect | Query known metadata, access information and format hints; use supplied alternatives where appropriate. | Separate object properties, type hints and real contents. | O/U records and stated platform scope; no permission changes. |
| Validate | Check encoding, restricted CSV/JSON/YAML structure and cross-file totals; calculate media and compression values. | Detect syntactic, structural and semantic errors before use. | Calculations C, actual inspected values O, supplied media properties S. |
| Baseline | Hash each allowed file locally and compare with case reference; protect manifest outside dataset. | Establish an independent expected path/size/byte ledger. | Actual hashes, reference provenance, no false equivalence from length or timestamp. |
| Backup | Copy the verified dataset into `backup/dataset/` in a new destination; verify all files. | Preserve a logical recovery copy before mutation. | Separate verified copy; not an independent hardware failure domain. |
| Mutation | Copy only `dataset/docs/notes.txt` into new `mutation/`; append `!` before final LF on the mutation copy where possible. | Show how a controlled change affects bytes and hash. | Actual mismatch, actual bytes; original and backup reverified. |
| Restore | Copy verified backup to new `restored/dataset/`; compare exact structure, lengths, hashes and selected semantics. | Demonstrate recovery, not just backup creation. | Every expected actual file matches; no missing, extra or unsafe entries. |
| Conclude | Draw persistence diagrams, explain limitations and retain evidence. | Connect correctness to failure models and engineering trade-offs. | No real crash, power interruption or physical recovery claim. |

### 7.1 Protected manifest and recovery decision

Record `evidence/baseline.tsv` (or an equivalent three-column record explicitly identified in the lab report) outside dataset. The manifest uses one row per regular file, sorted by exact relative path from `dataset/`, with exact logical size and SHA-256. Record algorithm and source/version in notes. The tab-separated structure can be represented by a headerless teaching example:

```text
<relative-path> TAB <logical-byte-count> TAB <64-hex-digit-SHA-256>
```

Here `TAB` denotes one actual tab separator, and angle-bracket text is a placeholder, not a valid digest. Do not include a manifest inside the dataset or hash the manifest as one of the expected nine entries. Compare the reference and actual ledgers separately; never overwrite the protected original baseline after mutation or a failed restore. A digest verifies file bytes relative to a trusted expectation, not every metadata property or source authenticity. Maintain exact expected directory structure as a separate check, including expected directories even if no regular file directly occupies one.

An actual restored dataset passes only if all expected regular paths and directories are present, no unexpected objects exist, each expected file has the exact required byte length and matching complete digest, and selected format checks pass. A missing/extra/unreadable file is a failure, even when all other files match. A new restore destination is mandatory. A ZIP exercise, if performed, is additional; it does not replace the required controlled directory-copy restoration.

### 7.2 Optional archive safety

Read Lesson 12 before using any archive utility. Only one trusted self-created ZIP from the exact known fixture may be used. Inspect the complete entry list, types, expected names, declared expanded sizes and new destination *before* extraction. Reject absolute/drive/UNC paths, `..`, duplicate names, case collisions, links/reparse points, special objects, unexpected entries, encryption, nested archives and size/expansion uncertainty. The archive must remain within the §4 limits. Some GUI tools add one outer `dataset/` prefix; explicitly declare and check that exact structure, not an arbitrary path normalization. If a tool cannot establish all necessary facts, do not extract; use the paper exercise and ordinary directory backup/restore instead. The prewritten bounded ZIP helper is in Lesson 12 and the shared roadmap. It is for the known canonical self-created case, not hostile archives or general-purpose extraction.

Record compressed/package logical bytes separately from input logical bytes. Compression ratio uses original/package; percent reduction uses `(original − package)/original × 100%` for positive original bytes. Actual package sizes vary with methods and metadata. No benchmark is required. Do not claim an archive result if only the paper example was solved. Do not create rejected archive examples as real files.

### 7.3 Conceptual tasks only

Use paper for case-collision names, reserved filenames, symlink target and link-count traces, descriptor offsets, symbolic/octal permission calculations, dirty pages, synchronization, journaling, atomic rename and crash scenarios. Do not execute dangerous paths or attempt to force any failure. Ordinary safe copy and read actions do not prove physical durability. The scope is foundational reasoning, not a requirement to implement parsers, codecs, storage engines, backup frameworks or cryptographic functions.

## 8. Mathematical and verification preparation

Use the same notation as the module: B = byte, b = bit; 1 B = 8 bits; KiB = 1024 B; MiB = 1024² B; MB = 1,000,000 B; Mb/s = 1,000,000 bit/s. File sizes in the labs are logical bytes unless explicitly identified otherwise. State units and assumptions before calculations. Do not confuse `O` as original byte count in compression formulas with evidence label O (actual observation).

| Concept | Formula / check | Conditions |
|---|---|---|
| Inventory | `sum of logical sizes` | Sum the declared regular paths; not allocated disk blocks. Distinct object counting is a separate identity question. |
| UTF-8 | `sum of encoded byte lengths` | Include newline bytes and any BOM exactly once. Count code points separately. |
| Permission digit | `4r + 2w + x` with r/w/x each 0 or 1 | One Unix-like permission class at a time; actual ACL and policy may differ. |
| Packed raster | `W × H × C × d / 8` | W,H pixels; C channels; d bits/channel; no padding, metadata, compression or subsampling. |
| Packed PCM | `f_s × C × d × t / 8` | f_s samples/s/channel, C channels, d bits/sample, t seconds; integral frame count and no headers/padding. |
| Raw fixed-rate video | `bytes per frame × frames/s × seconds` | Known raw pixel format and layout, no extra streams/overhead. |
| Encoded payload estimate | `average combined bitrate (bit/s) × seconds / 8` | Explicitly include selected audio/video streams; container overhead additional. |
| Compression | `S = O − C`, `ratio = O/C : 1`, `reduction = (O−C)/O ×100%` | O = original bytes, C = package or compressed bytes; both positive for the ratio. Zero denominators undefined. |
| Hash | SHA-256 → 256 bits = 32 B = 64 hex digits | Compare all digits against trustworthy reference, not displayed text. |
| Recovery coverage | `verified expected files / expected files × 100%` | Coverage is diagnostic; a required extra or missing object or failed semantic check still prevents full pass. |

A simple planning example (C, not a measurement): if four independent logical copies of a 3977 B canonical payload exist (inbox, dataset, backup and restored), they account for `4 × 3977 = 15,908 B`. Add a 10 B mutation and the subtotal becomes 15,918 B. This is well below 32 MiB, but evidence, helpers or optional archive contents also count when in the case; filesystem allocation/overhead and available capacity must still be checked. This calculation is not evidence that the learner has created the copies or that any device has a particular free-space value.

Before each lab, use the relevant lesson examples to recall these formulas. The lab instructions supply case-specific exercises; do not prefill the independent worksheet with guided answers.

## 9. Evidence integrity and recording conventions

| Label | Meaning | Example of correct use |
|---|---|---|
| S | Supplied synthetic input | A provided path tree or hypothetical interruption point. |
| C | Calculated expectation | 256-bit SHA-256 digest has 32 bytes. |
| D | Documented technical fact | File manager reports a documented property label; note the platform and scope. |
| O | Actual learner observation | Your local utility actually printed a digest for the confirmed file; record method and result. |
| I | Inference | A newline difference may explain a length mismatch; investigate before attributing cause. |
| U | Unknown/unavailable | Access time not exposed or hash not yet computed. |
| V | Roadmap-author verification | Supplied canonical length/digest independently checked by author; never your observed value. |

`I` as an evidence label means inference; `I` as a case name means independent case. `C` as an evidence label means calculation; in a compression equation it can mean compressed bytes. `M/A/D` lesson depth notation means mastery/awareness/defer; the D evidence label has a different context. Keep these meanings clear in every worksheet.

### 9.1 Session setup worksheet (blank for learner)

Copy into your private evidence notes, not into dataset. Do not record full usernames, personal path strings, drive/volume identifiers, serial numbers, access rules, network addresses or confidential files. Use safe aliases. If a detail cannot be sanitized safely, record only the relevant generalized description or U.

| Field | Actual entry or U |
|---|---|
| Case G / I; attempt ID | — |
| Date/time and timezone | — |
| OS family/version, or U | — |
| Filesystem type and scope, or U | — |
| Chosen parent and case aliases | — |
| Normal account and explicit authorization confirmed? | — |
| Private local nonsynced folder and no uncertain links? | — |
| Free bytes/MiB before operations; method | — |
| Workspace file/byte plan and reserve | — |
| GUI/text editor and tool versions | — |
| SHA-256 utility and verification method | — |
| Full canonical / reduced / paper route | — |
| Expected path set and reference provenance | — |
| Optional archive/media tooling or U | — |
| Stop conditions reviewed; readiness decision | — |

### 9.2 General evidence ledger

Use [learning-notes.md](../learning-notes.md) for the progress register and reusable ledger. A separate private report can point to these records by alias. For each action, write the expected value before observing, then the actual value and method, compare and state assumptions. One evidence row per relevant result, not an aggregate pass standing in for missing measurements.

| Evidence ID / case / date | Sanitized path / task | Action and tool/version | Expected value + S/C/D/V | Actual value + O/U | Decision | Assumption / inference / remediation |
|---|---|---|---|---|---|---|
| EX-setup (illustration only) | case root | Preflight not attempted | S: retain at least 128 MiB free | U: not observed | Pending | Need actual authorized location and measured free space. |
| — | — | — | — | — | — | — |

Document unsupported properties as U and complete the applicable supplied alternative. Do not populate O with a calculated value even when it is correct. A screenshot is optional supporting evidence only when safe and sanitized; no screenshots of private paths, ownership or unrelated volumes. A screenshot cannot independently replace the full hash, exact inventory or required reasoning. No learner observations are supplied by this orientation file.

### 9.3 Recovery comparison worksheet

| Checkpoint | Required comparison | Learner evidence ID / status |
|---|---|---|
| Source | Expected exact path set, regular types, logical lengths, all actual SHA-256 values | — |
| Baseline | Correct case/subset, provenance, algorithm, reference protected outside dataset | — |
| Backup | Separate verified tree, all actual file lengths and digests match | — |
| Controlled mutation | Only disposable note changes; actual hash mismatch captured | — |
| Protected original and backup | Recheck original note and backup note unchanged | — |
| Restore destination | Fresh path, no overwrite, exact file and directory sets | — |
| Restored bytes | Every expected actual length and SHA-256 matches | — |
| Restored meaning | Selected expected data structures, counts and readable content | — |
| Limitations | Metadata scope, same failure domain, unsupported fields, no crash test | — |

If an optional media field is unavailable, record U and use the supplied properties. If a required path or hash is unavailable, do not mark the restore passed. If the content differs but the record total happens to match, byte-integrity still fails. If hashes match but the directory structure or expected semantic check is wrong, recovery within the required scope still fails.

## 10. Deliverables, assessment and progression gates

G and I each need a distinct evidence package; one report cannot represent two separate runs. The following names are learner evidence suggestions inside the disposable workspace, not additional curriculum files. Follow the exact later lab instructions for required case-specific exercises.

| Deliverable | Required contents |
|---|---|
| Setup and safety record | Chosen route, location alias, bounds, tool versions, safety checks and actual go/hold decision. |
| Case report (`evidence/G-report.md` or equivalent; separate I report) | Case-specific tree and inventory, path trace, metadata/permission/mount note and limitations. |
| Format validation sheet | Restricted syntax, structure, type and semantic comparisons; encoding/newline notes and supplied invalid examples. |
| Calculation worksheet | Byte counts, media and compression calculations, assumptions and units; independent I reasoning. |
| Paper mechanism diagrams | Links/offsets/permissions as assigned, buffered I/O and atomic rename/journal recovery. |
| Protected baseline | Exact sorted relative path/length/SHA-256 ledger and provenance; actual observation evidence separate from reference. |
| Backup/mutation/restore comparisons | Every expected actual file checked; controlled mismatch; originals preserved; separate restore verified. |
| Archive safety record | Rejection reasoning for assigned paper cases; optional actual ZIP inspection/round trip if safe. |
| Troubleshooting and remediation log | Original failure, evidence, limited hypothesis, safe next action, retest and unresolved limitations. |

### 10.1 Competency scoring and critical conditions

| Score | Meaning |
|---:|---|
| 0 | Missing, incorrect or unsafe. |
| 1 | Partially correct or dependent on assistance. |
| 2 | Independently correct and verifiable. |

G is supported practice, not evidence of independent mastery by itself. I requires new reasoning and independent evidence. Do not average away missing critical steps. A required actual hash, mutation or recovery test cannot be waived by paper success; an optional metadata field may be U with the prescribed alternative. A serious safety violation or fabricated measurement blocks advancement until properly addressed and re-evaluated.

### 10.2 Guided gate G

- [ ] Completed preflight and route declaration, correct tree and path reasoning, format and calculation worksheets.
- [ ] Required metadata and permission reasoning correct; unsupported observations labeled U with supplied alternatives.
- [ ] Actual baseline hashes computed and compared; protected reference established.
- [ ] Separate backup verified; mutation-only change produced an actual mismatch; source and backup unchanged.
- [ ] Actual restore into a fresh destination covers every expected actual path, length, digest and selected semantic requirement.
- [ ] Correct archive-safety and durability reasoning; no unsafe actions or false observations; evidence package and limitations documented.

### 10.3 Independent gate I

- [ ] Fresh case I and distinct report; no copied G predictions or measurements.
- [ ] All assigned path, identity, permission, format, byte, media, compression, descriptor and failure reasoning correct independently.
- [ ] Actual baseline, backup, controlled mutation and verified separate restore completed for the declared actual subset.
- [ ] Unsafe archive and mismatched digest correctly rejected; no unsafe modification; protected originals preserved.
- [ ] Observations, unknowns, assumptions, corrected mistakes and final decision recorded; core competency independently scored 2.

If G fails, revisit and remediate before I. If I fails, revisit the specific lesson(s), solve new small variants and repeat necessary practical steps in a fresh permitted case, rather than editing earlier evidence. Keep attempts separate. Do not require rerunning successful work solely to create a better screenshot. Record the failure and corrected reasoning.

### 10.4 Laboratory exit record

| Gate | Required | Learner result |
|---|---|---|
| Entry | Required prerequisite diagnostic and core theory readiness | Pending |
| G | Complete supported lab with actual required integrity/recovery checks | Pending |
| I | Complete independent lab with actual required integrity/recovery checks and correct reasoning | Pending |
| Safety and evidence | No unresolved safety issue, fabricated result or protected-baseline alteration | Pending |
| Exit decision | Pass only when G and I are complete and all essential requirements verified | Pending |

The formative practice bank and later project/mastery gates remain separate module requirements. The module-wide formative gate is at least 38/45 plus correct Q6, Q18, Q24, Q30, Q36, Q39, Q42, Q44 and Q45. The later project requires 24/24 across 12 rubric rows. The final knowledge assessment requires at least 17/20 and all critical items; M1–M8 practical mastery must pass independently. These are not scores awarded by this README. Use the [module overview](../README.md) and [learning notes](../learning-notes.md) to track them; the project criteria and final review are later files. No advancement based solely on elapsed study time.

## 11. Troubleshooting and recovery of the learning workflow

When a check fails, stop the dependent action. Record the actual issue, preserve source and protected reference, form a limited hypothesis and choose the least invasive approved observation. The following are diagnostic starting points, not assertions about what occurred on your machine.

| Symptom | Plausible explanation / safe observation | Safe action and gate effect |
|---|---|---|
| Wrong folder or missing expected file | Wrong working directory, wrong case, file not yet created, copy omitted. | Confirm case alias and actual paths visually. Do not run commands on the calculated example path; hold affected step. |
| Existing destination or overwrite prompt | Reused attempt, wrong nesting level or partial previous run. | Cancel. Leave the existing path untouched; use new permitted attempt after diagnosis. |
| Unknown link/reparse point or unexpected object | Workspace or dataset is outside the trusted contract. | Stop, do not traverse/remove it; use safe paper alternative or fresh trusted workspace. |
| Low space / time exceeds ceiling | Insufficient reserve, wrong payload or tool problem. | Cancel normally; preserve notes, do not clear caches/delete unrelated files. Reassess environment. |
| Metadata omitted or ambiguous | Platform, tool, filesystem or permissions may differ. | Record U and reason; use supplied model, do not elevate or change settings. |
| Permission error / security prompt | Directory/search rights, ACL or other policy can restrict access. | Stop, do not loosen rights. Use approved alternative or mark pending. |
| Text file length differs | Possible LF/CRLF, BOM, encoding or actual byte differences. | Compare known bytes/contract safely; do not resave originals to force a match. |
| CSV/JSON/YAML looks correct but fails profile | Quoting, data type, field count or semantic totals may differ. | Inspect trusted text and stated profile; preserve evidence, do not silently edit baseline. |
| Media cannot be played | Viewer or codec support is uncertain. | Use supplied metadata and label actual field U; do not install codecs. |
| Hash differs despite same length | Bytes differ, wrong reference or wrong path/tool may be involved. | Verify algorithm, case, path and reference; investigate safely, do not claim cause without evidence. |
| Hash output unavailable | Utility missing or unable to read known file. | Use another already approved local route; essential live gate pending if unavailable. |
| ZIP entries or sizes uncertain | Tool cannot establish required safety facts. | Reject extraction, use paper and verified directory-copy restoration. |
| Restored tree differs or digest mismatch | Incomplete copy, incorrect directory level, changed content or wrong source/reference. | Mark fail, preserve source and backup, diagnose, retry only in a new safe permitted destination. |

### 11.1 Cleanup and retention

Close viewers when work is complete; save only sanitized evidence and record the final gate decision. Preserve the protected baseline and backup until all required verification and documentation are complete. The case is disposable, but do not delete the original dataset to simulate disaster. If you later decide to remove a completed case, first verify the exact unique case root visually, confirm it contains no important or unrelated data, ensure required evidence is copied to an approved safe location, and use the normal file manager only for that exact disposable case. Never use recursive deletion commands. If there is any uncertainty, leave it intact. A failed case may contain useful diagnostic evidence: do not clean it automatically or run over it.

## 12. Engineering relevance and next step

The same reasoning appears in data pipelines that validate structured records, model artifact registries that verify checkpoints, document ingestion systems that distinguish format hints from valid contents, and deployment workflows that publish versioned configurations and test recovery. Production systems require stronger isolation, access policy, provenance, automation, failure-domain design and application-level consistency; these are later topics. Here the objective is to acquire the disciplined mental model, not to claim production readiness from a tiny same-machine backup.

Review mistakes after one day and one week. Explain the integrity/recovery architecture without looking at the diagram, redraw the directory tree, and independently repeat a small calculation or path trace. Record remediation in [learning-notes.md](../learning-notes.md).

**Next scheduled laboratory file:** [01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md](01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md).

Read it only after completing the readiness and safety checklist. This orientation is not a learner completion record; all observations and gate decisions remain for the learner to perform and verify.
