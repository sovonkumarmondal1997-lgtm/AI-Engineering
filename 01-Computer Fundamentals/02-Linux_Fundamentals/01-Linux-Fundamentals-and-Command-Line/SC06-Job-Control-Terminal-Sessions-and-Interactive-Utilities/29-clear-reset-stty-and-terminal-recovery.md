# 29 — `clear`, `reset`, `stty` and Terminal Recovery

| Curriculum context | Value |
|---|---|
| Parent discipline | `01-Computer Fundamentals/` |
| Parent stage | `02-Linux_Fundamentals/` |
| Module | `01-Linux-Fundamentals-and-Command-Line/` |
| Subcategory | `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/` |
| File | `29-clear-reset-stty-and-terminal-recovery.md` |
| Scheduled position | 29 of 62 |
| Level | Beginner → advanced within foundational terminal troubleshooting |
| Suggested study effort | 60–90 minutes, plus independent practice and remediation if needed |

## 1. Purpose and learning objectives

Imagine that a command has finished, but the terminal no longer displays the characters you type. Or a terminal appears frozen even though a background task is still running. Rebooting the computer, closing a remote session, or interrupting every process would be excessive and might destroy useful work. A capable engineer first identifies which layer is affected, chooses the smallest appropriate intervention, and verifies recovery.

This lesson develops that judgment. You will learn to:

- Distinguish display state, terminal-driver settings, shell state, application state and operating-system health.
- Clear the display with `clear`, understanding its limits and possible loss of scrollback.
- Inspect terminal modes with `stty`, interpret common flags, and save a terminal's settings for restoration.
- Understand canonical input, input echo, special characters, output translation and software flow control.
- Select a proportionate recovery procedure using `stty sane`, `reset` or a separate terminal when appropriate.
- Diagnose an invocation without a TTY and avoid injecting terminal control sequences into machine-readable output.
- Preserve evidence and authorized workloads while recovering a disposable terminal.

This is not a lesson in terminal-driver programming, serial-device administration, SSH internals, service recovery or system performance analysis.

## 2. Prerequisites and curriculum connections

| Earlier learning | Knowledge reused here |
|---|---|
| Stage 0 operating systems and processes | Kernel/user-space separation, processes and signals |
| Stage 0 terminal and shell foundations | Terminal device and command-line interface |
| Stage 0 security and reliability | Authorization, evidence preservation and rollback |
| [03 — Terminal, shell, console and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal emulator, TTY and PTY |
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options and `$?` |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Manual pages and local help |
| [16 — Standard streams](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) and [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | File descriptors and redirected input/output |
| [20 — Variables](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md), [24 — Command substitution](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Environment and capturing command output |
| [25 — Job control](25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md), [26 — Screen and tmux](26-screen-and-tmux-session-management.md) | Foreground process groups, owned jobs, session boundaries |
| [28 — Terminal input](28-printf-echo-read-and-terminal-input.md) | `printf`, `read`, input and output |

Before beginning, explain why a shell is not a terminal emulator, why stdin need not be a keyboard, and what Ctrl-C normally does to a foreground job. If any answer is uncertain, revisit the relevant lesson. Apply the Stage 1 overview's safe-command execution and lab admission policy.

**Learning method:** Understand → predict → inspect documentation → perform a bounded experiment → verify status and state → explain the result → practise independently.

## 3. Terminal display versus terminal state

### 3.1 Five layers to distinguish

| Layer | Responsibility | Typical symptom when something is wrong |
|---|---|---|
| Terminal emulator or console | Draws characters, interprets display controls, sends keystrokes | Incorrect colors, misplaced cursor, screen not redrawn |
| TTY/PTY and kernel terminal settings | Processes input/output, terminal modes and special characters | Unexpected echo, line input, newline behavior or flow control |
| Shell and line editor | Reads and interprets commands, maintains shell variables, history and jobs | Wrong prompt, broken completion, unexpected command resolution |
| Foreground application | Performs its own work and may change terminal settings | Waiting for input, full-screen editor, application-specific prompt |
| Operating system and workload | Schedules processes, manages resources, stores data | System-wide unresponsiveness, process failure, resource exhaustion |

A terminal can be unusable while the operating system and a workload remain healthy. A clean-looking terminal can also hide an application failure.

### 3.2 How the terminal path works

For a typical Linux graphical terminal:

```text
Keyboard and display
        ↕
Terminal emulator (user space)
        ↕
PTY master
        ↕
Linux kernel terminal processing
        ↕
PTY slave (e.g. /dev/pts/N)
        ↕
Bash or foreground application
   fd 0: input, fd 1: output, fd 2: diagnostics
   (when these descriptors point to the terminal)
```

This diagram is conceptual, not an execution trace. Input travels toward the application; output travels back to the emulator. The kernel's terminal interface may buffer input, echo characters, translate certain bytes, or generate signals. The emulator interprets display-control sequences. Programs can redirect individual descriptors away from the terminal.

A pseudoterminal is a pair of linked virtual devices, not a physical keyboard. A multiplexer adds another layer of terminal handling and may give each pane its own PTY. A Linux console has a different implementation path but similar terminal concepts.

### 3.3 Two independent kinds of state

**Display state:** visible characters, cursor position, colors, scrollback and alternate-screen behavior. Many of these belong to the emulator or multiplexer.

**Terminal I/O settings:** canonical mode, echo, input/output transformations, special control characters and other terminal attributes. These belong to the terminal device; programs use the operating system's terminal interface to inspect and change them.

`clear` primarily acts on display state. `stty` primarily acts on terminal I/O settings. `reset` can address both, depending on the implementation and terminal type. None is a general-purpose process or operating-system recovery tool.

## 4. Lab admission and command discovery

Use a dedicated **normal-user** Bash terminal in an approved Linux VM, WSL Linux environment or native Linux lab. No sudo, new packages, network connection, GPU or cloud account is required. Use only synthetic text. Do not use a production terminal, a serial console, a pane with a real workload, or another person's TTY.

Keep a second clean terminal available before any change. Ensure no unsaved work or running application in the disposable terminal; `jobs -l` reports only jobs known to the current shell, not all system processes. Do not close a terminal containing important work. If using an accessibility tool, preserve its settings and skip display changes if they interfere with access.

Run these individually, inspecting results before continuing:

```bash
id -u
tty
printf 'TERM=%s\n' "${TERM-unset}"
command -v clear
command -v reset
command -v stty
jobs -l
```

Stop live exercises if the ID is 0, the session is not authorized, stdin is not a TTY, or the tools required for the chosen exercise are missing. Confirm the display is attached to the intended private terminal as well. A `tty` success alone does not establish that stdout/stderr are attached, or that you own the session.

Read local documentation:

```bash
man 1 clear
man 1 reset
man 1 stty
```

If there is no separate reset page, try `man 1 tset`. Quit the pager with `q`. On GNU Coreutils and ncurses installations, these version checks are read-only:

```bash
stty --version
clear -V
reset -V
```

Check installed help/man pages before using implementation-specific flags. `clear` and `reset` are often provided by ncurses utilities; `stty` is commonly provided by GNU Coreutils on Linux. Other implementations may differ. Record local versions without publishing host identifiers. If a utility is unavailable, use its official documentation for conceptual study; do not claim a live pass or install it without the overview's separate approval process.

## 5. `clear` — cleaning up the terminal display

### 5.1 Syntax and use

```bash
clear
```

The command asks the terminal to clear its screen using capabilities selected for the terminal type. Modern ncurses `clear` also attempts to clear scrollback where the terminal supports the relevant capability. Actual effects depend on the emulator, terminfo and any multiplexer.

| ncurses syntax | Meaning | Scope |
|---|---|---|
| `clear` | Request a clean display; may also clear scrollback | Display state |
| `clear -x` | Avoid requesting scrollback clearing | Display state; not a guarantee that scrollback is preserved by every surrounding layer |
| `clear -V` | Report version | Read-only |
| `clear -T type` | Select a specified terminal capability entry | Documented awareness only; do not guess types |

The `$TERM` environment variable describes the expected terminal interface, not the operating system and not necessarily the actual emulator brand. The **terminfo** database describes which control sequences and capabilities are appropriate for that type.

```text
Bash resolves clear
       ↓
clear consults TERM and terminfo
       ↓
Control sequences written to stdout
       ↓
Terminal interprets them and updates display
```

These sequences are bytes, not shell commands. On redirected stdout they can land in a file or pipe instead of changing the display. Do not include `clear` in a batch pipeline producing CSV, JSON, logs or model predictions. Do not override `TERM` with arbitrary values simply to silence an error.

### 5.2 Guided experiment: harmless display cleanup

In your disposable terminal only:

```bash
printf '%s\n' 'Synthetic line A' 'Synthetic line B'
clear -x
rc=$?
printf 'clear status=%s\n' "$rc"
printf '%s\n' 'After display cleanup'
```

Use plain `clear` only if `-x` is unavailable or you explicitly accept losing synthetic scrollback. Expected, not recorded output: the display is cleared and the prompt and subsequent lines are visible. Exact screen position and retained scrollback vary. A successful status indicates that the command completed; it does not prove the emulator displayed it correctly.

If you need to preserve visible evidence, do not clear first. At a Bash prompt using default Emacs-style Readline bindings, Ctrl-L normally redraws the screen and the current command line. The binding is configurable; do not assume Ctrl-L has this meaning inside an editor or another foreground application.

### 5.3 What `clear` does not do

It does not delete files, erase Bash history, remove credentials from logs or history, stop processes, free their allocated memory, reset the kernel or repair terminal input settings. Screen contents and persistent records are different. Even clearing scrollback is not secure erasure: multiplexers, session recording, logging tools or other copies may retain text.

## 6. `stty` — inspecting terminal I/O settings

### 6.1 Syntax and behavior

`stty` means set/report terminal characteristics. On GNU/Linux, by default it operates on the terminal attached to standard input, even though it need not read text from that input. Its results are typically printed on standard output, diagnostics on stderr.

| GNU/Linux command | Effect | Risk |
|---|---|---|
| `stty` | Reports a summary of settings | Read-only |
| `stty -a` | Human-readable settings | Read-only |
| `stty -g` | Machine-oriented snapshot accepted by the local utility for restoration | Read-only |
| `stty size` | Kernel-reported rows and columns | Read-only; implementation-specific |
| `stty echo` | Enables terminal-driver input echo | Changes current TTY; only owned, idle lab or authorized recovery |
| `stty sane` | Applies a conventional collection of modes/control characters | Changes current TTY; not an exact restore |
| `stty "$saved"` | Restores a trusted GNU-format snapshot in the same TTY | Changes current TTY; only when snapshot provenance and target are verified |

GNU `-F DEVICE` can select a device rather than stdin. Learn its existence but do **not** use it to target device paths in this module. Modifying a terminal may affect every process sharing it. A nested shell or subshell is not necessarily a new TTY and does not isolate terminal changes.

### 6.2 Under the hood

The terminal driver exposes a set of attributes (often described by the `termios` interface). `stty` obtains these attributes through the OS terminal interface, displays them or requests a changed set. Settings are associated with the device, not private copies in each Bash process. The shell launches `stty`; the kernel applies settings to the relevant terminal. A child can therefore change a shared terminal even though it cannot ordinarily change its parent's shell variables.

### 6.3 Read and interpret the settings

```bash
stty -a
rc=$?
printf 'inspection status=%s\n' "$rc"
stty size
```

Illustrative **excerpt** (not a full output or a claimed observation):

```text
speed 38400 baud; rows 24; columns 80;
intr = ^C; erase = ^?; kill = ^U; eof = ^D;
start = ^Q; stop = ^S; susp = ^Z;
icrnl ixon
opost onlcr
isig icanon iexten echo echoe
```

Do not expect exact values or formatting. A flag name without a leading minus is enabled; a leading minus generally means disabled. `^C` denotes a control character, not two literal characters to type. `^?` commonly denotes DEL. `speed` is a terminal line setting, not a measured GPU, network or PTY throughput. `stty size` returns rows first, columns second; a PTY without a configured window size may report zero values.

| Flag or character | Meaning |
|---|---|
| `icanon` / `-icanon` | Canonical (line-oriented) / noncanonical input |
| `echo` / `-echo` | Driver echoes input / does not perform ordinary input echo |
| `echoe` | With appropriate echo and canonical settings, visually handles erase characters |
| `isig` | Enables recognition of configured signal-generating characters |
| `intr` (often Ctrl-C) | Interrupt character; normally generates SIGINT for the foreground group when enabled |
| `susp` (often Ctrl-Z) | Suspend character; normally generates SIGTSTP when enabled |
| `eof` (often Ctrl-D) | Canonical-mode end-of-file control; not a kill signal |
| `erase`, `kill` | Canonical input editing; `kill` here means erase a line, not terminate a process |
| `ixon` | Enables handling incoming stop/start characters to control outgoing terminal data |
| `start`, `stop` | Usually Ctrl-Q and Ctrl-S respectively |
| `icrnl` | Translates incoming carriage return into newline |
| `opost`, `onlcr` | Output postprocessing and, where enabled, mapping newline to carriage return plus newline |

### 6.4 Canonical, noncanonical and raw modes

Canonical mode is similar to a receptionist accepting a completed form: the kernel makes a completed line available to the reading application after a line delimiter or appropriate EOF handling. It supports certain basic editing operations. Noncanonical mode allows input to be delivered without a complete line, subject to read rules such as minimum byte count and timeout.

Echo is independent of canonical mode. The terminal driver may echo input while in canonical mode or not; programs may draw characters themselves. Full-screen programs and line editors often choose noncanonical or other specialized settings so they can react to keys directly. Interactive Bash using Readline may temporarily change terminal modes while editing, then restore them when running a command.

Raw mode is a broader combination that disables much ordinary terminal processing. It is not simply another name for noncanonical mode. A program that exits abnormally might leave specialized modes in effect.

**Worked reasoning:** An editor crashes and leaves ordinary input echo disabled. You return to the shell, and typed characters seem invisible. Input may still reach the shell. A display-clear request alone is unlikely to repair this driver setting. Conversely, if only the cursor is misplaced, modifying all terminal modes may be unnecessary.

Do not deliberately disable echo, canonical mode, signals or flow control, or enter raw mode in these exercises. Password prompts legitimately suppress input display; never enable echo during authentication. Echo is not a confidentiality guarantee: the program still receives input, and other recording mechanisms may capture it.

## 7. Save settings, make a bounded change, and restore

This exercise demonstrates reversible state management without intentionally breaking a terminal. Use only the same idle disposable GNU/Linux TTY throughout. Keep the shell alive and the second clean terminal available. Do not export or paste the snapshot elsewhere.

### 7.1 Capture the baseline

```bash
saved_tty=$(tty) && saved=$(stty -g)
rc=$?
printf 'snapshot status=%s\n' "$rc"
```

Continue only if status is zero, the device is the expected private TTY, and the saved value is nonempty. Inspect `stty -a` and record the flags you need; do not publish full paths or raw snapshots. The saved value encodes terminal attributes in an implementation-specific form; it is not a universal emulator backup.

### 7.2 Ensure ordinary echo is enabled

At the known idle shell prompt, never at a password prompt:

```bash
stty echo
rc=$?
printf 'set echo status=%s\n' "$rc"
stty -a
```

Expected: echo is enabled when inspecting the terminal modes. It may already have been enabled, so the exercise may be idempotent. This is a small, authorized setting change rather than a deliberately induced terminal fault. Type a short synthetic command (`printf '%s\n' 'echo check'`) and verify it behaves normally. If an unexpected failure occurs, stop and use the saved restoration procedure only if the target and saved state are known good.

### 7.3 Restore the original settings

First check the device:

```bash
tty
printf 'saved device=%s\n' "$saved_tty"
```

Only if these match your current owned session, and the original snapshot was successfully captured:

```bash
stty "$saved"
rc=$?
printf 'restore status=%s\n' "$rc"
```

If successful, capture and compare:

```bash
after=$(stty -g)
rc=$?
printf 'comparison snapshot status=%s\n' "$rc"
```

Only compare when the latest capture succeeds:

```bash
test "$saved" = "$after"
printf 'same encoded settings status=%s\n' "$?"
```

Expected for unchanged encoded settings: comparison status 0. Status 1 means they differ; investigate the observed flags rather than repeatedly applying changes. If capture failed, comparison is invalid. Use the same implementation and session, not another terminal's snapshot. A match is evidence of the encoded attributes only; window geometry, emulator presentation, pending input, scrollback and application state are not comprehensively covered.

GNU's local format is a single argument in the intended environment. Other `stty` implementations may encode a restoration command differently; consult their documentation instead of copying this recipe. Do not use `eval` on a saved value.

After recording sanitized evidence, `unset saved saved_tty after rc` removes these temporary shell variables. Only use these names in the dedicated lab shell, not one containing unrelated variables.

## 8. `stty sane` — restoring conventional terminal behavior

When driver settings are inappropriate and a valid saved baseline is unavailable, a conventional reset of terminal attributes may be reasonable:

```bash
stty sane
```

GNU `stty sane` adjusts multiple modes and special characters toward common defaults, including ordinary line input, echo and signal handling. It is not a promise to restore exactly the previous state, custom key bindings, flow-control policy, Unicode-related settings or application modes. It does not necessarily clear or redraw the display.

**Use it only when** you are at a known shell prompt in an authorized terminal with no active foreground application that requires specialized settings. Do not run it against another terminal or while a real task is interacting with that TTY.

Optional controlled lab exercise: capture a known-good baseline using §7.1, run `stty sane`, immediately save its status, inspect with `stty -a`, and restore using §7.3. Do not manufacture a broken mode. Compare just the relevant flags. A conventional baseline might differ from the original even when the terminal was healthy.

## 9. `reset` — terminal reinitialization

### 9.1 Purpose

Use `reset` when an authorized idle terminal has abnormal display/input behavior that simpler recovery cannot resolve. In ncurses, it is related to `tset`: it establishes conventional terminal modes and performs type-specific terminal reinitialization, using reset strings described by the terminal database. This can affect display, input settings and other terminal characteristics. Output channels used for initialization may differ from `clear`; do not redirect `reset` into a log as a routine batch operation.

```bash
reset
```

This is not a reboot. It does not intentionally restart the Linux kernel, Bash process, tmux server or an interrupted training job. It cannot restore unsaved files or recover a failed service.

### 9.2 Safe recovery and limitations

- Identify the affected terminal and verify that the shell, not an application or password prompt, is reading input.
- Preserve needed diagnostic evidence and avoid interrupting important jobs.
- If input is accepted and the shell prompt is reliable, try a smaller mode restoration first when that addresses the symptom.
- If necessary, run `reset` once in that terminal. It may redraw/clear the screen, print diagnostics or ask for terminal-type information. If it asks for an unknown type, do not guess or repeat indefinitely; stop and use a clean terminal.
- If Enter fails in an already abnormal terminal, ncurses documentation describes typing `reset` between line-feed characters (often Ctrl-J). This is a recovery-only fallback: use it solely when you know the shell is receiving input, no partial command is queued and no application is active. If those conditions cannot be established, do not type blindly. Use the backup terminal instead.

Verify a normal prompt, readable characters, line submission, `tty`, `stty -a` and a harmless synthetic `printf` command. A zero status is not proof of correct screen rendering. Recheck the actual workload separately.

Optional supervised demonstration: only in the dedicated healthy terminal, capture a trusted baseline, run `reset` once, inspect modes and visual behavior, and restore the baseline if appropriate using §7.3. Closing the disposable terminal after verifying no owned workload remains is an acceptable way to discard its display state. Do not attempt to restore an emulator screen from `stty -g`.

## 10. Common symptoms and a recovery decision tree

### 10.1 Symptom-to-action table

| Symptom | Possible explanation | Proportionate action |
|---|---|---|
| Cluttered display, normal input | Presentation only | Preserve needed evidence; `clear -x` where supported or Ctrl-L at a known Readline prompt |
| Output appears frozen after Ctrl-S | Output stopped by software flow control, if enabled and configured | If known to be at idle shell and default start key applies, Ctrl-Q once; no repeated blind input |
| Foreground command still running | Expected work, waiting for input, or genuine hang | Do not type shell commands into it. Observe authorized workload from separate terminal; interrupt only a known safe lab job |
| Input seems invisible | Driver echo disabled, application reading password, or line editor behavior | Never turn echo on during authentication; at verified idle shell inspect modes and restore known baseline or choose sane recovery |
| Enter/backspace behaves oddly | Terminal mappings, canonical input or application key bindings | Verify shell vs application, inspect modes; use trusted baseline where possible |
| Scrambled display after a program exits | Display controls or terminal mode not restored | At verified shell, choose redraw, mode restoration, then `reset` if needed |
| `stty: ... Inappropriate ioctl for device` | Standard input is not a suitable terminal | Use an authorized interactive terminal; do not elevate privileges or force another device |
| `TERM` missing/unknown error from `clear` | Capability entry missing or environment mismatch | Inspect `$TERM`, local docs and emulator/multiplexer configuration; avoid invented TERM values |
| Multiple terminals and applications fail | Wider resource/OS problem | Stop terminal changes; preserve evidence and defer to system troubleshooting |

### 10.2 Why Ctrl-S, Ctrl-Q and Ctrl-C differ

When the terminal's `ixon` flag is enabled and the stop/start characters have their usual assignments, Ctrl-S requests pausing terminal output; Ctrl-Q resumes it. This is not Bash job suspension and does not necessarily pause the process itself, although writes may eventually block. Do not intentionally trigger it for this lesson. The keys may instead be handled by the application, terminal emulator or multiplexer, depending on configuration.

Ctrl-C usually generates SIGINT for the foreground process group when the terminal's interrupt character and signal processing are configured normally. It is not a display reset and does not always terminate a program. Ctrl-Z usually requests foreground job suspension, not terminal output flow control. Ctrl-D can signal EOF to a canonical read; at an empty shell prompt it may exit the shell, depending on settings. Do not use it as a generic recovery shortcut.

### 10.3 Decision flow

```text
Terminal behaves unexpectedly
  |
  +-- Important work or unknown foreground application?
  |      Yes → preserve evidence; inspect via separate authorized terminal.
  |             Use application-specific safe exit/interrupt only if permitted.
  |
  +-- Known idle shell prompt and owned terminal?
         No → do not type blindly; use backup terminal or escalate.
         Yes
          |
          +-- Suspected flow control? → Ctrl-Q once if appropriate.
          +-- Display only?          → clear -x / Readline redraw.
          +-- Known bad I/O modes?    → restore trusted same-TTY snapshot.
          |                           Otherwise consider stty sane.
          +-- Persistent abnormality? → reset once if appropriate.
          |
          → verify input, output, status and independent workload state
          → if not recovered, stop changes; use clean terminal/escalate
```

If a known disposable foreground job needs interruption, use its normal safe cancellation procedure from lesson 25; Ctrl-C only if stopping that exact job is permitted. Do not use `kill`, `pkill`, reboot or close important sessions merely because a terminal looks stuck. A new window provides an independent interactive entry point; it does not automatically resume the old shell or preserve its jobs if that session closes.

## 11. Noninteractive execution and engineering compatibility

### 11.1 A safe negative test

This redirects only one command's input to `/dev/null`, an empty input device. It does not change terminal settings:

```bash
stty -a < /dev/null
rc=$?
printf 'non-TTY status=%s\n' "$rc"
```

Expected on GNU/Linux: a diagnostic and nonzero exit status, because stdin is not a terminal. Exact text and numeric failure status are implementation-specific. Compare with successful `stty -a` in your idle lab terminal. This demonstrates that the terminal required by `stty` depends on its input descriptor, not merely whether Bash is running in a terminal window.

A simple preflight used in future automation is `test -t 0` for terminal stdin and `test -t 1` for terminal stdout. For example:

```bash
test -t 0
printf 'stdin terminal status=%s\n' "$?"
test -t 1
printf 'stdout terminal status=%s\n' "$?"
```

For `test`, 0 means true and 1 means false here. Each descriptor must be checked independently. These tests do not establish ownership, terminal type correctness or foreground safety. Detailed Bash conditionals and reliable scripts are taught in SC07 and SC08; no automation that resets terminals is required in this lesson.

### 11.2 Environment differences

| Environment | Expected considerations |
|---|---|
| Native Linux or Ubuntu VM | Ordinary GUI terminal/console generally supplies a TTY; display features depend on frontend |
| WSL 2 | Run in Linux Bash with an attached terminal, not in Windows PowerShell; host terminal controls display features |
| Container/CI | May have redirected stdin or no terminal at all; do not force interactive behavior for batch work |
| Screen/tmux | Pane PTY and outer emulator have separate state; scrollback and key handling may differ |
| Other Linux utilities (e.g. BusyBox) | Options, diagnostics and saved-mode formats can differ |
| POSIX-oriented shell | `stty -a` and `-g` have a portable interface baseline; GNU restoration syntax and extra flags need local verification; do not assume `clear`/`reset` availability everywhere |

For absent TTY or tools, document behavior from local/official manuals, use the paper exercises and defer the corresponding live gate. No cloud or additional hardware is needed. Do not alter terminal capability databases or administrator settings.

## 12. Industry applications and engineering trade-offs

| Discipline | Application and boundary |
|---|---|
| Software/backend engineering | Keep interactive CLI UI separate from stdout contracts used by automated clients. Recover a development terminal without changing server process state. |
| Data engineering | Inspect a batch-job terminal and preserve logs. Do not insert screen-clearing sequences into CSV/JSON pipelines. |
| DevOps/SRE/platform engineering | Diagnose a display failure before treating it as an incident. Preserve process identity and logs; avoid unnecessary cancellation and restart. |
| ML/MLOps/AI infrastructure | A training progress display may be unreadable while the training process remains healthy. Verify actual progress, checkpoints and status separately; terminal reset does not resume model training. |
| Generative AI and agentic AI | Distinguish human interactive sessions from automated command execution. Never let an automated agent reset a shared terminal indiscriminately. |
| Full-stack and cloud AI | An interactive administration UI and a noninteractive worker have different I/O contracts. Remote connectivity and permission repair are covered later. |

**Trade-offs:** A redraw is inexpensive and narrowly scoped but cannot repair kernel terminal modes. A saved-mode restoration is precise within its encoding but needs a trustworthy same-device baseline. `stty sane` is broader and may discard intentional custom settings. `reset` handles more presentation and mode problems but may lose display evidence. A separate terminal avoids blind changes but cannot repair the original session by itself. Choose minimum necessary intervention based on evidence.

**Security:** Do not send unknown binary contents or untrusted control sequences to a terminal. Do not mistake an empty screen for deletion of secrets. Keep transcripts synthetic and redacted. Never change an unrelated TTY or use elevated privileges for this exercise.

## 13. Guided practical checkpoint

Complete these actions in the admitted environment:

| Activity | Expected evidence |
|---|---|
| Identify current TTY and terminal type; inspect local versions | Redacted device label, type and versions |
| Inspect `stty -a`; identify at least `icanon`, `echo`, `isig`, `ixon` | Actual enabled/disabled values and explanation |
| Display two synthetic lines; run supported `clear -x` or approved alternative | Observation of presentation/scrollback; actual status |
| Capture same-TTY settings, ensure echo, restore, compare | Successful captures and restore; actual comparison status |
| Run non-TTY negative test | Nonzero status and diagnostic; explain descriptor cause |
| Read `stty sane` and `reset` manuals; perform optional controlled healthy-session exercises if admitted | Documented behavior or actual observations; label separately |
| Verify normal terminal input, output and no active lab job; discard only disposable session when safe | Final state check and cleanup confirmation |

No screenshots are required. If using screenshots, exclude private prompt information, identifiers, environment values and unrelated logs. Record **documented expected**, **observed (learner lab)**, **illustrative**, or **simulated** results separately.

Suggested evidence record:

```text
Exercise ID:
Environment / versions:
Authorized terminal label (redacted):
Initial condition:
Prediction:
Command / action:
Actual status:
Observed state:
Reasoning:
Recovery and postcondition:
Evidence class:
Remaining limitation:
```

## 14. Independent exercises — attempt before seeking solutions

Do not induce faults or interrupt real workloads. Use a fresh admitted terminal and only synthetic text.

1. **Layer classification:** A screen shows unusual colors after a program exits, but new commands work. Identify the affected layer, propose the least disruptive action, and explain how you would verify it.
2. **Settings interpretation:** Inspect your terminal, record the four core flags from §13 and explain the difference between `-echo` and `-icanon`. Explain why a password prompt is an exclusion condition.
3. **Snapshot discipline:** Capture a new baseline in an owned terminal. Perform the permitted echo exercise and independently demonstrate restoration. Explain why a snapshot from a second terminal is not acceptable.
4. **Descriptor reasoning:** Predict the status and behavior of `stty -a` with stdin redirected from `/dev/null`. Run the negative test and compare.
5. **Paper incident:** A synthetic scenario describes a frozen display after Ctrl-S while a job may be active. Design a recovery decision that respects foreground job ownership and explains the difference between Ctrl-Q, Ctrl-C and Ctrl-Z.
6. **Tool selection:** On paper choose between `clear`, `stty sane`, `reset` and a clean terminal for four distinct symptoms. Include a case where none of the commands is appropriate.
7. **Automation review:** Explain why adding `clear` to a JSON-producing batch job could corrupt the output contract and how you would keep interactive and noninteractive behavior separate.

No full solutions are supplied to these independent tasks. Consult local manuals as permitted and record the reasoning in your own words.

## 15. Common mistakes to avoid

| Incorrect assumption | Correct mental model |
|---|---|
| A clear screen proves the job ended | Display and process state are independent |
| `reset` restarts Bash or Linux | It reinitializes terminal behavior |
| `stty sane` restores my exact configuration | It applies conventional settings; use a trusted same-TTY snapshot for encoded attributes |
| A nested Bash isolates terminal changes | It may share the same TTY |
| Missing input echo means input is not received | Echo and input delivery are separate |
| Ctrl-S suspends a process like Ctrl-Z | Flow control and job-control signals are different |
| `stty -g` saves all display/history state | It saves an implementation-defined set of terminal attributes |
| Non-TTY failures need sudo | The command needs an appropriate terminal descriptor, not more privilege |
| All terminals use the same `TERM` value | Capabilities must match the actual interface |
| Ctrl-C is a universal recovery key | It can interrupt useful foreground work |

## 16. Mastery gate and downstream handoff

The following is a proposed lesson-level checklist derived from the roadmap, not a substitute for module-level mastery.

- [ ] Explain the five layers and trace the PTY diagram without looking.
- [ ] Identify `clear`, `reset` and `stty` effects and select an appropriate action for each independent scenario.
- [ ] Interpret canonical input, echo, signals and flow control from actual mode inspection.
- [ ] Demonstrate a safe baseline capture and restoration with verified same-TTY encoded settings.
- [ ] Demonstrate harmless display cleanup and explain scrollback limitations.
- [ ] Reproduce a non-TTY failure and interpret it correctly.
- [ ] Explain why interrupting or closing a session can be risky.
- [ ] Complete independent exercises and record actual evidence and cleanup.
- [ ] Distinguish documented-only recovery from demonstrated live recovery; mark unavailable capabilities pending.

Unsafe actions, incorrect target selection, fabricated evidence or inability to verify restoration require remediation before claiming practical mastery. If no compatible terminal exists, theory can be completed but live gates remain pending. Revisit lessons 03, 16–17, 25 or 28 according to the gap. A successful command status alone is insufficient.

**Next scheduled lesson:** [43 — Terminal text editing with Nano and Vim](43-terminal-text-editing-with-nano-and-vim.md). The original numbering is intentional: lesson 43 remains inside SC06 and precedes lesson 30 in the learning sequence.

**Later integration:** [Lab 05 — Persistent terminal session and background job](../Labs/05-persistent-terminal-session-and-background-job-lab.md) reuses safe session handling and terminal inspection. [Project 03 — Reliable command-line job runner](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md) reuses workload/display separation and reliable output/status contracts. Module 04 deepens remote-session skills; module 05 deepens system diagnosis. No actual learner completion is implied by reading this lesson.
