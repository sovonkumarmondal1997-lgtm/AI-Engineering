# 01 — Terminal, Shell, Console and Command-Line Interfaces

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**File:** `01-terminal-shell-console-and-command-line-interfaces.md`  
**Version:** 1.0  
**Learning depth:** M — foundational independent mastery; A — awareness; D — deferred implementation.

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Next lesson](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md)

## 1. Introduction: from clicking to commanding

Imagine that you have a folder containing eight lines of fictional application logs. You want to inspect its first two lines. In a graphical file manager, you might open the folder, open the file in a text editor and look at the first two lines. A command-line utility can instead accept the filename and the number of lines you want, then return those lines as text.

Both approaches ultimately depend on executable software and the operating system. The difference is how you communicate your intention. The graphical interface uses visual controls. A command-line interface uses text instructions and arguments. Learning the command line means learning to express an operation precisely, understand what software interprets it, predict its consequences and verify its results.

This lesson explains the layers involved, rather than asking you to memorize a collection of commands. A terminal window does not itself know how to list files, a shell is not the operating system, and a command returning successfully does not prove that you achieved the correct engineering outcome.

### 1.1 Why this matters

Engineers routinely need to inspect application logs, launch programs, select interpreter environments, check file locations, diagnose failures and repeat operations consistently. Text commands can make these actions explicit and repeatable, and later can be composed into automated workflows. However, they can also operate on the wrong data or trigger unintended changes. The foundational habit is **predict → check scope → execute → observe → verify**, not copy and paste.

## 2. Prerequisites, outcomes and study boundaries

Recall these earlier modules; revisit them if you cannot explain the relevant concepts in your own words.

| Prior module | Knowledge used here |
|---|---|
| `01-Computer-Systems-and-Digital-Literacy/` | Input, output, applications, operating systems, hardware and abstraction layers. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Text encoded as bytes; LF (line feed) represents a newline in the selected fixtures. |
| `08-Operating-Systems-and-Process-Management/` | Program versus process, parent and child processes, kernel services and exit status. |
| `10-Filesystems-Files-and-Data-Formats/` | Files, directories, relative paths, permissions and file descriptors. |

Read the module [README](README.md), complete its entry diagnostic and prepare the Lesson 01 entry in [learning-notes.md](learning-notes.md). No coding experience or prior Linux administration is required.

### 2.1 Recall check

Before continuing, answer without notes:

1. What is the difference between an operating system and an application?
2. What is the difference between a program stored on disk and a process?
3. What does an operating system kernel do?
4. What is a working directory, and how does a relative path depend on it?
5. What is a file descriptor?

Check: an OS manages resources and provides services; an application uses them. A program is a set of instructions or executable representation, while a process is a running execution context. A kernel is the privileged core of an OS. A working directory provides a starting point for resolving ordinary relative paths. A file descriptor is a process-local numeric reference to an open I/O object on Unix-like systems. If any answer is unclear, revisit the relevant module before attempting live practice.

### 2.2 Learning objectives

After this lesson, you should independently be able to:

- Distinguish terminal, terminal emulator, console, shell, command-line interface (CLI), graphical user interface (GUI) and executable program.
- Identify the role of terminal software, shell interpretation, operating system process management and hardware.
- Recognize a command prompt without typing prompt characters, and explain why prompt appearance is not evidence of privileges.
- Identify a command name, option, option value, option terminator and operand.
- Distinguish a shell built-in, alias, function and external utility.
- Trace a simple command from input through parsing, expansion, resolution, execution, output and status.
- Explain why an ordinary child process cannot change its parent's working directory, and why `cd` is usually a shell built-in.
- Predict a simple formatted output and its status, and verify command identity in an approved Bash session.

| Depth | Scope |
|---|---|
| M | Layer distinctions, prompt, command words, command identity, simple execution trace, output vs status, safe evidence. |
| A | Pseudoterminals, noninteractive shells, process-image replacement, inherited descriptors. |
| D | Terminal protocols, detailed shell grammar, complex expansions, process creation implementation, job control, scripting and administration. |

## 3. Interfaces, terminals, consoles and shells

### 3.1 Graphical and command-line interfaces

An interface is a boundary through which a person or program interacts with a system. A GUI presents windows, buttons, menus and other graphical controls. A CLI accepts text-based instructions, typically including a command name and optional arguments.

| Dimension | GUI | CLI |
|---|---|---|
| Input | Clicks, touch and typed fields | Typed command text or arguments supplied by another program |
| Feedback | Windows, dialogs, visual state | Often text, diagnostics and completion status |
| Discoverability | Menus can reveal available actions | Help and documentation are especially important |
| Repeatability | Manual steps can be difficult to reproduce exactly | Explicit arguments can be recorded, reviewed and repeated |
| Automation | Possible through dedicated interfaces or automation tools | Commands are often designed for composition and unattended use |
| Risk | A wrong button can change important state | A wrong path, option or command can change important state |

Neither interface is inherently safer, faster or more powerful in every situation. A terminal window can itself be part of a GUI. A CLI can run without any visible terminal. Some GUI applications and CLI tools use the same underlying libraries and OS services.

### 3.2 Terminal and terminal emulator

Historically, a terminal was a device through which a person entered characters and received output from a computer. A modern **terminal emulator** is software that provides a similar interactive input/output experience, commonly in a window or tab. It can render text, handle keyboard input, display colors and support scrolling. It typically hosts or connects to another program, often a shell.

Examples of terminal applications include Windows Terminal and Terminal on macOS. These applications are not themselves Bash or PowerShell. One terminal application may host different shells in separate tabs, and can also host a non-shell command-line application.

A terminal is not required for every program. A scheduled task, backend service or automated build can run without an interactive window. The presence of a terminal also does not guarantee that a shell is currently accepting input: a foreground program might be reading input instead.

### 3.3 Console

A console can refer to a physical or logical interface for direct interaction with a system, such as its system console or a virtual console. In everyday conversation, people may call a terminal window a console. Context matters: a system console, terminal emulator, programming-language interactive console and shell are not necessarily the same component.

Do not open a privileged system console for this lesson. The relevant concept is the distinction between a system interaction endpoint and the program interpreting commands.

### 3.4 Shell

A shell is a command interpreter. It receives command text, interprets shell language syntax, performs relevant expansions, decides how to resolve a command name, and executes built-in operations or arranges execution of other programs. It also manages aspects of the execution environment, such as the current directory, variables and command completion status.

Bash (Bourne Again SHell) and Zsh (Z shell) are examples of Unix-like shells. PowerShell is a different shell and automation environment with its own language and command model. Linux is an operating-system kernel, not a shell; a Linux distribution supplies the kernel together with user-space programs and other components. Platform selection and compatibility are the subject of Lesson 02.

### 3.5 Comparison and identification

| Term | Responsibility | Example or role | Not the same as |
|---|---|---|---|
| Terminal emulator | Presents and transfers interactive text I/O | Windows Terminal, macOS Terminal | Shell or kernel |
| Shell | Interprets command language | Bash, Zsh, PowerShell | Terminal window or entire OS |
| Console | System interaction endpoint; meaning depends on context | System console, virtual console | Necessarily a graphical terminal emulator |
| CLI | Text-command interaction model | A program accepting arguments | A particular terminal application |
| GUI | Graphical interaction model | File manager | Necessarily an alternative implementation of all CLI features |
| Utility | Performs a specific task | GNU `ls`, GNU `head` | Necessarily a shell built-in |
| Kernel | Manages protected resources and exposes OS services | Linux kernel | Command-language interpreter |

**Checkpoint:** if Windows Terminal displays a Bash session, which component parses a Bash command? Bash. Which component provides the graphical window? Windows Terminal. Which component enforces Linux file access within the Linux environment? The Linux kernel, with the applicable filesystem and permission mechanisms. This is a conceptual distinction, not an instruction to configure WSL.

## 4. Architecture: how the pieces communicate

### 4.1 Five-layer model (M)

The following is a simplified model of an ordinary interactive Unix-like session. The utility branch is optional: a built-in may be handled directly within the shell process. Arrows show the direction of a request; results flow back through the appropriate channels.

```text
1. Human
   keyboard input / intention
          |
          v
2. Terminal emulator
   input handling and text presentation
          |
          v
3. Shell (e.g., Bash)
   parse -> expand -> resolve -> execute
          |
          +--> Built-in operation in shell context
          |    (e.g., cd changes shell's working directory)
          |
          +--> External utility in a typical child process
               (e.g., ls requests directory entries)
                        |
                        v
4. OS kernel and services
   system calls, scheduling, memory, file access checks
                        |
                        v
5. Hardware resources
   CPU, RAM, storage and devices
```

The shell and the external utility are user-space programs. They request kernel services when needed; the CPU executes their instructions. The kernel controls protected operations and resource access. Not every request causes physical disk I/O: information may already be cached in memory. Hardware does not interpret Bash syntax directly.

The terminal emulator can present output from the shell itself or from a program started by the shell. Output does not necessarily pass through the shell as a text-processing stage: the program may write directly to an inherited terminal-associated descriptor. Distinguish output bytes from the shell's record of command completion.

### 4.2 Pseudoterminal awareness (A)

A pseudoterminal (PTY) is a software-provided pair of connected endpoints used to implement terminal-like communication on Unix-like systems. A typical terminal emulator communicates using one endpoint; the interactive shell and its programs use the other terminal-associated endpoint. The terms master and slave are historical API terminology for the two endpoints. A PTY is not a shell, and not every execution environment has a PTY.

```text
keyboard -> terminal emulator -> PTY master -> kernel PTY -> PTY slave
                                                               |
                                                        shell / program
                                                               |
text display <- terminal emulator <- PTY master <- kernel PTY <-+
```

This model omits terminal-driver buffering, line discipline, control sequences and signal details. It describes a typical Linux arrangement, not the implementation of all Windows or remote terminal sessions. A terminal emulator handles presentation; a shell interprets commands; the terminal subsystem connects I/O. Terminal protocol internals are deferred.

### 4.3 Program versus process (M)

A program on disk is not executing merely because it exists. A process has an execution context: address space, process identifier (PID), credentials, open descriptors and other state. A shell is ordinarily itself a process. Running an external command from an interactive shell commonly involves a child execution context that runs the selected program.

At a conceptual Linux level, a shell can create a child process and arrange for the child to replace its program image with another executable using an exec-family operation. `execve` replaces the executing process image; it does not itself create a new PID. Process creation methods and optimizations vary. Do not memorize the simplified fork/exec model as an invariant of every command or shell.

## 5. The command prompt

The prompt is a shell-controlled ready indicator in an interactive session. It may display the current account, hostname (computer name), current working directory and a final symbol. It may also contain colors, timestamps or application-specific information.

This is an invented teaching display, **not a command to type**:

```text
learner@lab-host:~/cli11.example$
|      |         |              |
user   host      location       conventional prompt marker
```

- `learner` is a fictional account name; `@` visually separates it from `lab-host`.
- `:` here separates the host display from the directory display.
- `~` conventionally represents the home directory in many Unix-style prompts.
- `/` separates path components in the Unix-like example.
- `$` often appears for ordinary users; `#` often appears for privileged users in common configurations.

These are customizable display conventions, not privilege checks. `$` can also have a different syntactic meaning inside actual shell input. Do not type a leading prompt marker when copying a command. Do not share a screenshot showing a real username, hostname, working path or other sensitive details.

On Linux, `id -u` reports the effective numeric user ID (UID); 0 means root in the observed execution context. A nonzero UID does not prove that every operation is authorized or that every environment boundary is secure. A prompt may be inaccurate, customized or misleading. If the actual session is elevated, unfamiliar or not approved, do not run practice commands. Use paper traces instead.

A prompt normally returns after a foreground command completes in an interactive shell. If a command is waiting for input, do not assume it is the shell prompt. Never type another command into an unidentified prompt.

## 6. Command anatomy: turning intention into arguments

A simple command commonly consists of a command name and zero or more arguments. The shell interprets the shell syntax and constructs words; the command generally interprets its own options and operands. Some shell syntax represents operators rather than arguments.

### 6.1 Terms

| Term | Meaning |
|---|---|
| Command name | Word that identifies the operation or program to resolve. |
| Argument | A word/value supplied to a command after shell processing; the term can be used broadly to include options and operands. |
| Option | An argument that requests a particular behavior under the command's own syntax. |
| Flag | Common informal term for an option, often one enabling a behavior without a separate value. |
| Option value | Data associated with an option, e.g., the number of lines to display. |
| Operand | Data or object the operation acts on, e.g., a filename. |
| Operator | Shell syntax controlling execution or I/O rather than being passed as an ordinary word in that context. |

### 6.2 Worked paper trace: directory listing

**Context:** Bash 5.x with GNU `ls`; relative to the verified case G root. This example is **paper-only until Lesson 03 has established the approved workspace and the case G fixture exists**. It does not request elevated privileges or write files.

```bash
ls -l -- data
```

| Word | Interpretation |
|---|---|
| `ls` | Command name; commonly resolves to GNU directory-listing utility in the selected environment. |
| `-l` | Lowercase letter L; requests long-format output. |
| `--` | Option terminator recognized by this GNU utility. |
| `data` | Directory operand relative to the current directory. |

The shell recognizes four words in this simple example. GNU `ls` interprets `-l` and `--` and lists the directory's ordinary visible entries in long format. It does not change the shell's current working directory. In case G the visible file names are `labels.txt`, `name with space.txt`, `note.txt` and `numbers.txt`; hidden `.note` is omitted by default. Exact listing order, presentation and metadata depend on locale, configuration and implementation. Under the roadmap's C locale and default GNU behavior, the visible names sort in the order above. No exact timestamps, allocated-block totals or ownership are predicted.

### 6.3 Worked paper trace: selecting the first two lines

**Context:** GNU `head`, Bash 5.x, approved case G root; `logs/events.log` is the trusted LF-terminated fictional log supplied later. No state mutation of the input is intended. Do not execute before fixture preparation.

```bash
head -n 2 -- logs/events.log
```

```text
Word 1: head            command name
Word 2: -n              option selecting line count
Word 3: 2               value of -n
Word 4: --              end of options for GNU head
Word 5: logs/events.log file operand relative to ROOT
```

The shell does not interpret `2` as a line count itself. It supplies the text `2` as an argument. GNU `head` interprets it in association with `-n`. The slash separates the directory and filename in the operand. The log's `|` characters are field delimiters in the file's content, not shell operators, because the utility reads those bytes from the file rather than parsing them as shell instructions.

Expected stdout for case G [C/S]:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
```

Expected stderr: empty under the stated assumptions. Expected status: 0. Both lines have a trailing LF. If a file is missing or inaccessible, the actual result may differ; GNU `head` normally returns nonzero on failure. Do not invent a fixed error string or retry with elevated permissions. An output consisting of two lines from a different file would not meet the intended requirement, even with status 0.

### 6.4 Reading usage notation

A documentation synopsis might use the following metanotation (not executable):

```text
head [OPTION]... [FILE]...
```

Brackets indicate optional material in this synopsis; ellipses indicate repetition. `OPTION` and `FILE` are placeholders, not literal tokens to paste. Option syntax varies by command. `--` is understood by many GNU utilities but is not an automatic shell delimiter for every command, and not every command accepts it. Later lessons cover help and platform-specific differences.

## 7. Four kinds of command resolution

A command name does not uniquely identify a program file. In the selected Bash environment, a simple command may be affected by aliases and may ultimately resolve to a function, built-in or executable.

| Kind | What it is | Introductory example or conceptual role |
|---|---|---|
| Built-in | Operation implemented by the shell itself | `cd`, Bash `type`, Bash `printf` |
| Alias | Shell-level textual abbreviation expanded in eligible command positions while reading input | A custom alias for a longer listing command; do not create one here |
| Function | Named group of shell commands | A named reusable reporting routine; definition and execution deferred |
| External executable | Program located outside the shell implementation | GNU `ls`, GNU `head` |

An alias is not an executable file, and a function is not necessarily a separate process. A function ordinarily runs in the calling shell's context, although constructs such as pipelines or subshells can change the execution environment. An alias can change the command text before later resolution; it is not simply the first step in a runtime executable search.

### 7.1 Simplified resolution in ordinary Bash

```text
command input
  |
  +--> read/parse and eligible alias expansion
  |
  +--> word expansion and preparation of simple command
  |
  +--> name contains no slash?
         |
         +--> yes: function -> built-in -> executable search
         |         (first applicable match in ordinary Bash;
         |          executable lookup may use a cached location)
         |
         +--> no: pathname-based execution, subject to OS checks
```

This is a simplified normal Bash model, not a complete grammar. POSIX mode, special built-ins, command modifiers, shell configuration and other contexts can affect behavior. PATH is an environment variable containing an ordered list of directories used in executable search; its detailed treatment belongs to Lesson 12. Do not edit PATH or create aliases/functions to demonstrate resolution in this lesson.

### 7.2 Why `cd` is a built-in

The working directory is process state, not a universal setting shared by all programs. A parent and its ordinary child initially have related working-directory state, but the child changing its own directory does not change the parent's.

```text
Before: shell working directory = ROOT
         |
         +--> child initially starts with ROOT
                   child changes its own directory to ROOT/data
                   child exits
After:  shell working directory = ROOT

Ordinary direct built-in cd:
Before: shell working directory = ROOT
         shell executes built-in cd in its own context
After:  shell working directory = ROOT/data (if operation succeeds)
```

This is a paper trace, not an instruction to navigate now. The later navigation lesson demonstrates `cd` under the safety contract. `cd` inside a subshell or other separate execution context need not change the original shell. `pwd` reports the working directory; it does not change it.

### 7.3 How to identify a command

Bash `type` describes how the shell recognizes a name. `type -a` displays recognized candidates, which may include more than one executable path and shell definitions. Bash `command -v` reports how a name is interpreted in the current context; it does not always print a filesystem path. Neither invocation executes the named target utility. Inspect the output locally, and stop if a surprising alias, function or path appears. These inspections establish current resolution, not trust or provenance of the underlying software.

## 8. Internal execution mechanism and standard streams

### 8.1 Execution workflow (M)

Consider the `head` paper example from Section 6.3. Assume an ordinary foreground external invocation with the verified GNU utility and the correct fixture.

| Step | Component | Action |
|---:|---|---|
| 1 | Terminal emulator | Transfers keyboard input to the interactive session. |
| 2 | Shell | Reads shell syntax and recognizes words; applies relevant expansions. |
| 3 | Shell | Resolves the name `head`; establishes execution environment and applicable descriptors. |
| 4 | Shell / kernel | Typically arranges a child execution context, loads the selected executable and supplies arguments and environment. |
| 5 | Utility | Interprets its own options, requests access to the named file and processes its bytes. |
| 6 | Kernel | Enforces relevant permissions and supplies file/process/I/O services; schedules execution. |
| 7 | Utility | Emits selected text to stdout or diagnostics to stderr as appropriate, then completes. |
| 8 | Shell | Observes foreground completion and records the resulting shell status; typically shows another prompt. |

The utility may buffer or read more bytes internally than the exact two lines printed. The operation is a bounded output selection, not a guarantee about internal I/O behavior. No direct hardware access or privilege escalation is necessary.

### 8.2 Standard input, output and error (introductory preview)

Unix-like processes conventionally use three numbered file descriptors for standard I/O:

| Descriptor | Name | Typical purpose |
|---:|---|---|
| 0 | stdin — standard input | Receives input data when the program reads it. |
| 1 | stdout — standard output | Carries normal result data. |
| 2 | stderr — standard error | Carries diagnostic information. |

A file descriptor is a numeric handle within a process. The descriptor's destination or source may be a terminal, file, pipe or another I/O object; it can also be closed. In a typical interactive session all three may be attached to the terminal, making normal output and diagnostics appear in one window. They are still distinct channels.

```text
terminal-associated input -----> fd 0 (stdin)   |
                                                | command process
terminal-associated output <---- fd 1 (stdout)  |  -> result data
terminal-associated output <---- fd 2 (stderr)  |  -> diagnostics
                                                 
command completion status -----> shell's status record
                                 (not a fourth I/O stream)
```

For `head` with a filename operand, the utility opens that named file; it need not read the data from stdin. Its selected result is written to stdout. Standard streams and redirection are explored in Lessons 09 and 10. Do not type stream redirection or pipes from unfamiliar examples yet.

### 8.3 Exit status: did the operation succeed?

The shell records a numeric status for a completed command or execution construct. For ordinary success, status 0 is conventional; nonzero statuses have command-specific meaning. Bash exposes the most recent foreground pipeline's status through `$?`. For this lesson's simple commands, that means the status of the immediately preceding command. Detailed pipeline and signal-status cases are deferred.

The result text, diagnostics and status are different evidence:

- A command can produce no normal output and succeed.
- A command can emit output and still fail.
- A command can emit a diagnostic even when it returns success, depending on its implementation.
- A command can succeed at an unintended operation or wrong input.

Always interpret status together with input identity, command identity and expected result. Capture `$?` immediately; running another command first can replace the value. It is a shell expansion, not an error log, and the number is not automatically printed by the terminal.

## 9. Safe worked practice and command cards

### 9.1 Execution admission for Lesson 01

The module uses GNU Bash 5.x and GNU Coreutils on an already supported Linux environment; the roadmap's reference profile is Debian GNU/Linux 13, Bash 5.2.37 and Coreutils 9.7. These are a selected reference profile, not a claim of the latest versions or identical behavior on every system. Assume ordinary nonroot access, a trusted existing shell with no unexpected command overrides, and standard interactive stdout/stderr. Case-specific examples also assume C locale and the exact LF fixture. No package installation, OS replacement, remote access or configuration changes are required.

**Sequence rule:** Lesson 03 establishes the private disposable root and full preflight. Read all examples now and solve their predictions on paper. If you have an already approved, nonroot Bash session, you may make the fixture-independent read-only observations below only when permitted, in an approved ordinary working directory. Do not create the sandbox early. If the session is unavailable, unfamiliar, elevated, or restricted, mark live observations U (unavailable) and revisit after Lessons 02–03. Do not enter GNU commands into PowerShell or a different shell and assume equivalence.

All command cards in this section inherit these constraints:

- R = read-only inspection (may have incidental OS effects such as caches); S = session-local state. Every card updates the shell's transient last-status state, but none intentionally creates files or changes configuration. No elevated privileges. File-based demonstrations remain paper-only until authorized case G exists.
- Inspect one command at a time. A normal observation completes in seconds. Stop an owned foreground observation if it exceeds 10 seconds, asks for unexpected input or produces unfamiliar output. Use Ctrl+C only for the owned foreground operation when appropriate; it requests interruption, not guaranteed termination.
- No filesystem-wide scans, personal logs, full environment dumps, credential inspection or stress workloads. Preview no more than 20 lines. The module fixture budget is at most 64 files, 16 KiB per file, 2 MiB logical total, at most three directory levels per search and at least 100 MiB available before fixture creation. None of the fixture-independent commands requires fixture creation, storage writes or a workload benchmark. Do not execute anything to satisfy a resource check if the environment is not approved.
- Do not record actual absolute paths, account names, hostnames or private alias/function definitions. Record the command category, version, expected result and redacted observation in the journal. Do not copy terminal prompt symbols.

### 9.2 Card A — Identify effective privilege and shell version (R)

Task: confirm the Linux reference context rather than infer it from the terminal's appearance. No sample input files required. Run separately in an already approved ordinary-user Bash session only; first ensure the shell environment is trusted and known.

```bash
id -u
```

`id` is the GNU identity utility in the reference profile; `-u` selects the effective UID by default. Expected stdout: one decimal UID, not predetermined. Expected status: 0 when it succeeds. If it prints 0, fails, or reports unfamiliar behavior, stop and use paper exercises. Do not disclose the actual identifier; record only whether it was nonzero in the approved context. A nonzero result is necessary but not sufficient for authorization.

```bash
bash --version
```

`bash` names an executable; `--version` requests Bash version information without starting an interactive nested shell. Expected: version text, normally beginning with `GNU bash, version` in the reference implementation. Expected status: 0. This identifies the Bash executable invoked by this name, not necessarily the interpreter of the current session. Confirm the selected shell from the known terminal/session configuration; Lesson 02 covers route selection. No input data or cleanup required. If Bash is unavailable, do not install it now. Use the supplied trace.

### 9.3 Card B — Identify built-in and executable candidates (R)

Task: recognize the kind of command without running the target. Bash built-ins, no fixture, no new files. The approved working directory remains unchanged.

```bash
type cd
```

`type` is a Bash built-in; `cd` is the name to inspect. Expected output in an unmodified English-language Bash session [C]:

```text
cd is a shell builtin
```

Expected status: 0. If `cd` is described as a function or alias, record the discrepancy and do not run it. Do not override or remove the customization.

```bash
type -a ls
```

`-a` requests all recognized locations or forms for `ls`. A possible display [S] is `ls is /usr/bin/ls` and `ls is /bin/ls`; these paths and number of entries are not guaranteed. Merged system directories may refer to the same underlying executable. Expected status: 0 if at least one requested name is found. Stop on an unexpected definition or unfamiliar location; no cleanup required.

```bash
command -v ls
```

`command` is a Bash built-in; `-v` reports resolution information; `ls` is the inspected name. A possible result [S] is `/usr/bin/ls`. It can differ due to PATH or shell customizations. Expected status: 0 when the name is found; otherwise nonzero. Compare the category with the preceding `type -a` result. Record only a sanitized command type/path role, not private path details. Do not execute the target on the basis of this check alone.

Independent cross-check: use `type cd` to identify the shell operation and `type -a ls` plus `command -v ls` to identify the expected external utility. The inspection results describe this session only.

### 9.4 Card C — Formatted text and immediate status (R/S)

Task: predict one line of output and distinguish it from completion status. Bash built-in `printf` in the selected Bash, no input files, no redirection, no write to workspace. Check the command identity if uncertain; use paper only if an unexpected override is found. Enter the two lines separately with no intervening command.

First:

```bash
printf '%s\n' 'hello terminal'
```

`printf` formats output according to a format argument. Single quotes instruct Bash to preserve the enclosed characters as one word rather than split on its space or interpret the backslash. The format `%s\n` contains `%s` (string placeholder) and `\n` (newline escape interpreted by `printf`); the quotes themselves are shell syntax and are removed before the command receives the arguments. `hello terminal` is one string argument, not two. Detailed quoting is deferred to Lesson 11.

Expected stdout [C]:

```text
hello terminal
```

The displayed line is terminated by LF (one byte in the selected ASCII-compatible encoding). Expected stderr: empty. Expected command status: 0 assuming normal output succeeds.

Immediately afterward:

```bash
printf '%s\n' "$?"
```

Double quotes retain the expansion as a single word. `$?` is Bash's special parameter for the most recent foreground pipeline status; here the previous simple `printf` is that pipeline. The second `printf` prints the previous status. It also has its own status, normally 0, which becomes the new status after execution. Do not confuse these two values.

Expected stdout [C] under successful first-command conditions:

```text
0
```

If output is different, check that the shell is Bash, quotes are plain ASCII single/double quotes, the format includes one backslash before `n`, and there was no intervening command. Do not silently replace the observed status with 0. Record the mismatch and investigate only within the approved context. No cleanup necessary.

### 9.5 Card D — Observe the current directory (R)

Task: distinguish inspection from mutation. Bash `pwd` in the approved session, no input files or privileges. No particular absolute path is predicted.

```bash
pwd
```

`pwd` means print working directory. It normally reports an absolute directory representation; Bash's default logical behavior can preserve symbolic-link components in appropriate contexts. It does not change the working directory. Expected status: 0 if reporting succeeds. Compare locally with your known session location, but write only a role such as `approved-directory` in notes. A reported path is not yet the module's verified physical sandbox root. Lesson 04 covers `pwd -P` and path navigation. If output is surprising, stop; no cleanup needed.

### 9.6 Independent transfer task (paper first)

Predict the output and previous-command status for the following additional fixture-independent example. Under the same admission, Bash and output assumptions as Card C, it may later be run as two individual commands. It uses no new file, privilege or working-directory change.

```bash
printf '%s\n' 'learning shell'
```

```bash
printf '%s\n' "$?"
```

Expected answer after prediction: one line `learning shell` followed by LF, then one line `0` followed by LF if the first command succeeded. The second line is not proof that the correct application or dataset was selected; here verification also checks the exact string. Do not treat predicted outputs as your observations.

## 10. Interactive versus noninteractive execution (A)

| Aspect | Interactive shell | Noninteractive shell |
|---|---|---|
| Main use | Human-driven commands and investigation | Execute supplied commands or scripts without a prompt-driven human workflow |
| Prompt | Normally displays a ready indicator | Normally no interactive ready prompt |
| Input | Often terminal keyboard input | May come from a script, command string or another controlled source |
| Terminal | Common but not sufficient to define interactivity | May have a terminal or run without one |
| Safety | Human may review each step | Automation must explicitly validate inputs, permissions, results and failures |

A script is text containing commands for an interpreter. Noninteractive execution can be valuable for repeatable work, but it does not automatically make commands safe. Interactive and noninteractive shells can load different configuration, expand aliases differently or apply different control behaviors. Script execution and startup rules are deferred; do not create or execute a script for this lesson.

## 11. Troubleshooting and common misconceptions

| Symptom or belief | Explanation | Safe response |
|---|---|---|
| “I opened Terminal, so I must be using Bash.” | A terminal can host different shells. | Confirm the selected session; use Lesson 02 if uncertain. |
| “The prompt ends in `$`, so it is safe.” | Prompts are customizable. | Confirm ordinary identity and authorization; stop if elevated. |
| “Command not found means Linux is broken.” | Name resolution, spelling, availability or configuration may differ. | Check the name and environment; do not install or edit PATH yet. |
| “`ls` always means the same executable.” | Aliases, functions, utilities and platform defaults differ. | Inspect resolution using the documented Bash tools. |
| “`type` executed the program I inspected.” | It reports interpretation of a name. | Separate inspection from actual execution. |
| “Every command starts a new process.” | Shell built-ins and functions may execute in the shell context. | Trace both branches of the execution model. |
| “The shell sends every output line back through itself.” | Programs can write directly to inherited descriptors. | Trace data destinations separately from status handling. |
| “No output means error.” | Some successful operations are intentionally silent. | Check documented result and immediate status. |
| “A zero status proves my task is correct.” | It reports success under command-defined criteria, not your intent. | Verify command identity, input and expected output. |
| “The example returned 0; my actual result must also be 0.” | Conditions and execution can differ. | Record the observed result, not a supplied expected value. |
| “A shell error should be fixed by running as administrator.” | Extra privilege may expand damage and does not correct an incorrect path or syntax. | Stop, inspect the cause and use authorized alternatives. |

When a read-only example differs from expectation, use the following diagnosis order: confirm the selected shell and approved context → inspect command identity → check literal syntax and option assumptions → check input identity if relevant → compare actual output/status → record discrepancy and revisit. Do not blindly retry, suppress errors or change system state.

## 12. Engineering applications and trade-offs

| Discipline | How Lesson 01 transfers |
|---|---|
| Software Engineering | Identify the interpreter and arguments used to launch tests and tools. |
| Data Engineering | Understand how text utilities accept input paths and produce data, before constructing pipelines. |
| Backend Engineering and Distributed Systems | Distinguish application output, diagnostics and process completion in service operations. |
| DevOps, SRE and Platform Engineering | Review explicit commands and verify outcomes rather than rely on visual success. |
| Machine Learning and Deep Learning Engineering | Identify the executable and inputs used to start a training or evaluation experiment. |
| MLOps and ML Platform Engineering | Reason about CLI contracts and status evidence for lifecycle workflows. |
| Generative AI and LLM Engineering | Understand how inference applications expose configuration, input and output boundaries. |
| AI Agent and Agentic AI Engineering | Recognize why a generated command string must not be automatically executed; authorization, argument validation and isolation matter. |
| AI Infrastructure Engineering | Separate terminal presentation from host/guest process execution and resource access. |
| Full-Stack AI Engineering | Distinguish development terminal, backend process and visible application interface. |
| AI Solution Engineering and Architecture | Communicate a reproducible operation, its prerequisites and evidence without misrepresenting success. |

**Trade-offs:** command-line workflows can be compact, reviewable and composable, but have a learning curve, shell-specific interpretation and potentially powerful effects. Visual interfaces may be clearer for exploratory or sensitive manual changes, but can conceal implementation details. For automation, explicitly specified command arguments and verified environment contracts matter more than terminal appearance. A logged command must exclude secrets and still be interpreted in its original environment. These are foundational principles; production automation and agent execution controls are downstream topics.

## 13. Knowledge assessment and independent mastery

Close the earlier sections before answering. Perform practical observations only under Section 9 admission, or use paper results and record U for pending live work.

### 13.1 Required roadmap mastery tasks (three independent tasks)

1. Draw and label the five layers from human to hardware. Add a built-in branch, an external-utility branch, and arrows for output and completion status. Explain why output is not necessarily processed by the shell.
2. Label every word in `head -n 2 -- logs/events.log` as command, option, option value, option terminator or operand. Predict the first two case G lines and explain who interprets `-n`.
3. Explain why `cd` is typically a built-in. Compare a child changing its own directory with the shell changing its own working directory. Identify one built-in and one external utility using command identity observations or a paper trace pending live verification.

### 13.2 Additional reinforcement questions

1. Name the component that displays a terminal window and the component that parses Bash syntax.
2. Is a console always a shell? Explain.
3. Can a command-line application run without a visible terminal?
4. Differentiate an alias and a shell function from an external utility.
5. Explain why a dollar-sign prompt is not a reliable privilege indicator.
6. What do stdin, stdout and stderr conventionally correspond to in Unix-like processes?
7. Does `execve` itself create a new process identifier?
8. What exactly does the second `printf` in Card C print, and why must it follow immediately?
9. Give a scenario where a command returns 0 but the engineering goal is not met.
10. What should you do if the expected Bash environment is unavailable?

### 13.3 Answer guide — consult only after attempting

Required task 1: human → terminal emulator → shell → kernel/OS services → hardware, with external execution or built-in handling at the shell layer. Programs may use inherited terminal descriptors to send output; command completion is separately observed by the shell. A good drawing distinguishes conceptual layers from process boundaries.

Required task 2: `head` command; `-n` option; `2` option value; `--` GNU option terminator; `logs/events.log` operand. GNU `head`, not the shell, interprets the number of lines. The lines are `09:00|INFO|api|200|12` and `09:01|ERROR|worker|503|80` with LF endings under case G assumptions.

Required task 3: current working directory is process-specific. An ordinary child changing its own directory does not mutate the parent's directory. A direct Bash built-in `cd` can change the shell's own context. Expected classifications in the reference session: `cd` built-in; `ls` GNU external utility. Customized environments can differ; report actual resolution instead of assuming it.

Reinforcement answers:

1. Terminal emulator; Bash shell.
2. No. Console describes an interaction endpoint or contextual term; a shell is a command interpreter.
3. Yes. Automation or another program can invoke a CLI without a human terminal.
4. Alias: eligible text substitution while reading commands; function: named shell command group; external utility: separate executable program.
5. A prompt is customizable. Check actual effective UID and authorized context instead.
6. fd 0 input, fd 1 normal output, fd 2 diagnostics, by convention.
7. No. It replaces the current process image; process creation is separate.
8. It prints the previous simple command's status (expected 0 for successful output). Intervening commands can change `$?`.
9. Reading a different log file successfully could return 0 but provide incorrect evidence for the intended dataset.
10. Use supplied paper traces; mark unavailable live evidence U. Do not install or elevate; arrange approved practice after the appropriate later lessons.

### 13.4 Learning journal and completion gate

Complete the Lesson 01 entry in [learning-notes.md](learning-notes.md). For each relevant command, record its purpose, expected result, observed result or U, immediate status where applicable, actual environment/utility identity, safe input role, independent verification and one corrected misconception. Classify expected calculations/outputs C, supplied data S, actual learner observations O, documentation-supported knowledge D, independently tested reference behavior V, inference I and unavailable U. Do not use supplied text or author results as evidence of your own execution.

Use the module's mastery scale:

| Score | Meaning |
|---:|---|
| 0 | Cannot explain or perform the task. |
| 1 | Can explain or perform with guidance; or required live observation is pending. |
| 2 | Independently explains and demonstrates with valid reasoning and evidence. |

Lesson 01 core gate:

- [ ] All three required roadmap tasks answered independently (3/3).
- [ ] Correctly predict the first and second `printf` outputs and distinguish previous status from current command status.
- [ ] Correctly identify a built-in and an external utility in the selected Bash environment.
- [ ] Explain why a successful command can still be wrong for the intended task.
- [ ] Recognize prompt symbols and verify privilege without treating appearance as authorization.
- [ ] Journal includes independent evidence or explicitly identifies pending live work; no fabricated observation or private data disclosure.
- [ ] No safety violations.

If a conceptual task fails, revisit the corresponding section and repeat it without notes using a fresh trace. If an approved Bash environment is unavailable, continue reading the environment-selection and safety lessons, but retain the incomplete live competency and resolve it before claiming full mastery. The learner must later complete all essential live Bash tasks and the module's separate lab, project and mastery gate. Do not treat this first lesson as Linux administration certification or Stage 1 readiness.

## 14. Summary and next step

A terminal emulator provides the interactive presentation and input/output endpoint. A shell interprets command syntax and resolves operations. A CLI is an interaction model; a console is a contextual system interaction term. Built-ins may execute in the shell, while external utilities commonly run in a child process in ordinary interactive execution. The operating system manages processes and protected resources. Arguments define what the command should do, while stdout, stderr and status supply different kinds of evidence. Safety and correctness require checking both intended and actual effects.

The next lesson, [02-windows-powershell-linux-shell-and-wsl-or-vm-options.md](02-windows-powershell-linux-shell-and-wsl-or-vm-options.md), develops environment selection and portability. Full sandbox creation, command-help practice, navigation, mutation, pipelines, quoting, environment management and job control remain in their scheduled lessons. Proceed only after the learner has addressed the conceptual prerequisites and receives the next study instruction.
