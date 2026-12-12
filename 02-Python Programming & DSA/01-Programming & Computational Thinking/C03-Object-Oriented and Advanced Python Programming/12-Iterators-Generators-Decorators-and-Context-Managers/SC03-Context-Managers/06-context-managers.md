# 12.06 — Context Managers

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC03-Context-Managers-and-Resource-Composition/`  
**File:** `06-context-managers.md`  
**Category position:** 42/69 · **Module position:** 07/14  
**Learning baseline:** Python 3.13 · **Suggested study time:** 3–5 hours, excluding remediation.

## 1. Purpose and learning outcomes

Imagine a preprocessing job that opens a file, reads a record and converts a field to an integer. If the field contains invalid text, an exception interrupts execution. A `close()` call placed at the bottom of the function may never execute. Repeating this mistake in a long-running service can retain file descriptors, connections or memory. The problem is not how to parse the field; it is how to guarantee a sensible resource lifetime even when parsing fails.

A context manager is an object implementing a protocol that lets Python arrange entry and exit around a block of work. The `with` statement connects that protocol to control flow. It can manage physical resources, such as open files, or logical scopes, such as temporarily changed settings and database transactions. The meaning of entry and exit comes from the manager's contract, not from a universal rule that every manager closes something.

After this lesson, you should be able to:

- Distinguish resource acquisition, ownership, borrowing, use and release from the lifetime of an ordinary Python object.
- Explain `with`, `as`, `__enter__()` and `__exit__()` and trace their execution on success, failure and early control-flow exits.
- Translate a manual `try/finally` cleanup pattern into a context-managed scope and identify the conditions for equivalence.
- Explain when an exception is propagated, suppressed or replaced and why a failed entry requires its own cleanup.
- Distinguish reusable, reentrant and single-use managers and select a safe usage policy.
- Design, implement and test a small single-resource manager with explicit state and ownership contracts.
- Verify actual resource state independently, including early termination, partial acquisition and cleanup failure.
- Apply these principles to lazy data pipelines, transactions and ML service instrumentation without hiding unsafe assumptions behind syntax.

## 2. Prerequisites, scope and readiness

Review M06 `03-try-except-else-finally-and-raise.md` and `05-with-statement-resource-lifetime-and-file-handle-cleanup.md`; M10 instance methods and initialization; M11 annotations and interface contracts; M07 text files; and M09 basic tests. File 12.08 established generator ownership and `contextlib.closing`; 12.01–03 established iteration. M14 resource utilities and transaction management provide additional applications; if not studied yet, no advanced M14 material is required to enter this lesson.

**Admission diagnostic (without AI):** write a function opening a synthetic UTF-8 file, reading one line inside `try` and closing in `finally`. Predict the outcome if conversion raises `ValueError`. Then explain the difference between an instance method's receiver and return value. Finally, explain why a generator can remain suspended after `break`. If you cannot do these independently, revise M06, M10 and 12.08 before continuing.

| Topic boundary | Owner |
|---|---|
| File opening, encodings, exception taxonomy | M06–07 (review only here) |
| Iterator protocols and generator cleanup | 12.01–03, 12.08 |
| Decorator mechanisms and signatures | 12.04–05 |
| Entry/exit semantics and single-resource manager design | This lesson |
| Generator-based managers, dynamic stacks, callbacks, partial multi-resource acquisition | 12.07, then M14 toolkit |
| SQLite transaction architecture and HTTP clients | M14 |
| Async context managers, locks in concurrent systems, cancellation | M19 |
| Finalizers, object layout, garbage collector implementation | M13, M27 |

The authoring order is different from the recommended study order in the roadmap. This lesson gives the necessary entry/exit foundation; revisit earlier generator cleanup with this knowledge. Do not try to implement the module project before you can defend these contracts.

## 3. How to study, environment and safety

Use a local Python 3.13 environment; run `python --version` and record the implementation and version. No third-party runtime packages are necessary. Use the M08 virtual environment workflow if you run a static checker. Work in a disposable directory, with synthetic data only. Do not open production logs, live databases, real credentials or arbitrary paths supplied by a user. The examples use `StringIO`, temporary directories and an in-memory SQLite database; SQLite support depends on the interpreter build. No network, GPU or paid infrastructure is needed.

Each Python block below is an independent runnable example unless marked as the two files in the guided lab. Save one block into a temporary `.py` script and run `python demo.py`. Run without `-O` so illustrative assertions remain active. Assertions are test or teaching checks, not external-input validation. The stated outputs are expected observations; obtain and retain your own execution evidence.

Study sequence: predict → draw state and ownership → run → change one condition → inspect the failure → test against an independent expected outcome → explain without AI. For a deliberate defect, use a temporary copy, not your working implementation; restore it and rerun the unchanged tests. Avoid reading solution code for the independent tasks before attempting them.

## 4. First principles: a resource has a lifetime

A resource is something that a program obtains and must manage according to a contract. An open file may occupy an operating-system descriptor and maintain a buffer. A database transaction may hold locks or pending writes. A temporary directory occupies disk space. A logical lease may reserve a slot in a pool. The fact that an object refers to a resource does not mean the resource is currently usable.

| Term | Meaning | Example |
|---|---|---|
| Acquire | Obtain permission or capability to use something | Open a file |
| Owner | Party responsible for release under the API contract | Function opening its own file |
| Borrower | Party allowed to use an already owned resource | Parser receiving an open file |
| Release | End the relevant resource use | Close a file or return a lease |
| Scope | Region of execution during which a contract applies | Body of a `with` statement |
| Deterministic cleanup | Cleanup is attempted on a specified control-flow path | Exit method executes on ordinary exception unwinding |
| Finalization | Cleanup associated with an object's end of life | Interpreter-dependent timing of collection |
| Context manager | Object implementing entry and exit behavior | File object |
| Context value | Value returned by entry and optionally bound by `as` | Open file or a separate session object |

Think of borrowing a library book. The borrower has permission to read it, but does not own the library. Returning the book ends the loan, not the existence of the book. Similarly a Python handle may remain reachable after the resource is released.

```text
Before acquisition        In the scope                After exit
owner: no handle   --->   owner: live handle   --->   owner: released handle
                          borrower: may use           borrower: must stop use
```

Python's garbage collector manages reachable Python objects, not your application-level resource contracts. An object may remain reachable because it is stored in a list, traceback or closure; even an unreachable object's finalization timing is not a portable cleanup schedule. The resource may need release well before the object becomes unreachable. Never use `del` or `__del__` as your normal resource-management plan.

A guarantee to *invoke cleanup* is not a guarantee that the cleanup operation succeeds. Closing a buffered output file can itself raise an I/O error. Abrupt termination, such as process kill or a crash, can prevent Python cleanup entirely. Where data integrity matters, design recovery, durable storage and transaction semantics separately.

## 5. Manual cleanup: find the failure before introducing `with`

A sequence of ordinary statements has no automatic failure boundary. If conversion raises, subsequent statements in that sequence are skipped. A `finally` suite runs during normal exit and ordinary exception unwinding from its protected region. Put acquisition before the `try` when it either succeeds with one usable handle or fails without returning an owned handle; the acquisition implementation is responsible for cleaning up any partial work that it performed before failure.

**Demo 1 — manual protection and an observable leak.** The in-memory stream avoids leaking actual OS descriptors in this demonstration. The outer cleanup exists solely to keep the intentional defect safe.

```python
from io import StringIO

bad = StringIO("not-a-number")
try:
    try:
        int(bad.read())
        bad.close()  # skipped on ValueError
    except ValueError:
        print("naive closed:", bad.closed)
finally:
    bad.close()

good = StringIO("not-a-number")
try:
    try:
        int(good.read())
    finally:
        good.close()
except ValueError:
    print("protected closed:", good.closed)
assert good.closed and bad.closed
```

Expected output:

```text
naive closed: False
protected closed: True
```

Trace: `read()` returns a string, `int()` raises, execution jumps to `finally` (for the protected version), `close()` releases the stream, then the original exception travels to the enclosing handler. If `close()` itself fails, the new failure may become the propagated exception. Do not confuse `finally` with `except`: cleanup is not the same as recovery.

Why prefer a manager? The manual pattern requires each caller to remember release, the error boundary and which object owns it. The manager centralizes this responsibility in a reusable contract. Manual cleanup remains valid where a library lacks a manager or when ownership transfers across a deliberately longer lifetime. Avoid inventing a wrapper if the existing resource already supports the needed context.

## 6. The `with` statement and `as` binding

Syntax:

```text
with context_expression as target:
    suite_of_statements
```

The `as target` part is optional. `context_expression` is evaluated to get a context manager. Entry runs before the suite. Its returned value is assigned to `target`, if provided. Exit is arranged after successful entry. No new lexical scope is created by `with`; ordinary Python name-binding rules still apply. A name may remain bound afterward even though its resource is no longer usable.

**Demo 2 — the roadmap's `StringIO` example, with an additional check.**

```python
from io import StringIO

with StringIO('data') as handle:
    assert handle.read() == 'data'
    print(handle.closed)
print(handle.closed)
try:
    handle.read()
except ValueError:
    print('closed stream rejected read')
assert handle.closed
```

Expected output: `False`, `True`, then `closed stream rejected read`, on separate lines. The object survives because `handle` remains bound; its stream is closed. A name binding is not a resource lease.

**Demo 3 — real file and nested lifetime.**

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / 'sample.txt'
    path.write_text('alpha\nbeta\n', encoding='utf-8')
    with path.open('r', encoding='utf-8') as source:
        assert source.readline() == 'alpha\n'
    assert source.closed
    assert path.exists()
assert not path.exists()
```

Expected: no assertion error. The inner file closes before the outer directory cleanup. The directory exists after inner exit and disappears after outer exit under normal conditions. This ordering also avoids the common problem of attempting to remove a directory while its files are still open. For fixed independent items, `with A() as a, B() as b:` has the same nesting order as an outer `with A()` containing an inner `with B()`: enter A then B, exit B then A. If B fails to enter, A still exits; B must handle its own partial entry. Python 3.10+ also permits grouping parentheses for multiline context items. File 07 develops this composition in detail. Do not generalize from this test to all file-system failure scenarios.

A context manager and the object returned from entry are not necessarily identical. `TemporaryDirectory` returns a directory path string; `StringIO` returns itself. `with manager as value` does not assign the manager unless the manager's entry contract returns it.

## 7. Internal mechanism: the entry/exit protocol

Python looks up the context protocol on the manager's type (including inherited methods), not simply by reading arbitrary instance attributes. The following is a conceptual execution sequence for one synchronous `with` item. It is not a replacement for the interpreter or a claim about bytecode.

```text
Evaluate context expression -> manager
Resolve entry/exit special methods
Call entry(manager) -> value
If entry fails: propagate failure; no automatic exit for this manager
If entry succeeds:
    protected region: bind value to optional target; run suite
    if exception leaves protected region:
        call exit(manager, exception type, instance, traceback)
        if returned value is truthy: suppress exception
        otherwise: propagate exception
    otherwise:
        call exit(manager, None, None, None)
        disregard its return value
```

An exception during assignment to `as` (for example, failed unpacking) is inside the protected region. A return, break or continue leaving the body is a nonexceptional exit for this purpose. If exit raises, its exception propagates instead of completing the pending ordinary control transfer. See §10 for competing failures.

`__enter__(self)` returns the context value. `__exit__(self, exc_type, exc_value, traceback)` receives exception information or three `None` values. The traceback identifies the execution path that raised the exception. It need not be stored. Keeping exception objects or tracebacks can retain frames and their locals; do not retain sensitive context accidentally.

**Demo 4 — observe the two methods and a distinct entry value.**

```python
class TraceScope:
    def __init__(self, events):
        self.events = events

    def __enter__(self):
        self.events.append('enter')
        return 'lease-01'

    def __exit__(self, exc_type, exc_value, traceback):
        self.events.append(('exit', exc_type.__name__ if exc_type else None))
        return False

trace = []
manager = TraceScope(trace)
with manager as value:
    trace.append(value)
    assert value is not manager
assert trace == ['enter', 'lease-01', ('exit', None)]
try:
    with manager:
        raise ValueError('synthetic failure')
except ValueError:
    pass
assert trace[-2:] == ['enter', ('exit', 'ValueError')]
print(trace)
```

TraceScope does not manage a physical resource; it exposes protocol events. It is safe to enter sequentially and its event-list state is intentionally shared with the caller. The returned string is not a live handle. Do not use a similar trace as the sole proof that a real release succeeded: inspect the resource itself.

| Step | Normal case | Exceptional case |
|---|---|---|
| 1 | Resolve protocol, call entry | Same |
| 2 | Assign entry result and run body | Body raises ValueError |
| 3 | Exit receives None values | Exit receives type, instance, traceback |
| 4 | Exit result is ignored | False result causes propagation |
| 5 | Next statement runs | Enclosing handler may recover |

## 8. Normal exit, `return`, `break` and `continue`

When control flow leaves the suite after successful entry, Python arranges exit even if there is no exception. `return` determines a pending result before cleanup; that result is delivered only if cleanup allows it. `break` and `continue` behave similarly. The manager's boolean result cannot cancel an ordinary return by itself.

**Demo 5 — early exits.**

```python
from io import StringIO

stream = StringIO('row')
def first():
    with stream as handle:
        return handle.read()
assert first() == 'row'
assert stream.closed

streams = [StringIO('a'), StringIO('b')]
for item in streams:
    with item:
        if item is streams[0]:
            continue
        break
assert all(item.closed for item in streams)
```

Contrast this with a `for` loop consuming a generator: a `break` does not automatically invoke the generator's `close()` method. A surrounding `with closing(generator)` expresses the missing resource-scope guarantee. You still need to decide who owns the generator and its upstream resources; review 12.08.

**Demo 6 — generator scope and early stop.**

```python
from contextlib import closing
from io import StringIO

source = StringIO('a\nb\n')
def owned_rows():
    with source:  # ownership of this specific synthetic stream is transferred
        yield from source

rows = owned_rows()
try:
    with closing(rows):
        for row in rows:
            assert row == 'a\n'
            break
        assert not source.closed
    assert source.closed
finally:
    source.close()  # fallback for this exercise's pre-acquired stream
```

This demonstration intentionally pre-acquires the stream to inspect it. In real code, prefer acquiring inside the generator body or owning it outside the generator with an explicit scope. If the generator never starts, its inner `with` never runs. The outer fallback here prevents a leak in that case; it is not a pattern to depend on in production.

## 9. Exception propagation versus suppression

Propagation means an exception remains visible to surrounding code. Suppression means the manager handles an exception so execution resumes after the `with`. It does not resume at the failed statement or continue the rest of the suite. A manager should suppress only exceptions explicitly allowed by a narrow behavioral contract.

**Demo 7 — compare truthy and falsy exit results.**

```python
class OptionalMissing:
    def __enter__(self):
        return None

    def __exit__(self, exc_type, exc_value, traceback):
        return exc_type is FileNotFoundError

with OptionalMissing():
    raise FileNotFoundError('optional synthetic input')
    print('unreachable')
print('continued after optional absence')
try:
    with OptionalMissing():
        raise PermissionError('not optional')
except PermissionError:
    print('permission failure propagated')
```

Expected output: `continued after optional absence`, then `permission failure propagated`. This example intentionally matches the exact exception type. An API that intends to allow subclasses can test subclass relationships after handling `None`. Do not broaden the policy without a reason.

A manager returning `False` or `None` does not suppress an active exception. Any truthy result in the exceptional case can suppress it; prefer explicit booleans rather than surprising custom truthiness. Do not return `True` just because release succeeded. That conflates cleanup success with application success. Errors such as `KeyboardInterrupt` and `SystemExit` are not ordinary recoverable application failures; a blanket truthy exit can hide them too.

**Demo 8 — use the standard narrow suppression utility.**

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    raise FileNotFoundError('optional fixture')
try:
    with suppress(FileNotFoundError):
        raise ValueError('bad contents')
except ValueError:
    print('invalid content remains visible')
```

Place only the operation for which the exception is expected inside the suppression scope. If an unrelated operation also raises the allowed type, it could be silently skipped. In Python 3.12 and later, `suppress` also handles matching members of exception groups; advanced exception-group handling is not needed here. Do not catch an entire broad operation when only a particular missing optional file is acceptable.

## 10. Entry failures, binding failures and competing exceptions

There are distinct failure phases. The context expression might raise before any manager exists. Protocol resolution might fail. Entry itself might raise after acquiring something. Only once entry succeeds is its corresponding exit arranged. Therefore, the manager author must make partial acquisition exception-safe internally. A manager owning a second resource must not rely on its own `__exit__` if entry fails before returning. Detailed multi-resource composition is File 07; here focus on one resource plus initialization.

**Demo 9 — entry fails after acquiring one stream.**

```python
from io import StringIO

class CheckedEntry:
    def __init__(self):
        self.resource = None
        self.exits = 0

    def __enter__(self):
        self.resource = StringIO('bad')
        try:
            int(self.resource.read())  # initialization can fail
        except BaseException:
            self.resource.close()
            raise
        return self.resource

    def __exit__(self, exc_type, exc_value, traceback):
        self.exits += 1
        self.resource.close()
        return False

manager = CheckedEntry()
try:
    with manager:
        raise AssertionError('body must not run')
except ValueError:
    pass
assert manager.exits == 0
assert manager.resource is not None and manager.resource.closed
```

`BaseException` is used here narrowly for cleanup followed immediately by re-raising, not to recover or suppress all failures. A cleanup error can still replace the primary error; that issue must be considered separately. An opener that raises before returning a handle must itself clean up anything it has already acquired; callers cannot release an object they never received.

**Demo 10 — successful entry but failed target binding.**

```python
class BindScope:
    def __init__(self):
        self.exits = []
    def __enter__(self):
        return (1,)
    def __exit__(self, exc_type, exc_value, traceback):
        self.exits.append(exc_type)
        return False

manager = BindScope()
try:
    with manager as (a, b):
        raise AssertionError('body must not run')
except ValueError:
    pass
assert manager.exits == [ValueError]
```

The assignment is after entry and protected. This is why a translation that puts target binding before the protected region is incorrect.

**Demo 11 — cleanup itself fails.**

```python
class FailingExit:
    def __enter__(self):
        return self
    def __exit__(self, exc_type, exc_value, traceback):
        raise OSError('synthetic release failure')

try:
    with FailingExit():
        raise ValueError('primary failure')
except OSError as exc:
    assert isinstance(exc.__context__, ValueError)
    print(type(exc).__name__, type(exc.__context__).__name__)
```

Expected: `OSError ValueError`. In this example normal implicit exception chaining preserves the earlier exception as context, while the cleanup failure is the one caught outside. If cleanup raises after a successful body or pending return, the cleanup error is also propagated. Do not report the scope as successful merely because the body completed. In a real system decide which errors are reported, which cleanup retries are safe, and whether the resource must be quarantined. Do not add arbitrary retries to non-idempotent resource operations.

| Phase | Is the corresponding exit called automatically? | Who is responsible? |
|---|---|---|
| Expression evaluation fails | No | Expression/acquirer |
| Entry raises | No | Entry implementation |
| Entry succeeds, binding fails | Yes | Manager exit |
| Body succeeds or returns | Yes | Manager exit |
| Body raises and exception leaves scope | Yes | Manager exit; outer handler as appropriate |
| Exit raises | No second automatic retry | Application recovery policy |

## 11. Resource ownership and reusable design

Choose the narrowest ownership scope compatible with the operation. Acquire late, release when finished, avoid unnecessarily holding scarce resources while doing unrelated work. If a function accepts an already open stream, treat it as borrowed unless its contract explicitly transfers ownership. Closing borrowed resources surprises the caller and breaks later work.

**Demo 12 — borrowed and owned interfaces.**

```python
from io import StringIO
from contextlib import nullcontext

def read_label(stream: StringIO) -> str:
    # Borrowed: read but do not close.
    return stream.readline().strip()

with StringIO('alpha\nbeta\n') as owned:
    with nullcontext(owned) as borrowed:
        assert read_label(borrowed) == 'alpha'
    assert not owned.closed
    assert read_label(owned) == 'beta'
assert owned.closed
```

`nullcontext(value)` returns the value from entry and does not perform resource cleanup. It is useful when a caller chooses between an owned context and a borrowed value; it never acquires ownership by magic. If accepting paths or existing handles in one API, explicitly document who closes each variant. In most small systems, two separate functions (one owns opening, one borrows a handle) are clearer.

### Single-use, reusable and reentrant

- **Single-use:** a particular manager instance supports one entry/exit cycle. A new instance must be constructed for another use. A closed file is a familiar example of a resource that cannot be reopened by entering it again.
- **Reusable:** the same instance can be used in separate sequential scopes. Reusable does not imply nested usage is safe.
- **Reentrant:** the same manager supports nested entry while already active (according to its documented contract). Reentrancy does not imply thread safety, task safety or general concurrency guarantees.

**Demo 13 — distinguish these contracts.**

```python
from contextlib import suppress
from io import StringIO

single = StringIO('one')
with single:
    assert not single.closed
try:
    with single:
        raise AssertionError('closed file must not re-enter')
except ValueError:
    pass

reentrant = suppress(ValueError)
with reentrant:
    with reentrant:
        raise ValueError('nested optional failure')
with reentrant:
    raise ValueError('sequential reuse')
assert single.closed
```

The reusable manager in this demo has no scarce resource to release. A single-use resource manager may be exposed through a reusable factory that creates a fresh instance for every operation. This is the design we will adopt in §13. Do not make a resource reentrant unless the behavior of nested ownership, restoration and errors is explicitly defined. For example, a shared global setting manager may be reentrant in one thread yet unsafe across overlapping threads.

## 12. Different context contracts: closing is not always the purpose

A transaction is a logical unit of work with an outcome such as commit (make changes effective) or rollback (undo uncommitted changes). A transaction manager may manage the transaction without owning the connection. Read each library's contract; the `with` syntax itself says nothing about whether a handle closes, a lock releases, or a temporary value is restored.

**Demo 14 — transaction scope vs connection lifetime (optional if SQLite unavailable).**

```python
import sqlite3
from contextlib import closing

with closing(sqlite3.connect(':memory:', autocommit=False)) as conn:
    with conn:
        conn.execute('CREATE TABLE item (name TEXT)')
        conn.execute('INSERT INTO item VALUES (?)', ('alpha',))
    try:
        with conn:
            conn.execute('INSERT INTO item VALUES (?)', ('beta',))
            raise ValueError('rollback synthetic change')
    except ValueError:
        pass
    assert conn.execute('SELECT name FROM item').fetchall() == [('alpha',)]
try:
    conn.execute('SELECT 1')
except sqlite3.ProgrammingError:
    print('connection closed by outer scope')
else:
    raise AssertionError('connection should be closed')
```

Python 3.12 introduced the `autocommit` parameter; we explicitly set `False` so the example does not depend on the legacy default. Connection contexts commit or roll back an open transaction according to the documented policy; they do not close the connection. With this autocommit mode, a new transaction opens after commit/rollback. The outer `closing` scope closes the connection. This is an illustrative local demonstration, not a transaction architecture lesson. Use parameterized queries, even with synthetic inputs, and defer isolation/concurrency to their owning modules.

A timing scope might record duration rather than close anything. A lock scope may release a lock rather than destroy the lock object. A temporary directory scope removes its directory. These are different implementations of the same control-flow interface. A manager is appropriate when there is a meaningful entry/exit pair; a pure calculation with no scope-dependent behavior should usually remain a plain function.

## 13. Guided implementation — an owned, single-use text session

### G01: design and implementation (intermediate)

**Objective:** implement an explicit owner of one in-memory text stream; demonstrate normal and exceptional cleanup and defend its state machine. This is a synthetic proxy for a file or inference lease, not a general file-system abstraction. Prerequisites: §§4–12, M10 classes, M11 callable types, M09 tests. Use Python 3.13 and only `io`, `typing`, `collections.abc`, `types`, `unittest`. Create `text_session.py` and `test_text_session.py` in a temporary exercise directory, not in the curriculum tree.

**Problem:** several functions need to read a short synthetic dataset. The caller should be able to use `with TextSession(opener) as stream:`. The opener constructs a fresh stream, not a borrowed handle. The manager owns exactly that stream after successful acquisition. No data contents are logged. All examples use at most a few dozen characters. This is intentionally not an arbitrary untrusted input ingestion interface; a production file adapter would need path, size, encoding and other boundary checks from M07.

### Contract before code

| Operation | Precondition | Postcondition / failure |
|---|---|---|
| Construct | callable opener | State `new`, no acquired stream |
| Enter | State `new` | Invoke opener once; if valid open StringIO, state `active`, return stream |
| Invalid opener result | Wrong type or already closed stream | TypeError or ValueError, state `failed`; do not assume ownership of arbitrary object |
| Opener raises | Fresh acquisition attempt | Error propagates, state `failed`; opener cleans its own partial acquisition |
| Re-enter | Any state other than `new` | RuntimeError, original state unchanged |
| Exit | `active`, successfully acquired handle | Attempt close once; state `closed` on success, return False |
| Close raises | Active stream | State `failed`, retain reference, propagate failure; no automatic retry |

The opener is trusted to return an exclusively owned fresh `StringIO`; this cannot be fully validated by checking its type. Do not supply an existing caller-owned stream as the opener result. The manager is not thread-safe and is not intended for direct manual protocol calls or concurrent entry. A failed cleanup is terminal for that manager. For this local demonstration an external caller holding an alias may inspect and explicitly recover the synthetic handle; a real system requires an explicit recovery/quarantine policy.

```text
new --enter--> failed (provisional state while acquiring)
                  | successful acquisition
                  v
                active --exit--> failed (provisional during release)
                                   | successful close
                                   v
                                 closed

Any re-entry in active/failed/closed -> RuntimeError (no state change)
```

Use ordinary strings for four internal states to keep the focus on the protocol; a larger state machine could use an Enum (M10.11). `Literal[False]` communicates the explicit non-suppression policy to a checker. `TracebackType | None` models the optional third exception detail. The annotations do not enforce ownership or runtime behavior.

**Implementation — save this block as `text_session.py`.**

```python
from collections.abc import Callable
from io import StringIO
from types import TracebackType
from typing import Literal


class TextSession:
    """Own one fresh synthetic text stream for one synchronous scope."""

    def __init__(self, opener: Callable[[], StringIO]) -> None:
        if not callable(opener):
            raise TypeError('opener must be callable')
        self._opener = opener
        self._stream: StringIO | None = None
        self._state = 'new'

    def __enter__(self) -> StringIO:
        if self._state != 'new':
            raise RuntimeError('session is single-use')
        self._state = 'failed'
        stream = self._opener()
        if not isinstance(stream, StringIO):
            raise TypeError('expected StringIO from opener')
        if stream.closed:
            raise ValueError('opener returned a closed stream')
        self._stream = stream
        self._state = 'active'
        return stream

    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc_value: BaseException | None,
        traceback: TracebackType | None,
    ) -> Literal[False]:
        stream = self._stream
        if self._state != 'active' or stream is None:
            raise RuntimeError('no active session')
        self._state = 'failed'
        stream.close()
        self._stream = None
        self._state = 'closed'
        return False


def make_session(text: str) -> TextSession:
    if not isinstance(text, str):
        raise TypeError('text must be str')
    if len(text) > 4096:
        raise ValueError('synthetic text exceeds limit')
    return TextSession(lambda: StringIO(text))


def main() -> None:
    with make_session('alpha\nbeta\n') as stream:
        print(stream.readline().strip())
        print('closed inside:', stream.closed)
    print('closed outside:', stream.closed)


if __name__ == '__main__':
    main()
```

Run `python text_session.py`. Expected output:

```text
alpha
closed inside: False
closed outside: True
```

Walkthrough: initialization stores a callable, not an open resource. The factory captures the bounded input in a closure. Enter checks single-use state before calling the opener. It changes the state to a terminal failure by default so an opener error cannot accidentally allow retry. After validation it records the handle and transitions to active. The body receives the handle, not the manager. Exit captures the handle locally, attempts close, then clears the owned reference and marks the session closed. Returning False preserves an escaping exception. If closing raises, the last two state updates do not execute; no incorrect success is reported.

The example treats StringIO as a trusted standard-library resource; it does not claim exception safety against hostile subclasses overriding attributes or failures at arbitrary interpreter instructions. The opener's return-type check protects normal integration errors, not a security boundary. Invalid non-StringIO results remain the opener's responsibility. Do not supply arbitrary executable callbacks from untrusted data. The 4,096-character limit bounds this factory's accepted text but does not bound memory already used to create the argument or an arbitrary external opener. The manager itself has constant-size state apart from retained objects.

**Guided tasks:** predict the state after a failed opener; modify the caller to read only the first line and raise ValueError; inspect the stream after catching it. Add a new session using the same factory; verify the original closed handle and the new handle have different identities. Compare this to a direct `with StringIO(text)` and explain why the custom class is educational but unnecessary for simply closing StringIO in a real application. The extra state policy would be justified only if it were a genuine API requirement.

## 14. Automated verification and regression tests

### G02: verify actual ownership and exception behavior (intermediate)

The preceding requirements are the test oracle. A test should inspect the actual stream's `closed` flag, not only a mock call count. Keep aliases to resources after scope exit so reference-count-based cleanup cannot make an omitted close look correct. Use an injected opener to count acquisition, return an invalid result or raise without needing a real external service.

Save the next block as `test_text_session.py` alongside the implementation. Run `python -m unittest -v test_text_session`. Do not use `-O`. The intentionally invalid type calls use `cast` only in runtime-negative test fixtures to represent a caller violating the static contract; they are not suggested as a way to silence errors in application code.

```python
import unittest
from collections.abc import Callable
from io import StringIO
from typing import cast

from text_session import TextSession, make_session


class CountingStream(StringIO):
    def __init__(self, text: str = '') -> None:
        super().__init__(text)
        self.calls = 0

    def close(self) -> None:
        self.calls += 1
        super().close()


class FailingCloseStream(StringIO):
    def __init__(self) -> None:
        super().__init__('data')
        self.fail = True

    def close(self) -> None:
        if self.fail:
            self.fail = False
            raise OSError('release failed')
        super().close()


class SessionTests(unittest.TestCase):
    def test_deferred_acquisition(self) -> None:
        calls: list[str] = []
        def opener() -> StringIO:
            calls.append('open')
            return StringIO('a')
        manager = TextSession(opener)
        self.assertEqual(calls, [])
        with manager as stream:
            self.assertEqual(calls, ['open'])
            self.assertEqual(stream.read(), 'a')
        self.assertTrue(stream.closed)

    def test_normal_close_once(self) -> None:
        stream = CountingStream('x')
        self.addCleanup(stream.close)
        with TextSession(lambda: stream) as handle:
            self.assertIs(handle, stream)
            self.assertFalse(handle.closed)
        self.assertTrue(stream.closed)
        self.assertEqual(stream.calls, 1)

    def test_body_error_identity(self) -> None:
        stream = StringIO('x')
        self.addCleanup(stream.close)
        original = ValueError('bad row')
        with self.assertRaises(ValueError) as caught:
            with TextSession(lambda: stream):
                raise original
        self.assertIs(caught.exception, original)
        self.assertTrue(stream.closed)

    def test_keyboard_interrupt(self) -> None:
        stream = StringIO('x')
        self.addCleanup(stream.close)
        with self.assertRaises(KeyboardInterrupt):
            with TextSession(lambda: stream):
                raise KeyboardInterrupt()
        self.assertTrue(stream.closed)

    def test_return(self) -> None:
        stream = StringIO('alpha')
        self.addCleanup(stream.close)
        def read() -> str:
            with TextSession(lambda: stream) as handle:
                return handle.read()
        self.assertEqual(read(), 'alpha')
        self.assertTrue(stream.closed)

    def test_break_partial_read(self) -> None:
        stream = StringIO('a\nb\n')
        self.addCleanup(stream.close)
        with TextSession(lambda: stream) as handle:
            for line in handle:
                self.assertEqual(line, 'a\n')
                break
            self.assertEqual(handle.tell(), 2)
        self.assertTrue(stream.closed)

    def test_closed_reentry(self) -> None:
        manager = make_session('a')
        with manager as stream:
            pass
        with self.assertRaises(RuntimeError):
            with manager:
                self.fail('closed instance entered again')
        self.assertTrue(stream.closed)

    def test_nested_reentry(self) -> None:
        manager = make_session('a')
        with manager as stream:
            with self.assertRaises(RuntimeError):
                with manager:
                    self.fail('nested entry unexpectedly succeeded')
            self.assertFalse(stream.closed)
        self.assertTrue(stream.closed)

    def test_factory_creates_fresh_sessions(self) -> None:
        with make_session('a') as first:
            with make_session('b') as second:
                self.assertIsNot(first, second)
                self.assertEqual(second.read(), 'b')
            self.assertFalse(first.closed)
            self.assertTrue(second.closed)
        self.assertTrue(first.closed)

    def test_opener_failure_is_terminal(self) -> None:
        calls: list[str] = []
        def opener() -> StringIO:
            calls.append('attempt')
            raise OSError('cannot acquire')
        manager = TextSession(opener)
        with self.assertRaises(OSError):
            with manager:
                self.fail('body entered')
        with self.assertRaises(RuntimeError):
            with manager:
                self.fail('failed session reused')
        self.assertEqual(calls, ['attempt'])

    def test_closed_stream_rejected(self) -> None:
        stream = StringIO('x')
        stream.close()
        with self.assertRaises(ValueError):
            with TextSession(lambda: stream):
                self.fail('closed resource accepted')

    def test_wrong_opener_result(self) -> None:
        invalid = cast(Callable[[], StringIO], lambda: 42)
        with self.assertRaises(TypeError):
            with TextSession(invalid):
                self.fail('wrong resource accepted')

    def test_invalid_configuration(self) -> None:
        with self.assertRaises(TypeError):
            TextSession(cast(Callable[[], StringIO], None))
        with self.assertRaises(TypeError):
            make_session(cast(str, 42))
        with self.assertRaises(ValueError):
            make_session('x' * 4097)

    def test_text_boundaries(self) -> None:
        for text in ('', 'x' * 4096):
            with self.subTest(length=len(text)):
                with make_session(text) as stream:
                    self.assertEqual(stream.read(), text)
                self.assertTrue(stream.closed)

    def test_cleanup_failure_after_success(self) -> None:
        stream = FailingCloseStream()
        self.addCleanup(StringIO.close, stream)
        manager = TextSession(lambda: stream)
        with self.assertRaisesRegex(OSError, 'release failed'):
            with manager:
                pass
        self.assertFalse(stream.closed)
        with self.assertRaises(RuntimeError):
            with manager:
                self.fail('failed release must not allow reuse')
        stream.close()
        self.assertTrue(stream.closed)

    def test_cleanup_failure_during_body_error(self) -> None:
        stream = FailingCloseStream()
        self.addCleanup(StringIO.close, stream)
        primary = ValueError('primary')
        with self.assertRaises(OSError) as caught:
            with TextSession(lambda: stream):
                raise primary
        self.assertIs(caught.exception.__context__, primary)
        self.assertFalse(stream.closed)
        stream.close()
        self.assertTrue(stream.closed)


if __name__ == '__main__':
    unittest.main()
```

Expected: 16 test methods pass. The cleanup-failure tests use a synthetic stream that fails once, then succeeds when explicitly closed. `addCleanup` ensures the test itself can release its fixture even if an assertion fails; for the intentionally failing close subclass, the registered fallback calls the base StringIO close directly so the injected failure cannot also sabotage fixture teardown. The normal test checks the number of close calls before the test's extra safety cleanup runs. Retaining a stream reference throughout the tests makes failure visible without relying on collection. For test doubles, model only the relevant documented behavior; do not treat fake success as proof of every OS or driver behavior.

| Acceptance ID | Independent expected result | Tests |
|---|---|---|
| CM-01 | No acquisition at construction; one on entry | deferred acquisition |
| CM-02 | Same handle returned; exactly one owner close | normal close |
| CM-03 | Original exception visible; cleanup also occurs | body error, KeyboardInterrupt |
| CM-04 | Early return and partial read close the stream | return, break |
| CM-05 | Re-entry denied without closing an active outer resource | closed and nested reentry |
| CM-06 | Fresh scopes have independent handles | factory creates fresh sessions |
| CM-07 | Failed opener cannot run body or retry same manager | opener failure |
| CM-08 | Invalid configuration and resource types rejected | closed stream, wrong result, invalid config |
| CM-09 | Empty and maximum accepted text are valid | text boundaries |
| CM-10 | Cleanup failure is visible; no false success or reuse | cleanup failure tests |

**Mutation drill:** run the passing suite. In a disposable copy replace `stream.close()` in the manager with `pass`. At least the real closed-state checks must fail. Restore it. Next change `return False` in exit to `return True` (the annotation will also become inconsistent). The exception-preservation tests must fail. Restore and rerun unchanged tests. Never weaken the tests to make an incorrect implementation pass. Capture baseline, defect, restoration and the actual failing test names. A failure-free mutated suite means the test oracle may be inadequate.

### G03: static interface verification (intermediate)

M11 introduced optional static typing. `contextlib.AbstractContextManager[T]` describes a synchronous context manager whose entry value has type `T`; Python 3.13 supports a second type argument for the exit return type. A manager with the appropriate structural methods can be passed to an API expecting this interface. No inheritance is required merely to express compatible behavior. The type annotation does not prove release or ownership.

Create `typing_positive.py`:

```python
from contextlib import AbstractContextManager
from io import StringIO
from text_session import make_session


def label(scope: AbstractContextManager[StringIO]) -> str:
    with scope as handle:
        return handle.readline().strip()


assert label(make_session('alpha\n')) == 'alpha'
```

Separately create `typing_negative.py` with the following *checker-only* fixture. Do not execute it as a passing runtime example.

```text
from contextlib import AbstractContextManager
from io import StringIO
from text_session import make_session

wrong_scope: AbstractContextManager[int] = make_session('alpha')
wrong_text = make_session(42)
with make_session('alpha') as handle:
    number: int = handle
```

With a compatible pinned mypy version installed in your virtual environment, record `python -m mypy --version` and run `python -m mypy --strict --python-version 3.13 text_session.py typing_positive.py`, then separately `python -m mypy --strict --python-version 3.13 typing_negative.py`. The first is intended to pass; the second should diagnose incompatible entry-value type, input type and assignment. These are expected outcomes, not claims about a particular checker run. Inspect actual diagnostics and versions; never add broad ignores or casts to hide failures. If the checker is unavailable, record that verification as outstanding. Runtime verification remains separately required.

## 15. Correctness, complexity and engineering trade-offs

### Reason from the contract, not the syntax

For the guided session the invariants are: before entry no stream is acquired by the manager; active means one exclusively owned stream was obtained successfully; closed means the release call returned normally; failed means no new entry is permitted. Under the trusted StringIO contract, successful close makes its stream unusable for subsequent reads. An externally closed borrowed alias could violate active usability: the API requires consumers not to close or transfer the owned stream themselves.

A simple proof by cases: if entry fails, the scope cannot run and the caller sees the failure. If entry succeeds, Python invokes exit on each ordinary departure; the manager attempts release, marks success only after that call returns, and returns False. Consequently a body exception is not suppressed. If release fails, failure is visible, and no reuse is permitted. This does not prove release succeeded in the failure path. These are behavioral claims under the stated assumptions, not guarantees for arbitrary hostile code or asynchronous interruption at any instruction.

The protocol introduces a fixed number of method calls for one manager, excluding their contents. With `k` successfully entered nested managers, the protocol requires `k` exit invocations during ordinary unwinding, so the structural overhead is O(k) time and O(k) live nesting state, plus acquisition, body and release costs. Reading `n` characters requires processing O(n) characters in a typical sequential reader; accumulating them requires additional storage proportional to the result. The guided `StringIO` source already holds all text in memory, so it is not a streaming-memory benchmark. A real file read one bounded record at a time can keep per-record state bounded, but unbounded line lengths, buffering or a consumer that collects everything can defeat that claim.

Resource cost is often more important than call overhead: a connection held during unrelated CPU work cannot serve another request; a transaction held during a remote call may increase lock duration; a large file fully materialized in a context still consumes memory. Measure real duration, descriptor count or pool utilization under representative loads before claiming a performance improvement. This lesson establishes correctness, not a benchmark or scalability claim.

| Design | Benefit | Limitation / choose when |
|---|---|---|
| Direct `with open(...)` | Clear standard contract | Prefer when no custom policy is needed |
| `try/finally` | Explicit and flexible | Good for one-off cleanup; caller must maintain all paths |
| Class manager | Named state, reusable abstraction, typed entry | Extra implementation complexity; useful for nontrivial lifecycle |
| Borrowed resource | Caller can coordinate a larger scope | Requires explicit ownership; borrower must not close |
| Fresh manager factory | Repeatable operations without shared active state | Acquisition cost occurs for each call |
| Suppressing manager | Concise recovery of expected narrow failures | Can obscure data loss if scope or exception class too broad |

A library should document ownership, valid reuse, exception policy and cleanup failure behavior at its boundary. A scope should represent one coherent responsibility. Do not add logging, retries, validation, metrics and unrelated business behavior to the same manager just because it is an attractive hook.

## 16. Systematic debugging and refactoring

Debug a context-manager defect by locating its phase, not by immediately adding a broad exception handler.

| Symptom | Investigate | Corrective approach |
|---|---|---|
| `TypeError` when entering | Is the value a context manager or only a resource/factory? | Use the documented API; if factory, call it; if close-only object, consider `closing` with ownership |
| Body never executes | Did context expression, lookup or entry fail? | Preserve traceback; inspect partial acquisition |
| Value unexpected after `as` | What does entry return? | Document and test entry type/value independently |
| Stream still open after exit | Did the exit execute and release succeed? Is this a transaction-only scope? | Retain alias; test actual resource state |
| Stream closed too early | Did borrower close it or did lazy work escape scope? | Clarify ownership; consume inside owner scope |
| Original error disappears | Is exit truthy? Is exception caught inside suite? | Test exact exception and policy |
| Cleanup error masks original | Inspect exception chaining | Preserve failure evidence; design recovery |
| Second use fails | Is the manager single-use or non-reentrant? | Construct fresh instance unless reuse supported |
| Test passes despite omitted close | Was handle destroyed before checking? Did mock only record a call? | Hold reference and inspect state; mutate implementation |

**Demo 15 — refactoring a lazy use-after-close bug.**

```python
from io import StringIO

with StringIO('a\nb\n') as stream:
    lazy = (line.strip() for line in stream)
try:
    next(lazy)
except ValueError:
    print('read attempted after owner exited')
finally:
    lazy.close()

with StringIO('a\nb\n') as stream:
    count = sum(1 for line in stream if line.strip())
assert count == 2 and stream.closed
```

The deferred expression captures an iterator that cannot read after the owner exits. The corrected design consumes it while the resource remains available and returns an ordinary aggregate. For a genuinely streaming public API, return an explicit resource-managed scope instead of handing out an unexplained live iterator. Test partial consumption and exceptions independently. Do not solve the lifetime bug by indiscriminately converting large data to a list.

**Review procedure:** reproduce the smallest failure using synthetic input, write the expected observable result, identify owner and borrower, draw entry/exit order, add a regression test, make one small correction, rerun the unchanged suite, and explain which public behaviors changed. A change from suppressing to propagating exceptions is a contract change, not necessarily a behavior-preserving refactor. Document it separately. Avoid putting actual exception contents, path names or raw records into production telemetry unless a reviewed privacy policy permits it.

## 17. Independent programming exercises (no complete solutions)

All exercises below are associated with 12.06. Use Python 3.13, a disposable local workspace, standard library only, synthetic text and at most 4,096 characters per fixture. Use explicit input validation when needed, not assertions for untrusted values. Create temporary scripts and tests locally; do not change the curriculum directory. Annotate public interfaces, run ordinary tests first, then run a pinned static checker where available and record actual outcomes. Keep tests and evidence after the activity. Each task builds on the preceding guided labs but must be implemented without copying their solution. The hints are graduated; read one only when stuck. No network or expensive services are required.

### E01 — scoped reading versus borrowing (foundation)

**Objective and prerequisites:** apply §5–6 and §11 with actual local temporary files, M07 UTF-8 and M06 exceptions. Write `read_first(path: Path) -> str | None` to own the file scope and `first_nonempty(stream: TextIO) -> str | None` to borrow an open text stream. Use only caller-created temporary paths. The borrowed function must consume lines incrementally, strip whitespace and return the first nonempty line or None on exhaustion. Treat invalid encoding or file I/O errors as failures, not missing data. The owning function must release on normal return and exceptions; the borrowing function must never release the stream. No writes from either function.

**Example:** `\n  alpha\n beta\n` -> `alpha`; all blank lines -> None. A missing temporary path -> FileNotFoundError. An already closed stream -> documented underlying read failure. A file with invalid UTF-8 -> UnicodeDecodeError under the normal strict decoding policy (do not assume an exact read at which buffering surfaces it).

**Decompose:** determine ownership first, implement the borrowed function, add the owner wrapper, then run synthetic fixtures. Hint 1: a return within a managed scope still exits it. Hint 2: make the borrowed helper the sole record-selection implementation. Hint 3: to verify owning closure independently, create a separate injectable opening seam for a trusted test double and retain its handle, while keeping a real temporary-file integration test.

**Acceptance:** test normal, empty, whitespace-only, missing path, invalid encoding, partial consumption and real closed state in the injectable ownership variant. Verify a borrowed stream remains open and its next unread line is correct. Explain O(n) time in scanned characters and auxiliary memory depending on maximum line length. Submit functions, tests, actual outputs and an ownership diagram. Demonstrate why `return generator_expression` from a closed scope is not equivalent.

### E02 — reusable but non-reentrant logical scope (intermediate)

**Objective and prerequisites:** apply §7, §10–11 and M10 object state. Implement a `ModeScope` manager around a synthetic `Settings` object with a mode string. Enter temporarily sets mode to a specified validated value and returns the Settings object; exit restores the original value even when the body raises, without suppression. The same manager can be reused sequentially, but a nested entry of the same instance must raise RuntimeError before changing state. Restrict valid modes to `normal` and `diagnostic`. No global settings, real environment changes or threads.

**Example:** Settings starts `normal`; inside it is `diagnostic`; afterward `normal`. Change initial mode before a second entry; the manager restores the *new* prior value, not the value captured during construction. Invalid target mode is rejected before mutation. Failure of nested entry leaves the outer active state intact.

**Decompose:** write state table and invariants, validate configuration, save prior state at entry, restore at exit, then clear active state. Hint 1: one saved value is sufficient for non-reentrant use. Hint 2: nested rejection must happen before overwriting that value. Hint 3: use tests that hold a reference to the Settings object and inspect its exact state rather than relying on printed messages.

**Acceptance:** normal, exceptional, return, two sequential entries with distinct prior values, invalid target, nested entry rejection, two independent settings objects. State the assumption that ordinary assignment to this simple Settings field cannot raise an application-level failure; do not extrapolate to hostile descriptors. Submit state diagram, annotated class, tests and a mutation that removes restoration. Complexity: constant local manager state, ignoring the retained settings object. Explain what additional state reentrancy would require and why it is not needed here.

### E03 — narrow exception suppression (intermediate)

**Objective and prerequisites:** apply §9–10 with an explicit policy. Build `OptionalLabelScope` that suppresses exactly a custom `OptionalLabelMissing` exception (define a subclass of Exception) and records a Boolean `missing` flag on the manager. Each instance is single-use. Entry resets no caller data; return a separate synthetic label token. No resources are allocated. On normal completion `missing` is False; on the specified exception True; other exceptions remain visible and the flag is False. Decide and document exact type versus subclass matching (for this task, use exact matching). Do not suppress KeyboardInterrupt, ValueError or an unrelated FileNotFoundError.

**Example:** raise OptionalLabelMissing inside -> no exception outside, flag True. Raise ValueError inside -> same exception visible, flag False. A subclass of OptionalLabelMissing must propagate for the exact-match policy. Re-enter after exit -> RuntimeError. The statement after a suppressed exception *inside* the scope is never reached.

**Decompose:** define policy before methods, track single-use state, test exception identities. Hint 1: exit sees None when no exception escapes. Hint 2: return a boolean only according to the allowed type. Hint 3: a test that checks a marker set after the failing line can prove that suppression did not resume the suite.

**Acceptance:** normal, expected exception, subclass, unrelated error, interruption, reuse, and a mutation changing exit to always return True. Use tests for flags and control-flow markers. No cleanup beyond logical state transition; explain why a general `suppress` utility may be simpler if the flag is unnecessary. Submit contract, implementation and unchanged test results.

### E04 — owned generator pipeline with early stop (applied)

**Objective and prerequisites:** integrate 12.01–03, 12.08 and this lesson; prepare for the module project. Build a factory returning a manager for a single fresh StringIO containing synthetic integer lines. A separate borrowed generator parses lines lazily and yields nonnegative integers, with blank lines ignored. Reject negative or malformed lines by raising ValueError at consumption time. A caller consumes at most a validated nonnegative limit (integer excluding bool), preserving zero as data. The owner must close even if the consumer stops early, the parser fails, or the consumer raises. No generator-owned external resources; define explicitly whether the borrowed parser is closed by the caller on early stop. Use a bounded fixture and do not materialize more than the limit. The `limit=0` case must not pull a record.

**Examples:** `0\n3\nbad\n` with limit 2 -> `[0, 3]` without reading `bad`; limit 3 -> ValueError; limit 0 -> `[]`; `-1\n` with limit 1 -> ValueError; empty input -> `[]`. Do not silently swallow parser errors. Include a consumer that deliberately raises after one record. Use an alias or injected opener for real closed-state assertions; keep the parser reference to show explicit closure on early exit if that is your contract.

**Decompose:** write source/owner/borrower diagram; implement pure parsing; define the limit contract before consuming; compose the caller; then inject failures. Hint 1: a count limit must be enforced before asking for the next value. Hint 2: choose explicit `closing` around the parser if you own that generator. Hint 3: an outer owner scope must outlive all borrowed reads. Explain why timing a generator factory is not timing this work (12.04–05).

**Acceptance:** test every sample, invalid limits (negative, bool, noninteger), producer failure, consumer failure, early termination and cleanup. Use a count of upstream pulls or the retained source position to prove no unnecessary reads, not just output equality. Use a mutation that reads one extra record or omits source closure; unchanged tests must detect it. Time O(scanned characters), local output memory O(limit) values plus input storage, not a universal bounded-memory claim. Submit code, tests, a trace of one failure, an ownership decision and a review note. No complete solution is supplied; ask for feedback only after your independent attempt.

## 18. Industry applications and architectural judgment

| Domain | Example | Engineering decision / limitation |
|---|---|---|
| Backend | Request-scoped database connection | Return or close according to pool contract; transaction may be a separate scope |
| Data engineering | Read a partition or stream logs | Keep handle live during lazy consumption; bound buffers and record lengths |
| DevOps/SRE | Temporary diagnostic artifact | Use disposable files, close before removal, avoid storing credentials |
| ML engineering | Dataset iterator or temporary evaluation artifact | Distinguish file lifetime from batch lifetime; test early stop and parser errors |
| MLOps | Experiment run or telemetry scope | Decide whether failed runs are marked failed; no silent success on cleanup error |
| GenAI | Provider response stream | Close using provider's documented lifecycle; do not assume synchronous iterator semantics for async APIs |
| Agentic AI | Scoped tool resource or sandbox lease | Close/release even if a tool step fails; authorization and external rollback are separate |
| AI infrastructure | Inference slot or device lease | Return resource according to pool policy; release may not free all allocator-cached memory |

These are transfer scenarios, not actual integrations. A synchronous context manager neither creates concurrency nor implements distributed cancellation, timeouts, retries, security isolation or transactions by itself. A local `with` cannot undo an already completed remote API call. Design idempotency, failure recovery and observability at their proper architecture boundaries.

In the Module 12 lazy-log project the source owns its file, transformations borrow records, and the consumer's lifetime must encompass actual iteration. Timing should measure the work that the metric claims to measure; close behavior should be tested even if telemetry fails. This lesson's contract prepares you to combine multiple scopes in File 07 and to verify the project later.

## 19. Knowledge assessment and AI-assisted coding verification

Answer before running code or consulting AI. Explain each answer, then construct a small counterexample or test for uncertain answers. The questions intentionally have no complete answer key here.

1. What is the difference between object reachability and resource ownership?
2. Why does a close call after an operation not guarantee release when the operation raises?
3. What is deterministic cleanup, and what does it not guarantee?
4. What does `with expression as value` bind? Can value differ from the manager?
5. When does Python arrange the exit call, and what happens if entry raises?
6. Why is failed `as` target unpacking treated as a protected-region failure?
7. Which three arguments are passed to exit on normal completion?
8. What happens on a return from the body if exit raises?
9. Does a truthy exit result cancel an ordinary break? What about an active exception?
10. Where does execution resume after suppression?
11. Why is always returning True an unsafe default?
12. How is a cleanup failure during a body exception represented in the example's exception chain?
13. Who releases a partially acquired resource if entry fails before returning?
14. Why does `with conn` not necessarily close a connection?
15. What is the difference between single-use, reusable and reentrant managers?
16. Why does reentrancy not imply thread safety?
17. How can a borrowed parser avoid closing its owner's stream?
18. Why is breaking a generator loop not equivalent to exiting its resource scope?
19. How would you test that a missing close is detected without relying on object finalization?
20. What does `AbstractContextManager[StringIO]` express, and what behavioral property does it not establish?

**AI-generated-code review drill:** after attempting E02, inspect a generated or manually defective implementation in a disposable copy. Before trusting it, identify the exact contract, verify that its entry returns the expected value, confirm nested entry cannot overwrite previous state, check whether exit suppresses unintended exceptions, and inspect restoration of the actual Settings object. Add a holdout case with a changed prior mode. Compare a clean baseline, one deliberate mutation and restoration. Refuse broad diagnostic suppressions, deleted tests, or a claim that a mock call proves resource release. Explain every change and reproduce one correction without AI. Keep only synthetic data in prompts and evidence. Do not run arbitrary generated shell commands or install unverified packages.

## 20. Completion evidence and lesson gate

This gate assesses your learning, not whether the Markdown file has been authored. Use your stage completion-evidence template when available; do not create a competing stage policy. Keep a local record with date, Python implementation/version, OS, test command, dependency versions, checker/version/configuration if applicable, inputs, independently predicted outcomes, actual results, failure cases, corrective change, mutation evidence and limitations. Store no real secrets, personal data or production logs.

| Gate | Required independent evidence |
|---|---|
| D01 | Explain ownership and draw a correct resource lifetime diagram |
| D02 | Translate manual try/finally into a managed scope and explain failure conditions |
| D03 | Trace normal, exceptional, return and binding-failure execution |
| D04 | Demonstrate actual closure after normal exit and body failure with retained reference |
| D05 | Prove a failed entry is cleaned internally without its automatic exit |
| D06 | Demonstrate narrow suppression and visible unexpected error |
| D07 | Explain transaction vs resource lifetime and single-use/reuse/reentrancy |
| D08 | Implement independent E01–E04 with passing acceptance tests; detect a deliberate defect |
| D09 | Explain and verify relevant type contracts; record actual static checker status separately |
| D10 | Defend the resource and exception policy without AI; answer assessment questions |

Suggested threshold: answer at least 16/20 accurately without help, correct every missed question, and pass all critical practical gates. A resource leak, swallowed unexpected exception, invalid ownership transfer, unverified required checker or missing evidence is not a pass. Record pending/blocked checks; remediate the smallest failed area and rerun the full relevant suite. Do not claim mastery based on reading or copying code. Review how this evidence feeds the Module 12 completion gate later.

When ready, proceed to [07-enter-exit-contextlib-contextmanager-and-exitstack.md](07-enter-exit-contextlib-contextmanager-and-exitstack.md), which expands the entry/exit contract into generator-based managers, dynamic resource composition and partial multi-resource acquisition. The link names the scheduled curriculum file; it becomes usable when that file is authored in the original tree.
