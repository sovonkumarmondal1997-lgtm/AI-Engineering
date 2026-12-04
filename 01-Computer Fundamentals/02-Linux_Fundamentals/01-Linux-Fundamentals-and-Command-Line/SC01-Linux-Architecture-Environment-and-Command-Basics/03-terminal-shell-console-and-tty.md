# 03 — Terminal, Shell, Console, and TTY

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC01-Linux-Architecture-Environment-and-Command-Basics/`

## 1. Purpose and learning objectives

When you open a terminal and type a Linux command, several different components cooperate. The window you see, the program interpreting your command, the kernel's terminal interface and the program executing the requested operation are not the same thing. Understanding their boundaries makes command-line work and troubleshooting considerably easier.

After completing this lesson, you should be able to:

- Distinguish a terminal, terminal emulator, shell, console, TTY and pseudoterminal (PTY).
- Describe the transition from physical terminals to software terminal interfaces.
- Trace keyboard input and program output through a typical Linux terminal session.
- Explain the role of a PTY pair, the kernel terminal subsystem and the shell process.
- Distinguish an interactive Bash shell from a non-interactive Bash invocation, independently of whether a terminal device exists.
- Recognize prompts, command input, program output and diagnostics.
- Inspect a terminal connection and compare a parent shell, a nested shell and a one-command child shell.
- Diagnose elementary terminal-context failures in local development and automated engineering workflows.

**Scope:** Terminal and shell interaction at a foundational systems-engineering level. Detailed command syntax and exit statuses belong to lesson 04; descriptors and redirection to lessons 16–17; startup files to lesson 22; job control to lesson 25; terminal recovery to lesson 29. This lesson introduces only the pieces necessary to understand terminal behavior. No system configuration, remote access, package installation, privileged operation, cloud service or GPU is required.

## 2. Prerequisites and study method

Study [lesson 01](01-linux-distributions-kernel-user-space-and-shell.md) and [lesson 02](02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) first. Reuse the following Stage 0 concepts rather than repeating their full lessons:

| Prior module | Knowledge to reuse |
|---|---|
| `08-Operating-Systems-and-Process-Management/` | Programs, processes, kernel and execution context |
| `10-Filesystems-Files-and-Data-Formats/` | Paths and the distinction between files and their contents |
| `11-Terminal-Shell-and-Linux-Fundamentals/` | Basic command entry and terminal use |
| `12-Programs-Languages-and-Runtime-Foundations/` | Interpreters and executable programs |
| `14-Computer-Security-Privacy-and-Reliability/` | Authorization, privacy and least privilege |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Host, guest and isolation boundaries |

Use the [stage overview](../../00-Stage-1-Overview/README.md), [lab admission guidance](../../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Stage-Transition/prerequisites-and-linux-lab-setup.md) and [safe-command policy](../../00-Stage-1-Overview/SC02-Command-References-and-Safe-Execution/safe-command-execution-policy.md). If required policies or admission evidence are missing, study the theory and make predictions on paper; do not represent that as a live practical pass.

**Learning method:** identify components → draw the input/output path → predict each experiment → execute in the admitted lab → compare output and status → explain any discrepancy → repeat independently with different synthetic text.

For the hands-on work, use an authorized normal-user Bash session in the local Linux lab prepared in lesson 02. A native Linux terminal, Ubuntu VM terminal or Ubuntu WSL 2 terminal is suitable. A restricted container may provide a PTY or only non-interactive execution. If it has no interactive terminal, complete the non-interactive examples and record the interactive gate as pending. An ordinary private lab directory is not a security sandbox for arbitrary programs.

## 3. The vocabulary: what each component does

| Term | Meaning | Representative example |
|---|---|---|
| Terminal | Human-facing text input/output endpoint, or a terminal device interface in OS terminology | Hardware text terminal; Linux terminal device |
| Terminal emulator | Software that presents terminal-like text interaction and interprets display-control sequences | GNOME Terminal, xterm, Windows Terminal |
| Shell | Command-language interpreter that can also run scripts | Bash, dash, zsh |
| CLI | A command-line interface: a way to interact with a program through text commands and arguments | Shell command line; a program invoked with options |
| Console | System-management terminal or local text interface, depending on context | Linux virtual console; system console |
| TTY | Terminal device abstraction exposed by the operating system | `/dev/tty1`, `/dev/pts/2` |
| PTY | A paired, software-backed terminal interface | A typical graphical Linux terminal session |
| Process | Running instance of a program with execution state | One running Bash instance |
| Session | A context grouping related interaction; in Linux process terminology, a group of process groups with a session ID | A login session may have a controlling terminal |

A terminal emulator and a shell are both usually user-space programs. The kernel implements the terminal device mechanisms. The shell uses these mechanisms to receive text, interpret it and invoke commands. The terminal emulator typically handles display, keyboard events, scrollback and terminal control sequences; it does not parse Bash syntax as its normal role.

For example, a terminal window can run Bash, another shell, a text editor or a Python interactive interpreter. Bash can run inside a terminal window, on a text console, or with no terminal at all. The CLI of an individual program is not necessarily a shell language.

**Mental model:** The terminal is the interaction channel; the shell is the instruction interpreter. The kernel supplies the mechanisms that make the interaction possible. The analogy is not a security boundary or a complete description of every terminal architecture.

## 4. How terminals evolved

Early shared computers could be accessed through separate physical devices that sent typed characters and received results. Printing terminals used paper as the output medium. Later video terminals displayed characters on screens. These devices could communicate with a computer over a serial connection. They did not have to execute the user's application locally.

Modern general-purpose computers can reproduce terminal behavior in software. A terminal emulator receives keyboard events, produces input bytes and renders output bytes and control sequences on a graphical display. Physical serial consoles and software terminals still coexist; the historical progression is not a claim that every system followed the same path.

```text
Physical printing terminal    Video terminal           Software terminal emulator
 keyboard + paper              keyboard + screen        keyboard + GUI window
          |                            |                         |
          +-- connection to computer --+                 software-backed PTY
                                                                 |
                                                           shell / program
```

TTY terminology comes from teletype-style terminals. Today a TTY need not be a mechanical device or even have a physical screen. Linux preserves a common terminal abstraction so applications can interact with different kinds of terminal endpoints through similar interfaces.

Why retain it? Interactive editing, terminal control, terminal-aware programs, remote text sessions and command execution all benefit from a consistent terminal interface, regardless of how the characters ultimately reach a person.

## 5. TTY devices, consoles and pseudoterminals

### 5.1 Common Linux device names

Linux represents terminal endpoints through character-device interfaces, commonly visible under `/dev`. A character device is an interface to a kernel-managed resource; it is not an ordinary text document.

| Device path | Meaning |
|---|---|
| `/dev/tty` | Interface referring to the calling process's controlling terminal, if it has one |
| `/dev/tty1`, `/dev/tty2`, … | Linux virtual text consoles when the kernel/environment provides them |
| `/dev/tty0` | Interface for the currently active virtual console |
| `/dev/console` | Kernel-managed system console device; its effective destination depends on configuration |
| `/dev/ttyS0` | Example of a serial terminal device, if present |
| `/dev/ptmx` | PTY master allocation interface on conventional Linux |
| `/dev/pts/N` | PTY slave endpoint, with `N` assigned within the relevant device namespace |

These paths are illustrative, not a list guaranteed to exist in your lab. WSL 2 and containers may not expose conventional Linux virtual consoles or serial devices. A path may exist yet be unavailable to your account. Do not write to, change permissions on or open other users' terminal devices. You do not need to manipulate any of these devices directly to learn this lesson.

### 5.2 What a console means

A console often means an interface intended for system operation, boot messages or recovery. On a conventional Linux system, a virtual text console may show a login prompt and subsequently run a shell. A graphical terminal emulator is not the kernel's system console merely because it shows a command line. Cloud or hypervisor management interfaces also use the term console for several different access mechanisms; identify the underlying environment before assuming it has Linux TTY semantics.

A GUI terminal window, a virtual console and a serial console can all host a shell, but their connections and display mechanisms differ. Opening an additional terminal in a graphical environment does not inherently grant elevated permissions. This lesson does not require switching virtual consoles, using boot recovery or changing console configuration.

### 5.3 PTY architecture

A pseudoterminal is a pair of connected virtual terminal endpoints implemented by the kernel. The controlling application, typically a terminal emulator, works with the **master** end; the shell or another program uses the **slave** end as a terminal. These are conventional Linux interface terms, not user privilege levels.

```text
                    USER SPACE
  Human
    | keyboard                         ^ rendered output
    v                                  |
  +---------------------------------------+
  | Terminal emulator                     |
  | keyboard events, rendering, scrollback|
  +-------------------+-------------------+
                      | read / write
  --------------------|---------------------------------
                    KERNEL SPACE
                      v ^
              +----------------+
              | PTY master end |
              +-------+--------+
                      | ^   terminal data + processing
                      v |
              +----------------+
              | PTY slave end  |  e.g. /dev/pts/2
              +-------+--------+
                      | ^   read / write
  --------------------|---------------------------------
                    USER SPACE
                      v |
                +-------------+
                | Bash process|
                +-------------+
                      |
                 invokes commands
                      v
                +-------------+
                | Other process|
                +-------------+
```

This is a conceptual local Linux model, not a literal trace or a guarantee about every emulator. Programs may inherit the slave connection directly from the shell; external program output ordinarily does not have to pass through Bash's parser on its way back to the emulator. PTY traffic is bidirectional and asynchronous. The shell and emulator can be on different machines or separated by additional layers in remote or virtualized systems.

A PTY allocation normally creates an available slave device associated with the master. The session launcher arranges terminal connections for the child process. Several processes, including a parent shell, nested shell and commands, may use the same slave device. A second terminal window commonly obtains a separate PTY, but this depends on the terminal application and session arrangement. Terminal numbers are temporary, not permanent identifiers for a user or machine.

### 5.4 Controlling terminal versus standard input

Linux can associate a controlling terminal with a process session. That association is used for terminal-related behavior such as foreground process groups and certain signals. A process also has its own input/output connections, which can be redirected independently.

Therefore, a process may still belong to a session that has a controlling terminal even when its standard input has been redirected to a non-terminal source. Conversely, a process can have an open terminal descriptor without it being its controlling terminal. The `tty` command checks **standard input**, not the controlling-terminal association. `/dev/tty` refers to that latter association when one exists.

Detailed sessions, process groups and job-control commands are addressed later in lesson 25. For now, distinguish the identity of a device, the identity of a process and the connection that an individual command uses.

## 6. Terminal input, output and command execution

### 6.1 From keystroke to command

Consider a typical interactive Bash session. You type the fixed command below and press Enter:

```bash
printf '%s\n' hello
```

Expected output:

```text
hello
```

The simplified sequence is:

1. The terminal emulator receives keyboard events and sends corresponding input bytes through the PTY master.
2. Kernel terminal processing delivers input through the slave interface according to terminal settings.
3. Bash reads and interprets the command line. Its interactive editor may process keystrokes before Bash receives the completed line for parsing.
4. Bash recognizes `printf` as a builtin in the ordinary Bash environment and interprets the arguments. For an external command it ordinarily arranges execution of that program instead.
5. The command writes the result through its standard output connection, normally the terminal in this case.
6. The terminal emulator reads the returned bytes, renders the text and updates the visible display. Bash normally displays its next prompt after a foreground command finishes.

The program uses kernel services to read or write data; the kernel does not interpret `printf` as a shell-language instruction. In this example `'%s\n'` is a fixed format meaning print a string followed by a newline. More syntax and quoting details are taught in lessons 04, 15 and 28.

### 6.2 Line discipline and terminal modes

The Linux TTY subsystem includes a line discipline that processes terminal input/output according to settings. Typical terminal features include:

- Echo: whether typed input is reflected back to the display.
- Canonical input: line-based delivery with terminal editing of certain characters.
- Noncanonical input: delivery without waiting for a complete line, subject to configured read behavior.
- Signal-generating characters: in normal settings, Ctrl-C can generate an interrupt for the terminal's foreground process group.

Interactive Bash with Readline and full-screen applications can use noncanonical settings and handle editing themselves. Therefore, do not assume the kernel always buffers every key until Enter, or that all visible echo comes from a single component.

A terminal emulator also interprets display-control sequences, such as moving the cursor. Output is not always plain printable text. Do not print arbitrary binaries, untrusted control sequences or sensitive files to the terminal.

Ctrl-C normally requests an interrupt, not a universal process-kill operation. Ctrl-D in canonical mode is an end-of-input character whose effect depends on context and buffered data; in an interactive shell it may exit the shell. Neither shortcut is needed in the guided experiments. Do not deliberately corrupt terminal settings; terminal recovery belongs to lesson 29.

### 6.3 The three conventional streams

A process normally has access to three conventional numbered connections, called file descriptors. For this lesson, treat them as handles to input/output resources.

| Descriptor | Stream | Typical interactive connection |
|---|---|---|
| 0 | Standard input (stdin) | Terminal input |
| 1 | Standard output (stdout) | Terminal output |
| 2 | Standard error (stderr) | Terminal output for diagnostics |

All three may point to the same terminal device, or to different resources. For example, stdout can be captured in a file while stderr remains visible. A script can read its commands from a file or from an invocation argument while its stdin is still a terminal. Input and output routing and shell interactivity are separate questions. Lessons 16 and 17 will explain descriptor inheritance and redirection in depth.

## 7. Interactive and non-interactive Bash

An interactive shell is designed to accept commands in an interactive manner, normally presenting a prompt and enabling features such as line editing and history. A non-interactive shell executes supplied commands without the normal interactive command-entry workflow. It may still produce output, read data or run a program that requests input.

Bash normally determines that it is interactive when it is invoked without a command string (`-c`) and without a script-file argument (with the `-s` exception), and both standard input and standard error are terminals. The `-i` invocation option explicitly requests interactive mode. Do not use `-i` to force unattended tasks into an interactive mode simply to suppress an error; that can introduce hangs and warnings.

| Invocation or context | Typical Bash mode | Input connection may be a TTY? |
|---|---|---|
| Open a usual local terminal and start Bash | Interactive | Yes |
| Start `bash --noprofile --norc` from that terminal | Interactive | Yes, usually the same TTY |
| `bash -c 'tty'` in the terminal | Non-interactive | Yes |
| `bash -c 'tty'` with stdin redirected from `/dev/null` | Non-interactive | No |
| CI runner executing a shell command without PTY allocation | Non-interactive | Usually no |

The key result is that **non-interactive does not mean no terminal**. A shell invoked with `-c` can be non-interactive while its input remains connected to a TTY. `tty` alone cannot tell you whether Bash is interactive.

### 7.1 Inspect shell mode and identity

Bash exposes several useful observations:

| Expression or command | What it helps identify | Limitation |
|---|---|---|
| `printf '%s\n' "$0"` | Current shell or script invocation name | Not proof of the executable path or shell type |
| `printf '%s\n' "$BASH_VERSION"` | Version reported by the current Bash instance | Meaningful within Bash; not a terminal version |
| `printf '%s\n' "$-"` | Current shell option letters; `i` denotes interactive mode in Bash | Other letters depend on options; not a PID |
| `printf '%s\n' "$$"` | Bash shell PID in ordinary top-level/nested Bash invocations | In certain subshell contexts `$$` retains the parent shell PID |
| `tty` | Terminal name associated with stdin, when available | Not a test of Bash interactivity or controlling-terminal identity |

A process identifier (PID) is assigned by the kernel. The same terminal can have multiple shell PIDs. A nested `bash` invocation is a separate Bash process; do not confuse it with the special shell-language construct `( ... )`, whose details are outside this lesson.

`$SHELL` commonly reflects the user's configured login shell or inherited environment. It can differ from the shell currently running. Login status is also separate from interactive status; lesson 22 handles startup rules. `TERM` describes expected terminal capabilities for terminal-aware applications, not proof that a TTY is connected. Do not fix a no-TTY situation by setting an arbitrary `TERM` value.

### 7.2 Prompts and command input

A primary prompt is the shell's indication that it is ready for a command. A possible illustrative transcript is:

```text
learner@lab:~$ printf '%s\n' hello
hello
learner@lab:~$
```

Here `learner@lab:~$ ` is an example prompt, `printf '%s\n' hello` is the typed command, and `hello` is program output. Type only the command, not the prompt or displayed output.

Bash uses `PS1` for its primary interactive prompt and `PS2` for a continuation prompt when more input is needed. A prompt is configurable. A trailing `$` often indicates an ordinary user and `#` often indicates root, but neither is a reliable authorization check. Use the identity verification from lesson 02; don't trust a prompt label to prove guest, host, user or privilege.

If an incomplete quoted command leads to a continuation prompt, stop rather than entering unrelated commands. In a known idle lab shell, Ctrl-C ordinarily cancels the incomplete input. Do not experiment with incomplete commands in an active production session. Details of parsing and quoting are in later lessons.

## 8. The `tty` command: syntax and interpretation

`tty` is normally an external utility supplied by GNU Coreutils on Ubuntu. It identifies the terminal associated with its standard input without consuming input bytes.

| Syntax | Purpose |
|---|---|
| `tty` | Display the terminal device name, or a non-terminal message |
| `tty -s` | Silent check: use its exit status instead of normal text |
| `tty --help` | Display GNU utility help, if supported |

For ordinary GNU `tty` checks, status 0 indicates terminal stdin and status 1 indicates non-terminal stdin; other nonzero results can indicate errors. A localized message may differ from `not a tty`. The `-s` option suppresses normal output, not necessarily all error diagnostics. The long help option is GNU-style; inspect the installed implementation rather than assuming universal availability. Do not supply device paths as operands: this utility examines the already-connected input.

A command's exit status is a small integer indicating its outcome. Bash exposes the immediately preceding command's status as `$?`. This lesson uses it as a supervised recipe before lesson 04 introduces status handling more thoroughly. The status must be captured immediately, before any unrelated command overwrites it.

## 9. Guided practical investigation

### 9.1 Admission and preflight

Use the dedicated admitted workspace from lesson 02 or a fresh approved lab session. These experiments need no data files and perform no intended changes to system files, terminal configuration, profiles or packages. Start a fresh disposable normal-user terminal, not a shell containing an important running job. Do not execute the examples as root. Verify that the shell is Bash, that its trusted startup and command search path are already admitted, and that no automatic history capture or secret-bearing prompt is active. Use the lesson 02 setup checks if any prerequisite is uncertain. Use synthetic text only.

Run separately:

```bash
id -u
printf '%s\n' "$BASH_VERSION"
command -v tty
```

Expected: a nonzero user ID, a Bash version string and a trusted command location. Stop if the identity is root, the version is empty, or `tty` is missing or resolves unexpectedly. A missing utility is not permission to install it automatically. Use the documentation fallback from lesson 02.

Use the following experiments in an ordinary lab Bash without `errexit` enabled; the deliberate nonzero status is expected. Run each small block independently. Where the instructions say to enter or exit a nested shell, type the commands one at a time and confirm the prompt before proceeding. Do not paste the entire interactive lesson as a script.

### 9.2 Experiment A — Inspect the current terminal and shell

**Predict:** Will stdin be a terminal? Does your shell's option string contain `i`?

```bash
tty
printf 'tty status=%s\n' "$?"
printf 'invocation=%s\n' "$0"
printf 'flags=%s\n' "$-"
printf 'shell pid=%s\n' "$$"
```

Illustrative output in a terminal (your device, flags and PID will differ):

```text
/dev/pts/2
tty status=0
invocation=bash
flags=himBHs
shell pid=4120
```

Interpretation: the input is connected to a terminal, `i` identifies interactive Bash, and the PID is the shell process identifier, not the terminal number. A conventional virtual console may show `/dev/tty1` instead. If you see `not a tty`, the current stdin is not a terminal or your environment does not expose one in this way. Record what actually happened; do not try the interactive nested-shell experiment in a non-TTY command runner.

### 9.3 Experiment B — One terminal, two Bash processes

**Prerequisite:** Experiment A confirmed interactive Bash and terminal stdin in a disposable lab with no active jobs. The child must also have terminal stderr under the normal invocation rules. If necessary use a fresh lab terminal that supplies all three streams normally.

1. Record the original PID and TTY from experiment A.
2. Start a child Bash using the following supervised recipe. It invokes `bash --noprofile --norc` with a temporary environment that suppresses normal persistent history and common startup/prompt hooks. These options do not constitute a security sandbox; they assume a trusted parent and executable.

```bash
env -u BASH_ENV -u ENV -u PROMPT_COMMAND HISTFILE=/dev/null PS1='lab-child$ ' bash --noprofile --norc
```

3. Wait for the child prompt (appearance may differ). In the child, enter:

```bash
tty
printf '%s\n' "$0"
printf 'flags=%s\n' "$-"
printf 'child pid=%s\n' "$$"
```

Expected: the same TTY as the original, but a different PID and an `i` in the flags. A child need not start a new terminal. No original profile is edited. History suppression applies to the child, not the parent; the parent should already be the disposable lab shell.

4. **Only after confirming that the child PID differs from the recorded parent PID**, return from that child:

```bash
exit
```

5. In the original shell, verify the restored interaction context:

```bash
tty
printf 'parent pid=%s\n' "$$"
```

Expected: the original TTY and original PID. If the child failed to start, do not type `exit` at the parent by mistake. `exit` terminates the current shell; it does not inherently shut down Linux. Closing the outermost shell may close the terminal session/window depending on its launcher.

### 9.4 Experiment C — Non-interactive Bash with terminal input

In the admitted interactive parent, run:

```bash
env -u BASH_ENV bash -c 'tty'
printf 'child status=%s\n' "$?"
env -u BASH_ENV bash -c 'printf "child flags=%s\n" "$-"'
```

`-c` directs Bash to execute the fixed quoted command string and exit. The single quotes keep the parent from expanding the child's `$-`. Unsetting `BASH_ENV` for the child avoids the usual non-interactive startup-file hook without changing the parent environment.

Expected: the child `tty` prints the same terminal as the parent, the child status is 0 and the child flags do not contain `i`. The child is non-interactive despite having terminal stdin. If the parent has no TTY, the expected terminal check instead returns 1; label this a non-TTY alternative, not a passed interactive observation.

### 9.5 Experiment D — Non-interactive Bash without terminal input

```bash
env -u BASH_ENV bash -c 'tty' < /dev/null
printf 'child status=%s\n' "$?"
env -u BASH_ENV bash -c 'printf "child flags=%s\n" "$-"' < /dev/null
```

The `< /dev/null` syntax attaches the child's input to the null device, which supplies end-of-file on reading. This is a read-only input redirection to a standard Linux device; it does not modify files or the parent shell's input connection. Detailed redirection is deferred to lesson 17.

Expected in an ordinary GNU lab:

```text
not a tty
child status=1
child flags=hBc
```

The exact flags and message can differ, but the flags lack `i` and the expected non-terminal status is 1. The parent's terminal and stdout may remain connected, which is why you still see output. This is not evidence that the child has lost its controlling-terminal association; it establishes only its stdin connection and shell mode. This is also a controlled expected-failure case, not an instruction to repair the terminal.

### 9.6 Experiment E — Check three connections without modifying them

Bash's builtin `test -t NUMBER` checks whether the indicated open descriptor refers to a terminal. The three numbers are introduced in section 6.3. Run the following in the interactive lab, then repeat in a known non-TTY runner if available.

```bash
test -t 0
printf 'stdin status=%s\n' "$?"
test -t 1
printf 'stdout status=%s\n' "$?"
test -t 2
printf 'stderr status=%s\n' "$?"
test -t 0 < /dev/null
printf 'redirected stdin status=%s\n' "$?"
```

Expected with all three normal terminal connections: 0, 0, 0, then 1. In a fully non-TTY runner: typically 1, 1, 1, then 1. In a mixed environment, statuses vary independently. These are Boolean tests, not claims of system failure. The final redirected test affects only that command. Never force a terminal simply to make a status equal zero.

Optional silent check, if GNU `tty` is available:

```bash
tty -s < /dev/null
printf 'silent status=%s\n' "$?"
```

Expected: only the status line, `silent status=1`. There is no normal message from `tty -s` itself. Compare with experiment D. If any status differs from prediction, investigate the input connection and local documentation before drawing a conclusion.

### 9.7 Record evidence and clean up

Use a sanitized table in your learning notes. This is a template, not completed evidence.

| Case | Predicted terminal connection | Predicted interactive? | Actual device class / status | Actual `i` flag? | Explanation |
|---|---|---|---|---|---|
| Original Bash | TTY | Yes | | | |
| Nested Bash | Same TTY | Yes | | | |
| `bash -c` attached | TTY | No | | | |
| `bash -c` redirected | No TTY on stdin | No | | | |
| Non-TTY runner (if available) | No TTY on stdin | No for normal `-c` | | | |

Record environment type, Bash/utility versions, command, immediate status and predicted/actual differences. Use labels such as `parent-PID` and `child-PID` rather than publishing actual identifiers. Device paths are environment-specific; redact unrelated username, hostname, prompt, directories, history and credentials. Label observations as actual learner results only if you executed them. The examples printed in this lesson are expected or illustrative, not learner observations.

Confirm that you returned from the child to the parent. No fixture cleanup or configuration rollback should be needed for these read-only exercises. If you opened a dedicated lab terminal, close it only when finished and after ensuring there is no important work running. Never close an unrelated terminal or kill other processes to clean up this lesson.

## 10. Environment differences and engineering trade-offs

| Context | Terminal behavior to expect | What to verify |
|---|---|---|
| Native Linux desktop | Usually a PTY behind each terminal session | Actual shell, TTY and mode |
| Ubuntu VM | Guest GUI terminal or guest virtual console; a host UI may display it | Guest vs host, normal-user account |
| Ubuntu WSL 2 | Windows-side terminal interface plus Linux-side process/terminal integration | Running Linux Bash, not PowerShell; inspect inside Linux |
| Restricted container | PTY only when runtime/launcher supplies one; utilities can be absent | Input and output attachments; don't change privileges |
| CI or scheduled automation | Commonly no terminal; logs collected by runner | Explicit inputs, exit status, output contract |
| Remote session | May provide an allocated PTY or only command execution | Connection mode; detailed remote setup belongs to module 04 |

A TTY provides a good human experience: line editing, terminal-aware output and interactive tools. It also introduces terminal-state dependencies, display-control sequences and potentially blocking prompts. Non-interactive execution is usually easier to reproduce, test and integrate into automated systems, provided inputs and failures are handled explicitly. It is not automatically secure or reliable just because it is non-interactive.

Use an existing approved environment. There is no reason to install multiple terminal applications or allocate cloud compute just to observe the difference. A real PTY-backed terminal and a redirected local command are sufficient for the core comparison.

## 11. Engineering applications

| Discipline | Application | What this lesson prepares you to do |
|---|---|---|
| Software and backend engineering | Local development versus automated tests | Explain why a prompt is inappropriate in an unattended build |
| Data engineering | Scheduled transformations | Recognize that a batch job may have no keyboard input or terminal |
| DevOps, SRE and platform engineering | CI runners and incident diagnosis | Investigate terminal-dependent behavior without escalating privileges |
| ML engineering and MLOps | Training commands and evaluation jobs | Distinguish an interactive development session from a reproducible job invocation |
| AI infrastructure and cloud engineering | Remote or containerized execution | Identify execution context before deciding how to attach a terminal or collect logs |
| Generative AI and agentic engineering | Tool-driven command execution | Design tools that report results and errors instead of relying on a human-facing prompt |

**Worked reasoning:** A command-line training tool runs successfully in your local terminal, but an unattended runner appears to hang. Do not assume a Linux kernel defect. First identify whether the runner has terminal stdin and whether the tool requests human input. Inspect the tool's documented non-interactive mode and provide authorized synthetic input or configuration as appropriate. If it prints differently without a TTY, distinguish terminal formatting from actual correctness. A missing TTY does not imply that the underlying computation is impossible. No training job or network service is needed for this lesson.

## 12. Common mistakes and troubleshooting

| Observation or misconception | Explanation and safe next step |
|---|---|
| “The terminal is Bash.” | The terminal is the interface; inspect Bash separately using its version and invocation context. |
| “Every new shell gets a new TTY.” | A nested Bash may share the parent's TTY; compare the two PIDs and device classes. |
| “`tty` returns a device, so Bash must be interactive.” | Compare the `i` flag in `$-`; a `-c` invocation can have terminal stdin. |
| “`not a tty` means Linux is broken.” | Check stdin routing and whether a terminal was intended; batch mode may be correct. |
| “`/dev/tty` and `tty` always identify the same device.” | Controlling-terminal association and stdin are distinct concepts. |
| “The prompt ends in `$`, so I am safe.” | Prompts are configurable. Check actual user identity and authorized scope. |
| “`$0` always proves the running executable.” | It is an invocation label; interpret together with known context and version. |
| “Setting `TERM` creates a terminal.” | It describes expected capabilities; it does not allocate a device. |
| “No output means success.” | Silent utilities may return failure; inspect immediate status. |
| “A command with no TTY cannot print.” | Output may go to pipes, files or a captured logging stream. |
| Child prompt did not appear | Do not type `exit` blindly. Check whether the command failed or returned; inspect current PID and flags. |
| `tty` missing | Verify `command -v tty` and local tool documentation; no automatic privileged installation. |
| Output freezes or terminal display becomes unusual | Stop entering commands; preserve evidence and use a fresh authorized terminal if needed. Do not change terminal settings experimentally. |

Troubleshooting order:

```text
Unexpected behavior
  -> stop writes and preserve sanitized evidence
  -> correct host/guest/account and admitted Bash?
  -> utility available and expected invocation?
  -> stdin a terminal? check tty and immediate status
  -> interactive shell? inspect the i flag
  -> compare input/output/error attachments if needed
  -> is a terminal actually required for the intended task?
  -> reproduce with fixed synthetic input; verify or record limitation
```

If a program genuinely requires terminal interaction, use an authorized interactive lab. If it is designed for batch work, use its documented batch interface. Do not change system permissions, attach to other users' sessions, modify real profiles or escalate privileges just to make a terminal check pass.

## 13. Independent practice — attempt without solutions

Use only the approved disposable normal-user lab. Predictions should be written before execution. Local help and documentation are permitted; do not simply copy the guided sequence without understanding it. No complete solution is supplied here.

**Exercise A — draw the architecture.** Draw a diagram from keyboard to terminal emulator to PTY to shell and back. Mark user/kernel space, the two PTY ends and the output route of an external program. Add the difference between a physical terminal and a software emulator.

**Exercise B — compare shell processes.** From a fresh interactive lab, obtain the terminal device class, mode and a symbolic process identifier for the parent and a separately started child Bash. Return safely to the parent and verify its identity. Explain why two PIDs can share one terminal. If a second authorized terminal window is available, inspect it separately and report rather than assume its PTY differs.

**Exercise C — distinguish mode from connection.** Construct two non-interactive Bash invocations of a harmless fixed command, one with inherited terminal input and one with input from `/dev/null`. Show terminal check status and mode for both. Explain which question each observation answers.

**Exercise D — diagnose an automation scenario.** A batch tool emits progress-bar control characters in a CI log and a second tool waits for interactive confirmation. Write a diagnostic sequence and a safe remediation plan using documentation, without running either real workload. Explain why setting a prompt or requesting elevated privileges is not a general fix.

**Exercise E — explain the boundaries.** Compare a system console, virtual console, `/dev/tty`, and `/dev/pts/N`. Explain why a redirected input test cannot prove whether a controlling terminal exists. Identify which activities are pending if your only runtime lacks a TTY.

Record your own evidence using section 9.7. If you are blocked, first revisit sections 5 and 7, then attempt the relevant experiment with different synthetic values. Request feedback on your reasoning after attempting the task.

## 14. Mastery and progression gate

Answer these questions before reviewing your notes:

1. What is the difference between Bash and a terminal emulator?
2. Why is a PTY paired, and which end typically faces the terminal emulator?
3. Why is a system console not necessarily a graphical terminal window?
4. Which connection does `tty` examine? What does status 1 mean in the demonstrated case?
5. Can a non-interactive Bash shell have terminal stdin? Explain with an example you have verified.
6. Why can nested Bash processes share a terminal but have different PIDs?
7. What is the difference between a shell's primary prompt and the command itself?
8. What can change between the terminal and non-terminal execution of a pager or CLI?
9. Why do line discipline, Readline and terminal rendering represent different responsibilities?
10. Why is changing `TERM`, using `sudo` or forcing an interactive shell not a universal solution to a no-TTY error?

| Competency | Required evidence for this lesson |
|---|---|
| Conceptual model | Accurate component diagram and explanation of PTY data flow |
| Terminology | Independently distinguish all six main terms and process vs terminal identity |
| Interactive inspection | Actual TTY class, mode and safe parent/child comparison, with return to original shell |
| Non-interactive inspection | Actual attached and redirected cases, statuses and mode, interpreted correctly |
| Independent reasoning | Explain an unfamiliar TTY-dependent scenario and safe diagnostic steps |
| Safety and integrity | Normal-user admission, no unrelated state changes, sanitized evidence and child cleanup |

Use these roadmap-aligned checkpoints as a proposed lesson-level mastery mechanism; the applicable stage-overview and module assessment contracts take precedence. A theory-only or partial execution is useful progress but cannot satisfy the missing live checks. Mark the affected competency pending or blocked, record why, and repeat in an approved environment when available. Do not equate authoring tests, reading, or copying commands with learner mastery.

## 15. Key takeaways and next lesson

- A terminal is the text interaction endpoint, a shell interprets commands, and a PTY is a kernel-managed virtual terminal pair.
- A console has system or local management meanings that must be interpreted in context.
- Shell process identity, terminal device identity, stream routing and interactive mode are separate properties.
- `tty` checks stdin; Bash's `$-` exposes the `i` flag for interactive mode.
- A non-interactive child can inherit terminal input; a redirected child may have no terminal stdin while output remains visible.
- Safe inspection and actual evidence are more useful than assumptions about prompts or terminal windows.

Next lesson: [04 — Command Syntax, Options, Arguments, and Exit Status](04-command-syntax-options-arguments-and-exit-status.md). It formalizes command structure and status handling used as supervised recipes here. Lab 01 later integrates documentation and terminal navigation; lessons 16–17, 22, 25–26 and 29 extend stream routing, startup, sessions and recovery. Do not skip the prerequisite evidence or automatically advance if live mastery is still pending.
