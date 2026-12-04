# 11 — cat, tac, less, more, head, and tail

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC02-Filesystem-Navigation-and-Safe-File-Operations/`

## 1. Purpose and learning objectives

An engineer routinely inspects configuration, dataset samples, build output and application logs. Displaying everything is rarely the right default. This lesson develops the judgment to select an inspection utility, predict its output and resource behavior, and distinguish inspection from complete validation.

By the end you should be able to:

- Explain how `cat` streams file contents and concatenates multiple inputs, without editing them.
- Explain how GNU `tac` reverses records rather than characters.
- Select `head` or `tail` for a bounded preview and distinguish byte counts from line counts.
- Navigate, search and quit `less` and `more` in an interactive terminal.
- Observe a finite synthetic log using `tail -f`, stop the follower safely and understand the difference between following an open file and following a name.
- Identify unreadable, unknown, nonregular, binary, oversized or sensitive inputs before inspection.
- Interpret output and immediate exit status, diagnose missing files and missing utilities, and verify the result independently.
- Explain why a preview cannot establish dataset correctness or log completeness.

## 2. Prerequisites and study method

| Earlier learning | Reuse here |
|---|---|
| [02 — Lab setup](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Authorized normal-user workspace and recovery |
| [03 — Terminal and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Interactive versus noninteractive execution |
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands, immediate status |
| [05 — Documentation](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Inspect installed utility documentation |
| [07 — Navigation](07-pwd-ls-cd-and-directory-navigation.md) | Current location and listings |
| [08 — Paths](08-absolute-relative-paths-dot-dot-and-home.md) | Physical path and link awareness |
| [09 — Creation](09-mkdir-rmdir-touch-and-mktemp.md) | Private fixture and cleanup |
| [10 — Copying and links](10-cp-mv-ln-and-safe-rm.md) | Object identity and exact safe removal |

Reuse Stage 0 knowledge of files, bytes, encodings, processes and terminals. Follow Stage 1 overview admission and safe-command policy. If you cannot identify an authorized directory or stop an interactive utility safely, remediate before executing.

Study in this order: predict → read local help → inspect a bounded fixture → capture status → compare exact output → explain the mechanism → repeat independently. The recipe uses `printf`, `>`, `>>`, `&&`, `test` and simple variables under supervision; their detailed mechanisms are covered later. Do not substitute arbitrary filenames in guided commands.

## 3. Mental model: files, streams, lines and terminal display

A regular file is a sequence of bytes. A text convention gives meaning to those bytes (for example UTF-8) and usually uses newline to separate lines. A line is not necessarily one displayed screen row: wrapping can show a long line over many rows. A single character can occupy multiple bytes. A file can have a final line without a terminating newline.

```text
known regular file -> kernel open/read -> utility buffer/selection -> stdout -> terminal
                                             |
                                             +-> diagnostics (stderr)
                                             +-> command exit status
```

This is a conceptual model, not a measured syscall trace. The shell parses options and operands into arguments before executing the utility. The utility reads input through operating-system interfaces. It may buffer bytes, seek in a regular file, or read incrementally. A terminal interprets some output bytes as controls rather than displaying them literally. That is why an unknown file must not simply be dumped to the terminal.

- **Sequential stream:** `cat` can emit chunks as it reads; it need not hold a whole regular file in memory.
- **Reverse records:** `tac` must locate records from the end; seekable and nonseekable inputs have different costs. GNU `tac` can use temporary storage for nonseekable input. It is not a constant-cost preview.
- **Prefix selection:** `head` can stop after obtaining the requested prefix, though internal reads may fetch more than the output contains.
- **Suffix selection:** `tail` may seek near the end of a regular file; nonseekable streams may require reading through to EOF and retaining the needed suffix.
- **Paging:** a pager controls display interactively; it may read, cache or seek more data as you navigate. Moving to the end or searching a huge file may still cost substantial I/O.

These utilities are not format-aware CSV/JSON parsers. A line can be one record, part of a multiline record, or several logical values. Reading can update access time depending on mount policy, so read-only inspection does not mean every metadata field is immutable.

### 3.1 Select the tool by intent

| Need | Utility | Cost / limitation |
|---|---|---|
| All bytes of small known text | `cat` | Output grows with entire input |
| Reverse order of known lines | `tac` | Whole output; not a chronological sort |
| Browse and search interactively | `less` | TTY and installed pager required |
| Basic page-by-page viewing | `more` | Behavior varies; limited backtracking on streams |
| First N lines | `head -n N` | N lines need not be small in bytes |
| Last N lines | `tail -n N` | May read entire nonseekable stream |
| First/last N bytes | `head -c N` / `tail -c N` | Can split an encoded character |
| Observe appended log data | `tail -f` | Keeps running; explicitly stop it |

## 4. `cat` — inspect and concatenate

Common GNU syntax: `cat [OPTION]... [FILE]...`. With ordinary file operands it reads them in operand order and sends output to stdout. Without a file, or with a lone `-` operand, it reads standard input. Typing `cat` without operands in a terminal may therefore wait for input; do not confuse waiting with a crash. For this lesson always name the known fixture.

| Option | Effect |
|---|---|
| none | Output bytes unchanged for ordinary Linux files |
| `-n` | Number displayed lines, including empty lines |
| `-b` | Number nonempty displayed lines; overrides `-n` |
| `-s` | Reduce consecutive empty lines to one |
| `-T` | Render tabs visibly |
| `-E` | Mark line endings |
| `-A` | Combine GNU nonprinting/tab/end display modes |
| `--` | End GNU option processing; quote operands separately |

Options such as `-n` and `-A` change the output representation, not the input file. They are useful for known text diagnostics, not a guarantee that arbitrary hostile input is safe to display. `cat file1 file2` does not automatically insert a separator or a newline between inputs. If an operand fails, output from other operands can still appear. Always check status as well as content.

Do not use `cat` for a massive log, an executable, a device node, an unknown FIFO, or a file containing credentials. Do not redirect output to its input path: the shell may truncate it before `cat` opens it. Redirection is treated in lesson 17.

## 5. `tac` — reverse record order

Common GNU syntax: `tac [OPTION]... [FILE]...`. Its default separator is newline. With conventional newline-terminated text, the last line appears first, and each line retains its internal character order. Multiple files are processed in operand order, with each file reversed separately. This does not reverse the entire sequence of concatenated files.

```text
input          output
alpha          gamma
beta     ->    beta
gamma          alpha
```

GNU options `-s STRING`, `-b` and `-r` affect record separation, placement and regex interpretation. They are not required for this lesson; use default newline records. A missing final newline can yield surprising adjacency because the default separator attaches to the preceding record. Do not assume `tac` manufactures missing newlines. Do not confuse reverse record order with reversing characters, sorting timestamps or filtering logs. A nonseekable input can be buffered in temporary storage; avoid unbounded or live input.

## 6. `head` — inspect the beginning

Common GNU syntax: `head [OPTION]... [FILE]...`. Default: first ten lines of each operand, or fewer when the input ends. An empty file can successfully produce no output.

| Example syntax | Meaning |
|---|---|
| `head -n 3 -- FILE` | First three lines |
| `head -c 8 -- FILE` | First eight bytes |
| `head -n 0 -- FILE` | Zero lines |
| `head -q -n 1 -- FILE1 FILE2` | First line of each, no filename headers |
| `head -n -2 -- FILE` | GNU: all but last two lines; not a bounded preview |

Multiple files normally have filename headers; `-q` suppresses and `-v` forces headers in GNU. A small line count is not a hard byte limit: one line could be huge. Byte-limited output is only appropriate for known safe text, and can split a UTF-8 sequence. Do not interpret byte count as Unicode character count. Use explicit positive `-n N` for the basic portable-style preview and verify options on your implementation.

## 7. `tail` — inspect the end and observe additions

Common GNU syntax: `tail [OPTION]... [FILE]...`. Default: last ten lines per operand. Like `head`, it accepts standard input and supports `-q`/`-v` headers on GNU.

| Example syntax | Meaning |
|---|---|
| `tail -n 2 -- FILE` | Last two lines |
| `tail -c 6 -- FILE` | Last six bytes |
| `tail -n +2 -- FILE` | Start at line two and output through EOF |
| `tail -n 0 -- FILE` | No initial lines |
| `tail -n 2 -f -- FILE` | Initial last two lines, then new data |
| `tail -n 0 -f -- FILE` | No initial lines; observe additions |
| `tail -F -- FILE` | GNU: follow name and retry opening |

`+2` means start at the second line, not the last two. GNU `-F` tracks the name and retries; ordinary GNU `-f` follows the open file descriptor by default. If a log is renamed and a replacement is created, the two modes can observe different objects. Neither promises delivery of every record across truncation, rotation or failure. A static `tail` finishes; a follower may wait indefinitely. Use only a finite, authorized fixture, stop with Ctrl-C in its own foreground terminal, then confirm the prompt returned. Do not send signals to arbitrary PIDs. Detailed job control, log rotation and production monitoring belong to later modules.

## 8. Pagers — `less` and `more`

A pager displays text in portions based on terminal size and user commands. It is not a text editor. Some pager features can invoke external commands or editors, so use only navigation commands and known text. Do not use raw-control display options, shell escapes or editor-launch features. Local settings (`TERM`, `LESS`, `MORE`, pager preprocessors and history) can affect behavior. Use the admitted clean shell, do not edit global configuration, and consult installed help when behavior differs.

### 8.1 `less`

Syntax: `less [OPTIONS] [FILE...]`. Common options include `-N` (display line numbers), `-S` (chop long lines; horizontal navigation needed), and `-i` (case-insensitive search subject to the implementation's pattern-case rules). Prefer ordinary display first. For this lesson `LESSSECURE=1` disables dangerous features in standard less; `LESSOPEN` is unset in the example to avoid input preprocessors, `LESSSECURE_ALLOW` is unset to prevent environment-based feature exceptions, and `LESSHISTFILE=-` disables saving the less history. These are defense-in-depth, not a sandbox.

| Key pressed inside less | Action |
|---|---|
| Space / `f` | Next screen |
| `b` | Previous screen |
| Enter / `j` | Forward one line |
| `k` | Back one line |
| `g` / `G` | Start / end |
| `/beta` then Enter | Search forward for the literal example pattern beta |
| `?beta` then Enter | Search backward |
| `n` / `N` | Repeat search in same / opposite direction |
| `h` | Help (quit help to return) |
| `q` | Quit pager |

Search uses patterns, not necessarily literal matching for arbitrary special characters. The simple `beta` example needs no regex knowledge. Full pattern matching belongs to Module 03. `less` can start before all input is read; searching to the end still may be costly. It may behave like a noninteractive filter when stdout is redirected. Do not use redirected execution as proof of interactive navigation mastery.

### 8.2 `more`

Syntax on util-linux: `more [OPTIONS] FILE...`. `more` presents successive screenfuls, may exit automatically at EOF, and varies by implementation and terminal. On util-linux, `-n N` sets the number of displayed lines per screenful. Use `more --help` if installed. In other implementations this option may differ.

| Key pressed inside more | Action (util-linux) |
|---|---|
| Space | Next screen |
| Enter | Next line |
| `b` | Back a screen when reading a regular file; not pipes |
| `/beta` then Enter | Forward pattern search |
| `n` | Repeat search |
| `h` or `?` | Help |
| `q` | Quit |

For a short file, it may immediately display everything and return to Bash. In that case do not type pager keys at the shell prompt. Prefer `less` for richer browsing, `more` for basic paging where available, and `head`/`tail` for noninteractive preview. If a pager is missing, do not install it just to run a demonstration; record the missing live competency and follow the authorized installation process if later approved.

## 9. Lab admission and fixture

All examples below use GNU Coreutils and Bash on an authorized local Linux environment; the `more` example targets util-linux. No network, GPU, root privileges, real dataset or package installation is needed.

Before starting, verify normal-user identity with `id -u` (not 0), admitted Linux home, sufficient space, physical location, and recovery plan. A private directory is not a security boundary against hostile same-user code. Use a dedicated clean Bash session, without automatic exit-on-error for these demonstrations. Stop on any unexpected result. Each experiment uses a fresh fixture unless the instructions specifically require two terminals in one fixture. Run only the commands in the blocks; the result descriptions are not shell commands.

First check availability (do not mistake missing commands for missing files):

```bash
command -v cat tac head tail
command -v less
command -v more
```

Check each result separately; an absent optional pager is a pending activity. Use local `cat --help`, `tac --help`, `head --help`, `tail --help`, `less --help` and `more --help` only for installed implementations that support these options. `man 1 NAME` is another functional reference if installed.

Create one fresh fixture in the approved Linux home (not a host share or symlink). Execute the following line, then check the displayed physical path before proceeding:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

If the creation or navigation fails, stop. Only in that new directory, run the setup recipe and verify the four input names plus the additional known text files. The setup writes only new, explicitly named files. `printf` is used with fixed formats.

```bash
mkdir -- input output logs &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'one\n' > 'input/with space.txt' &&
printf 'hidden\n' > input/.hidden &&
printf 'dash\n' > input/-note.txt &&
printf 'first\n\n\nsecond\tvalue\n' > input/layout.txt &&
printf '01 start\n02 prepare\n03 alpha\n04 beta\n05 train\n06 validate\n07 beta\n08 finish\n09 done\n10 end\n11 extra\n12 final\n' > input/pages.txt &&
printf 'start\nready\n' > logs/run.log &&
ls -la -- input logs
```

Check status immediately and stop if any setup operation fails. All supplied input is ASCII, newline-terminated and small. No unknown file contents are required. Read only the authorized explicit paths; never follow unexpected symlinks, special files or unknown redirects. Check paths and `ls -ld` metadata before reading. For actual unknown content, defer classification to lesson 12; an extension is not proof of text. `ls` can itself render problematic names, so restrict this lab to the known synthetic names.

## 10. Guided practical experiments

### Experiment 1 — full contents and operand order

```bash
cat -- input/sample.txt
cat -- 'input/with space.txt' input/-note.txt
```

Expected: alpha, beta, gamma on separate lines, followed by one and dash from the second command. Both should succeed. Observe why quoting preserves the spaced filename. `--` protects supported commands against option interpretation; it does not authorize a path.

### Experiment 2 — diagnostic display without editing

```bash
cat -n -- input/layout.txt
cat -b -- input/layout.txt
cat -A -- input/layout.txt
```

Expected: `-n` numbers four lines; `-b` numbers two nonempty lines; `-A` shows end markers and the tab marker. Empty lines remain present unless separately squeezed. Verify that these display transformations did not edit the source. Do not confuse displayed line numbers with original data.

### Experiment 3 — reverse records, not characters

```bash
tac -- input/sample.txt
tac -- input/sample.txt 'input/with space.txt'
```

Expected first output: gamma, beta, alpha. Second output: gamma, beta, alpha, one. Each operand is reversed separately. The original still starts with alpha.

### Experiment 4 — bounded prefix

```bash
head -n 1 -- input/sample.txt
head -n 10 -- input/sample.txt
head -c 5 -- input/sample.txt
printf '\n'
```

Expected: alpha; all three lines; then exactly five ASCII bytes spelling alpha. The final `printf` is only a display newline, not part of `head`'s five bytes. Explain why a request for ten lines succeeds on a three-line file.

### Experiment 5 — bounded suffix and starting offset

```bash
tail -n 1 -- input/sample.txt
tail -n 2 -- input/sample.txt
tail -n +2 -- input/sample.txt
tail -c 6 -- input/sample.txt
```

Expected: gamma; beta and gamma; beta and gamma again; gamma plus newline (six bytes). For a longer file the second and third commands differ; predict their results for `input/pages.txt` before testing independently.

### Experiment 6 — multiple operands and zero lines

```bash
head -n 1 -- input/sample.txt 'input/with space.txt'
head -q -n 1 -- input/sample.txt 'input/with space.txt'
tail -n 0 -- input/sample.txt
printf 'zero-status=%s\n' "$?"
```

Expected: first invocation has filename headers and one line from each input; second produces alpha and one without headers. Third emits nothing and succeeds. A zero status does not imply that useful data was present.

### Experiment 7 — controlled missing-file failure

```bash
cat -- input/absent.txt input/sample.txt
printf 'cat-status=%s\n' "$?"
head -n 1 -- input/absent.txt
printf 'head-status=%s\n' "$?"
tail -n 1 -- input/absent.txt
printf 'tail-status=%s\n' "$?"
```

The absent file must not exist in this fixture. Expected: diagnostics, nonzero statuses (do not rely on a universal numeric error code); `cat` also outputs the valid operand. Diagnostics and normal output may appear in different order on a terminal. Status must be captured immediately. Do not create a missing file merely to silence the error; confirm the intended path first.

### Experiment 8 — interactive less (optional installed utility)

If `less` exists and an actual interactive TTY is admitted, run:

```bash
env -u LESSOPEN -u LESSCLOSE -u LESS -u LESSSECURE_ALLOW LESSSECURE=1 LESSHISTFILE=- less -- input/sample.txt
```

Inside the pager, type `g`, then `/beta` and Enter. If beta is already on the initial screen and the search reports no further match, return to the beginning and try a longer file. Quit with `q`; confirm the shell prompt is back. Separately open `input/pages.txt` with the same command, replacing only the final operand, use `g`, `G`, `?beta` and `n`, and quit. Do not press pager keys after the shell has returned. Expected: matching text found when the search range includes it; screen layout depends on terminal and version. Record any unavailable or not-demonstrated portion, not a fictitious pass.

### Experiment 9 — interactive more

In a clean interactive terminal with util-linux more installed:

```bash
env -u MORE more -n 3 input/pages.txt
```

Press Space, then Enter, observe successive pages, and press `q` while the pager is still running. Try `/beta` from near the start in a separate fresh invocation if supported. The file has twelve lines, deliberately more than one three-line page. Expected: successive portions; exact prompt and placement vary. To cover the roadmap's short-file example, also run `more input/sample.txt`; it may immediately return, or you may need `q`. Record what happened, not an assumed prompt. Never use the editor or shell commands inside the pager.

### Experiment 10 — bounded synthetic log observation

This exercise intentionally appends a single known line to the synthetic log. It is a write operation, unlike the preceding inspections. Confirm that `logs/run.log` is the expected regular file in the new fixture; do not use a symlink or an existing application log.

1. In terminal A (at the fixture root), run the follower below. Verify the initial `ready` line appears before proceeding. Do not start another job in this terminal while it is running.

```bash
tail -n 1 -f -- logs/run.log
```

2. Open a second admitted terminal B. Navigate manually to the exact physical fixture path recorded during setup, then confirm `pwd -P` and `ls -ld -- logs/run.log`. Both terminals must refer to the same fixture. Only then append once:

```bash
printf 'finished\n' >> logs/run.log
```

3. Terminal A should display `finished` after the append (timing varies). Stop the follower with Ctrl-C in terminal A as soon as the line appears, or within ten seconds if nothing appears. Confirm the prompt returned. If you need to capture status, do it immediately; signal interruption status varies by shell and context. Do not kill another process or leave a follower unattended. If a second terminal is unavailable, perform the static preview and mark live following pending.
4. Back in terminal A, run the finite command:

```bash
tail -n 2 -- logs/run.log
```

Expected: ready, finished. Confirm `start` remains in the file if you inspect this tiny known log using `cat`. The append is the only intentional input-content change in the experiment; no production logs, log rotation or persistent monitoring.

## 11. Safety, troubleshooting and compatibility

Before inspection, establish target identity, authorization, regular-file type, known text provenance, size bound and exit plan. For an enormous known text file, prefer a small byte/line preview suited to the task, but do not treat any preview as complete validation. A pager or follower can still consume resources; never run on devices, infinite streams or unknown pipes in this module. If the file is binary or has terminal controls, do not dump it even with `head`; defer safe classification and encoding-specific inspection. Reading sensitive logs can disclose identifiers, prompts, keys and customer data. Keep evidence synthetic and redact locally. No real secrets in history or screenshots.

| Symptom | Reason to investigate | Safe response |
|---|---|---|
| `cat` waits | No operand or a nonregular input | Stop owned foreground operation with Ctrl-C; check intended regular file |
| Filename split into two | Unquoted spaces | Verify path; quote the operand |
| Output looks corrupted | Unknown encoding/control bytes | Stop viewing; use later classification lesson |
| No output but success | Empty file or zero count | Verify intent and expected state |
| Output plus nonzero status | Partial success across operands | Inspect each source and capture status |
| `tac` seems incorrect | Missing final newline, per-file reversal | Check known input boundaries; do not invent records |
| Pager immediately exits | Short file, no TTY or pager settings | Confirm prompt; use longer known fixture in a TTY |
| `less` not found | Optional utility missing | Use available pager/preview; mark less live test pending |
| `tail -f` appears stuck | No appended bytes or wrong object | Stop, verify writer and path; do not assume failure |
| Log output seems out of order | Writes, buffering, rotation or timestamps | Verify source and context; no chronological guarantee |

GNU/Linux examples are not universal. `tac` is not a mandatory POSIX utility; BSD/BusyBox and other implementations may differ in availability, options, suffixes and follow semantics. Check local `--help` or manual only where supported. VM, native Linux and WSL may expose different filesystem and terminal behavior; containers/CI may lack a TTY, pager or utilities. Use documentation and paper traces when a live test is unavailable, but keep its competency pending. No automatic installation or system configuration changes.

## 12. Engineering applications and trade-offs

| Engineering context | Appropriate inspection | What it cannot establish |
|---|---|---|
| Data engineering | `head -n 5` on authorized small text sample | Schema correctness across all rows, multiline record structure |
| ML / MLOps | `tail -n 10` of a synthetic experiment log | Model accuracy, convergence, full job success |
| Backend / SRE | Pager for known runbook, bounded log suffix | Incident completeness, root cause or durable log retention |
| DevOps / CI | Explicit finite preview with status checking | Correct deployment solely from displayed output |
| AI infrastructure | Bounded review of synthetic inference metrics | Full latency distribution, token-cost accuracy, GPU health |
| GenAI and agentic engineering | Inspect sanitized fixture logs | Prompt safety, tool authorization, evaluation correctness |

For small text, `cat` is simple. For a large seekable log, a short suffix often reduces I/O and display volume, but line length, input type and storage behavior matter. A pager adds interactive context; finite previews fit automation better. Reverse order may help reading recent events only when record order corresponds to chronology, and may be wasteful for huge files. These are qualitative trade-offs, not measured performance claims. Advanced filtering, structured parsing, streaming processing, production monitoring and orchestration are deferred.

## 13. Independent practice

Use fresh private fixtures and change the synthetic values where appropriate. Predict exact output and status, then verify. Do not request complete solutions until you have attempted the tasks.

1. Choose a utility for viewing all lines of a small text file and another for its last two lines. Explain why the choices differ.
2. Given two known files containing three and two distinct lines, predict the order of `cat` and `tac` across both operands; test the prediction.
3. Create a known three-line ASCII fixture with one empty line. Explain which `cat` numbering mode counts the empty line and verify.
4. For a six-line fixture, predict the difference between last two lines and output starting at line two. Verify both.
5. Predict the exact bytes emitted by a five-byte prefix of a known ASCII fixture. Explain what may happen with UTF-8 characters; use paper reasoning for the multibyte case.
6. Inspect a two-file input with filename headers and then without headers. Explain when suppressing labels can make evidence ambiguous.
7. Combine a missing operand with a valid one. Record the immediate status and distinguish diagnostic output from successfully read bytes.
8. Navigate and search a longer known fixture in `less` and `more` where installed. Return to the prompt; record unavailable utilities separately.
9. Follow a single appended line in an independent synthetic log and stop within the specified bound. Explain descriptor-follow versus name-follow using a diagram, without rotating a real log.
10. Write a short decision note for an engineer asked to inspect a huge unknown file containing possibly sensitive data. State what to verify before reading, and why a preview is not validation.

## 14. Evidence, cleanup and mastery gate

Use one row per activity; keep actual outputs separate from documented expected outputs. Never record a pass based on reading alone.

| Activity | Utility/version | Prediction | Actual output/status | Verification | Limitation/remediation |
|---|---|---|---|---|---|
| Example ID | Installed implementation | Expected bytes/lines | Learner-observed, or pending | Source state, stop/cleanup | Missing tool or mismatch |

Check every owned follower has stopped and both shells are at a prompt. After verifying the physical fixture directory, inspect explicit file names and contents. Retain sanitized evidence separately. Remove only the exact known files created by the guided setup (plus independently created files only after individual verification). If any unexpected file or link exists, stop rather than broadening deletion. These cleanup commands are for an unchanged guided fixture, not arbitrary paths:

```bash
rm -i -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt input/layout.txt input/pages.txt logs/run.log
rmdir -- input output logs
```

Read and approve each prompt only for its known file. Verify the directories are gone; if not, inspect rather than escalating. Move to the approved parent (`cd ..` after verifying the lab's physical location and that it was directly created under that parent); remove only the now-empty exact directory by its verified basename with `rmdir -- NAME` (replace NAME manually with the known lab name; do not paste the placeholder). Ensure terminal B has also left the fixture before removing it. No recursive or wildcard deletion, no privilege escalation. If anything is uncertain, leave the workspace in place and seek authorized recovery.

### Proposed lesson-level mastery checklist

- Explain byte, line, record and screen-row distinctions, and predict output for all six utilities.
- Independently select and use `cat`, `tac`, `head`, `tail` for a new small fixture, including a deliberate missing operand and immediate status capture.
- Navigate, search and quit each available pager; missing live practice remains pending.
- Demonstrate bounded log following and foreground interruption in the admitted environment.
- Verify source content is unchanged except for authorized append; explain possible access-time changes and verify cleanup.
- Explain resource, security and completeness limits without confusing a successful preview with a valid dataset.

All applicable checks require evidence, not numerical guessing or reading completion. Safety violations or unexplained failures block practical progression until remediated. If required tools or a second terminal are unavailable, document the alternatives and revisit the unverified practical tasks. Use [Lab 01](../Labs/01-terminal-navigation-and-help-scavenger-hunt.md) for documentation habits and [Lab 02](../Labs/02-safe-file-operations-in-a-sandbox.md) for safe file operations. Later [Lab 03](../Labs/03-stream-redirection-and-exit-status-experiments.md) integrates stream/status behavior.

## 15. Key takeaways and next lesson

Choose inspection by intent: entire small known text, reverse records, interactive paging, bounded prefix/suffix or finite log observation. A line count is not a byte limit; file extensions do not establish content type. Verify the immediate exit status and the actual result, preserve original data and stop owned interactive operations. Do not overextend this lesson into regex, structured-data processing or production logging.

Next: [12 — file, stat, readlink, and realpath](12-file-stat-readlink-and-realpath.md). Learn to inspect file types, metadata and canonical paths before selecting inspection or modification operations. Complete the current mastery tasks or record explicit pending checks before advancing.
