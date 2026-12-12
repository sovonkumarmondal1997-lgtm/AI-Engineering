# Generator Cleanup and Exception Propagation

**Lesson:** 12.08 — Module 12, SC01  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC01-Iteration-Generators-and-Lazy-Pipelines/`  
**Filename:** `08-generator-cleanup-and-exception-propagation.md`  
**Authoring position:** 39/69 in category; 04/14 in module  
**Revision:** 1.0  
**Baseline:** Python 3.13; standard library only  
**Suggested study time:** 4–6 hours, including independent practice and remediation as necessary.

## 1. Purpose and learning outcomes

In 12.01 you learned to pull values from an iterator. In 12.02 you learned why computing incrementally can reduce storage requirements, and in 12.03 you learned to connect generators into lazy pipelines. This lesson addresses the missing reliability question: what happens to a generator and the resources it uses when the consumer stops before the input ends, or when an operation fails?

Suppose an application searches a large log for the first relevant record. Reading the rest is unnecessary. But if the generator owns an open file, stopping the search and releasing the file are two different operations. A similar problem arises when preprocessing an ML dataset: one corrupted record can terminate an epoch, while another consumer may intentionally take only the first few samples. Both paths must have defined behavior, including resource release and failure reporting.

A reliable iterator interface therefore needs more than a description of the values produced. It must also specify who acquires and releases resources, what happens on partial consumption, how exceptions reach the caller, and which effects have already occurred when a failure interrupts processing.

After this lesson you should be able to:

- Trace normal exhaustion, explicit closure, early termination, internal errors and consumer errors, and explain why they are not equivalent.
- Implement generator cleanup using `try/finally`, an existing resource context manager, and `contextlib.closing` where appropriate.
- Explain `GeneratorExit`, its exception hierarchy, legal responses to closure, and Python 3.13's changed `close()` return behavior.
- Diagnose an accidental escaping `StopIteration` and repair it without hiding genuine input failures.
- Distinguish owned and borrowed resources and define the lifetime contract of every stage of a synchronous generator pipeline.
- Prove cleanup deterministically with state, event and resource assertions on success, early exit and failure; verify that unrequested input remains unread.
- Independently implement, debug and defend a bounded file-backed streaming component.

This lesson supports the module project `01-lazy-log-stream-and-timing-decorator.md` and stage project `08-streaming-log-processing-toolkit/`. It does not implement those full projects.

## 2. Prerequisites, curriculum boundaries and readiness diagnostic

| Prerequisite | Diagnostic before starting | Remediation |
|---|---|---|
| Computer Fundamentals and Linux | Explain the difference between an open file handle, the bytes stored in a file, and a Python reference. | Review operating-system resource and file concepts. |
| M03 and M04 | Explain what `break`, `return` and a function call do; trace local variable lifetime. | Review loops and function scope. |
| M06 exception handling | Predict which of `try`, `except` and `finally` runs on a raised `ValueError`. Explain why `with open(...)` is preferred to manual file closing. | Review exception hierarchy, `raise`, `finally` and existing context-manager usage. |
| M07 file streaming | Read a small synthetic UTF-8 file line by line. | Review text files, encodings and incremental processing. |
| M09 tests and debugging | Write an expected value before running an implementation; explain a traceback. | Review unit tests and systematic debugging. |
| M10–11 class/interface basics | Explain object identity, `Iterable[T]` versus `Iterator[T]` and why annotations are not runtime validation. | Review classes and typed interface contracts. |
| 12.01 | Predict exhaustion of a generator yielding two values. | Revisit iteration protocol. |
| 12.02 | Explain why materializing a generator changes memory use. | Revisit eager versus lazy consumption. |
| 12.03 | Trace `next`, `throw`, `close` and a delegated child; distinguish a yield from return. | Revisit delegation and lifecycle. |

Admission drill: create a UTF-8 file in a disposable directory, read one line inside `with`, and demonstrate that the handle is closed after leaving the block. Explain a closure from M04 as part of the module admission requirement. Do not proceed with the lab until you can do both independently.

The authoring schedule places this file before 12.04–07. The recommended study order in the category roadmap is 12.01→02→03→06→07→08→04→05. If following that order, use 12.06–07 to strengthen resource composition before this lesson. Otherwise the brief `with`/`closing` preview here is enough to complete the basic demonstrations using prior M06 knowledge. Full class-based context managers, `contextmanager`, `ExitStack`, acquisition rollback and composition belong to 12.06–07. This lesson uses existing context managers, not new implementations. M13 owns object lifecycle, M19 owns asynchronous generators and cancellation, M21 owns systematic profiling, M27 owns interpreter internals. Do not infer learner mastery from a completed curriculum file.

## 3. Study workflow, environment and safety

Use a supported Python 3.13 patch release in your M08 isolated environment. Confirm `python --version` and `python -c "import sys; print(sys.implementation.name); print(sys.executable)"`. On Windows use `py -3.13` if appropriate. No third-party packages are required for runtime examples; use an already configured checker from M11 for the separate typing activity.

For each example, predict the event sequence, identify the owner, type the code, run it, compare against expected output, introduce a small controlled change, then explain the result without AI. Unless a filename is specified, save each Python block separately as `demo.py`. Named scripts in §§12–14 share the same temporary workspace. These are practice files, not additional curriculum files. Run without `-O`, because demonstration assertions must be active. Use actual exceptions for input validation rather than assertions.

All inputs must be synthetic and local. Use `TemporaryDirectory` for temporary files, UTF-8 encoding, no real credentials or logs, no network requests, no administrative permissions and no untrusted executable code. Use at most 100 records of at most 80 characters in ordinary learner fixtures. One deliberate overflow fixture is permitted when testing a specified limit. The lab enforces its own record/line limits; they are not global protection against malicious iterables, arbitrary I/O blocking or process crashes. Use a 10-second timeout for script tests where your environment supports it, or interrupt an unexpectedly stuck script with Ctrl+C. Do not hold valuable resources open to demonstrate a leak. Every intentionally defective example has an explicit safe cleanup path. Do not run unknown commands from generated code. Preserve only sanitized evidence, not private payloads.

## 4. First principles: ending consumption versus ending execution

| Term | Meaning |
|---|---|
| Resource | An object or facility with a lifetime to manage, such as a file handle, socket or cursor. |
| Acquisition | Obtaining that resource for use. |
| Release | Performing the operation required to relinquish it, e.g. closing a file. |
| Owner | The component obligated by the interface contract to release the resource. |
| Borrower | A component allowed to use the resource without assuming its release obligation. |
| Exhaustion | The iterator has reached its normal end and produces no further items. |
| Partial consumption | The consumer has received some, but not all, of the available stream. |
| Explicit closure | A deliberate control operation requesting generator termination, normally `g.close()`. |
| Unwinding | Leaving active execution scopes as an exception propagates or a return occurs; applicable `finally` blocks run. |
| Finalization | Cleanup associated with an object's destruction or collection, whose timing is not a portable lifetime-control mechanism. |
| Propagation | Passing a failure outward rather than converting it to a successful result or silently discarding it. |

A file is stored independently of the Python object representing an open stream. The object uses operating-system resources while it is open. Losing interest in an iterator is not a request to close that file. Closing a generator is not necessarily closing all objects it references, either: only the cleanup it implements (including specified delegation) is executed.

Consider a suspended generator:

```text
Consumer             Generator execution             Owned resource
next(g) ------------> acquire ----------------------> open
                      try:
value <---------------    yield item
                      [suspended; frame still alive]
break                [no control call to g]         still open
close(g) -----------> unwind finally ---------------> close
                      terminated
```

This diagram shows logical control flow, not interpreter memory layout. The generator can retain local objects while suspended. A consumer's loop termination does not send an automatic cancellation signal to an arbitrary iterator.

### 4.1 Four states and the important transitions

| Before | Operation / condition | After | Cleanup implication |
|---|---|---|---|
| Created | `close()` before first advance | Closed | Body never entered; no body-local acquisition or `finally` execution. |
| Created | First `next()` reaches a yield | Suspended | Any acquired resources may remain active. |
| Suspended | Next advance reaches another yield | Suspended | Current scope may still be active. |
| Suspended | Advance reaches return or natural end | Closed | Active cleanup scopes unwind. |
| Suspended | Unhandled producer error | Closed | Active cleanup runs as error propagates, unless cleanup itself changes the outcome. |
| Suspended | Successful `close()` | Closed | Active cleanup runs, subject to its own correctness. |
| Suspended | Consumer breaks or raises outside the generator | Still suspended if retained, absent other control operations | No automatic generator unwinding. |
| Running | Attempt to reenter the same generator | Running operation rejects reentry | Do not reenter; not a cancellation mechanism. |
| Closed | `next()` or repeated `close()` | Closed | No reexecution; `next` raises `StopIteration`, close has no further effect. |

The running state is transient during synchronous execution. In a correct single-threaded example the consumer gains control after suspension or termination. We do not use another thread to interrupt a running generator. A failed close need not close the generator; see §7.

## 5. Normal exhaustion, explicit closure and early break

### 5.1 A reproducible event trace

```python
from inspect import getgeneratorstate


def records(events):
    events.append("acquire")
    try:
        yield "A"
        yield "B"
    finally:
        events.append("release")


events = []
g = records(events)
assert events == []
assert getgeneratorstate(g) == "GEN_CREATED"
assert next(g) == "A"
assert events == ["acquire"]
assert next(g) == "B"
assert getgeneratorstate(g) == "GEN_SUSPENDED"
assert events == ["acquire"]
assert next(g, None) is None
assert events == ["acquire", "release"]
assert getgeneratorstate(g) == "GEN_CLOSED"
g.close()
assert events == ["acquire", "release"]
print(events)
```

Expected output: `['acquire', 'release']`.

The example simulates resource operations with events. After receiving B, the consumer has received the last *value* but the generator has not yet executed the statements after its last yield. The extra advance establishes exhaustion and executes `finally`. This distinction matters when an application requests exactly the known number of items without requesting another one. A normal `for` loop that reaches exhaustion requests the next item until the iterator signals termination. A limit, break or short-circuit consumer may not do so.

The `None` fallback in this specific example is safe because the only data are strings. If `None` is legitimate data, use a distinct sentinel or explicit exception handling. `next(g, fallback)` handles normal exhaustion; it does not catch arbitrary producer failures.

### 5.2 Keep a reference: break does not close the generator

```python
from inspect import getgeneratorstate


def records(events):
    try:
        yield 10
        yield 20
    finally:
        events.append("released")


events = []
g = records(events)
try:
    for value in g:
        assert value == 10
        break
    assert events == []
    assert getgeneratorstate(g) == "GEN_SUSPENDED"
    assert next(g) == 20
finally:
    g.close()
assert events == ["released"]
assert getgeneratorstate(g) == "GEN_CLOSED"
print(events)
```

Expected output: `['released']`. The reference `g` makes the demonstration independent of immediate object disposal. After the break it can still be resumed. The outer `finally` performs an explicit close even if a test assertion fails.

A temporary generator in `for x in records(events): ...` may appear to clean up immediately on CPython when the last reference is dropped. This is not the loop's termination contract, and other references or cycles can change the observation. Do not use reference deletion, `gc.collect()`, program shutdown or garbage collection timing as your primary resource-release policy.

### 5.3 Closing a never-started generator

```python
from inspect import getgeneratorstate


def records(events):
    events.append("acquire")
    try:
        yield 1
    finally:
        events.append("release")


events = []
g = records(events)
g.close()
assert getgeneratorstate(g) == "GEN_CLOSED"
assert events == []
assert list(g) == []
print(events)
```

Expected output: `[]`. No resource was acquired because acquisition was inside the generator body. The same reasoning does not apply to a resource acquired before the generator starts. A normal factory may acquire a handle eagerly and return a generator that intends to release it in `finally`; closing that never-started generator cannot execute the unreached `finally`. The repair is to acquire inside the generator, or to manage the eager handle in a caller-owned scope (see §10).

## 6. Deterministic cleanup with `try/finally` and `closing`

`finally` attaches cleanup to the lifetime of a block. Once that block is entered, normal return and exception unwinding run its cleanup. Suspension does not leave the block. If cleanup itself raises, the outward result may change; §9 examines this explicitly.

### 6.1 Manual control

```python
from io import StringIO


handle = StringIO("alpha\nbeta\n")
try:
    assert handle.readline() == "alpha\n"
finally:
    handle.close()
assert handle.closed
print("closed")
```

Expected output: `closed`. This ordinary file-like object is acquired before the try block; the block is entered immediately after acquisition succeeds. If acquisition itself can leave partially acquired resources on failure, the acquiring component must handle that condition. Advanced multi-resource acquisition is covered in 12.07.

An ordinary generator object does not by default support `with g as rows:`. Its `close()` method is separate from the context-manager protocol. `contextlib.closing(g)` is an adapter for an object that exposes an appropriate `close()` method. Entering its scope binds the object itself; leaving the scope calls `close()` even if the body raises. The wrapper does not suppress ordinary body exceptions when close succeeds, nor does it guarantee successful closure for an incorrectly implemented object.

### 6.2 Roadmap demonstration

```python
from contextlib import closing

events = []
def stream():
    try:
        yield 'row'
    finally:
        events.append('closed')
with closing(stream()) as rows:
    assert next(rows) == 'row'
assert events == ['closed']
print(events)
```

Expected output: `['closed']`. This is the roadmap's required cleanup behavior. The scope ends while the generator is suspended, so the adapter calls `close()` and the active `finally` runs.

```text
with closing(g) as rows:
    next(rows)         # acquire + suspend
    ...                # may stop or raise
# on exit: close(g) -> generator unwinds -> release
```

If a resource already implements appropriate context-manager behavior (such as an open file), prefer that object's own `with` support. Use `closing` for closable objects whose contract requires explicit closure, not as a universal wrapper for every iterable. For example, a list iterator does not offer a `close()` method.

### 6.3 Scope placement matters

If the entire consumption loop is inside `with closing(g)`, a break exits the loop but does not exit the surrounding scope until control reaches the end of that block. The closure guarantee is tied to scope exit. This makes it possible to process a small prefix, perform another deliberate operation, and then close at a clearly defined point. Avoid long-running work while an unnecessary owned resource remains open. A `return` from inside the with body also exits its scope; an exception in close can override the return.

## 7. `GeneratorExit` and the closure contract

For a suspended generator, `close()` delivers a `GeneratorExit` at the suspension point. This is a control exception, not a signal that a record was invalid. Its inheritance differs from typical application exceptions:

```text
BaseException
├── GeneratorExit
├── KeyboardInterrupt
├── SystemExit
└── Exception
    ├── StopIteration
    ├── ValueError
    └── RuntimeError
```

This is a selective hierarchy. An `except Exception:` does not catch `GeneratorExit`. A bare `except:` or `except BaseException:` does, and may unintentionally prevent termination. Use a `finally` for unconditional cleanup; do not use a broad catch just to keep a stream alive.

### 7.1 Inspect the termination signal

```python
from inspect import getgeneratorstate


def source(events):
    try:
        yield "record"
    except GeneratorExit:
        events.append("close requested")
        raise
    finally:
        events.append("release")


events = []
g = source(events)
assert next(g) == "record"
assert g.close() is None
assert events == ["close requested", "release"]
assert getgeneratorstate(g) == "GEN_CLOSED"
assert not issubclass(GeneratorExit, Exception)
assert issubclass(GeneratorExit, BaseException)
print(events)
```

Expected output: `['close requested', 'release']`. The bare `raise` reraises the active exception; `close` treats this termination as successful. Catching `GeneratorExit` is usually unnecessary when a `finally` is sufficient. It is shown to reveal the mechanism.

### 7.2 Valid and invalid responses

| Generator response to injected `GeneratorExit` | Observable `close()` behavior |
|---|---|
| Lets `GeneratorExit` propagate after cleanup | Normal return from `close()` (None). |
| Handles it and terminates normally | Successful close; in Python 3.13 a returned value is returned by close. |
| Raises another exception, e.g. `OSError` | That exception propagates to the caller. |
| Yields a new value instead of terminating | `RuntimeError`; do not assume the generator has terminated. |
| Has not started, or is already closed | No execution of generator body; returns None. |

The `close()` return-value change in Python 3.13 concerns a value returned during the close operation, not a cached value from earlier normal exhaustion. Do not use closure as an ordinary business-result channel; design an explicit result contract for completed streams. A caller using `closing` discards the return value of `close()`.

```python
def source():
    try:
        yield "ready"
    except GeneratorExit:
        return 17


g = source()
assert next(g) == "ready"
assert g.close() == 17  # Python 3.13 baseline
assert g.close() is None
print("close return verified")
```

Expected output: `close return verified` on Python 3.13. Earlier Python versions do not provide this same return-value behavior. Prefer portable cleanup code that does not rely on it.

### 7.3 A controlled failure: yielding during closure

```python
from inspect import getgeneratorstate


def defective(events):
    try:
        yield "data"
    except GeneratorExit:
        yield "illegal extra value"
    finally:
        events.append("released")


events = []
g = defective(events)
try:
    next(g)
    try:
        g.close()
    except RuntimeError:
        print("invalid close response detected")
    else:
        raise AssertionError("close should reject a yield")
    assert getgeneratorstate(g) == "GEN_SUSPENDED"
    assert events == []
finally:
    g.close()  # terminates this specific demonstration
assert events == ["released"]
```

Expected output: `invalid close response detected`. No real resource is at risk in this intentionally defective example. The second close is a controlled cleanup of this particular fixture, not a general repair strategy for arbitrary misbehaving generators. In real code fix the handler, ensure cleanup does not yield, and define an outer resource owner if possible. A `finally` containing a `yield` can also violate the close contract when reached during termination.

### 7.4 Why explicit closure is not preemptive cancellation

A generator that is currently executing a blocking read has not handed control back to its synchronous consumer. A caller cannot use a normal `close()` call from the same execution path to interrupt that read. Do not attempt reentry or assume a generator is a worker thread. Timeouts and asynchronous cancellation require separate design and belong to M19. Even deterministic scope cleanup depends on reaching the scope exit and the cleanup operation completing; process termination or operating-system failure is beyond this guarantee.

## 8. Exception propagation: producer, consumer and injected exceptions

### 8.1 Failure inside the producer

```python
from inspect import getgeneratorstate


def source(events):
    try:
        yield "valid prefix"
        raise ValueError("invalid record")
    finally:
        events.append("released")


events = []
g = source(events)
try:
    assert next(g) == "valid prefix"
    next(g)
except ValueError as error:
    assert str(error) == "invalid record"
    assert events == ["released"]
    print(type(error).__name__)
else:
    raise AssertionError("expected producer failure")
finally:
    g.close()
assert getgeneratorstate(g) == "GEN_CLOSED"
```

Expected output: `ValueError`. The exception originates while the generator is active. Unless handled internally, it unwinds that active execution scope, runs the cleanup and reaches the requesting caller. The already delivered prefix is not undone. `list(g)` after failure cannot replay the data or retry from the beginning. A retry needs an explicit fresh source and policy for already processed effects.

### 8.2 Failure in the consumer

```python
from inspect import getgeneratorstate


def source(events):
    try:
        yield 7
        yield 8
    finally:
        events.append("released")


events = []
g = source(events)
try:
    try:
        for value in g:
            assert value == 7
            raise LookupError("consumer failed")
    except LookupError as error:
        assert str(error) == "consumer failed"
        assert events == []
        assert getgeneratorstate(g) == "GEN_SUSPENDED"
        print("consumer failed; generator still suspended")
finally:
    g.close()
assert events == ["released"]
```

Expected output: `consumer failed; generator still suspended`. Raising in the loop body is not equivalent to raising at the generator's yield point. The generator is paused and its own `except LookupError` would not be invoked by this consumer exception. The caller must close owned generators or use an appropriate enclosing scope. Closing will deliver `GeneratorExit`, not the original `LookupError`.

### 8.3 Safe consumer failure using a scope

```python
from contextlib import closing


def source(events):
    try:
        yield "one"
    except ValueError:
        events.append("producer caught ValueError")
        raise
    finally:
        events.append("release")


events = []
try:
    with closing(source(events)) as g:
        assert next(g) == "one"
        raise ValueError("consumer error")
except ValueError as error:
    assert str(error) == "consumer error"
else:
    raise AssertionError("consumer failure disappeared")
assert events == ["release"]
print(events)
```

Expected output: `['release']`. The scope passes no consumer exception into the generator as a `throw` operation; it calls close. The original consumer error continues outward if cleanup succeeds.

### 8.4 Deliberately injecting an exception

`g.throw(ValueError("injected"))` is a separate control operation. It resumes a suspended generator by raising the supplied exception at the suspension point. If the generator handles the exception and yields, `throw` returns that value; if the generator does not handle it, the failure propagates. Use exception instances rather than the old multi-argument throw form (deprecated since 3.12). This is useful for controlled tests and specialised protocols, not routine resource disposal.

```python
from contextlib import closing
from inspect import getgeneratorstate


def source(events):
    try:
        yield "first"
    except ValueError as error:
        events.append(str(error))
        raise
    finally:
        events.append("release")


events = []
with closing(source(events)) as g:
    assert next(g) == "first"
    try:
        g.throw(ValueError("injected"))
    except ValueError as error:
        assert str(error) == "injected"
    else:
        raise AssertionError("expected injected error")
    assert getgeneratorstate(g) == "GEN_CLOSED"
assert events == ["injected", "release"]
print(events)
```

Expected output: `['injected', 'release']`.

### 8.5 Error policies at pipeline boundaries

Treat normal end-of-stream, malformed input, infrastructure failure and intentional early exit as distinct outcomes. If the policy is fail-fast, propagate a specific exception with safe record position/context. If the policy is to skip invalid records, count and explicitly report those skips; make the policy part of the interface and test it separately. Do not turn an unknown failure into an empty stream merely because a downstream consumer accepts empty input. In an ML pipeline this can silently change dataset coverage or invalidate an evaluation.

## 9. `StopIteration`, PEP 479 and cleanup failures

### 9.1 Termination at the correct boundary

`StopIteration` is the ordinary signal used by iterator advancement when there are no more items. A generator naturally produces that signal on `return` or when execution reaches the end. The caller's `for` loop or `next(g, default)` recognises that signal as normal termination. But an unexpected `StopIteration` raised *within* a generator must not be mistaken for successful completion of the entire stream.

```python
def defective():
    yield "first"
    yield next(iter(()))


g = defective()
assert next(g) == "first"
try:
    next(g)
except RuntimeError as error:
    assert isinstance(error.__cause__, StopIteration)
    print(type(error).__name__, type(error.__cause__).__name__)
else:
    raise AssertionError("unexpected silent termination")
finally:
    g.close()
```

Expected output: `RuntimeError StopIteration`. The inner iterator legitimately reports exhaustion. The bug is that the exception escapes the surrounding generator body. Modern Python transforms the escaping `StopIteration` into `RuntimeError` with the original exception as its cause. PEP 479 introduced this behavior progressively in Python 3.5; it became the default in Python 3.7. Python 3.13 does not require a future import for it. `raise StopIteration` is appropriate in an ordinary custom iterator's `__next__` when exhausted, not as the way to terminate a generator body. Use `return` for normal generator completion.

### 9.2 Repair an optional input versus a required input

```python
from collections.abc import Iterable, Iterator


def optional_header(records: Iterable[str]) -> Iterator[str]:
    it = iter(records)
    try:
        header = next(it)
    except StopIteration:
        return
    yield header.upper()
    yield from it


def required_header(records: Iterable[str]) -> Iterator[str]:
    it = iter(records)
    try:
        header = next(it)
    except StopIteration as error:
        raise ValueError("required header missing") from error
    yield header.upper()
    yield from it


assert list(optional_header([])) == []
assert list(optional_header(["head", "body"])) == ["HEAD", "body"]
try:
    list(required_header([]))
except ValueError as error:
    assert isinstance(error.__cause__, StopIteration)
    print(str(error))
else:
    raise AssertionError("missing header must be rejected")
```

Expected output: `required header missing`. Catch exactly around the advance where exhaustion is expected. Do not wrap validation, transformation and the entire pipeline in a broad `except StopIteration: return`: that can hide an accidental bug in another function. These examples use only ordinary in-memory collections. Their `yield from` relays close if an active delegated iterator supports it; if you generalise these interfaces to borrowed closable sources, decide whether that control transfer is allowed (see §11). The exact samples have no external resource.

Other valid repairs include `for item in it` when you want to consume until ordinary exhaustion, or `next(it, sentinel)` where the sentinel is distinguishable from valid input. Avoid replacing every RuntimeError with a normal end; RuntimeError may have unrelated causes.

### 9.3 Cleanup can fail, too

```python
def source():
    try:
        yield "prefix"
        raise ValueError("producer failed")
    finally:
        raise OSError("cleanup failed")


g = source()
assert next(g) == "prefix"
try:
    next(g)
except OSError as error:
    assert isinstance(error.__context__, ValueError)
    print(type(error).__name__, type(error.__context__).__name__)
else:
    raise AssertionError("cleanup failure should propagate")
finally:
    g.close()
```

Expected output: `OSError ValueError`. This uses simulated exceptions, not a deliberately broken external resource. The cleanup error becomes the active failure and the earlier producer error remains in exception context. If a `finally` uses `return`, it can suppress an active exception instead; avoid returning from a cleanup block. Exception chaining makes diagnostic history available but does not automatically establish which error should be reported as the primary business incident.

In production a component may need an explicit policy to preserve both the processing error and the release error. Define the policy according to its interface and operational requirements; do not silently swallow cleanup failures. Never log sensitive raw data or credentials merely to preserve diagnostics. Nested cleanup scopes can ensure that releasing one component is attempted even when release of another fails. More general multi-resource composition is taught in 12.07.

## 10. Resource ownership: acquire late or borrow explicitly

The useful design question is not simply “does the generator have a file reference?” but “which component promised to release the file, and when?” A resource can be shared between several references. A borrowed reference must not close the owner’s handle merely because it is finished using it.

### 10.1 Generator-owned resource

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory


def read_rows(path, opened):
    with path.open(encoding="utf-8") as handle:
        opened.append(handle)
        for line in handle:
            yield line.rstrip("\n")


with TemporaryDirectory() as directory:
    path = Path(directory) / "sample.txt"
    path.write_text("first\nsecond\n", encoding="utf-8")
    opened = []
    with closing(read_rows(path, opened)) as rows:
        assert opened == []
        assert next(rows) == "first"
        assert not opened[0].closed
    assert opened[0].closed
print("owned file closed")
```

Expected output: `owned file closed`. Here acquisition occurs on first advance. The `with` is inside the generator, so closing that generator unwinds the file context. The `opened` list deliberately retains the handle to permit inspection; this is test instrumentation, not a production list of handles. The temporary directory outlives the file and is removed after the handle is closed.

This example is safe for the small fixed fixture. Ordinary text-file iteration does not enforce a maximum line length before allocating a line; the guided lab demonstrates a size-limited read. Files can also be buffered internally; retrieving a single logical line does not prove that only that many physical bytes were read from disk.

### 10.2 Caller-owned resource and borrowed processing stage

```python
from contextlib import closing
from io import StringIO
from collections.abc import Iterable, Generator


def nonempty(lines: Iterable[str]) -> Generator[str, None, None]:
    for line in lines:
        value = line.strip()
        if value:
            yield value


with StringIO("one\ntwo\n") as handle:
    with closing(nonempty(handle)) as rows:
        assert next(rows) == "one"
    assert not handle.closed
    assert handle.readline() == "two\n"
assert handle.closed
print("borrowed handle left open until owner exit")
```

Expected output: `borrowed handle left open until owner exit`. The processing stage does not call `close` on its input; the caller's outer scope owns the handle. Closing a borrower ends its own execution, not the input's lifetime. This test retains an explicit reference to the source to eliminate dependence on finalization. In a real API, a borrower can consume input and change the source's cursor position; “borrowed” does not mean “unchanged.”

### 10.3 The eager-acquisition defect

```python
from io import StringIO
from inspect import getgeneratorstate


def deferred_reader(handle, events):
    try:
        yield handle.readline()
    finally:
        handle.close()
        events.append("closed")


# Deliberately mismatched lifetime contract, with external safety scope.
with StringIO("demo\n") as handle:
    events = []
    g = deferred_reader(handle, events)
    g.close()
    assert getgeneratorstate(g) == "GEN_CLOSED"
    assert events == []
    assert not handle.closed
assert handle.closed
print("never-started generator did not close eager handle")
```

Expected output: `never-started generator did not close eager handle`. The outer `with` prevents an actual leak. The inner generator claims release responsibility for a pre-acquired resource, but has not begun executing. Merely adding `finally` inside the generator did not solve the ownership problem. Repair by making acquisition occur inside the generator (and require explicit closing by the caller), or by removing the inner release responsibility and using an outer owner scope. If an API must return a pre-acquired resource with a lifetime contract, an explicit context-managed abstraction may be clearer; design it in 12.06–07.

### 10.4 Decide ownership at the boundary

| Situation | Preferred contract | Why |
|---|---|---|
| Read an already open file supplied by caller | Borrow, never close; caller owns scope. | Preserves caller's intended lifetime. |
| Generator opens a file given a path | Acquire on first advance; caller manages generator close. | Local ownership and no unopened-body leak. |
| Stage only filters or transforms | Borrow iterator; explicitly document no close forwarding. | Avoid surprising side effects. |
| Wrapper delegates to an exclusive child | Transfer child lifetime to wrapper; close forwarding is documented. | Supports a single external owner. |
| Multiple independently owned inputs | Manage each in an explicit scope; compose as needed later. | Closing one input must not bypass other cleanup. |

For file handles, sockets and other resource objects use the native release semantics of that type. Some close operations can block or fail; an annotation or a method named close does not prove the implementation is correct. Do not close a shared object unless the contract transfers ownership. A path string is not an acquired handle, and validating it is separate from acquiring access to it.

## 11. Pipeline cleanup and delegation

A generator pipeline may have several suspended stages at once. The outermost stage can be suspended while its upstream iterator is also suspended, with different resources retained in each. The simple fact that records flow through stages does not create a general recursive close policy.

### 11.1 Delegation closes an active delegated child

```python
from contextlib import closing


def child(events):
    try:
        yield "row"
    finally:
        events.append("child release")


def parent(sub, events):
    try:
        yield from sub
    finally:
        events.append("parent release")


events = []
sub = child(events)
with closing(parent(sub, events)) as g:
    assert next(g) == "row"
assert events == ["child release", "parent release"]
print(events)
```

Expected output: `['child release', 'parent release']`. While the parent is actively delegating, closing it forwards closure to the subiterator if that iterator has a close method, then unwinds the parent. Holding a reference to `sub` does not prevent this explicit forwarding. `yield from` is consequently more than a convenient spelling for relaying values. In this example the child is exclusively controlled by the parent while active. Before delegation starts, or after it has ended, the same forwarding relationship does not apply. A child closure failure can propagate to the parent and caller; the parent's active `finally` still runs as applicable.

### 11.2 Ordinary relay loop: do not assume close forwarding

```python
from contextlib import closing
from inspect import getgeneratorstate


def child(events):
    try:
        yield 1
        yield 2
    finally:
        events.append("child release")


def relay(source, events):
    try:
        for item in source:
            yield item
    finally:
        events.append("relay release")


events = []
with closing(child(events)) as sub:
    with closing(relay(sub, events)) as outer:
        assert next(outer) == 1
    assert events == ["relay release"]
    assert getgeneratorstate(sub) == "GEN_SUSPENDED"
    assert next(sub) == 2
assert events == ["relay release", "child release"]
print(events)
```

Expected output: `['relay release', 'child release']`. `relay` is a borrower; the caller owns both closable generators and controls their release order. Refactoring this ordinary loop to `yield from` would change behavior on close, even if all the yielded values were identical. A refactoring is only safe if it preserves the documented lifetime contract as well as the values.

### 11.3 Scope order and independent cleanup attempts

```text
Caller owns source and stage
    with closing(source) as raw:
        with closing(stage(raw)) as results:
            consume(results)
        # close stage first
    # close source second, including if stage close raises
```

Normal nested scope unwinding runs the inner exit then the outer exit. If the inner exit fails, that exception enters the outer exit, which must still implement its own cleanup correctly. A manual sequence in a single finally (`stage.close(); source.close()`) can skip the second call if the first raises. Nested `try/finally` or nested context scopes address that sequencing problem. These constructs do not guarantee that either underlying release operation succeeds.

An iterator typed `Iterator[T]` offers iteration, not a general `close` method in its interface. Type a concrete closable generator as `Generator[T, None, None]` when its ordinary use yields T and it is designed to return None with no meaningful sent data. Type a borrowing input `Iterable[T]` when it only needs iteration. Do not use `hasattr` plus an unconditional close as a substitute for an ownership policy; even if a method exists, it may close a shared resource. In larger systems a dedicated context-managed resource interface can express the contract more clearly.

## 12. Guided implementation G01 — owned bounded file source and borrowed filter

**Objective:** Build a synchronous, one-pass, fail-fast latency-log reader that can stop early without leaking its input file. This is a small prerequisite for the module log-stream project, not a complete log platform.

**Difficulty:** Intermediate. Requires §§4–11, M06–07, basic M09 tests and M11 annotations. Use Python 3.13, `pathlib`, `typing`, `collections.abc`, `contextlib`, `tempfile`, `unittest`. The following contract is a local instructional choice.

### 12.1 Requirements and interfaces

The UTF-8 fixture consists of lines such as `INFO,5` and `ERROR,0`. The source emits `(line_number, text)` with 1-based numbers; the filter consumes that source and produces integer latencies from ERROR records. A valid line has exactly two comma-separated fields: level `INFO`, `WARN` or `ERROR`, and an ASCII decimal integer between 0 and 60,000 inclusive (at most five digits; leading zeros permitted). Outer whitespace is stripped, individual field whitespace is not accepted. Empty lines are invalid. The first malformed or oversized record raises a `ValueError`; file opening/decoding/reading failures propagate. No bad records are silently skipped. The input is finite and contains at most 100 logical lines; at most 80 decoded characters per line, counting any line terminator delivered after universal newline translation. The source reads at most 81 characters per `readline` call and rejects a longer record, rather than accumulating its rest. The cap on number of lines requires one extra read to detect overflow or EOF. This is not a byte limit, nor a limit on disk read-ahead or elapsed time. Partial processing validates only the consumed prefix.

| Component | Contract | Owner |
|---|---|---|
| `owned_lines(path, on_open)` | Lazy `Generator[tuple[int,str], None,None]`; open on first advance; close via internal `with`. | Generator owns file; caller owns generator. |
| `error_latencies(lines)` | Lazy `Generator[int,None,None]`; borrow typed pairs; validate syntax and range; preserve order, duplicates and zero. | Caller owns input; stage owns only local execution. |
| `first_error(path)` | Return first ERROR latency or None if no match, or raise original failure. | Own both generators for duration of nested scopes. |
| `on_open` | Optional test observation callback, invoked after successful file context entry; may raise; must not take ownership or mutate file. | Borrowed observation only. |

`on_open` lets tests observe the actual file's closed state without mocking `open` or depending on OS-specific handle counting. Do not expose the callback to untrusted input. It is not an application plug-in system. It may retain a reference for the short test, but must not perform I/O or close the handle. The file path is created by the exercise in a disposable directory; the code is not an untrusted-path boundary or sandbox.

```text
path -> owned_lines (opens/closes file, yields numbered lines)
                     |
                     v
          error_latencies (borrows source, parses every requested line)
                     |
                     v
                first_error / test consumer

Caller scope: source entered first -> filter entered second
              filter closed first -> source closed second -> file released
```

Examples: `INFO,5\nERROR,0\nERROR,12\n` produces `[0, 12]` on full consumption, and first match `0`. `WARN,4\n` yields no ERROR and returns None. `ERROR,3\nBAD,4\n` returns `3` for first match without validating the tail; a full consumer receives 3 and then ValueError. Empty file produces no values. The inputs are fixture strings, not real logs.

### 12.2 Implement the exact component

Save as `safe_stream.py`:

```python
from collections.abc import Callable, Generator, Iterable
from contextlib import closing
from pathlib import Path
from typing import TextIO

MAX_LINES = 100
MAX_CHARS = 80


def owned_lines(
    path: Path, on_open: Callable[[TextIO], None] | None = None
) -> Generator[tuple[int, str], None, None]:
    with path.open("r", encoding="utf-8") as handle:
        if on_open is not None:
            on_open(handle)
        number = 0
        while True:
            line = handle.readline(MAX_CHARS + 1)
            if line == "":
                return
            number += 1
            if number > MAX_LINES:
                raise ValueError("record limit exceeded")
            if len(line) > MAX_CHARS:
                raise ValueError(f"line {number}: too long")
            yield number, line.strip()


def error_latencies(
    lines: Iterable[tuple[int, str]],
) -> Generator[int, None, None]:
    for number, text in lines:
        fields = text.split(",")
        if len(fields) != 2:
            raise ValueError(f"line {number}: expected two fields")
        level, raw = fields
        if level not in ("INFO", "WARN", "ERROR"):
            raise ValueError(f"line {number}: unknown level")
        if not (1 <= len(raw) <= 5 and raw.isascii() and raw.isdecimal()):
            raise ValueError(f"line {number}: invalid latency")
        latency = int(raw)
        if latency > 60_000:
            raise ValueError(f"line {number}: latency out of range")
        if level == "ERROR":
            yield latency


def first_error(path: Path) -> int | None:
    with closing(owned_lines(path)) as raw:
        with closing(error_latencies(raw)) as results:
            return next(results, None)
```

The source obtains each line only when demanded. It checks size before producing the record; an overlong line cannot be mistaken for several shorter valid records because the function fails immediately. Exactly 80 decoded characters without a newline at EOF is allowed. A line ending counts toward the 80-character cap; CRLF may be translated to a single newline by text I/O. Stripping whitespace is part of the input contract, not a universal parser recommendation.

The filter has a typed, already bounded upstream contract. Its checks establish semantic validity for strings from the source; it does not validate arbitrary tuple shapes, number types or an arbitrary adversarial iterable. A public raw-data boundary would need stronger validation. It intentionally parses INFO and WARN records before deciding not to yield them. Otherwise errors in nonselected records could be silently ignored. `0` is valid and must not be confused with False or None. `first_error` uses `next` with None because emitted values are always integers. It owns both generators; a return inside the nested scopes initiates both exits before delivering the return value. If closing fails, the caller sees the failure instead of a successful return.

### 12.3 Walk through the control path by hand

Fixture: `INFO,5\nERROR,0\nBAD,7\n`.

| Step | Caller / filter action | Source state | Expected outcome |
|---:|---|---|---|
| 1 | Create source and filter | Created | No file opened. |
| 2 | `next(results)` | Running | Opens file; reads line 1. |
| 3 | Parse valid INFO | Suspended after line 1 | No output, request another line. |
| 4 | Parse ERROR,0 | Suspended after line 2 | Returns 0 to caller; filter suspended. |
| 5 | Return from `first_error` | Still suspended | Inner scope closes filter; no implicit upstream close. |
| 6 | Outer scope exits | Closed | Source finally unwinds file scope; file closed. |
| 7 | Caller receives 0 | Closed | BAD line was not logically consumed or validated. |

The apparent return happens only after the cleanup operations complete. The filter cannot be resumed after explicit close. The file object may retain an internal read buffer; logical input consumption is distinct from OS read-ahead. If instead you request another result in step 5, parsing the BAD record raises ValueError; the filter terminates and the outer scope closes the source. The earlier 0 was already delivered and cannot be rolled back by generator cleanup.

## 13. Guided implementation G02 — observe actual resource state and partial reads

**Goal:** Verify the G01 contract using a real temporary file, not just event strings. Prerequisite: save the G01 implementation unchanged. **Difficulty:** Intermediate. Save as `demo_stream.py` in the same temporary workspace.

```python
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory
from typing import TextIO
from safe_stream import owned_lines, error_latencies, first_error


with TemporaryDirectory() as directory:
    path = Path(directory) / "fixture.log"
    path.write_text("INFO,5\nERROR,0\nBAD,7\n", encoding="utf-8")
    opened: list[TextIO] = []
    with closing(owned_lines(path, opened.append)) as raw:
        assert opened == []
        with closing(error_latencies(raw)) as rows:
            assert next(rows) == 0
            assert not opened[0].closed
        assert not opened[0].closed
        assert next(raw) == (3, "BAD,7")
    assert opened[0].closed
    assert first_error(path) == 0
    print("prefix verified; owned handle closed")
```

Run `python demo_stream.py`. Expected output: `prefix verified; owned handle closed`. The extra `next(raw)` is a probe in the test, deliberately made after closing the borrowing filter; it proves the tail is still available to the caller and that ownership was respected. The ordinary `first_error` call does not make this probe. The retained handle is inspected only for `.closed`, not read after closure.

Independent modification: replace the last line of the fixture with `ERROR,12` and request two matches inside the scope; predict what next/raw state means after the second yield and after scope exit. Then make the malformed line occur before the first ERROR. Predict whether `first_error` can return a value and why. Verify both predictions; keep assertions independent of the parser implementation.

Acceptance: demonstrate no open handle on creation, exact first value 0, correct unconsumed tail, borrower not closing owner and file closed after caller scope exits. If any check fails, isolate the source and filter, trace their states, and correct the lifetime contract before continuing.

## 14. Guided implementation G03 — automated verification and regression tests

**Objective:** Verify behavior at both value and lifetime boundaries. **Difficulty:** Intermediate to advanced. Requires G01; no external dependencies. Keep `safe_stream.py` unchanged and save the following as `test_safe_stream.py`. This is the same implementation you tested in G02; do not rewrite it inside your tests. The expected values follow from the contract, not from the code under test.

```python
import unittest
from collections.abc import Generator
from contextlib import closing
from inspect import getgeneratorstate
from pathlib import Path
from tempfile import TemporaryDirectory
from typing import TextIO
from unittest.mock import patch

from safe_stream import owned_lines, error_latencies, first_error


class StreamTests(unittest.TestCase):
    def setUp(self) -> None:
        directory = TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.path = Path(directory.name) / "sample.log"
        self.opened: list[TextIO] = []

    def write(self, text: str) -> None:
        self.path.write_text(text, encoding="utf-8")

    def test_never_started(self) -> None:
        self.write("ERROR,1\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            self.assertEqual(getgeneratorstate(raw), "GEN_CREATED")
        self.assertEqual(self.opened, [])
        self.assertEqual(getgeneratorstate(raw), "GEN_CLOSED")

    def test_normal_exhaustion(self) -> None:
        self.write("INFO,4\nERROR,0\nERROR,60000\nERROR,0\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with closing(error_latencies(raw)) as rows:
                self.assertEqual(list(rows), [0, 60000, 0])
                self.assertTrue(self.opened[0].closed)
        self.assertEqual(getgeneratorstate(raw), "GEN_CLOSED")
        self.assertEqual(getgeneratorstate(rows), "GEN_CLOSED")

    def test_empty(self) -> None:
        self.write("")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with closing(error_latencies(raw)) as rows:
                self.assertEqual(list(rows), [])
        self.assertTrue(self.opened[0].closed)
        self.assertIsNone(first_error(self.path))

    def test_early_break_and_borrow(self) -> None:
        self.write("INFO,5\nERROR,0\nBAD,7\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with closing(error_latencies(raw)) as rows:
                for value in rows:
                    self.assertEqual(value, 0)
                    break
                else:
                    self.fail("expected first match")
                self.assertFalse(self.opened[0].closed)
                self.assertEqual(getgeneratorstate(rows), "GEN_SUSPENDED")
            self.assertFalse(self.opened[0].closed)
            self.assertEqual(next(raw), (3, "BAD,7"))
        self.assertTrue(self.opened[0].closed)
        self.assertEqual(first_error(self.path), 0)

    def test_producer_failure_after_prefix(self) -> None:
        self.write("ERROR,3\nBAD,9\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with closing(error_latencies(raw)) as rows:
                self.assertEqual(next(rows), 3)
                with self.assertRaisesRegex(ValueError, "line 2: unknown level"):
                    next(rows)
                self.assertEqual(getgeneratorstate(rows), "GEN_CLOSED")
                self.assertFalse(self.opened[0].closed)
        self.assertTrue(self.opened[0].closed)

    def test_consumer_failure(self) -> None:
        self.write("ERROR,3\nERROR,4\n")
        with self.assertRaisesRegex(LookupError, "consumer failure"):
            with closing(owned_lines(self.path, self.opened.append)) as raw:
                with closing(error_latencies(raw)) as rows:
                    self.assertEqual(next(rows), 3)
                    raise LookupError("consumer failure")
        self.assertTrue(self.opened[0].closed)

    def test_oversized_line(self) -> None:
        self.write("x" * 81 + "\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with self.assertRaisesRegex(ValueError, "line 1: too long"):
                next(raw)
            self.assertTrue(self.opened[0].closed)

    def test_exact_size_and_unterminated_line(self) -> None:
        self.write(" " * 73 + "ERROR,0")  # 80 characters, no newline
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            self.assertEqual(list(raw), [(1, "ERROR,0")])
        self.assertTrue(self.opened[0].closed)

    def test_record_limit(self) -> None:
        self.write("INFO,1\n" * 101)
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            for index in range(1, 101):
                self.assertEqual(next(raw), (index, "INFO,1"))
            with self.assertRaisesRegex(ValueError, "record limit exceeded"):
                next(raw)
        self.assertTrue(self.opened[0].closed)

    def test_exact_record_limit(self) -> None:
        self.write("INFO,1\n" * 100)
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            self.assertEqual(sum(1 for _ in raw), 100)
        self.assertTrue(self.opened[0].closed)

    def test_invalid_values(self) -> None:
        for record in ("", "ERROR", "ERROR,1,2", "bad,1", "INFO,-1",
                       "ERROR,60001", "ERROR,000000", "ERROR,٣", "ERROR, 1"):
            with self.subTest(record=record):
                with closing(error_latencies([(1, record)])) as rows:
                    with self.assertRaises(ValueError):
                        next(rows)

    def test_open_failure(self) -> None:
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with self.assertRaises(FileNotFoundError):
                next(raw)
            self.assertEqual(getgeneratorstate(raw), "GEN_CLOSED")
        self.assertEqual(self.opened, [])

    def test_decode_failure(self) -> None:
        self.path.write_bytes(b"\xff\n")
        with closing(owned_lines(self.path, self.opened.append)) as raw:
            with self.assertRaises(UnicodeDecodeError):
                next(raw)
            self.assertTrue(self.opened[0].closed)

    def test_observer_failure(self) -> None:
        self.write("ERROR,1\n")

        def failing_observer(handle: TextIO) -> None:
            self.opened.append(handle)
            raise RuntimeError("observer failure")

        with closing(owned_lines(self.path, failing_observer)) as raw:
            with self.assertRaisesRegex(RuntimeError, "observer failure"):
                next(raw)
        self.assertTrue(self.opened[0].closed)

    def test_no_match_and_error_before_match(self) -> None:
        self.write("WARN,4\nINFO,0\n")
        self.assertIsNone(first_error(self.path))
        self.write("INFO,-1\nERROR,1\n")
        with self.assertRaises(ValueError):
            first_error(self.path)


    def test_first_error_owns_source(self) -> None:
        retained: list[Generator[tuple[int, str], None, None]] = []

        def observe(path: Path) -> Generator[tuple[int, str], None, None]:
            raw = owned_lines(path, self.opened.append)
            retained.append(raw)
            self.addCleanup(raw.close)  # safety net after assertions
            return raw

        with patch("safe_stream.owned_lines", side_effect=observe):
            self.write("ERROR,0\nBAD,7\n")
            self.assertEqual(first_error(self.path), 0)
            self.assertTrue(self.opened[-1].closed)
            self.assertEqual(getgeneratorstate(retained[-1]), "GEN_CLOSED")
            self.write("BAD,7\n")
            with self.assertRaisesRegex(ValueError, "line 1: unknown level"):
                first_error(self.path)
            self.assertTrue(self.opened[-1].closed)
            self.assertEqual(getgeneratorstate(retained[-1]), "GEN_CLOSED")
            self.write("WARN,1\n")
            self.assertIsNone(first_error(self.path))
            self.assertTrue(self.opened[-1].closed)
            self.assertEqual(getgeneratorstate(retained[-1]), "GEN_CLOSED")


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_safe_stream`. Expect 16 passing tests, including nine subtest inputs in `test_invalid_values`; the subtests do not increase the reported test method count. Timing is machine-dependent. `addCleanup` ensures the temporary directory is removed even if a test fails. Each actual file handle is checked while a reference remains available. The last test temporarily substitutes an observing factory that calls the original source implementation, retaining the original generator and real file handle. It does not replace `open`, `close`, or the actual release behavior. Retaining the generator prevents immediate disposal from hiding a missing explicit close. The unittest cleanup callback is a safety net that runs after the assertions and before directory removal, not the operation being tested. The factory substitution is restored on exit. This is a narrowly scoped test seam, not a requirement to mock production cleanup. The nested scopes give cleanup a chance to run on assertion failures as well. The decoding test contains an invalid UTF-8 byte, not a command or an untrusted file. Do not assume that a valid logical prefix of a file always gets yielded before a later invalid byte: text decoding and buffering can detect an error ahead of the logical line being requested.

### 14.1 Acceptance matrix and interpretation

| ID | Case | Independent expected result |
|---|---|---|
| T01 | Create then close without advance | No observed acquisition, closed generator. |
| T02 | Exhaust valid source with duplicate zero | `[0, 60000, 0]`; file closed. |
| T03 | Empty input | Empty results, None first match, file closed. |
| T04 | Break on first match | 0; source still open until owner exits; exact unread tail. |
| T05 | Malformed after one yielded value | Original ValueError; borrower closed, owner closes later. |
| T06 | Consumer raises LookupError | Same error reaches caller; file closed. |
| T07–10 | Line and count boundaries | Exact limits accepted; excess rejected and handle released. |
| T11 | Malformed strings | All nine invalid records rejected. |
| T12–14 | Open, decode and observer failures | Specific error propagates; acquired handle closed if present. |
| T15 | No match / invalid prefix | None only on valid no-match input; ValueError on invalid prefix. |
| T16 | Top-level consumer with retained generator and real handle | Closed generator and handle on early return, parser failure, and no match. |

### 14.2 Mutation experiment and independent debugging

Keep a copy of the original practice source. Change only `if level == "ERROR":` to `if level == "ERROR" and latency > 0:` in your disposable workspace. Rerun the unchanged suite; at least the normal exhaustion test must fail because 0 is a legitimate value. Another likely failure is the early-break test because the parser will read beyond the skipped zero into invalid input. Record actual failed tests, not your predictions alone. Restore the source and rerun all tests. Do not edit expected values to match the defect or delete the failing test.

Design a second mutation: replace the outer `with closing(owned_lines(path)) as raw:` with `raw = owned_lines(path)`, dedenting the remaining inner scope by one level. Run only `test_first_error_owns_source` first, then the whole suite. Its observation factory keeps the generator alive, so the early-return closure assertion should fail even on a reference-counting interpreter. Its safety cleanup still runs after the assertion, before temporary directory removal. Restore the outer scope and rerun. Do not remove the independent retained-reference check or rely on finalization timing to pass. Explain why this is a different defect from dropping zero-duration records. As an independent extension, design a test that checks the consumer also closes its source when cleanup in a downstream stage itself raises; simulate that failure without making a real release operation fail.

### 14.3 Static contract verification

If your M11 environment already contains mypy, run `python -m mypy --strict --python-version 3.13 safe_stream.py test_safe_stream.py demo_stream.py`; otherwise use your approved Pyright configuration. Record checker version and configuration. Keep negative exercises separate from the positive suite: attempt to call `.close()` on a parameter annotated `Iterator[str]`, and pass an iterable of integers to `error_latencies` instead of pairs. Predict a missing-member diagnostic and incompatible-argument diagnostic respectively; record the actual checker result. Do not run negative fixtures as normal processing. A checker can establish interface inconsistencies, not prove cleanup is called on every path or that records are semantically valid. Do not add `Any`, unchecked casts or diagnostic suppressions just to pass. If a checker is unavailable, document the limitation rather than claiming a successful static check.

## 15. Correctness, complexity, resources and engineering trade-offs

The guided component has two useful invariants. Before each source yield, `1 <= number <= MAX_LINES` and the decoded line length before stripping is at most `MAX_CHARS`. After k successful filter yields, the observed values are exactly the k ERROR latencies found in the valid consumed prefix, in original order, with duplicates preserved. Prove by induction: the next accepted INFO or WARN extends the prefix without changing output; the next accepted ERROR adds exactly one corresponding value; an invalid record raises before the stage produces a value for it. At scope exit, the ownership obligation is discharged by attempted close of each owned generator; with correct file release and no cleanup failure, every acquired file handle is closed. This is a conditional correctness claim, not a guarantee against arbitrary device or process failure.

Let N be the number of logical lines consumed, L the maximum decoded line length and K the number of emitted results. With bounded numeric widths, scanning and parsing take O(NL) time in the ordinary model for the string operations; I/O wait time is separate. The source and stage retain O(L) record-sized local state for a fixed two-stage pipeline, plus file buffering, interpreter overhead, and any retained output or observations. A general D-stage chain with a bounded record per stage has O(DL) local record-sized state under those assumptions. Materializing K results costs O(K) additional element slots and associated retained objects. The source bounds the size of each requested logical read, not all memory or physical read-ahead. Observer instrumentation should retain at most the necessary handles for the exercise. An unbounded event list is itself an accumulating structure; aggregate counters or bounded traces are preferable for long-running workloads.

Early termination consumes only enough logical records to reach the requested result or failure; worst case it scans all N records. It may leave a malformed tail unvalidated. If the business requirement is full-file validation, stopping early is incorrect even though it improves latency. If processing produces persistent side effects, generator cleanup does not undo them. Idempotency, transaction boundaries and checkpoint/retry policy must be designed at the application level (later modules). A generator is not an exactly-once delivery mechanism.

| Design | Advantage | Cost / condition |
|---|---|---|
| Eager list inside a short file scope | Resource lifetime simple; repeatable traversal of materialized values. | Memory scales with data; full validation precedes results. |
| Lazy owned source plus explicit scopes | Partial consumption, low local storage, clear release responsibility. | Consumer must observe lifetime contract; errors deferred. |
| Borrowed transformation | Composable and reusable with caller-supplied sources. | Does not close source; caller must manage all owners. |
| Active `yield from` delegation | Relays values and relevant control operations. | May close a shared child; use only with correct ownership. |
| Broad catch and skip | Can appear to maintain throughput. | Can hide corruption; acceptable only with explicit, tested policy for expected errors. |

Use the memory/timing measurement techniques in 12.02 when a quantitative decision is needed. Here the actual correctness measurements are state transitions, closure observations and logical consumption probes. Do not infer a throughput or allocation advantage from those observations alone.

## 16. Systematic debugging, review and refactoring

Begin with the observable contract, not the implementation. Identify the failed test, reproduce it on a tiny synthetic fixture, inspect which components were created, advanced, suspended or closed, and identify the owner of each resource. Read the first meaningful traceback and its cause/context. Add temporary safe state probes or event recording; do not log raw log records or personally identifying data. Check the scope that should execute the release. Fix the smallest defect, repeat the failure case, rerun the full test suite, and explain why the change addresses the cause.

| Symptom | Likely hypothesis | Probe / repair |
|---|---|---|
| Last value delivered, release absent | Generator still suspended at last yield | Inspect state; exhaust or explicitly close. |
| Break leaves file open | No explicit owner closure | Retain handle, inspect `.closed`, use owner scope. |
| Closed before use, eager handle leaks | Body never started | Move acquisition into generator or outer scope. |
| `RuntimeError: generator ignored GeneratorExit` | Handler or finally yields during close | Inspect close path; remove yield and broad catch. |
| `RuntimeError: generator raised StopIteration` | Unexpected inner exhaustion | Inspect `__cause__`, catch at exact expected boundary or translate failure. |
| Consumer error disappeared | Broad catch, suppressing exit or return in cleanup | Verify propagation using specific expected exception. |
| Shared input unexpectedly closed | Delegation or wrapper assumes ownership | Inspect `yield from` and close policy; keep borrowing contract. |
| Source still suspended after filter failure | Filter only borrows source | Ensure explicit owner scope exits independently. |
| Memory grows despite lazy pipeline | Accumulating downstream collection or instrumentation | Measure retained objects and buffering separately. |
| Cleanup error hides primary failure | Release itself raises | Inspect exception context, choose explicit reporting policy. |

Review questions for a diff: which resources are acquired before first yield? Can any path leave a scope without its release? Does a loop-to-delegation refactor change lifetime behavior? Are the original exception and its cause visible? Are invalid data and valid empty data distinguishable? Is the consumer required to close a resource even if it never iterates? Are both normal and error paths tested with a real resource or a verified state model? Is the checker contract consistent with the actual methods used? Could logging or retained trace data expose secrets or accumulate indefinitely?

Refactoring exercise: replace a manual relay with `yield from` in a disposable copy of §11.2. Run the original ownership assertions. They should detect that the borrowed child has been closed rather than remaining resumable. Restore the loop; if you actually want ownership transfer, document a different contract and add tests for closure propagation. Do not silently change the old API's meaning. That is a behavioral change, not a pure refactoring.

## 17. Independent programming exercises

For all exercises use Python 3.13 and the standard library, the safety bounds in §3, a disposable workspace, explicit runtime validation of raw input as specified, typed interfaces and independent tests. Use no AI or copied worked solutions during the first implementation and explanation. Derive expected events and outputs before running the code. A class is not required unless an exercise specifies one; do not introduce one solely to make code look advanced. Save your code, tests, fixture, output and a short design decision in your practice evidence directory. Test each named acceptance condition, verify actual cleanup state, record one defect and correction, and run the configured M11 checker where available. Complexity reasoning must distinguish local state from retained source/output. No network or real application data is required. The hints become progressively less prescriptive; full solutions are intentionally not supplied.

### E01 — Lifecycle event ledger (foundation)

**Objective and prerequisites:** Apply §§4–7; implement and explain a finite generator with an observable lifecycle. Write `tokens(events: list[str]) -> Generator[str, None, None]`. On first execution append `acquire`, yield `A` then `B`, and append `release` during cleanup. The list is a bounded test trace supplied by the caller, not an external resource. Do not append release on a never-started generator. Do not accept or yield any other data.

**Plan and hints:** (1) Draw the states before coding. (2) Place acquisition inside the body and cleanup around the yield region. (3) Use `getgeneratorstate` and explicit `close`; keep the reference alive. (4) Verify events before closure as well as after.

| Case | Expected evidence |
|---|---|
| Create only, close | Empty trace; closed state. |
| Full exhaustion | A,B; acquire then release. |
| Take A then break | acquire only; suspended; after explicit close acquire then release. |
| Take A then throw ValueError | ValueError propagates; acquire then release. |
| Call close twice | Exactly one release for started stream. |

Use a small unit suite and a separate trace diagram. No class or real file is needed; no external raw input. The generator retains constant local state; the event list grows by at most two entries. A common bug is putting release after the final yield but outside `finally`. Show that an early-close test rejects that mutation. Pass when all paths have correct state, events and exception identity/type and you can explain each transition unaided.

### E02 — Borrowed versus owned text streams (intermediate)

**Objective and prerequisites:** Apply §§6,8,10; build `clean_rows(handle: TextIO) -> Generator[str,None,None]` that borrows an already opened UTF-8 text stream, strips whitespace and skips empty rows, and `owned_clean_rows(path: Path) -> Generator[str,None,None]` that opens and owns a file and releases it on all exits. `clean_rows` does not close the handle; the owner version may reuse it under a documented scope. Use `StringIO` and temporary files; optionally add a bounded observer callback to the owner for tests and document its contract. Use only short synthetic fixture lines; implement a bounded read or state explicitly that size limits are guaranteed by fixtures, not by this function. No malformed-record rejection beyond the defined empty-row rule is needed; read failures propagate.

Input `" alpha \n\n beta \n"` produces `alpha`, `beta`. After taking alpha and closing a borrowed stage, the caller can read the next raw line `"\n"`. Owner closes its actual file on early exit, exhaustion and consumer failure. Empty input yields nothing. Closing before first advance acquires nothing. Missing path raises FileNotFoundError on demand. Demonstrate actual closed state even with retained references. Hint: the borrowing function should not need `close()` on its argument. Use an explicit outer owner. Decide how to verify the owner without relying on reference-counting. No broad exception suppression. Compare eager `readlines()` storage with the bounded-state stream. Deliver two functions, tests for all seven conditions, an ownership diagram and a counterexample to an incorrect ownership change. Pass when borrowed handle remains usable until caller exit and owned handle is released on every reached path.

### E03 — Correct handling of truncated pairs (intermediate/advanced)

**Objective and prerequisites:** Apply §9; implement `pairs(values: Iterable[int]) -> Generator[tuple[int,int],None,None]` that groups consecutive integer values in pairs. Input is a trusted finite iterable of already validated integers, not a resource requiring closure. Empty and even-length streams are valid; an odd final item raises `ValueError("incomplete pair")` chained from the underlying exhaustion. The function does not swallow unexpected source errors. It borrows the source. No list conversion or full lookahead. Input `[0,1,2,3]` yields `(0,1),(2,3)`. `[1]` raises ValueError without a pair. `[1,2,3]` yields `(1,2)` then raises ValueError. Empty yields nothing. An injected upstream `LookupError` after a complete pair must propagate. Partial consumption after one pair must not advance to the third item. Use a tiny test source with counted pulls and explicit ownership in the caller.

Hints: use the first advance to decide whether another pair exists, and a separate second advance for the required element. Catch only the expected `StopIteration`. Preserve the cause. Count pulls, not just output length. Test at least empty, one item, even, odd, upstream failure, and early close. Analyze O(N) traversal and O(1) local element references for bounded integers. If you see `RuntimeError` with a StopIteration cause, trace where the unhandled inner next escaped. Deliver typed implementation, tests, pull trace and explanation of the two different exhaustion policies. Pass when the original error and partial prefix are both preserved and no unintended reads occur.

### E04 — Safe bounded first-K log matches (advanced mini-project)

**Objective:** Integrate lazy consumption, explicit ownership, failure semantics, boundary validation and independent defense. This is a small lab, not the full module project. Prerequisites: G01–G03 and E01–03. Build a fresh bounded file source and a caller-owned prefix consumer `first_k_errors(path: Path, k: int) -> list[int]`. The lab uses the same log syntax as G01, with `0 <= k <= 10`, excluding bool, validated eagerly by the ordinary consumer function. If k=0 return [] without opening the file; negative, bool, non-integer and k>10 raise ValueError before acquisition. Runtime checks must implement those requirements even for calls that violate annotations. For positive k acquire the resource only while iterating, produce up to k matches, close on any exit, and do not read logical records after the kth match. Apply G01 line and count limits; distinguish no match from invalid input. File opening and decoding errors propagate; no partial list is returned on failure, although the input prefix may have been read. Own or borrow each stage deliberately; don't hide resource ownership in an unspecified helper.

Fixture A: `INFO,1\nERROR,0\nERROR,2\nBAD,4\n`. With k=2 return `[0,2]`; with k=3 raise ValueError. Fixture B: `WARN,7\n` with k=2 returns []. Empty also returns []. A missing path with k=0 returns [] because no acquisition is attempted; with k=1 raise FileNotFoundError. Test invalid k values before opening, exact k limit and fewer matches, invalid prefix and invalid unrequested tail, normal exhaustion, explicit early closure and simulated consumer failure in your composition helper. Verify a retained handle closes; use deterministic event or pull evidence for unread tail. Add a test that would fail if the implementation materialized the whole stream before slicing. Keep fixture lengths bounded and avoid real secrets. A fully valid 100-record file is the normal maximum; test one overflow separately. Use an outer scope to ensure instrumentation failure cannot leak the handle.

**Guidance:** First write the contract and acceptance matrix without code. Draw a source/processor/consumer lifetime diagram. Then build source and parser, each with tests, before adding the prefix consumer. Use a small result list intentionally because k is bounded; local record state O(L) plus O(k) result storage, time O(NL) for the consumed prefix. Consider why `list(stream)[:k]` is a wrong implementation even though some values agree. Keep independent expected values. Design your own test instrument; preserve the real release operation, no mocking it away. Deliver runnable files, at least ten independently designed acceptance tests covering the named scenarios, a one-page design/limitations note, one mutation test and a no-AI oral or written walkthrough. Pass only if every critical lifetime and error test passes, including k=0 and malformed unconsumed tail, and you can implement a change to the cap without AI.

## 18. Real-world engineering applications and architectural judgment

| Domain | Application | Lifetime / failure question |
|---|---|---|
| Backend engineering | Stream database cursor rows or response chunks. | If the requester stops, who owns cursor/response release? Driver contracts and framework cancellation must be verified. |
| Data engineering | Parse compressed or plain event files incrementally. | Is an incomplete prefix acceptable? Who closes readers on parse failure? |
| DevOps/SRE | Investigate only the first relevant log record. | Is early stop allowed, and are malformed lines counted or reported? |
| Machine learning | Read samples from dataset files. | When an epoch ends early, are file handles released? Are corrupt samples rejected or skipped explicitly? |
| MLOps | Process inference latency telemetry incrementally. | Do error policies preserve evaluation validity and monitoring coverage? |
| Generative AI / agents | Consume a finite synchronous stream of generated chunks or tool results. | Does ending local iteration actually close the underlying client stream? The specific SDK must define it. |
| AI infrastructure | Long-lived processing with many resource handles. | Does explicit lifetime management reduce handle exhaustion risk? Measure actual load and resource behavior. |

These are architectural transfer examples, not guarantees about specific SDKs or frameworks. Do not equate local generator close with remote model cancellation, refund of billed tokens, rollback of external effects or interruption of a blocking request. Verify those separate contracts in the relevant downstream discipline. A resource budget should include file descriptors, connections, buffers, retained objects and time; a small generator object does not make the entire system resource-efficient.

Decision exercise: choose between returning a materialized list, a caller-owned iterator over a borrowed handle, or a scope-managed owned source for a report that needs full validation and two traversals. Justify your choice using required semantics rather than always choosing generators. If two passes are essential, a bounded materialized snapshot or explicit reopen/recompute may be more appropriate than a single-pass generator. Reopening a mutable source does not guarantee the same data.

## 19. Knowledge assessment and AI-assisted coding verification

Answer without running code first. Then construct a tiny independent experiment for questions about observable runtime behavior. Record corrections if your initial prediction was wrong.

1. Why is breaking a loop different from closing its iterator?
2. What is the state after receiving the final yielded item but before the exhaustion probe?
3. Why does closing a never-started generator not execute its body-local finally?
4. How can eager acquisition before a generator starts create a leak?
5. What is `GeneratorExit` and why does `except Exception` not catch it?
6. What happens if a generator yields in response to close?
7. How does the return behavior of close differ in Python 3.13 from earlier versions?
8. When is `contextlib.closing` useful, and why is it not appropriate for every iterator?
9. Does a consumer's `ValueError` enter the suspended generator's `except ValueError`? Explain using two execution scopes.
10. How does `throw(ValueError(...))` differ from a consumer error?
11. Distinguish normal generator return from an accidentally escaping StopIteration.
12. Why does PEP 479 help protect data correctness?
13. When would catching StopIteration be appropriate inside a generator?
14. What can happen when cleanup raises while another error is propagating? How do you inspect the earlier failure?
15. Why is a borrowing filter not entitled to close its source?
16. How does active `yield from` change closure semantics compared with a relay loop?
17. Why should independently owned resources be nested or otherwise independently managed?
18. Does a one-record logical read guarantee one record's bytes were physically read from storage?
19. Why might first-K processing be incorrect when full-file validation is required?
20. What does a passing static type check establish, and what resource/lifetime properties must still be tested?

### Review key (use only after your attempt)

1–4: distinguish consumer control flow, suspension, actual generator execution and acquisition timing. A retained reference demonstrates the absence of automatic closure; the final yielded item is not an exhaustion probe. A created generator has not entered its body. Eagerly acquired resources need an independent owner.

5–8: GeneratorExit derives directly from BaseException; yielding during close is invalid. Python 3.13 can return the value of a return executed during close. Use closing with an appropriate closable object, not an arbitrary iterable. Successful close and successful resource release are only equivalent if the generator's cleanup actually performs the release.

9–14: consumer failure occurs in another execution scope; throw deliberately injects an exception. Ordinary return is valid termination; escaping StopIteration from inside a generator is transformed to RuntimeError. Catch at the exact boundary where an inner iterator may legitimately be exhausted. Inspect cause/context when cleanup raises; neither error should silently vanish from the diagnosis.

15–20: borrowing permits use without transferring release. Active delegation forwards close where supported. Explicit scopes give each owner a release opportunity. Text I/O may buffer and decode ahead. Partial traversal establishes only prefix validity. Static types describe interfaces, not complete lifetime or business correctness; use actual tests and traces.

### Independent AI-code audit

Consider the following intentionally defective proposed code (inspection only; do not run it against a real file):

```text
function stream(path):
    handle = open(path)                  # eager acquisition in ordinary factory
    function inner_generator():
        try:
            for line in handle: yield line
        except BaseException: return    # hides control and failure conditions
        finally: handle.close()
    return inner_generator()
```

Without AI, identify at least four review concerns. Trace no-consumption closure and consumer early exit with a retained reference. Determine which errors the broad catch can hide, and what ownership obligation the ordinary factory transfers. Also consider unspecified encoding, line bounds and untrusted paths. Reimplement the relevant lifetime contract using synthetic data only and write tests that fail against an equivalent safe, simulated defective version. Preserve the original required tests; never allow an AI-generated change to delete tests, replace real cleanup with mocks, or weaken expected exceptions to make the suite pass. Compare any AI suggestion with primary Python documentation and your own state trace. Demonstrate a corrected implementation without AI and explain every change.

## 20. Evidence record and lesson completion gate

The following is a lesson-level mastery check, not the module's final completion gate. Complete it independently; a supplied working file or an author-side test run is not evidence of your mastery.

| Evidence ID | Required artifact | Acceptance |
|---|---|---|
| L08-01 | Prediction and trace sheet | Correctly explain creation, suspension, normal termination, close, producer and consumer failure. |
| L08-02 | G01–03 code and execution evidence | All specified 16 tests pass on unchanged implementation; expected output matches actual. |
| L08-03 | Mutation and repair | Unchanged tests detect the intentional defect; original implementation restored and full suite rerun. |
| L08-04 | Independent E01–E04 deliverables | All acceptance cases addressed; no unsafe resource paths; explain code without AI. |
| L08-05 | Ownership and failure decision | Distinguish owned/borrowed, preserve specific exceptions and explain PEP 479. |
| L08-06 | Static checking evidence | Configured checker run with positive fixture and separate negative diagnostics, or limitation explicitly recorded for remediation. |
| L08-07 | Assessment and defense | Answer all critical cleanup/propagation questions correctly and at least 16/20 overall, then remediate every incorrect answer. |
| L08-08 | Safety/reproducibility record | Synthetic data, recorded Python/checker versions, no leaks, no real credentials, clear limitations. |

Critical requirements cannot be averaged away: early-stop ownership, no-consumption acquisition, normal exhaustion, producer/consumer failure propagation, valid zero preservation, no silent truncation due to StopIteration, cleanup failure awareness, and no-AI explanation must pass. The numeric threshold is an instructional target for this lesson, not a replacement for the approved stage gate. If a critical item fails, revisit the smallest relevant section, correct it and rerun the entire affected suite. If a required checker or prerequisite is unavailable, record it as unresolved and revisit before claiming that part of mastery.

Record in your existing completion-evidence workflow:

```text
Lesson: 12.08
Date and elapsed study time:
Interpreter / version / OS:
Checker / version / configuration (or unavailable):
Workspace and synthetic fixture descriptions:
Expected outcomes, written before running:
Actual commands, exit statuses and observed output:
Ownership diagram and resource closure evidence:
Normal / early / producer-error / consumer-error cases:
Mutation, failed tests, restoration and rerun:
Independent exercises and explanation (no AI):
Assumptions / limitations / unresolved diagnostics:
Remediation completed or next action:
```

Before continuing, be able to implement a fresh file-backed generator and a borrowing transform, prove early-stop closure with retained references, explain why last-yield is not exhaustion, and defend how the original failure is preserved. The next authored topic is `../SC02-Decorators-and-Signature-Preservation/04-decorators.md`. For recommended study progression ensure context-manager lessons 12.06–07 are understood before declaring this topic mastered. The module project will combine streaming, deterministic cleanup, instrumentation and decorator behavior; preserve these lifetime contracts when adding timing later.
