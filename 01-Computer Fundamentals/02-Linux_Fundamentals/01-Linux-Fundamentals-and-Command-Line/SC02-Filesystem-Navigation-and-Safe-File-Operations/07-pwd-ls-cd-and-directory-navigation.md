# 07 — pwd, ls, cd, and Directory Navigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

An engineering command may work in one terminal and fail in another even when the user, operating system and program are identical. A common cause is that the two shells are working in different directories. Before inspecting a dataset, running a training script, or creating an artifact, establish the execution location and verify that it is the intended one.

This lesson begins SC02. You will learn to navigate the visible Linux filesystem safely, inspect directory entries and metadata, and reason about the current working directory (CWD). The purpose is navigation and read-only inspection, not filesystem administration or bulk file manipulation.

After completing the lesson, you should be able to:

- Explain the root, home, parent, current and child directories.
- Recognize the purpose of common Linux system directories without modifying them.
- Explain the CWD as process state, including inheritance and the effect of a shell builtin.
- Use `pwd`, `ls` and `cd` with suitable options and operands.
- Distinguish a logical pathname from a physical pathname at an introductory level.
- Interpret default, hidden, long and directory-only listings.
- Navigate between sibling directories, return to an approved home and revisit a previous directory.
- Diagnose nonexistent targets, nondirectory targets and access failures.
- Verify your actual physical working directory after navigation, before any later write.
- Produce reproducible, sanitized navigation evidence and demonstrate independent mastery.

## 2. Prerequisites and study method

| Prior knowledge or file | Reuse in this lesson |
|---|---|
| Stage 0 filesystems, paths, processes and security | Directory hierarchy, process state, authorization |
| [02 — Linux lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admitted normal-user laboratory, fresh fixture, backup and cleanup |
| [03 — Terminal, shell, console and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | A terminal is not the shell process |
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands, quoting and immediate status |
| [05 — Help and documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Builtin help and implementation-specific manuals |
| [06 — Environment inventory](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Account identity, distribution, host/guest boundaries and redaction |

If you cannot explain why a shell and a process are different concepts, or cannot identify the authorized lab environment, revise the relevant prerequisite first. Detailed path resolution, symlink behavior, metadata and permissions will be developed in later lessons. Do not administer system directories in this lesson.

For every experiment follow this cycle:

```text
Predict location and result
          |
          v
Inspect command documentation --> Execute one bounded step
                                             |
                                             v
                                   Check status and physical CWD
                                             |
                                             v
                                   Compare with your prediction
                                             |
                                             v
                                   Explain and record evidence
```

## 3. The Linux filesystem hierarchy

A filesystem organizes named objects such as directories and regular files. A directory associates names with filesystem objects. A pathname identifies a route through the hierarchy. The visible Linux filesystem forms a tree with `/` as its root, even when separate filesystems are mounted within that tree. It is not organized into drive letters in the same way as a typical Windows installation.

The process sees its own root and mount context. In a VM, WSL environment or container, `/` does not necessarily represent the physical host's root. A directory can also be a mount point or a symbolic link. Consequently, the appearance of a tree does not prove its physical storage arrangement or your authorization to use it.

The following is a **conceptual example**, not an inventory of your machine:

```text
/
├── etc/                 system configuration
├── home/
│   └── learner/         illustrative normal-user home
│       └── linux-cli.EXAMPLE/
│           ├── input/
│           │   ├── sample.txt
│           │   ├── with space.txt
│           │   ├── -note.txt
│           │   └── .hidden
│           ├── output/
│           └── logs/
├── usr/                 programs, libraries, documentation
├── var/                 changing application and system data
└── tmp/                 temporary resources
```

### 3.1 Common directory roles

| Path | Typical purpose | Boundary for this lesson |
|---|---|---|
| `/` | Root of the visible hierarchy | Understand conceptually; do not work here |
| `/home` | Conventional location of regular users' homes; not universal | Use only your authorized home |
| `/root` | Conventional home of the root account | Do not enter or inspect |
| `/etc` | System-specific configuration | No edits; no broad inspection |
| `/usr`, `/usr/bin` | Installed programs, libraries and shared resources | No changes |
| `/bin`, `/sbin`, `/lib` | Traditional executable and library locations; often linked into `/usr` | No changes; layout varies |
| `/var` | Logs, caches and changing state | No reading unrelated logs or changing state |
| `/tmp`, `/var/tmp` | Temporary data, with different retention policies | Do not assume private access or permanence |
| `/dev` | Device interfaces | No device reads or writes |
| `/proc`, `/sys` | Kernel-provided process and system interfaces | Deferred to system administration |
| `/run` | Runtime state | No changes |
| `/boot` | Boot-related resources | No changes |
| `/mnt`, `/media` | Conventional mount locations | Avoid host mounts and external storage |
| `/opt`, `/srv` | Optional software and service data | No changes |

These are conventions rather than an assertion that every directory exists on every system. A minimal container can omit directories or tools. The exact hierarchy will be revisited in `02-Linux-Filesystem-and-System-Administration/`.

### 3.2 Root, home and working directory are different

- Root `/` is the starting point of an absolute pathname in the process's visible hierarchy.
- Home is an account's designated working area; Bash normally uses the `HOME` variable for home navigation. It is not a security boundary or proof of authorization.
- Current working directory is the process's present directory, used to interpret ordinary relative pathnames.
- `.` denotes the current directory and `..` the parent. At root, the parent resolves to root itself. The next lesson explains resolution and symlink-related differences in depth.

An absolute path starts at `/`. A relative path such as `input/sample.txt` starts from the CWD for ordinary filesystem operations. The same relative string may identify different objects after navigation. The examples in this lesson use the known private lab tree and its absolute lab root, not arbitrary paths.

## 4. What happens internally when you navigate?

The current directory is maintained by the operating system as part of the process's filesystem context. It is not a change to the entire machine. A child created in the usual way inherits the parent's current directory. Running another program normally preserves this starting location.

```text
Terminal emulator
       |
       v
Bash process A, CWD = LAB
       |
       +-- builtin cd input --> OS directory-change operation
       |                        A now has CWD = LAB/input
       |
       +-- start external ls --> child starts with CWD = LAB/input
       |                         lists entries; A stays in LAB/input
       |
       +-- start child Bash --> child starts with CWD = LAB/input
                                 child may navigate independently
                                 A retains its own directory
```

Here `LAB` is a notation for your actual fixture path, not a command argument to type. In an ordinary parent/child shell relationship, a child's `cd` does not change the parent's CWD. Linux also supports specialized shared filesystem contexts; they are outside this lesson.

The kernel's `chdir` operation changes the calling process's CWD to a resolved directory if traversal succeeds. Search permission on relevant directory components is required. Ordinary `cd` is a shell builtin so that the interactive shell itself can change its directory. `pwd` obtains or reports the current directory pathname; `ls` enumerates specified entries and optionally requests metadata. Listing a directory does not enter it.

A prompt showing `~`, a project name or a shortened path is only a presentation. Do not infer the actual location from the prompt, a stale note, or `$PWD` alone.

## 5. Practical admission and standard fixture

### 5.1 Before executing commands

Use an admitted, trusted, dedicated normal-user Bash session, as established in lesson 02 and the Stage 1 overview. Confirm `id -u` succeeds and is not `0`. The approved Linux home must be an actual authorized private Linux directory, not a shared host drive, unknown mount or symlinked location. Do not browse unrelated users' homes, customer datasets, production systems or Windows files exposed through WSL.

Verify command availability and resolution privately using the lesson 05 documentation approach. Required: Bash builtins `pwd`, `cd`, `printf`, `help`, and GNU `ls`; reuse lesson 02 fixture setup and cleanup tools. Do not install missing utilities just for this lesson without separate authorization. `help pwd`, `help cd` and `ls --help` should refer to the expected implementations. If an alias or function changes command behavior, use a trusted clean Bash session before proceeding. In that dedicated shell, clear any `CDPATH` setting with `unset CDPATH` after checking authorization. This prevents bare directory names from searching other locations; do not alter real startup files.

Each separately numbered guided experiment in sections 6–9 starts in a **fresh** fixture using lesson 02. Commands within one numbered experiment form a single sequential, interactive exercise. Do not paste whole sections into a terminal. Inspect and verify each step before moving on. For the negative tests, a nonzero status is expected; use a normal Bash session without automatic exit-on-error behavior, as established in the lab. If the lab is not admitted, use paper traces only and mark live gates pending.

### 5.2 Fixture contract

Use the exact standard fixture from lesson 02, after completing its admission checks. The following is a recap of its supervised creation recipe, not a replacement for the checks:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only if the previous line succeeds and the physical path is confirmed as your newly created authorized directory, run the following individually. Stop on any failure. All targets must be new; never repeat these writes in an existing fixture.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Confirm the physical path matches `$lab` and the owner, directory and file modes match lesson 02. Use the standard fixture inventory and content checks before experimenting. The names and sizes in this table are expected for the supplied ASCII bytes, not measurements of your environment:

| Entry | Type | Expected size (regular files only) |
|---|---|---:|
| `input/` | Directory | Not specified |
| `output/` | Empty directory | Not specified |
| `logs/` | Empty directory | Not specified |
| `input/sample.txt` | Regular file | 17 bytes |
| `input/with space.txt` | Regular file | 4 bytes |
| `input/.hidden` | Regular file | 7 bytes |
| `input/-note.txt` | Regular file | 5 bytes |

Creation changes only the synthetic workspace and requires normal-user ownership and write/search permission in the approved parent. `umask` affects future creation in that dedicated shell. The redirections create or truncate targets, which is why they are restricted to a verified new empty directory. If creation fails, stop; inspect the exact owned artifacts and follow lesson 02 recovery, not a recursive deletion command. The lesson's navigation experiments make no intentional changes to the fixture's contents. Reading metadata or directory entries may still affect access timestamps depending on the filesystem.

## 6. `pwd` — establish your current location

`pwd` stands for print working directory. In Bash it is commonly a builtin, but GNU Coreutils also provides an external utility. Their defaults are not necessarily the same.

| Form | Meaning in the intended Bash environment |
|---|---|
| `pwd` | Print the current directory; ordinarily logical in Bash unless physical mode is enabled |
| `pwd -L` | Prefer the logical current path; can retain symlink components |
| `pwd -P` | Report the physical path, without symbolic-link components |
| `help pwd` | Read Bash builtin syntax |

GNU external `pwd` ordinarily defaults to physical mode; environment and standards modes may affect this. Use explicit `-P` in safety checks rather than assuming defaults. Bash's builtin does not necessarily support the GNU external program's long options.

### 6.1 Guided experiment 1 — three views of location

At the root of a fresh, verified fixture:

```bash
pwd
pwd -L
pwd -P
printf 'shell-recorded path=%s\n' "$PWD"
```

Expected: all paths identify the same fixture; in the normal, nonsymlink setup the strings should agree. Exact generated suffixes vary. `$PWD` is a shell variable, not independent proof of physical location. `pwd -P` may fail if the directory has become unreachable or cannot be resolved. Stop if it fails, or if the reported physical location differs from your admitted target.

Illustrative display (not a command):

```text
/home/learner/linux-cli.AbCd1234
```

If a symlink named `shortcut` points to a directory named `real`, Bash logical navigation might display a path ending in `shortcut`, while physical navigation reports the path ending in `real`. These spellings can refer to the same directory object. Do not create or traverse links for this lesson; lesson 08 covers path resolution, lesson 10 creates links and lesson 12 inspects them. `pwd -P` does not establish the physical disk, eliminate mount aliases, guarantee a race-free operation, or prove authorization.

## 7. `ls` — inspect directory entries and metadata

`ls` is commonly an external GNU Coreutils utility. A directory operand ordinarily means list its contents (nonrecursive by default). A regular-file operand means list information about that file. With no operand it lists the CWD. The command does not change your CWD or create files.

Common forms, verified against the intended GNU implementation:

| Syntax | Purpose |
|---|---|
| `ls` | Display ordinary entries in the CWD |
| `ls -- input` | List contents of the named directory |
| `ls -a -- input` | Include names beginning with `.`, including `.` and `..` |
| `ls -A -- input` | Include dot names except implied `.` and `..` |
| `ls -l -- input` | Long metadata listing of ordinary entries |
| `ls -la -- input` | Long listing including dot entries |
| `ls -lh -- input` | Long listing with human-readable sizes |
| `ls -ld -- input` | Describe the directory itself, not its contents |
| `ls -1 -- input` | Display one entry per output line (digit one) |
| `ls -n -- input` | Long listing with numeric owner and group IDs |
| `ls -lt -- input` | Long listing sorted by modification time, newest first |
| `ls -lS -- input` | Long listing sorted by size, largest first |
| `ls -lr -- input` | Long listing, reverse the chosen sort order |

These are presentation and selection options. Do not assume all platforms accept GNU-specific options. `-R` recursively traverses directories; do not use it in this lesson, especially not on `/`, mounts or unknown trees. Even a read operation can expose sensitive filenames or consume excessive resources. Use only the small fixture.

### 7.1 Guided experiment 2 — directory versus directory contents

At a fresh fixture root, predict which names are listed and whether location changes:

```bash
ls
ls -- input
ls -ld -- input
pwd -P
```

Expected: the first listing contains `input`, `logs`, `output`; the second shows three ordinary file names inside `input`; the third shows a long metadata row for `input` itself. The last command reports the same fixture root. Listing order, whitespace, quoting, color and metadata are environment-dependent.

### 7.2 Guided experiment 3 — hidden files

A leading dot is a naming convention that suppresses ordinary directory listing; it is not an access-control mechanism. A dot inside a name (for example `sample.txt`) does not make the file hidden.

```bash
ls -1 -- input
ls -a1 -- input
ls -A1 -- input
ls -la -- input
```

Expected entry sets (ignoring order and presentation quotes):

| Command | Entries |
|---|---|
| `ls -1 -- input` | `-note.txt`, `sample.txt`, `with space.txt` |
| `ls -a1 -- input` | Ordinary three, `.hidden`, `.`, `..` |
| `ls -A1 -- input` | Ordinary three, `.hidden` |
| `ls -la -- input` | Same entry set as `-a1`, plus metadata and typically a total line |

Here `.` and `..` describe existing directory relationships, not two newly created files. Listing a hidden file explicitly by name also works even without `-a`, provided access is allowed. Do not inspect real hidden files in a home: names such as `.ssh` or configuration directories can be sensitive.

### 7.3 Guided experiment 4 — interpret a long listing

```bash
ls -l -- input/sample.txt
ls -lh -- input
ls -n -- input/sample.txt
ls -ld -- input
```

An **illustrative** long row for the synthetic regular file is:

```text
-rw------- 1 learner learners 17 Dec  4 09:00 input/sample.txt
```

| Field | Interpretation |
|---|---|
| First character `-` | Regular file (`d` directory, `l` symbolic link in usual long format) |
| Next nine characters `rw-------` | Owner read/write; no ordinary group or other bits in this example |
| `1` | Hard-link count; not a count of copies or a size |
| `learner` | Owner name (may be displayed numerically) |
| `learners` | Group name (may be displayed numerically) |
| `17` | Apparent file size in bytes with normal GNU long format and unmodified size settings |
| `Dec 4 09:00` | Default modification-time display, not necessarily creation time |
| `input/sample.txt` | Name or path as rendered by the utility |

The example's 17 bytes follow from ASCII `alpha` (5), `beta` (4), `gamma` (5) and three newline bytes: 5 + 4 + 5 + 3 = 17. `-h` scales sizes for readability, generally using powers of 1024 for GNU `ls`; do not treat rounded values as exact measurements. A directory's reported size is not the sum of all files beneath it. The `total` line reflects allocated blocks for listed entries, with implementation/environment-dependent units; it is not a file count or total apparent size. Permissions, extended ACLs, ownership, link counts and timestamp interpretation are treated in subsequent lessons. Do not change modes or ownership here.

### 7.4 Guided experiment 5 — select the intended operands

```bash
ls -l -- 'input/with space.txt'
ls -l -- input/-note.txt
ls -lS -- input
ls -lr -- input
```

Expected: the first two commands list one intended file each, and the size sort shows ordinary files in descending size (17, 5, 4 bytes). Reverse-name sorting depends on locale. Quotes preserve a path containing spaces as one argument. `--` tells GNU `ls` that subsequent arguments are operands; a leading dash in a bare filename could otherwise be interpreted as an option. For example, once safely inside `input`, `ls -- -note.txt` addresses the filename. A path such as `./-note.txt` also avoids a leading option-like operand.

### 7.5 Human inspection is not programmatic parsing

Output layout can change with a terminal versus redirected stdout, locale, aliases, terminal width, quoting style and tool version. A filename may contain spaces, tabs or newlines. Even `ls -1` does not make arbitrary filenames safe to split into lines. Do not use `for f in $(ls)` or build a program by parsing ordinary `ls -l` columns. Safe argument handling and structured enumeration are covered later. Use `ls` here for human inspection of a small known fixture; verify actual state independently.

## 8. `cd` — change the shell's working directory

`cd` is the Bash builtin for changing its working directory. It requires a directory target and search permission along the path. It does not list contents or create a missing directory. A successful ordinary `cd` is usually silent. It updates Bash's `PWD` and `OLDPWD` state; `cd -` typically prints the new path when successful.

| Form | Intended behavior |
|---|---|
| `cd -- input` | Enter the relative directory named `input` from the fixture root |
| `cd ..` | Move to the parent under the usual logical path rules |
| `cd .` | Stay at the current directory (subject to ordinary resolution checks) |
| `cd -` | Change to the previous working directory recorded by Bash |
| `cd` | Change to the directory named by `HOME` |
| `cd ~` | Expand unquoted tilde and enter the resulting home path |
| `cd -- "$lab"` | Enter the recorded fixture root, preserving argument boundaries |
| `cd -P -- "$lab"` | Use physical navigation, resolving symlinks during traversal |
| `cd -L -- "$lab"` | Use logical navigation (normally Bash default) |

The `-` in `cd -` is a special operand, not shorthand for the parent. It is not a full navigation history; `OLDPWD` normally records one previous directory and can be unset or changed. A failed ordinary directory lookup (missing or nondirectory target) leaves the current location unchanged. Do not generalize all nonzero returns to an unchanged CWD: Bash's `cd -P -e`, for example, can report failure after changing directory if it cannot determine the new location. Check actual state after any unexpected status.

Bash may use `CDPATH` to search for relative directory names; a nonempty matched search-path element can also cause a printed pathname. That is why the dedicated fixture session clears it. `./input` explicitly starts at the current directory and avoids that search. Full environment configuration is deferred to SC05.

### 8.1 Guided experiment 6 — the roadmap navigation sequence

Start at the physical root of a fresh fixture. Execute one line at a time. In this sequence, `&&` runs the right-hand command only when the left-hand command returns success. It is a supervised recipe from lesson 04; chaining is taught formally in lesson 19. Stop after any failed step. Verify output against the expected location before continuing.

```bash
pwd -P
ls -la -- input
cd -- input && pwd -P
cd .. && pwd -P
```

Expected path sequence: `LAB`, `LAB/input`, `LAB` for the three `pwd -P` invocations. The listing includes the three ordinary files and `.hidden`, `.` and `..`. No writes take place in this sequence.

### 8.2 Guided experiment 7 — previous and current directory

From a fresh fixture root:

```bash
cd -- input && pwd -P
cd .. && pwd -P
cd - && pwd -P
cd . && pwd -P
cd -- "$lab" && pwd -P
```

Expected physical locations after the five successful changes: `LAB/input`, `LAB`, `LAB/input`, `LAB/input`, `LAB`. The third line displays two paths because both `cd -` and `pwd -P` report the new location. `cd .` does not need to produce any output itself. Stop on mismatch; do not use `cd -` repeatedly as a recovery strategy if the history is unknown.

### 8.3 Guided experiment 8 — approved home and return

This is a controlled exception to staying physically inside the fixture: navigate only to the independently admitted normal-user Linux home, never list its unrelated contents. Verify that `HOME` still denotes the exact approved physical directory before doing this. Do not attempt it if home is unknown, unavailable or mounted from the host.

```bash
cd && pwd -P
cd -- "$lab" && pwd -P
cd ~ && pwd -P
cd -- "$lab" && pwd -P
```

Expected: approved home, fixture root, approved home, fixture root. No writes are permitted at home. `~` expansion and the distinction between `~` and `$HOME` are covered in lesson 08. Never use an unverified home path as an automatic fallback for a failed navigation.

### 8.4 Guided experiment 9 — prove process independence

At a fresh fixture root, use a child Bash process. The single-quoted string is fixed, trusted code, not user input. `bash -c` executes the supplied command string in a separate Bash process. The parent already has a known CWD. Use the clean admitted environment without untrusted `BASH_ENV` startup code.

```bash
pwd -P
bash -c 'cd -- input && pwd -P'
pwd -P
```

Expected: `LAB`, `LAB/input`, `LAB`. The child starts at the parent's directory but changes only its own location. A separate terminal often starts another shell with a different location; terminal tabs do not guarantee a shared CWD. This example is not a recommendation to construct command strings from untrusted input.

## 9. Safe navigation and controlled failures

### 9.1 Guided experiment 10 — detect a failed lookup

At a fresh fixture root, check that `missing-directory` is deliberately absent from its verified inventory. Do not remove anything to manufacture this failure. Predict the status and physical location. Execute the `cd` followed by the `printf` immediately; no intervening command may overwrite `$?`.

```bash
pwd -P
cd -- missing-directory
printf 'cd status=%s\n' "$?"
pwd -P
```

Expected: a diagnostic from Bash, nonzero status (normally 1 in this environment), and unchanged `LAB`. The diagnostic goes to stderr under normal settings. A successful subsequent `pwd` or `printf` does not make the failed `cd` successful. Capture and interpret each status at the point where it occurs.

### 9.2 Guided experiment 11 — distinguish a file from a directory

```bash
ls -l -- input/sample.txt
cd -- input/sample.txt
printf 'cd status=%s\n' "$?"
pwd -P
```

Expected: the listing identifies a regular file; `cd` reports that the target is not a directory and returns nonzero; location is `LAB`. A successful `ls` does not establish that its operand is a directory. Do not turn a file into a directory or change permissions to force a command to succeed.

### 9.3 Guided experiment 12 — verify a failed dependency prevents the next command

```bash
cd -- missing-directory && printf 'entered target\n'
printf 'list status=%s\n' "$?"
pwd -P
```

Expected: the first line fails at `cd`, the message `entered target` is not produced, the immediate list status is nonzero, and location remains `LAB`. This harmless demonstration models a failed preparation step without actually attempting a write. Never chain a write with `;` after a directory change that might fail. Even a success from `cd` should be followed by physical-path and authorization checks before writes.

### 9.4 Permission and other errors (documented reasoning, no live permission changes)

| Symptom | Likely causes | Safe investigation |
|---|---|---|
| `No such file or directory` | Wrong CWD, absent component, spelling, case, stale path | Check `pwd -P`, `ls -la` on the approved parent and exact spelling |
| `Not a directory` | File operand or nondirectory intermediate component | Inspect the known entry with `ls -ld`; do not replace it |
| `Permission denied` | Search permission missing on a path component, security policy | Check identity, scope and authorized directory metadata; ask the owner; no `sudo` or mode changes |
| `pwd -P` fails | Removed/unreachable directory, permissions or mount changes | Stop writes; preserve evidence, use an approved fresh session and known target |
| `cd -` fails or goes elsewhere | Previous path unset, stale or unexpected | Inspect the location, then use the known admitted fixture path |
| Listing appears empty | Dot entries omitted or actual empty directory | Use `ls -A` on known target and verify status |
| Directory listing fails after partial output | Some operands or entries inaccessible; entries may change | Do not accept partial result as complete; capture status and investigate |

Directory search permission and read permission are not interchangeable. Search permits resolving names in that directory; read permits enumerating names, subject to other checks. A directory may be traversable without being listable, or names may be listable without usable metadata access. Detailed permissions belong to the administration module. Do not deliberately change permissions or delete a current directory for this exercise.

GNU `ls` documents status 0 for success, 1 for minor problems and 2 for serious problems such as failure to access a command-line operand. Do not assume this mapping for other implementations. An empty successful listing is different from a failed listing. In a fresh fixture, the following read-only test uses a confirmed absent operand:

### 9.5 Guided experiment 13 — check listing failure

```bash
ls -- missing-directory
printf 'ls status=%s\n' "$?"
pwd -P
```

Expected on GNU `ls`: diagnostic, status 2, unchanged fixture root. Do not interpret missing stdout as an empty directory.

## 10. Engineering applications and trade-offs

| Situation | Application of this lesson | Failure prevented |
|---|---|---|
| Software engineering | Verify repository root before starting a build | Operating on a similarly named repository or wrong configuration |
| Data engineering | Inspect a known dataset directory and its metadata | Selecting an unintended data partition or exposing private data |
| DevOps and CI | Establish and log a sanitized working directory before a step | Environment-dependent relative paths and misleading green output |
| ML and MLOps | Separate inputs, outputs and logs; verify location before experiment | Training on wrong inputs or writing artifacts into another run |
| Cloud/AI infrastructure | Distinguish guest/container filesystem from host | Accidental operation on mounted host data |
| SRE and backend engineering | Diagnose missing-file errors by checking execution context first | Unnecessary privilege escalation and random remediation |

An absolute path is explicit but may be less portable across machines; a relative path can be relocatable but depends on the starting CWD. Record the intended base directory and verify it. Logical navigation is convenient for humans, physical navigation is useful when investigating actual resolved locations; neither is an authorization mechanism. A verbose listing improves diagnosis at the cost of more metadata lookups and potential privacy leakage. On large or network-mounted directories, enumeration and sorting can consume time and memory. Do not benchmark or recursively inspect large directories here.

A reproducible workflow is not merely one with no error message. It verifies the right context, correct inputs and intended outcomes. No real datasets, GPU workloads, cloud service or paid infrastructure are required for this lesson.

## 11. Compatibility and independent documentation

| Environment | What to verify | What not to assume |
|---|---|---|
| Bash on GNU/Linux | `help cd`, `help pwd`, `ls --help`, `ls --version` | External `pwd` has the same default as Bash builtin |
| Ubuntu or Debian VM | Distribution/version and approved guest filesystem | Guest `/` is the host `/` |
| WSL 2 | Approved Linux home, not `/mnt/c` or other host-mounted data | Linux and Windows filesystem semantics are identical |
| Container | Runtime's shell, utility implementation and root/mount boundary | GNU options, manuals, normal-user access or host isolation automatically exist |
| BusyBox or BSD utilities | Installed help, manual and supported flags | GNU-specific long options, quoting or status mapping are portable |

The basic `pwd`, `ls` and `cd` concepts are broadly shared, but shell-specific options and GNU features must be checked against installed implementations. Use lesson 05's documented alternatives if manuals are unavailable. No package install is necessary if the intended utilities already exist. If the needed environment is not available, mark live mastery pending and perform paper predictions instead.

## 12. Common mistakes and navigation checklist

Before each navigation step: identify the intended target; establish the actual starting directory; verify the target belongs to the approved lab; inspect exact directory spelling; use a properly quoted operand. After the step: check its status; use `pwd -P`; compare the result with the expected physical directory. If anything differs, stop rather than executing dependent actions.

| Mistake | Correction |
|---|---|
| Treating the prompt as proof of location | Verify physical CWD independently |
| Assuming `ls input` enters `input` | Use `cd` to navigate |
| Using `cd sample.txt` | `cd` needs a directory, not a regular file |
| Confusing `cd -` with `cd ..` | Previous directory versus parent |
| Assuming hidden files are protected | Dot prefix changes default visibility only |
| Assuming `ls -l` lists the directory itself | Use `-d` when inspecting the operand itself |
| Reading directory size as recursive content size | Treat it as directory-object metadata |
| Assuming file names printed by `ls` are safe tokens | Quote known operands; defer robust enumeration |
| Assuming nonzero status always means no state changed | Inspect actual state and stop on surprises |
| Running a write after a failed `cd` | Gate dependent commands and verify physical location |
| Treating a matching prefix or `pwd -P` as sandbox security | Verify ownership, exact boundary, mount/link risks and authorization |

For unusual results, reproduce the smallest safe case in a new fixture. Avoid unbounded listing, arbitrary traversal and configuration changes. Do not publish actual home paths, usernames, hostnames or unrelated filenames in notes.

## 13. Independent exercises — attempt before requesting solutions

Use a separate fresh fixture for each exercise; use only the previously admitted environment. Official documentation and your own notes are permitted. Do not copy the guided answers mechanically. Predict the location and entry set before executing, and explain discrepancies. No complete solutions are supplied here.

1. From the fixture root, inspect `input` without entering it. Demonstrate that the working directory stays the same.
2. Starting inside `input`, navigate to sibling `output` without using an absolute path. Prove the final physical location. Verify that `output` contains no entries apart from the implied directory relationships.
3. From a known location, revisit the immediately preceding directory, then return to the fixture root. Explain how this differs from navigating to a parent.
4. Obtain a long listing of the directory object `input` rather than its contents. Identify its type, owner/group fields and timestamp interpretation without changing any metadata.
5. Select the two fixture filenames containing a space and a leading dash, respectively. Demonstrate that each operand identifies just the intended file.
6. Compare ordinary, all and almost-all listings. State exactly which extra names appear and why.
7. From the fixture root, attempt a nonexistent directory; immediately capture the status and independently verify the physical working directory. Do not write files after the failure.
8. Predict whether a child's navigation changes its parent's location. Design a bounded demonstration using the existing fixture.
9. Prepare a one-paragraph incident explanation: a job works in an interactive terminal but fails to find a relative dataset path in CI. Identify the first three safe checks and explain what each establishes.

Optional paper challenge: draw two directory trees with the same filename at different positions. Explain how the same relative path can denote different objects after changing the CWD. Do not create additional fixtures for this challenge.

## 14. Evidence, cleanup and mastery gate

### 14.1 Evidence record

Maintain a private local record or paper worksheet. Sanitize the physical fixture path to `LAB`, home to `HOME`, and personal identifiers before sharing. The following is a template, not completed evidence:

| Evidence field | Learner record |
|---|---|
| Experiment and environment/version | Pending |
| Authorized lab and normal-user admission | Pending |
| Starting physical directory (redacted) | Pending |
| Command and intended operand | Pending |
| Predicted status, entries and final location | Pending |
| Actual immediate status and observed output (redacted) | Pending |
| Verified final physical location | Pending |
| Explanation, discrepancy and correction | Pending |
| Fixture integrity and cleanup | Pending |

Distinguish documented behavior, illustrative outputs, your observed results and any paper-only activity. Reading the examples is not evidence of execution or mastery.

### 14.2 Cleanup

Use the exact cleanup contract of lesson 02 after each experiment. Return to the recorded admitted fixture root using its verified absolute path. Verify `pwd -P`, confirm the expected inventory, and ensure no unexpected entries, symlinks, other users' files or active jobs. Compare the four synthetic file contents to the original fixture, not just the file names. Only then remove the explicitly named owned synthetic files, remove the three now-empty directories, leave the fixture, and remove that exact empty fixture directory. The detailed command sequence is in lesson 02. If any deletion or directory verification fails, stop and use the approved recovery procedure; no recursive or force deletion, broad wildcard cleanup, or modification of unrelated files. Close the dedicated lab shell only after verification and cleanup. No personal home directory or VM image is deleted.

### 14.3 Mandatory mastery checks

| Competency | Evidence required |
|---|---|
| Conceptual model | Correctly explain root, home, CWD, parent and child process independence |
| Command selection | Choose `pwd`, `ls`, `cd` and applicable flags for a given scenario, with documentation |
| Listing interpretation | Correctly identify hidden entries, directory-object versus contents, and long-listing fields |
| Independent navigation | Complete sibling navigation from `input` to `output` with a relative path and prove the physical result |
| Failure diagnosis | Demonstrate missing-directory and file-as-directory failures; capture status immediately and confirm actual location |
| Safety and privacy | Demonstrate exact authorized scope, no unsafe writes, no privilege escalation, sanitized records and verified cleanup |
| Independent reasoning | Explain a previously unseen navigation scenario without copying a solution |

All applicable checks must be demonstrated. These lesson checkpoints operationalize the roadmap; they are not a replacement for module mastery or the Stage 1 admission policy. If any check is missing or incorrect, revisit the corresponding section, reproduce a safe example on a new fixture and repeat the independent check. If required live evidence is unavailable, retain pending status rather than declaring mastery. Unsafe behavior requires remediation before advancing.

## 15. Key takeaways and next lesson

- The current directory is process state; a shell builtin changes the shell's own location.
- `pwd -P` reports the physical pathname; `ls` inspects entries; `cd` changes location.
- A dot prefix affects listing visibility, not access authorization.
- Treat metadata and exit status as evidence that still requires interpretation.
- Verify the intended directory after navigation, especially after failure and before any later write.
- Keep exercises bounded to admitted normal-user synthetic fixtures.

After demonstrating mastery, continue to [08-absolute-relative-paths-dot-dot-and-home.md](08-absolute-relative-paths-dot-dot-and-home.md), which develops detailed path resolution, root/home distinctions, tilde expansion and logical versus physical paths. The next file is a curriculum reference, not a claim that it has already been created. This lesson also prepares you for `Labs/01-terminal-navigation-and-help-scavenger-hunt.md` after its prerequisites are satisfied.
