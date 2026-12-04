# 03 — File Types, Inodes, Links and Directory Entries

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC01-Filesystem-Architecture-and-File-Search/`  
**Scheduled file:** 03/70  
**Version:** 1.0 — reviewed candidate; see separate review report for release status  
**Practice scope:** R (observations; access may update metadata) and F (private fixture changes only). No root, device I/O, account, mount or system configuration changes.

## 1. Purpose and learning outcomes

A filename is not the same thing as a file. Imagine two names, `model.bin` and `release.bin`, that appear to contain the same checkpoint. If they are hard links, modifying the contents through either name modifies the same underlying object. If one is a symbolic link, changing where its target name points can change what an application opens. If they are independent copies, editing one normally leaves the other unchanged. The difference matters for dataset versioning, deployment, backups, security and storage diagnosis.

This lesson develops the object model behind the directory tree studied in Lesson 01 and the virtual filesystem interfaces studied in Lesson 02. You will learn to reason about what a name denotes, what a process actually opens, and when space can be reclaimed. The objective is not to implement a filesystem or memorize inode numbers.

After studying and practising, you should be able to:

- Identify all seven conventional Linux file types and distinguish file type from filename extension, format and permission bits.
- Explain directory entries, inode metadata, VFS dentries, data allocation and filesystem-specific identity.
- Interpret `ls -li`, GNU `stat`, `readlink`, file-type tests and a bounded inode-capacity query.
- Predict the effects of creating, renaming, modifying and removing hard and symbolic links.
- Distinguish an open file descriptor from a path and explain deleted-but-open files without destructive experiments.
- Explain why free bytes do not guarantee available inodes and why inode identity does not prove content equality or durability.
- Apply the model to shared model artifacts, logs, datasets and restoration verification; document observations and uncertainty independently.

## 2. Prerequisites and study method

Study [Lesson 01 — filesystem hierarchy](01-linux-filesystem-hierarchy-bin-etc-var-home-opt-tmp-usr.md) and [Lesson 02 — proc, sys and dev](02-proc-sys-dev-and-virtual-filesystems.md) first. Reuse Stage 0 storage, OS/process and filesystem concepts from `06-Storage-Devices-and-Data-Persistence/`, `08-Operating-Systems-and-Process-Management/` and `10-Filesystems-Files-and-Data-Formats/`. Reuse Module 01 file operations, quoting, exit status, redirection and basic links. Follow the lab-admission policy in `00-Stage-1-Overview/`.

Entry diagnostic (answer without AI): what is an absolute path? What is a mount point? What distinguishes a device node from a regular stored file? How do you verify an exit status? Why must you never run administrative demonstrations on an unapproved host? If uncertain, revise the corresponding upstream lesson before running commands.

Learning sequence: conceptual diagrams → metadata interpretation → predict each operation → guided practice → independent variation → explain and verify evidence. No Python, C programming, additional packages or paid cloud resources are needed. Allow approximately 2–3 active hours as a proposed study estimate, not a curriculum-mandated duration.

## 3. Linux filesystem objects and their types

### 3.1 Type, content format and access are separate

Linux uses a common filesystem interface for many different objects. A file type describes the kernel-visible kind of object, not necessarily its contents. A `.csv` filename could refer to a regular file, a directory or a symbolic link; only examination establishes what it is. A regular file can contain text, executable machine code, compressed bytes or a trained model. Permissions are separate metadata governing access, subject also to credentials, parent-directory traversal, mount restrictions and security policy.

| Type | `ls -l` leading character | Purpose | Representative example (illustrative) |
|---|---|---|---|
| Regular file | `-` | Byte sequence; may be persistent, temporary or kernel-generated | `data/a.txt` |
| Directory | `d` | Namespace containing names that reference objects | `data/` |
| Symbolic link | `l` | Path reference interpreted during lookup | `data/latest.txt -> a.txt` |
| Character special file | `c` | Device-specific character/stream-like interface | `/dev/null` |
| Block special file | `b` | Block-addressable device interface | A verified guest virtual disk node |
| FIFO (named pipe) | `p` | Named interprocess byte-stream endpoint | `data/demo.fifo` |
| Socket | `s` | Path-bound local interprocess communication endpoint | An application-owned Unix-domain socket |

The `c` and `b` classifications describe interfaces, not proof of physical hardware or permission to access a device. A character device is not necessarily a literal one-byte-at-a-time device. A block device is not a directory or a normal stored file containing a disk image. Lesson 02 covers their kernel relationship and major/minor device numbers. Do not open arbitrary device nodes.

A FIFO has a directory name and metadata, but a communicating process sends bytes through a kernel pipe buffer rather than storing them as the FIFO's persistent payload. Opening a FIFO in the usual blocking mode may wait for a peer. A Unix-domain socket can support local process communication, for example a service and its local client. Some Unix-domain sockets have no filesystem pathname. A socket pathname alone does not prove a service is listening or healthy. In this lesson inspect metadata only; do not connect to sockets, read pipes or create device nodes. Socket programming and process communication are outside this lesson's scope.

### 3.2 Reading a listing

Illustrative output, not a recording from your computer:

```text
-rw-------  2 learner learners  6 Dec  3 10:00 a.txt
drwx------  2 learner learners  ...              subdir
lrwxrwxrwx  1 learner learners  5 Dec  3 10:01 sym.txt -> a.txt
prw-------  1 learner learners  0 Dec  3 10:02 demo.fifo
```

The first character is the type; the next nine positions encode the usual permission bits (special-bit display and ACL markers are covered later). The next numeric column is the link count. Owner, group, size (or device numbers for a device), displayed timestamp and name follow. Spacing above is illustrative; do not parse human-readable `ls` output as a stable data format. Linux symbolic-link mode commonly displays as `lrwxrwxrwx`; this does not grant everyone access to the target. Detailed ownership and effective access belong to SC02.

## 4. Directory entries, inodes and internal architecture

### 4.1 Mental model: names are references

A directory is itself a filesystem object. Its contents represent directory entries. For a conventional Unix-style filesystem, a directory entry associates a name in that directory with an inode number; multiple entries may reference the same object. On ext4, a directory entry can additionally record the file type as an optimization. The exact on-disk format is implementation-specific.

An inode (index node) represents a filesystem object and its associated metadata. The filename normally belongs to the parent directory entry, not to an inode's single canonical name. A pathname is a sequence of directory names ending at an object, not an identifier stored as a unique full path in each inode.

```text
Logical namespace (illustrative, one filesystem)

  data/ [directory inode 40]
      directory entries            object metadata            file data
      +-------------------+       +----------------------+    +-----------+
      | a.txt   -> 101    |------>| inode 101            |--->| alpha\n   |
      | hard.txt-> 101    |------>| regular; nlink=2     |    +-----------+
      | subdir  -> 102    |--+    | owner/mode/size/time |
      +-------------------+  |    +----------------------+
                             +---> inode 102 (directory) --> its entries
```

Here the two names of inode 101 are equally valid; there is no privileged "original" name in the inode. The numbers are invented solely to illustrate the mechanism. An ordinary directory has its own inode and is traversable through its entries. `.` refers to the current directory and `..` generally to its parent, with root and mount traversal semantics handled by the kernel. On traditional Unix-style directories a directory link count is often 2 plus the immediate subdirectory count. Do not use that as a universal rule (some filesystems report different counts, and ext4 can use a special link-count value for large directories).

### 4.2 What inode metadata tells us

| Information | Purpose | GNU `stat -c` format |
|---|---|---|
| Containing filesystem device identity | Distinguish filesystem instances for ordinary object comparison | `%d` (decimal) |
| Inode number | Object number within filesystem | `%i` |
| File type | Distinguish object kinds | `%F` |
| Mode | Type/permission-related mode; displayed octal permissions | `%A` symbolic, `%a` octal |
| User/group ID | Numeric ownership | `%u`, `%g` |
| Hard-link count | Number of hard references reported by filesystem | `%h` |
| Apparent size | Logical length in bytes for ordinary files | `%s` |
| Allocated blocks | Allocation count and unit | `%b`, `%B` |
| Access time (atime) | Recorded last access, subject to update policy | `%x` |
| Modification time (mtime) | Last recorded content modification | `%y` |
| Status-change time (ctime) | Last recorded inode status change | `%z` |
| Birth time (if supported) | Recorded creation time | `%w` (`-` if unknown) |
| Name used for inspection | Operand/display name, not a canonical inode name | `%n` |

The inode can contain or refer to allocation mappings, inline data, extended attributes and other filesystem-specific metadata. The diagram uses a pointer to data as a mental model, not a universal fixed disk layout. `stat` exposes selected attributes, not every byte of an on-disk inode or all ACL/security information.

**Timestamp reasoning:** changing a file's contents generally changes mtime and ctime; changing its mode generally changes ctime without modifying contents. Adding a hard link changes link count and ctime. Renaming or removing entries affects relevant directory metadata. Reading may update atime, but mount policies such as relatime or noatime and filesystem semantics affect updates. Timestamp resolution, caching and concurrent changes can obscure comparisons. ctime is not creation time. Do not infer a security audit history or exact ordering from timestamps alone.

### 4.3 Path lookup, dentry cache and file descriptors

```text
Application requests open("data/a.txt")
                |
                v
VFS path resolution (current directory, mount context, access checks)
                |
      resolve "data" -> directory object
                |
      resolve "a.txt" -> name mapping
                |
                v
       filesystem inode / object
                |
       open file description in kernel
                |
       process descriptor (small integer)
                |
       subsequent read/write using descriptor
```

The Linux kernel's VFS uses in-memory dentries to cache pathname lookups, including negative lookups. A VFS dentry is not the persistent on-disk directory record. Filesystem code looks up entries and instantiates in-memory inode objects as required. A successful open creates an open file description, which tracks information such as the current offset and status flags; a process file descriptor refers to it. Multiple descriptors can share an open description (for example after duplication). Independent opens of the same object may have distinct descriptions and offsets. A pathname is resolved when opened; later renaming that name does not automatically redirect an already-open descriptor.

Access checks, symbolic links, mount crossings, concurrent updates and implementation-specific caching complicate this simplified flow. Pseudo-filesystems may create inode objects in memory rather than having a disk inode table. Do not use raw-disk tools or attempt to inspect kernel memory for this lesson.

### 4.4 Inode identity is scoped

On conventional Linux filesystems compare the pair `(st_dev, st_ino)` from metadata, not inode number alone. For example:

| Path | Filesystem device ID (illustrative) | Inode (illustrative) | Conclusion |
|---|---:|---:|---|
| `/lab/a` | 100 | 101 | Same identity as `/lab/b` |
| `/lab/b` | 100 | 101 | Same object in this observation |
| `/other/a` | 200 | 101 | Same number, different identity |
| `/lab/c` | 100 | 102 | Different object, may contain equal bytes |

`st_dev` is the containing filesystem's reported device identifier, not a disk serial, filesystem UUID or the major/minor numbers of a device node (`st_rdev`). A bind mount may expose an existing filesystem/object through another path. Btrfs inode numbers are scoped to a subvolume; overlay, network and emulated filesystems can expose synthesized or changing identifiers; compare in the same meaningful view and observe implementation limits. Inode numbers may be reused after an object is reclaimed. This pair is not a permanent global identifier, cryptographic hash, model version ID or an authorization proof. A metadata comparison is a point-in-time observation; concurrent changes can invalidate it.

## 5. Hard links, symbolic links and copies

### 5.1 Hard links: one object, multiple names

`ln SOURCE DEST` creates another hard link to an existing file when permitted. In this lesson both operands are fresh controlled paths on one filesystem, the source is a regular file, and the destination does not exist. Do not use `-f`, `-b` or existing destination directories. A successful link does not duplicate the file payload. Both names share inode metadata and contents. Writing through one existing name updates the same object; unlinking one name leaves the other. A copy instead normally has an independent inode; reflink/copy-on-write files can share physical extents without sharing inode identity.

Hard links cannot be created across mount boundaries on Linux (even two distinct mounts of the same filesystem can produce `EXDEV`). Ordinary applications cannot hard-link directories. Filesystem support, link-count limits, protected-hardlink policy and parent-directory access can prevent creation even on one filesystem. Do not relax security policy to make a lab pass. If a tool's source operand is itself a symbolic link, link-following rules and options matter; use a regular source here.

### 5.2 Symbolic links: a separate object containing a path

`ln -s TARGET LINK_NAME` creates a symbolic link. The target string can denote a file or directory, even across filesystems, and need not exist at creation. A relative target is resolved relative to the directory containing the symbolic link, not the shell's working directory at the time the link is later followed. An absolute target is resolved from the process's root. A symbolic link has its own inode, and creating one does not increment the target inode's hard-link count. It can be dangling when its target cannot be resolved, or part of a cycle (lookup may fail with `ELOOP`).

```text
Directory data/ (one filesystem)
  a.txt    ----+----> inode 101 [regular, nlink=2] ----> bytes
  hard.txt ----+
  sym.txt  ---------> inode 205 [symlink, nlink=1]
                            |
                       stored "a.txt"
                            |
                    resolve in data/ -> inode 101
```

GNU `stat` without `-L` reports metadata for a final symlink itself; `stat -L` follows it to the target. This is related to the `lstat` versus `stat` system-call distinction. `readlink LINK` prints the stored path text, not necessarily a resolved absolute path. GNU `readlink -e LINK` requires all components to exist for canonical resolution. `test -L LINK` tests whether the final path is a link, whereas `test -e LINK` tests existence after following it. An inaccessible target can also cause a negative existence test; do not assume every failure is a dangling link without evidence.

### 5.3 Comparison and trade-offs

| Property | Hard link | Symbolic link | Independent ordinary copy |
|---|---|---|---|
| Object identity | Same inode as source | Own inode; resolves a path | New inode |
| Source path removed | Other name still works | May dangle | Copy still works |
| Same contents guaranteed? | Same object while names resolve to it | Depends on current resolution | Not after independent edits |
| Cross filesystem | Not for creation | Target may cross | Usually possible, subject to permissions |
| Directory support | Not ordinary directory hard links | Can point to directory | Directory copying requires appropriate recursive operation |
| Main trade-off | Shared mutations; not independent backup | Flexible references; path can break or be replaced | Space/copy cost; separate logical object |

**Worked example (illustrative):** start with one 6-byte regular file `a.txt`. Its link count is 1. Create `hard.txt` as hard link: count becomes 2; there are still only 6 logical payload bytes for that inode. Create `sym.txt` with stored target `a.txt`: its own size is 5 bytes for these ASCII characters, and target count remains 2. If an independent copy is made, there are two regular objects with 6 bytes each, totaling 12 logical payload bytes. This is not a claim about physical allocation: metadata, inline data, compression, sparse allocation, reflinks and block rounding affect space.

## 6. Deletion, renaming and storage release

For ordinary files, unlink removes a directory entry and decreases the inode's link count. In the common local-filesystem case, the file becomes reclaimable once its final hard name and last active references are gone. Open file descriptors and mappings can keep an unlinked object alive; snapshots, reflinks, filesystem transactions and storage implementation details may delay or prevent physical space reclamation. Unlink is not secure erasure, and no recovery guarantee follows from deletion.

```text
Start:    a.txt + hard.txt ---> inode 101 (nlink=2)
Remove a:         hard.txt ---> inode 101 (nlink=1)
                          sym.txt -> a.txt [unresolved]
Open hard.txt:      fd -----> inode 101 (nlink=1)
Remove hard:        fd -----> inode 101 (nlink=0; still accessible via fd)
Close last fd:                object eligible for reclamation if no other refs
```

Renaming a file within a filesystem normally changes its directory association, not its inode. Replacement of an existing name can make that name refer to a different inode while a process still holds the old one. Moving across filesystems may require a copy and removal, so `mv` is not universally identity-preserving or atomic. Atomic publication and durable checkpoint commits are different guarantees, developed in Lesson 18. Do not perform replacements on real services or datasets.

A service that holds a deleted log open can continue writing to it. The directory scan no longer finds the name, but space may remain allocated. Observe and diagnose; never kill or restart an unknown service to release space. This model supports later capacity and log-retention lessons. Removing a symbolic link with `rm` removes the link itself when used on the link pathname without a trailing slash, not the resolved target. Be precise about path and operation. Unlink authorization depends substantially on parent-directory permissions and other policy, not solely on write access to file content. SC02 develops the permission mechanism.

## 7. Inode capacity and allocated space

Many filesystems need metadata resources for each file, including zero-byte regular files. On a conventional ext4 filesystem the inode pool is largely determined at formatting and can grow with filesystem expansion; free data blocks do not necessarily imply free inodes. XFS allocates inode structures dynamically subject to limits and space; Btrfs has different metadata allocation and may not expose conventional finite inode totals. Network and overlay views can report server- or layer-dependent values. A zero or unavailable inode count does not prove exhaustion.

Example (illustrative): a filesystem reports 1,000 inodes, 900 used, 100 free. Utilization = 900 / 1,000 × 100 = 90%. If all reported inodes are used, new objects may fail with `ENOSPC` even with data space available. Permissions, quotas and other allocation constraints can also prevent creation (with potentially different errors). Never create mass files or fill disks to demonstrate this.

`stat -c '%s %b %B'` reports apparent bytes, allocated block count and bytes per reported block. Suppose it reports `6000 16 512`. Allocated bytes = 16 × 512 = 8,192; difference = 2,192 bytes relative to apparent length. This is an example, not a guaranteed filesystem allocation unit or a total accounting of metadata. Sparse files can show a logical length larger than allocated bytes; compression and sharing complicate physical accounting. `df -i .` queries the filesystem containing the current path; it does not count only files in that directory. More detailed `df`/`du`, inode exhaustion and storage diagnosis belong to Lesson 13.

## 8. Command reference for this lesson

Use GNU implementations for the examples. Check installed `man` or `--help` if the behavior differs. A successful command is not sufficient evidence of a correct target or correct interpretation.

| Command / essential syntax | Interpretation / status | Class and constraint |
|---|---|---|
| `ls -li DIRECTORY` | Long listing with inode column; GNU ls 0 success, 1 minor problem, 2 serious problem | R, bounded fixture |
| `stat -c '%d %i %h %F' PATH` | Device, inode, count, type; 0 success, nonzero error | R; final symlink not followed by default (GNU) |
| `stat -L -c FORMAT PATH` | Follow link and report target metadata; missing target causes failure | R |
| `readlink PATH` | Stored symlink target; 0 success, nonzero failure | R; no payload access |
| `readlink -e PATH` | Canonical existing path; nonzero on resolution failure | R |
| `test -L PATH`, `test -e PATH`, `test -f PATH`, `test -p PATH`, `test -c PATH` | Link, resolved existence, regular, FIFO, character device tests; true 0, false 1 (invalid invocation may fail differently) | R |
| `ln SOURCE DEST`, `ln -s TARGET LINK` | Create hard or symbolic link; 0 success, nonzero failure | F; fresh known paths; no forcing |
| `mkfifo PATH` | Create named pipe; 0 success, nonzero failure | F; metadata only, never open pipe |
| `df -i .` | Containing filesystem's inode report; 0 success, nonzero failure | R |
| `rm -- PATH`, `rmdir -- DIRECTORY` | Remove exact named object / empty directory; 0 success, nonzero failure | F; only enumerated owned fixture entries |

`--` ends option parsing in these GNU commands. Always quote variable expansions. On minimal or non-GNU implementations `stat -c`, format tokens, `readlink -e`, and long options can differ. Never treat a false test as a verified missing object if the parent is inaccessible. File type tests other than `-L`/`-h` generally follow final symlinks. `ls -i` alone does not expose the device ID. Reading unknown special files may block, consume resources or trigger device actions; metadata inspection is safer.

## 9. Guided practical investigation

### 9.1 Admission and setup

Use an authorized non-root Bash shell in a disposable Linux VM or an approved Linux-native private home. No host shares, production volumes, real model artifacts, secrets or system configuration changes. In WSL use a verified Linux-home filesystem, not `/mnt/c`; in a container use an admitted private workspace, not a mounted host directory. If identity, home mount, permission or tool support is unclear, stop and use the diagrams. Do not install software or elevate privilege just for this exercise. Resource budget: fewer than 12 objects, tiny synthetic text (< 1 KiB), one open descriptor, no background jobs, no arbitrary filesystem traversal.

Open a dedicated Bash session so `exit 1` below terminates that lab shell if a check fails. Run each Bash block in the same shell, in order; do not paste the entire lesson at once. The commands use explicit failure checks. Record the exact command's status immediately if studying a failure; do not continue after an unexpected result. Use the preflight observation to confirm the physical home is authorized, Linux-native and private before proceeding. A private directory is not a security sandbox against hostile code.

```bash
test "$(id -u)" -ne 0 || exit 1
for tool in ls stat readlink findmnt df mktemp mkdir ln mkfifo cat rm rmdir; do
    command -v "$tool" >/dev/null || exit 1
done
cd -- "$HOME" || exit 1
pwd -P || exit 1
findmnt --target . -o TARGET,FSTYPE || exit 1
```

Stop here until you have visually verified the environment and the physical directory. No prior objects are modified. `umask 077` is scoped to the dedicated lab shell; the following commands create a fresh private directory and one known file. If the directory is not fresh or is unexpected, stop, keep the path and request assistance. No recursive deletion is needed.

```bash
umask 077
LAB="$(mktemp -d -- "$HOME/linux-inodes-lab.XXXXXXXX")" || exit 1
cd -- "$LAB" || exit 1
test -d "$LAB" && test ! -L "$LAB" && test -O "$LAB" || exit 1
LAB_PHYS="$(pwd -P)" || exit 1
LAB_MODE="$(stat -c '%a' -- "$LAB")" || exit 1
case "$LAB_MODE" in
    700|2700) ;;
    *) printf 'Unexpected lab directory mode; stop.\n' >&2; exit 1 ;;
esac
mkdir -- data data/subdir || exit 1
printf 'alpha\n' > data/a.txt || exit 1
stat -c '%d %i %h %F %s %a %n' -- data/a.txt || exit 1
```

Expected: a regular six-byte file with link count 1; typical mode 600 without an unusual parent default ACL. Inspect actual result instead of assuming mode. If the private directory's permissions are not appropriate, stop; do not weaken them. `mktemp -d` requests owner-only access; the explicit guard accepts 700 or 2700 (an inherited setgid bit, explained in Lesson 08), with no group/other access bits. This is a mode check, not an exhaustive ACL or security audit. Record environment, version, and physical directory locally (redact before sharing).

### 9.2 File types and inode metadata

Predict the inode count, file size and type for `data/a.txt`, `data/subdir` and a new FIFO. Create only the named FIFO in the fixture. Inspect `/dev/null` metadata only as the known example from Lesson 02, without opening it. Socket and block-device types remain documented examples; no server or special device creation is required.

```bash
mkfifo -- data/demo.fifo || exit 1
ls -li -- data || exit 1
stat -c '%F %s %h %n' -- data/a.txt data/subdir data/demo.fifo /dev/null || exit 1
test -f data/a.txt && test -d data/subdir && test -p data/demo.fifo || exit 1
test -c /dev/null || exit 1
stat -c 'atime=%x mtime=%y ctime=%z birth=%w' -- data/a.txt || exit 1
```

Expected: regular, directory, FIFO and character device. Actual directory size and count vary. A FIFO is a metadata endpoint, not a text file. Never run `cat data/demo.fifo`: it may block. `/dev/null` is inspected using metadata, not read or written. If it is absent or nonstandard, stop and mark that observation pending. Timestamps can differ across systems.

### 9.3 Hard-link identity and symbolic-link resolution

Before running, draw the names-to-inodes diagram and predict the new link counts. Create links only to the known regular file within the fixture; both destinations are absent.

```bash
test -f data/a.txt && test ! -L data/a.txt && test -O data/a.txt || exit 1
test ! -e data/hard.txt && test ! -L data/hard.txt || exit 1
test ! -e data/sym.txt && test ! -L data/sym.txt || exit 1
ln -- data/a.txt data/hard.txt || exit 1
ln -s -- a.txt data/sym.txt || exit 1
ls -li -- data || exit 1
stat -c '%d %i %h %F %n' -- data/a.txt data/hard.txt data/sym.txt || exit 1
readlink -- data/sym.txt || exit 1
RESOLVED="$(readlink -e -- data/sym.txt)" || exit 1
test "$RESOLVED" = "$(readlink -e -- data/a.txt)" || exit 1
stat -L -c '%d %i %h %F %n' -- data/sym.txt || exit 1
A_ID="$(stat -c '%d:%i' -- data/a.txt)" || exit 1
H_ID="$(stat -c '%d:%i' -- data/hard.txt)" || exit 1
S_ID="$(stat -c '%d:%i' -- data/sym.txt)" || exit 1
T_ID="$(stat -L -c '%d:%i' -- data/sym.txt)" || exit 1
test "$A_ID" = "$H_ID" && test "$A_ID" = "$T_ID" && test "$A_ID" != "$S_ID" || exit 1
test "$(stat -c '%h' -- data/a.txt)" = 2 || exit 1
```

Illustrative result (numbers not fixed):

```text
100 101 2 regular file data/a.txt
100 101 2 regular file data/hard.txt
100 205 1 symbolic link data/sym.txt
a.txt
100 101 2 regular file data/sym.txt
```

The last line follows the link but retains its operand name in the display. Same pair for a/hard proves same reported identity here; same pair when following sym proves its current target. Different pair for sym without `-L` proves that the link itself is a separate object. A new `ln` may fail on a filesystem that does not support links. Do not force creation or alter the filesystem; stop and record the limitation.

### 9.4 Shared mutation and removal of one name

This block writes only to the owned synthetic regular file through its hard alias. Confirm the identities again immediately before writing. Then remove only the known name `data/a.txt`; the remaining hard link preserves the payload. Do not apply this sequence to any external or shared artifact. No backup of the six-byte synthetic file is necessary because it is deliberately disposable and its creation recipe is recorded.

```bash
test -f data/hard.txt && test ! -L data/hard.txt && test -O data/hard.txt || exit 1
test "$(stat -c '%d:%i' -- data/hard.txt)" = "$A_ID" || exit 1
printf 'beta\n' > data/hard.txt || exit 1
cat -- data/a.txt || exit 1
test "$(cat -- data/a.txt)" = beta || exit 1
test -f data/a.txt && test ! -L data/a.txt && test -O data/a.txt || exit 1
test "$(stat -c '%d:%i' -- data/a.txt)" = "$A_ID" || exit 1
rm -- data/a.txt || exit 1
test ! -e data/a.txt && test ! -L data/a.txt || exit 1
stat -c '%d %i %h %F' -- data/hard.txt || exit 1
test "$(stat -c '%h' -- data/hard.txt)" = 1 || exit 1
test -L data/sym.txt && test ! -e data/sym.txt || exit 1
readlink -- data/sym.txt || exit 1
if stat -L -- data/sym.txt; then
    printf 'Unexpected target resolution; stop.\n' >&2
    exit 1
else
    printf 'Expected failure: stat -L status=%s\n' "$?"
fi
test "$(cat -- data/hard.txt)" = beta || exit 1
```

Expected: reading either existing regular-file name returns `beta` before unlink; after unlink hard.txt still has original inode and count 1; sym.txt is dangling and `stat -L` returns nonzero. `readlink` can still print its stored `a.txt`. This deliberate expected error is not an infrastructure failure. Capture the code in the `else` immediately. If output differs, investigate the fixture and stop rather than attempting a global correction.

### 9.5 Open descriptor after removal of final name

This is a bounded Linux-specific demonstration using the same synthetic object. The Bash `exec` builtin with redirection only opens a descriptor without replacing the shell; `{held}` requests an unused descriptor. Record the shell PID via `BASHPID` before using external commands so the proc path refers to this shell, not the `stat` or `cat` subprocess. Do not inspect other processes. No background service is started.

```bash
test -f data/hard.txt && test ! -L data/hard.txt && test -O data/hard.txt || exit 1
test "$(stat -c '%d:%i' -- data/hard.txt)" = "$A_ID" || exit 1
test "$(stat -c '%h' -- data/hard.txt)" = 1 || exit 1
exec {held}< data/hard.txt || exit 1
LAB_PID="$BASHPID"
FD_PATH="/proc/$LAB_PID/fd/$held"
stat -L -c '%d %i %h %F' -- "$FD_PATH" || exit 1
rm -- data/hard.txt || exit 1
test ! -e data/hard.txt && test ! -L data/hard.txt || exit 1
readlink -- "$FD_PATH" || exit 1
stat -L -c '%d %i %h %F' -- "$FD_PATH" || exit 1
test "$(stat -L -c '%d:%i' -- "$FD_PATH")" = "$A_ID" || exit 1
test "$(stat -L -c '%h' -- "$FD_PATH")" = 0 || exit 1
IFS= read -r -u "$held" observed || exit 1
printf 'Read through existing descriptor: %s\n' "$observed"
test "$observed" = beta || exit 1
exec {held}<&- || exit 1
test ! -e "$FD_PATH" && test ! -L "$FD_PATH" || exit 1
```

Expected on the supported local lab: before unlink, count 1; after unlink, count 0 but same device/inode via the existing descriptor; `readlink` commonly displays a pathname with ` (deleted)`; `read` retrieves the original text; after close that descriptor path disappears. The demonstration proves continued access despite removal of all hard names and then closure of this descriptor. It does not measure physical block reclamation, rule out every external reference, prove secure erasure or prove durability. If procfs or filesystem semantics prevent the expected observation, exit the dedicated shell (closing its descriptors) and mark the exercise pending. NFS can retain an internal renamed object while a client holds it open; do not expect identical `nlink=0` observations everywhere.

### 9.6 Capacity and cleanup

Predict that creating the tiny fixture is not sufficient to cause meaningful disk pressure. Inspect the containing filesystem's inode accounting, and inspect allocated blocks of one fresh tiny file. Do not compare fluctuating global usage as evidence of the exact fixture's allocation.

```bash
df -i . || exit 1
printf 'small\n' > data/size.txt || exit 1
stat -c 'bytes=%s blocks=%b block_unit=%B' -- data/size.txt || exit 1
```

Expected: size 6 bytes. Calculate `blocks × block_unit` from actual result. `df -i` may show unsupported or unusual data; document rather than guessing. Do not install tools, allocate large files or retry with elevated privileges.

Remove precisely the remaining known fixture objects. Preconditions: correct private shell, correct physical directory, owned directory and entries, no unexpected data, all operations from preceding steps completed. If an earlier step failed, inspect locally and remove only individually verified owned fixture entries, or discard the disposable guest. Never use recursive deletion or wildcards. No cleanup is attempted outside the original fixture. If a check fails, stop rather than broadening the command.

```bash
test -n "${LAB:-}" && test -n "${LAB_PHYS:-}" || exit 1
test "$(pwd -P)" = "$LAB_PHYS" || exit 1
test -d "$LAB" && test ! -L "$LAB" && test -O "$LAB" || exit 1
test -d data && test ! -L data && test -O data || exit 1
test -d data/subdir && test ! -L data/subdir && test -O data/subdir || exit 1
test -L data/sym.txt && test "$(readlink -- data/sym.txt)" = a.txt || exit 1
test "$(stat -c '%u' -- data/sym.txt)" = "$(id -u)" || exit 1
test -p data/demo.fifo && test ! -L data/demo.fifo && test -O data/demo.fifo || exit 1
test -f data/size.txt && test ! -L data/size.txt && test -O data/size.txt || exit 1
ls -la -- data || exit 1
```

Visually verify that `data/` contains only `subdir`, `sym.txt`, `demo.fifo` and `size.txt` (besides `.` and `..`), and that `subdir` is empty. If there is anything unexpected, stop. Then execute the following exact-name cleanup:

```bash
rm -- data/sym.txt data/demo.fifo data/size.txt || exit 1
rmdir -- data/subdir data || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB" || exit 1
test ! -e "$LAB" && test ! -L "$LAB" || exit 1
printf 'Fixture absence verified.\n'
```

Close the dedicated lab shell to restore its scoped umask and environment. `rmdir` refuses nonempty directories. This guards against accidental removal of unrecognized content; the lab is not designed to withstand concurrent hostile modifications. No real host data is altered.

## 10. Environment compatibility and troubleshooting

| Environment / filesystem | What to expect and how to respond |
|---|---|
| ext4 on supported Linux guest | Conventional inode and directory-entry model; verify local features, link counts and mounts. |
| XFS/Btrfs | Similar user-visible file types and links where supported; allocation, sharing, inode accounting and identifier scope can differ. |
| FAT-family / emulated or network mounts | May lack native Unix inode/link semantics or expose synthetic IDs. Do not force unsupported operations. NFS caching and unlink behavior can differ. |
| WSL 2 | Prefer Linux-home fixture; Windows-mounted DrvFS permissions and special objects depend on configuration and Windows behavior. Do not change WSL or Windows settings. |
| Container with OverlayFS | Layer identity and copy-up can change metadata behavior; only inspect controlled upper-layer fixture; no host access. |
| Restricted container / no procfs | Metadata labs may work; open-descriptor procfs exercise may be pending. Use diagram and explain what cannot be demonstrated. |
| Cloud VM | Same guest principles, but storage and mount characteristics depend on provider; no paid provisioning required. |

Troubleshoot from evidence, not from a guess:

| Symptom | Likely explanations | Safe next step |
|---|---|---|
| Same inode number for apparently unrelated files | Different filesystems; reused number; overlay identity effects | Compare device/inode pair in same view; record filesystem context. |
| `ln` fails: cross-device link | Separate mounts/filesystems | Inspect known parent mounts; use appropriate copy or symbolic reference after requirements review. |
| `ln` fails: permission denied or operation not permitted | Parent traversal/write restrictions, protected hardlinks, unsupported filesystem | Inspect own fixture and documented restrictions; do not elevate or bypass policy. |
| `ln` fails: file exists | Destination already exists, possibly a dangling link | Stop; inspect name with `test -L` and metadata. Never add `-f` blindly. |
| Link points to wrong file or no file | Incorrect relative path, renamed target, missing component, inaccessible path | `readlink` stored text, `stat -L` result, inspect known parent path. |
| `stat` on symlink and target differs | Different objects; expected no-follow behavior | Compare `stat` with `stat -L` deliberately. |
| File removed but space still occupied | Open references, other hard names, snapshots, allocation accounting | Record counts, mount and observed state; defer service diagnosis to authorized later work. |
| New file fails with ENOSPC despite free bytes | Inode or metadata exhaustion or another allocator constraint (quotas can instead return EDQUOT) | `df -i .` and bounded capacity inspection; do not delete unknown data. |
| FIFO read appears hung | No peer / blocking semantics | Do not open FIFO during this exercise. If accidentally blocked in your dedicated foreground lab, interrupt that command with Ctrl+C. |
| `stat` or `readlink` format differs | Non-GNU utilities or unsupported flags | Consult installed documentation; do not interpret an error as a valid observation. |

An observation is not a diagnosis until alternatives have been evaluated. For unexpected failures preserve only redacted metadata, exit status and the known fixture path. Do not restart services, alter permissions broadly, mount disks or repair filesystems as a response to this lesson's errors.

## 11. Engineering application and judgment

| Scenario | Reasoning and decision |
|---|---|
| Data engineering: versioned synthetic dataset | Hard links can save payload duplication but a mutable alias can change another version. Require immutable-by-policy artifacts or independent versioned copies as appropriate; verify content separately. |
| ML/MLOps: `current` model reference | A symbolic link can identify a release path; validate resolution, trusted directory ownership and target before opening. Existing workers may still hold the old inode. Version identity, health checks and durability require separate evidence. |
| DevOps/SRE: rotated log still growing | The writer may retain an open file description even if a name changes. Investigate authorized evidence and choose the documented reopen/restart procedure later, not forced deletion. |
| Backend: Unix socket pathname exists | File type alone does not prove a listener is running; service readiness and functional health need separate checks. Do not connect to arbitrary sockets. |
| Backups and security | Two hard names are not independent recoverable versions. Copying a symbolic link versus following it changes what is backed up. Preserve metadata and link relationships according to policy; verify restore and contents. |
| AI infrastructure: millions of small shards | Metadata/inode constraints can dominate capacity. Plan shard layout, monitor both bytes and inode availability, and evaluate trade-offs with real workload evidence. |

Security principle: names can change between an inspection and an operation (time-of-check/time-of-use). A path may contain links in intermediate components even if the final path is not a symlink. Avoid operating on untrusted shared paths; private fixtures reduce risk but are not general-purpose race-resistant security boundaries. Do not teach destructive recursive commands, root operations, link-based privilege attacks or advanced secure-open APIs here. Later security and service lessons develop appropriate controls.

## 12. Independent exercises and mastery gate

Attempt these after the guided exercise. Use a fresh tiny fixture or paper reasoning as specified; do not reproduce supplied commands blindly. No solution key is included before you attempt them. For practical tasks use the same admission policy, choose fixed new names, independently predict and verify state, and remove only owned fixture objects. Do not create device nodes, start socket servers, access other processes or cause exhaustion.

1. Draw a directory containing a regular file with two names, a directory and a symlink. Label metadata, entries and data separately.
2. Interpret a synthetic listing with type markers `-`, `d`, `l`, `c`, `b`, `p`, `s`. For each identify one safe observation and one incorrect assumption.
3. In a fresh fixture make one regular file and two hard aliases. Predict link counts before and after removing exactly one alias. Prove identity with independent metadata checks and report actual outputs.
4. Create one relative symbolic link within a nested fixture directory, with its target in that same directory. Change the shell working directory and explain why the target still resolves. Remove only the target and distinguish link existence from resolved existence.
5. Paper: a symlink stores `../versions/v2.bin` in `/lab/releases/current`. Draw its resolution and explain why the current shell directory does not decide the result. What if a component is missing? Do not create external paths.
6. Compare two synthetic regular files with equal bytes but separate objects; demonstrate equality does not establish identity. Use a simple known payload and metadata, not a real dataset.
7. Paper: `(device=5,inode=17)` and `(device=8,inode=17)` are reported for two paths. Explain what can and cannot be inferred, including reuse over time.
8. Explain, then independently reproduce the deleted-but-open demonstration with new names and one descriptor. Predict count and readable payload before each state transition. Close the descriptor and verify absence. If procfs is restricted, supply a diagram and record the live requirement as pending.
9. Calculate allocated bytes from illustrative `stat` results `size=10241, blocks=24, unit=512`; separately compute inode utilization for 12,000 used out of 15,000 total. Explain why neither proves exact physical disk consumption.
10. Incident exercise (simulation): a synthetic data ingest reports no space left, but the disk dashboard shows 20% free bytes. Propose a bounded diagnostic sequence and at least two alternative causes. No stress test.
11. Incident exercise (simulation): two model paths have matching checksums; the second was accidentally updated while editing the first. Describe the evidence needed to distinguish hard links, symlinks and independent copies. Propose a safer versioning policy.
12. Write a one-page evidence report with environment, commands and exit statuses, predicted versus actual values, independent checks, discrepancies, limitations and verified cleanup. Explain the name/inode/data model without consulting this document.

### Evidence contract and exit decision

Use evidence classes from the module roadmap: D documented behavior, I illustrative examples/calculations, S simulation, E observed execution in an identified environment, P pending live verification. All example numbers above are I unless you independently observe them; no claim is made about your environment or mastery.

| Checkpoint | Required evidence (proposed lesson-level gate consistent with roadmap) |
|---|---|
| Conceptual understanding | Explain seven types, directory entries, inode fields, dentry versus persistent entry, identity scope and timestamps without confusing names or contents. |
| Practical metadata | Actual bounded output with type tests, pair comparisons, link count and target resolution. |
| Link lifecycle | Independently predict and verify hard-link count changes and dangling link behavior; explain equal bytes versus same inode. |
| Open references | Observed descriptor lifecycle in admitted environment or explicit P if unsupported; explain why unlink and reclamation differ. |
| Capacity reasoning | Correct independent calculations and diagnosis without resource exhaustion. |
| Safety and cleanup | Authorized non-root environment, no real data or unsafe device access, exact-name cleanup and absence verified. |
| Engineering judgment | Explain backup, deployment and shared-artifact implications, including uncertainty and platform differences. |

Do not mark complete merely because the commands returned zero. If any mandatory evidence is missing or an explanation is wrong, mark it incomplete or pending, revisit the relevant section, and repeat a fresh independent variation. Safety failures block progression until corrected. A simulated result does not substitute for required live evidence; agree on a suitable approved environment before attempting the affected gate. This lesson does not itself certify module-level mastery.

Next scheduled lesson: [11 — find by name, type, size, time, owner and permissions](11-find-by-name-type-size-time-owner-and-permissions.md). The inode and pathname model supports safe traversal, followed by [12 — locate and updatedb](12-locate-updatedb-and-search-index-awareness.md). [Lab 01 — filesystem map and inode inspection](../Labs/01-filesystem-map-and-inode-inspection.md) integrates these topics. [Lesson 13 — capacity and inode usage](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) and [Lesson 18 — data durability](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/18-sync-buffered-writes-and-data-durability.md) expand the associated storage mechanisms. Links identify planned curriculum paths; later files may not yet exist. Detailed access controls, search predicates, capacity diagnosis, backup and service recovery remain owned by their scheduled lessons.
