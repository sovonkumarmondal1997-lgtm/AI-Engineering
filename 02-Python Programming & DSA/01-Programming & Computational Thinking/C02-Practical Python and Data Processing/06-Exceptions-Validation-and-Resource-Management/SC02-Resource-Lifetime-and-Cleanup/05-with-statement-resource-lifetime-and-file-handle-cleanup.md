# 05 — With statement, resource lifetime and file-handle cleanup

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C02-Practical Python and Data Processing/` |
| Module | `06-Exceptions-Validation-and-Resource-Management/` |
| Subcategory | `SC02-Resource-Lifetime-and-Cleanup/` |
| Scheduled position | 06/88 (category); 06/14 (module) |
| File | `05-with-statement-resource-lifetime-and-file-handle-cleanup.md` |
| Teaching baseline | Python 3.13; standard library only |
| Suggested study budget | 3–4 hours, including practice; adjust to mastery |

## 1. Purpose and learning outcomes

A program can compute the correct answer and still be unreliable. Imagine a data ingestion service that opens a file for each incoming job and forgets to close it whenever a record is invalid. Each bad job leaves another handle in use. Eventually unrelated jobs may fail because the process cannot acquire additional handles. Correctness includes what the program leaves behind, not only what it returns.

This lesson turns the `finally` and resource-ownership principles from Files 03 and 04 into practical Python file handling. File 06 established how to preserve causes and notes; here we preserve the failure while releasing the file that was being used. This is the only topic in SC02. It prepares you for SC03 recovery policies, Module 07 text/structured files, Module 14 transactions and resource composition, Module 12 context-manager implementation, and the Module 06 validated-input and resource-cleanup project.

By the end you should be able to:

- Explain acquisition, ownership, borrowing, lifetime, release and a resource leak using a concrete file example.
- Contrast explicit `close()`, `try/finally` and `with` on successful and exceptional paths.
- Predict the entry/body/exit order, including `return`, `break`, and a failed acquisition.
- Explain the entry and exit methods at awareness level, including possible exception suppression and cleanup failure.
- Safely open small text files with explicit encoding and a deliberate mode, and prove closure using `.closed` and behavior after closure.
- Handle multiple resources without losing ownership of the first when the second cannot be acquired.
- Separate reading, validation and recovery; return independent data rather than a closed handle or a lazy iterator over it.
- Design negative tests and demonstrate cleanup independently of whether the business result is correct.

**Scope:** This is a practical usage lesson, not a comprehensive file-I/O, object-oriented or asynchronous programming lesson. Detailed `__enter__`/`__exit__` implementation, generator context managers, `ExitStack`, `async with`, database transaction semantics, binary streaming, filesystem hardening and crash durability belong to later modules. Minimal previews here are not substitutes for those lessons.

## 2. Prerequisites and entry diagnostic

Review C01 types, `None`, conditions, functions, return values, imports and basic terminal use. Computer Fundamentals supplies the process, OS, storage and memory intuition; a process uses finite OS-managed resources. Module 06 Files 01–04 supply validation, exception taxonomy, tracebacks, `try/finally` and specific catches; File 06 supplies exception translation. No prior file processing beyond the small `open()` preview below is required.

Before coding, answer these questions without AI:

| Diagnostic | Expected reasoning (check after attempting) | Remediation |
|---|---|---|
| What does `return` inside `try` do if `finally` exists? | Cleanup is attempted before the return completes. | File 03, cleanup paths. |
| Why catch `FileNotFoundError` before `OSError`? | A subclass matches the broader handler too. | File 04, hierarchy. |
| If acquisition raises before returning a handle, can the caller close that handle? | No returned handle exists; the acquiring API owns its partial work. | File 04, ownership. |
| Is `0` always invalid quantity? | No; existing quantity contract accepts 0–1000. | File 01. |
| Does `raise ... from exc` erase the original? | No, it retains the explicit cause. | File 06. |

If you cannot explain the first three, reproduce a small `try/finally` example and draw its flow before continuing. A correct printed answer is not evidence of mastery by itself.

## 3. Learning workflow and safe environment

Use a local terminal and text editor. No internet, packages, paid services, admin access, or real data are required. Verify `python --version`; on Windows use `py -3.13` in place of `python` if needed. Record the actual interpreter (`python -c "import sys; print(sys.executable)"`). All examples below are independent scratch scripts unless the lab explicitly says otherwise. Create them in a new learner-owned scratch directory outside the canonical curriculum tree; do not change prior frozen lessons. Run each with `python filename.py`. Delete only scratch files you created after recording sanitized evidence. Do not copy code blocks into an interactive prompt with shell commands mixed into Python.

The examples use `tempfile.TemporaryDirectory`, which creates a private temporary directory and normally removes it and its contents at exit. `Path` (from `pathlib`) represents a filesystem path; `Path(folder) / 'input.txt'` joins path components without hardcoding OS separators. This is a narrow preview of Module 07. All filenames are fixed synthetic names, with small fixtures (at most a few hundred bytes in the examples); no user-supplied paths, symlinks, permission changes, external processes or uncontrolled repeated opens. Run each local example once with a reasonable timeout (e.g. 10 seconds in your test runner); if it stalls, stop and investigate. Do not try to exhaust the OS handle limit. The scripts intentionally use tiny regular files, not pipes, devices or network filesystems. A bounded read is not a general I/O timeout.

For each example: predict output → draw lifetime → execute → compare expected/actual → vary one input → record one negative case → explain the owner and release point. Output blocks are **expected** results to compare with your own observations, not evidence that you have run anything. If a test fails, repair the implementation, not the expected result unless the contract was genuinely wrong and you document why.

## 4. Resources, file handles and ownership from first principles

### 4.1 What is acquired?

A resource is a capability with a usage cost and a release responsibility. A file path is a name; an opened file object is a usable connection to a file. In a typical local file open, Python asks the OS for access and builds a file object around the resulting OS handle/descriptor. A file descriptor is an integer identifier in a process on systems that use this interface; do not equate it with the file's contents or a path string. Python's `open()` for text generally wraps lower-level binary I/O with decoding and buffering. The specific implementation and layers depend on the mode and interpreter. `io.StringIO` from previous lessons is an in-memory stream, not an OS file handle.

| Resource | Acquisition example | Release responsibility | Possible consequence of a leak |
|---|---|---|---|
| Local file | `open(path, 'r', encoding='utf-8')` | Close the opened object | Handle capacity consumed; output buffers may remain pending |
| Temporary directory | `TemporaryDirectory()` | Remove owned temporary contents at lifetime end | Disk space and sensitive artifacts retained |
| Network connection | Client connects (later module) | Close/return to pool according to API | Connection capacity exhausted |
| Database connection | Connect (later module) | Close connection; manage transactions separately | Locks or connections held |
| Lock | Acquire (later module) | Release according to lock contract | Other work cannot proceed |

An owner must arrange cleanup after successful acquisition. A borrower has permission to use a resource for a defined interval, not automatically to close it. Passing an object to a function passes access to that object; it does not implicitly transfer cleanup responsibility. If ownership is transferred, specify that in the contract. Multiple names can refer to the same handle. Closing through one name affects all aliases. Removing a variable is not a reliable explicit close policy: the object may remain referenced, and finalization timing differs across implementations. CPython reference counting often reclaims unreferenced objects promptly, but cycles, additional references and other interpreters make relying on that behavior unsafe. Process termination may reclaim OS resources but is not a substitute for completing application-level cleanup, flushing or committing.

### 4.2 Lifecycle and failure paths

```text
NOT ACQUIRED -- open raises --> acquisition failure (no returned handle)
     |
     | open succeeds
     v
ACQUIRED -- owner arranges cleanup immediately
     |
     v
IN USE -- normal result / return / exception / loop exit
     |
     v
RELEASE ATTEMPT -- close raises --> report failure; do not claim success
     |
     | close completes
     v
CLOSED -- object may still be referenced; I/O is no longer valid
```

Deterministic cleanup means the program's control structure specifies when release is attempted, rather than relying on finalization at an unspecified time. It does not guarantee that a close operation succeeds or that Python executes cleanup after an abrupt process termination, OS failure or power loss. `.closed` is evidence of the Python file object's state. It is not a proof that all independently opened handles, related sockets or database resources are released. An instrumented owner must inspect each acquired resource as appropriate.

### 4.3 Resource limits and operational impact

Suppose each sequential job acquires one file and a defect retains every failed job's handle. After 100 such failures there could be 100 extra live handles, assuming no other cleanup. This is an illustrative accounting model, not a measured OS limit. If each job releases its own handle before the next begins, at most one job-owned handle is needed at a time in that particular sequential design, excluding other resources and temporary fixture writes. With concurrent jobs, limits and resource pools change the calculation. Do not create thousands of handles to demonstrate this: a single retained object, inspected before and after repair, proves the defect safely. Excess resource lifetime also increases contention and the risk of leaving sensitive data accessible.

## 5. Minimal file API preview and safe modes

`open(file, mode='r', encoding=...)` returns a file object or raises if it cannot acquire the file. `file.read(n)` in text mode yields up to `n` characters from the current position; `read()` without a size reads to end. `file.write(text)` writes text and returns a character count, not a guarantee of durable storage. `.close()` releases the normal path-opened file and flushes Python-level output buffering as appropriate; `.closed` is a Boolean property (no parentheses). A subsequent read/write on a closed ordinary file raises `ValueError`. Closing an already closed standard file again is harmless, but do not generalize idempotence to every other resource API. Do not wrap an existing numeric descriptor or customize descriptor ownership in this lesson.

| Mode | Effect | Lesson policy |
|---|---|---|
| `'r'` | Read an existing text file | Use for synthetic input; missing file raises |
| `'x'` | Create a new file exclusively for writing | Use for fixtures; existing path causes failure |
| `'w'` | Write; truncate existing content on open | Awareness only; never use against arbitrary paths |
| `'a'` | Append, creating if absent | Awareness only; not a transaction |
| `'rb'` | Read bytes rather than text | Only a tiny byte fixture for decoding-failure tests below |

Use `encoding='utf-8'` for text; omit encoding for binary mode. Do not choose `errors='ignore'` to hide malformed bytes. A text read may decode ahead internally and `n` is a character count, not a byte limit. Later lessons establish strict byte budgets, newline/encoding policy, safe paths and durable publication. Closing a file is not deleting it, encrypting it, reverting writes or authorizing access. A private temporary directory is a controlled setting, not a general solution to adversarial filesystem races.

### Demonstration A — path, handle, data, and closure are different

Save as `file_state.py`. The `with` syntax is introduced here at usage level and explained in Section 7. The write is confined to a freshly created temporary directory.

```python
# run: file_state.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'quantity.txt'
    with open(path, 'x', encoding='utf-8') as writer:
        writer.write('42')
    handle = open(path, 'r', encoding='utf-8')
    try:
        alias = handle
        print('same object:', alias is handle)
        print('open:', not handle.closed)
        text = handle.read(3)
    finally:
        handle.close()
    print('closed through alias:', alias.closed)
    print('data:', text)
    print('file still exists:', path.exists())
    try:
        handle.read(1)
    except ValueError:
        print('closed read rejected')
print('temporary directory exists:', Path(folder).exists())
```

Expected output:

```text
same object: True
open: True
closed through alias: True
data: 42
file still exists: True
closed read rejected
temporary directory exists: False
```

Trace the `handle` and `alias` names: both remain bound after `close()` but the shared object cannot be read. `text` is independent of the stream. `path` can exist after the stream closes. The outer temporary-directory context performs directory cleanup separately. `Path.exists()` here is a postcondition check on our controlled fixture, not a secure check-then-open guard.

## 6. Manual cleanup versus try/finally

### 6.1 Why a final line is not sufficient

Consider `handle = open(...); process(handle); handle.close()`. If `process` raises, the final statement is skipped. If all references disappear CPython might close the handle later, but this is not reliable ownership. Do not leave a real leaked handle around to prove the problem: retain it in a test and always have a surrounding safety cleanup.

### Demonstration B — observe the skipped close without leaving a leak

```python
# run: manual_gap.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'quantity.txt'
    with open(path, 'x', encoding='utf-8') as out:
        out.write('bad')
    handle = open(path, 'r', encoding='utf-8')
    try:  # safety net owned by the demonstration
        try:
            int(handle.read(33))
            handle.close()  # intentionally flawed placement
        except ValueError:
            print('conversion failed')
        print('closed after flawed branch:', handle.closed)
    finally:
        handle.close()
    print('closed after safety cleanup:', handle.closed)
```

Expected output:

```text
conversion failed
closed after flawed branch: False
closed after safety cleanup: True
```

This demonstrates the flaw with one real file handle, never an uncontrolled leak. Do not remove the outer `finally`. The conversion exception interrupts normal control; the faulty close is not reached.

### Demonstration C — the manual repair using finally

```python
# run: manual_finally.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'quantity.txt'
    with open(path, 'x', encoding='utf-8') as out:
        out.write('7')
    for fail in (False, True):
        handle = open(path, 'r', encoding='utf-8')
        try:
            try:
                value = int(handle.read(33))
                if fail:
                    raise RuntimeError('injected failure after reading')
                print('value:', value)
            finally:
                handle.close()
        except RuntimeError:
            print('caller caught injected failure')
        print('closed:', handle.closed)
```

Expected output:

```text
value: 7
closed: True
caller caught injected failure
closed: True
```

The cleanup region starts only after acquisition. If `open()` raises, no usable handle was returned and this region is never entered. Putting `handle.close()` in a `finally` that can run before `handle` is assigned risks an unbound-name error, masking the acquisition failure. For one resource the repair is clear, but with several resources the nesting becomes repetitive. `with` expresses the same ownership intent for ordinary files with less bookkeeping.

## 7. The with statement and the context-manager mental model

### 7.1 Syntax and meaning

The usual file idiom is:

```text
with open(path, 'r', encoding='utf-8') as handle:
    text = handle.read()
# handle has closed here (assuming normal close)
```

`with` introduces a managed region. `open(...)` is the context expression; its result supports the context-manager interface. `as handle` binds the value supplied by entry; indentation identifies the body. The name after `as` is optional for managers whose returned value you do not need. It is not a new lexical variable scope: in a function, a name created in this block is still local to the function afterward if it was assigned. Do not confuse name lifetime with resource lifetime. Read only small, trusted fixtures with unbounded `read()`; the lab uses a bounded read and checks for oversize.

At awareness level a context manager provides entry (`__enter__`) and exit (`__exit__`) methods. Python evaluates the expression, obtains the manager and its methods, invokes entry, binds the returned value if requested, executes the body, then calls exit on ordinary control leaving a successfully entered context. For a regular file, entry gives access to the file object itself and exit closes it. Other managers may return different objects: `TemporaryDirectory` entry supplies a directory-name string, not the manager itself. Do not manually invoke special methods to mimic the protocol. Module 12 owns detailed implementation, including special-method lookup and custom contexts.

```text
Evaluate context expression
    | failure --> propagate; no entered context to exit
    v
Enter manager
    | failure --> propagate; manager handles its own partial acquisition
    v
Bind value and execute body
    | normal / return / break       | exception (including binding failure)
    v                               v
Exit with no exception info        Exit with exception info
    |                               | false-like result -> original propagates
    |                               | truthy result -> suppression, continue after with
    +---------------+---------------+
                    |
         Exit may itself raise; propagate cleanup failure
```

For file contexts an ordinary body exception is not suppressed. Cleanup can succeed while the operation fails. A context manager can deliberately suppress an exception (its exit method returns a truthy value when handling one); it is therefore incorrect to say that every `with` propagates every body exception. For ordinary non-exception exits the exit return value does not alter the intended control transfer. If exit raises, its new error can replace the pending outcome; the previous exception may remain in diagnostic context (File 06). If entry failed, Python does not invoke that manager's exit; if entry succeeded but assigning the `as` target fails, exit is still invoked under ordinary execution.

### Demonstration D — ordinary and exceptional file exit

```python
# run: with_paths.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'quantity.txt'
    with open(path, 'x', encoding='utf-8') as out:
        out.write('42')
    for fail in (False, True):
        try:
            with open(path, 'r', encoding='utf-8') as handle:
                print('inside closed:', handle.closed)
                text = handle.read(33)
                if fail:
                    raise RuntimeError('synthetic post-read failure')
                print('value:', int(text))
        except RuntimeError:
            print('caller observed failure')
        print('after closed:', handle.closed)
```

Expected output:

```text
inside closed: False
value: 42
after closed: True
inside closed: False
caller observed failure
after closed: True
```

The exception handler is outside the managed region. By the time the caller observes the failure, the file exit has already been attempted. The final property checks prove closure on both paths for this object. The fixed fixture is trusted; if opening unexpectedly fails, no success should be reported. The loop is deliberately bounded to two iterations.

### Demonstration E — return and loop exit also leave the managed region

```python
# run: control_exit.py
from pathlib import Path
from tempfile import TemporaryDirectory


def read_first(path, observed):
    with open(path, 'r', encoding='utf-8') as handle:
        observed.append(handle)  # test observation, not transfer of ownership
        return handle.read(1)


with TemporaryDirectory() as folder:
    path = Path(folder) / 'input.txt'
    with open(path, 'x', encoding='utf-8') as out:
        out.write('42')
    observed = []
    print('returned:', read_first(path, observed))
    print('return closed:', observed[0].closed)
    for _ in range(2):
        with open(path, 'r', encoding='utf-8') as handle:
            break
    print('break closed:', handle.closed)
```

Expected output:

```text
returned: 4
return closed: True
break closed: True
```

Returning an independent string is safe. The expression for the return value is evaluated while the handle is open; context exit happens before the caller receives it. If exit fails, the caller does not receive the pending normal return. A loop `continue` that leaves a managed block likewise invokes exit. The observation list is intentionally tiny and retained only for a test, not an application cache.

### Demonstration F — suppression is a manager-specific policy

`contextlib.suppress` is a standard library context manager which intentionally ignores specified exception types. It is used here solely as a contrast with file contexts; detailed `contextlib` usage belongs to Module 14 and implementation to Module 12. Never use this example to skip malformed records silently.

```python
# run: suppression_contrast.py
from contextlib import suppress
from io import StringIO

with suppress(ValueError):
    raise ValueError('synthetic demonstration')
print('continued after selected suppression')
try:
    with StringIO('sample') as stream:
        raise ValueError('synthetic stream failure')
except ValueError:
    print('stream failure propagated')
print('stream closed:', stream.closed)
```

Expected output:

```text
continued after selected suppression
stream failure propagated
stream closed: True
```

`StringIO` proves the stream object's lifetime, not OS descriptor closure. File demonstrations supply that evidence. A suppressing manager must have a narrow, justified contract and must not make an invalid operation look successful. A broad catch or blanket suppression is not cleanup.

### 7.2 Compare approaches

| Approach | Normal path | Body raises | Acquisition/cleanup considerations | Choice |
|---|---|---|---|---|
| Open, process, close | Closes if final statement reached | May skip close | Caller must handle every exit | Avoid for ordinary resource use |
| Open then `try/finally` | Release attempted | Release attempted; error normally propagates | Arrange cleanup after acquisition; manage multiple owners carefully | Useful when an API lacks an appropriate context manager |
| `with open(...)` | Exit invoked | Exit invoked, ordinary file exception propagates | Entry and exit contracts determine behavior | Prefer for normal file operations |

The goal is not to eliminate all `try/except`: use `with` for lifecycle, and an appropriate outer handler for a failure you can meaningfully report or recover from. Keep the resource region as short as reasonable without splitting dependent operations into unsafe reopen races.

## 8. Ownership and multiple resources

### Demonstration G — borrower must not close, and closed handles cannot escape

```python
# run: borrow_or_return.py
from pathlib import Path
from tempfile import TemporaryDirectory


def borrow_one(handle):
    """Borrow an open handle; caller remains the owner."""
    return handle.read(1)


def wrong_return(path):
    with open(path, 'r', encoding='utf-8') as handle:
        return handle  # deliberately wrong contract


with TemporaryDirectory() as folder:
    path = Path(folder) / 'input.txt'
    with open(path, 'x', encoding='utf-8') as out:
        out.write('42')
    with open(path, 'r', encoding='utf-8') as handle:
        print('borrowed:', borrow_one(handle))
        print('still open:', not handle.closed)
        print('remaining:', handle.read(2))
    print('owner closed:', handle.closed)
    escaped = wrong_return(path)
    print('returned handle closed:', escaped.closed)
    try:
        escaped.read(1)
    except ValueError:
        print('use after close rejected')
```

Expected output:

```text
borrowed: 4
still open: True
remaining: 2
owner closed: True
returned handle closed: True
use after close rejected
```

Returning `iter(handle)` or a lazy generator that reads that handle later has the same lifetime mismatch: consumption may happen after close. A future streaming interface must define ownership for its entire iteration lifecycle, including early termination. For small data, return an independent string/list/value while open; for large data, avoid unbounded materialization and design the streaming contract in Module 07/12. Merely handing out a reference is not transferring a live resource when the context still owns it.

### Demonstration H — second acquisition fails; the first still closes

```python
# run: two_files.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    root = Path(folder)
    left = root / 'left.txt'
    right = root / 'right.txt'
    with open(left, 'x', encoding='utf-8') as out:
        out.write('A')
    with open(right, 'x', encoding='utf-8') as out:
        out.write('B')
    with open(left, 'r', encoding='utf-8') as first, open(right, 'r', encoding='utf-8') as second:
        print('pair:', first.read(2) + second.read(2))
    print('both closed:', first.closed, second.closed)
    second_handle = None
    try:
        with open(left, 'r', encoding='utf-8') as first, open(root / 'absent.txt', 'r', encoding='utf-8') as second_handle:
            print('unreachable body')
    except FileNotFoundError:
        print('second acquisition failed')
    print('first closed:', first.closed)
    print('second never assigned:', second_handle is None)
```

Expected output:

```text
pair: AB
both closed: True True
second acquisition failed
first closed: True
second never assigned: True
```

Multiple items are equivalent in lifecycle to nested contexts: enter first, enter second, body, exit second, exit first. If the second expression or entry raises, the first entered context is still exited. The outer temporary directory outlives its files. Do not open the second resource before arranging cleanup for the first. Do not blindly close an unassigned name. If a manager's exit raises, an already entered outer manager still receives ordinary exceptional exit; success cannot be inferred just because the outer manager closed.

## 9. Close, flush, persistence and failure reporting

### Demonstration I — closing does not undo a write

```python
# run: close_not_rollback.py
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / 'partial.txt'
    try:
        with open(path, 'x', encoding='utf-8') as out:
            out.write('partial')
            raise RuntimeError('synthetic processing failure')
    except RuntimeError:
        print('operation failed')
    print('writer closed:', out.closed)
    with open(path, 'r', encoding='utf-8') as reader:
        print('remaining content:', reader.read(16))
    try:
        with open(path, 'x', encoding='utf-8'):
            print('unreachable overwrite')
    except FileExistsError:
        print('exclusive creation refused')
```

Expected output:

```text
operation failed
writer closed: True
remaining content: partial
exclusive creation refused
```

A file can contain incomplete data after an exception even though cleanup worked. Normal text-file close flushes Python's buffers; the OS and storage device may still buffer writes. The fact that another reader sees the bytes is not evidence of power-loss durability. An explicit flush differs from a durable sync; production protocols may require additional OS/filesystem operations, atomic publication, and error checks. Do not attempt power-loss experiments. Database commit/rollback is a separate operation; some database context managers manage transaction completion without closing the connection. Module 14.20 covers that contract. Closing a file is not a rollback and `with` is not automatically transactional.

Report acquisition failures distinctly from input errors. `FileNotFoundError` and `PermissionError` are particular `OSError` subclasses; `UnicodeDecodeError` may arise during reading and is a subclass of `ValueError`, so a broad `ValueError` catch around both read and parse can misclassify it. Close/flush failures must not be relabeled as bad input. Treat cleanup failures as failed operations and preserve diagnostics internally with safe outward messages. A resource's `closed` flag does not prove that all requested writes reached storage. Never return from `finally` to hide a failure.

## 10. Guided engineering lab — context-managed bounded quantity reader

### 10.1 Problem and contract (write before coding)

Build a reader for one small UTF-8 text fixture with a quantity as its complete contents. Reuse the File 01/04/06 teaching contract: at most 32 characters of decoded text (after the text stream’s default universal-newline translation) before conversion; `int(raw)` grammar, including whitespace/signs, supported Unicode decimal digits and underscores as accepted by Python; result is an integer between 0 and 1000 inclusive. This is an educational contract, not a universal ingestion format. No need to reimplement integer grammar or enforce ASCII unless a different contract requires it. No silently substituted zero. The input is a fixed authorized small regular file in the sandbox. A size of 33 characters is the oversize sentinel, not a general byte or runtime bound.

| Requirement | Behavior |
|---|---|
| Acquisition | The reader calls an opener once; on success it owns the returned ordinary open text file and must enter its context immediately. |
| Read | Read at most 33 characters; parser rejects length greater than 32. No truncated prefix is accepted as complete valid input. |
| Validation | `TypeError` for non-text direct parser input; custom `RecordError(ValueError)` for bad length, integer conversion or range. Chain underlying conversion error. |
| I/O | Missing file, permission, decoding and other unexpected failures propagate. No broad `ValueError` handler around I/O. |
| Return | Independent integer only, after the context exits successfully. |
| Cleanup | On successful entry, close on normal return, invalid data, decoding failure and unexpected body error. No release obligation for a handle never returned. |
| Outward reporting | Caller may catch known errors, choose a safe message and stop; the reader does not decide retry or conceal defects. |

Examples: `'0'` → `0`; `'1000'` → `1000`; `' 42\n'` → `42`; `'bad'`, `''`, `'-1'`, `'1001'`, 33 characters → `RecordError`. Invalid UTF-8 bytes → `UnicodeDecodeError` rather than `RecordError`. Missing input → `FileNotFoundError`. A deliberately injected runtime error must propagate as the original object. No business success may be returned when exit raises.

**Tools:** standard library `pathlib`, `tempfile`, `unittest`; CPython 3.13 baseline. Create `quantity_reader.py`, `reader_demo.py`, and `test_quantity_reader.py` only in scratch space. No files outside that directory are input to the reader; the temporary fixtures are automatically removed. No additional canonical curriculum files are needed. Tests use an opener parameter (a callable function returning a handle) to observe real resources without modifying production code or relying on global mock state. This is a small function-argument preview, not a dependency-injection framework.

### 10.2 Implementation: separate parsing, ownership and recovery

```python
# file: quantity_reader.py
class RecordError(ValueError):
    """Quantity text violates the documented record contract."""


def parse_quantity(raw):
    if type(raw) is not str:
        raise TypeError('quantity must be supplied as text')
    if len(raw) > 32:
        raise RecordError('quantity text is too long')
    try:
        number = int(raw)
    except ValueError as original:
        raise RecordError('quantity must be integer text') from original
    if not 0 <= number <= 1000:
        raise RecordError('quantity must be between 0 and 1000')
    return number


def open_text(path):
    return open(path, 'r', encoding='utf-8')


def read_bounded(handle):
    return handle.read(33)


def read_quantity(path, opener=open_text, read_source=read_bounded):
    """Own an open file returned by opener; return a validated integer."""
    with opener(path) as handle:
        raw = read_source(handle)
        quantity = parse_quantity(raw)
        return quantity
```

The default opener accepts an authorized path and returns a normal file opened with UTF-8. `read_source` borrows the handle and must not close it. Alternate callables are for trusted tests only and must honor these contracts, including returning the complete text up to the requested sentinel limit rather than an arbitrary shorter prefix; do not accept executable functions from arbitrary users. `parse_quantity` is pure and independent of I/O; its class syntax is the small File 06 preview. `try` surrounds integer conversion alone. A decoding error happens before the parser receives text, so it remains a decoding error. A conversion failure retains its cause (which may include raw input); outward callers should not display raw exception chains. The return occurs within the managed region, but delivery of the result awaits successful context exit. A close error can abort the return. No custom context-manager implementation is required.

### 10.3 Run and inspect actual handles

```python
# run: reader_demo.py
from pathlib import Path
from tempfile import TemporaryDirectory
from quantity_reader import RecordError, read_quantity

with TemporaryDirectory() as folder:
    root = Path(folder)
    handles = []

    def observe(path):
        handle = open(path, 'r', encoding='utf-8')
        handles.append(handle)
        return handle

    for name, raw in (('valid.txt', '42'), ('invalid.txt', 'bad')):
        path = root / name
        with open(path, 'x', encoding='utf-8') as out:
            out.write(raw)
        try:
            print('quantity:', read_quantity(path, opener=observe))
        except RecordError:
            print('invalid quantity; provide integer text from 0 to 1000')
        print('closed:', handles[-1].closed)
    try:
        read_quantity(root / 'absent.txt', opener=observe)
    except FileNotFoundError:
        print('input file missing')
    print('acquired count:', len(handles))
```

Expected output:

```text
quantity: 42
closed: True
invalid quantity; provide integer text from 0 to 1000
closed: True
input file missing
acquired count: 2
```

| Trace step | Valid `42` | Invalid `bad` | Missing path |
|---|---|---|---|
| Open | Returns actual file | Returns actual file | Raises; no returned file |
| Enter | Handle open | Handle open | Not entered |
| Read | `'42'` | `'bad'` | Not called |
| Parse | 42 | `RecordError` with cause | Not called |
| Exit | Closes | Closes | No entered file to close |
| Caller | Receives 42 | Handles known invalid quantity | Handles missing input |
| Observation | `.closed == True` | `.closed == True` | Acquired count unchanged |

The observed handle list deliberately retains references after each call, so evidence cannot accidentally depend on garbage collection. It is bounded to the tiny test fixture count. In normal business code the reader needs no such observation list.

### 10.4 Test the outcome and the resource independently

Save the next block as `test_quantity_reader.py`. `unittest` is built into Python; a test method beginning with `test_` is discovered by its runner. `assertEqual`, `assertTrue`, and `assertRaises` are test methods, not the optimizable `assert` statement used for external input validation. `setUp` creates a new sandbox per test. `addCleanup` registers a final safety cleanup; callbacks run last-in-first-out, so observed files close before directory cleanup. The safety cleanup occurs after test observations and does not turn a failed `.closed` check into a pass. The test checks both result/error and lifetime, with actual path-opened files. No system permissions are changed.

```python
# test: test_quantity_reader.py
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from quantity_reader import RecordError, parse_quantity, read_quantity


class QuantityReaderTests(unittest.TestCase):
    def setUp(self):
        self.sandbox = TemporaryDirectory()
        self.addCleanup(self.sandbox.cleanup)
        self.root = Path(self.sandbox.name)
        self.handles = []
        self.calls = 0

    def fixture(self, raw):
        path = self.root / 'input.txt'
        with open(path, 'xb') as out:
            out.write(raw)
        return path

    def observe(self, path):
        self.calls += 1
        handle = open(path, 'r', encoding='utf-8')
        self.addCleanup(handle.close)
        self.handles.append(handle)
        return handle

    def check_closed(self):
        self.assertEqual(self.calls, 1)
        self.assertEqual(len(self.handles), 1)
        self.assertTrue(self.handles[0].closed)
        with self.assertRaises(ValueError):
            self.handles[0].read(1)

    def test_success(self):
        self.assertEqual(read_quantity(self.fixture(b'42'), self.observe), 42)
        self.check_closed()

    def test_zero(self):
        self.assertEqual(read_quantity(self.fixture(b'0'), self.observe), 0)
        self.check_closed()

    def test_maximum(self):
        self.assertEqual(read_quantity(self.fixture(b'1000'), self.observe), 1000)
        self.check_closed()

    def test_empty(self):
        with self.assertRaises(RecordError):
            read_quantity(self.fixture(b''), self.observe)
        self.check_closed()

    def test_bad_format_and_cause(self):
        with self.assertRaises(RecordError) as captured:
            read_quantity(self.fixture(b'abc'), self.observe)
        self.assertIsInstance(captured.exception.__cause__, ValueError)
        self.check_closed()

    def test_negative(self):
        with self.assertRaises(RecordError):
            read_quantity(self.fixture(b'-1'), self.observe)
        self.check_closed()

    def test_out_of_range(self):
        with self.assertRaises(RecordError):
            read_quantity(self.fixture(b'1001'), self.observe)
        self.check_closed()

    def test_exact_character_limit(self):
        self.assertEqual(read_quantity(self.fixture(b' ' * 31 + b'0'), self.observe), 0)
        self.check_closed()

    def test_oversize_valid_prefix(self):
        with self.assertRaises(RecordError):
            read_quantity(self.fixture(b'0' + b' ' * 32), self.observe)
        self.check_closed()

    def test_invalid_utf8(self):
        with self.assertRaises(UnicodeDecodeError):
            read_quantity(self.fixture(b'\xff'), self.observe)
        self.check_closed()

    def test_unicode_quantity(self):
        self.assertEqual(read_quantity(self.fixture('৪২'.encode('utf-8')), self.observe), 42)
        self.check_closed()

    def test_missing_file(self):
        with self.assertRaises(FileNotFoundError):
            read_quantity(self.root / 'absent.txt', self.observe)
        self.assertEqual(self.calls, 1)
        self.assertEqual(self.handles, [])

    def test_permission_failure_injected(self):
        problem = PermissionError('synthetic acquisition denied')

        def denied(path):
            raise problem

        with self.assertRaises(PermissionError) as captured:
            read_quantity(self.root / 'unused.txt', denied)
        self.assertIs(captured.exception, problem)
        self.assertEqual(self.handles, [])

    def test_unexpected_body_error(self):
        problem = RuntimeError('synthetic read-stage failure')

        def fail_after_read(handle):
            handle.read(33)
            raise problem

        with self.assertRaises(RuntimeError) as captured:
            read_quantity(self.fixture(b'42'), self.observe, fail_after_read)
        self.assertIs(captured.exception, problem)
        self.check_closed()

    def test_control_exception(self):
        problem = KeyboardInterrupt('synthetic interrupt')

        def fail(handle):
            raise problem

        with self.assertRaises(KeyboardInterrupt) as captured:
            read_quantity(self.fixture(b'42'), self.observe, fail)
        self.assertIs(captured.exception, problem)
        self.check_closed()

    def test_read_bound_and_borrow(self):
        sizes = []

        def read(handle):
            self.assertFalse(handle.closed)
            text = handle.read(33)
            sizes.append(len(text))
            return text

        with self.assertRaises(RecordError):
            read_quantity(self.fixture(b'0' + b' ' * 100), self.observe, read)
        self.assertEqual(sizes, [33])
        self.check_closed()

    def test_direct_wrong_type(self):
        for raw in (None, True, 42, b'42'):
            with self.subTest(raw=raw):
                with self.assertRaises(TypeError):
                    parse_quantity(raw)

    def test_default_opener(self):
        self.assertEqual(read_quantity(self.fixture(b' +42\n')), 42)

    def test_second_acquisition_failure(self):
        path = self.fixture(b'7')
        first = None
        with self.assertRaises(FileNotFoundError):
            with self.observe(path) as first, open(self.root / 'absent.txt', 'r', encoding='utf-8'):
                self.fail('body must not run')
        self.assertIsNotNone(first)
        self.check_closed()


if __name__ == '__main__':
    unittest.main()
```

Run from scratch directory:

```bash
python -m unittest -v test_quantity_reader
python -O -m unittest -v test_quantity_reader
```

Expected: 19 test methods succeed in each run, ending with `OK`. Timings and display order can vary. The permission and interrupt failures are explicitly injected, not actual OS permission changes or user interrupts. The malformed byte and missing-file tests use actual filesystem operations. A `KeyboardInterrupt` instance raised in a controlled function is not a simulation of arbitrary OS termination; it only verifies ordinary exception propagation and exit behavior.

### 10.5 Guided verification steps and mutation exercise

1. Copy the three blocks into scratch files. Execute the demo, then both test commands. Compare the result to the contract before looking at the actual output.
2. Trace a normal call and invalid-text call, marking the exact point the handle becomes closed. Inspect `check_closed`: it checks the count, state and actual failed read, not just a print marker.
3. Make a **scratch copy** of the implementation. Deliberately replace the `with` region with `handle = opener(path)` followed by the same read, parse and return, without close. Predict which tests fail and why. The test safety cleanup limits the defect to at most one observed open handle per affected test. For this deliberately defective run, execute only `test_success` and `test_bad_format_and_cause` (both use observed handles). Never use the mutation on arbitrary files or run repeated leak loops. Restore the correct source and rerun those two tests plus the complete suite.
4. In another scratch mutation change `0 <= number <= 1000` to `0 < number <= 1000`. `test_zero` must become non-passing because the unexpected `RecordError` is reported as a test error; the managed resource still closes. Restore and rerun. This demonstrates that lifecycle and business correctness are separate.
5. Explain why merely changing the test to close the handle before checking it would hide the ownership defect. Keep negative cases and original expectations intact.

**Guided acceptance criteria:** 19 tests pass under normal and optimized execution, mutations are detected before restoration, zero and upper bound are accepted, malformed and oversized input rejected, missing input not counted as acquired, original injected failure propagated, and all successfully acquired observed handles closed before test cleanup. No raw untrusted text or tracebacks in the public demo response. Record actual commands, results and Python version. If a test fails because of an unexpected environment or cleanup problem, investigate rather than disabling it.

## 11. Engineering trade-offs, troubleshooting and safety

### 11.1 Design reasoning

The reader owns the file because it opens it; `read_source` borrows it for a bounded operation; `parse_quantity` knows nothing about files. The caller owns the decision whether to reject or retry. Keeping these roles separate makes the pure parser easy to test and limits the lifetime of the file. It also prevents a parsing layer from treating an environmental error as an input error. This lesson uses a known path contract; do not add arbitrary path input until Module 07 safety requirements are learned. A file that exists now can disappear before `open`; handle the actual open failure, not a stale existence check.

For the bounded educational parser, at most 33 text characters are returned by `read`; validation and integer conversion work only on a fixed small input. The work for this particular fixed-size contract is bounded (constant relative to total file size at the application layer), with a small constant-sized result and working text; underlying decoding/buffering, OS behavior and I/O latency are separate, and no benchmark or byte-level memory guarantee is asserted. More generally scanning text costs work proportional to inspected characters plus conversion, which is not always linear for arbitrary integer length. A full `read()` has memory proportional to materialized text. Streaming later reduces retention but still needs record and accumulator bounds. Keep file contexts open only as long as needed and do not unnecessarily hold handles across slow network or model inference operations. Resource budgets matter in service systems: concurrency multiplied by per-task open handles creates load on finite capacity.

| Symptom | Likely question to ask | Safe diagnostic / corrective action |
|---|---|---|
| `ValueError` from read on closed file | Did the handle escape its owner? | Inspect `.closed` and alias ownership; return data, not a dead handle. |
| `FileNotFoundError` | Did acquisition fail? | Check controlled fixture path and working directory; don't close an unassigned handle. |
| `PermissionError` | Is access authorized? | Report the error; don't escalate privileges or change system permissions. |
| `UnicodeDecodeError` | Does data match expected encoding? | Inspect synthetic bytes/contract; use explicit encoding and reject malformed data. |
| Test says success but handle open | Did code skip cleanup? | Retain one reference in a test and inspect before safety cleanup. |
| Input accepted but output incomplete | Did work fail after a write? | Separate resource cleanup from output publication; do not claim rollback. |
| Failure disappears | Is there a broad handler, `return` in finally or suppression? | Check propagation and exception identity; narrow the recovery region. |
| Close raises | Was output buffered, or did release itself fail? | Preserve failure, don't report success; investigate using synthetic tests, not real storage damage. |

### 11.2 Safety and compatibility checklist

Use only private temporary directories and fixed filenames. Prefer `'x'` for fixture creation and `'r'` for reading; never test accidental truncation on valuable data. Do not use real customer records, model credentials, environment secrets or sensitive paths in logs. A traceback can include original values and paths, especially after exception chaining. Use constant outward messages and access-controlled internal diagnostics. Do not run OS-level handle exhaustion, change file permissions or kill processes to prove cleanup; tests above are controlled. Do not assume file deletion proves close: on some operating systems a path can be removed while a file is still open, and on others open handles can prevent deletion. Verify the object state directly.

Python 3.13 is the selected baseline, not a claim about the latest release. The multi-item `with` syntax is supported from Python 3.1; grouped multiline items from 3.10; ordinary file contexts are established Python behavior. No version-new features are necessary in the lab. The text encoding default varies with environment; explicit UTF-8 avoids depending on it. Windows and POSIX differ in filesystem semantics and temporary-file handling, so close handles before directory cleanup and verify on your own OS. Abrupt termination and hardware faults are outside the normal-control-flow guarantee. No external dependencies or installation needed.

## 12. Real-world engineering transfer

| Discipline | Example ownership contract | Failure to prevent |
|---|---|---|
| Software/backend engineering | Open local configuration for a short scoped read; validate independently | Request handler leaks files on malformed configuration |
| Data engineering | One owned input handle for a batch partition; later apply bounded record processing | Bad row leaks source handle or leaves partial output reported as complete |
| DevOps/SRE | Read local synthetic log fixtures; close before opening next source | Long-running automation exhausts descriptor capacity |
| ML engineering | Load small metadata/feature schema under a managed read; return independent parsed data | Malformed training record retains file or wrong error classification |
| MLOps | Separate checkpoint/manifest resource closure from atomic artifact publication | Closed but incomplete model artifact presented as ready |
| Generative AI/agent engineering | Read authorized local documents during retrieval; release before long model call where possible | Agent tool leaks files or exposes raw diagnostic content |
| AI infrastructure | Respect file/socket/connection contracts, measure resource ownership under concurrent work later | Capacity loss, contention and nondeterministic service failures |

These are transfer scenarios, not deployed services. A model loader may hold a memory map or lazy iterator that requires a longer lifecycle; inspect its actual API instead of imposing this small text-file pattern blindly. No model, external database, network or GPU is required here.

## 13. Independent coding exercises — attempt without AI first

Use the shared environment, safety policy and evidence rules in Sections 3 and 10. All four are standalone scratch activities, not additional canonical files. Create fixtures only in `TemporaryDirectory`; use `'x'`/`'xb'` and close each writer before opening a reader. Limit to at most five fixtures of at most 128 bytes per exercise, and no more than two simultaneous reader handles. Use a 10-second execution limit per script where supported. No external resources; no destructive operations. If any unexpected failure occurs, preserve it, close owned resources, and rerun only after diagnosis. Supply your implementation, predicted versus observed results, tests, a lifetime diagram, and a short explanation of contract, time/memory bounds and limitations. Do not consult complete solutions until you have made your own attempt; hints below are staged.

### Exercise 1 — repair a skipped close (beginner)

**Purpose:** Apply manual cleanup and `with` (Sections 5–7). Given a tiny fixture with `7` or `bad`, write a reader that converts the full text to an integer. First implement explicit `try/finally`, then refactor to `with`; both must return `7` for valid input and propagate `ValueError` for `bad`. Use a fixed fixture, read at most 33 characters, and reject length above 32. No silent default. Retain one handle through a trusted test observer and inspect closure on both paths. Missing file must propagate with no returned handle. The owner is the reader, not the caller. Do not reproduce the deliberately leaky version without a safety cleanup. **Hint 1:** locate acquisition before protection. **Hint 2:** place conversion inside the owned region; use an outer handler only in the test. **Acceptance:** both variants produce identical outcomes and `.closed` is true before test cleanup; explain which statement would be skipped in the flawed variant. Bound text work by the small input limit; no performance claim required.

### Exercise 2 — borrow a stream, return independent data (intermediate)

**Purpose:** Practice ownership and postconditions (Section 8). Build `read_pair(handle)` that borrows an open text handle containing exactly two single-digit quantities, returns their integer sum, and does not close it. Read at most 3 characters and require exactly two ASCII digits; reject other lengths or characters with `ValueError`. The caller opens using `with`; it verifies open state after the function returns or raises while still inside the context, then verifies closure after exit. Input `'24'` → `6`; `'2x'`, `'2'`, `'234'`, `''` → rejection. Use a real file per case and separate wrong-length from format tests. **Hint 1:** put lifetime in caller. **Hint 2:** validate length then each character. **Acceptance:** function never closes borrowed resource, owner closes on both paths, result remains usable after exit. Explain why returning a lazy iterator tied to the stream violates the stated contract. Input/output size fixed, work bounded; no arbitrary filenames.

### Exercise 3 — two-resource acquisition (intermediate)

**Purpose:** Demonstrate partial acquisition and order (Section 8). Open two independent files with a nested or multi-item `with`; read at most 2 characters from each, require exactly one character from each, return concatenation. Expected `'A'` plus `'B'` → `'AB'`; second missing → `FileNotFoundError`; second invalid length → `ValueError`; injected `RuntimeError` after both opened → same failure propagates. Record every actual handle acquired through a trusted observer (max two). Verify all acquired handles closed before safety cleanup, and missing second file did not create a returned handle. **Hint 1:** scope first around second. **Hint 2:** never access the second variable unless assignment occurred. **Acceptance:** first closes even on second acquisition failure; both close when body raises; no success output after failed processing. Work bounded by two tiny reads; input file contents unchanged. Explain why pre-opening both before entering any managed context is unsafe.

### Exercise 4 — independent mini integration: validated reader plus report (advanced within scope)

**Purpose:** Integrate quantity validation, cleanup and outward reporting (Sections 9–11; bridge to Module 06 project). Implement a read-only quantity loader (same 32-character, `int` grammar, 0–1000 contract) and a caller that creates a small report file only after valid input has been read and its handle closed. Use `RecordError` or a narrow subclass of `ValueError` for domain failures. Report contains exactly `quantity=42\n` for input `'42'`; `'bad'`, `'1001'` and oversized input produce no report; missing input produces no report; existing report path causes exclusive creation failure without changing existing bytes. Inject failure after reading but before report creation; preserve it and prove input closure. Use a separate owner for the report writer and verify output handle closure on success. As a controlled extension, inject a failure after writing `'partial'` to a fresh report and show that closing does not erase it; mark result failed and let the sandbox remove it. Do not claim atomic publication. **Hint 1:** finish reading/validation before acquiring output. **Hint 2:** use a fixed output name and `'x'`; distinguish write failure from input rejection. **Acceptance:** independent input/output owners, no report on failed input, no overwrite, failure preserved, all acquired handles closed, no sensitive data in outward message. Complexity is bounded by tiny input and fixed output; do not implement crash durability. Submit a decision table and explain what would have to change for production publication in later modules.

## 14. Knowledge assessment and independent defence

Answer without looking at the lesson first; for prediction questions write the trace on paper. For implementation questions demonstrate with a new synthetic fixture, not a copied transcript. These are assessment questions, not solved exercises.

1. What is the difference between a path, file object, file descriptor and text value?
2. What are acquisition, ownership, borrowing, release and resource lifetime?
3. Why can a correct return value coexist with a leaked resource?
4. Why is relying on garbage collection not a deterministic cleanup contract?
5. Explain the control path when `open` raises before assignment.
6. Why does `close()` after a conversion skip on conversion failure?
7. Draw the normal and exceptional paths of `try/finally` with one handle.
8. What does `as` bind? Does a `with` block introduce a new variable scope?
9. At awareness level, what does entry do and when is exit called?
10. What happens if entry raises? What if assigning the entry value raises?
11. Can `with` suppress an exception? How does an ordinary file differ from a suppressing manager?
12. When does a `return` within a file context deliver its value? What if close raises?
13. Why does returning a handle from inside `with` usually produce an unusable handle?
14. Why is a lazy iterator over a closed handle a contract bug?
15. In a two-item `with`, what happens if the second acquisition fails? Draw entry and exit order.
16. How do you demonstrate actual closure independently of printed success?
17. Why is `Path.exists()` after close not proof of an open or closed handle?
18. Why do explicit UTF-8 and `'x'` improve these controlled examples?
19. What does `read(33)` bound in text mode? What does it not bound?
20. Why must decoding failures not be caught as ordinary invalid quantity by a broad handler?
21. Why is file close not equivalent to rollback, durability or database transaction completion?
22. How would you verify a resource leak test cannot pass only because a test cleanup closed the handle?
23. What changes if cleanup itself raises while the body is already failing?
24. Explain the difference between an actual missing-file test and a synthetic permission or interrupt injection.

For teach-back, reproduce a fresh two-file failure scenario without AI and verbally defend the ownership graph, specific exception type, verification evidence and why the test cannot mistake garbage collection for intended cleanup. If you cannot predict the path, revisit the matching section and modify one example. Do not advance solely because a script runs.

## 15. AI-assisted coding verification

AI may propose a correct-looking `with` block with a resource leak elsewhere, accidentally move `return` outside an ownership contract, catch `Exception` broadly, swallow a close failure, use `read()` on an arbitrary huge file, change the parser grammar or weaken tests. Before accepting generated code, write the contract and test matrix yourself. Read each changed line; identify acquisition and owner, entry and exit, return and failure paths, resource bound and safe diagnostics. Preserve original tests, including invalid UTF-8, missing second resource and injected runtime error. Never accept deleted tests, a fake mock `.closed` replacing the actual file checks, or a cleanup fixture that closes before assertions. Do not run AI-suggested shell commands, permission changes or file deletions without inspecting scope. Run tests in isolation, introduce a controlled defect and confirm it is detected, restore the implementation, rerun. Finally write an independent variant with no AI, explain each change and demonstrate the observed closure. AI is a review aid, not the evidence of correctness.

## 16. Completion evidence and mastery gate

Record one evidence entry per demonstration and exercise: original lesson path, interpreter version and OS, scratch input description (synthetic only), command, expected result, actual result, exact observed cleanup state, pass/fail, failure/remediation, and unresolved limits. Keep test transcripts without confidential paths or values; do not claim an unexecuted case passed. For the guided lab include both normal and optimized suite results, mutation failure then restored pass, and actual missing-file and injected-failure distinction. Include a small owner/lifetime diagram and your no-AI solution. Remove scratch data only after safely closing all handles and recording evidence; if cleanup fails, do not ignore it or delete outside the sandbox.

Suggested lesson gate (instructional criterion; not a replacement for the module gate):

- Explain all critical concepts: acquisition failure, ordinary exit, cleanup failure, borrowing, multiple resources and close versus durability.
- Reproduce demonstrations and guided tests with expected outcomes; show real-file `.closed` checks before test safety cleanup.
- Complete Exercises 1–4 independently and verify valid, invalid, boundary and failure cases; preserve input and avoid unintended overwrite.
- Demonstrate both controlled mutants are detected; restore and rerun.
- Answer at least 20 of 24 assessment questions accurately, with all ownership, propagation and cleanup-critical questions correct (5–16, 20–23). Remediate gaps and repeat with fresh examples.
- No critical failures may be averaged away: swallowed unexpected errors, resource leaks, false evidence, unsafe file access or dependence on optimized-away input checks block completion.

Mark `not started`, `in progress`, `blocked`, or `passed with observed evidence`. This lesson is not a claim that you have completed the project or module. Repeat an independent example after one day and after one week for retention. If the learner environment differs, record actual behavior rather than forcing it to match a transcript.

## 17. Summary and next lesson

A resource is not just a variable. Acquire deliberately, identify its owner, minimize its lifetime, and arrange release immediately after successful acquisition. Use `with open(...)` for ordinary file ownership, `try/finally` when a suitable manager is unavailable, and specific outer error handling for failures you can meaningfully handle. An entered file context attempts close even when the body raises; a cleanup failure is still a failure. Prove closure with actual resource state on success, invalid input and unexpected failure; never infer it from a return value or deletion of a filename. Closing does not reverse writes or make storage crash-durable. Keep borrowed handles open for their owner and never return a lazy result tied to a closed resource.

Next scheduled topic: [`07-validation-at-boundaries-and-fail-fast-vs-recovery.md`](../SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) (07/88, 07/14). It will build on the current separation of acquisition, validation, failure propagation and cleanup to decide when rejection, fail-fast, bounded recovery or quarantine is appropriate. The future linked file is a curriculum navigation target; complete this lesson's mastery gate first.
