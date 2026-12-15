# Asyncio, event loops, coroutines, tasks and futures

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Subcategory:** `SC04-Asyncio-Coroutines-and-Structured-Concurrency/`  
**Topic:** 19.07 · Scheduled position 09/37 (09/21 in Module 19)  
**Baseline:** CPython 3.13; version notes for 3.14.  
**Study budget:** 4–6 hours, including independent practice; adjust after the readiness check.

## 1. Purpose and learning outcomes

Imagine a retrieval service that needs two independent document metadata results. The first request spends most of its time waiting for a remote response; the second could already be in flight. Sequential waiting makes the elapsed time approximately the sum of both waits. An asynchronous coordinator can instead arrange both operations, suspend its own execution while their results are unavailable, and let its event loop make progress on other ready operations. No extra Python thread is required merely to represent each outstanding request. This lesson explains the machinery behind that design, without requiring a real network connection or paid service.

Asyncio is Python's standard-library framework for asynchronous I/O and cooperative concurrency. It supplies the event loop, task scheduling, future-based communication and libraries for asynchronous operations. The language features `async def` and `await` describe coroutine behaviour; asyncio is one runtime that drives them. They are not synonyms. The goal is not to decorate functions with `async`, but to understand exactly which execution object owns work, where control is returned, how a result arrives, and who observes failure.

After completing this lesson you should be able to:

- Distinguish coroutine functions, coroutine objects, awaitables, tasks and both kinds of futures.
- Explain creation, readiness, execution, suspension, resumption and terminal outcomes.
- Trace an event loop, including timers, callbacks and OS-supported I/O notifications.
- Build a script with one `asyncio.run()` boundary and separate reusable async functions.
- Predict whether sequential awaiting or explicit scheduling overlaps independent operations.
- Explain why an already-complete awaitable may not suspend its caller.
- Retrieve task results and exceptions, retain references, and verify owned-task cleanup.
- Reproduce an unawaited-coroutine warning safely and recognize a never-retrieved task exception.
- Compare equivalent sequential and concurrent workloads with monotonic timing, and identify limits of the measurement.
- Independently implement and defend a finite async orchestration design.

This is the first lesson in SC04. Later files own blocking-operation remedies (19.08), TaskGroup/deadlines/cancellation (19.09), exception groups (19.10), bounded streaming admission (19.11), async resource protocols (19.12), HTTP clients (19.13) and comprehensive lifecycle tests (19.15). This file introduces only the lifecycle concepts needed to use asyncio responsibly. Learn in this order: vocabulary → predict traces → execute → change one variable → test negative paths → independent design → mastery evidence.

## 2. Prerequisites and readiness assessment

Review 19.01 concurrency vocabulary, 19.02 workload selection, 19.14 GIL distinctions, 19.03 executor futures, and 19.05–06 shared state and bounded work. C03 owns functions, generators and object semantics; C05 owns exception handling and testing. OS scheduling and I/O foundations belong to Computer Fundamentals. You do not need an HTTP library or prior async experience. Do not reimplement a scheduler to learn this file.

| Readiness question | Expected explanation |
|---|---|
| Does concurrency require simultaneous CPU execution? | No; lifetimes may overlap through waiting and scheduling. |
| What does calling a normal function do? | It enters its body synchronously and returns a value or raises. |
| What is a generator's suspended state? | Its execution context survives between resumptions; this is a useful analogy, not an assertion that native coroutines are ordinary generators. |
| How does a worker exception reach an executor caller? | It is stored in the future and observed through a result or exception operation. |
| Why is an event a better correctness test than a guessed delay? | It establishes a causal dependency instead of relying on scheduling speed. |
| What is a monotonic clock? | A clock suitable for durations that does not move backwards due to wall-clock corrections. |

If any answer is unclear, revisit the owning lesson and create a small independent example before continuing. These answers are readiness guidance, not evidence that the learner has passed.

## 3. Asynchronous execution from first principles

### 3.1 Waiting versus doing work

A synchronous call normally returns only after its work or wait finishes. A blocking operation prevents its calling thread from continuing during the wait. An asynchronous operation is represented separately from its eventual completion; a caller may suspend or arrange notification and do other work. These concepts are related but distinct: a synchronous function can return quickly, and an async function can block its thread. For example, placing a long pure-Python loop inside `async def` does not make it cooperative. The loop will continue executing until it finishes or reaches a suspension point. Do not call a synchronous network client directly in a coroutine just because the surrounding function is asynchronous. File 19.08 owns measurement and offloading remedies.

A single ordinary asyncio event loop executes its Python callbacks and tasks on its own OS thread. It is possible to run other threads or processes elsewhere, but this does not make two Python task bodies on the same loop execute simultaneously. The OS may schedule that thread on different cores over time. It can also preempt the entire thread. Neither OS preemption nor free-threaded CPython changes the basic cooperative scheduling contract of one loop. Distinguish concurrency of outstanding operations from parallelism of actual instructions.

### 3.2 Sequential and concurrent timelines

```text
Illustrative time (ms)   0          20         40
Sequential              [ A waits  ] [ B waits  ] finish
Concurrent              [ A waits  ] finish A
                        [ B waits  ] finish B
```

This picture assumes independent operations of equal duration, negligible scheduling cost and no capacity bottleneck. It is not a measured result. A dependency changes the graph: if B requires A's output, B cannot begin that dependent work early. Scheduling B merely to wait for A adds machinery without shortening the critical path. In an API system, the endpoint may serialize requests, enforce a rate limit, or share a connection pool; overlapping local tasks does not establish independent downstream service.

### 3.3 Choosing the model

| Workload | First design to consider | Reason / limitation |
|---|---|---|
| Small simple computation | Sequential function | Least coordination cost |
| Independent wait-heavy operations with async-compatible APIs | Asyncio | Many logical waits can share one loop thread |
| Existing blocking I/O library | Thread-based approach | Avoid blocking the loop; evaluate compatibility and limits in 19.08 |
| Coarse independent pure-Python CPU work | Process pool on conventional CPython | Potential parallel CPU execution, serialization and lifecycle costs |
| Dependent calls | Sequential awaits or explicit dependency graph | Correct ordering before optimization |

Do not use a separate event loop per request, create one task per unbounded stream, or move every function to async without a measured reason. A synchronous caller at a program boundary can invoke a single loop runner; an already-async caller should await a reusable coroutine. This separation helps testing and keeps the runtime owner explicit.

## 4. Coroutine functions, coroutine objects and awaitables

### 4.1 Definition and invocation

A coroutine function is declared with `async def` (without `yield` for this native coroutine example). Calling it evaluates the call arguments and creates a coroutine object, but does not enter the body. A coroutine object holds resumable execution state, including the local variables and instruction position once execution begins. Awaiting it or scheduling it through a compatible runtime drives that state. Calling the same function twice creates two distinct objects; a single native coroutine object cannot be awaited again after it finishes. If intentionally unused, close the newly created object before losing the reference; closing a running coroutine is not a general substitute for task cancellation.

An awaitable is an object that can be used in an `await` expression. Native coroutine objects, asyncio tasks and asyncio futures are examples; custom objects may implement the await protocol. An async generator, created by `async def` with `yield`, is an async iterator rather than an ordinary coroutine object; it belongs to 19.12. Use `inspect.iscoroutinefunction`, `inspect.iscoroutine` and `inspect.isawaitable` for diagnostic distinctions. Do not call `await` on ordinary integer results, a function object, or a raw executor future.

### 4.2 Object relationships

| Object | Created by | Execution responsibility | Result access / lifetime |
|---|---|---|---|
| Coroutine function | `async def` | Defines behaviour | Can be called repeatedly |
| Native coroutine object | Calling that function | Holds resumable computation | Await once or schedule once; close unused object |
| Asyncio Task | `asyncio.create_task(coro)` | Drives coroutine on running loop | Await repeatedly after completion, inspect `done()` / `result()` |
| Asyncio Future | `loop.create_future()` | Represents a later outcome; does not itself execute a coroutine | Await; producer settles; bound to a loop |
| Executor Future | `Executor.submit()` | Represents work owned by thread/process executor | Blocking `result(timeout=...)`; not directly awaitable |

A Task implements the asyncio Future interface, with task-specific scheduling and cancellation behaviour; users cannot manually call `set_result()` or `set_exception()` on a Task. A manually created asyncio Future can model notification from a callback, but high-level application functions should normally expose coroutine results rather than raw futures. The fact that both future families share method names does not imply that they share waiting semantics. `asyncio.wrap_future()` bridges an executor future to an asyncio future; it does not transform the underlying executor into a coroutine engine. Do not block the loop thread with a raw executor future's `result()`.

### 4.3 What `await` does internally

An await expression delegates to the awaited object's protocol. At a conceptual level, the coroutine resumes with the returned value or receives an exception. For a direct coroutine await, the same task drives the nested coroutine; it does not automatically create a new scheduled task. If the chain reaches an incomplete asyncio Future, the task suspends and arranges to be resumed when the future becomes ready. If everything completes immediately, the same task may keep running. Await is therefore a possible suspension point, not an unconditional context switch. In the baseline default task factory, creating a task schedules it to run on the loop; it does not run the body inline during creation. Eager task factories can change this, so the demonstration explicitly assumes the default factory. Do not depend on task-start order in a portable application unless the ordering is enforced.

```text
coroutine function --call--> coroutine object (not executing)
                                  |
                  direct await ---+--- create_task
                      |                    |
              existing Task             new Task
                      |                    |
                      +-- drives coroutine +
                                  |
                       await pending Future
                                  |
                    suspend; register wake-up
                                  |
                         result / exception
                                  |
                          resume or finish
```

The runtime stores the continuation rather than repeatedly polling a result from user code. A frame and its referenced objects may remain alive while suspended; large local values can therefore remain retained during a wait. This is not free memory and does not establish a leak. Full memory profiling belongs to Module 21.

## 5. Event-loop architecture and OS relationships

### 5.1 Scheduling model

Think of the loop as a dispatcher that maintains ready callbacks and time-based scheduled callbacks and interacts with I/O notification mechanisms. In CPython's conventional asyncio implementation, a loop iteration processes ready work, determines an appropriate I/O wait interval, obtains I/O events, promotes due timer callbacks and executes ready callbacks. Exact ordering and internal structures are implementation details; do not depend on private `_ready` or `_scheduled` lists. A loop need not spin continuously while nothing is ready. A task continuation is scheduled via callback machinery after the awaited dependency resolves. A callback runs until it returns; an executing coroutine runs until it returns, raises or genuinely suspends. This explains why one long-running callback delays unrelated ready tasks.

```text
                  +------------------------------+
                  | Event loop (one OS thread)    |
                  | ready callbacks / task steps  |
                  | scheduled timer callbacks    |
                  +---+----------------------+---+
                      | dispatch             ^ ready notification
                      v                      |
                task/callback ---------> awaited dependency
                  | done                (timer / I/O / future)
                  v                              ^
             result or exception                |
                                  OS readiness / completion
```

For network sockets on Unix, a selector may use epoll on Linux or kqueue on supported BSD/macOS systems. It monitors readiness: a descriptor can be readable without a complete application message. The transport or protocol must handle partial reads, writes and conditions such as EOF. On Windows the default ProactorEventLoop uses completion-based mechanisms (IOCP), rather than the same readiness API. These are conceptual relationships; this file does not require platform-specific syscalls. Ordinary disk files cannot generally be monitored via asyncio's add_reader/add_writer API; native async file support is not implied by the socket example. Timers such as `asyncio.sleep` are simulated waiting, not network operations and not proof of specific OS backend performance.

### 5.2 Lifecycle state diagram

```text
CREATED COROUTINE (no task yet)
         | create_task
         v
       READY <---------------------------+
         | dispatched                    | dependency resolved
         v                               |
       RUNNING ---- await incomplete --> SUSPENDED
         |   |
         |   +-- await completed --> continues RUNNING
         |
         +--> DONE: returned value / raised exception / cancelled
```

This is a logical teaching model, not a public enum of Task states. The public `done()` indicates a terminal outcome, including a cancelled or failed task; it does not mean success. `cancelled()` distinguishes terminal cancellation. Use names and a trace for diagnosis rather than private state. Coroutine inspection with `inspect.getcoroutinestate()` differs from task inspection.

### 5.3 Timing and callback APIs

Inside a coroutine, `asyncio.get_running_loop()` obtains the active loop in the current thread; outside it, the call raises `RuntimeError`. Prefer this API over manual loop creation or implicit policy-dependent lookup. `loop.time()` is a monotonic clock suitable for relative timestamps and loop deadlines; its absolute origin is not a calendar timestamp. `loop.call_soon(fn, *args)` schedules a regular callback for a later loop turn. It is not the same as calling `fn()` now and is not an API for directly scheduling an async function body. `loop.call_later(delay, fn, *args)` arranges a timer callback and returns a handle. Timer accuracy is subject to the clock and scheduler; use events to establish causal ordering. `asyncio.sleep(0)` explicitly yields control, but is not an ordering guarantee for arbitrary other tasks. The demonstrations use it only to observe a previously queued callback under the standard baseline loop.

Most asyncio objects are not thread-safe. A different thread should use `loop.call_soon_threadsafe()` to request a loop-thread callback and `asyncio.run_coroutine_threadsafe()` where an external thread genuinely needs to submit a coroutine to that running loop. The latter returns an executor-family future. Do not call its blocking result method from the target loop thread. Cross-thread submission and real executor offloading belong to the next lesson; do not test them by creating uncontrolled background work.

## 6. Task, future and application ownership

### 6.1 Task creation and result collection

`asyncio.create_task(coro, name=...)` requires a running loop and a coroutine object; its returned task is the handle for the scheduled computation. Keep a strong reference: the loop's tracking alone is not a reliable owner of background tasks. In a finite group, a list or local variables retain them until terminal outcomes are collected. Avoid starting a detached task whose failure no caller observes. A task's name helps correlate diagnostics but is not necessarily a unique ID unless you enforce it.

Sequential `await work(a); await work(b)` completes A before beginning B. Creating tasks for A and B before awaiting either allows their lifetimes to overlap, even if results are subsequently awaited in input order. `asyncio.gather(*tasks)` waits for multiple awaitables and returns results in input order, not completion order. Passing coroutine objects to gather also schedules them as tasks. For explicit ownership in this lesson we create and retain the tasks ourselves. With default `return_exceptions=False`, an ordinary child exception is propagated to the waiter without automatically cancelling other children; the owner must settle their lifetime. `return_exceptions=True` collects exceptions as outcomes, not as successful values. The guided finite coordinator uses this only to retrieve terminal states during cleanup. Structured concurrency is the preferred tool for more complex fail-together groups and is covered in 19.09.

### 6.2 Future settlement and error semantics

| Method | Asyncio Future / Task contract | Executor Future difference |
|---|---|---|
| `done()` | True after result, failure or terminal cancellation | Similar terminal-state inspection |
| `result()` | Pending raises `InvalidStateError`; finished returns or raises stored outcome | Can block waiting for completion; optional timeout |
| `exception()` | Pending raises `InvalidStateError`; successful result gives None; cancelled raises | Can block; optional timeout |
| `await` | Cooperatively waits if required, then returns or raises | Raw executor future is not awaitable |
| `cancel()` | Future marks pending state cancelled; Task requests cancellation delivered cooperatively | Can cancel work not yet running; not a running callable kill |
| `set_result` / `set_exception` | Manual future producer only, one settlement | Executor uses its own result machinery |
| `add_done_callback` | Schedules callback on loop; not inline with settlement | Callback may execute in another thread or immediately for a finished future |

For a manual future, use `loop.create_future()` rather than binding to an implicit loop. The producer owns settlement; it should not settle twice or assume a pending future cannot be cancelled. The consumer owns awaiting and handling the result. A task failure is raised at an observing await and can be retrieved through the finished task's `exception()` or `result()`. Catch domain-specific failures only where a recovery policy exists; an unexpected programming error must remain visible. Cancellation is not a normal successful result. `CancelledError` belongs to the `BaseException` hierarchy, so ordinary `except Exception` does not silently swallow it. In this file, we request cancellation of unfinished owned tasks and await their settlement; a complete cancellation/deadline design is deferred.

### 6.3 Script boundary and notebooks

Use one `asyncio.run(main())` at the guarded script boundary. This creates/manages the event loop, runs the top-level coroutine, finalizes async generators, shuts down the default executor and closes the loop. It cannot be nested inside another running event loop in the same thread. It is not a substitute for explicit application-level ownership or orderly shutdown of external resources. The runner's default-executor shutdown behaviour is version-specific and may involve waiting; do not infer that it hard-kills running work. A notebook may already have an active loop: use top-level `await main()` if the notebook environment supports it. Top-level await is not normal Python script syntax. Do not patch the event loop to force nested run calls. A reusable async library returns coroutines and leaves the run boundary to its caller.

### 6.4 Version and portability boundaries

| Feature | Version / limitation |
|---|---|
| Native async/await | Python 3.5+; modern syntax rules apply |
| `asyncio.run`, `create_task`, `get_running_loop` | 3.7+ |
| Task names | 3.8+ |
| `asyncio.Runner` | 3.11+; separate advanced embedding option |
| Eager task factory | 3.12+ opt-in; changes scheduling assumptions |
| `asyncio.run` argument | 3.13 coroutine; 3.14 accepts any awaitable |
| `create_task` eager-start option | 3.14 supports `eager_start` and task-factory keyword forwarding; not used on baseline |
| Event loop | Unix selector / Windows default proactor; platform capabilities differ |

These examples are intentionally written for 3.13 and standard default task scheduling. Conventional GIL-enabled Linux CPython is the reference execution environment; do not infer cross-platform or free-threaded performance from it. The loop owns the tasks even on a free-threaded build; a single loop does not become parallel merely because the GIL is disabled.

## 7. Controlled laboratory environment and workflow

Use a local disposable folder `async07-lab` with four scripts saved exactly as shown below. Python 3.13, standard library only, ordinary terminal, no root permissions or package installation. A small laptop with at least 1 GiB available RAM is ample for the intended tiny inputs; this is a suggested learning environment, not a measured minimum. No live API, file download, credentials, network service or hardware accelerator is needed. Maximum batch eight records; values and IDs bounded; at most eight application job tasks in the batch, plus coordinator and internal coordination helpers. The test harness can create additional small helper tasks. No unbounded loops, real overload or intentional permanent stalls. Do not change these resource limits until you can defend the consequences.

```bash
python --version
python -m py_compile lifecycle.py futures_demo.py batch.py test_async07.py
```

On Linux with GNU timeout, run each from the lab directory with an outer watchdog:

```bash
timeout -k 2s 20s python -X dev lifecycle.py
timeout -k 2s 20s python -X dev futures_demo.py
timeout -k 2s 20s python -X dev batch.py
timeout -k 2s 20s python -X dev test_async07.py
```

Development mode enables asyncio debugging and warnings; use the same flag for comparisons. If GNU timeout is unavailable, a local Python parent process can call `subprocess.run([sys.executable, '-X', 'dev', script], timeout=20, check=True)` for each fixed script. That is a separate suggested wrapper, not a tested cross-platform guarantee. Terminating the disposable process is an emergency safeguard, not evidence of graceful task cleanup. Do not run these scripts with `-O`, which removes teaching assertions. Record version, build, OS, CPU, clock, command flags and all samples; the examples use assertions deliberately for local teaching. The explicit public input checks do not depend on assert.

## 8. Guided laboratory A — Lifecycle, scheduling and suspension

**Objective:** Trace native coroutine creation, direct scheduling, pending versus completed future awaits and thread identity. **Difficulty:** beginner to intermediate. Prerequisites: functions, lists, exceptions and §§3–6. Input: fixed integers 2, 3 and 9, one pre-settled future and one pending future. Output: square values, named monotonic trace and causal assertions. No external I/O. Predict which trace entries exist immediately after creating the coroutine and immediately after creating two tasks. Then save the following as `lifecycle.py`.

```python
import asyncio
import inspect
import threading


async def work(x, trace):
    trace.append((f'job-{x}', 'start', asyncio.get_running_loop().time()))
    await asyncio.sleep(0.01)
    trace.append((f'job-{x}', 'finish', asyncio.get_running_loop().time()))
    return x * x


async def lifecycle():
    trace = []
    coroutine = work(9, trace)
    try:
        assert inspect.iscoroutine(coroutine)
        assert inspect.getcoroutinestate(coroutine) == 'CORO_CREATED'
        assert not trace
    finally:
        coroutine.close()
    assert inspect.getcoroutinestate(coroutine) == 'CORO_CLOSED'
    loop = asyncio.get_running_loop()
    start = loop.time()
    a = asyncio.create_task(work(2, trace), name='square-2')
    b = asyncio.create_task(work(3, trace), name='square-3')
    try:
        # Default task factory only: neither has run during these calls.
        assert not trace
        results = (await a, await b)
    finally:
        for task in (a, b):
            if not task.done():
                task.cancel()
        await asyncio.gather(a, b, return_exceptions=True)
    assert results == (4, 9)
    assert a.done() and b.done()
    assert a.result() == 4 and b.result() == 9
    assert not ({a, b} & asyncio.all_tasks())
    print('created then closed without execution; values:', results)
    for name, phase, stamp in trace:
        print(f'{name} {phase} +{(stamp-start)*1000:.3f} ms')
    return results


async def suspension():
    loop = asyncio.get_running_loop()
    trace = []
    future = loop.create_future()
    future.set_result(7)
    loop.call_soon(trace.append, 'ready callback')
    assert await future == 7
    trace.append('completed await returned')
    assert trace == ['completed await returned']
    await asyncio.sleep(0)
    assert trace == ['completed await returned', 'ready callback']
    gate = loop.create_future()
    started = asyncio.Event()
    thread_ids = [threading.get_ident()]

    async def waiter():
        thread_ids.append(threading.get_ident())
        started.set()
        value = await gate
        trace.append('pending await resumed')
        return value

    task = asyncio.create_task(waiter(), name='waiter')
    try:
        await started.wait()
        assert not task.done() and not gate.done()
        loop.call_soon(gate.set_result, 11)
        assert await task == 11
    finally:
        if not task.done():
            task.cancel()
        await asyncio.gather(task, return_exceptions=True)
    assert len(set(thread_ids)) == 1
    print('suspension:', trace, 'same loop thread:', True)
    return trace


async def main():
    await lifecycle()
    await suspension()


if __name__ == '__main__':
    asyncio.run(main())
```

Walkthrough: calling `work(9, trace)` constructs an unused coroutine, whose state is inspected then closed in `finally`. Its body never appends anything. Two separate task handles are retained; under the standard task factory the first await allows the loop to dispatch both. Each work coroutine records a start, suspends on its timer and records its finish. The main task awaits both square values, checks their terminal state and retrieves results. The finally block requests cancellation only for still-pending tasks and retrieves terminal outcomes. It does not turn cancellation into success. In the second function, a callback is already ready when the first await immediately returns from a completed future. The ready callback executes only once the task yields. The pending future case uses an Event to prove the child has reached the wait, then a loop callback resolves the future. All recorded thread identities match. No guessed delay establishes the correctness ordering.

Expected invariant: values `(4, 9)`; trace includes both starts and both finishes; task handles absent from the unfinished-task set; completed future await precedes the ready callback; pending future resumes with 11. Start/finish timestamps and task interleaving may vary. The specific default-factory and callback assertions are baseline-dependent, not a general eager-scheduling guarantee.

Observed example (CPython 3.13.5, development mode):

```text
created then closed without execution; values: (4, 9)
job-2 start +1.033 ms
job-3 start +1.161 ms
job-2 finish +11.556 ms
job-3 finish +11.616 ms
suspension: ['completed await returned', 'ready callback', 'pending await resumed'] same loop thread: True
```

Modify independently: change x=3 to x=5 and predict output before execution. Then use an Event gate to enforce a chosen finish order. Hint 1: keep the task references; hint 2: let one task set a signal that the other awaits. Do not add a sleep merely to force the order. Acceptance: both correct results, predictable causal order, no unfinished owned tasks. Record actual output and explain any changed timing. Negative scenario: an intentionally unused coroutine must be explicitly closed; the dedicated warning demonstration follows.

## 9. Guided laboratory B — Future and exception contracts

**Objective:** distinguish an await from a nonblocking inspection, settle one manual future, bridge an already-completed executor future, observe a task failure and capture a coroutine warning. **Difficulty:** intermediate. Fixed small values and synthetic exceptions; no real executor threads. Save as `futures_demo.py`.

```python
import asyncio
import concurrent.futures
import gc
import inspect
import warnings


async def future_contract():
    loop = asyncio.get_running_loop()
    pending = loop.create_future()
    try:
        pending.result()
    except asyncio.InvalidStateError:
        print('pending result: InvalidStateError')
    else:
        raise AssertionError('pending result must not block')
    callbacks = []
    pending.add_done_callback(lambda f: callbacks.append(f.result()))
    pending.set_result(42)
    assert await pending == 42
    assert callbacks == []
    await asyncio.sleep(0)
    assert callbacks == [42]
    try:
        pending.set_result(43)
    except asyncio.InvalidStateError:
        print('second settlement: InvalidStateError')
    else:
        raise AssertionError('future settled twice')
    failed = loop.create_future()
    failed.set_exception(ValueError('synthetic failure'))
    try:
        await failed
    except ValueError as exc:
        assert str(exc) == 'synthetic failure'
    else:
        raise AssertionError('failure not propagated')
    assert isinstance(failed.exception(), ValueError)
    cancelled = loop.create_future()
    assert cancelled.cancel() and cancelled.cancelled()
    try:
        await cancelled
    except asyncio.CancelledError:
        print('cancelled future: CancelledError')
    else:
        raise AssertionError('cancellation not propagated')
    # A manually settled executor future models an already-produced result;
    # no actual executor or worker thread is created in this example.
    external = concurrent.futures.Future()
    external.set_result(17)
    assert not inspect.isawaitable(external)
    wrapped = asyncio.wrap_future(external)
    assert await wrapped == 17
    print('async future result: 42; wrapped executor future: 17')
    return 42, 17


async def failure_contract():
    async def fail():
        raise LookupError('job failed')

    task = asyncio.create_task(fail(), name='expected-failure')
    try:
        await task
    except LookupError as exc:
        assert str(exc) == 'job failed'
    else:
        raise AssertionError('task exception missing')
    assert task.done() and isinstance(task.exception(), LookupError)
    print('task failure retrieved:', type(task.exception()).__name__)


def warning_contract():
    async def unused():
        raise AssertionError('body must not execute')

    with warnings.catch_warnings(record=True) as captured:
        warnings.simplefilter('always', RuntimeWarning)
        obj = unused()
        del obj
        gc.collect()
    matches = [w for w in captured if issubclass(w.category, RuntimeWarning)
               and 'was never awaited' in str(w.message)]
    assert matches
    print('captured unawaited coroutine warning:', matches[0].category.__name__)
    return len(matches)


async def main():
    await future_contract()
    await failure_contract()
    warning_contract()


if __name__ == '__main__':
    asyncio.run(main())
```

The future starts pending, so `result()` raises instead of blocking. Settlement makes it ready and schedules a done callback; awaiting the completed object retrieves 42 immediately. A second settlement raises `InvalidStateError`. The failure future stores a synthetic ValueError, which is caught at the await; `exception()` still exposes the recorded failure. A separate cancelled future raises `CancelledError` when awaited. This test intentionally observes a cancelled dependency, not cancellation of its own owner. An already-completed executor Future is wrapped to demonstrate the interface bridge without starting a worker. The task example proves that a normal child exception is observed at the await. The warning example deliberately drops a never-started coroutine inside a warnings capture context and requests collection. Its body must not run; the warning is the expected negative result. Timing of object finalization can differ across implementations. In production close unused newly-created coroutines instead of relying on garbage collection.

Observed output:

```text
pending result: InvalidStateError
second settlement: InvalidStateError
cancelled future: CancelledError
async future result: 42; wrapped executor future: 17
task failure retrieved: LookupError
captured unawaited coroutine warning: RuntimeWarning
```

A never-awaited coroutine warning and an unobserved task failure are different diagnostics. The former means the coroutine object was abandoned without being driven; the latter typically appears when a task's exception was not retrieved before finalization. Debug mode can help identify the origin of creation. Do not hide warnings by disabling them; correct ownership instead. For intentionally captured warnings, assert the category and meaningful message fragment, not the entire file path or line number.

Practice: change future value 42 to 50; update expected callback and return values, rerun. Design a separate cancellation-before-settlement case and explain why a producer must check ownership and terminal state before setting a result. Do not use arbitrary cross-thread writes to a future. Evidence: four distinct terminal paths (normal, failed, cancelled, invalid state), captured warning and no unexplained diagnostic. Stretch: draw the callback-to-future-to-task flow from memory.

## 10. Guided laboratory C — Finite async batch orchestration

**Objective:** design a small coordinator with explicit task ownership, validated finite input, deterministic output order, domain-failure classification, and measurement. **Difficulty:** intermediate. Prerequisites: dataclasses, exceptions, collections, §§3–9. Each input `Job(job_id, value, fail)` is immutable, with unique integer ID 0–1000, integer value −1000..1000 and boolean fail flag. Maximum 8 jobs, list/tuple only. Each output `Outcome` contains the original ID, squared value or a domain-error message. An empty batch produces an empty tuple. Invalid input must be rejected before any job is admitted. Expected domain failures are explicit data; unexpected exceptions propagate. This is a finite-batch example, not an unbounded streaming scheduler, network client or production rate limiter.

```text
finite validated batch --> owner creates N tasks (N <= 8)
                                | each awaits synthetic timer
                                v
                       gather in input order
                                |
                    outcomes or propagated fault
                                |
                  finally: cancel unfinished; observe all
```

The main coordinator does not mutate result state from several tasks. Each job owns its immutable input and constructs a result; gather combines those results. There is no cross-thread sharing. The task list and returned tuple require O(N) references plus per-task state. Square computation has fixed bounded operands; the deliberately waiting operation dominates this specimen. If the input were a stream, creating a task for every item could exhaust memory; a later lesson will bound pending admission independently of active operations. Maximum in-flight application jobs here is eight by construction, not a guarantee about every resource in the process. Connection counts and requests per second are different limits.

Save as `batch.py`:

```python
import asyncio
import statistics
import time
from dataclasses import dataclass


@dataclass(frozen=True)
class Job:
    job_id: int
    value: int
    fail: bool = False


class JobFailure(Exception):
    pass


@dataclass(frozen=True)
class Outcome:
    job_id: int
    value: int | None
    error: str | None


def validate(jobs):
    # Finite sequence contract: no unbounded iterable materialization.
    if not isinstance(jobs, (tuple, list)) or len(jobs) > 8:
        raise ValueError('expected list or tuple with at most eight jobs')
    ids = set()
    for job in jobs:
        if (not isinstance(job, Job) or type(job.job_id) is not int
                or not 0 <= job.job_id <= 1000
                or type(job.value) is not int or not -1000 <= job.value <= 1000
                or type(job.fail) is not bool or job.job_id in ids):
            raise ValueError('invalid or duplicate job')
        ids.add(job.job_id)
    return tuple(jobs)


async def perform(job):
    await asyncio.sleep(0.02)
    if job.fail:
        raise JobFailure('synthetic rejection')
    return job.value ** 2


async def observe(job, operation):
    try:
        return Outcome(job.job_id, await operation(job), None)
    except JobFailure as exc:
        return Outcome(job.job_id, None, str(exc))


async def sequential(jobs, operation=perform):
    jobs = validate(jobs)
    return tuple([await observe(job, operation) for job in jobs])


async def concurrent(jobs, operation=perform):
    jobs = validate(jobs)
    tasks = []
    try:
        for job in jobs:
            coro = observe(job, operation)
            try:
                task = asyncio.create_task(coro, name=f'job-{job.job_id}')
            except BaseException:
                coro.close()
                raise
            tasks.append(task)
        # gather keeps input order; it does not cancel siblings by default
        # on an ordinary child failure. The owner cleans up below.
        return tuple(await asyncio.gather(*tasks))
    finally:
        for task in tasks:
            if not task.done():
                task.cancel()
        # Retrieve every terminal outcome even when the primary wait failed.
        await asyncio.gather(*tasks, return_exceptions=True)


async def benchmark():
    jobs = tuple(Job(i, i + 1) for i in range(4))
    expected = tuple(Outcome(j.job_id, j.value ** 2, None) for j in jobs)
    timings = {'sequential': [], 'concurrent': []}
    for repeat in range(5):
        modes = [('sequential', sequential), ('concurrent', concurrent)]
        if repeat % 2:
            modes.reverse()
        for name, fn in modes:
            start = time.perf_counter()
            actual = await fn(jobs)
            timings[name].append((time.perf_counter() - start) * 1000)
            assert actual == expected
    for name, values in timings.items():
        print(name, 'ms:', ', '.join(f'{x:.3f}' for x in values),
              'median:', f'{statistics.median(values):.3f}')
    return timings


async def main():
    jobs = (Job(0, 2), Job(1, 3, True), Job(2, 4))
    outcomes = await concurrent(jobs)
    assert outcomes == await sequential(jobs)
    print('mixed outcomes:', outcomes)
    await benchmark()
    assert asyncio.all_tasks() == {asyncio.current_task()}


if __name__ == '__main__':
    asyncio.run(main())
```

Walkthrough: `validate()` first checks the input sequence and each record, rejecting duplicates and booleans masquerading as integer IDs/values. `perform()` simulates a wait and returns a square or raises `JobFailure`. `observe()` catches only this expected domain error. `sequential()` awaits each job before starting the next. `concurrent()` schedules each validated job and retains its task. If task creation fails, it closes the unowned newly-created coroutine; the outer finally handles the tasks that were successfully created. `gather()` preserves order. An unexpected child fault propagates through the main wait; cleanup cancels unfinished children and retrieves every outcome, then the original exception continues. Secondary cleanup exceptions are retrieved but not separately reported in this simplified example. Repeated owner cancellation, noncooperative coroutines and cleanup exceptions need a stronger structured policy; this code does not claim to handle all such cases. Do not use the injected `operation` hook with untrusted code or arbitrary blocking work; it exists for controlled tests.

### 10.1 Measurement procedure and actual results

Four equal independent jobs wait 20 ms each. Five repetitions per mode alternate which runs first; measure from entry to the batch call through return with `time.perf_counter()`, including input validation, task creation, waiting, collection, cleanup and tuple construction. Both implementations run inside one event loop, so loop startup/shutdown is excluded equally. Compare every result against a known expected tuple outside the timed interval. The code prints all samples. This measures elapsed batch time, not CPU consumption, actual network latency, memory or tail latency under load. Debug instrumentation is enabled for both modes. No warm-up exclusion or outlier deletion. Five samples are enough for a teaching comparison, not a capacity benchmark.

```text
mixed outcomes: (Outcome(job_id=0, value=4, error=None), Outcome(job_id=1, value=None, error='synthetic rejection'), Outcome(job_id=2, value=16, error=None))
sequential ms: 81.705, 82.475, 82.309, 82.421, 82.428 median: 82.421
concurrent ms: 21.837, 21.576, 21.533, 21.435, 21.349 median: 21.533
```

| Metric | Sequential | Concurrent |
|---|---:|---:|
| Minimum (ms) | 81.705 | 21.349 |
| Median (ms) | 82.421 | 21.533 |
| Maximum (ms) | 82.475 | 21.837 |
| Jobs per batch | 4 | 4 |
| Median-derived throughput (jobs/s) | 48.53 | 185.76 |

Speedup = sequential median / concurrent median = 82.421 / 21.533 ≈ 3.83. Elapsed-time reduction = (82.421 − 21.533) / 82.421 × 100 ≈ 73.87%. Throughput = 4 / (median milliseconds / 1000). These ratios are specific to the recorded test; they demonstrate overlapping waits, not 3.83 CPU cores or universal scaling. The idealized wait-only model predicts 80 ms sequentially versus 20 ms concurrently; the observed overhead includes scheduling, timers and debug instrumentation. The maximum theoretical benefit under independent equal waits is roughly the number of overlapping jobs when all other costs are negligible; dependencies and shared bottlenecks invalidate that model. If task creation adds more overhead than the waiting time saved, prefer sequential execution. Re-run on your own machine and report all values even if the result differs.

### 10.2 Guided extension

Change four jobs to two, preserve the exact result contract, repeat five samples and compare both medians. Predict the ideal wait-only duration before execution. Next add a failing job and verify one outcome contains a domain failure without losing successful results. For an unexpected exception use the test hook and verify the primary exception reaches the caller and the other owned task settles. Do not invent numbers or compare different work. A timing threshold is not the correctness criterion: result equivalence, terminal accounting and no unfinished owned tasks are mandatory. Full resource-leak measurement is deferred.

## 11. Guided laboratory D — Automated correctness and failure tests

**Objective:** independently verify object contracts, controlled task order, input validation, exception and cleanup paths. **Difficulty:** intermediate. Save `test_async07.py` in the same directory as the previous three files. `IsolatedAsyncioTestCase` creates an isolated async test environment for each test; teardown checks unfinished tasks before the test framework's own loop cleanup can hide them. The outer watchdog bounds the disposable script. Event-gated waits use finite watchdog timeouts for failure detection, not proof of hard execution limits.

```python
import asyncio
import inspect
import unittest

from batch import Job, Outcome, concurrent, sequential, validate
from futures_demo import failure_contract, future_contract, warning_contract
from lifecycle import lifecycle, suspension


class AsyncTests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        self.assertEqual(asyncio.all_tasks(), {asyncio.current_task()})

    async def test_lifecycle(self):
        self.assertEqual(await lifecycle(), (4, 9))

    async def test_suspension(self):
        self.assertEqual(await suspension(), ['completed await returned',
                         'ready callback', 'pending await resumed'])

    async def test_future_contract(self):
        self.assertEqual(await future_contract(), (42, 17))

    async def test_failure_contract(self):
        await failure_contract()

    async def test_warning(self):
        self.assertGreaterEqual(warning_contract(), 1)

    async def test_equivalence(self):
        for size in (0, 1, 4, 8):
            with self.subTest(size=size):
                jobs = [Job(i, -i, i % 3 == 1) for i in range(size)]
                expected = tuple(Outcome(j.job_id, None, 'synthetic rejection')
                                 if j.fail else Outcome(j.job_id, j.value**2, None)
                                 for j in jobs)
                self.assertEqual(await sequential(jobs), expected)
                self.assertEqual(await concurrent(jobs), expected)

    async def test_invalid(self):
        invalid = [None, iter(()), [Job(0, 1)]*9, [Job(0, 1)]*2,
                   [Job(True, 1)], [Job(0, True)], [Job(-1, 1)],
                   [Job(0, 1001)], [Job(0, 1, 1)], ['bad']]
        for jobs in invalid:
            with self.subTest(jobs=jobs):
                with self.assertRaises(ValueError):
                    await concurrent(jobs)

    async def test_order_and_overlap(self):
        started = asyncio.Event()
        second_finished = asyncio.Event()
        completed = []

        async def operation(job):
            if job.job_id == 0:
                started.set()
                await asyncio.wait_for(second_finished.wait(), 2)
            else:
                await asyncio.wait_for(started.wait(), 2)
                completed.append(1)
                second_finished.set()
                return job.value
            completed.append(0)
            return job.value

        result = await asyncio.wait_for(concurrent([Job(0, 5), Job(1, 6)], operation), 3)
        self.assertEqual(completed, [1, 0])
        self.assertEqual(result, (Outcome(0, 5, None), Outcome(1, 6, None)))

    async def test_unexpected_failure_cleanup(self):
        ready = asyncio.Event()
        cleaned = asyncio.Event()
        never = asyncio.Event()

        async def operation(job):
            if job.job_id == 0:
                try:
                    ready.set()
                    await never.wait()
                finally:
                    cleaned.set()
            await asyncio.wait_for(ready.wait(), 2)
            raise RuntimeError('unexpected')

        with self.assertRaisesRegex(RuntimeError, 'unexpected'):
            await asyncio.wait_for(concurrent([Job(0, 1), Job(1, 2)], operation), 3)
        self.assertTrue(cleaned.is_set())

    async def test_owner_cancellation_cleanup(self):
        ready = asyncio.Event()
        cleaned = asyncio.Event()
        never = asyncio.Event()

        async def operation(job):
            try:
                ready.set()
                await never.wait()
            finally:
                cleaned.set()

        owner = asyncio.create_task(concurrent([Job(0, 1)], operation))
        try:
            await asyncio.wait_for(ready.wait(), 2)
            owner.cancel()
            with self.assertRaises(asyncio.CancelledError):
                await owner
            self.assertTrue(cleaned.is_set())
        finally:
            if not owner.done():
                owner.cancel()
            await asyncio.gather(owner, return_exceptions=True)

    async def test_nested_run_rejected(self):
        async def inner():
            return 1
        coro = inner()
        try:
            with self.assertRaises(RuntimeError):
                asyncio.run(coro)
        finally:
            coro.close()

    async def test_coroutine_single_use_and_task_reawait(self):
        async def value():
            return 3
        c = value()
        self.assertTrue(inspect.isawaitable(c))
        self.assertEqual(await c, 3)
        with self.assertRaises(RuntimeError):
            await c
        task = asyncio.create_task(value())
        self.assertEqual(await task, 3)
        self.assertEqual(await task, 3)

    async def test_get_running_loop(self):
        self.assertTrue(asyncio.get_running_loop().is_running())


class BoundaryTests(unittest.TestCase):
    def test_run_closes_loop(self):
        async def get_loop():
            return asyncio.get_running_loop()
        loop = asyncio.run(get_loop())
        self.assertTrue(loop.is_closed())
        with self.assertRaises(RuntimeError):
            asyncio.get_running_loop()


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Run the commands in §7. The supplied suite contains 14 methods, including four batch sizes and ten invalid-input subtests. Test oracle: independently construct expected squared values and domain failures; the sequential implementation alone is not the oracle. The completion-order test holds job 0 until job 1 completes, and checks that returned order remains `(0, 1)`. The unexpected-failure test signals that a sibling has entered its wait, injects RuntimeError, then verifies its `finally` ran. The owner-cancellation test checks propagation of a single cancellation and cleanup. The nested-run test closes the intentionally unused coroutine after the expected rejection. The test framework's cleanup is not credited as proof of the application's own cleanup. `all_tasks()` returns unfinished tasks of the loop, not a complete list of all allocated resources. It cannot detect completed unobserved exceptions, native allocations, open descriptors or external work; explicit retrieval and separate lifecycle tests remain necessary.

Expected: all 14 tests pass. A failing assertion or watchdog expiry is a failure, not an invitation to delete the test. The test functions print demonstrations as side effects; unittest output ordering may differ between stdout and stderr. Run a second time after modifications, save actual logs and compare. For a negative control, temporarily change the result order in a copy of the coordinator, run the controlled order test and expect a failure, then restore the correct version. Do not alter the oracle to fit implementation output.

## 12. Systematic troubleshooting and lifecycle discipline

| Symptom | Likely cause | Diagnostic / corrective action |
|---|---|---|
| Coroutine object printed instead of value | Called async function without driving it | Inspect object; await it or schedule it intentionally |
| RuntimeWarning: coroutine was never awaited | Unused coroutine lost | Inspect creation site in debug mode; await or close unused object |
| Task exception was never retrieved | Detached task failed | Retain handles and observe every failure; review group ownership |
| RuntimeError: no running event loop | Loop-only API called from sync code | Use script runner boundary; call loop APIs inside async code |
| asyncio.run() cannot be called from a running loop | Nested runner | Await inside existing async context; close a newly-created unused coroutine in a controlled negative test |
| InvalidStateError | Pending inspection or double settlement | Check state and ownership; await rather than poll |
| TypeError when awaiting a value | Non-awaitable object | Inspect type; distinguish result, callable and coroutine |
| Cannot reuse already awaited coroutine | Same native coroutine object consumed twice | Call function again, or retain the completed Task for repeated observation |
| Other tasks stop progressing | Blocking call or long CPU section on loop thread | Inspect slow callbacks/debug trace; next file owns offload comparison |
| Task remains pending | Dependency never settles or ownership lost | Name task, inspect `get_stack()`, identify dependency, cancel and settle owned work |
| Output order surprises | Completion differs from submission | Define output order contract; use IDs and explicit collection |

Debug workflow: reproduce with two deterministic jobs; capture the smallest failing trace using `loop.time()` and task names; check whether tasks are unfinished, whether a dependency is pending, and who owns settlement; use `asyncio.current_task()` / `all_tasks()` only for introspection; inspect `task.get_stack()` or `print_stack()` for suspended frames (not a complete historical trace). Avoid logging secret prompts, tokens, full user records or authorization headers. Enable debug mode in controlled development, not as a blanket production setting; it adds overhead and can expose context. Add a causal test and retest normal, error and empty-batch paths. A timeout limits waiting under cooperative assumptions and is not a hard kill. For a nonresponsive disposable lab use the outer watchdog, record failure and investigate before retrying. Full diagnosis of blocked loops and shutdown is owned by later files.

## 13. Production architecture and engineering trade-offs

A document retrieval orchestrator can call independent authorized metadata services concurrently, collect typed results and combine them only after dependencies complete. A multi-tool AI agent can overlap independent tool waits while a sequential reasoning step waits for evidence. Neither should parallelize dependent actions or submit unlimited calls. A data pipeline can use async network ingestion but needs a separate strategy for CPU-heavy transformations. A backend service should keep the framework's event loop alive rather than call `asyncio.run()` inside each request. In each case specify the caller/owner, per-operation input limits, failure contract, observability, concurrency and rate limits, and shutdown boundary. This lesson uses simulated waits and does not implement actual integrations; network security, timeouts, retries and connection pooling belong to 19.13.

| Design dimension | Sequential awaits | Explicit finite task fan-out |
|---|---|---|
| Reasoning | Simple call order | Dependency graph and ownership required |
| Waiting latency | Sum of dependent/serial waits | Can overlap independent waits |
| Memory | One operation state at a time, plus retained results | Multiple suspended states and retained results |
| Failure | Exception returns directly | Other tasks may remain active; owner must settle them |
| Downstream load | Lower simultaneous work | More concurrent requests; may overload service |
| Best use | Dependencies, tiny work, restrictive quotas | Small independent wait-heavy groups |

For a real workload, first define correctness, measure sequential baseline, identify a wait-bound bottleneck, select a bounded concurrent design, compare equal outcomes and repeat measurement. If limits or failures invalidate the design, revert or adjust. More concurrency is not the same as a higher rate or a faster model inference kernel. Do not describe synthetic sleep speedup as AI inference acceleration. Do not use the sample as an externally exposed service without validation, authentication, deadline, lifecycle and admission controls.

## 14. Independent practical exercises

Complete these in separate files, without copying the guided implementation. Common requirements: CPython 3.13 standard library only; local terminal, synthetic immutable records, at most eight application tasks and no live network, paid API or secrets. Use the §7 watchdog, explicit task references, complete result/failure retrieval, finite waits and a cleanup check. Save predicted trace, design, code, commands, actual output, tests and limitations. No performance claim without equivalent workload and raw samples. Use a new local folder per exercise. Do not run permanent stalls or unlimited fan-out. Each exercise has a contract and graduated hints; do not consult hints until you attempt the design.

### Exercise 1 — Trace-driven square calculator (beginner)

Purpose: distinguish coroutine object creation from execution and direct await from scheduled tasks. Input: exactly three unique small integers from −10..10; output: input-order square tuple plus named start/end trace. Reject invalid inputs before creating tasks. First build sequential version, then create all three tasks before observing them. Verify creation of an unused coroutine produces no trace and close it; use one event-gated ordering test instead of sleep-based timing. Baseline: five alternating repetitions with fixed simulated waits of 10 ms, same timing boundary and all values correct. Hint 1: store coroutine objects only if you intend to await or close them. Hint 2: use one Event to make a particular child wait. Acceptance: normal, invalid, empty/incorrect-size and injected failure tests; correct results and no unfinished owned tasks; trace explanation. Document why timing is not a correctness oracle.

### Exercise 2 — Callback-based notification adapter (intermediate)

Purpose: implement a producer/consumer future contract. Input: a validated integer and one of success/failure/cancel modes. Output: doubled value or explicitly observed error. Model an authorized local callback, scheduled via `call_soon`, which settles a future created by the running loop. No threads, blocking I/O or external services. Use an Event or explicit ready callback to test ordering, and reject double settlement; inspect a pending result without blocking. Cancel the future before its scheduled settlement in one test; define the producer policy so it does not set a cancelled future. Hint 1: distinguish owner of settlement from owner of observation. Hint 2: use public `done()` and handle cancellation distinctly. Acceptance: success, failure, cancellation, invalid mode and double-settlement tests; explain the difference from executor future result. No benchmark required: functional contract is the objective.

### Exercise 3 — Finite retrieval coordinator (intermediate to advanced foundations)

Purpose: design an async component for an imaginary retrieval service. Input: finite tuple of at most six unique small document IDs; each mock lookup returns a small immutable metadata record or raises a domain-specific NotFound error. Output: one typed outcome per accepted ID in input order, unexpected failure propagated. Create and retain explicit task handles, no recursive retry or real network. Use an event-gated slow-first/fast-second test to establish completion-order difference, plus a sibling-cleanup test for an unexpected failure. Hint 1: separate validation, mock operation and owner. Hint 2: decide exactly which exception is a recoverable domain result. Acceptance: empty/single/full batch, duplicate/invalid ID, expected failure, unexpected failure and single owner cancellation; terminal-state and no-unfinished-task assertions; five equivalent timing samples for sequential and concurrent mode, no speedup target. Explain why real connection capacity and request rate need separate bounds. Review limitations of manual cleanup before using TaskGroup in 19.09.

### Exercise 4 — Async application structure review (advanced foundations)

Purpose: reason about integration boundaries. Design a tiny CLI and notebook-facing reusable async function. The CLI owns exactly one runner; the notebook example uses top-level await only in a notebook. Input: two independent fake tool requests, each under 1 KiB; output: two structured results or visible failure. Show a diagram of caller, owner, loop, tasks, future or timer, and result collection. Write a script-based test of nested runner rejection with explicit coroutine close; do not patch runtime internals. Implement an independent debug trace and explain where a hypothetical synchronous SDK would block; do not execute a deliberately blocking benchmark here. Hint 1: keep async library separate from sync entry point. Hint 2: provide injected fake operations rather than real services. Acceptance: import does not run the CLI, one runner in script, both results/failure observed, no unfinished tasks after successful run, dependency and resource limits documented. Notebook execution is optional and must be recorded as unverified if unavailable.

## 15. Knowledge assessment and mastery evidence

Answer independently before revisiting the theory:

1. What distinguishes an async coroutine function from its returned object?
2. Why does `async def` not guarantee nonblocking execution?
3. Draw the lifecycle from creation through task suspension and result retrieval.
4. What happens when awaiting an already-complete Future?
5. What is the difference between awaiting a coroutine directly and creating a Task?
6. Can a native coroutine object be awaited twice after completion? Can a completed Task?
7. Why does the loop retain continuations rather than busy-poll every task?
8. Compare Unix readiness and Windows completion notification at a conceptual level.
9. How do asyncio and executor futures differ in pending `result()` behaviour?
10. What does `done()` prove, and what does it not prove?
11. Why is a strong task reference required, and who should observe its exception?
12. Why might gather return values in a different order from actual completion?
13. What does a runner close, and why is nested `asyncio.run()` inappropriate?
14. How can eight tasks still consume more memory or cause more downstream load than a sequential loop?
15. What can an unfinished-task check establish, and which resource leaks can it not establish?

Practical evidence template (fill with actual values, not expected values):

| Evidence field | Learner record |
|---|---|
| Python version / build / GIL / OS / architecture | |
| Dependency and execution flags / hardware or quotas | |
| Workload sizes and bounded task assumptions | |
| Predicted trace and actual trace | |
| Correctness and negative test commands / results | |
| All raw timing samples, units, median and calculation | |
| Failure-path explanation and cleanup observation | |
| Change made independently without AI / retest | |
| Remaining limitations and next remediation | |

AI-assisted coding rule: explain every await, task creation, retained reference and cleanup path without AI. Independently derive the expected result and write at least one new test not supplied by an assistant. Verify API names with local help/version documentation rather than trusting generated calls. Inspect whether a suggested change removed a test, swallowed cancellation or weakened admission. Change one requirement without AI and defend the result from a blank editor. Preserve failed test logs and repair the actual problem. Do not equate a passing generated suite with mastery.

Proposed lesson readiness gate: correctly answer at least 12 of 15 questions, with mandatory correct answers to 2, 4, 9, 11 and 13; complete exercises 1–3 independently and explain exercise 4 architecture; all required correctness, failure and cleanup tests must pass, and the measurement record must distinguish theoretical from observed results. No speedup minimum. If a mandatory check fails, revisit the associated section and retest. This is a suggested learning gate, not the approved module completion gate or a statement of learner mastery.

## 16. Summary and curriculum handoff

A coroutine object represents resumable computation; a task drives it on a loop; a future represents an outcome. Awaiting an incomplete dependency can suspend a task, while awaiting a ready one may not. Asyncio coordinates wait-heavy operations on one event-loop thread without automatically providing CPU parallelism. Correct programs retain handles, observe every terminal result or exception, validate and bound their input, and close the runtime at the proper boundary. The design should be justified by workload and evidence rather than by the presence of async syntax.

Next scheduled topic: [08-async-await-and-avoiding-blocking-the-event-loop.md](08-async-await-and-avoiding-blocking-the-event-loop.md). It will measure event-loop responsiveness and teach appropriate offloading; do not advance until the prerequisite and review requirements are met.
