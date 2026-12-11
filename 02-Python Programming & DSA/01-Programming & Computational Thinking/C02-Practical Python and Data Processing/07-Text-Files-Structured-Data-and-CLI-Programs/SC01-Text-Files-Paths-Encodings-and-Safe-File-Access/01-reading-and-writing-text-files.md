# 01 — Reading and Writing Text Files

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** 07-Text-Files-Structured-Data-and-CLI-Programs  
**Subcategory:** SC01-Text-Files-Paths-Encodings-and-Safe-File-Access  
**File:** `01-reading-and-writing-text-files.md`  
**Level:** Foundational → intermediate practical engineering  
**Teaching baseline:** Python 3.13, standard library only  
**Suggested study time:** 3–5 focused hours, including independent practice (estimate, not a deadline).

## 1. Purpose and learning outcomes

Until now, most of your programs have received values, processed them in memory and displayed a result. When the process terminates, those variables cease to be available. Practical applications need to retrieve input from previous runs and preserve results for future runs. A file is one mechanism for doing this.

This lesson establishes the file I/O contract that will underpin CSV and JSON processing, CLI utilities, data ingestion, log analysis and experiment reports. The objective is not merely to memorize `open()`: it is to predict what happens to a file before, during and after a program opens it, including when an operation fails.

By the end, you should independently be able to:

- Distinguish file contents, paths, open handles, text and encoded bytes.
- Select `r`, `w`, `a` or `x` from a written input/output contract; explain `+`, `t` and `b` at awareness level.
- Use `with`, `read()`, `readline()`, `readlines()`, iteration, `write()` and `writelines()`; predict their results and side effects.
- Explain end-of-file, cursor movement, `tell()`, `seek()`, buffering, flush, close and the limits of persistence.
- Specify encoding, preserve whitespace where required, distinguish empty files from missing files and handle failures specifically.
- Protect existing data with exclusive creation and recognize when replacement or append is inappropriate.
- Implement, test, debug and explain a small file-based transformation without AI-generated solutions.

## 2. Prerequisites and scope

| Prerequisite | Why needed | Revision if blocked |
|---|---|---|
| Computer Fundamentals: storage, directories, OS processes, RAM, terminal | Understand persistent storage and working directories | Locate a scratch directory and explain memory versus storage. |
| C01 Module 02: strings, types, string methods | Read and manipulate text | Predict `repr('a\n')`, `len('a\n')` and `''.splitlines()`. |
| C01 Modules 03–05: loops, functions, collections, side effects | Process lines and design a function contract | Count nonempty strings in a list without AI. |
| C02 Module 06: specific exceptions, `with`, validation | Close resources and handle predictable failures | Explain why `finally` and `with` are useful; distinguish `FileNotFoundError` and `ValueError`. |

Entry diagnostic (answer before studying): What is the difference between a string and a text file? What does `\n` represent inside a Python string? What happens when a `RuntimeError` leaves an entered file context? Can a successful function call still produce incorrect output? If you cannot answer, revise the relevant prerequisite first.

This lesson uses `Path` and `TemporaryDirectory` in a minimal setup role, not as advanced topics. Detailed path construction belongs to `02-pathlib-and-portable-paths.md`; newline/encoding policies to `05-encodings-and-newlines.md`; adversarial paths and safe publication to `12-safe-paths-file-overwrite-and-untrusted-input-basics.md`; large-file bounds to `10-streaming-files-line-by-line-and-large-file-safety.md`. CSV, JSON, JSONL, CLI and logging have their own files. Custom context managers, advanced security, transactions and profiling belong to later modules. Do not implement the module's CSV-to-JSON project yet.

### How to study

Read a section, predict every demonstrated output by hand, run its script in isolation, trace what happens to the file, change one variable, test an error case, and explain the result without consulting the example. Complete the guided exercises, then implement the independent tasks and the mini-project. Only then use the mastery gate.

## 3. Environment and safe practice contract

In your terminal, verify that the Python interpreter is the one you intend to use:

```sh
python --version
python -c "import sys; print(sys.executable)"
```

On systems where `python` is unavailable, use `python3` or Windows `py -3.13` consistently instead. Use a supported Python 3.13 patch release. No pip installs, network connections, elevated privileges, or paid services are needed. These examples also use long-established APIs, but do not assume other versions or platforms have been verified in your environment.

Create a learner-owned scratch folder outside the canonical curriculum tree; save each Python demonstration there as a separate temporary script (e.g. `demo01.py`), then run `python demo01.py`. All numbered demonstrations below are standalone. Do not paste different examples into the same script unless intentionally combining them. The temporary directory is created by Python; you don't need to manually make any data files. It is removed on ordinary context exit, after file handles close. Unexpected process termination or cleanup failure can leave residue; use only synthetic data and inspect leftover scratch resources before authorized removal. Never point examples at existing documents, home folders, project data, secrets, or user-supplied paths. No real log files, customer records or model weights. Use fixed filenames and exclusive creation for new output. The only intentional truncation example overwrites a file created moments earlier in a private temporary directory.

Use tiny, known fixtures: at most 1 KiB of UTF-8 input per independent exercise (a lesson-specific design limit), unless otherwise specified. In examples this is a trusted-fixture precondition, not a measured or enforced byte limit. Do not use these examples unchanged on unknown-size input. Later lessons enforce byte and record limits. Don't benchmark huge files or fill storage to simulate failures. Keep a learning evidence record outside the curriculum tree.

Minimal scaffolding introduced here:

- `from pathlib import Path`: lets you express a filesystem location; `Path(folder) / 'notes.txt'` joins a directory with a filename using the OS conventions.
- `from tempfile import TemporaryDirectory`: supplies a temporary directory with scoped cleanup. The `folder` variable is its path string; the nested file context must finish before the directory context exits.
- `repr(value)` helps you see invisible characters such as `\n`, an empty string, or spaces. `print()` normally adds a newline of its own.

All example outputs below are **expected outputs** you should compare against your actual run. No learner mastery is implied by reading them.

## 4. Fundamentals: what a text file is

### 4.1 Volatile state versus file-based persistence

A string variable exists in a program's memory. A filesystem stores named data and metadata independently of that variable. A regular file is logically a sequence of bytes. A text file is a file interpreted according to a text encoding. A `.txt` extension is a naming convention, not proof of encoding or content.

Imagine a script collecting three synthetic job statuses. If it only prints them, it produces console output. If it writes them into a file, another process can open the file later (subject to successful writes, permissions, filesystem availability and retention). Persistence does not mean data is indestructible, or that every write has reached nonvolatile hardware immediately.

| Term | Meaning |
|---|---|
| Path | Name/location used to identify a file or directory. Not the contents and not an open handle. |
| File object / stream | Python object used to perform I/O operations; carries access capabilities, state and usually buffering. |
| File descriptor | OS-facing identifier for an open resource, exposed as an integer by `fileno()` for ordinary disk files. Not the file itself. |
| Mode | Requested capabilities and creation/truncation policy when opening. |
| Encoding | Rules for converting Unicode text to bytes and back. |
| File position | Logical location from which the next operation proceeds. Text positions are not arbitrary byte indices. |
| EOF | End of file; no more data available at the current position in these stable fixtures. |
| Buffer | Temporary memory used to batch input/output or hold data awaiting processing. |
| Flush | Push buffered output toward the underlying stream; not a crash-durability promise. |
| Side effect | An externally visible state change, such as file creation, truncation or writing. |

### 4.2 Text and bytes

Python text uses `str`; storage uses bytes. For example, `A` in UTF-8 is one byte (`41` in hexadecimal); `é` is two (`c3 a9`). `é\n` contains two Unicode code points and occupies three bytes in UTF-8 when LF is written unchanged. The number of user-perceived characters is a different concept, covered later in Module 15.

```text
Write: Python str → encode (UTF-8) → bytes → filesystem
Read:  filesystem → bytes → decode (UTF-8) → Python str
```

Text mode performs encoding/decoding and may translate line endings. Binary mode transfers bytes without those transformations. Use explicit `encoding='utf-8'` for our UTF-8 contract. It is not a universal guess for every existing file. If you cannot establish an input's encoding, do not silently drop invalid bytes. Strict decoding is the default; investigate a mismatch. With `newline=None` (default), text reads recognize LF, CRLF and CR and return `\n`; writes translate `\n` to the platform default. With `newline='\n'`, output LF is preserved. Our synthetic examples use this for reproducible writes. See lesson 05 for the complete newline policy.

## 5. Opening files and choosing modes

For this lesson, the working subset of the built-in API is:

```text
open(file, mode='r', buffering=-1, encoding=None,
     errors=None, newline=None, closefd=True, opener=None)
```

`file` may be a path string or path-like object. A relative path is interpreted from the current working directory, not automatically the directory containing your script. `mode` defines the access contract; `buffering=-1` selects normal buffering; `encoding` specifies the text codec; `errors` selects the codec error policy; `newline` controls line-ending behavior. The last two parameters are advanced handle/opening controls and not needed here. `open()` returns a file object, not the text. Ordinary text files expose attributes such as `f.name`, `f.mode`, `f.encoding` and `f.closed`, and capability checks such as `f.readable()`, `f.writable()` and `f.seekable()`. These describe the open stream, not permission to access a future path. Invalid modes raise `ValueError`; OS failures opening the path typically raise `OSError` or a more specific subclass. Encoding problems can occur during read/write rather than open.

| Mode | Read? | Write? | If missing | If already exists |
|---|---|---|---|---|
| `r` (or `rt`) | Yes | No | Fails | Preserves contents, begins at start |
| `w` | No | Yes | Creates | Truncates on successful open, even before writing |
| `a` | No | Yes | Creates | Preserves existing contents; new writes append |
| `x` | No | Yes | Creates exclusively | Fails with `FileExistsError` |
| `r+` | Yes | Yes | Fails | No initial truncation; in-place writes can overwrite data |
| `w+` | Yes | Yes | Creates | Truncates |
| `a+` | Yes | Yes | Creates | Append writes; explicitly rewind before reading |
| `x+` | Yes | Yes | Creates exclusively | Fails |

Text mode (`t`) is the default. Binary mode (`b`) uses bytes and must not be combined with a text encoding. The `+` modifier allows both reading and writing; it does not mean append. For example, `r+` can replace existing bytes rather than insert new characters; it does not automatically truncate the remaining suffix. Do not use it as a general variable-length text editor. Avoid update modes in initial projects: switching between read/write positions and buffered text state introduces complexity. An append mode does not guarantee that multiple writers' logical records never interleave. Do not use seek to turn an append stream into a portable in-place editor.

**Decision rule:** read existing input with `r`; create a new report with `x`; append only when the format and recovery policy explicitly permit it; use `w` only if replacing/truncating that exact file is intentional and authorized. Prefer a separate output file to editing your source. Opening in `w` before validation can destroy valid data even if later code raises.

### Demonstration 1 — Create, read twice, append, reject duplicate

Predict each value and whether a file is created before running.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'notes.txt'
    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        count = f.write('hello\n')
    print('written:', count)
    print('closed:', f.closed)

    for _ in range(2):
        with open(path, 'r', encoding='utf-8') as f:
            print('read:', repr(f.read()))

    with open(path, 'a', encoding='utf-8', newline='\n') as f:
        f.write('world\n')

    try:
        with open(path, 'x', encoding='utf-8') as f:
            f.write('unexpected\n')
    except FileExistsError:
        print('duplicate refused')

    with open(path, 'r', encoding='utf-8') as f:
        print('final:', repr(f.read()))
```

Expected output:

```text
written: 6
closed: True
read: 'hello\n'
read: 'hello\n'
duplicate refused
final: 'hello\nworld\n'
```

Trace: `x` creates the file, `write` accepts six characters, exiting `with` closes the stream. Each new `r` open starts at the beginning, unlike reading twice on the same handle. The `a` open adds six characters, preserving the first line. The second `x` fails during acquisition: its body never executes and the existing file remains intact. Reading the final content is a more meaningful test than merely observing an exception message.

### Demonstration 2 — Why `w` is destructive even without writing

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'disposable.txt'
    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        f.write('original\n')
    with open(path, 'w', encoding='utf-8'):
        pass
    with open(path, 'r', encoding='utf-8') as f:
        print(repr(f.read()))
```

Expected output:

```text
''
```

Here the file exists but is empty. The truncation occurred at `open`, not `write`. This is a controlled failure demonstration, not a recommendation for existing files. Replacing `w` with `x` refuses the existing destination; replacing it with `a` leaves the content unchanged if no writes occur.

## 6. Reading methods, line boundaries and file position

| Operation | Result and behavior | Use when |
|---|---|---|
| `f.read()` | String containing remaining decoded text, up to EOF | Small, known-size input |
| `f.read(n)` | Up to `n` text characters, from current position; `0` returns empty text | Small bounded character request (not a byte cap) |
| `f.readline()` | Next line including its terminator if present, or empty string at EOF | One line at a time |
| `f.readline(n)` | At most `n` characters, possibly only part of a line | Bounded character reads; handle fragments deliberately |
| `f.readlines()` | List of remaining lines, retaining their terminators if present | Small known fixture when a list is genuinely needed |
| `for line in f:` | Successive decoded lines from the current position | Sequential work without retaining every line |
| `f.tell()` | A text position token usable with `seek` | Save/restore a position on the same suitable stream |
| `f.seek(0)` | Repositions a seekable file to its beginning | Re-read the file without reopening |

A physical final line may have no terminating newline. A blank line represented by `\n` is not EOF. `read(0)` also returns `''` without proving EOF. Using `.strip()` indiscriminately changes leading and trailing whitespace; if you only want to remove the normalized newline, use `.removesuffix('\n')`. A trailing newline separates/terminates a line; it does not by itself add another blank line. The text stream position is advanced by operations; reading a file twice on the same handle does not automatically rewind it.

### Demonstration 3 — Trace cursor and EOF

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'sample.txt'
    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        f.write('AB\n\nCD')
    with open(path, 'r', encoding='utf-8') as f:
        print(repr(f.read(1)))
        saved = f.tell()
        print(repr(f.readline()))
        print(repr(f.readline()))
        print(repr(f.readline()))
        print(repr(f.readline()))
        f.seek(saved)
        print(repr(f.read()))
        print(repr(f.read()))
        f.seek(0)
        print(f.readlines())
        f.seek(0)
        for number, line in enumerate(f, start=1):
            print(number, repr(line.removesuffix('\n')))
```

Expected output:

```text
'A'
'B\n'
'\n'
'CD'
''
'B\n\nCD'
''
['AB\n', '\n', 'CD']
1 'AB'
2 ''
3 'CD'
```

Dry run (logical character boundaries, not the numeric values of `tell()`):

| Operation | Returned | Logical next unread text |
|---|---|---|
| `read(1)` | `A` | `B\n\nCD` |
| `tell()` | saved token | unchanged |
| `readline()` | `B\n` | `\nCD` |
| `readline()` | `\n` | `CD` |
| `readline()` | `CD` | empty |
| `readline()` | empty | empty |
| `seek(saved)` | position token | `B\n\nCD` |
| `read()` | remaining text | empty |
| `seek(0)` | start token | `AB\n\nCD` |

`TextIOWrapper` may read ahead from the underlying byte stream. Its position token may encode information needed to reconstruct decoder/newline state; do not calculate text offsets by adding byte counts or by adding `len()` to `tell()`. For portable text seeking, use `seek(0)` or restore a previously returned token; `seek(0, 2)` seeks to end, and `seek(0, 1)` leaves the current position unchanged. Arbitrary nonzero relative seeks are unsupported. In CPython, `tell()` may be disabled during certain iterator-driven reads; prefer explicit read methods when saving positions, not assumptions about iteration internals.

## 7. Writing methods and output contracts

`f.write(text)` writes a string and returns the number of characters accepted by the text stream, not bytes durably stored. It does not automatically add a newline. `f.writelines(iterable_of_strings)` writes successive strings with no automatic separator and returns `None`. `print(value, file=f)` converts the value to a display string and adds its usual end separator, normally `\n`; use `write()` when exact formatting matters. `flush()` requests buffered data to be sent onward, returning `None` on success. `close()` flushes and releases ordinary file resources. Do not treat a return count as proof that a later flush or close cannot fail.

### Demonstration 4 — Character count, line separators and Unicode

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'report.txt'
    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        print('count:', f.write('é\n'))
        print('writelines:', f.writelines(['first', 'second\n']))
        print('third', file=f)
        f.flush()
    with open(path, 'r', encoding='utf-8') as f:
        text = f.read()
        print(repr(text))
        print('characters:', len(text))
        print('UTF-8 bytes:', len(text.encode('utf-8')))
```

Expected output:

```text
count: 2
writelines: None
'é\nfirstsecond\nthird\n'
characters: 20
UTF-8 bytes: 21
```

`first` and `second` become adjacent because `writelines` adds no delimiter. `é\n` is two code points; the other eighteen are ASCII. The UTF-8 representation requires one extra byte. We explicitly wrote LF so encoding this decoded text reconstructs the fixture's bytes. In general newline translation or a BOM can change that relationship; do not infer byte size from decoded length.

**Append boundary:** if existing content ends with `last` (no `\n`), appending `next\n` produces `lastnext\n`. For our line-oriented format, the writer must ensure existing records are terminated or reject input with an incomplete final record, according to the contract. Append is not a repair mechanism or a database transaction.

## 8. How ordinary text I/O works internally

For ordinary `open(path, 'r'/'w'/...)` on CPython, the typical implementation is a text wrapper over buffered binary I/O and a raw file stream. This is a mental model of the common implementation, not a guarantee of exact object layout or the number of OS calls in every Python implementation.

```text
Python code (str)
       ↕ read / write / readline
TextIOWrapper (encoding, decoding, newline translation)
       ↕ encoded bytes
BufferedReader / BufferedWriter / BufferedRandom (as appropriate)
       ↕ raw I/O
FileIO (OS descriptor)
       ↕ system calls
OS filesystem / caches
       ↕ storage device or other backing store
```

Opening asks the OS for access, applies the selected creation policy and builds a stream. Writing may initially leave data in Python buffers; the OS may cache data after Python sends it. Reading can prefetch multiple bytes at a time and decode only what is needed for the requested logical operation. Buffering reduces frequent small system calls, but requires memory and can delay visibility of writes. Exact buffer sizes are implementation/device dependent; do not rely on a guessed number. `buffering=1` requests line buffering for text writes (newline or carriage return triggers flush); `buffering=0` is only permitted in binary mode. The default is normally appropriate for file-processing tools.

### 8.1 Lifetime and durability are different

```text
open → acquired → use → exit with → flush/close attempt → released on successful close
         │                 ↑
         └ ordinary error ┘
open fails → no entered file context; no usable handle acquired by caller
```

`with` guarantees that the exit protocol is invoked after successful entry, including ordinary Python exceptions; it cannot promise cleanup after a forced process kill, power loss or a failing close operation. Closing the file does not erase it or roll back writes. A successful context exit normally flushes Python's buffers and closes the handle; the OS or device may still cache data. For a stronger persistence request on ordinary files, the usual ordering is `flush()` followed by `os.fsync(f.fileno())` before close. This is awareness only: even that does not make an entire multi-step operation crash-atomic, or guarantee new directory entries survive on every filesystem and device. A durable publication protocol is a separate engineering concern. Never claim a successful write is a completed transaction.

### Demonstration 5 — Observe ordinary success and exception cleanup

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'resource.txt'
    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        f.write('fixture\n')
    print('write closed:', f.closed)

    try:
        with open(path, 'r', encoding='utf-8') as reader:
            print('inside closed:', reader.closed)
            raise RuntimeError('synthetic processing failure')
    except RuntimeError:
        print('failure propagated')
    print('after closed:', reader.closed)
    try:
        reader.read()
    except ValueError:
        print('closed read refused')
```

Expected output:

```text
write closed: True
inside closed: False
failure propagated
after closed: True
closed read refused
```

In contrast, manually acquiring a file requires reliable release (`try/finally` after successful `open`). The `with` form is shorter and localizes ownership. If you return a string read inside `with`, that string remains usable; if you return the file object and try reading it after `with`, it is closed. Do not rely on garbage collection for prompt release. An application boundary should report close failures rather than announce success prematurely. A read-only function should never secretly create a missing input.

## 9. Failure handling, validation and safety

| Failure / symptom | Likely exception | Engineering response |
|---|---|---|
| Missing input or parent directory | `FileNotFoundError` | Check intended location; don't auto-create a missing required input. |
| Inadequate permissions, sharing restrictions | `PermissionError` or other OS error | Request authorized access or choose an approved location, never elevate just to pass a lab. |
| Existing exclusive output | `FileExistsError` | Refuse; choose a different authorized output name. |
| Directory where a regular file was expected | `IsADirectoryError` or platform-dependent `OSError` | Check the contract and path; don't recursively process it. |
| Invalid mode or use after close | `ValueError` | Fix the code/lifetime; don't retry blindly. |
| Write to read-only handle, read from write-only handle | `io.UnsupportedOperation` | Choose correct capabilities; correct code. |
| Unexpected encoding bytes | `UnicodeDecodeError` | Investigate source format; don't use `errors='ignore'` as a default. |
| String not representable by selected codec | `UnicodeEncodeError` | Correct the output encoding contract. |
| Disk full, device/I/O failure during write, flush or close | `OSError` | Treat output as incomplete; stop and investigate. |

Specific exceptions precede `OSError` in handlers because they are subclasses. Decode errors are not `OSError`; they need a separate policy. Do not routinely catch every `Exception` and continue, or substitute empty text on an I/O failure. Retrying append blindly after a failed write may duplicate records. Handle expected errors only where there is enough context to decide; otherwise propagate to the caller. Avoid raw paths/contents in external diagnostic messages when they may be private.

### Demonstration 6 — Missing input, duplicate protection and wrong capabilities

```python
from io import UnsupportedOperation
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'input.txt'
    try:
        with open(path, 'r', encoding='utf-8') as f:
            f.read()
    except FileNotFoundError:
        print('required input missing')

    with open(path, 'x', encoding='utf-8', newline='\n') as f:
        f.write('data\n')
    with open(path, 'r', encoding='utf-8') as f:
        try:
            f.write('not allowed')
        except UnsupportedOperation:
            print('wrong mode refused')
    try:
        with open(path, 'x', encoding='utf-8') as f:
            f.write('overwrite')
    except FileExistsError:
        print('existing file preserved')
    with open(path, 'r', encoding='utf-8') as f:
        print(repr(f.read()))
```

Expected output:

```text
required input missing
wrong mode refused
existing file preserved
'data\n'
```

For permission errors, the correct behavior is to report a denied operation or propagate the original error. Permission behavior depends on OS, filesystem ACLs, process identity and sharing. Do not modify real permissions or run as administrator. For portable practice, the following simulation explicitly tests classification only, not operating-system enforcement.

### Demonstration 7 — Simulate permission denial safely

```python
def describe_file_failure(error):
    if isinstance(error, FileNotFoundError):
        return 'required input missing'
    if isinstance(error, PermissionError):
        return 'access denied; use an authorized location'
    if isinstance(error, FileExistsError):
        return 'output already exists'
    if isinstance(error, OSError):
        return 'filesystem operation failed'
    raise error

try:
    raise PermissionError('synthetic permission denial')
except OSError as error:
    print(describe_file_failure(error))
```

Expected output (simulated denial):

```text
access denied; use an authorized location
```

This helper returns a diagnostic classification, not successful data. In actual programs, ensure the caller still treats the operation as failed. Do not print success from an exception handler. A genuine OS permission test is optional only in an instructor-provided, nonprivileged disposable sandbox; don't change account privileges to reproduce it.

### 9.1 Safe output-file policy

1. Know which directory you own and what outputs are authorized. Use fixed names in today's private scratch directory.
2. Read and validate the complete small input before creating an output. Transform in memory first when the known fixture is tiny.
3. Use `x` for a new output: it combines the existing-target check and exclusive creation. An earlier `exists()` check is not equivalent; another process could create the path between check and open.
4. Verify the expected output and source preservation. If creation succeeds but a write/flush/close fails, the destination may be incomplete. Mark it unusable, do not report success, and follow an authorized cleanup/retry policy; do not automatically delete an arbitrary path.
5. If a later requirement authorizes replacement, stage and validate output, then use a deliberate publication strategy (lesson 12). Atomic visibility and crash durability are separate. `x` prevents clobbering an existing target; it does not make the newly created file appear all at once, or defend against every unsafe directory/symlink condition. Do not accept filenames from untrusted users yet.

Security is also about resource and privacy limits. Even a text file can contain huge lines, confidential data or malicious instructions. Treat its contents as data, not Python code or agent instructions. Do not use `eval`, execute text as shell commands, or copy raw sensitive text into logs. These examples are ordinary local files in private directories, not hardened access to adversarial filesystems.

## 10. Guided engineering example — Synthetic status report

**Objective:** combine safe I/O, explicit validation, and a pure transformation. This is a small learning slice of log inspection, not a full CLI. Given a stable trusted UTF-8 input of up to 1 KiB with one status per line, permit only `OK` or `FAIL`. The final line may lack LF; a blank or space-padded status is invalid. An empty file is valid and produces zero counts. Reject invalid records before creating output. Use a distinct fixed destination in the private scratch directory. No replacement permitted. Do not catch and suppress failure inside the processing function.

Architecture:

```text
read (I/O) → validate/count (pure function) → format (str) → create output (I/O)
                  invalid → raise ValueError, do not create output
```

### Demonstration 8 — Implement and inspect the report

```python
def summarize_statuses(text):
    ok = 0
    failed = 0
    # Input has normalized LF line endings (as returned by open).
    lines = text.split('\n') if text else []
    if lines and lines[-1] == '':
        lines.pop()
    for number, line in enumerate(lines, start=1):
        if line == 'OK':
            ok += 1
        elif line == 'FAIL':
            failed += 1
        else:
            raise ValueError(f'invalid status at line {number}')
    return f'total={ok + failed}\nok={ok}\nfail={failed}\n'


def create_report(source, destination):
    # Contract: small stable fixture, authorized distinct fixed paths.
    with open(source, 'r', encoding='utf-8') as f:
        text = f.read()
    report = summarize_statuses(text)
    with open(destination, 'x', encoding='utf-8', newline='\n') as f:
        f.write(report)


if __name__ == '__main__':
    from pathlib import Path
    from tempfile import TemporaryDirectory

    with TemporaryDirectory() as folder:
        source = Path(folder) / 'statuses.txt'
        destination = Path(folder) / 'report.txt'
        with open(source, 'x', encoding='utf-8', newline='\n') as f:
            f.write('OK\nFAIL\nOK')
        create_report(source, destination)
        with open(destination, 'r', encoding='utf-8') as f:
            print(f.read(), end='')
        with open(source, 'r', encoding='utf-8') as f:
            print('source:', repr(f.read()))
```

Expected output:

```text
total=3
ok=2
fail=1
source: 'OK\nFAIL\nOK'
```

The `if __name__ == '__main__'` guard runs the example when the script is executed directly; importing it for a test does not execute the example. Module 08 covers the mechanism in detail. Save this demonstration as `status_report.py` in your learner scratch directory for the next demonstration only. The pure function has no file-system side effects. Splitting only on LF respects the lesson's line framing; `splitlines()` recognizes additional Unicode separators, which would change this particular contract. Removing exactly one terminal empty split item avoids treating a single final LF as an extra record, while an actual blank line is rejected. The count invariant after each valid status is `ok + failed == processed_valid_lines`. A failure before output means no new report exists. A write failure after exclusive creation can leave a partial report: this is deliberately not a transactional writer.

Trace the input `OK\nFAIL\nOK`:

| Line | Value | ok | failed | Total |
|---:|---|---:|---:|---:|
| 0 | initialization | 0 | 0 | 0 |
| 1 | OK | 1 | 0 | 1 |
| 2 | FAIL | 1 | 1 | 2 |
| 3 | OK | 2 | 1 | 3 |

### Demonstration 9 — Verify contracts rather than appearances

Save as `test_status_report.py` beside `status_report.py` in scratch. The test script uses the standard library `unittest`: `assertEqual` compares observed/expected values, `assertRaises` expects a specific failure, and `assertFalse` checks a condition. These are testing methods, not production input validation. Detailed test design belongs to Module 09. Run `python -m unittest -v test_status_report` from that folder.

```python
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from status_report import create_report, summarize_statuses


class StatusReportTests(unittest.TestCase):
    def test_empty(self):
        self.assertEqual(summarize_statuses(''), 'total=0\nok=0\nfail=0\n')

    def test_normal_and_unterminated_final_line(self):
        expected = 'total=3\nok=2\nfail=1\n'
        self.assertEqual(summarize_statuses('OK\nFAIL\nOK'), expected)
        self.assertEqual(summarize_statuses('OK\nFAIL\nOK\n'), expected)

    def test_invalid_statuses(self):
        for text in ('\n', 'OK\n\n', 'OK\nUNKNOWN', ' OK', 'OK\u2028FAIL'):
            with self.subTest(text=text):
                with self.assertRaises(ValueError):
                    summarize_statuses(text)

    def test_success_and_no_clobber(self):
        with TemporaryDirectory() as folder:
            source = Path(folder) / 'input.txt'
            output = Path(folder) / 'output.txt'
            original = 'OK\nFAIL\n'
            with open(source, 'x', encoding='utf-8', newline='\n') as f:
                f.write(original)
            create_report(source, output)
            expected = 'total=2\nok=1\nfail=1\n'
            with open(output, 'r', encoding='utf-8') as f:
                self.assertEqual(f.read(), expected)
            with self.assertRaises(FileExistsError):
                create_report(source, output)
            with open(output, 'r', encoding='utf-8') as f:
                self.assertEqual(f.read(), expected)
            with open(source, 'r', encoding='utf-8') as f:
                self.assertEqual(f.read(), original)

    def test_invalid_no_output(self):
        with TemporaryDirectory() as folder:
            source = Path(folder) / 'input.txt'
            output = Path(folder) / 'output.txt'
            with open(source, 'x', encoding='utf-8', newline='\n') as f:
                f.write('OK\nBAD\n')
            with self.assertRaises(ValueError):
                create_report(source, output)
            self.assertFalse(output.exists())

    def test_missing_no_output(self):
        with TemporaryDirectory() as folder:
            source = Path(folder) / 'missing.txt'
            output = Path(folder) / 'output.txt'
            with self.assertRaises(FileNotFoundError):
                create_report(source, output)
            self.assertFalse(output.exists())


if __name__ == '__main__':
    unittest.main()
```

Expected result: six test methods pass (`Ran 6 tests`, `OK`; elapsed time varies). Run the tests again with `python -O -m unittest -v test_status_report` if you want to verify that application validation does not depend on optimized-away assertions. The invalid cases include a Unicode line separator to defend the framing contract. The test of preservation reads the contents after the rejected second run. The fixture uses LF and UTF-8; actual byte-preservation evidence is stronger than comparing normalized strings. Try an independent byte-preservation check using `Path.read_bytes()` as an inspection helper (preview of binary I/O). The production function doesn't use `exists()` to authorize creation; the test uses it only to observe a postcondition in a private sandbox.

## 11. Complexity, design decisions and trade-offs

Let `N` be the decoded character count, `B` the encoded byte count, `L` the number of lines, and `M` the longest line length in characters. Assume a stable ordinary file, fixed UTF-8 codec, a fixed number of counters and constant-size output fields apart from decimal counter representations. The time to read/decode all input scales with `B + N`; actual I/O latency depends on storage, caching and OS. The following estimates describe algorithmic work and retained data, not measured RAM or throughput.

| Strategy | Work to traverse entire file | Additional retained input data | Trade-off |
|---|---|---|---|
| `read()` | O(B + N) | O(N), plus I/O buffers | Simple for known small input. |
| `readlines()` | O(B + N + L) | O(N + L) plus buffers/list overhead | Useful for indexing lines; costly for many records. |
| `for line in f` with fixed counters | O(B + N + L) | O(M) plus buffers and counter storage | Avoids retaining full file, but a giant line or unbounded accumulator can still consume memory. |
| Read whole file then `split` | O(B + N + L) | O(N + L) in addition to implementation overhead | Easy to validate before writing; restricted to small fixtures. |

For intuition, a million ASCII characters are one million encoded bytes with UTF-8, but the Python string, list elements and buffers can consume more RAM than the byte size. Text `read(n)` caps characters returned, not underlying bytes or all read-ahead. Do not claim constant memory if storing every line in a list or accumulating unlimited unique keys. File open costs, flush latency, cache effects and allocation overhead are not captured by Big-O. Learn robust bounded streaming in lesson 10; profile actual programs in Module 21.

Architecture rules: separate path selection, reading, pure transformation, and output; make ownership explicit; validate before side effects when feasible. Choose plain files for tiny human-readable reports, fixtures and simple local interchange. Structured data formats are better for records with schemas. A database or transactional storage system is preferable when multiple writers, indexing, consistency and rollback are essential. Do not add framework dependencies to solve ordinary text I/O.

## 12. Troubleshooting and common misconceptions

Use the following debugging sequence: state the expected contract, reproduce with a tiny synthetic fixture, inspect the traceback's exception type and failing line, check interpreter and current working directory, inspect the actual mode/encoding and `repr` of input, make the smallest correction, then re-run normal and negative tests. Preserve the original fixture. Never use a real customer's file to reproduce a lesson bug.

| Mistake | Symptom | Correction |
|---|---|---|
| `open()` treated as a string | `TypeError` or wrong printed object | Call `read()` within the open context. |
| `w` used to read or to create a report safely | Data erased or unsupported operation | `r` for input; `x` for fresh output. |
| Read twice expecting the same content | Empty second read | Reopen or rewind explicitly. |
| Loop stops on `.strip()` rather than EOF | Blank lines prematurely stop processing | Check raw `line == ''` after `readline()`; treat blanks per policy. |
| `writelines` assumed to insert separators | Joined records | Supply explicit terminators. |
| `print(f.read())` assumed to preserve exact display | Extra newline | Use `print(..., end='')` or `repr`. |
| All whitespace stripped | Significant data lost | Remove only the specified terminator. |
| Implicit encoding | Works on one machine but not another | Choose encoding according to format. |
| `except OSError: pass` | Apparent success without output | Report or propagate failure. |
| Reading after close or relying on garbage collection | Resource error/leak | Work inside `with`; return materialized values. |
| `flush` treated as permanent storage | False durability guarantee | Separate buffering, synchronization and publication guarantees. |
| `x` treated as atomic complete report | Partial newly created file can remain | Treat failure output as incomplete; later publication protocol. |

## 13. Guided practical coding exercises

All exercises share section 3's tools, environment, synthetic fixture limits, private directory and cleanup policy. Use the exact expected results as test oracles. The separate scratch scripts are temporary learner artifacts, not additions to the curriculum tree.

### G1 — Mode selection and reproducibility (beginner)

**Purpose/prerequisite:** sections 5–7; practice creation, reading, append, and duplicate protection. **Problem/contract:** create `tasks.txt` with `task-a\n`, read it, append `task-b\n`, read twice using new handles, and refuse duplicate creation. Use only fixed filenames. **Expected result:** `task-a\ntask-b\n` (two lines). **Steps:** start from Demonstration 1; change only the fixture; predict outputs; run; deliberately request duplicate creation and compare content before and after. **Hints:** use `x` on the first write; use `a` for the explicit append; never use `w` to resolve an existing file. **Tests:** absent target, existing target, two opens, empty newly created file and missing required input. **Common bug:** writing no newline in the first call merges records. **Resource cost:** tiny input read entirely; close each handle before reuse. **Evidence/acceptance:** script, predictions, actual transcript, exact contents and proof that both handles closed; duplicate refusal and missing input remain distinct. **Outcome:** defend each mode independently.

### G2 — Trace position and preserve whitespace (intermediate)

**Purpose/prerequisite:** sections 6–7; understand newline and cursor behavior. **Input:** ` A \n\nB` as a literal with leading/trailing spaces and no final LF. **Requirements:** display raw `repr` for each `readline()`, distinguish the blank line from EOF, save the position after the first line, restore it and read the remaining text. Remove only LF for a display variant. **Expected:** first raw line `' A \n'`, second `'\n'`, third `'B'`, fourth `''`; restored remaining text `'\nB'`; first display text `' A '`. **Steps:** adapt Demonstration 3; write a trace table first; compare `strip()` with `removesuffix` to identify the difference. **Tests:** empty file, terminal newline, final line without terminator. **Hint:** don't compute a `tell()` token from a string length. **Resource/safety:** same fixture limits; no real files. **Evidence/acceptance:** trace table and actual outputs, whitespace preserved, EOF detected without hiding blanks. **Outcome:** explain why separate opens, rewind and saved positions differ.

### G3 — Diagnose and verify resource cleanup (intermediate)

**Purpose/prerequisite:** Module 06 and sections 8–9. **Problem:** adapt Demonstration 5 to inject a `ValueError` in the reader context; catch it outside, observe `closed`, then independently test a missing input. **Expected:** exception reaches the handler; the acquired reader is closed; missing open fails before entering its block. **Steps:** trace ownership; inject the failure; change only exception type; confirm the appropriate handler; run success variant. **Hint:** a variable assigned only inside a failing `open` may never be bound; don't inspect a nonexistent handle. **Tests:** successful close, ordinary exception close, missing file, closed read. **Safety:** simulated failures only; do not force process termination or provoke disk exhaustion. **Resource cost:** constant number of open handles. **Evidence/acceptance:** actual `closed` states, exception type and explanation of why cleanup is not rollback. **Outcome:** predict lifetime rather than rely on automatic cleanup myths.

## 14. Independent programming exercises (no solutions supplied)

Attempt without AI or copying the demonstrations verbatim. Use the shared environment and safety contract in section 3. Write a test plan before coding; use explicit validation instead of `assert` for input contracts. The examples here are fixtures and expected outcomes, not a solution.

### I1 — No-clobber text copier (beginner → intermediate)

**Objective:** reproduce small text accurately and protect the original. **Prerequisites:** sections 5–9. **Problem:** implement `copy_text(source, destination)` for two fixed authorized scratch paths. Input is trusted UTF-8 with LF line endings, no BOM, at most 1 KiB; preserve spaces, blank lines and absence/presence of the final LF. Return the number of characters in the copied text on success only. A missing source must fail without creating output. Existing destination must fail unchanged. No user-provided paths or replacements. **Fixture:** `'  alpha\n\nbeta'` → identical output and return `13`. Empty input → empty output and return `0`. **Decomposition:** identify acquisition, reading, creation, writing, release and verification. **Hints (open only as needed):** (1) choose different modes for source/destination; (2) read before attempting output creation; (3) don't strip content. **Tests:** normal, empty, unterminated, multilingual, missing source, duplicate target; verify exact UTF-8 bytes using read-only inspection. **Debugging:** check `repr` and `len` if whitespace changed; check failure type and source content if duplicate output succeeds. **Complexity:** O(B + N) time, O(N) retained input; fixed small fixtures. **Failure policy:** propagate write/close errors, don't report success or retry blindly; acknowledge possible partial output. **Deliverables/acceptance:** function, scratch fixture setup, test cases with actual observations, source preserved byte-for-byte, output exact, no overwrite, cleanup and explanation. **Outcome:** independent I/O contract implementation.

### I2 — Safe append to a line-based job journal (intermediate)

**Objective:** reason about append semantics and incomplete final records. **Prerequisites:** sections 5–9. **Problem:** implement a function taking a fixed authorized existing journal path and a status string. The existing trusted, stable journal contains zero or more LF-terminated lines of `OK` or `FAIL` (max 1 KiB). Reject missing file, malformed existing status or missing final LF on nonempty input; reject any incoming status other than exactly `OK` or `FAIL` before opening for append. A valid operation adds one LF-terminated record. Single process, no concurrent modifications. Return no value on success, raise on failure. **Example:** `'OK\n'` + `'FAIL'` → `'OK\nFAIL\n'`; `''` + `'OK'` → `'OK\n'`; `'OK'` + `'FAIL'` → reject, existing content unchanged. **Decomposition:** validate incoming value and existing format, then perform the chosen append. **Hints:** (1) `a` creates missing files, so first read required input; (2) a newline is part of the record contract; (3) check the last character only after handling the empty case. The private stable directory assumption matters: read-then-append isn't race-free. **Tests:** valid, empty, invalid incoming, malformed existing, missing newline, missing source and exact resulting bytes. **Common bug:** accepting `OK\nFAIL` as one incoming status, or retrying after an uncertain write. **Complexity/safety:** full read of tiny fixture; no concurrent writers, no production log; use scoped handles. **Evidence/acceptance:** tests show exactly one new line and all validation failures preserve input; discuss partial append after write failure. **Outcome:** defend append policy rather than treating append as universally safe.

### I3 — Debug a dangerous report writer (intermediate)

**Objective:** diagnose a code review failure before execution. **Prerequisites:** sections 5–10. The following is intentionally flawed pseudocode; do not run or translate it directly:

```text
open input with mode w
read from input
open output with mode w
write stripped text
catch every error and print success
return the open input handle
```

**Task/contract:** design a safe replacement that reads a small UTF-8 LF source and creates an exclusive uppercase text output while preserving whitespace/newline structure. Keep source bytes unchanged, reject existing output and missing input, return a character count only on success. **Fixture:** `' ab\n'` → `' AB\n'`, return 4. Empty fixture → empty output. For Unicode, uppercase can expand characters (`'ß'` → `'SS'`), so count transformed text, not original text. **Hints:** (1) find side effects that occur before processing; (2) separate pure transform from I/O; (3) test source preservation and negative cases. **Tests:** empty, whitespace, multilingual expansion, missing input, duplicate destination, ordinary failure during processing. **Debugging:** trace handles, mode permissions and when the result becomes externally visible; don't weaken tests to make implementation pass. **Resource cost:** full small file read and transformed allocation, O(B + N + output size). **Evidence/acceptance:** written defect analysis, independently implemented function, tests with actual results, safe paths, no false success, no returned closed file. **Outcome:** review and defend changes without AI.

## 15. Integrated mini-project — Plain-text report from synthetic job events

This exercise integrates the lesson; it does not replace or add a canonical project file. Do not begin the later CSV-to-JSON CLI project until the structured-data and CLI prerequisites are covered.

**Difficulty:** intermediate; **tools:** Python 3.13 standard library, terminal, private temporary folder. **Purpose:** build a tiny batch report with separated I/O and business logic. **Input contract:** at most 1 KiB trusted synthetic UTF-8 with LF line endings, no BOM; exactly `PASS`, `WARN`, or `FAIL` per line; final LF optional; zero lines allowed; blank and space-padded lines invalid. Stable, distinct fixed source and output paths. No real telemetry. **Output contract:** new UTF-8 LF text file with exactly these four fields in this order, final LF required:

```text
total=4
pass=2
warn=1
fail=1
```

The corresponding input is `PASS\nWARN\nPASS\nFAIL` (no final LF). Reject invalid input with the one-based line number (no raw record value). Require `total == pass + warn + fail` for valid input. Empty input yields four zero fields. Missing source and invalid data are fatal and must not create destination; duplicate output must fail and preserve both files. Write/flush/close failures must propagate; a newly created incomplete output is unusable, not committed. The lesson does not require crash-atomic publication or recovery after process kill.

**Implementation milestones:** write the acceptance table; design a pure summary function; read a fixture using context-managed `r`; validate and format; create output using `x`; verify exact content and source bytes; add tests and independently explain failure policy. Start with known-answer examples, then a different unseen sequence you prepare before coding. Hints: a dictionary or separate counters are sufficient; a trailing separator differs from a blank record; only publish after validation. Do not add CLI options, external dependencies or JSON. Use section 10 as an API reference, not a solution to copy.

| Scenario | Expected behavior |
|---|---|
| Four records above, with/without final LF | Exact output shown |
| Empty source | All fields zero |
| `PASS\n\nFAIL` | Invalid line 2; no output |
| `WARN\nBAD` | Invalid line 2; no output |
| ` PASS` | Invalid line 1; no output |
| Missing source | FileNotFoundError; no output |
| Existing report with sentinel text | FileExistsError; unchanged sentinel and source |
| Injected ordinary transformation failure before creating output | Propagates; no output; acquired input handle released |

**Evidence:** scratch script/test commands, interpreter version, fixture contents, predicted/actual output, negative cases, bytes preservation, cleanup and a short design note explaining why `x` and validation-before-output were chosen. The input limit is a fixture-selection precondition; do not claim an enforced production-size limit. Resource estimate: O(B + N + L) traversal if splitting, O(N + L) retained input; fixed counters plus formatting. Do not create huge files. To demonstrate independence, solve the requirements from scratch after closing this lesson, then explain and modify it without AI (e.g. introduce a fourth accepted status with an updated contract and tests). Acceptance requires all scenarios, no silent data loss, no weakened tests, and a successful ordinary resource lifetime demonstration. No solution is provided before your attempt.

## 16. Industry transfer

| Engineering domain | Application of this lesson | Additional work needed beyond it |
|---|---|---|
| Software/backend | Import a configuration fixture, export a human-readable report | Format schema, access controls, concurrency, transactional policy |
| Data engineering | Read source records and produce a new cleaned artifact | CSV/JSON parsing, framing, bounded processing, orchestration |
| DevOps/SRE | Investigate synthetic logs and write summaries | Rotation, logging, observability, failure reconciliation |
| ML/MLOps | Write experiment summaries, read labels or dataset manifests | Data validation, artifact versioning, reproducible pipelines |
| GenAI/agents | Read approved prompt templates and save evaluation results | Untrusted content isolation, authorization, redaction, structured formats |
| AI infrastructure | Read synthetic job traces, persist cost/count summaries | Scalable metrics, distributed storage, reliable ingestion |

The stage's expense ledger, log investigation and data-quality pipeline will reuse these contracts; streaming-log processing will extend the memory model. Inventory, risk review and reusable validation will benefit from separating file effects from domain rules. Later modules own advanced tooling, not this lesson. File I/O alone does not make an application production-ready.

## 17. Knowledge assessment — answer independently

1. What are the differences among a path, file object, file descriptor and file contents?
2. Why can a file be empty after opening with `w` and performing no write?
3. Why does `x` protect an existing target better than `exists()` followed by `w`?
4. What is the difference between missing input, empty file and EOF on a nonempty file?
5. What happens on the second `read()` of the same stream? How can you reread?
6. Predict the result of writing `'A'` then `writelines(['B', 'C\n'])` to a fresh file. Explain.
7. Why can `write('é')` return 1 while UTF-8 stores two bytes?
8. Why isn't a text `tell()` value a general byte offset?
9. What does `with` guarantee after successful entry, and what does it not guarantee?
10. Where may a disk-full error occur? Why is success reported only after context exit?
11. Why is appending after an unterminated record potentially wrong? Why is retrying append unsafe after an uncertain failure?
12. How would you distinguish permission denial from missing input without exposing private paths?
13. Why isn't streaming automatically constant-memory? How does `read(n)` differ from a byte budget?
14. Why is strict decoding preferable to silently ignoring unknown bytes for this contract?
15. What is the difference between no-clobber creation, atomic publication and durability?
16. Explain how a pure transformation and an I/O wrapper simplify tests.

For each answer, provide a mechanism and at least one counterexample where applicable. Do not look up solutions until you have attempted them. Repeat questions 2, 3, 9 and 15 after one day and all missed questions after one week.

## 18. Independent verification of AI-assisted code

Before accepting an AI-generated file utility, read every line, identify which modes can mutate existing data, predict the output and failure paths, verify file ownership and encoding, and compare with official API behavior. Run the known-answer tests and independently author at least one holdout fixture not provided to the AI. Do not allow test deletion, broad exception swallowing, mocked-away I/O or relaxed expectations to conceal defects. Mutation exercise: in a private disposable fixture only, deliberately change the no-clobber mode from `x` to `w` and prove the duplicate-protection test fails; restore `x` and rerun. Do not run this against real files. Explain every corrected line and implement an independent variant without AI. A passing AI-generated test suite is not evidence of your own competence until you can defend it.

## 19. Completion evidence and mastery gate

Keep an evidence record in your learner workspace, using actual approved stage templates when available. The following fields are a local lesson worksheet, not a substitute for those templates:

| Evidence field | Record |
|---|---|
| Interpreter, OS, command | Actual value |
| Fixture, mode, encoding, expected result | Before running |
| Actual stdout/content, exception type, cleanup state | After running |
| Test count, failures, source/output comparison | Actual observations |
| Independent task, holdout and mutation check | Evidence, not just confidence |
| Defect, root cause, correction, regression results | Actual findings |
| Remaining limitations | Unverified environment, failure scenarios or assumptions |

Mark this lesson passed only if you can independently explain all four core modes and `+` awareness; reproduce the read/append/exclusive-create lifecycle; trace cursor, EOF and blank lines; justify UTF-8 and newline choices; prove context-managed closure on normal and exceptional exit; distinguish flush from durability; implement all independent tasks and the mini-project; pass normal, boundary and negative tests without altering required contracts; and defend the solution without AI. Permission classification must be demonstrated; actual OS denial may be recorded as untested if not safely available. No unsafe overwrite, fabricated evidence, missing critical negative case or silent failure can be averaged away. Use statuses `not started`, `in progress`, `blocked`, or `passed with observed evidence`. If blocked, reproduce the smallest failing case, revisit the relevant section/prerequisite, fix it, and run regression checks. Reading this file does not count as mastery.

**Next scheduled lesson:** `02-pathlib-and-portable-paths.md`. It will deepen path construction and portability. Continue only after completing the evidence checks above according to the governing curriculum sequence.
