# 03 — Safe Terminal Usage, Sandbox and Command Help

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Lesson:** 03 · **Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md) · [Next lesson](04-pwd-ls-cd-and-path-navigation.md)

> **Essential rule:** Know the purpose, actual command implementation, exact target, permission boundary, expected result and recovery plan before pressing Enter. A correct-looking command is not automatically safe. Do not run any state-changing example before completing its preflight. Run each command separately, not as a blind multi-line paste.

## 1. Introduction: why safe terminal operation matters

In the preceding lessons you learned that a terminal provides an interaction endpoint, a shell interprets text, and the operating system manages processes and resources. The next step is to use that knowledge responsibly. A shell does not generally know what you *meant* to do. It expands words, resolves a command and requests operations. A valid instruction may produce an unintended but perfectly legal result: a file is overwritten, a different directory is searched, private information is displayed, or a large process runs for too long.

For example, suppose a learner intends to copy a small sample file into an empty practice directory. The command may instead point at an existing directory, a link to an unrelated file, a private document or an unauthorized shared location. The operating system may accept the operation because the account has permission. That permission does not establish that the operation is authorized for the learner's task. Success is not the same as correctness.

The engineering objective of this lesson is to establish a repeatable operating procedure: **inspect, predict, constrain, execute, verify and record**. It applies to command-line development, data preparation, application deployment, troubleshooting and AI tool execution.

### 1.1 Prerequisites

| Prior knowledge | Recall before beginning |
|---|---|
| Stage 0 overview | Evidence categories, 0–2 mastery, approved learning boundaries. |
| Module 06 — Storage Devices and Data Persistence | Device capacity vs filesystem available space; data persistence and backups. |
| Module 08 — Operating Systems and Process Management | Process, process group intuition, operating-system permissions, signals and exit status. |
| Module 10 — Filesystems, Files and Data Formats | Paths, file types, symbolic links, metadata, file ownership, text encoding, hashes. |
| Lesson 01 | Terminal vs shell, prompt, options, arguments and command identity. |
| Lesson 02 | Bash/GNU vs PowerShell/BSD, authorized native Linux, WSL and VM route selection. |

You do not need to know programming, Bash scripting, administrator tasks or advanced security configuration. A local approved environment is sufficient; if no suitable environment is available, use the supplied paper traces.

### 1.2 Learning objectives and depth

By the end, independently:

1. Explain why syntactic validity, permissions, intended effects and verified outcomes are different properties.
2. Classify an action as R (read-only observation), S (session-local state), W (workspace write), P (bounded owned process action), or prohibited.
3. Identify the selected shell, resolve an actual utility, consult local help, and interpret usage notation.
4. Choose an authorized environment and establish a new private workspace with the roadmap's safeguards.
5. Verify physical location, ownership, file type, parent directory, source, destination, link absence and resource budget.
6. Predict and verify a safe file copy, distinguish successful output from a successful operation, and diagnose a deliberately missing sample path.
7. Recognize an unexpected prompt, wrong path, error or unbounded operation; stop and record it without escalation.
8. Keep a reproducible, privacy-preserving learning record and explain safe cleanup.

**M (master independently):** preflight, command identity and help, workspace setup, status and result verification, bounded practice and stop conditions. **A (awareness):** dry-run and confirmation limitations, history/privacy, terminal interrupt behavior. **D (defer):** enforceable OS sandboxing, privilege administration, advanced process control, security policies and production incident response.

### 1.3 Entry check

Answer before operating a terminal: What changes when `cd` succeeds? Why can a symbolic link point outside a practice directory? Why does the same name `ls` not establish the same utility in two shells? Why does a nonzero exit status require interpretation? Why is a separate VM not necessarily free of shared host resources? If you cannot explain any of these, revisit the preceding lessons before live practice.

## 2. From command intent to operating-system effects

The following is a simplified model of a normal command, not a complete shell implementation.

```text
Intent and authorization (human decision)
            |
            v
Terminal input -> shell parsing / expansion / command resolution
                             |
                             v
                    Built-in or executable
                             |
                    OS resource/access checks
                             |
           +-----------------+-----------------+
           v                 v                 v
        File I/O          Processes         Other resources
           |                 |                 |
           +-----------------+-----------------+
                             v
                   Output, errors, exit status
                             |
                   Independent result checks
```

A shell may expand a wildcard before the program sees it. A program may open, read or modify files. A shell may perform redirection before launching a program, so a destination can be changed even if the program subsequently fails. A built-in can modify the shell's own state. Different utility implementations can interpret options differently. The full expansion and redirection mechanisms are reserved for Lessons 10 and 11.

### 2.1 Four independent checks

| Property | Question | Example of failure |
|---|---|---|
| Syntax | Can the shell parse the instruction? | Unclosed quotation mark. |
| Authorization | Is the action permitted by the owner and learning policy? | A writable shared folder is outside approved scope. |
| Semantics | Does the actual command perform the intended operation on the intended target? | A copy destination is an existing directory instead of a new filename. |
| Result | Do the observed bytes, names, state and status satisfy the predicted outcome? | Command returns zero but creates a file in a different location. |

Syntax validation alone does not determine any of the other three. A shell can accept a syntactically valid destructive command. Operating-system permission checks are necessary but do not encode the learner's intent. A valid exit status may describe a skipped operation or a different target. Always check the postcondition, the specific state you intend to observe afterward.

### 2.2 Risk categories used throughout the module

| Class | Meaning | Example (read only here unless admitted later) |
|---|---|---|
| R | Inspection without intentional file/content mutation; access timestamps and caches may change. | `pwd -P`, `ls --help`, inspect an approved sample. |
| S | Changes current shell/session state, not a persistent system setting. | `cd`, setting the current shell's locale or option. |
| W | Creates or changes a specifically approved workspace object. | Creating an empty practice directory or copying a sample. |
| P | Controls an explicitly owned, resource-bounded process. | Later lesson's one short sample job. |
| Prohibited | Outside policy, unauthorized target, unbounded or unsafe effect. | Elevated shell, wildcard deletion, recursively deleting an uncontrolled tree. |

A command can combine effects; classify by its highest relevant risk and record all effects. `cd` is S, but it can make the next W operation unsafe if the destination is not checked. A redirection on an otherwise read-only command makes it W. Running a help program may start a process; that does not automatically make it a process-control exercise. Reading data can disclose secrets even without writing anything.

### 2.3 Least privilege and authority

Least privilege means using only the permissions and access needed for the approved task. The module uses an ordinary account, not a root or administrator shell. In Linux, effective user ID (UID) zero denotes root; `id -u` prints the effective numeric UID. A nonzero UID is necessary, not proof that every operation is safe or that the account lacks special capabilities. Do not try to gain privileges when an ordinary command fails. On Windows, use an ordinary authorized session, not an elevated PowerShell window. Do not alter ownership, access-control policies, security settings or system files to make an exercise work.

An AI-generated or copied command is an untrusted suggestion until you can explain its purpose, arguments, expansion, privileges, resources, inputs and outputs. Reject arbitrary executable downloads, command strings containing credentials, and instructions that ask you to bypass safety policies. Do not feed logs into a shell as executable input. Do not assume that an instruction advertised as a fix is appropriate for your environment.

## 3. The safe learning boundary

### 3.1 What a disposable workspace is (and is not)

A disposable workspace is a fresh directory that contains only small, synthetic, learner-owned practice objects. Its purpose is to make consequences predictable, protect existing work by separation, and enable verification and cleanup. A directory is **not** an enforced security sandbox. It does not stop a program from using an absolute path, parent path, link, network connection or inherited file descriptor outside that directory. Even an ordinary account may have access to valuable personal data.

```text
Approved Linux filesystem
  approved private home directory
      |
      +-- Existing personal files       [outside lesson; never target]
      +-- Existing projects             [outside lesson; never target]
      +-- cli11.<unique suffix>/        [new practice root: ROOT]
              +-- data/                 [synthetic inputs]
              +-- logs/                 [synthetic input log]
              +-- scripts/              [supplied inert script text]
              +-- out/                  [new distinct outputs]
              +-- scratch/              [temporary owned copies]

           Directory boundary is organizational, not enforced isolation.
```

For every later case (G guided, I independent, P assessed project, M mastery) use a fresh physical root. Do not run the fixture creator twice in the same root. Keep curriculum files and the learning journal outside the disposable tree. No symlinks, junctions, shared users, synced folders, host mounts, network filesystems or production resources in the workspace. On WSL 2 use an approved Linux home filesystem, not Windows mounts such as `/mnt/c`. With a VM, use an approved existing guest and avoid shared folders, clipboard sharing and host-mounted resources; do not change hypervisor configuration in this lesson. If the environment is unfamiliar, restricted or not approved, stop and use the paper route.

### 3.2 Non-negotiable resource budgets

| Limit | Maximum/minimum | Reason |
|---|---:|---|
| Practice files | At most 64 | Small, inspectable dataset. |
| Single file | At most 16 KiB (16,384 bytes) | Bounded content and preview. |
| Total logical workspace data | At most 2 MiB (2,097,152 bytes), including outputs | Avoid accumulated outputs and uncontrolled experiments. |
| Search depth | At most 3 directory levels from explicit start | Prevent broad traversal. |
| Text preview | At most 20 lines | Avoid huge or sensitive output. |
| Available filesystem space before fixtures | At least 100 MiB = 102,400 KiB = 104,857,600 bytes | Conservative teaching headroom, not a guarantee of quota or allocation. |
| Foreground observation | Stop at 10 seconds if still running unexpectedly | Bounded practice. |
| Pager session | Exit within 30 seconds | Bounded interactive observation. |
| Sample job in later lesson | One owned sleep at a time; self-exits within 30 seconds | No sustained workloads. |

These are teaching limits, not system-wide quotas or security controls. Actual filesystem space, allocated blocks, metadata, concurrent use and user quotas may differ from logical bytes. For example, 64 files of 16 KiB contain 1,048,576 bytes (1 MiB) of file content, but that calculation does not include filesystem overhead and does not establish future capacity. The overall 2 MiB bound still applies to all outputs and other workspace data. Do not launch stress tests, process-spawning loops, broad searches or continuous workloads. No network activity or installation is required.

### 3.3 Prohibited operations

Never use elevated shells, raw device/partition utilities, recursive or forced removal, wildcard deletion, arbitrary executable downloads, unknown scripts, or uncontrolled scans. Never change startup files, shell profiles, system package databases, persistent PATH settings, important permissions, system services or critical processes. Never disable security controls to pass an exercise. Do not overwrite an input with its output, force an overwrite after a safety guard refuses it, or try random commands to clear an error.

If real data or important work is present, do not use that location. Back up important existing data according to the owner's policy before learning; do not treat a backup as permission to experiment on the original. A workspace cannot protect files that you deliberately target outside it.

## 4. How to identify a command before using it

### 4.1 The documentation decision tree

```text
Name you intend to use
        |
        v
Identify shell and environment (Lesson 02)
        |
        v
Resolve name: type / command -v / appropriate platform mechanism
        |
        +--> built-in  -> shell's built-in help
        +--> external  -> installed version + utility help/manual
        +--> alias or function -> understand definition; stop if unexpected
        +--> not found -> documented alternative or supplied trace; no install
        |
        v
Confirm exact option semantics -> predict inputs/effects -> safety admission
```

The primary reference profile is **Debian GNU/Linux 13, GNU Bash 5.2.37 (Bash 5.x), GNU coreutils 9.7, GNU grep 3.11, GNU findutils 4.10.0 and procps-ng 4.0.4**. The module does not assert that these versions are the latest or installed on your computer. Examples assume the GNU implementations, a trusted session, ordinary user, no unexpected command overrides, C locale and the roadmap's selected options. A different shell, version, distribution, filesystem or configuration may require a documented alternative.

### 4.2 Bash command cards: identity and help (R)

These observations may be made before creating the practice workspace in an authorized existing terminal. Execute separately. Do not share absolute paths or unexpected alias/function contents; they may expose private data. Stop if identity is unclear.

| Command | Meaning and expected observation |
|---|---|
| `bash --version` | Version of the resolved Bash executable; not necessarily the currently running interpreter. |
| `type cd` | In Bash, should identify `cd` as a built-in. |
| `type -a ls` | Lists recognized implementations of `ls`; `-a` requests all locations/definitions in this context. |
| `command -v ls` | Shows how the command resolves in this shell; not proof of safety or provenance. |
| `ls --version` | GNU `ls` version information, only after confirming expected implementation. |
| `help cd` | Bash built-in help for `cd`. |
| `help printf` | Bash built-in help for `printf`; not necessarily the external utility manual. |
| `ls --help` | GNU utility usage and options; not a universal shell or utility flag. |
| `man ls` | Installed manual page when available; use `q` to exit promptly if a normal pager is active. |

A shell name may be an alias, function, built-in or external program. Aliases and functions can change meaning. If a name resolves to an unexpected implementation, do not assume you can safely bypass it using an arbitrary absolute path. Record the mismatch, consult the approved documentation and use the paper alternative until resolved.

Help/version output can be longer than the 20-line *sample-data preview* limit; read the relevant section only, use the pager limit or a trusted local documentation viewer. Do not repeatedly display help for an unknown executable just to see what happens; even `--help` runs the executable and is only useful after verifying identity. If manuals are unavailable, do not update or install documentation packages to complete this lesson.

### 4.3 Manual pages and their sections

A manual page documents a command, interface or file format. On typical Linux installations, the following section numbers are common; available sections vary by system.

| Section | Typical subject |
|---:|---|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions |
| 5 | File formats and conventions |
| 8 | System administration commands |

`man 1 printf` requests section 1; Bash `help printf` describes the Bash built-in. The two can have different behavior, options and formats. System administration manuals are for awareness, not permission to execute administrative commands. If a pager opens, `q` normally exits it. Do not use pager shell-escape or editor execution features. If output differs, stop and consult the local interface's documented exit method.

### 4.4 Reading command syntax

Consider the illustrative GNU `ls` usage notation `ls [OPTION]... [FILE]...`. The square brackets denote optional elements in this documentation; the ellipsis indicates repetition. These characters are not instructions to type literal brackets and dots. A placeholder such as FILE represents a real operand, not the word FILE. An option may take a value. A command with no explicit operand may choose a default target; in GNU `ls`, that generally means the current directory. Never assume every command has a harmless default.

Read this concrete paper example:

```text
head -n 2 -- logs/events.log
  |  |  |  |       |
  |  |  |  |       +-- file operand (relative to ROOT)
  |  |  |  +---------- end of options (documented GNU utility)
  |  |  +------------- option argument: 2
  |  +---------------- option: number of lines
  +------------------- command name
```

`--` tells many GNU utilities to stop parsing options. It is not a universal shell operator, not supported by every command, and does not stop shell expansion. Quotes group a filename or path containing spaces into one argument; full quoting rules are taught in Lesson 11. A dash at the beginning of a filename can otherwise be mistaken for an option. For practice use the exact supplied filenames only. Distinguish documented examples from runnable exercises: never paste placeholder paths or entire command transcripts with prompt symbols.

### 4.5 PowerShell and macOS documentation alternatives

| Task | Windows PowerShell 5.1 / PowerShell 7.x (approved FileSystem provider session) | macOS (selected shell and native utility) |
|---|---|---|
| Resolve name | `Get-Command ls -All` | `type ls` in the selected shell |
| Version | `$PSVersionTable.PSVersion` | `zsh --version` or `bash --version` as appropriate |
| Help | `Get-Help Get-ChildItem -Examples` | `man ls` if available |
| Location | `Get-Location` | `pwd -P` |

These are optional observations, not an exact Bash setup substitute. PowerShell `Get-Command` can discover commands from modules, and exact-name lookup can trigger module autoloading. Use only a trusted existing session; no module downloads or manual imports are needed. `-All` exposes candidates; `-Examples` selects examples, not execution. Get-Location reports a provider location, which may not be a filesystem or a physical-link-resolved path. `Get-Help` may offer an update; decline. BSD-derived utilities may lack GNU flags, and PowerShell aliases may not implement GNU syntax. Do not attempt a GNU write exercise by substituting similar names in PowerShell or macOS. Use documented read-only equivalents and paper traces; obtain authorized live Bash practice later.

## 5. Pre-execution and post-execution procedure

### 5.1 The admission checklist

Before every W or P operation, and before R/S whenever relevant, answer each question:

1. **Intent and authority:** What is my one intended action? Is this approved, ordinary-user learning only?
2. **Identity:** Which shell, utility and version will interpret it? What do the options mean? Is anything unexpectedly overridden?
3. **Effects:** What can change? R/S/W/P or prohibited? Are there expansions, redirections, child processes or confirmations?
4. **Location:** What is the physical working directory? Is it the recorded ROOT or a specifically intended safe subdirectory? Are all parents in the approved workspace?
5. **Targets:** Which exact source, destination, file type and owner? Are links absent, including a dangling destination link? Is the destination truly absent when creating a new file? Does a directory operand change destination meaning?
6. **Resources and privacy:** Is the input synthetic and bounded? Are space, file counts, output volume, runtime and authorization adequate? No confidential material or real logs?
7. **Prediction and recovery:** What status, output, bytes or state should follow? If a prompt or unexpected result occurs, what will I stop and inspect?

Do not proceed if any required answer is unknown or false. For process exercises later, establish process identity, ownership, current job and bound separately; do not infer identity from a PID alone.

### 5.2 Verify location and exact target

`pwd -P` returns the physical working directory in the selected shell (subject to permissions and the filesystem). `-P` requests physical rather than logical representation. Compare locally with the recorded physical ROOT. Do not publish the actual home path. `ls -ld -- PATH` displays metadata for the named object itself rather than listing its contents; `-l` is long format, `-d` lists the directory object, and `--` ends GNU option parsing. For symbolic links, this is an inspection of the link entry rather than permission to follow it. Check every relevant parent, including data and scratch directories; checking the final filename alone cannot detect a linked parent.

On Bash, `[[ -e path ]]` checks existence of the resolved object and `[[ -L path ]]` checks for a symbolic link; a dangling link may make `-e` false while `-L` is true. `[[ -f path ]]` tests a regular file (following a link when resolving it), `[[ -d path ]]` a directory, `[[ -O path ]]` ownership by the effective user, and `!` negates a condition. The `[[ ... ]]` conditional syntax is Bash-specific, not a command to type in PowerShell or a guarantee of isolation. The condition returns status zero if true and nonzero if false. Learn these as small audited checks, not general programming; inspect `help [[` for local details. Do not use these checks in an untrusted or concurrently modified directory. Tests are observations at a moment in time, not atomic guarantees against races. The policy requires an exclusive privately owned workspace with no other actors or link objects.

For a new destination, examine its existing parent with `ls -ld`, confirm the exact new name and use both absence tests (`! -e` and `! -L`). Do not treat a failed listing alone as proof of absence: permission errors, missing parents and filesystem problems also cause errors. A negative test is meaningful only after checking accessible, owned, nonlink parent paths. For a source, confirm it is a known regular owned file with the expected bytes. Inspect symlinks only as metadata and stop rather than following them.

### 5.3 Result verification

```text
Intent -> identity + help -> effects -> approved scope + paths + budget
      -> predict -> execute one safe command -> inspect status + result -> record/cleanup
              any doubt/error -> STOP -> read-only diagnose -> fallback or escalate
```

This is the module roadmap's core safety workflow. Status zero normally means success according to the command's rules; nonzero is command-specific. After a status-sensitive command, immediately use `printf '%s\n' "$?"` in Bash. `$?` is the status of the most recent foreground pipeline; `printf` formats it as one line. Every subsequent command can change that status, including the status display itself. For use in an evidence record, you may instead immediately assign `status=$?` (S) and then display `printf '%s\n' "$status"`. Do not claim status was captured if another command ran first. Stream detail is Lesson 09.

Inspect expected stdout (standard output, data/result), stderr (standard error, diagnostics), object state and invariants. No output is not necessarily failure, and output is not necessarily success. For file copies verify source unchanged and exact destination bytes; for navigation verify physical location. A command can finish with a zero status while doing something different from your intent. Preserve expected and observed results separately in the journal.

## 6. Establish the approved Linux workspace (guided setup)

### 6.1 Admission before creation

This is the first lesson that admits workspace creation. Use only an **already available, supported, approved Linux environment** with GNU Bash 5.x and GNU tools (native Linux, existing WSL 2 Linux home or approved Linux VM). If no compatible environment is available, read the commands and complete the paper trace without running them. Do not install WSL, create a VM, alter partitions, download utilities or change system configuration. This is not a system administration exercise.

In a trusted ordinary-user session, identify the command implementations using the method above. Before starting the nested shell, verify `bash` resolves to the expected executable and not an unexpected alias or function. Start a fresh terminal, and only in a terminal dedicated to this lesson start:

```bash
bash --noprofile --norc
```

The options prevent reading Bash login/profile and interactive rc startup files for this invocation; they do not sanitize inherited variables, imported functions, shell options or permissions. A trusted parent session and verified command resolution remain mandatory. The nested shell is a separate session for learning state, not a restricted security shell. Never assume it is clean merely because startup files were skipped.

Optional privacy precaution for this nested shell only (S), if authorized: after verifying you are in the dedicated nested Bash, `unset HISTFILE` removes the history-file variable in this shell, and `set +o history` disables history collection in this shell. Neither changes previous history nor prevents other logging, terminal scrollback or the parent shell's history. Do not change a profile or erase existing history. Never enter secrets even in a session with history disabled.

Perform these checks separately:

```bash
id -u
```

Expected: a numeric effective UID other than 0. If 0, stop without creating anything. Record nonroot yes/no rather than user identifiers.

```bash
bash --version
```

```bash
command -v bash
```

Check version and resolution locally; a resolved path is not proof of authenticity. Confirm the nested shell is Bash 5.x using `printf '%s\n' "$BASH_VERSION"` (Bash-specific variable). An empty or unexpected value is a stop condition.

```bash
pwd -P
```

Determine the current physical path privately; it need not be HOME. Verify that HOME is nonempty, approved, physically local, private, owned by the learner, not shared, synced, network-mounted, host-mounted or linked to an unapproved location. Inspect HOME's metadata privately with `ls -ld -- "$HOME"` only after confirming the variable is nonempty and refers to the approved path. If a link or unclear mount or ownership is present, stop. Do not attempt to fix permissions or mounts. If HOME is unsuitable, ask an authorized administrator for an approved alternative or use the paper route; do not improvise a different setup.

```bash
df -Pk "$HOME"
```

`df` reports space on the filesystem containing the operand. GNU `-P` selects POSIX-style output format; `-k` reports 1024-byte units (KiB). In the output read the **Available** column, not total or used. Verify the available value is at least 102400 KiB and that you have sufficient approved quota. If the command fails, capacity is lower or quota is unknown on a restricted system, stop. Filesystem space does not establish permission, quota or guarantee future capacity. Do not share mount names or private paths.

### 6.2 Create and verify the fresh root (W/S/R)

Run only after §6.1 and the admission checklist are satisfied. This is the single authorized bootstrap exception to the rule that writes occur inside ROOT: the new private directory must first be created directly under the approved HOME. Resolve `mktemp` with `type -a mktemp` and check GNU help if necessary. Ensure there are no unexpected overrides of any setup commands. Read each command and its explanation before typing; each line must succeed before the next. The variable ROOT is assigned by the recipe; do not type a guessed path.

```bash
ROOT=$(mktemp -d "$HOME/cli11.XXXXXXXX")
```

`mktemp -d` creates a unique directory; the eight `X` characters form the random-name template, not a literal fixed folder name. `$HOME` expands to the verified home path. Quotes keep it one argument; `$(...)` captures command stdout without trailing newlines; assignment stores the resulting path in the shell variable ROOT. `mktemp` normally creates an owner-only directory (subject to a more restrictive umask). The creation itself is W, and the variable assignment is S. If creation failed (nonzero status, empty output, unfamiliar result), stop; never continue to `cd` or reuse an existing directory. Immediately check status using the method in §5.3. Confirm the path is a newly created directory within the approved home, not a link and not a preexisting directory. Do not disclose the path in evidence.

```bash
ls -ld -- "$ROOT"
```

Verify the actual directory, owner, expected private mode and parent. On the selected GNU/Linux profile, the normal expected directory mode is `drwx------` (700, owner read/write/search), possibly more restrictive depending on inherited settings. A trailing metadata marker such as `+` can indicate an access-control list; unexpected effective access or ownership is a stop condition. Do not change permissions to salvage a failed preflight. Inspect that it is empty after checking physical location in the next steps.

```bash
cd -- "$ROOT"
```

`cd` changes the current Bash process's working directory. `--` marks the end of options for this Bash built-in. Stop if `cd` fails; your previous directory may still be active.

```bash
pwd -P
```

Verify the physical path is the exact new root inside the approved local home. Never merely trust a customized prompt. If it resolves elsewhere, stop and do not operate there. Then record the physical root:

```bash
ROOT=$(pwd -P)
```

Confirm the assignment succeeded and returned the expected nonempty physical path. Inspect emptiness using `ls -la -- .` after verifying directory identity, expecting only `.` and `..` at this point (metadata varies). A new directory with any additional entry is unexpected: stop. ROOT remains shell-local and must not be guessed if lost. If you close the shell or lose the variable, use a fresh approved root for the next case rather than attempting to reconstruct it from memory. Use the exact locally verified path only for cleanup.

### 6.3 Set the controlled session (S)

Continue in the same nested Bash, verifying each command succeeded. These change **only the current shell and inherited state of child processes**, not system-wide configuration. The module's exact setup is:

```bash
export LC_ALL=C
```

Locale influences sorting, character classification and messages. `LC_ALL=C` sets the C locale for reproducible ASCII-fixture behavior; export makes it available to child programs. It is not a requirement for arbitrary Unicode or production text processing.

```bash
set -o noclobber
```

Enables Bash's non-overwrite guard for ordinary `>` redirections to existing regular files. It does not protect against `cp`, `mv`, other programs writing, all special files, all link cases or races. Do not bypass it. The source and destination checks are still mandatory.

```bash
set +o pipefail
```

Disables Bash's pipefail option for the module's initial default pipeline-status demonstrations. This is intentional instructional state, not a recommendation for production automation. The full topic is in Lesson 10. Later specified subshells or the supplied report script may enable pipefail deliberately.

```bash
shopt -u dotglob nullglob failglob nocaseglob
```

`shopt` controls Bash-specific options; `-u` unsets the named options. This establishes the intended introductory filename-expansion behavior: ordinary globs do not include leading-dot files unless explicitly matched (dotglob off), an unmatched pattern is normally retained literally (nullglob/failglob off), and matching is case-sensitive (nocaseglob off). Other inherited settings such as IFS, GLOBIGNORE, shell functions or disabled globbing could affect later exercises. The selected profile assumes default IFS whitespace, no conflicting settings and default glob expansion. If you cannot establish that profile, do not experiment with unfamiliar variables; use the paper trace and authorized support.

```bash
umask 077
```

The creation mask removes group and other permission bits from newly created objects. For typical requested modes 666 for regular files and 777 for directories, the ordinary result is 600 and 700 respectively (actual result depends on the program, filesystem and default ACLs). Octal arithmetic is developed in Lesson 13. This does not retroactively change existing objects and does not independently enforce the whole workspace policy. Do not alter permissions of preexisting files.

Inspect shell options with `set -o` only if needed (option names/status, not variable dump) and `umask` to check the mask. Never run bare `set`, `env` or history dumps as an evidence command: they can expose variables, secrets or past commands. Use `shopt` for the named options and local help when needed. Expected [C]: noclobber on, pipefail off, the four named glob options off, mask normally displayed as `0077`. Compare meaning rather than formatting. If unexpected, stop rather than resetting unrelated settings.

### 6.4 One bounded session-local exercise

After setup, predict the effect of entering `cd -- "$ROOT"` again. It should select the same physical root without changing any fixture files. Verify `pwd -P` matches ROOT and record the S effect and R verification. If you navigate elsewhere accidentally, return only using the verified ROOT and recheck physical location. Do not navigate into the rest of the host for experimentation. Lesson 04 covers directory navigation in depth.

## 7. Prepare the exact Case G teaching fixture

The roadmap uses four distinct cases. For this lesson, use only the original Case G data. This preparation is an audited setup recipe, not a Bash programming lesson. The integrated guided lab will have its own fresh G root; do not reuse partially worked lesson outputs as independent lab, project or mastery evidence. You may retain the verified lesson root for subsequent numbered lessons as permitted by the module and exact preflights; if a later activity requires initially empty scratch/out or a fresh case, prepare a fresh root instead of overwriting or improvising cleanup. No curriculum files are created inside this workspace.

The following tree is the expected original fixture (before any practice copy). Seven files, five directories inside ROOT.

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
├── out/                (empty)
├── scratch/            (empty)
└── scripts/
    └── report.sh
```

### 7.1 Safe creation rules

Verify the physical root, nonroot account, space budget, empty tree, ownership, command resolution and permissions again. For directory creation, verify each exact intended directory is absent, including dangling links. For each file, verify its parent is the expected owned nonlink directory and the exact new filename is absent using both existence and link checks. The following example is a Bash admission predicate for the two directory names used later, not a replacement for checking the physical root and approved parents. Do not continue on false, unknown or surprising status.

```bash
[[ ! -e data && ! -L data && ! -e scratch && ! -L scratch ]]
```

Here `&&` within `[[ ... ]]` combines conditions that must all be true; `!` negates a test. This predicate returns 0 if both names are absent under the preconditions. Use analogous manual checks for logs, out and scripts, but do not invent names or use wildcard deletion. A successful predicate is an observation, not an authorization or guarantee against a race. Verify identity of `mkdir` and `cat` using the documented process. Do not proceed if any input or path is unexpected.

The supplied setup uses `mkdir` to create five directories and a here-document to write each new file. A here-document is an input block: `<<'CLI11_EOF'` supplies the following literal lines to `cat` until a line containing exactly `CLI11_EOF`; quotes around the delimiter prevent expansion of its contents. `>` redirects output to the explicitly named fresh file. The marker is not part of the file. Single quotes around paths preserve spaces. Use LF line endings, ASCII-compatible UTF-8 without BOM, and a final LF. Do not type a prompt, omit the closing marker, indent the marker or paste into the wrong shell. If a continuation prompt persists, interrupt only this owned foreground input using Ctrl+C and inspect the result. Never rerun into a partially created target. Advanced streams and redirection are in Lessons 09–10.

Execute the directory command alone. Verify it succeeded, then inspect the five directory objects. Execute each subsequent here-document as a **single separately reviewed block**, after the corresponding parent and destination checks; verify status and exact bytes before continuing. Do not execute the supplied script; here it is written as inert text only. If unable to safely enter here-documents, create the exact named files in the approved root with a trusted local plain-text editor under the same checks, or use the paper fixture. Do not accept editor-generated CRLF, BOM or changed bytes as a matching fixture.

Create the five directories (W).

```bash
mkdir -- logs data out scratch scripts
```

Create fixture file 1 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'logs/events.log'
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
CLI11_EOF
```

Create fixture file 2 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'data/numbers.txt'
2
10
2
1
CLI11_EOF
```

Create fixture file 3 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'data/labels.txt'
api
worker
api
db
db
CLI11_EOF
```

Create fixture file 4 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'data/name with space.txt'
sample name
CLI11_EOF
```

Create fixture file 5 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'data/note.txt'
case G
CLI11_EOF
```

Create fixture file 6 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'data/.note'
hidden sample
CLI11_EOF
```

Create fixture file 7 of 7 (W) after its own preflight.

```bash
cat <<'CLI11_EOF' > 'scripts/report.sh'
#!/bin/bash
# Print level counts for the one supplied fixture file.
if [[ $# -ne 1 || $1 != logs/events.log ]]; then
    printf '%s\n' 'usage: report.sh logs/events.log' >&2
    exit 2
fi
if [[ ! -d logs || -L logs || ! -f logs/events.log || -L logs/events.log ]]; then
    printf '%s\n' 'sample log missing or unsafe' >&2
    exit 2
fi
set -o pipefail
cut -d '|' -f 2 -- logs/events.log | LC_ALL=C sort | uniq -c
CLI11_EOF
```

### 7.2 Exact fixture verification

Expected SHA-256 values for exact UTF-8/LF bytes (calculated from supplied data):

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

The log contains eight fictional records with five pipe-delimited fields: HH:MM, severity, service, illustrative HTTP-like status code and integer milliseconds. `ERROR` refers to the severity field, not merely a high numeric status code. The vertical bar inside the file is data, not an instruction. All files are supplied synthetic text. The script is not executable under the usual mask and is not to be executed or sourced here; Lesson 17 teaches how to read it.

Once each object is verified, check the initial tree. Use only this bounded listing (R) after confirming the root contains the expected directory set and no unexpected link objects. `find -P` uses non-following traversal, `-maxdepth 2` limits depth from `.`, `-type f` selects regular files and `-print` prints their names. This is a prewritten inspection recipe; Lesson 07 teaches `find`.

```bash
find -P . -maxdepth 2 -type f -print
```

Expected [C/S]: seven paths, order unspecified. Compare against the tree, not display order. Check `out` and `scratch` are empty using `ls -la -- out scratch` after verifying their identity. A missing or additional object requires diagnosis, not automatic deletion.

Verify three representative inputs, or all seven individually against the ledger above. GNU `sha256sum` calculates a 256-bit digest (64 hexadecimal digits) for each named file. It does not prove origin or authorization. Use it only on the exact owned synthetic paths. File hashes should match the supplied values; if unavailable, compare exact small bytes with a trusted editor or supplied trace and record the limitation. Do not install a tool. For the required three inputs:

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt
```

Expected [C/S]: the corresponding digest and relative filename for each input. Do not claim actual execution until you observe it. A mismatch may indicate a missing final LF, CRLF, editor-added BOM or changed text; stop, record the mismatch and prepare a fresh root if remediation is needed. Do not overwrite the original input. The seven supplied files total 662 logical bytes (185 + 9 + 21 + 12 + 7 + 14 + 414). This fits the workspace budget; allocated storage can differ.

## 8. Worked safety trace: copy one sample file

**Intent:** create one additional disposable copy of `data/labels.txt`, named `scratch/labels-copy.txt`, without changing the original. This exercise introduces only the safe operating procedure; the detailed semantics of `cp` and other filesystem mutations are taught in Lesson 05. This is the roadmap's exact copy scenario. No use of real files.

### 8.1 Predict first (paper trace)

```text
Before:                            After successful copy:
ROOT/data/labels.txt   [21 bytes]  ROOT/data/labels.txt   [same 21 bytes]
ROOT/scratch/          [empty]     ROOT/scratch/labels-copy.txt [21 bytes]
```

The expected input contents are five LF-terminated lines: `api`, `worker`, `api`, `db`, `db`. The copied bytes should match exactly, including repeated lines and trailing newline. There will be eight regular files if starting from the original seven; total logical contents become 683 bytes. No input should be changed. `cp -i` asks before overwriting an existing destination when GNU cp determines such an overwrite would occur; it is not a dry run and can create a file immediately when the destination is absent. A destination directory can change copy semantics. A confirmation is a secondary safeguard, not a reason to execute on unknown data.

### 8.2 Preflight and verification (execute individually)

Confirm current physical root and nonroot account; verify data and scratch metadata and ownership; confirm both directories are actual directories and not links, with authorized exclusive access. Use only the named fixture. Check command resolution and GNU help for `cp`, `cmp` and `ls` before using them.

```bash
pwd -P
```

Compare with ROOT. Inspect parents and source:

```bash
ls -ld -- data scratch data/labels.txt
```

Verify actual types and no links, expected owner and access, exact source, expected size. Use the following two separate Bash predicates (R) to reinforce the inspection. Each must be true (status 0) before proceeding; record status immediately when required. `-O` tests effective-user ownership, not general authorization; `-f` and `-d` alone can follow links, which is why `-L` checks are also necessary.

```bash
[[ -d data && ! -L data && -O data && -d scratch && ! -L scratch && -O scratch ]]
```

```bash
[[ -f data/labels.txt && ! -L data/labels.txt && -O data/labels.txt ]]
```

Check the destination is absent, including a dangling link:

```bash
[[ ! -e scratch/labels-copy.txt && ! -L scratch/labels-copy.txt ]]
```

Any failed condition is a stop, not an instruction to remove an object. Verify capacity and expected bytes (hash ledger) again before copying. Record prediction in the journal. The actual command is W:

```bash
cp -i -- data/labels.txt scratch/labels-copy.txt
```

Expected [C]: no overwrite prompt, no ordinary output, exit status 0, one new regular file. If a prompt occurs, answer no only when you understand it is the expected GNU cp overwrite confirmation, then stop; if unfamiliar, interrupt the owned foreground operation and inspect. Do not accept replacement. Capture status immediately:

```bash
printf '%s\n' "$?"
```

Expected [C]: `0` on success. A refusal to overwrite or skipped operation can have utility-dependent status; do not infer from zero that a copy occurred. Verify that the destination is a regular owned nonlink file (use the same metadata and test pattern), not a directory. Inspect both named objects:

```bash
ls -l -- data/labels.txt scratch/labels-copy.txt
```

Expected [C]: two 21-byte regular files. Timestamps and other metadata are not expected to match exactly. If available and resolved to the documented implementation, compare the contents:

```bash
cmp -- data/labels.txt scratch/labels-copy.txt
```

GNU cmp (normally GNU diffutils, not coreutils) reports no output and status 0 for equal bytes, 1 for differing bytes, and 2 for trouble. Verify the local version/help; if unavailable, use the hash comparison or exact small-byte inspection. Immediately capture status as above. Confirm source unchanged by comparing its digest to the supplied ledger and check destination against the same digest:

```bash
sha256sum -- data/labels.txt scratch/labels-copy.txt
```

Expected [C/S]: both digests equal `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a`. A match strongly supports equal bytes, not provenance. A failed copy or mismatch requires diagnosis; do not repeatedly retry or overwrite. Retain the named scratch copy for Lesson 05 cleanup or use the authorized GUI procedure below; when a fresh baseline is required, use a fresh root. Do not remove the original inputs.

### 8.3 Counterexamples (paper only)

| Situation | Why the planned copy is not admitted |
|---|---|
| Destination already exists as a file | Violates new-output policy; `-i` does not grant authorization. |
| Destination is an existing directory | Source may be copied inside that directory instead of to the intended new name. |
| Destination is a dangling symlink | `-e` can be false although a link entry exists. Stop. |
| Source is a symlink to an external document | Source is not the known owned synthetic regular file; do not follow. |
| Physical CWD is not ROOT | Relative paths can refer to a different object. |
| `cp` resolves to an unknown alias or function | Command semantics are not established. |

No exercise requires deliberately creating links, an overwrite collision or a dangerous target. These cases are reasoning tasks, not experiments.

## 9. Troubleshooting safely: deliberate missing-path example

Errors are evidence. A nonzero status is not a request for elevated privileges. Diagnose systematically, beginning with read-only checks. Do not create a missing object just to suppress an error.

Before running this deliberately failing **R** example, verify ROOT, owned nonlink `scratch` parent, and that the exact sample name does not exist (both absent and not a link). If the name exists or the directory is not as expected, stop and use a supplied trace; never delete something to force the example to fail.

```bash
ls -- scratch/missing-lesson.txt
```

Expected [C/S]: nonzero status and a diagnostic for a missing path. Exact message wording and locale may vary; GNU ls commonly returns 2 for a missing command-line operand. Do not fabricate the actual message. Immediately capture status:

```bash
printf '%s\n' "$?"
```

Expected [C]: nonzero (normally 2 for this GNU case). Do not treat the output of `printf` as the status of a later command. Verify that no file was created and the known tree remains unchanged. Record this as an **intentional, understood failure** distinct from an unexpected failure. If the status is zero, stop; investigate why the target exists or the command resolved differently.

### 9.1 Diagnosis flow

```text
Unexpected status / output / prompt / location
                   |
                   v
STOP new operations; preserve sanitized observation
                   |
       +-----------+------------+------------+------------+
       v           v            v            v            v
Command name    Physical      Input        Access       Resources /
& version       location      bytes        & owner      runtime
       |           |            |            |            |
       +-----------+------------+------------+------------+
                   v
Read-only diagnosis -> documented bounded remediation
                   |
       unresolved / unsafe -> paper route or authorized support
```

| Symptom | Possible explanation (I = hypothesis, not fact) | Safe first action |
|---|---|---|
| Command not found | Not installed, wrong shell, unexpected PATH or typo. | Resolve command and check documented local tool; do not install. |
| Invalid option | Wrong version or utility family, typo. | Inspect implementation and local help. |
| No such file or directory | Wrong path, missing parent, link target absent. | Verify physical root, inspect owned parents and exact name without following links. |
| Permission denied | Access not granted or resource protected. | Stop, verify policy and target; no privilege escalation or permission weakening. |
| File exists / redirection refused | Destination not fresh or guard active. | Stop, preserve existing object; use fresh approved root if necessary. |
| No space / quota exceeded | Capacity or quota changed. | Stop all new writes; inspect authorized filesystem information; do not delete unknown files. |
| Continuation prompt after input | Unclosed quote or missing here-document delimiter. | Do not type guesses into continuation; interrupt owned input and inspect. |
| Unexpected long runtime | Unbounded search, pager or waiting operation. | Stop according to approved runtime limit; do not start more tasks. |

No diagnostic text by itself proves the underlying cause. A command may report permission failure because an ancestor is inaccessible, not because the final file is missing. In error evidence include exact sanitized command, status, symptom, observed state, hypothesis, check and resolution, with personal paths removed.

## 10. Interactive safety, confirmation and recovery

### 10.1 History and tab completion

The up arrow may recall an earlier command, including an unrelated, destructive or sensitive one. Tab completion can insert an escaped filename, complete a different operand than intended or reveal a private filename. Neither feature verifies intent. Inspect the full resulting input line before pressing Enter. Never enter credentials, tokens or keys on a command line for this module. History may persist to disk or be visible to other systems depending on configuration. Do not dump, edit or erase existing shell history or share screenshots containing it. Do not use history expansion to rerun previous commands blindly. Use the local learning journal with sanitized commands, not full terminal transcripts.

### 10.2 Stopping an owned foreground operation

The terminal and OS cooperate in delivering an interrupt (typically SIGINT) to the foreground process group when the terminal's interrupt-key handling is enabled. Ctrl+C is a common interrupt key combination. In an interactive shell it may interrupt input or a foreground operation. A process can handle, defer, ignore or terminate on a signal; an interrupt is a request, not an absolute guarantee of immediate termination or rollback. Partly completed output may remain. The shell can also have different behavior depending on foreground/background state. Do not send signals to unidentified processes or critical services.

If a known pager is active, use its `q` exit operation (within 30 seconds). Stop unexpected foreground observation by the 10-second budget using the appropriate interrupt in your owned terminal. If you are unsure which operation is active, do not press random keys or signal arbitrary PIDs. If an interrupt does not restore control, stop new work, allow a bounded sample job to finish if applicable, and seek authorized support. Do not escalate to force-kill. No live signal exercise is required here; Lesson 15 covers owned bounded jobs. Never simulate runaway processes to practice recovery.

### 10.3 Dry-run, confirmation, non-overwrite: different mechanisms

| Mechanism | What it can do | What it cannot prove |
|---|---|---|
| Dry run / simulation | A supporting utility predicts or reports intended effects without the specified write. | Not universal; may still inspect data, need access or miss runtime conditions. |
| Interactive confirmation (`cp -i`, `mv -i` on GNU) | Prompts before applicable overwrites. | Not a dry run; does not prevent copying to an unexpected absent target. |
| Non-overwrite option | Some utility versions decline to overwrite existing destinations under documented rules. | Not equivalent across versions; may skip with success, does not verify source or scope. |
| Bash `noclobber` | Guards ordinary `>` redirection to existing regular files. | Not protection against all other writes, links or races. |
| PowerShell `-WhatIf` | Supported commands report intended operations without performing those actions. | Not universal for native programs/cmdlets; not authorization or a full guarantee for arbitrary code. |

Do not guess `--dry-run`, `-n`, `-i` or `-WhatIf` for an unfamiliar command; options may mean something else or be unsupported. Check help for the exact implementation. `Get-Help` and `Get-Command` are suitable PowerShell information tools; `-WhatIf` is awareness-only in this lesson, not a live mutation. Never bypass a safety guard because an example refuses to run. Use a fresh approved root or record the gap instead.

### 10.4 Cleanup and return to previous shell

Keep learning notes outside the workspace. Confirm the exact named scratch copy and inspect it if retaining it for Lesson 05. Do not use recursive/forced shell removal or wildcard deletion. Prefer the authorized graphical file manager's trash operation for the exact disposable root when the exercise and evidence collection are finished, after verifying the physical path, contents, ownership, no links or other actors, and no important data. If GUI trash is unavailable (for example, a headless guest), retain the bounded directory until authorized cleanup is possible or use Lesson 05's exact named-file and empty-directory procedure. Do not assume a GUI trash is available or recoverable; on some filesystems it may delete immediately or be unsupported. Cancel if the interface proposes unexpected permanent deletion. Do not delete fixtures still needed for the next lesson. Do not try to secure-erase the filesystem.

To leave the dedicated nested Bash, use `exit` only after confirming that it is the intended nested session and no owned job remains. It returns to the parent shell in the normal nested-session model; if used in a top-level shell it may close the terminal/session. Shell-local options and variable changes do not persist to the parent; files created remain until cleaned up. Do not enter `exit` in a different or important session. Do not assume that closing a terminal rolls back a file mutation.

## 11. Guided and independent learning activities

### 11.1 Guided sequence

1. Select your route from Lesson 02. State the shell, utility family, permission boundary and why the chosen workspace is not security isolation.
2. Resolve a built-in and external executable, inspect one help entry for each, and interpret the usage example in §4.4. Record what is unavailable rather than installing anything.
3. Complete the setup admission and create the approved private root using §6, or complete the paper route. Establish the expected shell settings.
4. Prepare G exactly as in §7, checking each new object. Record seven initial files and the hash/byte comparison result.
5. Observe one bounded read-only listing, repeat the session-local change in §6.4, execute the new copy in §8, and deliberately inspect the missing path in §9. Verify each effect and immediate status where relevant.
6. Explain how to stop an owned foreground observation, exit a pager and handle an unexpected prompt. This is a verbal/paper activity, not a signal test.
7. Record expected vs observed output, independent verification, cleanup disposition and remaining limitations. Do not count this as the later independent lab or assessed project.

### 11.2 Independent safety drill (paper plus authorized read-only inspection)

Without rereading the checklist, write your own admission checks for a copy of the known labels file into a new scratch name. Predict what happens if the source is an unexpected link, the destination is a directory, `pwd -P` differs from ROOT, the available space is below 102400 KiB, or `cp -i` displays a replacement prompt. Do not create these conditions on purpose. Explain what you would inspect and where you would stop. If a verified root exists, show physical location and command identity again using read-only commands. Do not perform a second write just to satisfy an assessment; demonstrate the reasoning on paper.

### 11.3 Restricted-environment route

If you have only PowerShell or macOS, perform permitted identity/help observations from §4.5. If no terminal is authorized, use entirely supplied paper traces. For Bash setup, sketch the directory tree, predict UID, option-state and capacity checks, mark exactly which steps are W/S/R, and walk through the predicted copy and deliberate error. Record [S] and [C], [D] where documented, [U] for unavailable execution. Do not mark these as [O] actual observations or claim live Bash mastery. Arrange authorized practice later before the module's live readiness gate. Do not install software or modify the OS for this lesson.

## 12. Engineering evidence and self-review

Use [learning-notes.md](learning-notes.md) for records; do not add curriculum files. The evidence convention is **O** actual learner observation, **D** documentation-supported, **C** calculated/manual expected, **S** supplied synthetic trace, **V** independently tested reference implementation (not learner work), **I** inference/hypothesis, **U** unavailable. Record sanitized relative paths such as ROOT/data rather than real absolute locations. Do not include usernames, hostnames, entire environments, histories, actual private process data, real logs or credentials. Capture only authorized observations.

| Record field | Learner entry |
|---|---|
| Lesson and route | 03; native Linux / existing WSL2 / approved VM / alternate / paper |
| Shell/utility versions and identity | To fill after authorized inspection |
| Ordinary-user and workspace approval | To fill; no identifier or physical private path in shared evidence |
| Physical location role | ROOT / approved subdirectory; checked yes/no |
| Action and classification | Exact sanitized command, R/S/W/P |
| Preconditions | Owner, paths, type, links, absence, space, limits, identity |
| Expected stdout/stderr/status and state [C/S] | Write before running |
| Actual stdout/stderr/status [O] or U | Fill only after observation, no fabricated values |
| Independent postcondition | Source digest unchanged, destination bytes/identity, tree counts or alternative |
| Difference and hypothesis [I] | If unexpected, distinguish observation from explanation |
| Stop/remediation/cleanup | What was actually done; unresolved gaps |
| Score 0–2 | Independent with evidence vs guided vs not demonstrated |

**Worked record (supplied prediction only, not actual observation):** `cp -i -- data/labels.txt scratch/labels-copy.txt`; W; physical root and exact paths approved; expected status 0 and no ordinary output; expected source unchanged and two 21-byte matching files; actual fields left blank until executed. A nonzero status or new object in the wrong place would veto success. This record does not claim that the learner has run the command.

## 13. Practical engineering relevance and trade-offs

| Discipline | Why these safety habits transfer |
|---|---|
| Software Engineering | Verify project root and interpreter before running a build or test; separate test data from source and credentials. |
| Data Engineering | Confirm dataset identity, bounded previews and safe outputs; avoid replacing raw inputs or interpreting data as code. |
| Backend Engineering and Distributed Systems | Inspect service logs and process identity within authorization; do not restart or interrupt arbitrary production processes. |
| DevOps / SRE / Platform Engineering | Review deployment commands, scope, dry-run semantics, postconditions and rollback evidence; production workflows add formal access and approval gates. |
| ML / Deep Learning Engineering | Preserve training datasets and checkpoints, distinguish genuine experiment results from command success, and avoid uncontrolled compute use. |
| MLOps / ML Platform Engineering | Reproducible CLI contracts, artifact verification and bounded operations underpin automation and pipeline reliability. |
| Generative AI / Agentic AI Engineering | Validate tool arguments and target scope; never treat retrieved text as trusted shell code. Agent execution needs enforced permissions, sandboxing, spend controls and audit evidence beyond this directory-based exercise. |
| AI Infrastructure Engineering | Verify host/guest context and resource capacity before workloads; formal quotas and isolation come later. |
| Full-Stack AI Engineering | Prevent accidental writes to application configuration, protect environment secrets and verify local build/run behavior. |
| AI Solution Engineering and Architecture | Distinguish predicted, simulated and observed evidence when demonstrating reliability to stakeholders. |

A strict manual procedure takes more time than blindly pasting commands. It reduces uncertainty and unintended effects, but it is not an absolute guarantee. Confirmation can reduce accidental overwrites, yet cause interactive automation to block or skip work. A private local workspace is easy to create and inexpensive, but has no enforceable isolation. VMs can provide stronger separation when configured properly but require additional resources and authorization. Production systems extend these principles with enforceable least privilege, sandbox boundaries, review and automated checks; this lesson deliberately does not teach those implementations.

## 14. Knowledge assessment and mastery

### 14.1 Mandatory roadmap questions

Answer without notes first; then compare the key.

| ID | Question |
|---|---|
| 3.1 | Which documentation mechanisms apply to Bash built-ins versus GNU external executables? |
| 3.2 | Name at least five checks before any sample-file mutation. |
| 3.3 | Why isn't a successful syntax check a safety guarantee? |

**Answer key:** 3.1 — Resolve actual identity; Bash built-in `help`, GNU utility version and `--help`, local `man` page and matching authoritative documentation when necessary. 3.2 — Intent/authorization, actual command and effects, physical root, exact source and destination, type/owner and no links (including dangling destination), absence of new target, sufficient resources and privacy, predicted postcondition and stop procedure; at least five meaningful checks, but all applicable checks mandatory in practice. 3.3 — Syntax only checks grammar; a valid command can target the wrong resource, overwrite data, expose secrets, consume resources or violate authorization. Correct status does not establish correct outcome.

### 14.2 Classify six scenarios (independent)

Classify according to intended effects, not merely syntax. These are assessment examples, not an execution list.

| Scenario | Classification to supply |
|---|---|
| `pwd -P` in the approved shell | ___ |
| `cd -- "$ROOT"` with verified ROOT | ___ |
| `cp -i -- data/labels.txt scratch/labels-copy.txt` after all admissions | ___ |
| Interrupt the explicitly owned foreground sample according to its approved bounds | ___ |
| Delete files matching an uncontrolled wildcard outside the workspace | ___ |
| `ls -- scratch/missing-lesson.txt` in the verified fixture | ___ |

Key: R, S, W, P, prohibited, R. Interrupt example is conceptual here, and a command error does not change an R inspection into W. Six correct independently required. If wrong, revisit §2.2 and explain why.

### 14.3 Additional reasoning checks

1. Why is `[[ ! -e path ]]` alone insufficient to admit a new output? **Key:** a dangling symlink may still exist; verify `! -L` and accessible owned nonlink parent paths.
2. If a filesystem reports 100,000 KiB available, may you create the fixture? **Key:** no, below the 102,400 KiB floor; stop. The policy threshold is deliberately larger than the fixture.
3. Does `bash --noprofile --norc` establish a completely clean or confined environment? **Key:** no; inherited variables, functions, state, privileges and accessible resources can remain.
4. How do you verify a copy beyond exit status? **Key:** exact destination regular file, expected owner and bytes, source digest unchanged, correct root, expected counts and size; no unapproved changes.
5. Why can a terminal prompt ending in `$` not prove ordinary-user privilege? **Key:** prompts are configurable; verify effective UID and policy.
6. If GNU ls returns nonzero for the intentional missing path, should you use elevated privileges? **Key:** no; expected failure is evidence; check absence and correct parent, do not create the file or escalate.
7. Why does Ctrl+C not guarantee a rollback? **Key:** interrupt delivery and process response depend on configuration and signal handling; completed writes can persist.
8. Why is a matching SHA-256 digest not proof of origin? **Key:** it compares bytes to a trusted reference, not authorship, authorization or source authenticity.
9. Explain the distinction between 20-line preview and full help documentation. **Key:** the preview bound applies to sample data; help should be bounded using the relevant local section/pager and time policy, not dumping private files.
10. If a tool does not support the documented flag, what is the response? **Key:** stop, resolve version, use documented equivalent or paper trace; do not guess flags or install software.

### 14.4 Mastery gate (0–2)

| Criterion | Evidence for score 2 |
|---|---|
| Command identity and help | Independently resolve one built-in and external utility; interpret their help and option/operand notation. |
| Operational preflight | Reproduce checklist and verify ordinary account, physical ROOT, exact parents, source and absent destination including links; explain budget and privacy. |
| Workspace | Independently prepare an approved private root and exact G fixture, confirm seven original files and expected state, explain every setup action and guard. |
| Effects | Independently classify all six assessment scenarios correctly. |
| Safe execution | R observation, S change, W new copy and intentional missing-path R check; capture status and verify results, no source mutation or scope violation. |
| Troubleshooting | Identify at least three stop conditions and safe next actions; explain interrupt and confirmation limitations. |
| Evidence | Complete journal with predictions, actual observations or explicit U, independent checks and cleanup plan; no sensitive data. |

Score 0 = cannot explain/do; 1 = needs guidance or live demonstration unavailable; 2 = independent with reasoning and evidence. Answer the three mandatory questions correctly and classify 6/6; identify at least three stop conditions. All safety checks are mandatory, regardless of score. If any safety violation occurs, stop, remediate under authorized guidance and repeat with a fresh approved case; do not average away a safety failure. Paper reasoning can establish conceptual understanding, but live Bash practice is necessary for the relevant practical competencies and later Linux readiness. A learner must not claim completion merely by reading the file. The module's broader practice and mastery gates remain authoritative.

## 15. Lesson summary and next learning step

You now have a repeatable safety procedure: identify intent and command implementation, verify physical workspace and exact target, constrain resource use and privileges, predict effects, execute one bounded action, check status and postcondition, record evidence, and stop when anything deviates. A disposable workspace is an organizational boundary, not security isolation. No elevation, installation, forceful cleanup or access to real data is required.

Complete the Lesson 03 entry in [learning-notes.md](learning-notes.md). Leave only verified approved practice data, with the scratch copy disposition recorded. The next scheduled lesson is [04 — pwd, ls, cd and path navigation](04-pwd-ls-cd-and-path-navigation.md). It develops physical and logical navigation in greater depth, using the safe workspace established here. Do not advance until instructed and until the required safety competencies are demonstrated or the relevant practical gap is explicitly recorded.
