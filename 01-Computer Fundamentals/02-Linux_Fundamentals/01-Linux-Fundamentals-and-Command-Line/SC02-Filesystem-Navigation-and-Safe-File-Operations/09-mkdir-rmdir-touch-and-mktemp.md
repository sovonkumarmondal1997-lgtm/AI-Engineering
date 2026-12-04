# 09 — mkdir, rmdir, touch, and mktemp

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

Engineering workloads need a reliable place to put inputs, results, logs and intermediate files. Creating a directory is not the same as validating a workspace; creating a file is not the same as writing its contents; generating a name is not the same as reserving that name safely.

This lesson develops the ability to create and remove bounded filesystem objects, understand timestamp changes, and safely allocate temporary resources. It prepares you for file copying and linking, script-based workspace preparation, and subsequent automation projects.

After completing the lesson, you should independently be able to:

- Create one directory or a nested directory hierarchy using `mkdir`.
- Explain what happens when a directory already exists or a required parent is missing.
- Remove an explicitly identified empty directory with `rmdir` and interpret refusal to remove a nonempty one.
- Create an empty file with `touch`, change its timestamps without truncating it, and distinguish access, modification and status-change times.
- Use `mktemp` to create unique temporary files and directories, check creation success and retain the returned pathname.
- Explain the permission, ownership, pathname and filesystem prerequisites for these operations.
- Verify object types, contents, sizes, permission bits, exit statuses and intended state changes.
- Plan safe cleanup, recover from ordinary failures, and recognize when to stop rather than escalate privileges or delete broadly.

## 2. Prerequisites and learning method

| Prerequisite | Reuse in this lesson |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Authorized normal-user environment, workspace, recovery |
| [04 — Command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands, `--`, immediate status |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Installed utility documentation |
| [06 — Identity](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Effective user, groups and environment |
| [07 — Navigation](07-pwd-ls-cd-and-directory-navigation.md) | Physical working directory, hidden entries, metadata listing |
| [08 — Paths](08-absolute-relative-paths-dot-dot-and-home.md) | Absolute/relative paths, quoting, symlink traversal |

Reuse Stage 0 file, storage, filesystem and operating-system fundamentals and Stage 1 admission/safety requirements. If you cannot locate the authorized physical lab directory or explain a failed `cd`, remediate those skills first.

The progression is **concept → predict → inspect documentation → execute in a fresh fixture → capture status → inspect resulting state → explain → clean up → repeat independently**. Use simple quoting, `&&`, `||`, `if`, `test`, `$(...)`, `stat`, `cat` and `printf` as supervised recipes here. Their full treatment belongs to later lessons; you need not master general scripting yet.

## 3. Mental model: directory entries, objects and filesystem changes

A directory associates names with filesystem objects. A regular file stores data and has associated metadata. A pathname is the route used to find the object, not the object itself.

```text
Bash parses command and expands quoted operands/variables
                      |
                      v
       mkdir / rmdir / touch / mktemp (user-space utility)
                      |
                      v
       Linux kernel and filesystem implementation
         | resolve parents and check access
         | create/remove a directory entry or update metadata
         v
       Resulting filesystem state + utility exit status
```

The diagram is conceptual: implementation details and the exact system calls vary. Linux interfaces such as `mkdir`/`mkdirat`, `rmdir`/`unlinkat`, file-opening operations and `utimensat` support these changes. Do not infer a particular system-call trace just from the utility name.

| Operation | Main intended change | Does not establish |
|---|---|---|
| `mkdir` | New directory | Correct contents or ownership of an existing directory |
| `rmdir` | Removal of an empty directory name | Secure erasure or removal of a nonempty tree |
| `touch` | File creation when absent, or timestamp update | Emptying, copying, or validating existing data |
| `mktemp` | Creation of a new unique file or directory, with pathname returned | Automatic cleanup or a hostile-code security boundary |

A successful operation may still be inappropriate: a directory can be created in the wrong place or a timestamp can be changed on the wrong file. Always inspect both the status and the resulting object.

### 3.1 Permissions and environmental prerequisites

For ordinary directory creation/removal, the process needs search (execute) access through the path and appropriate write and search access to the containing directory. Read access lets you enumerate directory names; search access allows lookup of named entries. Removing an empty directory depends on the parent and applicable restrictions, not simply whether the target directory itself has a write bit.

For `touch`, creating a missing file requires suitable parent access. For an existing file, timestamp changes to current time and setting explicit times have different permission rules: ownership, write access and privileges can matter. Do not infer full permission rules from one successful operation. ACLs, sticky directories, read-only mounts, filesystem attributes, quotas, security policies and namespace boundaries can add restrictions. Detailed permissions and filesystem administration belong to Module 02.

A `Permission denied`, `Read-only file system`, `No space left on device` or quota-related diagnostic is a stop-and-diagnose condition. Do not use `sudo`, change permissions broadly, clear disk space or modify mounts for this lesson.

### 3.2 Creation mode and umask

The shell's creation mask (`umask`) influences modes of newly created objects. Permission digits are octal: read=4, write=2, search/execute=1. For example, `7` means all three, `6` means read/write, and `0` means none.

In the ordinary case without a default ACL, the initial permission bits are calculated as requested mode AND the bitwise complement of the mask, restricted to permission bits. For ordinary default directory and file creation:

| Requested mode | Mask | Expected mode | Interpretation |
|---|---|---|---|
| `0777` (directory) | `0022` | `0755` | Owner full access; group and others read/search |
| `0666` (file) | `0022` | `0644` | Owner read/write; others read |
| `0777` (directory) | `0077` | `0700` | Owner only |
| `0666` (file) | `0077` | `0600` | Owner read/write only |

The mask clears bits; it is not decimal subtraction. A process inherits its mask from its parent. Changing the mask in a dedicated shell affects subsequent creation, not existing objects. Explicit mode options, inherited default ACLs, set-group-ID directories, and non-native filesystem semantics may affect the result. Check actual metadata; do not assume permissions from a command alone. The lab uses a private parent and `umask 077`.

## 4. `mkdir` — create directories

**Purpose:** reserve a directory entry and establish a directory where other objects can later be placed. By default, a missing intermediate component is an error; `mkdir` does not create ordinary files.

Syntax on GNU/Linux: `mkdir [OPTION]... DIRECTORY...`

| Option | Behavior | Safety note |
|---|---|---|
| no option | Create the named directory | Existing name normally fails, including an existing directory |
| `-p`, `--parents` | Create missing parent directories; accept existing directories | Does not validate their contents, ownership or trust |
| `-m MODE`, `--mode=MODE` | Request a specific mode for newly created named directories | Does not set the modes of intermediate parents created by `-p` |
| `-v`, `--verbose` | Describe created directories | Output is not independent evidence of correct state |
| `--` | End GNU option parsing | Still verify path and authorization |

For GNU `mkdir -p`, intermediate directories are normally created using the mask with owner write/search allowed; this supports creation of deeper components. A file where a directory is needed causes failure. A symlink to a directory may be accepted or traversed; `-p` is not a symlink defense. A batch or nested operation may leave earlier successful creations behind if a later one fails. Inspect partial results; do not assume transactional rollback.

Consider a workspace design:

```text
output/
└── experiment/
    ├── artifacts/
    └── reports/
```

Creating the leaf without its missing parent fails. Creating the hierarchy with `-p` can succeed; repeating it can also succeed without changing an existing directory. This property is useful in automation, but repeatability of one command is not proof that an entire bootstrap procedure is idempotent or safe. An existing experiment could contain important artifacts. Project 01 uses a stricter refusal policy for an existing workspace root.

Choose plain `mkdir` when an existing name should be treated as a collision. Choose `mkdir -p` only for known, trusted parents where existing directories are allowed. Neither option is a general concurrency or security solution.

## 5. `rmdir` — remove empty directories

**Purpose:** remove a directory only if it is empty and the operation is permitted. Entries `.` and `..` do not prevent removal; any actual child entry, including a dot-prefixed file, does.

Syntax: `rmdir [OPTION]... DIRECTORY...`

| Option | Behavior | Lesson policy |
|---|---|---|
| no option | Remove each named empty directory | Use explicit verified paths only |
| `-v` | Describe processing | Optional diagnostic |
| `-p` | Attempt to remove the directory and its ancestors | Documentation only; could remove more than intended |
| `--ignore-fail-on-non-empty` | Suppress a nonempty-directory failure on GNU | Avoid: it can hide a cleanup failure |

There is no need to use recursive removal when `rmdir` refuses. Inspect the directory with `ls -la`, determine who owns the entries, and retain anything unexpected. Remove only your known synthetic files after verifying them, then retry the intended empty directory. Do not remove a mount, shared directory, symlink or any real data. A directory becoming empty does not grant authorization to remove it.

## 6. `touch` — file creation and timestamp changes

**Purpose:** create an empty file if the name is absent, or change timestamp metadata on an existing object. Unlike output redirection with `>`, ordinary `touch` does not truncate an existing regular file.

Syntax: `touch [OPTION]... FILE...`

| Option | Meaning |
|---|---|
| no option | Set access and modification times to current time; create empty file if absent |
| `-c`, `--no-create` | Do not create missing files; a missing name alone can be a successful no-op |
| `-a` | Select access time |
| `-m` | Select modification time |
| `-d STRING` | GNU date-string selection; use explicit UTC for reproducible tests |
| `-t STAMP` | Specify time in `[[CC]YY]MMDDhhmm[.ss]` form; local timezone unless configured |
| `-r FILE` | Use timestamps of a reference file |
| `-h` | Affect the symbolic link itself where supported rather than its target |

These timestamp options normally still permit creation unless `-c` or `-h` applies. GNU `touch` treats an operand consisting solely of `-` specially (standard-output-associated file), even after `--`; spell an actual file named `-` as `./-`. Avoid links in write experiments: ordinary `touch` follows links, potentially changing an unintended target. Link-specific behavior is documentation-only here; detailed link inspection is in lessons 10 and 12.

### 6.1 What timestamps represent

| Field | Meaning | Important qualification |
|---|---|---|
| atime | Last access time recorded by the filesystem | Reads do not necessarily update it, depending on mount policy |
| mtime | Last data-modification time recorded for the object | Can be deliberately set by `touch` without writing bytes |
| ctime | Last inode status change time | Not creation time; timestamp changes can update it |
| birth time | Creation time, if available | May be unavailable and is not what `touch` normally sets |

`touch` can change atime and mtime. It cannot directly assign arbitrary ctime or birth time through these options. Even a file with unchanged content can have a different mtime and ctime. Directory timestamps also change when entries are created/removed. Timestamp resolution, filesystem support, clock and timezone may affect observations.

Inspect metadata using GNU `stat -c '%s %X %Y' -- FILE`: size in bytes, atime and mtime as epoch seconds. This is a supervised preview of lesson 12. Observe atime before reading file contents, since a read can itself change it. Do not expect timestamp ordering to prove which process wrote the data.

### 6.2 A worked reasoning example

Suppose a synthetic file contains exactly `alpha` followed by a newline. It occupies six bytes in this ASCII example. Setting its modification time to a known UTC instant does not change the six bytes. If a build tool considers timestamps when deciding whether to rebuild, the decision may nevertheless change. A correct validation therefore checks content and metadata separately. Do not use timestamps alone as proof of integrity or provenance.

## 7. `mktemp` — safely allocate temporary resources

Temporary files are useful for intermediate results, temporary configuration or testing. A predictable name such as a fixed shared `/tmp/task.txt` can already exist or point to another object. Checking that a name is absent and opening it later creates a check/use gap in which another process could claim the name.

`mktemp` combines selection of a generated name with creation of the object. It reports the pathname of the created resource when successful. It retries suitable candidates where appropriate and can fail; uniqueness is a property of successful creation, not a promise of unlimited names or a universal isolation guarantee.

```text
Need scratch resource
      |
      v
Choose trusted private parent + template
      |
      v
mktemp selects a candidate and attempts creation
      | success                         | failure
      v                                 v
Retain actual returned path       Stop; no fallback to a guessed path
      |
Use only owned synthetic resource
      |
Verify result and remove exact resource when no longer needed
```

GNU syntax: `mktemp [OPTION]... [TEMPLATE]`.

| Pattern or option | Meaning |
|---|---|
| `output/scratch.XXXXXXXX` | Template with eight trailing placeholders inside the approved output directory |
| `-d` | Create a directory rather than an empty regular file |
| `-p DIR` / `--tmpdir=DIR` | Interpret a relative template within the chosen temporary parent (GNU behavior) |
| no template | GNU selects a default template and temporary parent, influenced by environment |
| `-u` / `--dry-run` | Print a candidate without creating it; unsafe as reservation; do not use |

GNU requires at least three consecutive `X` placeholders in the final component under its documented template rules. Use the eight trailing `X` convention in this lab. Temporary file permissions ordinarily start with owner read/write (`0600`), directory permissions with owner full access (`0700`), subject to restrictions. Never loosen permissions merely to make a test pass.

An explicit path under the approved lab avoids accidentally depending on an environment-selected temporary directory. Do not assume an environment variable is trustworthy. Do not substitute your own predictable names if the allocation fails.

`tmp=$(mktemp -- output/scratch.XXXXXXXX)` captures the returned name in a shell variable. The assignment's status reflects the substitution here. Check success immediately; quote the variable whenever using it. The variable does not own the resource and does not remove it when it goes out of scope. Cleanup must be deliberate. Automatic cleanup via traps belongs to lesson 39, and is not guaranteed after every interruption.

## 8. Laboratory admission and standard fixture

Use a fresh normal-user Bash session in your admitted local Linux home on native Linux, a VM, WSL 2 or an approved container. Never use host shares, `/mnt/c`, a production machine, a root account, shared writable directories, sensitive files or a privileged container. A private directory is a convention for trusted lab commands, not containment for untrusted code or a hostile same-user process.

Verify effective UID with `id -u` (must not be zero), the authorized physical home and a recovery plan. Confirm Bash and GNU implementations of `mkdir`, `rmdir`, `touch`, `mktemp`, `ls`, `stat`, `cat`, `rm` are available using `command -v`, local help and version output. Check available storage using your admitted environment's normal resource inventory; all exercises create only a handful of tiny files. Do not install tools solely to pass an exercise without authorization. If a utility or option is missing, use official implementation documentation and mark that live activity pending.

**Run the two setup blocks for each experiment separately in a fresh dedicated shell.** Check each status and stop at any unexpected failure. Verify the physical path shown is inside the authorized home, that the new root is privately owned and accessible, and that no other process modifies it.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after successful creation and navigation, initialize the standard synthetic inputs. The following `&&` chain prevents proceeding after a failed command. All names must be absent before execution.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
ls -la -- input
```

Every experiment uses this initial tree:

```text
LAB/                 actual generated directory, not literal name
├── input/
│   ├── sample.txt    alpha, beta, gamma (three lines)
│   ├── with space.txt
│   ├── .hidden
│   └── -note.txt
├── output/           initially empty
└── logs/             initially empty
```

Before each operation, confirm `pwd -P` matches the recorded `lab`, inspect the exact parent and existing entries using `ls -la` (and `ls -ld` for the parent), and stop if a path is unexpected or contains a symlink component. Keep a manifest of only resources created by this exercise. Test predicates such as `[ -d PATH ]` or `[ -f PATH ]` can follow symbolic links; they are not standalone authorization checks.

All outputs described below are **documented expected results**, not observations from your machine. Record actual results separately. Diagnostics, generated names, ownership details and timestamp formatting vary by environment. For each block, inspect each line's result before continuing to the next; where an intentional failure is specified, capture and explain it rather than stopping before the status is recorded. Do not execute independent tasks as a batch or in an old fixture.

## 9. Guided experiments

### Experiment 1 — Create one directory and handle a collision

Predict what will happen on the first and second creation of the same directory. The second call intentionally fails; no overwrite is attempted.

```bash
mkdir -- output/run
printf 'first=%s\n' "$?"
ls -ld -- output/run
mkdir -- output/run
printf 'repeat=%s\n' "$?"
```

Expected: first status 0 and an empty directory; repeated plain `mkdir` nonzero with a diagnostic. Under the lab mask, mode ordinarily `0700`. The second command does not recreate the directory. Compare the existing object's type and permissions to your prediction.

### Experiment 2 — Create missing parents and repeat safely

The first call intentionally fails because its parent does not exist. The following calls use the trusted `output` parent.

```bash
mkdir -- output/nested/empty
printf 'without-parent=%s\n' "$?"
mkdir -p -- output/nested/empty
printf 'with-parents=%s\n' "$?"
mkdir -p -- output/nested/empty
printf 'repeat-parents=%s\n' "$?"
ls -ld -- output/nested output/nested/empty
```

Expected: nonzero, 0, 0; both directories exist. The second `-p` call is allowed because the existing hierarchy is intended. It does not guarantee that an existing directory is empty or that its permissions match your requirements.

### Experiment 3 — A file cannot be a parent directory

Use only the existing synthetic input as a negative test. Do not change it to a directory.

```bash
mkdir -p -- input/sample.txt/child
printf 'file-as-parent=%s\n' "$?"
cat -- input/sample.txt
```

Expected: nonzero; the sample still contains alpha, beta, gamma on separate lines. The failure is at pathname traversal, not a reason to change permissions. No child can exist through that regular-file component.

### Experiment 4 — Check modes rather than assuming them

Use a fresh fixture with the default lab mask. Both directories are new; the explicit mode is restrictive.

```bash
mkdir -- output/default-dir &&
mkdir -m 700 -- output/explicit-dir &&
touch -- output/marker &&
stat -c '%a %n' -- output/default-dir output/explicit-dir output/marker
```

Expected on the ordinary GNU/Linux fixture: `700` for each directory and `600` for marker. If unexpected, inspect the parent, filesystem and relevant ACLs through the approved lab policy; do not proceed with writes until privacy is established. Do not change system permissions. `stat -c` is GNU syntax.

### Experiment 5 — Remove empty but not nonempty directories

After preflight, create an empty directory and a separate directory containing one hidden marker. Inspect the hidden entry before attempting its parent removal.

```bash
mkdir -- output/empty output/occupied &&
touch -- output/occupied/.marker &&
ls -la -- output/occupied &&
rmdir -- output/empty
printf 'empty=%s\n' "$?"
rmdir -- output/occupied
printf 'occupied=%s\n' "$?"
ls -la -- output/occupied
```

Expected: empty status 0, occupied nonzero. `output/empty` no longer exists, but `.marker` and its parent still exist. Hidden names count as actual entries. Do not use recursive deletion to overcome the refusal. Cleanup is addressed in section 12.

### Experiment 6 — Create an empty file without overwriting contents

`output/marker` and `output/absent` must be initially missing; `input/sample.txt` is synthetic and owned by you. Record sample contents and size before and after.

```bash
stat -c 'before-size=%s' -- input/sample.txt
cat -- input/sample.txt
touch -- output/marker input/sample.txt
printf 'touch=%s\n' "$?"
stat -c '%s %n' -- output/marker input/sample.txt
cat -- input/sample.txt
touch -c -- output/absent
printf 'no-create=%s\n' "$?"
test ! -e output/absent; printf 'absent=%s\n' "$?"
```

Expected: sample size 17 bytes (6 + 5 + 6), marker size 0, sample bytes unchanged, and status 0 for `touch -c` even though `output/absent` is not created. The `test` reports 0 when its stated condition is true. Missing-name success is why you must verify the object, not just the command status. `touch` updates timestamps on the sample; do not use it on personal or source-of-truth datasets.

### Experiment 7 — Isolate timestamp changes

Create a new marker, set both times to the Unix epoch plus 100 seconds (UTC), then change only mtime to 200 and only atime to 300. These are fixed synthetic times, not the actual system clock. `-d '@NUMBER'` is GNU syntax; it does not set the host clock.

```bash
touch -d '@100' -- output/timed &&
stat -c '%X %Y %s' -- output/timed &&
touch -m -d '@200' -- output/timed &&
stat -c '%X %Y %s' -- output/timed &&
touch -a -d '@300' -- output/timed &&
stat -c '%X %Y %s' -- output/timed
```

Expected on a filesystem supporting these timestamps: `100 100 0`, then `100 200 0`, then `300 200 0`. The metadata changes while size remains zero. Do not read the file between atime observations. Filesystem timestamp support can differ; a failure or rounding is evidence to investigate, not a result to conceal.

### Experiment 8 — Reserve a temporary file and directory

Use an explicit parent within the private lab. Inspect actual names, not invented suffixes. The `if` blocks are supervised status-checking recipes. Run the second block of logic only if the first allocation and its checks succeed.

```bash
if tmp=$(mktemp -- output/scratch.XXXXXXXX); then
    printf 'file=%s\n' "$tmp"
    stat -c '%a %s %F' -- "$tmp"
else
    printf 'Temporary file creation failed; stop.\n' >&2
fi
```

Expected: a generated name under `output/`, mode ordinarily `600`, size 0, and a regular file. Record the actual name in your private cleanup manifest. If allocation or inspection fails, stop.

```bash
if work=$(mktemp -d -- output/work.XXXXXXXX); then
    printf 'directory=%s\n' "$work"
    stat -c '%a %F' -- "$work"
    ls -la -- "$work"
else
    printf 'Temporary directory creation failed; stop.\n' >&2
fi
```

Expected: a different generated resource of directory type, ordinary mode `700`, and no child entries. Treat the two blocks of Experiment 8 as one session. The `else` message is diagnostic, not a reliable enclosing script failure status; manual stop is required here. Explicit status propagation is taught in SC04 and SC08.

### Experiment 9 — Collision avoidance and allocation failure

In a fresh lab, reserve two files using the same template and inspect both. Use a template under a deliberately nonexistent parent as a controlled failure; do not create that parent to bypass it.

```bash
if first=$(mktemp -- output/task.XXXXXXXX) && second=$(mktemp -- output/task.XXXXXXXX); then
    printf 'first=%s\nsecond=%s\n' "$first" "$second"
    test "$first" != "$second"; printf 'distinct=%s\n' "$?"
    stat -c '%s %n' -- "$first" "$second"
else
    printf 'Allocation failed; stop and retain any created path.\n' >&2
fi
```

Expected: two distinct names, each size zero and both existing simultaneously. If the first allocation succeeds but the second fails, the first file remains yours to account for. Inspect before continuing. Record both names.

```bash
if missing=$(mktemp -- output/nonexistent/task.XXXXXXXX); then
    printf 'Unexpected success; stop and inspect.\n' >&2
else
    printf 'allocation-failure=%s\n' "$?"
fi
test ! -e output/nonexistent; printf 'parent-absent=%s\n' "$?"
```

Expected: nonzero allocation status with a diagnostic and status 0 for the absence check. The failed `mktemp` does not create parent directories. Do not use the failure variable as a pathname and do not attempt a guessed fallback. In a production script, unexpected success or intended failure must be propagated according to the CLI contract; here manually inspect outcomes.

### Experiment 10 — Integrate the roadmap workflow

Use a fresh fixture. Predict the exact intended tree after the successful operations and the subsequent refusal. Check the first chain succeeds before trying the final failure.

```bash
mkdir -p -- output/nested/empty &&
touch -- output/nested/marker &&
rmdir -- output/nested/empty &&
tmp=$(mktemp -- output/scratch.XXXXXXXX) &&
printf 'scratch=%s\n' "$tmp" &&
test -f "$tmp"
printf 'workflow=%s\n' "$?"
ls -la -- output output/nested
rmdir -- output/nested
printf 'nonempty=%s\n' "$?"
```

Expected: workflow status 0, a temporary regular file of size zero, `nested/marker` still present, `nested/empty` absent, and final nonzero status. Verify the expected shape, size and content separately; the initial fixture must remain intact.

```text
output/
├── nested/
│   └── marker           empty regular file
└── scratch.<generated>  empty regular file
```

Explain why `rmdir output/nested` fails. Do not broaden the target. Record the temporary name before closing the shell.

## 10. Troubleshooting, compatibility and trade-offs

| Symptom | Likely question | Safe response |
|---|---|---|
| `File exists` | Is this name a file, directory or link? | Inspect exact path. Decide whether existing directory is intentionally accepted; never overwrite blindly. |
| `No such file or directory` | Missing parent or wrong CWD? | Check `pwd -P` and path components. Use `-p` only for known allowed parents. |
| `Not a directory` | Is an intermediate object a file? | Inspect type and correct the intended path. |
| `Directory not empty` | Is there a hidden or unknown entry? | Inspect `ls -la`; leave unknown data untouched. |
| `Permission denied` | Correct identity, parent access, approved scope? | Stop and consult lab owner/policy. No privilege escalation. |
| Missing marker after successful `touch -c` | Was creation disabled? | Verify actual existence; use plain `touch` only for authorized absent names. |
| Changed time but same size | Did you confuse metadata with data? | Compare contents, size and relevant times. |
| `mktemp` fails | Is parent present, writable, trusted and template valid? | Inspect and retry only with a verified template/parent; never use predictable fallback. |
| Unexpected mode | Mask, default ACL, filesystem or explicit mode? | Inspect metadata; stop if privacy requirements are not met. |

GNU tools on Ubuntu/Debian generally support the example syntax. BusyBox and BSD implementations may differ in long options, template rules and `stat` formatting. Use `man mkdir`, `man rmdir`, `man touch`, `man mktemp`, and the installed GNU `--help` options; if Info documentation is installed use `info coreutils` and navigate to the corresponding utility. Use lesson 05 to resolve missing local manuals. Do not assume `mktemp` or GNU date syntax is a universally available POSIX shell feature.

Native Linux filesystems, WSL Linux home and VM guest storage are preferable for the exercises. Host-mounted WSL/VM shares, network filesystems and container volumes can behave differently for permission bits and timestamps and may expose host data. Do not test there merely to demonstrate differences.

Trade-offs: deterministic names are convenient for known, private outputs with an explicit collision policy; generated names are better for per-run scratch resources. Reusing existing directories saves setup time but introduces state and trust questions. Temporary resources consume disk space until removed. Restrictive permissions reduce unintended exposure, but they do not replace isolation, authorization or application-level security.

## 11. Real-world engineering applications

| Domain | Example and engineering judgment |
|---|---|
| Software engineering | Prepare build directories; explicitly decide whether existing state should be reused or refused. |
| Data engineering | Stage synthetic intermediate output in a unique per-run location; distinguish an empty marker from a validated dataset. |
| DevOps / SRE | Prepare log destinations and bounded diagnostic workspaces; verify permissions and avoid deleting unexpected entries. |
| ML / MLOps | Keep experiment artifacts and scratch files separate; avoid touching source dataset timestamps when they affect reproducibility or cache decisions. |
| Backend / GenAI engineering | Allocate a short-lived private working area for a test job; do not store credentials in temporary filenames or assume a temporary path is secure by itself. |
| AI infrastructure | Reduce collisions between local jobs and prevent stale scratch growth; defer distributed coordination, shared-storage policy and automated lifecycle management. |

Example design decision: a bootstrap script should create a new workspace root with plain `mkdir` and refuse a collision, then create known children. An independent job inside the workspace can allocate an unpredictable temporary directory. Verify outputs and maintain a cleanup manifest. This is a local single-user design, not a distributed locking or durable orchestration solution.

## 12. Independent practice and safe cleanup

### 12.1 Independent exercises

Attempt these in fresh admitted fixtures without copying guided commands as a complete solution. Use local documentation when needed. Record prediction, commands, immediate statuses, actual state and explanation. Complete solutions are intentionally not supplied.

| Task | Acceptance evidence |
|---|---|
| A. Create a named experiment hierarchy with two sibling children | Correct structure; first and repeated behavior explained; no unrelated changes |
| B. Diagnose missing parent and file-as-parent errors | Two expected nonzero statuses, unchanged input bytes |
| C. Remove one empty directory but preserve a directory containing a hidden file | Before/after listing, expected refusal, preserved hidden entry |
| D. Create a marker containing no bytes and update a nonempty synthetic file | Byte-size and content comparison; timestamps discussed |
| E. Set selected times independently using different fixed timestamps | Atime/mtime evidence before any content read; unchanged size |
| F. Demonstrate no-create behavior on a missing pathname | Status and verified absence; explain why both are required |
| G. Reserve two scratch files and one directory | Distinct actual names, types, privacy and manifest; no guessed fallback |
| H. Diagnose temporary creation under an absent parent | Nonzero status and no created parent; safe remediation plan |
| I. Plan a workspace bootstrap collision policy and cleanup | Diagram, intended behavior on second run, exact owned-resource list and explanation of limits |

For an additional paper exercise, calculate creation modes for `umask 027` and ordinary requested modes `0777`/`0666`. Explain why a default ACL may invalidate the simple calculation. Check your reasoning with a mentor or the documentation after attempting it; do not modify the real environment's mask.

### 12.2 Cleanup procedure

This is a manual, scoped procedure, not a reusable cleanup script. Keep each experiment's actual paths in a local manifest. Before cleanup, verify physical CWD, ownership, parent trust, object types, and that every entry was created by your experiment. Stop if any unknown object, symlink, mount, unexpected data or concurrent modification appears.

1. Retain sanitized evidence outside the temporary fixture only through the approved evidence location.
2. Inspect every directory you intend to remove using `ls -la`. Confirm all temporary jobs have stopped.
3. For each verified temporary regular file, use the explicit actual path, quoted. For example, for the successful Experiment 8 allocation only, `rm -- "$tmp"` removes that known file after verifying that `tmp` is set, nonempty, points to the exact generated regular file under the current lab and is not a symlink. Never run the example with a missing, stale or unverified variable. This limited `rm` operation is a supervised recipe; lesson 10 teaches file removal. No recursive, force or wildcard removal.
4. For each verified empty temporary directory, use `rmdir -- "$work"` under the same ownership and path checks. If it refuses, investigate; do not escalate.
5. For fixed markers, remove only explicitly known names, such as `output/occupied/.marker` from Experiment 5, after inspection. Then remove empty child directories before their parents, one explicit path at a time. For Experiment 9, use only the recorded actual `first` and `second` paths after checking both; a failed allocation may have created only one.
6. After all experiment-specific objects are accounted for, inspect `input`, `output`, `logs` and the root. The following exact cleanup recipe applies **only** to the original four known input files and the three now-empty standard directories; execute individual commands and stop on failure. Do not use it on any other directory.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME"
```

Before the final `rmdir -- "$lab"`, manually verify you have left the lab, the variable is the original generated physical path, it is inside the authorized home and the directory is empty, owned, not a symlink or mount. Run that exact command only if all checks pass. Verify that the directory is absent afterward. If any uncertainty remains, retain the private fixture and request assistance, or revert a pre-approved disposable VM snapshot; never attempt arbitrary deletion. The snapshot may discard other changes since it was taken, so confirm the scope first.

## 13. Evidence and mastery gate

Use this template for each guided and independent activity:

| Field | Record |
|---|---|
| Activity / fixture ID | Synthetic ID; redact actual home and host |
| Environment and utility versions | Bash and relevant Coreutils versions |
| Authorization and preflight | Normal user, private trusted parent, verified physical directory |
| Prediction | Intended names, types, timestamps, modes and statuses |
| Command and immediate status | Capture before another command overwrites `$?` |
| Actual state | Sanitized listing, metadata, content comparison |
| Failure and interpretation | Explain what failed and why, including partial changes |
| Cleanup or recovery | Exact owned objects accounted for; unknown objects preserved |
| Evidence label | Documented expected, illustrative, observed in learner lab, or pending |

Do not publish personal filenames, usernames, hostnames, real environment paths, credentials or sensitive logs. Keep actual generated paths privately while cleanup is pending. A successful command does not establish learner mastery or correct business outcomes.

You are ready for lesson 10 only when you can independently:

- Explain directory creation, nonempty-directory refusal, metadata updates and unique temporary allocation.
- Select plain `mkdir` versus `mkdir -p` and justify the choice.
- Demonstrate safe creation and cleanup with a fresh normal-user fixture.
- Correctly predict and explain the failure cases for a missing parent, regular-file component and nonempty directory.
- Prove `touch` did not truncate the sample; show separate atime/mtime changes and explain ctime.
- Prove a no-create operation can succeed without a file, and demonstrate two actual distinct temporary paths.
- Account for every created object and verify that no unexpected file was changed or removed.
- Explain why a private directory, quoting and a successful `mktemp` do not guarantee complete security.

All required safety and practical checks must be demonstrated. If a tool/environment is unavailable, mark the corresponding live check pending and revisit it in an approved environment. These lesson-level checkpoints are formative; the module mastery assessment remains the formal integration gate. Never mark a competency passed on the basis of reading alone.

## 14. Key takeaways and next lesson

`mkdir` creates directories, `rmdir` removes only empty directories, `touch` creates absent files or changes time metadata, and `mktemp` reserves a unique temporary object. Use verified, quoted paths and explicit collision policies; always inspect the resulting filesystem state and clean up only known owned artifacts.

Continue to [10 — cp, mv, ln, and safe rm](10-cp-mv-ln-and-safe-rm.md) after satisfying the relevant mastery checks. Later, [12 — file, stat, readlink, realpath](12-file-stat-readlink-and-realpath.md) deepens metadata and path verification; [Lab 02](../Labs/02-safe-file-operations-in-a-sandbox.md) integrates safe file operations; [Project 01](../Projects/01-reproducible-engineering-workspace-bootstrap.md) integrates a reproducible workspace; and [39 — traps and cleanup](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) develops automated temporary-resource lifecycle handling. Do not attempt these later lessons before their prerequisites are satisfied.
