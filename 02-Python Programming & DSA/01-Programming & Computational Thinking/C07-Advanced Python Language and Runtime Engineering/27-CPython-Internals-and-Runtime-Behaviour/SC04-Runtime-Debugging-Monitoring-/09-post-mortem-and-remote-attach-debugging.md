# Post-Mortem and Remote-Attach Debugging

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC04-Runtime-Debugging-Monitoring-and-Tracing/`  
**Lesson:** 27.09 · Category position 36/44 · Module position 09/17  
**Baseline:** CPython 3.13; remote-attach extension requires an appropriate CPython 3.14+ release/build and host permissions.  
**Depth:** Core local debugging; specialist awareness of remote attachment.  
**Study plan:** 4–6 hours including guided practice, plus independent work and optional environment setup. Standard library for required exercises.

## 1. Purpose, prerequisites and learning outcomes

A data transformation service fails while processing one particular synthetic record. The error is reported in a parser, but the reason the parser received that value may lie several calls earlier. Restarting the program loses the invocation state that would help you understand the failure. Post-mortem debugging lets you investigate that state when the exception and its traceback are still available. Remote attachment addresses a different problem: inspecting a running, explicitly authorized process whose state would be lost on restart.

Neither technique is a replacement for tests. The goal is to develop a reproducible engineering explanation of the defect, correct it in source code, and prove the correction without the debugger. A debugger is a powerful execution-control tool, not a read-only observer. Treat a debug session as privileged access to the application.

### 1.1 Entry diagnostic

| Prerequisite | Independent check | Remediation owner |
|---|---|---|
| Function calls, scope and exceptions | Trace an exception through three calls and a `finally` block | Modules 04, 06 |
| Terminal and OS processes | Explain PID reuse, process ownership, file descriptors and process exit | Computer Fundamentals, OS/Linux |
| Testing and debugging | Write a failing regression test from an input/output contract | Module 09 |
| Secure programming and production practices | Explain why credentials and customer records must not enter debug logs | Modules 17–18 |
| Concurrency and async execution | Distinguish a thread, task, coroutine and process | Module 19, 27.06 |
| Runtime frames and bytecode | Explain `f_code`, `f_locals`, `tb_next` and `tb_lasti` | 27.02–03 |
| Runtime capability and resource awareness | Record interpreter version/build and explain retained object graphs | 27.05, 27.08 |

Complete the checks without AI. Revisit the corresponding topic if you cannot defend an answer. You do not need to implement a native debugger or study OS kernel internals for this lesson.

### 1.2 Outcomes

You should be able to:

1. Choose an investigation technique based on the failure class, state availability, authorization and cost of interruption.
2. Inspect a captured traceback, exception chain and selected synthetic local variables; identify the failing operation separately from its root cause.
3. Use `pdb` launch, breakpoint and post-mortem modes and navigate a traceback without changing the state being studied.
4. Explain the lifecycle of a debugger session, frame retention, cleanup and safe evidence handling.
5. Diagnose a bounded asynchronous task or worker failure and identify limits of stack inspection.
6. Explain CPython's 3.14 external debugging mechanism at the architectural level and verify capability, version, permissions and communication requirements before any attachment.
7. Select and safely terminate a disposable target, or explicitly report an unavailable optional experiment.
8. Design a redacted failure report, a regression test and an independent incident explanation.

Learning path: predict → reproduce → inspect → form a hypothesis → test it → fix and verify → document and defend. Detailed event hooks, trace/monitoring APIs and instrumentation implementation belong to 27.10; profiler design to Module 21; native crash debugging and production incident response systems are downstream disciplines.

## 2. Mental model: choose an observation technique

### 2.1 Terminology

| Term | Definition |
|---|---|
| Symptom | Observable incorrect output, exception, timeout or other contract violation |
| Root cause | The causal defect or condition demonstrated by evidence, not necessarily the final failing instruction |
| Reproducer | Small bounded program and input that reliably reproduce a failure |
| Breakpoint | Intentional stop at a selected execution location or condition |
| Stack frame | Execution state associated with a code block invocation |
| Traceback | Linked records of exception propagation locations and references to frames |
| Post-mortem | Inspection of failure state after an exception has occurred, while evidence remains available |
| Debuggee | Program under investigation |
| Debugger | Tool controlling or inspecting the debuggee |
| Attach | Establishing a debugging session with an already-running target |
| Detach | Ending debugging control without necessarily terminating the target; exact operation depends on the tool |
| Observer effect | Change to timing, scheduling, memory or execution caused by the investigation itself |
| Regression test | Test that detects recurrence of a previously demonstrated failure |

### 2.2 Decision table

| Situation | First appropriate tool | Why / limitation |
|---|---|---|
| Reproducible exception | traceback, test, then post-mortem | State is available without stopping another live process |
| Incorrect result with no exception | characterization test; local breakpoint | Observe state before the wrong value is produced |
| Slow program | profiling and repeated benchmark | A single paused stack cannot quantify latency distribution |
| Waiting task or suspected deadlock | bounded local stack snapshot; task state and lock evidence | A stack shows where execution is observed, not the entire causal history |
| Native fatal fault | `faulthandler` in a controlled reproduction; specialist escalation | Python exception frames may not exist; native tool may be required |
| Already-running disposable process with unreproducible state | authorized attach if supported | High privilege, interference and cleanup costs |
| Production process or sensitive data | approved operational escalation, sanitized telemetry, isolated reproduction | This lesson does not authorize production attachment |

A log is a record of selected past events. A debugger displays some of the state of a selected execution context. Tracing emits execution events, profiling estimates resource consumption, and testing establishes specified behavior under selected inputs. None alone supplies all evidence. Choose the least intrusive tool that can answer the question.

```text
failure observed
    |
    +-- exception available? -- yes --> bounded traceback --> local post-mortem if needed
    |                                     |
    +-- no --> deterministic reproducer --> test / breakpoint / stack snapshot
    |                                     |
    +-- only live state remains? --> authorization + capability + interruption check
                                         |
                                    attach only if permitted
                                         |
                  hypothesis --> regression test --> reviewed fix --> verify outside debugger
```

## 3. Environment, experiment safety and reproducibility

Use a fresh local directory containing only the lesson's own files, synthetic data and no project credentials. Use a disposable interpreter process rather than a notebook kernel or shared service. Verify `python --version` and the implementation using the methods in 27.08. On Windows use the path to the selected interpreter if `python` resolves to a different runtime. Do not assume that a virtual environment changes the actual Python release.

All required demonstrations use the standard library and target CPython 3.13. Run each demonstration block (D01–D08, plus D02B and D08B) as its own script (e.g. `d01.py`). For D02 and D02B use an interactive terminal or the scripted commands specified below. D08 has a one-second default and can be launched for a bounded optional attachment session. Use an outer execution deadline in automated tests; a paused debugger or stuck thread can outlast an internal timeout. Never deliberately deadlock or crash your actual application. A timeout is not a proof of a deadlock.

For `pdb`, remember that debugger startup can load `.pdbrc` from the home and working directories. Inspect those files or use a clean disposable home/directory before running the exercise. Do not execute commands from an untrusted debugger transcript. `python -I` isolates some Python startup behavior, not all debugger configuration or the OS process. `-S` skips automatic `site` initialization; it is useful for controlled comparisons but is not a security sandbox.

**Authorization rules:** inspect only your own explicitly launched synthetic target. Do not select PIDs from an unrelated service list, attach to a production worker, change kernel security settings, elevate privileges, add container capabilities, expose a debug port to other hosts or disable organizational restrictions. If a permission or version check fails, stop and record `blocked` with the reason. No secret-bearing environment variables, source paths, arbitrary locals, raw memory or customer inputs should appear in shared evidence. Treat local debugger output as sensitive even in a lab; use synthetic values and sanitize paths.

Record separately: exact interpreter and patch, OS/architecture, launch options, demonstration identifier, fixture version, commands, exit code, actual observations, skipped features and cleanup evidence. Expected outputs in the text describe contracts; your observed output can differ in paths, line numbers, thread names and elapsed time. Do not fabricate a result for a target that you cannot access.

## 4. From exception to traceback

### 4.1 What survives a failure?

In 27.03 you learned that a frame holds execution state, including bindings and code metadata. When an exception leaves a function, its active invocation unwinds; a traceback can still retain its frame. This is not a historical copy of every local value at every instant. A `finally` block may already have changed a local or closed a resource, and a referenced mutable object may have been changed later. An exception may be handled rather than terminating the process. When the process has actually exited, its ordinary Python heap and frames are no longer available for `pdb.post_mortem` in another process. A previously written stack report is not equivalent to a retained exception.

```text
active invocation:   main -> transform -> normalize
                                          X error
unwind:              main catches exception
                          |
                          v
                      exception.__traceback__
                          |
            caller traceback -> transform traceback -> normalize traceback
                  |                    |                       |
                frame                frame                   frame
                  |                    |                       |
             referenced objects / namespaces / code objects
```

A traceback's `tb_next` moves toward the inner failure in the usual propagated chain. `frame.f_back` represents caller relationships, not necessarily the same historical chain. `tb_lineno` and `tb_lasti` record the exception location for a traceback entry; `f_lineno` can reflect later frame progress. The final traceback entry identifies an observed failure point, not a verified origin of the incorrect input. An exception chain (`__cause__`, `__context__`, `__suppress_context__`) is a separate relation among exception objects; an `ExceptionGroup` contains child exceptions rather than being just one linked chain.

### 4.2 D01 — trace propagation and identify synthetic locals

Predict the function names and the innermost value before executing. Do not print a general locals dictionary. The demo inspects one fixed numeric variable in a known frame and discards the diagnostic references.

<!-- demo:D01 -->
```python
import traceback


def normalize(numerator, count):
    return numerator / count


def transform(record):
    return normalize(record["total"], record["count"])


def main():
    try:
        transform({"total": 12, "count": 0})
    except ZeroDivisionError as exc:
        entries = traceback.extract_tb(exc.__traceback__)
        print("functions:", [entry.name for entry in entries])
        node = exc.__traceback__
        try:
            while node.tb_next is not None:
                node = node.tb_next
            assert node.tb_frame.f_code is normalize.__code__
            count = node.tb_frame.f_locals["count"]
            assert type(count) is int and count == 0
            print("synthetic count:", count)
        finally:
            del node
        assert entries[-1].name == "normalize"


if __name__ == "__main__":
    main()
```

Expected stable observations: `['main', 'transform', 'normalize']` and `synthetic count: 0`. Walk backward through the application contract: was zero allowed at the input boundary? If not, validation belongs there. If zero means an empty aggregation, define that outcome explicitly. Do not simply replace zero by one; that silently invents data.

### 4.3 API selection

| API | Input → result | Appropriate use / caveat |
|---|---|---|
| `sys.exception()` | current handled exception or `None` (3.11+) | Inside handlers; not persistent incident storage |
| `traceback.extract_tb(tb, limit=...)` | traceback → stack summary | Local inspection; source filenames/text may be sensitive; positive limit begins at outer end, negative selects inner end |
| `traceback.print_exception(exc, ...)` | exception → formatted output | Local synthetic reproduction; message and chained errors may contain confidential data |
| `traceback.TracebackException.from_exception(exc, capture_locals=False)` | exception → formatting-oriented snapshot | Useful without retaining original frame objects, but still stores message/source information; false is not redaction |
| `traceback.clear_frames(tb)` | traceback → clears eligible frame locals | Only after all debugging needs are satisfied and in owned code; cannot clear executing frames; changes retained state |
| `exc.__traceback__` | traceback or `None` | Inspect the actual exception context; avoid retaining it globally |

The choice of `capture_locals=False` avoids snapshotting local values but does not sanitize an exception string, filename, source line or chain. With arbitrary objects, formatting and `repr()` can execute user-defined behavior, allocate memory or leak secrets. Design an explicit structured summary when sharing evidence.

## 5. Post-mortem debugging with `pdb`

### 5.1 Three ways to enter

- Launch a known local script under `python -m pdb script.py`: the debugger starts before the program executes. Set a breakpoint or continue to a controlled failure; a script failure can enter post-mortem automatically, and the CLI may restart the program after completion.
- Insert `breakpoint()` or `pdb.set_trace()` into an owned reproduction: useful when you know the suspicious location. `breakpoint()` is configurable via the breakpoint hook. In 3.13 `pdb.set_trace()` enters immediately rather than waiting for the next line.
- Catch the exception and use `pdb.post_mortem(exc.__traceback__)` (traceback form) or `pdb.post_mortem(exc)` (exception form supported from 3.13). The latter permits navigation among chained exceptions. `pdb.pm()` uses the interactive last exception (`sys.last_exc` in 3.13); do not use it as a general crash recovery function.

Inside a handler `pdb.post_mortem()` can use the current exception; outside an exception handler without a usable argument it raises `ValueError`. An exception object with no traceback cannot supply a post-mortem invocation. The debugger operates on retained frames, not a replay of the completed execution. Stepping cannot reverse the failure or resume an unwound function at its failing instruction. Source may have changed since the failure, so preserve the exact fixture and revision.

### 5.2 Essential debugger commands

| Command | Intent | Safe laboratory usage |
|---|---|---|
| `where` / `w` | View call stack | Locate outer caller and inner failure |
| `up` / `u`, `down` / `d` | Select older/newer stack entry | Compare caller's assumptions with callee state |
| `list` / `l` | Show source near selected location | Inspect only the known synthetic source |
| `p expression` | Evaluate and display expression | Use one known primitive variable, e.g. `p count` |
| `pp expression` | Pretty-print value | Not inherently safer than `p`; avoid large/secret-bearing objects |
| `args` / `a` | Show function arguments | Use only a fixture whose complete inputs are safe |
| `break` / `b` | Set or list breakpoints | In a live local reproduction; use known source location |
| `step` / `s`, `next` / `n` | Step into calls or over current source line | Live execution, not a time-travel operation |
| `return` / `r`, `continue` / `c` | Resume until return or next stop | Live execution only where continued execution is intended |
| `exceptions` / `exceptions N` | List or select chained exceptions | Exception-object post-mortem on 3.13+ |
| `quit` / `q` | End debugger with tool/mode-specific consequences | Post-mortem demo exits the interaction; live modes can abort the program |

A command that looks like inspection may invoke arbitrary Python evaluation, properties, overloaded methods or `repr`. Do not execute assignments, `!` statements, function calls or expressions supplied by an untrusted party. The 3.13 local namespace changes in PEP 667 make assignments from the debugger affect optimized live scopes directly. Changing a local in a stopped session is not a source-code fix and invalidates the initial observation. Keep the session observation-only by practice, not by assuming the tool enforces such a policy.

### 5.3 D02 — real post-mortem session with a chained exception

Save the following as `d02.py` and run it in your clean lab terminal. The fixture is deliberately invalid. It uses two exception layers so you can identify the translation boundary and the root failure. Do not run the interactive block in a production process.

<!-- demo:D02 -->
```python
import pdb


class InvalidBatch(ValueError):
    pass


def ratio(total, count):
    return total / count


def load_batch():
    try:
        return ratio(12, 0)
    except ZeroDivisionError as exc:
        raise InvalidBatch("synthetic batch has zero count") from exc


def main():
    try:
        load_batch()
    except InvalidBatch as exc:
        pdb.post_mortem(exc)  # exception-object form, 3.13+
    print("post-mortem session ended")


if __name__ == "__main__":
    main()
```

At the debugger prompt, enter these commands one by one (do not include `(Pdb)`):

```text
where
exceptions
exceptions 0
where
p count
up
p total if 'total' in locals() else 'not bound here'
down
quit
```

The root exception in this specific fixture is `ZeroDivisionError`, and `count` in `ratio` is `0`. The `load_batch` frame has no `total` binding; the conditional expression above is restricted to this fixture. Predict what `up` and `down` change: the selected frame, not the actual instruction pointer of the unwound invocation. The final line `post-mortem session ended` establishes that this *particular* caught-exception demonstration exits normally after the interaction. It does not establish that `quit` is safe in a live debugger session.

An actual excerpt from a CPython 3.13.5 run, with the source locations and intermediate navigation lines omitted, is:

```text
(Pdb)     0 ZeroDivisionError('division by zero')
>   1 InvalidBatch('synthetic batch has zero count')
...
(Pdb) 0
...
(Pdb) 'not bound here'
...
(Pdb) post-mortem session ended
```

Run the demonstration twice: once by navigating yourself and once by feeding the fixed commands from a local test harness with a deadline. Do not build a service that accepts arbitrary debugger commands. On pre-3.13 Python, pass `exc.__traceback__` and inspect the cause separately rather than using the chained-exception command.

### 5.4 A reproducible live investigation

For a separate wrong-result fixture, save the following as `d02b.py`. Its contract is to add one to an integer and then double it. The deliberate implementation bug adds the original input to the adjusted value instead. The script reports the symptom without pretending the defect is corrected.

<!-- demo:D02B -->
```python
import pdb


def scale(value):
    adjusted = value + 1
    pdb.set_trace()
    result = adjusted + value  # deliberate defect: expected adjusted * 2
    return result


if __name__ == "__main__":
    observed = scale(3)
    print("observed:", observed, "expected:", 8)
```

On the baseline interpreter, enter `p value`, `p adjusted`, `next`, `next`, `p result`, and `continue` in order. The first `next` stops at the assignment before it executes; the second stops at `return result`. On another version, inspect the current source location before advancing, and stop as soon as the variable is bound. In an actual baseline run, the program prints `observed: 7 expected: 8`. This is an intentionally incorrect program used to practise debugging, not a passing business contract. Confirm the symptom, replace the arithmetic in a disposable copy, remove the debugger call, and verify `scale(3) == 8` plus a second independently chosen input. In the CLI launch alternative (`python -m pdb d02b.py`), expect an initial launch stop as well as the explicit breakpoint; remove the explicit call if using a line breakpoint instead. Avoid automatic restart loops in a test harness. Unlike post-mortem, live stepping can observe values before the defect executes; it also changes scheduling and latency. Use clean execution afterward to demonstrate correctness.

## 6. Traceback lifetime and diagnostic evidence

A retained exception can hold references to local objects, closure state, globals and other exceptions. In a long-running service, adding raw exception objects to a history collection can keep large datasets or model-related buffers alive. The same risk exists for stored frames, futures and completed tasks. Dropping one reference does not guarantee collection if another owner exists. `gc.collect()` cannot collect a still-reachable object and releasing objects does not promise immediate RSS reduction (27.05).

### D03 — demonstrate retention and cleanup with weak references

<!-- demo:D03 -->
```python
import gc
import traceback
import weakref


class Payload:
    pass


def capture():
    obj = Payload()
    obj.data = bytearray(4096)
    ref = weakref.ref(obj)
    try:
        raise ValueError("synthetic failure")
    except ValueError as exc:
        return ref, exc


ref, error = capture()
assert ref() is not None
print("retained before cleanup:", ref() is not None)
traceback.clear_frames(error.__traceback__)
del error
gc.collect()
assert ref() is None
print("retained after cleanup:", ref() is not None)
```

This experiment uses a non-executing frame that the lab owns. It intentionally changes that frame's locals only after observation. Clearing frame locals in real application code may destroy evidence or affect retained generator state; prefer a short-lived exception and a safe projection to primitive data. Do not clear a traceback used elsewhere for diagnosis. Preserve the original error chain in application logic if another layer still needs it.

### 6.1 Evidence minimization

For a support report, select fields first, not last: event kind, bounded operation label, known schema version, finite result code, fixture revision, and an approved correlation ID if needed. Avoid `str(exc)`, `repr(exc)`, generic `vars()`, complete stack dumps, environment dumps, arbitrary frame names from generated code and request bodies. Even filenames and line text can reveal sensitive information. A path hash is not necessarily anonymous; dictionary attacks and correlation can recover meaning. Use fixed identifiers instead.

Diagnostic collection should fail safely. If the report cannot classify an error, return a generic code and keep the original exception propagation policy intact. Do not swallow all exceptions to make your application appear healthy. Limit record count and byte volume, access, retention and transmission; do not turn a temporary debugger session into an unbounded logging mechanism.

## 7. Asynchronous execution: diagnose tasks, not just threads

An event-loop thread may execute many tasks. A suspended coroutine is not a running OS thread. A breakpoint in the event-loop thread can halt unrelated tasks on the same loop, delay timeouts and cause upstream failures. A task's exception may not be observed until it is awaited or its result is retrieved. TaskGroup can aggregate several errors in an `ExceptionGroup`; handle the expected subgroup with `except*` when appropriate rather than assuming exactly one cause.

`Task.get_stack(limit=...)` is a snapshot interface. For a pending coroutine it may expose only its suspended frame, not the entire logical await chain. When a task failed it can return traceback frames; when completed normally or cancelled it is empty. Exact details depend on task state. Never use a task stack to claim that a lock cycle has been proven. Collect ownership, event and timing evidence independently. Keep frame references short-lived and await or otherwise retrieve all owned task outcomes.

### D04 — suspended task and later exception

<!-- demo:D04 -->
```python
import asyncio


async def worker(entered, release):
    entered.set()
    await release.wait()
    raise ValueError("synthetic task failure")


async def main():
    entered = asyncio.Event()
    release = asyncio.Event()
    task = asyncio.create_task(worker(entered, release), name="demo-worker")
    try:
        await asyncio.wait_for(entered.wait(), timeout=2)
        frames = task.get_stack(limit=3)
        try:
            names = [frame.f_code.co_name for frame in frames]
            assert "worker" in names
            print("pending frames:", names)
        finally:
            frames.clear()
        release.set()
        try:
            await asyncio.wait_for(task, timeout=2)
        except ValueError:
            print("worker failure retrieved")
        else:
            raise AssertionError("expected worker failure")
    finally:
        if not task.done():
            task.cancel()
        await asyncio.gather(task, return_exceptions=True)


asyncio.run(main())
```

The event establishes when the worker entered the waiting region; it is more reliable than guessing a sleep duration. `wait_for` requests cancellation on timeout and can take longer than its nominal timeout while cancellation finishes. Here the fixture cooperates; the outer harness also has a deadline. The cleanup retrieves the task outcome, avoiding an abandoned exception. Do not call a blocking interactive debugger in an operational event loop.

## 8. Threads and process-level failures

A worker thread can fail without propagating its exception directly to the caller. `threading.excepthook` concerns uncaught thread exceptions, whereas an executor typically stores a task exception in its Future. Use `future.result(timeout=...)` in an owned workload to observe it. A Future timeout does not stop a running thread. Cancel pending work where possible, design cooperative exit for running tasks, and use an outer process deadline in experiments. Python cannot safely force-kill an arbitrary thread.

### D05 — retrieve a worker's failure and retain only metadata

<!-- demo:D05 -->
```python
from concurrent.futures import ThreadPoolExecutor
import traceback


def score(count):
    return 8 / count


with ThreadPoolExecutor(max_workers=1) as pool:
    future = pool.submit(score, 0)
    try:
        future.result(timeout=2)
    except ZeroDivisionError as exc:
        names = [entry.name for entry in traceback.extract_tb(exc.__traceback__)]
        assert names[-1] == "score"
        print("worker failure location:", names[-1])
    else:
        raise AssertionError("expected failure")
    assert future.done()
    assert isinstance(future.exception(timeout=0), ZeroDivisionError)
del future
```

The traceback can contain executor and caller frames as well as the worker frame. A process pool has a different failure transport; exception serialization and remote traceback representations need not preserve real child frames in the parent. Inspect the child's owned reproducer separately. Avoid an interactive pause while any worker holds a shared lock; a paused worker can prevent all other work from progressing. A GIL-enabled build does not make pausing threads harmless.

### D06 — collect a local stack snapshot without interactive pause

`faulthandler` is a low-level stack-dump tool, including for fatal faults or hang investigation. It does not provide a debugger command prompt or arbitrary local-variable inspection. Its stack output is intentionally limited and may show full paths and identifiers. In Python 3.13 it can dump thread stacks; output ordering differs from ordinary exception traceback formatting. Later versions and free-threaded configurations can impose other restrictions. Use no deliberate crash, signal injection or permanent handler changes here.

<!-- demo:D06 -->
```python
import faulthandler
import tempfile


def snapshot():
    with tempfile.TemporaryFile(mode="w+b") as output:
        faulthandler.dump_traceback(file=output, all_threads=False)
        output.seek(0)
        data = output.read(16_384)
        assert b"snapshot" in data
        print("own stack snapshot captured:", True)


snapshot()
```

A real file descriptor is required; an in-memory `StringIO` is not a suitable replacement. Keep any registered output file open for the registration lifetime. If using a timed dump in an additional owned exercise, call `cancel_dump_traceback_later()` in cleanup before closing the file, and avoid the process-exiting option. Do not publish the raw dump. This demo only reports that the expected function was present.

## 9. Remote attachment: architecture and trust boundary

Remote debugging here means controlling a running target from outside its normal invocation. It can be cross-process on the same machine; it need not involve a network. Distinguish the OS process ID from a thread ID or a subinterpreter. The target may have multiple threads and interpreters; connecting to a PID does not mean all their states are consistently frozen or observable. A debugger session can have higher operational impact than a normal function-level inspection.

```text
operator in an authorized local lab
       |
       | selected compatible debugger + verified target identity
       v
OS access checks / debugger transport / runtime capability
       |
       v
owned disposable target process
       |
       +-- interpreter reaches supported observation/execution point
       +-- debugger session inspects selected synthetic state
       +-- session ends, target resumes or exits according to tool/mode
       +-- verify target status and clean up artifacts
```

The debugger and debuggee are separate roles, even if a debugger runs code inside the target. CPython 3.14's PEP 768 defines an external debugger mechanism coordinated with interpreter execution. At a suitable evaluation point the interpreter can execute debugger setup code. This avoids some hazards of arbitrary interruption in the middle of interpreter internals but does not make debugger activity side-effect-free. A target blocked in a system call or waiting for I/O may not reach the necessary point promptly. Do not send signals to force responsiveness in this lesson. No implementation of a memory-writing injector, raw process-memory inspection, or security-control bypass is part of the learning scope.

`sys.remote_exec(pid, script)` is the related 3.14 API for scheduling execution of a script in another compatible CPython process. It is asynchronous, and successful return alone does not show that execution took place. It requires compatibility and access; it is not a general remote shell or an inspection-only operation. This lesson does not call it. Use the supported debugger interface only in the optional owned-process exercise below.

### 9.1 Availability matrix

| Feature | CPython 3.13 baseline | CPython 3.14 and later | Verification requirement |
|---|---|---|---|
| `pdb.post_mortem(traceback)` | Available | Available | Local synthetic failure |
| `pdb.post_mortem(exception)` + `exceptions` | Added in 3.13 | Available in documented releases | Check actual release and chain navigation |
| `python -m pdb -p PID` | Not documented/supported by stock CLI | Introduced in 3.14 | CLI help, compatible target, enabled build and OS permission |
| `sys.remote_exec` | No public API | Introduced in 3.14; Unix/Windows availability documented | API presence does not prove target support |
| External protocol / native backend | Tool-dependent | Tool/build/OS-dependent | Consult exact tool and interpreter release |
| Network debugger (e.g. debugpy) | Separate installation | Separate installation | Version/tool compatibility, access isolation, transport and consent |

For CPython's 3.14 `sys.remote_exec`, the documented compatibility requirement is matching major/minor interpreter versions, with exact version matching if either interpreter is a prerelease. For the exercise use the same exact executable/build on both sides, a stricter educational rule. Remote support may be disabled by build configuration (`--without-remote-debug`), startup flag (`-X disable_remote_debug`) or the relevant startup environment setting (`PYTHON_DISABLE_REMOTE_DEBUG=1`) where documented. Respect such a configuration. Do not try to enable a feature that the host owner disabled. Check future-release documentation rather than generalizing all 3.14 behavior to later versions.

### D07 — inspect CLI capability without attaching

<!-- demo:D07 -->
```python
import subprocess
import sys


if not sys.executable:
    raise SystemExit("no executable available for the local probe")
result = subprocess.run(
    [sys.executable, "-I", "-S", "-B", "-m", "pdb", "-h"],
    capture_output=True,
    text=True,
    timeout=5,
    check=True,
)
cli_pid_option = "--pid" in result.stdout
print("version:", sys.version_info[:3])
print("pid option advertised:", cli_pid_option)
print("remote_exec present:", callable(getattr(sys, "remote_exec", None)))
if sys.implementation.name == "cpython" and sys.version_info[:2] == (3, 13):
    assert not cli_pid_option
    assert not callable(getattr(sys, "remote_exec", None))
```

This is a feature advertisement probe, not a permission or target compatibility probe. It never sends a PID or touches a target. A vendor-modified interpreter may differ from stock CPython; record any such difference and consult its release documentation. Do not use private 3.13 modules or undocumented native injection as a substitute for a missing feature.

## 10. Permissions, platform differences and communication channels

Successful attachment requires authorization *and* technical access. Authorization from the owner is a policy decision; OS permissions are a technical enforcement mechanism. Possession of privileges does not grant authorization. A PID can be reused between launch and connection. Keep a direct association with the child you started and recheck that it is still the same running process. Never use a PID copied from a process listing of unrelated software.

| Environment | Relevant restriction | Laboratory decision if blocked |
|---|---|---|
| Linux | Ownership, ptrace rules, parent/child relationships, Yama, security modules, namespaces, container capability policy | Record denial; do not change sysctl, container capabilities or identity |
| macOS | OS task-access checks, code signing, entitlement and security policy | Use the local post-mortem alternative rather than changing system protections |
| Windows | Process-handle access rights, account/security boundaries and debugger privileges | Do not elevate; record blocked if current permissions are insufficient |
| Embedded/minimal build | Disabled/absent remote support, no usable executable, unsupported tool backend | Record unsupported build |
| Separate host | Authentication, encryption, routing, access policy, data jurisdiction | Outside this exercise; no external listener or host attachment |

An OS permission failure can happen even for your own process. Do not interpret it as a debugger bug automatically. Consult the authorized environment's documentation, but do not relax hardening. The same safety decision applies if a debugger would need an unreviewed extension, a native backend, or a build that you cannot verify.

### 10.1 Tool categories

| Tool | Interface | Use / limit |
|---|---|---|
| `pdb` | Terminal and source-level Python debugger | Required local lesson; 3.14+ PID mode is optional |
| debugpy + IDE Debug Adapter Protocol client | Debug adapter protocol, often over a local TCP channel | Useful for interactive IDE workflows; a separate package and potentially powerful code execution interface |
| Native debuggers (GDB/LLDB, platform-specific tooling) | Native process and stack inspection | Specialist escalation for native crashes; not used in this course lab |
| `faulthandler` | Diagnostic stack output | Limited observational alternative; no arbitrary local expression interface |

A debugpy client can attach to a debug server explicitly launched with an owned script. Its `--listen` mode and PID-based attachment are different capabilities. The command-line reference documents local loopback address selection and `--wait-for-client`. The latter intentionally pauses user-code startup and therefore requires a bounded supervisor. A listening debug server can expose code execution to anyone who can connect; loopback alone is not authentication. Only consider it on an isolated local environment where access to that socket is restricted, use vetted dependencies and shut the server down after use. Do not bind to all interfaces, publish ports, or connect to an external machine for this lesson. Organizationally approved authenticated tunnels may be relevant to professional workflows, but configuration of network attachment is deferred; no debugpy listener is needed or started by the required exercises. Review the official tool's [command-line documentation](https://github.com/microsoft/debugpy/wiki/Command-Line-Reference) for capability and version checks, not for instructions to weaken permissions.

## 11. Optional D08 — owned target and debugger lifecycle

This exercise has two distinct activities. Running the target alone is a required safe demonstration. Actual attachment is optional and **unverified unless executed on a permitted matching CPython 3.14+ environment**. On 3.13, record that attachment is unavailable and complete the local post-mortem lab instead.

Save as `d08.py`. The script prints only its own PID, a synthetic counter and completion marker. A monotonic deadline bounds ordinary execution time. Because a debugger may stop the target before the deadline is checked, also arrange an external deadline and remain at the terminal. There are no sockets, files, credentials, services or other targets.

<!-- demo:D08 -->
```python
import argparse
import os
import time


def run_target(seconds):
    if type(seconds) is not int or not 1 <= seconds <= 120:
        raise ValueError("seconds must be an integer in 1..120")
    deadline = time.monotonic() + seconds
    count = 0
    print("owned target pid:", os.getpid(), flush=True)
    while time.monotonic() < deadline:
        count += 1
        time.sleep(0.05)
    print("target completed; counter positive:", count > 0, flush=True)


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--seconds", type=int, default=1)
    args = parser.parse_args()
    if not 1 <= args.seconds <= 120:
        parser.error("seconds must be in 1..120")
    run_target(args.seconds)
```

Run `python d08.py` first. It should end by itself under ordinary execution. Record the completion marker, not the PID in a shared report. Test rejection of `--seconds 0` and `--seconds 121`. A positive counter is not an exact timing assertion.

### 11.1 D08B — an external deadline for the owned target

Save this script as `d08b.py` alongside `d08.py`. It runs only the fixed sibling fixture using the selected interpreter and supervises that child. No PID supplied by the user is accepted. Its timeout covers a target that stops checking its own deadline; `subprocess.run` kills and waits for its own child on expiration. It does not supervise the separate debugger terminal. If the parent supervisor itself is interrupted, check child status using the original owned session and close the debugger; do not use an unrelated PID. For a fully managed environment, use an approved job supervisor with explicit process-lifecycle ownership.

<!-- demo:D08B -->
```python
import argparse
from pathlib import Path
import subprocess
import sys


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--seconds", type=int, default=1)
    args = parser.parse_args()
    if not 1 <= args.seconds <= 120:
        parser.error("seconds must be in 1..120")
    target = Path(__file__).with_name("d08.py")
    try:
        subprocess.run(
            [sys.executable, "-I", "-S", "-B", str(target),
             "--seconds", str(args.seconds)],
            timeout=args.seconds + 15,
            check=True,
        )
    except subprocess.TimeoutExpired:
        print("owned child exceeded deadline and was terminated")
        return 2
    except subprocess.CalledProcessError:
        print("owned child exited unsuccessfully")
        return 1
    print("owned child exited successfully")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run `python d08b.py` once to verify the normal lifecycle before considering the optional procedure. The supervisor's timeout starts after the child launch operation; process creation itself may not be interruptible. In the optional sixty-second run, it gives the child a 75-second execution budget, not an SLA or a guarantee about debugger shutdown.

### 11.2 Conditional optional attachment procedure

Only if all prerequisites are satisfied: select the matching Python 3.14+ executable, check its `pdb -h` output and documentation, ensure attachment is enabled by the host owner, and confirm current account permissions without privilege changes. In a clean isolated local terminal start **only your own** `d08b.py --seconds 60` using that executable; this launches the fixed `d08.py` child and enforces an external deadline. Verify the target identity and that its terminal still shows the live session. In a second terminal on that same isolated host use the matching executable with the documented CLI:

```text
python -m pdb -p <PID printed by your still-running d08.py instance>
```

The angle-bracket text is a placeholder, not a literal argument. Do not run it with a guessed, reused or unrelated PID. If the target exits, abandon the session; never retry against that old PID. If the debugger refuses or the host policy is uncertain, stop. If it reaches a prompt, use `where` and inspect at most the known synthetic `count` in the correct frame, without modifying anything. The current frame may be in another routine; select only the known frame. Use the debugger's documented resume/end-session action (`continue` for this live run with no breakpoints) and verify the target's completion marker and exit. `continue` means resume, not a universal guarantee of complete detach for all debugger backends. Do not use `quit` as a generic detach command; it can abort the debuggee. For a stalled session terminate only the disposable target you own via the original launch supervisor/terminal, confirm termination, then close the debugger session. Use no force against other processes. Record if the target was interrupted rather than claiming graceful completion. A timeout is a valid result, not a reason to bypass controls.

### 11.3 Session checklist

Before: authorization, target identity, scope, same interpreter, permissions, no secrets, known interruption budget, bounded supervisor, cleanup procedure. During: observe the smallest known state, note whether the target is paused, do not evaluate arbitrary expressions, do not retain transcripts containing raw frames. After: verify the actual target exit/resumption and debugger process closure; remove disposable files; ensure no debug endpoint or background helper remains; record result, duration and whether state was modified. If an optional test is blocked, record the exact gate that failed and do not report success.

## 12. Performance, resource usage and observer effects

Debugging adds work: tracing/monitoring callbacks, frame materialization, expression evaluation, formatting and storage can consume CPU and memory. More importantly, stopping a thread or event loop can interrupt progress for dependent work. A native library may be running outside the GIL, and other threads may continue changing data while one frame is inspected. A debugger stop is not automatically a consistent snapshot of every thread. An observed value is evidence at the point and frame observed, not a complete timeline.

For a simplified serial workload with arrival rate 40 requests/s and a two-second global pause, about 80 requests would arrive during the pause if the arrival rate stays constant. If the recovered service processes 60 requests/s while arrivals continue at 40/s, the idealized extra backlog drains at 20/s, taking another four seconds. This model ignores queue limits, retries, service variability and timeouts; actual impact can be worse or different. If capacity is no greater than the arrival rate, the backlog cannot drain under this simple model. This is an illustration, not a measurement of a Python debugger or production service.

A stack-summary algorithm visiting `d` frames costs O(d) time and O(d) retained summary space; formatting each arbitrary object can cost additional unbounded work. A bounded scan of at most `k` traceback entries costs O(min(d, k)) for traversal and stores at most `k` entries (plus any fixed metadata). The underlying exception can already retain a much larger graph; bounding the projection does not bound original exception memory. If a diagnostic captures only the first `k` nodes, it must report truncation; it cannot claim to have located the innermost error. Full traceback formatting and source lookup have additional costs. Measure actual overhead separately with representative bounded fixtures and without interactive stops. Reuse Module 21 benchmarking; 27.10 will teach event-level instrumentation.

## 13. Systematic debugging workflow

1. **Define the contract.** What input is valid? What output/error is expected? Is the failure a crash, wrong result, hang or resource issue?
2. **Preserve the reproduction.** Write the smallest synthetic input reproducing it, pin the interpreter and dependency versions, and confirm that the same revision fails without a debugger.
3. **Collect minimum evidence.** Capture error class, fixed operation IDs and relevant safe context. Keep local tracebacks only as long as needed. Decide whether a failure frame, chain or task state is useful.
4. **Form a causal hypothesis.** Example: division fails because a zero count is accepted at the validation boundary. Do not infer causation simply because a variable is zero; define what zero should mean.
5. **Discriminate between hypotheses.** Test positive and zero counts, invalid types, and the caller's conversion path. Inspect only needed frames. Use `where`, `up` and one primitive local to check the data flow.
6. **Design the correction.** Fix the boundary, not the symptom. Preserve the external error contract and reject malformed input with a controlled domain error. Do not catch every exception or substitute invented defaults.
7. **Verify independently.** Re-run the failing case, successful cases, edge cases, original tests and a no-debugger execution. Ensure no breakpoints, retained diagnostic references or listeners remain.
8. **Record a narrow conclusion.** Include observations, tests, uncertainties, version/host restrictions, cleanup and a prevention mechanism. Distinguish author tests from learner evidence.

Troubleshooting examples:

| Observation | Next check | Avoid |
|---|---|---|
| `pdb.post_mortem()` raises `ValueError` | Is there an active handler or usable traceback? | Inventing a traceback from an error message |
| Selected frame has no desired variable | Navigate to the known caller/callee; check bindings | Dumping all locals |
| Exception appears to originate in wrapper | Inspect explicit cause and its traceback | Treating wrapper location as the root cause |
| `pdb -p` rejected | Check the selected interpreter's help and release | Installing an arbitrary native injector |
| Attach waits | Target may be blocked, unsupported, or not authorized | Forcing signals or relaxing permissions |
| Task exception not visible in parent | Await owned task or retrieve its Future result | Assuming no error because no log appeared |
| Debug session changes timing | Compare behavior without debugger; use targeted evidence | Declaring a race fixed because it disappears |
| Memory increases after logging failures | Check retained exceptions/futures/frames and bounded storage | Repeated GC calls as the sole correction |

## 14. Guided laboratory — parser failure, regression and redacted evidence

### 14.1 Scenario and acceptance contract

A synthetic inference preprocessing pipeline receives a pair `(total, count)` of decimal integer strings separated by a comma. It should return an integer floor average for `total` in `0..10000` and `count` in `1..100`. The count must be strictly positive. Limit the entire input to 32 characters; use ASCII digits only. Empty fields, additional fields, negative strings, whitespace, non-ASCII digits, non-string inputs and values outside the permitted range are invalid. Leading zeros are allowed. Reject invalid records using `RecordError` with one of a small set of fixed codes. Unexpected programming errors must propagate. No raw input is allowed in report output.

First reproduce the legacy defect, then inspect the known synthetic variable in the failure frame, write a test expecting a domain error, and implement the correction. Use only the provided fixture or your own equivalent synthetic strings. Keep the debugging path outside normal runtime logic.

### 14.2 Reproduce before correcting (D01–D02 transfer)

Legacy design: `total, count = map(int, record.split(',')); return total // count`. With `"12,0"` the division fails. Predict how `"12,-2"` and `"12,101"` behave. The old implementation has not enforced the domain, and `int` alone accepts forms such as whitespace and non-ASCII digits. Do not repair by catching `ZeroDivisionError` and returning zero. The external failure contract requires a validation error; zero is a valid *total* but not a valid count.

Create a local reproducer using that legacy expression in a named function, call it with `"12,0"`, and catch the error at the outer lab boundary as in D02. Use `where`, then `p count` in the known failure frame (make sure `count` is bound before the division). Quit and write the regression test first. If using the optional attach lesson, keep that target separate; no attachment is necessary to diagnose this reproducible parser failure.

### 14.3 Implement the validated parser and bounded report

Save as `parser_lab.py`. This is a guided reference, not a production service or a general-purpose exception sanitizer. The fixed labels are mapped from trusted function code objects, not dynamic filenames or arbitrary local data. The report deliberately does not format arbitrary exceptions with `str()` or `repr()` and does not traverse exception chains; the independent exercise extends chain support under a bounded policy. It is scoped to the owned parser and known error codes, not hostile Python objects.

<!-- lab:parser_lab.py -->
```python
import json


ERROR_CODES = frozenset({"TYPE", "SIZE", "FORMAT", "TOTAL_RANGE", "COUNT_RANGE"})


class RecordError(ValueError):
    def __init__(self, code):
        # The parser calls this only with trusted fixed strings.
        if type(code) is not str or code not in ERROR_CODES:
            raise ValueError("unknown record error code")
        super().__init__(code)
        self.code = code


def parse_record(record):
    if type(record) is not str:
        raise RecordError("TYPE")
    if not 1 <= len(record) <= 32:
        raise RecordError("SIZE")
    fields = record.split(",")
    if len(fields) != 2 or any(
        not value or not value.isascii() or not value.isdecimal()
        for value in fields
    ):
        raise RecordError("FORMAT")
    total, count = map(int, fields)
    if not 0 <= total <= 10_000:
        raise RecordError("TOTAL_RANGE")
    if not 1 <= count <= 100:
        raise RecordError("COUNT_RANGE")
    return total, count


def average(record):
    total, count = parse_record(record)
    return total // count


def safe_report(exc):
    # Scope: trusted application exceptions only; no arbitrary message formatting.
    # Ordinary attribute access is not a sandbox for hostile subclasses.
    code = "UNKNOWN"
    if type(exc) is RecordError:
        candidate = exc.code
        if type(candidate) is str and candidate in ERROR_CODES:
            code = candidate
    operations = []
    known = ((parse_record.__code__, "parse"), (average.__code__, "average"))
    node = exc.__traceback__
    scanned = 0
    try:
        while node is not None and scanned < 16:
            for trusted_code, label in known:
                if node.tb_frame.f_code is trusted_code:
                    operations.append(label)
                    break
            scanned += 1
            node = node.tb_next
        return {
            "schema": 1,
            "code": code,
            "operations": operations,
            "truncated": node is not None,
        }
    finally:
        del node


def run_record(record):
    try:
        return {"ok": True, "value": average(record)}
    except RecordError as exc:
        return {"ok": False, "error": safe_report(exc)}


if __name__ == "__main__":
    for record in ("12,3", "12,0", "SYNTHETIC_SECRET,1"):
        print(json.dumps(run_record(record), sort_keys=True))
```

Walkthrough: validation limits string size before splitting or conversion, ensures exactly two digit fields, checks the numeric domain and uses integer floor division. The exception handler catches the specified domain error only; it does not convert unrelated implementation faults into an apparent success. `safe_report` projects the known operations encountered in the first 16 traceback entries; it does not promise the final frame is included if the scan truncates. The report contains only bounded strings, integers, booleans and a bounded list. The caller is responsible for using this projection only on trusted exceptions from the controlled application; Python code within the process is not a hostile-object sandbox. On the success path, `run_record` returns the legitimate transformed value, not the original record. That value is still application data, not automatically safe to export; only export it in this synthetic exercise or under a separately approved data policy.

### 14.4 Automated tests

Save as `test_parser_lab.py` next to the lab implementation. Run `python -m unittest -v test_parser_lab` in the clean lab directory. Use the interpreter under test; `-B` can avoid cache files. No mocks replace the parser or arithmetic.

<!-- lab:test_parser_lab.py -->
```python
import json
import unittest
from unittest.mock import patch

import parser_lab as lab


class ParserTests(unittest.TestCase):
    def test_success_and_boundaries(self):
        for text, expected in [("12,3", 4), ("7,2", 3), ("0,1", 0),
                               ("10000,100", 100), ("0007,02", 3)]:
            with self.subTest(text=text):
                self.assertEqual(lab.run_record(text), {"ok": True, "value": expected})

    def test_zero_count_regression(self):
        with self.assertRaises(lab.RecordError) as caught:
            lab.average("12,0")
        self.assertEqual(caught.exception.code, "COUNT_RANGE")
        self.assertEqual(lab.run_record("12,0")["error"]["code"], "COUNT_RANGE")

    def test_invalid_input(self):
        cases = [(None, "TYPE"), (True, "TYPE"), ("", "SIZE"),
                 ("1" * 33, "SIZE"), ("1,2,3", "FORMAT"), ("1,", "FORMAT"),
                 ("1,-1", "FORMAT"), ("1, 2", "FORMAT"), ("١,2", "FORMAT"),
                 ("10001,1", "TOTAL_RANGE"), ("1,101", "COUNT_RANGE")]
        for text, code in cases:
            with self.subTest(code=code, text=text):
                result = lab.run_record(text)
                self.assertFalse(result["ok"])
                self.assertEqual(result["error"]["code"], code)

    def test_report_shape_and_privacy(self):
        marker = "SYNTHETIC_SECRET"
        result = lab.run_record(marker + ",1")
        self.assertEqual(result, {"ok": False, "error": {
            "schema": 1, "code": "FORMAT", "operations": ["average", "parse"],
            "truncated": False,
        }})
        self.assertNotIn(marker, json.dumps(result))

    def test_unknown_exception_not_formatted(self):
        class UnsafeMessage(Exception):
            def __str__(self):
                raise AssertionError("must not format")
        try:
            raise UnsafeMessage("SYNTHETIC_SECRET")
        except UnsafeMessage as exc:
            report = lab.safe_report(exc)
        self.assertEqual(report["code"], "UNKNOWN")
        self.assertNotIn("SYNTHETIC_SECRET", json.dumps(report))

    def test_scan_bound(self):
        def nested(depth):
            if depth == 0:
                lab.average("12,0")
            else:
                nested(depth - 1)
        try:
            nested(20)
        except lab.RecordError as exc:
            report = lab.safe_report(exc)
        self.assertTrue(report["truncated"])
        self.assertEqual(report["operations"], [])
        self.assertEqual(report["code"], "COUNT_RANGE")

    def test_unexpected_error_propagates(self):
        # Deliberate fault injection at a dependency boundary, not a substitute
        # for the real parser tests above.
        with patch.object(lab, "average", side_effect=RuntimeError("fixture fault")):
            with self.assertRaises(RuntimeError):
                lab.run_record("12,3")


if __name__ == "__main__":
    unittest.main()
```

Test design: the zero count regression directly asserts the intended error code, not simply that something raises. The success cases include a nonintegral quotient to distinguish floor division from floating division. The privacy test compares the complete schema and checks a synthetic marker. The unknown exception test checks that formatting is not performed. The truncation test deliberately exceeds the bounded scan and expects no parser labels because the prefix of the traceback consists of nested callers. The fault-injection test verifies the outer exception policy; the other tests execute the actual implementation. Assertions belong in tests, not as the application's input validation.

### 14.5 Mutation and independent verification

In a disposable copy only, change `if not 1 <= count <= 100` to `if not 0 <= count <= 100`. Predict which tests fail and why. Run the suite; the zero count case must fail with the wrong behavior. Restore the original, run the full suite again, and compare the source diff. Do not weaken tests or broaden the handler to make the mutation pass. Add an independent holdout such as a 32-character valid record padded with leading zeros versus the same record extended to 33 characters. Compute the expected result yourself. Record the test command, result, mutation and restoration.

Acceptance: all ordinary tests pass; deliberate defect detected; restored source passes; holdout justified; output includes no raw record or raw exception; report truncation honest; source-code fix explained without debugger; no debugger or background process remains. Keep learner evidence separate from the code and from the author's examples.

## 15. Independent programming exercises (no AI)

### A — Chained failure investigation (foundation)

Build three small functions: a parser, a transformation and an outer service boundary. Use a synthetic malformed numeric field that raises a known exception; translate it using `raise ... from ...`. Before running, draw both traceback paths and predict the outer/inner locations. Inspect the exception-object post-mortem in a clean process on 3.13+, or the cause traceback separately on older versions. Correct the validation boundary and add three success/invalid tests. Deliver a metadata-only report. Acceptance: explain why the translation frame is not the original defect, verify the original cause and preserve the intended public contract. No generic `except Exception: return None`.

### B — Safe bounded chain reporter (intermediate)

Extend the lab concept to project at most four exception nodes and at most eight traceback entries per node. Use only fixed code mappings and finite schema values. Distinguish explicit cause, implicit context, suppressed context, no traceback, unknown exception and truncation. Handle a repeated exception object without an infinite traversal (track identity locally, discard references afterward). Do not format arbitrary exception text or source. Use only controlled exception objects. Include tests for a two-level cause, suppression, a missing traceback, a repeated node and a long chain. Explain why exception groups require a tree-aware policy and are not silently flattened by your chain reporter. Acceptance: bounded time/space, no marker disclosure, no false claim of full coverage after truncation. Provide your own code and a mutation that would leak the synthetic marker; show tests detect it.

### C — Async task failure and cleanup (advanced)

Create two owned tasks using events: one reports a controlled error and the other waits for release or cancellation. Use TaskGroup or explicit task ownership with deadlines. Record a bounded safe operation ID for the error and show cleanup of the second task in a `finally`. Do not leave unhandled task exceptions. Test success, failure and timeout/cancellation. Explain the difference between task cancellation and thread termination. Acceptance: all tasks settled at exit, no arbitrary local dump, no sleep-based assumption about readiness, no claim that one task stack represents the whole event loop.

### D — Runtime-debugging decision record (specialist)

Prepare an ADR comparing local post-mortem, bounded stack snapshot, optional 3.14 PID attachment and an IDE debugger for a synthetic data processing stall. State the observed environment and permission/capability checks. Include target identity validation, interruption and cleanup policy, no-network rule, no-privilege-change rule, evidence schema and rollback to local reproduction. If a suitable authorized 3.14+ environment is present, perform only the D08 optional owned-target exercise and report actual outcomes. Otherwise document an explicit blocked row and demonstrate local alternatives. Acceptance: distinguish availability from authorization and success, never claim actual attach based on help output, and provide an independently reasoned tool selection. Do not build an injector or attach to another person's process.

## 16. Industry transfer and architectural decisions

| Discipline | Practical application | Preferred evidence / constraint |
|---|---|---|
| Software/backend engineering | API request validation error | Replay sanitized fixture, domain error regression; avoid raw headers or request bodies |
| Data engineering | Batch schema mismatch | Record partition/operation identifiers approved for sharing; verify malformed-record policy |
| ML engineering | Feature transform or inference preprocessor error | Reproduce with synthetic tensors/scalars; inspect shape/type metadata, not training data |
| MLOps | Worker initialization failure across environments | Runtime matrix, exact image/version, bounded startup trace; no debug access to deployed workers in this lesson |
| Generative AI and agents | Tool argument parsing or orchestration timeout | Fixed tool ID, synthetic arguments, task cancellation test; never expose prompts, keys or hidden tool credentials |
| AI infrastructure | Suspected native extension stall or memory retention | Controlled reproducer, profiler/stack evidence, escalation to approved specialist; do not infer root cause from one stack |
| DevOps/SRE | Incident handoff | Sanitized evidence, causal hypothesis, rollback and regression result; access-control policy owned by operations/security |

The appropriate engineering decision often removes the need for a debugger: a clear input contract, explicit failure taxonomy, deterministic test fixture, safe correlation identifier and bounded diagnostic report give repeatable evidence with less operational impact. Use advanced attachment only when information is unavailable through safer methods and explicitly authorized. Debugger sessions are not a production observability architecture. Tool lifecycle, audit, access controls, operational policy and deployment design extend beyond this module.

## 17. Assessment and AI-assisted coding verification

Answer these closed-notes questions before executing any example again. Explain the reason, not merely the API name.

1. What state survives a caught exception, and what cannot be retrieved from an exited process with ordinary post-mortem debugging?
2. Why can `tb_lineno` differ from `frame.f_lineno`?
3. Draw a traceback chain and an explicit exception cause chain for D02.
4. What is the difference between `pdb.post_mortem(tb)`, `pdb.post_mortem(exc)` and `pdb.pm()`? Which version added exception-object support?
5. Why is a debugger's `p` command not necessarily read-only?
6. What does `up` change? Why does it not rewind execution?
7. Why can `capture_locals=False` still produce a sensitive report?
8. Explain why retaining a traceback can retain a large payload after its function returns.
9. What distinguishes a pending asyncio task frame from the complete logical await chain?
10. Why does `Future.result(timeout=...)` not kill a worker?
11. What can a stack snapshot establish, and what additional evidence is needed to establish a deadlock?
12. Explain the difference between a PID attach and a debug server/client connection.
13. What changes in CPython 3.14, and why is command availability not proof of attachment success?
14. Why can an owned process still be inaccessible to a debugger? What is the correct course of action?
15. Explain the effect of a debugger stop on a lock holder or event loop.
16. Why must `quit` and `continue` be distinguished from a guaranteed detach procedure?
17. Derive the idealized backlog and drain calculation in §12; state assumptions.
18. In the parser lab, which boundary owns the zero-count rule? Why must a mutation test fail before restoration?

Self-check cues (read after attempting): retained frames are not replay; exception history and active execution differ; chain and traceback are different graphs; explicit 3.13/3.14 version boundaries; expression evaluation and source can expose data; future ownership and deadlines differ from forced termination; permission failure is not authorization to weaken protection; correction belongs in source with behavioral tests. Reattempt any question you cannot defend with an example.

**AI-assisted verification:** before accepting generated code, independently trace the error flow, identify every frame/reference retained, verify the debugger command on the actual interpreter's help/docs, and check that test expectations derive from the contract. Reject AI advice that dumps all locals, runs user-supplied expressions, attaches to an arbitrary PID, changes OS security controls, exposes a debug port, suppresses failures, or calls `quit` a harmless universal detach. Keep holdout tests independent of the implementation. Verify that a changed boundary condition causes a real failure and that restoration succeeds. Complete Exercise A and at least one advanced exercise without AI; then explain a correction without relying on generated notes.

## 18. Completion evidence and mastery gate

Use the stage's completion-evidence template if available. Otherwise keep a provisional local record with the following fields; it is not a replacement for approved governance.

| Evidence item | Learner record |
|---|---|
| Runtime implementation, patch/build, OS/arch and run flags | |
| D01–D08, D02B and D08B actual commands, outcomes and bounded transcripts | |
| D02 navigation and cause identification, without raw paths/locals in shared copy | |
| D03 retention before/after observation | |
| D04–D06 task/worker/snapshot outcome and cleanup | |
| D07 capability observation | |
| Optional attach status: passed / blocked / not run, exact reason and cleanup | |
| Lab original failure, regression, test results, mutation and restoration | |
| Independent exercise evidence, holdout test and defence | |
| Remaining uncertainties, remediation and retest | |

Suggested lesson-specific rubric (provisional): score each criterion 0 = cannot explain/execute, 1 = with help, 2 = independent and verified. Criteria: failure taxonomy; traceback/chain reasoning; local debugger operation; resource retention; task/worker investigation; capability and permission reasoning; report privacy; regression and mutation verification; cleanup; independent defence. Require 2 for each core criterion. For optional attachment, require a correct capability/authorization decision and either actual evidence or an honest blocked record; do not demand bypassing permissions to reach a score. An unavailable mandatory core exercise remains blocked. A security, privacy or evidence-integrity violation overrides numerical scores. Learner status starts unassessed; reading this file alone is not completion.

**Handoff:** 27.10 — `10-sys-monitoring-and-tracing-hooks.md` develops targeted execution events and safe instrumentation. Carry forward your bounded failure reproduction, safe metadata policy, cleanup practice, and understanding of observer effects to the module's bytecode/runtime profiling project. Do not begin event-hook implementation until you can independently explain the distinction between post-mortem evidence and live execution.
