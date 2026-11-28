# Stage 0 — Windows, Linux and macOS Command Equivalence Guide

| Curriculum field | Location |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` (Stage 0) |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `00-Stage-0-Overview/` |
| File | `windows-linux-macos-command-equivalence-guide.md` |
| Learning sequence | Session C — after the safe-lab guide |
| Audience | Complete beginner · Local-first practice |
| Version | 1.0 |

## 1. Introduction, purpose and learning objectives

Suppose you need to locate a dataset, inspect a configuration file or make a disposable copy of a test input. The engineering task is the same whether you work on a Windows workstation, a Linux server or a Mac. The commands used to accomplish it, however, can differ. Even a command with the same spelling may behave differently in two environments.

This guide teaches **command equivalence**: identifying the operation you intend to perform, selecting a command appropriate to your active shell and installed tools, and verifying its result. Equivalence here means similarity of task, not identical syntax, output, implementation or guarantees. You will practise on only one authorized platform; the other columns are a conceptual comparison, not additional installation requirements.

### 1.1 Prerequisites

Complete the relevant safety checks and practical workspace preparation in [safe-lab-environment-and-tooling-guide.md](safe-lab-environment-and-tooling-guide.md). You should be able to distinguish a file from a directory, identify your operating system and chosen shell, create and reopen a disposable plain-text note using a graphical editor, and confirm that your session is non-elevated. If you cannot do any of these, return to the corresponding guided activity. Do not perform a write operation until the safety requirements are satisfied.

No coding, shell scripting, Linux administration, GPU, cloud service, installation of WSL, or access to three operating systems is required. A restricted device may support observation or a supplied transcript instead of live execution; label that evidence simulated and obtain authorized access before claiming the live practical gate.

### 1.2 Learning objectives

By the end of this file, you should be able to:

1. Distinguish an operating system, terminal, shell, command, argument and option.
2. Identify your current shell and its version, and select the matching column in the equivalence table.
3. Explain how the current working directory affects relative paths and how quoting protects paths containing spaces.
4. Independently show your location, list entries, read a file, create a directory and copy a disposable file safely.
5. Inspect hidden entries and metadata, create a fresh empty file, and understand the distinction between copying and moving a copy.
6. Use appropriate local help to investigate two commands and explain at least two cross-shell differences.
7. Recover from a deliberate missing-file read without elevated privileges or data changes, and record actual results with sensitive paths redacted.

The focus is basic interactive command use. Detailed filesystem internals belong to module 10; deeper shell operations, streams and permissions belong to `11-Terminal-Shell-and-Linux-Fundamentals/` and the later `02-Linux_Fundamentals/` stage. Do not start scripting or administration here.

## 2. Fundamental mental model: from a command to a result

### 2.1 Operating system, terminal and shell

An **operating system (OS)** manages resources and provides services such as access to files, processes and devices. Windows, macOS and Linux-based operating systems are examples. A **terminal** is an interaction interface for text-based input and output. A **shell** is a program that interprets commands. Examples are PowerShell, Bash and zsh.

These terms are related but not interchangeable. Windows Terminal can host a PowerShell session or an already configured Windows Subsystem for Linux (WSL) session. A Mac's Terminal commonly starts zsh, but its configuration may select another shell. A Linux terminal may run Bash or another shell. Do not decide which syntax to use merely by looking at the operating system or window title.

```text
You type a command in a terminal
              |
              v
Active shell interprets the text
              |
              +--> Built-in operation / PowerShell cmdlet
              |
              +--> External utility, when applicable
                           |
                           v
                  OS / filesystem services
                           |
                           v
              Result or error shown in terminal
```

This is a conceptual model, not a literal execution trace for every command. For example, changing directory is normally a shell-level operation; listing files may invoke an external utility or a cmdlet. A **cmdlet** is a PowerShell command implemented for its command environment. The terminal displays output, but is not the component that decides which filesystem object a relative path identifies.

### 2.2 Anatomy of a command

Consider these two examples for reading the same disposable file:

```powershell
Get-Content -LiteralPath 'note.txt'
```

```sh
cat note.txt
```

| Part | PowerShell example | Bash/zsh example | Meaning |
|---|---|---|---|
| Command | `Get-Content` | `cat` | The operation to invoke |
| Named parameter / option | `-LiteralPath` | None here | Modifies or specifies the operation |
| Argument | `'note.txt'` | `note.txt` | The file to read |

PowerShell commonly names cmdlets using a verb and noun, such as `Get-Item` or `Copy-Item`. Many Unix-like utilities have short historical names, such as `ls`, `cp` and `mv`. The same action can use different parameter conventions: PowerShell often uses named parameters; Unix-like tools often use short flags such as `-a`, and some provide long options. Do not assume the same option spelling means the same thing in another tool.

A **prompt** is the text indicating that a shell is ready for input. It may include your directory, account or symbols such as `PS>` or `$`. Do not type those illustrative prompt symbols when copying commands. However, the `$` in `$PSVersionTable.PSVersion` is part of a real PowerShell expression and must be retained. A prompt's appearance does not establish the current account's privileges.

### 2.3 What happens internally (at overview depth)

When a shell receives input, it interprets the command name and separates arguments according to its language rules, including quoting. It resolves the command through its available built-ins, aliases, functions, cmdlets or external programs as appropriate. The invoked operation uses the relevant OS services to locate or manipulate the requested filesystem objects. The OS checks access permissions, and the result may be returned as data, text or an error. A failure does not automatically imply a permissions problem.

For a file read, the high-level steps are: resolve the path, request access to the file, read data, present the result. A directory creation or copy additionally changes filesystem state. These operations can fail because a name is missing, a parent directory is wrong, a destination already exists, space is insufficient or access is denied. The exact behavior depends on the command and environment.

PowerShell cmdlets often emit structured objects (values with named properties), which the console formats for display. For instance, `Get-ChildItem` can return filesystem objects with properties such as name and length. Standard Unix-like tools such as `ls` commonly write textual output. Both can show a file list, but a formatted table is not the same interface as an object collection. Some PowerShell commands invoke native external programs, so not all PowerShell output is a structured filesystem object. Deeper pipelines and scripting are deferred.

### 2.4 Why aliases and similar names can be misleading

An **alias** is another name for a command in a particular shell. In typical Windows PowerShell environments, `ls` is an alias for `Get-ChildItem` and `pwd` for `Get-Location`. The alias does not turn the cmdlet into GNU `ls`. In PowerShell on Linux/macOS, `ls` may instead resolve to a native utility; user configuration can also change command resolution.

For this guide use explicit cmdlet names on Windows and standard short utility names on Bash/zsh. On Windows PowerShell, the following read-only inspection can show how a name resolves in your session:

```powershell
Get-Command ls
```

On Bash or zsh, use:

```sh
type ls
```

You may see an alias or a utility location. Treat the actual output as evidence, not as something that must match a tutorial. If the command is unexpectedly customized, stop before running any mutating command and use an approved, known environment. Do not change shell configuration for this exercise.

## 3. Select the correct platform and verify the workspace

### 3.1 Platform selection

| Environment | Active shell assumed in this guide | Use |
|---|---|---|
| Windows | Windows PowerShell or PowerShell running on Windows | PowerShell column |
| Linux distribution | Bash | Linux column |
| macOS | zsh | macOS column |
| Windows with previously authorized WSL | Bash within the selected Linux distribution | Linux column, after confirming the Linux location and scope |

Command Prompt (`cmd.exe`), Git Bash and other shells are not independently taught in this guide. If your approved environment differs, check its documentation or use a permitted supported shell without installing or changing settings unnecessarily.

### 3.2 Identify the shell version

In a confirmed PowerShell session:

```powershell
$PSVersionTable.PSVersion
```

In a confirmed Bash session:

```bash
bash --version
```

In a confirmed zsh session:

```zsh
zsh --version
```

The last two commands report the version of the executable invoked, not independently prove that it is your current shell. Use the known terminal profile or approved configuration to identify the active session first. In a confirmed interactive Bash or zsh session, its corresponding version variable can also be inspected using `echo "$BASH_VERSION"` or `echo "$ZSH_VERSION"`, respectively. Do not run a different shell simply to produce the expected version number. Record OS name/version from system settings and the actual shell/version separately.

### 3.3 Absolute paths, relative paths and the working directory

A **directory** (folder) organizes filesystem entries. A **path** is a reference to a location. An absolute path identifies a location from the relevant root; a relative path is interpreted using the current working directory. For this lesson, PowerShell must be in an ordinary filesystem location, not a different provider such as the registry.

Illustrative paths only — do not paste them as your actual workspace:

| OS | Example absolute path to a note |
|---|---|
| Windows | `C:\Users\learner\stage0-sandbox\note.txt` |
| Linux | `/home/learner/stage0-sandbox/note.txt` |
| macOS | `/Users/learner/stage0-sandbox/note.txt` |

Your actual user directory can differ. Inside `stage0-sandbox`, the relative path `note.txt` refers to its child file. `.` denotes the current directory; `..` ordinarily denotes the parent directory. Avoid symbolic links, junctions and unfamiliar filesystem mount points in the lab, since they can complicate path resolution and the intended safety boundary.

```text
stage0-sandbox/            <- start here
├── note.txt
└── practice/              <- enter this directory

From stage0-sandbox/: note.txt refers to the original.
From practice/:       note.txt refers to a file inside practice/ (absent here).
From practice/:       .. refers to stage0-sandbox/ in this ordinary tree.
```

After moving into the child directory, a relative reference to `note.txt` no longer points to the original. Returning to the parent restores the original working-directory context. A command can succeed in the wrong directory and still change the wrong data; checking location before writes is essential.

Windows and Unix-like paths have different conventions. Windows commonly uses drive letters and backslashes; Unix-like systems commonly use `/` from the root. `C:note.txt` is not equivalent to an absolute `C:\note.txt`. A WSL Linux home and a Windows user home are not automatically the same location. A WSL session may also expose Windows files through mounted paths. Do not assume these are authorized just because they are accessible.

Case sensitivity depends on the filesystem and configuration. Many Linux filesystems distinguish `Note.txt` from `note.txt`; common Windows and macOS configurations may not, but exceptions exist. Always use the exact spelling, including extensions.

### 3.4 Quoting and literal paths

A path containing spaces must be represented as one argument. If you have deliberately created a disposable file named `my note.txt` in the current lab folder, the following are valid reading examples:

```powershell
Get-Content -LiteralPath 'my note.txt'
```

```sh
cat 'my note.txt'
```

Single quotes here keep the text together and suppress ordinary variable expansion in these simple shell examples. In PowerShell, `-LiteralPath` additionally tells the cmdlet to treat the provided path literally rather than interpreting wildcard patterns. Quoting alone does not necessarily stop a cmdlet from interpreting a wildcard in a `-Path` value. Use exact, simple names throughout the lab; avoid wildcard characters entirely. Detailed quoting rules and wildcard expansion belong to later lessons.

### 3.5 Mandatory preflight

Before starting a lab, confirm the following:

- [ ] My device, account and intended workspace are authorized for practice.
- [ ] I am using a non-elevated session; the safe-lab guide's privilege checks have passed.
- [ ] The folder is private, local, fresh, and contains only disposable test data.
- [ ] The shell and version are known; I selected one platform column.
- [ ] I know the intended absolute workspace path and have confirmed the current location.
- [ ] Every new destination is unused, including names of hidden items; no links or unfamiliar mounts are involved.
- [ ] I understand each command and its expected effect before running it.

Use the graphical file manager to prepare a new folder in your approved user area. Open a normal shell and navigate to it using the procedure in the safe-lab guide. Terminal startup location varies; do not assume opening a terminal in a file-manager window automatically starts it in that folder. Show the current location using `Get-Location` or `pwd` and compare it to your known workspace.

Do not execute commands as a pasted batch. Run one line, inspect the output and then decide whether to continue. Stop at an unexpected path, permission error, existing destination, unknown prompt or unexpected output. Never use elevated privileges to force completion. No deletion, recursion, forced mutation, downloads, network tests or system configuration changes are needed.

## 4. Cross-platform command equivalence reference

These are the 13 operations for this overview. Commands are examples for the confirmed local filesystem location. Only execute a state-changing command after the preflight; use fresh names. The table is a reference, not a script to run from top to bottom.

| Task | Windows PowerShell | Linux (typical Bash) | macOS (typical zsh) | Effect |
|---|---|---|---|---|
| Identify shell version | `$PSVersionTable.PSVersion` | `bash --version` | `zsh --version` | Inspect version |
| Show working directory | `Get-Location` | `pwd` | `pwd` | Inspect location |
| List directory entries | `Get-ChildItem` | `ls` | `ls` | Inspect ordinary listing |
| Include hidden entries | `Get-ChildItem -Force` | `ls -a` | `ls -a` | Inspect broader listing |
| Enter named child folder | `Set-Location -LiteralPath 'practice'` | `cd practice` | `cd practice` | Change shell location |
| Move to parent | `Set-Location ..` | `cd ..` | `cd ..` | Change shell location |
| Create new folder | `New-Item -ItemType Directory -Path 'practice'` | `mkdir practice` | `mkdir practice` | Create directory |
| Create fresh empty file | `New-Item -ItemType File -Path 'empty.txt'` | `touch empty.txt` | `touch empty.txt` | Create file if absent |
| Read text file | `Get-Content -LiteralPath 'note.txt'` | `cat note.txt` | `cat note.txt` | Inspect text |
| Copy to unused filename | `Copy-Item -LiteralPath 'note.txt' -Destination 'copy.txt'` | `cp note.txt copy.txt` | `cp note.txt copy.txt` | Create copy |
| Rename/move copy to unused name | `Move-Item -LiteralPath 'copy.txt' -Destination 'renamed.txt'` | `mv copy.txt renamed.txt` | `mv copy.txt renamed.txt` | Change copy's name/location |
| File information | `Get-Item -LiteralPath 'note.txt'` | `ls -l note.txt` | `ls -l note.txt` | Inspect metadata |
| Show command help | `Get-Help Get-ChildItem` | `man ls` (if installed); GNU `ls --help` | `man ls` (if installed) | Inspect documentation |

**Important:** `Get-ChildItem -Force` is used only to inspect hidden entries in the authorized folder. It is not permission to use `-Force` on a mutation, nor does it bypass access restrictions. `touch` can update the timestamps of an existing file; it is not a harmless empty-file operation on an existing important file. Copy and move commands may overwrite an existing file or treat an existing directory as the destination container, depending on the command and options. Never rely on the default overwrite behavior. Check the entire destination name immediately before the operation; if it exists, choose a fresh workspace or a new unused name. These manual checks are appropriate for a private beginner workspace, not a concurrency-safe production guarantee.

## 5. Understand each operation before practising

### 5.1 Location and listing

`Get-Location` and `pwd` answer the question "Where am I currently working?" Neither automatically takes you to a safe directory. `Get-ChildItem` and `ls` answer a different question: "What entries are visible here?" A listing without an expected file suggests checking the directory, filename and hidden status, not attempting a privileged read.

Ordinary `ls` omits names beginning with a dot. `ls -a` includes those names and normally displays `.` and `..` too. In Windows PowerShell, `Get-ChildItem` normally omits hidden items; `-Force` includes hidden/system items where accessible. Windows hidden attributes and Unix dot-prefixed names are not identical mechanisms. A hidden file is not necessarily confidential or protected by permissions. An empty normal listing does not prove a directory is empty.

### 5.2 Navigation

`Set-Location -LiteralPath 'practice'` and `cd practice` change the shell's working location. Neither creates a directory or moves a file. Confirm the directory exists and is an ordinary child of your workspace before entering. `Set-Location ..` or `cd ..` returns to the parent in the uncomplicated tree used here. Confirm each resulting location. A failed navigation may leave you where you started; do not assume it worked.

### 5.3 Creating folders and empty files

`New-Item -ItemType Directory -Path 'practice'` and `mkdir practice` create the named directory. They do not normally make the new directory your working location. `New-Item -ItemType File -Path 'empty.txt'` and `touch empty.txt` can create an empty file when the name is absent. In Bash/zsh, `touch` is fundamentally a timestamp-changing tool that creates a file by default when it does not exist. Therefore use it only with a verified new disposable name. An empty file is still an entry with a name and metadata; it is not the same as no file.

If a new directory or file command reports a conflict, do not use a force option. Recheck the location and use a fresh unused name. Avoid overwriting any file, including a previous practice result you intend to preserve as evidence.

### 5.4 Reading text and inspecting metadata

`Get-Content -LiteralPath 'note.txt'` and `cat note.txt` display the contents of a short plain-text note. Use only the small synthetic text file provided for this exercise. Do not read binary executables or private credentials with these examples. PowerShell's text reading behavior can depend on its version and encoding defaults; `cat` writes file contents to standard output, and the terminal renders them. For a simple ASCII sentence the visible text should be the same. Differences in encoding, newline handling and terminal rendering can affect more complex examples.

`Get-Item -LiteralPath 'note.txt'` and `ls -l note.txt` provide information about an entry rather than primarily showing its contents. **Metadata** means information about a file, such as its name, size or modification time. Output layouts and timestamp formats differ across systems. A file's length in bytes is not necessarily its number of visible characters. Detailed byte representation and encoding belong to modules 02 and 10.

### 5.5 Copying versus moving

A copy creates a second file from the original. In this exercise the source is `note.txt` and the destination is a previously absent `copy.txt` in the same folder. The source must remain available after the operation. Moving the copy to `renamed.txt` changes its name in the same folder, so `copy.txt` should no longer be present; `note.txt` should remain. Moving an entry to another location can involve additional filesystem behavior, which is not needed here.

```text
Before copy       After copy         After optional rename of copy
note.txt          note.txt           note.txt
                  copy.txt           renamed.txt
```

Use `Copy-Item` or `cp` for the copy, `Move-Item` or `mv` only for the disposable copy, not the original. If any destination already exists, stop. Do not experiment to see whether your tool overwrites it. Reading both files and seeing the same text is evidence of matching displayed content; it does not establish byte-for-byte integrity or identical metadata. Checksums and stronger verification belong to module 10. A copy in the same folder is not a complete backup strategy.

### 5.6 Help and platform portability

Use local help before unfamiliar commands. PowerShell's `Get-Help Get-ChildItem` displays available help. It may show only basic information if detailed help is unavailable; consult version-appropriate official documentation rather than downloading help or changing system settings for this exercise. In a Unix-like shell, `man ls` opens a manual page when installed. The viewer commonly exits with `q`; follow its displayed controls if different. On GNU systems `ls --help` is also useful. Do not assume GNU-specific long options exist on macOS, which commonly ships BSD-derived utilities. If `man` is not available, use documentation for the installed utility; do not install tools just to pass this overview.

A help page is a description of expected behavior, not evidence that you executed a command. Record its version or environment and then verify selected operations with disposable inputs. The dedicated reference register will hold your source records. In later engineering work, portability means deliberately selecting commands and options supported on target environments, rather than assuming a script written on one developer's workstation will run everywhere.

## 6. Guided Lab A — Locate, inspect, create, copy and navigate

### 6.1 Prepare the input and predict the result

**Objective:** Perform the five mandatory operations in a controlled workspace and demonstrate that changing location changes relative-path resolution.

Using your approved file manager and plain-text editor, create a fresh private lab folder as described in section 3.5. Inside it, create `note.txt` containing exactly the visible sentence below (a final newline is acceptable):

```text
Stage 0 practice
```

Confirm its name and extension; an editor may append another extension if configured to do so. Do not use a rich-text document renamed to `.txt`. Open your approved non-elevated shell, navigate to the folder and confirm its absolute location. Verify the original file and confirm `copy.txt` and `practice` are absent, including hidden entries. If you are not in the expected workspace or a destination exists, stop before writing.

Before running the commands, write down your predictions:

| Operation | Predicted result |
|---|---|
| Show current location | My authorized workspace path |
| List entries | The disposable note is present |
| Read note | `Stage 0 practice` is displayed |
| Create directory | A new child named `practice` exists |
| Copy note | `copy.txt` exists; `note.txt` still exists |
| Enter child | The working directory is now the child |
| Return to parent | The working directory is again the workspace |

### 6.2 Windows PowerShell track

Run only if you confirmed a Windows PowerShell session. Execute one command at a time. Check the displayed location and listing; the `-Force` listing is read-only and used here to confirm unused names. Stop on any unexpected result.

```powershell
Get-Location
Get-ChildItem
Get-ChildItem -Force
Get-Content -LiteralPath 'note.txt'
```

After confirming the directory is safe and `practice` and `copy.txt` do not exist, proceed one line at a time:

```powershell
New-Item -ItemType Directory -Path 'practice'
Copy-Item -LiteralPath 'note.txt' -Destination 'copy.txt'
Get-Content -LiteralPath 'copy.txt'
Get-Content -LiteralPath 'note.txt'
```

Recheck the listing if any result is unclear. Enter the ordinary child folder you created:

```powershell
Set-Location -LiteralPath 'practice'
Get-Location
Get-ChildItem
```

Predict what a read of the relative name `note.txt` would do here. Do not create another note in the child to force the read to succeed. Return to the parent, only after confirming you are in the expected child:

```powershell
Set-Location ..
Get-Location
Get-ChildItem
```

### 6.3 Linux Bash or macOS zsh track

Run only in your confirmed Bash or zsh session. The basic utility syntax used in this exercise is shared by typical Linux and macOS environments. Do not switch shells during the lab.

```sh
pwd
ls
ls -a
cat note.txt
```

After confirming the directory is safe and `practice` and `copy.txt` do not exist, proceed one line at a time:

```sh
mkdir practice
cp note.txt copy.txt
cat copy.txt
cat note.txt
```

Enter the ordinary child folder you created:

```sh
cd practice
pwd
ls
```

Predict whether `note.txt` exists relative to this new location. Return only after confirming that the displayed location is the intended child:

```sh
cd ..
pwd
ls
```

### 6.4 Expected outcome and verification

After successfully completing either track, your ordinary directory tree should contain:

```text
<your-authorized-workspace>/
├── note.txt
├── copy.txt
└── practice/
```

The original and copy should both display `Stage 0 practice`; the child should be present; your final working directory should be the original workspace. The exact output order, formatting, modification times, permission fields and absolute path may vary. Some successful operations produce no output. Silence alone is not evidence of success; inspect the resulting filesystem state.

Record the actual result for each predicted operation. Read the original and copy, inspect their presence, and explain why the original should not have been changed by copying. Do not label equal visible text as a cryptographic integrity check. Reads may also affect some filesystem metadata, such as access time, depending on the platform. Your required observation here is that the original note remains present and its displayed content is unchanged.

If any command fails, stop at that step rather than continuing the sequence blindly. Note what was expected, inspect the location and listing, and correct only the identified issue within the authorized workspace.

## 7. Guided Lab B — Metadata, fresh empty files and controlled renaming

**Objective:** Extend the basic exercise to the remaining file-manipulation examples without touching the original. Perform this lab after successfully completing Lab A and verifying your location again. Keep the evidence of the original copy before renaming it.

Check the complete listing and confirm `empty.txt` and `renamed.txt` are absent. Confirm `copy.txt` is the disposable copy you created, not a directory or link. If any condition is not met, stop and prepare a fresh authorized workspace rather than overwriting or deleting anything.

### 7.1 Windows PowerShell

```powershell
Get-Location
Get-ChildItem -Force
Get-Item -LiteralPath 'note.txt'
```

After the preflight, run the following separately, checking each result:

```powershell
New-Item -ItemType File -Path 'empty.txt'
Get-Item -LiteralPath 'empty.txt'
Move-Item -LiteralPath 'copy.txt' -Destination 'renamed.txt'
Get-ChildItem
Get-Content -LiteralPath 'renamed.txt'
Get-Content -LiteralPath 'note.txt'
```

### 7.2 Linux Bash or macOS zsh

```sh
pwd
ls -a
ls -l note.txt
```

After the preflight, run the following separately, checking each result:

```sh
touch empty.txt
ls -l empty.txt
mv copy.txt renamed.txt
ls
cat renamed.txt
cat note.txt
```

### 7.3 Acceptance checks

The fresh file `empty.txt` should have a size of zero bytes. The old copy name should be absent after a successful rename, while the new name and original should both be present and display the expected sentence. Check with the listing and file-information commands. A zero-byte file has no content bytes, but the filesystem still stores information about the entry. Do not attempt to establish exact disk allocation here.

```text
<your-authorized-workspace>/
├── note.txt       [original retained]
├── renamed.txt    [former copy]
├── empty.txt      [fresh empty file]
└── practice/
```

Explain the difference between creating a folder, creating an empty file, copying and renaming. If you later wish to repeat the lab, use a fresh workspace or new names. Retain the original evidence; no deletion is required in this module.

## 8. Guided Lab C — Missing-file failure and safe recovery

**Objective:** Learn to diagnose an ordinary error without escalating privileges or making unnecessary changes.

Return to the authorized workspace and verify that `missing-stage0.txt` does not exist. If it does, choose a different confirmed absent test name. Your original `note.txt` must still be present. Predict the error: the requested file cannot be located in the current directory.

Windows PowerShell:

```powershell
Get-Location
Get-ChildItem -Force
Get-Content -LiteralPath 'missing-stage0.txt'
```

Linux Bash or macOS zsh:

```sh
pwd
ls -a
cat missing-stage0.txt
```

You should receive an error rather than file content. The exact wording depends on the shell, utility, locale and OS. A PowerShell error may be non-terminating; a Unix utility may return a nonzero exit status. Understanding program exit status in depth belongs to later shell lessons. For now, do not mistake an error message for a successful result or attempt to eliminate it by changing permissions.

Recover using a deliberately corrected relative path. First show your location and list the directory, then read the real note.

Windows PowerShell:

```powershell
Get-Location
Get-ChildItem
Get-Content -LiteralPath 'note.txt'
```

Linux Bash or macOS zsh:

```sh
pwd
ls
cat note.txt
```

Verify that the absent test name remains absent and that the original note still displays the expected content. A failed read should not create the missing file. The correct recovery is to use the right path, not to create a new file just to suppress the error.

Record the following in your practice notes:

| Evidence field | Your record |
|---|---|
| Operation attempted | |
| Why failure was expected | |
| Actual error (redacted) | |
| Location and listing checked | |
| Corrected operation | |
| Actual corrected output | |
| Original content unchanged? | |
| Privilege escalation or unrelated changes? | |

If you encounter an actual access-denied error instead of the expected missing-file error, stop and check the authorized boundary using the safe-lab guide. Do not treat the example as an instruction to change access controls.

## 9. Guided documentation and cross-platform reasoning

### 9.1 Investigate two commands in your own environment

Choose the listing and copying operations. Use the appropriate help interface; do not run mutation examples from documentation unless you understand and authorize them for a fresh lab.

PowerShell:

```powershell
Get-Help Get-ChildItem
Get-Help Copy-Item
```

Bash/zsh with local manual pages:

```sh
man ls
man cp
```

On a confirmed GNU system, `ls --help` and `cp --help` are alternatives. Do not assume these GNU options work on a Mac. If help opens in a viewer, exit using its documented controls (commonly `q` in a manual-page pager). If local help is absent, consult the appropriate official documentation for the installed version rather than installing anything.

For each of the two operations, record its purpose, expected input, effect on filesystem state, one relevant option, and an important limitation. Explain why the destination-name precondition matters for copying. Record the relevant documentation in `authoritative-learning-resources-and-reference-register.md` when that file is developed; keep temporary notes until then.

### 9.2 Conceptual comparison exercise

Using section 4, complete the following comparison in your own words. No second operating system is required.

| Question | Your explanation |
|---|---|
| Why might `ls` in Windows PowerShell not accept GNU-style options? | |
| How do the ordinary listing and hidden-entry listing differ on your platform? | |
| Why is `-LiteralPath` useful with exact PowerShell filenames? | |
| Why can `ls --help` be unsuitable on macOS? | |
| How can PowerShell object output differ from a Unix utility's text output? | |

You must correctly explain at least two real differences to pass the file's cross-platform objective. Do not claim to have executed another OS's commands if you only studied the reference table.

## 10. Independent practical assessment — Work without copying the lab

Select only your approved shell. Complete this exercise in another fresh authorized local folder. Use new disposable names, for example `practice-note.txt`, `note-copy.txt` and `observations/`. You may use different simple names. Before beginning, verify that the names do not exist and record your preflight checks. Use an approved editor to create the note with a new harmless sentence that you choose yourself.

Without following the guided transcript line by line, perform the following:

1. Display and verify your absolute working directory.
2. List its entries, including a check for hidden destination conflicts.
3. Read the note and record the visible text.
4. Create a new child directory using an unused name.
5. Copy the note to an unused name; verify both remain present and display the same text.
6. Enter the child, show the new location and predict how a relative filename resolves there. Return to the original workspace and confirm it.
7. Attempt to read a confirmed nonexistent test file; record the actual error and safely recover by reading the original.
8. Use local help to explain the listing and copying operations, then describe two cross-shell differences.
9. Record evidence, identify any failed prediction and explain what you would do differently next time.

You may consult documentation for command syntax, but do not copy the guided sequence. Independent work means choosing the operation yourself, understanding its inputs and consequences and verifying its result. If you need step-by-step direction to complete an operation, record the attempt as guided and repeat later using fresh names.

Do not add tasks such as deletion, recursive operations, modifying permissions, installing utilities or reading real logs. The assessment does not require exact output formatting or memorizing every parameter.

### 10.1 Evidence template

Record your answers in your existing learning notes or progress tracker; this is a template, not an additional required curriculum file. Keep real path information private and replace usernames, device names and other identifiers with neutral placeholders when sharing your evidence.

| Field | Learner record |
|---|---|
| Date and OS/version | |
| Active shell/version | |
| Workspace location (sanitized) | |
| Authorization and non-elevated checks | |
| Evidence class: live / supplied / simulated | |
| Original note text | |
| Commands executed and their actual outputs | |
| Original and copy present; displayed contents match | |
| Child navigation and return verified | |
| Missing-file error and corrected result | |
| Two command-help explanations | |
| Two platform differences explained | |
| Mistakes, remediation and retest date | |

For detailed command evidence, use this format repeatedly:

```text
Task:
Command actually executed:
Working location (sanitized):
Predicted result:
Actual output (sanitized):
State change, if any:
Verification performed:
Independent or guided:
```

Do not paste credentials, sensitive logs or unrestricted shell history into your learning records. Record results you actually observed. A supplied example can be useful for conceptual learning but is not evidence of live execution.

## 11. Common mistakes and engineering troubleshooting

| Symptom or mistake | Likely explanation | Safe corrective action |
|---|---|---|
| PowerShell rejects a Bash-style option | Different command language or an alias | Identify the shell, inspect the command and use the proper column. |
| Command not found | Wrong shell, typo or unavailable utility | Check spelling and installed help; do not install untrusted software. |
| File not found | Wrong location, filename, extension or case | Display location, list entries and correct the exact path. |
| A path with spaces is split | Missing quoting | Use a single quoted path argument in the examples provided. |
| A destination already exists | Previous run, hidden entry or naming conflict | Stop and choose a new verified-unused name. |
| Ordinary listing does not show a known hidden entry | Default visibility rules | Use the designated read-only hidden-entry command within the workspace. |
| `touch` was assumed always to create a new file | Existing files may have timestamps changed | Use `touch` only for confirmed absent disposable names. |
| A successful copy prints nothing | Some commands are silent on success | Inspect both source and destination explicitly. |
| File metadata looks different across platforms | Output layout, timestamp conventions or filesystem differences | Compare the relevant property and content, not formatting. |
| A read fails after entering a child folder | Relative path now resolves elsewhere | Check location and return to the intended folder. |
| Access denied | Permission or authorization boundary | Stop; consult the safety guide rather than escalating. |
| Prompt pasted with a command | Prompt mistaken for syntax | Enter only the command itself; retain actual variable symbols. |
| Windows and WSL home paths assumed identical | Distinct filesystem environments | Identify the active shell and exact authorized workspace before writes. |
| `man` or local help unavailable | Documentation not installed or limited environment | Use appropriate official documentation without installing tools. |

Use a simple troubleshooting loop: **observe → identify the discrepancy → form a small hypothesis → inspect safely → correct only what is necessary → verify**. For example, if a file is missing, a wrong working directory is a plausible hypothesis. Showing the location tests it without changing the file. This is preferable to repeatedly executing commands or trying elevated access.

## 12. Real-world engineering relevance and trade-offs

These commands may look elementary, but they establish habits needed for later engineering work.

| Later activity | Foundational operation used here |
|---|---|
| Python development | Locate a project, inspect a small input and distinguish working directory from source location. |
| Data engineering | Confirm that a disposable input exists, inspect filenames and avoid overwriting a dataset. |
| DevOps and SRE | Inspect an authorized environment, verify a path before a change and reproduce a failure safely. |
| Machine learning and AI | Locate experiment inputs or configuration files and verify that an expected output is separate from the original. |
| Backend and cloud engineering | Distinguish local and remote contexts and avoid applying a command to the wrong environment. |

Graphical file managers can be easier to discover and visually verify when starting. Shell commands provide precise, repeatable actions and can later support automation, but they can also act quickly on the wrong target if a path or option is mistaken. PowerShell offers rich object-oriented command output; traditional Unix tools offer a widely used text-oriented interface. Neither approach guarantees safety or portability. Select tools according to the actual environment, verify behavior, and use the least risky operation appropriate to the task.

This lab does not establish production automation competence, filesystem crash durability, access-control mastery or cross-platform scripting compatibility. Those capabilities require the later modules and their own evidence.

## 13. Knowledge assessment and mastery verification

### 13.1 Knowledge check

Answer without looking at the reference table first. Then compare with the answer guidance.

1. What is the difference between a terminal, a shell and an operating system?
2. Why can Windows Terminal display a Linux shell even though the host runs Windows?
3. What is the difference between an absolute and a relative path?
4. What changes when you enter a child directory? What does not change?
5. Why should you not assume that `ls` in PowerShell is GNU `ls`?
6. Does an ordinary listing prove that a directory contains no hidden entries? Explain.
7. Why must the destination of a copy be checked before running the command?
8. Why is `touch` unsafe as a general way to test an existing important file?
9. If a note is copied successfully and both display the same text, what has and has not been verified?
10. What is the safe response to a deliberately missing-file error?
11. How should you find help for an unfamiliar option on macOS or Windows?
12. Why do you need quotes around a filename containing spaces?

### 13.2 Answer guidance

1. The OS provides system services; the terminal is the text interaction interface; the shell interprets commands and invokes operations.
2. A terminal can host different shell sessions, including an authorized WSL Linux environment. The active shell determines command syntax.
3. An absolute path identifies a location from the appropriate root; a relative path is interpreted from the current location.
4. The shell's working location and interpretation of relative paths change. Merely navigating does not create, move or edit the files in the lab.
5. It may resolve to a PowerShell alias for `Get-ChildItem`, with different parameters and object output; actual resolution depends on the environment.
6. No. Ordinary listings can omit entries considered hidden by the relevant tool and filesystem conventions.
7. An existing destination may be overwritten or treated as a container. An unused name prevents ordinary accidental destination conflicts in this controlled lab.
8. On an existing file, it can change timestamps. It is used only for a confirmed fresh disposable filename here.
9. Presence of both names and equal displayed text are observed. Byte-for-byte equality, identical metadata, durability and complete backup protection are not established.
10. Verify the current location and filename, then read the correct disposable file without changing permissions or creating the absent file.
11. Use the installed command's manual or help system, or consult official documentation appropriate to the actual version. GNU-only flags are not automatically portable.
12. Quoting keeps the space-containing path together as a single argument in these examples. PowerShell's `-LiteralPath` also avoids wildcard interpretation.

The knowledge check supports diagnosis and remediation; it introduces no replacement numerical threshold for the roadmap's overview assessment. Correct all misconceptions affecting the required operations and safety before marking the corresponding competency passed.

### 13.3 Mandatory completion gate

The roadmap requires five independently demonstrated operations, a verified original and copy, safe missing-file recovery, and an explanation of at least two cross-shell differences. Use the following checklist. All required conditions must be satisfied; a high score on theory does not compensate for unsafe or unperformed practice.

| Required condition | Evidence | Status |
|---|---|---|
| Safety prerequisite | Authorized, fresh local workspace; non-elevated session; disposable data; no prohibited operations | Not assessed |
| Operation 1 — Show location | Correct actual absolute path confirmed before writes | Not assessed |
| Operation 2 — List | Correct listing; hidden-entry/destination checks performed | Not assessed |
| Operation 3 — Read | Original note's expected displayed content observed | Not assessed |
| Operation 4 — Create directory | New child with verified unused name; existence confirmed | Not assessed |
| Operation 5 — Copy | New copy created using unused name; original retained | Not assessed |
| Original and copy | Both present and displayed text matches; no unsupported integrity claim | Not assessed |
| Navigation | Entered expected child and returned; relative-path explanation correct | Not assessed |
| Missing-file recovery | Recorded actual error and successful corrected read; no privilege escalation | Not assessed |
| Help and comparison | Two commands investigated using appropriate help; at least two cross-shell differences correctly explained | Not assessed |
| Evidence quality | Observations distinguished from predictions and simulations; sensitive details redacted | Not assessed |

Use the module's existing mastery scale: 0 = unable to explain or perform; 1 = guided performance; 2 = independent performance with explanation. The five core operations and other required competencies must be independently demonstrated (score 2); safety is a separate mandatory pass/fail gate. Record actual results in `progress-tracker-and-mastery-checklist.md` when available. The supplemental metadata/empty-file/rename exercise is intended practice for the reference table and does not replace the five required core operations.

### 13.4 Remediation and retesting

If an operation fails, identify whether the cause is conceptual misunderstanding, a wrong path, a shell mismatch, unavailable tooling, or an authorization/access limitation. Re-read the relevant explanation, repeat the operation with a safe guided example, and then perform a fresh independent variant. Do not repeat the same writes against already used destinations. If a safety check fails, stop hands-on work until the boundary is restored and the safety prerequisite is passed again. If the environment does not permit live practice, record the blocker and arrange approved access; do not mark simulated evidence as independent live mastery.

## 14. Next learning action

After completing this file and recording your evidence, continue to `module-dependency-and-study-order.md` (Session D). There you will map prerequisites and determine the appropriate order for the remaining Stage 0 modules. Keep the command equivalence table as a reference, not a memorization exercise. Revisit these commands in modules 10 and 11 and during `02-Linux_Fundamentals/`, where deeper filesystem and shell topics are taught.

Passing this guide establishes the specified introductory command-use capability on your chosen platform. It does not certify the entire overview, all three operating systems or Stage 0. Complete the remaining overview artifacts and gates before progressing to `01-Computer-Systems-and-Digital-Literacy/`.
