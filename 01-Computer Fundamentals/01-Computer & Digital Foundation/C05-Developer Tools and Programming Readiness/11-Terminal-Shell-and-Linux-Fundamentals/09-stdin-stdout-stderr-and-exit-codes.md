# 09 — Standard Input, Standard Output, Standard Error and Exit Codes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](08-sort-uniq-cut-wc-and-text-processing.md) · [Next lesson](10-pipes-and-input-output-redirection.md)

> **Safety boundary:** Work only in the verified, private Case G workspace prepared in Lesson 03. All live examples in this lesson are bounded read-only observations or session-local shell operations. No output files, elevated privileges, unknown executables, real logs, system configuration changes, credential inspection or uncontrolled input streams. The deliberately absent sample file is an expected failure case, not a request to create it. Stop if the actual environment differs from the approved assumptions.

## 1. Introduction, prerequisites and learning objectives

### 1.1 Why streams and status exist

Imagine asking an application to search eight fictional log records for errors. You need three different pieces of information:

- Which records satisfy the search condition?
- Did the program encounter a problem while attempting the search?
- Did the program complete according to its documented contract?

The records are useful data. A message about a missing file is a diagnostic. The completion status is a separate value the shell obtains when the command finishes. Mixing these three things makes automation unreliable. A program could print a perfectly plausible result before encountering an error. Another program could succeed without printing anything. A search could legitimately select no records.

An operating system supplies conventions for communicating input and output between programs and their environment. Command-line applications commonly use three standard streams: standard input (`stdin`), standard output (`stdout`) and standard error (`stderr`). A shell also observes a command's exit status. These mechanisms make it possible to compose small programs without requiring every program to know how every other program is implemented.

A stream is an ordered flow of data, such as bytes read from a file or written to a terminal. An exit status is a value representing how a command completed, according to its contract. It is **not** another line of the stream. A verified task outcome is the conclusion you reach after checking the inputs, streams, status and expected result together.

### 1.2 Prerequisites

Recall Module 08 (processes, process lifecycle, parent/child relationships, interprocess communication and signals); Module 10 (file descriptors, open/read/write/close, text formats and integrity); Module 02 (ASCII, UTF-8 and LF); Lesson 01 (shell versus program), Lesson 03 (workspace and safety), Lessons 06–07 (file inspection and grep), and Lesson 08 (text transformations and counts). No programming or advanced shell scripting is required.

Before continuing, answer these questions without notes:

1. What is the difference between a program and a running process?
2. What does a file descriptor identify in a Unix-like process?
3. What is the difference between a filename and the content stored in a file?
4. What are the three ordinary GNU grep status outcomes?
5. Why does an empty search result not prove that the input contained no matching record?
6. What is the byte representation of LF, and why does it matter for line-oriented input?

**Expected reasoning:** A program is executable instructions; a process is a running execution context with resources. A descriptor is a process-local integer referring to an open I/O resource. A filename is a name used in path resolution, not file content. GNU grep ordinarily returns 0 for selected lines, 1 for no selected lines and 2 for an error. Empty output can arise from missing input, an incorrect pattern or failure. LF is hexadecimal `0A` in ASCII/UTF-8; line-oriented tools use it as a record boundary in the supplied fixture. Correct all six before live practice.

### 1.3 Outcomes and required depth

| Depth | Outcome |
|---|---|
| M | Explain why programs have standard streams and identify the conventional descriptors 0, 1 and 2. |
| M | Draw the terminal, shell, process and I/O relationships, including the separate completion-status path. |
| M | Distinguish a filename argument, input bytes, normal output, diagnostic output and exit status. |
| M | Predict and record stdout, stderr and immediate Bash exit status for successful commands, no-match searches and missing-file errors. |
| M | Capture `$?` immediately, explain why subsequent commands replace it, and interpret command-specific status conventions. |
| M | Verify task success independently, including input identity, matching criteria, expected records and source preservation. |
| M | Apply workspace, privacy, bounded execution and evidence requirements without elevation or error suppression. |
| A | Explain buffering, descriptor inheritance, signal-related status and differences between PowerShell and Bash. |
| D | Defer full pipe and redirection behavior, descriptor duplication, per-stage status, `pipefail`, job control, shell error-handling programs and production observability. |

M = independently master; A = awareness/explain; D = defer implementation. Lesson 10 is responsible for full pipes and redirection, Lesson 15 for owned process lifecycle, and Lesson 17 for script-reading and execution. This lesson establishes the I/O and status model they depend on.

## 2. Standard streams as a communication contract

### 2.1 The problem of connecting programs

Consider a utility that prints a record. If it had to know the physical screen model, the type of keyboard, the path of every future destination file and the details of every other program that might receive the record, it would be difficult to reuse. Instead, the operating system offers abstractions for I/O. The shell can arrange the resources to which a program reads or writes. The program can use a familiar interface without assuming that its output always goes to a screen.

A typical Unix-like command begins with conventional open descriptors for input, output and diagnostics. This is a convention established by the launching environment, not a promise that every descriptor is open, connected to a terminal or used by every program. A process can use other descriptors and other I/O mechanisms. It can close or replace a standard descriptor. A graphical program, service or background process need not interact with a human terminal at all.

```text
Simplified interactive Linux session (normal terminal-connected defaults)

Human keyboard / terminal application
                 |
                 v
        shell: reads and interprets command text
                 |
                 | starts a program with arguments, environment, I/O resources
                 v
        +---------------------------------------------+
        | command process                             |
        |                                             |
        | fd 0  stdin   <--- input source             |
        | fd 1  stdout  ---> ordinary data destination|
        | fd 2  stderr  ---> diagnostic destination   |
        +---------------------------------------------+
                 |
                 | completion information (not text in fd 1 or fd 2)
                 v
        operating system -> waiting shell -> command status
```

The shell itself has I/O resources. An external program often inherits the shell's open descriptors when launched, subject to the shell's setup and descriptor inheritance rules. A built-in command runs within the shell in the ordinary foreground case and can use the shell's streams. A separate child is not necessary merely because a command has output or a status.

### 2.2 Standard input (`stdin`)

Standard input is a conventional input channel from which a program may read data. In Unix-like environments it is normally associated with file descriptor 0.

Depending on the launching arrangement, that input can be terminal input, bytes from a regular file or a pipe connected to another program. The program decides whether it needs to read from stdin. For example, `cat` without file operands can read stdin; `cat -- data/numbers.txt` opens the explicitly named file instead. A program may read a named file in addition to or instead of its standard input. The filename itself is an argument, not a stream of file contents.

A finite regular file reaches its end after its last byte. A terminal or a live producer can remain open and leave a command waiting for input. This is why this module always uses named finite trusted inputs or explicitly bounded supplied examples. Do not start an input-reading command with no operand merely to see what happens.

### 2.3 Standard output (`stdout`)

Standard output is the conventional channel for ordinary program results, normally descriptor 1. Examples include the lines selected by `grep`, a count printed by `wc`, the path printed by `pwd`, and a message produced by `printf`.

A program can emit zero bytes on stdout and still succeed. A successful comparison of identical files using ordinary `cmp` is an example from earlier learning. Conversely, stdout may contain partial or misleading results when a command fails or addresses the wrong input. Data may be text or binary; this module uses only safe, small known text. Never assume that arbitrary stdout is safe to display or interpret as executable shell text.

### 2.4 Standard error (`stderr`)

Standard error is a separate conventional output channel, normally descriptor 2. It often carries warnings, error messages or progress diagnostics. For instance, a search utility can write matching records to stdout and explain an unreadable input on stderr. Another program may use stderr for useful progress even when it succeeds. Programs are not required to follow one universal diagnostic convention.

When stdout and stderr both refer to the terminal, their text appears in the same terminal window. That visual presentation does not mean the streams are identical. Text can arrive in a different order than expected because of buffering, scheduling, terminal rendering and the way the program writes. Do not infer the exact source descriptor or chronological order from colour, line position or the word `ERROR` alone.

### 2.5 A comparison of the three streams

| Name | Conventional Unix fd | Direction relative to command | Typical contents | Does it imply success or failure? |
|---|---:|---|---|---|
| stdin | 0 | Input | Bytes provided by terminal, file or pipe | No |
| stdout | 1 | Output | Normal results or data | No |
| stderr | 2 | Output | Diagnostics, warnings or progress | No |

The descriptor numbers are process-local identifiers, not physical addresses, ports, process IDs or file positions. Two processes can both use descriptor 1 yet write to different destinations. Two descriptors can refer to the same destination. The number 2 does not mean failure; it is the conventional descriptor for a diagnostic stream. An exit status of 2 is a different concept that must be interpreted by command-specific rules.

### 2.6 Streams, terminal and shell responsibilities

```text
Input route examples (paper model; not simultaneous requirements)

keyboard -> terminal -> fd 0 of command -> read operation
regular file --------> fd 0 of command -> read operation
another process -----> pipe -> fd 0 of command -> read operation

Output route examples

command -> fd 1 -> terminal or regular file or pipe
command -> fd 2 -> terminal or another configured destination
```

The terminal emulator provides the interactive interface; the shell interprets commands and arranges the resources; the program determines which data it reads and writes; the kernel manages the underlying resources, access control and I/O. This is a simplified educational model, not a complete specification of terminal drivers, runtime buffering or kernel internals. For example, a pseudoterminal can mediate terminal communication, and a program may have several threads or use a language runtime's buffered I/O library.

## 3. Internal mechanism: descriptors, I/O and process completion

### 3.1 The descriptor model

In Unix-like systems, an open regular file, pipe or terminal can be accessed through a file descriptor. A process has a table of references. At a conceptual level:

```text
Process A descriptor table                 Underlying I/O resources

  0 [input reference]  -----------------> terminal input
  1 [output reference] -----------------> terminal output
  2 [diagnostic ref.]  -----------------> same terminal output endpoint
  3 [additional ref.]  -----------------> opened sample log file

Process B may use the same numbers for entirely different resources.
```

The row numbered 3 is illustrative; no program is guaranteed to select that particular descriptor for a named input. File descriptors refer to open-file descriptions or other kernel I/O objects. File permissions and directory traversal affect whether a resource can be opened. Once a file is open, path renaming or deletion does not necessarily invalidate that existing reference, as learned in Module 10. Do not repeat those operations here.

A program reading a named file usually requests an open operation, obtains a descriptor, reads the bytes and eventually closes the resource. Programs may use C library streams or another language runtime rather than raw descriptor operations. The words stdin, stdout and stderr can refer to those higher-level standard stream objects too. Buffering and encoding may add behavior on top of the descriptor; the introductory mapping to 0/1/2 describes the conventional underlying Unix I/O arrangement, not a universal language-runtime guarantee.

### 3.2 Command arguments versus input

Study this command from Lesson 07:

`grep -F -- '|ERROR|' logs/events.log`

| Part | Interpretation |
|---|---|
| `grep` | Command name, resolved to the selected GNU utility |
| `-F` | Fixed-string matching rather than a regular-expression pattern |
| `--` | End of options for this implementation |
| `'\|ERROR\|'` | Quoted shell word whose content is the literal delimiter-bounded severity pattern; the quote characters themselves are not passed |
| `logs/events.log` | Explicit relative filename operand, not the bytes in the file |

The backslashes before vertical bars in the table are Markdown escapes, not characters to type into the shell. The executable command shown above contains the exact intended pattern.

The shell parses the input line, preserves the literal pattern under single quotes, resolves the command, and passes arguments. The utility opens the named sample log, reads its content, compares each line against the fixed string, and emits selected lines. It does not need to read keyboard input in this case. The file's data does not become a shell command. If it cannot open the input, it reports a diagnostic and returns its error status.

### 3.3 Completion information is separate from I/O

When a foreground external command completes, the shell can obtain completion information through the operating system's process-wait mechanism. The operating system distinguishes normal termination and signal termination; the shell interprets this information into the command status it makes available to the user. A shell built-in can return its own status directly to the shell. Neither mechanism requires printing a numeric value to stdout or stderr.

```text
Timeline of a typical foreground external command

T0: Shell interprets command and prepares arguments and descriptors.
T1: Program begins and reads its authorized input.
T2: Program writes zero or more result bytes and diagnostic bytes.
T3: Program completes normally or terminates abnormally.
T4: Shell obtains completion information and updates its command status.
T5: Learner captures that status before issuing an unrelated command.
```

Output can be written long before completion. Buffering may delay visible output. A program can return a status without producing visible text, and it can print a result without returning success. Full low-level wait-status encoding, process groups, asynchronous jobs and signal handling are beyond this lesson.

### 3.4 Four layers of evidence

| Layer | Question | Example |
|---|---|---|
| Expected result [C/S] | What should happen on the verified fixture? | Three ERROR lines |
| Actual streams [O] | What did the command emit? | Three matching lines and no diagnostic |
| Actual command status [O] | What value did the shell report immediately? | 0 |
| Verified task outcome | Do the input, matching rule, output and status satisfy the question? | Yes, if the three lines agree with the independently checked fixture |

Do not copy an expected result into the actual-observation column. Do not infer the exit status from stdout. Do not infer task correctness from an exit code alone.

## 4. Execution environment, fixture and operational safety

### 4.1 Shared command-card context

All Bash code blocks marked **live** use this same context unless explicitly stated otherwise. Examples are one command at a time except that a command and its immediate status capture form one observation sequence. Do not type prompt symbols or the labels ROOT, stdout or stderr as commands. Blocks labelled **expected**, **paper-only** or **conceptual** are not execution instructions.

| Context item | Requirement |
|---|---|
| Operating system | Existing approved Linux environment; native Linux, existing WSL 2 Linux distro or authorized existing Linux VM |
| Reference implementation | Debian GNU/Linux 13, GNU Bash 5.2.x, GNU grep 3.11, GNU Coreutils 9.7; no claim that these are latest or universally portable |
| Shell | Existing trusted nested Bash from Lesson 03; no untrusted aliases/functions or command overrides; normal interactive use |
| Shell assumptions | `LC_ALL=C`; default pipeline status (pipefail off for this module's baseline); noclobber on; default IFS and glob options; no automatic error-exit behavior that would prevent the intended nonzero-status demonstrations |
| Working directory | Physical root of the approved Case G workspace recorded in `ROOT` |
| Filesystem | Approved local filesystem, private ordinary-user-owned regular fixture files, no symbolic links, junctions, host mounts, synced/shared locations or uncontrolled directories |
| Privileges | Ordinary user only; never root, administrator or privilege escalation |
| Dependencies | Bash built-ins `printf`, `true`, `false`, `pwd`, `type`, `command`, `help`; GNU grep; GNU `ls`, `wc`, `sha256sum` if already present |
| Input | Only known synthetic Case G files and short constant strings explicitly provided in this lesson |
| Effect | R = read-only inspection; S = session-local state, such as `rc` assignment. No W writes in live examples; no P process-control exercise. External utilities run as normal bounded commands. |
| Resource limits | At most 64 files, 16 KiB per file, 2 MiB total workspace logical data, 3 directory levels per search, 20 lines per preview; original 100 MiB free-space setup threshold; commands should complete in seconds; stop an owned foreground observation at 10 seconds if unexpected |
| Privacy | Do not copy real paths, prompts, usernames, hosts, credentials, full environment or real logs into evidence |
| Cleanup | No files created or deleted in this lesson; keep the Case G root and fixtures for Lesson 10; local `rc` can remain in the nested shell |

If a utility is unavailable, use the paper trace and record U for the unperformed live test. Do not install software to force the exercise to work. Bash live competency remains pending until the mandatory task is demonstrated in an approved environment. PowerShell/macOS alternatives below have their own semantics and are not Bash substitutes for the core mastery gate.

### 4.2 Pre-execution checklist

Before any live example:

1. Confirm the approved existing ordinary-user session and recorded Case G root from Lesson 03. Do not guess a value for `ROOT` or change it merely to make a check pass.
2. Run `pwd -P` privately and compare the full physical path with the previously recorded root. If incorrect or unknown, stop and re-establish the workspace using Lesson 03/04. Do not run any fixture command outside it.
3. Verify each exact input path and its parent using the previously established read-only inspection procedure (`ls -ld -- logs`, `ls -ld -- logs/events.log`, for example). Check the path, type, ownership, expected size, no links, and authorized scope before reading. An intermediate component can be a link too. Stop on unexpected objects.
4. Verify command identity using `type` and local help, including the actual GNU grep implementation. Review each flag. If shell options or prompt hooks alter the intended status capture, stop and use the known clean teaching session rather than modifying persistent configuration.
5. Check the intended input's identity, exact contents or hash, and limits. A file called `events.log` is not automatically the correct sample.
6. Predict stdout, stderr and exit status separately, then execute only the approved example. Capture status immediately before other observations or help commands.
7. Verify the observed output independently and record sanitized evidence. On unexpected error, stop, investigate through read-only checks, and retry only after the cause is understood.

The following are live R observations (one at a time) for the established root; `id -u` prints effective numeric user ID, `pwd -P` the physical directory, `type` describes command resolution, and `grep --version` identifies the GNU utility. Expected output varies by environment. Zero status means the observation command completed, not that the environment is automatically safe. If UID is zero or a resolution is unexpected, do not continue.

```bash
id -u
pwd -P
type printf
type grep
grep --version
```

Do not share raw paths or identifying details. The full setup, space checks, known shell options and fallback route are in Lessons 02–03. This lesson does not re-create the workspace or replace those procedures.

### 4.3 Case G source data

These are the exact original fictional log records from Lesson 03. The log is ASCII-compatible UTF-8, LF line endings, no BOM, no header, trailing LF. Each line has five fields separated by one literal ASCII vertical bar: HH:MM, severity, service, status code, latency in milliseconds.

**Supplied source [S] — `logs/events.log`:**

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
09:02|WARN|api|429|25
09:03|INFO|db|200|8
09:04|ERROR|api|500|45
09:05|INFO|worker|200|15
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

The meaning of ERROR in this exercise is the second field equal to `ERROR`, not any number above a threshold and not arbitrary occurrences of that text in other fields. Because the schema has been validated by inspection and these fictional field values are constrained, the fixed literal `|ERROR|` selects the intended rows in this exact fixture. It is not a general structured-data parser.

**Supplied source [S] — `data/numbers.txt`:**

```text
2
10
2
1
```

The numbers file contains four newline-terminated lines, nine bytes. The labels file contains `api`, `worker`, `api`, `db`, `db` on separate newline-terminated lines. No source bytes need to be changed.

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
├── out/
├── scratch/
└── scripts/
    └── report.sh
```

Any known leftover disposable scratch item from earlier lessons must already be documented; this lesson does not require its removal. The deliberate test path `logs/missing.log` must be absent, including as a dangling symbolic link. Check the complete known `logs/` listing before using it; if anything unexpected exists, stop, do not alter it to manufacture an error. The other deliberately absent token is `ABSENT_TOKEN`, a pattern in a valid input rather than a path.

### 4.4 Pre- and post-lesson integrity ledger

Expected reference hashes [C/S] from the unchanged Case G data:

| Path | Bytes | SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

After checking the exact regular paths, use the following live R observation if GNU `sha256sum` is available. It reads only the seven known files, prints their digests and relative names, and does not execute the script. `--` ends options; quoting preserves the spaced path. Capture status immediately if recording it; compare each hash individually against the ledger. Expected ordinary status is 0, but a successful hash command alone does not establish a match. No output files are written. On discrepancy stop. If unavailable, compare known bytes using the supplied data and record the verification gap; do not claim a hash was checked.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

The expected combined logical size is 185 + 9 + 21 + 12 + 7 + 14 + 414 = 662 bytes. This is content length, not allocated disk blocks. Hash matching establishes strong content-equivalence evidence with a trusted reference, not authorship, authenticity, unchanged access times or durable storage. No file is intentionally modified by these examples; reading can affect access times or caches.

## 5. Exit status: what it means and what it does not mean

### 5.1 Completion contract

A command's exit status is a numeric result interpreted according to its own documented behavior. Zero conventionally indicates successful execution or a true condition. A nonzero value can mean an unexpected error, an expected false condition or another outcome specified by the utility. Bash normally exposes statuses in the range 0–255. Do not interpret that as a universal application error taxonomy, a raw kernel wait status or a guarantee that an arbitrary program uses the same meanings.

| Command/context | Status | Interpretation under this lesson's assumptions |
|---|---:|---|
| Bash `true` | 0 | Intentionally returns success |
| Bash `false` | 1 | Intentionally returns a false/non-success result |
| GNU grep, ordinary selection | 0 | At least one line selected and no relevant error in the ordinary mode used here |
| GNU grep, ordinary selection | 1 | No lines selected |
| GNU grep, ordinary error | 2 | Error during invocation or execution, such as missing input |
| Bash command search failure (paper only) | 127 | Usually command not found |
| Bash found but cannot execute (paper only) | 126 | Usually command found but cannot be invoked |
| Bash fatal signal termination (paper only) | 128 + N | Bash convention for signal number N; e.g. SIGINT commonly 2, giving 130 |

The last three rows are recognition-only. Do not intentionally execute an unknown executable, change executable permissions or send signals to demonstrate those values. Signal termination is not inferred conclusively from a numeric status alone: a program can also deliberately return the same number. Raw OS completion information contains distinctions a shell status may not preserve. Other shells, platforms and utilities may report differently.

### 5.2 Why a nonzero status is sometimes correct

Consider the question “Does this fixture contain a record with a particular marker?” If a valid search examines the authorized input and finds none, that is a legitimate answer. GNU grep uses status 1 to communicate it. Treating all nonzero statuses as missing-file errors loses information. Treating all nonzero statuses as harmless also loses information.

The command contract matters. For example, status 1 from GNU `cmp` normally indicates files differ; status 1 from GNU grep ordinarily indicates no selection. The same number can mean different things in different programs. Read the actual utility's documentation and know its invocation mode. GNU grep's quiet `-q` mode has special success behavior when it finds a match, even in some error circumstances; do not use it here. We use ordinary explicit-file matching so output and diagnostics remain observable.

### 5.3 Printed numbers are not exit codes

A result can contain the character `2` because there are two warnings, two records or a value of two in the input. That number is output data. A shell status of 2 from a missing-file search is completion metadata. Their numeric values happen to be equal, but they have different roles.

**Paper-only comparison:** A program prints `0` and returns status 1. Another prints `1` and returns status 0. The first has printed the character zero but reported a nonzero completion status; the second has printed one and reported zero completion status. No contradiction exists unless the program's own contract promises something else.

### 5.4 Empty output, diagnostic text and status combinations

| stdout | stderr | Status | Possible meaning (not universal) |
|---|---|---|---|
| Empty | Empty | 0 | Successful silent operation |
| Data | Empty | 0 | Ordinary successful result |
| Empty | Empty | 1 | Valid no-match GNU grep search |
| Empty | Diagnostic | 2 | GNU grep missing input in the single-file example |
| Partial data | Diagnostic | Nonzero | Some input was processed before a failure |
| Data | Warning | 0 | Program succeeded but reported a warning |
| Data | Empty | 0 | May still be the wrong dataset or wrong interpretation |

These are possible combinations, not rules for reverse-engineering a status from text. Only the actual captured status and documented semantics resolve it. In a terminal, a program's diagnostics and ordinary text can look alike. Never hide a diagnostic just to produce clean-looking evidence.

## 6. Bash status capture and safe controlled demonstrations

### 6.1 What `$?` means

In Bash, `$?` expands to the status of the most recently completed foreground pipeline (which can be a single command). In this lesson we normally use a single command at a time. A subsequent command, even a harmless inspection or print, can replace the current status. A simple assignment with no command substitution normally has status 0 if it succeeds, which also replaces the previous status.

The correct observation sequence is to execute the target command and capture its status immediately in a session-local variable. `rc` is a chosen learner variable name, shorthand for return code; it is not a built-in magic identifier. Its value is a string representing the saved number. `rc=$?` has no spaces around the assignment operator. The shell expands `$?` before completing the assignment. Later commands can alter `$?`, but the saved `rc` stays unchanged until you assign a new value or otherwise change it.

Use the command and its capture together in the same trusted teaching session, as two consecutive lines or a single approved observation line separated by `;`. Do not run a command, stop to inspect help, then try to reconstruct the earlier `$?`. Interactive prompt hooks or an automatic error-exit setting can interfere with experiments; use the known clean nested Bash setup rather than changing persistent shell configuration. In an ordinary interactive reference Bash with no such hooks, the consecutive-line sequence works as intended. A semicolon here merely sequences two commands; full shell composition is introduced in Lesson 10.

### 6.2 First controlled observation: visible success

**Command card (live R/S):** Bash built-in `printf`, ordinary user, no input file, no writes, shared Case G context in §4.1. Purpose: print one trusted string and save the actual completion status. `%s` substitutes a string; `\n` produces LF; single quotes preserve the format; `"$rc"` expands the saved value as a single argument. `rc=$?` saves the status before another command can replace it. Expected completion is 0 for the first `printf` under normal terminal output conditions. Check both text and saved status. Stop on unexpected write error or state.

```bash
printf '%s\n' 'test'
rc=$?
printf 'printf rc=%s\n' "$rc"
```

**Expected combined visible stdout [C/S]:**

```text
test
printf rc=0
```

**Expected original command stderr:** empty. **Original status:** 0. The second printed line is created by your observation command, not by the original `printf`. The shell's status value was obtained separately. The displayed 0 is a textual representation of the saved status.

### 6.3 Silent success and intentional false condition

**Command card (live S/R):** Bash built-ins `true`, `false` and `printf`; no file operands, no input, no elevation or writes. `true` and `false` intentionally differ in completion status without printing anything under ordinary invocation. This is an approved expected nonzero example. Capture immediately, then print the saved value. If the shell unexpectedly exits or stops before capture, record U and use the paper trace; don't rerun in an unfamiliar configuration.

```bash
true
rc=$?
printf 'true rc=%s\n' "$rc"
```

**Expected stdout of `true`:** empty. **Expected stderr:** empty. **Expected status:** 0. The final print displays `true rc=0` followed by LF.

```bash
false
rc=$?
printf 'false rc=%s\n' "$rc"
```

**Expected stdout of `false`:** empty. **Expected stderr:** empty. **Expected status:** 1. The final print displays `false rc=1` followed by LF. The absence of output in both commands is identical; their completion statuses are different.

### 6.4 Demonstration: losing versus saving a status

**Paper-only faulty observation** (reason about it; do not use this as evidence):

```text
false                     -> status 1
printf 'inspecting\n'      -> normally status 0
read the current $?       -> 0, no longer the status of false
```

Why does this happen? The shell updates its special parameter after the second command. The learner has measured the wrong event. Printing `$?` after an unrelated command cannot recover the old status.

**Correct live R/S demonstration:** same built-ins, same safe environment; `;` separates the intentionally false command from immediate status assignment. The final print reads the saved variable. No files are accessed or changed.

```bash
false; rc=$?
printf '%s\n' 'observation complete'
printf 'saved=%s current-before-this-print=%s\n' "$rc" "$?"
```

**Expected output [C/S]:**

```text
observation complete
saved=1 current-before-this-print=0
```

The second `printf` evaluates both arguments before it executes. The saved value describes `false`; the current value describes the preceding print. That final print will in turn update the shell's current status. This is why the saved field in a journal is better than an unexplained screenshot of a later `$?`.

### 6.5 Status capture with source input: one immediate observation

The form `command; rc=$?` can avoid a prompt between the command and the assignment when both are entered as one understood line. It is not a general script or safety guard; it does not prevent the first command from being wrong. Avoid automatic command substitution or extra operations between execution and capture. The exercises in §7 use the original roadmap's consecutive-line syntax; the single-line form is an optional session-local observation technique.

## 7. Guided Case G search: match, no match and error

### 7.1 Predict first

Review the eight rows supplied in §4.3. Independently identify ERROR lines (2, 5, 7), and verify that the invented token `ABSENT_TOKEN` appears nowhere. Confirm `logs/missing.log` is not a file, directory or dangling link in the known `logs/` directory. A successful search on a verified valid file and a failed attempt to open an absent input are different experiments.

**Live R preflight (only after the general checks):** list the known directory including dot names; `-l` requests long metadata, `-a` includes hidden names, `--` ends options. Confirm the directory contains the exact expected file and no unexpected objects; do not share owner/group fields or timestamps. Status 0 from `ls` indicates successful listing, not authorization to change its contents.

```bash
ls -la -- logs
```

If any unexpected file, link, error or permission mismatch appears, stop. Do not create or delete `missing.log`. For each of the three following cards use the actual GNU grep confirmed in §4; `-F` means literal matching and `--` terminates option parsing. The single quotes protect `|` from shell interpretation. All data and pattern inputs are small, trusted, bounded and known; no standard input waiting is required because an explicit file operand is supplied.

### 7.2 Experiment A — selected records and status 0

**Intent:** answer “Which records have ERROR severity?” **Effect:** R search, S status capture. **Expected:** three matching lines, no diagnostic, status 0. No writes, no elevated privileges. If expected output differs, check exact file identity, quoted pattern, utility identity, locale and schema before considering a repeat.

```bash
grep -F -- '|ERROR|' logs/events.log
rc=$?
printf 'match rc=%s\n' "$rc"
```

**Expected grep stdout [C/S]:**

```text
09:01|ERROR|worker|503|80
09:04|ERROR|api|500|45
09:06|ERROR|worker|502|60
```

**Expected grep stderr:** empty. **Captured status:** 0. **Observer's stdout:** `match rc=0` and LF. Verify the three records by checking the original log lines, not by treating the trailing status print as a log record.

```text
Input: 8 known log lines
  -> literal matching on verified schema
  -> stdout: 3 selected lines
  -> stderr: no diagnostic
  -> status: 0
  -> independent check: source line positions 2, 5, 7
```

### 7.3 Experiment B — valid search without matches and status 1

**Intent:** answer “Does the valid sample contain the token ABSENT_TOKEN?” **Effect:** R/S. Input is still the same approved existing log; the token is not a filename. **Expected:** zero output bytes and no diagnostic for the ordinary search; status 1. This is a valid negative result, not an instruction to suppress errors or modify the file.

```bash
grep -F -- 'ABSENT_TOKEN' logs/events.log
rc=$?
printf 'no-match rc=%s\n' "$rc"
```

**Expected grep stdout:** empty (no selected lines, no LF emitted). **Expected grep stderr:** empty. **Captured status:** 1. **Observer's stdout:** `no-match rc=1` and LF. The visible status line is your own print, not a matching record. Independently inspect the eight supplied rows for the token. Status 1 supports a no-match conclusion for this input and predicate, not for all possible logs.

### 7.4 Experiment C — missing input and status 2

**Intent:** observe the difference between no selected lines and inability to access the requested file. **Effect:** R/S; no input file is created. **Prerequisite:** the exact `logs/missing.log` path is confirmed absent and its parent is an authorized, link-free directory. If it exists or you cannot verify absence, skip this case and record U. Do not alter permissions or delete anything. **Expected:** no selected output bytes, diagnostic on stderr, status 2 for this ordinary GNU grep invocation. Diagnostic wording, quoting and prefixes vary.

```bash
grep -F -- '|ERROR|' logs/missing.log
rc=$?
printf 'missing rc=%s\n' "$rc"
```

**Expected grep stdout:** empty. **Illustrative diagnostic [S], not a guaranteed literal string:**

```text
grep: logs/missing.log: No such file or directory
```

**Expected diagnostic channel:** stderr. **Captured status:** 2. **Observer's stdout:** `missing rc=2` and LF. This case does not support a conclusion about the number of errors in the missing file. It establishes that the requested input could not be processed. A missing path is expected here only because it was deliberately selected and verified absent in the controlled fixture. The same error in the real task requires investigation.

### 7.5 Comparing the four required roadmap observations

| Original command | stdout before observer print | stderr | Captured status | Task interpretation |
|---|---|---|---:|---|
| `printf '%s\n' 'test'` | `test` and LF | Empty | 0 | Successful output in normal conditions |
| GNU grep on ERROR | Three fixture records | Empty | 0 | Selection matches independent expected result |
| GNU grep on ABSENT_TOKEN | Empty | Empty | 1 | Valid no-match on verified existing file |
| GNU grep on missing.log | Empty | Missing-input diagnostic | 2 | Input failure, not a zero-error result |

The same visible empty stdout arises in Experiments B and C. Their diagnostic and completion information distinguish them. If a program emits partial records and fails, preserve the diagnostic and mark the output incomplete; do not treat it as a successful final result.

### 7.6 What is actually observed in a terminal?

The terminal may display ordinary output and diagnostics in one window. The learner knows the expected stream assignment from the utility's contract and the documented example; if the terminal did not separate channels, do not label a channel separation as independently measured. Record the visible output [O], the immediate status [O], and the stream interpretation [D/C] separately. In this lesson no redirection is required to separate live captures. Lesson 10 will teach explicit stream routing and verification. If your environment displays an unexpected diagnostic or extra prompt, preserve sanitized evidence and stop.

## 8. Standard input from a finite source and deliberate diagnostics

### 8.1 Compare named-file input and standard input

Lesson 08 used `wc -l < logs/events.log` to count newline characters. Revisit that exact form to understand where bytes enter the program. The `<` symbol is interpreted by Bash, not passed to `wc` as a filename. It arranges the command's descriptor 0 to read from the named file. Full redirection syntax, destination safety and descriptor operations belong in Lesson 10. Here the operation is read-only and bounded by the original fixture.

**Command card (live R/S):** GNU `wc` 9.7 reference profile, Case G physical root and previously verified regular `logs/events.log`; ordinary user only. `-l` counts LF newline characters. No output file is specified, no file creation or modification is intended. Capture each command's status immediately. Stop if the file is missing, larger than the fixture or unexpected. A successful count must be compared to the eight validated records.

```bash
wc -l -- logs/events.log
rc=$?
printf 'named-file rc=%s\n' "$rc"
```

**Expected original stdout [C/S]:** the count 8 followed by the filename `logs/events.log` and LF; leading or separating whitespace can vary. **Original stderr:** empty. **Status:** 0.

```bash
wc -l < logs/events.log
rc=$?
printf 'stdin rc=%s\n' "$rc"
```

**Expected original stdout [C/S]:** the count 8 and LF, without a filename (spacing is not the result). **Original stderr:** empty. **Status:** 0. In both cases the original file supplies the bytes. The source descriptor route differs.

```text
Named-file form                    Standard-input form

shell -> arguments -> wc           shell opens input file
                         |                      |
                      open file                 v
                         |                 fd 0 of wc
                         v                      |
                  bytes -> count          bytes -> count
                         |                      |
                       fd 1                   fd 1
                         |                      |
                      8 + name                 8
```

A named-file invocation may not use stdin at all. The redirection form changes the command's input arrangement for its execution, not the contents of the file. Both commands return 0 under ordinary successful conditions. The newline count is 8 because every supplied record ends with LF. On another file with a missing final LF, `wc -l` may not equal the number of visually perceived records. Check the actual data contract before interpreting the count.

### 8.2 Diagnostic output without an error

We can deliberately send a trusted short message to descriptor 2 without creating a failure. This is a minimal preview of descriptor routing, not a general redirection exercise. The shell operator `>&2` in this context makes the command's ordinary output descriptor refer to the current diagnostic destination for the duration of the command. It does not open a file named `2`. It does not mean exit status 2. The original Bash output arrangement is restored after this ordinary built-in command finishes.

**Command card (live R/S):** Bash built-in `printf` in the same clean interactive Case G session; no files, no keyboard input, no elevated privilege, no disk writes. Purpose: observe one known synthetic diagnostic string and its status. The command has no dangerous or untrusted input. Stop on an unexpected descriptor or output error. The supplied default assumption is that stderr is connected to the terminal. If not, use the paper trace rather than experimenting with destinations.

```bash
printf '%s\n' 'sample diagnostic' >&2
rc=$?
printf 'diagnostic rc=%s\n' "$rc"
```

**Expected original stdout:** empty. **Expected original stderr:** `sample diagnostic` and LF. **Original status:** 0, provided the write succeeds. **Observer stdout:** `diagnostic rc=0` and LF. The diagnostic string is intentionally not a real warning or failure. The terminal may display both lines together. This exercise illustrates that a successful command can write to stderr. A diagnostic label is not automatically proof of a fault.

### 8.3 Printed data may disagree with status (paper-only trace)

The following model is supplied data [S], not a program to create or run:

```text
Fictional command X:
  stdout = "0\n"
  stderr = empty
  exit status = 1

Fictional command Y:
  stdout = "1\n"
  stderr = empty
  exit status = 0
```

`\n` here represents LF in the model, not a pair of literal characters in the output. X printed zero and returned one. Y printed one and returned zero. Neither output alone tells you the status. To decide whether either accomplished its objective, you need its contract and the expected result. Do not invent a status meaning from a printed number.

### 8.4 Signals and interrupted operations (awareness)

A program can end because it completed its work or because it was interrupted or otherwise terminated. In a normal terminal configuration, Ctrl+C requests an interrupt to the foreground process group; an application can handle, ignore or defer it. Bash's convention for a command terminated by fatal signal N is 128 + N. For SIGINT numbered 2 in the reference Linux profile, this gives 130. This is not a guarantee that every Ctrl+C produces status 130: a program may handle the signal and exit with a different value, or the terminal may be configured differently.

Do not deliberately interrupt the shell, signal an arbitrary process or run a long-lived process to demonstrate this. The module safety contract already requires stopping an unexpected owned foreground observation within the prescribed limit. If interruption occurs in actual practice, record its real outcome; do not write 130 simply because the paper example says so. Lesson 15 covers bounded owned jobs and signals in more detail.

## 9. From command success to verified task completion

### 9.1 An engineering failure without an execution failure

Suppose the intended task is “count the ERROR records in Case G.” A valid command can count WARN instead, complete normally and report a correct count for the wrong predicate. Case G has three ERROR records and two WARN records. A zero status for the WARN query does not make its count a correct ERROR count.

**Command card (live R/S):** GNU grep, same verified Case G log, `-F` literal, `-c` count selected lines, `--` end options. No files created, no writes, no external input. Purpose: compare two valid but different questions. `-c` counts selected lines, not every occurrence of a pattern within a line. Independently tally the second field of each source record first. Run each as a separate approved observation.

```bash
grep -Fc -- '|WARN|' logs/events.log
rc=$?
printf 'warn rc=%s\n' "$rc"
```

Expected original stdout: `2` and LF. Expected stderr: empty. Expected status: 0. This is a correct WARN count, not an ERROR count.

```bash
grep -Fc -- '|ERROR|' logs/events.log
rc=$?
printf 'error rc=%s\n' "$rc"
```

Expected original stdout: `3` and LF. Expected stderr: empty. Expected status: 0. Independent calculation: ERROR at 09:01, 09:04 and 09:06; count = 1 + 1 + 1 = 3. WARN at 09:02 and 09:07; count = 2. INFO at 09:00, 09:03 and 09:05; count = 3. Reconcile the total: 3 + 2 + 3 = 8 records. The count and status must be interpreted against the intended question and valid schema.

| Evidence | WARN query | ERROR query |
|---|---|---|
| Input identity | Case G log | Case G log |
| Matching predicate | severity WARN | severity ERROR |
| Normal output | 2 | 3 |
| Diagnostic | None expected | None expected |
| Exit status | 0 | 0 |
| Meets intended ERROR-count objective? | No | Yes, after independent verification |

The WARN result is not wrong as a WARN result. It is wrong if presented as the answer to the ERROR question. This is a semantic task error rather than an execution error. It is particularly important in AI engineering: a model evaluation utility can run successfully while selecting the wrong evaluation split, counting the wrong failures, or evaluating the wrong model version.

### 9.2 The five-part task verification contract

```text
Intended question
      |
      v
Input identity + authorization -> correct command + predicate
      |                                     |
      +--------------------+----------------+
                           v
                 stdout + stderr + status
                           |
                           v
            independent expected-result check
                           |
                           v
               accepted / rejected / unresolved
```

A task is accepted only when all applicable requirements are satisfied:

1. **Input correctness:** known Case G, correct path, expected bytes and schema; no unintended resource access.
2. **Command correctness:** correct resolved utility, options, arguments and selection condition.
3. **Completion semantics:** immediate status is appropriate to the command and objective, and diagnostics are understood.
4. **Result correctness:** compare selected records or count to an independent source-based prediction. Confirm no missing or duplicated evidence.
5. **Safety and preservation:** all commands stayed in scope; original fixture bytes are unchanged; evidence is sanitized and accurately labelled.

If a required part cannot be verified, mark the conclusion unresolved. An operation can be correctly classified as a failed command while still fulfilling the learning objective of demonstrating error handling. Conversely, a command returning zero can fail the application-level acceptance check. These are two levels of outcome, not contradictory labels.

### 9.3 No-match is not no-error without context

A negative result has scope. “No selected lines in this exact validated sample for this exact literal pattern” is defensible after checking status 1. “There were no application errors” is not supported if the query searched a different marker, the log omitted records or the data format changed. An absent input with status 2 is not even a successful negative search. Do not fill missing records with zeros to make a report look complete.

At a later stage, pipeline stages can also hide earlier failures if only the final status is considered. For now, reason about commands individually. The complete explanation of how a downstream counter can report zero despite an upstream failure belongs in Lesson 10.

## 10. Troubleshooting and common mistakes

### 10.1 Evidence-first diagnosis

When the expected result differs from an observation, stop new operations. Preserve the immediate status and sanitized diagnostic. Do not suppress messages, retry blindly, change permissions, add elevated privileges or manufacture a missing file. Establish which level failed: shell parsing, command resolution, input access, matching criteria, command output, status capture or final interpretation.

| Observation | Possible explanation (hypothesis, not proof) | Safe diagnostic action |
|---|---|---|
| Expected three ERROR rows, got none and status 1 | Wrong literal, wrong fixture, different case | Recheck expected file and pattern; compare eight trusted records |
| No data, missing-input diagnostic, status 2 | Mistyped or absent path | Check the known physical root and exact parent listing; do not create the path |
| No data, permission diagnostic | Access denied or parent not searchable | Stop; check authorization and known metadata; no privilege bypass |
| Status unexpectedly 0 after an error | Another command replaced `$?` | Review the observation order; repeat only the approved test and capture immediately |
| `printf rc=0` appears after a command | Could be the observer's text rather than the target's stdout | Separate the original command from the observer print |
| Extra matching lines | Pattern may be too broad or input has changed | Manually validate fields and hashes; reject the result until explained |
| Long wait without result | Command may be waiting for stdin or another I/O resource | Stop own foreground observation within 10 seconds; use explicit finite input |
| Output visibly interleaved with diagnostics | Both streams may use same terminal, or buffering/scheduling differs | Record visible result and documented channel separately; do not infer precise order |
| Unexpected command identity | Alias, function, PATH or different implementation | Use previously taught `type` and local help; stop if not the selected utility |
| Unexpected shell exit before capture | Automatic error-exit setting or other shell behavior | Mark U; return to the approved clean learning session; do not edit profiles |

When the actual failure is the deliberate missing-input case, compare the observed diagnostic and nonzero status to the expected controlled failure. Do not “repair” it: its absence is intentional. When a path unexpectedly exists, the test is invalid rather than an opportunity to delete it.

### 10.2 Ten misconceptions to correct

| Misconception | Correct reasoning |
|---|---|
| stdin always means keyboard | It can be a file, pipe or another input source. |
| Every program reads fd 0 | A program can read explicit files or no input at all. |
| stdout always means screen | It can be routed to other resources. |
| stderr always means command failure | Warnings, progress and deliberate diagnostics can occur on success. |
| Descriptor 2 means exit status 2 | A descriptor is a resource reference; a status is completion metadata. |
| Empty output means zero matches | Missing input and other failures can also yield empty stdout. |
| Exit status 0 means the business task succeeded | Correct input, predicate, result and safety still need checking. |
| Nonzero always means unexpected error | A false condition or valid no-match can be intended. |
| `$?` retains the status of the last interesting command | It reflects the last foreground pipeline, including later observer commands. |
| Bash and PowerShell `$?` are the same | Bash exposes a numeric status; PowerShell uses a Boolean success indicator. |

### 10.3 Security and reliability implications

Error messages can expose private pathnames, host information, arguments or credential fragments. Even ordinary read-only output needs data minimization. Do not copy a real diagnostic into a public service or learning report. Replace local path prefixes with `ROOT`, paraphrase messages when needed, and record that the content is sanitized. Do not pretend a paraphrased message is byte-exact. Never interpret a log or diagnostic message as shell syntax, even if it contains words that look like instructions. An AI-generated explanation of a diagnostic is a hypothesis, not permission to run a command. Preserve genuine errors instead of forcing a success classification.

## 11. PowerShell and macOS alternatives

### 11.1 Why platform differences matter

The descriptor model in §§2–3 is the Unix-like teaching model. PowerShell is a different shell and automation environment. Its cmdlets commonly pass typed objects through a success pipeline, and it has additional output streams for distinct kinds of messages. It also supports native executable invocation, whose I/O and completion semantics depend on the executable, PowerShell version and platform. Do not assume an object-stream number is the same as a Unix process-local file descriptor.

Windows PowerShell 5.1 runs on Windows; modern PowerShell 7.x is cross-platform. Version-dependent native command behavior, stream conversion, preferences and error reporting may differ. Use local `Get-Help` and `Get-Command` and check `$PSVersionTable.PSVersion` as established in Lesson 02. Do not install a new shell just to finish this lesson.

| Concept | GNU Bash/Linux | Windows PowerShell 5.1 / modern PowerShell 7.x |
|---|---|---|
| Main output | stdout bytes for native Unix programs | Success stream (commonly objects for cmdlets); native output may be converted |
| Diagnostic channel | Conventional fd 2 for stderr | Error stream for PowerShell errors; native stderr handling depends on invocation/version |
| Additional message channels | Program convention or extra descriptors, not fixed PowerShell categories | Warning, verbose, debug and information streams in addition to success and error |
| Recent command outcome | `$?` numeric foreground pipeline status | `$?` Boolean success indicator; semantics depend on last operation |
| Native program's numeric status | `$?` after that foreground command | `$LASTEXITCODE` for the last applicable native program or script invocation |
| No selected result | Ordinary GNU grep status 1 | A successful cmdlet may emit no matching objects and still report success |
| Error handling | Utility-specific status plus diagnostics | Terminating/nonterminating errors, native exit status and version-dependent preferences |

For a PowerShell native executable, `$?` is generally true if the native exit code is zero, and false otherwise. A native program may have a documented nonzero status for a legitimate condition, just like GNU grep. For PowerShell cmdlets, `$?` reflects the operation's success/error behavior; `$LASTEXITCODE` is not refreshed for every cmdlet invocation and can contain an older native exit code. A script's effect on `$LASTEXITCODE` depends on how it was invoked and whether it explicitly used `exit`. Do not apply Bash's 0/1/2 mapping to a cmdlet that has a different contract. PowerShell 7 versions also differ in how errors from native commands can be surfaced under particular preference settings. Leave those settings unchanged.

### 11.2 Optional read-only PowerShell examples

**Alternate route only:** existing authorized PowerShell 5.1 or 7.x session, FileSystem provider, verified private workspace containing the exact synthetic Case G fixture. Confirm identity and working directory using Lesson 02. No modifications, elevation, installation, broad search, network or real log access. The commands below are optional documentation-supported comparisons, not execution-equivalence claims. If you cannot establish the PowerShell route, use the supplied trace instead. `-LiteralPath` prevents wildcard interpretation of the path argument by the cmdlet; `-Pattern` supplies a string; `-SimpleMatch` requests literal matching; `-CaseSensitive` makes the comparison case-sensitive for this ASCII fixture. `Select-String` normally emits match objects, not the same byte sequence as grep. Capture Boolean `$?` immediately in `$ok`; `Write-Output` displays the saved value. Its display formatting is not part of the original search result.

```powershell
Select-String -LiteralPath 'logs/events.log' -Pattern '|ERROR|' -SimpleMatch -CaseSensitive
$ok = $?
Write-Output $ok
```

Expected conceptual outcome [D/C]: three matching records as match objects, normally success (`True`) in this valid case. Depending on PowerShell host and formatting, the displayed result may include paths and line numbers; do not copy identifying paths into evidence. Validate the three selected line positions manually.

```powershell
Select-String -LiteralPath 'logs/events.log' -Pattern 'ABSENT_TOKEN' -SimpleMatch -CaseSensitive
$ok = $?
Write-Output $ok
```

Expected conceptual outcome [D/C]: no match objects, but a successful search operation may still produce `True`. This is not the same status convention as GNU grep's 1 for no match. Check actual local behavior. Do not intentionally generate a terminating error on an unknown host or rely on automatic error variables retaining prior state.

**Paper-only native-code comparison:** a trusted native program returns 7; PowerShell records `$LASTEXITCODE = 7` and the immediate `$?` is false under ordinary native handling. After a successful unrelated cmdlet, `$?` may become true while `$LASTEXITCODE` still holds 7. This illustrates why both the source operation and the appropriate status mechanism must be identified; it is not a program to run or a request to change error preferences.

### 11.3 macOS and other Unix-like systems

The conventional 0/1/2 descriptor model applies in a typical macOS terminal session too. macOS commonly uses Zsh as its configured shell; Bash may be present at a different version. Verify the actual interpreter and utility implementation with local documentation. BSD-derived utilities can differ from GNU flags, error diagnostics, count formatting and documented exit conventions. Do not claim the reference GNU grep's exact 2 error code is universally valid without checking the local implementation. The selected examples require no platform change. Use an approved existing Linux environment for the mandatory live Bash assessment; paper observations and optional alternatives do not replace it.

## 12. Independent practice and answer cards

Complete these after the guided cases. Predict first, then perform only the specified bounded observations in the same verified Case G root. Apply the shared card context and stop rules from §4. All live commands are read-only or session-local. No new files or folders are needed. Do not use the final answers as your observations.

### Task I1 — Draw and annotate a process I/O model (paper)

Draw a terminal, shell, program, named file, descriptors 0/1/2 and a separate completion-status arrow. Show how a utility could read a named file without consuming keyboard input. Explain the distinction between descriptor number 2 and exit status 2.

**Answer card:** descriptor 0 is the conventional input reference, 1 ordinary output, 2 diagnostics. The utility can open its filename operand through another descriptor. The shell observes the program's completion separately through the execution mechanism. Two references to the same terminal do not merge their identities. Status 2 has no inherent relationship to descriptor 2.

### Task I2 — Predict and verify a different valid literal selection (live R/S)

Use the verified `logs/events.log` to select INFO records. Predict exact lines, diagnostic and status. GNU grep `-F` treats pattern characters literally, `--` terminates options and the quoted pattern preserves vertical bars. Capture status immediately; the final `printf` is an observer command. No mutation or cleanup required.

```bash
grep -F -- '|INFO|' logs/events.log
rc=$?
printf 'info rc=%s\n' "$rc"
```

**Answer card [C/S]:**

```text
09:00|INFO|api|200|12
09:03|INFO|db|200|8
09:05|INFO|worker|200|15
```

Expected stderr empty, status 0, observer text `info rc=0`. Verify original lines 1, 4 and 6. Record the result separately from the three ERROR lines.

### Task I3 — Distinguish two empty-output outcomes (live R/S)

Use the approved `data/labels.txt` file (five trusted lines). Search for a fictional string that does not appear. Predict the status and distinguish this result from the earlier deliberately missing input. Same GNU grep flags and shell variable capture as above. No new file is created.

```bash
grep -F -- 'ABSENT_TOKEN' data/labels.txt
rc=$?
printf 'labels no-match rc=%s\n' "$rc"
```

**Answer card [C/S]:** original stdout empty, stderr empty, status 1, observer text `labels no-match rc=1`. In the missing-log case stdout is also empty, but stderr contains a diagnostic and status is 2. Correct interpretation depends on the file and search contract, not empty output alone.

### Task I4 — Immediate capture from a silent command (live S/R)

Predict the original output and status, and which status a later print would report. Only Bash built-ins and a local variable are used; no file operation. The semicolon separates the target command from capture in one input line.

```bash
false; rc=$?
printf 'independent saved=%s\n' "$rc"
```

**Answer card:** `false` emits neither stdout nor stderr and returns 1. The observer prints `independent saved=1` and LF, normally returns 0, and does not change `rc`. A later `$?` refers to the observer print instead of the original command.

### Task I5 — Classify outcomes without executing unknown programs (paper)

| Case | Supplied evidence | Your classification |
|---|---|---|
| A | Correct Case G ERROR query; 3 matching records; status 0 | |
| B | Verified existing input; no ABSENT_TOKEN match; status 1 | |
| C | Requested file absent; diagnostic; status 2 | |
| D | Correctly executed WARN count of 2; intended objective ERROR count | |
| E | Fictional application prints partial report, then error, status 3 | |
| F | Fictional application prints a warning on stderr, status 0 | |

**Answer card:** A is an accepted positive search after checking the exact records and integrity. B is an accepted negative search for that input and condition. C is an input execution failure, not evidence of no errors. D is successful execution but incorrect task selection. E is an incomplete/failed result according to the stated evidence; interpret status 3 according to that application's contract. F may be a successful operation with a warning; verify the warning's meaning and the application-level result before acceptance.

### Task I6 — Verify source preservation and assess safety (live R)

Repeat the seven-path hash check from §4.4. Compare the original hashes and byte ledger; verify the same known fixture files and that no new files were produced by Lesson 09. If a known earlier scratch copy exists, preserve its documented state. Do not remove or change it as part of this exercise. Record any limitation rather than claiming a check occurred. Hash equality cannot prove unchanged access timestamps or lack of any external activity; report the actual scope of verification.

**Answer card:** all seven hashes must match the ledger, no expected file mutations from this lesson, no new output files. Any unresolved discrepancy prevents lesson completion until explained.

## 13. Evidence, industry applications and engineering trade-offs

### 13.1 Learning journal record

Use the Lesson 09 section of [learning-notes.md](learning-notes.md). Create evidence records for the guided printf, three grep cases and independent tasks. Record source verification and any execution gaps. The expected evidence below is a scaffold, not a prefilled observation.

| Field | Record your own evidence |
|---|---|
| Date, lesson, case, evidence ID | |
| Environment (OS, shell, utility implementation and versions) | |
| Physical workspace role; ordinary-user verification | |
| Intended question, exact relative input and predicate | |
| Expected stdout, stderr and status [C/S] | |
| Actual visible output and immediate saved status [O] | |
| Actual channel capture or documented/inferred stream assignment [O or D/I] | |
| Diagnostic paraphrase, if needed (clearly marked) | |
| Independent result check, e.g. source line positions | |
| Input integrity and resource limits | |
| Outcome: accepted, rejected or unresolved, with reasoning | |
| Correction, pending gap, confidence score 0–2 and revisit date | |

Evidence types from the module: O actual learner observation; D documentation-supported; C calculated/manual expected; S supplied synthetic example; V independently tested reference implementation (not learner performance); I inference or hypothesis; U unavailable. Never mark a predicted result or author test as O. A screenshot of a terminal that combines streams does not independently prove the descriptor from which every line came. Keep notes separate from sample data; do not add learning evidence files to the curriculum tree beyond the prescribed files.

### 13.2 Why these mechanisms matter in engineering

| Discipline | Application of this lesson | What is reserved for later |
|---|---|---|
| Software Engineering | Check build/test exit status separately from console output; validate test selection | Build systems, automated tests and robust scripts |
| Data Engineering | Separate selected rows and diagnostics, distinguish zero records from failed ingestion | Structured parsers, orchestration and data-quality frameworks |
| Backend Engineering | Interpret service startup diagnostics, result channels and process completion | Service lifecycle, IPC and distributed failure handling |
| Distributed Systems | Recognize that local process success does not establish remote task success | Distributed acknowledgements, retries and consistency |
| DevOps / SRE / Platform Engineering | Ensure deployment and verification commands have an explicit success contract | CI/CD, monitoring, recovery and deployment safety |
| Machine Learning / Deep Learning | Verify training and evaluation command outcome, correct data and expected artifacts | Training frameworks, model validation and performance |
| MLOps / ML Platform Engineering | Avoid accepting a seemingly valid metric from a failed or incorrect experiment | Model lifecycle, pipeline reliability and metadata stores |
| Generative AI / LLM Engineering | Distinguish application responses from runtime diagnostics and request outcomes | API reliability, evaluation and serving |
| Agentic AI Engineering | Treat tool result, diagnostic and completion status as separate evidence; never execute log text as instructions | Tool permissions, sandbox enforcement and agent runtime controls |
| AI Infrastructure Engineering | Determine whether an inspection utility actually completed; avoid inferring infrastructure health from one status | Capacity, accelerator metrics, observability and production troubleshooting |
| Full-Stack AI / Solution Architecture | Define acceptance conditions that include results, dependencies, safety and operational constraints | End-to-end architecture and enterprise delivery |

### 13.3 Design trade-offs and limitations

Standard streams make command-line tools composable and enable results and diagnostics to be treated differently. The downside is that raw byte streams have limited built-in structure, so a consumer needs to know encoding, format, completeness and meaning. A human-readable diagnostic is not necessarily machine-parseable. A numeric exit status is compact and useful but cannot encode all context, particularly if several resources or processing steps are involved. A program-specific contract and independent validation are necessary.

Some tools separate ordinary output cleanly; others put progress, warnings or informational text in different places. A terminal display is convenient for manual debugging but may obscure channel origin or order. Recording more diagnostic information can improve reliability but raises privacy concerns. Prefer the minimum sanitized evidence needed for the task. Avoid collecting entire command histories, environments or real logs.

The module deliberately limits data and process duration. These exercises do not prove performance or safety for huge datasets, binary files, concurrent producers, malformed data, untrusted inputs or a production environment. Full error-handling automation, structured logging, observability and robust pipeline contracts belong to later lessons and engineering disciplines.

## 14. Knowledge assessment and measurable mastery criteria

### 14.1 Closed-notes questions

Answer independently before consulting the key. The questions supplement the module's formative and summative gates; they do not replace them. Each answer is worth one point for correct reasoning. Critical questions marked **(critical)** must be correct even if the aggregate target is met.

1. Why do programs use standard input and output conventions rather than always accessing the keyboard and screen directly?
2. Identify the conventional Unix descriptors for stdin, stdout and stderr, and their directions. **(critical)**
3. Is descriptor 2 equivalent to exit status 2? Explain.
4. Explain how `grep -F -- '|ERROR|' logs/events.log` can read a file without reading stdin.
5. Can stdout and stderr both appear in one terminal while remaining distinct channels?
6. Explain how a process's completion status reaches the shell in the ordinary foreground case, separately from printed output.
7. What are the ordinary GNU grep statuses for match, no match and error? **(critical)**
8. Why is no stdout with status 2 not equivalent to no stdout with status 1 in the Case G experiments? **(critical)**
9. Why does `false` returning 1 with no output not necessarily establish an unexpected failure?
10. Why is `rc=$?` performed immediately? What happens if a successful print intervenes? **(critical)**
11. Explain why a warning or diagnostic on stderr may accompany status 0.
12. A command returns 0 and prints two matching WARN records. The task was to select ERROR. Did the task succeed? **(critical)**
13. What is the difference between Bash `$?`, PowerShell `$?` and PowerShell `$LASTEXITCODE`?
14. Why must one not try to resolve an absent sample file by creating it or using elevated privilege? **(critical)**
15. Why does the command and status alone not prove unchanged input content or correct task completion? **(critical)**
16. What does 130 often represent under Bash/Linux conventions, and why is that not conclusive evidence of signal termination?
17. Why should a learner avoid starting an input-reading utility with no operand in this module?
18. If a terminal displays two lines of text without independent stream capture, how should the learner report the observation?

### 14.2 Answer key and reasoning

1. The standard interface decouples the utility from specific I/O devices and allows the environment to arrange input and output destinations.
2. 0 input (stdin); 1 normal output (stdout); 2 conventional diagnostic output (stderr). The numbers are process-local references in the Unix model.
3. No. A descriptor identifies an I/O resource. An exit status describes a completion outcome under a command-specific contract.
4. The filename is an argument; the program opens the explicitly named file and reads its bytes through an available descriptor. The shell does not automatically provide the filename contents as stdin.
5. Yes. Both descriptors can refer to the same terminal endpoint, while the logical channels remain distinct.
6. The OS provides completion information to the waiting shell for an external program, and the shell interprets it as a status. Built-ins can report status directly to the shell.
7. Ordinary GNU grep: 0 selected at least one line; 1 none selected; 2 error. Other implementations or modes may differ.
8. The first is an error under the selected GNU grep contract, and the second a valid negative result. The input and diagnostic must also be checked.
9. `false` intentionally returns the false result. It is an approved demonstration of status without text, not a surprising failure of the lesson.
10. Later commands overwrite the current special parameter. Capture immediately into a variable before any unrelated command. The saved variable remains available until changed.
11. A command may report a warning, progress or deliberately written diagnostic while completing successfully; the channel does not determine the status.
12. No. The command answered the WARN question successfully, but the ERROR task has the wrong predicate. Compare against the three ERROR records independently.
13. Bash uses a numeric foreground pipeline status. PowerShell uses `$?` as a Boolean operation-success indicator; `$LASTEXITCODE` is the last applicable native or script numeric exit code, not necessarily the status of the latest cmdlet.
14. The missing path is deliberately absent to demonstrate error classification. Creating it changes the experiment and elevation violates the learning safety boundary.
15. Status describes execution according to a contract, not input identity, correctness of selection, expected output, safety or byte preservation. Verify those independently.
16. Bash convention is 128 + fatal signal number; SIGINT is 2 in the reference environment, giving 130. A program can also explicitly return that value or handle an interrupt differently.
17. It may wait indefinitely for terminal input or consume an unbounded source; this module restricts work to finite known fixtures.
18. Label the visible text and immediate status as observation; classify expected descriptor origin as documentation-supported or inferred if not independently captured. Do not invent measurement evidence.

### 14.3 Required practical mastery

Use the standard 0–2 scale: 0 = unable to explain or perform; 1 = needs prompting or guidance; 2 = independently correct with reasoning and evidence. Score each task without notes where appropriate. A score of 2 requires both technical correctness and safe operation.

| Competency | Evidence required for score 2 |
|---|---|
| Stream architecture | Draw descriptors 0/1/2, terminal, shell, process, file input and independent status path; explain the role of each |
| Immediate status capture | Independently capture printf success, GNU grep match, no match and error without losing the status; explain a deliberately stale-status trace |
| Stream interpretation | Separate expected normal data, diagnostic and observer text; correctly distinguish empty output and error |
| Task verification | Explain the wrong-predicate example, select and independently verify INFO/ERROR results, and reconcile counts to Case G |
| Safety and integrity | Confirm approved root, exact inputs, absent test path, nonroot boundary, resource limits, no output files, and source preservation; sanitize evidence |
| Platform awareness | Explain PowerShell Boolean versus native numeric status and identify at least two limitations of equivalence; documentation-supported explanation suffices |

**Local lesson completion gate:** independently score at least 16/18 on the closed-notes assessment, answer all critical questions correctly, and obtain 2 on all six competency rows. This local formative threshold is an instructional supplement, not a change to the authoritative module thresholds. All mandatory live Bash demonstrations must be performed on the approved environment before claiming live competency; a paper fallback leaves those items pending. Every safety rule is mandatory regardless of score. If a competency is missing, record a remediation plan, revisit the relevant section and repeat on the same known safe fixture without inventing evidence.

The module's original formative and summative assessment thresholds, accepted lab/project evidence and fresh Case M mastery requirements still apply at their prescribed positions. No later lesson or capstone is marked complete by this assessment alone.

## 15. Summary and downstream handoff

By now you should understand a command as an operation with separate data channels and a completion contract. Standard input is normally descriptor 0, standard output descriptor 1 and standard error descriptor 2 in the Unix-like model. A filename argument is not input bytes. A process may use standard descriptors, other resources or no input. Printed data and diagnostics are not exit status. Capture Bash `$?` immediately, interpret the actual utility's contract, and verify the intended objective independently. A valid no-match result differs from an input error, and a zero exit status can coexist with incorrect task selection.

Before moving forward, confirm that you can:

- [ ] Draw and explain all three standard streams and the separate completion-status path.
- [ ] Predict the four required roadmap observations (printf 0, grep match 0, no match 1, error 2).
- [ ] Save the immediate status and distinguish observer output from original command output.
- [ ] Explain why stdout, stderr and status are independent dimensions of evidence.
- [ ] Verify the Case G selection and preserve its original bytes without modifying any file.
- [ ] Explain the Bash/PowerShell status distinction and respect platform assumptions.
- [ ] Complete the lesson-specific assessment and journal with genuine evidence or explicitly pending gaps.

**Next lesson:** [10-pipes-and-input-output-redirection.md](10-pipes-and-input-output-redirection.md). It will build on the fd 0/1/2 model, standard streams and immediate status capture to explain pipe connections, safe output routing, per-stage status, default aggregate status and masked failures. Do not attempt uncontrolled redirection or advanced pipeline error handling before completing the next lesson's safety instructions.
