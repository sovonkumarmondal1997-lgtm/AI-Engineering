# 08 — Async/await and avoiding blocking the event loop

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC04-Asyncio-Coroutines-and-Structured-Concurrency  
**Scheduled positions:** 10/37 (category), 10/21 (module)  
**Baseline:** CPython 3.13, standard library, conventional GIL-enabled build  
**Suggested study time:** 5–7 hours, excluding prerequisite remediation

## 1. Purpose, learning outcomes and study sequence

A service can have hundreds of outstanding requests yet use only one thread to coordinate their waiting periods. That design works only if the coordinating thread stays available. A single synchronous call to a slow SDK, file reader or CPU-intensive parser can prevent unrelated requests from making progress. This is a correctness and reliability concern as well as a performance issue: timers, cancellation delivery, health checks and cleanup can all be delayed.

This lesson takes the event-loop lifecycle from File 19.07 and turns it into a practical engineering decision: which operation may run on the loop, which must be delegated, what bounds protect the delegated work, and who owns its completion? It connects earlier workload classification, GIL behaviour, executor management, shared-state safety and backpressure to the async application boundary. It prepares you for structured concurrency in File 19.09 and later bounded asynchronous queues, HTTP clients and shutdown tests. It does not replace those lessons or the deeper profiling curriculum in Module 21.

By the end, independently explain and demonstrate that you can:

- Distinguish synchronous call execution, an awaitable object, cooperative suspension and concurrent task scheduling.
- Trace a blocking operation's effect on an unrelated heartbeat and interpret the difference between operation latency and loop responsiveness.
- Recognize blocking file I/O, synchronous HTTP, logging, lock acquisition and CPU work inside async code.
- Choose native async I/O, selective thread offload, a process pool or a simple synchronous design based on evidence.
- Use `asyncio.sleep`, `asyncio.to_thread`, `loop.run_in_executor` and thread-safe notification correctly.
- Preserve thread safety, explicitly reason about context variables, and bound both worker count and submitted work.
- Demonstrate that cancellation of the async waiter is not worker termination; release and join owned resources.
- Establish a repeatable baseline, compare equivalent operations, diagnose slow callbacks, and defend the result without AI assistance.

Study in this order: recall lifecycle → draw timelines → run the heartbeat comparison → reproduce cancellation → exercise context, file and CPU boundaries → implement and test finite admission → diagnose a failure → solve independent exercises → review evidence. Predict the result before executing each example; if the prediction differs, explain why before continuing.

## 2. Prerequisites and readiness

Required: File 19.07 (coroutine/task/future, ready vs suspended, `asyncio.run`); C02 blocking I/O and basic file operations; C05 measurement, exception handling and cleanup. Reuse Files 19.01–02 for workload terminology, 19.14 for GIL/build distinctions, 19.03–04/16 for executors and spawn, 19.05–06 for shared state and bounded admission. You need only the standard library. No HTTP framework, external service or paid API is required.

Readiness check (answer aloud, then verify):

| Question | Readiness indicator |
|---|---|
| Does calling an `async def` function execute its body immediately? | No; a coroutine object is returned. |
| Is an `await` always a context switch? | No; ready awaitables can complete inline. |
| Can one loop execute two Python coroutine bodies at the same instant? | No for tasks on that same ordinary loop thread. |
| What happens if a synchronous `Future.result()` waits on the loop thread? | It can block that thread; use the async integration instead. |
| Does a thread pool's worker count bound its pending queue? | No; enforce admission separately. |
| What distinguishes a monotonic elapsed timer from a wall-clock timestamp? | It is suitable for differences, unaffected by ordinary wall-clock adjustments; its origin need not be meaningful. |
| Why can a task cancel without a running thread stopping? | The wrapper and the actual worker have different lifecycles. |

If any answer is unclear, reopen the corresponding predecessor; redraw the ready → running → suspended → done diagram, and rerun its small experiment. Do not infer prerequisite mastery merely from reading. Start this file's independent work only after explaining these distinctions correctly.

## 3. Async functions, awaits and scheduling

### 3.1 The execution model

A coroutine function is declared with `async def`. Invoking it constructs a resumable coroutine; scheduling or awaiting drives that coroutine. The body can contain ordinary synchronous statements and await expressions. While it runs, ordinary calls are evaluated exactly as in synchronous code. The `await` expression first evaluates its operand, then interacts with the resulting awaitable. It cannot retroactively make the operand's evaluation nonblocking.

An awaitable may be a coroutine, an asyncio Task, an asyncio Future or another object implementing the await protocol. A Task owns execution of a coroutine. An asyncio Future is a loop-associated eventual outcome. An executor Future is a distinct object whose synchronous result retrieval can wait. The event loop resumes ready task steps and dispatches callbacks, watches timers and handles notifications from the operating system. When an awaitable is not ready and yields, another ready task can run. When it is already ready, the current task may continue without yielding.

Illustrative fragments (not separate executable files):

```text
async def wait_then_value():
    await asyncio.sleep(0.05)
    return 7

# inside another coroutine:
a = await wait_then_value()
b = await wait_then_value()       # second operation begins after first finishes

# independent work, with ownership and explicit outcome collection:
a_task = asyncio.create_task(wait_then_value())
b_task = asyncio.create_task(wait_then_value())
a, b = await asyncio.gather(a_task, b_task)
```

The latter schedules both before waiting for their results. This is appropriate for independent, finite work, not when B requires A's output. On failures the owner must still account for the other tasks; File 19.09 will formalize that scope. A list of bare coroutine objects is not a set of already-running tasks. Conversely, `await a_task` followed by `await b_task` can still overlap if both tasks were previously scheduled. Distinguish scheduling order, retrieval order, and actual completion order.

### 3.2 Why the operating system matters

The loop itself runs on an OS thread. In a typical selector-based implementation, it can wait efficiently for socket readiness and timers rather than spending one Python thread per socket. Other platforms may use completion-based notifications. The operation must actually integrate with those mechanisms; simply putting a synchronous library inside `async def` does not integrate it. Regular disk files generally cannot be treated as ordinary nonblocking sockets by asyncio. Their reads can wait on filesystem, disk or kernel work even when the calling API looks simple. Offloading a regular-file read typically uses threads, not a new universal async filesystem API.

When the loop calls synchronous `time.sleep`, the OS may deschedule the loop thread. Other OS threads can run, and the GIL may be released, but there is no loop-thread execution to dispatch its ready callbacks. When it calls native async sleep, a timer is arranged and the current task suspends. The loop can wait for or dispatch other work. When a thread performs the sleep instead, the loop is awaiting a completion notification from its executor bridge. These are three distinct control-flow paths.

```text
One ordinary loop thread, conceptual timeline (ms)
             0           10          20          30          40          50
blocking     [================ synchronous call =========================] resume
heartbeat    due---------due---------due---------due---------due----------runs late
native async start -> suspend...........................................resume
heartbeat               tick        tick        tick        tick        tick
thread       submit -> suspend..........................................resume
worker       [================ synchronous call =========================] result
heartbeat               tick        tick        tick        tick        tick
```

The timeline is an idealized drawing, not measured timestamps. The laboratory uses relative sleeps, so the heartbeat does not emit missed ticks retroactively. No timer guarantees exact dispatch time: OS scheduling, ready-queue load and other callbacks can all delay it.

## 4. Blocking operations and the responsiveness budget

### 4.1 Recognize the boundary

Blocking is relative to the execution unit. A call that waits on the OS or consumes CPU without giving the event loop control occupies the loop thread until it returns or raises. Some synchronous operations are so short that direct execution is sensible; offloading every addition, property access or dictionary lookup would add overhead and complexity. The decision depends on the worst credible operation time and the service's responsiveness budget, not just the `def` keyword.

| Operation inside a coroutine | Risk | Typical treatment |
|---|---|---|
| `time.sleep(0.05)` | Occupies loop thread for waiting period | `await asyncio.sleep(0.05)` |
| `Path.read_bytes()` or synchronous open/read | Disk/cache latency and payload memory | Bound payload, delegate when potentially slow |
| Synchronous HTTP request and response read | DNS/connect/TLS/server/read delays | Native async client when available; bounded thread adapter otherwise |
| Pure-Python parsing/feature extraction | CPU occupation and GIL contention | Measure; optimize algorithm; use bounded process pool for sufficiently large work |
| Native vectorized library | May release GIL, but call still occupies calling loop | Offload if long; verify native thread use and dependency contracts |
| Blocking `threading.Lock.acquire()` | Loop can wait for another thread, possibly one waiting on loop | Avoid contended blocking acquisition on loop; use appropriate ownership and async coordination |
| Synchronous logging handler | Disk or network stalls | Decouple through bounded logging architecture |
| `concurrent.futures.Future.result()` | Synchronous wait | `await` a wrapped future or `run_in_executor` result |

A synchronous HTTP client may block at DNS resolution, TCP/TLS setup, waiting for headers, reading a response or decoding the payload. Moving the entire operation into a worker can preserve loop responsiveness, but it still occupies one worker and may hold a connection. Prefer a maintained async client with explicit connection and operation limits for many independent requests. When using an existing synchronous SDK, verify documented thread-safety and timeouts; create and close the client at the appropriate owner boundary. Do not assume a timeout argument is an end-to-end deadline or that cancellation closes the worker's socket immediately. Limit response size and redirect destinations, validate untrusted URLs at the application boundary, never log secrets, and never run arbitrary external requests for this lesson. Actual HTTP APIs, retries and a local mock server belong to File 19.13.

### 4.2 Wrong patterns and corrected reasoning

These are fragments for code review, not instructions to execute against external systems:

```text
await time.sleep(0.05)        # first blocks, then TypeError: None is not awaitable
asyncio.to_thread(time.sleep(0.05))  # evaluates sleep BEFORE offloading
await asyncio.to_thread(time.sleep, 0.05)  # passes callable and argument
```

Likewise, `async def fetch(): return sync_client.get(...)` remains blocking. `await sync_client.get(...)` is not a fix: evaluation already happened. Wrapping such a function in `create_task` merely schedules that blocking work on the same loop. Passing an async function to `to_thread` is also usually wrong; its synchronous invocation returns a coroutine object that still needs an async owner. Do not pass `asyncio.sleep` to the thread pool as though it were ordinary `time.sleep`.

**Correctness before speed:** `asyncio.sleep(0)` yields cooperatively, which can make chunked computation friendlier to other tasks, but does not create a hard maximum scheduling delay, does not reduce CPU demand, and does not make arbitrary shared-state operations atomic. Splitting a loop into chunks only helps when each chunk has a bounded cost and the operation permits interruption between chunks. Do not use sleeps as a substitute for an Event, Barrier or other explicit synchronization when testing correctness.

## 5. Offloading APIs, lifecycle and context

### 5.1 API contracts

| Interface | Submission timing | Result/exception | Resource owner |
|---|---|---|---|
| `await asyncio.sleep(delay, result=None)` | Coroutine runs when driven | Optional result; cancellation can interrupt wait | Event loop/task |
| `asyncio.to_thread(func, /, *args, **kwargs)` | Coroutine starts when awaited/scheduled | Returns worker result or propagates worker failure to waiter | Default loop executor and application |
| `loop.run_in_executor(executor, func, *args)` | Submits during the synchronous call | Returns asyncio Future | Explicit executor owner, or loop default executor |
| `asyncio.create_task(coro)` | Schedules task (eager execution can alter timing) | Task result, exception or cancellation | Scheduling application |

`asyncio.to_thread` is the simpler interface for blocking I/O. It captures the context of the coroutine when that coroutine runs, and uses the default executor. It forwards keyword arguments. `run_in_executor` permits an explicit pool and positional arguments; use `functools.partial` to bind keyword arguments. Passing `None` chooses the loop's default executor. `loop.set_default_executor` accepts a `ThreadPoolExecutor` in 3.13; it changes the shared default for that loop, so do not silently replace it inside a library. The default worker count is version/environment dependent; it is not a queue-size setting. In CPython 3.13 the standard thread-pool default is based on `os.process_cpu_count()` with a cap, not a service-specific resource budget. Prefer explicit dedicated capacity for an expensive adapter. `asyncio.run` handles default-executor shutdown, which can delay return if workers are still busy. The custom pool is the application's responsibility.

An executor bridge moves a callable and arguments into an executor and connects the executor's outcome to a loop future; loop callbacks deliver readiness, then the awaiting task can resume. The caller sees an exception at the await point if the worker failed and the waiter is still observing it. An async wrapper can be cancelled independently of a worker that has already started. If no waiter remains, design a separate outcome/cleanup owner rather than assuming the failure is automatically surfaced.

### 5.2 Thread safety and context propagation

Most asyncio objects are not thread-safe. Do not set an asyncio Event, mutate a Future, or operate an asyncio Queue directly from a worker thread. Use `loop.call_soon_threadsafe(callback, *args)` to enqueue a callback to execute in the loop thread. For a result notification, that callback must account for a future that is already cancelled or settled. For synchronous workers, use `threading.Event`, `Lock` and thread-safe queues where appropriate. Avoid holding a thread lock across an `await`. Keep resource ownership simple: a blocking client with thread affinity must remain on its designated thread, or be replaced by a documented thread-safe adapter. Do not share a mutable request buffer unless its invariant is protected.

A `ContextVar` is useful for request identifiers and tracing metadata. Task creation usually copies context; `to_thread` propagates context into the worker. Changes to a variable binding in the worker's copied context do not automatically update the parent's binding. Context copies are shallow: a mutable object stored in a variable can still be shared. A raw `run_in_executor` call does not automatically carry the submitting task's context; if needed, use a fresh `contextvars.copy_context()` per submitted thread invocation and `ctx.run`. Never enter the same Context simultaneously in multiple threads. Do not try to pass a Context object to a process pool; pass explicitly serializable data. Do not use request context to smuggle credentials across trust boundaries.

### 5.3 GIL and CPU-intensive work

In conventional GIL-enabled CPython, threads performing pure-Python CPU work contend for interpreter execution. Offloading CPU work can allow the loop to run intermittently, but contention can still worsen loop latency. It does not guarantee parallel Python computation. Native code that releases the GIL and optional free-threaded builds change the possible CPU execution behaviour, not the requirement that a loop thread must return control. An `async def` containing a long CPU loop can block even on a free-threaded build. Process pools offer separate interpreters and address spaces at a serialization, startup and memory cost. Explicit spawn, importable worker functions, bounded inputs and a main guard reuse File 19.04/16. Avoid nested pools and oversubscribing BLAS/native thread pools. GPU execution and distributed workers are outside this lesson; do not assume a synchronous GPU API is loop-friendly.

## 6. Measure responsiveness rather than merely completion

A heartbeat is a small recurring coroutine that records a monotonic timestamp. It is an observation of how regularly the loop services a simple timer, not a proof of all I/O latency or a hard real-time scheduler. Let `t_i` be timestamps in seconds from `loop.time()`. Adjacent heartbeat gaps in ms are `g_i = 1000 * (t_i - t_(i-1))`. For a target interval P = 10 ms, a gap of 51 ms has 41 ms of excess gap relative to the target. This is not an absolute schedule-lateness metric: the relative sleep schedules its next interval from the current iteration. To measure deadline lateness, use an absolute monotonic target and record actual minus target, explicitly choosing whether missed ticks are skipped or coalesced.

Define operation latency `L = (end - start) * 1000` ms; it includes dispatch, waiting and resumption within the measurement boundary. Define per-trial maximum heartbeat gap `G = max(g_i)`; compare the median of five G values per mode, not the largest gap in the entire experiment. A median reduces sensitivity to a single outlier, but five repetitions do not establish a production tail percentile. Retain raw samples, min/max and settings. If P = 10 ms and G = 50 ms, the observed gap is 5 times the target, not a 5× slower underlying operation. Throughput for completed jobs is N/elapsed seconds; a single sleep plus ticker does not represent sustainable service throughput. Do not derive throughput from a heartbeat gap.

Example theoretical comparison: two independent 50 ms waits serially take about 100 ms excluding overhead; if scheduled concurrently they can finish in about 50 ms plus overhead. That is waiting-time overlap. A single 50 ms offloaded operation might still take 52 ms end to end due to submission and wake-up, while reducing the heartbeat maximum gap from 50 to 11 ms. Gap reduction is `(50 - 11)/50 * 100 = 78%`; operation latency increased 4%. Both can be true. A choice should satisfy the latency objective of the unrelated requests as well as that of the delegated operation.

Complexity: N finite jobs each with service cost C still perform N×C total work in an idealized operation-count sense. With W workers and independent waiting operations, a simple equal-duration wave model yields approximately `ceil(N/W) * C` wall duration plus overhead when no additional constraint binds. Admission width K can be lower than W. In the later finite wave coordinator, pending future references are O(K); input and retained output are O(N). Worker memory and payload sizes are separate. If K = 4 and each outstanding input is 256 KiB, the inputs alone account for at most 1 MiB under the assumption of one distinct retained payload per job; result buffers, copies, executor internals and worker stacks add overhead. This is an estimate, not RSS or a measured memory ceiling. If service rate is below arrival rate indefinitely, more capacity only delays overload; backpressure or rejection is required.

## 7. Laboratory setup and safety

Use a new learner-owned directory. Save the five complete Python blocks in §§8–12 as `heartbeat.py`, `cancellation.py`, `offload.py`, `bounded.py`, `test_lesson.py`. The text-fenced fragments in earlier sections are explanatory and are not separate executable files. Run in a terminal as ordinary scripts, not by pasting multiprocessing examples into a notebook or interactive REPL. No packages, credentials, root access or network connections are needed. CPython 3.13 is the supported instructional baseline; compare 3.14 documentation when migrating. Use a conventional runtime for reproducing the documented GIL assumptions.

Commands (Linux with GNU `timeout`; use equivalent process supervision on other OSs, not a shell command that kills unrelated processes):

```bash
python --version
python -c "import sys, sysconfig, os; print(sys.version, sysconfig.get_config_var('Py_GIL_DISABLED'), sys._is_gil_enabled(), os.process_cpu_count())"
python -m py_compile heartbeat.py cancellation.py offload.py bounded.py test_lesson.py
timeout -k 2s 25s python -X dev heartbeat.py
timeout -k 2s 25s python -X dev cancellation.py
timeout -k 2s 25s python -X dev offload.py
timeout -k 2s 25s python -X dev bounded.py
timeout -k 2s 25s python -X dev test_lesson.py
```

`-X dev` assists diagnostics; the heartbeat also explicitly enables asyncio debug mode. Debug mode and instrumentation add overhead. For production experiments repeat without debug and report both configurations separately. Save stdout/stderr, exit code and environment details; do not remove a failed test to make the output appear clean. The 25-second supervisor is a lab boundary, not a guarantee of clean termination on a hung system. Stop if unexpected processes, memory growth, or timeouts appear; inspect owned process/thread resources and do not broaden the workload automatically. Use small local fixtures and no external requests. The heartbeat deliberately blocks for 50 ms in a disposable experiment, never in a live service. Its default executor receives one operation at a time; context and file examples submit sequentially; the bounded runner uses a private two-thread pool and at most four outstanding futures. The process example uses one spawned worker and a maximum 500,000 loop iterations per input. The suite uses additional finite helper threads and tasks; it is not a proof of a global OS-thread ceiling. Gate waits have explicit bounds. Never increase these bounds to stress shared infrastructure. Ensure all owned workers finish before deleting fixtures or closing the application.

## 8. Guided laboratory A — Detect loop blocking with a heartbeat

**Difficulty:** Beginner–intermediate. **Prerequisites:** §§3–6 and `asyncio.Event`. **Objective:** compare identical 50 ms simulated waits while observing an independent 10 ms heartbeat. **Inputs:** three modes, five trials each, six gaps per trial. **Outputs:** operation duration, individual gaps, medians and debug records. **Contract:** start the heartbeat before the target operation, finish its six intervals, retrieve its outcome even on failure, and report only measured results. Mode must be one of the three declared values. Run under the lab supervisor. No CPU workload or real HTTP is simulated by the sleep itself.

```python
import asyncio
import logging
import statistics
import time
import traceback

MODES = ('blocking', 'native', 'thread')


async def trial(mode):
    if mode not in MODES:
        raise ValueError('unknown mode')
    loop = asyncio.get_running_loop()
    ready = asyncio.Event()
    marks = []
    stack = []

    async def beat():
        marks.append(loop.time())
        ready.set()
        for _ in range(6):
            await asyncio.sleep(0.01)
            marks.append(loop.time())

    ticker = asyncio.create_task(beat(), name='heartbeat')
    try:
        await ready.wait()
        start = loop.time()
        if mode == 'blocking':
            stack = traceback.extract_stack()[-3:]
            time.sleep(0.05)  # deliberately blocks: lab only
        elif mode == 'native':
            await asyncio.sleep(0.05)
        else:
            await asyncio.to_thread(time.sleep, 0.05)
        operation_ms = (loop.time() - start) * 1000
        await ticker
    finally:
        if not ticker.done():
            ticker.cancel()
        await asyncio.gather(ticker, return_exceptions=True)
    gaps = [(b - a) * 1000 for a, b in zip(marks, marks[1:])]
    return operation_ms, gaps, stack


class Capture(logging.Handler):
    def __init__(self):
        super().__init__()
        self.messages = []

    def emit(self, record):
        self.messages.append(record.getMessage())


async def main():
    loop = asyncio.get_running_loop()
    loop.slow_callback_duration = 0.025
    logger = logging.getLogger('asyncio')
    handler = Capture()
    old_level = logger.level
    logger.addHandler(handler)
    logger.setLevel(logging.WARNING)
    try:
        await asyncio.to_thread(lambda: None)  # warm executor outside trials
        rows = {mode: [] for mode in MODES}
        for i in range(5):
            order = MODES[i % 3:] + MODES[:i % 3]
            for mode in order:
                op, gaps, stack = await trial(mode)
                rows[mode].append((op, max(gaps)))
                print(f'{i+1} {mode}: operation={op:.3f} ms '
                      f'gaps={[round(x, 3) for x in gaps]}')
                if i == 0 and stack:
                    print('blocking-site instrumentation:', stack[-1].name,
                          stack[-1].lineno)
        for mode, samples in rows.items():
            print(f'{mode} median operation={statistics.median(x[0] for x in samples):.3f} '
                  f'median max gap={statistics.median(x[1] for x in samples):.3f}')
        slow = [m for m in handler.messages if 'took ' in m]
        print('slow callback records:', len(slow))
        for message in slow[:2]:
            print(message)
    finally:
        logger.removeHandler(handler)
        logger.setLevel(old_level)
        handler.close()


if __name__ == '__main__':
    asyncio.run(main(), debug=True)
```

Walkthrough:

1. `beat()` records an initial timestamp and signals readiness; `ready.wait()` makes initialization order explicit. Relative sleeps yield control during each interval. The heartbeat is a named owned task, not a background task forgotten by the caller.
2. The target call starts after readiness. The blocking branch records the known call site's stack just before the deliberate block; this tiny extra instrumentation is included in its measured latency. It then occupies the loop thread. The native branch awaits a timer and the thread branch awaits a worker. In all modes the intended waiting duration is 50 ms.
3. The operation's elapsed timer ends before awaiting the remaining heartbeat samples. The entire trial can take longer than the operation and differs by mode; do not label the operation timing as trial makespan.
4. The `finally` block retrieves heartbeat termination; a single exception or cancellation does not intentionally abandon it. This is a limited ownership example, not general repeated-cancellation protection.
5. Warm the default executor once before measuring. Rotate the three modes across five rounds to reduce fixed-order bias; keep all samples. Debug logging records task steps exceeding 25 ms, lower than the usual 100 ms threshold so the deliberate 50 ms call is visible. The captured record identifies the slow task step; the stack captured before the call locates the known source site. Neither is an asynchronous sampled stack of a production stall. The record may point to the await reached after the blocking call, so inspect the statements preceding that await.

Observed on a CPython 3.13.5 Linux conventional build, five trials per mode (debug enabled, warmed default executor):

| Mode | Median operation latency (ms) | Median of per-trial maximum heartbeat gaps (ms) |
|---|---:|---:|
| Blocking sleep | 50.144 | 50.707 |
| Native async sleep | 51.488 | 10.465 |
| Thread offload | 50.583 | 10.549 |

Five slow-step records were emitted in that run; the deliberate blocking branch produced approximately 50 ms warnings. Median maximum-gap reduction for thread offload relative to blocking was about 79.20%; its median operation latency was about 0.88% greater. Thus the offload protected responsiveness in this synthetic test, not underlying sleep speed. Actual values vary with OS scheduling, interpreter, debug overhead and machine load. Do not require other systems to reproduce exact values or force a strict faster-than assertion. The known blocking gap has a generous lower-bound test; native/thread timings are reported rather than assumed. The operation equivalence is a fixed requested waiting duration, not identical implementation overhead. No network, CPU, memory or production throughput measurement is inferred.

**Guided changes:** predict what happens if delay is 20 ms, then change all three delays together and remeasure. Keep the heartbeat interval fixed. Adjust the debug threshold only if explicitly recording the change. Restore the reference script, rerun the tests. As an independent trace, schedule two finite waiting coroutines before awaiting both, then await them sequentially; record result equality and timestamps. Do not rely on timing alone for task-order correctness; add an Event-controlled ordering test. For the heartbeat experiment submit the raw sample table, chart or text summary, operation and gap metrics, source line and explanation. Acceptance: six gaps per trial, all three modes, correct units and matching workload, no pending owned ticker at the end, and a defensible explanation of why operation and loop latency differ.

## 9. Guided laboratory B — Cancel the await, not the thread

**Difficulty:** Intermediate. **Objective:** show different lifecycles without arbitrary sleeps. **Input:** one bounded synchronous worker with an explicit release event. **Output:** three Boolean observations. **Contract:** worker signals entry through the loop, blocks only on a finite thread event wait, and records that it returned normally when released. The async owner cancels only after start has been acknowledged. Always release the gate during cleanup. The worker is part of the default executor, joined at runner shutdown.

```python
import asyncio
import threading


async def observe_cancellation():
    loop = asyncio.get_running_loop()
    started = asyncio.Event()
    finished = asyncio.Event()
    release = threading.Event()
    returned = threading.Event()

    def worker():
        loop.call_soon_threadsafe(started.set)
        try:
            if not release.wait(2):
                raise TimeoutError('worker gate expired')
            returned.set()
            return 42
        finally:
            loop.call_soon_threadsafe(finished.set)

    task = asyncio.create_task(asyncio.to_thread(worker), name='offload')
    try:
        await asyncio.wait_for(started.wait(), 1)
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            cancelled = task.cancelled()
        else:
            raise AssertionError('cancellation not observed')
        still_running = not finished.is_set() and not returned.is_set()
        release.set()
        await asyncio.wait_for(finished.wait(), 2)
        return cancelled, still_running, returned.is_set()
    finally:
        release.set()
        if not task.done():
            task.cancel()
        await asyncio.gather(task, return_exceptions=True)


if __name__ == '__main__':
    print('await cancelled, worker still running, worker returned:',
          asyncio.run(observe_cancellation()))
```

Sequence:

```text
loop task          worker thread
schedule ----------> enter worker
started event <----- call_soon_threadsafe
cancel waiter       waits on release (still running)
await -> CancelledError
release -----------> returns 42; schedules finished notification
finished observed <- notification
runner exits after default executor shutdown
```

The worker's `release.wait(2)` is a finite lab safeguard, not a forced kill. The `asyncio.Event` notifications are scheduled on the loop through its thread-safe API. `task.cancel()` is a request; awaiting the task observes its cancellation. At the controlled observation point, neither the completion event nor the worker's success flag is set. The worker can continue after cancellation and produce side effects. The owner explicitly releases it, then observes completion. Its return value is no longer available through the cancelled task. This demonstration tracks completion through a separate channel; it does not implement general recovery of lost worker exceptions. The `finally` always releases the gate, and runner shutdown owns the worker join even if a wait fails. Normal success, observed `(True, True, True)`, means the await was cancelled, the worker was still running at the observation point, and it later returned. If the start wait expires, the test fails rather than asserting success; a severely delayed runtime may need a carefully justified larger lab deadline.

**Practice:** add a cooperative worker stop signal and an explicit acknowledgement of stop, without using `time.sleep` to guess when a worker started. Compare worker finish with waiter cancellation. Explain why a database write might still commit after a client disconnects; propose idempotency and a job-status record rather than blindly retrying. Do not suppress caller cancellation except in this intentional test observer; a real owner normally cleans up and re-raises. A timeout can cancel the waiting coroutine, but cannot promise immediate stop of an arbitrary synchronous operation. Distinguish client-facing timeout from an actual execution deadline and worker-resource release. Structured cancellation and timeout composition are covered next.

## 10. Guided laboratory C — File I/O, context and CPU boundaries

**Difficulty:** Intermediate. **Objective:** exercise context propagation, bounded file reading and explicit process-executor integration. **Inputs:** caller-owned temporary UTF-8 file up to 4096 bytes; `ContextVar` with synthetic identifier; integer n between 0 and 500,000. **Output:** context tuple, file string and sum of squares. **Contracts:** worker functions are ordinary callables, file closes on read or decode failure, process worker import-safe, no external traffic, explicit pools joined outside the running loop. The example performs no timing comparison; local disk cache can make a file read very fast, so this establishes API correctness rather than I/O speedup.

```python
import asyncio
import contextvars
import tempfile
import threading
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
from pathlib import Path
import multiprocessing as mp

REQUEST = contextvars.ContextVar('request', default='unset')


def read_small(path):
    # Only caller-owned fixtures in this lab, never untrusted paths.
    with path.open('rb') as stream:
        data = stream.read(4097)
    if len(data) > 4096:
        raise ValueError('fixture exceeds 4096 bytes')
    return data.decode('utf-8')


def context_probe():
    before = REQUEST.get()
    REQUEST.set('worker-change')
    return before, threading.get_ident()


async def probe(pool):
    loop = asyncio.get_running_loop()
    token = REQUEST.set('job-17')
    try:
        native = threading.get_ident()
        propagated, thread_id = await asyncio.to_thread(context_probe)
        # A fresh context for this executor call; do not share a Context.
        raw = await loop.run_in_executor(pool, context_probe)
        context = contextvars.copy_context()
        copied = await loop.run_in_executor(pool, context.run, context_probe)
        return propagated, raw[0], copied[0], REQUEST.get(), thread_id != native
    finally:
        REQUEST.reset(token)


def cpu_sum(n):
    if type(n) is not int or not 0 <= n <= 500_000:
        raise ValueError('n out of range')
    return sum(i * i for i in range(n))


async def cpu_example(pool, n):
    return await asyncio.get_running_loop().run_in_executor(pool, cpu_sum, n)


async def main(thread_pool, process_pool, path):
    print('context:', await probe(thread_pool))
    print('file:', await asyncio.to_thread(read_small, path))
    result = await cpu_example(process_pool, 100_000)
    assert result == 99_999 * 100_000 * 199_999 // 6
    print('process result:', result)


if __name__ == '__main__':
    with tempfile.TemporaryDirectory() as directory:
        path = Path(directory) / 'fixture.txt'
        path.write_text('local fixture', encoding='utf-8')
        with ThreadPoolExecutor(max_workers=1) as threads:
            with ProcessPoolExecutor(max_workers=1,
                                     mp_context=mp.get_context('spawn')) as processes:
                asyncio.run(main(threads, processes, path))
```

Trace: the synchronous script creates the temporary fixture and explicit thread/process pools before entering the runner (process workers start when submitted). The coroutine first calls `probe`. The default executor receives a context-aware call, the fresh private thread receives an ordinary executor call, and then the explicitly copied context is used in a separate submission. The worker changes its binding, but the parent still sees its own value. A reused raw executor worker can retain thread-local/context state from earlier calls; do not assume its value is always `unset`. This particular test uses a fresh one-thread pool. The default executor thread is different from the loop thread. The file read is bounded by reading one extra byte, closing the handle, and rejecting oversize content. The file is a trusted fixture; a byte bound is not a time bound for a FIFO, device, remote filesystem or adversarial path. The CPU sum is ordinary Python in a spawned process, returned through the executor future. The synchronous owner joins the custom pools after the loop finishes, then deletes the fixture. The default executor is closed by the runner. No blocking pool shutdown is intentionally invoked while serving other async requests.

Observed output:

```text
context: ('job-17', 'unset', 'job-17', 'job-17', True)
file: local fixture
process result: 333328333350000
```

Independent correctness oracle: `sum(i*i for i in range(n)) = (n-1)*n*(2*n-1)/6` for positive n, and zero at n=0. The integer formula evaluates to 333328333350000 for n=100000. The example asserts the formula before printing. Time complexity is O(n) arithmetic iterations, constant number of accumulated Python objects aside from their integer sizes; process transfer uses small scalar data. Do not conclude from one successful call that a process is faster; benchmark representative batches separately, including startup and repeated use as in File 19.04.

**Extension:** create an empty fixture, an invalid UTF-8 fixture, and an oversize fixture. Define the error contract before testing. Replace `read_small` with a trusted synchronous SDK adapter in a design diagram only; include call/response bounds, per-operation timeout semantics, thread-safety, client ownership and error reporting. To test actual HTTP in this curriculum, wait for the authorized mock-server lesson. Do not send a real request or use production data.

## 11. Guided laboratory D — Bounded executor admission

**Difficulty:** Intermediate–advanced foundations. **Objective:** offload finite synchronous jobs without confusing worker count with queue limits. **Inputs:** tuple/list of at most 16 integer job values (0–1000), wave width 1–4, optional bounded failure selector. **Output:** input-order outcomes `(job, status, result_or_error)`, peak outstanding wrapper count and separately measured peak active workers. **Contract:** one private executor, one batch invocation at a time; no shared producer. At most width futures submitted per wave; max two active workers in `run`. Snapshot input before first await so a caller's later loop-thread mutation does not change job membership; callers must not concurrently mutate the source list from other threads during validation/snapshot. Ordinary domain failure becomes a recorded result; unexpected exceptions abort. The application owner joins the executor outside the loop even on failure. No asynchronous queue or long-lived shared admission controller is implemented here; File 19.11 covers those designs.

```text
bounded input snapshot (N <= 16)
      | wave of <= K=4 submits
      v
explicit ThreadPoolExecutor (W=2)
      | W active, remainder queued; all wave outcomes observed
      v
ordered result records -> next wave only after completion
      | failure/cancel: stop admission; cancel wrappers; propagate
      v
synchronous owner joins pool outside asyncio.run
```

```python
import asyncio
import contextvars
import threading
import time
from concurrent.futures import ThreadPoolExecutor


class JobFailure(Exception):
    pass


class Activity:
    def __init__(self):
        self.lock = threading.Lock()
        self.active = self.peak = 0

    def run(self, job, fail):
        with self.lock:
            self.active += 1
            self.peak = max(self.peak, self.active)
        try:
            time.sleep(0.005)
            if job == fail:
                raise JobFailure('injected job failure')
            return job * job
        finally:
            with self.lock:
                self.active -= 1


async def batch(pool, jobs, width, activity, fail=None):
    # One caller owns this private executor; no concurrent batch invocations.
    if type(width) is not int or not 1 <= width <= 4:
        raise ValueError('width must be 1..4')
    if not isinstance(jobs, (tuple, list)) or len(jobs) > 16:
        raise ValueError('use at most 16 jobs in a tuple/list')
    jobs = tuple(jobs)  # snapshot before the first suspension
    if fail is not None and (type(fail) is not int or not 0 <= fail <= 1000):
        raise ValueError('invalid failure selector')
    if any(type(j) is not int or not 0 <= j <= 1000 for j in jobs):
        raise ValueError('invalid job')
    loop = asyncio.get_running_loop()
    outcomes = []
    peak = 0
    for offset in range(0, len(jobs), width):
        pending = []
        try:
            for job in jobs[offset:offset + width]:
                ctx = contextvars.copy_context()
                pending.append(loop.run_in_executor(pool, ctx.run,
                                                    activity.run, job, fail))
            peak = max(peak, len(pending))
            results = await asyncio.gather(*pending, return_exceptions=True)
            for job, result in zip(jobs[offset:offset + width], results):
                if isinstance(result, JobFailure):
                    outcomes.append((job, 'failed', str(result)))
                elif isinstance(result, BaseException):
                    raise result
                else:
                    outcomes.append((job, 'ok', result))
        except BaseException:
            # Abort this batch; no further submissions. Await wrapper outcomes.
            # This is not proof of worker termination: outer owner joins pool.
            for future in pending:
                future.cancel()
            await asyncio.gather(*pending, return_exceptions=True)
            raise
    return outcomes, peak


def run(jobs, width, fail=None):
    activity = Activity()
    # Shutdown waits OUTSIDE the event-loop lifetime; one exclusive owner.
    with ThreadPoolExecutor(max_workers=2, thread_name_prefix='lesson08') as pool:
        outcomes, peak = asyncio.run(batch(pool, jobs, width, activity, fail))
    return outcomes, peak, activity.peak, activity.active


if __name__ == '__main__':
    print(run(tuple(range(6)), 3, fail=2))
```

The worker uses a lock to update the active-count invariant. The lock is held only during short worker bookkeeping; it is not held during sleep or await. All shared `Activity` updates are protected; the owner reads final counters after executor shutdown. Each wave creates independent context copies. The `gather` call waits for the whole wave and returns exceptions as values for deliberate classification. Ordinary domain failures are explicitly represented. Unexpected exceptions and cancellation must be propagated; the broad cleanup handler re-raises, never converts them into success. On abort, wrapper cancellation and retrieval do not guarantee running worker termination. No new waves are admitted and the outer synchronous owner waits for worker completion before returning. If more than one unexpected failure occurs, this limited coordinator raises the first one encountered in input order; it does not preserve a full multi-error report. Repeated cancellation and noncooperative blocking workers require stronger ownership policies, taught later. Never copy this single-owner batch into a live shared service as an unlimited concurrency API.

Normal output for six jobs and injected failure on 2:

```text
([(0, 'ok', 0), (1, 'ok', 1), (2, 'failed', 'injected job failure'),
  (3, 'ok', 9), (4, 'ok', 16), (5, 'ok', 25)], 3, 2, 0)
```

The configured width was 3; observed outstanding wrapper peak was 3, active worker peak was 2, active count after shutdown was 0. The pending-count metric counts submitted wrapper futures in the wave, including ones that may have completed before collection. It is a conservative bound on unobserved work, not an internal executor queue-size measurement. The worker peak is separately instrumented. For N=6 and K=3, two waves occur. A wave may underutilize the pool if one job straggles while its siblings finish. A rolling bounded window can improve utilization but needs more lifecycle management (File 19.03). The batch retains all results, O(N) memory; bounding K alone cannot make unbounded result retention safe. Here N is limited to 16, and all job values are small.

**Important cancellation trap:** consider an async semaphore surrounding `await to_thread(...)`. If the waiter is cancelled, its context manager can release a permit even though its worker is still running. New requests can acquire permits and submit additional jobs, so the claimed limit on actual underlying work may no longer hold. A robust long-lived adapter owns real worker completion, not merely waiter lifetime, and closes admission during shutdown. It can track executor futures independently and release a permit only once underlying work has truly finished; also cap queued requests and payloads. This lesson's finite wave design avoids further submission after an aborted batch, rather than claiming a shared cancellation-safe admission API. Do not retry an operation simply because its waiter timed out.

**Practice:** predict the effect of widths 1, 2, 4 with W=2, then verify outcomes, bounds and cleanup. Add one gate-controlled unexpected failure, check no later wave is admitted, and compare all results to a sequential implementation without relying on completion order. Explain why a larger wave width can increase retained work without increasing actual worker capacity. Record input, outputs, test commands, traces and exception classification.

## 12. Automated verification — correctness before measurement

**Difficulty:** Intermediate. **Purpose:** verify semantic contracts independently of speed assumptions. **Setup:** all four scripts saved next to the test file. The suite exercises twelve finite batch configurations, invalid input, ordinary and unexpected failures, cancellation, context, file resource handling, CPU correctness, debug records, and owned thread cleanup. `IsolatedAsyncioTestCase` creates a separate loop for async tests. Some tests use helper threads to drive synchronous script owners; these are finite, not a recommended nested-executor service design. Custom pool context managers inside async tests are only used with short finite jobs and no competing service traffic; the actual batch owner shuts down outside the loop. Run via the lab supervisor.

```python
import asyncio
import tempfile
import threading
import unittest
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

from heartbeat import trial
from cancellation import observe_cancellation
from offload import probe, read_small, cpu_sum, REQUEST
from bounded import Activity, batch, run


class LessonTests(unittest.IsolatedAsyncioTestCase):
    async def test_heartbeat_samples(self):
        for mode in ('blocking', 'native', 'thread'):
            op, gaps, _ = await trial(mode)
            self.assertEqual(len(gaps), 6)
            self.assertGreaterEqual(op, 40)
            self.assertTrue(all(g >= 0 for g in gaps))
            if mode == 'blocking':
                self.assertGreaterEqual(max(gaps), 40)
        # No strict native/thread speed threshold: scheduler noise is possible.

    async def test_debug_record(self):
        loop = asyncio.get_running_loop()
        old = loop.slow_callback_duration
        loop.slow_callback_duration = 0.025
        try:
            with self.assertLogs('asyncio', level='WARNING') as logs:
                await trial('blocking')
            self.assertTrue(any('took ' in line for line in logs.output))
        finally:
            loop.slow_callback_duration = old

    async def test_invalid_mode(self):
        with self.assertRaises(ValueError):
            await trial('invalid')

    async def test_cancellation(self):
        self.assertEqual(await observe_cancellation(), (True, True, True))

    async def test_context(self):
        with ThreadPoolExecutor(max_workers=1) as pool:
            self.assertEqual(await probe(pool),
                             ('job-17', 'unset', 'job-17', 'job-17', True))
        self.assertEqual(REQUEST.get(), 'unset')

    async def test_file(self):
        with tempfile.TemporaryDirectory() as d:
            path = Path(d) / 'input.txt'
            path.write_text('hello', encoding='utf-8')
            self.assertEqual(await asyncio.to_thread(read_small, path), 'hello')
            path.write_bytes(b'x' * 4097)
            with self.assertRaises(ValueError):
                await asyncio.to_thread(read_small, path)
            path.unlink()
            with self.assertRaises(FileNotFoundError):
                await asyncio.to_thread(read_small, path)

    async def test_batch_configurations(self):
        for n in (0, 1, 6, 16):
            for width in (1, 2, 4):
                with self.subTest(n=n, width=width):
                    rows, peak, active_peak, active = await asyncio.to_thread(
                        run, tuple(range(n)), width)
                    self.assertEqual(rows, [(j, 'ok', j*j) for j in range(n)])
                    self.assertLessEqual(peak, width)
                    self.assertLessEqual(active_peak, min(2, width))
                    self.assertEqual(active, 0)

    async def test_domain_failure(self):
        rows, _, _, active = await asyncio.to_thread(run, (1, 2, 3), 2, 2)
        self.assertEqual(rows, [(1, 'ok', 1), (2, 'failed',
                         'injected job failure'), (3, 'ok', 9)])
        self.assertEqual(active, 0)

    async def test_invalid_batch(self):
        with ThreadPoolExecutor(max_workers=1) as pool:
            for jobs, width in [((1,), 0), ((1,), True), ((1,), 5),
                                (range(2), 1), ((1,) * 17, 1),
                                ((-1,), 1), ((True,), 1), ((1001,), 1)]:
                with self.subTest(jobs=jobs, width=width):
                    with self.assertRaises(ValueError):
                        await batch(pool, jobs, width, Activity())

    async def test_unexpected_failure(self):
        class Broken(Activity):
            def run(self, job, fail):
                if job == 1:
                    raise RuntimeError('unexpected')
                return super().run(job, fail)
        activity = Broken()
        with ThreadPoolExecutor(max_workers=2) as pool:
            with self.assertRaisesRegex(RuntimeError, 'unexpected'):
                await batch(pool, (0, 1, 2), 2, activity)
        self.assertEqual(activity.active, 0)

    def test_cancelled_batch_no_next_wave(self):
        release = threading.Event()
        entered = threading.Event()
        seen = []

        class Gated(Activity):
            def run(self, job, fail):
                seen.append(job)  # single worker, read only after join
                entered.set()
                if not release.wait(2):
                    raise TimeoutError('gate expired')
                return super().run(job, fail)

        async def scenario(pool):
            task = asyncio.create_task(batch(pool, (0, 1, 2), 1, activity))
            try:
                self.assertTrue(await asyncio.to_thread(entered.wait, 1))
                task.cancel()
                with self.assertRaises(asyncio.CancelledError):
                    await task
            finally:
                release.set()
                if not task.done():
                    task.cancel()
                await asyncio.gather(task, return_exceptions=True)

        activity = Gated()
        with ThreadPoolExecutor(max_workers=1) as pool:
            asyncio.run(scenario(pool))
        self.assertEqual(seen, [0])
        self.assertEqual(activity.active, 0)

    def test_cpu_contract(self):
        self.assertEqual(cpu_sum(4), 14)
        for n in (-1, True, 500001):
            with self.assertRaises(ValueError):
                cpu_sum(n)

    async def test_owned_threads(self):
        await asyncio.to_thread(run, (1, 2), 2)
        self.assertFalse(any(t.name.startswith('lesson08') for t in threading.enumerate()))


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Expected: all 13 test methods pass in a supported environment. The twelve batch subtests verify independent expected rows and upper bounds across empty, single and full-size inputs. The invalid inputs reject unsupported job containers, invalid values and widths. The direct CPU contract checks a known small answer and invalid values. The process example's assertion verifies the actual spawned result separately from the test method for the pure function. The cancelled-batch test uses one worker and an explicit gate: after the owner observes cancellation it releases the worker, joins the private pool outside the loop, and checks that only job 0 entered the worker. This is a concrete proof of no next-wave admission in that controlled scenario, not a proof of arbitrary repeated cancellation. The heartbeat test avoids universal latency targets for native or thread modes; the slow-callback test asserts that the known deliberate block produces a diagnostic record. On a severely loaded machine, a gate can expire; treat that as a failed or inconclusive run to investigate, not a success. `threading.enumerate()` checks the named private threads, not every OS descriptor, process or allocation. Process-pool shutdown is exercised normally, not forcibly. The fixture file tests verify missing-file and oversized-content failure, not exhaustive filesystem permission/security behaviour.

**Test integrity exercise:** copy scripts to a separate disposable directory. Intentionally reverse the ordered output in the copy of `bounded.py`. Run the same suite and predict which test fails. Preserve failing evidence, restore original code, and rerun unchanged tests. Do not delete, skip, weaken or mock away an assertion to make a defect pass. A negative control is evidence that an oracle catches a specific defect; it is not exhaustive validation. Check exit status as well as console text.

## 13. Production-oriented diagnosis and architecture decisions

### 13.1 Diagnose a slow loop systematically

1. Define the symptom precisely: requests time out? Heartbeat gaps grow? Worker queue waits rise? A single request is slow while others remain responsive? Record a monotonic trace and workload boundaries. A slow remote service and a blocked loop are different failures.
2. Reproduce in a small authorized environment using equivalent inputs. Keep CPU, worker limits, debug mode, payload size and repetitions fixed. Check correctness and error rates before comparing latencies.
3. Enable asyncio debug mode in a controlled run and set an appropriate `slow_callback_duration` (seconds). Slow callback/task-step logs identify long stretches of loop-thread execution, not necessarily the exact call that caused them. Name tasks and add bounded logs around suspected operations. A logging handler can itself block, so use local bounded diagnostics or a dedicated logging owner. Avoid logging payloads and secrets.
4. Examine the stack and source around the indicated task. `Task.get_stack()`/`print_stack()` can inspect suspended tasks from a functioning loop but cannot run on that loop while it is blocked. Use the bounded stack diagnostics from File 19.05 when independent thread stack evidence is needed; never assume a stack snapshot alone proves a deadlock. The lab captures its known call site explicitly. Production sampling/profiling and tracing are deferred to Module 21.
5. Classify each suspect call: synchronous waiting, native async waiting, pure-Python computation, native computation or mixed. Check library contract and actual version. Watch for hidden synchronous logging, DNS/default executor contention, connection-pool waits and serialization.
6. Form one hypothesis and change one boundary: use a native async API, offload a blocking callable, shrink a CPU chunk, move coarse CPU work into a process, or simplify the synchronous design. Establish admission and ownership before increasing concurrency. Rerun equivalent inputs and failure tests.
7. Compare operation latency and loop gap, queue wait, errors and resource usage. Report the distributions and limits, not a universal speedup. Roll back if correctness, resource budget or responsiveness worsens. Measure under representative load before production rollout; five synthetic trials do not define an SLO.

| Symptom | Likely hypothesis | First evidence and action |
|---|---|---|
| All unrelated requests and heartbeat stop together | Synchronous call or CPU step on loop | Slow-step log, source trace; isolate and delegate or replace |
| Heartbeat normal but offloaded call slow | Worker queue, downstream or OS wait | Measure submission-to-start and worker service time; check admission and dependency |
| Heartbeat worsens when CPU threads grow | GIL or CPU scheduling contention | Compare process, native and sequential designs; check CPU quota |
| Timeout returned but side effect occurs later | Running worker survived cancellation | Check worker completion and operation identity; reconcile instead of blind retry |
| Shutdown hangs | Worker waiting on unbounded external resource or executor cycle | Stop admission, verify real I/O timeouts, inspect owned resources and completion signals |
| Context identifier missing/wrong | Raw executor call or reused worker context | Copy context per submission; pass explicit process metadata; verify no secret leakage |
| Coroutine was never awaited warning | Unowned coroutine or async callable passed to sync adapter | Trace construction, await/schedule or explicitly close unused coroutine |
| Work stalls after a lock acquisition | Blocking lock or nested worker wait | Inspect ownership and dependency cycles; avoid blocking the loop or waiting on same saturated executor |

### 13.2 Choose the execution model

| Situation | Default candidate | Conditions / trade-offs |
|---|---|---|
| Small single CLI request | Simple synchronous code | Minimal complexity; responsiveness of unrelated loop tasks not required |
| Many independent network waits | Native async API | Connection/time/capacity limits, cancellation semantics, resource cleanup |
| Legacy blocking I/O inside async service | Dedicated bounded thread adapter | Thread safety, finite I/O timeouts, worker ownership, context propagation |
| Long pure-Python CPU computation | Bounded process pool | Importable functions, serialization, startup and memory overhead, worker lifetime |
| Long native computation that releases GIL | Bounded thread offload candidate | Actual dependency/GIL evidence, native worker limits and benchmark |
| Tiny CPU calculation | Execute inline | Measured worst-case cost stays within responsiveness budget |

Use a decision record: input characteristics, expected worst credible duration, dependency API, selected boundary, why alternatives rejected, queue/worker/connection budgets, timeout and cancellation contracts, result integrity, monitoring and rollback. Do not use thread counts as a request-rate limit. A downstream API can have separate requests-per-second/token limits; concurrency limits alone cannot enforce them. Do not expose arbitrary callable execution to untrusted clients. Avoid loading large models into every process without memory-budget evidence. The lifecycle must follow the resource owner, not individual HTTP clients disconnecting.

### 13.3 Industry scenarios

**Retrieval pipeline:** an async service schedules independent remote retrieval calls using native clients; a legacy document parser with blocking disk operations is delegated to bounded threads; large pure-Python transformations may use a process pool. A caller deadline does not automatically stop already-running parsing; the adapter owns completion, closes the file, and discards or reconciles late results. Bound input document size and retained results. Track loop lag, queue wait, actual worker duration, failures and cancellation outcomes separately.

**Agent tool orchestration:** a synchronous third-party SDK might perform blocking HTTP and retry internally. An async wrapper alone is not enough. Read documented SDK timeouts, thread safety and retry behaviour. Choose a dedicated bounded adapter or a native async SDK. Keep request trace metadata, avoid sharing mutable tool state, and do not log prompts or credentials. On cancellation, reconcile possible external side effects and enforce idempotency where possible. A cancelled waiter is not proof the tool did not execute.

**Async inference gateway:** request coordination and streaming may be native asynchronous while tokenization and CPU preprocessing are synchronous. Even a library that releases the GIL can block the loop thread during a call. Measure preprocessing and downstream waiting separately. A process pool might be unsuitable for large model state; measure serialization, memory and startup. Avoid claiming an async wrapper accelerates GPU or model execution. Pick the least complex design that meets the actual latency/resource budget.

### 13.4 Version and platform boundaries

`asyncio.to_thread` exists since 3.9; `run_in_executor`, monotonic loop clocks and debug mode are available on the 3.13 baseline. `asyncio.run` accepts a coroutine in 3.13; 3.14 broadens the accepted input to an awaitable. In 3.14 executor options and task scheduling parameters have evolved; avoid assuming newest-only APIs on 3.13. The 3.13 `ThreadPoolExecutor` default-worker calculation differs from earlier versions. Explicit pool sizes avoid silent changes in capacity. Windows and macOS may have different event-loop backends, process startup costs and scheduling. CPython 3.13 free-threaded support is optional/experimental, with dependency compatibility caveats. CPython 3.14's free-threaded build is supported but optional; inspect build and runtime GIL state rather than inferring from version. The examples were run on Linux conventional CPython 3.13.5, not on those other configurations. Asyncio objects retain thread-affinity concerns even when Python threads can run in parallel. In notebooks use an existing loop's top-level await if supported; do not nest `asyncio.run` in the loop thread or paste spawn-dependent code into an interactive prompt. Reproduce as ordinary script files first.

## 14. Independent practical exercises (no complete solutions)

Use §7 setup, local synthetic workloads, standard library and the same safety boundaries. Each exercise requires a brief design record, source, test files, exact commands, environment, predicted and actual results, failure analysis, and a short no-AI retest after a change. Apply explicit bounds and cleanup even on failure. If a required test cannot be executed, document it as pending rather than marking it passed. No external services or credentials. The listed limits are instructional budgets, not production defaults.

### Exercise 1 — Repair a blocking async status service

**Difficulty:** Beginner–intermediate. **Prerequisites:** §§3–8. **Problem:** an async status coroutine calls a synchronous 50 ms wait and delays a monitoring ticker. Design a finite mock status service with a ticker and four independent status jobs; compare sequential awaiting, concurrent blocking tasks and native concurrent waiting. Return input-order records and separately record completion timestamps. Use at most four application job tasks; one ticker; five trials per variant. Expected values are deterministic squares of job IDs. No arbitrary sleep-based synchronization except the workload and heartbeat themselves.

**Implementation guidance:** first write the simplest sequential oracle, then schedule finite tasks, then replace the blocking wait. Hint 1: ensure the ticker starts before the workload. Hint 2: task creation alone does not make blocking calls nonblocking. Hint 3: use monotonic gaps and gather results; preserve cleanup on failure. Compare equivalent inputs and timing boundaries. Test empty/single/four jobs, invalid mode, injected domain error, and ticker termination after an error. Report median operation/batch durations and median maximum gaps; a native mode need not meet a universal threshold. Acceptance: correct outcomes, five raw samples per variant, no abandoned ticker, and a reasoned diagnosis from logs. Explain why the concurrent blocking variant can still serialize work on a single loop. Submit before/after code and failure-path trace.

### Exercise 2 — Context-aware local file adapter

**Difficulty:** Intermediate. **Prerequisites:** §§4–5,10. **Problem:** a legacy parser reads caller-owned UTF-8 fixture files synchronously. Design a bounded async adapter that returns `(request_id, parsed_length)` while retaining context and preventing oversized reads. Use at most 8 inputs, 4096 bytes per input, two workers and an admission width of two. Use a temporary directory, no path supplied by an untrusted source; reject invalid content and missing file. Close all handles before deleting the directory. Define whether errors are per-job results or batch failures and justify the choice.

**Hints:** (1) keep synchronous reading and parsing together under the worker's resource ownership; (2) copy context separately for each submission; (3) verify context binding and output independently, including different IDs across consecutive requests. Compare sequential vs delegated operation latency and loop responsiveness, not supposed disk speed; cache effects must be disclosed. Tests: empty, exactly 4096 bytes, 4097 bytes, missing file, malformed UTF-8, cancellation while a gated worker is active, no further admission after abort. Use a finite release gate and wait for actual worker completion before cleanup. Acceptance: input limits enforced, expected lengths, correct request ID per outcome, no leaked owned worker, and no invented performance claim. Submit a resource-ownership diagram and error contract.

### Exercise 3 — Cancellation-aware bounded legacy tool coordinator

**Difficulty:** Advanced foundations. **Prerequisites:** §§5,9,11–12 and Files 19.03/06. **Problem:** an adapter exposes a finite batch of synthetic side-effecting synchronous tools. Design an owner that tracks job states independently of async waiters. Each worker increments a protected completion record exactly once per successful invocation; cancellation must not cause an automatic duplicate retry. Use at most 12 jobs, 2 workers, 3 outstanding submissions, gate waits ≤2 seconds, a 25-second outer supervisor. Distinguish not admitted, submitted, running, finished, failed and waiter cancelled. Do not claim exactly-once distributed effects; this is a local in-memory experiment.

**Guidance:** start with the state-machine and invariants. Hint 1: a waiter and an executor future have independent lifetimes. Hint 2: an event confirms worker entry; a separate completion notification confirms exit. Hint 3: stop admission on owner abort and join the actual pool before marking the batch closed. Decide how to collect a worker error after its waiter has cancelled. Test normal and empty batch, invalid input, pending cancellation when a worker is gated, running cancellation, injected failure, no new work after closure, no duplicate completion and owned-worker cleanup. Do not introduce full TaskGroup/async queue implementation yet. Acceptance: explicit bounded resource accounting, reproducible state trace, cancellation propagated to the owner, actual worker outcome reconciled, and unchanged correctness tests detect an intentionally wrong admission policy. Submit state diagram, design trade-offs and negative-control test evidence.

### Exercise 4 — CPU preprocessing boundary decision

**Difficulty:** Advanced foundations. **Prerequisites:** §§5–6,10,13 and Files 19.02/04/14/16. **Problem:** an async retrieval service performs a bounded pure-Python feature calculation. Compare a direct loop call, thread delegation and explicit spawn process delegation; use four inputs, n ≤500000, at most two workers, at most two outstanding operations, and the same deterministic formula oracle. Measure loop gaps and operation/batch timing, including fresh pool startup separately from reused pool execution. Record GIL/build and quota. Do not execute fork or install native/GPU dependencies. Explain CPU contention and serialization cost. Do not assume a speedup.

**Hints:** top-level importable worker, main guard, one owner for each pool, controlled heartbeat and equivalent inputs. Test zero, maximum allowed, invalid input, worker failure and cleanup. Verify results before comparing performance. Retain at least five samples per mode if the total lab duration remains inside the declared supervisor; otherwise use smaller inputs or explicitly report fewer samples. Acceptance: formula equivalence, bounded execution, honest comparison with equal timing boundaries, and justified model choice (including selecting simple synchronous or inline execution if warranted). Submit the decision record and raw timing evidence. Full profiling, memory measurement and production performance regressions belong to Module 21.

## 15. Knowledge assessment and mastery evidence

Answer without copying the lesson. Trace or code where asked. Use your own words and independently run at least one changed implementation. A suggested gate is 12/15 conceptual answers correct plus all required practical correctness, boundedness, cancellation and evidence checks. A failed safety/correctness invariant cannot be offset by a high theory score. This is a proposed lesson gate, not an approved stage completion standard.

1. Explain why `async def` does not make every statement asynchronous.
2. Explain why `await time.sleep(...)` blocks before it raises.
3. Draw a timeline for direct blocking sleep, native async sleep and offloaded sleep on a single event loop.
4. Distinguish operation latency, heartbeat gap and absolute deadline lateness.
5. When can an await expression complete without yielding?
6. Explain why scheduling two independent coroutines differs from awaiting one and then creating the second.
7. Compare when `to_thread` and `run_in_executor` submit work and which executor they use.
8. Explain why `max_workers=2` alone does not bound outstanding work.
9. A cancelled async waiter wraps a running write. What can still happen, and what must the owner do?
10. How can a worker safely notify an asyncio Event, and why is direct access unsafe?
11. Compare `to_thread` context propagation with raw executor submission. What happens if the context contains a mutable object?
12. A 10 ms heartbeat has a 51 ms maximum gap; calculate excess gap and explain why it is not remote service latency.
13. When should pure-Python CPU work be delegated to processes rather than threads? Include GIL and overhead considerations.
14. Explain why a slow-step log may not identify the exact blocking statement and how to locate it safely.
15. Design a bounded legacy HTTP adapter on paper: input, resource, timeout, cancellation, exception, context and cleanup contracts; identify what must be verified before real use.

### Evidence record (fill in; no pre-filled mastery claims)

| Evidence | Your record |
|---|---|
| Interpreter/build/GIL/OS/quota | |
| Exact source files and revision | |
| Commands and exit codes | |
| Workload sizes, worker/admission limits and deadlines | |
| Predictions and raw heartbeat timings | |
| Operation and gap summary, interpretation | |
| Slow-step diagnostic and relevant source line | |
| Cancellation entry/release/finish trace | |
| Context/file/process correctness evidence | |
| Independent expected outputs and all test outcomes | |
| Negative-control failure, restoration and rerun | |
| Cleanup observation and its limits | |
| One independently implemented change, retest and explanation | |
| Model choice, trade-offs, unresolved risks | |

AI-assisted development rules: write the prediction and acceptance criteria before asking an assistant to implement. Read every changed line; identify which thread or task owns it, which call may block, and how an error is observed. Independently calculate the expected outputs and preserve tests. Review generated code for fake async wrappers, missing awaits, swallowed cancellation, unbounded `gather`, unsafe shared objects, missing deadlines and blocking shutdown. Reject test deletion, altered expected outputs, fabricated timing or mocks that bypass the operation under test. Make one meaningful change without AI assistance, run unchanged and additional tests, then explain the original failure and correction unaided. Do not submit learner mastery as complete unless you can defend the implementation.

## 16. Summary and curriculum handoff

Asynchronous programming keeps the loop responsive only when operations cooperate or are delegated to appropriate execution resources. A blocking call can delay unrelated tasks even when it releases the GIL. Native async APIs are usually preferable for large numbers of independent I/O waits; selective thread offloading is an adapter for compatible synchronous operations, not magic acceleration. CPU-heavy work requires separate reasoning about interpreter constraints and process overhead. A cancelled wrapper is not proof a running worker has stopped. Bound pending submissions independently of workers, maintain real ownership, and measure both the target operation and the responsiveness of the coordinator. The strongest evidence is a correct, bounded implementation with reproducible diagnostics, not a speedup number alone.

Previous: [07 — Asyncio, event loop, coroutines, tasks and futures](07-asyncio-event-loop-coroutines-tasks-and-futures.md).

Next: `09-taskgroups-cancellation-timeouts-and-structured-concurrency.md` (same subcategory). This next lesson will formalize task scopes, sibling failure, cooperative cancellation, deadlines and cleanup; do not advance until you can locate a blocking call, justify an offload policy, and distinguish waiter termination from actual worker completion. Full bounded async queues and semaphores, asynchronous context managers, HTTP mock-server lifecycle, and resource-leak tests remain in SC05. Full profiling and memory optimization remain in Module 21.
