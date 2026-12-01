# 03 — File Names, Extensions, Hidden Files and Case Sensitivity

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `10-Filesystems-Files-and-Data-Formats/`  
**File:** `03-file-names-extensions-hidden-files-and-case-sensitivity.md`  
**Depth:** M (independent mastery); A (awareness); D (deferred implementation).  
**Previous:** [02 — Absolute, relative paths and working directory](02-absolute-relative-paths-and-working-directory.md)  
**Next:** [04 — Filesystem metadata, timestamps and file identifiers](04-filesystem-metadata-timestamps-and-file-identifiers.md)

## 1. Introduction: a name is not the data

Imagine receiving three files named `report.csv`, `photo.png` and `.notes`. Before opening them, you already have some expectations. The first appears to contain a table, the second an image, and the third may be hidden in your file manager. But names are not reliable descriptions of the actual bytes. Someone can name a text file `photo.png`, a data file may be incomplete, and a hidden file can remain accessible to anyone with sufficient permission.

A **filename** is a name used to identify a directory entry within a directory. A **filename extension** is a conventional suffix, often used by programs and file managers to suggest the format or choose an associated application. The actual file format is determined by how its data is represented, not by what the name suggests.

In Lesson 01, you learned that directories associate names with filesystem objects. In Lesson 02, you learned that the operating system interprets path components to find those objects. This lesson explains how individual names are interpreted, compared and presented. It also establishes the distinction between a visible name, a format hint, byte-level evidence and validated data.

These distinctions matter to engineers because a correctly written dataset can still fail to move between systems if two names collide; a program can use the wrong parser; and a hidden configuration file can still expose secrets. The goal is to reason about these risks before attempting any file-management operation.

## 2. Prerequisites, objectives and study method

### 2.1 Recall before beginning

| Prerequisite | Required knowledge | Quick check |
|---|---|---|
| Module 02 — Number systems and digital data representation | Bytes, hexadecimal notation, ASCII/UTF-8, introductory file signatures | What does hex `41` represent in ASCII? |
| Lesson 01 | Directory entries, regular files, directory trees and logical bytes | Is a directory entry the same as a copy of file contents? |
| Lesson 02 | Path components, root, relative and absolute paths | In `/lab/data/records.csv`, which component is the final name? |
| Module safety contract | Private sandbox, disposable fixtures and honest evidence labels | May you test a reserved Windows name on your actual system? |

Answers: `A`; no; `records.csv`; no, use the paper model. If unsure, revisit the relevant prerequisite rather than guessing. No programming, shell scripting, filesystem administration or Unicode algorithm implementation is required.

### 2.2 Learning objectives

After this lesson, independently:

- Distinguish a filename, a path, a suffix, an application association, a type hint, a file signature and a validated format.
- Explain how directory lookup can compare names differently on different filesystems and configurations.
- Explain dot-prefix hiding and attribute-based hiding, and why neither grants confidentiality or denies access.
- Predict the outcome of ASCII case-variant lookups under stated sensitive and insensitive comparison rules; distinguish case preservation from case sensitivity.
- Select portable lowercase ASCII filenames and detect potential naming collisions before transferring a dataset.
- Recognize the eight-byte PNG signature and distinguish a prefix match from a complete format and content validation.
- Record platform-specific case and hidden-field evidence as O, D or U without changing permissions, attributes or system settings.

### 2.3 Study method and evidence

Read a section, explain it from memory, draw the associated model, predict each worked example before revealing the solution, then solve independent examples. Enter your results in [learning-notes.md](learning-notes.md). Use the module [README.md](README.md) for the prerequisite gate and sandbox contract. Labels: S = supplied synthetic inputs, C = calculated expectations, D = documented fact, O = actual learner observation, I = inference, U = unknown. The letter M in a depth label means mastery; in G/I/P/M case notation it means the fresh final mastery case. A worked answer is not an observation.

## 3. Names, directory entries and extensions (M)

### 3.1 What a name identifies

A file can be reached through a name in a directory. In the simple model used here, a directory holds a mapping from each accepted name to an object reference. A file name is not necessarily globally unique. Two different directories may both contain a regular file called `records.csv`.

```text
lesson/                    directory
├── training/               directory
│   └── records.csv         regular file, object A
└── testing/                directory
    └── records.csv         regular file, object B
```

S — educational namespace; assume ordinary local directories, distinct objects, no links or mounts. The two leaf names are identical but the paths are different. The content of either file may be equal or different; the names alone do not tell us. Hard links can give multiple names to a single object, so the reverse inference (different name implies different object) is also unsafe. Lesson 06 covers linking in depth.

| Term | Example | Meaning |
|---|---|---|
| Filename/component | `records.csv` | One name used in a directory |
| Path | `training/records.csv` | Sequence of names interpreted in a namespace |
| Stem (common convention) | `records` | Portion before the final `.csv` suffix |
| Extension (common convention) | `.csv` | Suffix used as a format/application hint |
| Contents | The encoded table bytes | Actual payload of the regular file |
| File identifier | An object reference or scoped ID | Filesystem-specific identity, not a spelling |

The dot is a character in a name. There is no universal requirement that all regular files have extensions or that files with a suffix share a representation. Different tools interpret multi-part suffixes differently. Directories can contain dots in their names too. A name may be displayed differently by a graphical interface, but the underlying directory entry does not necessarily change.

### 3.2 Parse names carefully

| Supplied full name | Conventional interpretation | Important caveat |
|---|---|---|
| `records.csv` | Stem `records`, suffix `.csv` | Does not prove valid CSV |
| `readme` | No conventional suffix | May still be plain text |
| `dataset.tar.gz` | Last suffix `.gz`; compound convention `.tar.gz` | Does not prove archive or compression format |
| `.notes` | Leading-dot name; no ordinary suffix assumed in this lesson | Some APIs split leading dots differently |
| `notes.txt.exe` | Last suffix `.exe` | Do not execute; a displayed shortened name may mislead |
| `archive.v1/` | Directory named `archive.v1` in this diagram | Dot is not a file-type guarantee |

A trailing `/` in a directory tree is our notation for a directory, not part of its stored name. Stem/extension parsing is a convention of applications, not a universal filesystem field. Do not assume that a dot-prefixed name or a multi-dot name will be split in the same way by every language library.

### 3.3 How a file manager uses a name

A graphical file manager may choose an icon or default application from a suffix, content metadata, system configuration or a combination. The application association is a user-interface decision; it does not convert file bytes.

```text
Directory entry: photo.png
         |
         +--> Name-based association --> image viewer suggestion
         |
         +--> Actual file bytes -------> format inspection (separate step)
```

Simplified model; arrow means information used by a component, not a guarantee of actual application behavior. An icon is not a parser result. Opening an unknown file merely to test its association is unsafe. Use only supplied trusted fixtures and data-only inspection in this module. Avoid double-clicking unknown executable or active-content files.

## 4. Filename rules and portable naming (M)

### 4.1 Why rules vary

A filesystem defines how its directories represent and look up names. An operating system exposes APIs that interpret names and paths; applications may impose further restrictions. A filename acceptable to one layer may be rejected or interpreted specially by another. This is why a portable name should be chosen with the destination's rules in mind, not merely with the source's rules.

The following is a practical introduction to ordinary local names, not a complete namespace specification.

| Characteristic | Typical Unix-like local interface | Ordinary Windows file naming |
|---|---|---|
| Path separator | `/` | `\` is the conventional Win32 separator; some APIs also accept `/` |
| Forbidden characters in an ordinary component | `/` and NUL (zero byte); other restrictions may apply | `<`, `>`, `:`, `"`, `/`, `\`, `\|`, `?`, `*`, NUL and ordinary control characters U+0001–U+001F |
| Reserved components | `.` and `..` have navigation semantics | `.` and `..` have navigation semantics; certain device names are reserved |
| Leading dot | Many tools hide the entry by convention | A dot alone does not establish the Hidden attribute |
| Trailing spaces/dots | May be permitted by some local filesystems | Avoid; ordinary Win32 and shell handling can reject or normalize them |
| Length | Depends on filesystem and interface; ext4 ordinary names have a 255-byte component limit | Limits depend on filesystem, API, configuration and whether a full path or component is considered |
| Case | Often sensitive, with configuration-dependent exceptions | Commonly insensitive but case-preserving; exceptions exist |

NUL is the zero byte, not the printable digit `0`. A colon in `C:\lab\records.csv` is part of the drive designator; it is not a permitted ordinary filename character in that interface. Common reserved device names include `CON`, `PRN`, `AUX`, `NUL`, `COM1` and `LPT1`; adding an extension does not make those ordinary device-name examples safe. This is an awareness list, not an exhaustive validator. Never create those examples for this lesson.

A name length and a file-content length are different quantities. A long name need not contain much data; a short name can identify a large file. The limit can be expressed in bytes, code units or other interface-specific units, not necessarily displayed characters. Do not use the ext4 example as a universal path-length limit.

### 4.2 Conservative project policy

For this module, use the already prescribed lowercase ASCII fixture names. For an ordinary new portable project name on paper, prefer:

1. A descriptive stem using lowercase ASCII letters (`a`–`z`), digits (`0`–`9`), hyphens or underscores.
2. A short conventional suffix appropriate to the intended format, if one is useful.
3. No reserved device name, separator, control character, leading/trailing whitespace or trailing period; avoid case-only differences.
4. A documented structure and unique destination name. Keep names short enough for their complete destination paths and verify actual destination requirements.

Examples: `records.csv`, `config.yaml`, `tile.png`, `summary.json`, `train-set-01.csv`. These are policy examples, not a theorem guaranteeing compatibility with every filesystem, application, existing directory or object store. A space in `training records.csv` may be legitimate, but later command-line tools must distinguish it from an argument separator. Quoting and shell parsing belong to Module 11, not this lesson.

### 4.3 Byte-count exercise (C)

Assume UTF-8 when representing the following name strings. Every ASCII character uses one byte in UTF-8. The character `é` (U+00E9) uses two bytes, `C3 A9`.

- `records.csv`: 7 stem characters + 1 dot + 3 suffix characters = 11 ASCII characters = 11 UTF-8 bytes.
- `café.txt`: 3 ASCII stem characters + 1 two-byte character + 4 ASCII suffix characters = 3 + 2 + 4 = 9 UTF-8 bytes; 8 Unicode code points.

These are encoded string lengths under the assumption, not the amount of directory storage or regular-file contents. Lesson 09 develops encoding and newline calculations further.

## 5. Extension versus signature versus validated format (M)

### 5.1 The evidence ladder

A **file format** defines rules for representing information as data. A **file signature**, sometimes called a magic number or magic bytes, is a recognizable byte pattern at a specified location for some formats. Not every format has a distinctive fixed prefix. Even when it does, a match establishes only that the examined bytes match that pattern.

| Evidence | What it establishes | What it cannot establish alone |
|---|---|---|
| Full filename | The spelling of a name | Actual content or identity across time |
| Extension | Conventional intended type | Valid structure or safety |
| Application association | A likely/default handler | Actual format or correctness |
| Signature comparison | Whether specified bytes match an expected pattern | Complete format validity |
| Format validation | Whether inspected data conforms to a defined format/profile within the validator's scope | Correct real-world meaning, authenticity or absence of all threats |
| Semantic validation | Whether defined business/data constraints hold | Truth of every external fact |

```text
Filename / extension   -->  expected type hint
                                    |
Actual bytes            -->  inspect specified signature (if defined)
                                    |
                                    v
                     bounded format validation using known rules
                                    |
                                    v
                     semantic checks against intended data contract
```

Each stage answers a different question. A failed required signature is reason to reject the expected format, but the lack of a recognizable signature is not a general proof that a file is corrupted. A parser may be permissive or incomplete. An untrusted input can be risky even if formally valid. Do not run unknown files or upload them to online validators.

### 5.2 Worked example: PNG signature

PNG means Portable Network Graphics. Its datastream begins with the following eight bytes (S/D):

```text
Offset (decimal):  0  1  2  3  4  5  6  7
Expected PNG:     89 50 4E 47 0D 0A 1A 0A
```

Here the values are hexadecimal: each pair represents one byte, and each byte is eight bits. Offsets count bytes from zero, so offset 7 is the eighth byte. The signature occupies `8 × 8 = 64` bits, or 16 hexadecimal digits when written without spaces. It is not a content hash or digital signature.

The middle bytes `50 4E 47` decode as ASCII `P`, `N`, `G`; the other bytes are part of the required binary pattern. Reading only those three letters is insufficient. The complete eight-byte pattern must match. The file then has other structural requirements (chunks, their order, lengths, CRC values and valid encoded image data, among others). CRC means cyclic redundancy check, a method for detecting certain data errors. Its detailed treatment is outside this lesson.

Consider three paper-only examples:

| Supplied name | Supplied leading bytes | Expected conclusion |
|---|---|---|
| `photo.png` | `68 65 6C 6C 6F` (UTF-8 `hello`, entire file) | Not a PNG datastream: fails the required signature and is shorter than eight bytes |
| `tile.png` | `89 50 4E 47 0D 0A 1A 0A` (only prefix supplied) | Signature matches; full validity unknown from prefix alone |
| `signature.bin` (case G) | `00 FF 10 80 47` (entire five-byte fixture) | Custom module binary fixture; not the PNG signature |

The last byte of the G binary fixture is ASCII `G` (`47` hex). I, P and M use the corresponding case letter, not a different registered format. The canonical fixture's common `tile.png` is a supplied trusted sample; comparing its prefix is not independent validation of every PNG requirement.

### 5.3 Renaming is not conversion

```text
S — same hypothetical file payload, ordinary rename

notes.txt  -->  notes.png
     \             /
      +-- bytes: 68 65 6C 6C 6F --+

Expected PNG prefix: 89 50 4E 47 0D 0A 1A 0A
Result: no match; name changed, payload unchanged in this model.
```

A conversion is an application-level transformation: it interprets the original representation and writes a new representation according to the target format. A filename rename alone does not do that. If a graphical application converts or re-encodes a file during a save operation, that is more than a rename. Do not rename the module's actual canonical fixtures to demonstrate this concept; the example is paper-only.

### 5.4 Worked example: CSV syntax and meaning

CSV means comma-separated values. The module uses a narrow RFC 4180-style teaching dialect: comma delimiters, double quotes around fields when necessary, header row and CRLF line endings. Treat these examples as supplied displayed rows, not entire canonical files.

```text
id,label,count
g01,"red,blue",3
```

In the second row, `red,blue` is one field because of quoting. The row contains three fields. If written as `g01,"red,blue,3` without the closing quote, the quoted field is unterminated under this profile. Naming that row's file `data.csv` does not fix the syntax. A correctly quoted row with a negative count may still violate a separate nonnegative-count contract; syntax validity differs from semantic validity. Do not open untrusted CSV in a spreadsheet; formula-like cells can be evaluated by some applications. Full parsing and validation are covered in Lesson 10.

## 6. Hidden files and directories (M)

Hidden status normally influences whether a tool presents an entry in its ordinary listing. It does not by itself alter the file's contents, encrypt them, or deny access. A tool can use different criteria for showing hidden entries, and another tool can display the same directory differently.

### 6.1 Unix-like naming convention and Windows attributes

| Example | Hidden mechanism in stated environment | Security conclusion |
|---|---|---|
| `.notes` on a conventional Unix-like listing | The leading dot commonly causes ordinary listings to omit it | Still subject to normal authorization rules |
| `settings.txt` with Windows Hidden attribute | Metadata attribute, independent of spelling | Hidden attribute does not itself establish confidentiality |
| `.notes` without Windows Hidden attribute | Leading dot alone is not proof of Windows hidden status | Actual display depends on application/settings |
| `report.csv` in an access-restricted directory | Access may be denied because of permissions or policy | Not equivalent to hidden-file presentation |

Some Unix-like systems and graphical tools also support other mechanisms for hiding entries. Treat the dot convention as typical behavior, not the only possible implementation. The dot components `.` and `..` are special navigation references, not examples of ordinary hidden documents.

```text
                         +--> listing filter --> displayed or omitted name
Directory entry/object --+
                         +--> access decision --> allowed or denied operation
```

Educational diagram: the two branches are logically distinct; actual APIs may check access before enumerating names. Hidden status alone does not decide whether an operation is authorized. An omitted entry may be readable by a suitably authorized process that knows its path. An access-denied entry may or may not be visible. Encryption and access control are separate mechanisms; neither is supplied by a leading dot.

### 6.2 Why engineers encounter hidden files

Configuration files, editor preferences and development tool metadata may use leading-dot names to reduce clutter. Examples include `.gitignore` or `.env` in later programming modules. These names do not protect secrets: a process, archive utility, backup job or version-control tool may still read and include them. Never inspect your actual private configuration files for this lesson. Use synthetic examples only. Lesson 08 introduces filesystem permissions; detailed credential management and security belong downstream.

## 7. Case sensitivity, case preservation and lookup (M)

### 7.1 Three separate ideas

**Case-sensitive lookup:** uppercase and lowercase ASCII variants are distinct. `Report.csv` and `report.csv` may refer to different entries in the same directory, if both names exist.

**Case-insensitive lookup:** the comparison treats corresponding ASCII uppercase and lowercase letters as equivalent. Under the simplified model, the same two strings select one name-equivalence class in that directory and cannot normally create two distinct ordinary entries that differ only in case.

**Case-preserving storage:** the original spelling is retained for presentation. A system can both preserve `Report.csv` and resolve a request for `report.csv` to that entry. Preserving spelling is not the same as distinguishing spelling during lookup.

| Model (S) | Stored spelling | Query `report.csv` | Query `Report.csv` |
|---|---|---|---|
| Sensitive, preserving, only `Report.csv` exists | `Report.csv` | No matching entry | Matches |
| Insensitive, preserving, only `Report.csv` exists | `Report.csv` | Matches | Matches |
| Insensitive, normalizing stored spelling (abstract example) | e.g. `report.csv` | Matches | Matches |

Assume an accessible ordinary directory, no links, no races, no application-level transformations and no other errors. A name match does not establish permission to open the object or successful content validation.

### 7.2 Internal working model

```text
Requested names: Report.csv and report.csv
                    |
            Directory lookup rules
             /                 \
       Case-sensitive       Case-insensitive
       exact ASCII case     equivalent ASCII case
            |                    |
       Report.csv -> A      Report.csv ----+
       report.csv -> B      report.csv ----+--> A (one stored spelling)
```

A and B are illustrative object references, not actual observed IDs. In the sensitive branch both entries are assumed present and distinct in the example; different names can also be hard links to the same object. In the insensitive branch assume a normal single matching entry. The diagram models a comparison decision, not a universal on-disk algorithm.

Lookup is scoped to the directory reached during pathname traversal. The operating system dispatches the request to the relevant filesystem, which may consult caches or indexes and apply its own comparison and encoding rules. The next path component is then resolved if the selected object is a suitable directory. Permissions, missing entries and links can change the overall outcome. Do not assume all implementations literally lowercase the stored strings. The preceding ASCII comparison is a model for reasoning, not an implementation instruction.

### 7.3 Platform behavior and exceptions

| Environment | Common behavior | What to verify before relying on it |
|---|---|---|
| Linux with an ordinary ext4 directory | Case-sensitive and spelling-preserving | Actual filesystem, features and per-directory configuration; casefolded directories exist |
| Windows with ordinary NTFS directory | Usually case-insensitive and spelling-preserving | Per-directory case-sensitivity setting, API and application behavior; supported NTFS environments can enable sensitive directories |
| macOS APFS | Sensitive and insensitive variants are available | Actual APFS volume format; do not infer from macOS alone |
| Network share, virtual filesystem or container mount | Depends on backing storage, protocol and client | Source and destination semantics, path mapping and application behavior |

These are not universal operating-system rules. A Linux program working on a Windows-mounted filesystem may encounter different comparison behavior from that on its native local filesystem. An application may also implement its own case rules independently. A filename comparison does not determine whether a data field, SQL identifier or Python variable is case-sensitive.

### 7.4 Unicode normalization and case folding (A)

Unicode permits some visually similar text to be represented by different code point sequences. For example, precomposed `é` (U+00E9) and `e` (U+0065) followed by combining acute accent (U+0301) can display similarly. Their UTF-8 sequences are `C3 A9` and `65 CC 81` respectively. The first is 2 bytes; the second is 3 bytes. The strings may compare equal after a particular Unicode normalization process, but whether a filesystem or tool treats them as the same name is implementation-dependent.

Case folding is an operation for comparing case variants under a defined character-mapping policy. Unicode case comparison is more complex than ASCII lowercase conversion. Do not implement a general Unicode filename validator or assume one normalization policy works for every platform. Use the module's lowercase ASCII fixtures to avoid this complexity while learning. The deeper algorithms and secure traversal engineering are deferred.

## 8. Portability and collision reasoning (M)

### 8.1 Transfer planning example

S — a case-sensitive source directory contains these distinct regular-file entries:

```text
source/
├── Report.csv
├── report.csv
├── TILE.png
├── tile.png
└── notes.txt
```

Assume a destination directory with case-insensitive ASCII name comparison and no existing files. For paper analysis only, group the source names by lowercase spelling. This is a simplified prediction under these assumptions, not a general-purpose cross-platform algorithm.

| Comparison group | Source names | Number of source names | Collision? |
|---|---|---:|---|
| `report.csv` | `Report.csv`, `report.csv` | 2 | Yes |
| `tile.png` | `TILE.png`, `tile.png` | 2 | Yes |
| `notes.txt` | `notes.txt` | 1 | No |

There are 5 source entries but only 3 comparison groups. Two groups contain multiple names; the excess entries relative to the one-name-per-group model are `(2 − 1) + (2 − 1) = 2`. This is a count of naming conflicts, not evidence of actual data loss. Real transfer tools might refuse, request a decision, rename, skip or replace depending on the tool and settings. Do not run the transfer to find out.

An engineer would stop before copying, make a manifest of source names, choose an explicitly authorized collision-free mapping, preserve provenance, verify target paths, and later verify data contents and required metadata. An illustrative mapping is `report-original.csv`, `report-revised.csv`, `tile-original.png`, `tile-revised.png`, `notes.txt`; the labels must be justified by actual provenance, not guessed from capitalization. In a neutral case use `report-01.csv`, `report-02.csv`, `tile-01.png`, `tile-02.png` and a recorded mapping. No source file is to be renamed in the lesson.

### 8.2 Transfer decision model

```text
Inventory source names and intended destination
                       |
                       v
 Check destination restrictions, comparison policy and existing names
                       |
              conflict or unknown?
                  /          \
                yes           no
                |             |
           STOP; record    plan explicit non-overwriting mapping
           issue; obtain        |
           safe resolution      v
                          later verify path set and contents
```

A collision-free name plan is necessary for this transfer example, but is not sufficient for safety. Permissions, links, storage space, encoding support and other runtime conditions still need checking. In this module all actual operations are restricted to the approved lab; the diagram is a planning model only.

## 9. Required roadmap comparison table

Explain each row before consulting the interpretation. All rows are supplied scenarios, not learner measurements.

| Name pair or label | Interpretation under stated assumptions |
|---|---|
| `Report.csv` and `report.csv` | Distinct on case-sensitive volume; may collide on case-insensitive volume; spelling may still be preserved |
| `.notes` | Dot-prefixed hidden by many Unix tools; not encrypted or denied |
| `photo.png` containing plain UTF-8 `hello` | Extension claims PNG; bytes don't meet PNG signature or format |
| `data.csv` with invalid CSV quoting | Extension and text decoding possible, syntax/contract invalid |
| `notes.txt.exe` | Final extension `.exe`; do not execute it; never use unknown samples |

Interpretation clarifications: “not encrypted or denied” means the dot prefix does not itself encrypt the file or deny access; separate security controls may apply. “Distinct” refers to names under the comparison policy, not necessarily distinct underlying objects. “Claims PNG” means suggests a PNG format, not a trusted declaration.

## 10. Safe practical activity: inspect, do not modify (M)

### 10.1 Preflight and permitted routes

Choose one OS route, not all three. Use a normal account, a private non-synced local learner workspace, not a system directory, existing curriculum root, shared directory or unknown link/reparse point. Confirm at least 128 MiB free and no low-space warning. No privileged commands, permission changes, hidden-attribute changes, case-setting changes, formatting, mounts, recursive scans or destructive actions. No installation is required. Do not create case-collision pairs or reserved names on real volumes. Do not open unknown active content. The canonical dataset is to be organized during the guided lab; if its trusted fixtures are not already available, use the supplied paper values below now. Do not create the canonical tree prematurely.

The module ceilings remain in force: at most 9 canonical regular files of at most 1 MiB each and 4 MiB total; at most 32 MiB of logical workspace contents, at most 100 created files, one small foreground operation at a time, cancel if an operation exceeds 30 seconds or behaves unexpectedly. No stress tests. These are procedural limits, not OS-enforced isolation. For this lesson no archive or binary modification is needed.

### 10.2 GUI-first observation

1. In the file manager navigate visually to a confirmed private sample workspace, if available. Inspect only already supplied trusted fixtures; use the inbox location if the organized dataset does not yet exist. Confirm you are not in the original curriculum tree.
2. Choose a known name such as `records.csv`, `tile.png` or `signature.bin`. Use its file Properties/Get Info/details view to inspect the displayed and full name if both are available. Do not open an unknown file. If extensions are concealed and the full name cannot be established from the current interface, record U rather than guessing or changing system configuration.
3. Record whether a Hidden field or dot-prefixed name is actually visible. Windows Properties may expose the Hidden attribute; inspect without altering it. On Linux/macOS a file manager's visible list alone may not establish hidden status. If the tool does not provide the needed information, record U and solve the paper examples.
4. If existing documented volume information is available, record whether the actual volume/directory comparison behavior is known. A platform's default is D only, not O for your own folder. Do not create case-variant names to test this. Record U if the actual comparison policy is not established.
5. Compare the expected format hint from the full name with the supplied format facts; only label the byte prefix O if an already available trusted local viewer has actually displayed those exact bytes from the known regular file. Otherwise use the supplied S prefix and C comparison. Do not install a viewer or invoke a spreadsheet or executable.
6. Record private aliases rather than absolute home paths, device IDs or real configuration names. Inspect no personal files, credentials or secret data.

If you have a safe private disposable workspace and want to observe a leading dot convention, the roadmap permits one optional empty `.lesson-note` created via GUI in a **separate** new uniquely named sandbox folder, never in `dataset` or a system directory. Verify the folder and no existing name, do not change hidden attributes, do not overwrite, do not install tools. If the GUI adds an extension or disallows the name, stop and record the limitation. This optional state-changing demonstration is not needed for mastery. Leave the disposable file alone after observation; do not delete recursively or try to repair any system setting.

### 10.3 Optional read-only terminal inspection (no terminal prerequisite)

Use GUI instead if unfamiliar with a terminal. Only if the guided organized dataset is already present in a verified safe case sandbox, open a normal terminal at that case root and verify the current working directory with `pwd` (Linux/macOS) or `Get-Location` (PowerShell). The commands below are literal scoped examples, not instructions to make the dataset now.

| Goal | Linux/macOS (installed native utilities) | Windows PowerShell |
|---|---|---|
| Inspect known dataset listing including normally omitted names | `ls -la dataset` | `Get-ChildItem -LiteralPath dataset -Force` |
| Inspect known regular-file name and attributes/type hint | `ls -l dataset/media/tile.png` | `Get-Item -LiteralPath 'dataset/media/tile.png'` |
| Optional file-type heuristic if already installed | `file dataset/media/tile.png` | Use Properties plus supplied signature; no equivalent required |

`ls -l` requests a long listing, `-a` includes dot names (including special directory references in typical output). `-LiteralPath` prevents wildcard interpretation for the given path; `-Force` includes ordinarily hidden entries when permitted, not a bypass of security controls. `Get-Item` obtains an item description, not a proof of format. The `file` utility gives a heuristic interpretation, not a complete validator. Outputs differ across OS versions and settings; no exact output is promised. These commands do not intentionally modify content or permissions, although reads can affect access metadata on some systems. If a command is missing, access is denied, a target is ambiguous, a link is encountered, a privilege prompt appears or the output is unexpected, stop; use the GUI or paper route. Do not substitute a wildcard or scan a larger directory. Do not claim these commands were tested on your own OS unless actually performed. No cleanup commands needed.

### 10.4 Supplied paper alternative and evidence record

| Evidence field | S/D reference or example | Learner observation / classification |
|---|---|---|
| Known fixture name | S: `media/tile.png` | — |
| Full-name visibility | U if full name not exposed | — |
| Suffix hint | S: `.png`; I: intended PNG | — |
| Signature | S: `89 50 4E 47 0D 0A 1A 0A` | — |
| Signature conclusion | C: matches PNG required prefix; full validity not established by prefix | — |
| Platform comparison | D: common policy with actual configuration qualified | — |
| Hidden field/convention | D: applicable convention or attribute; U if actual field inaccessible | — |
| Safety check | Learner verifies scope before any operation | — |
| Error or limitation | Record what could not be verified | — |

Do not turn the reference column into O. If no safe workspace exists, complete the paper exercise and mark observation U. This lesson's platform note may be O/D/U; later module live hash and restore gates remain required and cannot be replaced by these paper exercises.

## 11. Real-world engineering applications and trade-offs

| Context | Failure mode | Engineering response |
|---|---|---|
| Data engineering | A file named `records.csv` contains malformed rows | Define dialect, validate structure and semantic constraints before ingestion |
| ML training | Two image filenames collide when dataset moves to a different platform | Preflight destination name uniqueness, maintain path-to-label mapping and verify manifests |
| Backend services | A client upload claims PNG but has different or incomplete bytes | Treat filename as untrusted hint; use bounded data-only validation and safe storage policies downstream |
| DevOps and SRE | Build succeeds on insensitive local storage but fails in a sensitive deployment | Use consistent exact-case imports and filenames; validate target environment during tests |
| MLOps and AI infrastructure | Config or checkpoint files use conflicting names across mounts | Document naming policy, version and backing filesystem semantics; verify artifact identities separately |
| Full-stack AI / agents | A hidden-looking config is accidentally included in a generated bundle | Apply explicit data access, packaging and authorization policies rather than display filters |

| Trade-off | Advantage | Limitation |
|---|---|---|
| Case-sensitive lookup | More distinguishable names | Case mistakes can break references; destination collision risk |
| Case-insensitive lookup | Tolerates common capitalization differences | Distinct source names can collide |
| Lowercase ASCII naming policy | Easier reasoning and portability | Restricts expressive naming; still requires actual destination checks |
| Extensions and associations | Improve discoverability and handler selection | Easy to mislabel; not validation or security |
| Signature check | Cheap early rejection for certain formats | Prefix matches are not sufficient; some formats have no fixed signature |
| Complete format/profile validation | Stronger structural evidence | Additional time/resources; semantics and security require separate checks |

A reliable engineering pipeline combines explicit naming and format rules with scoped permissions, safe parsing and evidence. At this foundation level you should reason about these mechanisms, not implement a production parser, upload service or security scanner.

## 12. Common mistakes and diagnostic reasoning

| Mistake | Correct mental model |
|---|---|
| “The `.png` suffix proves image validity.” | Compare actual required bytes and validate format under known rules. |
| “A prefix match proves the file is safe.” | It proves a prefix match only. |
| “Renaming changes the file's format.” | A rename changes namespace; a conversion writes a new representation. |
| “Hidden means nobody can read it.” | Hidden is a presentation convention or attribute; authorization is separate. |
| “Linux is always sensitive and Windows always insensitive.” | The actual filesystem, directory and interface matter. |
| “Case preservation means case sensitivity.” | Stored spelling and comparison behavior are different properties. |
| “Different names always imply different objects.” | Links can give multiple names to one object. |
| “My source allows both names, so my destination must too.” | Destination comparison and naming constraints may differ. |
| “A name's character count equals its storage allocation.” | Encoding length, directory overhead and file payload are different quantities. |
| “I should change system settings to complete an exercise.” | Stop, use the documented or supplied alternative and record the limit. |

Diagnostic sequence: identify the full expected name and path; separate presentation from stored spelling; check the actual platform comparison rules; identify naming restrictions or collisions; compare expected format and available byte evidence; distinguish syntax from semantics; record what is known and unknown. Do not change permissions or overwrite anything as a troubleshooting shortcut.

## 13. Independent exercises (closed notes first)

All inputs in this section are supplied paper examples. Do not create or execute the names, change settings, or transfer files. Use a calculator if needed. Keep answers separate from the key until finished.

1. Name `dataset/archive.tar.gz`: identify the final component, last suffix, compound suffix convention and what the name cannot prove.
2. For two files `train/records.csv` and `test/records.csv`, explain why the same final name is possible and whether their contents must match.
3. Under case-sensitive comparison, assume `Report.csv` is the only entry. Predict queries `Report.csv` and `report.csv`. Repeat for insensitive, preserving comparison.
4. Explain whether `notes.txt.exe` can be considered an ordinary plain-text file based on the middle suffix. State the safe action.
5. Classify `.notes` on a conventional Unix-like listing and `settings.txt` with a Windows Hidden attribute. Can hidden status guarantee access denial?
6. Paper name review: `CON.txt`, `records:2026.csv`, `../report.csv`, `train records.csv`, `records-2026.csv`. Distinguish unsafe/invalid portable choices, path versus component, and acceptable-but-less-convenient choices. Never create these examples.
7. Choose three portable names for a data table, an image and a configuration file. Explain their intended suffix and why no suffix guarantees content.
8. Write the full PNG signature in hexadecimal, its length in bytes and bits, and why a matching prefix alone is insufficient.
9. Given `photo.png` with complete payload `68 65 6C 6C 6F`, identify its text and determine whether it passes the PNG signature check.
10. For the supplied strings `report.csv`, `café.txt` and `café.txt` (last uses `e` plus combining acute), calculate UTF-8 byte lengths and explain why similar display is not enough to determine filename equivalence.
11. Source names `Data.csv`, `DATA.csv`, `data.csv`, `Config.yaml`, `config.yaml`, `notes.txt` move to an empty insensitive ASCII destination. How many comparison groups, collision groups and excess entries? Propose a unique neutral mapping; do not copy anything.
12. A `data.csv` row is `x,"a,b,2` with no closing quote. Explain why decoding success is not format validity. If a correctly formatted row gives a negative count against a nonnegative policy, what kind of validation fails?
13. Explain the difference between a case-preserving name and a case-sensitive comparison. Why is an application on a container mount not guaranteed to behave like its developer laptop?
14. Draw the two-branch lookup diagram (sensitive versus insensitive) and the filename → prefix → format validation → semantic validation sequence. Label the assumptions of each model.
15. Your platform's documented default is insensitive, but you cannot inspect the actual directory policy. How should the default and actual policy be recorded? What if the GUI cannot reveal the full name or Hidden field?
16. Recall the five rows of Section 9, classify each one independently and explain the security caveat for each relevant row.

## 14. Answer key and remediation

1. Final component `archive.tar.gz`; last suffix `.gz`; conventional compound `.tar.gz`; no proof of actual compressed TAR archive or integrity.
2. The names belong to different parent directories; equal leaf spelling says nothing about content equality.
3. Sensitive: exact query matches, lowercase query has no matching entry. Insensitive/preserving: both queries match the same stored spelling, assuming the stated single entry and normal lookup conditions.
4. No. The final suffix is `.exe`; never execute unknown files or use them as samples. Full content type and safety remain unestablished.
5. Leading-dot convention versus separate Windows attribute. Neither guarantees access denial or encryption; permissions and other security controls govern access.
6. `CON.txt` is a reserved-device-name example in ordinary Windows naming; `records:2026.csv` uses an unsuitable colon; `../report.csv` is a relative path with traversal, not a single filename; `train records.csv` may be legal but needs careful handling and is outside the conservative no-space policy; `records-2026.csv` fits the proposed policy. A valid name still needs a verified target and no collision.
7. For example `records.csv`, `tile.png`, `config.yaml`; descriptive lowercase ASCII, intended table/image/configuration respectively. The contents still need validation. Other compliant choices are fine.
8. `89 50 4E 47 0D 0A 1A 0A`, 8 bytes, 64 bits. Later structure, chunk order/lengths, integrity checks and encoded data still need verification.
9. ASCII/UTF-8 `hello`, 5 bytes. It fails the signature (wrong bytes and insufficient length).
10. `report.csv` = 6 + 1 + 3 = 10 B; `café.txt` = 3 + 2 + 4 = 9 B; decomposed `café.txt` = 4 + 2 + 4 = 10 B, assuming U+0301 uses two bytes in UTF-8. Filesystem comparison and Unicode normalization rules decide equivalence, not visual similarity or the byte count alone.
11. Lowercase groups `data.csv` (3), `config.yaml` (2), `notes.txt` (1): 3 groups, 2 collision groups, `(3−1)+(2−1)=3` excess entries. Example mapping in supplied order: `data-01.csv`, `data-02.csv`, `data-03.csv`, `config-01.yaml`, `config-02.yaml`, `notes.txt`. Record original-to-new path mapping; verify actual target before any future operation.
12. Text decoding can succeed despite an unterminated quoted field; syntax/profile validation fails. A correctly formatted negative count violates the semantic contract.
13. Preservation retains original spelling; sensitivity controls equivalence. Backing filesystem, mount, configuration and API/application behavior may differ across environments.
14. Compare your diagrams with Sections 5 and 7; correct nodes, arrows, assumptions and distinctions are required. Name and signature checks do not replace validation or authorization.
15. D for documented default; U for actual directory behavior if not verified. U for unavailable full-name or Hidden field; do not guess or change system settings. If a field was actually inspected, record O with method and scope.
16. Compare Section 9. All five must be correct, with the clarifications following the table.

If any answer is incomplete, record the error and its cause in your notes. For example, if you counted a combining sequence as one byte because it looks like one character, reconstruct its code points and bytes, then solve a fresh example rather than merely copying the key. If you assumed hidden status means access denial, redraw the independent listing and authorization branches. If you assumed every lowercase conversion predicts actual destination equivalence, restrict your prediction to the stated ASCII model and record the real policy as unknown when not established.

## 15. Mastery and completion gate

Score independently using the module's 0/1/2 scale: 0 = cannot explain or perform; 1 = partial/assisted; 2 = independently correct with appropriate evidence. Do not average away safety failures. All core competencies below must reach 2; platform note may use O/D/U where properly justified.

| Mandatory competency | Acceptance evidence | Your score |
|---|---|---|
| Explain filename, extension, association, signature and validated format | Own explanation and evidence-ladder diagram | Pending |
| Correctly classify all five required roadmap rows | Closed-notes answers and caveats | Pending |
| Choose three portable names | Three names, intended format, restrictions and collision considerations | Pending |
| Identify PNG signature and its limit | Exact eight bytes, 8 B/64 bits, explain why full validation is separate | Pending |
| Distinguish hidden status from authorization | Two-branch model and correct Unix/Windows distinction | Pending |
| Distinguish case-sensitive, insensitive and preserving behavior | Draw lookup diagram and solve fresh collision scenario | Pending |
| Platform case/hidden-field note | O/D/U with tool or documented assumption; no fabricated observation | Pending |
| Safety and scope | No unknown executable, reserved-name creation, collision test, unsafe modifications or private data exposure | Pending |

Keep one independent diagram and one independently checked exercise, plus your platform note, in your private sanitized evidence ledger. Complete the Lesson 03 entry in [learning-notes.md](learning-notes.md). Revisit after 24 hours and one week. The formative questions corresponding to this lesson are Q7–Q9 in [practice-questions.md](practice-questions.md); complete the bank according to its scheduled use. The final module gates remain in [module-review-and-mastery-check.md](module-review-and-mastery-check.md). Do not claim module completion based on reading this lesson.

## 16. Summary and transition

- A name is an entry-level label, not a validated description of data.
- A suffix and association suggest a type; a signature checks selected bytes; format and semantic validation answer stronger but distinct questions.
- A hidden name or attribute influences presentation, not access control or encryption.
- Case sensitivity concerns comparison; case preservation concerns spelling; actual behavior depends on the filesystem and interface.
- Portable naming and explicit collision checks protect reproducibility across machines, but do not replace destination and integrity checks.

The next lesson, [04-filesystem-metadata-timestamps-and-file-identifiers.md](04-filesystem-metadata-timestamps-and-file-identifiers.md), develops object identity, timestamps and logical size in depth. Defer metadata manipulation, full Unicode filename normalization algorithms, advanced filesystem implementation, permission administration, parser development and shell handling to the appropriate downstream lessons and modules.

Proceed only after the Lesson 03 mastery gate is independently satisfied.
