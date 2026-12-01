# 04 — pwd, ls, cd and Path Navigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Lesson:** 04 · **Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](03-safe-terminal-usage-sandbox-and-command-help.md) · [Next lesson](05-mkdir-touch-cp-mv-and-safe-removal.md)

> **Essential rule:** Predict the exact directory and target, then verify the physical working directory and object type. A relative path is meaningful only in its resolution context. Do not use an unknown path, an unexpected link, or a successful exit status as proof of authorization.

## 1. Introduction and purpose

Imagine that you want to inspect `events.log`. Your computer may contain thousands of files, including multiple files with that name. The name alone cannot identify which one you intend to inspect. A path specifies how to locate an object through the filesystem's directory hierarchy. A shell also has a current working directory, which provides the starting point for ordinary relative paths.

This lesson turns the filesystem concepts from Module 10 into practical command-line literacy. You will learn to answer three questions using distinct tools:

| Question | Tool | What happens |
|---|---|---|
| Where am I? | `pwd` (print working directory) | Reports the working directory representation. |
| What is here, or what kind of object is at this path? | `ls` (list directory contents) | Lists names or displays selected metadata. |
| How do I reach another approved directory? | `cd` (change directory) | Changes the working directory of the current shell. |

These are not file-copy or file-editing tools. The next lesson teaches controlled filesystem modifications. Learn to navigate correctly before doing anything that can write to a file.

### 1.1 Prerequisites and entry check

- Module 10: directory trees, absolute and relative paths, file metadata, links, permissions and text formats.
- Module 08: process-local state, child processes, access checks and exit status.
- Module 02: bytes and binary storage units.
- Lessons 01–02: shell versus terminal, built-ins, external utilities and platform compatibility.
- Lesson 03: authorized environment, private workspace, Case G fixture, command resolution, effect classification and preflight.

Answer without notes: What is a directory? How is a symbolic link different from a copy? Can a child process ordinarily change its parent's working directory? Why is a path containing spaces not necessarily two arguments? Why does access permission not establish authorization? If any answer is unclear, revisit the corresponding earlier lesson. Do not attempt live navigation until Lesson 03's workspace is admitted.

### 1.2 Learning objectives and depth

After completing this lesson, you should be able to independently:

1. Draw a directory tree and distinguish filesystem root, home directory and current working directory (CWD).
2. Resolve absolute and relative paths in a link-free sample tree, including `.` and `..`.
3. Explain and use Bash `pwd -P` and `pwd -L`, distinguishing physical and logical path representations.
4. Use GNU `ls`, `ls -a`, `ls -l`, `ls -lh` and `ls -ld` with explicit approved operands; interpret metadata without mistaking it for file contents or disk allocation.
5. Predict and perform approved `cd` transitions, using the actual saved ROOT rather than guessing a location.
6. Explain unquoted `~`, quoted tilde, quoted `$HOME`, and one-argument quoting for a spaced filename.
7. Diagnose missing paths, wrong object types and denied traversal without privilege escalation.
8. Explain path differences across Bash/Linux, Windows PowerShell and macOS, including the effect of links and provider locations.
9. Independently verify five successive CWD predictions and return to the verified physical workspace root.

**M (master):** link-free path reasoning, physical CWD verification, basic listing interpretation, exact path quoting, safe navigation and failure recovery. **A (awareness):** logical navigation through links, `CDPATH`, Windows drive-relative paths, PowerShell providers and filesystem-dependent metadata. **D (defer):** advanced symlink traversal, descriptor-relative APIs, ACL administration, filesystem mounts, race-resistant sandbox enforcement and machine-readable file inventories.

## 2. Filesystem paths and directory trees

A filesystem organizes named objects, including regular files and directories. A directory contains entries that associate names with filesystem objects. The hierarchy is typically visualized as a tree even though links and mounts can make the actual namespace more complex.

In the simplified Linux model:

```text
/                           filesystem namespace root
└── home/
    └── learner/            hypothetical home directory
        └── cli11.ABC12345/  hypothetical private workspace ROOT
            ├── data/
            ├── logs/
            ├── out/
            ├── scratch/
            └── scripts/
```

This diagram is a paper example, not a claim about your machine and not a set of paths to type. Your actual home and generated ROOT may differ. `/` is the root directory of the process's visible filesystem namespace; it is not the root account (privileged user), and it need not correspond to every disk or to the host's root outside a VM or container. The home directory is the ordinary user's configured personal location. CWD is the current directory from which a process resolves ordinary relative paths. These three locations may be different.

### 2.1 Authoritative Case G tree

Use the exact fixture from Lesson 03. ROOT is a notation for its locally recorded physical absolute path, not a directory named `ROOT` that you should create.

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
├── out/
├── scratch/
│   └── labels-copy.txt (only if retained from Lesson 03)
└── scripts/
    └── report.sh
```

There are five original subdirectories and seven original files; the optional scratch copy is not an original fixture. The approved source files and their contents must remain unchanged. Do not create directories or files for this lesson. If the scratch copy exists, confirm that it is the previously recorded, approved copy; leave it alone. Any other unexpected entry is a stop condition.

### 2.2 Absolute versus relative paths

A Linux absolute path starts with `/` and is interpreted from the root of the process's visible filesystem namespace. An ordinary relative path starts from CWD (unless an application uses a different explicit base; Bash `cd` also has the `CDPATH` caveat discussed below).

Assume, on paper, ROOT is `/home/learner/cli11.ABC12345` and CWD is ROOT/data. Work through each component left to right in the link-free model:

| Path expression | Base | Resolved object in the paper model |
|---|---|---|
| `/home/learner/cli11.ABC12345/logs/events.log` | `/` | ROOT/logs/events.log |
| `labels.txt` | ROOT/data | ROOT/data/labels.txt |
| `./labels.txt` | ROOT/data | ROOT/data/labels.txt |
| `../logs/events.log` | ROOT/data | ROOT/logs/events.log |
| `../out` | ROOT/data | ROOT/out |
| `logs/events.log` | ROOT/data | ROOT/data/logs/events.log (missing in Case G) |

Here `.` denotes the directory itself and `..` denotes its parent when the operating system traverses a directory. At the namespace root, `..` does not take you outside that root. Do not test this on the actual host; it is outside the lesson boundary. `/` separates components; a trailing slash generally requests a directory resolution, so a regular file followed by `/` can fail.

```text
Start: ROOT/data
            |
            |  ..       parent step
            v
         ROOT
            |
            |  logs     child directory
            v
         ROOT/logs
            |
            |  events.log
            v
         regular file
```

**Reasoning exercise (paper):** From ROOT/logs, locate ROOT/data/numbers.txt using a relative path. Answer: `../data/numbers.txt`. The path contains a parent step, a child-directory step and a filename. A command that receives this relative path needs the correct starting directory.

### 2.3 The operating system's role

The shell does not usually read every directory component itself for an external program. In a typical execution it passes argument strings to a program. The program requests filesystem operations; Linux resolves paths relative to the appropriate starting directory, traverses directory entries, handles links as required by the operation and checks permissions. For `cd`, Bash itself manages logical path behavior and requests a working-directory change. Access checks still occur in the operating system.

```text
Command text -> shell expansion and command resolution
                       |
                       v
                 argument string
                       |
                       v
        program / built-in requests filesystem operation
                       |
                       v
        OS: start directory -> components -> access checks -> target
                       |
                  result or error
```

A path is a reference, not the bytes of a file and not permanent proof of identity. Renaming, replacement, mounts, links and concurrent changes can change what a name denotes. The lesson assumes a stable, link-free, privately owned sample tree with no other writers. A string that begins with the expected prefix is not a security containment proof. For example, `ROOT-old` is not a descendant of `ROOT` just because its spelling begins with the same letters.

### 2.4 Permissions and traversal (recall)

For a directory in the introductory Unix model, read (`r`) permits listing names, search/execute (`x`) permits traversal or lookup of known entries, and write (`w`), in conjunction with required search permission and other checks, allows changes to directory entries. For a regular file, `x` has a different meaning. Directory read permission alone does not establish traversal permission. Each required ancestor must be traversable for a path lookup to succeed. Other controls such as ACLs, mounts and process identity can also affect access.

A missing path is not automatically a permission problem. A known file with an inaccessible parent can yield an access error even if the file's own mode seems readable. Do not change directory permissions, use `sudo`, inspect other users' files or deliberately create a denied directory for this lesson. A permission-denial case will be reasoned through on paper.

## 3. Operating contract for every live command

All commands labeled Bash/Linux live below share this command-card context unless a narrower context is specified.

| Property | Required context |
|---|---|
| Platform | Already available, supported native Linux, WSL 2 Linux filesystem or approved Linux VM. |
| Reference profile | Debian GNU/Linux 13, GNU Bash 5.2.37, GNU Coreutils 9.7; curriculum uses Bash 5.x with GNU utilities. These are reference versions, not required upgrades or latest-version claims. |
| Session | Dedicated, previously admitted nonroot nested Bash from Lesson 03; C locale, expected options and trusted command resolution. |
| Input | Only the verified Case G directories and known sample files, with an optional previously admitted scratch copy. |
| Effects | R = read-only observation (metadata/access caching may change); S = session-local state. No W (writes) or P (process-control) exercises are admitted in this lesson. External utilities may run ordinary short-lived processes. |
| Privileges | Ordinary account; no elevation, no persistent configuration changes. |
| Scope | Approved physical ROOT only; no links/junctions, host mounts, shared/synced/network locations, uncontrolled directories or real logs. |
| Budget | Module limits: at most 64 files, each at most 16 KiB, 2 MiB logical workspace including outputs, at most 3 levels per search, 20 lines per preview, 100 MiB available before fixture creation. Here listings are bounded to the known small tree, no recursion, no new files. Run one command at a time; stop unexpected foreground observations at 10 seconds, pager at 30 seconds. |
| Evidence | Predict first; record sanitized ROOT-relative path roles, relevant output, immediate status, expected/observed comparison and independent check. Do not copy actual usernames, paths, hostnames or entire environments. |
| Failure | Stop on unexpected location, option, prompt, link, entry, permission or status. No guesses, privilege escalation or deletion. |
| Cleanup | Return to verified ROOT; no removal in this lesson. Preserve original fixtures and follow Lesson 03 cleanup policy when the case is finished. |

If your existing practice shell was closed or ROOT was lost, do not guess it. Re-establish a fresh approved Case G workspace using Lesson 03. On a restricted computer use paper traces and label live competency U (unavailable). Do not install a distribution, VM or tool to force completion.

### 3.1 Confirm context before the first command

Use Lesson 03's ordinary-user and command-help procedure. `id -u` must be nonzero. `type -a pwd`, `type -a cd` and `type -a ls` identify candidates; on the selected profile, `pwd` and `cd` must resolve to Bash built-ins and `ls` to the approved GNU utility (stop if unexpected aliases/functions override them). `ls --version` reports the GNU version; use `help pwd`, `help cd` and `ls --help` for supported syntax. Inspect help locally; do not run an unknown command just because a tutorial gives its name. The command `man ls` is optional only when installed; quit with `q`, no installation required.

Before continuing, verify ROOT is still the nonempty saved path of the original private directory and the current shell is the intended one. A shell with inherited `CDPATH` may choose a different directory for a bare relative `cd`. In this dedicated teaching shell only, after checking authorization, use the following S operation to remove that search override. It changes no file and affects no parent shell. Do not do it in an important session; if it fails, stop. `unset` removes a variable; `CDPATH` is the Bash directory search variable, not the executable search variable `PATH`.

```bash
unset CDPATH
```

The exact relative `cd` examples below assume CDPATH unset, expected Bash defaults, no command overrides, and no changes by other processes. If other inherited shell options or functions are unfamiliar, do not continue. Use explicit `./data` in new exercises where appropriate to make the intended relative base clearer; that does not itself guarantee containment.

Start only from the approved recorded ROOT. Compare the physical working directory privately:

```bash
pwd -P
```

If currently at another already verified Case G directory, return with `cd -- "$ROOT"` (S), then check `pwd -P` again. If currently at an unknown location, do not inspect it or operate on relative paths; stop and use the approved recovery procedure of Lesson 03. Confirm the expected directories and absence of unexpected links via the bounded inspection steps below before navigating. Check ancestors and targets manually against the original fixture and ownership; `ls -ld` on a final name does not guarantee all its ancestors are safe. Never proceed if unsure.

### 3.2 How to capture status

In every worked sequence, type one command, observe its output, then if status is required immediately type:

```bash
printf '%s\n' "$?"
```

`printf` formats a value as text, `%s` is a string placeholder, `\n` adds a newline (LF), and `$?` expands to the preceding command's exit status before `printf` runs. It normally prints `0` after successful `pwd`, `ls` or `cd`. Capture it before any other command; the `printf` command itself then has a status. Nonzero is command-specific failure, not a diagnosis on its own. Do not copy prompts or expected output into the shell.

## 4. `pwd`: identify where you are

`pwd` means **print working directory**. On Bash it is normally a built-in; GNU Coreutils also provides an external program named `pwd`. They can have different default behavior, so identify the actual command. The Bash built-in normally reports a logical path unless physical mode is selected. Explicit options make the distinction clear.

| Bash command | Interpretation | Effect |
|---|---|---|
| `pwd` | Reports current working-directory representation using applicable shell settings. | R |
| `pwd -L` | Logical representation, retaining valid symbolic-link components where applicable. | R |
| `pwd -P` | Physical representation, resolving symbolic-link components. | R |

`-L` means logical, `-P` physical. Physical here means the resolved absolute directory path in the process's visible namespace, **not a physical disk address**. A directory can be renamed or become unavailable, and physical reporting can fail. A `PWD` variable or prompt can be stale or customized; it is not independently verified identity. On successful `cd`, Bash normally updates `PWD` and `OLDPWD` (previous location); do not assign them manually to navigate.

### 4.1 Command card: compare representations

**CWD:** verified ROOT; **input:** current shell's working directory; **effect:** R; **purpose:** independently confirm location before further activity. Execute separately with immediate status if required:

```bash
pwd -L
```

```bash
pwd -P
```

Expected [C]: both represent the actual recorded ROOT in the approved link-free fixture, with zero exit status. The two output lines are actual absolute paths on your machine, not the literal string `ROOT`. If they differ unexpectedly, do not follow the link or investigate other locations. Stop and re-establish the safe workspace. Even when equal, the result is not a complete authorization check.

### 4.2 Logical versus physical through a link (paper-only)

Imagine a fictional workspace containing the following link. This is intentionally **not** Case G and must not be created or traversed in live exercises.

```text
/paper/
├── shortcut -> /paper/real/inner
└── real/
    └── inner/
```

If Bash logically changes to `/paper/shortcut`, its logical path can remain `/paper/shortcut`, whereas physical `pwd -P` reports `/paper/real/inner`. In this model a logical `cd -L ..` from the shortcut representation may return to `/paper`; a physical `cd -P ..` from the same starting directory goes to `/paper/real`. Each of these alternatives starts independently from the same linked location. Bash logical navigation processes parent components with the logical path, while physical mode resolves links during traversal before parent processing. Both are valid mechanisms, but they do not necessarily identify the same result. A link can also lead outside the intended workspace.

| Hypothetical operation | Result in this model |
|---|---|
| `pwd -L` at the logical shortcut | `/paper/shortcut` |
| `pwd -P` at the same location | `/paper/real/inner` |
| logical parent change | `/paper` |
| physical parent change | `/paper/real` |

The point is not to memorize an unusual directory trick. It is to understand why a lexical simplification of `..` cannot establish physical safety in arbitrary trees. Case G prohibits links; stop on encountering one. Advanced symlink semantics and secure filesystem APIs are later topics.

## 5. `ls`: inspect directory contents and metadata

`ls` is a directory listing utility, not a command for changing the working directory. With an ordinary directory operand it lists the directory's contents by default; with a regular-file operand it reports information about that file. GNU `ls` has numerous options. Learn the following small set first.

| Syntax element | Meaning in selected GNU utility |
|---|---|
| `ls` | List current directory if no operand is supplied. Prefer explicit `.` in practice. |
| `-a` | Include names beginning with `.` including `.` and `..`. |
| `-l` | Display a long listing with metadata. |
| `-h` | Render sizes in a human-readable form, useful with `-l`; does not by itself request a long listing. |
| `-d` | List the directory operand itself instead of its contents. |
| `--` | End option parsing for this GNU utility. Subsequent words are operands. |
| `-la`, `-lh`, `-ld` | Combined short options in this utility. |

A leading dot in a Unix filename conventionally hides it from default listings. It does not make it secret, encrypted or protected. `.note` is a regular synthetic fixture; `.` and `..` are special directory references, not two additional original files. `-a` shows them; do not navigate out via `..` at ROOT. Do not use `-R` or unbounded wildcards in this lesson.

### 5.1 Bounded inspection at ROOT

**CWD:** verified ROOT; **effect:** R; **input:** known five subdirectories, no links. Check the direct entries first. These are commands for separate manual execution, not an unattended script.

```bash
ls -la -- .
```

Expected [C/S]: names `.` and `..`, `data`, `logs`, `out`, `scratch`, `scripts`, plus a GNU long-listing total line. Directory metadata and the total vary. There are no other expected entries at ROOT. Compare types, names, owner and known permissions privately; do not traverse `..` or open files. If an unexpected entry appears, stop. The parent metadata is incidental and should not be copied to notes.

```bash
ls -ld -- data logs out scratch scripts
```

Each named operand should describe an existing approved directory, not its children. Check the first character `d`, ownership and appropriate access. A link indicator `l`, missing path, regular file in place of a directory or surprising permissions is a stop condition. If those checks pass, inspect one directory at a time:

```bash
ls -- data
```

Expected names [C/S] in C locale (spacing and quoting may vary): `labels.txt`, `name with space.txt`, `note.txt`, `numbers.txt`. The hidden `.note` is omitted. The spaced name is one filename, even if rendered using quotes. Listing can be single-column or multi-column depending on the terminal.

```bash
ls -la -- data
```

Expected [C/S]: the same four visible files, plus `.note`, `.` and `..`; five regular original files total. Expected status 0. Identify the five regular files, but do not treat seven displayed entry rows as seven original files. Validate known types and metadata; if a file is a link or unexpected object, stop. Use comparable bounded listings of `logs` and `scripts` only after checking their directory objects; expected `events.log` and `report.sh` respectively. `out` is empty and `scratch` is empty or contains only the recorded Lesson 03 copy. These checks do not require reading or executing the report script.

### 5.2 Interpret a long listing

This is an illustrative row for Case G's `labels.txt`, not an observed terminal transcript. Owner, group and timestamp are deliberately fictional placeholders:

```text
-rw------- 1 OWNER GROUP 21 Dec  1 12:00 labels.txt
|          | |     |     |  |            |
mode       | owner group |  modification name
           link count    bytes  time
```

| Field | Interpretation |
|---|---|
| First character | `-` regular file, `d` directory, `l` symbolic link (other types exist). |
| Next nine permission characters | Owner, group, other triplets; here owner read/write, group and others no mode access. |
| Optional extra mode marker | GNU `ls` may show an ACL/security-context indicator; mode bits alone may not explain all effective access. |
| Link count | Number of hard links reported for the object; not a count of file contents or symlink references. Directory link counts can vary. |
| Owner and group | Identity names or numeric representations; do not record actual personal identifiers. |
| Size | For this ordinary regular file without `-h`, logical size in bytes (21). Not its allocated disk blocks. Directory size is filesystem metadata, not the sum of child file sizes. |
| Timestamp | Normally last modification time with default long-listing settings; display depends on time, locale and configuration. Not necessarily creation time. |
| Name | Filename, potentially quoted/escaped for presentation. An arrow in a symlink listing is an indication to stop here, not an instruction to follow the target. |

Expected original Case G data sizes, with exact UTF-8-compatible ASCII bytes and LF endings:

| File | Size in bytes [C/S] |
|---|---:|
| `data/.note` | 14 |
| `data/labels.txt` | 21 |
| `data/name with space.txt` | 12 |
| `data/note.txt` | 7 |
| `data/numbers.txt` | 9 |
| `logs/events.log` | 185 |
| `scripts/report.sh` | 414 |

For example `labels.txt` contains the five labels `api`, `worker`, `api`, `db`, `db` with one LF after each: 4 + 7 + 4 + 3 + 3 = 21 bytes. This is an independent expected-size calculation, not evidence that a particular file currently has those bytes. A modified file can have exactly the same size. Hash or byte comparison, as taught in Modules 10 and Lesson 03, is stronger content evidence. Never judge data integrity using the size field alone.

The `total` line in GNU directory long listings summarizes allocated blocks for displayed entries (units depend on settings). It is not the number of files or the sum of logical file sizes. Avoid interpreting filesystem usage from it; resource tools are introduced in Lesson 14.

### 5.3 Human-readable sizes and exact filenames

**CWD:** verified ROOT; **effect:** R; **purpose:** compare long-listing presentation of the same approved regular file. No writes. Verify `data` is the approved directory first.

```bash
ls -l -- data/labels.txt
```

```bash
ls -lh -- data/labels.txt
```

Both should identify the same regular file and successful status. The 21-byte size remains small enough that a GNU human-readable display may show `21` rather than a scaled suffix. For a paper-only larger-size example, 2,048 bytes is 2 KiB, and GNU `-h` can show a scaled `2.0K` representation; exact formatting may vary. `-h` is for readability, not exact accounting; never create a larger file to demonstrate this. Other utilities may use decimal units or different labels. Recall 1 KiB = 1,024 bytes, 1 kB = 1,000 bytes.

```bash
ls -l -- 'data/name with space.txt'
```

The single quotes instruct Bash to pass the entire literal path as one word. The file should be 12 bytes with the expected regular-file type. Quotes are shell syntax, not part of the name. `--` protects against option interpretation by GNU `ls` but cannot protect against wrong paths, unexpected links or unauthorized access. Do not run an unquoted variant as a test; on paper it would become multiple operands.

### 5.4 Why not parse `ls` as machine data?

Output is intended primarily for human inspection. Spaces, newlines, control characters, locale-dependent sorting, terminal width, color, escaping, metadata and implementation differences can make parsing unreliable. A string displayed with surrounding quotes may not literally contain those quotes. Do not build a script that assumes the eighth whitespace-separated column is a filename or count entries by visual columns. Use purpose-designed structured interfaces in downstream programming and data engineering; bounded `find` is introduced in Lesson 07. This lesson uses only known small ASCII filenames and does not try to handle arbitrary untrusted directory entries.

## 6. `cd`: safely change shell location

`cd` means **change directory**. The working directory belongs to a process. A normal Bash built-in can change its own process's CWD, which affects subsequent relative operations and is inherited by newly launched children. An ordinary external program changing its own CWD cannot directly change the parent shell's CWD. This explains why `cd` is normally a shell built-in. A `cd` executed in a subshell can affect that separate shell without moving the original one; advanced shell execution contexts are deferred.

```text
Bash (CWD = ROOT)
    | cd -- data  [built-in requests directory change]
    v
Bash (CWD = ROOT/data)
    | launches ls as a child
    v
ls (inherits ROOT/data) -> resolves its relative operand
    | child exits
    v
Bash (still ROOT/data)
```

| Form | Meaning in Bash | Live status in this lesson |
|---|---|---|
| `cd -- data` | Select relative directory under current base, with CDPATH unset. | Only from verified ROOT. |
| `cd -- ./data` | Explicit current-directory-relative operand. | Only from verified ROOT. |
| `cd -- ..` | Parent change; in a link-free tree the expected parent. | Only from approved child when parent is ROOT. |
| `cd -- ../logs` | From ROOT/data, select sibling logs via ROOT. | Only after exact path verification. |
| `cd -- "$ROOT/logs"` | Expand saved ROOT, append `/logs`, keep path one operand. | Only in approved Case G. |
| `cd -- "$ROOT"` | Return directly to recorded root. | Only if ROOT is still verified. |
| `cd` or `cd ~` | Normally select home using Bash behavior. | Paper-only; leaves intended workspace. |
| `cd /` | Select visible namespace root. | Paper-only; outside workspace. |
| `cd -` | Select prior location from OLDPWD (and typically print it). | Paper-only; prior location may be outside approved scope. |

A successful `cd` typically produces no ordinary output in the controlled session. Silence is not proof of success. A failed `cd` typically produces a diagnostic and nonzero status and leaves CWD unchanged for the ordinary missing path/type/permission failures considered here. Shell configurations, exceptional path races and other errors complicate general guarantees; always verify independently. No `cd` should be run if the target, its ancestors, current location or intended result is uncertain.

### 6.1 Five-step worked navigation

**Task:** predict five consecutive CWDs and verify each. **Input:** original Case G directories, verified ROOT variable; **effect:** S for `cd`, R for `pwd` and `ls`. Before each change confirm current physical location, exact approved target and link-free ancestry; inspect target metadata with `ls -ld --` and the exact path as appropriate, only after confirming the parent is within the approved tree. Record status immediately; verify with `pwd -P`. If any step fails, stop rather than continuing the sequence from an assumed location. Never paste the whole sequence blindly.

Start at verified ROOT and check `pwd -P`. Write the five predictions before executing any transition.

| Step | Starting CWD | Command | Predicted physical CWD [C] |
|---:|---|---|---|
| 1 | ROOT | `cd -- data` | ROOT/data |
| 2 | ROOT/data | `cd -- ../logs` | ROOT/logs |
| 3 | ROOT/logs | `cd -- ..` | ROOT |
| 4 | ROOT | `cd -- "$ROOT/logs"` | ROOT/logs |
| 5 | ROOT/logs | `cd -- "$ROOT"` | ROOT |

**Step 1.** After root preflight and `ls -ld -- data` confirm the known directory, execute:

```bash
cd -- data
```

Then `pwd -P` should report the physical ROOT/data. Inspect the exact spaced-name file only after that confirmation:

```bash
ls -l -- 'name with space.txt'
```

Expected 12 bytes, regular file, status zero. No traversal into the file itself.

**Step 2.** From confirmed ROOT/data, verify `../logs` refers to the approved sibling, not a link. The two dots move one level to ROOT in this known tree, then `logs` selects its child. Execute:

```bash
cd -- ../logs
```

Verify `pwd -P` reports ROOT/logs. Optionally `ls -l -- events.log` shows a 185-byte known regular file. No real logs are accessed.

**Step 3.** Confirm CWD ROOT/logs and the parent is the original ROOT. Execute:

```bash
cd -- ..
```

Verify ROOT; never repeat the parent operation from ROOT, as that leaves the workspace.

**Step 4.** From ROOT, verify the exact absolute destination formed by the saved ROOT and `/logs`. Quotes preserve the entire expanded path as one operand. Execute:

```bash
cd -- "$ROOT/logs"
```

Verify ROOT/logs. The leading slash originates from the saved absolute ROOT value; this is not a literal path called `$ROOT`.

**Step 5.** From verified ROOT/logs, confirm ROOT still identifies the recorded private directory. Execute:

```bash
cd -- "$ROOT"
```

Verify `pwd -P` exactly equals the actual saved physical root. No fixture bytes should have changed. Document the result and stop if any mismatch remains unresolved.

```text
ROOT --data--> ROOT/data --../logs--> ROOT/logs
  ^                                       |
  |--------------- .. --------------------+
  |
  +-- absolute ROOT/logs --> ROOT/logs -- absolute ROOT --> ROOT
```

### 6.2 `~`, `$HOME`, `$ROOT` and literal path strings

In Bash, a tilde in a supported unquoted position at the beginning of a word can expand to a home directory. `$HOME` is variable expansion; `$ROOT` is our separate saved workspace path. Double quotes around a variable expansion preserve spaces as part of one word; single quotes suppress variable expansion. Full quoting and expansion rules follow in Lesson 11. This table is paper-only; do not navigate to HOME or the filesystem root for practice.

| Bash text | Interpretation |
|---|---|
| `~` | Current user's home in the usual Bash context (HOME, with applicable fallback). |
| `~/data` | Home path with a `data` suffix; not necessarily Case G/data. |
| `'~'` or `"~"` | Literal tilde, not home expansion. |
| `"$HOME"` | HOME variable value as one word. |
| `'$HOME'` | Literal characters `$HOME`. |
| `"$ROOT/data"` | Saved approved root with `/data` suffix as one word. |
| `'data/name with space.txt'` | One literal relative path. |
| `data/name\ with\ space.txt` | Another Bash spelling of the same argument; the backslashes escape the spaces. |

A variable is not automatically safe because it has a familiar name. Empty, stale, manipulated or incorrectly quoted variables can change the target. Never use guessed ROOT, assume HOME is the workspace or print confidential paths into shared evidence. Avoid ambiguous wildcard expansion; exact literal names are sufficient for all exercises.

## 7. Error recognition and safe recovery

A failed navigation does not justify elevated privileges or changing permissions. Understand the difference between a missing entry, wrong object type and denied traversal. Shell diagnostics and status values depend on implementation, locale and actual cause.

### 7.1 Deliberate missing directory (live)

**CWD:** verified ROOT; **effect:** S attempt, expected no change; **input:** a deliberately absent name `missing-directory` under ROOT. Confirm the name is absent, including a dangling link, using the known root listing and Lesson 03's exact-target checks. If present, do not execute this exercise; use the paper version. No new directory is required. Record the original CWD first.

```bash
cd -- missing-directory
```

Immediately capture the status with `printf '%s\n' "$?"`. Expected [C]: a nonzero status and an error indicating the missing directory; exact wording not guaranteed. Then run `pwd -P` independently. Expected: still ROOT. If it is not ROOT, stop without running further relative commands. This is an intentionally authorized failure, not a recovery instruction to create a folder. You may proceed with the lesson only after documenting the expected failure and confirming the original CWD.

### 7.2 Regular file is not a directory (live)

**CWD:** verified ROOT; **effect:** S attempt, expected no change; **input:** approved `data/labels.txt`. Verify `data` and `labels.txt` using known metadata; `labels.txt` is a regular nonlink file. The following operation intentionally attempts directory selection, not file execution or modification.

```bash
cd -- data/labels.txt
```

Capture status immediately, then `pwd -P`. Expected [C]: nonzero, a diagnostic such as “Not a directory,” CWD remains ROOT. Do not run the file as a replacement. To inspect metadata use `ls -l -- data/labels.txt` instead. Content inspection is covered in Lesson 06.

### 7.3 Permission denial and other failures (paper-only)

| Symptom | Possible cause | Safe response |
|---|---|---|
| No such file or directory | Misspelled name, wrong CWD, absent component, dangling link. | Check physical CWD and known parent listing; stop if link/unexpected entry. |
| Not a directory | A component is a regular file or another non-directory object. | Inspect known object metadata; choose the intended approved directory. |
| Permission denied | Missing search permission on an ancestor or other access control. | Stop; document and seek authorized help, never elevate or weaken permissions. |
| Too many symbolic links | Link loop or excessive link traversal. | Stop; link-free contract has been violated; do not chase links. |
| Unexpected successful `cd` | Inherited CDPATH, override, changed filesystem, wrong starting location. | Stop; verify physical CWD privately, recover only by approved ROOT procedure. |
| Command not found / unsupported option | Different shell/utility, missing program, mistyped name. | Check command identity and local documentation. Use paper alternative if unavailable. |
| Weird listing size or order | Locale, utility version, output formatting or different fixture. | Verify known names and bytes, version and settings; do not parse by spacing. |

**Paper permission scenario:** a directory named `restricted` exists in a hypothetical tree but the ordinary account lacks search permission on an ancestor. `cd restricted` can fail even if the target's own read bits appear adequate. Do not recreate this scenario by changing permissions; explain it and record the reason. Real permission failures must remain unresolved until an authorized owner resolves them.

### 7.4 Diagnostic flow

```text
Unexpected result
   -> STOP new operations
   -> record status/error without private paths
   -> verify current physical directory (pwd -P)
   -> compare intended path, command identity, version, expected object type
   -> inspect only a known approved parent/target if still safe
   -> explain cause or label uncertainty
   -> recover to recorded ROOT if authorized and still verified
   -> independently verify ROOT
   -> resume only if the issue is resolved
```

If `pwd -P` fails, ROOT is unavailable, ownership changed or you cannot confidently re-establish the approved location, stop. Do not inspect an unknown directory, navigate with random parent steps, run recursive commands or use an administrator account. Use the Lesson 03 safe recovery/fallback. The expected error exercises are the only deliberate failures authorized here.

## 8. Windows PowerShell and macOS differences

The following table is documentation-supported comparison, not a guarantee of identical output or flags. Only the selected Bash/GNU live profile is used for this lesson's Bash mastery. Windows PowerShell 5.1 and PowerShell 7.x may have different provider and platform behavior; macOS normally uses Zsh but the shell is configurable and its common utilities are BSD-derived. Identify the actual implementation first. The commands in the table are paper references unless explicitly admitted to an equivalent small approved private fixture and verified against local help. Do not translate mutating operations or modify configuration.

| Goal | Bash/GNU/Linux | PowerShell, FileSystem provider only | macOS notes |
|---|---|---|---|
| Current working location | `pwd -P` | `Get-Location` | `pwd -P` in a compatible shell. |
| Inspect current directory names | `ls -- .` | `Get-ChildItem -LiteralPath '.'` | `ls .`, verify local flags. |
| Include hidden items | `ls -la -- data` | `Get-ChildItem -LiteralPath 'data' -Force` | `ls -la data`; local semantics. |
| Inspect one exact spaced-name file | `ls -l -- 'data/name with space.txt'` | `Get-Item -LiteralPath 'data/name with space.txt'` | `ls -l 'data/name with space.txt'`. |
| Inspect directory object | `ls -ld -- data` | `Get-Item -LiteralPath 'data'` | `ls -ld data`. |
| Navigate to child (from equivalent verified root) | `cd -- data` | `Set-Location -LiteralPath 'data'` | `cd ./data` in compatible shell, verify actual options. |
| Navigate to parent (only from known child) | `cd -- ..` | `Set-Location -LiteralPath '..'` | `cd ..` after preflight. |
| Resolve implementation | `type -a ls` | `Get-Command ls -All` | `type ls` or shell-specific help. |

PowerShell's `-LiteralPath` passes the specified path without cmdlet wildcard expansion; `-Force` in this listing context includes otherwise hidden items and does not bypass security restrictions. `Get-ChildItem` emits objects with properties; its formatted output is not GNU `ls`. Windows hidden attributes and Unix dot-name convention are not identical; Windows listings need not show `.` and `..` as GNU `ls -a` does. `Get-Location` reports the current PowerShell provider location and is not a guarantee of physically resolved symlink/junction ancestry. `Set-Location` changes PowerShell location; PowerShell providers can represent non-filesystem objects, so restrict practice to the verified FileSystem provider. Its error streams and success indicators differ from Bash's `$?` integer status; refer to Lesson 09 for stream/status comparison and local help for exact behavior. If using an optional PowerShell route, compare expected names/object type and verify location after every operation, stop on any error, and use documented alternatives only. A simulated or equivalent task cannot mark Bash navigation competency complete.

### 8.1 Windows path syntax (paper-only examples)

| Example | Meaning in the ordinary Windows filesystem context |
|---|---|
| `C:\Lab\data` | Fully qualified path rooted on C drive. |
| `C:data` | Drive-relative path, not the same as `C:\data`. |
| `\Lab\data` | Root-relative on the relevant current drive; not fully drive-qualified. |
| `data\labels.txt` | Relative path under current location. |
| `\\server\share\data` | UNC network path; network locations are excluded from practice. |

Linux uses `/` separators, normally a single root namespace and case-sensitive names on typical Linux filesystems. Windows usually uses `\` and drive or UNC prefixes, and many filesystems/configurations are case-insensitive by default; behavior varies. PowerShell accepts forward slashes in many filesystem contexts, not necessarily every native program. Do not assume that different casing or slashes always identify the same file. WSL 2 can expose host files such as `/mnt/c`; the Linux-looking path does not make those files safe to use. VM shared folders and junctions/links introduce similar risks. Use only the authorized Linux home filesystem for the primary route, as established in Lessons 02–03. No mount traversal, network connection, host configuration or OS installation required.

## 9. Guided practice and independent exercises

Use the safety contract in §3 for all tasks. Paper predictions [C/S] are required before actual observations [O]. Do not claim O for supplied output. Stop on discrepancies and complete the correction record before proceeding.

### 9.1 Guided practice checklist

1. Confirm Bash/GNU identity, nonroot session, ROOT, CDPATH policy and known fixture.
2. Draw the Case G tree from §2.1 using only ROOT-relative roles.
3. Predict the outputs of `pwd -L` and `pwd -P` and compare privately.
4. Use `ls -la -- data` from ROOT and distinguish the five real files from dot entries; interpret `labels.txt` size and mode.
5. Execute §6.1 individually and record five predicted and observed CWDs.
6. Verify the spaced filename as a single operand and identify the 12-byte size.
7. Perform the two authorized failures only after admission; record nonzero status and unchanged CWD.
8. Verify original file names, types and expected sizes, confirm ROOT, leave all fixture data intact and complete learning notes.

### 9.2 Independent paper predictions

Start each row independently at the specified CWD. All paths are link-free. Do not execute rows that leave ROOT, refer to hypothetical files or test unsupported commands.

| ID | Starting CWD | Question | Your answer |
|---|---|---|---|
| P1 | ROOT/data | Resolve `../logs/events.log`. | ___ |
| P2 | ROOT/logs | Resolve `../data/.note`. | ___ |
| P3 | ROOT | Resolve `./scripts/report.sh`. | ___ |
| P4 | ROOT/data | Does `logs/events.log` resolve to the fixture log? | ___ |
| P5 | ROOT | Why is `cd -- ..` prohibited here? | ___ |
| P6 | ROOT | Explain the difference between `ls -ld -- data` and `ls -l -- data`. | ___ |
| P7 | ROOT/data | How many arguments does the shell pass after `--` in `ls -l -- 'name with space.txt'`? | ___ |
| P8 | ROOT | Can you infer the report script's content from its size? | ___ |
| P9 | paper link location §4.2 | Which parent is logical and which is physical? | ___ |
| P10 | Windows paper model | Are `C:data` and `C:\data` the same path syntax? | ___ |

**Answer key:** P1 ROOT/logs/events.log; P2 ROOT/data/.note; P3 ROOT/scripts/report.sh; P4 no, it starts under ROOT/data; P5 parent is outside the approved root; P6 first lists metadata of the directory operand, second lists children; P7 one operand; P8 no, size does not establish contents; P9 `/paper` logical, `/paper/real` physical; P10 no, drive-relative versus fully qualified. Correct the reasoning, not only the final string.

### 9.3 Independent live navigation challenge

After completing guided work, start at verified ROOT with the same admitted fixture. Predict five physical locations before entering any command. Use your own valid exact-path commands, choosing only known directories, and independently verify every step with `pwd -P`.

| Step | Required destination | Constraint |
|---:|---|---|
| 1 | ROOT/scripts | Use relative `./` notation; inspect only known directory. |
| 2 | ROOT/out | Use relative sibling navigation via ROOT. |
| 3 | ROOT | Use parent navigation from out only. |
| 4 | ROOT/data | Use absolute expansion of verified ROOT. |
| 5 | ROOT | Return with the saved absolute ROOT. |

After step 4 you may inspect the spaced filename with one quoted operand. Do not open or run `report.sh`, create output files, or operate on the optional scratch copy. If a failure arises, stop rather than completing from an assumed CWD. A valid example sequence is `cd -- ./scripts`, `cd -- ../out`, `cd -- ..`, `cd -- "$ROOT/data"`, `cd -- "$ROOT"`; each has the same context, safety checks, expected zero status and post-verification as §6.1. Use this only after your own prediction and admission. To assess independence, repeat the reasoning without the answer sequence.

### 9.4 Independent metadata and integrity check

At verified ROOT, compare the known original paths with the expected size table and check for unexpected links or entries, using the approved listings. For a byte-preservation check, reuse the Lesson 03 hash ledger if already verified and the GNU `sha256sum` utility is available. This is an optional R observation on known small approved regular files, not an integrity guarantee for arbitrary paths. After confirming all exact inputs and ancestry, calculate:

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt
```

Compare expected values (exact LF fixture):

| Path | Expected SHA-256 [C/S] |
|---|---|
| `logs/events.log` | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |

Zero status indicates the hash calculation succeeded, not that the hash matches. Compare independently and stop on a mismatch. Hash equality strongly supports byte equality to the trusted fixture reference; it does not independently establish provenance or authorization. If utility unavailable, record U and the metadata check; do not install it. Do not read unknown files or save hash output inside the fixture. Return to ROOT and keep all originals unchanged.

## 10. Engineering evidence and mastery journal

Use the existing [learning-notes.md](learning-notes.md), Lesson 04 record. Preserve the evidence taxonomy: O actual learner observation, D documentation-supported, C calculated/predicted, S supplied synthetic input/trace, V reference implementation test, I inference, U unavailable. V does not establish your competency. Write only sanitized paths such as ROOT/data; never share complete prompts, home paths, user/group names or process details.

| Record field | Learner entry |
|---|---|
| Case, date, environment and utility versions | ___ |
| Nonroot, scope and CDPATH checks | ___ |
| Command, exact relative operand, intended effect R/S | ___ |
| Starting physical path role | ___ |
| Predicted result and evidence class | ___ |
| Actual output/status and evidence class | ___ |
| Independently verified CWD/metadata | ___ |
| Difference, explanation or U | ___ |
| Recovery, final ROOT and source preservation | ___ |
| Score (0–2) and remediation | ___ |

**Worked evidence example, not learner observation:** From ROOT/data, `cd -- ../logs` has expected S effect, predicted ROOT/logs and status zero [C]. After execution compare `pwd -P` to the saved ROOT plus `/logs`; only a result you observed is O. Do not fill actual result in advance. If a command returned zero but the CWD role is different, the task has failed despite the status.

## 11. Engineering applications, trade-offs and common mistakes

### 11.1 Industry applications

| Discipline | Application of this lesson | Later depth |
|---|---|---|
| Software Engineering | Locate source, configuration and tests before running a command. | Repository layout, reproducible build context. |
| Data Engineering | Identify the intended input directory and check metadata before reading sample data. | Structured inventories, data validation, pipeline storage. |
| Backend & Distributed Systems | Verify service working directory and configuration paths. | Runtime deployment, worker isolation and configuration management. |
| DevOps, SRE & Platform Engineering | Avoid executing an operational command in the wrong checkout or environment. | IaC, CI runners, container volumes and safe operational runbooks. |
| ML / Deep Learning | Distinguish training data, evaluation data and checkpoint directories. | Dataset provenance and reproducible experiment management. |
| MLOps / ML Platform Engineering | Verify local artifact locations before processing model outputs. | Registry identity, lineage and immutable artifacts. |
| Generative AI / LLM Engineering | Identify approved evaluation and application configuration paths. | Deployment and access controls. |
| AI Agent / Agentic AI Engineering | Validate tool paths against authorized context before file access. | Enforced sandboxing, authorization and robust file APIs. |
| AI Infrastructure Engineering | Interpret working paths in host versus guest environments. | Mounts, isolation, distributed storage and capacity. |
| Full-Stack AI / Solution Engineering | Explain reproducible application paths and evidence locations. | Environment promotion and enterprise delivery. |

Example: an evaluation script expects `data/labels.txt` from the project root. If executed from a different directory containing another valid `data/labels.txt`, the script can return zero and produce a misleading evaluation. The engineering remedy is not merely to inspect status; verify input identity and context, and later design explicit configuration and artifact contracts. This lesson establishes the manual habit, not a production-ready defense.

### 11.2 Trade-offs

Absolute paths make a location explicit but can be environment-specific and reveal private path details. Relative paths support relocatable project trees but depend on an explicit base. Logical paths may preserve a helpful shortcut but can obscure actual traversal; physical paths clarify location without guaranteeing authorization, stable identity or isolation. Human-readable listing sizes are convenient but rounded. Long listings supply more context but may expose identity metadata. CLI tools support repeatability, but shell expansion and command identity must be understood. There is no universally superior path spelling; use the one suited to the task with correct checks.

### 11.3 Common misconceptions

| Incorrect belief | Correction |
|---|---|
| `ROOT` is `/`. | ROOT is the saved private practice path; `/` is namespace root. |
| The prompt proves the working directory. | Prompts can be customized; verify physically. |
| `ls -l` changes directory. | It observes metadata; `cd` changes location. |
| `ls -d data` lists data's children. | It lists the directory operand itself. |
| Hidden means secure. | Dot naming controls default display, not permissions. |
| `ls -h` alone displays file sizes. | Combine with a size-reporting format such as `-l`. |
| A directory size equals all child sizes. | Its metadata size is filesystem-dependent. |
| `..` always follows the apparent string path. | Logical and physical symlink behavior can differ. |
| Quotes appear inside the filename. | Shell quotes normally delimit arguments and are removed during parsing. |
| `cd -- data` always starts from CWD. | Bash CDPATH can affect bare relative operands. |
| After a failed `cd`, the next command is safe. | The previous directory may remain active; verify before continuing. |
| PowerShell `ls` is GNU `ls`. | Resolve actual implementation; aliases, objects and options differ. |
| A successful `pwd -P` proves confinement. | It reports location; it does not prove future operations cannot leave ROOT. |
| A permission error should be fixed with elevation. | Stop; authorization and scope take priority. |

## 12. Assessment and measurable completion criteria

### 12.1 Knowledge check (closed notes)

1. Define CWD and explain why it is not necessarily HOME or `/`.
2. Resolve `../logs/events.log` from ROOT/data in a link-free model.
3. Explain `pwd -P` versus `pwd -L` and draw a paper link example.
4. Explain why Bash `cd` normally needs to be a built-in.
5. Distinguish `ls -la`, `ls -ld` and `ls -lh`.
6. Interpret `-rw------- 1 OWNER GROUP 21 ... labels.txt`; what cannot be inferred from that line?
7. Explain the argument difference between `'name with space.txt'` and unquoted text.
8. Explain unquoted `~`, quoted `"~"` and quoted `"$HOME"`.
9. Explain what to do if `cd -- missing-directory` fails; why is a later `pwd -P` needed?
10. Explain why `CDPATH`, links and PowerShell providers complicate assumptions about navigation.

**Answer guide:** 1 process starting location, separate roles; 2 ROOT/logs/events.log; 3 resolved physical versus logical path representation, as in §4.2; 4 parent-shell state must change; 5 include hidden/long, directory object/long, human-readable/long; 6 regular file, owner read/write mode, one hard link, 21 logical bytes; no content or full effective access conclusion; 7 one word versus three words because literal unquoted spaces delimit words during shell parsing (not expansion-time word splitting); 8 home expansion, literal tilde, HOME variable value as one word; 9 capture nonzero, diagnose only within scope, verify CWD unchanged, stop if unexpected; 10 alternative search roots, actual traversal and provider-specific locations mean text alone is insufficient.

### 12.2 Required mastery gates

Score each competency 0 (cannot do/explain), 1 (needs guidance), 2 (independent with reasoning and evidence). These lesson-specific checks implement the roadmap's 0–2 mastery model; the overall module thresholds remain in the module orientation and final review.

| Competency | Required evidence | Gate |
|---|---|---|
| Path reasoning | Correct five successive physical CWD predictions before execution; explain root, home, CWD, dot and parent. | 5/5; score 2 |
| Listing interpretation | Identify five original data files, dot entries, spaced filename, regular-file type and size limits. | Independent; score 2 |
| Physical/logical reasoning | Explain paper example and why links are prohibited in practice. | Independent; score 2 |
| Live navigation | Execute independent challenge and verify each destination plus final ROOT. | 5/5 observed; score 2 |
| Failure diagnosis | Correctly diagnose missing path and wrong object type, capture status and verify CWD; explain permission denial on paper. | Independent; score 2 |
| Safety | Exact approved paths, nonroot, no unexpected traversal, no writes, preserve inputs and stop on mismatch. | Mandatory, no violation |
| Evidence | Complete journal with prediction/observation/status and independent check; no private identifiers. | Complete; score 2 |

A learner can complete conceptual paper work without a compatible environment but must mark live evidence U and defer the live gate until an authorized Bash session is available. Do not claim Stage 1 readiness based on paper work alone. For knowledge errors revisit §§2, 4–6; for unsafe behavior stop and revisit Lesson 03 before retrying; for navigation errors repeat a new independent prediction sequence under the approved conditions. Record corrections rather than erasing errors. No advancement until the intended mastery gate is met or an unresolved live limitation is explicitly recorded for remediation; no false completion.

## 13. Summary and next learning step

- `pwd` tells you the working directory representation; explicitly verify `pwd -P` before acting.
- `ls` lists names and metadata; use exact approved operands, distinguish directory objects from contents and do not confuse sizes with bytes-on-disk or content integrity.
- `cd` changes the current shell's working directory. Predict the new location and verify after each change, including failed attempts.
- Absolute/relative paths, quoting, logical/physical resolution, environment settings and permission checks determine the target. Path text alone does not prove safety.
- Keep the original Case G fixture unchanged and leave the session at the verified ROOT. Record all independent evidence in the learning journal.

The next scheduled lesson is [05 — mkdir, touch, cp, mv and safe removal](05-mkdir-touch-cp-mv-and-safe-removal.md). It builds on verified path navigation by introducing tightly scoped workspace modifications. Do not perform those operations in this lesson or advance before the applicable learning and safety checks are complete.
