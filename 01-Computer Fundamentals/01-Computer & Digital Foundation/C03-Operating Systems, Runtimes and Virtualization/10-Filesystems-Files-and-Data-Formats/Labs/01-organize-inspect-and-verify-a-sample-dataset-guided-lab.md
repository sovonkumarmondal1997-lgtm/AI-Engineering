# Module 10 — Guided laboratory: organize, inspect and verify a sample dataset

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| File | `Labs/01-organize-inspect-and-verify-a-sample-dataset-guided-lab.md` |

**Case:** G (guided). **Recommended focused time:** 2–4 hours, including evidence. This is an estimate for the learner, not a speed target. **Preceding file:** [laboratory orientation](README.md). **Next:** [independent case I](02-independent-practice-and-evidence.md), only after the guided gate passes.

## 1. Purpose, outcomes and entry gate

This laboratory integrates all fifteen theoretical lessons into one realistic but tiny data-handling workflow. You are responsible for a fictional dataset that contains structured records, configuration, text, a custom binary signature and three media assets. A downstream application depends on exact file names, correct record counts and trustworthy bytes. Your task is to prepare the dataset, inspect it without altering the original, preserve a baseline, create a backup, detect a deliberate change in a separate copy, and recover the original dataset into a fresh destination.

The engineering problem is not simply to open files or make copies. A readable file may contain wrong values; a correct sum may coexist with wrong bytes; a matching hash may belong to a wrong path; a successful copy may still be incomplete. Each step therefore has an explicit expectation, action, observation and decision. No code-writing skill is required; use a file manager, a plain-text editor and available local hash tools. The prewritten helper is optional. The case is not real customer data, a security exploit, an OS administration exercise, or a performance benchmark.

By completion, independently demonstrate these core capabilities with guidance available:

- Construct an exact directory tree, confirm working context, resolve ordinary paths and explain naming/hidden-file portability.
- Inspect logical sizes, metadata, file types, permissions, filesystem types and mount or volume information; distinguish unknown fields from observed facts.
- Reason on paper about inodes, aliases, open-file descriptions and permission checks without changing privileges or links.
- Verify encoding, line endings, CSV/JSON/YAML and plain-text semantics; distinguish format hints, syntax and application rules.
- Calculate raw media sizes, rates and compression ratios with units; identify container/codec boundaries and reject unsafe archives.
- Independently hash actual sample files, preserve the protected baseline, verify a separate copy, detect a controlled mutation and restore into a separate empty destination.
- Explain the buffering, journaling, atomicity and durability limitations of the experiment, and document uncertainty honestly.

### 1.1 Readiness before any practical action

Complete all 15 lessons and the module entry gate (at least 12/14 diagnostic answers, questions 1, 4, 8 and 11–14 correct; targeted prerequisite remediation if needed). Use [module README](../README.md), [learning notes](../learning-notes.md), and [lab orientation](README.md). A completed file does not mean you have mastered it. Recall these concepts aloud or on paper; review the linked lesson if you cannot answer.

| Prerequisite checkpoint | What you must explain before starting | Evidence / readiness |
|---|---|---|
| Files and paths | Directory entry, relative path, working directory, absolute path | Pending |
| Representation and storage | 8 bits = 1 B, KiB versus kB, logical versus allocated bytes | Pending |
| OS and access | Process, open reference, ancestor directory search, least privilege | Pending |
| Formats | UTF-8, LF/CRLF, quoting, syntax versus semantics | Pending |
| Media | Pixels, samples, frames, bits/s, raw versus encoded bytes | Pending |
| Reliability | Protected reference, hash mismatch, separate restore, visibility versus durability | Pending |
| Safety | Explain why no permission changes, arbitrary extraction, forced crash or deletion is needed | Pending |

Use one ordinary desktop/laptop with a normal account, a private local nonsynced workspace, file manager, plain-text editor, calculator, available SHA-256 utility, and optional trusted viewer/archive manager. A pre-existing Python 3.10+ interpreter may be used; no installation required. If no approved hash/copy route exists, complete the paper exercises and record the practical gate as pending, not passed. Do not change security settings to force access.

## 2. Safety and evidence contract (mandatory)

Read [orientation sections 4–5](README.md) before proceeding. Choose a private writable parent visually, outside system, synced, shared, network and production locations, existing project roots, and link/reparse-point destinations. The actual experiment must never run in the curriculum folder. Back up important personal work separately. Check at least 128 MiB free using a trusted local properties panel; no low-disk warning. Confirm the path and that the selected parent is not a known link. Stop if scope cannot be verified. Create one fresh case directory with a unique `fs10-` suffix; only this folder is writable for the lab, other than the separate trusted helper scratch file. Do not run commands as root/administrator; no ownership/permission change, mount/unmount, raw-device access, formatting, repair, cache clearing, crash, power interruption, stress test or recursive deletion. Do not open unknown media or active-content documents, install codecs, or send files to online validators. Stop on unexpected objects, links, overwrites, access prompts, insufficient space or a task exceeding limits. Cancel normally; preserve notes, don't repair the system.

| Limit | Required ceiling per case |
|---|---|
| Dataset | Exactly the allowed manifest paths, nine regular files; each ≤1 MiB, total ≤4 MiB; canonical fixtures much smaller. |
| Workspace | At most 32 MiB logical contents across inbox, dataset, backup, restore, manifest, mutation and evidence; no more than 100 created files; leave 128 MiB available. |
| Archive | One trusted self-created ZIP, ≤4 MiB compressed, ≤4 MiB declared total uncompressed, ≤9 regular file entries (plus at most 10 explicitly expected directory entries); no encryption, links or nested archives. |
| Extraction | Only into empty new destination; inspect full list, exact allowed names and sizes, no absolute or drive/UNC paths, no `..`, duplicates/case collisions, links or suspicious entries; abort on uncertainty. |
| CPU/time/memory | One small foreground operation at a time, no parallel workers or loops over unknown data, no benchmark; stop if a command/helper runs beyond 30 s (normal cancellation only), no intentional memory allocation beyond sample/tool requirements, no stress testing. Interpreter and GUI overhead platform-dependent; optional script processes under 4 MiB of payload, not a hard OS memory limit. |
| Evidence | Sanitize usernames, home paths, volume IDs, access rules, hardware/serial IDs; record only aliases and synthetic content. Do not upload arbitrary files to online validators. |

All ceilings apply to the whole case, not just one operation. Count planned evidence/helper/backup/restore/optional ZIP files against the maximum; the nine canonical input files are tiny but the limit still matters. Do not generate arbitrary data to approach a ceiling. Use one foreground operation; cancel if it exceeds 30 seconds. Do not follow unknown links or junctions, even in a folder that looks harmless. Recheck preflight before new copy, extraction or restore. Any unexpected file or existing destination means stop; never delete a mystery file just to satisfy the inventory. No destructive demonstrations.

### 2.1 Choose and declare your route

| Route | Required actual work | Paper or documented alternative |
|---|---|---|
| Full canonical (trusted supplied fixtures or original optional helper) | All nine regular files, exact canonical sizes and hashes, actual backup, mutation and restore | Unsupported media playback, hidden state, ACL, link ID, mount details may be U with supplied reasoning |
| Reduced live (approved plain-text editor plus hash/copy tool) | At least CSV, JSON, YAML and notes; at least two actual content types, actual mutation mismatch, actual separate-destination restore; declare exact subset | All nine canonical paths, raw media and archive safety reasoning still required on paper |
| No safe live environment or hash/copy tool | None until blocker resolved | Complete paper phases; live integrity and restore remain pending |

For reduced route, manually reconstruct the four known text fixtures from section 5, with the specified encoding and line endings if possible. If editor bytes differ, state this explicitly, capture your own observed reference before mutation, and compare later copies to that protected reference. The canonical table remains unmodified and the route must not be called canonical if bytes or paths differ. Use no invented media hashes or observations. An unexpected mismatch in a declared full route is a failure to investigate, not a reason to quietly rename it a reduced route.

### 2.2 Evidence labels and preflight record

S = supplied synthetic input; C = calculated expectation; D = documented behavior; O = actual learner observation; I = inference/hypothesis; U = unknown/unavailable; V = author verification, not your observation. The letter I here means evidence inference; Case I later is independent practice. Every row containing an actual result must specify tool/method, date/timezone and scope or a reference to the session record. Use consistent timezones; redact home paths, usernames, group identities, drive/volume serials, device IDs, account SIDs, permissions for unrelated objects, and other personal data. Use a stable private alias instead of real absolute paths. A report with only expected values is not completed evidence. The blank tables below are templates, not observations.

| Preflight field | Learner entry |
|---|---|
| Case / route (full, reduced, pending) | G / ___ |
| Date, timezone and OS/version | ___ |
| Private case alias; actual path checked visually? | ___ |
| Local/nonsynced/owned, no link or existing destination? | ___ |
| Available bytes or MiB (method and units) | ___ |
| File manager / editor / hash tool and versions if available | ___ |
| Optional archive or media tool; otherwise U | ___ |
| Expected subset, count, logical byte bound | ___ |
| Planned number of files, workspace size below ceiling? | ___ |
| Safety decision and stop conditions understood? | ___ |

## 3. Phase 1 — setup, directory organization and namespace

**Purpose:** establish a known input set and a stable relative-path base before any inspection or copying. Complete the predictions before viewing the reference answer table at the end.

### 3.1 Obtain the fresh Case G inbox

1. In the verified learning parent, create a new unique `fs10-` folder with an `inbox/` child if using trusted supplied fixtures or the reduced manual route. Avoid ambiguous names and all existing destinations. For the prewritten helper route, do not create a case yourself: use the exact fixture maker in [orientation §6.2](README.md), set `CASE = 'G'`, save the script in the separate private scratch location, verify the parent and run using the already available Python launcher. The helper creates the fresh folder and writes nine files exclusively. Do not run it in the curriculum folder or copy its code fences into the script. Do not download anything. If no interpreter, use GUI or reduced route.
2. Inspect the `inbox/` with a file manager. Confirm the expected files are ordinary regular files; no links, hidden extras or unfamiliar entries. For reduced route, declare the four (or more) actual approved fixtures. A paper media example is not an actual file.
3. Keep inbox unmodified. Draw the expected tree by hand first, then create `dataset/`, exactly its four required child directories for full route, and separate `evidence/`. On reduced route use only necessary actual directories, record the subset explicitly and draw the full canonical tree on paper.
4. Copy each approved file from inbox to its intended path. Copy, do not cut; no overwrite. Select each name exactly, verify destination is new and visually correct. Copying is not backup verification yet. Count regular files and directory names, and inspect exact logical sizes. Record a mismatch immediately; do not fix the original.

```text
fs10-<unique>/
├── inbox/                         original fixtures; keep unchanged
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
├── evidence/                      outside dataset
├── backup/                        initially absent
├── mutation/                      initially absent
└── restored/                      initially absent
```

The diagram shows the eventual case layout, not permission to create all destinations now. `backup`, `mutation` and `restored` must remain absent until their phase. There are four immediate child directories of `dataset` and nine regular file entries. `dataset` is itself not one of its child directories. Evidence, inbox and future backup/restoration files are outside the dataset inventory. The expected canonical logical payload is the sum of the nine files, not disk allocation or the whole case size. The exact original reference follows. It is a protected teaching expectation (S/C/V), not the output of your own tool.

### 3.2 Canonical Case G manifest (reference only)

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `config/config.yaml` | 59 | `0ecc68827028b29c67d6195eafc485d93ec5071a9861cb7f977ae3857933eff4` |
| `data/records.csv` | 46 | `6f3e3a4cc5a0ddcb5c13cd9c750bff74c39379f18b77da1a07d6b4d2dcb4ac62` |
| `data/signature.bin` | 5 | `55dac8f61b77db2a7a173a21f64e21f65029cfbabbe89c61fc0dc23d1be77fd4` |
| `data/summary.json` | 32 | `049b9f358f19c89a3db91c0b54fc112ab635527ad68eec94810b27101f67bdf3` |
| `docs/notes.txt` | 9 | `6c8299228b226a5de4a96cb55ec1401f7cce58cb409a024cc4158dd11c6c8868` |
| `docs/repeat.txt` | 512 | `b0c72b007622e7241502ed7e2fcdfdb812b17ec6028d977c30519e40ef46fdfd` |
| `media/clip.mp4` | 1591 | `4d9775fe3b5f265be149321209075aee3d61eca9be580ca498ae808515936420` |
| `media/tile.png` | 79 | `391bd6997c169f75e81c06d47031e13c1ee5df527107c044c6689086edee5776` |
| `media/tone.wav` | 1644 | `c726d333dd159a31423f3480dbb1c5c4a9dfcd30efe1f7e12ade390dc92e8908` |

Compute the total yourself: 59 + 46 + 5 + 32 + 9 + 512 + 1591 + 79 + 1644 = 3977 B. Dividing by 1024 gives approximately 3.884 KiB; the exact byte total is the reference. Directory and metadata storage, allocation granularity, sparse/compressed/shared extents and other workspace contents are not included. A matching sum cannot prove every entry is present or correct. First check the path set, then sizes, then hashes in Phase 5. Sort paths lexicographically as shown, compare spelling exactly and hexadecimal digest case-insensitively. Never replace this table with your own observation.

| Relative path | Expected B (S) | Observed B (O/U) | Regular file confirmed? | Size/path decision |
|---|---:|---|---|---|
| `config/config.yaml` | 59 | ___ | ___ | ___ |
| `data/records.csv` | 46 | ___ | ___ | ___ |
| `data/signature.bin` | 5 | ___ | ___ | ___ |
| `data/summary.json` | 32 | ___ | ___ | ___ |
| `docs/notes.txt` | 9 | ___ | ___ | ___ |
| `docs/repeat.txt` | 512 | ___ | ___ | ___ |
| `media/clip.mp4` | 1591 | ___ | ___ | ___ |
| `media/tile.png` | 79 | ___ | ___ | ___ |
| `media/tone.wav` | 1644 | ___ | ___ | ___ |
| Total actual subset | Declare | ___ | — | ___ |

Unexpected paths: ___; missing paths: ___; actual subset and directory count: ___; exact observed total bytes: ___; method: ___; canonical or reduced decision: ___. Use actual byte fields, not rounded KB displays. If file manager cannot show precise size, use supported `stat` or `Get-Item`; if unavailable, record U and find a safe approved method before the required verification gate.

### 3.3 Working directory and paper paths

Confirm the real case path privately in the file manager. If using terminal, open it from the verified case root and check `pwd` (Linux/macOS) or `Get-Location` (PowerShell). A terminal's current folder may differ from the GUI view; do not assume. In your report use illustrative alias `/CASE-G/dataset` or `C:\CASE-G\dataset`; these are NOT actual locations or runnable instructions. For paper tracing assume ordinary directories, no links/mount changes, known case root and appropriate search rights. Start at `dataset/data` relative to case root. For each path, write start, components, normalized result, whether planned to exist now, and actual verification method (if applicable).

| Input path | Trace (predict) | Result relative to case root | Exists now? (separate check) |
|---|---|---|---|
| `records.csv` | ___ | ___ | ___ |
| `../config/config.yaml` | ___ | ___ | ___ |
| `../media/tone.wav` | ___ | ___ | ___ |
| `../../evidence/baseline.tsv` | ___ | ___ | ___ |

Check the first three against your actual intended subset only. The fourth may be absent before Phase 5; a syntactically valid resolved path does not establish existence, access or safe containment. Compare paper absolute paths by prefixing the case alias. Do not execute a path calculated only on paper. For Windows `C:records.csv`, a drive-relative form, cannot resolve uniquely without drive-specific working-directory context. `C:\records.csv` is rooted and drive-qualified; `\records.csv` needs current drive context. On Unix, `/lab/link/../x` may resolve differently from lexical `/lab/x` if `/lab/link` refers elsewhere; do not traverse a real unknown link. See [lesson 02](../02-absolute-relative-paths-and-working-directory.md).

### 3.4 Name, extension, hidden and case checks

In the known dataset, inspect whether full extensions are displayed; if unavailable, record U, use the known fixture names, and do not change security policy. Record the suffix and expected role for `records.csv`, `signature.bin`, `tile.png`, `clip.mp4` and `notes.txt`. Extension is a type hint, not proof. On paper compare `Records.csv` and `records.csv`: distinct in case-sensitive lookup, may collide or resolve to the same name under case-insensitive lookup even if original spelling is preserved. Do not create variants. A dot prefix such as `.notes` may be hidden in Unix-like tools, while Windows may use a separate hidden attribute; neither is authorization. Report actual platform behavior only when documented or observed safely; do not infer it from OS name. Keep names ASCII lower-case as supplied. A case-folding or normalization ambiguity is a stop condition, not a test to execute.

**Checkpoint 1:** correct tree, complete inventory or declared subset, actual path confirmed, all four paper paths correct, and no unexpected objects or safety violations. If not, pause practical copying until resolved.

## 4. Phase 2 — metadata, filesystem, links and access

**Purpose:** distinguish information about a file from its contents and distinguish a name from an object. Inspect without changing any permission, ownership, attribute, volume, or file data.

### 4.1 Platform-specific read-only inspection

Choose your GUI first: Windows File Explorer Properties/Security (view only), macOS Finder Get Info and Disk Utility view only, Linux file manager Properties. Inspect only `dataset/data/records.csv` and `dataset/media/tile.png` if present. Record exact logical size, type hint, timestamps and their labels, basic permission/ACL display, file ID and link count only if exposed. If unsupported, mark U. For a reduced route, `tile.png` remains a supplied example, not O. A GUI may round values; preserve the displayed unit and use an exact size field if available. Never click Edit in security, change permissions, mount, erase or repair. If denied, stop and record.

Optional terminal tools are for already installed utilities, in a normal terminal verified at actual case root. No commands against example aliases or the course folder. Run only a known present fixture. The following table is the shared approved tool selection; do not run all commands on all OSs. Each command is optional, except actual hash evidence via some safe route is required. `Get-Volume` may show unrelated volumes; record only the relevant anonymized value and cancel on access error. On macOS `df -P` shows mount mapping, not necessarily filesystem type. `stat -x` is macOS/BSD syntax; GNU `stat` differs. `file` uses heuristics. Reading may affect access times; no promise of unchanged metadata.

| Goal | Linux (GNU utilities, when installed) | macOS (BSD utilities) | Windows (PowerShell) |
|---|---|---|---|
| Names and basic modes | `ls -la dataset` | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Selected metadata | `stat dataset/data/records.csv` | `stat -x dataset/data/records.csv` | `Get-Item -LiteralPath 'dataset/data/records.csv'` |
| Filesystem type | `findmnt -T dataset -o FSTYPE,TARGET` | `df -P dataset` (mount mapping, not always type); use Disk Utility view for type | `Get-Volume` (optional, inspect only; cancel on access error) |
| Hash known file | `sha256sum dataset/data/records.csv` | `shasum -a 256 dataset/data/records.csv` | `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256` |
| File type hint | `file dataset/media/tile.png` | `file dataset/media/tile.png` | Properties + known byte signature (not extension alone) |
| Permissions | `ls -ld dataset dataset/data/records.csv` | `ls -ld dataset dataset/data/records.csv` | `Get-Acl -LiteralPath 'dataset/data/records.csv'` (read only; sanitize output) |

| Observation field | CSV actual value / O or U | PNG actual value / O or U | Meaning, source or limitation |
|---|---|---|---|
| Relative path and regular-file type | ___ | ___ | Type hint separate from byte validation |
| Exact logical bytes | ___ | ___ | Payload length, not allocated storage |
| Allocated size, units (if exposed) | ___ | ___ | Do not assume equals length |
| Modification time and timezone | ___ | ___ | Usually content modification |
| Access time and timezone | ___ | ___ | Policy can delay/suppress updates |
| Status-change time (Unix ctime if exposed) | ___ | ___ | Not creation time |
| Creation/birth time if exposed | ___ | ___ | Platform dependent |
| Basic mode or ACL indication | ___ | ___ | Not effective permissions alone |
| File ID and link count if exposed | ___ | ___ | Sanitize identifiers; scoped to filesystem/time |
| Tool and method | ___ | ___ | Include version if available |

If fields unavailable, do not fabricate numbers. On paper use Lesson 04's supplied same-filesystem D1 example: `data/a.txt` ID 42, size 9 B, link count 2; `docs/a-alias.txt` ID 42, size 9 B, link count 2; `data/a-copy.txt` ID 77, size 9 B, link count 1. Sum name lengths = 27 B; two distinct objects contribute 18 B logical payload; physical allocation unknown. Equal timestamps and size do not prove equality; Unix ctime is status-change time, not necessarily creation. IDs are not globally unique forever; device/filesystem scope and lifetime matter. Consult [lesson 04](../04-filesystem-metadata-timestamps-and-file-identifiers.md).

### 4.2 Filesystem and mount/drive mapping

Observe the filesystem holding your actual sandbox with the chosen safe tool. Record filesystem type if known, mount path or drive alias, volume context, available space, and tool. Do not list or publish unrelated devices, infer physical hardware from letter count, or change mounts. If a container/VM exposes overlay or a virtual filesystem, record that scope; physical disk identity remains U. If no tool, use the supplied lesson 05 paper model: one disk A with NTFS volumes A1 and A2 exposed as `C:\` and `D:\`; a separate Linux example disk B, ext4 volume B1 mounted at `/data` under `/`. These are different illustrative systems. Two letters need not mean two physical disks. A filesystem may occupy a logical volume or partition; mount is a namespace attachment, not the device itself. FAT32 conventional maximum file length = 2^32 − 1 = 4,294,967,295 B, one byte below 4 GiB; no real large file needed. See [lesson 05](../05-mount-points-drive-letters-and-filesystem-types.md).

| Scope | Observation or supplied value | Evidence class | Limitation |
|---|---|---|---|
| Filesystem type | ___ | ___ | ___ |
| Mount/volume alias | ___ | ___ | ___ |
| Available storage and unit | ___ | ___ | ___ |
| Physical disk relationship | ___ | ___ | ___ |

### 4.3 Inode and open-reference paper trace (no link creation or unlink)

Read [lesson 06](../06-inodes-hard-links-and-symbolic-links-intuition.md) and [lesson 07](../07-file-descriptors-handles-and-open-read-write-close.md). In a supplied local Unix-like model `a` and `b` refer to inode 42, `s` is a symbolic link with its own identity pointing to path `a`; `c` is a separate independent copy (inode 77). A link count counts hard names, not readers. A relative symlink target is interpreted from the link's containing directory. No actual link creation, deletion, or unknown target traversal is needed.

```text
name a ─┐
        ├─> inode 42 (link count 2) -> byte data
name b ─┘
name s -> symlink inode 99 -> path "a" -> lookup a -> inode 42
name c -> inode 77 -> independent byte copy (same initial contents possible)
```

Predict the five states: initial a,b,s; rename a to d; remove b; open d then remove d; close final open reference. Record hard names, nlink, symlink resolution and lifetime. Answer later: (a,b / 2 / yes), (d,b / 2 / no), (d / 1 / no), (none / 0 / no, open reference may keep alive), (none / 0 / no, eligible for reclamation). These are conceptual states under ordinary POSIX-like assumptions, not Windows deletion rules. Hard links share mutation and do not make independent backups; a symlink stores a path and can dangle; ordinary independent copy has a distinct logical object, though physical storage may be shared by implementation.

Next simulate binary file `ABCDE`, two independent opens X and Y, both initially offset 0. A duplicate FD of X shares X's offset. Use cards to mark positions 0–5, where 5 is EOF. Record output, bytes read and positions for read 2 from X, read 1 from Y, seek X absolute 4, read 4 from X, read again. Answer key in §8. A file descriptor is process-scoped, not inode ID; Windows HANDLE has related but different sharing/access semantics. Close frees a reference but does not prove durability. No system-call coding or probing other processes.

### 4.4 Permission reasoning and least privilege

Use [lesson 08](../08-file-permissions-ownership-and-access-control.md). Under simple Unix discretionary mode model (no extra ACL/policy/privileged override, ancestors searchable), r=4, w=2, x=1. Binary bits 100, 010, 001 combine per class; do not sum across classes. `0640` regular file → `-rw-r-----` (owner read/write, group read only, others none). `0750` directory → `drwxr-x---` (owner list/create/search subject to other checks, group list/search, others none). Directory r lists names, x searches/traverses known names, w changes entries with required search and other policies; file x concerns execution under applicable format/policy. Removal of a name depends on containing directory and other rules, not simply file's w bit. Windows ACL/DACL is not Unix mode bits; view only, no Edit. Owner is not universally authorized for every operation. Hidden status is not access control. Explain why adding broad access is not a fix for a missing path or invalid format.

| Paper scenario | Predict allow/deny under simple model | Why |
|---|---|---|
| File 0640, owner writes | ___ | ___ |
| File 0640, group non-owner reads | ___ | ___ |
| File 0640, group non-owner writes | ___ | ___ |
| Directory 0750, group non-owner lists and searches | ___ | ___ |
| Directory 0750, group non-owner creates a name | ___ | ___ |

**Checkpoint 2:** record observed metadata or explicitly U and supplied reasoning; filesystem mapping or supplied alternative; correct link, offset and permission traces. No permission or system change. A metadata observation cannot replace byte checks.

## 5. Phase 3 — data formats, encoding and byte validation

**Purpose:** establish that the data's interpreted values satisfy the restricted Case G contract as well as matching byte expectations. Use only a trusted plain-text viewer/editor in read-only/no-save mode. Do not auto-open CSV in spreadsheets, enable macros, load unknown YAML or run embedded content. File signatures are hints; do not infer format solely from suffix. Avoid opening binary files as editable text. See [lesson 09](../09-text-versus-binary-files-and-line-endings.md) and [lesson 10](../10-csv-json-yaml-and-plain-text-format-awareness.md).

### 5.1 Reconstruct and inspect canonical text examples

The rendered blocks show text, not actual stored newline bytes. The precise contract is UTF-8, no BOM, with CRLF on every CSV physical line including final row; other text examples use LF including final newline. On a reduced route, create only these known files in the fresh inbox, verify editor settings and record any differences; never alter a canonical input in place to match expectations.

`data/records.csv` (46 B, CRLF):

```csv
id,label,count
g01,"red,blue",3
g02,cafe,5
```

Count: header 14 ASCII bytes plus CRLF = 16; first record 16 ASCII bytes plus CRLF = 18; second record 10 ASCII bytes plus CRLF = 12; total 46. A quoted comma is part of one field. `g01,"red,blue",3` has three fields, not four. Record count excludes header. IDs nonempty unique, labels nonempty, count tokens canonical nonnegative base-10 integers with ASCII digits only, no sign, no leading zero except `0`.

`data/summary.json` (32 B, compact representation + one LF):

```json
{"case":"G","rows":2,"total":8}
```

Check exactly the three unique property names, string case G, integer rows 2, integer total 8. Reject nonfinite numbers, Boolean-as-integer and duplicate names in this teaching profile. A wrong total of 7 is syntactically valid JSON but violates the cross-file semantic rule. A trailing comma is invalid strict JSON. Whitespace or line endings may change bytes while leaving parsed values the same; byte validation is separate. Do not rely on default permissive parsers for arbitrary strict inputs.

`config/config.yaml` (59 B, LF after each line):

```yaml
case: "G"
columns:
  - id
  - label
  - count
strict: true
```

Check exactly these keys, case string G, ordered three-element columns sequence matching CSV header, strict Boolean true (not quoted string `"true"`). Spaces for indentation; no tags, aliases or advanced construction. Equivalent YAML with an inline list may be semantically correct but noncanonical bytes. Parser schema/version differences exist; this is not a universal YAML validator. Manual comparison is sufficient for this restricted trusted fixture, not a proof of arbitrary YAML conformance.

`docs/notes.txt` (9 B): literal `G: café` then LF. `docs/repeat.txt` (512 B): exactly 256 repetitions of ASCII `G` followed by LF. Do not paste Markdown fences or literal backslash-n into the file. Do not create repeat file manually unless feasible; reduced route requires only the four core text fixtures. Do not substitute a file with wrong content just to achieve size.

### 5.2 Byte worksheet

The notes contain `47 3A 20 63 61 66 C3 A9 0A`. Count code points: G, colon, space, c, a, f, é, LF = 8; UTF-8 é uses 2 bytes, so 9 B. With CRLF, 10 B; UTF-8 BOM `EF BB BF` would add 3 B. `data/signature.bin` contains exactly `00 FF 10 80 47` (5 B). `FF` is not a valid UTF-8 byte; do not decode/resave as text. The final byte is ASCII G, hex 47; custom educational signature, not a registered file format. PNG signature `89 50 4E 47 0D 0A 1A 0A` is a type hint, not full validation; WAV is supplied RIFF/WAVE PCM, MP4 is a supplied container/codec combination. Mark actual encoding/line-ending visibility U if tool doesn't display it; use supplied exact bytes for arithmetic and actual hash later for byte comparison. If full-route sizes differ, investigate editor BOM/newlines, copy source or missing data without rewriting reference. Hash mismatch is evidence of nonmatching digests, not a diagnosis of hardware corruption.

| File or feature | Expected (S/C) | Observed (O/U), method | Decision and evidence class |
|---|---|---|---|
| CSV header, two records, quoted label | `id,label,count`; `red,blue` one field | ___ | ___ |
| CSV counts and sum | 3, 5, sum 8 | ___ | ___ |
| JSON case, rows, total | G, integer 2, integer 8 | ___ | ___ |
| YAML case, columns, strict | G, ordered names, Boolean true | ___ | ___ |
| Notes content, encoding and length | UTF-8 LF, 9 B | ___ | ___ |
| Repeat file | 256 lines, 512 B | ___ | ___ |
| Binary signature | supplied 5 bytes, invalid UTF-8 | ___ | ___ |
| CSV/JSON/YAML/notes newline profile | CRLF/LF/LF/LF | ___ | ___ |

### 5.3 Diagnostic reasoning (paper only)

Classify each example before reading answer: `g01,red,blue,3` (four fields, wrong schema); `g01,"red,blue,3` (unclosed quote, reject teaching dialect); JSON total 7 (semantic failure); JSON trailing comma (syntax failure); YAML strict `"true"` (string, profile failure); correct values but BOM/LF changed (possibly semantic match, canonical byte failure). A syntax check cannot establish exact bytes or application correctness. Never test malformed data by opening it in an active spreadsheet or loading arbitrary tags. Do not repair originals. Record cause as inference unless exact bytes and method substantiate it.

**Checkpoint 3:** all required path/format examples, two CSV data records and sum 8, JSON and YAML contract correct, byte counts and labels correct. Canonical mismatches remain open until resolved safely; reduced route records its own pre-mutation reference and limitations. Unsupported optional display may be U with correct supplied reasoning.

## 6. Phase 4 — media properties and optional compression

**Purpose:** compare decoded data and encoded file representations, estimate capacity, and understand package safety. Trusted installed local viewer or properties only for known tiny assets. Do not install codec packs or infer decoded values from extension/thumbnail alone. Stop on unexpected playback or access request. If unavailable use supplied fields with S, not fabricated observations. See [lesson 11](../11-images-audio-and-video-as-digital-data.md) and [lesson 12](../12-lossless-lossy-compression-and-archives.md).

| Common asset | Supplied properties verified by author | Observation target (not guaranteed display) |
|---|---|---|
| `tile.png` | PNG, 2×2 raster, 8-bit RGB per channel (three channels), 12 raw pixel bytes, 79 encoded bytes; PNG 8-byte signature `89 50 4E 47 0D 0A 1A 0A` | Dimensions, file bytes, type hint; inspect with trusted built-in viewer |
| `tone.wav` | PCM little-endian 16-bit signed, mono, 8000 samples/s, 800 frames, 0.1 s silence, 1600 sample bytes, 1644 total bytes for supplied header; RIFF/WAVE | Duration, channel count and rate if exposed; silence is intentional |
| `clip.mp4` | MP4, H.264, 16×16, YUV 4:2:0 8-bit, 2 fps, two frames, 1 s, no audio, 1591 encoded file bytes | Video properties and codec if supported, otherwise use supplied fields; no codecs to install |

### 6.1 Required media calculations

For a tightly packed raster with width W, height H, C channels and d bits/sample, raw bytes = W × H × C × d / 8. No row padding, headers, alignment, subsampling or compression unless specified. G PNG has 2 × 2 × 3 × 8 / 8 = 12 B raw; encoded 79 B, difference 67 B, not a universal compression cost. Practice 640 × 480 RGB8: 307,200 pixels × 3 B = **921,600 B** = 900 KiB. A vector image describes geometry, not necessarily a fixed pixel grid. Do not confuse resolution and encoded size.

For constant-rate packed PCM with sample rate f_s samples/s/channel, C channels, depth d bits/sample and t seconds, frames = f_s × t, bit rate = f_s × C × d, payload bytes = f_s × t × C × d / 8. G WAV: 8000 × 0.1 = 800 frames, 800 × 2 = **1600 B** samples; encoded 1644 B, 44 B header for this file (not universal WAVE header length). Practice 8 kHz mono PCM16 for 1 s: 8000 frames, 128,000 bit/s, **16,000 B** payload; no headers. Silence is intentional. Audio frame means one sample per channel. WAV container may carry different encodings; FLAC lossless and typical MP3 lossy.

For G MP4, decoded 16 × 16 YUV420 planar 8-bit, even dimensions, no padding: Y = 256 samples, U = 64, V = 64, 384 B per frame. 2 fps × 1 s = 2 frames; 384 × 2 = **768 B** raw. Actual encoded file is 1591 B; encoded bytes can exceed small raw payloads due to headers and stream overhead. MP4 is container, H.264 codec; not all MP4 have H.264. No audio here. For an extra encoded rate exercise, assume 2 Mb/s average video-only for 8 s, no overhead: 2,000,000 bit/s × 8 s / 8 = 2,000,000 B. Rates use decimal bits/s. Variable bitrate depends on interval; decoded runtime tensors depend on shape/dtype/batch rather than file length.

| Asset | Expected raw B (C) | Expected encoded B (S) | Actual encoded B / tool | Actual dimensions/rate/codec if shown | Decision |
|---|---:|---:|---|---|---|
| PNG | 12 | 79 | ___ | ___ | ___ |
| WAV | 1600 | 1644 | ___ | ___ | ___ |
| MP4 | 768 | 1591 | ___ | ___ | ___ |

Write whether each field is O, U, S or C. Do not assert that viewing one frame validates whole media or a same-size file matches original. Later hashes verify bytes; selected readability checks test functional interpretation only.

### 6.2 Archive theory and safe decision

Compression may be lossless (exact input after correct decode) or lossy (information approximated/discarded). An archive bundles paths/entries and metadata, optionally compressing. ZIP may store or compress individual entries; TAR is an archive, usually uncompressed by itself; GZIP is a compressed stream; TAR.GZ combines both. A copy of a lossy file does not itself cause generation loss. File size can increase because already encoded data has little exploitable redundancy and overhead matters. No fixed expected ratio for G.

Choose paper or optional actual archive. Paper example O=4096 B, C=1200 B: savings = O − C = 2896 B; ratio O/C = 3.4133:1 approximately; reduction (O−C)/O × 100 = 70.703125%; compressed fraction C/O ×100 = 29.296875%. Here O is original byte count variable, not evidence label O. If package C > O, negative savings means expansion. Do not compare allocated storage with logical archive size. At zero original bytes, percentage denominator undefined. In actual test calculate using measured values, not this supplied example.

| Paper-only candidate entry or property | Safe action |
|---|---|
| `../outside.txt` | Reject traversal |
| `/tmp/x` | Reject absolute path |
| `C:\x` or UNC | Reject drive/absolute/network name |
| Duplicate `data/records.csv` | Reject ambiguous overwrite |
| Symlink, junction, special entry | Reject non-regular payload |
| Case collision, encrypted entry, nested archive or unexpected name | Reject |
| Expansion above 4 MiB, individual file above 1 MiB or unknown length/type | Reject; do not try extracting |

Do not create hostile archives. Only a self-created ZIP of the exact known canonical G dataset may be extracted, and only if all entry names, types and sizes can be inspected and bounds enforced. The archive route is optional, not a replacement for essential live directory-copy restoration. Since the safe original workflow requires a verified baseline first, plan and calculate here, then perform actual optional ZIP after Phase 5A baseline is complete (before or after the directory restore within resource ceilings). This ordering protects the reference and avoids circular verification. No foreign archives, no extraction into existing directories. For reduced route use paper example instead of the full canonical ZIP helper.

### 6.3 Optional actual ZIP (after Phase 5A)

Read the original helper's safety instructions in [lesson 12](../12-lossless-lossy-compression-and-archives.md). Verify canonical baseline, available space and remaining workspace/file ceilings. For GUI route create one new `practice.zip` in case root from the nine exact relative names; no links, extras, encryption, nested archives. Some tools wrap names under a single outer `dataset/` prefix; declare and verify it before comparison. Inspect entries before extraction; exact allowlist, 9 regular entries and at most 10 expected directory entries, no duplicates/case collisions, file and expansion sizes within bounds. If the tool cannot establish type/length/safe destination, skip extraction and use paper. Use new `zip-restored/`, distinct from `restored/`; never overwrite. Check archive size, restore path set, sizes, SHA-256 and selected readability against protected baseline. On any mismatch stop and retain original. Do not infer authenticity from CRC.

Optional original prewritten helper (full route only) is already included in Lesson 12. Use that exact helper from the existing file rather than retyping it. Save outside `dataset` as `fs10_zip.py`, run from actual verified case root using approved installed Python with zlib. It assumes quiescent local workspace; not a general-purpose hostile archive extractor or complete OS sandbox. It checks known regular paths, bounded byte reads and exact names, exclusive new destinations, no arbitrary extractall. It does not replace your baseline or protect against hostile concurrent modifications. Keep one archive operation; stop on unexpected result. Record measurements after it returns and compare to protected manifest, not just its console success message. If unsafe/unavailable, paper route.

| Archive evidence | Actual or supplied value | Class and decision |
|---|---|---|
| Route (optional actual or paper) | ___ | ___ |
| Exact input path set and total bytes | ___ | ___ |
| Compressed archive bytes / declared expanded bytes | ___ | ___ |
| Entry types, count, duplicate/case/path checks | ___ | ___ |
| New extraction destination confirmed | ___ | ___ |
| Savings, ratio, percentage reduction | ___ | ___ |
| Recovered paths, sizes and hashes | ___ | ___ |
| Limitations, stop reason if any | ___ | ___ |

**Checkpoint 4:** media calculations correct, actual or supplied properties labeled, all unsafe entry examples rejected and compression paper or actual calculation correct. Optional actual ZIP can remain pending until protected baseline exists. No benchmarking, unsafe extraction or installation.

## 7. Phase 5 — essential live integrity, backup, mutation and restoration

**Purpose:** establish an actual trusted comparison, preserve the source, detect a real controlled change, and demonstrate recoverability for the selected actual subset. The paper-only path cannot pass these essential tasks. See [lesson 15](../15-checksums-integrity-backups-and-restore-verification.md). Hashing is not encryption or authentication; an unkeyed SHA-256 gives strong evidence of byte agreement relative to a trusted reference, not mathematical proof of identity. A protected reference is essential. Do not hash personal or unrelated files.

### 7.1 Phase 5A — actual baseline and protected reference

1. Confirm actual case root again and inspect exact approved path set. Ensure no extras or missing actual subset paths, all regular files, no links, adequate free space. For full route compare expected sizes to §3.2. For reduced route state exact actual path set, size, semantic limitations, and original canonical differences. Do not silently change expected subset after seeing a failure. Record inventory decision before hashing.
2. Use an installed approved local SHA-256 utility. In a verified case-root terminal run only the selected known filename commands. Example for first CSV: Linux `sha256sum dataset/data/records.csv`; macOS `shasum -a 256 dataset/data/records.csv`; Windows PowerShell `Get-FileHash -LiteralPath 'dataset/data/records.csv' -Algorithm SHA256`. A trusted local GUI hashing tool may be used. Repeat for each exact relative path by replacing only the literal filename with one from the confirmed allowlist; no wildcard, recursive scan or unrelated files. Record the complete 64 hex digits and algorithm, exact size and path. Do not copy the supplied digest into the observation column. Compare independently, ignoring only hex letter case. A failure/denied/missing output is not a match.
3. For full route require all nine observed size/digest pairs match §3.2. For reduced route calculate actual baseline from the observed trusted sample before mutation; keep canonical expected reference unchanged, document why exact canonical comparison differs and preserve actual original content and selected semantic checks. If full case mismatch is unexplained, stop. Do not accept it as a valid canonical source or alter expected values. If no hash tool, the essential gate remains pending.
4. In `evidence/`, create `baseline.tsv` using a plain-text editor, never inside dataset. Each row has three fields separated by a real TAB: dataset-relative path, exact logical byte count, lowercase SHA-256; sorted path order, one row per regular file, no header needed (declare no header), no extra rows. Store algorithm, case, route, inventory root alias, time/timezone, provenance and tool in `G-report.md` or equivalent notes. The manifest is a local comparison reference, not a signature or immutable storage. Preserve it unmodified after capture; keep original/inbox untouched. Do not include manifest itself in dataset hashes.

Example TSV representation (S, not learner output; the spaces between fields below are actual tabs):

```text
data/records.csv	46	6f3e3a4cc5a0ddcb5c13cd9c750bff74c39379f18b77da1a07d6b4d2dcb4ac62
```

The complete manifest must include every approved actual file, not just this sample. Verify the copied row against actual output. If the evidence file is accidentally modified, preserve that fact and use the independently protected reference and original only after establishing provenance; never fabricate agreement by recapturing a changed source.

| Path | Expected size and digest reference | Observed size | Observed SHA-256 | Match? |
|---|---|---|---|---|
| `config/config.yaml` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `data/records.csv` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `data/signature.bin` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `data/summary.json` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `docs/notes.txt` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `docs/repeat.txt` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `media/clip.mp4` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `media/tile.png` | §3.2 or declared reduced reference | ___ | ___ | ___ |
| `media/tone.wav` | §3.2 or declared reduced reference | ___ | ___ | ___ |


Decision: ___; missing/extra: ___; evidence pointer: ___; algorithm/tool: ___; actual count and total: ___. A matching count and total alone are insufficient. A full-case pass requires exact path spellings, every expected regular file, no extras, all sizes and digests match and core semantics correct.

### 7.2 Phase 5B — create and verify the backup

Only after baseline passes and `backup/` is confirmed absent: create new `backup/` via GUI, copy the entire `dataset/` directory into it (not a shortcut or hard link). Result `backup/dataset/...`. Confirm `backup/dataset` is not a link and has the exact tree and no unexpected objects; verify every size and SHA-256 against protected baseline, one known path at a time. Example relative path from case root: `backup/dataset/data/records.csv`; use corresponding hash tool only after actual confirmation. Do not hash only a representative file. Recheck semantic readability if supported. Record exact reference vs observed values. If a copy fails or folder already exists, stop; do not overwrite/merge. The protected source remains untouched. This is an independent logical copy in the same failure domain, not an independent device/offsite disaster backup. RAID, snapshots and sync do not automatically supply recoverable history. See lesson 15.

### 7.3 Phase 5C — controlled mutation, never source

1. Confirm `mutation/` absent; create it as a new directory. Copy only `dataset/docs/notes.txt` to `mutation/notes.txt`; verify actual path carefully and check initial copied digest equals baseline for note. If mismatch, stop and investigate before editing.
2. Open only the mutation copy in trusted plain-text editor. Insert a literal ASCII exclamation mark `!` before final newline. Save only the mutation copy. If editor cannot preserve line ending/encoding, record actual bytes and behavior; do not force original or backup to match. Recheck file path before clicking save; no other file touched.
3. Hash mutation and compare to baseline note. In canonical G, original bytes `47 3A 20 63 61 66 C3 A9 0A` (9 B) become `47 3A 20 63 61 66 C3 A9 21 0A` (10 B), expected digest different. Reference digest of exact intended mutation: `f20a01fc15f9e313d53fa96da587a5aa39cbb56032c9f5432c4e7e2c5e90adc0`. This is calculated for exact canonical byte sequence, not expected if reduced/editor changes other bytes. Actual mismatch required. If no mismatch, inspect whether edit saved, correct copy selected, hash algorithm/target correct; never edit original. If size changes unexpectedly, record and compare bytes, note hypothesis (newline/BOM) separately from verified cause.
4. Rehash original note and backup note and confirm both still match baseline. Reverify the original and backup path set/sizes/digests for all actual subset files before restoration. Only mutated copy may differ. If original or backup differs, stop; no success claim or destructive repair.

| Note version | Expected relation | Actual exact bytes/count | Actual SHA-256 | Decision |
|---|---|---|---|---|
| Original before copy | protected baseline | ___ | ___ | ___ |
| Backup before mutation | equal baseline | ___ | ___ | ___ |
| Mutation copy before edit | equal baseline | ___ | ___ | ___ |
| Mutation copy after edit | differs baseline | ___ | ___ | ___ |
| Original after mutation | equal baseline | ___ | ___ | ___ |
| Backup after mutation | equal baseline | ___ | ___ | ___ |

Explain why a timestamp alone cannot prove changed content. A hash mismatch plus exact observed byte differences is evidence of the controlled modification; it does not by itself prove external tampering or physical corruption. No other data may be altered.

### 7.4 Phase 5D — restore into a separate fresh destination

1. Check preflight again, backup verification status and remaining file/size ceilings. Confirm `restored/` does not exist; create new empty directory. Do not delete or overwrite the original to simulate disaster. Copy `backup/dataset/` into `restored/`, yielding `restored/dataset/...`. No existing destination or merge. Keep backup and source intact.
2. Inventory `restored/dataset` independently, not from a copied report. Confirm exact expected regular-file path set, exact directory set for declared route, counts and logical total. Check no extra, missing, hidden or linked entries. Compare paths relative to restored dataset root, not case root. For each approved path, compute exact size and SHA-256 using actual restored file; e.g. confirmed `restored/dataset/data/records.csv` from case root. Compare to the protected baseline, not mutation copy. Repeat for every actual file. Missing/extra/inaccessible/mismatched required item is failure or pending, never partial success. An archive extracted elsewhere does not satisfy this essential directory restore.
3. Reopen known restored text with plain-text viewer read-only. Recompute two CSV data records and 3+5=8; JSON case/rows/total and YAML columns/Boolean match; compare notes. Check media properties/readability where supported using trusted built-in tools, mark unavailable U; use supplied math. Byte checks do not replace required semantic checks; no need to decode arbitrary unknown file. Metadata preservation, ACLs, ownership, timestamp/ID equality are separate requirements not asserted here.
4. Fill comparison table with complete actual digests in `baseline.tsv` and report. A digest can be referenced to another evidence row only if actual comparison is documented; do not just paste expected results. Check no source or backup changes. Record final decision, observed discrepancies, hypotheses, limitations. No actual crash or hardware-loss test; same-workspace restore is a functional recovery test only.

| Dataset-relative path | Baseline size/hash ref | Backup size / actual digest | Restored size / actual digest | Match and error |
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


Reduced route: annotate rows outside actual subset as S-only / not present by declared scope, not as verified. Record actual subset count and exact logical total. Canonical full route requires 9/9 and 3977 B in each protected copy. Record extra/missing path set (must be empty relative to declared route), selected semantic/readability results, tool, time and evidence pointer. If one hash differs while size/count match, result is FAIL: preserve source and baseline, investigate exact path, encoding/newline, copy and tool; if a new restore is warranted, use a new unique bounded case or approved fresh destination after resolving issue. Do not repair in place, erase backup or recapture baseline just to obtain a pass.

### 7.5 Paper durability and crash-recovery model

Draw application/library buffer → OS page cache (dirty) → filesystem/block layer → controller/device cache → persistent media. Library flush may transfer data to OS, file sync requests persistence under filesystem/device guarantees, directory sync may be needed for new namespace entries; closing is not a universal durability guarantee. Reads from cache can show bytes before persistence. A successful restore proves the tested bytes are accessible now, not crash survival. Do not issue sync commands, clear caches, change write policy, force a crash or test power loss.

Draw journal prepare → valid commit → home-location metadata → replay committed work when required under supported recovery model. Metadata journaling protects filesystem consistency, not every application invariant. Paper-only single-file update pattern in supported local POSIX-style filesystem: create unique temp in target directory, write/check, flush, file sync/check, close/check, atomic rename/check, necessary directory sync/check, verify. After rename but before directory sync live visibility may change while post-crash namespace remains uncertain. Existing open references may still see old file; cross-filesystem move may copy/delete rather than atomic rename. Not a recipe to execute on this dataset. A pair of separately valid files can violate application-level version consistency. Review [lesson 13](../13-buffered-io-os-page-cache-and-flush-fsync-intuition.md) and [lesson 14](../14-journaling-atomic-renames-and-crash-recovery-intuition.md).

**Checkpoint 5:** actual baseline, backup, controlled mutation and restore comparisons all pass, original and backup preserved, required semantics pass, paper durability reasoning correct. If required evidence absent, mark pending, not waived. Optional tool fields U with supplied reasoning are allowed; missing essential live hash/restore is not.

## 8. Guided prediction key and remediation

Compare after attempting each phase. These are supplied/calculated expectations, not results you may copy into O fields.

| G prediction (C/S) | Required result/interpretation |
|---|---|
| Nine canonical files under four children | exact list and sizes in §6.3 |
| `../config/config.yaml` from `dataset/data` | `dataset/config/config.yaml` |
| `../../evidence/baseline.tsv` | case-level evidence directory, not dataset |
| CSV label `red,blue` | single field; 3+5=8, JSON rows 2 and total 8 |
| notes `G: café` with LF | 9 B; intended mutation before LF gives 10 B, changed hash |
| Binary last byte | `47` hex; not valid UTF-8 because FF byte |
| PNG/WAV/MP4 | 12 /1600 /768 B raw under stated models; encoded sizes separate |
| Backup vs original and restore | exact content and path set should match protected reference; compare actual |
| Archive size | no fixed expected compression ratio; measure actual, or use S example |
| Permissions/metadata | actual values platform-specific; no claims from assumed defaults |

### 8.1 Detailed paper answers

- From `dataset/data`: `records.csv` → `dataset/data/records.csv`; `../config/config.yaml` → `dataset/config/config.yaml`; `../media/tone.wav` → `dataset/media/tone.wav`; `../../evidence/baseline.tsv` → `evidence/baseline.tsv`. Last file need not exist yet. Actual existence/access and containment require separate verification.
- Metadata: same device and ID 42 aliases in stable supplied snapshot; name sum 27 B, unique logical objects 18 B, physical allocation unknown. A file ID can be reused, timestamps and length not byte identity. ctime status change, creation/birth separately if supported.
- FD trace: read X 2 → AB, X=2, Y=0; read Y 1 → A, X=2, Y=1; seek X 4 → X=4, Y=1; read X 4 → E, 1 byte, X=5, Y=1; next read X → 0 bytes EOF. Duplicate X shares offset 5. Independent Y remains 1. Short read at EOF not a complete four-byte read.
- Permissions: file 0640 owner write yes, group read yes, group write no; directory 0750 group list/search yes, create no. Assumptions matter. No real permission modifications.
- CSV row `g01,"red,blue",3` three fields, sum 3+5=8; JSON rows=2, total=8; YAML strict true Boolean. Wrong total 7 semantic, unterminated quote syntax, four unquoted fields structural. UTF-8 notes 9 B, intended edit 10 B; invalid UTF-8 signature FF; extra BOM or different LF changes exact bytes.
- Image practice 921,600 B; PCM practice 16,000 B, 8000 frames and 128,000 bit/s; raw G media 12/1600/768 B, encoded lengths 79/1644/1591 B. Encoded video example 2,000,000 B excluding overhead. Container != codec. Compression fallback ratio ~3.4133:1, 2896 B saved, reduction 70.703125%; reject all unsafe entries. Actual ZIP size has no fixed expected result.
- Buffer/journal reasoning: successful close/read/rename is not universal durability; namespace durability may require directory sync; journals cannot enforce application semantics; no crash recovery test here. Backup copy and restoration in same failure domain do not demonstrate disaster tolerance.

### 8.2 Reference checks versus actual result

For the full canonical route, original, backup and restored trees should each have nine matching file digests and 3977 B; intended mutation note digest in §7.3 differs from baseline. This statement is an expectation; only your actual local output may populate O. A reduced route must independently match its own declared baseline on all actual subset files, report canonical differences and complete all paper tasks. If a required observation fails, revisit the relevant lesson, preserve discrepancies and reattempt only safely; no editing protected evidence or using a prior successful case as proof of this case. A correct prediction does not compensate for an unsuccessful actual restore.

## 9. Deliverables and evidence package

Create `evidence/G-report.md` or equivalent personal notes and actual `baseline.tsv` in the case-level evidence folder. These are learner evidence names, not new curriculum files. Keep report within ceilings. You may combine tables in a single report; no need to create extra files. Actual output must remain private or sanitized. Screenshots optional, only your own safe case and redacted; a screenshot is not a substitute for actual byte/digest ledger. Record timestamps/timezone consistently and distinguish measured data from inference.

| Required deliverable | Minimum content | Evidence pointer / status |
|---|---|---|
| Preflight and route | Actual scope, free space, OS, tools, safety checks | ___ |
| Tree and inventory | Exact declared path set, counts, logical sizes, expected vs observed | ___ |
| Path/name worksheet | Four paths, existence distinction, case/hidden/extension reasoning | ___ |
| Metadata and permission note | CSV/PNG fields or U, mount/volume, link and FD paper traces, mode conversions | ___ |
| Format validation | CSV fields, row sum, JSON/YAML, encoding/newlines, byte vs semantic status | ___ |
| Media and archive worksheet | Raw calculations, codec/container, safe entry decisions, paper/actual archive result | ___ |
| Protected baseline | Actual per-path byte counts and SHA-256 with provenance | ___ |
| Backup and mutation comparison | Pre/post actual hash comparisons, one detected change, unchanged source/backup | ___ |
| Separate restore | Actual path/size/hash ledger and semantic/readability result | ___ |
| Durability and journal diagrams | Layer trace, interruption assumptions, limitations | ___ |
| Troubleshooting and limitations | Errors, source vs hypotheses, remediation, unresolved fields | ___ |
| Completion decision | Guided gate score and learner evidence | ___ |

Suggested report organization: identify case and scope; list assumptions; record actual actions and tools; attach inventory and calculations; show format and integrity decisions; explain backup/restore limits; summarize blockers and retest. Do not include secret paths, unrelated data or personal identifiers. Maintain protected baseline separately from working notes.

## 10. Guided assessment and progression gate

Score each competency 0 = missing/incorrect, 1 = partially correct or requires support, 2 = independently explained and verified as appropriate. Guided support is permitted while learning; repeat a failed step without copying the answer before awarding 2. Essential live checks must be observed, not inferred from author results. No aggregate score can compensate for a safety violation or a required missing restore/hash check.

| Competency | Evidence needed for score 2 | Score (0/1/2) |
|---|---|---|
| G1 — Safety and setup | Correct case, confirmed path and limits, no unsafe operations | ___ |
| G2 — Tree and paths | All paths correct, exact inventory/subset, name/case reasoning | ___ |
| G3 — Metadata, mount, links, access | Correct reasoning, actual supported observations or U and supplied alternative | ___ |
| G4 — Format and bytes | Exact field/total/type reasoning, encoding/line-ending calculations, required actual text checks | ___ |
| G5 — Media and archive | All calculations and rejection decisions correct, paper or bounded optional route | ___ |
| G6 — Integrity baseline and backup | Actual matching per-file path/size/hash comparisons, protected manifest and verified backup | ___ |
| G7 — Mutation | Actual changed digest on separate copy, original and backup still match | ___ |
| G8 — Restore | New separate destination, exact actual subset, no extras/missing, hashes and required semantics verified | ___ |
| G9 — Durability reasoning | Correct buffer/journal/rename model and stated failure limitations | ___ |
| G10 — Evidence and diagnosis | O/S/C/D/I/U/V distinctions, complete report, limitations and decisions | ___ |

**Pass G only when** every core criterion reaches 2, required actual subset hash and restore pass, mutation mismatch detected, original and backup preserved, all paper path/format/math examples correct, no unresolved safety violation, and unsupported optional fields explicitly U with alternative reasoning. If a live core check is unavailable, pending; if a comparison differs, fail until resolved safely. Do not treat this local rubric as official certification or replacement for the formative bank, independent case, project acceptance criteria or final mastery gate. Record date, competency, evidence pointer, error, remediation and independent retest. Use one-day and one-week retrieval practice as part of the study method.

## 11. Troubleshooting, cleanup and next step

| Symptom | Safe diagnosis and action |
|---|---|
| Wrong working directory | Stop; check actual case alias in GUI and `pwd`/`Get-Location`; never guess a path |
| Unexpected extra, missing, hidden or linked entry | Stop; record discrepancy; no deletion or unknown traversal; fresh case if appropriate |
| Size differs from expected | Check exact units, correct fixture, encoding/newline/BOM; no normalization of originals |
| File opens but JSON/CSV/YAML semantics differ | Check restricted schema and record values, not just suffix or parse success |
| Permission/access error | Do not elevate or change ACL; record U or use approved route; required live gate may remain pending |
| Optional viewer or archive unsupported | Use supplied properties or paper archive; never install codecs or foreign utilities for this task |
| Wrong hash or invalid output | Confirm algorithm, exact file path, full digest, source reference; preserve baseline, record actual mismatch |
| Mutation digest unchanged | Verify edit saved in disposable copy, correct target and algorithm; no edit to original |
| Restored count/size match but digest differs | Fail byte integrity; compare exact bytes and source/backup, retain evidence, retry only safely in fresh destination |
| Low space, unexpected prompt, long operation | Stop/cancel normally, leave partial result, do not force cleanup or repair |

Retain evidence privately until checked. Close viewers and release file handles. If desired, only remove the exact confirmed disposable case folder using GUI after retaining sanitized evidence and confirming it contains no important material. No recursive deletion commands, no removal of source/backup to prove recovery; if uncertain leave untouched. Never remove backup until restore and documentation complete. A failed case may be left intact for diagnosis; a fresh bounded case after remediation is preferable to overwriting evidence. No changes to original curriculum files. Cleanup is optional, not a mastery criterion.

The guided workflow is a miniature engineering artifact lifecycle: validate incoming data, record trusted expectations, protect baseline, test change detection, preserve recoverable copies, verify restoration and report limits. Later data engineering and ML systems apply related ideas to dataset provenance, model checkpoints, release artifacts and recoverable services, with much stronger production isolation and recovery design. This lab does not implement that infrastructure.

**Next scheduled study file:** [independent laboratory — Case I](02-independent-practice-and-evidence.md). Start only after completing and documenting G's required gate. A future I case must be fresh, use different case values, and contain independent actual evidence. The author-verification of reference fixtures cannot substitute for learner performance. Return to [orientation](README.md) or relevant lesson if a blocker remains.
