# 10 — cp, mv, ln, and Safe rm

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

Engineering work frequently requires staging datasets, renaming experiment outputs, organizing repositories and removing disposable artifacts. A wrong destination can overwrite valuable data, and a link can make two seemingly independent files refer to the same content. This lesson teaches you to predict the filesystem changes, choose the right operation and independently verify the result.

By the end, you should be able to:

- Copy a regular file or a small, known directory hierarchy using `cp`.
- Rename and move files and directories using `mv`, distinguishing same-filesystem renames from cross-filesystem moves.
- Explain directory entries, inode identity, hard links, symbolic links and dangling links.
- Create and inspect both link types, and distinguish them from independent copies.
- Explain how `rm` removes a name, why it is not a recycle bin or secure erasure mechanism, and how to remove one explicitly identified synthetic object safely.
- Predict destination-directory interpretation, collisions, overwrite prompts and partial failures.
- Handle names with spaces, a leading hyphen and literal shell metacharacters without unintended expansion.
- Verify source and destination types, physical parents, content, identity, link count, status and cleanup.
- Choose a safe operation for a local engineering workflow and defend the decision without relying on memorized flags.

## 2. Prerequisites and learning method

| Prerequisite | Reuse here |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admission, normal-user isolation and recovery |
| [04 — Command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands, immediate status and `--` |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Version-matched manuals and built-in/external help |
| [06 — Identity](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Effective identity, authorization |
| [07 — Navigation](07-pwd-ls-cd-and-directory-navigation.md) | `pwd -P`, `ls -la`, `cd` |
| [08 — Paths](08-absolute-relative-paths-dot-dot-and-home.md) | Relative, physical and link-relative paths |
| [09 — Creation](09-mkdir-rmdir-touch-and-mktemp.md) | Private temporary workspace, creation and empty-directory removal |

Reuse Stage 0 filesystem, persistence, process and security concepts and Stage 1 admission rules. If you cannot explain where a relative path starts or why a failed `cd` is dangerous, revisit 07–08 first.

Study in this order: **predict → inspect local help → execute one bounded operation → capture status → verify bytes and object identity → explain → clean up → repeat independently**. `test`, `stat`, `cmp`, `cat`, `readlink`, `printf`, `&&`, `||`, and a short input pipe are used as supervised recipes; later lessons teach their full mechanisms. No general-purpose Bash script or advanced administration is required.

## 3. The filesystem model: names, objects and data

### 3.1 What is a directory entry?

A directory associates a name with a filesystem object. On Linux filesystems with Unix-like semantics, an inode holds information such as object type, permissions, owner, link count, timestamps and references to stored data. The filename is not ordinarily stored as the file's own name inside its inode; directories provide the name-to-object relationship.

An inode number identifies an object within its filesystem, not globally. Compare the device identifier and inode number together (`stat -c '%d:%i'` on GNU Linux) when comparing live objects. Inodes may be reused after deletion. A file path alone is not a durable identity.

```text
input/sample.txt  ── directory entry ──> object A ──> bytes alpha/beta/gamma
output/copy.txt   ── directory entry ──> object B ──> equal bytes initially
output/hard.txt   ── directory entry ──> object A
output/sym.txt    ── directory entry ──> link object C
                                             │ stores ../input/sample.txt
                                             └─ pathname lookup ──> object A
```

This diagram represents a possible arrangement, not a trace. The copied file has its own identity even if a filesystem uses shared physical blocks through copy-on-write. The hard link has no special status as a secondary name: both names are equal references to one object. A symlink stores a pathname, not the target's inode or data.

### 3.2 What actually changes?

| Operation | Name/object relationship | Data implication |
|---|---|---|
| `cp` to fresh destination | Creates another regular object for a regular source | Initially equal contents; later ordinary writes independent |
| `mv` within filesystem (ordinary rename) | Changes name/location of existing object | Normally no copy of file bytes |
| `mv` across filesystems | Usually copies and then removes the source after successful copy | New object; potentially substantial I/O and partial failure |
| `ln` | Adds another name referring to the same object | Both names observe in-place changes |
| `ln -s` | Creates separate symbolic-link object | Lookup follows stored pathname when appropriate |
| `rm` | Removes specified directory entry | Remaining hard links/open references may keep object alive |

Shell parsing precedes utility execution. The utility then requests filesystem operations from the kernel. Interfaces such as file open/read/write, rename, link, symlink and unlink support these changes. Exact system calls and copying mechanisms vary; this is a conceptual model, not a measured trace.

### 3.3 Permissions and constraints

Path traversal requires suitable search permission on containing directories. Copying needs access to the source data and appropriate destination access (creating a new file and overwriting an existing one have different requirements). Moving, linking and removing names involve the relevant parent directories' write/search permissions and other applicable restrictions. An unwritable file may still be removable if its containing directory permits it. Sticky bits, ownership rules, protected hard links, ACLs, read-only filesystems, mount boundaries and security policies can restrict these operations.

Never respond to a permission error with automatic `sudo`, broad permission changes or disabling protections. Detailed permissions and administration belong to Module 02. Use the normal-user private workspace only.

## 4. `cp` — copy files and directories

### 4.1 Syntax and destination selection

Common GNU forms:

- `cp [OPTION]... SOURCE DEST`
- `cp [OPTION]... SOURCE... DIRECTORY`

For a regular file source, an absent destination normally becomes a new file. If the destination is an existing directory, the source basename is placed inside it. If a regular destination exists, ordinary `cp` can replace its contents without asking. If the destination is a symlink to a regular file, GNU `cp` can write through to its target; do not treat the displayed destination name as a guarantee of where bytes go.

| Starting state | Intended command (conceptual) | Result to predict |
|---|---|---|
| `output/` exists; `copy.txt` absent | `cp -i -- input/sample.txt output/copy.txt` | New `output/copy.txt` |
| `output/` exists | `cp -i -- input/sample.txt output/` | `output/sample.txt` |
| `output/copy.txt` exists | Same first command | Confirmation before overwrite |
| Two named sources, existing output directory | `cp -i -- input/sample.txt 'input/with space.txt' output/` | Two named outputs; batch may partially succeed |

These are examples of operand interpretation, not instructions to execute all four on one fixture. Check the resulting leaf path before executing; when the destination is a directory, check both that directory and the expected child name. Avoid trailing slashes on ambiguous symlink operands. For a fresh exact destination GNU `-T` prevents directory-container interpretation but is not a symlink-security control.

### 4.2 Options and safeguards

| Option | Purpose | Important limitation |
|---|---|---|
| `-i` | Ask before overwriting | A prompt does not prove authorization or correct destination |
| `-R` (GNU also `-r`) | Recursively copy directory hierarchy | Can copy much more than intended; bounded known tree only |
| `-p` | Request preservation of mode, ownership and timestamps | Privilege/filesystem constraints may prevent exact preservation |
| `-a` | GNU archive copy: recursive, preserve links and attributes where possible | Not a validated backup; may preserve links you did not expect |
| `-P` | Do not dereference source symlinks | Does not protect against destination symlinks |
| `-L` / `-H` | Follow source symlinks according to option semantics | May read outside the intended tree; not executed here |
| `-n` | Do not overwrite existing destinations | Skip/status behavior varies; GNU cp 9.7 documents it as deprecated |
| `--update=none-fail` | On supporting GNU releases, refuse replacement with a failure for skipped files | Version-specific; not required or used by this lab |
| `-v` | Describe operations | Verbose text is not content verification |
| `--` | End GNU options | Does not validate paths |

GNU `cp` normally follows a source symlink in nonrecursive copying unless a relevant option prevents it. Recursive copy defaults and explicit options differ. Avoid link-bearing trees until you can reason about every path. Only `-R` on a tiny known regular-file tree is practiced. Do not use forced replacement, broad recursion or wildcard-based copying of unknown files. The ordinary fresh copy does not necessarily preserve all metadata; access times can change when data is read, and new inode, owner, permissions and timestamps can differ.

### 4.3 Verification versus assumption

Use `cmp -s -- SOURCE DEST` for a byte equality test on known regular files; its usual status is 0 for identical bytes, 1 for differences, and greater than 1 for trouble. Check the status immediately; a nonzero result is not always a content mismatch. `ls -li` shows inode numbers and link counts; `stat -c '%d:%i'` provides a device/inode identity pair. These are bounded inspection recipes; detailed metadata inspection is taught in lesson 12.

Two files with equal bytes do not necessarily share an inode. Two hard-linked names share the same contents and metadata even if their paths differ. File size alone does not establish equality. A copy may fail midway and leave partial data; a successful command does not necessarily meet a multi-file objective. Inspect actual state and retain original data until verification succeeds.

## 5. `mv` — move and rename

GNU forms: `mv [OPTION]... SOURCE DEST` or `mv [OPTION]... SOURCE... DIRECTORY`.

Renaming changes the name of an object; moving changes its location in the namespace. Moving a source to an existing directory generally uses the source basename inside that directory. A directory can be renamed or moved without a recursive flag, but that changes the paths of everything inside it. Destination collision rules for directories are not identical to files; do not assume `mv` merges arbitrary trees.

| Option | Behavior / decision |
|---|---|
| `-i` | Prompt before replacing an existing destination |
| `-n` | Refuse overwrite; skip/status behavior can vary with version |
| `-T` | GNU exact-destination interpretation; does not establish trust |
| `--no-copy` | On supporting GNU versions, fail rather than fall back to copy when rename fails |
| `-v` | Describe actions; still check state |
| `--` | End GNU option parsing |

### 5.1 Same filesystem versus cross-filesystem

```text
Within a filesystem:   old name ──> inode A
                               rename operation
                       new name ──> inode A

Across filesystems:    old name ──> inode A (filesystem 1)
                               copy data/attributes as supported
                       new name ──> inode B (filesystem 2)
                               remove source after successful copy
```

An ordinary successful same-filesystem rename preserves the object identity. Linux rename can atomically replace an existing eligible destination name, but atomic visibility is not equivalent to power-loss durability, transactional batch execution or application-level consistency. Hard links/open references to the moved object remain valid. Relative symbolic links that are moved into another directory may resolve differently.

GNU `mv` generally falls back to copying across filesystems and then removes the source after a successful copy. Such a move is not an atomic rename across the two filesystems. It can be slower, require space and encounter partial failures. Do not try to simulate it by changing mounts. The labs test only same-filesystem moves. When preserving a valuable source is essential, plan a separately authorized copy, content verification and explicit later disposition rather than assuming a move is a backup.

### 5.2 What must be verified?

Check the exact new path, contents, object type, absence of the old name (including possible dangling symlinks), and preservation of unrelated files. For same-filesystem rename, compare identity before and after. A declined overwrite should leave both source and destination unchanged. If a move fails, inspect both locations; do not blindly retry or delete either side.

## 6. `ln` — hard and symbolic links

GNU forms: `ln [OPTION]... TARGET LINK_NAME`, or multiple targets with a destination directory. In these exercises supply exactly one target and one fresh link name. By default `ln` creates a hard link; `-s` creates a symbolic link. Existing destination names normally cause refusal without replacement options. Do not use forced link replacement.

### 6.1 Hard links

```text
Before:  renamed.txt ──> inode A (link count 1)
After:   renamed.txt ──┐
                      ├─> inode A (link count 2)
          hard.txt ────┘
```

A hard link is another name for the same existing filesystem object, not a second copy. In-place modification through either name changes the shared object. Removing one name reduces its link count, but another hard-linked name still refers to the object. Ordinary hard links cannot span filesystems; Linux normally prohibits directory hard links. Access and protected-hard-link restrictions may apply.

Use hard links only when shared identity is intended. An application that replaces a file by creating a new object and renaming it over one name may break the shared relationship for that name; not all edits are in-place writes. This matters for dataset caching and artifact versioning. Hard links are not independent backups or a mechanism for isolating mutable datasets.

### 6.2 Symbolic links

```text
output/sym.txt ──> separate link object (text: renamed.txt)
                          │ resolve relative to output/
                          v
output/renamed.txt ──> regular file
```

A symbolic link can reference a file or directory on another filesystem and may be created when its target does not yet exist. Absolute link text starts at the root; relative link text is resolved from the directory containing the symlink, not the shell's working directory at the time it is followed. Thus `ln -s -- renamed.txt output/sym.txt` is appropriate when `output/renamed.txt` exists. A relative link to the input sample from `output/` would instead store `../input/sample.txt`.

If the target disappears or is renamed, a symlink can become dangling. If another object later appears at the same target path, the link can resolve to that object. A symlink is not pinned to an inode. Use `ls -li` for the link itself, `readlink` for stored text and `test -L` to detect a link even when dangling. `test -e` follows ordinary symlinks and is false for a dangling link. `test -f` also follows links, so a true result does not prove the named entry is a regular file rather than a symlink to one.

### 6.3 Which should you choose?

| Requirement | Appropriate choice | Trade-off |
|---|---|---|
| Independent mutable data for an experiment | Copy to verified new path | More storage/I/O, potentially shared blocks under CoW but separate logical object |
| Two names intentionally refer to the same file | Hard link on supported same filesystem | Shared changes and lifecycle; no independent recovery |
| Human-friendly reference to a location | Symbolic link | Can dangle or resolve to a changed or untrusted target |
| Relocate an existing object | Move | Old name removed; cross-filesystem copy costs and failures |

## 7. `rm` — remove a name safely

Syntax: `rm [OPTION]... FILE...` on GNU/Linux. Default `rm` removes file names but not directories. For an ordinary final-component symlink operand without trailing slash, it removes the link itself rather than the referred-to object. Intermediate symlinks can still redirect pathname traversal; never treat that rule as universal containment.

When the last hard link is removed, an open file reference can keep the object alive until it is released. Space may not become available immediately. Removal is not a guaranteed recycle-bin action, and it does not securely erase contents from storage, snapshots or backups. Do not assume recoverability.

| Option | Meaning | Policy in this lesson |
|---|---|---|
| `-i` | Ask before each removal | Prefer for manual, explicitly identified synthetic files |
| `-I` | GNU prompts once for qualifying multi-file or recursive requests | Not a per-file confirmation; not needed |
| `-r` / `-R` | Traverse and remove directory hierarchy | Theory only; never execute recursive removal in these exercises |
| `-f` | Suppress prompts and ignore missing operands/files as applicable | Avoid; suppresses useful safeguards/diagnostics |
| `--` | End option processing | Required for leading-dash name recipe |

Do not combine force and recursive removal, use wildcard deletion, delete system/personal files or pass an unverified variable to a removal command. Do not add a recursive flag after an empty-directory removal fails. Use `rmdir` on explicitly named empty directories, as in lesson 09. Never remove an unknown object to make a later command succeed. An interactive `n` may be a successful skip in some utilities; verify the object remains. No destructive practice is performed against anything except owned disposable synthetic entries.

## 8. Laboratory admission and fixture

Use a fresh dedicated normal-user Bash shell on an approved Linux environment (native, guest VM, WSL 2 Linux home or authorized container). No root account, host shares, production data, shared writable directory, credentials or external datasets. A private workspace is not a sandbox for hostile code or concurrent same-user writers.

Confirm `id -u` is not zero, Bash and GNU utilities are available (`command -v`, `--version`, local help), the physical home is approved and recovery is understood. Tools: `mkdir`, `mktemp`, `pwd`, `ls`, `cp`, `mv`, `ln`, `rm`, `rmdir`, `stat`, `readlink`, `cmp`, `cat`, Bash builtins. Do not install anything just to pass. If missing, use the official documentation and mark live work pending.

**Run the following two setup blocks in a fresh dedicated shell for every experiment.** Stop if creation or navigation fails, or if the displayed path is not the new private directory under your authorized Linux home. Check ownership and privacy before continuing. Do not reuse an old `lab` value.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after admission and successful creation, initialize these absent paths. The chain stops after a failure.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
ls -la -- input
```

```text
LAB/ (generated, private)
├── input/
│   ├── sample.txt        alpha, beta, gamma (three lines)
│   ├── with space.txt    one
│   ├── .hidden           hidden
│   └── -note.txt         dash
├── output/               empty
└── logs/                 empty
```

Before each experiment, confirm `pwd -P`, `ls -la -- input output logs`, known regular source types, no symlink parents, fresh destinations and no unexpected objects. The only intentional links are explicitly created within the designated experiments. Use a clean Bash session without unexpected aliases/functions/options (including `errexit` and `pipefail` for status exercises); inspect `type` and help if unsure. A quoted path is not necessarily safe: it can still point outside the lab. The experiment chains use `&&` to stop on unexpected failure; the collision exercises explicitly save the status of a deliberate failure. All expected results below are documented/illustrative for the intended GNU environment, not your observed evidence.

## 9. Guided experiments

Do not run these as one continuous script. Each numbered experiment starts with the fresh standard fixture. The final command(s) in each block remove only that experiment's newly created synthetic output after successful checks; if a chain fails, stop and inspect rather than improvising cleanup. The common fixture cleanup in section 12 is separate. `test` checks a condition; `&&` runs the next command only if the previous one succeeded. A quoted `$(...)` captures output for a comparison; use these as supervised recipes.

### Experiment 1 — Copy, compare bytes and identity

Predict whether source and destination inode identities will match.

```bash
cp -i -- input/sample.txt output/copy.txt &&
cmp -s -- input/sample.txt output/copy.txt &&
ls -li -- input/sample.txt output/copy.txt &&
source_id=$(stat -c '%d:%i' -- input/sample.txt) &&
copy_id=$(stat -c '%d:%i' -- output/copy.txt) &&
test "$source_id" != "$copy_id" &&
printf 'copy verified\n' &&
rm -- output/copy.txt
```

Expected: no prompt because the destination is absent, `cmp` status 0, different device/inode identity pairs and the marker `copy verified`. The exact inode numbers vary. The original is still present. The explicit removal at the end removes only the verified disposable copy. Explain why the copy is not a hard link.

### Experiment 2 — Directory destination and difficult names

Use exact quoted names, including a literal asterisk, not a wildcard selection. Create the extra name only inside the fresh output directory. All leaf destinations are absent.

```bash
printf 'literal\n' > 'output/star*.txt' &&
cp -i -- 'input/with space.txt' input/-note.txt output/ &&
cp -i -- 'output/star*.txt' 'output/star-copy.txt' &&
cmp -s -- 'input/with space.txt' 'output/with space.txt' &&
cmp -s -- input/-note.txt output/-note.txt &&
cmp -s -- 'output/star*.txt' output/star-copy.txt &&
ls -la -- output &&
rm -- 'output/with space.txt' output/-note.txt 'output/star*.txt' output/star-copy.txt
```

Expected: four exactly named output entries before removal. Quotes keep the spaced name together and make the `*` literal. A path such as `output/-note.txt` starts with `o`, but a bare `-note.txt` needs an end-of-options marker or explicit `./` prefix. An end-of-options marker does not stop shell globbing; quoting does. The removal enumerates four exact synthetic names, not a pattern.

### Experiment 3 — Decline a copy collision

Set an explicitly synthetic destination sentinel. The tiny pipe supplies `n` to the expected prompt; it does not authorize replacement. Use `LC_ALL=C` for the command's prompt interpretation. No other inputs or prompts are involved. This is a supervised recipe for a deliberate refusal.

```bash
printf 'sentinel\n' > output/copy.txt &&
{
  printf 'n\n' | LC_ALL=C cp -i -- input/sample.txt output/copy.txt
  rc=$?
  printf 'copy refusal status=%s\n' "$rc"
  printf 'sentinel\n' | cmp -s -- - output/copy.txt &&
  test "$(cat -- input/sample.txt)" = $'alpha\nbeta\ngamma' &&
  rm -- output/copy.txt
}
```

Expected: overwrite prompt, no replacement, both content checks pass. GNU Coreutils 9.7 on the reference platform reports 1 for this refusal; other implementations/versions may differ. Record actual status. In a terminal, you can instead run the command with no pipe and answer `n` when the expected path is displayed; if an unexpected target is shown, stop. Do not answer yes. The sentinel is disposable and explicitly removed only after checking it. Never generalize a piped answer to an unknown interactive operation.

### Experiment 4 — Same-filesystem rename

Copy before moving so the original input is preserved. Predict the identity of the renamed object.

```bash
cp -i -- input/sample.txt output/copy.txt &&
before=$(stat -c '%d:%i' -- output/copy.txt) &&
mv -i -- output/copy.txt output/renamed.txt &&
test ! -e output/copy.txt && test ! -L output/copy.txt &&
test "$before" = "$(stat -c '%d:%i' -- output/renamed.txt)" &&
cmp -s -- input/sample.txt output/renamed.txt &&
printf 'rename verified\n' &&
rm -- output/renamed.txt
```

Expected: old name absent, new identity equal to prior copy, source input unchanged, marker printed. This demonstrates an ordinary rename within the same fixture filesystem, not cross-filesystem behavior. `test ! -e` alone is insufficient to rule out a dangling link.

### Experiment 5 — Decline a move collision

Prepare a copy and a different destination sentinel; stop if either preparation fails. The prompt is deliberately refused.

```bash
cp -i -- input/sample.txt output/moving.txt &&
printf 'keep\n' > output/existing.txt &&
{
  printf 'n\n' | LC_ALL=C mv -i -- output/moving.txt output/existing.txt
  rc=$?
  printf 'move refusal status=%s\n' "$rc"
  cmp -s -- input/sample.txt output/moving.txt &&
  printf 'keep\n' | cmp -s -- - output/existing.txt &&
  rm -- output/moving.txt output/existing.txt
}
```

Expected: the source of the move remains, the existing destination still contains `keep`; the reference GNU version reports status 1. Record the observed status and both states. Do not interpret a skipped operation as a completed relocation. The two outputs are disposable; the original input is untouched.

### Experiment 6 — Hard link and shared data

Operate on a copy, never on the standard input. Predict the link count and result of a controlled append.

```bash
cp -i -- input/sample.txt output/base.txt &&
ln -- output/base.txt output/hard.txt &&
ls -li -- output/base.txt output/hard.txt &&
base_id=$(stat -c '%d:%i' -- output/base.txt) &&
hard_id=$(stat -c '%d:%i' -- output/hard.txt) &&
test "$base_id" = "$hard_id" &&
test "$(stat -c '%h' -- output/base.txt)" = 2 &&
printf 'delta\n' >> output/hard.txt &&
cmp -s -- output/base.txt output/hard.txt &&
test "$(cat -- output/base.txt)" = $'alpha\nbeta\ngamma\ndelta' &&
test "$(cat -- input/sample.txt)" = $'alpha\nbeta\ngamma' &&
rm -- output/hard.txt &&
test "$(stat -c '%h' -- output/base.txt)" = 1 &&
cat -- output/base.txt &&
rm -- output/base.txt
```

Expected: same identity, initial link count 2, both names see appended `delta`, original input has only three lines. After removing the hard link the remaining name has count 1 and the modified bytes. If hard links are unsupported, stop and mark the live activity pending. This is an intentional in-place change on an owned copy, not an instruction to modify shared datasets.

### Experiment 7 — Symbolic link, rename and dangling state

Predict the stored text, then the outcome after the target is renamed. All paths remain inside `output/`.

```bash
cp -i -- input/sample.txt output/base.txt &&
ln -s -- base.txt output/sym.txt &&
ls -li -- output/base.txt output/sym.txt &&
test -L output/sym.txt &&
test "$(readlink -- output/sym.txt)" = base.txt &&
cmp -s -- output/base.txt output/sym.txt &&
mv -i -- output/base.txt output/renamed.txt &&
test -L output/sym.txt && test ! -e output/sym.txt &&
printf 'dangling link verified\n' &&
rm -- output/sym.txt &&
cmp -s -- input/sample.txt output/renamed.txt &&
rm -- output/renamed.txt
```

Expected: the link initially resolves to the copied file. After rename it remains a symlink with stored text `base.txt` but no target at that path. Removing it does not remove the renamed file. The source input remains intact. No target outside the lab is used.

### Experiment 8 — Bounded directory copying and moving

This is the only recursive operation executed in the lesson: copy a known one-file directory tree. No recursive removal. Predict how the destination changes when the source directory is renamed after copying.

```bash
mkdir -- output/tree &&
cp -i -- input/sample.txt output/tree/data.txt &&
cp -Ri -- output/tree output/tree-copy &&
cmp -s -- output/tree/data.txt output/tree-copy/data.txt &&
mv -i -- output/tree-copy output/tree-renamed &&
test ! -e output/tree-copy && test ! -L output/tree-copy &&
cmp -s -- output/tree/data.txt output/tree-renamed/data.txt &&
ls -la -- output/tree output/tree-renamed &&
rm -- output/tree/data.txt output/tree-renamed/data.txt &&
rmdir -- output/tree output/tree-renamed
```

Expected: two separate directories containing equal file bytes. The original `tree` remains while `tree-copy` is renamed. Both child files are explicitly removed, then empty directories removed with `rmdir`. If anything unexpected appears in either directory, do not remove it; stop. For a larger, link-bearing or special-file tree, this simple exercise is not an adequate safety review.

### Experiment 9 — Interactive removal refusal and missing operand

Use a single new disposable file. Verify the refusal, then remove exactly the verified file, then test an expected missing-file failure. Do not confuse a zero refusal status with actual removal.

```bash
printf 'disposable\n' > output/remove-me.txt &&
{
  printf 'n\n' | LC_ALL=C rm -i -- output/remove-me.txt
  rc=$?
  printf 'removal refusal status=%s\n' "$rc"
  printf 'disposable\n' | cmp -s -- - output/remove-me.txt &&
  rm -- output/remove-me.txt &&
  test ! -e output/remove-me.txt && test ! -L output/remove-me.txt &&
  {
    LC_ALL=C rm -- output/remove-me.txt
    rc=$?
    printf 'missing removal status=%s\n' "$rc"
    test "$rc" -ne 0
  }
}
```

Expected: the first operation prompts and leaves the file unchanged (GNU 9.7 returns 0 for this refusal). The explicit noninteractive removal is safe only because the exact owned file was verified in the private lab. The final operation reports the known missing name and a nonzero status. In manual use, prefer `rm -i` for a single verified file; stop if the prompt does not match. Do not suppress the missing-file diagnostic with force.

### Experiment 10 — Integrated roadmap workflow

This is the roadmap's copy → move → hard link → symbolic link → inspect → remove link sequence with explicit state checks. Predict the status, identity and source preservation at every step.

```bash
cp -i -- input/sample.txt output/copy.txt &&
mv -i -- output/copy.txt output/renamed.txt &&
ln -- output/renamed.txt output/hard.txt &&
ln -s -- renamed.txt output/sym.txt &&
ls -li -- output/renamed.txt output/hard.txt output/sym.txt &&
base_id=$(stat -c '%d:%i' -- output/renamed.txt) &&
hard_id=$(stat -c '%d:%i' -- output/hard.txt) &&
sym_id=$(stat -c '%d:%i' -- output/sym.txt) &&
test "$base_id" = "$hard_id" &&
test "$sym_id" != "$base_id" &&
test "$(readlink -- output/sym.txt)" = renamed.txt &&
cmp -s -- input/sample.txt output/sym.txt &&
rm -- output/sym.txt &&
test -f output/renamed.txt &&
printf 'target=%s\n' "$?" &&
cmp -s -- input/sample.txt output/renamed.txt &&
rm -- output/hard.txt output/renamed.txt
```

Expected: the two regular names have the same identity and link count 2; the symbolic link has a distinct identity and resolves to `renamed.txt`. `target=0` after removal establishes the regular target still resolves, and `cmp` confirms source equality. The exact synthetic outputs are cleaned up; original input remains. Explain the difference between a successful status and the independent checks in this workflow.

## 10. Safe operational decision process and troubleshooting

### 10.1 Before changing anything

```text
Need copy, move, link or remove?
  ├─ Is the intended change clear and authorized? no → stop
  ├─ Physical working directory and source/target parent confirmed? no → stop
  ├─ Source exists, expected type, no unintended links? no → stop
  ├─ Destination interpretation and expected leaf known? no → stop
  ├─ Destination absent (including dangling link)? no → refuse / review separately
  ├─ Resource bounded, source preserved where required, recovery available? no → stop
  └─ Execute exact operation → check status → inspect actual state → record evidence
```

For removals, the destination check is replaced by proof that the named removal target is the exact owned disposable object; inspect both the entry and its parent. Never follow a directory symlink for cleanup. Inspect `ls -ld -- NAME` for directory/link type, `pwd -P` for current physical directory, and `test -L`/`test -e` for existence classification. The absence of a leaf is not enough if a parent is a symlink or writable by others. `realpath -e` (next metadata lesson) can help inspect existing parents but does not make checks atomic against later changes. Keep the lab single-user with no hostile writers. A directory alone does not provide containment for untrusted commands.

### 10.2 Failure diagnosis

| Symptom | Plausible cause | Safe response |
|---|---|---|
| `cannot stat` / missing source | Wrong current directory, spelling, removed name | Check `pwd -P`, exact name, link state; do not create a fake input |
| Unexpected nested destination | Existing directory treated as container | Inspect expected child and preserve both locations; do not retry blindly |
| Overwrite prompt | Collision, existing destination | Decline; inspect both objects and plan a new name |
| `File exists` from `ln` | Existing link or file | Do not force replacement; inspect and use a fresh name |
| Invalid cross-device link | Hard link target on another filesystem | Use a verified copy or suitable symlink; do not alter mounts |
| Dangling link | Stored relative path wrong or target renamed | Inspect link text and intended target; only recreate a new synthetic link after verification |
| Permission denied / read-only filesystem | Access or policy restriction | Stop; check authorized identity and scope; no privilege escalation |
| No space / quota / I/O failure | Resource or storage problem | Stop; inspect partial state; do not delete unrelated files |
| `rm` refuses directory | Wrong object type or default nonrecursive behavior | Inspect; if approved and empty use `rmdir`; never escalate to recursion |
| Status 0 but destination unchanged | Declined/skipped operation or wrong expected state | Verify byte content and names; document actual outcome |

A multi-source copy/move/removal is not a transaction. One operand can succeed before another fails. Stop writes, retain both locations, compare against the planned manifest, and recover only through approved backups/snapshot or exact owned synthetic entries. Do not promise undelete or infer secure erasure.

### 10.3 Compatibility and engineering trade-offs

Check `cp --version`, `mv --version`, `ln --version`, `rm --version`, and `man 1 cp` (and corresponding manual pages) where installed. GNU long options, `-T`, `--update=none-fail`, `--no-copy`, `-I`, `stat -c` and particular skip statuses are not universal. On BusyBox/BSD or other Unix implementations, inspect local documentation; do not substitute flags blindly. Basic `cp -i`, `mv -i`, `ln -s`, `rm -i` and `cp -R` are familiar across many implementations, but edge behavior still needs verification. WSL host mounts and non-native filesystems may differ in link, permission and case behavior; use Linux home and mark unsupported activities pending. VM/container isolation depends on configuration; never assume a mounted path is safe.

The size, number and type of files influence copy cost; a rename is often cheaper on the same filesystem, but cross-filesystem moves may cost roughly a full copy plus removal. A 100 MB regular file copied without compression, sparse handling or block sharing may require roughly another 100 MB of data space (metadata and allocation rounding extra); two hard-linked names do not create two independent copies of that data. These are conceptual estimates, not measured disk usage. Avoid large tests here.

## 11. Real-world applications

| Engineering scenario | Choice and reasoning |
|---|---|
| Software release artifacts | Copy into new staging location and verify; publish by controlled rename where the filesystem contract supports it |
| Data engineering dataset staging | Preserve source, create independent output, compare expected manifest and contents; avoid unintended shared mutable hard links |
| ML experiment reproduction | Version a small configuration/data fixture independently before modification; link only immutable artifacts under a defined policy |
| MLOps model artifact selection | A symbolic link may provide a stable name to a versioned artifact, but target validation and lifecycle policy are necessary |
| DevOps/SRE cleanup | Identify exact owned artifacts, scope deletion, confirm and verify; separate log retention and production cleanup policies belong downstream |
| AI infrastructure storage cost | Hard links or copy-on-write may reduce duplicate data blocks under appropriate constraints, but neither replaces retention or backup policy |

These are decision examples, not production deployment instructions. This lesson does not cover distributed storage, secure deletion, backup architecture, advanced filesystem administration or concurrent adversarial safety.

## 12. Independent practice and cleanup

Attempt these without a complete reference solution. Use fresh fixtures and the local manuals. State the expected result, safety checks and failure case before executing.

1. Copy the sample into a new name and prove equal content and separate identity. Explain why checking sizes alone is insufficient.
2. Copy a filename containing spaces and another beginning with a hyphen using exact operands. Predict what a bare leading-hyphen argument would mean without the option terminator.
3. Prepare a new sentinel and decline a copy overwrite; record the actual status and verify both original byte sequences.
4. Rename an independent copy and verify its identity, absence of its old name and preservation of input. Repeat with a refused destination collision.
5. Create two names for one disposable file, predict link counts before and after removing one name, and demonstrate that an in-place edit is shared.
6. Build a relative symbolic link from `output/` to the synthetic input, explain its stored path, and inspect the link without modifying the input. Remove only the link. On paper, explain how relocating the link would change lookup.
7. Create a link to an absent synthetic target within the lab; distinguish `test -L`, `test -e` and `test -f`. Remove only that link. Do not create links outside the lab.
8. Copy a two-file known directory hierarchy to a new location and move the copy. Verify both trees and clean up with exact file names and `rmdir`, not recursive deletion.
9. Design a safe staging plan for a new synthetic dataset including collision policy, source preservation, verification and rollback. Defend why a hard link or `mv` is not the default when an independent mutable copy is required.

### Cleanup contract

Each guided block removes its own explicit outputs after validation. For independent work, retain a written manifest of exact created names; inspect and remove only the specific synthetic entries you created, using `rm -i` for each and `rmdir` for empty directories. Never use a wildcard or recursive removal. If any operation fails or the tree differs from your manifest, stop and preserve the lab for inspection or revert the approved disposable environment.

After all output entries are accounted for and `output/` and `logs/` are empty, inspect `ls -la -- input output logs` and verify the physical current directory is exactly the recorded new lab. The four input files must still be your original synthetic regular files, not links. Only then run the following, answering affirmatively **only** for the four expected disposable fixture paths. If you decline any prompt or see an unexpected name, interrupt the command with Ctrl-C and stop; do not continue answering prompts. The empty-directory checks prevent removal of directories with extra contents.

```bash
rm -i -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME" &&
rmdir -- "$lab"
```

Verify the recorded lab root is absent, and that you are back in the authorized home. The `lab` value must be the exact path created in this session; never reconstruct or guess it. A declined removal may return 0; if any input remains the `rmdir` should refuse. No automatic cleanup, force, recursion or privilege escalation. For unexpected state, do not attempt general recovery commands. Use your approved recovery plan. Retain only sanitized evidence outside the lab in an authorized learning record.

## 13. Evidence and mastery gate

Record one row per operation. Do not publish actual home paths, names of real files, ownership identifiers or other sensitive metadata. Use aliases such as `LAB`, `inode-A` and `inode-B` consistently. Label actual learner output separately from illustrative expectations.

| Evidence field | What to record |
|---|---|
| Environment | Admitted environment type, Bash and utility versions, normal-user status |
| Intended change | Source and destination types, exact synthetic names, planned operation |
| Safety checks | Physical parent, no unintended symlinks, collision/refusal decision, bounded size |
| Prediction | Bytes, identity relation, link count, expected names and status |
| Actual result | Immediate status, diagnostic, sanitized metadata and equality checks |
| Failure response | Which invariant failed, stop decision, source preservation |
| Cleanup | Exact owned objects removed, empty directories removed, no outside writes |
| Limitations | Missing utility, unsupported link semantics or untested activity |

Proposed lesson-level mastery gate (not a replacement for module assessment):

- Explain the five operation types using a name/object/data diagram without assistance.
- Correctly predict destination interpretation, a declined collision and a dangling link.
- Independently complete all applicable guided and independent activities with evidence of source preservation, correct state and cleanup.
- Demonstrate a safe copy, same-filesystem move, hard link, symlink and exact synthetic removal, including deliberate refusal cases.
- Explain why neither `-i`, `--`, quoting, a zero status nor a preflight check alone guarantees safety.
- No unauthorized target, broad deletion, unintended overwrite or privileged execution. Treat a safety breach as a failed gate requiring remediation, not a minor scoring deduction.
- If the platform cannot create links or a tool is absent, document the alternative study and mark the affected live competency pending. Do not declare mastery from a paper trace or this lesson's example outputs.

Review lessons 07–09 if path/fixture checks fail, 04–05 for syntax or documentation, and repeat only on a fresh admitted fixture. Retain evidence for [Lab 02 — Safe file operations](../Labs/02-safe-file-operations-in-a-sandbox.md), [Project 02 — Dataset file organizer](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md) and [module mastery assessment](../mastery-assessment.md).

## 14. Key takeaways and next lesson

A copy creates an independent logical object when made to a fresh regular destination; a move changes its name/location (or copies then removes across filesystems); a hard link shares an object; a symlink stores a pathname; removal deletes a name, not necessarily all data references. Verify actual contents, identities and names; never substitute a successful status for your intended engineering outcome.

Choose exact destinations and bounded fixtures, decline collisions, preserve originals, avoid broad deletion and use explicit cleanup. Learn the limits of your installed implementation instead of trusting generic command examples.

Next: [11 — cat, tac, less, more, head, and tail](11-cat-tac-less-more-head-and-tail.md). It develops safe file-content inspection. Lesson [12 — file, stat, readlink, and realpath](12-file-stat-readlink-and-realpath.md) develops detailed metadata and path verification. Shell quoting and wildcard behavior are expanded in SC03. Do not advance before the applicable mastery gate and remediation requirements are met.
