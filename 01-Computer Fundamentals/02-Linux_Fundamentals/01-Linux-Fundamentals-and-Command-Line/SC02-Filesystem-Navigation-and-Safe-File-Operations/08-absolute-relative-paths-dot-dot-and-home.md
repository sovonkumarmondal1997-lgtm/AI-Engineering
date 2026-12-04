# 08 — Absolute and Relative Paths, Dot, Dot-Dot, and Home

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

A program may be perfectly correct but fail to open its configuration, dataset or model checkpoint because it was started from an unexpected directory. The problem is not necessarily a missing file: the same relative pathname can refer to a different object in another execution context.

This lesson builds on directory navigation. You will learn to predict the object a pathname refers to, understand how Bash and Linux cooperate during resolution, and verify the actual destination before later file operations.

By the end, you should independently be able to:

- Distinguish absolute and relative paths, root, home and current directory.
- Resolve `.` and `..` component by component and navigate between siblings.
- Explain how `~`, `$HOME` and quoted strings differ.
- Construct paths containing whitespace and leading hyphens without breaking argument boundaries.
- Explain why a symbolic link's relative target depends on its containing directory.
- Compare logical and physical working directories and the behavior of `cd -L` and `cd -P`.
- Diagnose missing paths, nondirectory components, trailing slashes and access failures.
- Verify paths and resulting file contents in a private workspace; recognize why a path string alone is not authorization or a security boundary.

## 2. Prerequisites and learning method

| Prerequisite | Reuse |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admitted normal-user environment, recovery and synthetic workspace |
| [04 — Command syntax](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Operands, options, `--`, immediate status |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Version-appropriate help |
| [06 — Environment inventory](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Effective identity and host/guest context |
| [07 — Directory navigation](07-pwd-ls-cd-and-directory-navigation.md) | Process CWD, `pwd`, `ls`, `cd` |

Reuse Stage 0 filesystem and process fundamentals. If you cannot identify the physical working directory or explain the consequence of a failed `cd`, revise lesson 07 before continuing. Commands that create the fixture are supervised recipes; their detailed mechanisms belong to lessons 09 and 10. Full quoting, expansion, conditional chaining and environment configuration are developed in SC03–SC05. Do not modify a system configuration or explore other users' files.

For every exercise: **predict → locate starting directory → trace components → check documentation → execute → capture status → inspect result → explain**. Do not memorize a path without its starting context.

## 3. What a pathname represents

A pathname is a sequence of directory-entry names separated by `/`. It describes how to locate an object in the filesystem namespace visible to a process. It is not the file's bytes, an inode number, a storage-device address or a guarantee that the object exists.

Consider this illustrative tree, which matches the standard synthetic lab fixture:

```text
/                           visible filesystem root
└── home/
    └── learner/            illustrative home, not a universal location
        └── linux-cli.DEMO/
            ├── input/
            │   ├── sample.txt
            │   ├── with space.txt
            │   ├── -note.txt
            │   └── .hidden
            ├── output/
            └── logs/
```

Let `LAB` denote the actual physical lab directory in diagrams, not a literal path to type. In commands below, the Bash variable `lab` holds the actual directory path. The sample file contains three synthetic lines: `alpha`, `beta`, `gamma`.

| Term | Meaning | Example |
|---|---|---|
| Root directory | Beginning of the visible hierarchy | `/` |
| Home directory | Designated account directory; Bash ordinarily uses `HOME` for navigation | `/home/learner` (illustrative) |
| Current working directory (CWD) | Directory from which an ordinary relative lookup begins | `LAB/input` |
| Absolute pathname | Begins with `/` | `/home/learner/linux-cli.DEMO/input/sample.txt` |
| Relative pathname | Does not begin with `/` | `input/sample.txt` |
| Component | Name between separators | `input` |
| Final component | Last name in the path | `sample.txt` |

`/root` is conventionally the root account's home, not another spelling of `/`. A normal user's home need not be under `/home`. In containers and virtual machines, the process's visible root may differ from the host's root. In WSL, mounted Windows drives can expose real host data. Do not work on those mounts in this lesson.

An absolute path does not depend on ordinary CWD changes, but it still depends on the process's visible filesystem, mounts, links, permissions and the current state of the directory entries. It is neither automatically portable nor automatically safe.

## 4. Absolute and relative paths

An absolute path begins at the process's root. A relative path begins at its current directory for ordinary command-line file access. Some programming interfaces can explicitly choose a different starting directory; that is outside today's practical scope.

Assume the CWD is `LAB`. The following refer to the same existing file in this fixture:

| Spelling | Interpretation |
|---|---|
| `LAB/input/sample.txt` (with LAB substituted by the actual absolute directory) | Start from root, walk the complete path |
| `input/sample.txt` | Start at LAB and enter input |
| `./input/sample.txt` | Start at LAB, remain there via `.`, then enter input |

Now suppose the shell changes into `LAB/input`. The spelling `sample.txt` refers to the file, while `input/sample.txt` would attempt to enter a second, nonexistent `input` directory. The absolute spelling continues to identify the same fixture provided the filesystem context and object have not changed.

### 4.1 Worked path table

All entries in the table are paper predictions for the standard fixture. `LAB` is a notation placeholder.

| Starting CWD | Operand | Resolution or result |
|---|---|---|
| LAB | `input/sample.txt` | LAB/input/sample.txt |
| LAB/input | `sample.txt` | LAB/input/sample.txt |
| LAB/input | `./sample.txt` | LAB/input/sample.txt |
| LAB/output | `../input/sample.txt` | LAB/input/sample.txt |
| LAB/logs | `../output` | LAB/output |
| LAB/input | `input/sample.txt` | Missing component |
| LAB | `input/sample.txt/` | Not a directory for this existing regular file |
| LAB | `input/./../logs` | LAB/logs |

A relative path can be concise and portable inside a known project layout. An absolute path can make a single invocation independent of the launch directory. Hardcoding a developer's username or home into source code makes it less portable. Prefer an explicitly supplied project root or a clearly documented starting-directory contract.

## 5. Dot, dot-dot, and path traversal

- `.` means the directory currently being resolved; it does not mean the user's home.
- `..` means the parent in filesystem resolution. At the visible root, `..` remains root.
- `/` separates names; repeated interior separators usually do not add meaning on Linux. Avoid special leading double-slash spellings for cross-platform work.
- A name such as `.hidden` is an ordinary filename beginning with a dot. It is not the special component `.`.
- `...` is not a special parent operator; it is an ordinary possible filename.

From `LAB/output`, trace `../input/sample.txt`:

```text
LAB/output       starting point
    ..           go to LAB
    input        look up input within LAB
    sample.txt   look up sample.txt within input
```

From `LAB/input`, `../../` would reach the lab's parent, not remain inside the lab. Do not execute this traversal in practice. A relative path is not confined to its starting directory. An application that accepts arbitrary relative paths must not assume they are safe simply because they lack a leading slash.

Trailing slashes matter: `input/` refers to an existing directory in the fixture, whereas `input/sample.txt/` requires the final object to be a directory and fails here. A path ending in `/` can also be valid for an operation specifically creating a directory; consult the command's contract. An empty pathname is not another notation for `.` in ordinary Linux filesystem lookup.

## 6. How Linux resolves a pathname

Two different mechanisms are involved. Bash first interprets shell syntax and builds arguments. The command then uses those arguments to access filesystem objects through the operating system.

```text
Typed: cat -- "../input/sample.txt"
                 |
                 v
Bash parses and removes syntactic quotes
                 |
                 v
Arguments: cat | -- | ../input/sample.txt
                 |
                 v
cat requests a file open
                 |
                 v
Linux selects starting directory: CWD
                 |
                 v
Resolve .. -> input -> sample.txt
                 |
                 v
Check access and object type; open or report failure
                 |
                 v
cat reads the bytes and returns an exit status
```

For each intermediate directory, Linux must locate the named entry and permit traversal (directory search access). If an intermediate entry is missing or is a regular file, lookup cannot continue normally. Symbolic links and mounts can redirect where subsequent lookup takes place. The final operation determines whether the last name must already exist and whether a link is followed. Reading a file and creating a new directory are different operations with different conditions.

A directory entry is not the same thing as its target's contents. Different pathnames may reach the same object; two identical filename strings may reach different objects. An operation returning success does not establish that it reached the object you intended.

| Typical diagnostic | Possible cause | Safe response |
|---|---|---|
| No such file or directory | Missing component, broken link, wrong CWD or misspelling | Inspect intended parents inside the admitted lab |
| Not a directory | Regular file used as an intermediate directory or inappropriate trailing slash | Verify the required type |
| Permission denied | Missing search/read access or policy restriction | Check authorization; do not escalate |
| Too many levels of symbolic links | Excessive link following, possibly a cycle | Stop and inspect the link with authorized tools; detailed diagnosis belongs to lesson 12 |
| File name too long | Path/component exceeds an applicable limit | Simplify within the approved layout; do not assume universal limits |

Error wording depends on the command, locale and implementation. Save the exit status immediately and verify the remaining state. Do not change permissions or use `sudo` to bypass a failed lookup.

## 7. Home, tilde expansion and quoting

`HOME` is a shell variable ordinarily initialized to the user's home path. It can be changed; its value is not proof of identity, ownership or authorization. In Bash, a leading unquoted tilde has special expansion behavior. The Linux kernel does not expand tildes in path strings it receives.

Assume `HOME` is `/home/learner` for this **illustrative** table.

| Shell expression | Argument after Bash expansion | Explanation |
|---|---|---|
| `~` | `/home/learner` | Unquoted tilde expansion |
| `~/project` | `/home/learner/project` | Tilde plus suffix |
| `"~"` | `~` | Literal tilde |
| `"~/project"` | `~/project` | No tilde expansion in this quoted word |
| `"$HOME/project"` | `/home/learner/project` | Parameter expansion inside double quotes |
| `'$HOME/project'` | `$HOME/project` | Literal characters |
| `~+` | Current `PWD` value | Bash's current logical path expansion |

When `HOME` is unset, Bash's bare `~` can fall back to the executing user's account home; an unset `$HOME` is not that same operation. Do not unset or change your real `HOME` for an experiment. Bash also understands `~username` for named account homes when resolvable; do not use it to inspect other accounts. A tilde stored inside a variable is not automatically expanded when that variable is expanded later. Do not use `eval` to force it.

Quotes protect the argument boundary, not the destination. For example, `"../input/with space.txt"` is one argument, but it is still a relative pathname containing a parent traversal. `--` separates options and operands for supporting GNU utilities; it is not a universal rule across all commands. Prefixing a relative name with `./` can also prevent an initial `-` from being interpreted as an option when the program accepts a pathname.

`cd` without an operand normally uses `HOME` in Bash. `cd -- "$HOME"` explicitly supplies the variable's value. Neither guarantees that the destination is the expected account directory. Check the approved home boundary from lesson 02 before entering it; never use home navigation as a way to bypass the lab's data limits.

## 8. Symbolic links: logical versus physical location

A symbolic link is a filesystem object that stores a pathname. Its target need not exist. Unlike a directory, the link does not contain the target's children. When a normal file access follows the link, lookup uses that target pathname. An absolute target starts at root; a relative target starts from the directory containing the link, not the shell's CWD when the link is opened.

The following diagram describes a small optional extension of the lab fixture:

```text
LAB/
├── input/sample.txt
├── output/
│   └── shortcut -> ../input
└── logs/
```

The stored text `../input` is interpreted relative to `LAB/output`. Thus `LAB/output/shortcut/sample.txt` refers to the same sample file as `LAB/input/sample.txt`, including when opened from `LAB/logs`. The alias is not a separate copy of the file.

Bash keeps a logical path as part of its directory navigation. Suppose you enter `LAB/output/shortcut` with `cd -L`:

| Command | Expected result in this fixture |
|---|---|
| `pwd -L` | LAB/output/shortcut |
| `pwd -P` | LAB/input |
| `cd -L ..` from that logical location | LAB/output |
| `cd -P ..` from that location | LAB |

The distinction is significant: `cd -L ..` uses the logical directory chain; `cd -P ..` uses physical resolution. Other file operations using a relative path like `../logs` normally begin from the actual CWD, not the shell's logical spelling. The `pwd -P` result is a physical pathname in the visible namespace, not a hardware location or proof of unique identity. Hard links, mounts and aliases can still produce multiple routes to an object.

Creating links and removing them will be taught in detail in lesson 10; inspecting links and canonicalization will be taught in lesson 12. This lesson uses only one fixed synthetic link as a supervised path-resolution experiment. Do not create links to host-mounted data, other users' homes or system directories.

## 9. Guided laboratory preparation

### 9.1 Admission and fixture

Use the approved normal-user Bash environment from lesson 02. Check `id -u` is nonzero, confirm the actual approved Linux home path (not a shared host mount or symlink), and use trusted local utilities. Use a clean dedicated shell with known settings, no untrusted aliases or functions, no unexpected `CDPATH` and no automatic exit-on-error setting for intentional failures. In Bash, `cd` searches `CDPATH` for certain relative operands; the examples prefer `./` or absolute operands, and a clean lab environment.

Run the following setup once for each experiment in section 10. Manually stop if any step fails. The path must be new and physically inside the authorized home. `umask 077` limits access to newly created resources; it is not a sandbox or an access guarantee for existing resources. The variable `lab` is retained in the same shell.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -P -- "$lab" && pwd -P
```

Only after successful creation and physical-location verification, initialize the standard fixture. These writes are authorized exclusively for the fresh lab. Check each command's result before continuing.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Verify the tree with `ls -la -- input` and `ls -ld -- output logs`. No personal data or cloud services are required. Use a separate fresh lab per numbered experiment, including the independent exercises. The examples assume GNU utilities and Bash. All outputs below are **expected**, not observations from your machine. Replace the notation LAB with your locally observed path in notes only; redact actual account paths before sharing.

### 9.2 Safety rules

Read-only inspection is the main activity. Fixture creation and the one link experiment modify only known new resources. No privilege elevation, recursive deletion, wildcard deletion, permission changes, host mounts or actual customer data. A private directory is a working convention rather than a security boundary against arbitrary or hostile code. If the physical location is unexpected, a path is ambiguous, or another process can modify the workspace, stop rather than attempting recovery by guessing commands.

## 10. Guided experiments

### Experiment 1 — Compare relative and absolute spelling

Start at LAB. Predict the printed path and file content. `$(pwd -P)` captures physical CWD here; command substitution is formally taught in lesson 24. It prints a string; it does not establish that the appended filename exists.

```bash
printf 'relative=%s\n' 'input/sample.txt'
printf 'absolute=%s\n' "$(pwd -P)/input/sample.txt"
cat -- input/sample.txt
cat -- "$lab/input/sample.txt"
```

Expected: the first path is relative, the second is absolute, and each `cat` produces alpha, beta, gamma on separate lines. Each successful command should return zero. The outputs establish agreement for the fixture, not universal identity of the two spellings. Compare the contents to the known input.

### Experiment 2 — The same relative name from a different CWD

```bash
cd -- ./input && pwd -P && cat -- ./sample.txt
cat -- "$lab/input/sample.txt"
cat -- input/sample.txt
printf 'wrong-relative-status=%s\n' "$?"
cd -P -- "$lab" && pwd -P
```

Expected: the first physical location is LAB/input, both valid reads produce the sample, the third read fails with a nonzero status (GNU cat typically 1), and the final location is LAB. The `&&` recipe prevents later commands in the same list from running if navigation fails. Stop if the initial navigation fails; the deliberate failure is the third read only.

### Experiment 3 — Traverse from a sibling

```bash
cd -- ./output && pwd -P && cat -- ../input/sample.txt
cd -- ../logs && pwd -P
cd -- .. && pwd -P
```

Expected: LAB/output followed by the three sample lines; then LAB/logs; finally LAB. Trace each `..` on paper first. Stop at LAB; do not navigate upward again. Explain why `../input/sample.txt` is valid from output but not from LAB.

### Experiment 4 — Dot, hidden names, trailing slash and nondirectory component

```bash
cat -- ./input/./sample.txt
cat -- ./input/.hidden
ls -ld -- ./input/
cat -- ./input/sample.txt/
printf 'trailing-slash-status=%s\n' "$?"
cat -- ./input/sample.txt/child
printf 'nondirectory-status=%s\n' "$?"
```

Expected: three sample lines, hidden, directory metadata, then two intentional failures with nonzero status. The two final pathnames cannot resolve normally because `sample.txt` is a regular file. No write occurs. Exact metadata and diagnostics vary.

### Experiment 5 — Home expansion versus literal strings

Do not navigate out of the lab. These commands only print arguments; they do not inspect home contents. Redact actual home paths in your evidence.

```bash
printf '<%s>\n' ~ "$HOME" "~" '~/project' "$HOME/project" '$HOME/project'
value='~/project'
printf 'stored=<%s>\n' "$value"
```

Expected: first two arguments are the approved home path in this configuration; then literal `~`, literal `~/project`, the home path with `/project` appended, literal `$HOME/project`, and a final stored literal `~/project`. The printed paths need not exist. Explain the difference between shell expansion and file lookup.

### Experiment 6 — Whitespace and leading hyphens

```bash
cat -- './input/with space.txt'
cd -- ./input && pwd -P && cat -- -note.txt
cat ./-note.txt
cd -P -- "$lab" && pwd -P
```

Expected: one, LAB/input, dash, dash, LAB. The quote in the first command preserves one operand. The end-of-options marker and `./` in the next two reads protect the leading-hyphen name from option parsing. Stop if the directory change fails. You do not need to execute the broken unquoted spelling: predict its two operands on paper.

### Experiment 7 — A controlled navigation failure

```bash
pwd -P
cd -- ./absent-directory
printf 'missing-directory-status=%s\n' "$?"
pwd -P
cd -- ./input/sample.txt
printf 'regular-file-status=%s\n' "$?"
pwd -P
```

Expected: both `cd` commands fail; Bash returns a nonzero status (typically 1) for each; all three physical locations remain LAB. No write should follow a failed navigation. Explain why blindly continuing with a relative output path would be unsafe.

### Experiment 8 — A symbolic link with a relative target

This experiment requires a filesystem supporting ordinary Linux symbolic links and the GNU `ln` utility. The command creates exactly one link at a fresh destination within LAB; it does not modify the target. Read `ln --help` first and stop if the link name already exists or the fixture is not private. `ls -ld` is used to inspect the link itself. If link creation fails, leave the live gate pending; do not change host configuration or force creation.

```bash
ln -s -- ../input output/shortcut && ls -ld -- output/shortcut
cat -- output/shortcut/sample.txt
cd -- ./logs && cat -- ../output/shortcut/sample.txt
cd -P -- "$lab" && pwd -P
```

Expected: link metadata includes the stored text `../input`, both reads produce the sample, final CWD is LAB. The stored relative target is resolved from output even though the second read begins in logs. Stop immediately if creation or navigation fails.

### Experiment 9 — Logical and physical parent navigation

Repeat the fresh fixture setup and the link creation as a supervised recipe (do not reuse experiment 8). Predict both parent destinations.

```bash
ln -s -- ../input output/shortcut && cd -L -- "$lab/output/shortcut" && pwd -L && pwd -P
cd -L -- .. && pwd -P
cd -L -- "$lab/output/shortcut" && cd -P -- .. && pwd -P
```

Expected, in order: LAB/output/shortcut, LAB/input, LAB/output, LAB. Every navigation step must succeed. Stop at the first failure. Notice that no directory was moved. The difference is a property of the route Bash takes and the physical directory reached.

### Experiment 10 — A reproducible input contract

This is a miniature version of the problem faced by a data-processing job, not a training script. Supply the known absolute root explicitly. Use a subshell (parenthesized command group) so the experiment's directory change does not change the parent shell; the detailed shell mechanisms are studied later.

```bash
( cd -- "$lab/output" && cat -- "$lab/input/sample.txt" )
pwd -P
( cd -- "$lab/logs" && cat -- "$lab/input/sample.txt" )
pwd -P
```

Expected: alpha, beta, gamma and LAB, twice. The two child contexts have different launch directories, but the explicit input path remains valid. The parent stays in LAB. In a real job, validate the project root and expected input rather than blindly trusting a configuration value.

## 11. Safe path verification and engineering judgment

Before a later file operation, apply the following decision procedure:

```text
Confirm approved environment and task
  -> identify current physical directory (pwd -P)
  -> identify exact source and destination operands
  -> trace all components; inspect known parent directories
  -> check expected type and whether links are involved
  -> confirm authorization and intended overwrite policy
  -> execute only the bounded operation
  -> capture immediate status; verify actual resulting data/state
  -> stop and recover on any mismatch
```

`ls -ld -- path` inspects a specified entry (without a trailing slash in link-inspection examples). It is not a complete check of all ancestor components, race-free access or a permission guarantee. The next lessons teach `stat`, `readlink` and `realpath` for further inspection. A canonical path is helpful, but checking a string prefix can be misleading (`LAB-other` is not a child of `LAB`), and filesystem changes between checking and opening can invalidate a check. Do not implement security confinement using a naïve pathname comparison. Robust access under hostile concurrent changes belongs to later secure systems engineering.

| Choice | Benefit | Limitation |
|---|---|---|
| Absolute path | Stable across ordinary CWD changes | Host/layout dependent; links and mounts may change meaning |
| Relative path | Concise and portable with a known root | Sensitive to execution context |
| Home-relative notation | Convenient for interactive use | Shell-dependent expansion; HOME may differ |
| Logical navigation | Keeps a familiar route through links | `..` can behave differently from physical traversal |
| Physical navigation | Exposes resolved directory path | Not authorization, unique identity or immutable state |

In Bash use `help cd` and `help pwd`. For external GNU commands use `cat --help`, `ls --help` and `ln --help`; `man 7 path_resolution` and `man 7 symlink` if available. Use the correct implementation's documentation; Bash builtins and external utilities do not necessarily have identical options or defaults. Explicit `-L`/`-P` make intent clear. BusyBox/BSD utilities, other shells, WSL mounts, containers and filesystems can differ. Never treat an unexecuted environment-specific example as an observed result.

## 12. Engineering applications, troubleshooting and trade-offs

| Context | Typical path problem | Appropriate engineering response |
|---|---|---|
| Software engineering | Test launched outside repository root | Document working directory or pass project root |
| Data engineering | Scheduled job reads wrong relative input | Validate configured source and inspect expected dataset metadata |
| DevOps/CI | Runner workspace differs from local machine | Avoid hardcoded developer home; set explicit workspace contract |
| ML/MLOps | Training cannot find data.csv or checkpoint | Verify authorized path and file contents before costly computation |
| AI infrastructure | Model artifacts stored under a mounted volume | Distinguish container-visible path from host path and access policy |
| Backend systems | Service starts with unexpected CWD | Make configuration paths explicit; validate on startup |

A job that trains on the wrong dataset can waste compute, produce invalid evaluation metrics or expose data. Confirm source identity and scope before allocating compute. A path check is low cost relative to rerunning a workload. In production, reproducible configuration, validated artifact identifiers, provenance and access controls supplement path checks.

### Troubleshooting scenario

A colleague runs a training command from the project root and it reads `data.csv`. Your terminal runs the same command from `project/output` and reports a missing file. No training code change is necessary to explain this difference. Establish `pwd -P`, compare the documented root and path operand, inspect only the authorized source, then launch from the correct approved directory or supply an explicit validated path. Avoid copying a random `data.csv` into output or modifying global shell profiles to conceal the issue.

| Misconception | Correction |
|---|---|
| A leading slash means my home | It means the visible root |
| `~` is a directory name that Linux resolves automatically | Bash expands it under specific syntax conditions |
| Quoting a tilde preserves home expansion | Quoting can suppress expansion; use `"$HOME/..."` for an explicit variable expansion |
| A relative path is always inside the CWD | Parent components and links can escape it |
| `..` always means the same location in all commands | Logical shell navigation and kernel pathname traversal can differ around links |
| A zero status proves the intended file was opened | Verify the intended object and result |
| `pwd -P` proves the file is safe to write | It describes the directory, not authorization or all target components |

## 13. Independent practice (no supplied complete solutions)

Use fresh synthetic fixtures. Local official documentation is permitted. Predict and record outcomes before running. Do not follow unexpected links or modify files other than the initial fixture. The link extension from experiments 8–9 is permitted only inside the admitted lab.

1. Starting from logs, derive two different relative spellings for the sample and one absolute spelling. Verify the same expected contents and record CWD.
2. Draw the resolution of `../input/./with space.txt` from output and construct a single-argument invocation. Explain which components are shell syntax and which are filesystem names.
3. From LAB/input, find a route to logs without using an absolute path. Predict and verify the final physical CWD. Return to LAB safely.
4. Construct a print-only test that distinguishes tilde expansion, a quoted tilde, a double-quoted HOME expansion and a literal variable name. Do not disclose your actual home.
5. Design a safe negative experiment involving an existing regular file followed by a slash. Predict status category and verify that the fixture remains intact.
6. Use the controlled symbolic link extension to demonstrate the difference between its stored relative target and the CWD used by a file read. Predict both logical and physical parent destinations before executing.
7. On paper, examine a hypothetical path escaping LAB through `..` or a link. Explain why quoting and a leading relative spelling are insufficient. Do not execute an escaping path.
8. Explain how to make a command reading a synthetic dataset behave predictably from two different launch directories. Demonstrate with the fixture, then describe portability limitations.
9. Using documentation, compare the meaning of `pwd -L` and `pwd -P`. Explain a case in which their output would coincide and a case in which they differ.

If an independent task fails, preserve sanitized evidence and diagnose the incorrect starting directory, expansion, component or type. Repeat on a new fixture after correcting the cause. Full independent solutions are intentionally withheld until you attempt the tasks.

## 14. Evidence, cleanup and mastery gate

### 14.1 Evidence worksheet

| Field | What to record |
|---|---|
| Environment | Native/VM/WSL/container, Bash and utility versions; no personal identifiers |
| Authorization | Approved normal-user lab, scope and recovery plan |
| Initial physical CWD | Replace the actual private lab prefix with LAB |
| Operand | Exact synthetic operand or a clearly marked redaction |
| Prediction | Expected expansion, resolution and contents/status |
| Observation | Actual locally observed result/status, separately labeled |
| Explanation | Why the result occurred; identify shell versus filesystem behavior |
| Integrity | Sample contents, expected synthetic tree and no unexpected modifications |
| Cleanup | Only owned resources removed or disposable guest reverted |
| Limitations | Missing utilities, unavailable link support, pending live steps |

Never record a complete real environment, username, hostname, personal path or credentials in public notes. A documented expected result is not observed evidence. A successful authoring-environment test is not your mastery result.

### 14.2 Cleanup and recovery

Finish in LAB, verify its physical location and inspect the exact synthetic entries. For this introductory lesson the preferred cleanup is to revert the approved disposable guest after retaining sanitized evidence, or use the inspected, explicitly named removal procedure already established in lesson 02. If a link was created, include only the exact owned `output/shortcut` link in that plan; do not append a slash or follow it. Remove known synthetic files and empty directories only after verifying ownership and identity. No recursive deletion or wildcard removal. Never run cleanup against an unknown directory. If you cannot positively identify resources, stop and ask the lab supervisor; retain the small isolated fixture rather than risk deleting unrelated data.

### 14.3 Mastery gate

The following is a proposed lesson-level verification checkpoint aligned with the roadmap; any approved stage-level policy takes precedence. Proceed only when you can independently:

- Explain all nine required path concepts and the link/physical-path distinction without relying on memorized answers.
- Trace the same fixture from at least two different CWDs, including a sibling path, and verify its expected contents.
- Demonstrate literal tilde versus home expansion and correctly preserve a whitespace-containing filename.
- Diagnose an intentional missing component and nondirectory failure while preserving the fixture.
- Demonstrate logical versus physical link navigation in a compatible lab; otherwise document the limitation and keep that live requirement pending.
- State the authorization boundary, avoid unsafe paths and record sanitized evidence of cleanup.

Any unsafe action, unexplained path resolution, unavailable required practical evidence or unintended modification is a stop condition. Remediate the relevant concept and independently retest with a new fixture. Completing guided demonstrations alone does not demonstrate mastery.

## 15. Key takeaways and next lesson

A pathname is interpreted in context. Absolute paths start from the visible root; relative paths normally start from the process's CWD. Bash expands tilde and variables before a utility receives its operands. Dot and dot-dot describe directory relationships; symbolic links can make the logical navigation route differ from the actual filesystem location. Always verify the intended path and resulting state before changing data.

Next: [09 — mkdir, rmdir, touch, and mktemp](09-mkdir-rmdir-touch-and-mktemp.md), where you will learn controlled directory and file creation, temporary-resource management and safe cleanup. The linked file is a scheduled curriculum entry; its content is available only after it has been developed. Later lessons [10 — cp, mv, ln and safe rm](10-cp-mv-ln-and-safe-rm.md) and [12 — file, stat, readlink and realpath](12-file-stat-readlink-and-realpath.md) develop link operations and metadata inspection. Reuse this lesson in [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) and [Lab 02](../Labs/02-safe-file-operations-in-a-sandbox.md).
