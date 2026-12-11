# contextlib — Resource Composition and Cleanup Recipes

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC07-Object-Copying-Context-and-Resource-Composition/`  
**File:** `18-contextlib-resource-composition-and-cleanup-recipes.md`  
**Teaching baseline:** Python 3.13; standard library only.  
**Suggested study time:** 4–6 hours, plus independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a dataset validation job that opens five input files, creates a temporary workspace, and prepares a report. The third input file cannot be opened. What should happen to the first two files? What should happen to the workspace? Should the job continue, or fail without producing a successful report? If closing one file fails, should the other cleanup operations still be attempted?

Resource management is more than calling `close()` at the end of a successful function. A reliable system must define who acquires resources, who owns them, when their lifetime ends, what happens when an intermediate step fails, and how failures become observable. Python's `contextlib` module supplies reusable tools for expressing those decisions.

This is the final technical lesson of Module 14. It builds on Module 06, particularly `05-with-statement-resource-lifetime-and-file-handle-cleanup.md`, and the context-manager coverage of Module 12. We revisit only the language mechanisms necessary for practical composition. Use 14.09 for temporary filesystem resources, 14.20 for database transaction semantics, 14.15/19 for network-response ownership, and 14.16 for context-local bindings and the distinction between object reachability and resource lifetime. The next scheduled curriculum file is the module's integrated file-and-time toolkit project. Comprehensive custom context-manager design, generator internals, asynchronous cancellation and concurrency belong to their designated modules.

### Prerequisite diagnostic

Predict these outcomes before reading the explanations.

1. A file is opened successfully. An exception is raised before an explicit `close()` statement. Will the statement necessarily execute?
2. A `with` body raises an exception. Does the resource's exit method receive it?
3. Two nested `with` statements acquire A then B. Which exits first?
4. If the second acquisition raises before completing, does its context manager automatically receive an exit call?
5. Does closing a database connection necessarily commit a transaction?
6. Can a generator pause at `yield`, preserving its local variables?
7. Does a weak reference guarantee timely release of a file handle?
8. Is an `assert` a reliable check for external input under `python -O`?

Readiness: an ordinary later statement may be skipped; `__exit__` receives exception details; B exits first; an unsuccessful entry must take responsibility for its own partial acquisition; closing and committing are distinct; generators suspend and resume; weak references are not resource managers; assertions may be removed. If any answer is unclear, review Module 06 and the corresponding prior lesson before the lab.

### Objectives and evidence

| Objective | Observable evidence |
|---|---|
| Explain resource ownership and borrowing | Draw lifetimes for a file, workspace and dependent report. |
| Apply the context-manager protocol | Trace normal exit, body failure and entry failure. |
| Write a generator-based context manager | Demonstrate exactly one yield and `finally` on success and error. |
| Choose `closing`, `nullcontext` or `suppress` | Defend ownership and exception policy with a small test. |
| Compose a variable number of resources | Use `ExitStack` and verify reverse-order exit. |
| Handle partial acquisition | Open a real file, fail opening the next one, verify the first is closed. |
| Transfer cleanup ownership | Use `pop_all()` and prove the new owner closes resources. |
| Separate cleanup and processing guarantees | Demonstrate a cleanup exception and inspect its chain. |
| Build a bounded ingestion component | Pass real-file, failure and non-mutation tests. |

### Environment and safety

Use Python 3.13 in a private authorized scratch directory. Check `python --version` (on Windows, `py -3.13 --version` if available). Copy numbered demonstrations into separate scripts. No third-party packages, credentials, network calls, production data, administrator privileges or changes to system permissions are needed. Avoid script names `contextlib.py`, `tempfile.py`, `io.py`, `sqlite3.py`, `unittest.py`, `copy.py` and `pathlib.py`. These can shadow standard-library modules.

Every file example uses a temporary workspace. Do not substitute paths to important files, symlinks in shared directories or real secrets. The lab assumes a trusted, stationary fixture directory and trusted resource factories. Filename validation is not protection against hostile filesystem races. Never rely on garbage collection to complete a transaction, release a lock or finalize an important output. Cleanup attempts can themselves fail; report that failure rather than claiming all resources were released. Avoid testing abrupt process termination or permission changes on important systems. Keep scratch scripts and evidence outside the curriculum tree.

## 2. Resource lifetime, ownership and the `with` protocol

A **resource** is a capability acquired by an application that has a lifecycle beyond ordinary arithmetic: an open file, a database connection, a socket, a temporary directory, a lock, a leased device or a transaction. A Python object may represent a resource without exclusively owning it. Closing the representation may affect another user of that resource.

An **owner** is responsible for ending a lifetime according to its contract. A **borrower** may use the resource while the owner keeps it valid. A **transfer** changes the responsible owner. These are design conventions; Python does not enforce them as a general ownership type system.

```text
create workspace W -------------------------- remove W
    open file A ------------------------ close A
        open file B --------------- close B
             validate / calculate
```

The dependent resources must end first. A file located inside a workspace should be closed before deleting the workspace. A cursor should normally finish before its connection closes. A transaction should complete before the owning connection is released. Do not confuse lexical scope with automatic object destruction: a local name can escape by being returned, or an object can stay reachable after its underlying file is closed.

### The protocol

A synchronous context manager implements `__enter__(self)` and `__exit__(self, exc_type, exc_value, traceback)`. Entry returns the value bound after `as`, which need not be the manager itself. Exit receives three `None` values when no exception is active, including ordinary return or break from the body. When an exception escapes the body, exit receives its type, object and traceback. A truthy exit return may suppress that exception; a falsey return allows it to propagate. Exit can also raise a new exception. A successful entry is the prerequisite for the normal `with` exit guarantee; failures inside entry need their own cleanup strategy. If assignment to the `as` target fails after successful entry, exit still runs.

A conceptual trace, not a complete implementation of Python's special-method lookup:

```text
manager expression evaluated
    enter called
        entry failure -> entry is responsible for partial acquisition
        successful entry -> bind value and execute body
            normal completion -> exit(None, None, None)
            exceptional completion -> exit(type, value, traceback)
                truthy return -> suppress exception
                falsey return -> propagate exception
                exit raises -> propagate cleanup failure (with exception context)
```

### Demonstration 1 — inspect the protocol

```python
class Trace:
    def __enter__(self):
        print("enter")
        return "borrowed value"

    def __exit__(self, exc_type, exc, tb):
        print("exit", exc_type.__name__ if exc_type else "normal")
        return False

with Trace() as value:
    print(value)
try:
    with Trace():
        raise ValueError("synthetic failure")
except ValueError:
    print("caller observed error")
```

Expected output:

```text
enter
borrowed value
exit normal
enter
exit ValueError
caller observed error
```

Trace the exception path: the error does not cause entry to run again, and exit does not need to re-raise the exception explicitly when it returns false. A class-based manager is appropriate when state and reusable behavior justify a class. A generator-based manager is often simpler for a single acquisition/use/release pattern.

### Demonstration 2 — a real nested lifetime

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / "demo.txt"
    path.write_text("42\n", encoding="utf-8")
    with path.open(encoding="utf-8") as handle:
        print(handle.read().strip(), handle.closed)
    print("file closed:", handle.closed)
print("workspace removed:", not Path(folder).exists())
```

Expected output:

```text
42 False
file closed: True
workspace removed: True
```

The outer manager owns the directory, the inner one owns a file handle. The path object is just a description of a location; it still exists as a Python object after the filesystem directory is removed. Closing a file does not normally delete its contents. Temporary-directory cleanup does delete the private fixture. Test each property independently.

## 3. Generator-based context managers with `contextmanager`

`@contextlib.contextmanager` converts a generator function into a factory that creates synchronous context-manager objects. The generator performs setup before its first `yield`, exposes a value while the caller's body executes, then resumes to perform teardown. If an exception escapes the body, the exception is delivered to the suspended generator at the yield point. This makes a `try/finally` around the yield an appropriate structure for mandatory release. An `except` clause that handles an error and completes normally can unintentionally suppress it.

A generator context manager must reach exactly one yield when entry succeeds. Zero yields produces a runtime failure at entry; an additional yield during exit also violates the contract. Each created instance is normally single-use; call the factory again for a new scope. Do not use `yield` as a loop for producing a sequence of independently managed resources in one manager.

| Stage | State of generator | Resource responsibility |
|---|---|---|
| Factory called | Generator created, body not yet advanced | No acquisition assumed yet |
| Entry | Execute until yield | Acquire and arrange cleanup |
| Body | Generator suspended | Caller borrows exposed resource |
| Exit | Resume or deliver body exception | Release; preserve intended exception policy |
| Finished | Generator completed or failed | Cannot re-enter the same manager instance |

### Demonstration 3 — a reusable timer scope

```python
from contextlib import contextmanager

@contextmanager
def measured(label, clock, events):
    start = clock()
    try:
        yield
    finally:
        events.append((label, clock() - start))

# Deterministic fake clock for learning; use time.perf_counter in real timing.
values = iter([10, 14, 20, 27])
events = []
with measured("success", lambda: next(values), events):
    pass
try:
    with measured("failure", lambda: next(values), events):
        raise ValueError("bad record")
except ValueError:
    print("propagated")
print(events)
```

Expected output:

```text
propagated
[('success', 4), ('failure', 7)]
```

Here the fake clock returns integer units. In a real elapsed-duration wrapper select a monotonic clock (14.05) and document units. The recorder is an ordinary list for this small example; unbounded diagnostic retention is not appropriate for a long-running service. Also consider the failure of the recorder itself: `finally` does not magically make the clock or append infallible. A cleanup error may change the final exception.

### Demonstration 4 — catch, record and re-raise

```python
from contextlib import contextmanager

@contextmanager
def diagnostic(events):
    try:
        yield
    except ValueError:
        events.append("invalid record")
        raise
    finally:
        events.append("scope ended")

events = []
try:
    with diagnostic(events):
        raise ValueError("fixture")
except ValueError:
    print("error reached caller")
print(events)
```

Expected output:

```text
error reached caller
['invalid record', 'scope ended']
```

Removing the bare `raise` would turn the `ValueError` into a handled exception. That may be appropriate for an intentional recovery contract, but it is wrong for diagnostics alone. Do not return from `finally` to hide a failure. Avoid catching every `BaseException` merely to report success. A cleanup scope must also operate when a `KeyboardInterrupt` is unwinding normally, although no context manager can guarantee cleanup after process destruction, power loss or a second interruption during cleanup.

### Demonstration 5 — detect the yield-contract violations

```python
from contextlib import contextmanager

@contextmanager
def never():
    if False:
        yield

@contextmanager
def twice():
    yield 1
    yield 2

for factory in (never, twice):
    try:
        with factory():
            pass
    except RuntimeError:
        print(factory.__name__, "rejected")
```

Expected output:

```text
never rejected
twice rejected
```

A context-manager factory is not a general iterator adapter. If a resource must be acquired in multiple steps, protect each step as soon as it succeeds. Consider a manager that opens A and then attempts B before its first yield. A `try/finally` located only after both opens does not protect A from a failure opening B. Use a nested `with` or a local `ExitStack` during entry instead. Section 6 demonstrates the dynamic version.

## 4. Adapters: `closing`, `nullcontext` and `suppress`

These are distinct tools, not interchangeable shortcuts.

| API | Inputs | Value / exit behavior | Typical use |
|---|---|---|---|
| `closing(thing)` | Object with a callable `close()` | Entry returns thing; exit calls `thing.close()` | Own a closeable object without relying on its context-manager semantics |
| `nullcontext(enter_result=None)` | Optional object to expose | Entry returns object; no release or suppression | Optional scope or borrowed resource |
| `suppress(*exceptions)` | Exception types | No useful entry value; intentionally handles matching errors | A very narrow, explicitly recoverable operation |

`closing` does not check whether the object has already been closed, automatically commit it, or promise that closure succeeds. If `close()` raises, the caller must handle the resulting failure. Prefer the native manager when its exit behavior is the desired contract. Some native managers do not close; SQLite is an important example.

### Demonstration 6 — adapt a close-only resource

```python
from contextlib import closing

class Reader:
    def __init__(self):
        self.closed = False
    def close(self):
        self.closed = True

reader = Reader()
try:
    with closing(reader) as owned:
        print("same object:", owned is reader)
        raise ValueError("processing failed")
except ValueError:
    print("failure propagated")
print("closed:", reader.closed)
```

Expected output:

```text
same object: True
failure propagated
closed: True
```

This demonstration uses a teaching object with a Boolean flag, not an OS descriptor. The guided lab uses actual files. Do not infer descriptor cleanup from a simulated object alone.

### Demonstration 7 — own a path, borrow an existing file

```python
from contextlib import nullcontext
from pathlib import Path
from tempfile import TemporaryDirectory

# A deliberately narrow interface: Path or trusted open text stream.
def first_line(source):
    scope = source.open(encoding="utf-8") if isinstance(source, Path) else nullcontext(source)
    with scope as stream:
        return stream.readline().rstrip("\n")

with TemporaryDirectory() as folder:
    path = Path(folder) / "data.txt"
    path.write_text("sample\nsecond\n", encoding="utf-8")
    print(first_line(path))
    with path.open(encoding="utf-8") as borrowed:
        print(first_line(borrowed), borrowed.closed)
        print(borrowed.readline().strip())
    print(borrowed.closed)
```

Expected output:

```text
sample
sample False
second
True
```

Notice that borrowing does not guarantee an unchanged file position. The contract consumes one line, and the owner closes the file. This tiny demonstration assumes bounded trusted text; `readline()` without a limit is not an untrusted-input memory budget. When designing a public API, validate which kinds of streams are accepted and document position, encoding, ownership and failure behavior. An arbitrary object may execute custom code during method invocation.

### Demonstration 8 — narrowly scoped suppression

```python
from contextlib import suppress
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as folder:
    path = Path(folder) / "optional.tmp"
    with suppress(FileNotFoundError):
        path.unlink()
    print("optional file absent:", not path.exists())
    try:
        with suppress(FileNotFoundError):
            raise PermissionError("simulated permission denial")
    except PermissionError:
        print("permission failure visible")
```

Expected output:

```text
optional file absent: True
permission failure visible
```

An absent optional scratch file satisfies the desired end condition. A permission failure does not establish absence. Never extend this to `suppress(Exception)` around the complete ingestion pipeline. That could hide missing required input, parse failures and failed output publication. In production, a missing file may also reflect an absent parent directory or an incorrect path; choose suppression only when the entire relevant missing-path condition is acceptable.

Python 3.12 and later also support selective suppression of matching members of exception groups. The remaining exceptions still propagate. Advanced concurrent exception-group handling is deferred.

### Demonstration 9 — selective group suppression (version awareness)

```python
from contextlib import suppress

try:
    with suppress(ValueError):
        raise ExceptionGroup("fixture", [ValueError("optional"), OSError("required")])
except ExceptionGroup as remaining:
    print([type(item).__name__ for item in remaining.exceptions])
```

Expected output on Python 3.13:

```text
['OSError']
```

This is a synthetic group, not a recommendation to suppress `ValueError` generally. The unsuppressed member remains an error. Nested groups require additional reasoning about group structure, handled types and logging.

## 5. Dynamic resource composition with `ExitStack`

A fixed number of resources can be managed by nested `with` statements or one statement with multiple managers. A configurable input batch requires a variable number of lifetimes. `ExitStack()` provides a dynamic collection of exit operations. Add an exit as soon as responsibility is acquired, and unwind the registered operations in reverse registration order. This resembles nested scopes, but the structure is assembled at runtime.

```text
stack initially empty
enter A successfully -> [exit A]
enter B successfully -> [exit A, exit B]
enter C fails        -> [exit A, exit B]
unwind               -> exit B, exit A
```

C must clean up any internal partial work that occurred before it failed to enter. The stack cannot release a resource it never successfully acquired or registered. Creating a resource before an active stack, then registering it much later, creates a failure gap. Prefer acquiring inside a protected scope.

| API on `ExitStack` | Return | Behavior and caveat |
|---|---|---|
| `enter_context(cm)` | Entry result | Calls the manager's entry; records its exit after successful entry |
| `callback(function, /, *args, **kwargs)` | Original function | Stores an ordinary cleanup call; receives no exception details and cannot suppress by return value |
| `push(exit)` | Passed object | Registers a manager's exit or an exit-shaped callable; does not call entry |
| `pop_all()` | New stack | Moves pending cleanup registrations to another stack without running them |
| `close()` | `None` on success | Runs pending exits immediately, as a normal exit initially |
| `__enter__()` / `__exit__()` | Stack / suppression indicator | Implements scope entry and unwinding with current exception state |

If an invalid object lacking the required context-manager protocol is passed to `enter_context`, Python 3.11+ raises `TypeError`. An entry method can itself raise any exception appropriate to that resource. Do not assume `TypeError` always means a missing protocol; inspect the traceback. Cleanup callbacks hold references to the callables and bound arguments until removed or invoked. Garbage collecting an `ExitStack` is not a reliable trigger for its callbacks.

### Demonstration 10 — fixed and dynamic scopes have the same ordering

```python
from contextlib import ExitStack, contextmanager

@contextmanager
def tracked(name, events):
    events.append("enter " + name)
    try:
        yield name
    finally:
        events.append("exit " + name)

fixed = []
with tracked("A", fixed), tracked("B", fixed):
    fixed.append("work")
dynamic = []
with ExitStack() as stack:
    for name in ("A", "B"):
        stack.enter_context(tracked(name, dynamic))
    dynamic.append("work")
print(fixed)
print("same order:", fixed == dynamic)
```

Expected output:

```text
['enter A', 'enter B', 'work', 'exit B', 'exit A']
same order: True
```

The fixed form is often more readable when the count is statically known. The dynamic form keeps acquisition, work and cleanup aligned when the resource count varies. A stack does not necessarily represent an application's entire dependency graph; register dependencies in the proper order.

### Demonstration 11 — mix callbacks with entered managers

```python
from contextlib import ExitStack
from io import StringIO

messages = []
with ExitStack() as stack:
    stack.callback(messages.append, "last cleanup")
    stream = stack.enter_context(StringIO("abc"))
    stack.callback(messages.append, "first cleanup")
    print(stream.read())
print(messages, stream.closed)
```

Expected output:

```text
abc
['first cleanup', 'last cleanup'] True
```

The stream closes between the two append callbacks. Its closure is checked separately. An ordinary callback cannot suppress a body error merely by returning `True`. In contrast, an exit-shaped function registered via `push()` may suppress an active exception. Use ordinary callbacks for ordinary cleanup; choose exception-aware exits deliberately.

## 6. Partial acquisition, exceptions and cleanup ordering

The most important failure case is not necessarily a failed body. Setup itself is work. Suppose opening file A succeeds and opening B raises `FileNotFoundError`. A is a live resource even though the business operation never started. With an `ExitStack` scope already active, A's exit is registered and will be invoked. If B allocates something internally before raising, B's manager is responsible for cleaning that partial state.

### Demonstration 12 — actual two-file acquisition failure

```python
from contextlib import ExitStack, contextmanager
from pathlib import Path
from tempfile import TemporaryDirectory

handles = []
events = []

@contextmanager
def tracked_open(path):
    events.append("attempt " + path.name)
    with path.open(encoding="utf-8") as stream:
        handles.append(stream)
        events.append("open " + path.name)
        try:
            yield stream
        finally:
            events.append("exit " + path.name)

with TemporaryDirectory() as folder:
    root = Path(folder)
    (root / "first.txt").write_text("7\n", encoding="utf-8")
    try:
        with ExitStack() as stack:
            stack.enter_context(tracked_open(root / "first.txt"))
            stack.enter_context(tracked_open(root / "missing.txt"))
            events.append("work")
    except FileNotFoundError:
        print("missing input")
    print(events)
    print([handle.closed for handle in handles])
```

Expected output:

```text
missing input
['attempt first.txt', 'open first.txt', 'attempt missing.txt', 'exit first.txt']
[True]
```

The first file's actual closed property is checked even though the trace event occurs before the underlying file context exits. The missing file never enters, so there is no registered exit for it. No processing begins. This design intentionally acquires all required files before processing; later we contrast sequential opening as a lower-resource alternative.

### Demonstration 13 — protect work performed inside entry

```python
from contextlib import ExitStack, contextmanager
from io import StringIO

streams = []

@contextmanager
def prepared(fail):
    with ExitStack() as setup:
        stream = setup.enter_context(StringIO("sample"))
        streams.append(stream)
        if fail:
            raise ValueError("setup failed after acquisition")
        yield stream

try:
    with prepared(True):
        print("unreachable")
except ValueError:
    print("setup failed")
with prepared(False) as stream:
    print(stream.read())
print([item.closed for item in streams])
```

Expected output:

```text
setup failed
sample
[True, True]
```

The inner stack surrounds both entry preparation and the yield. If validation fails before yield, the caller's manager has not entered successfully, but the inner stack still unwinds. There is no need to invoke a manager's `__exit__` manually after an unsuccessful `__enter__`. The manager should own its partial state. If a legacy class has an entry routine with internal validation, a local stack and `push(self)` can protect the portion that its exit understands; ensure the exit can handle partial state and does not suppress setup failure unexpectedly.

### Demonstration 14 — exception state changes during unwinding

```python
from contextlib import ExitStack

events = []

def outer_exit(exc_type, exc, tb):
    events.append("outer sees " + (exc_type.__name__ if exc_type else "normal"))
    return False

def inner_exit(exc_type, exc, tb):
    events.append("inner sees " + exc_type.__name__)
    return exc_type is ValueError

with ExitStack() as stack:
    stack.push(outer_exit)
    stack.push(inner_exit)
    raise ValueError("intentionally handled fixture")
print(events)
```

Expected output:

```text
['inner sees ValueError', 'outer sees normal']
```

The inner exit suppressed the body exception; the outer exit sees normal completion. This is why putting a broad suppressing scope inside a transaction may accidentally allow a commit. The stack models nested exit semantics, not a frozen record of the original body error. The example intentionally demonstrates suppression; ordinary ingestion must not do it. Prefer narrow policies and test actual persisted state when transactions are involved.

### Demonstration 15 — cleanup itself can fail

```python
from contextlib import ExitStack

events = []

def fail_cleanup():
    events.append("failing cleanup")
    raise OSError("synthetic cleanup failure")

try:
    with ExitStack() as stack:
        stack.callback(events.append, "earlier cleanup attempted")
        stack.callback(fail_cleanup)
        raise ValueError("synthetic body failure")
except OSError as error:
    print(type(error).__name__, type(error.__context__).__name__)
print(events)
```

Expected output:

```text
OSError ValueError
['failing cleanup', 'earlier cleanup attempted']
```

The stack attempts earlier cleanup even when a later-registered exit raises during ordinary Python unwinding. The final exception can be the cleanup failure; the original error can appear in its exception context. Multiple failing exits and deliberate exception suppression complicate chains. Do not claim that the stack collected every failure into an `ExceptionGroup` or that all resources were successfully released. Log or report the appropriate chain without exposing secrets. If a resource's close operation fails, determine its actual state before any safe retry; blind retries may be harmful or unsupported.

## 7. Ownership transfer and reusable resource recipes

Sometimes a factory must acquire several resources atomically in the sense of *either returning a usable owned bundle or cleaning up the acquired subset*. This is not database atomicity. An `ExitStack` is useful for that factory's provisional cleanup. `pop_all()` moves the exit registrations to a new stack. The old stack becomes empty, and no cleanup runs at the transfer point. The recipient must take responsibility for closing the new stack. Avoid passing around an undocumented naked stack.

### Demonstration 16 — transfer responsibility explicitly

```python
from contextlib import ExitStack
from io import StringIO

with ExitStack() as provisional:
    a = provisional.enter_context(StringIO("A"))
    b = provisional.enter_context(StringIO("B"))
    owner = provisional.pop_all()
    # Enter the returned stack immediately, while we still control the scope.
    with owner:
        provisional.close()  # The old stack has no registrations now.
        print(a.read() + b.read(), a.closed, b.closed)
    print(a.closed, b.closed)
```

Expected output:

```text
AB False False
True True
```

Here the new owner has a shorter lexical lifetime than the old stack; the technique proves transfer without intentionally leaking resources. A factory can return the new owner together with borrowed values, but the caller must enter/close it even when later setup fails. Do not `pop_all()` and discard the result unless disarming the callbacks is the deliberately documented operation (for example, successful transfer to another already established owner or cancellation of a rollback-only action). A `close()` invoked later outside the exception scope does not pass a previous body exception into registered exits. That difference matters for commit/rollback managers.

### Recipe A — close a database after completing a transaction

The transaction manager of a Python `sqlite3.Connection` and the lifetime of the connection serve different purposes. Enter a closing scope first, then the transaction context. On exit, the transaction handles success or failure before the outer close. Use explicit transaction configuration as in 14.20. Do not register a generic commit callback that runs even after a failed body.

### Demonstration 17 — database lifecycle composition

```python
import sqlite3
from contextlib import ExitStack, closing

with ExitStack() as owner:
    connection = owner.enter_context(closing(sqlite3.connect(":memory:", autocommit=False)))
    with connection:
        with closing(connection.execute("CREATE TABLE samples (n INTEGER)")):
            pass
    try:
        with connection:
            with closing(connection.execute("INSERT INTO samples VALUES (?)", (7,))):
                raise ValueError("cancel batch")
    except ValueError:
        pass
    with connection:
        with closing(connection.execute("SELECT COUNT(*) FROM samples")) as cursor:
            print(cursor.fetchone()[0])
try:
    connection.execute("SELECT 1")
except sqlite3.ProgrammingError:
    print("connection closed")
```

Expected output:

```text
0
connection closed
```

A transaction rollback does not undo writes to a separate file, network requests or arbitrary callbacks. This example checks both logical database state and connection state independently. Module 14.20 owns deeper commit failure and recovery coverage.

### Recipe B — temporarily bind diagnostic context

A context variable token is a restoration capability, not a resource that owns a file. Use a small generator manager to set the binding, yield, then reset in `finally`, as taught in 14.16. Register it before entering dependent resources when their diagnostics should use the label. Ensure the token is reset within the appropriate execution context. Do not use context-local state as an authorization mechanism.

### Recipe C — optional output destination

If a caller provides an open output stream, use `nullcontext` when the contract is borrowing. If the function opens a private output itself, use its native manager. Both branches should document who flushes, closes and publishes the output. A successful close is not proof of crash durability; publication and fsync policy belong to the filesystem design. Use a temporary file in the destination directory and safe replacement where appropriate (14.17), but do not assume all failures are rollbackable.

### Recipe D — testing and asynchronous bridges

`unittest.TestCase.addCleanup(function, *args, **kwargs)` registers per-test cleanup in reverse order; `enterContext(cm)` enters a manager and arranges its exit. These are useful when setup fails after a resource was acquired. `enterContext` registers exit as a later cleanup with normal-exit arguments; it does not pass a test-body exception to the manager. Use a real transaction scope when exception-aware commit/rollback behavior is required. Tests should still inspect resource state rather than rely on a cleanup registration existing. `ContextDecorator` supports context-manager use as a function decorator when a suitable reusable manager is available; `contextmanager` factories also support decorator usage with new generator instances per invocation. Avoid decorating functions with hidden expensive or suppressing behavior.

`asynccontextmanager`, `aclosing`, `AsyncExitStack` and asynchronous `nullcontext` are available in the teaching baseline. They apply corresponding lifecycle ideas to `async with` and awaitable cleanup. An asynchronous stack can combine synchronous and asynchronous exits using the appropriate entry method; `aclose()` rather than `close()` is used to unwind it explicitly. Cancellation can interrupt awaited cleanup, and task context matters. Full cancellation-safe design and asynchronous API clients are deferred to Module 19 and the dedicated async context-manager lesson. Do not use a synchronous `ExitStack` to invoke async exits.

`redirect_stdout` and `redirect_stderr` temporarily change Python's global stream bindings. `chdir` temporarily changes the process working directory. They are useful in restricted single-threaded examples but are unsuitable as general per-request isolation mechanisms. They affect shared state; Python stream redirection is not OS-level descriptor redirection. Prefer explicit output and absolute/configured paths rather than process-global changes.

## 8. Complexity, engineering decisions and troubleshooting

Let `n` be the number of acquired resources and `B` the total number of input bytes. Stack registration and unwinding require operations proportional to `n` (excluding resource-specific costs); stored callbacks consume memory proportional to their count and retained arguments. In CPython the implementation uses a deque internally, but clients should depend on the documented LIFO behavior, not private fields. Closing a database or flushing a file can dominate stack overhead; cleanup costs depend on the resource and environment.

Opening all files up front consumes `O(n)` simultaneously open handles. A sequential loop can use `O(1)` simultaneously open input handles if no dependencies require all handles to remain live. It can also fail halfway through processing, so partial reports or side effects must be considered separately. A cap on file count is not a cap on bytes, CPU time or system-wide file descriptors. A cap on bytes is not a guarantee of bounded elapsed time for a blocking filesystem.

### Demonstration 18 — measure bookkeeping, not filesystem speed

```python
from contextlib import ExitStack
from timeit import repeat


def callback(value, target):
    target.append(value)


def run_stack(n):
    result = []
    with ExitStack() as stack:
        for i in range(n):
            stack.callback(callback, i, result)
    return result

for n in (8, 64):
    result = run_stack(n)
    print(n, result == list(range(n - 1, -1, -1)))
    best = min(repeat(lambda: run_stack(n), number=100, repeat=3))
    print(f"best batch seconds: {best:.9f}")
```

Expected properties: for both sizes the order check prints `True`; each duration is a finite nonnegative measurement. Exact timing depends on the host. The workload includes constructing lists, registering and invoking callbacks, and scope entry/exit. It is not a benchmark of file descriptors, database connections, memory or production latency. Report the environment and repetitions. Do not derive an exact complexity class from two samples. Compare only workloads with equivalent semantics.

| Symptom | Likely mechanism | Diagnostic / correction |
|---|---|---|
| File still open after failure opening another | Acquisition outside protected scope | Trace each successful entry and inspect `.closed` after failure |
| Error silently disappears | Generator caught without re-raising, or truthy exit | Inject a body error and assert the caller receives it |
| `RuntimeError` on entry/exit | Zero or multiple yields, or generator contract violation | Run one successful and one failing scope; inspect traceback |
| Closing borrowed stream breaks caller | Unclear owner | Use `nullcontext`; document position changes |
| Cleanup order wrong | Wrong registration order | Compare expected reverse list with actual events |
| Callback raises and earlier work is not undone | Cleanup not equivalent to rollback | Identify transactional and external effects separately |
| `pop_all()` followed by leaked handles | New owner not closed | Trace the returned stack and exercise failure after transfer |
| Output closes before dependent operation | Inverted scopes | Register longer-lived dependency first |
| Unexpected commit | Inner manager suppressed exception | Test durable database state and propagation |
| Cleanup error replaces processing error | Exit raised | Inspect exception context and preserve failure evidence |
| Growing handle count | Unbounded batch or retained owners | Enforce count limit and measure active resource count |

### Practical decision procedure

First ask whether the object already has the desired native context-manager semantics. If yes, use `with`. If it only needs a synchronous close, consider `closing`. If it is borrowed, do not take ownership; `nullcontext` expresses the no-op scope. If you need setup and teardown around one region, write a generator context manager with a precise exception policy. If the resource set is dynamic or partial acquisition is possible, use `ExitStack` and register each successful entry. If a known exception legitimately represents the desired outcome, suppress that specific exception only around the relevant operation. Keep resource ownership in the smallest layer that can enforce it.

In AI engineering, a training-data ingestion job may open multiple input shards, acquire a temporary cache directory and prepare validation metadata. A model evaluation worker may borrow a shared client rather than create and close it for every item. A local experiment runner may manage a lock and a database transaction. These examples differ in resource semantics; a stack composes lifetimes but does not know GPU memory guarantees, distributed lease semantics or transaction recovery requirements. Use the actual library's lifecycle contract and test the specific failure modes. Avoid adding a general-purpose abstraction when two fixed `with` statements express the design clearly.

## 9. Guided practical lab — bounded multi-file reading with failure-safe ownership

**Difficulty:** intermediate. **Objective:** acquire a variable number of required input files; calculate a deterministic report; release all acquired handles on ordinary success or failure; preserve the original failure when cleanup succeeds. The output is an immutable data snapshot, not a bundle of live file handles. Use Python 3.13 and the standard library. This lab builds on the earlier lessons for file paths, exceptions, validation, dataclasses and aggregation. It is not a general-purpose file ingestion service.

### 9.1 Problem and architecture

A local feature-engineering job receives a list of numeric partitions. Each file contains synthetic nonnegative integer observations, one per line. The job should either report the complete selected batch or raise a meaningful failure. It must not silently skip missing inputs, produce a partial report on malformed content or modify any input. There is no output file; the caller receives data only after the resource scope exits successfully.

```text
trusted workspace + partition names
                |
                v
       validate entire name list (no I/O yet)
                |
                v
     enter dynamic resource scope (ExitStack)
        | open A, register A
        | open B, register B
        | ...
                v
       read at most 257 bytes per input
       parse strict line grammar
       calculate per-file summary
                |
                v
       unwind all acquired inputs in LIFO order
                |
                v
       return immutable aggregate report
```

The design intentionally keeps all handles open until the batch has been read. This is a pedagogical all-input acquisition policy, not a universal recommendation. It ensures a missing later file prevents any read in this particular implementation. It does not guarantee a consistent filesystem snapshot; another process could change contents after acquisition. A large production ingestion job may instead use sequential opening, a bounded concurrent pool, or a snapshot-aware storage backend.

### 9.2 Input and output contract

| Input / field | Accepted policy |
|---|---|
| `root` | A native `Path` to an authorized, private, stationary fixture directory; caller owns it |
| `names` | Exact list or tuple of 1–8 distinct exact strings, in desired processing order |
| Name grammar | `part-00.txt` through `part-99.txt`, ASCII, lowercase, exactly two digits |
| File kind | Caller supplies ordinary regular files; no symlinks, devices, FIFOs, hostile or concurrently modified files |
| Contents | ASCII decimal integers (1–4 digits), separated by LF (`\n`); optional final LF; empty file valid |
| File size | 0–256 bytes inclusive; read 257 bytes at most to detect excess |
| Invalid content | Blank line, CRLF, sign, whitespace, non-ASCII byte or more than four digits rejected |
| Opener | Trusted callable taking `(Path, "rb")` and returning a synchronous context manager for a bounded-reading binary stream; native `open` by default; must not suppress failures |
| Output | Frozen `BatchReport` of frozen `FileSummary` records, integer count and total, minimum/maximum or `None` if empty |
| Error policy | Fail fast; propagate file/cleanup errors; raise `ValueError` for invalid names or data; no successful partial result |

Leading zeros are valid. For example `0007` represents 7. A single `\n` is a blank row, not an empty file. Removing only one optional terminal LF means `7\n\n` remains invalid. The deliberately narrow grammar avoids platform-specific filename and newline ambiguity, but does not authorize arbitrary filesystem access. The caller must create the trusted workspace; do not present this example as a sandbox for hostile paths. An injectable opener is a test seam for trusted code, not a plugin API for untrusted callables.

Output order equals input-name order. Each `FileSummary` contains `name`, `count`, `total`, `minimum`, and `maximum`. The outer tuple and its scalar fields are immutable; the frozen dataclasses prevent ordinary field assignment. This is an application-level snapshot contract, not protection against code deliberately bypassing the object model. Returning an open stream would be a different ownership contract. Aggregate minimum and maximum are across all observations, not across file totals. Empty files contribute count and total zero and no extrema. No floating-point rounding occurs.

Example fixture:

| Name | Exact bytes | Expected count | Total | Min | Max |
|---|---|---:|---:|---:|---:|
| `part-00.txt` | `b"7\n2\n"` | 2 | 9 | 2 | 7 |
| `part-01.txt` | `b""` | 0 | 0 | None | None |
| `part-02.txt` | `b"0003\n9"` | 2 | 12 | 3 | 9 |
| Batch | In the order shown | 4 | 21 | 2 | 9 |

Trace the first file: decode the two tokens using `int`, update count from 0 to 1 to 2, total from 0 to 7 to 9, minimum from absent to 7 to 2, maximum from absent to 7 to 7. The empty file contributes no extrema. Each summary is constructed independently; aggregate extrema come from nonempty summaries.

### 9.3 Implementation — save as `partition_reader.py`

```python
from contextlib import ExitStack, contextmanager
from dataclasses import dataclass
from pathlib import Path
import re

MAX_FILES = 8
MAX_BYTES = 256
NAME = re.compile(r"part-[0-9]{2}\.txt")
ROW = re.compile(rb"[0-9]{1,4}")


@dataclass(frozen=True)
class FileSummary:
    name: str
    count: int
    total: int
    minimum: int | None
    maximum: int | None


@dataclass(frozen=True)
class BatchReport:
    files: tuple[FileSummary, ...]
    count: int
    total: int
    minimum: int | None
    maximum: int | None


def validate_names(names):
    if type(names) not in (list, tuple):
        raise ValueError("names must be a list or tuple")
    if not 1 <= len(names) <= MAX_FILES:
        raise ValueError("expected 1 to 8 input names")
    result = tuple(names)
    for name in result:
        if type(name) is not str or NAME.fullmatch(name) is None:
            raise ValueError("invalid partition name")
    if len(set(result)) != len(result):
        raise ValueError("duplicate partition name")
    return result


@contextmanager
def open_batch(root, names, *, opener=open):
    if not isinstance(root, Path):
        raise TypeError("root must be a native Path")
    safe_names = validate_names(names)
    with ExitStack() as stack:
        opened = []
        for name in safe_names:
            handle = stack.enter_context(opener(root / name, "rb"))
            opened.append((name, handle))
        yield tuple(opened)


def summarize(name, handle):
    data = handle.read(MAX_BYTES + 1)
    if len(data) > MAX_BYTES:
        raise ValueError(f"{name}: input exceeds byte limit")
    if data == b"":
        return FileSummary(name, 0, 0, None, None)
    if data.endswith(b"\n"):
        data = data[:-1]
    count = total = 0
    low = high = None
    for line_no, row in enumerate(data.split(b"\n"), 1):
        if ROW.fullmatch(row) is None:
            raise ValueError(f"{name}: invalid row {line_no}")
        value = int(row)
        count += 1
        total += value
        low = value if low is None else min(low, value)
        high = value if high is None else max(high, value)
    return FileSummary(name, count, total, low, high)


def read_report(root, names, *, opener=open):
    with open_batch(root, names, opener=opener) as opened:
        summaries = tuple(summarize(name, handle) for name, handle in opened)
        nonempty = tuple(item for item in summaries if item.count)
        report = BatchReport(
            summaries,
            sum(item.count for item in summaries),
            sum(item.total for item in summaries),
            min((item.minimum for item in nonempty), default=None),
            max((item.maximum for item in nonempty), default=None),
        )
    return report
```

The validation step takes a snapshot of the names before opening anything. The bounded list of file managers is owned by the stack; `opened` is only a collection of borrowed handles. `summarize` neither opens nor closes its borrowed input. Its narrow binary read contract assumes ordinary blocking file semantics: `read(n)` may return fewer than `n` at EOF, but a generic raw stream can return a short read before EOF, so do not reuse this implementation unchanged for sockets or nonblocking resources. The function keeps no raw input in the returned result. Parsing bytes with a deliberately tiny ASCII grammar avoids implicit newline translation and makes the byte budget unambiguous. Comprehensive binary representation and decoding are assigned to Module 15.

Notice that `return report` is outside the scope. If a close operation fails, the function raises instead of returning a success value. That is different from claiming cleanup was successful or rolling back external side effects. The stack attempts registered exits in order under ordinary exception unwinding; if a close raises after actually closing the file, the error still matters. The test seam's failure wrapper below deliberately models that case. If the real close fails before releasing its resource, the caller cannot assume closure.

Complexity: for `n` files with total bounded input `B`, validation and aggregation take `O(n)` work (fixed-length names); parsing requires `O(B)` work under the bounded row grammar; the stack and summaries require `O(n)` memory and open handles. The parser temporarily materializes one file and its split rows, so auxiliary parser memory is `O(max_file_bytes)` rather than constant independent of the size limit. Because all `n` files remain open, OS buffers and descriptor usage also grow with `n`. These are algorithm-level estimates, not total process-memory or elapsed-time guarantees. No operation is performed concurrently.

### 9.4 Guided smoke driver — save as `demo_partition_reader.py`

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from partition_reader import read_report

with TemporaryDirectory() as folder:
    root = Path(folder)
    fixture = {
        "part-00.txt": b"7\n2\n",
        "part-01.txt": b"",
        "part-02.txt": b"0003\n9",
    }
    for name, content in fixture.items():
        (root / name).write_bytes(content)
    report = read_report(root, list(fixture))
    print([(item.name, item.count, item.total) for item in report.files])
    print(report.count, report.total, report.minimum, report.maximum)
    print("unchanged:", all((root / name).read_bytes() == content for name, content in fixture.items()))
    try:
        read_report(root, ["part-00.txt", "part-99.txt"])
    except FileNotFoundError:
        print("missing required input")
print("workspace removed:", not root.exists())
```

Expected output:

```text
[('part-00.txt', 2, 9), ('part-01.txt', 0, 0), ('part-02.txt', 2, 12)]
4 21 2 9
unchanged: True
missing required input
workspace removed: True
```

The smoke driver proves some useful end states but does not prove all handles are closed in every path. The following tests retain references to actual file objects and inspect them after the call. This avoids an accidental pass because garbage collection closed a file after losing its final reference.

### 9.5 Automated tests — save as `test_partition_reader.py`

```python
from contextlib import contextmanager
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest

from partition_reader import open_batch, read_report, validate_names


class PartitionTests(unittest.TestCase):
    def setUp(self):
        self.workspace = TemporaryDirectory()
        self.addCleanup(self.workspace.cleanup)
        self.root = Path(self.workspace.name)
        self.events = []
        self.handles = []

    def write(self, number, data):
        name = f"part-{number:02d}.txt"
        (self.root / name).write_bytes(data)
        return name

    @contextmanager
    def tracked(self, path, mode):
        self.events.append("attempt " + path.name)
        handle = path.open(mode)
        self.handles.append(handle)
        try:
            with handle:
                self.events.append("open " + path.name)
                yield handle
        finally:
            self.events.append("closed " + path.name + " " + str(handle.closed))

    def assert_closed(self, expected_count):
        self.assertEqual(len(self.handles), expected_count)
        self.assertTrue(all(handle.closed for handle in self.handles))

    def test_success_order_and_values(self):
        a = self.write(0, b"7\n2\n")
        b = self.write(1, b"")
        c = self.write(2, b"0003\n9")
        report = read_report(self.root, [c, a, b], opener=self.tracked)
        self.assertEqual([item.name for item in report.files], [c, a, b])
        self.assertEqual((report.count, report.total, report.minimum, report.maximum), (4, 21, 2, 9))
        self.assertEqual((report.files[0].minimum, report.files[0].maximum), (3, 9))
        self.assertEqual(self.events[-3:], [f"closed {b} True", f"closed {a} True", f"closed {c} True"])
        self.assert_closed(3)
        self.assertEqual((self.root / a).read_bytes(), b"7\n2\n")

    def test_missing_second_file(self):
        a = self.write(0, b"7")
        with self.assertRaises(FileNotFoundError):
            read_report(self.root, [a, "part-99.txt"], opener=self.tracked)
        self.assertEqual(self.events, [f"attempt {a}", f"open {a}", "attempt part-99.txt", f"closed {a} True"])
        self.assert_closed(1)

    def test_missing_third_closes_reverse(self):
        a = self.write(0, b"7")
        b = self.write(1, b"9")
        with self.assertRaises(FileNotFoundError):
            read_report(self.root, [a, b, "part-99.txt"], opener=self.tracked)
        self.assertEqual(self.events[-2:], [f"closed {b} True", f"closed {a} True"])
        self.assert_closed(2)

    def test_invalid_names_before_any_open(self):
        a = self.write(0, b"1")
        for names in ([a, a], [a, "../outside.txt"], [a, False], [], [a, "PART-01.txt"], a):
            with self.subTest(names=names):
                with self.assertRaises(ValueError):
                    read_report(self.root, names, opener=self.tracked)
        self.assertEqual(self.events, [])
        self.assert_closed(0)

    def test_name_count_boundary(self):
        names = [self.write(i, b"1") for i in range(9)]
        try:
            report = read_report(self.root, names[:8], opener=self.tracked)
        except ValueError as error:
            self.fail(f"exact maximum must be accepted: {error}")
        self.assertEqual(report.count, 8)
        self.assert_closed(8)
        old_events = self.events[:]
        with self.assertRaises(ValueError):
            read_report(self.root, names, opener=self.tracked)
        self.assertEqual(self.events, old_events)

    def test_file_size_boundary(self):
        a = self.write(0, b"1\n" * 128)
        try:
            report = read_report(self.root, [a], opener=self.tracked)
        except ValueError as error:
            self.fail(f"exact byte maximum must be accepted: {error}")
        self.assertEqual((report.count, report.total), (128, 128))
        (self.root / a).write_bytes(b"1\n" * 128 + b"1")
        with self.assertRaisesRegex(ValueError, "byte limit"):
            read_report(self.root, [a], opener=self.tracked)
        self.assert_closed(2)

    def test_malformed_rows_close_every_handle(self):
        a = self.write(0, b"1\n")
        b = self.write(1, b"2\n\n")
        c = self.write(2, b"3\n")
        with self.assertRaisesRegex(ValueError, "row 2"):
            read_report(self.root, [a, b, c], opener=self.tracked)
        self.assertEqual(self.events[-3:], [f"closed {c} True", f"closed {b} True", f"closed {a} True"])
        self.assert_closed(3)

    def test_strict_grammar(self):
        fixtures = (b"\n", b"+1", b"-1", b"1\r\n", b"1 ", b"10000", b"\xff", b"1\n\n")
        for data in fixtures:
            with self.subTest(data=data):
                a = self.write(0, data)
                with self.assertRaises(ValueError):
                    read_report(self.root, [a])

    def test_all_empty_and_zero(self):
        a = self.write(0, b"")
        b = self.write(1, b"")
        report = read_report(self.root, (a, b))
        self.assertEqual((report.count, report.total, report.minimum, report.maximum), (0, 0, None, None))
        self.write(1, b"0000")
        report = read_report(self.root, [a, b])
        self.assertEqual((report.count, report.total, report.minimum, report.maximum), (1, 0, 0, 0))

    def test_body_exception_is_not_suppressed(self):
        a = self.write(0, b"1")
        with self.assertRaisesRegex(RuntimeError, "body"):
            with open_batch(self.root, [a], opener=self.tracked) as opened:
                self.assertFalse(opened[0][1].closed)
                raise RuntimeError("body")
        self.assert_closed(1)

    def test_base_exception_unwind(self):
        a = self.write(0, b"1")
        with self.assertRaises(KeyboardInterrupt):
            with open_batch(self.root, [a], opener=self.tracked):
                raise KeyboardInterrupt()  # synthetic, not an OS signal
        self.assert_closed(1)

    def test_cleanup_failure_attempts_earlier_exits(self):
        a = self.write(0, b"1")
        b = self.write(1, b"2")
        @contextmanager
        def faulty(path, mode):
            with self.tracked(path, mode) as stream:
                yield stream
            if path.name == b:
                raise OSError("simulated post-close failure")
        with self.assertRaisesRegex(OSError, "post-close"):
            read_report(self.root, [a, b], opener=faulty)
        self.assertEqual(self.events[-2:], [f"closed {b} True", f"closed {a} True"])
        self.assert_closed(2)

    def test_read_failure_cleanup(self):
        a = self.write(0, b"1")
        b = self.write(1, b"2")
        class FailingRead:
            def read(self, size):
                raise OSError("simulated read failure")
        @contextmanager
        def failing(path, mode):
            with self.tracked(path, mode) as stream:
                yield FailingRead() if path.name == b else stream
        with self.assertRaisesRegex(OSError, "read failure"):
            read_report(self.root, [a, b], opener=failing)
        self.assert_closed(2)

    def test_validation_snapshot(self):
        names = ["part-00.txt"]
        copy = validate_names(names)
        names.append("part-01.txt")
        self.assertEqual(copy, ("part-00.txt",))

    def test_root_type_and_first_failure(self):
        with self.assertRaises(TypeError):
            read_report(str(self.root), ["part-00.txt"], opener=self.tracked)
        self.assertEqual(self.events, [])
        with self.assertRaises(FileNotFoundError):
            read_report(self.root, ["part-00.txt"], opener=self.tracked)
        self.assertEqual(self.events, ["attempt part-00.txt"])
        self.assert_closed(0)


if __name__ == "__main__":
    unittest.main()
```

The test fixture registers workspace removal immediately. Its tracked opener stores real file handles and records closure in a `finally` that executes after the native file context has exited. The successful case uses an input order different from lexical order, so a silently sorting implementation fails. The close-failure test is intentionally simulated after actual native closure; it verifies stack unwinding and error visibility, not real operating-system close failure. The read-failure wrapper also simulates the operation while retaining real file ownership. The `KeyboardInterrupt` case is a raised Python exception, not an actual signal or termination experiment.

### 9.6 Run, trace and verify

In your scratch directory, use the same interpreter for the implementation, driver and tests:

```text
python demo_partition_reader.py
python -m unittest -v test_partition_reader
python -O -m unittest -v test_partition_reader
```

Expected test result: 15 test methods pass in each mode. Compare actual output and test counts to the expected values. If an exception appears, inspect the first meaningful traceback before changing code. Do not weaken a test to accept a broken implementation. Note that `unittest` checks are not stripped by `-O`; bare assertions in application code may be.

Guided activities:

1. Before running, draw the stack after opening files A and B and after C fails. Predict the exit order.
2. Run the missing-second-file test alone. Explain why a nonexistent file does not have a registered exit. Inspect actual `.closed` values.
3. Add a scratch test of `open_batch` with a malformed row in the first file and a missing last file. Predict which error occurs first under the specified acquire-all policy. Explain why changing to sequential processing changes that priority.
4. In a disposable implementation copy only, replace the inclusive byte check with `>=`. Run the exact-boundary test and explain its failure. Restore the original condition and verify the suite.
5. Add a failure case with a cleanup callback that raises during a body exception. Compare the observed exception context with the demonstration; preserve the original file implementation.
6. Extend the reference calculation using plain loops and ordinary lists, without the report helper, to cross-check the sample and at least five independently selected fixtures.

Acceptance: all 15 methods pass, actual handles are observed closed in normal and failure cases, fixture contents are unchanged, invalid names cause no open attempts, no successful report is returned on cleanup failure, and the learner can explain the difference between attempted cleanup and successful release. Record commands, interpreter version, expected and actual outputs, any failure traces and correction. The independently written reference must agree with the expected sample and the learner's new fixtures. Remove only your own scratch artifacts after evidence capture.

## 10. Independent exercise 1 — fixed versus dynamic ownership

**Difficulty:** foundational/intermediate; **objective:** reproduce reverse-order closure using real files without copying the guided implementation. Create two small text files in a temporary directory. Implement one function using fixed nested `with` statements and another using `ExitStack` for a configurable tuple of names. Both should return the concatenated text in the supplied order, with no live handles escaping. Use explicit UTF-8, limit each input to 64 characters after reading at most 65 characters, and accept at most four names from the fixture. This is a character limit, not a byte or total-memory quota. Do not allow arbitrary paths.

Sample: A contains `ab`, B contains `cd`; selecting B then A returns `cdab`. Zero names returns the empty string in the dynamic implementation; the fixed function requires exactly two names. Reject duplicate names; test a missing second file and a body failure after reading the first. Use an instrumented real-file context manager to observe acquisition and closure; show both functions release the first handle when the second acquisition fails. Record order for success and failure. Compare with an ordinary manually calculated concatenation rather than calling one function as the oracle for the other.

Hints: (1) validate the tuple before opening; (2) make the fixed version nest two scopes; (3) make the dynamic version register each entry inside one active stack. Do not write the concatenation to a file. Test exact 64-character input, 65-character rejection, empty input, duplicate selection, invalid UTF-8, and missing file. Explain simultaneous resource count and why the simpler fixed function may be preferable when the number of resources is constant. Deliver your own code, tests, trace and a paragraph on design choice. Pass the independent cases without assistance before using AI for review.

## 11. Independent exercise 2 — ownership transfer and borrowing

**Difficulty:** intermediate; **objective:** distinguish caller-owned streams, provisional acquisitions, and transferred ownership. Implement a factory for one to three `io.StringIO` streams created from trusted strings of at most 32 characters. Reject other inputs and duplicates of stream identifiers before acquisition. The factory returns the streams together with an owning context-manager bundle, and no callback should be lost on an entry failure. Use `ExitStack.pop_all()` or a generator context manager with an explicit ownership-transfer interface; explain exactly where responsibility changes. Include a trusted test factory that raises on the second acquisition. Retain references to the first stream and check `.closed` after failure. Separately, implement a borrower that reads one line of an existing stream using `nullcontext` and leaves it open; document the consumed position.

Sample: two streams with `"first\n"` and `"second\n"` should remain open inside the returned owner scope and closed afterward. The borrowing function returns `"first\n"` and must not close the first stream. Test normal exit, body exception, missing input, exact three-stream limit, fourth-stream rejection and failure immediately after transfer inside the recipient's protected scope. Include a negative test or small disposable demonstration showing that discarding a stack does not provide deterministic cleanup; use a simulated callback, not a deliberately leaked OS resource. Explain how callback arguments retain references. Hints: enter the provisional stack before acquiring; transfer only once acquisition succeeds; enter the new owner immediately. Deliver an ownership diagram, executable tests and cleanup observations. Avoid assuming the factory's result can be used twice.

## 12. Independent exercise 3 — exception policy and transaction boundaries

**Difficulty:** intermediate; **objective:** demonstrate how suppression changes outer exit semantics. Use a fresh in-memory SQLite connection with `autocommit=False`. Create a `runs` table with a unique integer identifier. Commit schema creation, then implement a function that inserts a bounded pair of identifiers as one transaction, with a caller-owned connection. On duplicate or invalid identifier, no new rows should persist. Close cursors separately. A second function owns the connection and uses `closing` around the entire transaction scope. Do not commit from an unconditional callback.

Sample: starting with ID 1, inserting `(2, 3)` produces rows 1, 2, 3. Inserting `(4, 1)` afterward must fail with a constraint error and leave 1, 2, 3. Use exact positive integers 1–100; reject Boolean and invalid values before inserting. Test `(100, 99)`, duplicate within the pair, wrong type, and a synthetic exception after the first insert. In a disposable demonstration only, use a narrow inner suppressor for a deliberately raised `ValueError` after inserting one row, and observe how an outer transaction manager sees normal exit. Explain why that behavior is not appropriate for the required all-or-nothing operation. Restore the correct design. Hints: scope the transaction outside both writes; catch errors outside the transaction; verify table contents after failure, not just exception type. Deliver a state transition table, tests, code, and an explanation of why rollback cannot undo a separate file write. No actual financial or personal data.

## 13. Independent exercise 4 — cleanup-failure and resource-budget experiment

**Difficulty:** intermediate/advanced integration; **objective:** compare dynamic simultaneous acquisition with sequential acquisition. Create at most eight private synthetic files of at most 256 bytes each, with exact ASCII integers as in the lab. Write a new implementation using one native `with` at a time, returning a report only after all files succeed. Maintain a test-only counter of active handles and a peak count in a trusted wrapper. The count increments only after native entry and decrements after native exit in the fixture; record closure separately. Use equivalent result contracts for both strategies. On a missing late file, verify previously read inputs were closed and no successful report was returned. Inject a simulated read error and a simulated post-close error; verify visibility and recorded final state. Do not deliberately exhaust descriptors.

Example: four valid files each containing `1\n2\n` yield count 8, total 12, min 1, max 2. Peak active inputs should be four for an acquire-all implementation and one for a sequential implementation, assuming no other input handles are counted. For a one-file batch both peaks are one. Include empty files, eight-file capacity, invalid data, missing last file, and deterministic order checks. Use `time.perf_counter()` to measure identical complete operations with three repetitions of ten calls each, report timing variability and environment. Do not claim the counter measures OS-wide descriptors, total memory or a speed advantage. Hints: compare immutable reports; scope the counter around actual entry/exit; do not suppress errors to simplify measurement. Deliver independent code and tests, a measurement table, evidence of fixture cleanup, and a resource/consistency trade-off discussion.

## 14. Integrated mini-project — local dataset preparation scope

**Purpose:** build a bounded preparation workflow for a later dataset-processing system, using only the standard library. This is a lesson-level independent project, not the canonical Module 14 integrated project specification. The upcoming `Projects/01-standard-library-file-and-time-toolkit.md` owns broader filesystem, timestamp and integrity workflows.

### Requirements and architecture

A caller supplies a trusted private input directory and one to eight distinct partition names following the guided lab grammar. Each file has at most 256 bytes and the same row grammar. The job computes per-file counts and totals and aggregate count, total and extrema, measures elapsed time with a monotonic clock, and records a temporary staging directory that is removed on both success and failure. A report is returned as ordinary immutable data; no open handles or temporary file paths are returned as usable resources. No write is made to source files. Do not expose real credentials or absolute paths in diagnostics. Use synthetic data only, no networking, no new dependencies.

| Component | Required responsibility |
|---|---|
| Boundary | Validate all names/count and the caller's trusted workspace contract before input acquisition; use fail-fast behavior |
| Scope | Create temporary workspace, enter input contexts dynamically, register cleanup in dependency order |
| Data processor | Bounded reads and exact integer arithmetic; no ownership of borrowed handles |
| Staging | Write a small UTF-8 JSON summary in the private temporary directory; close before reading or deleting it; do not publish a final persistent file |
| Reporter | Return immutable summary data and nonnegative elapsed duration; only after successful scope exit |
| Diagnostics | Classify validation, missing input, read/write and cleanup failures; propagate underlying errors or chain deliberately; do not report a false success |

A successful result for `[part-00.txt, part-01.txt]` with `b"1\n2"` and `b"5\n"` has per-file counts `[2, 1]`, totals `[3, 5]`, aggregate count 3, total 8, min 1, max 5. Duration is environment-dependent. A missing second file takes precedence over content parsing under the required acquire-all contract. An invalid name takes precedence over opening any file. A malformed earlier file takes precedence over a malformed later file in the supplied order. If cleanup itself fails, report failure rather than returning success; the implementation must attempt the remaining registered exits under ordinary unwinding. The temporary workspace may remain if real removal fails, so do not claim otherwise.

Suggested decomposition: validate -> establish owning scope -> acquire input set -> read/aggregate -> stage report -> close staging handle -> verify stage contents -> exit stack -> return data. Define helper ownership in docstrings. Keep `contextmanager`, `ExitStack`, and one appropriate adapter (`closing` or `nullcontext`) where it has a genuine purpose; do not force every library into the design. For optional diagnostic output, a caller-provided stream can be borrowed rather than closed; write diagnostics outside the data payload and document whether output failure fails the operation. If you implement this option, choose and test a clear ordering policy. Avoid hidden global changes, blanket exception suppression, and unbounded logs. For tests, inject trusted factory failures and clock values; do not manipulate filesystem permissions or crash the process.

### Acceptance and evidence matrix

| Case | Required observation |
|---|---|
| Valid sample | Exact report values; all input handles and staging handle closed; temporary directory removed |
| All empty inputs | Count and total zero, extrema `None` |
| Exact capacity | Eight files and 256-byte valid partition accepted |
| Limit exceeded | Nine names rejected before acquisition; 257-byte file rejected |
| Invalid names | Duplicate or out-of-grammar names rejected without file access |
| Partial acquisition | Missing second/last input; acquired handles closed in reverse order; no successful report |
| Processing failure | Invalid row and simulated read failure; no successful report; input bytes unchanged |
| Staging failure | Injected write failure; previous input handles close and workspace removal attempted |
| Cleanup failure | Simulated post-close failure observable; earlier exits attempted; no success |
| Exception semantics | Body exception and cleanup exception trace explained; no unintended suppression |
| Time correctness | Fake monotonic clock test yields known elapsed value; real measurement reported separately |
| Independence | Repeat with reordered names and new fixtures; independent loop reference agrees |

Deliver your implementation and tests in a private scratch directory, a short README explaining inputs and ownership, a trace for normal and partial-acquisition failure, and an evidence table with expected versus actual values. Run under both normal and optimized execution. Perform at least two mutation checks in a disposable copy: remove one cleanup registration or change its order, and weaken one boundary condition. Do not intentionally leak a real descriptor; for the missing-registration mutation use a simulated resource or retain a separate emergency owner in the test harness. Restore original code and rerun. Write the implementation independently; the guided code is a pattern, not a solution to copy. Use the hints and acceptance criteria to design your own architecture.

## 15. Knowledge and practical assessment

Attempt the following without reading the solutions or asking AI to write them. These are checks of understanding, not a multiple-choice quiz.

### Foundational

1. Define a resource, owner, borrower and lifetime using a file example.
2. Explain the distinction between a Python object and the OS resource it represents.
3. What value does `as` bind? Does it have to be the context manager itself?
4. Which exception details are passed to exit on ordinary completion?
5. What effect does a truthy exit return have on an active exception?
6. Explain why failure before successful entry is the manager's own responsibility.
7. Describe the before-yield, suspended and after-yield stages of a generator context manager.
8. What happens if a generator manager yields zero or two values?
9. Why can an `except` around `yield` accidentally swallow a failure?
10. When would `closing` be inappropriate for a caller-owned object?

### Intermediate

11. Compare `closing`, `nullcontext` and `suppress` for three concrete use cases.
12. Why is broad `suppress(Exception)` around a complete job unsafe?
13. Explain why an optional file's absence can be acceptable while a permission failure is not.
14. Trace an `ExitStack` with entries A, B and C, where C fails before completing entry.
15. Compare `enter_context`, `callback` and `push` in terms of entry, exception information and suppression.
16. What happens to exit registrations after `pop_all()`? Who is responsible afterward?
17. Why does collecting an `ExitStack` object not guarantee its registered cleanup ran?
18. If an inner exit suppresses an exception, what does the next outer exit receive?
19. If a cleanup raises an error, are earlier-registered exits still attempted? What can you conclude about successful resource release?
20. Why does `close()` on an owning stack invoked after a failure outside the original scope differ from exiting during exception unwinding?

### Applied and review

21. Draw a correct scope for temporary directory, input file and dependent output handle.
22. Explain why SQLite transaction context and connection closure must be separate, and predict the effects of an inner suppressor.
23. Calculate expected count, total, min and max for two files `b"1\n0099"` and `b"0\n"`.
24. Under the guided grammar, explain why `b""`, `b"\n"`, `b"2\n\n"`, and `b"0000"` have different outcomes.
25. Show how an off-by-one byte-limit error could be hidden by an unrelated invalid-row fixture. Design an isolated test.
26. Explain how retaining actual file objects in tests prevents misleading success through garbage collection.
27. Estimate simultaneous descriptor count for eight files under acquire-all and sequential opening. Explain why this is not total process descriptor count.
28. A body error is followed by a cleanup error. Explain how you would inspect and record both without changing the original implementation.
29. Identify two portability limitations in this lesson and two tests that must run on native Windows/macOS before a cross-platform claim.
30. Defend a decision to use a simple nested `with` rather than a generalized resource manager in a real AI/ML workflow; explain where an asynchronous manager would later become necessary.

## 16. Mastery verification, independent learning and remediation

Do not treat reading or a green test run as mastery. You should explain the contract, predict failures and implement new cases without AI assistance. Suggested gate: answer at least 24 of 30 questions correctly with reasoning; all mandatory cleanup and failure cases must pass regardless of score. This is an instructional threshold, not an externally certified standard. Use an independent evaluator or compare against the documented semantics after attempting the questions. If a critical safety or ownership misconception remains, remediate and retest before moving to the project.

| Mastery check | Evidence |
|---|---|
| Protocol and exception semantics | Trace normal/exceptional entry and exit; show when suppression changes state |
| Actual closure | Retain handles and inspect closure after success, failed acquisition and failed body |
| Ownership transfer | Demonstrate the new stack owns exits and old stack no longer does |
| Boundary correctness | Valid maximum and first invalid value isolated in tests |
| Resource budgeting | Explain active handle count, byte limits and blocking-time caveats |
| Independent implementation | Complete exercises and mini-project without copying a generated solution |
| Failure diagnosis | Locate a deliberately incorrect cleanup or suppression policy and correct it |
| Testing integrity | Preserve tests, run normal and optimized modes, independently verify expected data |

AI-assisted verification workflow: first write the problem decomposition, ownership diagram and tests yourself. Implement without AI for the initial attempt. If you then ask AI for a review, provide only synthetic data and the minimum authorized code; never upload secrets or production paths. Request a critique of entry failures, cleanup order, hidden suppression, resource ownership, version compatibility and bounds. Review every suggested change. If an agent claims that all resources close, demand actual closure checks and evidence of the failing paths. Reject changes that remove tests, substitute unconditional success, broadly mock the behavior under test, or weaken assertions. Preserve independent holdout cases not used to develop the implementation. Rerun the original tests after restoring each mutation. Explain the final code without relying on the AI response. A test that fails for an unrelated reason is not good evidence that it caught the intended defect.

Remediation: for a failed protocol trace, re-run Demonstration 1 and draw the entry/exit state. For a failed partial-acquisition test, recreate Demonstration 12 and inspect retained handles. For a swallowed exception, compare Demonstrations 4 and 14. For ownership confusion, redo the borrowing and transfer examples. For numerical failures, hand-calculate three input batches before modifying code. For an ambiguous failure chain, reproduce Demonstration 15 with simple synthetic callbacks. For an unsupported platform behavior, record the actual limitation and repeat on an authorized supported environment rather than loosening safety rules. After remediation, use a new independent fixture rather than repeating only memorized examples.

Record the date, interpreter version, operating system, source lesson, commands, expected and actual outcomes, tests added, negative cases, discovered defects, corrections, remaining limitations, and your own explanation of resource ownership. Keep evidence in a private scratch location or the approved completion-evidence workflow when available. Clean up your own temporary artifacts; never delete unrelated directories. Do not count a project as passed without the specified evidence.

## 17. Final reference and progression

| Need | Choose | Critical caveat |
|---|---|---|
| Known native resource lifetime | `with` | Read actual entry/exit semantics; not every exit closes |
| Single reusable setup/teardown | `@contextmanager` | Exactly one yield; guard pre-yield acquisitions; preserve errors |
| Close-only owned object | `closing` | Close may fail; not a transaction |
| Borrowed or optional object | `nullcontext` | No cleanup responsibility transferred |
| Narrow expected exception | `suppress` | Scope precisely; never treat general failure as success |
| Variable resource count | `ExitStack.enter_context` | Register after successful entry, unwind in reverse |
| Ordinary release action | `ExitStack.callback` | No exception details or suppression by return |
| Exception-aware exit | `ExitStack.push` | Does not enter; can affect propagation |
| Transfer an owning scope | `pop_all` | Recipient must close or enter the returned stack |
| Explicit unwind | `close` | Normal-exit initial state; not replay of an old exception |
| Async resources | `AsyncExitStack` awareness | Use async protocol, await cleanup; cancellation depth deferred |

Compatibility: the executable baseline is Python 3.13. `ExitStack` has existed since 3.3; `nullcontext` since 3.7, with asynchronous use since 3.10; `AsyncExitStack` and `asynccontextmanager` since 3.7, `aclosing` since 3.10; `enter_context` raises `TypeError` rather than the older `AttributeError` for an invalid protocol from 3.11; exception-group suppression from 3.12. The SQLite recipe's `autocommit` parameter requires Python 3.12+. The lesson does not use Python 3.14-only context-token context-manager syntax. Verify the interpreter and linked SQLite version rather than assuming all Python installations behave identically. The resource behavior of individual libraries and filesystems must be tested on actual target platforms.

The essential engineering principle is to make resource ownership explicit and release each acquired resource on every supported exit path. A correct algorithm with a leaking or error-suppressing resource scope is not a reliable component. Neither an `ExitStack` nor a context manager substitutes for transactions, durable publication, process supervision or a security boundary.

This concludes the technical lessons in Module 14. After demonstrating mastery, proceed only when instructed to the scheduled integrated project, `Projects/01-standard-library-file-and-time-toolkit.md`. It will combine appropriate filesystem, time, metadata, integrity and resource-management utilities; it should not indiscriminately use every standard-library module. The current lesson's mini-project is independent practice, not a replacement for that project.
