# 23 — History, Reverse Search, Tab Completion, and Aliases

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC05-Shell-Environment-Configuration-and-Productivity/`

## 1. Purpose and learning objectives

During a failed local ML experiment, you may need to repeat a diagnostic with a different dataset path, find a command you used earlier, or inspect an artifact without retyping a long name. Bash provides a line editor, a recallable command history and shorthand command names. These facilities accelerate work, but they do not make a command safe, reproducible or correct.

By the end of this lesson, you should be able to:

- Explain the difference between a terminal, Readline's editing buffer, Bash's history list and its history file.
- Retrieve, review, edit and execute a previously entered harmless command; cancel a search without executing it.
- Use Tab to complete command names and file paths, including a filename containing spaces; distinguish completion from globbing.
- Inspect recent synthetic history, understand history retention and distinguish current-shell history from persisted history.
- Create, inspect, use and remove an alias; explain when Bash expands it and why a new Bash process does not automatically inherit it.
- Choose an alias, function or explicit command according to the task.
- Explain history-related credential exposure and demonstrate privacy-preserving lab practice without modifying personal configuration.
- Diagnose failed recall, completion or alias resolution and produce reproducible engineering evidence.

## 2. Prerequisites and study method

| Prerequisite | Reuse |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Admission and authorization. |
| [03 — Terminal and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Interactive terminal and keyboard input. |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | `help` and local manual. |
| [09 — Temporary files](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Unique private workspace. |
| [10 — File operations](../SC02-Filesystem-Navigation-and-Safe-File-Operations/10-cp-mv-ln-and-safe-rm.md) | Explicit cleanup. |
| [13 — Command resolution](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Alias, function, builtin and executable distinction. |
| [14 — Globbing](../SC03-Command-Resolution-Expansion-and-Quoting/14-shell-expansion-globbing-and-hidden-files.md) | Pattern expansion versus completion. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Review actual argument boundaries. |
| [19 — Status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Status interpretation. |
| [20 — Variables](20-shell-variables-export-env-printenv-and-unset.md) | Current-shell state and environment inheritance. |
| [21 — Environment configuration](21-path-home-shell-and-locale-configuration.md) | Trusted PATH and synthetic HOME. |
| [22 — Bash startup](22-bash-startup-files-profile-bashrc-and-login-shells.md) | Startup suppression and interactive mode. |

An admitted Linux normal-user Bash and an actual interactive TTY with Readline are required for the keyboard exercises. A notebook cell or `bash -c` is not a substitute. If keyboard access is unavailable, draw the editing-state transitions on paper and mark live keyboard mastery pending. Use `help history`, `help alias`, `help unalias`, `help bind`, and `man bash` in the isolated lab for local version details. No packages, network, or paid compute required.

Predict → type one line at a time → inspect the current buffer → execute only the intended safe command → compare expected and observed results → explain → clean up. All outputs below are documented expected or illustrative; exact history numbers, prompt decoration and completion rendering may vary.

## 3. Mental model: from a keystroke to a command

```text
Keyboard / terminal
        |
        v
Readline editing buffer <---- recall/search ---- current history list
        |        ^                                      ^   |
        |        +------ completion candidates          |   | explicit save / exit
        |                                               |   v
        | Enter (accept line)                  startup  | history file (optional)
        v                                               |
Bash history expansion and recording (if enabled) ------+
        |
        v
Shell parsing (including alias expansion), word expansions
        |
        v
Command resolution and execution -> output, diagnostics, status
```

This diagram abstracts multiline input, filtering and parsing interactions. In Bash's usual interactive mode, Readline edits text before Bash executes it. History expansion, when enabled, happens before normal shell word parsing; history recording retains command text after history expansion but before ordinary parameter expansion, subject to filters. Alias expansion happens when input is read and parsed, not when an executable is searched on PATH. History entries are not records of the final argument vector or proof of successful execution.

| Component | State and lifetime | Example |
|---|---|---|
| Terminal | Input/output interface; scrollback may persist | Displays command and output |
| Readline | Current editable command line | Ctrl-R retrieves candidate text |
| History list | Shell-session memory, subject to limits | `history 5` shows recent entries |
| History file | Optional disk persistence | A private synthetic history file |
| Alias table | Current Bash shell's substitutions | `lablist` maps to `ls -la` |
| Process environment | Exported key/value entries passed to a child | `PATH`, `HOME` |

A recalled command may refer to a different working directory, different variable values, different aliases, or different executable versions from those at its original execution. A matching string is not a matching execution context.

## 4. History and safe recall

### 4.1 In-memory history versus saved history

With history recording enabled, Bash retains eligible input in a list. A startup history file can populate that list; on normal shell exit, Bash may write or append to the configured file. A fresh shell has its own list. Concurrent shells do not automatically share a single consistent list; explicit history synchronization and exit ordering can affect retained entries. History entries can contain multiple lines, repeated commands or commands that failed. They are not an immutable audit trail.

| Command or setting | Effect | Caution |
|---|---|---|
| `history 5` | Display up to five recent entries | Only use with synthetic history here; the display command may itself appear. |
| `history -c` | Clear current in-memory list | Does not erase files, other shells or logs. Lab only. |
| `history -d N` | Remove an entry by position | Numbers are session-specific; not a secure-erasure mechanism. Conceptual only here. |
| `history -w FILE` | Write list to named file, replacing contents | Explicit write can occur even with HISTFILE unset; only new private fixture. |
| `history -r FILE` | Read entries and append to current list | Does not execute those entries. Only trusted synthetic file. |
| `history -a` / `history -n` | Append session entries / import new file entries | May touch persistent state; not run in this lesson. |
| `set -o history` / `set +o history` | Enable / disable recording in current shell | Separate from history expansion and persistence. |
| `set +H` | Disable history expansion | Does not disable history recording. |

`fc -l` is another way to list history; other `fc` modes can edit and re-execute commands. Avoid automatic re-execution shortcuts such as `!!` and `!prefix` in this course. They insert old text, not a verified action. The `histverify` option can put history-expanded input back into Readline for inspection when applicable, but is not a security boundary. The lab disables history expansion (`set +H`) while keeping recall enabled.

### 4.2 Configuration awareness

| Variable / option | Meaning |
|---|---|
| `HISTFILE` | History storage path (commonly `~/.bash_history`); unset or empty prevents automatic saving. Unsetting after startup does not undo an earlier read. |
| `HISTSIZE` | Maximum retained history entries; zero prevents retention, negative means no limit. |
| `HISTFILESIZE` | History-file line limit; may differ from entry count due to multiline commands and timestamps. Zero truncates history file; negative or unset removes the limit. |
| `HISTCONTROL` | Filters such as `ignorespace`, `ignoredups`, `ignoreboth` and `erasedups`. |
| `HISTIGNORE` | Colon-separated patterns for excluding matching command lines. |
| `HISTTIMEFORMAT` | Format for displaying stored timestamps; does not turn history into a reliable audit record. |
| `shopt -s histappend` | Append session history on exit rather than ordinary replacement; not a guarantee against races or lost entries. |
| `cmdhist` / `lithist` | Influence how multiline commands are stored. |

Worked retention reasoning: assume a clean list, recording on, no filters, `HISTSIZE=3`, and four eligible single-line commands A, B, C, D. The retained list is B, C, D, not A. If a fifth eligible `history 3` is entered, it may itself displace B. This is why history inspection is not a transparent observer. The file's line limit is a separate constraint. Do not set these limits in a personal shell for this lesson.

### 4.3 Keyboard recall in the default Emacs editing mode

| Key | Common Readline action |
|---|---|
| Up / Down | Move backward / forward through history |
| Ctrl-R | Incremental reverse search; type part of the old command, press again for older matches |
| Ctrl-G | Abort an active incremental search, returning to the prior editing line |
| Left / Right | Move cursor; a movement key can leave search mode with the match available for editing |
| Ctrl-A / Ctrl-E | Move to start / end of editing line |
| Backspace | Remove preceding character |
| Ctrl-U | Discard text from beginning of line to cursor (not necessarily whole line) |
| Ctrl-C | Abort pending input at a normal prompt; if a command is running, may interrupt it |
| Enter | Accept the buffer for parsing and possible execution |

These are common defaults, not universal terminal bindings. In this lesson `set -o emacs` selects the editing mode, and a known `INPUTRC` avoids personal settings. Do not press Enter simply because reverse search found a match; use cursor movement to leave search and inspect the line first. If in doubt, cancel and type a fresh read-only command.

## 5. Tab completion: assistance, not authorization

Bash and Readline inspect the current input context to propose a completion. The first command word may be completed from aliases, builtins, functions and executable names; later words often refer to filenames. Bash can also run programmable completion logic specific to a command. That logic is code, so do not load unreviewed completion scripts.

```text
cat input/sa + Tab
      -> match input/sample.txt
      -> editing buffer contains completed path
      -> inspect, then Enter if safe
```

For several matches, one Tab may extend the common prefix; another may display candidates. With no match, a bell or no visible change is normal. Exact display depends on Readline and terminal settings. A file containing spaces may be completed as `input/with\ space.txt` or with suitable quoting. The program should receive one path argument, not two. Completion does not execute the ordinary command being edited, but programmable completion can itself execute shell code.

| Feature | When it occurs | Example |
|---|---|---|
| Completion | Before acceptance of interactive input | Type `cat input/sa`, press Tab |
| Filename expansion | After command acceptance, during shell expansions | `cat input/*.txt` can receive multiple paths |
| Alias substitution | While reading command syntax | `lablist input` becomes `ls -la input` |

Completion is not validation of file contents, authorization, or freshness. A symlink can be completed too. Review the exact path and mode of operation before accepting, especially commands containing redirects, glob patterns or writes.

## 6. Aliases: short names for shell input

An alias substitutes text for an unquoted command word in applicable Bash parsing contexts. The substitution may include options or even shell syntax; therefore an alias definition is code, not arbitrary data. It is not a file, environment variable, or executable wrapper. It normally exists only in the defining shell (subshell copies can inherit shell state; a newly invoked Bash does not inherit an ordinary alias table through the environment).

| Syntax | Purpose |
|---|---|
| `alias lablist='ls -la'` | Define an alias (no spaces around `=`). |
| `alias lablist` | Inspect one alias definition. |
| `type lablist` | Inspect how Bash classifies the name. |
| `lablist input` | Use after definition on a separately read line. |
| `unalias lablist` | Remove the alias from this shell. |
| `shopt -q expand_aliases` | Inspect expansion option by status; usually on in interactive Bash. |
| `\ls` or `command ls` | Avoid an alias at that command position; `command` also bypasses shell functions, unlike quoting alone. |

Bash reads a complete line or compound command before executing it. Defining an alias and using it later on the same parsed line may not work. A function body is also parsed before execution; don't rely on newly defined aliases inside it. Always type definitions on their own lines. A trailing blank in an alias value can cause the following word to be checked for alias substitution; avoid this advanced behavior unless deliberately needed.

Noninteractive Bash usually has alias expansion disabled (exceptions such as POSIX mode or an explicitly enabled `expand_aliases` option exist). Startup scripts can define aliases, but that does not make them reliable script interfaces. Keep production commands explicit. An alias may accept appended words as part of the resulting command, but it has no positional-argument mechanism of its own. A function can accept parameters and validate them; full function design belongs in the scripting subcategory. A script can be distributed, tested and invoked predictably across processes.

## 7. Laboratory admission and private fixture

**Run every guided experiment in a fresh lab.** Only use an approved Linux account, not root, in a disposable VM/WSL Linux home or equivalent authorized lab. Verify `id -u` is nonzero, HOME is the authorized Linux directory, not a symlink/host share, and the terminal is interactive (`test -t 0 && test -t 1`). Use a clean admitted parent shell, not a shell with unreviewed startup aliases/functions. Confirm trusted `/usr/bin/bash` and `/usr/bin/env` exist and are executable; if absent, consult local documentation and adapt the explicit trusted paths under supervision. Do not use an alias to launch the lab. Stop on any failure. A private directory is not a security sandbox.

In the dedicated parent lab shell:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Verify the displayed physical path is the new private directory inside the admitted home. Only after success, initialize the standard files and two known configuration fixtures. These names must be new and must not be symlinks. Stop on failure.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
printf 'second\n' > input/sample-extra.txt &&
printf 'set editing-mode emacs\nset bell-style none\n' > input/lab.inputrc &&
: > output/startup.history
```

Launch a new interactive Bash from the same directory, preserving the parent's working directory and configuration. The explicit synthetic startup history is initially empty. The synthetic HOME and INPUTRC, clean environment and suppressed login/rc processing avoid reading personal history or configuration. Terminal type is a display setting; if the terminal cannot support line editing, use the documented-only fallback.

```bash
/usr/bin/env -i HOME="$lab" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM:-xterm}" INPUTRC="$lab/input/lab.inputrc" HISTFILE="$lab/output/startup.history" HISTSIZE=100 HISTFILESIZE=100 HISTCONTROL= HISTIGNORE= PS1='lab23> ' /usr/bin/bash --noprofile --norc -i
```

Wait for `lab23> `. In this **child** only, type the following lines separately (not as a compound command). The final command clears the synthetic history list, including initial setup commands. `unset HISTFILE` prevents ordinary exit-time saving; `set +H` disables history expansion, not recall.

```bash
unset HISTFILE
set -o emacs
set -o history
set +H
history -c
```

The prompt stays in the private workspace. Never run history commands against the parent or a personal terminal. Confirm `$-` contains `i` (interactive) if in doubt. Only use the listed harmless commands. For keyboard sequences, type the characters indicated and press keys physically; do not paste labels such as `[Tab]`, and do not paste blocks of interactive commands into an unknown prompt.

## 8. Guided practical experiments

Every experiment begins with section 7 in a fresh workspace, uses the child prompt, and ends with section 12 cleanup. Read each predicted result before executing. History numbers and terminal renderings are illustrative, not fixed strings.

### Experiment 1 — Record and inspect safe history

```bash
printf '%s\n' alpha
printf '%s\n' beta
history 3
```

Expected: `alpha`, `beta`, then a numbered list containing the two commands and normally the `history 3` inspection itself. Observe that the command text, not its output, appears in the list. Explain why history cannot prove a command succeeded. The earlier setup entries were cleared, so there is no reason to publish unrelated lines.

### Experiment 2 — Retrieve and edit using Up

```bash
printf '%s\n' alpha
```

Expected `alpha`. At the next prompt, press **Up** to recall the exact command. Do not accept it yet. Move to the end with Ctrl-E, use Backspace to remove the five letters of `alpha`, type `omega`, inspect the line and press Enter. Expected `omega`. Press Up again to recall the edited command; press Ctrl-C to abandon it without another execution. Explain the difference between editing text and invoking a process.

### Experiment 3 — Reverse search and cancellation

```bash
printf '%s\n' alpha-old
printf '%s\n' beta
printf '%s\n' alpha-new
```

Expected three corresponding lines. At a new prompt press Ctrl-R, type `alpha`, and observe the newer matching command. Press Ctrl-R again to select the older match. Press Ctrl-G to abort. No `printf` should execute from the search. Start another Ctrl-R search for `alpha-new`; press Right to leave search with the matching buffer, then Ctrl-E, inspect and press Enter. Expected `alpha-new` again. If your terminal uses different bindings, cancel and record the difference rather than guessing. Explain newest-first substring search and why it is not exact command-name matching.

### Experiment 4 — Path completion and argument boundaries

Type `cat input/sa` without Enter, press Tab, and inspect the common prefix (`input/sample` in this fixture). The two names are `sample.txt` and `sample-extra.txt`; press Tab again to display candidates if needed (repeat once more if the first ambiguous attempt produces no listing). Type `.t`, then Tab to select `input/sample.txt`. Inspect and press Enter; expected `alpha`, `beta`, `gamma` on separate lines. At the next prompt type `cat input/wi`, press Tab, inspect that `with space.txt` is escaped or quoted, then Enter. Expected `one`. Finally type `cat input/no-match`, press Tab, then Ctrl-C without executing. Explain why no completion does not authorize guessing a new filename.

### Experiment 5 — History limit and filters

```bash
HISTCONTROL=ignoreboth
printf '%s\n' visible
 printf '%s\n' synthetic-filtered
printf '%s\n' visible
history 5
```

The second `printf` line intentionally begins with one ASCII space. Expected three output lines: `visible`, `synthetic-filtered`, `visible`. In the history list, the leading-space command is absent and the second identical visible entry is suppressed because the filtered command did not enter the list. History inspection and settings lines can appear. This is a convenience filter, not a promise of secrecy. In this fresh child, now type these lines separately:

```bash
HISTCONTROL=
HISTSIZE=3
history -c
printf '%s\n' A
printf '%s\n' B
printf '%s\n' C
printf '%s\n' D
history 3
```

Expected A/B/C/D as outputs. The final list contains C, D, and `history 3` under the specified settings; B was displaced by the inspection command. Contrast list size with output count and file size. Do not alter the parent history limits.

### Experiment 6 — Explicit history persistence, without touching real history

```bash
printf '%s\n' synthetic-saved
set +o history
```

Expected `synthetic-saved`. Inspect whether the private name `output/saved.history` is absent using `test ! -e output/saved.history && test ! -L output/saved.history`. Proceed only if status 0. The following is a single deliberate write to a new exact fixture path. `history -w` can overwrite a file; the existence checks are appropriate only for this private, single-user lab, not protection against a concurrent hostile writer. Do not run the write again if the file exists.

```bash
if test ! -e output/saved.history && test ! -L output/saved.history; then
    history -w output/saved.history
else
    printf '%s\n' 'Refused: history destination exists' >&2
fi
```

Check that the file exists and is private (`stat -- output/saved.history`); do not copy or publish raw history. In the same child (recording remains off), type separately:

```bash
history -c
history -r output/saved.history
history 5
```

Expected: the saved synthetic command is visible again, not executed again. The `set +o history` line may also be present because it was accepted before recording stopped. Explain why clearing a list is not deleting a file. Keep `HISTFILE` unset; the explicitly saved file is removed during cleanup. Do not perform this procedure on personal history.

### Experiment 7 — Roadmap alias baseline

```bash
alias lablist='ls -la'
alias lablist
type lablist
lablist input
unalias lablist
type lablist
printf 'lookup-status=%s\n' "$?"
```

Type each line separately. Expected: alias definition and classification, an `ls -la` listing including `.hidden`, then a lookup diagnostic and nonzero status (normally 1 for Bash `type`). The listing also includes `.` and `..`; timestamps and sizes vary. `lablist input` adds an operand to the replacement text. The alias does not create an executable. Check `type` before concluding what a shorthand means.

### Experiment 8 — Read-time substitution and a new Bash process

```bash
alias labhello='printf "%s\\n" hello'; labhello
printf 'same-line-status=%s\n' "$?"
labhello
/usr/bin/bash --noprofile --norc -c 'type labhello'
printf 'child-lookup-status=%s\n' "$?"
unalias labhello
```

Expected: the same-line use fails with 127 (no earlier `labhello` in the clean fixture); the next separately read line prints `hello`; the new noninteractive Bash's `type` fails with status 1. The child's inherited environment contains no alias table. This demonstrates two distinct causes: read-before-execution timing within one shell and the process boundary between newly invoked shells. Do not put an alias definition and its use on one line or in the same compound command.

### Experiment 9 — Command completion and choosing a function

```bash
alias labshowdata='cat'
```

Type `labshowd`, press Tab, inspect the completed command name, append `input/sample.txt` (ensure exactly one separating space), inspect and press Enter. Expected three sample lines. Then type each line separately:

```bash
unalias labshowdata
labshowdata() { printf '<%s>\n' "$1"; }
type labshowdata
labshowdata 'two words'
unset -f labshowdata
```

Expected function classification and `<two words>` as a single argument. The small function is only an illustration of positional parameters; full function input validation is deferred. Unlike an alias, the function can refer to its argument as `$1`. Both are current-shell conveniences unless explicitly defined by the execution environment. For CI or a reusable tool, choose an explicit tested command or script instead of assuming either exists.

### Experiment 10 — Recording controls and privacy-aware recall

```bash
printf '%s\n' before-recording-stop
set +o history
printf '%s\n' synthetic-not-recorded
set -o history
printf '%s\n' after-recording-restart
history 10
```

Expected all three marker outputs, but the middle `printf` is absent from the list. `set +o history` can itself be recorded; enabling recording again was entered while it was off. Test that `HISTFILE` is still unset with `test -z "${HISTFILE+x}"` and check status 0. Now use Ctrl-R to find `before-recording-stop`, inspect the line and abort with Ctrl-G. Explain why neither disabling recording nor unsetting the history file prevents terminal scrollback, monitoring, process inspection, or other logging. Never test with a real credential.

## 9. Troubleshooting, safety and compatibility

| Symptom | Likely explanation / safe diagnostic | Response |
|---|---|---|
| Ctrl-R prints strange characters or does nothing | Noninteractive shell, no Readline, changed bindings, terminal key interception | Check TTY and interactive status; in lab inspect `bind -q reverse-search-history`. Use fresh lab; don't change system terminal configuration. |
| Search cannot find a command | Different shell list, filter, retention limit, recording off | Inspect only synthetic recent history and relevant settings. |
| Recalled line is wrong for current context | Working directory, variables, files or aliases changed | Cancel, check exact paths and command resolution; retype known safe command. |
| Tab rings or lists many candidates | No match or ambiguous prefix | Add specific characters; inspect result without executing. |
| Completion is unexpectedly slow | Custom completion code or expensive enumeration | Do not install/run untrusted completions; return to clean lab. |
| Alias listed but not expanded | Noninteractive mode, quoted word, already parsed command | Inspect `type`, `shopt -q expand_aliases`, read-time boundary. |
| Alias works in terminal but not CI | Alias is not inherited as environment; startup/interactive differences | Use explicit verified executable or a tested script. |
| History file not saved | HISTFILE unset/empty, permissions, exit behavior | Expected for this lab; do not re-enable personal history to test. |
| Sensitive value accidentally entered | It may already be copied into history, scrollback, telemetry or process logs | Stop sharing output; follow the organization's incident procedure; revoke/rotate the credential and review access with authorized personnel. |

Bash-specific details differ across shells (zsh, fish, dash) and versions; default shortcuts depend on terminal emulator, Readline configuration, locale and editing mode. Arrow keys transmit terminal-specific sequences. A graphical terminal and a PTY are not identical experiences. No assumption that Ctrl-S is safe to try (terminal flow control may pause output). Use local documentation to investigate rather than modifying keybindings in a personal profile. Aliases should never be treated as safeguards against destructive commands; an interactive safety alias may be absent in another execution context.

**Credential rules:** never paste tokens, passwords, private URLs, customer information or sensitive command lines into practice or shared evidence. Prefer the application's approved secret input mechanism, credential store or secret manager; a variable expansion does not make the underlying process or log secure. Leading spaces, filters, history deletion, `clear`, unsetting HISTFILE and disabling recording do not securely erase past copies or prevent other monitoring. Do not disable organizational audit controls. Limit synthetic history files to the lab; keep command evidence redacted. If a real secret appears, treat it as potentially exposed rather than relying on deleting a history entry.

## 10. Engineering applications and trade-offs

| Scenario | Useful facility | Production boundary |
|---|---|---|
| Iterative ML dataset inspection | Recall a read-only preview, edit a path, complete exact artifact name | Verify dataset identity/version and working directory before use. |
| Data engineering troubleshooting | Find a prior diagnostic and reproduce it on synthetic input | Record explicit command, version, sanitized output and status in a reproducible runbook. |
| Developer workflow | Alias for a repeated local read-only view | Avoid aliases as shared deployment contracts. |
| CI/MLOps failure analysis | Explain why an interactive alias or profile is unavailable in CI | Use explicit interpreter, dependency paths, arguments and tested scripts. |
| Incident response | Safely recall a harmless diagnostic in an authorized context | Do not rerun commands automatically or expose real history; use authorized audit records. |

Recall reduces repeated typing, not necessarily runtime or engineering cost. A shorter command can hide important options or target a different executable. Completion improves path accuracy but does not prove data correctness. A repeatable job should be expressed as a checked command/script with known inputs, versioned configuration and explicit error handling, rather than a history index or personal alias. Keep the human convenience layer separate from the automation contract.

## 11. Independent practice (no complete solutions)

Work in a fresh fixture for each task. Predict outcomes before running; preserve the original inputs. Submit only sanitized command/output summaries and status observations, not a full history dump.

| Task | Independent challenge | Acceptance evidence |
|---|---|---|
| 1 — Recall | Enter two different safe previews; recall the older one with arrows and edit its operand. | Original and revised text, correct result, no unintended execution. |
| 2 — Reverse search | Create three distinct safe marker commands with a shared substring; locate an older match and cancel. | Search order and evidence that cancellation did not produce command output. |
| 3 — Completion | Resolve an ambiguous sample prefix, then complete the space-containing path. | Candidate reasoning and correct one-path read. |
| 4 — Retention | Predict the final list for five eligible commands with a limit of four, accounting for inspection. | Correct list order and explanation of displacement. |
| 5 — Filters | Compare adjacent duplicates with an intervening recorded different command. | Which entries survive and why; no sensitive inputs. |
| 6 — Persistence | Save a new synthetic history file, clear list, import it and prove no command was executed on import. | File presence, private mode, restored entries and cleanup. |
| 7 — Alias lifecycle | Define your own safe shorthand, inspect it, use it and remove it. | Classification before and after, result and removal status. |
| 8 — Alias failures | Explain and reproduce read-time versus fresh-child failure with a new harmless alias name. | Separate causes, expected statuses and recovery. |
| 9 — Engineering decision | Design an explicit replacement for a personal diagnostic alias used by a CI job. | Command contract, portability assumptions and argument handling; no script solution required yet. |
| 10 — Privacy | Draw a credential exposure map including list, file, terminal and external logs; use a fake marker only to test recording controls. | Distinguish prevention, containment and revocation; no secret evidence. |

## 12. Evidence, cleanup and mastery gate

### Evidence template

| Field | Record |
|---|---|
| Environment | Distribution, Bash version, terminal type, editing mode; redact identity/home path |
| Experiment / prediction | Identifier and predicted state transition |
| Actions | Sanitized exact command or key sequence, not full personal history |
| Observed result | Edited buffer, output excerpt, status where applicable |
| Interpretation | Explain mechanism and any mismatch |
| Safety check | Private fixture, no external targets, no real credentials, unchanged parent |
| Limitations | Unsupported keys or settings, documented-only portions |
| Cleanup | Named outputs and workspace absent |

### Explicit cleanup

In the child, return to a normal empty prompt; abort any unfinished search or input with Ctrl-G/Ctrl-C as appropriate. Ensure HISTFILE is unset and exit the child. Do not exit a real login session or another terminal by mistake. The parent should still be in the same private lab directory.

```bash
unset HISTFILE
exit
```

In the parent, verify `pwd -P` equals the previously recorded physical lab path and inspect the exact fixture inventory (including hidden files) with `ls -la -- input output logs`. Confirm all names are your synthetic files, not links or unrelated content. If the optional saved history file exists, verify it is the expected regular synthetic file; otherwise skip its removal. No glob or recursive deletion. The `-f` below is intentionally avoided; a missing or unexpected item should be investigated, not hidden.

```bash
if test -e output/saved.history || test -L output/saved.history; then
    if test -f output/saved.history && test ! -L output/saved.history; then
        rm -- output/saved.history
    else
        printf '%s\n' 'Unexpected history path: stop cleanup' >&2
        false
    fi
fi
```

Only if that step succeeds, remove the exact remaining files and empty directories. Verify the parent is still in the lab and no other files are present before removing them. Leave unexpected contents intact and investigate. The lab variable is the exact path obtained from successful mktemp, not a guessed path.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/sample-extra.txt input/lab.inputrc output/startup.history &&
rmdir -- input output logs &&
cd -- "$HOME" && rmdir -- "$lab" && test ! -e "$lab"
```

The parent shell's history was not the subject of the lesson; normal outer setup commands may be recorded by the parent. Never inspect or clear it as part of cleanup. The synthetic child startup file should remain empty because HISTFILE was unset. A failed `rmdir` protects unexpected contents; do not use recursive deletion to force success. If using a disposable VM, an authorized snapshot reset is an alternative.

### Mastery gate

Pass only when you can independently perform and explain all of the following:

- Draw the history/Readline/parser model and distinguish text recall from execution.
- Retrieve, edit and safely cancel a command using real interactive keyboard input; complete ambiguous and space-containing paths.
- Explain list retention, file persistence, filters and the effects of explicit writes, using evidence from synthetic history only.
- Demonstrate alias lifecycle, read-time substitution and a fresh-child failure; defend why CI should not rely on aliases.
- Identify credential exposure routes and explain why history settings cannot guarantee secrecy; preserve inputs and complete cleanup.
- Reproduce the results without the guide, resolve unexpected differences using local documentation, and explain at least one engineering trade-off.

All criteria are mandatory; an unavailable TTY means keyboard mastery remains pending. A successful demonstration is not evidence of complete module mastery. Record unresolved checks rather than marking them passed.

## 13. Key takeaways and next lesson

History stores input, Readline edits and recalls it, completion helps build the line, and aliases substitute command syntax. None is a trusted execution record or an automation interface. Inspect before accepting any recalled command. Keep the practice shell isolated, protect credentials, and convert repeated engineering actions into explicit reproducible commands.

Next: [24 — Command substitution and arithmetic expansion](24-command-substitution-and-arithmetic-expansion.md). Reuse variable expansion, quoting and exit-status awareness to capture bounded output and compute integer expressions. Continue later to [Lab 04 — Environment, PATH and shell startup diagnosis](../Labs/04-environment-path-and-shell-startup-diagnosis.md) after completing the SC05 lessons.
