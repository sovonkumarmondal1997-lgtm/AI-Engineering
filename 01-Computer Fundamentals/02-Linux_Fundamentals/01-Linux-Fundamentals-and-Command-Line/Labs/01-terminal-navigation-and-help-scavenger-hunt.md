# Lab 01 — Terminal Navigation and Help Scavenger Hunt

> Module: Linux Fundamentals and Command Line · Stage: Linux Fundamentals · Discipline: Computer Fundamentals  
> Lab ID: L01 · Guided → independent → evidence review  
> Suggested active time: 75–110 minutes guided, 40–60 minutes independent, 15–25 minutes review. These are estimates, not time limits for mastery.

## 1. Mission and engineering context

You have joined an engineering team and received access to an unfamiliar Linux development environment. A teammate says a synthetic input file exists in the workspace, but their command works only from one directory. Before running any training, build or data-processing job, you must identify the environment, find the file without changing it, explain how your commands resolve, and verify options from the relevant documentation. You must also diagnose a failed directory change without making the situation worse.

The goal is **independent, documentation-driven command-line problem solving**, not memorizing a long list of options. A successful engineer can establish where they are, determine which command will run, predict its effect, and check the observed outcome before performing any write. This is useful in repository onboarding, CI runner diagnosis, ML dataset discovery and remote-host triage. No real repository, model, API, account, remote machine or cloud resource is needed here.

By the end you should be able to:

- distinguish the terminal, shell, user-space executable and kernel;
- establish a safe normal-user laboratory and record a redacted environment inventory;
- navigate with absolute and relative paths and establish the physical working directory;
- inspect directory contents, including hidden and whitespace-containing names;
- distinguish shell builtins from external programs and select the correct help source;
- interpret command synopsis, options, operands and documented exit meanings;
- record predictions, capture immediate statuses and explain mismatches;
- independently locate a differently named fixture and reproduce your result without the guided steps;
- produce a three-command reference card, a reproducible trace, and safe cleanup evidence.

## 2. Prerequisites and curriculum links

Complete the following lessons before attempting the independent part. If an earlier concept is unclear, return to its owning lesson rather than guessing an option.

| Lesson | Skill you will apply |
|---|---|
| [01 — Linux distributions, kernel, user space and shell](../SC01-Linux-Architecture-Environment-and-Command-Basics/01-linux-distributions-kernel-user-space-and-shell.md) | Identify operating environment and execution layers |
| [02 — Linux lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admission, normal user, isolation and recovery |
| [03 — Terminal, shell, console and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Identify interactive context |
| [04 — Syntax, options, arguments and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Predict and capture result |
| [05 — Help, man, Info, apropos and whatis](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Select and interpret documentation |
| [06 — Identity and OS inventory](../SC01-Linux-Architecture-Environment-and-Command-Basics/06-whoami-id-hostname-uname-and-os-release.md) | Distinguish identity, kernel and distribution |
| [07 — pwd, ls and cd](../SC02-Filesystem-Navigation-and-Safe-File-Operations/07-pwd-ls-cd-and-directory-navigation.md) | Navigate and inspect |
| [08 — Absolute and relative paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/08-absolute-relative-paths-dot-dot-and-home.md) | Resolve operands from different working directories |

The setup recipe uses `mktemp`, `mkdir`, `printf`, quoting, command substitution, redirection and short-circuit checks. At this stage use those exact supervised setup commands; deeper mechanisms belong to lessons 09, 15, 17, 19, 24 and 28. Do not attempt arbitrary file modifications. Command-resolution discovery is previewed here, with deeper PATH and resolution work in [lesson 13](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md). The next lab owns copying, renaming, linking and collision tests. This lab does not require those operations other than creation of synthetic fixtures and explicit cleanup.

## 3. Tools, environment and admission

Use an existing approved Ubuntu LTS VM, WSL 2 Linux home, native Linux environment or normal-user Linux container with no host-mounted data. The reference command dialect is Bash with GNU Coreutils. A terminal is useful; a noninteractive approved environment can complete navigation and textual help but not demonstrate pager interaction. No GPU, network service, package install or paid compute is required. Allow a few megabytes for fixture files and sanitized notes; the synthetic input contents total only a few dozen bytes.

| Required or optional | Tool | Admission check |
|---|---|---|
| Required | Bash, `cd`, `pwd`, `type`, `help`, `command`, `printf`, `true`, `false` | Verify Bash and builtin resolution |
| Required | GNU `ls`, `id`, `uname`, `tty`, `mktemp`, `mkdir`, `cat`, `rm`, `rmdir` | Verify trusted installed commands |
| Optional | `man`, `apropos`, `whatis`, `info`, pager | Discover locally; record missing tools or topics |
| Optional | `apt-cache` on Debian/Ubuntu | Read-only package discovery; no updates or installs |
| Recommended | Trusted local notes or paper | Record evidence outside disposable lab |

Open a new dedicated Bash session using `HISTFILE=/dev/null bash --noprofile --norc` from the approved environment. Do not run a downloaded script. The new shell skips normal Bash startup files, but may inherit environment values; it is not a sandbox. If unexpected command definitions, aliases, or search paths are present, stop and obtain a clean approved environment. Do not repair system settings. All command blocks below are for this one dedicated session unless specifically marked independent. Execute each line, inspect the result and stop on unexpected failure. Do not type the expected output as a command.

### Admission activity A — establish context

```bash
id -u
uname -srm
printf 'Bash=%s\n' "$BASH_VERSION"
pwd -P
```

**Documented expected:** a nonzero numeric effective user ID, a Linux kernel report, a nonempty Bash version, and an absolute physical directory. Values differ between hosts. Record kernel and machine architecture separately from the distribution; do not infer host identity from a guest kernel. Verify distribution metadata locally from the authorized OS release file (`/etc/os-release` if available). Do not copy the entire output of `id`, the hostname, absolute home path or machine identity into shared notes.

**Mandatory stop conditions:** root (effective UID 0); unclear ownership; unauthorized host/share; an untrusted shell environment; missing required utilities; unverified `$HOME`; or inability to recover. Confirm in the environment's approved setup that `$HOME` is the authorized Linux home, not a symlink, host mount or shared path, and that no untrusted writer has access to this workspace. Inspect `printf '%s\n' "$HOME"` privately and check `cd`/`pwd -P` in a child shell if needed, without modifying files. If you cannot establish this, stop rather than improvise. The environment boundary and authorization matter more than whether a path happens to begin with `/home`.

```bash
type cd pwd type help command printf true false
type ls id uname tty mktemp mkdir cat rm rmdir
command ls --version
```

Read the classifications. Builtins normally resolve as shell builtins; the external utilities should resolve to approved system executable paths. Verify each name, not just the aggregate return status. `command ls` bypasses shell functions and the ordinary alias expansion of `ls` in this position, but still uses the search path; it is not a security check on the binary. If a required name is missing, aliased unexpectedly, or resolves to an unapproved implementation, do not proceed. For GNU `ls`, record the version header. Other implementations may support different flags; adapt only with verified documentation, or record the lab as pending.

Before writing, turn off directory-search overrides and set predictable language conventions in this dedicated shell only:

```bash
unset CDPATH
export LC_ALL=C
umask 077
```

These are supervised environment-local settings. `CDPATH` can alter relative directory selection; `LC_ALL=C` makes messages and ordering more reproducible but does not make metadata identical; `umask 077` limits ordinary creation permissions. Do not add them to real startup files. The startup invocation directs history to `/dev/null` for the dedicated session. Verify that this session does not persist history to a real file; record only sanitized notes, never secrets. Do not change a real history file. Use a normal interactive Bash with errexit disabled for the deliberate failure tests; if the environment forces other options, stop and obtain an approved lab shell.

### Register before practice

Create this entry in your private lab notebook. Use `<LAB>` in written evidence to represent the physical workspace path, never as a literal terminal argument.

| Field | Your entry |
|---|---|
| Lab ID / linked lessons | L01 / 01–08 |
| Date and environment category | |
| Distribution, kernel, architecture, Bash and utility versions | |
| Normal-user and authorization confirmation | |
| Isolation, storage and rollback plan | |
| Tool / manual availability | |
| Predicted outcomes and negative tests | |
| Observed results and statuses | |
| Redacted evidence location | |
| Guided / independent / optional documentation status | |
| Cleanup outcome / unresolved issue | |

## 4. Safety contract

This is a read-mostly lab. Directory inspection and help requests are class A read-only actions; creation of the private fixture and its explicitly scoped cleanup are class B controlled changes. No class C/D system changes are permitted. A dedicated directory is not a security boundary against other processes with the same privileges.

Before every write, verify the exact target, authorized parent, absence of unexpected symlinks, no overwrite, bounded size and reversibility. Only use the new lab directory. Do not use `sudo`, recursive deletion, arbitrary wildcard removal, changes to permissions on existing files, package installation, manual database rebuilds, live dataset access, host mounting, untrusted shell code or searches across `/`. Only inspect the approved OS metadata and installed help in addition to lab fixtures; never inspect unrelated data files. Do not try examples from documentation if they exceed this contract. If a failed navigation occurs, do not continue with a write. Stop, record the immediate status, verify the physical directory, and recover through the known lab path.

If an actual result is surprising, do not edit the result to look like the expected output. Record the discrepancy and explain it. If the environment is compromised or the directory contents are no longer predictable, preserve evidence and ask the lab owner; do not attempt a broad cleanup.

## 5. Guided setup — a fresh private workspace

This is the one guided fixture, not the independent fixture. Run the following **only after admission**. The first line obtains a unique directory and changes into it only if creation succeeded. Do not reuse a value of `lab` from an earlier session.

```bash
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Check success and privately confirm that `pwd -P` equals the new path and remains beneath the authorized physical home. If creation or navigation fails, stop. If a new directory was created but navigation failed, do not initialize anything; record the exact new path for safe manual recovery. Continue only when the location is correct. `mktemp -d` creates the directory, not just a proposed name. Quoting keeps the path one argument. `&&` means the next command runs only on success. The command substitution stores the printed path; it does not contain shell code to run again.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt
```

Each `>` targets a new file in the private workspace; it would truncate an existing file, so do not rerun in the same fixture. `&&` prevents later writes after a failure. Stop if any command fails. The required state is:

```text
<LAB>/
├── input/
│   ├── sample.txt       (alpha, beta, gamma on separate lines)
│   ├── with space.txt   (one)
│   ├── .hidden          (hidden)
│   └── -note.txt        (dash)
├── output/              (empty)
└── logs/                (empty)
```

All four files end with a newline. They are synthetic text files; no unknown binary input should be sent to a terminal. Confirm the structure with the next inspection, and record the creation outcome. The private directory and files are disposable; no personal data needs a backup. If a write fails partway, retain only the named created resources for inspection and use the partial-setup recovery rules in section 12.

## 6. Guided activity B — identify the execution layers

Draw this conceptual diagram in your own words. It is a model, not a process trace.

```text
Keyboard / terminal emulator
        ↕  (TTY or pseudoterminal if interactive)
Bash shell (user space: parses input and resolves commands)
        ├── builtin cd: changes this shell's working directory
        └── external ls: requests directory information via system interfaces
                             ↕
                          Linux kernel
                             ↕
                       filesystem / devices
```

The distribution supplies user-space programs and the kernel environment; the shell is not the kernel. A process can run without a terminal. A terminal session is not identical to a shell process. The shell's current directory is process state, so changing it in a child shell cannot change its parent.

Predict whether your lab has a terminal, then run:

```bash
tty
rc=$?
printf 'tty status=%s\n' "$rc"
```

**Documented expected:** GNU `tty` reports its standard-input terminal device and status 0 if standard input is a terminal. If not, it reports that it is not a tty and typically returns 1. Other errors are possible. Do not publish the actual device number. In the register write `terminal attached: yes/no`, the observed status and whether pager interaction is feasible.

```bash
pwd -P
( cd -- input && pwd -P )
pwd -P
```

The parentheses execute the enclosed commands in a subshell environment. **Documented expected**, redacted: `<LAB>`, `<LAB>/input`, `<LAB>`. No persistent directory change in the parent. Contrast this with a direct `cd` in activity C. This one experiment previews subshells without requiring scripting knowledge.

## 7. Guided activity C — navigation, listing and path reasoning

### C1. Read before moving

Predict which names will be visible and which option will reveal hidden entries. Start at `<LAB>` and run:

```bash
pwd -P
ls -1 -- .
ls -1 -- input
ls -1A -- input
ls -ld -- input
ls -l -- input/sample.txt
```

**Documented expected:** the root listing contains `input`, `logs`, `output`. The ordinary input listing contains three visible files; `-A` adds `.hidden` but omits the special entries `.` and `..`. `-d` describes the directory operand itself rather than listing its contents. The long format provides metadata for the file; permissions, ownership, size and timestamps are distinct fields. The size of `sample.txt` is 17 bytes (6 + 5 + 6, counting the newline at the end of each record). Do not expect a specific owner, timestamp, block count, quote style or display order. Compare entry membership, not a screenshot layout. `ls` output is for human inspection here, not a general filename parser for scripts.

In `ls -l -- input/sample.txt`, identify the command name, short option, end-of-options delimiter and single operand. `--` is not a filename and is supported by GNU `ls`; do not assume that every program supports it. With no operand, the default listing is the current directory. The physical root is private; these commands do not read file contents.

### C2. Locate the same sample from two directories

From the lab root:

```bash
ls -l -- input/sample.txt
cat -- input/sample.txt
printf 'absolute=%s\n' "$lab/input/sample.txt"
```

**Documented expected:** metadata for the file, then three lines `alpha`, `beta`, `gamma`, then its absolute path. The absolute path should be redacted in notes to `<LAB>/input/sample.txt`. `cat` is a supervised content-check tool for these known text fixtures only.

Now enter the input directory. Check the new location before running subsequent commands.

```bash
cd -- input && pwd -P
```

```bash
ls -l -- ./sample.txt
cat -- ./sample.txt
cat -- "$lab/input/sample.txt"
ls -l -- 'with space.txt'
ls -l -- ./-note.txt
```

Both reads must display the same three lines. `./sample.txt` is interpreted relative to the new working directory. The absolute spelling does not depend on it. A quoted name containing spaces remains one operand. `./-note.txt` begins with `.` rather than `-`, and the `--` separately terminates options. A leading dot in `.hidden` makes it hidden by naming convention; it does not encrypt or authorize access.

Use `..` to reach a sibling directory, then return:

```bash
cd -- ../output && pwd -P
ls -1A -- .
cd -- .. && pwd -P
```

**Documented expected:** physical path `<LAB>/output`, no entries, then `<LAB>`. `.` means current directory and `..` the parent in this simple nonsymlinked tree. In a general tree, logical and physical paths may differ. This lab intentionally avoids following or creating links; Lab 02 treats that complexity. Never climb an unknown tree to find personal or system files.

Record the following trace with your observed results, including actual status captured immediately after each selected `cd` when repeating the trace. `pwd` after a successful `cd` shows location but its status is not the earlier `cd` status; do not confuse them. For each row predict the result before executing the repeated step.

| Step | Starting physical location | Intended operand | Expected destination | Actual location/status |
|---|---|---|---|---|
| 1 | `<LAB>` | `input` | `<LAB>/input` | |
| 2 | `<LAB>/input` | `../output` | `<LAB>/output` | |
| 3 | `<LAB>/output` | `..` | `<LAB>` | |

To capture the status of a directory change itself, use the pattern `cd -- input; rc=$?; printf 'cd status=%s\n' "$rc"` from `<LAB>`. If successful, inspect `pwd -P`, then return to `<LAB>` with a checked `cd -- "$lab"`. A later command can replace `$?`, so store it immediately.

## 8. Guided activity D — documentation and command discovery

### D1. Choose the correct source

```bash
type cd pwd ls
command -v cd
command -v ls
help cd
help pwd
command ls --help
```

**Documented expected:** `cd` and normally `pwd` are Bash builtins, whereas `ls` is an external executable in this clean environment. `command -v` reports how the name is found; it is not necessarily an absolute filename (a builtin may appear as its name). `type` offers a more descriptive classification; after a prior execution, Bash may describe an external command as hashed and show the cached executable path. That is still external command resolution. `help cd` describes Bash's implementation. `ls --help` describes the installed GNU utility. Read only enough to identify synopsis, directory operands, `-a`, `-A`, `-d`, `-l` and exit-status meanings. The options shown by a documentation source do not automatically become safe in your task. Use the exact installed utility's version when interpreting them.

A synopsis such as `ls [OPTION]... [FILE]...` uses notation: brackets mean optional items, ellipses indicate repetition; do not type those metacharacters as a literal invocation. Builtin `cd` and an external utility may use different conventions, and `help` is not the appropriate documentation command for every external program.

### D2. Scavenger hunt — manual pages and search

Check the documentation tools individually first. Capture each status as described below; a missing command is an availability result, not a reason to attempt installation.

```bash
command -v man
rc=$?; printf 'man discovery=%s\n' "$rc"
command -v apropos
rc=$?; printf 'apropos discovery=%s\n' "$rc"
command -v whatis
rc=$?; printf 'whatis discovery=%s\n' "$rc"
command -v info
rc=$?; printf 'info discovery=%s\n' "$rc"
```

Run each following command only if its tool is installed and the relevant manual is available. These are separate interactive commands, not one batch. Quit a pager before running another command. In the usual `less` pager, press `/`, type a search term such as `EXIT STATUS`, press Enter, and use `n` for the next match; press `q` to quit. Other pagers differ. If documentation prints directly, there is no pager to quit; do not type `q` into the shell. If using a screen reader or a noninteractive terminal, use approved plain-text/local help or the online manual instead and record interactive practice as pending.

```bash
man 1 ls
```

Find the NAME, SYNOPSIS, DESCRIPTION, relevant option descriptions and EXIT STATUS if present. Section 1 concerns user commands; section 2 covers system calls, section 3 library calls, section 5 file formats, and section 8 system administration commands. A page section is not a program version. `man 1 ls` requests the user-command page rather than guessing the section. After quitting, capture its status immediately. A manual-viewer status describes the viewer's operation, not the documented command's status.

```bash
whatis ls
```

Look for a concise description and section. Capture status after it finishes. This gives a starting point, not a full usage contract.

```bash
apropos 'directory'
```

Locate a relevant entry, such as a directory-listing or navigation-related utility, and explain why its short description matches. Do not execute a result merely because its name appeared. The result set depends on installed pages and index state. If there are many results, read a small subset or use the more specific local documentation search syntax; do not rebuild the database.

GNU Info is a separate linked documentation system, not another spelling of `man`:

```bash
info --where coreutils
```

A printed documentation pathname may indicate a local manual. Check both the output and status: an empty location, missing topic or unexpected target does not establish the requested manual is accessible, even if a status is zero. If present and approved, open it:

```bash
info coreutils
```

In standalone GNU Info, use the menu to reach directory listing, use `s` to search for a term, `u` to move to a parent node where available, and `q` to quit. Keybindings can differ in other readers. Record the manual title and node, not merely the fact that a browser opened. Do not choose an unknown external program from a menu. If the manual is unavailable, record that exact limitation.

### D3. Missing manual or index fallback

A missing `man` executable, missing page and missing search-index entry are three different states. A program may be installed even though its manual is absent. Conversely a manual can remain installed without a runnable executable. Do not infer availability from documentation alone.

If installed, `man --version` or `info --version` identifies the reader, not the documented utility. On Debian/Ubuntu only, if `apt-cache` is available, `apt-cache policy man-db info coreutils` is a read-only package catalog query; record the installed/candidate status locally, noting that cache information can be stale. Do not run update, installation or indexing commands in this lab.

Use these functional documentation links when local manuals are unavailable:

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) — builtin commands and exit status.
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/) — directory listing, working directory and file-copying documentation.
- [Debian man-db manual](https://manpages.debian.org/trixie/man-db/man.1.en.html) — sections, searching, pager and viewer statuses.
- [GNU Info user manual](https://www.gnu.org/software/texinfo/manual/info-stnd/html_node/index.html) — node navigation and reader invocation.

If official web documentation is unavailable, use version-matched local help and record the unverified part. Do not follow installation examples. If an online manual is for a different version, mark the mismatch and use the installed help to validate the selected option. A documented fallback is useful evidence of reasoning; it is not live evidence of interactive man/Info or search-index use.

### D4. Build a three-command reference card

Save a redacted card in the private notebook outside the disposable fixture. The three commands are **`cd`, `ls`, `cp`**. For `cp`, research only; do not copy or overwrite anything in Lab 01. Its execution belongs to Lab 02. After verifying its resolution with `type cp`, obtain its installed version and help (GNU `cp --version` and `cp --help`) if the command is available; otherwise use documentation and mark the live portion pending.

| Command | Provider / version | Synopsis in your own words | One safe option and effect | Exit-status caveat | Source (local command or URL, section, access date) |
|---|---|---|---|---|---|
| `cd` | | | | | |
| `ls` | | | | | |
| `cp` | | | | | |

For example, a source location is the name of a manual and its option section, not a copied page of text. Write short paraphrases. Record exactly where a particular option was found, and how you would check it against the installed implementation. This is learner-generated documentation evidence, not a research bibliography. Add one sentence explaining why copying belongs in a controlled subsequent lab.

## 9. Guided activity E — predicted failures and recovery

You are at `<LAB>`. Check that there is no directory named `missing-l01` and no file named `input/missing-l01.txt` in the known fixture listing. Do not create them. Predict results before running the tests. No writes follow a failed command.

### E1. Failed navigation

```bash
pwd -P
before=$(pwd -P)
cd -- missing-l01
rc=$?
printf 'failed-cd=%s\n' "$rc"
pwd -P
[ "$(pwd -P)" = "$before" ]
rc=$?; printf 'same-directory=%s\n' "$rc"
```

**Documented expected:** nonzero failed-`cd` status (usually 1 in Bash), diagnostic, unchanged physical directory, and `same-directory=0`. The bracket check is a supervised equality test: status 0 means the two strings match. The error message may differ. If `cd` unexpectedly succeeds, stop because the fixture assumptions are wrong. Recover by inspecting the known directory, not by creating a guessed path. This experiment demonstrates why a failed directory change followed by an unchecked write is dangerous.

### E2. Missing operand and ordinary Boolean statuses

```bash
ls -- input/missing-l01.txt
rc=$?; printf 'missing-file=%s\n' "$rc"
true
rc=$?; printf 'true=%s\n' "$rc"
false
rc=$?; printf 'false=%s\n' "$rc"
```

**Documented expected:** GNU `ls` returns 2 for a serious error such as a missing command-line operand; `true=0`, `false=1`. The missing file must remain absent. A different implementation may document a different nonzero code. `false` is not a broken program; its purpose is to return an unsuccessful status. Distinguish a command's status from the truth of an engineering claim. `ls` status 0 on a file only proves it was successfully listed, not that the file contains the expected data.

### E3. Command discovery failure without executing an unknown name

```bash
command -v linux_cli_l01_missing_command_78429
rc=$?; printf 'unknown-name-discovery=%s\n' "$rc"
```

**Documented expected:** nonzero status and no resolved name. If it resolves, do not execute it; report the name collision and investigate the approved environment. Do not run a guessed nonexistent command just to provoke a 127 status. Bash's command-not-found status 127 describes attempted execution, not necessarily discovery via `command -v`. A command found but not executable conventionally yields 126 on attempted execution. These meanings belong to Bash's execution contract; do not generalize them to all programs.

For the negative-test record, complete this table from your own observations. Status capture must immediately follow the command under examination, not `pwd`, `echo` or another command.

| Operation | Prediction | Actual status and redacted diagnostic | State check | Interpretation |
|---|---|---|---|---|
| Missing directory | | | | |
| Missing file | | | | |
| `true` / `false` | | | | |
| Missing command discovery | | | | |
| Unavailable manual or index (if applicable) | | | | |

## 10. Independent scavenger hunt — no solution supplied

Do this only after guided success. Start a **fresh admitted shell and a different private workspace**, following the admission and unique-directory creation recipe in sections 3–5. You must not reuse guided `lab`, notes containing exact commands, or previous output. Obtain an independent synthetic fixture from a mentor, or prepare the small fixture using a trusted editor or supervised creation recipe. Preparation is not the assessed navigation. Use these fixture requirements rather than a prewritten solution:

```text
<INDEPENDENT_LAB>/
├── datasets/
│   └── batch two/
│       ├── renamed-observation.txt  (two different synthetic lines)
│       ├── .marker                 (one synthetic line)
│       └── -label.txt              (one synthetic line)
├── reports/                        (empty)
└── logs/                           (empty)
```

Choose new harmless text values and record their exact expected contents before exploration. A mentor may change the target name and nest depth within the authorized fixture, recording the answer separately. If working alone, write down the intended manifest before setup, then close it and reopen only during verification. Do not use external files or a guessed recursive search; inspect the known small tree. Do not create links, change permissions, copy data or rename files as part of the assessed navigation. Before any fixture creation confirm the new physical workspace and authorized targets; use the same no-overwrite and explicit cleanup principles as the guided setup.

**Task I1 — establish context:** identify the execution layers, confirm normal-user admission, list required tool providers and versions, and classify two builtins and one external command. Explain why the parent location is unaffected by a child-only directory change.

**Task I2 — locate the renamed fixture:** from the root, discover the target by directory inspection. Record the physical directory before and after each move. Show two distinct starting directories and two correct relative operands reaching the same file; show an absolute operand and verify the actual synthetic contents. Demonstrate inspection of the hidden and leading-hyphen entries without altering them.

**Task I3 — find a new option from documentation:** select a safe listing or directory-inspection requirement not already demonstrated (for example, inspect metadata for directory entries with a particular display requirement set by your mentor). Consult the installed manual or help and record its source section, syntax and a prediction. Use only read-only options and known fixture paths. Do not guess the flag. Explain the option versus operand boundary. Complete the three-command reference card independently, including the research-only copying option.

**Task I4 — recover from failure:** choose a nonexistent name inside the fixture, predict the result, attempt a read-only navigation or listing, capture status immediately, prove the current directory or fixture state did not change, and continue from a verified location. Demonstrate a missing command lookup without executing it. Record the manual/index availability distinction and the appropriate fallback if applicable.

**Task I5 — verify and defend:** compare the observed manifest and exact text with the predeclared fixture specification, confirm empty output directories, explain your selected options without the guide, and reproduce one navigation trace starting from a different known directory. Save sanitized evidence, then explicitly clean up only the independently created resources using section 12 principles. No complete command sequence or assessment solution is supplied. If you need a hint, ask for a conceptual hint, attempt the task, then request review of your own evidence.

## 11. Technical reasoning and troubleshooting

Answer in your own words before reviewing the guided examples again:

1. Why does the same relative operand sometimes locate a file and sometimes fail?
2. Why can `cd` modify the shell's current directory while a child process cannot change the parent's directory?
3. What distinguishes `pwd -P` from a prompt showing an apparent directory?
4. Why might a file with a leading dot be absent from a normal directory listing but still be readable?
5. What is the difference between discovering an executable and proving that its arguments are valid?
6. Why can `man 1 ls` fail when GNU `ls` runs normally? What additional state affects `apropos`?
7. Why is `$?` captured immediately? Why does a success status not prove correct output?
8. How would you distinguish a typo from a wrong working directory without performing a write?
9. Why does quoting a pathname not establish permission or authorization to inspect it?
10. What evidence distinguishes reading a web manual from successfully navigating an installed pager?

| Symptom | Possible cause | Safe diagnostic / recovery |
|---|---|---|
| Prompt shows unexpected location | Shell state changed or prompt is abbreviated | Inspect `pwd -P`; compare with admitted lab path; stop writes |
| `cd` reports failure | Missing component, not a directory, permissions | Record immediate status; inspect known parent from verified directory; no escalation |
| File visible from one location only | Relative operand depends on working directory | Establish start directory; derive relative spelling or use known authorized absolute path |
| Two apparent filenames from one operand | Unquoted whitespace or display formatting | Quote the known name; inspect listing and exact operand; do not guess by splitting output |
| Hidden file absent | Default listing omits dot names | Consult listing options and check `-A` or documented equivalent |
| Option rejected | Wrong program/provider/version | Use `type`, `command -v`, installed help and version; do not randomly try flags |
| No manual page or index entry | Reader, documentation package or index absent | Check command and topic separately; document local package state and fallback |
| Pager seems stuck | Still in viewer, not at shell | Use documented quit key; if approved foreground viewer does not respond, interrupt only your own viewer; stop if unsure |
| Unexpected zero status | Later command replaced `$?`, or success with wrong data | Reproduce minimally, capture immediately, compare independent expected state |
| Permission denied | Incorrect authority or path | Stop; verify authorization and owner; do not use `sudo` or modify permissions |
| Unexpected extra file | Fixture compromised or setup reused | Stop, preserve evidence, do not delete unknown files |

## 12. Evidence verification, cleanup and recovery

### Verify before cleanup

For the guided fixture, return to the known root only after checking `lab` privately against the admitted path. Inspect each directory and all four known synthetic files. Compare the exact text and newline termination with the initial fixture specification (a local text editor or later comparison tools may assist; do not create replacement input files). Check the metadata sizes: 17, 4, 7, and 5 bytes respectively for sample, space, hidden and dash files. Verify the known directory set and that `output` and `logs` contain no entries. A listing and content check together are stronger than status alone. Do not claim byte-level verification from a visually similar display alone; if a byte-comparison utility is already understood, use it against an independently prepared expected value, otherwise record the scope of manual inspection. The independent fixture uses its own expected manifest and content values, not these guided values.

```bash
cd -- "$lab" && pwd -P
```

Only after the location is correct:

```bash
ls -1A -- .
ls -1A -- input
ls -lA -- input
ls -1A -- output
ls -1A -- logs
cat -- input/sample.txt
cat -- 'input/with space.txt'
cat -- input/.hidden
cat -- input/-note.txt
```

Retain sanitized notes in the notebook, including actual statuses and relevant expected/actual comparisons. Do not publish actual home, username, hostname, device number, complete PATH/environment, history, raw logs or secrets. Label each entry **documented expected**, **illustrative**, **simulated**, or **observed (learner lab)**. Authoring tests do not count as your observations.

### Cleanup guided fixture only

Confirm the root path, regular-file types, no unexpected symlinks, and the exact directory manifest above. These are the files created in section 5, not unrelated originals. If any item is unexpected, stop rather than attempt deletion. Do not remove anything before preserving the sanitized evidence. Use this command only from the verified guided root:

```bash
rm -i -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
```

This removes the four named synthetic files and prompts for each. Read each prompt and approve only the expected item, one at a time; decline anything unexpected. `rm -i` is not a guarantee of correct target selection and a declined prompt may still leave a success status. Inspect the remaining state. Only when all three directories are empty, run:

```bash
rmdir -- input output logs
```

`rmdir` refuses nonempty directories. Check all results and inspect the lab root; it must be empty before proceeding. Return to the approved home and verify the location before removing the empty root. Inspect `lab` again; never substitute a guessed path.

```bash
cd -- "$HOME" && pwd -P
```

Only if back in the approved home and `lab` still identifies the exact empty directory you created:

```bash
rmdir -- "$lab"
rc=$?; printf 'lab-removal=%s\n' "$rc"
```

Expected status 0; verify the directory no longer exists with a read-only existence check (`[ ! -e "$lab" ]`, a supervised test) only after successful removal. If anything remains, document the exact remaining known resources; do not recursively delete. If you had declined a prompt, remove only the explicitly approved remaining synthetic item after rechecking its type/path. If setup had failed partially, compare the actual manifest against the creation sequence, remove only the confirmed created files one at a time, remove only empty created directories, and retain unknown resources for the lab owner. If the location or identity is lost, do not attempt cleanup based on a remembered pattern; use the recorded path or revert a disposable VM snapshot with authorization. Snapshot reversal may remove other changes, so confirm scope first. For the independent workspace, derive your own exact cleanup list from its manifest; never reuse this guided list blindly. Exit only the dedicated shell when finished.

### Evidence record template (repeat per activity)

| Field | Entry |
|---|---|
| Activity / guided or independent | |
| Command as actually entered (paths redacted) | |
| Starting and final physical directory | |
| Source / provider / version | |
| Expected result and predicted status | |
| Observed output summary and immediate status | |
| Independent state/content check | |
| Interpretation, correction and retest | |
| Evidence classification / unresolved limitations | |

## 13. Acceptance criteria and mastery gates

The following is a lab-level assessment, not the full module mastery assessment. Score only evidenced work. A mentor or self-review can use the rubric; no credit for copying expected output. A correct explanation is necessary even if a command succeeded.

| Criterion | Evidence required | Points |
|---|---|---:|
| Admission and execution-layer reasoning | Redacted inventory, normal-user check, terminal/shell/kernel diagram and subshell trace | 15 |
| Navigation and directory inspection | Guided trace, physical and relative paths, same file from two directories, hidden/special names | 20 |
| Documentation and discovery | Correct provider classification, local help and three-command card with exact source locations and caveats | 20 |
| Failures and recovery | Predicted vs actual statuses, unchanged directory, missing file/name checks, explanation | 15 |
| Independent scavenger hunt | Fresh fixture, independently chosen documented option, renamed target, different start paths, explanation without guide | 20 |
| Evidence and cleanup | Manifest/content comparisons, redacted record, scoped cleanup for both workspaces | 10 |
| **Total** | | **100** |

Award full points only when all evidence in the row is present and correct; half points for partially demonstrated skills with no safety violation; zero for absent or invalid evidence. Report availability-dependent manual/pager/search-tool capabilities separately as `observed`, `documented only`, or `blocked`. The documentation row cannot receive full points for an unexecuted required manual/search activity; record what remains pending even if the fallback card is good. The core lab may be practiced in a restricted environment, but full lab completion is pending until the applicable live requirements are demonstrated in an approved environment. Do not equate an alternative with a live pass.

**Hard gates:** normal-user authorization, no unauthorized inspection or writes, no unsafe cleanup, correct physical location checks, accurate immediate status capture, fresh independent attempt, truthful evidence, and explanation/reproduction without the guide. Any violation blocks mastery regardless of score. The suggested mastery threshold is at least 85/100 **and** every hard gate satisfied **and** no outstanding mandatory live evidence. Missing prerequisites, unresolved discrepancies or unavailable manual practice produce `pending` or `blocked`, not a pass.

| Outcome | Meaning |
|---|---|
| Guided complete | Guided workflow performed and explained; independent work not necessarily complete |
| Independent pending | Missing fresh fixture, independent explanation or evidence |
| Remediation required | A discrepancy, unsafe action or weak reasoning needs correction and retest |
| Blocked | Environment or required utility/documentation prevents live verification |
| Lab complete | All criteria, hard gates, and applicable live evidence satisfied; reproducible without guide |

Record your result in the register. If you cannot explain the reason for a result, revisit the owning lesson and repeat on a fresh fixture. Never claim mastery merely because you read this lab. When ready, proceed to [Lab 02 — Safe File Operations in a Sandbox](02-safe-file-operations-in-a-sandbox.md); that lab adds controlled copying, movement, links, collisions and verification. The [laboratory index](README.md) will organize the complete sequence once available.
