# 06 — cat, less, head, tail and File Inspection

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Lesson:** 06 · **Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](05-mkdir-touch-cp-mv-and-safe-removal.md) · [Next lesson](07-find-grep-and-pattern-matching-basics.md)

> **Essential rule:** Inspect only known, small, trusted, non-sensitive regular files within the approved workspace. Reading is not authorization to disclose data. Select the smallest useful preview, verify its source and distinguish a successful command from a correct interpretation.

## 1. Introduction, purpose and learning objectives

Imagine that an application reports a failure during an AI experiment. Before changing code or restarting a service, you want to see the first few records of a log to understand the format, the last few records to see what happened recently, and perhaps a particular region of the file to investigate an error. Opening an entire large log is usually unnecessary. A command-line inspection tool can retrieve a useful portion without editing the file.

Lesson 04 established how to locate a file; Lesson 05 established how to manage named files safely. This lesson establishes how to **observe content**. A file inspection tool is not necessarily a structured data parser, an editor, a security scanner or an explanation of why the application failed.

| Tool | Primary purpose | Choose when |
|---|---|---|
| `cat` | Copy file contents to standard output, concatenating multiple inputs in order | The complete trusted text is small and useful. |
| `less` | Interactively page through and search text | You need to explore a bounded trusted text file without displaying it all at once. |
| `head` | Select the beginning of an input | You need its first lines or bytes. |
| `tail` | Select the end of an input; optionally follow changes | You need its last lines or bytes, or understand a changing log. |

### 1.1 Prerequisites and entry diagnostic

Recall Module 02 (bytes, UTF-8, LF and CRLF), Module 10 (regular files, links, file formats, file descriptors), Lessons 03–05 (safe workspace, path navigation, file management), and Module 08 (processes and foreground execution). No programming or Linux administration is required.

Answer before continuing:

1. What is a byte? What is the hexadecimal value of LF?
2. Are a character, a byte and a displayed terminal cell always the same thing?
3. Why is the physical working directory important when a file is specified using a relative path?
4. Why should a symbolic link or device not be treated as an ordinary disposable text file?
5. Does read-only access mean the information may be shared publicly?

Expected reasoning: a byte is eight bits; LF is `0A` in hexadecimal; Unicode characters may occupy multiple bytes and display widths vary; relative paths depend on the current directory; a symbolic link can resolve elsewhere and a device can have different or unbounded behavior; reading is distinct from permission to disclose. Correct all five before live practice.

### 1.2 Outcomes and scope

By completion, independently:

- Explain how a shell launches an inspection utility and how the utility reads file bytes and sends selected content to an output destination.
- Choose an appropriate tool for whole-file, paged, initial-line, final-line and byte-level inspection.
- Explain line endings, encodings, incomplete final lines, terminal control characters and why arbitrary binary content is unsuitable for direct display.
- Reproduce the exact Case G first two and last two log records, four-line numbers file and initial four bytes.
- Explain why a log-follow operation may wait indefinitely and why following a file descriptor differs from following a pathname when logs are replaced.
- Verify input identity, size, expected output, exit status and original content integrity; record what was actually observed.
- Use the appropriate documented fallback where a tool is unavailable.

**Depth:** M = independently master tool selection, bounded safe previews, lines/bytes, output verification, error diagnosis and privacy. A = pager navigation, search and log-follow/rotation behavior; interactive pager may be replaced by a supplied trace where unavailable. D = advanced regex searching, structured parsing, automated log rotation, system logging, streaming platforms, observability infrastructure, production incident response and binary reverse engineering. Lessons 07–10 cover searching, transformations and streams more fully.

## 2. How text inspection works internally

### 2.1 File, shell, process and terminal

A regular file contains a sequence of bytes. Its pathname tells the operating system where to look; the file contents are not the same thing as the filename. When you type a command, Bash parses the command and its arguments, resolves the executable, and ordinarily launches an operating-system-managed process for an external utility. The utility asks the OS to open the specified file for reading. Access checks, path resolution, buffering and the filesystem determine whether and how data can be retrieved.

```text
Keyboard / terminal emulator
          |
          v
Bash: parse command and arguments
          |
          v
Inspection utility (cat, head, tail or less)
          | open/read/seek as appropriate
          v
OS + filesystem + page cache
          |
          v
Bytes from the named regular file
          |
          v
Utility chooses all / first / last / interactive portion
          |
          +--> stdout (normal output) --> terminal by default
          +--> stderr (diagnostic messages)
          +--> exit status --> waiting shell
```

The diagram is a teaching model, not a promise of an exact syscall sequence. A utility may read ahead, use buffers, or seek near the end of a regular file rather than read every byte. The OS may satisfy a read from memory (page cache) without a new physical storage operation. A successful preview therefore does not measure storage performance, prove that a log is complete or establish that data originated from a particular service.

`less` additionally controls an interactive screen and accepts keyboard commands. It is different from an ordinary utility that emits a short result and exits. Its rendered screen is not a byte-for-byte copy of the file. Avoid treating the number of visible screen rows as the number of input records.

### 2.2 Bytes, lines, characters and records

An ASCII digit `2` is stored as one byte (`32` hex). LF (line feed) is one byte (`0A`). A CRLF line ending is two bytes (`0D 0A`); CR is carriage return. UTF-8 encodes many characters using more than one byte. A displayed glyph can involve multiple Unicode code points and may occupy a different number of terminal cells.

A line in the introductory GNU examples is delimited by LF. A final sequence of text with no LF is still a readable final fragment, and may be displayed by `head`, `tail` or `cat`, but `wc -l` counts LF bytes, not necessarily the number of visible records. Different tools and platforms may treat line endings differently.

```text
Case G data/numbers.txt (byte positions start at 1)

Position:     1   2   3   4   5   6   7   8   9
Character:    2  LF   1   0  LF   2  LF   1  LF
Hex:         32  0A  31  30  0A  32  0A  31  0A
              |------ first 4 bytes ------|
```

There are four newline-terminated lines, five digit bytes and four LF bytes, giving nine bytes. The first four bytes spell `2\n10` (where `\n` represents LF), without a final LF. The first two lines are `2\n10\n`, five bytes. These are distinct results. A byte-limited preview may cut a multibyte UTF-8 character in half, so a byte preview is not a reliable character preview.

**Paper examples (not commands or new fixtures):**

| Input notation | Bytes (UTF-8) | LF bytes | Interpretation |
|---|---:|---:|---|
| `A\nB\n` | 4 | 2 | Two complete lines. |
| `A\r\nB\r\n` | 6 | 2 | Two CRLF-terminated lines. |
| `A\nB` | 3 | 1 | One complete line plus final fragment. |
| `é\n` (U+00E9) | 3 | 1 | Two bytes for the character, one for LF. |

A logical record can contain multiple text lines (for example, a quoted multiline CSV field or pretty-printed JSON). Conversely, a single very long line can consume substantial resources. `head -n 2` is a line bound, not a general byte or memory bound. The fixture size restrictions remain essential.

### 2.3 Output is not interpretation

A log line may look like a timestamp, severity and status code, but the utility sees bytes, not an application event schema. A text configuration preview does not validate the application's configuration syntax. Concatenating CSV files does not reconcile column names or headers. An error code printed in a log is sample application data, not the exit code of the inspection command. Verify the input contract and reserve structured parsing for later learning.

## 3. Mandatory execution context and safety

All live Bash examples in this lesson inherit the setup from Lesson 03 and navigation safeguards from Lesson 04. Use the same Case G root if it remains valid. No new dataset or modified original is required. Do not recreate existing fixture files. If the workspace is missing or inconsistent, stop and follow Lesson 03's approved fresh-case procedure rather than patching originals.

| Item | Required context |
|---|---|
| OS / shell | Existing approved Linux, GNU Bash 5.x in the teaching shell; reference profile Debian GNU/Linux 13, Bash 5.2.37, GNU Coreutils 9.7. |
| Alternatives | Existing approved WSL 2 Linux filesystem or isolated VM using compatible tools; macOS/BSD and PowerShell options must be checked locally. |
| Dependencies | `cat`, `head`, `tail`, `ls`, `wc`, `sha256sum` (if available); `less` optional. GNU utilities are assumed for primary options. |
| Identity and CWD | Ordinary nonroot user; physical working directory equals the recorded `ROOT`; no untrusted command overrides. `ROOT` is a variable assigned during actual setup, not a literal directory name. |
| Inputs | Case G synthetic regular files only, ASCII-compatible UTF-8, LF, no BOM, final LF, known bytes and no links. |
| Effects | R = inspection of approved sample data; no intended input-content writes. Read access may change access times/cache and a pager may maintain session/history state depending on settings. S = session-local check/state. No elevated privileges. |
| Bounds | At most 64 files, 16 KiB per file, 2 MiB total logical workspace data, ≤3 levels per search, ≤20 lines per preview, ≥100 MiB free before fixture creation. No new files needed here. |
| Time / resources | One command at a time; foreground observation ≤10 s, pager ≤30 s. No stress tests, uncontrolled reads, loops, broad scans or simultaneous jobs. |
| Stop and recovery | Stop for unexpected path, link, type, size, content, prompt or error; quit pager with `q`; interrupt only own foreground follow if necessary. Never elevate or force termination as automatic recovery. |

A private folder is an organizational restriction, not an enforced OS sandbox. WSL may access Windows files; avoid mounted host paths, network/synced/shared folders and production or personal logs. Do not display credentials, environment dumps, histories, private configuration files, actual hostnames or usernames. Sanitize evidence. Do not execute log contents or allow a pager to run external commands.

### 3.1 Re-establish identity and physical scope

Use these short checks one at a time in the existing teaching shell, not from an unrelated directory. `id -u` prints effective user ID; zero means root. `pwd -P` prints the physical location. Compare with the recorded root privately. `$ROOT` expands the variable; double quotes preserve it as one argument. `printf` prints a formatted string, `%s` is the string conversion, `\n` appends LF. If `ROOT` is absent, empty or not the known path, stop. Do not assign it to your current directory to make a failed check appear successful.

```bash
id -u
pwd -P
printf '%s\n' "$ROOT"
```

Expected: nonzero numeric UID and the two paths refer to the exact recorded physical root; do not publish actual paths. Each command normally returns 0 on success. The UID value itself is output, not exit status.

Use the following command-resolution checks only on the trusted teaching shell. `command -v` asks the shell how each command name resolves. Inspect the output privately; unexpected aliases/functions or missing commands require stopping and consulting Lesson 03. `head --version` identifies the installed GNU implementation (not a universal option on other platforms).

```bash
command -v cat less head tail wc sha256sum
head --version
```

A multiple-name lookup need not guarantee every name was found merely because the exit status is 0. Check each name separately if necessary. `less` and `sha256sum` are optional; use documented fallbacks if unavailable. The other required tools must resolve to expected implementations. Check GNU `--help` or installed local manual pages for supported options; no package installation just to finish this lesson. A full help screen may exceed the preview budget for data; read local documentation or page the help in a controlled manner rather than dumping it into the evidence journal.

### 3.2 Verify exact inputs before reading

The following tree contains the original Case G input paths. Lesson 03's optional scratch copy may still be present; Lesson 05 may have removed its own disposable files. Neither changes the original inputs.

```text
ROOT/
├── data/
│   ├── .note                    (14 bytes)
│   ├── labels.txt               (21 bytes)
│   ├── name with space.txt      (12 bytes)
│   ├── note.txt                 (7 bytes)
│   └── numbers.txt              (9 bytes)
├── logs/
│   └── events.log               (185 bytes)
├── out/
├── scratch/                     (disposable work only)
└── scripts/
    └── report.sh                (414 bytes; do not execute here)
```

Use `ls -ld --` for directory and exact-file metadata: `-l` long listing; `-d` list the directory object itself rather than its contents; `--` ends GNU utility option parsing. It does not make an untrusted path safe. Check all named parent directories and inputs are the expected owned, approved objects, not symlinks or special files. A `-` at the beginning of the mode field indicates a regular file; `d` indicates directory, `l` symbolic link. Verify the owner privately and expected sizes. Check that the workspace has not been shared, replaced or unexpectedly changed. For each subsequent example, apply this same check to its exact input(s) before reading.

```bash
ls -ld -- . data logs scripts
ls -ld -- data/numbers.txt logs/events.log data/labels.txt data/note.txt 'data/name with space.txt'
```

The filename containing spaces is enclosed in single quotes to keep it one operand. Output metadata, dates and spacing vary, and no exact ownership or timestamps are predicted. Status 0 indicates that the listing succeeded, not that each object met the safety contract. If a type, owner or size differs, stop. This is a read-only observation in the approved root, not a general file audit.

Record an initial content check where available. `sha256sum` computes a digest of file bytes; it does not certify the origin of the file. `--` ends options; each operand is a known regular file under the validated parents. Check the remaining original inputs as well if collecting full-fixture integrity evidence. Compare against the Lesson 03 baseline, not an invented reference.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt
```

| Input | Expected SHA-256 (supplied reference, not learner result) |
|---|---|
| `logs/events.log` | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |

If hashing is unavailable, compare the exact expected text and sizes by the supported inspection commands; label the strength of evidence accurately and do not claim a hash match.

## 4. `cat`: complete display and concatenation

### 4.1 Meaning and mechanism

`cat` is short for concatenate: joining inputs in order. In this GNU/Linux context, with a named regular file, the default behavior is to copy its bytes to stdout. Stdout (standard output) is normally connected to the terminal for a foreground interactive command. With multiple file operands, their contents are emitted in the specified order. No delimiter or newline is inserted just to separate the files. By default `cat` does not parse text fields, select records, sort, validate, or edit the input. A viewer is not a file format decoder.

If no file operand is given, or an operand is `-`, GNU `cat` reads stdin (standard input). This could wait for input or consume an uncontrolled stream. Do not run it without a named, verified sample file in this lesson. Avoid adding `>` to copy text to an existing file: the shell can open/truncate the destination before the utility reads the input. Lesson 10 covers this behavior properly.

General form (syntax description, not a command to run): `cat [OPTION]... [FILE]...`. Square brackets denote optional material in documentation, ellipses denote repetition. The examples below always specify exact file paths. `--` separates options from operands; it does not disable shell expansion or prevent symlink following.

### 4.2 Worked example — complete numbers file

**Command card:** R; GNU `cat`; approved `ROOT`; input `data/numbers.txt`, 9 bytes, four LF-terminated lines; no elevation, ≤20 lines and ≤16 KiB, stop within 10 seconds. Recheck type, ownership, size and expected digest as described above. Purpose: see all four small sample values in order. Predict first, then run once.

```bash
cat -- data/numbers.txt
```

Expected stdout (S/C):

```text
2
10
2
1
```

Expected status 0, no diagnostic on stderr. Duplicates are preserved; the values are not sorted. Each line has a final LF, including `1`. The command does not update the file's content. Compare the four lines to the original fixture and record any discrepancy. If access fails or the data differ, stop rather than guessing another path.

### 4.3 Worked example — two files in order

Purpose: observe concatenation, not creation of a new file. R, same context and limits. Inputs `data/note.txt` (7 bytes) and `data/name with space.txt` (12 bytes) are both trusted text with LF; verify both before running. The quoted path is one operand. Do not add redirection.

```bash
cat -- data/note.txt 'data/name with space.txt'
```

Expected stdout:

```text
case G
sample name
```

Expected status 0 and empty stderr. Total emitted bytes: 7 + 12 = 19, including two LF bytes. If the first file had no final LF, the second file could start immediately after its final character; the command would not add a separator. A concatenation of two JSON documents may be invalid JSON; joining two CSV inputs with headers may produce duplicate headers. These are paper considerations, not instructions to process real datasets.

### 4.4 When not to use `cat`

Do not use whole-file display for a large file, an unknown binary, a device, a named pipe, an arbitrary download, a sensitive configuration, or a growing/unbounded input. Even trusted text with one huge line can flood a terminal. Some byte sequences have meaning to a terminal emulator (for example, control sequences can change rendering or terminal state); they are not merely harmless glyphs. `cat` does not sanitize them. For unknown or untrusted files, stop and use an authorized, controlled analysis method from the appropriate downstream lesson, not a new display command guessed in this lesson.

## 5. `head`: inspect the beginning of a file

### 5.1 Purpose and syntax

`head` selects initial lines or bytes. On the selected GNU implementation, without a count option it selects the first ten lines (or all available content if shorter). Prefer an explicit small positive count to communicate the intent. `-n N` selects the first N lines; `-c N` selects the first N bytes. N stands for a numeric argument; do not type the placeholder. `--` ends GNU option parsing. Avoid advanced signed count forms at this stage.

```text
8-line input:   [1][2][3][4][5][6][7][8]
head -n 2:      [1][2]
```

The utility can stop once the requested prefix is obtained, but may read more bytes internally in a buffer. This is an output selection, not a guarantee about exact I/O, time or memory. It does not establish that the file is well formed or contains only the selected lines.

### 5.2 Worked example — first two log records

**Command card:** R; GNU `head`; approved `ROOT`; known input `logs/events.log`, 185 bytes, eight lines; `-n` takes count `2`, `--` ends options; no elevation, within fixture bounds, one foreground command ≤10 s. Verify parent/type/owner/size/digest before reading. Predict using the supplied fixture, then run.

```bash
head -n 2 -- logs/events.log
```

Expected stdout:

```text
09:00|INFO|api|200|12
09:01|ERROR|worker|503|80
```

Status 0 is expected; no stderr. Both records end with LF. The first two lines show that the sample includes five fields separated by `|`, an INFO and an ERROR record. They do not establish the total number of errors or the reason for a 503 status code. Compare the exact line content and order, not spacing added by the terminal.

The log is fictional: HH:MM, severity, service name, illustrative three-digit status and integer latency in milliseconds. No header, quoted delimiters, multiline fields or missing fields in the supplied data. Here the severity `ERROR` defines an error record for subsequent exercises; the application status code is a field in the record, not a shell return status.

### 5.3 Worked example — first four bytes

**Command card:** R; GNU `head`; root; `data/numbers.txt` (9 bytes); `-c` requests byte count, `4` is its argument. No elevation. Verify known trusted ASCII/LF input; byte selection on arbitrary Unicode may cut a character. Do not copy a displayed prompt or add a newline to the expected result.

```bash
head -c 4 -- data/numbers.txt
```

Exact output bytes: `32 0A 31 30` in hexadecimal, or `2\n10` in escaped notation. The output does not contain a trailing LF after `10`. A terminal can therefore place the next prompt directly after `10`; that prompt is not part of the file or command output. The following is a **visual approximation**, not a newline-exact output block:

```text
2
10[following prompt may appear here]
```

Expected status 0. Compare to the byte-position diagram. For a short line-based comparison, the first two lines of the same file contain five bytes including the second LF. An empty input can yield empty stdout with status 0; an input shorter than the requested count can produce fewer lines or bytes successfully. That is not automatically a failure.

## 6. `tail`: inspect the end of a file

### 6.1 Purpose and mechanism

GNU `tail` selects the final ten lines by default; use explicit counts. `-n N` selects the last N lines, `-c N` selects the last N bytes (positive N in this lesson). For a seekable regular file an implementation may search backwards from the end and then emit the selected region. A non-seekable stream may require buffering or reading until EOF (end of file); no such stream is used in live practice. Do not assume that requesting two lines always reads only two lines from storage.

```text
8-line input:   [1][2][3][4][5][6][7][8]
tail -n 2:                        [7][8]
```

The output remains in original order, not reverse order. The last two records in a file are not necessarily the latest events by wall-clock time: timestamps may be delayed, unsorted, from different clocks or even invalid. This sample is intentionally ordered, but production diagnosis requires context.

### 6.2 Worked example — last two log records

**Command card:** R; GNU `tail`; root; same verified 185-byte Case G log; `-n 2` selects two final lines, `--` ends options; no elevation, ≤10 s. Predict, then run once.

```bash
tail -n 2 -- logs/events.log
```

Expected stdout:

```text
09:06|ERROR|worker|502|60
09:07|WARN|db|429|30
```

Expected status 0, no stderr. It shows an ERROR and a WARN record at the end of this sample. It does not establish how many ERROR records appear earlier, whether the events caused each other, or whether a failure persists. Compare exact content and order.

### 6.3 Byte selection comparison

**Command card:** R; GNU `tail`; root; verified `data/numbers.txt`; `-c 3` selects three final bytes. No elevation, ≤10 s. Use the diagram in §2 to predict.

```bash
tail -c 3 -- data/numbers.txt
```

Expected bytes: `0A 31 0A`, escaped `\n1\n`. The leading LF creates an empty display line before `1`; it is not an additional digit or new data. Status 0; no stderr. Compare with `head -c 4`. Do not treat byte-count selections as a general method of decoding arbitrary files.

## 7. `less`: paged, interactive inspection

### 7.1 Why a pager exists

A pager gives a movable viewport onto text instead of printing everything at once. It reads input and renders a portion according to the terminal dimensions, wrapping and display settings. It can read more content as needed; this does not make it a bounded-resource security sandbox. The viewport can differ across terminals, and one long line can wrap across multiple display rows. Use only the small, trusted fixture. No dependency installation is required.

```text
Known text file (8 input lines)
   1  ...
   2  ...      +-----------------------+
   3  ... ---> | selected viewport     | <--- keyboard navigation
   4  ...      | search / move / quit  |
   5  ...      +-----------------------+
   ...           screen height varies
```

### 7.2 Optional live activity or supplied trace

If `less` is not installed, or the available pager does not support the documented invocation, use `head`/`tail` and the paper trace below. Record `U` for the unavailable live pager. Do not install it, elevate privileges or open any other file to satisfy this optional activity. If `less` exists, verify local implementation, default options and trusted startup environment privately. Unexpected `LESS`, `LESSOPEN`, `LESSKEY` or related custom options/hooks are reasons to use the fallback rather than run an unknown preprocessor or key binding. Do not dump the environment to check this. `LESSSECURE=1` requests a restricted mode in supporting versions; it disables various features (including many shell/external action facilities), but supported behavior depends on version and is not a complete containment or confidentiality guarantee. Do not enable raw control output or shell/pipe actions.

**Command card:** optional R with interactive session/display effects; existing supported `less` in trusted Bash/Linux; root; exact verified 185-byte sample log. No elevation, no arbitrary files, no edits. The leading variable assignment applies to the invoked external command rather than permanently exporting the setting; `--` ends options in the supported implementation. If not supported, use the fallback. Quit within 30 seconds, sooner if unexpected behavior occurs. Some implementations/settings may save history or state; use a trusted approved environment and avoid private search terms.

```bash
LESSSECURE=1 less -- logs/events.log
```

Inside the pager, these are **keystrokes**, not shell commands:

| Key | Usual action in standard `less` bindings |
|---|---|
| Space | Move forward approximately one screen. |
| `b` | Move backward approximately one screen. |
| `/ERROR` then Enter | Search forward for a matching line; `ERROR` is a simple pattern. |
| `n` | Repeat the previous search in its direction. |
| `q` | Exit the pager and return to the shell. |

On a terminal tall enough to display all eight lines, paging may not visibly change the screen. Search start position, wrapping, highlight settings and key bindings affect the display. A search may begin after the current position; a reported no-match beyond the last match is not proof that the whole file has no matches. Do not interpret search hits as an exhaustive count.

**Supplied paper trace (S/C, not actual terminal output):** Starting before the relevant records, the ERROR matches in this file are input lines 2, 5 and 7. A forward search can visit these in order if its starting position permits it; an additional repeat can report no further match. Predict what happens when the viewport already contains all lines. To exit, press `q`. If `q` is not effective or the display is unfamiliar, stop the activity and seek authorized help. Check your shell prompt has returned before issuing any other command. No real pager run is required on an unavailable route.

A normal successful pager session may return 0, while errors may return nonzero; exact exit status and display behavior depend on version and circumstances. A successful exit alone does not prove a particular search result. The purpose is controlled navigation, not full error counting. The next lesson provides a reproducible search with explicit output and status conventions.

## 8. Following a growing file: introductory awareness

### 8.1 Snapshot versus follow

The previous `tail -n 2` selects the final two lines at the time of reading and terminates. A follow operation waits for new data and emits it when available. GNU `tail -f` requests following (default: by file descriptor). The initial output is the last ten lines unless an explicit line count changes that. A static file may provide its initial lines and then appear idle indefinitely. Waiting is not necessarily a crash; it is part of follow behavior. If data arrive rapidly, the output can grow beyond the initial line count. The initial count is not an ongoing output budget.

For clarity, these command forms are **paper-only** in this lesson:

| Form | Meaning on GNU `tail` |
|---|---|
| `tail -n 2 -f -- logs/events.log` | Emit two initial lines, then continue following the opened file. |
| `tail -n 2 -F -- logs/events.log` | Follow the name with retry behavior (`--follow=name --retry`), instead of following only the original descriptor. |

`-f` is lowercase and `-F` uppercase; they have different semantics. Other implementations may differ. No actual growing file, writer, rotation, file replacement or background job is needed. If an authorized supervised exercise later permits a live follow of the known static sample, use only an owned foreground command, stop with Ctrl+C within ten seconds, and verify it returned control; never follow personal or production logs. Ctrl+C typically sends SIGINT (interrupt signal) to the foreground process group when terminal settings permit, but does not universally guarantee immediate termination. Do not use force-kill or arbitrary process signals to recover. This lesson uses the paper route to keep observation bounded.

### 8.2 Why log rotation matters

A file descriptor is a process-local reference to an open object. Its associated object need not cease to exist when a directory entry changes. A pathname, by contrast, is a name resolved by the filesystem. Logging systems sometimes rename an old log and create a new one at the original name. Some instead truncate the same object or use other rotation policies. This is background awareness, not a rotation lab.

```text
Before replacement
logs/events.log --> object A  <-- descriptor held by tail -f

After rename and replacement (hypothetical)
logs/events.old --> object A  <-- same open descriptor
logs/events.log --> object B  <-- name-following tail -F can reopen this
```

A descriptor-following process can keep reading A even after the pathname is replaced. Name-following with retry can eventually locate B when it becomes available. Detection and reopening are not instantaneous guarantees; buffering, filesystem notifications/polling, permissions, missing files and application behavior matter. Truncation may reset offsets and cause notices; do not assume exactly-once ingestion or no lost/duplicated events. Advanced rotation, structured logging, checkpoints, deduplication and observability belong in later modules.

**Paper exercise:** At time T0 the two final sample records are emitted. At T1 a new fictional line is appended to the same object; both kinds of follow may emit it. At T2 the original object is renamed and a new file is created under `logs/events.log`; explain which object a descriptor-following operation holds and why name-following may reopen another. At T3 no new records arrive; explain why follow still waits. Describe a safe stop procedure. Do not enact these changes on the fixture.

## 9. Guided inspection workflow and evidence

### 9.1 Predict from the exact supplied fixture

The eight original Case G records (S, not observed by you yet):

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

Plan the smallest sufficient observation for each goal: whole numbers file, initial log sample, final log sample, initial bytes of numbers. Write down expected output before executing. Do not execute all commands as one unreviewed paste. Use the exact individual command cards in §§4–6 and verify the input before each. The table below is a checklist, not a new script.

| Task | Command card | Expected output invariant | Status expectation |
|---|---|---|---|
| G06-A | `cat -- data/numbers.txt` | Four lines `2`, `10`, `2`, `1`; 9 bytes. | 0 |
| G06-B | `head -n 2 -- logs/events.log` | Lines 1–2, original order. | 0 |
| G06-C | `tail -n 2 -- logs/events.log` | Lines 7–8, original order. | 0 |
| G06-D | `head -c 4 -- data/numbers.txt` | Hex `32 0A 31 30`; no terminal LF. | 0 |
| G06-E | `tail -c 3 -- data/numbers.txt` | Hex `0A 31 0A`. | 0 |
| G06-F | Optional pager or paper trace | Explain match positions, viewport and exit. | Record observed status or U. |

Immediately after an inspection command, before another command changes the previous status, use the known Bash status-display idiom below. `$?` expands the status of the most recently completed foreground pipeline; double quotes keep it as one argument. This prints the previous status, while `printf` itself has its own status. Capture it immediately. This is a session-local observation with no file-content writes.

```bash
printf '%s\n' "$?"
```

Do not insert this between a command and the status of another command you wanted to record. A command returning 0 can still select the wrong file or produce an insufficient preview. An expected nonzero result is useful evidence, not a reason to suppress errors.

### 9.2 Independent cross-check: byte and newline counts

`wc` counts input characteristics; full treatment is Lesson 08. Here use its documented GNU options only as a verification aid. `-c` counts bytes; `-l` counts LF/newline characters. A filename operand causes the utility to include its name with the count. Check the numbers, not padding. R, root, exact approved files; no elevation, ≤10 s, no redirection needed. Check expected sizes before reading. These commands are not a general record validator.

```bash
wc -c -- data/numbers.txt logs/events.log
wc -l -- data/numbers.txt logs/events.log
```

Expected counts (leading spaces vary):

```text
9 data/numbers.txt
185 logs/events.log
194 total
```

```text
4 data/numbers.txt
8 logs/events.log
12 total
```

Both should return 0 with empty stderr. Confirm manually: five digits plus four LF bytes equals nine; eight LF-terminated log records yield eight lines. The total 194 bytes is 9 + 185, and total 12 LF bytes is 4 + 8. The numbers refer to these two inputs only, not directory usage or filesystem allocated blocks. A preview command may emit fewer bytes/lines than these input counts.

### 9.3 Preserve source integrity

After the guided and independent tasks, repeat the exact digest check in §3.2 on the same verified paths and compare to the original baseline. If full-fixture evidence is desired, verify all seven hashes from Lesson 03. Do not use any command to alter timestamps, restore a file silently, append to a log, or manufacture matching evidence. Reads may update access times or cache depending on filesystem policy; a matching digest indicates the same content bytes, not identical metadata or proof of origin.

No outputs need to be written to the workspace. Record evidence in the learning journal outside the fixture tree, using sanitized path roles. Leave the original Case G files in place for Lesson 07. Do not remove them or clean the whole workspace at this point. If any disposable artifact was accidentally created, stop, record it and use the exact-target cleanup policy from Lesson 05 only after confirming it is learner-owned and authorized. Do not recreate or overwrite original files.

## 10. Diagnostic reasoning and common errors

| Observation | Possible explanation | Safe response |
|---|---|---|
| `No such file or directory` | Incorrect relative path, missing input or missing parent | Verify `pwd -P`, recorded root and exact known parents; stop if inconsistent. |
| `Permission denied` | Access policy, owner or directory traversal restrictions | Do not elevate or relax permissions. Record sanitized failure; consult authorized support. |
| `Is a directory` or other type error | Operand was not the expected regular file | Recheck `ls -ld --` and known path. Never switch to a broad listing or read other files. |
| A utility waits instead of exiting | Missing filename, follow mode, special input or pager | Stop the owned foreground operation safely, verify scope and documented arguments. |
| More text than expected | Wrong option/operand, multiple files, long lines, terminal wrapping | Stop; compare the exact syntax, size and input identity. |
| Prompt appears after last character | Final LF absent in selected bytes | Compare byte prediction; do not interpret prompt as output. |
| Strange symbols or unexpected terminal state | Encoding mismatch, binary or control sequences | Stop viewing; do not try raw display flags. Use an authorized safe fallback. |
| Hash differs after inspection | Wrong input, concurrent modification or unexpected change | Preserve evidence and stop; do not repair by overwriting. |
| Pager not available | Utility not installed or incompatible | Record U and use bounded `head`/`tail` and paper trace. |
| A search reports no further match | End of search region, pattern or position | Verify input and search start; do not infer zero file-wide matches. |

### 10.1 Deliberate missing-path failure (optional R)

This controlled negative example is allowed only in the verified root, after confirming that `scratch` is the original owned nonlink directory and `scratch/missing-lesson.txt` is absent (including no dangling link). No new file is created. Purpose: distinguish a utility's diagnostic and exit status from empty successful output. GNU `head`, `-n 2` count, `--` ends options; no elevation, ≤10 seconds. If the path exists, skip the exercise; do not delete it to arrange a failure.

```bash
head -n 2 -- scratch/missing-lesson.txt
```

Expect nonzero status, a diagnostic on stderr and no selected file content on stdout. Wording may differ. Capture the exit status immediately as in §9.1. Stop and record the expected failure; do not create the file or retry with privileges. Compare with the conceptual case of a valid zero-byte file, for which a bounded preview can succeed with empty output.

### 10.2 What read-only does and does not mean

Read-only in these command cards describes intended content effects. It does not mean a command cannot consume CPU, allocate buffers, change access timestamps, produce terminal state changes, or disclose information. It does not authorize reading someone else's logs. Inspection is part of a security boundary only when the whole environment enforces access policies and data controls. The module relies on authorized practice, small synthetic inputs and conservative operational rules, not the claim that `cat` or `less` is safe on every possible file.

## 11. Cross-platform awareness and read-only alternatives

The following is a reference for existing supported environments, not installation instructions or a substitute for the required live GNU Bash tasks. Revisit Lesson 02 before using an alternative shell. On Windows PowerShell 5.1 and modern PowerShell 7, `Get-Content` in the FileSystem provider normally reads text into string objects (with encoding and line handling depending on version/options). Native GNU tools emit byte streams. An alias such as `cat` may resolve to a cmdlet rather than an executable. Check `Get-Command cat -All` and `Get-Help Get-Content` privately in the approved PowerShell session. `-All` lists possible resolutions; `Get-Help` provides documentation where installed. Do not install help if restricted. Verify the actual command and FileSystem provider, current approved root, exact regular input, no links/junctions, known content, size and ordinary-user authorization. If unsure, use the paper example.

| Task | GNU/Linux (primary) | PowerShell (FileSystem provider, text) |
|---|---|---|
| All lines of small numbers sample | `cat -- data/numbers.txt` | `Get-Content -LiteralPath 'data/numbers.txt'` |
| First two log lines | `head -n 2 -- logs/events.log` | `Get-Content -LiteralPath 'logs/events.log' -TotalCount 2` |
| Last two log lines | `tail -n 2 -- logs/events.log` | `Get-Content -LiteralPath 'logs/events.log' -Tail 2` |
| First four raw bytes | `head -c 4 -- data/numbers.txt` | No byte-exact equivalence claimed here; use supplied hex trace. |
| Paging | Existing supported `less` | Use approved text viewer or bounded previews; no identical pager claimed. |
| Follow | GNU `tail -f` / `-F` awareness | `Get-Content -Wait` awareness only; semantics differ. No live follow. |

`-LiteralPath` instructs the cmdlet to use the path literally rather than wildcard-match it; the single quotes preserve the string. `-TotalCount 2` selects the first two lines in the normal text mode and `-Tail 2` selects the final two lines. `-Wait` waits for new content and may continue indefinitely; only a conceptual comparison. For the ASCII LF fixture, the text values are expected to match the selected lines if the version and provider behave as documented, but terminal rendering, line terminators and encoding differ. Do not use PowerShell `$LASTEXITCODE` to evaluate a cmdlet as if it were a native utility; check cmdlet errors and `$?` immediately where appropriate. No cross-platform byte equality, encoding defaults or status equivalence is promised. All live alternative observations inherit the same bounds; no administrative actions.

On macOS, Terminal is the terminal application, often using Zsh by default. `cat`, `head -n 2`, `tail -n 2` and possibly `less` are commonly available, but local BSD-derived implementations and shell settings may differ from GNU. Consult local `man`/help and verify supported flags before using; do not transplant GNU-only long options or follow semantics. Use the same trusted sample under an approved local root, or a supplied paper trace. Existing WSL 2 Linux installations may support the primary route if the GNU versions, Linux-local filesystem and safety contract are verified. WSL and VM are not automatic guarantees of isolation.

## 12. Independent practice: select the minimal useful inspection

Work without copying the guided command sequence. First write the command, predict result, preflight, execute only in the verified root, capture immediate status, and independently compare output to the original bytes. Do not introduce new fixtures. If a route lacks a utility, record the paper prediction and U for the unavailable execution.

| ID | Task | Required deliverable |
|---|---|---|
| I06-1 | Inspect only the first three lines of `data/labels.txt`. | Tool and command, prediction, actual result, status, why this is sufficient. |
| I06-2 | Inspect only the final two lines of `data/numbers.txt`. | Tool and command, exact order and LF reasoning. |
| I06-3 | Inspect the full known file `data/note.txt`. | Command, expected bytes, why whole display is appropriate. |
| I06-4 | Predict the first two bytes of `data/numbers.txt`. | Byte diagram; optional bounded live command. |
| I06-5 | A fictional configuration sample (below) has five lines. Select a tool for the first line and one for interactive exploration. | Paper plan only, explain why not use actual configuration files. |
| I06-6 | Explain what happens during the hypothetical rotation in §8. | Object/name diagram, stop condition and limitation. |
| I06-7 | Verify original log/numbers/labels content after inspection. | Digest comparison or honest manual fallback. |

Paper-only configuration sample, not a new file or executable configuration:

```text
mode=training
dataset=synthetic
batch_size=4
log_level=INFO
output=out/sample
```

It contains no real credentials, paths or configuration state. A first-line preview reveals `mode=training`; a pager could explore the small sample. Seeing these strings would not validate a configuration schema or demonstrate that an application loaded them. Do not create this file or substitute a real config.

**Answer key (check only after attempting):** I06-1 `head -n 3 -- data/labels.txt` gives `api`, `worker`, `api`, each followed by LF; I06-2 `tail -n 2 -- data/numbers.txt` gives `2`, `1`, each followed by LF; I06-3 `cat -- data/note.txt` gives `case G` plus LF, seven bytes; I06-4 `head -c 2 -- data/numbers.txt` yields `32 0A` hex; I06-5 a one-line `head` plan and supported `less` or viewer for exploration; I06-6 descriptor remains attached to original object while name-follow can reopen the replacement, neither promises exact delivery, follow must be stopped; I06-7 compare authoritative hashes from §3.2 before and after. All executable answer-key commands inherit §3 constraints and the corresponding command card's option meanings, status expectation 0, exact input checks and time limits. Do not run the configuration or rotation examples. A correct prediction is not an actual observation.

## 13. Engineering applications, trade-offs and boundaries

| Discipline | Use of bounded inspection | What is deferred |
|---|---|---|
| Software Engineering | Preview a small test log or generated configuration; verify output format. | Automated parsing, debugging and test tooling. |
| Data Engineering | Inspect a small synthetic sample for delimiter and field expectations; check first/last records. | Schema enforcement, structured parsers, distributed ingestion. |
| Backend / Distributed Systems | Inspect service output locally and recognize ordered versus delayed records. | Correlation IDs, distributed tracing and production log systems. |
| DevOps / SRE / Platform Engineering | Choose a bounded log preview and understand file rotation at a conceptual level. | Centralized logging, operational access policy and incident response. |
| ML / DL / MLOps | Inspect experiment output and dataset examples without modifying source artifacts. | Training telemetry, artifact validation and lifecycle orchestration. |
| Generative AI / Agentic AI | Treat tool output and logs as data, not instructions; constrain file access and output scope. | Tool authorization, sandbox enforcement, prompt-injection defenses and agent evaluation. |
| AI Infrastructure / Solution Engineering | Demonstrate reproducible read-only diagnosis with evidence and privacy. | GPU monitoring, cloud observability, cost and capacity analysis. |

Trade-offs: whole-file display is simplest for a few trusted lines but exposes everything; line previews reduce output but do not bound bytes if lines are large; byte previews constrain emitted bytes but may break character encoding; pagers improve navigation but add interactive state, version-specific options and resource considerations; following changes is useful for live diagnosis but may be unbounded and sensitive to rotation. Always match the observation to the question, authorization and evidence requirements.

## 14. Knowledge assessment and mastery

### 14.1 Formative questions

Answer closed notes, then compare the key. One point per item, target ≥10/12, with questions 5, 7, 8, 9 and 11 mandatory correct. This is a lesson-local formative target, not a replacement for the module's 51-question practice and project/mastery gates.

1. Choose tools for a complete four-line trusted text file, the first two log lines, the last two log lines, and a paged exploration.
2. What does `cat` do with two file operands? Does it insert a delimiter automatically?
3. What are the first four bytes of Case G `data/numbers.txt` in hex? Does the selected output end in LF?
4. Why do `head -n 2` and `head -c 4` differ on that file?
5. Why does a successful exit not establish that the correct file was inspected?
6. Why can a `wc -l` count differ from the apparent number of records in a file?
7. Why should you not display arbitrary binary, real private logs or a device directly?
8. Why is `LESSSECURE=1` not a guarantee of safety? What should you do if the pager is absent?
9. Why can following a file wait indefinitely? How would you stop an owned foreground follow under the module policy?
10. What is the difference between descriptor-follow and name-follow after a file is replaced?
11. A preview reports permission denied. What must you do instead of escalating?
12. Why isn't `Get-Content -Tail 2` a byte-exact replacement for GNU `tail -n 2` in all cases?

**Key:** 1 `cat`, `head`, `tail`, `less` or documented fallback; 2 outputs in order, no automatic separator; 3 `32 0A 31 30`, no final LF; 4 lines include their terminating LF, bytes select exact prefix; 5 status reports success of operation, not intended identity/semantics; 6 counts LF, final fragment or multiline records differ; 7 uncontrolled size/type/control bytes and disclosure risk; 8 version-specific restrictions, not containment; use bounded preview and paper trace; 9 waits for additional input; only approved own foreground operation, Ctrl+C within ten seconds, verify exit, seek support if unresolved; 10 original opened object versus reopening name with retry; 11 stop, inspect allowed context, seek authorized help, no privileges or permission bypass; 12 string objects, decoding, provider, newline and version differences.

### 14.2 Independent mastery checklist

Score each category 0 = cannot yet do/explain, 1 = needs guidance, 2 = independent with evidence. Use the learning journal's Lesson 06 record. Do not confuse completion of reading with mastery.

| Competency | Required evidence for score 2 |
|---|---|
| Tool choice | Correctly choose all four inspection methods in the assessment and justify scope. |
| Command interpretation | Correctly explain `-n`, `-c`, `--`, literal paths and difference between a pager keystroke and a shell command. |
| Exact output | Reproduce required four roadmap examples (whole numbers, first/last two log lines, first four bytes) and capture status; explain trailing LF. |
| Independent verification | Complete independent tasks I06-1–4, compare actual output and input sizes/hashes to baseline. |
| Safety | Identify type, ownership, scope, size, privacy and time checks; explain at least three stop conditions; no violation. |
| Pager/follow awareness | Explain pager navigation and bounded fallback; accurately trace descriptor/name behavior and stop policy (paper accepted for awareness). |
| Diagnosis | Explain missing-path versus empty successful output and a permission-denied response without elevation. |
| Evidence integrity | Record actual observations, separate supplied/predicted/unknown evidence, note limitations and preserve source. |

Require score 2 on all M competencies and correct awareness reasoning. An unavailable core live Bash task remains U and must be remediated in an approved existing Linux environment before live Bash readiness is certified; a pager paper alternative can satisfy its awareness objective. For any score 0 or 1, revisit the relevant section, complete a fresh prediction and recheck under the same safety contract. Do not compensate for a safety failure with a high quiz score. This lesson contributes to, but does not establish, full module or Stage 0 completion.

### 14.3 Journal entry template

Complete the entry in [learning-notes.md](learning-notes.md) under Lesson 06. Use local sanitized relative paths. Do not prefill observed results from the answer key.

| Field | Learner entry |
|---|---|
| Date, route, case and lesson | |
| Approved CWD role, shell / utility version | |
| Exact input and safety check | |
| Command and effect classification (R/S/W/P) | |
| Expected output/status (S/C) | |
| Observed stdout, stderr, status (O) or unavailable (U) | |
| Independent byte/line/hash check | |
| Difference, reasoning and correction | |
| Pager/follow fallback or evidence | |
| Mastery score and revisit date | |

Use evidence labels consistently: O = actual learner observation; D = documentation-supported; C = calculated/manual expectation; S = supplied synthetic input/trace; V = tested reference behavior (not your learner evidence); I = hypothesis/inference; U = unavailable. A paper example or expected output cannot become O simply by copying it into the journal.

## 15. Summary and downstream handoff

`cat` emits entire specified input contents in order; `head` and `tail` select bounded initial/final portions; `less` offers interactive paging and search. Count lines and bytes separately, identify input types before display, and treat log fields as data rather than instructions. `tail -f` can wait for changes, and descriptor-follow versus name-follow matters when files are replaced. None of these tools automatically verifies a schema, determines root cause or authorizes disclosure.

Keep the verified Case G root intact. Lesson 07 builds on your ability to inspect known files by distinguishing filesystem discovery from content search, including safe pattern matching. Do not advance until the required independent tasks and safety checks are complete.

**Next lesson:** [07-find-grep-and-pattern-matching-basics.md](07-find-grep-and-pattern-matching-basics.md)
