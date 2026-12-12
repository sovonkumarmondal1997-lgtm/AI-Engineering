# 12.07 — `__enter__`, `__exit__`, `contextlib.contextmanager` and `ExitStack`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC03-Context-Managers-and-Resource-Composition/`  
**File:** `07-enter-exit-contextlib-contextmanager-and-exitstack.md`  
**Category position:** 43/69 · **Module position:** 08/14  
**Learning baseline:** Python 3.13 · **Suggested study time:** 4–6 hours, including guided work but excluding prerequisite remediation.

## 1. Purpose and learning outcomes

Imagine a data-processing job that must open three dataset shards. The first file opens successfully; the second is missing; the third is never attempted. Who closes the first file? What if the second acquisition itself opens a handle and then fails a validation check? A correctly written resource manager must handle both levels of failure, not just the happy path. Now imagine that the number of files is chosen at runtime rather than written into the program. A fixed sequence of `with` statements cannot conveniently express an arbitrary number of resources. This lesson solves these problems using composition of Python context managers.

In 12.06 you learned a single resource's lifecycle. Here you will design resource managers using two styles, then compose resources whose lifetimes overlap. The central idea is **register cleanup as soon as ownership has been successfully acquired, before attempting the next fallible operation**. The owner must have a way to release what it acquired even if subsequent setup, validation or processing fails.

By the end, you should independently be able to:

- Implement class-based `__enter__` and `__exit__` methods, including explicit exception policies and entry rollback.
- Translate a single-resource class manager into a generator-based manager using `@contextmanager` and trace its suspension and exit.
- Distinguish a generator function, a generator object, a context-manager factory, a manager instance and its entry value.
- Explain why a generator manager must yield exactly once and why catching a body exception without re-raising may suppress it.
- Compose fixed and dynamic groups of resources and derive their reverse-order release sequence.
- Select `ExitStack.enter_context`, `push`, `callback`, `pop_all` and `close` according to their contracts.
- Prove partial-acquisition cleanup and distinguish the responsibilities of a failing manager and the surrounding stack.
- Preserve errors by default, test cleanup failures and demonstrate actual closed resource state on normal, exceptional and early exits.
- Design bounded, typed, testable resource-composition APIs and choose simpler alternatives when dynamic composition is unnecessary.

## 2. Prerequisites, curriculum boundaries and readiness

Required: M06 exception handling, `finally` and foundational `with`; M07 UTF-8 file I/O; M10 instance methods, class design and composition; M11 callable types and interface contracts; M09 basic tests; 12.01–03 generators, 12.08 generator cleanup, 12.04–05 decorators, and especially 12.06 context managers. Revisit M14 contextlib utilities later as an application rather than treating them as admission requirements.

**Admission diagnostic (no AI):** implement a `with`-compatible object that returns a string from entry and records the exit exception type. Predict what happens when the block raises `ValueError`. Then trace one generator across its first `yield` and explain why breaking a loop need not close it. Finally, write a `try/finally` that releases an acquired synthetic resource if validation fails. If any task is difficult, revise 12.06, 12.08 or M06 as appropriate before doing the multi-resource lab.

| Current scope | Boundary and handoff |
|---|---|
| Class protocol and entry rollback | Builds on 12.06; do not repeat every single-resource state-machine detail |
| Generator-based manager | Uses 12.01–03, 12.08 and decorator mechanics from 12.04–05 |
| Dynamic synchronous resource composition | Main focus of this lesson; M14 extends standard-library recipes |
| Log parsing and timing | Module project integrates these; this lesson uses small first-record reads only |
| Database transactions, atomic file publication | M14 and later production modules; no distributed transaction promises |
| Async managers, cancellation, `AsyncExitStack` | M19, not implemented here |
| Object destruction, descriptor resolution, interpreter internals | M13/M27, not required for resource ownership |

The roadmap's recommended study order and authoring order differ; the preceding lesson and earlier cleanup lessons together supply the concepts required here. Passing this lesson is not evidence that any previous module gate has been completed.

## 3. Learning workflow, environment and safety

Use Python 3.13 in a disposable directory. Record `python --version` and `python -c "import platform; print(platform.python_implementation(), platform.platform())"`. No third-party runtime packages, network calls, GPUs, cloud accounts or real credentials are required. If using a checker, follow M08/M11's isolated environment procedure, record its exact version and use a compatible configured Python target. The examples use only in-memory streams and small files under temporary directories.

Each `python` fence is independently runnable except the explicitly named lab files and positive typing fixture, which share a directory. Save a block in a local script and run it without `-O`; the assertions are teaching checks, not input validation. The negative checker fixture is labeled as text and is not a passing runtime example. Keep all exercise files outside the curriculum tree (only this Markdown belongs in it). Use synthetic data and never point the exercise at production directories or unrestricted user-supplied paths. Limit resources and input size; close before deleting temporary files, particularly on Windows.

For every example: predict the entry and exit events on paper, execute, change one condition, observe the resulting exception, restore the example, write a test with an independently derived expectation, and explain the result without AI. For resource tests, retain references to acquired objects so automatic finalization cannot make an omitted close look correct. After recording the result, use fallback test cleanup to leave no open resources. Do not force garbage collection as a substitute for a correct ownership design.

## 4. First principles — one responsibility per resource lifetime

A resource can be a file, an in-memory buffer, a reserved slot, a transaction or a temporary setting. A manager defines the start and end of that resource's usable scope. The object returned by entry might be the manager itself, an actual stream, a domain-specific lease or even `None`. The `as` name is not automatically an owner; ownership follows the API contract.

| Term | Working meaning |
|---|---|
| Acquisition | Obtain a resource or enter a logical scope |
| Registration | Record the action needed when that scope ends |
| Rollback | Undo already completed setup after a later setup step fails |
| Composition | Arrange multiple lifetimes together without mixing their business logic |
| Unwinding | Execute pending cleanup operations as scopes are exited |
| LIFO | Last registered, first executed |
| Transfer | Hand responsibility for pending cleanup to another explicit owner |
| Borrowing | Use an object while its owner remains responsible for release |

Consider a resource B whose shutdown writes to A. If A is closed first, B can no longer flush safely. Enter A, enter B, do work, exit B, exit A. For each successful acquisition you must know who owns the cleanup, and whether it requires another resource to remain alive. LIFO is a natural match to this nested dependency, not a universal resource-dependency solver. You must register in the correct order; cyclic lifetime dependencies need a different design.

```text
Time →        acquire A      acquire B      work      release B      release A
A lifetime    [------------------------------------------------------------]
B lifetime                   [-----------------------------]
```

For a fixed number of resources, nested `with` statements already express these lifetimes. For a variable count, `ExitStack` stores the exit responsibilities as you acquire each resource. It is not a thread pool, a transaction coordinator, a garbage collector or a lock.

## 5. Class-based managers: the protocol in action

A class is a good representation when you need explicit identity, mutable lifecycle state, configurable policy or additional methods. A minimal manager implements entry and exit. The entry result is separate from the object on which exit is invoked. Use annotations from M11 to express the result and error contract. The following manager is an illustrative single-use lease, not a real connection pool.

```python
from types import TracebackType

class Lease:
    def __init__(self, label: str, events: list[str]) -> None:
        self.label = label
        self.events = events
        self.state = "new"

    def __enter__(self) -> str:
        if self.state != "new":
            raise RuntimeError("lease is single-use")
        self.state = "active"
        self.events.append(f"enter:{self.label}")
        return self.label

    def __exit__(self, exc_type: type[BaseException] | None,
                 exc: BaseException | None,
                 tb: TracebackType | None) -> bool:
        if self.state != "active":
            raise RuntimeError("lease not active")
        self.state = "closed"
        self.events.append(f"exit:{self.label}:{exc_type.__name__ if exc_type else 'ok'}")
        return False

trace = []
lease = Lease("slot-1", trace)
with lease as value:
    assert value == "slot-1" and lease.state == "active"
    assert value is not lease
assert lease.state == "closed"
assert trace == ["enter:slot-1", "exit:slot-1:ok"]
print(trace)
```

Expected: `['enter:slot-1', 'exit:slot-1:ok']`. The event list is deliberately supplied by the caller to make transitions observable. It is not a mutable default shared by every instance. The manager is responsible for its lifecycle; the string is just a token. If you instead intend the caller to invoke methods on the lease, return `self` and annotate the corresponding type (M11 `Self`).

### Exception information and return values

On exception-driven exit, the manager receives the exception class, the actual exception object and its traceback. On ordinary exit, including a `return`, `break` or `continue` that leaves the scope, all three arguments are `None`. A truthy return on exception-driven exit tells Python to suppress the escaping exception. `False` or `None` means do not suppress. On normal exit the return value is ignored. An exception raised by exit itself can replace the pending exception; this is not the same as returning `False`.

```python
from types import TracebackType

class Observe:
    def __init__(self) -> None:
        self.seen: BaseException | None = None
        self.had_traceback = False

    def __enter__(self):
        return self

    def __exit__(self, exc_type: type[BaseException] | None,
                 exc: BaseException | None, tb: TracebackType | None) -> None:
        self.seen = exc
        self.had_traceback = tb is not None
        assert exc_type is (type(exc) if exc is not None else None)

manager = Observe()
failure = ValueError("synthetic failure")
try:
    with manager:
        raise failure
except ValueError as caught:
    assert caught is failure
else:
    raise AssertionError("exception lost")
assert manager.seen is failure and manager.had_traceback
```

The recorded exception can keep a traceback and its referenced objects alive. This is useful in a bounded teaching test, not a recommendation to keep full exceptions or tracebacks indefinitely in service state. For production telemetry, prefer redacted, bounded fields and a policy for logging failures. Do not manually call `__exit__` as a replacement for `with` merely to collect error details; doing so requires you to implement the surrounding control flow correctly.

## 6. Entry failure is a separate responsibility

The `with` protocol arranges exit only after entry succeeds. A manager that acquires an object, then raises inside entry, must undo that acquisition itself. The same principle applies to a factory that opens something and raises before returning the manager. The surrounding scope cannot clean an object it was never told about.

```python
from io import StringIO

class ValidatedBuffer:
    def __init__(self, text: str) -> None:
        self.text = text
        self.buffer: StringIO | None = None
        self.exit_calls = 0
        self._used = False

    def __enter__(self) -> StringIO:
        if self._used:
            raise RuntimeError("buffer manager is single-use")
        self._used = True
        stream = StringIO(self.text)
        self.buffer = stream
        try:
            if stream.readline().strip() != "HEADER":
                raise ValueError("missing header")
            return stream
        except BaseException:
            stream.close()
            raise

    def __exit__(self, exc_type, exc, tb) -> None:
        self.exit_calls += 1
        if self.buffer is not None:
            self.buffer.close()

bad = ValidatedBuffer("INVALID\n")
try:
    with bad:
        raise AssertionError("body should not run")
except ValueError:
    pass
else:
    raise AssertionError("entry should fail")
assert bad.exit_calls == 0
assert bad.buffer is not None and bad.buffer.closed

good = ValidatedBuffer("HEADER\ndata\n")
with good as stream:
    assert stream.readline() == "data\n"
assert good.exit_calls == 1 and stream.closed
try:
    with good:
        raise AssertionError("reused manager entered")
except RuntimeError:
    pass
else:
    raise AssertionError("reuse should fail")
```

This teaching manager is deliberately single-use, including after failed entry. Reuse is rejected before a new acquisition can replace the previous state. The `except BaseException` is for cleanup followed by an unconditional re-raise, not for swallowing interrupts or exits. If `close()` fails, that error can escape while the entry failure remains in its exception context. The buffer is retained intentionally for inspection.

| Failure position | Cleanup responsibility |
|---|---|
| Manager factory fails before returning | Factory owns any partial setup |
| Manager A enters successfully; B factory fails | A exits via enclosing scope |
| B opens a resource, then B's entry fails | B rolls back its own setup; A still exits |
| Entry succeeds but `as` target assignment fails | Manager's exit runs |
| Body fails | Registered exits run with exception information |
| A cleanup fails | Report release failure; enclosing registered exits still get their chance during ordinary unwinding |

No exception mechanism can guarantee cleanup after abrupt process termination, an operating-system crash, or an unrecoverable failure. Even during normal Python unwinding, cleanup may fail. A manager can guarantee a cleanup attempt under its contract, not physical release under every imaginable condition.

## 7. Generator-based context managers: one suspension is the boundary

You know from 12.01–03 that calling a generator function creates an iterator whose body starts when advanced. `contextlib.contextmanager` converts a generator function into a factory for synchronous context managers. The factory is called to make a fresh manager, and entering it advances the underlying generator to its one `yield`. The yielded value becomes the entry result. Exiting resumes it normally or injects the escaping exception at the suspended `yield`. The function must finish after that single yield, unless it raises an exception. This lets `try/finally` express acquisition and release together.

```python
from collections.abc import Iterator
from contextlib import contextmanager
from io import StringIO

@contextmanager
def text_scope(text: str, events: list[str]) -> Iterator[StringIO]:
    events.append("acquire")
    stream = StringIO(text)
    try:
        yield stream
    finally:
        stream.close()
        events.append("release")

trace = []
manager = text_scope("row-1\n", trace)
assert trace == []  # body has not executed
with manager as source:
    trace.append("body")
    assert source.readline() == "row-1\n"
assert source.closed
assert trace == ["acquire", "body", "release"]
print(trace)
```

Expected: `['acquire', 'body', 'release']`. `Iterator[StringIO]` annotates the original generator function, not the final decorated factory's call result. Callers use `with text_scope(...)`, not `next(text_scope(...))`. The manager instance is single-use; call the factory again for a fresh scope. The decorated factory can be reused. Generator managers also support decorator usage through `ContextDecorator`, creating a fresh manager per decorated synchronous call; do not confuse that with measuring the consumption of a returned generator (12.04).

```text
factory call → manager holding generator (not started)
                  |
                enter → acquire → yield value [suspended]
                                        |
                                  caller body runs
                                        |
                exit  ← normal resume or throw(exception)
                  |
              finally → release → generator finishes
```

| Operation | Generator position | External observation |
|---|---|---|
| Factory called | Before body | No acquisition in the body yet |
| `with` entered | Advances to yield | Resource becomes available |
| Body executes | Generator suspended | Caller can borrow resource |
| Normal exit | Resumes after yield | Cleanup runs |
| Exceptional exit | Exception delivered at yield | Cleanup and error policy run |
| After successful exit | Generator terminated | Manager is no longer usable |

The generator function can still perform parameter binding at call time, and arguments can be evaluated before the factory is called. Deferred generator-body execution does not defer arbitrary caller-side expressions. Avoid acquiring resources in a factory argument if the ownership scope begins later.

### Exactly one yield, not a stream of results

A generator context manager is a scope, not a record producer. To supply many records, yield one iterator or stream, then let the body consume that iterator. A generator that ends before its first yield cannot supply an entry value. A generator that yields again during exit violates the protocol. CPython's contextlib reports these defects as `RuntimeError` in the examples below. Do not rely on exact diagnostic wording across implementations.

```python
from contextlib import contextmanager

@contextmanager
def missing_yield():
    if False:
        yield "never"

@contextmanager
def extra_yield():
    yield "first"
    yield "second"

for factory in (missing_yield, extra_yield):
    try:
        with factory():
            pass
    except RuntimeError as exc:
        print(type(exc).__name__)
    else:
        raise AssertionError("invalid context manager accepted")
```

Expected: two lines of `RuntimeError`. The first fails at entry, the second at exit. A branch that intentionally has no resource should still yield a defined value (perhaps `None`) if it is a valid context. Use `nullcontext` when an optional scope genuinely has no cleanup responsibility, rather than producing zero yields.

## 8. Exception propagation and suppression in generator managers

An escaping body exception is raised at the generator's suspension point, so a `try/except` surrounding `yield` observes it. This resembles `throw()` from 12.03, but `contextmanager` manages the protocol adaptation for you. A `finally` is usually sufficient if you want cleanup and normal propagation. If catching an error to record something, re-raise it. Catching and finishing normally tells the wrapper that the error was handled. The generator's return value is not a Boolean `__exit__` return contract; it is termination of the generator that matters, together with whether the original error propagates.

```python
from contextlib import contextmanager
from io import StringIO

@contextmanager
def observed(events):
    stream = StringIO("data")
    try:
        yield stream
    except ValueError:
        events.append("body failed")
        raise
    finally:
        stream.close()
        events.append("closed")

failure = ValueError("synthetic")
trace = []
try:
    with observed(trace) as stream:
        raise failure
except ValueError as caught:
    assert caught is failure
else:
    raise AssertionError("body failure disappeared")
assert stream.closed
assert trace == ["body failed", "closed"]
```

A deliberate suppression policy may be appropriate for a narrowly defined optional outcome. Do not suppress all `Exception` or `BaseException` just to keep a pipeline running. Here an absent optional label is specifically allowed, while unrelated errors must remain visible. The class and generator styles can express the same policy.

```python
from contextlib import contextmanager

class OptionalLabelMissing(Exception):
    pass

@contextmanager
def optional_label(events):
    try:
        yield
    except OptionalLabelMissing:
        events.append("optional label absent")

trace = []
with optional_label(trace):
    raise OptionalLabelMissing()
assert trace == ["optional label absent"]
try:
    with optional_label(trace):
        raise ValueError("invalid required label")
except ValueError:
    pass
else:
    raise AssertionError("unrelated failure suppressed")
```

The named exception can be raised by any code within this scope; suppression should therefore surround only the smallest operation for which it is intended. Do not use a broad optional manager around a whole batch job if it might hide a real failure. When a generator itself accidentally lets `StopIteration` escape, Python 3.13 converts it to `RuntimeError` (12.08); ordinary completion is expressed by returning or falling off the end. The contextmanager adapter handles normal generator termination separately from exceptions from the body. Do not implement a homemade adapter that assumes every `StopIteration` means a successfully handled body error.

## 9. Fixed nested managers and dynamic lifetimes

Use two nested `with` statements for a fixed pair. A multi-item `with` is another spelling of nested scopes. Later context expressions are evaluated only after the earlier entry succeeds. If the second entry fails, the first manager receives that failure at exit.

```python
from contextlib import contextmanager

@contextmanager
def tracked(label, events):
    events.append(f"open {label}")
    try:
        yield label
    finally:
        events.append(f"close {label}")

trace = []
with tracked("a", trace) as a, tracked("b", trace) as b:
    assert (a, b) == ("a", "b")
assert trace == ["open a", "open b", "close b", "close a"]
```

Now suppose the labels come from a validated list of variable length. This incorrect pattern closes each resource before using it later:

```text
resources = []
for name in names:
    with open_resource(name) as resource:
        resources.append(resource)
# Each resource has already exited its scope here.
process(resources)
```

The example is pseudocode, not a runnable program. If processing needs only one resource at a time, keep the processing inside each loop iteration; that uses fewer simultaneous resources. If all must overlap, use a dynamic scope. Avoid pre-creating already-open objects in a list comprehension before cleanup registration: an exception in the middle of the comprehension can leave the earlier acquired resources without an explicit owner.

## 10. `ExitStack` from first principles

`ExitStack` is a standard-library context manager that maintains a collection of exit actions. When its scope ends, the actions are processed from newest to oldest. It does not acquire resources merely by being constructed. A stack can have zero entries, and it can mix real context managers with plain cleanup functions. In contrast with a fixed nested `with`, the number and kinds of acquisitions can be decided programmatically.

```python
from contextlib import contextmanager, ExitStack

@contextmanager
def tracked(name, events):
    events.append("open " + name)
    try:
        yield name
    finally:
        events.append("close " + name)

events = []
with ExitStack() as stack:
    values = []
    for name in ["a", "b"]:
        values.append(stack.enter_context(tracked(name, events)))
    assert values == ["a", "b"]
    assert events == ["open a", "open b"]
assert events == ["open a", "open b", "close b", "close a"]
print(events)
```

Expected: `['open a', 'open b', 'close b', 'close a']`. This is the roadmap's basic exercise with an additional entry-value check. `enter_context` calls the manager's entry, saves its exit action after successful entry, and returns the entry value. The returned string is not what the stack needs to call exit on. It retains the required manager reference through the registered exit.

| Step | Pending stack, bottom → top | Visible events |
|---|---|---|
| Construct stack | [] | none |
| Enter a | [exit a] | open a |
| Enter b | [exit a, exit b] | open b |
| Exit begins | [exit a, exit b] | unchanged |
| Invoke exit b | [exit a] | close b |
| Invoke exit a | [] | close a |

Never rely on discarding a stack to run its callbacks. Use it in `with` or ensure a caller explicitly owns and closes it. An emptied stack can be reused for later groups, but nesting `with` on the same non-reentrant stack can empty its outer scope unexpectedly. Use a distinct stack per nested lifetime. No synchronization or concurrency protection is implied.

## 11. API reference and choosing the correct registration method

| API | Acquires? | Registers or transfers | Exception policy | Return |
|---|---|---|---|---|
| `ExitStack()` | No | Creates empty stack | None yet | stack |
| `enter_context(cm)` | Calls `cm` entry | Exit on successful entry | Exit receives current exception triple | entry value |
| `push(exit)` | No | Exit method of manager, or exit-shaped callable | Can suppress with truthy return | original argument |
| `callback(fn, *args, **kwargs)` | No | Plain callable with captured arguments | No exception triple; return ignored | original callable |
| `pop_all()` | No | Moves pending exits to a new stack | No cleanup during transfer | new owner stack |
| `close()` | No | Runs pending exits now | Starts as a nonexceptional exit | `None` |

### Plain callback versus exit-shaped callback

Use `callback` for a known release action on an already-acquired resource without a suitable context-manager interface. Use `push` for an object whose exit you want to register without entering it again, or a function accepting three exit arguments. `push` does not call entry; registering an uninitialized manager can invoke an invalid exit. Conversely, `callback` does not call the supplied function immediately. Argument expressions are evaluated when registering, but the callback is invoked later.

```python
from contextlib import ExitStack
from io import StringIO

trace = []
stream = StringIO("data")
with ExitStack() as stack:
    stack.callback(stream.close)
    stack.callback(trace.append, "before close")
    assert not stream.closed
assert stream.closed and trace == ["before close"]

try:
    with ExitStack() as stack:
        stack.callback(lambda: True)
        raise ValueError("must escape")
except ValueError:
    pass
else:
    raise AssertionError("plain callback suppressed an exception")
```

A plain callback can still raise its own exception, just as a `finally` block can. It has no protocol for accepting the pending exception or returning suppression. For resource acquisition functions that do not provide a manager, use `with ExitStack() as stack: resource = acquire(); stack.callback(release, resource)` with immediate registration. The acquire function must still roll back its own partial setup if it fails.

```python
from contextlib import ExitStack

trace = []

def log_exit(exc_type, exc, tb):
    trace.append(exc_type.__name__ if exc_type else "ok")
    return False

try:
    with ExitStack() as stack:
        stack.push(log_exit)
        raise OSError("synthetic")
except OSError:
    pass
else:
    raise AssertionError("exception suppressed")
assert trace == ["OSError"]
```

Do not call `stack.push(resource.close)` when `close` takes no exception arguments. It would be called with the exit triple and typically raise `TypeError`. Use `stack.callback(resource.close)`. Likewise, `stack.callback(manager.__exit__)` without the triple is not equivalent to `push(manager)`; manually passing three `None` values loses error context. On Python 3.11+ `enter_context` rejects non-context-manager objects with `TypeError` (older versions used `AttributeError` for that case). This is a misuse diagnostic, not comprehensive behavioral validation.

An already-acquired object may supply its own exit method. Register it only if the object is in a state where that exit is valid. This demonstration starts with an already-open StringIO; it deliberately registers exit without invoking entry.

```python
from contextlib import ExitStack
from io import StringIO

stream = StringIO("open now")
with ExitStack() as stack:
    assert stack.push(stream) is stream
    assert not stream.closed
assert stream.closed
try:
    with ExitStack() as stack:
        stack.enter_context(42)
except TypeError:
    pass
else:
    raise AssertionError("not a context manager")
```

This is not a reason to bypass entry on ordinary managers. `StringIO` is already an open resource, and its exit can close it directly. If another manager must establish internal state during entry, `enter_context` is the right method.

### Optional resources and ownership

`nullcontext(value)` returns a value within a scope without taking responsibility for release. This is useful when a caller supplies an already-owned object. The owner must keep the resource open for the full use. Never switch to closing a borrowed object merely because it happens to have a `close()` method.

```python
from contextlib import ExitStack, nullcontext
from io import StringIO

with StringIO("borrowed") as borrowed:
    with ExitStack() as stack:
        first = stack.enter_context(nullcontext(borrowed))
        second = stack.enter_context(StringIO("owned"))
        assert first is borrowed
        assert first.read() == "borrowed"
        assert second.read() == "owned"
    assert not borrowed.closed and second.closed
assert borrowed.closed
```

`closing(obj)` is a suitable simple adapter for a close-only resource when ownership is intended. It is often easier than a custom manager or a one-callback stack. A `nullcontext` does not make an unsafe concurrent resource safe, and it does not validate that the borrowed stream is open.

## 12. Unwinding errors and partial acquisition

The stack passes the current exception state to each exit as it works backwards. If an inner exit suppresses the error, the outer one sees a normal exit. If an inner exit raises a different error, the outer one receives the replacement. Exit callbacks are not independent parallel tasks. A deliberate suppression policy affects later callbacks and the caller. The safest default for resource-only managers in a processing job is not to suppress body exceptions.

```python
from contextlib import ExitStack

trace = []

def outer(exc_type, exc, tb):
    trace.append(("outer", exc_type))
    return False

def inner(exc_type, exc, tb):
    trace.append(("inner", exc_type))
    return exc_type is LookupError

with ExitStack() as stack:
    stack.push(outer)
    stack.push(inner)
    raise LookupError("optional outcome")
assert trace == [("inner", LookupError), ("outer", None)]
```

Here exact type matching is intentional. A subclass would not be suppressed. Compare this with `except LookupError`, which also catches subclasses. The same design rule applies to class-based exits: avoid returning the result of an unrelated cleanup call that might be truthy.

```python
from contextlib import ExitStack

trace = []
body_error = ValueError("body")
cleanup_error = OSError("release")

def outer(exc_type, exc, tb):
    trace.append(("outer", exc_type))
    return False

def bad_cleanup():
    trace.append("inner attempted")
    raise cleanup_error

try:
    with ExitStack() as stack:
        stack.push(outer)
        stack.callback(bad_cleanup)
        raise body_error
except OSError as caught:
    assert caught is cleanup_error
    assert caught.__context__ is body_error
else:
    raise AssertionError("cleanup error lost")
assert trace == ["inner attempted", ("outer", OSError)]
```

This models a release failure, not a resource that was successfully released. The outer callback still ran; the earlier error is visible as context in this ordinary unwinding scenario. Do not assume every collection of errors is aggregated automatically. The stack behaves like nested exits, not an error accumulator. For complex production failure policy, specify whether to preserve, chain, aggregate or escalate errors and test the chosen design. Keep telemetry simple enough not to mask failures.

### Partial acquisition of several resources

Suppose `a` succeeds and `b` raises before successful entry. The stack has `exit a`, not `exit b`. B is responsible for rollback if its own entry acquired anything. C is never attempted. This is the central distinction for the lesson.

```python
from contextlib import ExitStack
from io import StringIO

trace = []

class Handle:
    def __init__(self, name, fail=False):
        self.name = name
        self.fail = fail
        self.stream = None

    def __enter__(self):
        self.stream = StringIO(self.name)
        trace.append("open " + self.name)
        if self.fail:
            self.stream.close()  # local rollback, not __exit__
            trace.append("rollback " + self.name)
            raise ValueError("acquisition failed")
        return self.stream

    def __exit__(self, exc_type, exc, tb):
        assert self.stream is not None
        self.stream.close()
        trace.append("exit " + self.name)
        return False

a, b, c = Handle("a"), Handle("b", True), Handle("c")
try:
    with ExitStack() as stack:
        for handle in (a, b, c):
            stack.enter_context(handle)
except ValueError:
    pass
else:
    raise AssertionError("expected acquisition failure")
assert trace == ["open a", "open b", "rollback b", "exit a"]
assert a.stream is not None and a.stream.closed
assert b.stream is not None and b.stream.closed
assert c.stream is None
```

Retaining `a` and `b` makes the closed-state assertions meaningful. A log message saying `closed` is not enough: the underlying resource must really be closed or the release failure must be exposed. This example assumes appending to the local event list and closing the in-memory buffer succeed. It is not a general transaction guarantee.

## 13. Transferring ownership and rolling back complex entry

Use `pop_all` only when there is a real new owner for the cleanup responsibilities. It does not execute cleanup and does not transfer the actual resource data; it moves pending exit actions. After transfer the original stack is empty. If you lose the new stack, cleanup is no longer arranged. Retain it and use it within a clear caller contract. `close` deliberately starts with no pending exception triple, even if called from an `except` or `finally` block. If resource exits must receive the body exception, keep them inside the appropriate `with` boundary.

```python
from contextlib import ExitStack
from io import StringIO

with ExitStack() as staging:
    stream = staging.enter_context(StringIO("staged"))
    owner = staging.pop_all()
    # Immediately protect the new owner; no unrelated fallible work here.
    with owner:
        assert not stream.closed and stream.read() == "staged"
    assert stream.closed
```

The exception triple given to `close` is different from that delivered by exceptional exit. Predict these two recorded values before running:

```python
from contextlib import ExitStack

trace = []
def observe(exc_type, exc, tb):
    trace.append(exc_type)
    return False

stack = ExitStack()
stack.push(observe)
try:
    raise ValueError("outer failure")
except ValueError:
    stack.close()
stack.close()  # empty, no second invocation
try:
    with ExitStack() as stack:
        stack.push(observe)
        raise ValueError("body failure")
except ValueError:
    pass
assert trace == [None, ValueError]
```

Calling `close` from an exception handler does not automatically forward that handler's exception. The second path uses `with`, so its callback receives the escaping body error. An exception raised by a callback during `close` can still escape or become the current error for subsequent callbacks.

To see that transfer really empties the original stack, use a factory that returns a new explicit owner and an entry value. The caller immediately enters the returned owner. This API is more complicated than returning a normal context manager; prefer the simpler API unless transferring a live scope is an actual requirement.

```python
from contextlib import ExitStack
from io import StringIO

def acquire_pair():
    with ExitStack() as staging:
        a = staging.enter_context(StringIO("A"))
        b = staging.enter_context(StringIO("B"))
        return staging.pop_all(), (a, b)

owner, (a, b) = acquire_pair()
with owner:
    assert not a.closed and not b.closed
    assert a.read() + b.read() == "AB"
assert a.closed and b.closed
```

This illustrates transferring the cleanup obligations out of the function. In a production API document that the caller is the owner and that there is a small handoff interval before it enters the returned stack. If possible instead accept a caller-owned stack or expose a context-manager factory, keeping acquisition and body execution inside a single scope. Do not use `pop_all()` just to cancel necessary cleanup. If cancelling a rollback action after a successful operation, be sure that responsibility has truly ended or been transferred.

### A class using a staging stack during entry

A manager can compose several resources itself. Its entry has a local staging stack; after all setup is complete, it transfers that stack to its instance. On normal or exceptional exit it delegates the actual exception triple to the transferred stack. This is a valid alternative to a long manual `try/finally` chain. Use a single-use contract so repeated entry cannot overwrite active ownership.

```python
from contextlib import ExitStack
from io import StringIO
from types import TracebackType

class PairScope:
    def __init__(self, second_header: str) -> None:
        self.second_header = second_header
        self._owner: ExitStack | None = None
        self._used = False
        self.observed: list[StringIO] = []  # teaching test visibility

    def __enter__(self) -> tuple[StringIO, StringIO]:
        if self._used:
            raise RuntimeError("single-use scope")
        self._used = True
        with ExitStack() as staging:
            a = staging.enter_context(StringIO("A"))
            self.observed.append(a)
            b = staging.enter_context(StringIO(self.second_header))
            self.observed.append(b)
            if b.read() != "B":
                raise ValueError("second header invalid")
            b.seek(0)
            result = (a, b)
            self._owner = staging.pop_all()
            return result

    def __exit__(self, exc_type: type[BaseException] | None,
                 exc: BaseException | None, tb: TracebackType | None) -> bool:
        owner = self._owner
        if owner is None:
            raise RuntimeError("scope not active")
        self._owner = None
        return owner.__exit__(exc_type, exc, tb)

bad = PairScope("wrong")
try:
    with bad:
        raise AssertionError("entry should fail")
except ValueError:
    pass
assert len(bad.observed) == 2 and all(s.closed for s in bad.observed)

good = PairScope("B")
with good as (a, b):
    assert a.read() + b.read() == "AB"
assert a.closed and b.closed
```

Why delegate `__exit__` instead of `close`? Delegating preserves the actual error information for the inner managers. `close` would treat the inner scope as successful even during an exceptional outer exit. With simple text streams this difference does not change transaction behavior, but it matters for managers that commit or roll back depending on the exit reason. Our manager forwards the stack's suppression decision; if its public API promises no suppression, constrain the inner contracts accordingly. Calling another manager's `__exit__` inside a manager implementation is an intentional protocol delegation here, not a recommendation to manually manage ordinary callers' lifetimes.

An alternative entry-only rollback pattern is to register an already-initialized manager using `push(self)` inside a temporary stack, then disarm that rollback after validation succeeds, leaving the outer `with` responsible for future exit. It is appropriate only when exit is valid at that intermediate state. Do not register the same resource twice with competing owners. The staging-stack design above is usually clearer when there are several inner resources.

## 14. Guided implementation — bounded group of text sources

### Lab charter and contracts

Build a resource-composition component for a small synchronous job that needs to inspect the first record of several synthetic sources. This is not the module's full streaming log project. The primary purpose is to isolate the resource-lifetime problem so that you can test it independently of parsing and timing.

**Difficulty:** Intermediate. **Prerequisites:** sections 4–13, M07 file I/O, M11 callable annotations, M09 tests. **Tools:** Python 3.13, `contextlib`, `typing`, `collections.abc`, `pathlib`, `tempfile`, `unittest`, `io`. No external services or packages.

The API receives a tuple of validated logical labels and a trusted opener (a function that produces a manager for a text stream). Labels are identifiers, not filesystem paths. The actual file mapping belongs to a caller who controls a temporary fixture directory. The opener must produce a fresh manager on every call, clean its own partial entry, not suppress unexpected exceptions and return a readable stream with ordinary text-file behavior. A successful entry obligates the stack to invoke the associated exit; the caller borrows the streams only during the group scope. The component does not verify arbitrary opener behavior at runtime. Passing the right annotation cannot guarantee the opener respects its ownership or failure contract.

| Requirement | Contract |
|---|---|
| Input | Tuple of 0–4 distinct nonempty ASCII alphanumeric labels, at most 16 characters each |
| Invalid labels | `ValueError` for count, duplicate or malformed label; `TypeError` for wrong tuple, label or non-callable opener |
| Validation | Entire label tuple validated before first acquisition, at context entry |
| Ownership | Group scope owns exit obligations; opener owns rollback if its own entry fails |
| Acquisition | In input order, no later attempts after an escaping acquisition failure |
| Cleanup | Reverse successful acquisition order; attempt every registered exit during ordinary unwinding |
| Empty group | Empty tuple, no opener calls |
| Return | Group yields tuple of streams once; consuming helper returns tuple of first-record strings or `None` for EOF |
| Bound | Each first record has at most 128 decoded characters including a trailing newline, if present |
| Failure | First-record size violations raise `ValueError`; I/O and consumer errors propagate under the trusted opener contract |
| No durable effects | No writes to source files, no persistent handles returned by the consuming helper |

Example: for `('A', 'B', 'C')`, source A contains `alpha\nsecond\n`, source B is empty, source C contains `\n`. The expected result is `('alpha', None, '')`. EOF and a blank record are distinct. A line containing `x` 129 times, even without a newline, must be rejected. A stream with 128 characters including its terminating newline is accepted. No requirement to load the whole file, and no attempt to validate records after the first.

```text
caller with trusted opener ──► open_group(labels, opener)
                                  │
                            validate entire request
                                  │
                              ExitStack
                            /      |      \
                       enter A  enter B  enter C
                            \      |      /
                          tuple of borrowed streams
                                  │
                         read_first_records / caller
                                  │
                         reverse exit: C, B, A
```

### Implementation (save as `group_scope.py`)

```python
from collections.abc import Callable, Iterator
from contextlib import AbstractContextManager, ExitStack, contextmanager
from typing import TextIO

MAX_SOURCES = 4
MAX_LABEL = 16
MAX_RECORD = 128


def validate_labels(labels: tuple[str, ...]) -> None:
    if not isinstance(labels, tuple):
        raise TypeError("labels must be a tuple")
    if len(labels) > MAX_SOURCES:
        raise ValueError("too many sources")
    for label in labels:
        if not isinstance(label, str):
            raise TypeError("label must be text")
        if not (1 <= len(label) <= MAX_LABEL and label.isascii()
                and label.isalnum()):
            raise ValueError("invalid source label")
    if len(set(labels)) != len(labels):
        raise ValueError("duplicate source label")


@contextmanager
def open_group(
    labels: tuple[str, ...],
    opener: Callable[[str], AbstractContextManager[TextIO]],
) -> Iterator[tuple[TextIO, ...]]:
    validate_labels(labels)
    if not callable(opener):
        raise TypeError("opener must be callable")
    with ExitStack() as stack:
        streams: list[TextIO] = []
        for label in labels:
            streams.append(stack.enter_context(opener(label)))
        yield tuple(streams)


def read_first_records(
    labels: tuple[str, ...],
    opener: Callable[[str], AbstractContextManager[TextIO]],
) -> tuple[str | None, ...]:
    records: list[str | None] = []
    with open_group(labels, opener) as streams:
        for stream in streams:
            line = stream.readline(MAX_RECORD + 1)
            if len(line) > MAX_RECORD:
                raise ValueError("first record exceeds size limit")
            records.append(None if line == "" else line.removesuffix("\n"))
    return tuple(records)
```

The annotation of `open_group` before decoration expresses the value yielded by its generator. The callable annotation of `opener` expresses its input and returned manager, rather than promising a specific implementation. `AbstractContextManager[TextIO]` describes entry and exit for the checker; it does not require all implementers to inherit that class and does not enforce an exception policy. Runtime checks for labels protect the boundary; the opener is trusted code, not executable input supplied by an untrusted user. `isinstance` and `callable` checks are not a sandbox.

### Walkthrough and correctness argument

1. Calling `open_group` creates a manager; validation and acquisition occur on entry. The entire tuple is checked before any file is opened. The tuple's structure cannot be appended to during iteration.
2. Each iteration obtains a fresh manager. `enter_context` registers its exit before `streams.append` can occur. If a later append, acquisition or tuple construction fails, the stack already owns prior successful entries.
3. The one `yield` exposes a tuple of borrowed streams while the stack remains active inside the suspended generator. A body error reaches that yield and unwinds the internal stack with the error information intact.
4. The consuming helper reads at most `MAX_RECORD + 1` characters per stream. A read can still perform internal buffering or block on I/O; the cap is a logical character limit, not a wall-clock or operating-system byte limit. The trusted fixture uses UTF-8 text streams. Universal newline translation means the character limit is on decoded text, not raw bytes.
5. `None` is the explicit EOF sentinel. `removesuffix` removes only one trailing newline and preserves other whitespace. Return occurs outside the scope after cleanup has been attempted. If cleanup raises, no successful result is returned.

Invariant: immediately before each acquisition attempt, every previously successfully entered manager has exactly one registered exit. The next successful entry extends that invariant by one. Failure prevents future loop iterations. When the scope unwinds, the pending obligations are processed in reverse registration order. This proof assumes correct trusted managers and ordinary Python execution; it does not establish external rollback of data writes or successful cleanup under hardware failure.

### Guided use with real temporary files

Save this as `demo_group.py` in the same temporary lab directory. Create only the three fixed synthetic files shown; the mapping prevents constructing arbitrary paths from labels. The example opens files for reading only, after creating the fixtures. `TextIO` describes the stream returned by `Path.open`.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from typing import TextIO
from group_scope import read_first_records, open_group

with TemporaryDirectory() as directory:
    base = Path(directory)
    paths = {label: base / (label + ".txt") for label in ("A", "B", "C")}
    paths["A"].write_text("alpha\nsecond\n", encoding="utf-8")
    paths["B"].write_text("", encoding="utf-8")
    paths["C"].write_text("\n", encoding="utf-8")
    retained: list[TextIO] = []

    def opener(label: str) -> TextIO:
        stream = paths[label].open("r", encoding="utf-8")
        try:
            retained.append(stream)
        except BaseException:
            stream.close()
            raise
        return stream

    records = read_first_records(("A", "B", "C"), opener)
    assert records == ("alpha", None, "")
    assert len(retained) == 3 and all(s.closed for s in retained)
    with open_group(("A", "C"), opener) as sources:
        assert sources[0].readline() == "alpha\n"
        # leave C entirely unread; both streams still need exit
    assert len(retained) == 5 and all(s.closed for s in retained)
    print(records)

    paths["D"] = base / "absent.txt"
    before = len(retained)
    try:
        read_first_records(("A", "D", "C"), opener)
    except FileNotFoundError:
        pass
    else:
        raise AssertionError("expected missing file")
    assert len(retained) == before + 1
    assert retained[-1].closed
```

Expected: `('alpha', None, '')`. The opener creates a real open file object, already a manager. Its return is immediately passed to `enter_context`. The small local bookkeeping operation is protected so failure to append would close the acquired stream. For a custom manager that can fail during entry, implement local rollback as shown earlier. TemporaryDirectory is an outer scope, so file handles should be closed before it tries to remove files.

### Guided trace to perform independently

Before running again, remove the `paths["D"]` mapping in a disposable copy and request `('A', 'D', 'C')`, leaving D absent from the trusted mapping. Predict which files are opened, which error escapes and whether C is attempted. Record the retained list length before the call, catch the `KeyError` outside the group and inspect new retained streams. Expected: one new stream, A, which is closed; no C acquisition. The original demo also checks an explicit missing file and expects `FileNotFoundError`. Compare the two failure boundaries. Do not catch these errors inside the opener and substitute an empty stream: that would change missing-source semantics.

## 15. Automated verification — test behavior, not merely traces

The tests below use class-based probe managers holding in-memory streams. Their state is retained through the test fixture even if the component loses its cleanup stack. This makes the suite sensitive to actual resource leaks rather than the immediate finalization of short-lived objects in CPython. The probes have the same entry/exit contract as the trusted real opener. They are not network or filesystem mocks; the real-file demo separately checks actual file closure. The cleanup-failure test simulates an error after a successful close and verifies error propagation, not failure to physically release the handle.

Save as `test_group_scope.py` next to `group_scope.py`. Run `python -m unittest -v test_group_scope`. Use the unchanged tests when introducing intentional defects. The fallback test cleanup runs after assertions, not before them.

```python
import unittest
from io import StringIO
from group_scope import open_group, read_first_records


class Probe:
    def __init__(self, label, text, events, fail_entry=False, fail_exit=False):
        self.label = label
        self.text = text
        self.events = events
        self.fail_entry = fail_entry
        self.fail_exit = fail_exit
        self.stream = None
        self.entry_error = OSError("entry failed")
        self.exit_error = OSError("exit failed")
        self.exit_types = []

    def __enter__(self):
        self.stream = StringIO(self.text)
        self.events.append("open:" + self.label)
        if self.fail_entry:
            self.stream.close()
            self.events.append("rollback:" + self.label)
            raise self.entry_error
        return self.stream

    def __exit__(self, exc_type, exc, tb):
        self.exit_types.append(exc_type)
        self.stream.close()
        self.events.append("exit:" + self.label)
        if self.fail_exit:
            raise self.exit_error
        return False


class GroupTests(unittest.TestCase):
    def setUp(self):
        self.events = []
        self.probes = []
        self.data = {"A": "alpha\nsecond\n", "B": "", "C": "\n", "D": "d\n"}
        self.fail_entry = None
        self.fail_exit = None
        self.fail_factory = None
        self.factory_error = FileNotFoundError("fixture missing")
        self.addCleanup(self.release_leftovers)

    def release_leftovers(self):
        for probe in self.probes:
            if probe.stream is not None and not probe.stream.closed:
                probe.stream.close()

    def opener(self, label):
        self.events.append("factory:" + label)
        if label == self.fail_factory:
            raise self.factory_error
        probe = Probe(label, self.data[label], self.events,
                      label == self.fail_entry, label == self.fail_exit)
        self.probes.append(probe)
        return probe

    def assert_all_closed(self):
        self.assertTrue(all(p.stream is not None and p.stream.closed
                            for p in self.probes))

    def test_normal_order_and_values(self):
        actual = read_first_records(("A", "B", "C"), self.opener)
        self.assertEqual(actual, ("alpha", None, ""))
        self.assertEqual(self.events, ["factory:A", "open:A", "factory:B",
                         "open:B", "factory:C", "open:C", "exit:C", "exit:B", "exit:A"])
        self.assert_all_closed()

    def test_empty(self):
        self.assertEqual(read_first_records((), self.opener), ())
        self.assertEqual(self.events, [])

    def test_max_group(self):
        self.assertEqual(read_first_records(("A", "B", "C", "D"), self.opener),
                         ("alpha", None, "", "d"))
        self.assert_all_closed()

    def test_invalid_labels_before_acquire(self):
        for labels, error in [
            (["A"], TypeError), (("A", 1), TypeError), (("A", ""), ValueError),
            (("A", "../B"), ValueError), (("A", "é"), ValueError),
            (("A", "x" * 17), ValueError), (("A", "A"), ValueError),
            (("A", "B", "C", "D", "E"), ValueError),
        ]:
            with self.subTest(labels=labels):
                with self.assertRaises(error):
                    with open_group(labels, self.opener):
                        self.fail("body should not execute")
                self.assertEqual(self.events, [])

    def test_noncallable_opener(self):
        with self.assertRaises(TypeError):
            with open_group(("A",), None):
                self.fail("body should not execute")
        self.assertEqual(self.events, [])

    def test_deferred_entry(self):
        manager = open_group(("A",), self.opener)
        self.assertEqual(self.events, [])
        with manager as streams:
            self.assertFalse(streams[0].closed)
        self.assert_all_closed()

    def test_early_return_closes_unread(self):
        def first():
            with open_group(("A", "B"), self.opener) as streams:
                return streams[0].readline()
        self.assertEqual(first(), "alpha\n")
        self.assert_all_closed()
        self.assertEqual(self.events[-2:], ["exit:B", "exit:A"])

    def test_body_exception_identity(self):
        failure = ValueError("body failure")
        with self.assertRaises(ValueError) as caught:
            with open_group(("A", "B"), self.opener):
                raise failure
        self.assertIs(caught.exception, failure)
        self.assertEqual([p.exit_types for p in self.probes], [[ValueError], [ValueError]])
        self.assert_all_closed()

    def test_interrupt_is_not_suppressed(self):
        with self.assertRaises(KeyboardInterrupt):
            with open_group(("A", "B"), self.opener):
                raise KeyboardInterrupt()
        self.assert_all_closed()

    def test_factory_failure_closes_earlier(self):
        self.fail_factory = "B"
        with self.assertRaises(FileNotFoundError) as caught:
            with open_group(("A", "B", "C"), self.opener):
                self.fail("body should not execute")
        self.assertIs(caught.exception, self.factory_error)
        self.assertEqual(self.events, ["factory:A", "open:A", "factory:B", "exit:A"])
        self.assert_all_closed()

    def test_entry_failure_rolls_back_own_resource(self):
        self.fail_entry = "B"
        with self.assertRaises(OSError) as caught:
            with open_group(("A", "B", "C"), self.opener):
                self.fail("body should not execute")
        self.assertIs(caught.exception, self.probes[1].entry_error)
        self.assertEqual(self.events, ["factory:A", "open:A", "factory:B", "open:B",
                         "rollback:B", "exit:A"])
        self.assertEqual(self.probes[1].exit_types, [])
        self.assert_all_closed()

    def test_first_entry_failure(self):
        self.fail_entry = "A"
        with self.assertRaises(OSError):
            with open_group(("A", "B"), self.opener):
                self.fail("body should not execute")
        self.assertEqual(self.events, ["factory:A", "open:A", "rollback:A"])
        self.assert_all_closed()

    def test_exact_record_limit(self):
        self.data["A"] = "x" * 127 + "\n"
        self.assertEqual(read_first_records(("A",), self.opener), ("x" * 127,))
        self.assert_all_closed()

    def test_oversize_record(self):
        self.data["B"] = "x" * 129
        with self.assertRaisesRegex(ValueError, "size limit"):
            read_first_records(("A", "B", "C"), self.opener)
        self.assert_all_closed()
        self.assertEqual(self.events[-3:], ["exit:C", "exit:B", "exit:A"])

    def test_exit_error_does_not_skip_outer(self):
        self.fail_exit = "B"
        with self.assertRaises(OSError) as caught:
            with open_group(("A", "B"), self.opener):
                pass
        self.assertIs(caught.exception, self.probes[1].exit_error)
        self.assertEqual(self.probes[0].exit_types, [OSError])
        self.assert_all_closed()

    def test_competing_errors(self):
        self.fail_exit = "B"
        primary = ValueError("body")
        with self.assertRaises(OSError) as caught:
            with open_group(("A", "B"), self.opener):
                raise primary
        self.assertIs(caught.exception, self.probes[1].exit_error)
        self.assertIs(caught.exception.__context__, primary)
        self.assert_all_closed()


if __name__ == "__main__":
    unittest.main()
```

Expected: 16 test methods pass. Eight invalid-label subtests are included in one method; report them separately rather than counting them as additional methods. The suite tests exact result order, error identity and actual stream state, not only a successful return code. For more coverage, add a probe whose `readline` raises an `OSError` and a boundary case containing a final line without a newline. Write the expected results independently before changing the implementation.

**Mutation drill:** in a disposable copy of `group_scope.py`, replace `yield tuple(streams)` with `stack.pop_all(); yield tuple(streams)` (discarding the new owner deliberately). Run the unchanged tests; a retained stream should remain open when the normal-path test checks it. Restore the implementation and rerun. Next, change `for label in labels:` in `open_group` alone to `for label in reversed(labels):`; the order and data tests should detect the change. Do not edit the tests to accommodate the mutations. Record failure counts and the first failing assertion. Mutation testing probes specific defects, not every possible bug.

### Static interface check

Use the strict checker configuration from M11. Save the following positive example as `typing_ok.py`. Run it as a runtime demonstration, then run `python -m mypy --strict --python-version 3.13 group_scope.py typing_ok.py` if a compatible mypy version is installed. Alternatively use the corresponding Pyright configuration from M11. The test doubles above are runtime-oriented teaching fixtures, not strict-checker inputs. Do not run the negative fixture together with positive files as though every diagnostic were unexpected.

```python
from contextlib import AbstractContextManager
from pathlib import Path
from tempfile import TemporaryDirectory
from typing import TextIO, assert_type
from group_scope import open_group, read_first_records

with TemporaryDirectory() as folder:
    path = Path(folder) / "A.txt"
    path.write_text("record\n", encoding="utf-8")

    def open_text(label: str) -> AbstractContextManager[TextIO]:
        if label != "A":
            raise KeyError(label)
        return path.open(encoding="utf-8")

    with open_group(("A",), open_text) as handles:
        assert_type(handles, tuple[TextIO, ...])
        assert handles[0].readline() == "record\n"
    result = read_first_records(("A",), open_text)
    assert_type(result, tuple[str | None, ...])
    assert result == ("record",)
```

`assert_type` is a checker directive and returns its input at runtime; it does not test inferred types by executing the program. Save this intentionally negative fixture as `typing_bad.py` (text fence so it is not a passing runtime example):

```text
from group_scope import read_first_records

def wrong_opener(label: str) -> int:
    return 42

read_first_records(("A",), wrong_opener)
```

Run the checker on `typing_bad.py` separately. Expected category: incompatible callable return type (the opener returns `int`, not a context manager yielding a text stream). Exact messages depend on the checker and version. A passing runtime example is not evidence that the checker was run. If the checker is missing, record static verification as outstanding; never add `Any`, a cast or `# type: ignore` to conceal an incompatible contract. On supported versions, the generic alias `AbstractContextManager[T]` is suitable here. Python 3.13 also supports an optional exit-return type parameter; this lesson does not depend on it. `typing.ContextManager` is a deprecated alias, prefer the standard `contextlib` ABC for this new code. The underlying annotations are for tools and documentation, not runtime enforcement.

## 16. Complexity, safety, design review and debugging

Let `k` be the number of source labels, `L` the maximum label length, and `m` the per-source decoded character cap (128 in the lab). Under conventional average-case hashing assumptions, validating the labels and duplicates costs O(kL) time and O(k) extra references, excluding the input tuple and strings. Opening and closing k resources costs O(k) protocol operations, plus the real acquisition and cleanup costs (which can dominate). The stack retains O(k) exit obligations, and the group holds O(k) stream references. Reading first records costs O(km) logical character work under the usual text-file assumptions, excluding I/O and decoding overhead, and returns O(km) characters in the worst case. The cap on k and m bounds this lab's retained result, not the interpreter, OS buffers or the opener's arbitrary allocations. A generator manager does not guarantee constant total memory just because it contains `yield`.

| Design | Choose when | Cost / trade-off |
|---|---|---|
| Plain `with` | One existing manager | Least machinery; clear lifetime |
| Fixed nested `with` | Small fixed dependency order | Explicit nesting; easy to audit |
| Loop with `with` per item | Resources need not overlap | Low concurrent descriptor usage |
| `ExitStack` | Variable count, optional managers, heterogeneous releases | Stores pending exits and all live resources; must bound simultaneous acquisition |
| Class with staging stack | A reusable component exposes a multi-resource scope and explicit state | More lifecycle logic; tests must exercise failed entry and reuse |
| `@contextmanager` factory | Setup/use/cleanup naturally follow one suspension | Compact; catch/return behavior must be understood; fresh manager per use |

Do not treat all-or-nothing *acquisition* as all-or-nothing application effects. Closing a stream does not undo a write. A manager may commit on normal exit and roll back on exceptional exit; if an inner manager suppresses the exception, an outer manager may see success. Design transaction boundaries according to the database or storage API, not merely the order in which resources were opened. ExitStack does not distribute transactions, implement retries, or make resources thread-safe. It attempts registered cleanup; it cannot promise cleanup completion or a timeout for blocking release. For real services, define separate resource limits, timeouts, ownership and failure observability (M18/M19/M21).

### Debugging workflow

| Symptom | Likely cause | Diagnostic and repair |
|---|---|---|
| First acquired file remains open after second fails | No registered exit or unsafe pre-acquisition | Retain handles, assert `.closed`; register each successful entry before later work |
| Failing second manager leaked its own resource | Entry failure mistaken for successful entry | Record entry and rollback separately; give the manager its own local cleanup |
| `RuntimeError` on entry/exit of generator manager | Zero or multiple yields, or accidental StopIteration | Trace generator path; yield once and finish normally |
| Expected body error disappears | Truthy exit or generator catches without re-raise | Test identity of escaping error; narrow suppression or re-raise |
| Cleanup callback gets unexpected arguments | `push` used for no-argument cleanup | Use `callback`; check signature and actual invocation |
| Manager receives None on an error path | Explicit `close()` called instead of forwarding exit triple | Delegate `__exit__` or maintain proper `with` scope |
| File closed before caller's read | Returning borrowed handle from expired scope | Consume within scope or transfer ownership explicitly |
| Unexpectedly many files open | Open-all design when sequential would suffice | Limit count or process one at a time |
| Missing cleanup after successful transfer | Returned stack discarded or never entered | Make new owner explicit; protect it immediately |
| Double release | Same obligation registered twice | One owner per release, validate exact events |

When reviewing code, first draw resources as nodes and annotate each acquisition edge with its release owner. Mark all operations that can fail: manager creation, entry, validation, registration, target assignment, body and exit. Locate the earliest safe registration point. Compare the intended exception contract with the real exit return or generator termination. Then inject a failure at each meaningful boundary. Keep a separate fallback cleanup in test teardown; never perform cleanup before checking the component's behavior. Record the observed order and closed state separately.

## 17. Guided practical activities

Common environment and safety for G01–G03 and the independent exercises below: Python 3.13, local temporary scripts, in-memory data or fixed temporary fixtures, standard library only, no arbitrary input paths, maximum four live resources unless a task explicitly states fewer, no long sleeps or unbounded loops. Use `unittest` with independent expected values; run the positive implementation and tests with `python -m unittest -v` in the exercise directory. Record a version, commands, inputs, outputs, observed states, failed case, correction and restored result. If using typing, add accurate annotations and record the actual checker command/version or the outstanding check. Use explicit runtime validation for boundary values; do not depend on `assert` for external input. For intentional leak exercises, retain references and close in a fallback `finally` or test cleanup after assertions. Do not include complete solutions to independent tasks in your evidence before attempting them.

### G01 — Translate a class manager into a generator manager (beginner to intermediate)

**Purpose:** sections 5–8, M06 and 12.06; compare identical single-resource behavior using different mechanisms. **Input/output:** label `A`, text `hello\n`; entry returns a text stream, read returns `hello\n`, exit closes. Use a class with `__enter__` returning self or a separate stream (document the choice), and an equivalent factory with `@contextmanager`. Preserve a one-use instance policy; fresh factory calls must have independent state. Begin with the Lease and text_scope examples, replace logical acquisition with a StringIO instance. Draw the owner/stream references; trace normal and exceptional exits. Hint 1: write the single resource's invariant first. Hint 2: acquisition before `try` is safe only if the acquisition itself handles its own failure; subsequent work belongs inside the protected region. Verify normal read, early return, invalid header and escaping `ValueError`; assert `.closed`, exact error identity and a failed-entry exit count of zero. Compare line count and clarity, not runtime speed. Deliver two implementations, a trace and tests. Acceptance: same documented entry value and error behavior, no leak in any case, explain why generator termination does not mean a Boolean exit result.

### G02 — Inspect dynamic acquisition (intermediate)

**Purpose:** sections 9–12; reason about LIFO and partial acquisition. Use the tracked managers and Handle example. Input `('A', 'B', 'C')`, simulated failure inside B after its stream opens. Use explicit string identifiers and the three retained probes; no real missing file required. Predict the event order for zero resources, one, three and B failing. Then run the normal and failure paths. Change B to fail before acquisition and compare its rollback responsibility. Hint 1: the surrounding stack knows only successful entries. Hint 2: record B's own rollback separately from B's exit. Deliver an event table and tests on actual closed state. Acceptance: `open A, open B, rollback B, exit A` in the after-acquire failure case; C not attempted; B's exit not invoked; same failure visible. Repeat with consumer error and verify C, B, A release. Use O(k) state at most, no global state beyond local fixture.

### G03 — Diagnose callback and ownership-transfer errors (intermediate)

**Purpose:** sections 11–13 and 15; distinguish exit-shaped callbacks from plain release functions. Start with two StringIO resources, two labeled cleanup callbacks and a staging stack. First predict the effect of `push` on a no-argument function; run a safe fixture that captures the resulting `TypeError` and closes the resource in fallback cleanup. Repair using `callback`. Then transfer responsibilities with `pop_all()` and retain the new stack; demonstrate that leaving the old stack does not release the resources, but exiting the new one does. Input two small strings; outputs two closure events in reverse registration order. Hint 1: record ownership before and after transfer. Hint 2: `close` does not carry the surrounding error triple. Verify normal exit, failure after transfer inside the new owner scope, and exactly-once callbacks. Deliver a diagram, test evidence and a one-paragraph API decision. Acceptance: transfer does not silently cancel cleanup; `callback` cannot suppress errors even if it returns True; explain when a context-manager factory would avoid the handoff risk.

## 18. Independent programming exercises and applications

Attempt these without AI-generated implementations. The common environment and evidence requirements in section 17 apply. The examples specify observable behavior rather than prescribing exact private attributes. A test can use an instrumented synthetic resource, but must verify resource state as well as events. Do not use private contextlib implementation details as acceptance criteria.

| Exercise | Difficulty / objectives | Required input and output contract |
|---|---|---|
| E01 — Optional borrowed source | Intermediate; ownership and nullcontext | Input optional caller-owned StringIO, otherwise create fresh stream containing `default\n`; yield one readable stream; only owned stream is closed by your scope |
| E02 — Bounded lease group | Intermediate; dynamic acquisition and rollback | Input tuple of 0–3 distinct labels, each ASCII A–Z; return tuple of logical leases with active/closed state; fail-fast invalid input, reverse cleanup, failure in second acquisition rolls back it and prior successful entries |
| E03 — Composed entry validation | Advanced within scope; staging and transfer | Class factory returning two text streams, second requires first line `READY\n`; invalid second header closes both; body sees second stream positioned at its next line; no unexpected suppression |
| E04 — Conditional cleanup transfer | Advanced within scope; explicit ownership | Input two fixed synthetic temporary artifacts or in-memory handles, Boolean transfer decision; on failure release all acquired handles; on success return explicit cleanup owner only if transfer is requested, otherwise release before return |

**E01 implementation guidance and hints:** keep the borrowed and owned branches explicit; compare `nullcontext` with a normal file manager. The return contract can be a context-manager factory yielding a stream; test invalid non-stream input (define accepted input types; no arbitrary code). Test absent, supplied, body error and early return. The borrowed owner must still be usable after the inner scope. Draw two lifetimes; do not infer ownership merely from `.close`. Acceptance: internally owned handle always closes, caller's borrowed handle remains open until caller closes it. Explain why making a borrowed manager call `close` would be a contract change.

**E02 implementation guidance and hints:** decompose validation, one lease factory and composition. Use small class instances with an active Boolean, never use global counters to simulate correct resource state. An injected factory should create a fresh lease, and a failed entry must release its own partial lease. Test empty tuple, upper bound, duplicate, wrong type, second factory failure, second post-acquire failure, early exit and error identity. Expected example: `('A','B')` normal events `enter:A, enter:B, exit:B, exit:A`; failed B has `rollback:B` instead of `exit:B`. Acceptance: every successful entry is cleaned once, no later attempt on failure, no invalid tuple acquisition. Explain O(k) pending obligations and why limiting the number is necessary.

**E03 implementation guidance and hints:** draw NEW → ACTIVE → CLOSED, with an entry failure ending in a terminal failed state; define a single-use policy. Acquire into a local staging stack; do not transfer until validation and creation of the return tuple have completed. The instance becomes owner after transfer and delegates the real exit exception triple. Test valid header, invalid header, missing second stream, consumer `ValueError`, attempted reuse, cleanup failure of one inner resource and retained handle state. Representative input first `A\n`, second `READY\nB\n`; expected two next reads `A\n` and `B\n`. Use annotations for entry tuple and `TracebackType | None`. Acceptance: both valid resources alive inside the body, both closed afterward, local rollback closes on failed entry even without outer exit. No direct implementation provided; use section 13's different PairScope as a conceptual reference.

**E04 implementation guidance and hints:** create only fixed names under a temporary directory if using files; ensure the owner stack is exited before directory removal. Prefer in-memory handles for failure tests. Decide whether your return type is an explicit owner plus handles or a result with no handles. Document the handoff interval, invalid non-Boolean decision, failure of first or second acquisition, empty result when not transferred, repeated close of an already emptied owner and a body error inside transferred scope. Hint: a transfer must have a recipient; cancelling all callbacks without a recipient is a leak. Do not build a resource pool. Acceptance: after non-transfer, no live resource escapes; after transfer, original staging scope is empty and only the new owner closes the handles; no resource is lost on ordinary acquisition failure. Document why a simpler context-manager API may be safer. For each E-task deliver a short README-style usage note in your evidence, tests, a small ownership diagram and a concise trade-off decision; no new curriculum directories.

### Industry transfer and architecture judgment

| Discipline | Example application | Engineering boundary |
|---|---|---|
| Software/backend engineering | Manage temporary files and a client lease around request work | Resource closure is not authorization, authentication or transaction durability |
| Data engineering | Open bounded shard sets, keep readers alive while combining records | Sequential shard reads are preferable if overlap is not needed |
| DevOps/SRE | Manage temporary artifacts and local instrumentation scopes | Avoid suppressing real operational failures; do not capture raw secrets |
| ML engineering | Inspect dataset shard headers or coordinate local evaluation artifacts | Bounded open file count is separate from model tensor memory |
| MLOps | Manage evaluation reports, temporary model artifacts and tracking sessions | Durable publication and rollback require the relevant system's contract |
| Generative AI | Consume a synchronous streaming response while related resources are alive | Provider/API lifetime rules are specific; do not assume every SDK supports a given manager |
| Agentic AI | Scope a local tool execution and associated scratch resources | Context manager is not a sandbox or permission boundary |
| AI infrastructure | Resource leasing and telemetry scopes around inference work | GPU memory, process ownership and concurrency require separate system-level contracts |

The transferable skill is not memorizing `ExitStack`. It is modeling ownership, ordering, failure and cleanup as part of an interface. In the upcoming module project, the file-backed lazy log pipeline will use explicit scopes, a bounded processing strategy and instrumentation at consumption time. Keep context management outside pure parsing logic where possible, so the latter is testable without open resources.

## 19. Knowledge assessment and AI-assisted coding verification

Answer independently before opening previous sections or running code. For trace questions, record your prediction first and verify afterward. These are assessment questions, not worked solutions.

1. Which object receives `__exit__` when `__enter__` returns a different object?
2. Which three arguments does exit receive on normal completion? On `return` from inside the body?
3. How do a truthy exit return and an exception raised by exit differ?
4. If a manager's entry opens a file then raises, why is outer `with` insufficient to close that file?
5. In a two-manager scope, predict which exit runs if second entry fails after the first succeeds.
6. Explain the difference between an ordinary generator and a decorated generator context-manager factory.
7. Why is acquisition deferred in text_scope, but evaluation of its argument expressions is not?
8. What happens if a generator manager yields zero or two values?
9. Where is a body exception delivered inside a generator manager?
10. Why can a logging `except` inside a generator manager unintentionally suppress the error?
11. How is a `with A(), B():` statement related to nested `with` statements?
12. What does `enter_context` return and when does it register exit?
13. Compare `push` and `callback` on argument handling and suppression.
14. Does constructing an ExitStack acquire resources? Does deleting one guarantee cleanup?
15. Trace pending exit actions after `pop_all`; who owns them?
16. Why can `close()` be wrong when you intend to propagate a body exception to an inner manager?
17. If inner exit suppresses ValueError, what does the outer exit see? If inner exit raises OSError instead?
18. Explain the difference between closing all files and rolling back all data writes.
19. Why is checking actual `.closed` on retained streams stronger than checking event messages alone? What does the fallback teardown do?
20. For k files and a fixed first-record cap m, reason about stack state, result memory and the limit of this theoretical bound.

**AI-assisted review challenge:** first write E02 and its tests without AI. Then, if using an assistant, request a review against the written contracts, not a replacement implementation. Inspect every proposed diff. Specifically look for: moving acquisition outside a protected scope, replacing `enter_context` with manual `__enter__`, discarding `pop_all()`, broad suppression, passing `close` to `push`, closing borrowed handles, forgetting local rollback, or unbounded acquisition. Ask yourself whether the patch changes error identity, order, or scope of cleanup. Do not allow AI to delete tests, modify expected outputs to match broken behavior, replace real closed-state checks with mocks or insert unsupported type suppressions. Perform an independent mutation of your own (for example, reverse release order in a manual implementation) and verify that your unchanged tests catch it. Restore and rerun. Explain the corrected behavior aloud without AI. Keep secrets, local production paths and actual customer data out of prompts and evidence.

## 20. Completion evidence and lesson gate

Complete the following checks before considering this lesson mastered. A file being authored or reviewed does not establish learner competency. Record evidence locally using the stage's completion standard when available.

| Gate | Required evidence | Pass condition |
|---|---|---|
| D01 Protocol | Written entry/exit trace and working class manager | Correct entry value, exception triple and default propagation |
| D02 Generator manager | Independent translation and trace | Exactly one yield, cleanup on success and error, correct suppression reasoning |
| D03 Dynamic composition | Guided group lab and LIFO trace | Exact reverse cleanup, zero and maximum input handled |
| D04 Partial acquisition | Failure on second factory and second entry | Earlier closed, failing manager local rollback, later not attempted |
| D05 Failure behavior | Consumer error, interrupt and cleanup failure tests | No accidental suppression, replacement error context explained |
| D06 Ownership | Borrowed/owned exercise and transfer trace | No double release, no lost stack, borrow remains open for caller |
| D07 Testing integrity | Baseline, mutation and restored results | Unchanged tests detect deliberate defect, actual state checked |
| D08 Interface | Positive and negative typing fixtures | Record actual checker diagnostics if available; no unjustified suppression; outstanding checks documented |
| D09 Independent design | At least E01–E03 implemented, E04 attempted and reviewed | Explain all code, constraints, edge cases and design choice without assistance |
| D10 Conceptual defense | Questions 1–20 and one novel scenario | Correct safety-critical answers (4, 10, 12–19); correct at least 17/20 after independent attempt and remediation |

For D10, use a new scenario: A is an outer read session, B depends on A to finish its cleanup, C fails after acquiring one internal resource. Draw all lifetimes, state the pending callback stack immediately before the failure, show who releases C's partial resource and specify which exception escapes if B's cleanup also fails. Implement a minimal synthetic test for that scenario. If you cannot defend the order and failure propagation without reading the worked example, return to sections 6, 10 and 12 before proceeding.

Evidence template (fill with actual results):

```text
Lesson: 12.07
Date / learner:
Interpreter / OS / checker version:
Commands executed:
Fixture and resource limits:
Predicted event sequence:
Observed event sequence and closed state:
Normal / boundary / invalid / failure test results:
Mutation introduced / expected failure / observed failure / restored result:
Static checker positive / negative results (or outstanding):
Ownership and exception-policy decision:
One independent explanation and one unresolved gap:
D01–D10: evidence path and pass / fail / outstanding:
Remediation completed:
```

A critical cleanup, exception, safety or test-integrity failure blocks completion. If a required checker or template is unavailable, record the unresolved verification rather than treating it as a pass. After fixing a defect, rerun the complete unchanged suite. When you have demonstrated the gate independently, proceed to the module project `Projects/01-lazy-log-stream-and-timing-decorator.md`. That project combines the eight topic lessons without replacing their individual competency checks.
