# Standard Streams and Exit Codes

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `07-Text-Files-Structured-Data-and-CLI-Programs/`  
**Subcategory:** `SC03-CLI-Streams-Logging-and-Configuration/`  
**File:** `07-standard-streams-and-exit-codes.md`  
**Category position:** 24/88; **module position:** 10/18.  
**Level:** Beginner to intermediate practical engineering.  
**Baseline:** Python 3.13, standard library only.  
**Study time:** 3–5 focused hours (estimate; advance by mastery, not elapsed time).

## 1. Purpose and learning outcomes

Imagine a nightly order-processing job. Your Python program reads quantities, calculates a summary, and sends JSON to the next program. If it prints `Starting conversion...` before that JSON, the consumer may fail to parse the result. If it encounters bad input but exits successfully, the scheduler might treat incomplete data as valid. These are interface defects even if the arithmetic is correct.

A command-line tool needs three independent communication contracts: where it receives data, where it delivers results and diagnostics, and how it reports completion to its caller. The previous lesson established the argument contract. This lesson establishes the **stream and process-status contract**. Together they allow small tools to compose into useful data pipelines without requiring a graphical interface or manually editing source code.

By the end, you should independently be able to:

- Explain stdin, stdout and stderr and their relationship to a process, terminal, pipe and file.
- Read through `sys.stdin`, write data through `sys.stdout` and send diagnostics through `sys.stderr`.
- Distinguish human-readable messages from machine-readable result documents.
- Explain buffering, flushing, EOF, text encoding, binary access and resource ownership.
- Use `sys.exit`, `SystemExit` and an integer-returning `main` function correctly.
- Define and test success, usage failure, fatal processing failure and completion-with-rejects statuses.
- Redirect streams independently and connect Python tools with pipelines; explain shell-specific differences.
- Verify stdout, stderr and return status as three separate test observations.
- Build a bounded stream-aware CLI that preserves record accounting and avoids publishing a misleading success document on fatal input failures.
- Diagnose broken pipes, invalid JSON output, apparently stuck input and misleading shell statuses; defend your implementation without AI.

## 2. Prerequisites, scope and learning sequence

| Prerequisite | Entry diagnostic | Remediation if blocked |
|---|---|---|
| Computer Fundamentals: terminal, processes, file descriptors | Explain parent and child process and the meaning of a pipe. | Revisit terminal and process-management material; run a small command. |
| C01 strings, loops, functions, dictionaries | Sum three validated integers and return a dictionary. | Review core types, iteration and functions. |
| Module 06 | Explain how a raised exception interrupts execution and why `assert` is not external validation. | Repeat the exception and resource-cleanup labs. |
| Module 07 Files 01, 02, 05, 12 | Explain EOF, UTF-8, LF/CRLF, and the difference between exclusive creation and truncation. | Reproduce the safe-file examples. |
| Module 07 Files 03, 04, 10, 11 | Explain strict/quarantine policies and why a single large line can defeat naive streaming. | Review bounded readers and record accounting. |
| Module 07 File 06 | Build an argument parser with choices, a default and help. | Reproduce the plan-only CLI. |

Quick diagnostic: Does `return 2` inside a function automatically set the shell status? Does `print('error')` automatically go to stderr? Can valid JSON output coexist with nonzero status? Answers: no; no; yes, if the contract documents partial success. If these are unclear, trace the examples below.

Study order: theory → predict D1–D7 → run and inspect D1–D7 → trace D8 → run T1 → guided exercises → independent work → mini-project → retrieval and teach-back. A code example that works is evidence about that example, not evidence that you have mastered it.

Scope: this file owns standard streams, shell composition and statuses. File 08 owns logging levels, handlers and configuration; File 09 owns environment-based application configuration; Module 14 owns comprehensive subprocess lifecycle; Module 19 owns concurrent I/O; Module 21 owns profiling; Module 17 owns hardened security. The integrated Module 07 CSV-to-JSON project will use this stream contract. Do not implement the entire project here.

## 3. Environment, reproducibility and safety

Use a new private scratch directory outside the canonical curriculum tree. No third-party packages, network access, real customer records or paid resources are required. Use the same Python executable for demonstration scripts and tests. Commands use `python`; substitute `python3` or `py -3.13` if appropriate for your installation.

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(platform.platform())"
```

Record the Python version, operating system, shell name/version, commands, input bytes, expected/actual outputs and statuses. Create each D1–D7 script separately; save D8 as `quantity_summary.py` and T1 as `test_quantity_summary.py` in the same scratch directory. Script names and generated files are lab artifacts, not additions to the curriculum tree. Expected outputs in this lesson are test oracles, not a claim about your machine.

Use only disposable files and fresh destination names in redirection exercises. `>` may truncate a file before Python starts, even when the program fails or its own code uses exclusive creation elsewhere. Never use the same input and output path, do not redirect to real logs, and do not assume that an empty output means no filesystem side effect. Remove only the scratch workspace you own after recording evidence. Do not close standard streams you did not acquire. Do not print credentials, raw untrusted record contents or personal information in diagnostics. Limit fixture sizes; avoid experiments that fill a disk, indefinitely block a pipe or consume large resources.

## 4. Mental model — A process communicates through streams

### 4.1 Process and communication endpoints

A **process** is a running program instance with its own execution state and access to OS resources. A **stream** is an ordered flow of data through an interface. A **terminal** is one possible source or destination of a stream; a regular file and a pipe are other possibilities. A **pipe** is an OS communication channel that delivers bytes written by one process to another process. The shell is a program that can arrange the endpoints before launching Python.

```text
                     arguments (sys.argv)
                               |
                               v
 input file/terminal/pipe --> Python process --> stdout --> file/terminal/next tool
                             (reads stdin)  |
                                            +--> stderr --> terminal/diagnostic file
                               |
                               +--> process exit status --> parent/shell
```

The same Python application can read input from a file without calling `open()` on the filename. The caller arranges stdin. This is a form of interface abstraction: the application cares about the input format rather than how the input arrived.

On POSIX systems, file descriptors 0, 1 and 2 conventionally refer to stdin, stdout and stderr. A file descriptor is a small integer identifying an open I/O resource within the process. Windows also has standard handles and Python stream wrappers, but do not equate Windows handles with POSIX descriptor internals. At normal Python startup the `sys` stream objects wrap the standard resources. Python can also replace these objects with file-like objects, so an arbitrary `sys.stdout` is not guaranteed to have an OS descriptor.

| Interface | Direction from Python's perspective | Typical payload | Usual Python access |
|---|---|---|---|
| stdin | Incoming | Input records | `sys.stdin.read()`, iteration, `.buffer` |
| stdout | Outgoing | Result data or requested help | `print()`, `sys.stdout.write()` |
| stderr | Outgoing | Errors, warnings, progress | `print(..., file=sys.stderr)` |
| exit status | Outgoing to parent on termination | Small integer status | `sys.exit(code)` |

A status is not a line of text. The parent obtains it through process APIs or shell facilities. A process can return 0 without producing output, produce output and return nonzero, or fail without a diagnostic. A good contract specifies when these behaviors are expected.

### 4.2 File-like behavior and ownership

A text stream accepts or returns `str`, while a binary stream deals in `bytes`. `sys.stdin`, `sys.stdout` and `sys.stderr` normally behave like text file objects. `.buffer` provides a binary layer in ordinary CPython command-line execution, but may be missing in notebooks or `io.StringIO` replacements. `sys.stdin` can even be unavailable in some GUI contexts. This lesson targets a normal foreground Python process with valid standard streams, not every embedding environment.

A function that receives a stream from its caller borrows it. The caller decides when to close it. A function that opens its own file normally owns it and should use `with`. Do not use `with sys.stdin` or close `sys.stdout` merely because you finished one operation: later code in the process may need it. A pipe is usually nonseekable; do not assume `seek(0)` can rewind it.

## 5. Standard input — Reading data, EOF and framing

`input()` is helpful in interactive programs, but a prompt normally becomes stdout. That is inappropriate if stdout must contain only a JSON document. `input()` also strips the terminating newline and raises `EOFError` if no input remains. `sys.stdin.readline()` retains its line terminator (subject to text newline translation) and returns `''` at EOF; a blank line is normally `'\n'`. `sys.stdin.read()` without a size consumes until EOF and can allocate an arbitrarily large string. Use bounded reads or incremental iteration when input size is not intrinsically small.

### D1 — EOF is not a blank line (save as `read_demo.py`)

```python
import io

source = io.StringIO('3\n\n2\n')
for _ in range(4):
    print(repr(source.readline()))
source.close()
```

Expected stdout:

```text
'3\n'
'\n'
'2\n'
''
```

Trace the cursor: first read consumes `3` and LF, second consumes only LF, third consumes `2` and LF, fourth consumes nothing. Treating `if not line.strip()` as EOF would stop on a blank input record. The real EOF condition in a text reader is an empty read. In binary mode it is `b''`.

### D2 — Read text from a real stdin pipe (`stdin_demo.py`)

```python
import sys

line = sys.stdin.readline(32)
if line == '':
    print('no input', file=sys.stderr)
    sys.exit(1)
print(repr(line))
```

For the tiny Bash fixture `printf 'hello\n' | python stdin_demo.py`, expect stdout `'hello\n'` followed by a newline, empty stderr and status 0. With `printf '' | python stdin_demo.py`, expect empty stdout, stderr `no input`, and status 1. This is a one-read demonstration, not a complete line protocol: a 32-character size can return a fragment. Text sizes count characters, not bytes; `readline` may wait for a terminator, the requested size or EOF.

Interactive stdin can block awaiting human input. A regular file reaches EOF when read to its end; a pipe generally reaches EOF when all relevant write ends have closed and queued data has been consumed. Never assume silence means EOF. Prefer small fixtures and a timeout in automated subprocess tests. Ctrl-D on a Unix-like terminal or Ctrl-Z followed by Enter in some Windows console contexts can signal end-of-input; terminal modes differ. Do not rely on a specific keyboard convention in automation.

## 6. Standard output and standard error — Separate result and diagnosis

`print(*objects, sep=' ', end='\n', file=None, flush=False)` converts objects to text and normally writes to stdout when `file` is omitted. The `file` argument selects the destination. `write(text)` sends the supplied string without an automatic newline and normally returns a character count on standard text streams. `flush=True` asks the stream to flush after printing; it does not guarantee persistence, atomicity or successful processing by a downstream reader.

### D3 — One valid JSON result, one diagnostic (`channels.py`)

```python
import json
import sys

result = {'accepted': 2, 'rejected': 1}
print('warning: one record rejected', file=sys.stderr, flush=True)
print(json.dumps(result, separators=(',', ':')), flush=True)
```

Expected stdout: `{"accepted":2,"rejected":1}` followed by LF on Linux. Expected stderr: `warning: one record rejected` followed by LF. Status: 0 for this simple channel demonstration, not the later batch-status contract. The terminal may display the warning and data together. Their relative order on a combined display is not a reliable chronology across processes or independently buffered streams.

A caller reading stdout through a JSON parser should never need to remove progress messages with string hacks. A human can read stderr while the next program receives stdout. The warning severity alone does not imply a particular status. If the contract says completed-with-rejects is 3, use 3 explicitly. Conversely, stderr can contain informational diagnostics from an otherwise successful operation.

| Intent | Good destination | Avoid |
|---|---|---|
| One JSON result | stdout, exactly one document | Prefixing `Result:` |
| Rejection count explanation | stderr, bounded and redacted | Echoing an entire rejected record |
| Parser help requested by user | stdout | Treating it as JSON |
| CLI usage error | stderr | Printing a success document alongside it |
| Progress | stderr, optional | Emitting a message for every record |

The `--help` path is a separate human-facing contract, not a data-processing result. Treat status 0 plus requested help differently from status 0 plus a JSON result.

## 7. Buffering, encoding and resource lifetime

### 7.1 Why bytes may arrive later than expected

Python text I/O converts between Unicode strings and bytes. Buffering can combine small writes into larger operations, reducing overhead. It also means that a write may appear successful while bytes remain in a buffer. With ordinary CPython streams, interactive stdout is line-buffered; noninteractive stdout is normally block-buffered; stderr is line-buffered. `python -u` requests unbuffered stdout and stderr, not unbuffered stdin. Line buffering may flush on a newline; a custom stream or environment may behave differently.

```text
 Python str -> text encoding/newline handling -> buffering -> OS endpoint -> consumer
                                 flush --------------------->
```

`flush()` pushes Python-managed buffered output onward, but cannot prove that a reader parsed it, that a file is on stable storage, or that another process received all bytes. A write/flush can raise `BrokenPipeError`, `OSError` or an encoding error. A consumer exiting early can break a pipe even if the data generated so far was correct. Do not turn every broken pipe into success without a documented policy. Do not change global signal handling to ignore all errors.

### D4 — Explicit flush versus `write` (`write_demo.py`)

```python
import sys

count = sys.stdout.write('AB')
sys.stdout.flush()
print(f'characters written: {count}', file=sys.stderr, flush=True)
```

Expected stdout is exactly `AB` (no newline); stderr is `characters written: 2` with newline; status 0. Flushing without a newline is useful for some interactive output, but frequent flushes reduce throughput. In a batch JSON document one final flush is appropriate. A downstream parser requiring line-delimited records would need an explicit newline; `write()` does not provide one.

### 7.2 Encoding contract and binary access

Do not assume the standard streams use the same encoding in every environment. Inspect `sys.stdin.encoding`, `sys.stdout.encoding`, `sys.stderr.encoding` and `.isatty()` when diagnosing a problem. On a normal CLI, `sys.stdin.buffer` provides byte-level reading; `sys.stdout.buffer.write(...)` can emit a byte-level protocol. Avoid mixing binary and text writes to the same stream because independent buffering can reorder content. `io.StringIO` is a useful in-memory text stream; `io.BytesIO` is its binary counterpart. Neither owns a real terminal.

For a UTF-8 protocol, explicitly encode/decode at the boundary or specify an agreed text-stream encoding. In D8 the input grammar is deliberately ASCII digits and LF/CRLF; ASCII digits are a subset of UTF-8. Non-ASCII bytes are invalid quantities and cannot masquerade as valid digits. The output is an ASCII-only JSON document written to a text stream. The caller must use an ASCII-compatible output encoding (e.g., UTF-8) and preserve the newline framing; output newline bytes may differ across platforms. If your contract requires exact UTF-8 bytes across environments, choose a binary output API with explicit encoding instead.

## 8. Exit codes — A process result, not a printed message

`sys.exit(value)` raises `SystemExit`. At the main thread's outer boundary, if not intercepted, it requests process termination. `sys.exit()` or `sys.exit(None)` denotes success; an integer specifies a requested status; a non-integer object (such as a string) is normally printed as an error on stderr and produces status 1. `finally` blocks and context cleanup can run during normal exception unwinding. Abrupt process termination, kill signals and power loss are different; cleanup is not guaranteed there.

A normal function's `return` sends a value to its caller. `main()` returning 1 does not terminate the process by itself. Use an entry-point guard and `sys.exit(main())` (or `raise SystemExit(main())`) to connect the value to the OS process status. Avoid `sys.exit` deep inside reusable business logic; raising a specific exception or returning a documented result gives the outer caller control. Avoid catching `BaseException` indiscriminately: it includes `SystemExit` and `KeyboardInterrupt`.

### D5 — Observe real child-process status (`status_demo.py`)

```python
import subprocess
import sys

for code in (0, 1, 2, 3):
    result = subprocess.run([sys.executable, '-c', f'import sys; sys.exit({code})'],
                            capture_output=True, timeout=5)
    print(code, result.returncode, repr(result.stdout), repr(result.stderr))
```

Expected stdout:

```text
0 0 b'' b''
1 1 b'' b''
2 2 b'' b''
3 3 b'' b''
```

The parent D5 returns 0 itself; a nonzero child status does not automatically fail the parent when `check=False` (the default). This is why a pipeline or orchestrator must inspect the status of each relevant stage. `check=True` instead raises `CalledProcessError` for nonzero status; a program with a documented completion-with-rejects code must handle that deliberately.

### 8.1 Status policy for this module

| Status | Meaning in D8 | Output contract |
|---:|---|---|
| 0 | Successful scan, zero rejects | One summary document; no diagnostic. Help is a separate 0 path. |
| 1 | Fatal input/framing/resource or ordinary output I/O failure | No result attempted on pre-output failure; possible partial bytes on output failure. |
| 2 | Incorrect invocation (argparse) | Usage/error diagnostics, no summary. |
| 3 | Quarantine scan complete, one or more rejects | One summary plus bounded warning. |

Zero conventionally means success, but the meaning of codes 1–3 here is application policy. `argparse` uses 2 by default for invalid arguments, so the lesson deliberately reserves it. Some tools use different codes; consult their contract. POSIX process statuses have limited width and shells have conventions for signal-related failures; portable CLI designs use small nonnegative integers. On POSIX, `subprocess` reports a negative return code for termination by a signal (e.g., -15 for SIGTERM), while a shell can encode a signal termination differently. Do not assume those values are interchangeable. Windows uses different process status conventions. CPython can change a requested exit status to 120 when interpreter shutdown flushing fails; therefore D8 promises an intended ordinary I/O failure status, not an absolute guarantee that every failure returns exactly 1. A scheduler must treat unexpected nonzero statuses as failures too.

## 9. Shell redirection and pipelines

Redirection is interpreted by the shell, not by argparse. It can create or truncate files before the program starts. A pipeline supplies the first process's stdout as the next process's stdin; stderr usually remains separate. Pipes have finite buffering; a slow consumer can cause backpressure, blocking the writer. A pipeline is not a transaction and does not automatically propagate the first command's exit status.

### 9.1 Bash examples (Linux/macOS shell with Bash)

Use the D3 script and only new scratch filenames. These commands assume no prior output files.

```bash
python channels.py > result.json 2> diagnostics.txt
status=$?
printf 'status=%s\n' "$status"
python -c 'import json; print(json.load(open("result.json", encoding="utf-8")))'
```

The two streams are directed separately; the exit status must be captured immediately after the command, before another command replaces `$?`. The last one-line inspection uses a short-lived process; in application code use `with` to close a file explicitly. `>` redirects stdout (1); `2>` redirects stderr (2); `<` attaches a file to stdin; `>>` appends (but multiple JSON documents appended are not one JSON document). `2>&1` duplicates stderr to the current stdout destination. Bash processes redirections left to right: `> combined.txt 2>&1` merges both into the file; `2>&1 > data.json` first connects stderr to the previous stdout destination, then redirects stdout. Do not merge diagnostics into a machine-readable result. Bash `set -o noclobber` is an additional protection for regular-file overwrite in applicable cases; it does not replace a safe publication policy.

### D6 — Test redirection without relying on shell syntax (`redirect_demo.py`)

```python
from pathlib import Path
import subprocess
import sys
import tempfile

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    with (root / 'data.txt').open('xb') as out, (root / 'errors.txt').open('xb') as err:
        child = subprocess.run([sys.executable, '-c',
                                "import sys; print('data'); print('warning', file=sys.stderr)"],
                               stdout=out, stderr=err, timeout=5)
    print(child.returncode)
    print((root / 'data.txt').read_text(encoding='utf-8').strip())
    print((root / 'errors.txt').read_text(encoding='utf-8').strip())
```

Expected stdout: three lines `0`, `data`, `warning`; stderr empty. The parent owns and closes the files; the child owns its process-side handles. `TemporaryDirectory` cleans up after the context. This is a portable test technique, not shell command construction. Full subprocess lifecycle belongs in Module 14.

### 9.2 Pipeline status

For Bash, the status of a normal foreground pipeline defaults to that of its last command. If an earlier command fails and the last succeeds, the pipeline may appear successful. Enable `pipefail` in Bash where failure of any stage must fail the overall job; with pipefail, the rightmost nonzero stage supplies the pipeline status, or 0 if all succeed. Bash also exposes `PIPESTATUS` for individual stages; capture immediately. These are Bash features, not universally portable shell syntax.

```bash
# Bash only; both commands are harmless and generate no data.
python -c 'raise SystemExit(1)' | python -c 'import sys; sys.stdin.read()'
printf 'default pipeline status: %s\n' "$?"
( set -o pipefail; python -c 'raise SystemExit(1)' | python -c 'import sys; sys.stdin.read()'; printf 'pipefail status: %s\n' "$?" )
```

Expected with pipefail initially disabled: 0 then 1. The subshell confines the setting change. In a job runner, a status of 3 may intentionally trigger a data-quality branch rather than a generic retry. Never assume a retry is safe merely because a command returned 1.

### 9.3 Windows alternatives

| Task | Bash | Windows PowerShell (native Python command) | `cmd.exe` |
|---|---|---|---|
| Separate output | `python channels.py > result.json 2> diag.txt` | `python channels.py > result.json 2> diag.txt` | `python channels.py > result.json 2> diag.txt` |
| Capture native status | `status=$?` | `$status = $LASTEXITCODE` | `echo %ERRORLEVEL%` on the next line |
| Display status | `printf '%s\n' "$status"` | `Write-Output $status` | `echo %ERRORLEVEL%` immediately after the command |
| Supply data | `< input.txt` | `Get-Content input.txt \| python quantity_summary.py` (text pipeline) | `< input.txt` |

Use the native `python` command corresponding to your installed interpreter. PowerShell has an object pipeline and multiple logical output streams. It does not support Bash-style `<` stdin redirection; piping `Get-Content` through a native command may change encoding and line endings. PowerShell 7.4 and later changed native stdout file redirection to preserve the byte stream in the applicable cases. Do not assume Windows PowerShell 5.1 and PowerShell 7.x behave identically. For byte-exact input tests use the Python subprocess technique in D6/T1 or `cmd.exe` redirection. These Windows commands are portability guidance, not native Windows execution evidence. In PowerShell `$?` is a Boolean success indicator, unlike Bash `$?`; use `$LASTEXITCODE` immediately for the native process status. `cmd.exe` batch-variable expansion can differ in parenthesized blocks; the table assumes separate interactive lines.

### D7 — Consumer checks the producer status before parsing (`consumer_demo.py`)

```python
import json
import subprocess
import sys

producer = subprocess.run([sys.executable, '-c',
                           "import sys; print('{\"count\":2}'); print('note', file=sys.stderr)"],
                          capture_output=True, timeout=5)
if producer.returncode != 0:
    sys.exit(1)
print(json.loads(producer.stdout)['count'])
print(producer.stderr.decode('utf-8').strip(), file=sys.stderr)
```

Expected stdout `2`, stderr `note`, status 0. The parent captures a deliberately tiny result in memory; this is not an efficient implementation of arbitrary large pipelines. In real concurrent pipelines, avoid waiting on one stream while another fills; use established subprocess communication patterns in Module 14. A consumer needs both the status and data validity; a syntactically valid JSON document can still be semantically wrong.

## 10. Guided implementation — Bounded quantity-summary CLI

### 10.1 Requirements before implementation

You are building a small batch utility for a synthetic order feed. Its input is an ASCII quantity per physical line, not CSV, JSON or JSONL. This deliberately simple format isolates stream behavior from complicated record parsing. The utility accepts an argument selecting strict or quarantine processing. It reads stdin to completion on success, calculates a summary and emits one JSON document on stdout. A warning, if needed, goes only to stderr. A caller can redirect either stream independently.

| Contract item | Rule |
|---|---|
| Record grammar | Canonical ASCII decimal integer from 0 to 1,000, followed by LF or CRLF. No leading zeros except `0`, signs, extra whitespace or non-ASCII digits. |
| Empty input | Valid empty batch, four zero counters. A blank line is an invalid record. |
| Maximum physical record | 32 bytes including terminator. Larger records are fatal; do not attempt resynchronization. |
| Cumulative input limit | 2,048 bytes, including terminators and rejected records. |
| Record count limit | 100 physical records, including rejects. |
| EOF policy | A final nonempty fragment without LF is fatal in both modes. |
| Strict mode (default) | First invalid complete record fails the batch. No result document. |
| Quarantine mode | Reject invalid complete records, count them, retain only the first rejected record number. This lab does not store raw rejected records. |
| Summary | `total`, `accepted`, `rejected`, `quantity_sum`, all nonnegative integers. |
| Completion codes | 0 = complete with no rejects; 1 = fatal ordinary processing/I/O failure; 2 = usage error; 3 = complete with rejects. |
| Output | A single compact JSON object followed by a newline after successful scan; ASCII-compatible text output. |
| Safety | Only borrowed standard streams; no direct file opening, no raw record in diagnostic output; no external commands in core processing. |

Limits are deliberately small teaching decisions, not universal production settings. Use a blocking buffered binary input stream whose `readline(size)` obeys the requested bound and text output/diagnostic streams supporting ordinary writes and flushes. In a native CLI these are normally supplied by Python. The application does not support nonblocking input, arbitrary embedded stream objects, an infinite producer, or hostile execution environments. It bounds bytes and records, not elapsed time; a caller should enforce an appropriate deadline. A successful completed scan guarantees `total = accepted + rejected`, not that an upstream sender intended to send exactly those records. A missing upstream record cannot be detected without a separate manifest or protocol.

### 10.2 Architecture and control flow

```text
main(argv)
   |
   +-- argparse -- help -> stdout, exit 0 (no scan)
   |             + usage failure -> stderr, exit 2 (no scan)
   v
run(source, output, diagnostic, mode)
   |
   v
summarize(source, mode)
   +-- bounded reads -> framing checks -> quantity validation -> counters
   |                     |                  |
   |                     |                  +-- strict invalid: fail
   |                     |                  +-- quarantine invalid: count and continue
   |                     +-- fatal: fail
   v
EOF and summary returned
   +-- warning to stderr if needed
   +-- serialize summary to stdout; flush
   +-- return 0 or 3
   +-- ordinary output failure -> stderr; return 1 (bytes may already exist)
```

Separating `summarize` from `run` makes parsing and accounting testable without a real terminal. `summarize` has no diagnostic side effects; it reports fatal domain failures using `BatchError`. `run` is the stream boundary, and `main` owns argument parsing. The outer guard turns the return value into a process status. No application data files are opened directly. Shell redirection remains the caller's responsibility.

### D8 — Save as `quantity_summary.py`

```python
import argparse
import json
import sys

MAX_BYTES = 2048
MAX_LINE = 32  # Physical bytes, including LF or CRLF.
MAX_RECORDS = 100
MAX_QUANTITY = 1000


class BatchError(ValueError):
    pass


def summarize(source, mode):
    if mode not in ('strict', 'quarantine'):
        raise ValueError('unknown recovery mode')
    total = accepted = rejected = quantity = consumed = 0
    first_rejected = None
    while True:
        request = min(MAX_LINE + 1, MAX_BYTES - consumed + 1)
        raw = source.readline(request)
        if not raw:
            break
        consumed += len(raw)
        if consumed > MAX_BYTES:
            raise BatchError('input byte limit exceeded')
        if len(raw) > MAX_LINE:
            raise BatchError('record byte limit exceeded')
        if not raw.endswith(b'\n'):
            raise BatchError('incomplete final record')
        total += 1
        if total > MAX_RECORDS:
            raise BatchError('record count limit exceeded')
        # Remove exactly the permitted terminator, not arbitrary whitespace.
        token = raw[:-1]
        if token.endswith(b'\r'):
            token = token[:-1]
        valid = (1 <= len(token) <= 4 and token.isdigit()
                 and (len(token) == 1 or not token.startswith(b'0')))
        if valid:
            value = int(token)
            valid = value <= MAX_QUANTITY
        if not valid:
            if mode == 'strict':
                raise BatchError(f'invalid quantity at record {total}')
            rejected += 1
            if first_rejected is None:
                first_rejected = total
            continue
        accepted += 1
        quantity += value
    return {'total': total, 'accepted': accepted, 'rejected': rejected,
            'quantity_sum': quantity}, first_rejected


def run(source, output, diagnostic, mode):
    # Streams are borrowed, not closed here.
    try:
        summary, first = summarize(source, mode)
    except BatchError as exc:
        print(f'error: {exc}', file=diagnostic, flush=True)
        return 1
    except OSError:
        print('error: input I/O failure', file=diagnostic, flush=True)
        return 1
    if first is not None:
        print(f"warning: rejected {summary['rejected']} record(s); first at {first}",
              file=diagnostic, flush=True)
    try:
        print(json.dumps(summary, separators=(',', ':'), allow_nan=False),
              file=output, flush=True)
    except (OSError, UnicodeError):
        print('error: output I/O or encoding failure', file=diagnostic, flush=True)
        return 1
    return 3 if first is not None else 0


def main(argv=None):
    parser = argparse.ArgumentParser(prog='quantity_summary',
                                     description='Summarize LF-delimited quantities from stdin.',
                                     allow_abbrev=False)
    parser.add_argument('--mode', choices=('strict', 'quarantine'), default='strict')
    args = parser.parse_args(argv)
    return run(sys.stdin.buffer, sys.stdout, sys.stderr, args.mode)


if __name__ == '__main__':
    sys.exit(main())
```

### 10.3 Walkthrough — predict before executing

1. `main` declares the argument contract; invalid invocation stops before any input read. `sys.stdin.buffer` exposes bytes, preventing text newline normalization from changing the byte budget. `run` borrows the streams.
2. `summarize` starts five integer counters at zero and a first-rejected marker at `None`. It requests the smaller of the physical record budget plus one and the remaining total budget plus one. The extra byte is evidence of overflow, not an additional accepted byte. A read of `b''` means EOF. A read may internally prefetch through the buffered layer; the request limits the returned record, not kernel or internal buffer reads.
3. The three fatal conditions checked before semantic validation are cumulative size, record size and incomplete framing. Counting records happens before validation so a large number of invalid records cannot bypass the count budget. If both byte and line limits fail on the same read, the cumulative check takes precedence.
4. Strip exactly the LF and optional preceding CR. Do not call unrestricted `strip()` because it would accept forbidden spaces. `bytes.isdigit()` accepts ASCII decimal digits, unlike `str.isdigit()` which includes other Unicode digits. The length and leading-zero checks establish canonical representation; `int` only runs on a small valid token. The range check then rejects 1001–9999. An invalid token never uses `value` on the accepted path.
5. Strict mode stops immediately. Quarantine records only the rejected count and first record number. There is no list of all records or error strings. On EOF, the aggregate is returned to `run` and serialized once. No data bytes are written during scanning.
6. `run` translates expected domain and input I/O failures into a sanitized diagnostic and intended status 1. It writes a warning before the successful result if records were rejected. Writing and flushing the result may fail, even after some bytes reach a destination. The code returns an error when it catches an ordinary output exception; it cannot retract bytes. Diagnostic stream failures are not swallowed: they propagate and may prevent the intended status. Unexpected programming exceptions also propagate. This is not a production broken-pipe recovery mechanism.
7. The outer `sys.exit(main())` preserves the intended code. If the interpreter encounters a subsequent shutdown failure, the final process status may differ. Verify the process outcome from the parent, not just the function return.

### 10.4 Dry run and expected results

For bytes `b'3\n-1\n2\n'` in quarantine mode:

| Read | Consumed bytes | Total | Accepted | Rejected | Quantity sum | First rejection |
|---|---:|---:|---:|---:|---:|---|
| `3` + LF | 2 | 1 | 1 | 0 | 3 | None |
| `-1` + LF | 5 | 2 | 1 | 1 | 3 | 2 |
| `2` + LF | 7 | 3 | 2 | 1 | 5 | 2 |
| EOF | 7 | 3 | 2 | 1 | 5 | 2 |

Expected stdout (one line):

```json
{"total":3,"accepted":2,"rejected":1,"quantity_sum":5}
```

Expected stderr: `warning: rejected 1 record(s); first at 2` followed by newline. Expected exit code: 3. Strict mode on the same fixture reads through the second record and returns 1; stdout is empty and stderr is `error: invalid quantity at record 2`. It never claims three records were processed. A strict completed batch `3`, `0`, `2` emits total 3, accepted 3, rejected 0, sum 5, and status 0. Empty input emits all zeros and status 0; rejecting an empty batch would be another legitimate application contract.

### 10.5 Execute with actual shell streams

Create a new scratch fixture in Bash (use a fresh filename):

```bash
printf '3\n-1\n2\n' > quantities.txt
python quantity_summary.py --mode quarantine < quantities.txt > summary.json 2> summary.err
status=$?
printf 'exit=%s\n' "$status"
cat summary.json
cat summary.err
```

Expected status 3 and the values above. Run strict mode using fresh destinations:

```bash
python quantity_summary.py < quantities.txt > strict.json 2> strict.err
status=$?
printf 'exit=%s\n' "$status"
```

`strict.json` exists but is empty (created by the shell). `strict.err` contains the fatal diagnostic. This is not atomic output publication. For a job that must preserve an old report, use a new staging destination and publish only when the caller has checked the permitted exit status and verified content, following File 12's authorized replacement/no-clobber policy. Never redirect a tool into its own source file. Do not use `set -e` blindly for an intentionally nonzero status; shell behavior depends on context. For a clean pipeline exercise:

```bash
( set -o pipefail
  printf '3\n0\n2\n' | python quantity_summary.py | python -c 'import sys,json; print(json.load(sys.stdin)["quantity_sum"])'
  printf 'pipeline=%s\n' "$?"
)
```

Expected stdout `5` and `pipeline=0`. The consumer can parse stdout without removing warning text. In production a caller must decide whether status 3 is acceptable before publishing any downstream result; a pipe can start downstream work before the producer terminates. The test in Section 11 instead inspects status before sending captured data to a consumer.

## 11. Automated verification — Three independent observations

Test not only the returned dictionary but also the process status, output document and diagnostic channel. Use `unittest` for a lightweight standard-library test suite; its assertion methods remain active with `python -O`. `subprocess.run` passes a list of arguments rather than constructing a shell string, captures both channels and applies a five-second timeout to the tiny fixtures. `sys.executable` uses the same interpreter. Capturing arbitrary large child output would be unsafe, but this child has a small bounded result; the invalid-argument tests are controlled. On a slower machine, adjust the timeout with justification rather than dropping the check.

### T1 — Save as `test_quantity_summary.py`

```python
import io
import json
from pathlib import Path
import subprocess
import sys
import tempfile
import unittest

from quantity_summary import run, summarize

SCRIPT = Path(__file__).with_name('quantity_summary.py')


def invoke(data=b'', *args):
    return subprocess.run([sys.executable, *(['-O'] if sys.flags.optimize else []),
                           str(SCRIPT), *args], input=data,
                          capture_output=True, timeout=5, check=False)


class StreamTests(unittest.TestCase):
    def success(self, data, expected, *args, code=0):
        result = invoke(data, *args)
        self.assertEqual(result.returncode, code)
        self.assertEqual(json.loads(result.stdout), expected)
        self.assertEqual(result.stdout.count(b'\n'), 1)
        if code == 0:
            self.assertEqual(result.stderr, b'')
        return result

    def failure(self, data, message, *args):
        result = invoke(data, *args)
        self.assertEqual(result.returncode, 1)
        self.assertEqual(result.stdout, b'')
        self.assertIn(message, result.stderr)
        return result

    def test_success(self):
        self.success(b'3\n0\n2\n', dict(total=3, accepted=3, rejected=0, quantity_sum=5))

    def test_empty(self):
        self.success(b'', dict(total=0, accepted=0, rejected=0, quantity_sum=0))

    def test_crlf(self):
        self.success(b'0\r\n1000\r\n', dict(total=2, accepted=2, rejected=0, quantity_sum=1000))

    def test_strict_no_partial(self):
        self.failure(b'3\n-1\n2\n', b'record 2')

    def test_quarantine(self):
        result = self.success(b'3\n-1\n2\n', dict(total=3, accepted=2, rejected=1, quantity_sum=5),
                              '--mode', 'quarantine', code=3)
        self.assertEqual(result.stderr.splitlines(), [b'warning: rejected 1 record(s); first at 2'])

    def test_all_rejected(self):
        self.success(b'\nabc\n', dict(total=2, accepted=0, rejected=2, quantity_sum=0),
                     '--mode', 'quarantine', code=3)

    def test_invalid_tokens(self):
        for token in (b'01', b'+1', b' 1', b'1 ', b'1001', b'1.0', b'\xff', '১'.encode(), b'1\r\r'):
            with self.subTest(token=token):
                self.failure(token + b'\n', b'invalid quantity')

    def test_partial_line(self):
        self.failure(b'1\n2', b'incomplete', '--mode', 'quarantine')

    def test_long_line(self):
        self.failure(b'9' * 32 + b'\n', b'record byte limit', '--mode', 'quarantine')

    def test_exact_line_limit(self):
        self.success(b'9' * 31 + b'\n', dict(total=1, accepted=0, rejected=1, quantity_sum=0),
                     '--mode', 'quarantine', code=3)

    def test_record_limit(self):
        self.failure(b'x\n' * 101, b'record count', '--mode', 'quarantine')

    def test_exact_record_limit(self):
        self.success(b'1000\n' * 100, dict(total=100, accepted=100, rejected=0, quantity_sum=100000))

    def test_byte_limit(self):
        # Temporarily reduce the byte budget to exercise it independently of record caps.
        from unittest.mock import patch
        with patch('quantity_summary.MAX_BYTES', 4):
            self.assertEqual(summarize(io.BytesIO(b'1\n2\n'), 'strict')[0]['quantity_sum'], 3)
            out, err = io.StringIO(), io.StringIO()
            self.assertEqual(run(io.BytesIO(b'1\n2\n3\n'), out, err, 'strict'), 1)
            self.assertEqual(out.getvalue(), '')
            self.assertIn('input byte limit', err.getvalue())

    def test_actual_byte_boundary(self):
        fixture = (b'x' * 31 + b'\n') * 64
        self.assertEqual(len(fixture), 2048)
        self.success(fixture, dict(total=64, accepted=0, rejected=64, quantity_sum=0),
                     '--mode', 'quarantine', code=3)
        self.failure(fixture + b'1\n', b'input byte limit', '--mode', 'quarantine')

    def test_bounded_read_requests(self):
        class Probe(io.BytesIO):
            def readline(self, size=-1):
                if not 1 <= size <= 33:
                    raise AssertionError('unbounded read request')
                return super().readline(size)
        self.assertEqual(summarize(Probe(b'1\n'), 'strict')[0]['accepted'], 1)

    def test_help(self):
        result = invoke(b'', '--help')
        self.assertEqual(result.returncode, 0)
        self.assertIn(b'usage:', result.stdout)
        self.assertEqual(result.stderr, b'')

    def test_usage(self):
        result = invoke(b'', '--mode', 'bad')
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, b'')
        self.assertIn(b'usage:', result.stderr)

    def test_unknown_option(self):
        result = invoke(b'', '--mo', 'strict')
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, b'')

    def test_borrowed_streams(self):
        source, out, err = io.BytesIO(b'1\n'), io.StringIO(), io.StringIO()
        self.assertEqual(run(source, out, err, 'strict'), 0)
        self.assertFalse(source.closed or out.closed or err.closed)

    def test_read_failure(self):
        class Broken(io.BytesIO):
            def readline(self, size=-1):
                raise OSError('synthetic failure')
        out, err = io.StringIO(), io.StringIO()
        self.assertEqual(run(Broken(), out, err, 'strict'), 1)
        self.assertEqual(out.getvalue(), '')
        self.assertIn('input I/O failure', err.getvalue())

    def test_flush_failure(self):
        class Broken(io.StringIO):
            def flush(self):
                raise OSError('synthetic failure')
        out, err = Broken(), io.StringIO()
        self.assertEqual(run(io.BytesIO(b'1\n'), out, err, 'strict'), 1)
        self.assertIn('output I/O', err.getvalue())
        self.assertNotEqual(out.getvalue(), '')  # No rollback of already written bytes.

    def test_file_redirection(self):
        with tempfile.TemporaryDirectory() as tmp:
            root = Path(tmp)
            source = root / 'input.txt'
            source.write_bytes(b'3\n-1\n2\n')
            with source.open('rb') as inp, (root / 'out.json').open('xb') as out, (root / 'err.txt').open('xb') as err:
                result = subprocess.run([sys.executable, str(SCRIPT), '--mode', 'quarantine'],
                                        stdin=inp, stdout=out, stderr=err, timeout=5)
            self.assertEqual(result.returncode, 3)
            self.assertEqual(json.loads((root / 'out.json').read_bytes())['quantity_sum'], 5)
            self.assertIn(b'warning:', (root / 'err.txt').read_bytes())
            self.assertEqual(source.read_bytes(), b'3\n-1\n2\n')

    def test_consumer(self):
        producer = invoke(b'2\n3\n')
        self.assertEqual(producer.returncode, 0)
        consumer = subprocess.run([sys.executable, '-c', 'import sys,json; print(json.load(sys.stdin)["quantity_sum"])'],
                                  input=producer.stdout, capture_output=True, timeout=5)
        self.assertEqual((consumer.returncode, consumer.stdout.splitlines(), consumer.stderr), (0, [b'5'], b''))

    def test_import(self):
        result = subprocess.run([sys.executable, '-c', 'import quantity_summary'], cwd=SCRIPT.parent,
                                input=b'', capture_output=True, timeout=5)
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, b'', b''))


if __name__ == '__main__':
    unittest.main()
```

Run from the scratch directory:

```bash
python -m unittest -v
python -O -m unittest -v
```

Expected: 24 tests passing in each run. `invoke` forwards optimization to child processes; other small subprocess examples test general behavior. The suite covers actual native processes as well as in-memory streams. The injected failure classes simulate I/O failures rather than creating dangerous devices or filling disks. `test_flush_failure` intentionally proves that nonzero status need not mean empty stdout: the text may already be written to the simulated output when flushing fails. `test_file_redirection` explicitly opens only newly created destinations and compares original source bytes. `test_actual_byte_boundary` uses 64 invalid 32-byte lines, exactly 2,048 bytes; the next line exceeds the total budget before exceeding 100 records. The patch in `test_byte_limit` isolates the cumulative limit with a tiny example; it does not replace the real-boundary test.

`test_bounded_read_requests` uses a probe to reject unlimited read requests. It is a test double, not a measurement of process memory. `test_import` verifies importing the module does not run the CLI. Tests do not prove every possible environment is safe. Actual terminal behavior, pipe shutdown, failing diagnostic channels and Windows/macOS behavior require additional targeted verification.

| Case | Status | stdout | stderr |
|---|---:|---|---|
| Valid 3,0,2 | 0 | Summary, sum 5 | Empty |
| Empty | 0 | Zero summary | Empty |
| Quarantine 3,-1,2 | 3 | Summary, sum 5, one reject | Count and first index |
| Strict 3,-1,2 | 1 | Empty | Record 2 error |
| Invalid `--mode` | 2 | Empty | Usage/error |
| `--help` | 0 | Human-readable help | Empty |
| Over-budget input | 1 | Empty | Limit diagnostic |
| Injected output flush failure | 1 from `run` | May already contain bytes | Output failure |

## 12. Complexity, correctness and resource trade-offs

Let N be input bytes actually returned before EOF or rejection, L the maximum accepted line size, R the accepted physical-record cap, B the runtime's I/O buffering, and S the aggregate state. Each byte is processed a bounded number of times (line reading, token check and bounded conversion); the processing loop is O(N) for this fixed grammar. Integer conversion is bounded by four digits. The summary holds five counters and one optional index, O(1) number of fields. Python integers are not fixed-width in general; here ranges are bounded by the contract. Auxiliary application storage is O(L + S), plus runtime I/O buffers B and fixed interpreter overhead, rather than O(N) records. This is not a measured RSS bound. The binary read request is at most 33 bytes and can be as small as one byte when the cumulative limit is reached. The buffered stream may fetch beyond a requested size internally. Limits govern accepted and processed data, not total bytes an upstream producer attempted to send.

By contract `total <= 100`; `accepted <= total`; `rejected <= total`; `quantity_sum <= 100 × 1000 = 100000`. In compact JSON the keys and punctuation occupy a fixed number of ASCII characters, while counters occupy at most three decimal digits each, and the sum at most six. An upper bound can be calculated by serializing the independent maxima (`total=100`, `accepted=100`, `rejected=100`, `quantity_sum=100000`), even though those maxima cannot all coexist because accepted + rejected = total. That compact JSON plus LF is 66 ASCII bytes. Actual platform newline translation and encoding may change byte length; the application uses a fixed number of fields and bounded integer values, not a separate byte-level output limit. Verify the bound with `len(json.dumps(..., separators=(',', ':')) + '\n')` and distinguish characters from bytes. A complete success never publishes a partial counter state on input failure. If upstream output contains a prefix of a well-formed batch and then exits with error, this tool may see a valid shorter stream; the caller must check upstream status or protocol-level completeness.

| Design | Benefit | Trade-off |
|---|---|---|
| `sys.stdin.read()` | Very simple for small trusted inputs | Whole-input allocation; waits for EOF |
| Text iteration | Readable for normal text | A giant line can allocate much memory; byte counts ambiguous |
| Bounded binary line reads | Explicit bytes/framing policy | Extra validation and decoding responsibility |
| One result at EOF | No result document on pre-output failure | Latency until EOF; cannot undo later output failure |
| Emit records incrementally | Lower time to first record | Earlier output persists after later failure; needs partial-result protocol |
| stderr warning count | Bounded, useful diagnostic | No detailed quarantine evidence; separate protected store needed if required |
| Capture output in parent | Easy tests/status-first processing | Memory grows with captured output; constrain child output |

For a data pipeline handling millions of records, select a format and appropriate resource budgets rather than copying these teaching constants. Bounded memory, throughput, wall-clock deadlines, and disk durability are distinct objectives. File 10 and 11 explain record budgets; later profiling and concurrency modules will measure real resource use and scheduling behavior.

## 13. Systematic debugging, security and failure policy

Use a three-part observation: status, exact stdout, exact stderr. Reproduce with the smallest synthetic fixture before modifying code. Determine whether failure occurs in shell preparation, argument parsing, input reading, validation, aggregation, output writing or process shutdown. Preserve the original failing fixture and expected contract. Test the correction and prior successful paths.

| Symptom | Likely cause | Diagnosis and correction |
|---|---|---|
| JSON parser reports unexpected text at first character | Progress printed to stdout or merged stderr | Capture channels separately; move diagnostics to stderr; do not trim arbitrary text. |
| Shell status says 0 after a failed producer | Last pipeline command succeeded or `$?` was overwritten | Capture status immediately; use Bash pipefail or a caller that checks every stage. |
| Process appears stuck | Waiting for input EOF, buffering, or backpressure | Use a tiny closed fixture and timeout; inspect which process owns pipe ends. |
| Blank line disappears | `strip()` used to detect EOF | Distinguish empty read from blank record. |
| File is empty after failure | Shell truncated destination before invocation | Use fresh staged outputs and explicit publication. Never redirect to source. |
| Result is truncated | Downstream reader stopped, write or flush failed | Treat nonzero status as failure; validate output; do not claim atomicity. |
| Code works in terminal but fails in CI | Stream redirection changes buffering/encoding or `isatty` | Capture stream types/encoding and compare known fixtures. |
| A function returned 1 but shell saw 0 | Entry point ignored return | Use `sys.exit(main())`. |
| Untrusted input prints terminal control characters | Raw record echoed to stderr | Report stable category and bounded record number instead. |
| Program returns 120 after write failure | Interpreter finalization flush failed | Treat it as unexpected nonzero; inspect pipe or destination failure; review documented CPython shutdown behavior. |

Avoid `shell=True` for constructing commands from untrusted tokens. Avoid raw stack traces to external callers where they expose secrets; preserve authorized internal diagnostics for debugging. A broad catch that converts all exceptions to 0 hides defects. A program cannot guarantee its diagnostic stream is writable; a caller needs status-based detection even when error text is unavailable. For an actual permission or disk failure, do not induce a destructive condition; use temporary files and injected errors. Do not intentionally reset SIGPIPE to its default globally just to silence an error; ordinary pipe exceptions are useful for failure policy. Production cancellation, signals and safe handling of repeated finalization failure belong to later modules.

## 14. Guided practical coding exercises

All exercises use Python 3.13 and the standard library, a private scratch workspace, synthetic data and the same stream semantics as D8. Keep fixtures below the specified budgets; use `TemporaryDirectory` for new files and avoid real paths. Save expected and actual output/status separately. Do not treat the hints as evidence that your changes work.

### G1 — Separate a result from a diagnostic (beginner)

**Objective:** Apply Sections 4–6. Prerequisites: JSON serialization and `print`. Problem: a script currently writes `Processing...` followed by the JSON object `{"count":2}` to stdout. Refactor it so the message appears on stderr and stdout is valid JSON. Use `json.dumps`, `sys.stderr`, and a real subprocess test. Input: none. Output: exactly one JSON object with integer count 2 and one diagnostic line. Exit 0. Guided approach: run the defective script, capture stdout and observe `json.loads` failure; redirect the first print only; rerun and parse the result. Test no data in stderr, no diagnostic in stdout, and requested status. For a boundary case set count to 0. For a negative case deliberately merge the streams and show why the result is not a JSON document. Complexity is O(length of the small output); do not accumulate real diagnostic data. Use the D3 script as an API reference, not as your final solution. Deliver your script, test output and explanation of the failure. Accept only if the status, parsed object and diagnostic match independently and you can explain the separate channels.

### G2 — Trace a strict and quarantine batch (intermediate)

**Objective:** Apply Sections 8 and 10. Prerequisites: D8, exception handling and dictionaries. Problem: run `quantity_summary.py` with fixture `b'1\n\n1000\n'` in both modes. Predict before execution. The strict call should return 1 with no output document, first invalid record 2; quarantine should return 3 with total 3, accepted 2, rejected 1, quantity_sum 1001. Test an empty file, exact maximum quantity, and one value exceeding it. Add a test for the incomplete final line `b'1\n2'` that fails both modes. Hints: distinguish framing from semantic validation; use T1's `invoke`; use `json.loads` only when a document is expected. Inspect why count increases before rejection and why the first-invalid index stays fixed. The aggregate must remain bounded and no raw invalid input may appear in the diagnostic. Deliver an execution table, added tests, and a corrected implementation only if your test discovers a defect. Accept when all expected cases pass in both execution modes and no result is attempted on fatal input failures.

### G3 — Demonstrate status masking and fix the caller (intermediate)

**Objective:** Apply Sections 8–9. Prerequisites: shell pipelines or the subprocess test approach. Use two harmless Python child processes, the first exits 1 and the second consumes empty stdin and exits 0. In Bash observe status with and without pipefail, recording the setting. If Bash is unavailable, invoke each process separately with subprocess and record the statuses (not equivalent to testing shell pipeline semantics). Then create a parent that runs D8 on a tiny fixture, checks its status against an explicitly allowed set, and parses stdout only when permitted. Define 0 as allowed; 3 as allowed only if a flag in your parent policy permits it. Test clean, rejected, fatal, and help invocations. Help is not a JSON result; never pass it to the JSON consumer. Use `timeout` and `capture_output` only for small known fixtures. Hints: `check=True` treats 3 as nonzero, so explicitly inspect `returncode`; a caller's own success policy is distinct from the child status. Deliver captured output and a short explanation of status masking, and clean all scratch files. Accept only if a failed producer is never labeled a successful complete conversion and legitimate completion-with-rejects is handled according to policy.

## 15. Independent programming exercises (no complete solutions)

Use the environment, fixtures and safety rules of Section 3. Each task should be implemented without copying D8 wholesale. Before coding, write a stream contract and normal, boundary, failure and cleanup test cases. Save code in your scratch directory, record test commands/outputs, and explain the complexity. Hints are staged; attempt the design before reading them. Do not ask AI to supply full solutions before attempting them independently.

### I1 — Validated temperature summary (beginner to intermediate)

Build a CLI that reads canonical ASCII nonnegative integer Celsius values 0–50, one per LF-terminated line. Reject signs, blank lines, extra spaces and leading zeros except 0. Caps: 1,024 total bytes, 16 bytes per line, 50 records. Require LF (no CRLF in this exercise; explain the portability trade-off). Return a JSON object with count, min and max; for an empty batch use count 0 and JSON null for min/max. On invalid input, print a category and record number to stderr, status 1, no stdout. Argument `--help` uses standard parser behavior. Input `10\n20\n0\n` → `{"count":3,"min":0,"max":20}`. Test 0,50,51, empty, blank, oversized and incomplete records, malformed bytes and record cap. Hints: (1) Initialize extrema with `None`; (2) update extrema only after validation; (3) test EOF independently. Complexity goal O(N) with bounded state. Resource ownership: borrow streams, close only your own fixtures. Accept only if real subprocess output parses correctly, no failure yields a misleading result, and you independently explain why no full input list is necessary.

### I2 — JSON summary consumer (intermediate)

Build a consumer of D8 summary output. Read a single small JSON document from stdin (max 512 raw bytes, UTF-8 strict); reject extra documents, non-object, unexpected keys, repeated members, non-integer including bool, negative counts, total >100, accepted+rejected mismatch, or sum > accepted×1000. Output compact JSON `{"quality":"clean"}` if rejected=0, otherwise `{"quality":"review"}`. Status 0 means valid summary inspected, not necessarily clean source data. Invalid summary returns 1, diagnostic only. Parent must inspect producer status first; consumer cannot infer it from stdin. For input `{"total":3,"accepted":2,"rejected":1,"quantity_sum":5}`, expect review. Test duplicate escaped key, malformed JSON, bool, inconsistent totals, boundary sum, over-budget and trailing document. Hints: use File 04's duplicate-member hook, check `type(x) is int`, read only budget+1 and verify all schema rules. Cap nesting or handle decoder recursion failure under the raw byte budget; no untrusted arbitrary Python objects. Complexity O(N) for bounded input and fixed fields, with decoder allocation. Acceptance: clear status and channel contract, source untouched, all negative tests and explicit parent-status test pass. No complete solution is supplied.

### I3 — Failure-aware report dispatcher (intermediate)

Create a parent script that invokes D8 through an argument list, passing a synthetic input fixture under 2,048 bytes. For status 0, validate stdout and create a new `clean.json` exclusively; for status 3, validate stdout and create a new `review.json` exclusively; for other statuses, create neither. Report only a safe status/category to stderr. Require that existing destinations are not changed. No shell string construction. Do not route `--help` to this dispatcher. Test a clean batch, batch with rejects, invalid strict batch, existing destination with sentinel bytes, malformed child output via a tiny stub, and a simulated timeout via a test double. Use an authorized temporary directory and no path supplied by an untrusted caller; clean partial output on ordinary write failure without claiming crash durability. Hints: (1) Decide acceptance before opening any output file; (2) validate exact summary contract, not merely `json.loads`; (3) test before and after source/destination bytes. Capturing D8's bounded output is acceptable here; a general arbitrary child needs bounded capture. Accept when the full test matrix passes and the caller distinguishes process termination from successful publication. Explain why a returned 0 from the child alone is insufficient.

## 16. Integrated mini-project — Stream-aware order-quality gateway

### Problem and objective

A synthetic order quantity feed arrives via stdin. Implement a small gateway that summarizes data, emits machine-readable output on stdout, emits only bounded diagnostics on stderr, and reports a status the calling job can interpret. This combines File 06's argument contract, File 10's resource budgets, File 11's rejection accounting and this lesson's stream contract. It is not the official CSV-to-JSON project, which will add a richer record format and authorized file publication.

**Difficulty:** Intermediate. **Prerequisites:** all lessons through File 07. **Environment:** Python 3.13, standard library (`argparse`, `sys`, `json`, `unittest`, `io`, `subprocess`, `tempfile` for tests). **Workspace:** a learner-owned scratch directory; no additional canonical folders. Use no real order records.

### Functional requirements and architecture

Extend the D8 idea independently with a distinct grammar: `item_id:quantity` per UTF-8 LF or CRLF line; ID is 1–8 ASCII lowercase letters/digits starting with a letter; quantity is canonical ASCII 0–1000. Exact delimiter count one. Empty batch valid. Repeated IDs allowed as separate events; document this choice. Caps: 2,048 raw bytes, 48 bytes/physical line, 100 records. Mode strict/quarantine; no raw record in diagnostics. Fatal framing/resource errors prevent result output, even in quarantine. Summary must have total, accepted, rejected, quantity_sum; add `zero_quantity` for number of accepted zero-valued records. On completed scan, return 0 if no rejects, 3 if any; 1 on fatal processing failure; 2 for invalid invocation. Help exits 0, no scan. Treat write/flush errors as failures and document that already written bytes cannot be rolled back. Borrowed streams remain open.

Separate parser construction, record validator, aggregator, stream orchestration, entry point and caller verification. Use an incremental reader with a single overflow probe byte, bounded aggregate and diagnostic count. No retained list of IDs or raw rejected data. No data output until successful EOF. The caller decides publication and status policy. Design a test oracle independent of your implementation; use an in-memory list of a few expected tuples only in tests. This design demonstrates data/diagnostic/status separation; actual file output, richer configuration and production observability follow later.

### Representative fixtures and acceptance matrix

| Input / invocation | Expected status | Expected behavior |
|---|---:|---|
| `a:3\nb:0\nc:2\n` | 0 | total 3, accepted 3, rejected 0, sum 5, zero_quantity 1; no warning |
| `a:3\nB:-1\nc:2\n`, quarantine | 3 | total 3, accepted 2, rejected 1, sum 5, zero_quantity 0; warning first record 2 |
| Same, strict | 1 | Empty stdout; sanitized error |
| `a:0\na:1\n` | 0 | Duplicate accepted as event; sum 1; zero_quantity 1 |
| Empty | 0 | All zeros |
| Invalid UTF-8, complete bounded record | 3 in quarantine | Count a reject, no raw data |
| Missing final LF, oversize line, count limit, cumulative limit | 1 | No result attempted |
| `--mode invalid` | 2 | Parser diagnostic, no result |
| Simulated output flush failure | nonzero at CLI / intended 1 from boundary | No rollback promise |

### Implementation plan and verification

Write an acceptance contract first. Draw the state changes for the first two fixtures. Implement the record validator independently of I/O, then bounded reader and aggregate. Implement the stream boundary, then the CLI entry point. Test in memory before invoking real processes. Verify strict and quarantine status, one parseable document, and absence of raw data. Add tests for an invalid record at the exact line limit, total limit exactly and above, record cap with rejected lines, Unicode digits, invalid ID, zero, maximum and EOF. Test the caller with an existing sentinel file if you extend it to publish a report. Make an intentional test-only mutation (e.g. omit `file=sys.stderr` from the warning) and demonstrate that your test fails. Restore it, rerun all tests, and independently explain how the mutation violated the contract. Keep the test suite unchanged during the mutation. Do not simulate a disk-full or infinite pipe on your actual machine.

### Deliverables and completion criteria

Provide a small scratch implementation, documented command examples for your shell, data contract, dry-run trace, test plan, test results in normal and optimized modes, and code review notes. Include an architecture decision about why one final document is emitted rather than streaming partial results. Record limitations: no actual durability guarantee, no arbitrary producer timeout inside the tool, no hostile environment or distributed exactly-once guarantee. Acceptance requires all above normal/boundary/negative tests, correct reconciliation, explicit ownership, separate stream results, status propagation and independent explanation. Do not count incomplete cases as passed. This project is deliberately unsolved; design and implement your own solution before requesting feedback.

## 17. Industry applications and downstream integration

The stream/status contract is a small but important systems-design interface. A reliable CLI can be invoked by a person, a shell, a CI job or a service wrapper without requiring changes to core processing logic. A result schema is a versioned interface: if a future version adds a new field or changes the meaning of status 3, communicate and test the compatibility change.

| Engineering area | Example application | What this lesson contributes |
|---|---|---|
| Software/backend engineering | A maintenance utility computes a database migration plan | Separate plan data from operational diagnostics; do not interpret plan success as migration success. |
| Data engineering | Nightly CSV-to-JSON conversion | Clean data output, bounded rejects, job status, reconciliation and a caller-owned publication decision. |
| DevOps/SRE | Health-check command invoked by a scheduler | Machine-readable health report, documented failure codes and independent job-result evaluation. |
| ML engineering/MLOps | Dataset preflight validator | Reject invalid records before training and distinguish review-required datasets from clean datasets. |
| Generative AI | Offline prompt-fixture evaluation | Results as JSON for analysis; sanitized warnings; no prompt contents or tokens in diagnostic logs. |
| AI agents | Tool invocation wrapper | Tool result data is separate from diagnostic and status metadata; nonzero or invalid data requires policy-based handling. Treat both streams as untrusted data, not executable instructions. |
| AI infrastructure | Batch inference-log quality report | Incremental aggregation, bounded state and clear upstream/downstream failure signals. |

These examples describe patterns, not claims that this teaching implementation is an enterprise solution. A production workflow also needs deadlines, monitoring, authorization, resource quotas, artifact integrity, observability, and reliable job state. The next file introduces logging rather than adding a production observability stack here. The module project will integrate parser, file safety, CSV/JSON processing, error reporting and exit status. The stage's `01-personal-expense-ledger-cli`, `02-log-investigation-and-reliability-cli` and `03-data-quality-and-transformation-pipeline` can reuse the same data/diagnostic/status separation. Later `07-concurrent-api-data-collector`, `08-streaming-log-processing-toolkit` and `10-production-python-application` require more advanced resource and reliability controls.

## 18. AI-assisted coding verification and reproducible evidence

Use AI as a reviewer of an implementation you understand, not as an authority that declares tests passed. Follow this workflow:

1. Write your status table and acceptance contract first. Predict stdout, stderr and status for a valid batch, invalid invocation, rejected complete scan and fatal framing failure.
2. Implement a small version independently. Run it from a terminal and inspect the raw captured results. Record actual observations, including failures.
3. If you ask AI for a review, share only synthetic snippets. Ask which contract is violated, what specific change is proposed, and what test would distinguish the original and proposed behavior. Never run shell commands supplied by untrusted files or model output without inspection.
4. Review every changed line. Watch for AI code that uses unbounded `read`, redirects errors to stdout, calls `sys.exit(0)` after a failure, removes flush, writes before validation, changes defaults or suppresses exceptions. Beware of untrusted prompts in repository files and unsafe proposed shell operations.
5. Preserve the original test suite. Write independent expected results rather than copying the implementation's output. Try a deliberate small defect in a disposable copy (e.g. `return 0` after quarantine), verify the appropriate test fails, restore, and rerun. A test that was deleted, weakened or mocked to always succeed is not verification.
6. Run in normal and optimized Python, and distinguish tests of `run()` from actual child-process statuses. If you cannot execute a native Windows command, mark it unverified rather than assuming success. Do not turn a skipped test into a pass.
7. Rebuild the stream boundary from memory without AI. Explain why failure before output differs from failure during output; demonstrate an independent test the suggested implementation would fail if defective.

Use your approved stage templates if available. The following is a minimal local evidence record, not a replacement for an official template.

| Field | Record your actual observation |
|---|---|
| Lesson and exercise | e.g. D8 / G2 |
| Interpreter, version, OS and shell | exact values from your machine |
| Input and invocation | synthetic bytes, mode, command, redirection policy |
| Expected | separate stdout, stderr and status; schema checks |
| Actual | separate stdout, stderr and status; note newline/encoding |
| Test command/result | test count, failures, skips, optimization setting |
| Defect and correction | minimal reproducible difference, regression result |
| Safety checks | scratch ownership, no input alteration, cleanup |
| Limitations | untested platforms, simulated versus actual failures |
| Mastery | independent explanation, independent implementation, unresolved gaps |

Never declare a gate passed without observed evidence. A successful run on Linux is not Windows compatibility evidence; one valid result is not a proof of all data contracts. Use a clean workspace and the same interpreter for reruns. Evidence must not include raw confidential data or credentials.

## 19. Knowledge assessment, mastery verification and handoff

Answer these questions independently before reading the review cues. For questions involving behavior, produce a small executable demonstration or trace. Questions 1–8 are foundational, 9–15 intermediate, 16–20 engineering judgment.

1. What are the three standard streams, and how do they differ from a process exit status?
2. What is the difference between `input()` and `sys.stdin.readline()` at EOF and at a blank line?
3. Why is `print('starting...')` a potential API defect for a JSON CLI?
4. How do you direct a warning to stderr? Does stderr necessarily imply failure?
5. What does `sys.stdout.write` return, and does it append a newline?
6. What does flushing guarantee, and what does it not guarantee?
7. Why might `.buffer` not exist on a stream in a notebook?
8. What does `sys.exit('bad input')` do in an ordinary CLI? What does `return 1` inside `main` do without an outer exit call?
9. Explain each of D8's four statuses and whether stdout is expected to contain a summary.
10. Why should `--help` status 0 not be sent to the JSON consumer?
11. In Bash, how do `>` and `2>` differ? Why can an existing output file be lost before Python starts?
12. Compare `> combined.txt 2>&1` and `2>&1 > data.json`.
13. Why might a pipeline return 0 when its first command exits 1? How does Bash pipefail alter the result?
14. Contrast Bash `$?`, PowerShell `$LASTEXITCODE`, PowerShell `$?` and `cmd.exe` `%ERRORLEVEL%` in their intended contexts.
15. What is the difference between a text read limit and a byte read limit? Why does the D8 parser use an overflow probe byte?
16. Trace `b'0\n1001\n7\n'` in quarantine and strict mode. Include all counters and status, and explain why strict does not claim full reconciliation.
17. Why does a 2,048-byte input budget not imply a 2,048-byte peak process-memory limit or deadline?
18. Why can a result stream contain partial bytes despite a fatal output status? How should a caller safely publish the result?
19. Why do you need both output-schema validation and process-status verification in a CI job?
20. Design an independent test that detects a warning accidentally emitted to stdout, and explain why simply checking that the warning exists somewhere is inadequate.

### Review cues — after attempting

1. Incoming data, outgoing data, outgoing diagnostics; status is separate process metadata. 2. Empty read versus EOFError; blank read has a terminator; `input()` returns an empty string for a blank line. 3. It invalidates machine-readable framing. 4. `file=sys.stderr`; no, a warning can coexist with success. 5. Character count, no automatic newline. 6. Pushes buffered data onward, not durability or consumption. 7. A replacement text object may lack binary backing. 8. stderr + intended status 1; return alone only returns to caller. 9. 0 clean/help, 1 fatal ordinary failure, 2 usage, 3 completed with rejects. 10. It is human-readable help. 11. Different destinations; shell may truncate on setup. 12. Left-to-right duplication versus redirection. 13. Last-stage status by default; rightmost nonzero with pipefail. 14. Bash numeric status, PowerShell native status and Boolean success, cmd expansion for native status. 15. Characters versus raw bytes; one extra byte detects overflow. 16. Quarantine total 3/accepted 2/rejected 1/sum 7, first 2, status 3; strict fails record 2 with no summary. 17. Runtime buffers, object overhead, blocking and upstream lifetime. 18. Already-written data cannot be recalled; stage and validate before authorized publication. 19. Either alone can misrepresent success. 20. Capture both channels independently, parse exact stdout and check status and stderr.

### Provisional lesson mastery gate

- [ ] I can draw the data and status flow without notes and explain resource ownership.
- [ ] I independently reproduced D1–D8 and checked all three observations, not just terminal appearance.
- [ ] I reproduced T1, including actual process invocations, in normal and optimized modes and recorded failures/skips accurately.
- [ ] I reproduced separate redirection and status observation in my own shell; if Bash is available, demonstrated status masking and pipefail.
- [ ] I implemented all three independent exercises and the mini-project, including malformed/oversized/incomplete data and failure paths.
- [ ] I can explain why output failure can leave partial bytes, why redirection is not atomic publication, and why byte limits are not deadlines.
- [ ] I introduced one disposable mutation, detected it with an independent test, restored the code and reran regressions.
- [ ] I answered at least 16 of 20 retrieval questions independently and all safety-critical questions (3, 6, 9, 11, 13, 15, 17–20) correctly. This threshold is a provisional teaching criterion, not the unavailable formal stage gate.
- [ ] I documented environment, evidence, assumptions, security and unverified conditions.

Remediation: if any safety-critical criterion fails, do not average it away. Reproduce the smallest failing example; identify the relevant section or prerequisite, repair it, rerun negative and regression cases, and teach it back without AI. Retry recall after one day and one week. Formal learner completion depends on observed evidence and actual stage governance.

**Next scheduled topic:** `08-logging-versus-print.md` (category 25/88, module 11/18). It introduces loggers, levels, handlers, formatting and sensitive-data protection while preserving this file's rule: machine-readable stdout must not be contaminated by diagnostics. Do not advance until you can explain and implement the stream/status boundary.
