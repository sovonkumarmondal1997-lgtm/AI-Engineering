# 05 — mkdir, touch, cp, mv and Safe Removal

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Lesson:** 05 · **Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](04-pwd-ls-cd-and-path-navigation.md) · [Next lesson](06-cat-less-head-tail-and-file-inspection.md)

> **Essential rule:** A valid command is not necessarily safe. Before every filesystem modification, verify the physical working directory, exact source and destination, ownership, object types, absence of links, authorization and resource budget. Afterward, verify the resulting tree and the bytes that must be preserved. Never use original inputs as disposable targets.

## 1. Introduction and purpose

Imagine preparing a small dataset for an AI application. You need a directory for experiments, an empty file for a future result, a separate copy of the dataset, and a meaningful name for that copy. When the experiment ends, you need to remove only its disposable outputs. These are filesystem operations, not machine learning operations, but getting them wrong can destroy a training dataset, invalidate an experiment or leave an application reading the wrong file.

Lesson 04 taught how to locate objects without modifying their contents. Lesson 05 teaches controlled changes to the filesystem namespace (the names and paths through which objects are accessed), contents and metadata. You will manipulate only synthetic files you created under the module's approved Case G workspace.

| Goal | Command | Typical effect |
|---|---|---|
| Create a directory | `mkdir` | Adds a new directory. |
| Create an empty file if absent, or update timestamps if present | `touch` | Creates a regular file or changes timestamps. |
| Copy a regular file | `cp` | Creates another file or writes into an existing destination; source normally remains. |
| Rename or move an object | `mv` | Changes its name/location, possibly copying across filesystems. |
| Remove a named file | `rm` | Removes a filesystem name; not necessarily recoverable. |
| Remove an empty directory | `rmdir` | Removes the directory if it is empty and permissions permit. |

All six commands can modify filesystem state. Even a command whose name sounds harmless can have effects outside your intended workspace if its arguments are wrong.

### 1.1 Prerequisites and entry diagnostic

Recall Module 06 (storage capacity, durability, backups), Module 10 (directory entries, metadata, paths, links, permissions, atomic rename), and Lessons 03–04 (safe workspace, preflight, command resolution, quoting and physical CWD). CWD means current working directory. No prior programming or administration is needed.

Before continuing, answer without notes:

1. Where does `../logs/events.log` resolve from `ROOT/data` in the link-free Case G tree?
2. Why is the physical working directory important when using relative paths?
3. How is a symbolic link different from an independent file copy?
4. Does status 0 prove that the intended output was created at the intended path?
5. Why can an authorized write fail for an ordinary user, and why is elevation not an acceptable default solution?

Expected reasoning: 1 `ROOT/logs/events.log`; 2 relative paths depend on their starting location; 3 a link references a path rather than necessarily containing copied file bytes; 4 no, inspect the result independently; 5 permissions, filesystem state, capacity or other constraints may prevent the operation; stop and diagnose rather than bypass authorization. Require all five correct before live practice; revisit the relevant prerequisite if needed.

### 1.2 Learning objectives and depth

By completion, independently:

- Create a directory and empty regular file at exact, previously absent paths.
- Explain the difference between file creation and timestamp changes with `touch`.
- Copy a known synthetic input, rename the copy and verify its bytes independently.
- Distinguish file destinations from existing directory destinations and explain overwrite risks.
- Explain same-filesystem rename, cross-filesystem movement and why atomicity is not durability.
- Remove only explicitly identified disposable regular files with confirmation and remove their empty directory.
- Draw accurate before-and-after trees, capture command exit status, verify source integrity and diagnose mismatches without elevation.
- Explain at least three stop conditions and demonstrate an independent safe workflow.

**Depth:** M = independently master exact-path creation/copy/rename/removal, preflight, verification and cleanup; A = explain nested directory creation, directory-tree copying, metadata preservation, non-overwrite variants, cross-filesystem moves, links and open references; D = defer recursive operations, backup systems, production transactional publication, advanced filesystem administration, ACLs (access control lists), secure media sanitization and automated policy enforcement. No recursion or destructive operation on uncontrolled objects is required.

## 2. Files, names, metadata and operations

### 2.1 The object model

In a simplified Linux filesystem model, a directory contains entries mapping names to filesystem objects. The object's metadata describes properties such as type, permissions, owner, timestamps and logical size. A regular file contains bytes; a directory organizes names. A pathname is how a process asks the OS to locate an object. Several names can refer to one object through hard links, whereas a symbolic link stores a pathname reference. A copied regular file normally has its own filesystem object, even when an implementation shares physical blocks through copy-on-write optimization.

```text
Directory entries             Filesystem objects (simplified)
labels.txt -----------------> object A: metadata + file bytes
b.txt      -----------------> object B: metadata + equal file bytes

Rename b.txt to c.txt on the same filesystem:
c.txt      -----------------> object B: same object under new name
labels.txt -----------------> object A: original name and bytes preserved
```

This model assumes independent regular files, no links in the workspace and no concurrent modifications. Actual filesystems may use different structures. An inode is a common Unix-like representation of an object's metadata and identity; it is not the filename itself. Identity numbers are meaningful only with the filesystem context and may be reused after removal.

### 2.2 How commands interact with the OS

```text
Human intent -> shell parses command and expands eligible arguments
             -> resolves utility -> OS-managed process
             -> filesystem path resolution and access checks
             -> directory entry / metadata / file-byte operation
             -> stdout, stderr and exit status
             -> independent verification of names, types and bytes
```

A utility requests services from the operating system (OS) through system calls or libraries. Typical Linux mechanisms include directory creation, opening and reading/writing files, updating timestamps, renaming and unlinking names. Exact system-call sequences vary with versions, file types, filesystem capabilities and optimizations. The shell decides the argument boundaries before the utility receives them; the OS enforces access permissions, not your educational intent.

| Operation | Primary change | Important distinction |
|---|---|---|
| Directory creation | New name and directory object | Parent directory must permit creation. |
| Empty file creation | New name, zero-length file | Not equivalent to resetting an existing file. |
| Timestamp update | Selected metadata | Does not normally replace the data bytes of an existing regular file. |
| Copy | Destination bytes and metadata | Equal bytes do not guarantee identical permissions or timestamps. |
| Rename | Namespace | Can preserve object identity on the same filesystem; not necessarily a data copy. |
| Unlink | Removes a name | Object may remain through another hard link or an open descriptor. |

Directory metadata itself may change when entries are added or removed. Reading an input may update its access timestamp or populate caches. In this lesson, source preservation means the original fixture names and content bytes remain intact; it does not promise that every metadata field is unchanged.

### 2.3 Permissions and storage prerequisites

Creation, deletion and rename typically depend on write and search (execute) permissions on the relevant parent directories, plus additional filesystem, sticky-bit, ACL, mount and security-policy constraints. Reading a source requires applicable read access and directory traversal permissions. Writing an existing file may require different access from removing its directory entry. Owning a file alone does not guarantee that any operation is allowed; access permissions also do not establish authorization.

A zero-byte file still consumes filesystem metadata resources. A file's logical size is not necessarily its allocated disk space. Copying consumes space and may fail even when a source is small, for example if a filesystem has exhausted available inodes, quota or usable capacity. Avoid changing permissions, freeing unknown files or escalating privileges to resolve errors. Later lessons examine permission representations and resource inspection in more detail.

## 3. Execution context and mandatory safety contract

### 3.1 Reference environment

All executable Bash cards inherit this context unless explicitly marked **paper only** or alternate platform. Use an already available, supported Linux distribution running GNU Bash 5.x as an ordinary user. The module reference profile is Debian GNU/Linux 13, Bash 5.2.37, GNU coreutils 9.7, GNU grep 3.11, GNU findutils 4.10.0 and procps-ng 4.0.4; `cmp` belongs to GNU diffutils. This is a reference profile, not a claim that these versions are required or latest. Check installed utility identity and help before using the examples. The expected content is based on exact ASCII-compatible UTF-8, LF (line feed) fixture bytes and `LC_ALL=C`. Assume a private approved local filesystem supporting ordinary Linux directory and permission semantics; no links, shared writers or concurrent operations. Filesystem metadata and diagnostic wording may vary. No package changes, network or installation are needed.

Use the trusted nested teaching Bash session and `ROOT` established by Lesson 03, with its session-local settings (`noclobber`, `umask 077`, controlled glob settings) and Lesson 04's navigation safeguards. If the prior session has ended, re-establish an approved fresh workspace using Lesson 03; never guess a saved path. On WSL 2 use an approved Linux-native filesystem, not host mounts. For macOS or PowerShell use the documented alternatives in §11 and paper traces; live Bash mastery remains separate.

R = read-only inspection of approved sample data (access timestamps/cache may change); S = session-local state; W = exact named workspace write; P = bounded owned process action (not needed in this lesson). Use one command at a time, with no prompt characters copied. Commands shown in separate blocks are not a script. Check status and outcome before proceeding. A status of 0 typically signals command-level success; nonzero meanings are command-specific. Capture `$?` immediately after the target command, before another command changes it. `printf '%s\n' "$?"` displays that status; the displayed number is the preceding command's result, not the status of `printf` itself. Full status and stream concepts come in Lesson 09.

### 3.2 Limits and prohibited operations

- Ordinary user only; effective UID (user identifier) must not be 0. No elevation, privilege bypass or security-policy changes.
- Fresh private approved local workspace. No production, shared, synced, network or host-mounted paths; no symlinks, junctions or other users in the workspace. A directory is an organizational boundary, not an enforced sandbox.
- Maximum 64 files, 16 KiB per file, 2 MiB total logical data including outputs, 3 directory levels per search, 20 lines per preview, at least 100 MiB available before fixture creation. Check enough space before every new write. No CPU or memory stress, large allocations or unbounded operations. Stop foreground observations at 10 seconds and pagers at 30 seconds; no sample background job is needed here.
- Never use recursive or forced removal, wildcard deletion, raw device access, administrator commands, startup modifications, unknown scripts, or arbitrary downloads. Directory-copy recursion is awareness only. Do not intentionally create symlinks or overwrite collisions.
- Work only with the existing Case G inputs and exact new paths listed in the procedure; do not change original data or use input-as-output. Preserve hashes of originals. `-i` is a secondary safeguard, not permission to overwrite. `noclobber` protects some shell redirections; it does **not** protect `cp`, `mv` or `rm`.
- Do not record actual private paths, usernames, hostnames, history, credentials or full environments. Redact evidence to ROOT-relative roles. Do not use real logs. No permanent configuration changes.

### 3.3 Preflight before each mutation

The following is a reusable decision sequence, not an automated authorization mechanism. Repeat it before each W command, including deletion and cleanup.

```text
Intent and predicted tree
        |
        v
Known utility + supported syntax? ---- no ---> STOP
        |
Physical CWD = saved ROOT? ----------- no ---> STOP
        |
Exact parent, source, target verified?
        |                              no ---> STOP
        v
Owner/type/no links/authorization/capacity checked?
        |                              no ---> STOP
        v
Execute one command -> capture status -> inspect exact result
        |                              mismatch ---> STOP and diagnose
        v
Record evidence; admit next operation separately
```

For the whole lab, start at ROOT, not `ROOT/data` or `ROOT/scratch`. Verify using the following read-only checks (R, except the shell test is an evaluation with no filesystem write). Run separately. Check that `ROOT` is nonempty and is the actual saved, private physical path from Lesson 03; do not type a replacement value. A successful string comparison alone is not a confinement proof.

```bash
id -u
pwd -P
```

The first prints numeric effective UID (nonzero required); the second prints the physical working directory. Do not publish these values or the path. Compare locally. If they are unexpected, stop. To verify the recorded value matches, after confirming nonempty ROOT:

```bash
[[ -n "$ROOT" && "$(pwd -P)" == "$ROOT" ]]
```

`[[ ... ]]` is a Bash conditional, `-n` tests a nonempty string, `&&` requires both tests to succeed, `$(...)` captures command output, `==` compares strings here with the right operand quoted, and `"$ROOT"` preserves the path as one value. Expected status 0 and no output only if the check succeeds. If `pwd -P` failed previously, do not rely on the compound check. Stop on nonzero. For any relative source or target, inspect **each relevant existing parent** and the existing object itself using `ls -ld --` or exact Bash type tests. `-d` on GNU `ls` lists the directory object rather than contents; `-l` displays long metadata; `--` terminates option parsing for these supported utilities.

Verify the initial known directories and source:

```bash
ls -ld -- . data scratch data/labels.txt
ls -la -- scratch
```

Confirm the directories are actual owned directories (type `d`, no links), labels is an owned regular file (type `-`, no link), and no unexpected names or modifications exist. `-a` includes hidden names. Check the exact sample contents against the supplied ledger and verify the workspace remains within budget. To check a new path is absent, use both `! -e` and `! -L` (Bash conditional tests), because a dangling symlink can make `-e` false. For the first new target:

```bash
[[ ! -e scratch/lesson05 && ! -L scratch/lesson05 ]]
```

Status 0 means neither an existing target nor a symbolic link was detected by those tests; it does not guarantee access, absence under concurrent changes, or a valid parent. `!` negates a test, `-e` tests existence, `-L` tests whether the final path is a symbolic link. Check parent traversal separately. Reuse the same reasoning for the other explicitly listed new names, with their exact paths. For an existing disposable source, use long metadata plus checks that it is an owned regular file and not a link. If any unexpected entry exists, stop. No test can make an attacker-controlled directory safe in this module.

Check `type -a mkdir`, `type -a touch`, `type -a cp`, `type -a mv`, `type -a rm`, `type -a rmdir`, `type -a cmp` separately to identify the selected commands, and use the relevant installed version/help from Lesson 03. `type -a` is Bash built-in inspection of all known resolutions. If a utility resolves to an unexpected alias/function or unsupported implementation, do not execute it. The GNU external utilities support `--help`, but output may be long: use local documentation and do not capture extensive output in the learning record. If `cmp` is absent, compare the known tiny bytes or use the authorized SHA-256 comparison as a fallback; do not install it.

### 3.4 Post-execution verification

For each mutation, capture the immediate status; inspect exact names, types and expected byte sizes; check absent old name when required (including no dangling link); compare contents if applicable; and record deviations. A skipped overwrite or refused removal can return success on some utility implementations. A copy can also succeed while targeting an existing directory instead of the intended new filename. Do not use status alone. Any unexpected confirmation, error, extra name, ownership change or insufficient capacity vetoes the next mutation. Do not blindly rerun or delete unexpected objects.

## 4. mkdir — create directories

`mkdir` means make directory. A directory allows grouping project files by purpose. Creation adds a directory entry under the parent, creates a directory object, and sets initial permission bits subject to the requested mode, process umask and filesystem policy. A umask masks permissions for new objects; the module's `077` is octal and normally removes group and other permission bits. ACLs and other policy may influence final access. Do not change permissions in this lesson.

General GNU syntax (reference only): `mkdir [OPTION]... DIRECTORY...`. Square brackets denote optional items; `...` denotes repetition. Use one explicit path in live practice. `--` separates options from operands, not from shell expansions.

| Behavior | Meaning and boundary |
|---|---|
| `mkdir -- scratch/lesson05` | Creates one new directory; requires existing suitable parent. Live in §9 only. |
| `-p` / `--parents` | Creates missing parents and tolerates already existing directory components. Paper only. |
| `-m MODE` | Requests specific mode bits for created directory; details depend on implementation. Awareness only; no permission experiment here. |
| `-v` | Reports created directories on GNU; informational output is not verification. |

**Paper trace (do not execute):** `mkdir -p -- scratch/parent/child` with `scratch` existing and `parent` absent creates `parent` then `child` if permitted. If `parent` already exists, it may create only `child`. If both already exist as directories, it can return success without creating anything. If `parent` is a regular file, traversal fails. Parent creation may partially succeed before an error. The `-p` option does not prove freshness or absence of links. The nested directory example is deliberately deferred to paper to keep the exact exercise small.

```text
Before                         After successful paper example
scratch/                       scratch/
                               └── parent/
                                   └── child/
```

The live command in §9 creates only `scratch/lesson05`, once. If the directory already exists, stop rather than treating it as disposable or using `-p` to hide that fact. No output is typical on success; verify status and new directory type/owner, inspect that it is empty.

## 5. touch — create a missing file or update timestamps

`touch` has two important cases. If the named file does not exist, it normally creates an empty regular file when permitted. If the file already exists, it normally updates access time (atime) and modification time (mtime) without clearing its content. Other metadata such as change time (ctime) can also change as a consequence. Ctime is inode/status change time, not generally creation time. Timestamp precision and update policy depend on filesystem and OS. A symbolic link may be followed by default; links are excluded from live work.

| Existing state | Expected normal behavior of GNU `touch` without special options |
|---|---|
| Absent final name, valid writable parent | Create zero-byte regular file. |
| Existing writable regular file containing 21 bytes | Update timestamps; file still has the same 21 bytes. |
| Missing parent | Failure; does not create parent directories. |
| Existing directory | Can update directory timestamps; not an empty-file creation. |

GNU syntax: `touch [OPTION]... FILE...` (reference only). `-a` requests access-time change, `-m` modification-time change, `-c`/`--no-create` avoids creating a missing file; `-c` does not necessarily report missing names as failures. Options for setting specific times exist, but are not needed. Do not use `touch` on original inputs merely to experiment with times. This lesson creates one absent file `a.txt` and verifies zero bytes; no repeated `touch` on that file is required.

```text
Absent a.txt -> touch -> a.txt exists, zero bytes, initial metadata
Existing 21-byte file -> touch -> same data bytes, selected timestamps changed
```

A common misconception is that `touch` behaves like opening an existing file for truncation. It does not. Do not use shell redirection to reset a file; output-redirection safety is covered in Lesson 10. Empty file creation does not imply zero allocated storage or that an application will accept the file's content format.

## 6. cp — copy data safely

### 6.1 File copy and destination interpretation

`cp` means copy. For an ordinary new regular-file destination, it creates a distinct file and transfers source data. The utility may use buffered reads/writes or filesystem-specific optimizations, including copy-on-write when supported. The source normally remains. Equal content does not imply the same filesystem object or metadata. Metadata such as modification time, owner, permissions, ACLs and extended attributes may not all be preserved; default mode behavior depends on source mode, umask, existing destination and filesystem policy. Do not infer ownership or permissions from a hash.

GNU syntax (reference): `cp [OPTION]... SOURCE DEST` or `cp [OPTION]... SOURCE... DIRECTORY`. Our live workflow uses one source and one absent destination.

| Source | Destination before command | Typical GNU interpretation |
|---|---|---|
| `data/labels.txt` | Absent `scratch/lesson05/b.txt` | Creates new `b.txt` with source bytes. |
| Same source | Existing regular `b.txt` | May overwrite destination bytes; unacceptable here. |
| Same source | Existing directory `scratch/lesson05` | Copies under that directory as `labels.txt`; different intent. |
| Same source | Symlink or dangling symlink destination | Behavior depends on options/implementation; stop, never follow. |

### 6.2 Flags and safeguards

| Option | Meaning | Use in this lesson |
|---|---|---|
| `-i` / `--interactive` | Prompt before an overwrite. | Live, secondary guard; unexpected prompt means answer no and stop. |
| `-n` / `--no-clobber` | Where supported, skip overwriting an existing target. | Awareness: status/deprecation vary; check installed help. |
| `-T` / `--no-target-directory` | GNU-specific treatment of final operand as ordinary destination rather than target directory. | Awareness only; does not prove absence or authorization. |
| `-p` | Preserve selected attributes where possible. | Awareness; not necessary for equal bytes. |
| `-R` / recursive copying | Traverse directories and copy their contents. | Paper only. Link handling, metadata and size need additional controls. |

Options are utility-specific. The same letter can mean something else in another program. `cp -i` does not simulate a copy; with an absent destination it performs a real write without confirmation. It does not prevent all alternate destination interpretations. Check both source and destination **before** the copy. The live command is exactly `cp -i -- data/labels.txt scratch/lesson05/b.txt` after admission. If the destination exists, never approve overwrite in this module, even if the prompt appears to name the right file. If a copy fails, an incomplete destination may remain; stop and inspect rather than blindly rerunning.

### 6.3 Paper directory copy

The conceptual operation `cp -R` can duplicate an entire directory tree; it must choose how to treat links, existing destinations, special files, metadata and mount boundaries. Example tree only, not a command to execute:

```text
Before                     After hypothetical directory copy
source/                    source/
└── labels.txt             └── labels.txt
                           copy/
                           └── labels.txt
```

This is awareness, not a practical requirement. Directory trees can consume unbounded resources if their contents are not known. The module deliberately uses only a single regular-file copy, not recursive directory operations.

## 7. mv — rename or move an object

`mv` means move. A rename changes an object's name; a move changes its parent directory or location (and may also change its name). A file or a directory can be renamed or moved when authorized. The selected exercise moves a regular file to a new name within one directory.

### 7.1 Same filesystem versus cross-filesystem

```text
Same filesystem (simplified rename):
  directory/b.txt -> object B
  rename succeeds
  directory/c.txt -> object B       old name absent

Cross-filesystem move (simplified usual fallback):
  filesystem A/source -> read bytes and relevant attributes
                              |
                              v
  filesystem B/destination -> copy
                              |
                 after successful copy, remove source
```

On a typical Linux filesystem, a successful same-filesystem `rename` can atomically change namespace visibility. Atomic means observers do not see a partially performed rename under the operation's applicable semantics. It does not guarantee a durable result after power failure, atomicity of an entire multi-step workflow, or prevention of overwrites. Across filesystems, rename may fail with a cross-device error; GNU `mv` commonly falls back to copying and then removing the source if the copy succeeds. This is not a single atomic rename. Failures or interruptions can leave partial results or both names, and metadata preservation is subject to capability and permissions. No cross-filesystem movement or crash experiment is allowed here.

### 7.2 Destination and overwrite behavior

`mv [OPTION]... SOURCE DEST` is reference syntax. Existing directory destinations may cause the source to move into that directory. An existing regular-file destination may be replaced if the operation is allowed. Renaming a directory can affect all its descendant paths; do not move directory trees in the live lesson. `-i` requests confirmation before overwrite; `-n` where supported skips replacement, with version-dependent status; GNU `-T` is awareness only. No overwrite is authorized. With the verified absent destination, `mv -i -- scratch/lesson05/b.txt scratch/lesson05/c.txt` should rename the copy. Check that `b.txt` is gone, `c.txt` is present as a regular file and has equal bytes to the original labels. Never move `data/labels.txt` itself.

## 8. rm and rmdir — narrowly scoped removal

### 8.1 Removing a name is not secure erasure

`rm` normally unlinks named files. On Unix-like filesystems, this removes a directory entry. If no other hard links or open references remain, the object's storage can eventually be reclaimed. A process that already has an open file descriptor may continue using the object after its name disappears. This is conceptual background only; do not create links or hold files open to test it here.

```text
Name -> object -> bytes
  |
  +-- unlink removes this name

Other hard links/open descriptors may still reference the object.
Even after reclamation, backups, snapshots or device behavior may retain data.
```

Deletion is not guaranteed secure erasure, and terminal removal typically does not send files to a recoverable trash/recycle bin. Do not test recovery or sanitization. If accidental removal occurs, stop other writes and seek authorized recovery from known backups; success is not guaranteed. Prevention is much more reliable.

### 8.2 Exact target removal

GNU syntax: `rm [OPTION]... FILE...`. Our allowed command is `rm -i --` with one exact disposable regular file operand at a time, only the names created in §9 or the separately verified Lesson 03 scratch copy. `-i` asks before each removal; confirm yes only after checking that the prompt corresponds to the exact intended disposable file. No answer is authorized for an unexpected name or an original input. Refusal or errors require post-checks. Do not provide automated yes responses, wildcard patterns or forced options.

`rmdir` removes an empty directory, subject to permissions. It is not a directory-tree deletion utility. If the directory contains anything (including a hidden file), `rmdir` should fail. Do not use the parent-removal option or force the operation. Inspect the exact directory read-only and stop; do not remove extra files just to make the command succeed.

| Operation | Behavior | Lesson rule |
|---|---|---|
| `rm -i` | Confirmation before named removal | One verified disposable regular file only. |
| Recursive removal | Walks directory contents and removes names | Prohibited, paper reasoning only. |
| Forced removal | Can suppress prompts and ignore missing targets depending on options | Prohibited. |
| `rmdir` | Removes only empty named directories | Verify emptiness and exact name first. |

### 8.3 Shell expansion and option-like filenames

The shell interprets an unquoted wildcard before `rm` receives the argument list. In a directory containing multiple names, an apparent pattern can become several operands. An option terminator such as `--` prevents GNU option parsing of later arguments, but does not prevent shell expansion. Never combine wildcards with deletion. Use exact quoted paths when they contain spaces or special characters. For example, paper-only `scratch/name with space.txt` requires quotes around the entire operand if referenced as one literal name. A name beginning with a dash can be mistaken for an option; supported `--` or an explicit `./` prefix disambiguates, but our actual fixture has no such name. No new special-character or option-like files are needed.

| Paper operand | Shell/utility consequence |
|---|---|
| `'name with space.txt'` | One literal argument; quote characters normally removed during parsing. |
| `name with space.txt` | Three words in ordinary Bash input; not one filename. |
| Unquoted `*.txt` | May expand to several matching filenames before utility execution. |
| Quoted `'*.txt'` | Literal asterisk and characters; not glob expansion. |
| `--` followed by `-name` | GNU utility treats later operand as name, not option, if documented. |

Do not execute any wildcard removal demonstration. Expanded syntax and regular expressions are taught in Lessons 07 and 11. Quotes are not a security boundary: a quoted path can still be outside ROOT or a link.

## 9. Guided practical — create, copy, rename, verify and clean up

### 9.1 Admit the exact Case G fixture

Use the existing verified Case G workspace from Lesson 03, not the curriculum repository itself. Do not recreate the fixture inside an existing root. If the original G workspace is unavailable, prepare a fresh one using Lesson 03, preserving its exact bytes. The following tree represents the baseline (seven original regular files, five subdirectories):

```text
ROOT/
├── data/
│   ├── .note
│   ├── labels.txt
│   ├── name with space.txt
│   ├── note.txt
│   └── numbers.txt
├── logs/
│   └── events.log
├── out/                    (empty)
├── scratch/                (empty for this workflow)
└── scripts/
    └── report.sh
```

The `report.sh` file is a supplied script; do not execute it in this lesson. The authoritative input `data/labels.txt` contains exactly these five LF-terminated lines (S):

```text
api
worker
api
db
db
```

Calculate its logical size before proceeding: `api` 3 + LF 1 = 4 bytes; `worker` 6 + LF 1 = 7; second `api` = 4; each `db` = 3. Total `4 + 7 + 4 + 3 + 3 = 21` bytes. All are ASCII characters, each occupying one byte in UTF-8. The copy will also contain 21 bytes. At peak, `a.txt` is 0 bytes and `b.txt` or `c.txt` is 21 bytes, so this workflow adds at most 21 logical file-content bytes, not counting filesystem metadata, and at most two regular files. With all original inputs the file count reaches nine, comfortably below the 64-file limit. These are calculated predictions, not measured disk consumption.

The earlier safety lesson may have left one known disposable copy `scratch/labels-copy.txt`. The original workflow requires an empty `scratch`. Prefer a fresh verified G root if the earlier copy cannot be confidently identified. Alternatively, remove only that exact learner-created copy after §3.3 preflight, verifying regular-file type, ownership, no links, no other unexpected entries, your own creation record and byte equality to the original (the `cmp` procedure in §9.6). Only then, if you explicitly consent to discarding it, execute the following single W command and manually confirm the matching prompt:

```bash
rm -i -- scratch/labels-copy.txt
```

Capture its status; inspect `scratch` using `ls -la -- scratch`. Expect only `.` and `..` when empty. Do not remove any other name to obtain an empty directory. If the copy is absent, skip this optional step; if unrecognized or unexpectedly changed, stop and use a fresh approved root or paper route. Retain the original seven inputs and the separate learning journal.

Before the guided workflow, verify physical ROOT, commands, all fixture types and bytes, and check space. Use this exact read-only integrity check (R) for the seven original files; do not invoke it until you know every operand is a regular nonlink sample. SHA-256 is a cryptographic digest algorithm; `sha256sum` reads bytes and prints digest and filename, not file contents. A matching digest strongly supports byte equality, not source authenticity or unchanged metadata. `--` ends option parsing. Expected success status 0 and seven digest lines. If unavailable, use exact small trusted content inspection, including the supplied script as text, and record the limitation.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

Compare with the original Case G ledger (C/S):

| Relative path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

Total 662 logical original bytes; peak 683 bytes with the guided outputs (metadata excluded). If any digest differs, record the mismatch; do not overwrite a fixture to force a match. Use a fresh admitted case or seek clarification. Do not claim verified learner evidence from these supplied expected hashes alone.

### 9.2 Step 1 — create one directory

**Intent (W):** create `scratch/lesson05`, a new child of `scratch`. Required CWD is physical ROOT. Input is the existing owned empty `scratch` directory. Verify no links at any component and the final name absent, with the exact test in §3.3. Check installed GNU `mkdir`. Do not proceed on unexpected state.

```bash
mkdir -- scratch/lesson05
```

`mkdir` creates a directory; `--` ends options; `scratch/lesson05` is a single relative operand. Expected [C/S]: status 0, normally no stdout, newly created directory. If it already exists or parent missing/denied, stop; no `-p` repair. Immediately capture status using the method in §3.1. After verifying status, inspect:

```bash
ls -ld -- scratch/lesson05
ls -la -- scratch/lesson05
```

Read-only R; expected type `d`, owned, no links and only dot entries. Mode normally `drwx------` with the selected ordinary local permissions and umask, but confirm rather than assume. Directory metadata size is not the sum of its file bytes. Verify separately that `scratch` contains only `lesson05` besides dot entries.

### 9.3 Step 2 — create one empty file

**Intent (W):** create an absent regular file called `a.txt` inside the newly verified directory. Recheck ROOT, parents `scratch` and `scratch/lesson05`, ownership, type, absence and budget. Expected `a.txt` absent and no link. Do not run this command if it exists; `touch` could modify its timestamps rather than create it.

```bash
[[ ! -e scratch/lesson05/a.txt && ! -L scratch/lesson05/a.txt ]]
```

Interpret status 0 as the expected absence under the admitted conditions. Nonzero or unexpected error: stop. Then run separately:

```bash
touch -- scratch/lesson05/a.txt
```

`touch` is the utility, `--` ends options, and the final operand is exact. Expected status 0 and normally no stdout, file created at that name. Capture status. Verify the type, ownership, no link and logical byte size:

```bash
ls -l -- scratch/lesson05/a.txt
```

Expect a regular file of size 0. The ordinary local mode is commonly `-rw-------` with the selected umask; do not rely on a fixed owner, timestamp or column width. If the file is nonempty, a directory, a link or not owned, stop. Do not truncate it or repeat `touch` to conceal the discrepancy.

### 9.4 Step 3 — copy the original labels to a new name

**Intent (W):** create a separate disposable `b.txt`, byte-equal to the original 21-byte `data/labels.txt`. Recheck §3.3: source exact, regular, owned, nonlink, expected digest; destination absent and no link; both parents valid. Verify 21 bytes fit within remaining budget. Read command syntax before acting.

```bash
[[ ! -e scratch/lesson05/b.txt && ! -L scratch/lesson05/b.txt ]]
```

Expected test status 0. Then execute separately:

```bash
cp -i -- data/labels.txt scratch/lesson05/b.txt
```

`-i` prompts before overwrite, `--` ends options, first operand is source, second is destination. A fresh destination needs no prompt. Expected status 0 and normally no stdout. Unexpected prompt: decline and stop. Capture status, then inspect both paths:

```bash
ls -l -- data/labels.txt scratch/lesson05/b.txt
```

Expect two regular files of 21 bytes, original remains, destination is exactly `b.txt`. Check copy equality before further mutation using the following read-only `cmp` (GNU diffutils), which compares two files byte by byte. `--` ends options; the two paths are inputs. Expected status 0 and no ordinary output for equal content; 1 if different, 2 if trouble in GNU cmp. If status is not 0, do not rename or retry the copy; diagnose and retain sanitized evidence. If the tool is missing, use the approved exact bytes or digest check.

```bash
cmp -- data/labels.txt scratch/lesson05/b.txt
```

Capture the immediate status. This check compares bytes, not identities or timestamps. Record that the source is still present and its expected digest matches the original ledger.

### 9.5 Step 4 — rename only the copy

**Intent (W):** rename `b.txt` to `c.txt` within `scratch/lesson05`. Recheck physical ROOT, all relevant parents, `b.txt` regular owned nonlink, known 21-byte disposable content, and that `c.txt` does not exist (including dangling links). Do not move the original labels. The selected local filesystem case is expected to support a same-directory rename; no cross-filesystem exercise.

```bash
[[ ! -e scratch/lesson05/c.txt && ! -L scratch/lesson05/c.txt ]]
```

After status 0 and all other admissions:

```bash
mv -i -- scratch/lesson05/b.txt scratch/lesson05/c.txt
```

`mv` is move/rename, `-i` asks before replacing, `--` ends options, operands are the exact old and new names. Expected status 0, no ordinary output and no overwrite prompt. Decline any unexpected prompt and stop. Capture status. Verify that the old name is absent and not a link:

```bash
[[ ! -e scratch/lesson05/b.txt && ! -L scratch/lesson05/b.txt ]]
```

Expect status 0; inspect the final tree using the next step. If both names exist, neither name exists, a link appears, or destination becomes an unexpected directory, stop. A successful status cannot make such a result acceptable.

### 9.6 Step 5 — verify tree and equal bytes

**Intent (R):** establish task success independently of utility status. Check exact parents and object types before reading. No elevated privileges, no new writes.

```bash
ls -la -- scratch/lesson05
cmp -- data/labels.txt scratch/lesson05/c.txt
```

Execute the two commands separately and capture status after each. `ls -la` includes hidden entries and long metadata; expect only `.` and `..` plus the two regular files. `cmp` requires readable regular-file inputs; expected status 0, no ordinary output. Compare source and copy hashes as another check:

```bash
sha256sum -- data/labels.txt scratch/lesson05/c.txt
```

Expected digest on each line is `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a`. Actual status and observations must be recorded separately. The original fixture is still intact; compare the full seven-entry digest ledger before and after cleanup. Do not compare private paths or copy metadata into shared notes.

```text
After mkdir            After touch           After cp            After mv
scratch/               scratch/              scratch/            scratch/
└── lesson05/          └── lesson05/         └── lesson05/       └── lesson05/
                           └── a.txt             ├── a.txt           ├── a.txt
                                                 └── b.txt           └── c.txt
                           (0 bytes)             (0, 21 bytes)        (0, 21 bytes)
```

At every step, `data/labels.txt` remains outside `scratch`, with original bytes. Optional metadata comparison is read-only: use `ls -l -- data/labels.txt scratch/lesson05/c.txt`. A difference in timestamps need not indicate different contents. Do not require exact output spacing, colors, owner IDs or times. `cmp` and SHA-256 are content checks; neither proves filesystem durability or authenticity.

### 9.7 Step 6 — controlled cleanup of the exact disposable names

Cleanup is a new W operation and must be separately authorized. Do not clean until your evidence is recorded. The target files are your own newly created sample outputs, not the curriculum or original inputs. Check physical ROOT and every parent again, verify each target is an owned regular nonlink file created by you and is the expected content (0 bytes for `a.txt`, equal 21 bytes for `c.txt`). If anything differs, stop; never delete a surprising object just because of its name.

First remove only the exact `a.txt`:

```bash
rm -i -- scratch/lesson05/a.txt
```

`-i` requests interactive confirmation; `--` ends options; final operand is the exact disposable name. Read the prompt and manually answer yes only if it refers to that exact file and you consent. Otherwise answer no and stop. Do not automate confirmation. Expected accepted removal: status 0, no ordinary output apart from possible prompt (often stderr), and name absent. Capture status and verify absence, including no link:

```bash
[[ ! -e scratch/lesson05/a.txt && ! -L scratch/lesson05/a.txt ]]
```

Repeat preflight independently for `c.txt`. Confirm its content and that original `data/labels.txt` still exists and matches the expected digest. Then remove only the known copy:

```bash
rm -i -- scratch/lesson05/c.txt
```

Manually confirm exact target only. Capture status and verify:

```bash
[[ ! -e scratch/lesson05/c.txt && ! -L scratch/lesson05/c.txt ]]
```

After both removals, inspect the directory (`R`):

```bash
ls -la -- scratch/lesson05
```

Expected only `.` and `..`. Do not proceed if any additional entries exist; hidden entries also count. Recheck ROOT, parent and directory ownership/type/no links, and explicit consent. Then remove the now-empty exact directory (`W`):

```bash
rmdir -- scratch/lesson05
```

`rmdir` removes an empty directory, `--` ends options, final operand is the exact directory. Expect status 0 and no ordinary output. If nonempty or denied, stop and inspect; no recursion, force, or escalation. Capture status. Verify final tree with:

```bash
ls -la -- scratch
```

Expect empty scratch apart from dot entries. Check absence of the removed name, including links:

```bash
[[ ! -e scratch/lesson05 && ! -L scratch/lesson05 ]]
```

Repeat the original seven-file digest command in §9.1, compare to the baseline, and confirm the original directory tree still has the five intended subdirectories and seven original regular files. Verify physical ROOT and leave the shell there for Lesson 06. Do not remove the whole workspace now; follow Lesson 03's authorized final GUI cleanup at the appropriate time. The curriculum tree and learning journal are separate and must remain untouched.

```text
Before removal            After a.txt removed      After c.txt removed      After rmdir
scratch/                  scratch/                 scratch/                 scratch/
└── lesson05/             └── lesson05/             └── lesson05/             (empty)
    ├── a.txt                 └── c.txt                 (empty)
    └── c.txt
```

## 10. Troubleshooting and decision-making

A diagnostic message is evidence about an attempted operation, not a guarantee of cause. Record command identity, working-directory role, expected state, exact safe operand, immediate exit status and sanitized output. Recheck using read-only inspection before deciding. Do not force errors on sensitive paths.

| Observation | Likely explanation to investigate | Safe response |
|---|---|---|
| `mkdir` reports already exists | Name is occupied by an existing object. | Stop; inspect type/ownership. Do not reuse with `-p`. |
| `touch` reports missing parent | Wrong path or absent directory. | Check physical ROOT and parents; do not create arbitrary directories. |
| `cp` asks to overwrite | Destination exists or interpretation changed. | Answer no and stop; verify exact target and prior records. |
| `cp` succeeded but `b.txt` is absent | Target might have been interpreted as a directory or wrong path. | Inspect known scope and record mismatch; no blind retry. |
| `cmp` returns 1 | Data differs. | Preserve evidence; check source identity, exact bytes and destination; no overwrite repair. |
| `cmp` returns 2 | Trouble such as a missing/unreadable path. | Verify both input paths and access; no elevation. |
| `mv` reports failure | Permissions, invalid path, collision, filesystem conditions. | Inspect both old and new names; do not assume source remains unchanged. |
| `rm -i` was declined | No authorized deletion occurred for that target. | Verify it remains; stop rather than repeat automatically. |
| `rmdir` reports not empty | One or more entries remain. | List the exact directory including hidden entries; do not delete extra objects. |
| No space left or quota error | Capacity, inode or policy limit may have been reached. | Stop writes; do not delete system data; seek authorized support. |
| Permission denied or read-only filesystem | Current access/policy does not permit operation. | Stop, record sanitized failure, consult authorized support. |
| Unexpected link or path outside ROOT | Scope not established. | Stop all mutations; do not traverse or remove the link. |

### 10.1 Deliberate failure reasoning (paper only)

You do not need to cause destructive collisions to learn from them. Predict the outcome for these supplied situations:

1. `scratch/lesson05` is occupied by a regular file before creation. The intended directory creation is not admitted; existing object is not disposable merely because of its name.
2. `b.txt` is an existing directory before copying. GNU `cp` might copy `labels.txt` into that directory; this is not the desired new filename. Reject before execution.
3. `c.txt` is a dangling link. A simple existence check may be false. The link check and parent verification veto execution.
4. `lesson05` contains a hidden note at cleanup. Directory is not empty; refuse removal, even if ordinary `ls` omitted the note.
5. Copy returns 0 but the digest differs from the original ledger. Task verification fails, regardless of status. Check input identity and environment; do not publish the copy as a valid artifact.

Do not deliberately create these scenarios in your actual case. The lesson evaluates reasoning, not dangerous experimentation.

## 11. Platform-specific alternatives and trade-offs

### 11.1 Windows PowerShell (FileSystem provider)

Windows PowerShell 5.1 and modern PowerShell 7.x are different runtime versions. Cmdlets use named parameters and object-oriented output; their aliases may resemble GNU utilities but their syntax and provider behavior are not identical. The FileSystem provider must be selected, and version-specific `Get-Help` and `Get-Command` must be checked. For this module, alternate-platform mutation examples are **paper-only**; use the approved GUI for simple learner-owned file organization if needed, then complete live GNU Bash assessment in an authorized Linux environment. No automatic translation of recursive or forced options.

| Intent | PowerShell cmdlet (awareness) | Important difference |
|---|---|---|
| Create directory | `New-Item` with `-ItemType Directory` | Exact path, provider and existing destination semantics matter. |
| Create missing file | `New-Item` with `-ItemType File` | Not equivalent to updating timestamps with GNU `touch`. |
| Copy file | `Copy-Item` with `-LiteralPath` and `-Destination` | Literal source path avoids wildcard processing; destination interpretation still matters. |
| Move/rename | `Move-Item` with `-LiteralPath` and `-Destination` | Existing destination and provider semantics differ. |
| Remove file | `Remove-Item` with `-LiteralPath` and `-Confirm` where supported | May be irreversible; not a guaranteed trash operation. |
| Empty-directory removal | GUI after inspecting exact directory | `Remove-Item` is not simply GNU `rmdir`; do not assume an emptiness safeguard. |

`-WhatIf` can describe proposed actions for cmdlets supporting it without performing the intended change. It is not a guarantee that a later real command will succeed or that the environment remains unchanged. `-Confirm` requests confirmation for supported cmdlets; it does not prove authorization. PowerShell `-Force` is cmdlet/provider-specific, not a substitute for Unix force semantics. Do not use it here. Use Lesson 02's existing read-only inspection alternatives; never point them at sensitive real data. The GUI route must obey the same exact target, absence, ownership, no-link, capacity and source-preservation checks. Moving an item to trash is different from permanent deletion and may depend on filesystem and environment. No OS changes are required.

### 11.2 macOS and Unix-like alternatives

macOS commonly uses Zsh and BSD-derived utilities. Basic directory creation, file creation, copy, rename and empty-directory removal concepts are similar, but long flags, option behavior, timestamp and metadata support can differ. Check local manual pages, actual command resolution and platform assumptions before using any option. Do not transplant GNU-specific `-T` or long flags. Use paper traces or GUI alternative until the Bash/GNU route is available. A macOS terminal session does not itself establish GNU compatibility. WSL and VMs require the approved Linux-native private workspace and no host shares (Lesson 02); do not attempt installation or configuration now.

## 12. Independent practice and evidence

### 12.1 Independent challenge (fresh Case G workspace)

Complete this after the guided workflow and its checks, with closed lesson instructions for command selection. Use a **fresh** approved G root with the same authoritative seven input files prepared by Lesson 03; this is another instance of G, not the distinct independent Case I fixture reserved for the integrated lab. Do not overwrite the earlier root or mix cases. If a new root is unavailable, do a paper trace and record live task U; do not claim mastery from it. Keep both roots within the module's approved resource limits individually and ensure total space remains adequate. No new curriculum files are introduced.

**Task:** Starting at verified ROOT with empty scratch, independently create the directory `scratch/lesson05`, create a zero-byte `a.txt`, copy the original `data/labels.txt` to new `b.txt`, rename only that copy to new `c.txt`, verify size and equality, record evidence, then remove only the known `a.txt` and `c.txt` with manual confirmation and remove the empty `lesson05` directory. Use the same exact paths and safety limits; no alternative destructive workflow. The repeated case tests independent execution, not memorization of arbitrary new commands.

Before executing, write predictions for the commands and expected tree for each stage. Then independently perform preflight, one command at a time, capture status and verify. Stop on unexpected state. Record original digests before and after. Explain what you would do if the copy destination was a directory, if a link appeared, or if deletion failed. Do not produce any of these failures deliberately. Finish at verified ROOT. Compare your independently derived workflow with the guided sequence only after completing the predictions. Required results: exact new names, a zero-byte `a.txt`, 21-byte verified `c.txt`, absent `b.txt`, no extra entries, all original hashes preserved, and scratch empty after admitted cleanup. No student data or real system information is needed.

### 12.2 Engineering evidence journal

Use the existing [learning journal](learning-notes.md), Lesson 05 record. Keep observations separate from supplied predictions. Evidence labels: O actual learner observation; D documentation-supported; C calculated/manual prediction; S supplied synthetic input/trace; V tested reference implementation (not your execution); I inference; U unavailable. Record only sanitized roles and relative paths, and do not fabricate observations.

| Stage | Preflight evidence | Predicted result (C/S) | Observed result (O/U) | Immediate status (O/U) | Independent check (O/U) |
|---|---|---|---|---|---|
| Baseline | | Seven inputs; empty scratch | | | Digest ledger |
| mkdir | | New empty directory | | | Exact type and listing |
| touch | | New a.txt, 0 bytes | | | Exact file type/size |
| cp | | New b.txt, 21 bytes; source remains | | | cmp / digest |
| mv | | c.txt, 21 bytes; no b.txt | | | Old name absent, cmp |
| rm a.txt | | Exact disposable name removed | | | Absence incl. link check |
| rm c.txt | | Exact copy removed; source remains | | | Absence incl. link check |
| rmdir | | Empty lesson05 directory removed | | | Final scratch and ROOT |
| Final integrity | | Seven original digest matches | | | Original ledger comparison |

Include command version, one before/after tree, justification of safe scope, a corrected misconception, any discrepancy with explanation and remediation, and your confidence score. Actual observation fields must remain blank until your work is performed. A status-only record is incomplete. If no live environment is available, report C/S/D evidence and mark live fields U.

### 12.3 Worked reasoning record (supplied, not a learner observation)

Intent: rename the disposable 21-byte copy. Predicted command: `mv -i -- scratch/lesson05/b.txt scratch/lesson05/c.txt`. Effect W. Precondition: verified physical ROOT; original source untouched; exact owned nonlink b.txt; absent c.txt. Expected [C/S]: no overwrite prompt, status 0, b.txt absent, c.txt regular and 21 bytes. Independent checks: exact listing, old name absent including dangling link, byte comparison against labels, original digest. Inference I: a same-directory move on the selected filesystem should be a rename, but byte equality alone does not prove implementation or object identity. Actual outputs [O]: not supplied; record after execution. Failure veto: any unexpected prompt or path prevents advancing.

## 13. Real engineering applications, trade-offs and misconceptions

### 13.1 Applications across the curriculum

| Discipline | Transfer of this lesson | Later depth, not required now |
|---|---|---|
| Software Engineering | Separate source, build output and test artifacts; verify exact filenames. | Build automation, release workflows and transactional artifact handling. |
| Data Engineering | Preserve raw input; create separate transformation outputs and validate byte-level copies. | Data lake versioning, dataset manifests, distributed storage and schemas. |
| Backend & Distributed Systems | Understand configuration and log file paths; reason about rename and readers holding open files. | Atomic publication patterns, service recovery and consistency across hosts. |
| DevOps, SRE and Platform Engineering | Controlled deployment artifacts and cleanup; stop on unexpected files or insufficient space. | CI/CD, infrastructure automation, backup and rollback procedures. |
| Machine Learning and Deep Learning | Preserve training inputs and organize experiment outputs/checkpoints. | Reproducible experiments, checkpoint durability and model artifact versioning. |
| MLOps and ML Platform Engineering | Distinct input/output locations; evidence of artifact integrity. | Model registries, promotion gates, storage retention and provenance. |
| Generative AI and LLM Engineering | Separate source documents, evaluation artifacts and generated results. | Retrieval ingestion pipelines and reliable deployment. |
| AI Agent and Agentic AI Engineering | Restrict file tool actions to exact authorized operands; validate before and after. | Enforced sandboxing, action authorization, approval policies and rollback. |
| AI Infrastructure Engineering | Avoid uncontrolled copies, resource consumption and unsafe cleanup on compute hosts. | Distributed filesystems, accelerator storage and capacity planning. |
| Full-Stack AI Engineering | Manage local source and build artifacts separately. | Deployment packaging and persistent application data. |
| AI Solution Engineering and Architecture | Demonstrate reproducible, scoped file operations and evidence. | Enterprise acceptance tests, governance and auditability. |

A common engineering pattern is **preserve the input, create a distinct output, validate the output, then perform separately authorized cleanup**. This lesson introduces that reasoning, not a production backup strategy or a guarantee of transactional durability.

### 13.2 Trade-offs

| Approach | Advantage | Limitation |
|---|---|---|
| Exact single-file copy | Easy to reason about and verify. | Copies can consume additional space; metadata may differ. |
| Rename within one filesystem | Often avoids copying data and can atomically change a name. | Does not guarantee crash durability or safe replacement. |
| Interactive confirmation | Adds a human checkpoint. | Prompt may not appear for absent destinations; humans can make mistakes. |
| Non-overwrite option | Helps avoid replacing existing target. | Behavior/status varies; does not substitute for path and type verification. |
| GUI trash | May allow recovery on some filesystems. | Not guaranteed, may not be available; still requires correct target. |
| Exact digest comparison | Strong evidence of equal bytes. | Does not prove provenance, metadata equality or intended path alone. |

### 13.3 Common mistakes

| Misconception | Correction |
|---|---|
| `touch` always makes a file empty. | Existing file contents normally remain; timestamps may change. |
| `mkdir -p` proves a directory was created. | It can succeed when directories already exist. |
| `cp` and `mv` behave the same. | Copy retains source; move changes location/name and may remove source after cross-filesystem copying. |
| `cp -i` is a dry run. | It performs a real copy and only prompts for overwrite in applicable cases. |
| `--` prevents wildcard expansion. | It affects utility option parsing; expansion occurs earlier in the shell. |
| A destination absent by `-e` cannot be a link. | A dangling link may not satisfy `-e`; inspect `-L` and parents too. |
| Same-size files are necessarily identical. | Different bytes can have the same size; use byte comparison. |
| Status 0 is proof of correct artifact. | Verify tree, bytes and source preservation. |
| `rm` sends files to the trash. | Ordinary terminal removal often unlinks directly. |
| File removal securely erases data. | Other references, snapshots, backups and storage behavior may retain data. |
| `rmdir` removes a nonempty tree. | It requires an empty directory. |
| Elevation fixes ordinary errors safely. | Authorization comes first; diagnose or stop. |
| A private folder is a security sandbox. | It is an organizational boundary; the shell may still access other paths. |

## 14. Assessment and measurable mastery

### 14.1 Closed-notes knowledge check

1. Distinguish directory creation, empty-file creation and timestamp modification.
2. Explain the behavior of `mkdir -p` when both requested directories already exist.
3. Predict the byte size of a new `touch` target and of an existing 21-byte file after ordinary `touch`.
4. Compare `cp` and `mv`, including the existing-directory destination case.
5. Explain why a same-filesystem rename may be atomic but a cross-filesystem move is not a single atomic rename.
6. Explain why interactive confirmation and status 0 do not replace preflight and post-checks.
7. Calculate the total logical bytes of the five LF-terminated lines in `labels.txt`; what is the peak additional logical content size of this workflow?
8. Explain the meaning of `cmp` statuses 0, 1 and 2 in GNU diffutils.
9. Distinguish removal of a directory entry, reclamation of storage and secure erasure.
10. Explain why recursive, forced and wildcard removal are prohibited in this module and why `rmdir` fails for a hidden file.
11. Explain how to check for a dangling link at a proposed destination; why does `--` not prevent globbing?
12. Give three conditions that require stopping and describe safe recovery or escalation, without elevation.

**Answer guide:** 1 directory object/name versus new zero-length regular file versus metadata update; 2 can succeed without new creation; 3 0 and 21 bytes respectively under ordinary regular-file conditions; 4 copy creates independent destination bytes while source remains, move changes name/location, existing directory may receive source basename; 5 rename changes namespace under applicable semantics, cross-filesystem fallback normally copies then removes and is not one atomic operation; neither ensures durable storage; 6 prompt may be absent/skipped, status reflects utility-specific semantics, independently verify exact tree/content; 7 21 bytes, additional 21 logical bytes excluding metadata; 8 equal, different, trouble; 9 name removal not necessarily final reference removal or media sanitization; 10 uncontrolled expansion/traversal/suppressed prompts may cause irreversible loss; a hidden entry still prevents emptiness; 11 both absence and nonlink checks plus parents, shell expands before utility sees operands; 12 e.g. wrong physical CWD, unexpected link or target, unexpected prompt, insufficient space, permission error, digest mismatch: stop writes, inspect known scope only, record sanitized evidence and seek authorized support or fresh approved case.

Target for formative practice: at least 10/12 with questions 4–6 and 9–12 all correct; this is a lesson-specific educational threshold, not a replacement for the module's overall mastery gates. Revisit incorrect answers. The independent practical gate is mandatory even if every knowledge answer is correct.

### 14.2 Required mastery gates

Use the roadmap's 0–2 scale: 0 cannot explain/do, 1 needs guidance, 2 independently demonstrates with reasoning and evidence. No score 2 from copying a completed example without independent prediction and verification.

| Competency | Required evidence | Gate |
|---|---|---|
| Command semantics | Correctly distinguish mkdir, touch, cp, mv, rm and rmdir, including metadata and namespace effects. | Independent score 2 |
| Preflight | Verify physical ROOT, command identity, exact parents/types/owner, absent new target/no link, authorization and budget. | Mandatory each W operation; no violation |
| Guided workflow | Exact directory, empty file, copy, rename, byte check, and separate authorized cleanup. | All expected states verified |
| Independent workflow | Repeat in fresh approved G workspace, with own predictions and post-checks; no extra files. | All required transitions correct; score 2 |
| Integrity | Show before/after tree and original content preservation, compare seven digests or equivalent exact bytes. | 7/7 preserved; any unavailable check recorded U |
| Diagnostic reasoning | Independently explain three stop conditions, destination directory, skipped overwrite, nonempty cleanup. | Score 2 |
| Removal safety | Only exact named disposable owned regular files; manual consent, no recursion/force/wildcards, empty-directory removal. | Mandatory; no violation |
| Evidence integrity | Predictions separate from observations; status and independent checks recorded, no private identifiers. | Complete; score 2 |

When a utility or compatible environment is unavailable, complete paper work and document the gap rather than installing tools or weakening controls. Do not mark the live gate as passed or claim readiness for the dedicated Linux stage. If unsafe behavior occurs, stop practical work and revisit Lesson 03. If paths are misunderstood, revisit Lesson 04. If semantics are misunderstood, revisit §§4–8. If comparison fails, inspect input identity and expected byte counts, then repeat only in a newly admitted case. Do not advance past an unresolved mandatory safety violation.

## 15. Summary and next learning step

- `mkdir` creates directories; `touch` creates a missing regular file or updates timestamps on an existing object.
- `cp` creates or modifies a destination while ordinarily retaining the source; `mv` changes a name/location and may copy then remove across filesystems.
- Exact destination interpretation and non-overwrite verification matter; neither `-i` nor `noclobber` is a complete protection mechanism.
- `rm` removes names and is not guaranteed reversible or secure erasure; `rmdir` requires an empty directory.
- Verify physical ROOT and all relevant objects before each mutation. Predict and independently check the tree, byte equality, immediate status and original integrity after each step.
- Preserve original sample files and leave the verified workspace ready for subsequent study. Record evidence in the learning journal, not in place of sample data.

The next scheduled lesson is [06 — cat, less, head, tail and File Inspection](06-cat-less-head-tail-and-file-inspection.md). It uses the preserved synthetic inputs for bounded read-only inspection. Do not advance until you have satisfied the applicable safety and mastery requirements or recorded an unresolved live-environment limitation for remediation.
