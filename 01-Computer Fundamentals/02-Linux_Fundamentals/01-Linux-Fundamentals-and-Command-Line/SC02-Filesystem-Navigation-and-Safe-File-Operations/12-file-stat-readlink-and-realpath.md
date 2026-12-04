# 12 — file, stat, readlink, and realpath

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

A dataset called `training.csv` might actually contain a different format. An artifact named `latest` might be a symbolic link to an older model, a missing target or a location outside the intended workspace. A successful command is not sufficient evidence that a file has the intended identity or contents.

This lesson teaches you to investigate a filesystem object before reading, copying, moving or removing it. By the end, you should be able to:

- Use `file` to classify known inputs by their characteristics rather than their filename suffix alone, and explain why classification is heuristic.
- Use `stat` to inspect type, size, ownership, permission bits, inode, device, link count and timestamps.
- Distinguish access time, modification time, status-change time and optional birth time.
- Inspect the stored target of a symbolic link using `readlink`, including a dangling link.
- Resolve an existing pathname using `realpath -e` and distinguish it from GNU default and missing-component modes.
- Compare metadata of a link and its referent using `stat` and `stat -L`.
- Diagnose path, link and type mismatches without modifying original data or escaping the authorized workspace.
- Verify results independently, record sanitized evidence and explain compatibility, trust and race limitations.

## 2. Prerequisites and study method

| Earlier lesson | Reuse in this lesson |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admitted normal-user environment, recovery and isolation |
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Argument boundaries and immediate status |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Version-specific help |
| [06 — Environment identity](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | UID/GID and sanitized environment information |
| [07 — Navigation](07-pwd-ls-cd-and-directory-navigation.md) | Working directory and directory entries |
| [08 — Path resolution](08-absolute-relative-paths-dot-dot-and-home.md) | Absolute/relative paths, links and physical location |
| [09 — Resource creation](09-mkdir-rmdir-touch-and-mktemp.md) | Private fixtures, timestamps and exact cleanup |
| [10 — Copying and links](10-cp-mv-ln-and-safe-rm.md) | Inodes, hard links, symlinks and safe removal |
| [11 — File inspection](11-cat-tac-less-more-head-and-tail.md) | Bounded inspection of known text |

Reuse Stage 0 filesystem, data representation and OS knowledge; follow the Stage 1 overview admission and safe-command requirements. If you cannot predict `cd ..` or explain a hard link versus a symlink, revise those lessons first.

Study method: predict → consult installed documentation → run one bounded example → capture immediate status → compare output and state → explain the mechanism → repeat independently. Simple variables, `printf`, `test`, `&&`, quoting and redirections are supervised recipes here; their detailed shell mechanisms are introduced later.

## 3. Mental model: name, object, contents and metadata

A pathname is a route through directory entries. A regular file is a filesystem object with bytes and associated metadata. Multiple directory entries can identify the same object. A symbolic link is a separate object containing a pathname that can lead to another object.

```text
input/sample.txt ──────┐
                      ├──> regular-file inode A ──> bytes: alpha\nbeta\ngamma\n
input/hard.txt ────────┘           │
                                  └── metadata: size, mode, owner, times

output/link.txt ─────────> symbolic-link inode B
                                 │ stored text: ../input/sample.txt
                                 └── path lookup from output/ ──> inode A
```

This is a conceptual diagram, not a syscall trace. Hard links share the same object; a symlink has its own metadata. The kernel resolves path components in the process's filesystem view. The same absolute spelling can identify different objects in different mount namespaces or guests. An inode number alone is not a globally unique file identifier; compare the filesystem device number and inode together at the time of observation. Numbers can be reused after deletion. Even two canonical pathnames can name the same object via hard links.

### 3.1 Choose the question first

| Question | Utility | What it cannot establish |
|---|---|---|
| What kind of data does this known file appear to contain? | `file` | Safety, complete format validity, schema or authenticity |
| What is the object's recorded size, type or identity? | `stat` | Actual byte equality or full access authorization |
| What pathname is stored in a symbolic link? | `readlink` | Whether that destination exists or is trusted |
| Where does this pathname resolve now? | `realpath -e` | Future identity, authorization, provenance or race-free use |
| What are the known text bytes? | `cat` / `head` (lesson 11) | Metadata or full semantic correctness |

Do not inspect arbitrary device files, sockets, FIFOs, unknown binary contents or production paths. A regular file can still contain secrets, malformed data or terminal escape sequences. Read-only commands can update access times, trigger remote lookup or generate audit records; they are not guarantees of zero system activity.

## 4. `file` — classify a file

Common syntax on Linux with the `file` utility: `file [OPTION]... FILE...`. It is usually provided by the `file` package, not by GNU Coreutils. Its underlying classification library is libmagic in the implementation used here.

Conceptually, classification uses filesystem properties, recognizable patterns in data, and text/encoding heuristics. For example, a known byte signature can indicate a format, while printable bytes may suggest text. This is not equivalent to parsing and validating every record or checking an entire executable. The name `sample.bin` does not make text bytes binary data; the name `sample.txt` does not make arbitrary bytes safe text.

| Option | Purpose in this implementation |
|---|---|
| `-b` | Show classification without the filename prefix |
| `--mime-type` | Show a media-type classification, e.g. `text/plain` |
| `-i` | Include MIME-style type and encoding |
| `-h` | Inspect the final symlink itself rather than following it |
| `-L` | Follow symbolic links to classify the referent |
| `-E` | Treat applicable filesystem errors as command errors |
| `--version` | Identify installed implementation/version |

Explicitly choose `-h` or `-L` when examining a link. The default can depend on implementation and environment (including `POSIXLY_CORRECT` in the reference implementation). `-h` does not prevent following links in earlier path components. Never follow an unknown target simply to discover what it contains. The `file` magic database and configuration influence classification. Do not load untrusted custom magic databases, request automatic decompression of unknown content, or run identified programs.

**Important exit-status distinction:** the reference `file` implementation can report missing/unreadable inputs as ordinary output and still exit successfully without `-E`. Use `-E` where supported when a filesystem error should fail a check, inspect the actual output, and independently establish whether the expected object exists. Even with `-E`, a type guess is not a validation or malware check.

### 4.1 Classification versus semantic validation

Imagine a dataset with a recognizable JSON prefix but missing mandatory fields. Classification may call it JSON or text; neither tells you whether it satisfies an application schema. Likewise, a model artifact with a recognizable serialization header might still be unsafe or corrupt. Never deserialize or execute an unknown artifact based on its classification. Later data-engineering and ML lessons handle schema, integrity and provenance checks in depth.

## 5. `stat` — inspect metadata

GNU syntax: `stat [OPTION]... FILE...`. Linux exposes metadata through interfaces such as `stat`, `lstat`, `fstatat` and `statx`. The CLI utility uses available system/library interfaces; do not assume the command named `stat` necessarily makes the identically named syscall. At the conceptual level, a normal metadata query on a path resolves the path and obtains recorded properties; a no-dereference query observes the final link object instead of its referent.

```text
pathname → kernel pathname resolution → filesystem metadata → stat formatting → stdout
                       │
                       └─ final symlink: observe link OR follow to referent
```

### 5.1 Read the default report

A GNU `stat` report usually includes the following. Exact fields, layout, values and availability vary.

| Field | Interpretation |
|---|---|
| File | Supplied name; for a link the report may show its target text |
| Size | Logical length in bytes for an ordinary regular file; link length is usually stored pathname bytes |
| Blocks / I/O Block | Allocated block count and I/O transfer size hint, not necessarily equal to file size |
| Device / Inode | Filesystem device identifier and object's inode number |
| Links | Count of hard links to the observed object, not the number of symlinks pointing to it |
| Access / Uid / Gid | Mode/permission bits and owner/group identifiers (names if resolved) |
| Access, Modify, Change, Birth | Timestamps; birth may be unknown |

The first `Access` field in a typical report describes permissions, whereas a later `Access` field is a timestamp. Read the complete labels and units. Directory size is not the total size of every descendant. A symbolic link's size is not the target's size. Sparse files may allocate less space than their logical length; allocation details also depend on compression, filesystem and sharing behavior. Example: if `%b` reports 8 and `%B` reports 512, reported allocated bytes are 8 × 512 = 4096. This is not a measure of exclusive physical storage or a billable cloud-storage figure.

A mode such as `0600` grants read/write bits to the owner and no ordinary group/other bits. It does not establish the complete effective access policy: ACLs, capabilities, directory traversal permissions, security policies and mounts can matter. Do not change permissions to make an inspection succeed. The full access-control model is covered in module 02.

### 5.2 Select fields deliberately

GNU options:

| Syntax | Meaning |
|---|---|
| `stat -- PATH` | Metadata of the named object; no final-link dereference by default |
| `stat -L -- PATH` | Metadata of the resolved referent |
| `stat -c 'FORMAT' -- PATH` | Selected fields, with newline after each formatted operand |
| `stat -f -- PATH` | Filesystem-level status, not file-object status |

Useful GNU file-object format sequences (not the `stat -f` field set):

| Format | Value |
|---|---|
| `%F` | Human-readable object type |
| `%s` | Size in bytes |
| `%d:%i` | Device number and inode |
| `%h` | Hard-link count |
| `%a` / `%A` | Octal mode / human-readable mode including type |
| `%u:%g` | Numeric owner and group |
| `%b` / `%B` | Allocated blocks / bytes per reported block |
| `%x`, `%y`, `%z`, `%w` | Human-readable atime, mtime, ctime and birth time |
| `%X`, `%Y`, `%Z`, `%W` | Corresponding whole-second Unix epoch values; `%W` is 0 when unknown |

Use fixed format strings, quoted filenames and `--` on implementations that support it. Do not parse the human-readable default output for automation. Even selected output that includes arbitrary filenames needs a deliberate delimiter strategy; filenames can contain newlines. Those advanced data-processing issues are deferred to module 03.

### 5.3 Interpret timestamps correctly

| Timestamp | Meaning | Example |
|---|---|---|
| atime | Last recorded access | Reading bytes may update it; filesystem policy may suppress or defer updates |
| mtime | Last recorded content modification | A write or explicit timestamp change; directory entry changes affect directory mtime |
| ctime | Last recorded inode-status change | Changes in mode, owner, link count or contents can update it |
| btime | Birth time, when exposed | Creation timestamp; unavailable on some filesystem/interface combinations |

`ctime` is **not** creation time. Birth time is not necessarily the original creation time of data copied from elsewhere. `touch` can set access and modification times on owned fixtures but generally updates ctime to the current system time; it is not a portable creation-time setter. Timestamp precision and display timezone vary. Clock adjustments and cached metadata can complicate event ordering. Do not infer an exact access history or proof of authenticity from these fields alone.

A fixed-time exercise below sets the modification time to UTC 2020-01-02 03:04:05 (epoch 1577934245). Derivation: 2020-01-01 00:00:00 UTC is 1577836800; add 86400 + 10800 + 240 + 5 = 97445 seconds. The file's byte length does not change. No need to change the machine clock.

## 6. `readlink` — inspect the stored link target

GNU syntax: `readlink [OPTION]... FILE...`. Without canonicalization options it prints the text stored in the final symbolic link, followed by a newline by default. A regular file is not a symlink; plain `readlink` fails on it, often without a diagnostic in GNU quiet mode. The command is distinct from the Linux `readlink` syscall, which supplies bytes to a caller-provided buffer.

For `output/link.txt -> ../input/sample.txt`, plain `readlink output/link.txt` yields `../input/sample.txt` even when invoked from the lab root. The target text is interpreted relative to the link's containing directory, not the current directory of the shell that prints it. An absolute target starts at the process's root.

A dangling link has stored target text, but lookup of its referent fails (for example because the target is absent). The link can remain a valid filesystem object. Distinguish `stat link` success from `stat -L link` failure. A nonzero dereference status does not by itself prove the target is missing; permissions, cycles and I/O errors may cause it as well.

| GNU option | Meaning |
|---|---|
| none | Read final symlink text |
| `-v` | Report otherwise suppressed errors |
| `-f` | Resolve a canonical path; final component may be absent |
| `-e` | Resolve only when all required components exist |
| `-m` | Permit missing components |

Prefer `realpath` for expressing canonicalization intent. `readlink -f` does not merely display the stored target, and it is not equivalent to `readlink -e` for a missing target. Do not use a link's displayed text as an executable command. In this lesson all link text is deliberately created and known.

## 7. `realpath` — resolve a canonical pathname

GNU syntax: `realpath [OPTION]... FILE...`. A canonical absolute pathname resolves symlinks and normalizes unnecessary separators and dot/dot-dot components. This is a pathname result in the current environment, not a permanent object identifier. By default GNU uses physical resolution, following symlinks as encountered. Logical mode (`-L`) instead processes parent components before symlink resolution; use the default physical behavior for the checks here.

| Mode | GNU behavior | Appropriate use |
|---|---|---|
| no option | Existing directory components required; final component may be missing | Inspect a planned name, not proof of existence |
| `-e` | Requires the resolved path components to exist | Investigate an existing target |
| `-m` | Allows missing/unavailable components and may treat them as directories | Describe a prospective pathname; not an existence check |

For the simple paths below (no trailing slash, no permission errors), the expected outcomes are:

| Operand | Plain `readlink` | `realpath` | `realpath -e` |
|---|---|---|---|
| `input/sample.txt` | Failure | Absolute sample path | Absolute sample path |
| `output/link.txt` → existing sample | Stored relative target | Absolute sample path | Absolute sample path |
| `output/broken.txt` → missing final file | Stored target | Absolute missing target path | Failure |
| `output/absent/child.txt` | Failure | Failure | Failure |

`realpath -m output/absent/child.txt` may produce an absolute name although neither `absent` nor `child.txt` exists. It creates nothing. Trailing slashes, a non-directory intermediate component, symlink cycles and access errors require separate interpretation. Use installed documentation for exact edge behavior. Do not silently replace a failed `-e` check with a more permissive mode and then claim the target exists.

### 7.1 Safety boundary: canonicalization is not authorization

Resolving a name can traverse directories and links. Do not run it on unknown link chains in an unauthorized location. Within a private, single-user workspace with deliberately created inputs, comparing a canonical target against the exact expected path can catch accidental misdirection. A naive string prefix is insufficient: `/lab/run-other` is not inside `/lab/run`. A boundary-aware comparison requires the root itself or a root-plus-separator prefix, and even that is insufficient against concurrent modifications.

A path can be changed between inspection and action (a time-of-check/time-of-use race). A target inside the root may be a hard link to an unintended object, or a mount exposing other data. Metadata may be stale on remote filesystems. Robust hostile-input and concurrent-filesystem handling requires stronger isolation and appropriate file-descriptor-relative OS interfaces; it is outside this beginner module. Never advertise these checks as a security sandbox or production path-security guarantee.

## 8. Laboratory admission and fixture

Use only an approved normal-user Bash session on the admitted Linux environment. Verify `id -u` is nonzero, `HOME` is the authorized physical Linux home, not a host share or symlink, and no unrelated person/process can modify this private lab. Do not use `sudo`. No network, GPU or paid resources are needed. Before starting, inspect local versions and help:

```bash
command -v file stat readlink realpath
file --version
stat --version
readlink --version
realpath --version
```

If `file` is missing, do not execute its experiments or install packages without separate approval; inspect known synthetic contents and metadata instead, label classification pending. If other required commands are missing, use local/official documentation and mark affected live checks pending. Do not assume an alternative implements GNU flags.

**Create a fresh fixture for each numbered experiment.** The following recipe is a supervised introduction to temporary workspaces. Run only in a disposable lab shell after the manual preflight. Stop if any command fails; do not continue on an unexpected path. The initial command must succeed before proceeding to fixture creation. The `test` guards are deliberately simple, not a general containment algorithm.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Confirm the printed physical location is the newly created private directory. Only then run:

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
printf 'Fixture ready\n'
```

Expected sample size: 6 + 5 + 6 = 17 bytes (each ASCII line includes one LF). The directory tree is:

```text
linux-cli.<unique>/
├── input/
│   ├── sample.txt
│   ├── with space.txt
│   ├── .hidden
│   └── -note.txt
├── output/
└── logs/
```

Use known fixture paths only. Before each operation, verify physical working directory, expected source/parent and absence of any unexpected output entries. Do not execute later commands after a failed creation or verification. All experiments are independent; don't run them together in the same directory. Examples are expected results, not observations from your own lab. Capture statuses immediately when indicated. After each experiment, follow the exact cleanup checklist in section 13.

## 9. Guided experiments

### Experiment 1 — Type classification and filename suffix

Predict whether an identical text payload with a `.bin` suffix changes its data type. Create only the named new output in the fresh fixture.

```bash
cp -i -- input/sample.txt output/sample.bin &&
file -h -- input/sample.txt output/sample.bin input &&
file -b -- output/sample.bin &&
file --mime-type -- output/sample.bin
```

Expected: both regular files appear as text; `input` is a directory; the MIME type is typically `text/plain`. Labels may vary with database and locale. `-b` omits the filename; the final MIME command still prints the filename prefix. Verify the copy's known text, size and distinct identity later. No binary content is emitted by this demonstration. Clean `output/sample.bin` after verifying it is the owned regular copy.

### Experiment 2 — File classification and failure semantics

The path `input/absent.txt` is deliberately missing. Predict both messages and exit statuses; this is a read-only negative test.

```bash
file -- input/absent.txt
printf 'default status=%s\n' "$?"
file -E -- input/absent.txt
printf 'error mode status=%s\n' "$?"
```

Expected with `file` 5.46: first invocation reports the absent file but returns 0; second produces an error and nonzero status. Do not assume the diagnostic must be on stderr; this implementation may print it on stdout. The enclosing command sequence ends with `printf`, so its final status is not the tested status. Do not treat a textual error as a successful classification. No output file is created.

### Experiment 3 — Read and compare metadata

```bash
stat -- input/sample.txt
stat -c 'size=%s mode=%a owner=%u:%g links=%h id=%d:%i' -- input/sample.txt
stat -c 'type=%F size=%s' -- input
```

Expected: sample is regular, size 17, mode normally 600 and link count 1 under the private fixture assumptions; IDs and timestamps are environment dependent. Directory reports directory type and its own size. If actual mode differs, investigate the lab environment before further writes; do not assume permissions from this example alone. Identify at least three fields whose values are not file contents.

### Experiment 4 — Compare link and referent metadata

This is the central workflow specified by the roadmap. Verify the link's expected relative target and absence of an existing output entry before creation.

```bash
ln -s -- ../input/sample.txt output/link.txt &&
file -- input/sample.txt &&
stat -- output/link.txt &&
stat -L -- output/link.txt &&
readlink -- output/link.txt &&
realpath -e -- output/link.txt
```

Expected link text `../input/sample.txt`; final absolute path is the lab's `input/sample.txt`. The first `stat` describes the link, the second describes its referent. The link's stored text is 19 ASCII bytes (3 + 6 + 10); the target holds 17 bytes. This length comparison is illustrative for ordinary filesystem symlinks, not every virtual filesystem link. Redact the absolute home prefix in notes. Clean the named symlink, not its target.

### Experiment 5 — Device/inode identity and hard links

Make a hard link only within the fresh fixture. This intentionally changes the source inode's link count and ctime; the content must remain unchanged.

```bash
ln -- input/sample.txt output/hard.txt &&
ln -s -- ../input/sample.txt output/link.txt &&
stat -c '%d:%i links=%h size=%s' -- input/sample.txt output/hard.txt output/link.txt &&
stat -L -c '%d:%i links=%h size=%s' -- output/link.txt
```

Expected: source and hard link share device/inode and link count 2; symlink is a different object; dereferenced symlink matches source. Explain why `realpath -e output/hard.txt` would retain the hard-link pathname, not choose a unique original name. Remove the two exact output names during cleanup; the source link count returns to 1, but ctime need not return to its previous value.

### Experiment 6 — Timestamp interpretation

Use a separate scratch file so the original sample's timestamps are not deliberately set. A command-local `TZ=UTC` selects display/interpretation timezone; it does not change host time.

```bash
cp -i -- input/sample.txt output/time.txt &&
TZ=UTC stat -c 'access=%x modify=%y change=%z birth=%w' -- output/time.txt &&
TZ=UTC touch -m -t 202001020304.05 -- output/time.txt &&
TZ=UTC stat -c 'modify=%y epoch=%Y change=%z birth=%w size=%s' -- output/time.txt
```

Expected: mtime `2020-01-02 03:04:05` UTC, epoch 1577934245, size 17. Change time refers to inode status, not the specified historical time; exact current times and birth availability vary. Verify contents have not changed. No clock setting or timestamp changes to original data. Remove only `output/time.txt`.

### Experiment 7 — Inspect a link without following, then follow the known target

```bash
ln -s -- ../input/sample.txt output/link.txt &&
file -h -- output/link.txt &&
file -L -- output/link.txt &&
readlink -v -- output/link.txt
readlink -v -- input/sample.txt
printf 'regular-file readlink status=%s\n' "$?"
```

Expected: a link description, then a text classification; stored target text; the final `readlink` fails because its operand is a regular file. This negative test has no side effect. If creation or any prerequisite in the first chain fails, stop before running the negative test. Clean the exact link.

### Experiment 8 — Dangling symlink

The target `input/absent.txt` must not exist. Make only the new named link within the fixture.

```bash
ln -s -- ../input/absent.txt output/broken.txt &&
readlink -- output/broken.txt &&
stat -c 'type=%F' -- output/broken.txt
stat -L -- output/broken.txt
printf 'dereference status=%s\n' "$?"
realpath -e -- output/broken.txt
printf 'existing path status=%s\n' "$?"
realpath -- output/broken.txt
readlink -f -- output/broken.txt
readlink -e -- output/broken.txt
printf 'strict readlink status=%s\n' "$?"
```

Expected: stored text `../input/absent.txt`, symbolic-link metadata, two nonzero dereference/existence statuses, then two prospective absolute target names and a nonzero strict `readlink` status. The link exists while the referent does not. This is an intentionally missing target, not a reason to create it automatically. Stop if the setup chain fails. Remove only `output/broken.txt`.

### Experiment 9 — Existence modes and canonical paths

Compare a known existing file and deliberately missing names. No files are created by this experiment.

```bash
realpath -e -- ./input/../input/sample.txt
realpath -- output/new.txt
realpath -e -- output/new.txt
printf 'missing final status=%s\n' "$?"
realpath -- output/absent/child.txt
printf 'missing parent status=%s\n' "$?"
realpath -m -- output/absent/child.txt
```

Expected: absolute sample path, absolute prospective `output/new.txt`, failure for strict missing final, failure for missing intermediate directory, absolute prospective `output/absent/child.txt` with `-m`. Neither prospective path is created. Verify with a listing of `output`; it should remain empty.

### Experiment 10 — Verify a known artifact before reading it

Predict every check. This uses only a deliberately created internal symlink and the exact expected sample path. If any part of the chain fails, stop; never substitute a broader or permissive path.

```bash
ln -s -- '../input/with space.txt' output/artifact.txt &&
readlink -- output/artifact.txt &&
resolved=$(realpath -e -- output/artifact.txt) &&
expected=$(realpath -e -- 'input/with space.txt') &&
test "$resolved" = "$expected" &&
test -f "$resolved" &&
stat -L -c 'type=%F size=%s' -- output/artifact.txt &&
file -L -- output/artifact.txt &&
head -n 1 -- "$resolved"
printf 'workflow status=%s\n' "$?"
```

Expected: stored target `../input/with space.txt`, regular-file type, size 4, text classification and line `one`, workflow status 0. This is a controlled verification of a known artifact, not a generic safe reader for arbitrary paths. The `file` result is informative, not a conditional content-validation gate. Without `file`, record that portion as pending and do not claim the full chain was executed. Clean the exact new symlink.

## 10. Troubleshooting, compatibility and trade-offs

| Symptom | Investigation | Safe response |
|---|---|---|
| `file` reports text for `.bin` | Compare known bytes and actual type; confirm database/implementation | Do not rename or execute it merely to match a suffix |
| `file` reports missing input with status 0 | Check output, use supported `-E`, verify expected object | Treat absence as failure, not a valid classification |
| `stat` succeeds but `stat -L` fails | Inspect stored link text, check authorized target existence and access | Stop before following unknown targets or making repairs |
| Inodes differ despite identical sizes | Check device/inode, then compare known contents separately | Do not infer byte inequality solely from identity |
| `readlink` returns nonzero | Is the final component a symlink? Use `-v` if supported | Use `stat`/`realpath` for the intended question |
| `realpath` returns a missing name | Check mode used and verify with `-e` | Do not act on a prospective path as if it exists |
| Birth time is `-` | Check filesystem/implementation support | Record unavailable; do not replace with ctime |
| `Permission denied` or link loop | Check the authorized path and directory traversal; stop | Never escalate privileges or rewrite a real link to investigate |
| Command not found / unknown option | `command -v`, version and local manual | Use documented alternative and leave live evidence pending |

GNU Coreutils `stat -c` is not the BSD/macOS `stat -f` formatting interface; the meaning of `-f` differs. `readlink -f`, `realpath -e`, GNU format specifiers and `file -E` are not universal options. BusyBox builds can expose fewer flags. Native Linux, Ubuntu VMs and WSL Linux-home filesystems can behave differently from host-shared or network storage. Containers may have different mount namespaces and missing utilities. Timestamp precision, mode bits and inode reporting depend on the actual filesystem/provider. Do not change a mount or install a tool just to make the demonstration pass.

When missing utilities prevent a live check, consult `man 1 file`, `man 1 stat`, `man 1 readlink`, `man 1 realpath`, or the supported online manuals. `man 2 stat` describes the programming interface, not command-line flags. Use `--help` only where supported. Metadata-only checks and known-content inspection are alternatives for understanding, not a substitute for live `file` classification mastery.

## 11. Real-world engineering applications

| Context | Useful practice | Limitation |
|---|---|---|
| Software builds and backend deployment | Check artifact type, path, byte length and expected release link | Still validate hashes, signatures and build manifests |
| Data engineering | Detect wrong input type, missing targets and unexpectedly empty files before ingestion | Type/size alone cannot validate schema, quality or record counts |
| DevOps/SRE/platform | Diagnose a broken release symlink and inspect metadata without changing the deployment | Do not repair live links or inspect customer data without authorization |
| ML and MLOps | Verify checkpoint path, storage location, and provenance references before loading | Never load untrusted serialized model files; timestamps do not prove model lineage |
| GenAI/agentic workflows | Inspect the approved document/artifact reference before downstream processing | File classification is not prompt-injection detection or authorization |
| AI infrastructure | Identify a mistakenly referenced host-mounted path in a lab or job environment | Namespace boundaries and mount access require separate controls |

Metadata checks are generally cheaper than full byte scans, but remote metadata lookups may be slow and cached. `file` may need to read content, whereas `stat` does not need to read regular file payloads for ordinary metadata. Use inexpensive checks first and stronger content/provenance validation when warranted. Do not trade safety for convenience. Advanced file permissions, filesystems, backups, automation and data-processing validation are taught in subsequent modules.

## 12. Independent practice (no complete solutions)

Use a fresh private fixture for each activity. Predict results first; consult local manuals if needed. Do not reuse commands mechanically or inspect external data.

1. Make a known text copy with a different suffix. Classify both and explain what the classification cannot prove.
2. Produce a compact metadata report for a known fixture file: type, size, mode, numeric owner/group, and device/inode. Explain each field.
3. Create one hard link and one symbolic link to a known fixture. Predict the link counts and identity comparisons, then verify and remove only your created entries.
4. Set a fixed UTC mtime on a scratch copy using a different timestamp. Work out expected size and epoch with documentation, and explain which metadata should change. Verify content separately.
5. Create a dangling link to a nonexistent internal target. Determine which inspections work and which fail. Do not create the missing target as a repair.
6. Given a path containing `.` and `..`, predict the physical canonical target. Verify it without writing anything.
7. Compare the three canonicalization modes on a missing final name and a missing parent. Prove that the commands did not create either name.
8. Diagnose an intentionally misdirected link pointing to the wrong **internal** known fixture. Propose a no-write inspection sequence, verify mismatch and stop before changing it.
9. A colleague says `ctime` proves when a dataset was created and `file` proves it is safe. Explain both mistakes and specify what further evidence is needed.
10. Design a safe artifact-inspection checklist for a future Bash job runner. Explain why a canonical pathname and a successful status do not establish race-free authorization.

For exercises 1–8, record prediction, actual status, output interpretation, source preservation and cleanup. For 9–10 provide reasoning, not commands against real systems. Complete exercises independently before requesting hints or solutions.

## 13. Evidence, explicit cleanup and mastery gate

### 13.1 Record evidence

Use the existing progress tracker and evidence convention. Distinguish documented expected, illustrative, observed learner-lab and simulated results. Keep only sanitized identifiers (e.g. `<LAB>/input/sample.txt`, `<INODE_A>`). Record environment, tool versions, command, expected result, immediate status, observed fields, explanation, known limitations and cleanup. Do not include personal paths, names, account IDs, secrets or production metadata in shared evidence.

Example worksheet (fill with your observations):

| Check | Predicted | Observed / status | Interpretation |
|---|---|---|---|
| Link stored text | Relative path | — | — |
| Link vs referent identity | Different inode | — | — |
| Referent size | 17 bytes | — | — |
| Missing strict canonicalization | Nonzero | — | — |
| Input content | Original bytes unchanged | — | — |

### 13.2 Cleanup

Before cleanup, inspect `pwd -P`, `ls -la -- input output logs` and the exact named object(s) created by your experiment using `stat` or `ls -ld`. Confirm the physical current directory is your newly created lab, no directory or parent has been replaced by a symlink, and there are no unexpected entries. Stop on any mismatch. Reading data may have changed atime and link creation/removal changes link count and ctime; distinguish those expected effects from unintended changes.

Only remove the named synthetic output created by that experiment: `output/sample.bin` (1), `output/link.txt` (4 or 7), `output/hard.txt` and `output/link.txt` (5), `output/time.txt` (6), `output/broken.txt` (8), or `output/artifact.txt` (10). Experiments 2, 3 and 9 create no output. For each exact existing output, use the safe single-file `rm --` procedure of lesson 10 after inspection. Do not remove a link's referent via the resolved path. For independent exercises, record and inspect only your own exact outputs.

Retain sanitized notes outside the fixture only in the approved evidence location. After clearing the known outputs and confirming the four original synthetic inputs, use the following cleanup only if the inventory is exact and you have confirmed you no longer need those inputs. The chain stops on failure; do not escalate to recursive or force removal. `rmdir` must refuse an unexpected nonempty directory. If the final path or ownership is uncertain, stop and use the approved recovery/snapshot procedure instead.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME" &&
rmdir -- "$lab"
```

This is a destructive action on explicitly owned synthetic files only. Verify beforehand that `$lab` is the saved exact workspace name under the admitted home, and the home still refers to the approved directory. After success, check the lab no longer exists using `test ! -e "$lab"` and `test ! -L "$lab"`; capture their statuses separately. If a check fails, stop and inspect without further deletion. Do not copy this cleanup to an unrelated directory.

### 13.3 Mastery gate

The lesson is complete only when you can independently demonstrate the following (these are lesson-level criteria, not a claim of your current competency):

- Explain the distinction between filename, contents, metadata, link text and canonical pathname without a memorized script.
- Select the correct utility and options for a new known fixture; show classification, metadata, stored target and existing canonical path.
- Predict and verify link versus referent identity, size, and hard-link count; identify expected timestamp changes.
- Demonstrate a dangling-link failure and explain the difference between default `realpath`, `-e` and `-m`.
- Explain why `file` classification and zero status do not prove a safe, valid object; demonstrate the missing-input status caveat for the installed implementation.
- Verify original bytes, scope and safe cleanup, with no unauthorized reads, writes or privilege escalation.
- Document results independently, accurately label unavailable tests, and explain why path inspection cannot guarantee future safety.

All safety requirements are mandatory. If any required live tool is unavailable, mark its practical gate pending and arrange an approved compatible lab later. If reasoning or execution fails, revisit the corresponding subsection, repeat on a new fixture and record reassessment. No score or threshold is imposed beyond these observable outcomes.

## 14. Key takeaways and next lesson

Use `file` for a type estimate, `stat` for recorded properties, `readlink` for stored symlink text and `realpath -e` for existing canonical paths. Examine both the link and its target where appropriate, verify actual contents separately, and do not use a resolved path as automatic authority to operate on it.

This concludes the theoretical files in SC02. The filesystem operation and inspection evidence will be reused in [Lab 02 — Safe file operations](../Labs/02-safe-file-operations-in-a-sandbox.md) and the [dataset file organizer project](../Projects/02-interactive-dataset-file-organizer-with-safe-bash.md). Retain the evidence for subsequent module assessment. The next scheduled lesson is [13 — which, type, command, whereis, and PATH](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md); it shifts from filesystem-object inspection to how the shell discovers and resolves commands.
