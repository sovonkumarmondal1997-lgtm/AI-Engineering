# 02 — Absolute Paths, Relative Paths and Working Directory

| Curriculum level | Original directory or filename |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C03-Operating Systems, Runtimes and Virtualization/` |
| Module | `10-Filesystems-Files-and-Data-Formats/` |
| Lesson | `02-absolute-relative-paths-and-working-directory.md` |

**Depth:** M — independently master path classification, resolution in the stated model, and safe path confirmation; A — explain implementation and platform variations; D — defer advanced programming and filesystem administration.

**Before starting:** complete [README.md](README.md), the module entry diagnostic and the mastery gate in [01-files-directories-and-directory-trees.md](01-files-directories-and-directory-trees.md). Open your Lesson 02 entry in [learning-notes.md](learning-notes.md). No programming or terminal proficiency is required.

**Study method:** recall → mental model → labeled mechanism diagram → worked traces → read-only observation or supplied alternative → independent exercises → teach-back and mastery gate.

## 1. Why paths matter

In Lesson 01, you learned that directories associate names with filesystem objects. Imagine two folders named `data/` in two different projects. Each has a file called `records.csv`. If an application asks for `records.csv` alone, which one should the operating system locate?

The answer depends on the location from which lookup begins. A **path** (or pathname) is a representation of a location in a filesystem namespace. It tells the relevant interface how to find an object by starting somewhere and following names. A path does not necessarily describe a real existing object: it may be an intended name for a new file, a mistaken name, or a reference to an inaccessible location.

An **absolute path** in the usual Unix-like model starts at the root visible to the process. A **relative path** starts from a contextual directory, usually the process's current working directory. Windows has additional rooted and drive-relative forms; we will distinguish them rather than assume that every path containing a drive letter is fully qualified.

Path mistakes can make an application fail, read the wrong dataset, overwrite the wrong file, or disclose information outside its intended workspace. The same path string can mean different things to different processes. Learning to determine the starting location and verify the intended object is therefore an essential engineering and safety skill.

### 1.1 A motivating example (S)

```text
/lab/
├── experiment-a/
│   └── records.csv
└── experiment-b/
    └── records.csv
```

Assume ordinary directories, no links or additional mounts, existing files and sufficient search permissions. A process based in `/lab/experiment-a` resolving `records.csv` reaches the first file; a process based in `/lab/experiment-b` reaches the second. The file names are identical; the lookup context is not. `/lab/experiment-a/records.csv` explicitly selects the first location from the process's root, under these assumptions. It still does not prove that the bytes are correct, that the file is readable, or that a different process sees the same filesystem.

## 2. Prerequisites and learning objectives

### 2.1 Recall before studying

Answer these without notes, then check the brief key.

| Prerequisite | Recall question |
|---|---|
| Module 01 — Computer Systems and Digital Literacy | How does a file manager distinguish a folder from the regular files it displays? |
| Module 06 — Storage Devices and Data Persistence | Is a folder the same as a disk or partition? |
| Module 08 — Operating Systems and Process Management | What is a process, and why does it request resources through OS interfaces? |
| Lesson 01 — Files, Directories and Directory Trees | What is a directory entry? What is the difference between a name and an object? |

**Key:** A folder is an organizational directory in the filesystem namespace; a regular file presents data bytes. A partition or volume supplies storage organization at a different layer. A process is a running program instance with OS-managed execution context and resources. A directory entry associates a name with an object; multiple names can sometimes identify one underlying object. A filename alone is not a globally unique identifier.

If any of these distinctions remain unclear, revisit the appropriate prerequisite. This is a lesson-level recall check, not a replacement for the module entry gate.

### 2.2 Learning objectives (M)

By the end, independently:

1. Identify a path's components, separators, starting location and intended object.
2. Distinguish the namespace root from the current working directory (`cwd`).
3. Classify and resolve the six prescribed Unix-like and Windows path cases on paper.
4. Interpret `.` and `..` correctly within a stated model, and explain why `C:notes.txt` is not the same as `C:\notes.txt`.
5. Trace actual pathname lookup at the conceptual level, including search permissions, missing components and symbolic links.
6. Explain why string normalization does not establish filesystem identity, existence, authorization or sandbox containment, using the required counterexample.
7. Safely confirm a working location and intended destination before any later file-writing activity; record evidence without exposing private paths.
8. Explain how working-directory assumptions influence software configuration, data pipelines and AI deployments.

**A:** identify mount boundaries, namespace differences, Windows UNC paths and API-dependent behavior. **D:** path-processing code, shell globbing, symbolic-link-safe production traversal, advanced Linux administration, mount/namespace implementation, access-control configuration and kernel internals.

## 3. Vocabulary and notation

| Term | Meaning | Example |
|---|---|---|
| Namespace | Set and organization of names available for lookup | The directory hierarchy visible to a process |
| Root | Starting boundary of a rooted namespace | `/` on Unix-like systems; `C:\` for a Windows drive-rooted path |
| Directory | Filesystem object organizing names | `dataset/` |
| Parent | Directory containing the relevant entry in an ordinary tree | `dataset` is parent of `data` |
| Child | Entry directly inside a directory | `records.csv` inside `data` |
| Path component | One name or special navigation component in a path | `dataset`, `data`, `..` |
| Separator | Character dividing components under the relevant conventions | `/` or `\` |
| Pathname | String supplied to an interface to locate an object | `/lab/dataset/data/records.csv` |
| Current working directory (`cwd`) | Directory context used by many relative file operations | `/lab/dataset/data` |
| Absolute path | Path rooted at a specified root in the Unix-like model | `/lab/dataset/data/records.csv` |
| Fully qualified Windows path | Path independent of the current directory and current drive context | `C:\lab\dataset\data\records.csv` |
| Relative path | Path interpreted with reference to a contextual directory | `../docs/notes.txt` |
| Lexical normalization | Simplifying or transforming path syntax without looking up actual filesystem objects | Removing a `.` component in a simple model |
| Resolution | Interpreting the path through the applicable namespace and lookup rules | Following directory entries and, when applicable, links |
| UNC | Universal Naming Convention; Windows network-share path form | `\\server\share\folder\a` (paper only) |
| VFS | Virtual Filesystem layer; Linux kernel abstraction over filesystem implementations | Directory-entry lookup and operation dispatch |

All backslashes in displayed paths are literal separators, not programming-language escape sequences. A trailing `/` in a tree diagram is a directory annotation; in an actual Unix-like pathname it can also impose a directory requirement. Do not infer Windows behavior from Unix separator rules or vice versa. The root of a teaching diagram or inventory may be a local subdirectory, not the root of the OS namespace.

### 3.1 Evidence convention

All teaching paths in this lesson are supplied examples (S). Derived answers are calculations or logical expectations (C), not results from your own machine. D = documented fact, O = personally observed, I = inference, U = unknown. V denotes author verification in the module roadmap, not your observation. Use your own O evidence only for permitted read-only inspection. Depth M (mastery), case M (final mastery dataset) and evidence labels are distinct notions; use context to avoid confusion.

## 4. The common directory model

We use the following simplified namespace for the required path exercises. It shows the canonical dataset directory layout from the module's case contracts, with a supplied example evidence filename outside the dataset. `lab` is an illustrative case root, not a path to create on your system.

```text
/                             root visible to the process
└── lab/                      illustrative case root
    ├── dataset/              dataset inventory root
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
    └── evidence/
        └── inventory.txt
```

The `dataset/` subtree contains four immediate child directories and nine regular files; `evidence/` is outside that subtree. This is a selected teaching view, not a replacement for the full case workspace layout (inbox, mutation, backup and restore are omitted here). The Windows examples use an analogous tree below `C:\lab\`, with backslash separators.

### 4.1 Break down an absolute path

```text
/lab/dataset/data/records.csv
│ └─┬─┘ └──┬──┘ └─┬┘ └────┬────┘
│   │      │      │       └── final name: regular file in this model
│   │      │      └────────── parent directory of the file
│   │      └───────────────── dataset directory
│   └──────────────────────── first directory beneath root
└──────────────────────────── leading / selects process-visible root
```

The slashes separate names. Start at `/`, find the entry `lab`, then `dataset` inside it, then `data`, then `records.csv`. The path is not a file identifier or the disk block address. A name can later be renamed, replaced or linked to another object. A successful lookup is specific to a namespace, time and operation.

### 4.2 Root is not the working directory

```text
/  [root: starting point for absolute paths]
└── lab/
    └── dataset/
        ├── data/  [cwd: starting point for ordinary relative paths]
        │   └── records.csv
        └── docs/
            └── notes.txt
```

A process can have `/lab/dataset/data` as its working directory while `/` is still its root. Opening a folder in a GUI does not necessarily change the working directory of an existing terminal or other application. A newly launched program may inherit a directory or be started with another one by its launcher, service configuration or runtime. Some interfaces accept an explicit directory reference instead of using the cwd; detailed APIs are deferred.

## 5. Relative navigation: dot and dot-dot

For this section assume a stable ordinary local tree, all required components present and searchable, no links or additional mounts. `.` is a reference to the current lookup directory; `..` requests its parent according to namespace rules. They are special path components, not arbitrary text replacements.

| Input (Unix-like) | Starting directory | Action in this model | Result |
|---|---|---|---|
| `.` | `/lab/dataset/data` | Stay in current directory | `/lab/dataset/data` |
| `..` | `/lab/dataset/data` | Go to parent | `/lab/dataset` |
| `../..` | `/lab/dataset/data` | Go up twice | `/lab` |
| `./records.csv` | `/lab/dataset/data` | Stay, then find file | `/lab/dataset/data/records.csv` |
| `../docs/notes.txt` | `/lab/dataset/data` | Parent, then `docs`, then file | `/lab/dataset/docs/notes.txt` |
| `..` | `/` | Parent of root remains root in the Linux model | `/` |

A `..` component does not necessarily mean you can access the parent or that a proposed destination is permitted. The simplified root behavior is not permission to traverse outside your learning sandbox. The sandbox boundary is an independently chosen safety boundary; it is usually below OS root.

### 5.1 A paper algorithm for ordinary paths (M)

Think of a list of directory names from root to the currently selected directory. For a relative input, initialize the list from the stated cwd. For an absolute input, initialize it at the stated root. Walk the input from left to right:

1. If a component is `.`, leave the list unchanged.
2. If it is `..`, remove the last directory component if one exists; in this simple Unix-like root model, do not move above root.
3. Otherwise append the next name. If more components follow, that name must represent a traversable directory in the supplied model.
4. Interpret the final component as the requested object name. Compare the derived location against the supplied tree and the intended purpose.
5. Flag any unknown drive, link, mount, missing entry or permission issue rather than claiming a real resolution.

This algorithm is a teaching technique, **not** a filesystem implementation or a safe implementation for arbitrary user-supplied paths. It is valid as a predictive trace only under the stated assumptions. Real lookups can differ; see §8.

### 5.2 Worked trace: from data to docs

Input: `../docs/notes.txt`; starting directory: `/lab/dataset/data`.

| Step | Component | Current location/result |
|---:|---|---|
| 0 | Start | `/lab/dataset/data` |
| 1 | `..` | `/lab/dataset` |
| 2 | `docs` | `/lab/dataset/docs` |
| 3 | `notes.txt` | `/lab/dataset/docs/notes.txt` |

```text
/lab/dataset/data
      │  .. (parent)
      v
/lab/dataset
      │  docs (child directory)
      v
/lab/dataset/docs
      │  notes.txt (final name)
      v
/lab/dataset/docs/notes.txt
```

The arrows represent successive lookup decisions, not byte transfer or storage I/O. Cross-check the result by locating the file in the tree in §4. The final result is C under the paper assumptions, not an observed file location.

## 6. Platform-specific forms: Unix-like and Windows

### 6.1 Unix-like conventions (M)

On Linux and typical Unix-like filesystems, a leading `/` selects the root for ordinary path lookup. Without the leading slash, lookup usually starts at the process cwd (or a directory explicitly supplied to an appropriate API). A path beginning with `/` is independent of cwd but not independent of the process's filesystem namespace. Linux containers can expose a root and mount view different from the host.

Example: both `/lab/dataset/data/records.csv` and `./records.csv` refer to the same file in the stated ordinary tree if cwd is `/lab/dataset/data`. If cwd changes to `/lab/dataset/docs`, the absolute path's starting location does not change, but the relative path requests a file in `docs/` that is absent from the supplied tree. Existence is checked separately from classification.

### 6.2 Windows filesystem path conventions (M)

Windows commonly presents a drive-qualified rooted path, for example `C:\lab\dataset\data\records.csv`. `C:` identifies a drive context; the following `\` indicates its root. Without that root separator, `C:notes.txt` is drive-relative, using the current directory context associated with drive C, as handled by the relevant interface. Do not assume it means the root of C. Windows APIs, runtimes and shell providers may differ in how they manage this context.

| Path string | Classification in conventional Windows filesystem syntax | Context needed |
|---|---|---|
| `C:\lab\dataset\data\records.csv` | Drive-qualified and rooted (fully qualified) | Selected namespace/volume mapping; no cwd needed |
| `records.csv` | Ordinary relative | Current directory |
| `.\records.csv` | Ordinary relative | Current directory |
| `..\docs\notes.txt` | Ordinary relative with parent component | Current directory |
| `C:notes.txt` | Drive-relative, not fully qualified | Current directory for drive C |
| `\lab\a` | Rooted on current drive, not fully qualified | Current drive |
| `\\server\share\folder\a` | Fully qualified conventional UNC share path | Server/share availability, namespace and access; no cwd needed |

These are paper paths; do not access a real share or device. A drive letter need not correspond to one physical disk. UNC names describe network share access; no networking setup is required in this lesson. Special path prefixes, alternate shell providers, reserved device names and extended path rules are outside the current scope.

### 6.3 Why the root separator matters

```text
C:\notes.txt                        C:notes.txt
│  │                                  │
│  └─ rooted at C's root               └─ lookup relative to C's directory context
└──── specifies drive C                (root is not implied)
```

If C's current directory is `C:\lab\dataset\docs`, then `C:notes.txt` requests `C:\lab\dataset\docs\notes.txt` in the ordinary drive-relative model. If the drive context is unknown, no unique result can be determined. `C:\notes.txt` requests the root-level name regardless of that cwd. Neither proves that such a file exists. This distinction prevents accidental writes to a wrong directory.

### 6.4 Cross-platform comparison

| Dimension | Typical Unix-like interface | Conventional Windows filesystem interface |
|---|---|---|
| Rooted local example | `/lab/a` | `C:\lab\a` |
| Separator | `/` | `\` conventionally |
| Relative parent example | `../docs/notes.txt` | `..\docs\notes.txt` |
| Directory context | Process cwd, or explicit directory context in some APIs | cwd and sometimes drive-specific/current-drive context |
| Mounted storage | May be attached below a directory | May be accessed by drive letters or volume mount paths |
| Namespace dependence | Root and mount view may differ per environment | Drive mappings, network shares and interface context may differ |

A drive-rooted example is not a requirement to use the C drive on your machine. Some Windows interfaces accept forward slashes, but do not assume every interface does. A backslash is not a path separator in conventional POSIX filesystem names. Use the path notation appropriate to the selected platform, and leave filename restrictions and case behavior to Lesson 03.

## 7. Six required worked examples

Assumptions and expected results below preserve the module roadmap's exact six cases. All are S/C, not commands or learner observations. Try each before viewing the result column.

| Assumption | Input path | Resolution/result |
|---|---|---|
| Unix cwd `/lab/dataset/data`, existing ordinary directories | `records.csv` | `/lab/dataset/data/records.csv` |
| Same cwd | `../docs/notes.txt` | `/lab/dataset/docs/notes.txt` |
| Same cwd | `./../media/tile.png` | `/lab/dataset/media/tile.png` |
| Same cwd | `/lab/evidence/inventory.txt` | Already absolute; cwd irrelevant |
| Windows cwd `C:\lab\dataset\data` | `..\config\config.yaml` | `C:\lab\dataset\config\config.yaml` |
| Windows drive C current directory unknown | `C:notes.txt` | Not fully qualified; cannot resolve uniquely |

### 7.1 Step-by-step solutions

**Case 1 — A single filename.** No leading `/`, so start at `/lab/dataset/data`. Find the entry `records.csv` inside `data`. Result: `/lab/dataset/data/records.csv`. In a different cwd, a different object or a missing-file result is possible.

**Case 2 — Parent and sibling.** From `/lab/dataset/data`, `..` reaches `/lab/dataset`; `docs` selects the sibling directory; `notes.txt` selects the final file. Result: `/lab/dataset/docs/notes.txt`. Compare the diagram in §5.2.

**Case 3 — Current and parent.** From `/lab/dataset/data`, `.` keeps the same location; `..` moves to `/lab/dataset`; `media` selects the media directory; `tile.png` selects its file. Result: `/lab/dataset/media/tile.png`. The initial dot does not change the location.

**Case 4 — Absolute path outside the dataset subtree.** The leading `/` selects root. Follow `lab`, then `evidence`, then `inventory.txt`. Result: `/lab/evidence/inventory.txt`. The cwd is irrelevant for the starting point, but the process namespace and access still matter. This name is outside the dataset inventory scope even though it is within the illustrative case root.

**Case 5 — Windows parent and sibling.** Start at `C:\lab\dataset\data`. The `..` component selects `C:\lab\dataset`; `config` selects `C:\lab\dataset\config`; `config.yaml` selects the final file. Result: `C:\lab\dataset\config\config.yaml`. Assumes ordinary paths and no reparse redirection, missing components or access failure.

**Case 6 — Ambiguous drive-relative path.** The `C:` prefix specifies the drive but no root separator follows. The current directory for C is unknown. Result: indeterminate; do not silently turn it into `C:\notes.txt` or invent a drive directory. Verify context or use an explicitly confirmed fully qualified location in a later task.

### 7.2 Repeat from a different base

Change only the supplied cwd to `/lab/dataset/docs`.

- `notes.txt`: start at `docs`, find `notes.txt` → `/lab/dataset/docs/notes.txt`.
- `../data/records.csv`: `..` → `/lab/dataset`, `data` → `/lab/dataset/data`, `records.csv` → `/lab/dataset/data/records.csv`.
- `records.csv`: the requested location becomes `/lab/dataset/docs/records.csv`; it is absent in this supplied model. A calculable path does not guarantee successful lookup.

Draw your own arrows for the first two cases and check them against §4.

## 8. How lookup actually works — and why normalization is not enough

### 8.1 Conceptual lookup mechanism (M)

When an application requests an operation using a pathname, the OS interprets it according to the applicable interface. Linux's VFS provides a common abstraction for different filesystem implementations. The kernel looks up names, may use cached directory entries, and uses filesystem-specific lookup mechanisms when required. It must apply the relevant directory search and access rules. Mounts and symbolic links can change the object or namespace location reached by a component.

```text
Application provides a path and requested operation
                    |
                    v
Choose starting directory (root, cwd or explicit directory context)
                    |
                    v
Walk components using directory lookup
  | ordinary directory -> continue
  | symbolic link      -> resolve as applicable; continue or fail
  | mount boundary     -> follow namespace mapping as applicable
  | missing / denied / wrong type -> lookup error
                    |
                    v
Resolve final component according to operation rules
                    |
                    v
Check operation-specific access and other conditions
                    |
                    v
Return result or error to application
```

This is a simplified Linux-oriented educational diagram, not a literal kernel call graph. Access checks can occur during traversal as well as at the target; following a final symbolic link depends on the operation. A create operation may require the parent to exist while the final name is absent. A read/open request for an existing object has different conditions. A cache hit can avoid device I/O; the arrows describe logical decisions, not mandatory physical reads. Lesson 07 covers opened file references; Lesson 08 covers permissions in more detail.

### 8.2 Lexical normalization versus resolution

Lexical simplification transforms path text under a chosen set of syntax rules. It can be useful for displaying or calculating a location in a paper tree. For example, in the ordinary link-free model `/lab/dataset/data/../docs/notes.txt` simplifies to `/lab/dataset/docs/notes.txt`.

Actual resolution is about the filesystem namespace and operation. It can encounter a missing intermediate component, a non-directory, a denied directory, a link, or a mount boundary. Removing a component from the text may hide one of these problems. A path whose normalized spelling begins with a sandbox prefix is not proof of containment, authorization or identity.

### 8.3 Required symbolic-link counterexample (M; paper only)

A symbolic link is an object referring to a target path. It is introduced here only to show why lookup cannot always be computed from string rules. Detailed link behavior belongs to Lesson 06.

Assume a POSIX-style teaching namespace, `/lab/link` is a symbolic link to `/other/sub`, both directories exist and are searchable, `/other/x` and `/lab/x` are distinct available objects, and intermediate links are followed in the ordinary lookup. Input: `/lab/link/../x`.

```text
/
├── lab/
│   ├── link -> /other/sub
│   └── x
└── other/
    ├── sub/
    └── x
```

| Step | Purely lexical model | Actual lookup in stated POSIX model |
|---:|---|---|
| 1 | Start at `/` | Start at `/` |
| 2 | Append `lab` → `/lab` | Lookup `lab` → `/lab` |
| 3 | Append `link` → `/lab/link` | Follow link → `/other/sub` |
| 4 | Remove `link` for `..` → `/lab` | Parent of `/other/sub` → `/other` |
| 5 | Append `x` → `/lab/x` | Lookup `x` → `/other/x` |

```text
Input: /lab/link/../x
        |                         |
        | lexical simplification  | actual namespace traversal
        v                         v
      /lab/x                    /other/x
```

The two results differ. If `/lab` were a sandbox boundary, blindly simplifying the path might suggest that the destination remains inside the sandbox, when actual traversal leaves it. **Do not create or follow this link in the lab.** Reject unknown links or reparse points and stop when the target cannot be established safely. Real production path safety requires appropriate authorization and race-resistant filesystem interfaces; neither string-prefix comparisons nor a one-time resolution check is sufficient for hostile or concurrently changing namespaces. Such implementations are deferred.

### 8.4 Other reasons a paper answer may not resolve

| Supplied situation | Lexical expectation | Actual issue in stated Linux-style model |
|---|---|---|
| `/lab/missing/../x`, `missing` absent | `/lab/x` | Intermediate lookup fails before parent traversal |
| `/lab/ordinary.txt/../x`, `ordinary.txt` is a regular file | `/lab/x` | Intermediate component is not a directory |
| `/lab/restricted/../x`, traversal not authorized | `/lab/x` | Search permission can deny lookup |
| A link points to a missing directory | A name can be constructed | Following the link may fail |
| `/lab/mounted/data`, mount at `mounted` | Looks like an ordinary nested name | Lookup may reach a different filesystem |
| A target changes after inspection | Earlier name was valid | Earlier observation may not describe the current object |

Typical Linux error categories include missing name (`ENOENT`), denied access (`EACCES`), and non-directory component (`ENOTDIR`). These are examples at awareness depth, not a complete error taxonomy or universal Windows codes. Never attempt an unauthorized lookup to manufacture an error for this lesson. Diagnose using the supplied scenarios.

### 8.5 Absolute paths do not guarantee identity or safety

A fully specified path is useful for choosing a starting point, but does not establish whether the requested object is currently present, whether it is an ordinary file, whether the process is allowed to access it, or whether it has the expected bytes. Two hard-link names can refer to one object. One path can refer to a different object after replacement. Mount views can differ between processes. Therefore treat location, identity, permissions, content integrity and durability as separate questions.

## 9. Safe read-only practical activity: confirm the working location

**Purpose:** distinguish the location displayed in a file manager from a process's cwd and determine whether a proposed relative path would be interpreted from the intended base. This is not the guided dataset creation lab. Do not create, edit, move, rename, delete, link or extract files in this activity. Use an already available, approved private local sample workspace only if one exists; otherwise use the supplied observation alternative below. Actual Case G dataset setup is reserved for the guided lab.

### 9.1 Preflight and stopping conditions

- Read the module [README.md](README.md) safety requirements. Work as an ordinary user in a known, non-synced, private local learning location, not in the original curriculum tree, a system directory, a shared or production location, a network share, or a location with unknown links or reparse points.
- Confirm the chosen location visually. If the sample case workspace already exists from an authorized setup, verify its intended root and dataset subtree. Do not create the sample just to obtain an observation in this lesson.
- Do not open or enumerate unrelated files. Do not follow unfamiliar links, mount paths or shortcuts. Do not elevate privileges or change access controls or mounts.
- Stop on an ambiguous destination, an unexpected prompt, unknown linked object, inaccessible path, low-disk warning, or a tool that cannot be used safely. The module workspace ceilings still apply: at least 128 MiB free, no more than 32 MiB logical workspace content or 100 created files per case; this activity creates none. One foreground inspection at a time, cancel if it exceeds 30 seconds. No software installation is required.
- Keep actual paths and device details private. Record aliases such as `CASE_ROOT` and `CASE_ROOT/dataset/data`, not your username, real home path, drive identifier, customer data or credentials.

### 9.2 GUI-first route (all platforms)

1. Open the previously approved local sample folder in the file manager (File Explorer, Finder or your Linux file manager). Use the location/path display or Properties/Get Info as available to identify the displayed folder's location privately. A friendly display name or breadcrumb alone may omit the full location. Do not change system settings to reveal information.
2. Identify the namespace root, the approved case root, and, if present, the dataset root. If the sample dataset is not present, use the paper tree instead. Distinguish the folder currently displayed from the process working directory; the former does not prove the latter.
3. If the known sample `data` folder and `records.csv` already exist, locate them visually without opening the file. Determine on paper the path relative to the dataset root (`data/records.csv` with Unix notation, or `data\records.csv` with Windows notation). From the `data` folder as a proposed base, derive the sibling path to `docs/notes.txt`. Only inspect an already approved known location if it is available; do not navigate to a computed arbitrary absolute path.
4. Identify the expected object type and scope. Record whether the target is present and whether the base is confirmed, or U if the available view cannot establish these facts. Do not claim effective authorization, absence of all links, or byte integrity based solely on a GUI display.
5. Write one sanitized row in your learning notes. No screenshots of private paths are required. Close the inspection view normally when finished; nothing needs deletion or cleanup.

### 9.3 Optional ordinary terminal route

Only use a terminal if already comfortable with opening an ordinary terminal in the approved private local folder. Use the file manager to select the intended location first, if your platform supports opening a terminal there. Do not assume the launcher establishes the desired cwd. No shell navigation commands are needed. Do not paste the example `/lab` or Windows paths into a terminal.

| Platform / environment | Command | Meaning and expected behavior |
|---|---|---|
| Linux or macOS, normal Unix-like shell | `pwd` | Prints the shell's current working directory representation, ordinarily a path. Logical and physical representations may differ with links; a printed path alone is not containment evidence. |
| Windows, ordinary PowerShell in filesystem location | `Get-Location` | Reports the current PowerShell location. In a filesystem provider this is a filesystem path; other providers and a child process's cwd need not match. |

For Linux/macOS, type the following by itself only in the approved environment:

```sh
pwd
```

For Windows PowerShell, type the following by itself only in the approved filesystem location:

```powershell
Get-Location
```

Both examples are read-only inspection of current context, take no arguments in this usage and require an already available shell. Neither reads the sample file contents or performs a write. An expected output is a path representation; no specific real path or output layout is guaranteed. Compare privately with your confirmed folder. If the terminal is somewhere else, the provider is unfamiliar, or the result is ambiguous, stop; close the terminal normally and use the paper alternative. Do not attempt to correct it using unlearned commands. No administrator privileges, installations, network access or changes to user files are required. Shell command details are deferred to Module 11.

### 9.4 Supplied observation alternative (S/C/U)

If no safe case workspace or inspection tool is available, use this supplied scenario rather than invent an observation:

| Field | Supplied value / reasoning |
|---|---|
| Platform | Unix-like teaching namespace (S) |
| Namespace root | `/` (S) |
| Case root | `/lab` (S) |
| Proposed process cwd | `/lab/dataset/data` (S) |
| Relative input | `../docs/notes.txt` (S) |
| Calculated location | `/lab/dataset/docs/notes.txt` (C) |
| Dataset membership | Within supplied dataset subtree (C) |
| Actual system lookup / permissions | Not observed (U) |
| Action | No file operation; confirm a real safe base during the guided lab |

Explain what would need verification on a real machine before writing. This is a valid paper reasoning alternative for the lesson, not live practical evidence. It does not satisfy the later actual hash, controlled mutation and separate-destination restore gates. Record unavailable live inspection honestly.

### 9.5 Decision checklist before a future write (planning only)

```text
Intended case and destination known?
    | no -> STOP, record uncertainty
    v yes
Platform, root and base context confirmed?
    | no -> STOP
    v yes
Known ordinary path components and approved scope?
    | no / unknown link / ambiguous provider -> STOP
    v yes
Required parent and destination state checked?
    | no / unexpected existing destination -> STOP
    v yes
Authorized operation, module safety and resource limits met?
    | no -> STOP
    v yes
Eligible to consider the later authorized lab operation
(not permission to write during Lesson 02)
```

A path can be fully qualified and still be unauthorized or unsafe. The checklist assumes a stable, trusted learning workspace; it is not a complete security protocol for production or hostile input. Before a later write, verify the real target, expected object type, access, ownership/scope, no unwanted overwrite, and required free space within the relevant lab contract. If any check cannot be established, stop and use the prescribed fallback. No mutation is authorized in this lesson.

## 10. Engineering relevance and trade-offs

### 10.1 Why the base directory is part of an application contract

Consider a data pipeline that reads `config/config.yaml`. The intended base is the dataset root, but a service launcher starts the process from the case root instead.

```text
Same relative input: config/config.yaml

Base A: /lab/dataset       -> /lab/dataset/config/config.yaml
Base B: /lab               -> /lab/config/config.yaml
```

In the supplied tree, Base A reaches the intended config; Base B requests a missing location. A correct application design defines and documents its base directory, verifies the input and does not silently search arbitrary directories or fall back to unrelated files. A path error is not automatically a permissions problem. A reproducible data pipeline records where input names are relative to, along with the dataset's expected inventory and later integrity evidence.

### 10.2 Absolute and relative paths are design choices

| Choice | Advantages | Limitations | Suitable foundational example |
|---|---|---|---|
| Fully specified local path | Explicit starting location independent of ordinary cwd | Machine-specific layout, drive/namespace differences, possible information exposure | An operator inspecting a confirmed local file privately |
| Relative to a documented base | Portable across environments with the same relative layout | Fails or selects another object if base changes | Dataset manifest entries relative to dataset root |
| Implicit relative to arbitrary cwd | Short and convenient in a controlled session | Fragile in services, schedulers, notebooks and containers | Only in a known, explicitly confirmed learning context |

There is no universally superior choice. The right choice depends on who controls the base, portability requirements, namespace visibility and validation needs. A fully specified name is not a stable object ID; a relative manifest entry is not safe just because it is short. No new path format or project directory is required by this lesson.

### 10.3 Downstream engineering applications

| Discipline | Connection to this lesson |
|---|---|
| Software and backend engineering | Configuration and resource locations must be interpreted using a documented base; different service launches can have different cwd values. |
| Data engineering | Data inventories and ingestion paths must consistently use the intended dataset root; keep evidence out of the input subtree. |
| Distributed systems | Identical path strings on separate hosts may address different objects or different mounted storage. |
| DevOps, SRE and platform engineering | Service working directories, build contexts and deployment layouts are explicit operational assumptions; path mistakes should be diagnosed before altering permissions. |
| ML and deep learning | Training scripts and notebooks locate datasets, labels, configs and checkpoints; accidental working-directory changes can break reproducibility. |
| MLOps and AI infrastructure | Model-serving containers can have a different root and mounted model volume from the host; a host path is not automatically valid inside the container. |
| Generative AI and Agentic AI | File-reading or file-writing tools need explicit authorized roots and object validation; an agent-generated path is not trusted simply because it looks normalized. |
| AI solution engineering | Document environment-specific locations, portable relative inventory paths and deployment assumptions during handoff. |

These are awareness-level connections, not implementations. Distributed storage, secure path APIs, container orchestration and agent tool policies are covered later.

## 11. Common mistakes and diagnostic reasoning

| Mistake | Correction |
|---|---|
| Treat every path beginning with `C:` as absolute. | Verify the root separator; `C:notes.txt` is drive-relative. |
| Think the folder displayed by a GUI is every application's cwd. | Confirm each relevant process or interface's context. |
| Assume root and cwd are the same. | Root bounds rooted lookup; cwd supplies a relative starting directory. |
| Remove `..` components and declare the result safe. | Actual lookup can encounter links, mounts, missing objects and denied traversal. |
| Assume an absolute path exists. | A path string is a request or description; verify actual availability separately. |
| Treat a final filename as a global file identity. | Its directory context and object identity matter; names can be reused or linked. |
| Use host paths inside any container or remote service. | Verify the environment's own namespace and mapping. |
| Change permissions immediately when lookup fails. | Check base, intended scope, object type and actual error; do not modify permissions in this module. |
| Follow an unfamiliar link to find out where it leads. | Stop and use the supplied case or an authorized safe route. |

### 11.1 Diagnose a supplied failure (S)

A program expects `data/records.csv` relative to `/lab/dataset`, but its working directory is `/lab`. It reports a missing file.

1. Establish the expected base: `/lab/dataset`.
2. Establish the supplied actual base: `/lab`.
3. Compute the requested path: `/lab/data/records.csv`.
4. Compare with the model tree: intended `/lab/dataset/data/records.csv`; `/lab/data` is absent in this model.
5. Conclude that the working-directory mismatch explains the supplied error. On a real machine this would be a hypothesis until the actual context and object state were verified. Do not infer corruption, delete files or broaden permissions.

The safe engineering response is to document the discrepancy and correct the base configuration in a separately authorized development task. No actual configuration change is required here.

## 12. Independent exercises

Attempt closed notes first. All paths below are hypothetical, and no command execution is requested. Use the §4 tree and ordinary-directory assumptions unless a question explicitly changes them. Give the classification, base, component trace, calculated result and relevant limitations, not just the final string.

### Exercise A — Required six-case mastery

1. Unix cwd `/lab/dataset/data`: `records.csv`.
2. Same cwd: `../docs/notes.txt`.
3. Same cwd: `./../media/tile.png`.
4. Same cwd: `/lab/evidence/inventory.txt`.
5. Windows cwd `C:\lab\dataset\data`: `..\config\config.yaml`.
6. Windows current directory for C unknown: `C:notes.txt`.

Draw a trace for cases 2 and 5. In case 4, state whether the file is inside the dataset inventory root. In case 6, explain what information is missing and how the spelling differs from `C:\notes.txt`.

### Exercise B — Fresh variations

| No. | Scenario and input | Task |
|---:|---|---|
| B1 | Unix cwd `/lab/dataset/docs`, `notes.txt` | Resolve and classify. |
| B2 | Same cwd, `../data/records.csv` | Resolve and trace. |
| B3 | Unix cwd `/lab/dataset/media`, `../config/config.yaml` | Resolve and identify inventory membership. |
| B4 | Same cwd, `../../evidence/inventory.txt` | Resolve and explain case scope versus dataset scope. |
| B5 | Unix cwd `/`, `../../lab/dataset` | Resolve under the root assumptions. |
| B6 | Windows cwd `C:\lab\dataset\docs`, `..\media\tone.wav` | Resolve and classify. |
| B7 | Windows current drive unknown, `\lab\a` | Classify; can it be fully qualified without more context? |
| B8 | Windows conventional `\\server\share\folder\a` | Classify; name two reasons actual lookup might fail. Do not connect. |
| B9 | Unix cwd `/lab/dataset/docs`, `records.csv` | Calculate requested location and assess existence in §4. |

### Exercise C — Required counterexample and lookup errors

1. `/lab/link` points to `/other/sub` as in §8.3. Compute lexical simplification of `/lab/link/../x` and actual lookup in the supplied POSIX model. Draw the two routes and state which leaves the illustrative `/lab` boundary.
2. Why does `/lab/missing/../x` not necessarily behave like `/lab/x`? Assume `missing` does not exist.
3. If `ordinary.txt` is a regular file, what happens when it is used as an intermediate directory component in the stated Linux-style model?
4. Explain why a path that starts with `/lab/` does not establish authorization or even guarantee that the final file resides in the intended workspace.
5. Explain why a path resolution check at one moment cannot prove that the object is unchanged later.

### Exercise D — Safe confirmation and teach-back

Use one route in §9. Record the platform and approved workspace alias, the root concept, proposed base, relative input, derived location, object expectation, observed facts or supplied values, and unknowns. State the stopping conditions. If no safe live route is available, use §9.4 and explain how actual confirmation would be performed in a later authorized lab.

In your own words, explain root versus cwd, name versus object, and syntax versus actual lookup. Explain a data or AI pipeline failure caused by a changed cwd. Do not claim that this activity grants permission to write or passes the module's practical integrity gates.

## 13. Answer key and independent verification

### 13.1 Exercise A

| Case | Answer and reasoning |
|---:|---|
| A1 | Relative: `/lab/dataset/data` + `records.csv` → `/lab/dataset/data/records.csv`. |
| A2 | Relative: parent `/lab/dataset` → `docs` → `/lab/dataset/docs/notes.txt`. |
| A3 | Relative: `.` stays at data, `..` reaches dataset, `media` then `tile.png` → `/lab/dataset/media/tile.png`. |
| A4 | Absolute: start `/`, follow `lab/evidence/inventory.txt`; outside dataset, inside illustrative case. |
| A5 | Relative in Windows model: parent `C:\lab\dataset` → `config` → `C:\lab\dataset\config\config.yaml`. |
| A6 | Drive-relative, not fully qualified. C's directory context is unknown. `C:\notes.txt` has a root separator and does not require that cwd context. |

Compare the traces with §7 and locate the resulting ordinary objects in §4. A6 intentionally has no unique resolved output.

### 13.2 Exercise B

| No. | Expected result |
|---:|---|
| B1 | Relative; `/lab/dataset/docs/notes.txt`. |
| B2 | Relative; parent `/lab/dataset`, then `/lab/dataset/data/records.csv`. |
| B3 | Relative; `/lab/dataset/config/config.yaml`, within dataset. |
| B4 | Relative; ascend media → dataset → lab, then `/lab/evidence/inventory.txt`; within case, outside dataset. |
| B5 | Relative; both parent components leave root unchanged in the stated model; then `/lab/dataset`. |
| B6 | Relative; `C:\lab\dataset\media\tone.wav`. |
| B7 | Rooted on current drive; unknown drive means not uniquely fully qualified. |
| B8 | Conventional fully qualified UNC path; share may be unavailable or access denied (other errors possible). |
| B9 | `/lab/dataset/docs/records.csv`; not present in the supplied tree. String derivation succeeds but actual lookup would fail in that model. |

### 13.3 Exercise C

1. Lexical: `/lab/x`. Actual: `/lab/link` redirects to `/other/sub`, `..` selects `/other`, then `/other/x`. Actual route leaves the illustrative case boundary; do not follow that link on a real system.
2. A real traversal must find `missing` before interpreting the following `..`; the missing component can cause lookup failure.
3. A regular file cannot serve as the traversable directory in the stated model, so the operation fails with a non-directory error.
4. The string alone does not establish actual object resolution, access permissions, links, mounts or the intended scope. Even a normalized string is not a containment proof.
5. Filesystem objects or names may change between inspection and use. The lesson's stable-tree assumption does not provide a production concurrency guarantee.

### 13.4 Exercise D

Accept a real sanitized O observation only if actually performed in a confirmed safe context. A correct alternative explicitly marks S/C/U, never O. The explanation must distinguish the process-visible root from cwd, confirm the base before an operation, distinguish pathname from object identity, identify potential lookup and authorization failures and stop when the target is uncertain. There must be no actual modification. Use a fresh paper variation after a mistaken answer rather than copying these keys.

## 14. Mastery and completion gate

Score each required criterion independently: 0 = incorrect or not demonstrated; 1 = partial or assistance needed; 2 = correct and independent. All checks must receive 2 before Lesson 03. The grouping below operationalizes the roadmap's all-correct requirement; it is not an external certification threshold.

| Required check | Evidence | Score |
|---|---|---|
| 1. Six prescribed cases | All six A answers correct, with base, trace, classification and ambiguity explanation | — |
| 2. Required link counterexample | Both outputs and route explanation correct; explicit safety/containment limitation | — |
| 3. Root versus cwd | Clear distinction, context-dependent lookup explanation and correct repeat from docs (B1/B2) | — |
| 4. Safe path confirmation | Sanitized evidence or correctly labeled supplied alternative, stated unknowns, no unsafe operations; explain how to confirm before a future write | — |

Require 8/8 under this lesson grouping, with no safety/evidence violations. Also resolve fresh exercises B and C correctly after remediation. Demonstrate awareness of current-drive-rooted and UNC forms, mount boundaries and API-dependent behavior without implementation. If inspection is unavailable, the permitted paper route can demonstrate lesson reasoning; actual live integrity/restore competency remains pending until performed during later labs. Do not mark learner mastery simply because you read the examples.

### 14.1 Learning-notes handoff

In your [learning-notes.md](learning-notes.md) Lesson 02 entry, record:

- Date and prerequisite recall result.
- Your own mental model and at least one redrawn mechanism/trace diagram.
- OS and stated path assumptions; input, base and predicted result.
- One independent verification against the supplied tree and one safe working-location confirmation (or correctly labeled alternative).
- Discrepancies, why the initial reasoning was wrong, and the corrected method.
- Engineering transfer example, fresh retest and score.

Do not record full real paths or fabricate observed results. Revisit the examples after 24 hours and one week. Use [practice-questions.md](practice-questions.md) for the lesson's corresponding formative items when that file is available. If you fail a check, revisit the relevant section and independently solve a new variation before retesting.

## 15. Summary and next lesson

A path specifies how an interface should begin and proceed with lookup; it is not an object ID or guarantee of access. Absolute Unix-like paths begin at the process-visible root. Relative paths depend on a contextual base. Conventional Windows fully qualified, drive-relative and current-drive-rooted paths are distinct. `.` and `..` are navigation components interpreted under the applicable rules. Lexical simplification and actual filesystem resolution may diverge, especially around symbolic links and missing or denied intermediate directories. Verify context and intended destination, reject unsafe uncertainty, and keep evidence honest.

**Next lesson after mastery:** [03-file-names-extensions-hidden-files-and-case-sensitivity.md](03-file-names-extensions-hidden-files-and-case-sensitivity.md). It develops how name conventions, suffixes, hidden status and case comparison affect file identification and portability.
