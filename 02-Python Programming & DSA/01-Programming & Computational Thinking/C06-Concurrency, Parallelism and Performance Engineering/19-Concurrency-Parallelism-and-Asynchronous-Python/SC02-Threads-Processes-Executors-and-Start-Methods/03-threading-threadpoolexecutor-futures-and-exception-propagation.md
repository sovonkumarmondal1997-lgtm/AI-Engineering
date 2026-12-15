# 03 — Threading, ThreadPoolExecutor, Futures and Exception Propagation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Subcategory:** `SC02-Threads-Processes-Executors-and-Start-Methods/`  
**Level:** Beginner → intermediate → production-oriented foundations  
**Baseline:** CPython 3.13, conventional GIL-enabled interpreter; standard library only.  
**Study time:** 4–6 hours (estimated; prerequisite remediation excluded).

## 1. Purpose and learning outcomes

An ingestion application needs to read eight independent records through a blocking SDK. Calling the SDK sequentially leaves the caller waiting for each operation. Launching eight threads may overlap waits, but repeating that approach for a million records creates a resource-management problem. What happens when one call fails? Who notices? What if the caller stops waiting? This lesson connects concurrency to these engineering questions.

The goal is not simply to start threads. It is to own the entire path from accepting a job to retrieving its result or failure, bounding resource use, and shutting down. You will progress from manual threads to a reusable executor, then build a bounded coordinator.

By the end, you should be able to:

- distinguish the main thread, a worker thread, a submitted callable, and its future;
- start a named non-daemon thread and verify its termination;
- explain why `join()` does not retrieve a target's return value or propagate its exception;
- use `ThreadPoolExecutor` with explicit limits and a well-defined ownership scope;
- retrieve values and exceptions using futures and choose input order versus completion observation order;
- demonstrate pending cancellation, failed running cancellation, and caller wait timeouts;
- maintain a bounded window of submitted-but-unobserved futures, independent of worker count;
- recognize executor deadlock patterns without executing a permanently hanging example;
- test results, failure paths and owned-thread cleanup; defend design choices using measured rather than assumed performance.

**Study method:** read → predict → draw a state trace → run a script → compare with your prediction → modify independently → inject failure → explain the evidence.

## 2. Prerequisites and readiness

| Prior knowledge | Quick readiness check | Remediation owner |
|---|---|---|
| 19.01 concurrency vocabulary | Draw two operations whose waiting periods overlap on one CPU core. | SC01 File 01 |
| 19.02 workload classification | Explain why a blocking HTTP call and a pure-Python calculation have different bottlenecks. | SC01 File 02 |
| 19.14 GIL | Explain how a lock protecting a counter differs from the interpreter's GIL. | SC01 File 14 |
| Functions and arguments | Explain the difference between passing `work` and calling `work()`. | Module 04 |
| Exceptions and resource scopes | Explain `try/finally`, `with` and `raise`. | Modules 06, 12 |
| Testing and time measurement | Write a result-equivalence assertion; distinguish elapsed time from CPU time. | Modules 09, 14 |
| OS fundamentals | Describe process address space, CPU scheduling and thread waiting. | Computer Fundamentals |

Do not proceed to the independent exercises until you can explain the first five checks without looking up a definition. No prior executor experience is assumed. Module 20 provides deeper concurrent test design later; it is not required here. Locks and queues are introduced only enough to make this lesson safe; Files 05 and 06 own their comprehensive treatment.

## 3. Thread-based concurrency from first principles

### 3.1 A thread is an execution resource, not a job

A running process contains executable code, memory mappings, open resources and one or more execution threads. Each thread has its own execution state, such as an instruction position and stack, while threads in one process normally share the heap and process resources. A job is application work (for example, read record 42). A worker is the execution resource that performs jobs. They need not have a one-to-one relationship.

```text
Process P (one address space)
  shared code / heap / file descriptors / application configuration
       |                      |                       |
  main thread             worker T1               worker T2
  own call stack          own call stack           own call stack
  coordinates             runs job A               runs job B
```

The operating system schedules native threads on available execution resources. A sleeping or blocked thread may be parked until it becomes runnable. A runnable thread is not necessarily running now: it may wait for a CPU or, in conventional CPython, for the interpreter lock. Switching threads saves and restores execution context; scheduling and cache effects have costs. CPU quota, logical CPUs and actual throughput are not interchangeable.

With conventional CPython's GIL, two threads in one interpreter do not normally execute Python bytecode simultaneously. Blocking calls that release the GIL can overlap, and compatible native code may run in parallel. Optional free-threaded builds change this constraint, not the need for safe shared-state access. Revisit File 14 for version, build and dependency details. The operating system's preemption and CPython's interpreter coordination are different mechanisms.

### 3.2 Why the overlap matters

Suppose A and B each spend 20 ms waiting and negligible time computing. The timelines below are illustrative, not scheduling guarantees.

```text
Sequential caller: A [wait 20] done B [wait 20] done    ~40 ms
Two workers:       A [wait 20] done
                   B [wait 20] done                    ~20 ms + overhead
```

The workers can be waiting at the same time even on a single core. That does not prove CPU parallelism. If the external dependency is overloaded, increasing workers can increase both elapsed time and failure rates. Choose a sequential implementation for dependent, tiny or already-fast operations. Consider a thread pool for independent blocking I/O with a thread-compatible client. Consider processes or a measured native path for substantial pure-Python CPU work; asyncio is another option when the relevant APIs are asynchronous.

### 3.3 Shared state, ownership and visibility

Threads can access the same mutable Python objects. Passing a list into `Thread` or `submit()` does not automatically copy it; changes before or during execution can change what the worker sees. Prefer immutable job records, worker-local variables, and results delivered to one coordinator. A thread-safe container does not automatically make a sequence of operations on it safe. A shared invariant such as `active <= limit` must be protected as a whole. Neither the GIL nor a successful test run proves this invariant under all schedules.

Use a lock for a short critical section; do not hold it during a slow network request or while waiting for another worker. Use `Event` for a stop signal or test gate, and a synchronized `Queue` for explicit cross-thread message transfer. Neither is a replacement for defining ownership. A queue may hold references to mutable data: transfer ownership or use immutable data. File 05 develops synchronization; File 06 develops producer–consumer queues and backpressure.

## 4. Manual threads: creation, execution and lifecycle

### 4.1 The API and its contract

`threading.Thread` represents a thread of control. Constructing the object is not starting it. Give `target` a callable, `args` positional arguments (a one-element tuple needs its comma), `kwargs` keyword arguments, and `name` a descriptive label. Set `daemon` explicitly when lifecycle matters. The usual main thread is non-daemon; new threads inherit daemon status from their creator unless overridden.

| API | Meaning | Boundary / return value |
|---|---|---|
| `Thread(target=work, args=(1,), name='worker-1', daemon=False)` | Describe work and thread configuration | Creates an object; target not yet running |
| `start()` | Launch the thread so it can execute `run()` | Returns `None`; can only start a given thread once |
| `run()` | Invoke the configured callable in standard `Thread` | Calling directly uses the caller's thread, not a new thread |
| `join(timeout=None)` | Wait for the thread to terminate | Returns `None` even on timeout; check `is_alive()` |
| `is_alive()` | Report whether execution has started and not terminated | A snapshot, not a synchronization protocol |
| `current_thread()`, `main_thread()` | Obtain thread objects | Names can repeat; IDs can be reused after exit |
| `Event.set()`, `Event.wait(timeout)` | Signal and wait for a condition | `wait` returns whether the event became set before timeout |

Calling `join()` before `start()`, joining oneself, or starting the same thread twice raises `RuntimeError`. Joining an already terminated thread is permitted. Join does not close arbitrary external resources: the target must own its cleanup. `join(timeout=...)` cannot kill the target. Python 3.14 adds a possible `PythonFinalizationError` when joining a running daemon late in interpreter finalization; this is one reason to complete explicit lifecycle management before interpreter teardown.

```text
Constructed --start()--> alive: runnable / running / waiting
                                   |
                           target returns or raises
                                   v
                              terminated
main: start() ---- independent work ---- join() ---- inspect outcome
```

The runnable/running/waiting distinction is conceptual, not a set of states exposed by `Thread.is_alive()`.

### 4.2 Main, worker, daemon and non-daemon threads

The main thread usually coordinates the application. A worker may complete before the main thread joins it. Non-daemon threads keep the Python program alive while they run; daemon threads do not. Daemon threads can be cut off when only daemons remain, including before buffered writes, transactions or cleanup complete. Do not use `daemon=True` as a fix for a program that cannot shut down. Use a stop request, bounded operations and explicit joining. Python provides no generally safe arbitrary external thread termination API.

Give workers purpose-based names such as `ingestion-0`. Include a job ID as well when recording events, because a pooled worker handles different jobs. Names are diagnostic labels, not unique durable IDs. OS-level naming behavior can differ by Python version and platform; `Thread.name` remains a Python-level property.

### 4.3 Results and failures of a raw thread

A target can return a value, but `Thread` does not expose it through `join()`. A target's uncaught ordinary exception normally goes through `threading.excepthook`; the default reports it to standard error (ignoring `SystemExit`). It does not jump into the main thread's call stack. A process can therefore exit successfully despite a worker failing if the coordinator never observes a failure. An explicit outcome channel or executor is necessary when the caller needs a value or error.

An overridden `excepthook` affects the whole process. Do not retain exception or thread objects indefinitely in hooks, and do not replace the hook in reusable library code. Our tiny lab installs and restores one temporarily and records only the thread name and error category. This is a diagnostic illustration, not an application-wide result protocol.

## 5. Prepare a controlled practice environment

Create a new local directory such as `thread-lab` and save each of the four complete scripts below with its specified filename. Do not name a file `threading.py`, `queue.py` or `concurrent.py`, because that can shadow imports. Use an ordinary CPython 3.13 terminal session, not a shared server or notebook with unrelated threads. On Windows use `py -3.13` if `python` points elsewhere; on Linux/macOS use the installed `python3.13` executable or activated environment.

```sh
python --version
python -c "import sys,sysconfig,platform,os; print(sys.implementation.name,platform.platform(),os.process_cpu_count(),sysconfig.get_config_var('Py_GIL_DISABLED'),sys._is_gil_enabled())"
```

The second command assumes CPython 3.13. No pip packages, network calls, credentials, real user records, administrator rights or special hardware are required. One CPU is sufficient for the waiting examples. Keep the lab at most four pool workers, eight outstanding futures and 64 integer jobs. Synthetic job delays are at most 50 ms. Use a disposable child process watchdog for each script:

```sh
python -c "import subprocess,sys; subprocess.run([sys.executable,'thread_lifecycle.py'],timeout=20,check=True)"
```

Replace the filename with the other script names as needed. The parent kills and waits for the local child on watchdog expiry; this is a lab containment mechanism, not a safe method for interrupting arbitrary production threads or committed external actions. Do not run intentional unbounded deadlocks. A caller timeout is not this watchdog.

## 6. Lab A — Manual thread lifecycle and cooperative stopping

**Purpose / difficulty:** beginner, apply Sections 3–4. Produce an integer square, demonstrate error reporting and stop a controlled waiting worker. Expected output is a tuple `(3, 9, 'manual-1')`, the hook records `ValueError`, and the stopped and acknowledgement markers are set. All operations have finite waits; worker shutdown is verified rather than inferred. A single queue entry is sufficient for each demonstration; no user input.

### 6.1 Save as `thread_lifecycle.py`

```python
from queue import Queue
from threading import Event, Thread, current_thread
import threading

WAIT = 3.0


def join_checked(thread):
    thread.join(timeout=WAIT)
    if thread.is_alive():
        raise TimeoutError(f'{thread.name} did not exit')


def work(job, output):
    output.put((job, job * job, current_thread().name), timeout=WAIT)
    return job * job  # Thread does not deliver this return value.


def fail():
    raise ValueError('synthetic bad record')


def demonstrate():
    output = Queue(maxsize=1)
    worker = Thread(target=work, args=(3, output), name='manual-1', daemon=False)
    print('before start:', worker.is_alive())
    worker.start()
    print('join return:', worker.join(timeout=WAIT))
    if worker.is_alive():
        raise TimeoutError('manual worker did not finish')
    print('after join:', worker.is_alive(), 'result:', output.get(timeout=WAIT))

    # A local demonstration only: excepthook is process-wide.
    errors = Queue(maxsize=1)
    previous_hook = threading.excepthook

    def record_error(args):
        errors.put((args.thread.name, args.exc_type.__name__), timeout=WAIT)

    failing = Thread(target=fail, name='manual-failure', daemon=False)
    try:
        threading.excepthook = record_error
        failing.start()
        join_checked(failing)  # Does not raise the worker's ValueError.
        print('hook captured:', errors.get(timeout=WAIT))
    finally:
        threading.excepthook = previous_hook

    started = Event()
    stop = Event()
    stopped = Event()
    acknowledged = Event()

    def cooperative_worker():
        try:
            started.set()
            if not stop.wait(timeout=WAIT):
                raise TimeoutError('stop signal not received')
            acknowledged.set()
        finally:
            stopped.set()

    listener = Thread(target=cooperative_worker, name='manual-stop', daemon=False)
    listener.start()
    try:
        if not started.wait(timeout=WAIT):
            raise TimeoutError('worker did not start')
        print('started:', listener.is_alive())
    finally:
        stop.set()
        join_checked(listener)
    if not stopped.is_set() or not acknowledged.is_set():
        raise RuntimeError('cleanup marker missing')
    print('cooperative stop: complete')


if __name__ == '__main__':
    demonstrate()
```

### 6.2 Walkthrough and prediction

1. `Thread(...)` receives a reference to `work`, not the result of calling it. `args` supplies `3` and the queue when the new thread invokes the target.
2. `start()` permits scheduling. Main may reach `join()` before or after the queue insertion. The bounded queue has one free slot, so a single `put()` can finish before main calls `get()`.
3. `join()` returns `None`; `is_alive()` is false after successful termination. The queue carries the value. There is no shared mutable result list.
4. The failing thread raises `ValueError`. The hook handles the uncaught error, while main's join still completes normally. The hook is restored in `finally`.
5. A second `Event` pair establishes a handshake: the worker reports readiness and waits for the stop request. The main thread signals stop in `finally`; the worker sets an acknowledgement on successful stop and a cleanup marker in `finally`. This is cooperative stopping, not forced termination.

Expected trace (order of the coordinator's print statements is fixed here):

```text
before start: False
join return: None
after join: False result: (3, 9, 'manual-1')
hook captured: ('manual-failure', 'ValueError')
started: True
cooperative stop: complete
```

**Guided modifications:** change `3` to `5` and predict the output. Change the thread name. Explain what changes if `start()` is replaced with `run()` (do not try to join an unstarted thread without handling the error). For the stop example, draw the state of each event before `start()`, after readiness and after release. Why is the event stronger evidence than a guess based on `sleep()`?

**Failure path:** if readiness times out, main still sets stop and attempts a bounded join. If join times out, the worker may remain alive; the disposable watchdog prevents an infinite lab hang. The separate acknowledgement is checked as well. A `finally` marker alone does not certify successful work: it records that a cleanup path was reached. Verify the result or explicit failure as well.

**Acceptance:** square result, hook category, termination and stop marker match the contract; capture command, actual output, and explanation of why join cannot deliver the return value. If the hook fails in an unusual schedule, investigate the process-wide override and queue usage before retrying. Do not weaken the stop check.

## 7. Executors and worker pools

### 7.1 Why use a pool?

A pool decouples the number of jobs from the number of execution threads. A coordinator submits work; an executor handles worker startup, scheduling, reuse and delivery of results. The conceptual architecture is:

```text
coordinator -> submitted callable + arguments -> internal work buffer
     ^                                               |
     |                                  worker T1 / worker T2
     |                                               |
     +---------------- Future result or error <-------+
```

The queue implementation is not a public interface you should manipulate. In CPython 3.13 the thread executor uses a work queue; the public API does not provide an admission-capacity argument. `max_workers` limits worker threads, not submitted futures. Idle workers can be reused. Each submission creates a future even if no worker is immediately available. This is why a million calls to `submit()` can consume excessive memory with only two workers.

### 7.2 API and version notes

`concurrent.futures.Executor` is a common abstraction; instantiate `ThreadPoolExecutor`, not the abstract base. `with` gives the owner a clear lifetime and performs waiting shutdown at scope exit. `max_workers` must be positive; prefer a deliberate value. `thread_name_prefix` aids diagnostics. `initializer` and `initargs` initialize each worker at startup, not each job; an initializer that raises makes the pool broken (`BrokenThreadPool` for pending and subsequent submissions). Do not assume an initializer is a per-thread resource destructor: plan lifecycle explicitly.

| Python version | Default thread worker count when omitted | Other relevant differences |
|---|---|---|
| 3.8–3.12 | `min(32, os.cpu_count() + 4)` with a fallback when count unavailable in CPython | Idle-worker reuse; `cancel_futures` available from 3.9 |
| 3.13 | `min(32, (os.process_cpu_count() or 1) + 4)` | `map()` has no `buffersize` parameter |
| 3.14 | Same documented default formula | `map(buffersize=...)` can limit submitted results not yet yielded |

The CPU-count helper is not a full resource-budget estimator. A container CPU-time quota may be lower than its visible CPU affinity. Thread counts should also respect memory, dependencies, other native workers and connection limits. `chunksize` does not change `ThreadPoolExecutor.map()` task batching. Do not use 3.14-only parameters in the baseline examples.

### 7.3 Submission and ordering

`pool.submit(fn, *args, **kwargs)` schedules a callable and returns a `Future`. Passing `fn()` instead calls it in the submitting thread first. A future can already be completed by the time `submit()` returns. `submit(...).result()` inside a loop waits each iteration and can serialize execution; submit multiple independent jobs first, but only within a resource budget.

`pool.map(fn, iterable)` returns an iterator of values in input order, even if later operations finish earlier. In 3.13 input iterables are consumed eagerly; do not feed it an unbounded stream. If a call fails, retrieving its corresponding result raises. Do not assume that continuing to iterate after that exception will report every other job's outcome; use individually tracked futures for a complete outcome ledger. In 3.14, a finite `buffersize` offers a different admission control mechanism tied to results yielded, not an external API rate limit. `map(timeout=...)` applies to result retrieval relative to the original map call, not a new per-job execution limit.

A useful choice: use `map` for a small known input requiring ordered output and simple error policy. Use `submit` plus `as_completed` or `wait` for per-job identity, independent error handling, and completion observation. For huge inputs use bounded admission and a bounded/streamed output sink.

## 8. Future objects and failure propagation

A `concurrent.futures.Future` is a handle to a call's eventual outcome, not the worker thread or an asyncio awaitable. Different futures may be executed by the same worker. Do not construct futures manually except for specialized executor implementations or tests.

```text
submitted / pending --worker claims--> running --returns--> finished(value)
        |                                  |
        +--cancel succeeds--> cancelled    +--raises--> finished(exception)
```

This is a conceptual state diagram. Public methods report snapshots and there is no general-purpose `pending()` method. `done()` covers both completed and cancelled futures. `running()` can change immediately after a check; use `cancel()`'s return value rather than a check-then-act assumption.

| API | Contract |
|---|---|
| `result(timeout=None)` | Wait for outcome; return value, re-raise worker failure, or raise `CancelledError` for cancellation. Raises `TimeoutError` if waiting budget expires. |
| `exception(timeout=None)` | Wait and return stored exception or `None` for success; raises for cancelled future or wait expiry. |
| `cancel()` | Attempts to prevent execution. True if cancelled (including already cancelled), false if running or completed normally/with failure. |
| `running()` / `done()` / `cancelled()` | State snapshots; do not imply success from `done()`. |
| `wait(fs, timeout, return_when)` | Returns two sets: done and not_done; on wait expiry returns the sets without raising a wait-timeout error. |
| `as_completed(fs, timeout)` | Yields finished/cancelled futures; timeout covers the iteration's original wait budget. Duplicate handles yielded once. Call `result()` to observe outcomes. |
| `add_done_callback(fn)` | Registers a callback receiving the future. It may run immediately if already complete, or in another thread in the registering process. Keep short and thread-safe. |

`wait` supports `FIRST_COMPLETED`, `FIRST_EXCEPTION`, and `ALL_COMPLETED`. The second returns when a future finishes by raising; if none raises, it behaves like all completed. None of these constants cancels other jobs. A returned set does not encode strict chronological ordering. `as_completed` favors completed work but already-finished futures and simultaneous completions have no guaranteed tie order.

### 8.1 Error ownership and timeout ambiguity

When a callable raises, its executor captures the failure in its future. `result()` raises it in the retrieving thread. `exception()` lets you inspect it without re-raising the stored worker exception. The worker's ordinary job failure does not normally break the thread pool; initialization failure is different. An executor context manager waits for workers but does not automatically retrieve every stored job exception. Dropping futures is not a success policy. Observe all accepted work, keep job IDs, and decide whether to drain, cancel pending work or report per-job failures.

A worker can itself raise `TimeoutError`, the same type as a caller wait timeout. Classify timeout by its operation boundary and job outcome, not type alone. `future.result(timeout=0.2)` is only a limit on this wait. It is not a network timeout, CPU deadline or cancellation. In 3.11+ the module's `TimeoutError` is an alias of the built-in class. A running task may still mutate state after the caller times out. Avoid blindly retrying it, particularly if external writes are involved.

### 8.2 Executor shutdown

`shutdown(wait=True, cancel_futures=False)` closes submission and waits for accepted calls by default. After shutdown, new `submit` or `map` calls raise `RuntimeError`. `cancel_futures=True` attempts to cancel not-yet-started calls, while started calls are allowed to finish. `wait=False` returns control earlier, but executor threads still need to finish before normal interpreter exit. With a `with` block, waiting shutdown is automatic even if the body raises. This can delay propagation of the caller's exception while a long worker is still running. Design actual operation-level bounds and explicit stop signals; do not assume context managers provide deadlines.

Use finite jobs for pools. For long-lived supervisory threads, explicit lifecycle often fits better. CPython's executor installs an interpreter-exit handler that joins workers before ordinary `atexit` handlers; do not rely on a later exit handler to release a stuck worker. The coordinator should own shutdown, signal stop and handle failures before exiting. File 15 expands shutdown and leak verification.

## 9. Lab B — Future semantics, cancellation and ordering

**Purpose / difficulty:** intermediate. With at most two workers, demonstrate one success, one failure, deterministic completion order and pending versus running cancellation. All synthetic waits are bounded by three seconds; no external resource. Use events to constrain the observed order, not arbitrary timing. Save as `future_contracts.py`.

```python
from concurrent.futures import (
    CancelledError, ThreadPoolExecutor, as_completed, wait, FIRST_COMPLETED,
)
from threading import Event

WAIT = 3.0


def bad_job():
    raise ValueError('synthetic bad record')


def require_event(event):
    if not event.wait(timeout=WAIT):
        raise TimeoutError('gate not released')


def ordering_demo():
    release = Event()

    def slow_first():
        require_event(release)
        return 'A'

    with ThreadPoolExecutor(max_workers=2, thread_name_prefix='order') as pool:
        first = pool.submit(slow_first)
        second = pool.submit(lambda: 'B')
        completed = as_completed((first, second), timeout=WAIT)
        try:
            assert next(completed) is second
            print('completion order:', second.result(), end=' ')
        finally:
            release.set()
        print(next(completed).result())
        print('map input order:', list(pool.map(str.upper, ('a', 'b'))))


def cancellation_demo():
    started = Event()
    release = Event()

    def held_job():
        started.set()
        require_event(release)
        return 7

    with ThreadPoolExecutor(max_workers=1, thread_name_prefix='cancel') as pool:
        active = pool.submit(held_job)
        try:
            require_event(started)
            queued = pool.submit(pow, 2, 5)
            print('running:', active.running(), 'pending:', not queued.running() and not queued.done())
            assert not active.cancel()
            assert queued.cancel()
            try:
                queued.result(timeout=WAIT)
            except CancelledError:
                print('queued future cancelled')
            try:
                active.result(timeout=0)
            except TimeoutError:
                print('caller wait timed out; worker still running:', active.running())
            done, pending = wait((active,), timeout=0, return_when=FIRST_COMPLETED)
            assert not done and pending == {active}
        finally:
            release.set()
        assert active.result(timeout=WAIT) == 7
        print('running job completed normally')


def demonstrate():
    with ThreadPoolExecutor(max_workers=2, thread_name_prefix='basic') as pool:
        print('pow result:', pool.submit(pow, 2, 5).result(timeout=WAIT))
        future = pool.submit(bad_job)
        try:
            future.result(timeout=WAIT)
        except ValueError as exc:
            print('result re-raised:', type(exc).__name__, str(exc))
        print('exception inspection:', type(future.exception(timeout=WAIT)).__name__)
        print('pool still usable:', pool.submit(pow, 3, 2).result(timeout=WAIT))
    ordering_demo()
    cancellation_demo()


if __name__ == '__main__':
    demonstrate()
```

### 9.1 Trace the contracts

The first pool executes `pow(2, 5)` and returns `32`. The failure in `bad_job()` is stored by the executor; retrieving it re-raises `ValueError`. The following `pow(3, 2)` confirms that this ordinary job failure did not destroy the pool.

For ordering, A waits on an event while B can complete. Main retrieves B with `as_completed` before setting A's release event in `finally`. With two workers the gate does not require a third worker. Once A is released, the iterator yields A. The subsequent `map` call produces `['A', 'B']` in input order. Its particular worker order is not measured by this demonstration.

For cancellation, one worker announces readiness and waits. The second submitted job cannot begin while that sole worker is held. Thus `queued.cancel()` succeeds, `active.cancel()` fails, and a zero-second `active.result` wait raises a caller timeout. `wait(..., timeout=0)` returns no completed futures in this gated situation. Main releases the worker in `finally`, retrieves `7` and the scope exits.

Expected coordinator output:

```text
pow result: 32
result re-raised: ValueError synthetic bad record
exception inspection: ValueError
pool still usable: 9
completion order: B A
map input order: ['A', 'B']
running: True pending: True
queued future cancelled
caller wait timed out; worker still running: True
running job completed normally
```

**Guided activity:** draw a future state diagram for each submitted job. Add an ordinary successful result and verify `.exception()` is `None`. Then implement a small `as_completed` loop that maps futures to record IDs and observes every outcome even if a particular record fails. Keep at most four inputs and two workers. Explain why retrieving each value during submission changes overlap. Do not try to force the running job to stop by calling `cancel()` repeatedly.

**Acceptance:** deterministic gated tests establish B then A, pending cancellation, running cancellation failure and eventual normal completion. Record expected versus actual output and exit status. A slow or overloaded environment can trigger a three-second gate timeout; report it as failure, not evidence of ordering. Do not merely increase the timeout until every test passes without understanding the cause.

## 10. Bound admission, not just worker count

A thread pool with W workers can have far more than W unobserved futures. Every future retains some metadata, arguments, and potentially a result or exception. Worker-local allocations and underlying client buffers add to the resource cost. The safe design has at least three independent controls:

| Control | Meaning | Example |
|---|---|---|
| W | Maximum number of worker threads | 2 |
| K | Maximum submitted futures not yet observed and removed | 3 |
| Output budget | Maximum retained results/bytes, or streamed sink | 64 small outcomes in this lab |

An application might also need a connection cap and request rate policy. Two threads do not guarantee two requests per second: two 10 ms calls could theoretically complete about 200 per second without other overhead. A concurrency cap limits simultaneous work, a rate limit limits operations over time. Neither alone bounds all memory.

```text
finite input iterator --> coordinator owns <= K future/job mappings
                             |              ^
                             v              | observe result/error
                         pool <= W workers  |
                             |--------------+
                             v
                      bounded result retention (lab)
```

The coordinator alone mutates the future-to-job mapping. Workers return values or raise known failures. On each completion batch, the coordinator retrieves every finished future before admitting replacements. Invariant: `0 <= len(pending) <= K`. Active worker function count is at most `min(W, K)`. A completed but not yet observed future still occupies a window slot. A slow consumer therefore delays further admission. This is application-level backpressure, not a claim about the exact private executor queue size.

For N fixed-size jobs, per-job orchestration uses a bounded live window O(K) plus O(W) workers, but the demonstrated retained outcome list is O(N). Iterating a range costs constant source storage; validation and completion handling take O(N) basic operations under fixed small bounds. `wait` may inspect up to K futures per iteration, so do not claim O(N) orchestration independent of K. If actual input records can be huge, cap bytes as well as count; a single huge object can exhaust memory. No memory benchmark is performed here.

## 11. Lab C — Bounded concurrent batch coordinator

**Purpose / difficulty:** intermediate to advanced foundations. Design a finite synthetic batch worker, observe all job outcomes, and maintain resource limits even when a record fails. This is preparation for the module's bounded job-runner project, not the project itself.

**Contract:** input is a `range` of at most 64 distinct nonnegative integers below 10,000; workers 1–4, window 1–8, delay 0–0.05 s. A selected ID may fail with a synthetic `InvalidRecord`. Each accepted ID yields one success (its square) or one expected failure record; return records in coordinator observation order, not necessarily strict finish or input order. Expected failures are represented explicitly and other exceptions propagate. Empty input gives no outcomes. Invalid configuration fails before worker creation. Retention is limited by the input cap. No actual disk or network dependency. The primary coordinator failure aborts admission, requests cancellation of queued futures, observes remaining ordinary results/errors where possible and exits through waiting shutdown. No guarantee of a hard worker deadline is claimed.

### 11.1 Save as `bounded_batch.py`

```python
from concurrent.futures import FIRST_COMPLETED, ThreadPoolExecutor, wait
from dataclasses import dataclass
from threading import Lock
from time import perf_counter, sleep
from statistics import median

MAX_JOBS = 64
MAX_WORKERS = 4
MAX_WINDOW = 8


class InvalidRecord(ValueError):
    """Expected per-job failure in this lab."""


@dataclass(frozen=True)
class Outcome:
    job_id: int
    value: int | None
    error: str | None


@dataclass(frozen=True)
class Batch:
    outcomes: tuple[Outcome, ...]  # observation order, not exact finish order
    peak_pending: int
    peak_active: int
    elapsed: float


def run_batch(jobs, *, workers=2, window=4, delay=0.02, fail_id=None):
    # Intentionally finite lab: range only, no unbounded input/output.
    if not isinstance(jobs, range):
        raise ValueError('jobs must be a range of at most 64 IDs')
    try:
        count = len(jobs)
    except OverflowError as exc:
        raise ValueError('too many jobs') from exc
    if count > MAX_JOBS:
        raise ValueError('too many jobs')
    if any(not 0 <= job < 10_000 for job in jobs):
        raise ValueError('job IDs must be in [0, 10000)')
    if type(workers) is not int or not 1 <= workers <= MAX_WORKERS:
        raise ValueError('workers must be an integer in [1, 4]')
    if type(window) is not int or not 1 <= window <= MAX_WINDOW:
        raise ValueError('window must be an integer in [1, 8]')
    if type(delay) not in (int, float) or not 0 <= delay <= 0.05:
        raise ValueError('delay must be between 0 and 0.05 seconds')
    if fail_id is not None and (type(fail_id) is not int or fail_id not in jobs):
        raise ValueError('fail_id must identify a supplied job')

    lock = Lock()
    active = peak_active = 0

    def worker(job):
        nonlocal active, peak_active
        with lock:
            active += 1
            peak_active = max(peak_active, active)
        try:
            sleep(delay)  # synthetic blocking wait, no external I/O
            if job == fail_id:
                raise InvalidRecord('synthetic invalid record')
            return job * job
        finally:
            with lock:
                active -= 1

    source = iter(jobs)
    pending = {}
    results = []
    peak_pending = 0
    start = perf_counter()
    with ThreadPoolExecutor(max_workers=workers, thread_name_prefix='batch-demo') as pool:
        def refill():
            nonlocal peak_pending
            while len(pending) < window:
                try:
                    job = next(source)
                except StopIteration:
                    break
                pending[pool.submit(worker, job)] = job
                peak_pending = max(peak_pending, len(pending))

        try:
            refill()
            while pending:
                done, _ = wait(pending, timeout=3, return_when=FIRST_COMPLETED)
                if not done:
                    raise TimeoutError('no completion within wait budget')
                for future in done:
                    job = pending[future]
                    try:
                        value = future.result()
                    except InvalidRecord:
                        results.append(Outcome(job, None, 'invalid_record'))
                    else:
                        results.append(Outcome(job, value, None))
                    del pending[future]
                refill()
        except BaseException as primary:
            # Coordinator failure: stop admitting, cancel queued jobs,
            # then inspect remaining futures. Running work is finite in this lab.
            for future in pending:
                future.cancel()
            for future in pending:
                try:
                    future.result(timeout=3)
                except Exception as secondary:
                    primary.add_note(
                        f"job {pending[future]} during abort: "
                        f"{type(secondary).__name__}"
                    )
            raise
    if active != 0 or len(results) != len(jobs):
        raise RuntimeError('batch invariant violated')
    return Batch(tuple(results), peak_pending, peak_active, perf_counter() - start)


def demonstrate():
    for failure in (None, 3):
        batch = run_batch(range(8), workers=2, window=3, fail_id=failure)
        print('failure:', failure, 'observed IDs:', [x.job_id for x in batch.outcomes])
        print('outcomes:', [(x.job_id, x.value, x.error)
                            for x in sorted(batch.outcomes, key=lambda x: x.job_id)])
        print('peak pending:', batch.peak_pending, 'peak active:', batch.peak_active)
        print(f'elapsed: {batch.elapsed * 1000:.3f} ms')
        print('failed jobs:', sum(x.error is not None for x in batch.outcomes))


def compare():
    jobs = range(8)
    expected = {i: i*i for i in jobs}
    samples = {'sequential': [], 'threads': []}
    for repeat in range(5):
        order = ('sequential', 'threads') if repeat % 2 == 0 else ('threads', 'sequential')
        for model in order:
            start = perf_counter()
            if model == 'sequential':
                result = {}
                for job in jobs:
                    sleep(0.02)
                    result[job] = job * job
            else:
                batch = run_batch(jobs, workers=2, window=3)
                result = {o.job_id: o.value for o in batch.outcomes}
            duration = perf_counter() - start
            if result != expected:
                raise RuntimeError('result mismatch')
            samples[model].append(duration * 1000)
    for model, durations in samples.items():
        print(model, 'ms:', [round(x, 3) for x in durations],
              'median:', round(median(durations), 3))


if __name__ == '__main__':
    demonstrate()
    compare()
```

### 11.2 Decompose and trace the implementation

1. Validate limits and data shape before creating worker resources; booleans are rejected as integer configuration even though `bool` is an `int` subclass. The delay range check rejects NaN as well as out-of-range values.
2. Make small immutable `Outcome` and `Batch` records with `dataclass(frozen=True)`. The immutable fields here are integers, strings, tuples and numbers. Frozen does not make arbitrary nested mutable objects immutable.
3. Each worker increments the active count under a lock, releases it before waiting, and decrements it in `finally`, even if the synthetic invalid record raises. The coordinator reads final `active` only after all workers have joined. Peak values measure the application counters, not OS CPU utilization.
4. `refill()` consumes at most the available window slots from the iterator, assigning each returned future its job ID. The pending mapping counts completed-but-not-observed work too. Submitting a callable may start it immediately; the worker does not access the mapping, so there is no dependency on when the coordinator adds the entry.
5. `wait(..., FIRST_COMPLETED)` supplies a set of done futures. Observe each, classify only `InvalidRecord` as expected, remove it, then refill. Calling `result()` on these done futures retrieves the value/error without waiting for new work. Ties may be observed in any order. The output is sorted only for display.
6. If the coordinator or an unexpected worker error aborts the run, no further jobs are submitted. Cancellation requests may fail for already running jobs. The handler retrieves remaining futures with bounded individual waits, adds notes with secondary ordinary error categories to the original failure, and re-raises. Waiting shutdown follows. A second interrupt or a nonordinary exception during cleanup can still disrupt this simple policy. This finite lab is not a general interrupt-proof production runner.
7. Compare completed count with input length, verify no active job counter remains, and return an immutable result tuple. The demo reports the expected injected failure explicitly; a real CLI should define nonzero exit behavior or an explicitly allowed partial-success contract.

Example conceptual trace for W=2, K=3:

```text
fill:      submit 0, 1, 2       pending=3, active<=2
observe:   result for job 1     pending=2
refill:    submit 3             pending=3
observe:   job 0, job 2         pending=1
refill:    submit 4, 5          pending=3
... until no input and pending=0; then shutdown
```

Actual observation order can differ. The window proof depends on the coordinator's admission invariant, not the job order. If `window < workers`, the effective bound is the window, which may intentionally leave workers idle.

### 11.3 Measurement and reasoning

The demo compares eight identical successful synthetic jobs in a sequential loop and a two-worker pool, five samples each with alternating order. Both clocks start before their branch and stop after its result dictionary has been produced; the threaded clock includes validation, pool creation, admission, result observation, shutdown and dictionary conversion. The sequential branch takes the same fixed, already-known input but does not perform the threaded coordinator’s additional validation or create outcome records. The extra work is part of this particular implementation, not a pure comparison of scheduler overhead. The common equality check is outside both clocks. For a stronger production comparison, use identical public contracts and representative inputs. Check result equivalence before interpreting any timing. The separate injected-failure demo is not included in the successful-workload comparison.

Idealized waiting time with identical 20 ms operations: `8 × 20 = 160 ms` sequentially and `ceil(8/2) × 20 = 80 ms` with two workers if there is enough pending work, negligible overhead and no contention. The actual thread-pool time includes overhead and scheduling variation.

Actual reference run (CPython 3.13.5, conventional GIL-enabled build, Linux x86-64, five visible CPUs, four CPU equivalents quota; values in milliseconds):

| Mode | Five recorded durations | Median |
|---|---|---:|
| Sequential | 160.899, 161.012, 160.869, 160.841, 160.950 | 160.899 |
| Two workers, window 3 | 82.417, 81.220, 81.158, 81.181, 81.633 | 81.220 |

Observed elapsed-time ratio `160.899 / 81.220 ≈ 1.98`. Throughput estimated from median batch duration: sequential `8 / 0.160899 ≈ 49.72 jobs/s`; threads `8 / 0.081220 ≈ 98.50 jobs/s`. These are synthetic waiting-workload observations, not CPU speedup, per-job latency, production throughput, or a statistically robust performance claim. Do not set a fixed timing test from these numbers. Measure end-to-end boundaries, realistic data distributions and variability in Module 21.

**Guided activity:** predict and then test W=1,2,4; K=1,3,8. Compare outcome identity, peak active and peak pending before comparing elapsed time. For window 1, even four workers cannot overlap jobs. Add one empty batch and a bad configuration. Record one failure-path trace. Report latency separately from throughput, and do not infer memory consumption from counts.

**Acceptance:** unique outcome IDs match the input, all values are correct, one injected failure is classified without hiding other errors, both peak bounds hold, invalid inputs are rejected, and owned worker threads are gone after return. An observed order is recorded without requiring identical scheduling on rerun. Keep all timings, including slower samples. No secrets, real data or unbounded jobs.

## 12. Verification and troubleshooting

### 12.1 Save as `test_threads.py`

The test module uses standard-library `unittest`; keep it in the same directory as the other three scripts. Use the watchdog command from Section 5 with `test_threads.py`. Run it without `-O`: some guided demonstrations use `assert` for educational checks, which are removed by optimized Python execution. Tests use `unittest` assertion methods for contracts; assertions are not validation for untrusted inputs.

```python
import unittest
from unittest.mock import patch
from concurrent.futures import CancelledError, ThreadPoolExecutor
from threading import Event, Thread, enumerate as all_threads
from bounded_batch import run_batch
from future_contracts import ordering_demo, cancellation_demo, bad_job, require_event
from thread_lifecycle import join_checked


class ThreadTests(unittest.TestCase):
    def test_join_not_result(self):
        thread = Thread(target=lambda: 42)
        thread.start()
        self.assertIsNone(thread.join(timeout=3))
        self.assertFalse(thread.is_alive())

    def test_join_timeout_does_not_stop(self):
        started, release = Event(), Event()

        def work():
            started.set()
            require_event(release)

        thread = Thread(target=work, daemon=False)
        thread.start()
        try:
            require_event(started)
            self.assertIsNone(thread.join(timeout=0))
            self.assertTrue(thread.is_alive())
        finally:
            release.set()
            join_checked(thread)

    def test_exception_retrieval_and_reuse(self):
        with ThreadPoolExecutor(max_workers=1) as pool:
            future = pool.submit(bad_job)
            with self.assertRaisesRegex(ValueError, 'synthetic'):
                future.result(timeout=3)
            self.assertIsInstance(future.exception(timeout=3), ValueError)
            self.assertTrue(future.done())
            self.assertEqual(pool.submit(pow, 2, 5).result(timeout=3), 32)

    def test_ordering(self):
        ordering_demo()  # event-gated assertion, not sleep ordering

    def test_cancellation(self):
        cancellation_demo()

    def test_shutdown_cancels_pending(self):
        started, release = Event(), Event()

        def work():
            started.set()
            require_event(release)
            return 11

        pool = ThreadPoolExecutor(max_workers=1)
        try:
            running = pool.submit(work)
            require_event(started)
            pending = pool.submit(pow, 2, 5)
            pool.shutdown(wait=False, cancel_futures=True)
            self.assertTrue(pending.cancelled())
            with self.assertRaises(CancelledError):
                pending.result(timeout=3)
            with self.assertRaises(RuntimeError):
                pool.submit(pow, 2, 5)
            self.assertTrue(running.running())
        finally:
            release.set()
            pool.shutdown(wait=True)
        self.assertEqual(running.result(timeout=3), 11)

    def test_equivalence_and_bounds(self):
        for workers in (1, 2, 4):
            for window in (1, 3, 8):
                with self.subTest(workers=workers, window=window):
                    batch = run_batch(range(12), workers=workers, window=window, delay=0.001)
                    self.assertEqual(len(batch.outcomes), 12)
                    self.assertEqual({o.job_id: o.value for o in batch.outcomes},
                                     {i: i*i for i in range(12)})
                    self.assertTrue(all(o.error is None for o in batch.outcomes))
                    self.assertGreaterEqual(batch.peak_active, 1)
                    self.assertLessEqual(batch.peak_active, min(workers, window))
                    self.assertLessEqual(batch.peak_pending, window)

    def test_empty(self):
        batch = run_batch(range(0))
        self.assertEqual(batch.outcomes, ())
        self.assertEqual((batch.peak_pending, batch.peak_active), (0, 0))

    def test_failure_observed(self):
        batch = run_batch(range(8), fail_id=3, delay=0)
        self.assertEqual(len(batch.outcomes), 8)
        self.assertEqual([o.job_id for o in batch.outcomes if o.error], [3])
        self.assertEqual({o.job_id: o.value for o in batch.outcomes if not o.error},
                         {i: i*i for i in range(8) if i != 3})

    def test_validation(self):
        for kwargs in ({'workers': 0}, {'workers': True}, {'window': 9},
                       {'delay': float('nan')}, {'fail_id': 99}):
            with self.subTest(kwargs=kwargs), self.assertRaises(ValueError):
                run_batch(range(8), **kwargs)
        for jobs in (range(65), range(10**30), range(-1, 1), [1, 2]):
            with self.subTest(jobs=jobs), self.assertRaises(ValueError):
                run_batch(jobs)

    def test_unexpected_worker_failure(self):
        before = {t for t in all_threads() if t.name.startswith('batch-demo')}
        with patch('bounded_batch.sleep', side_effect=RuntimeError('unexpected worker failure')):
            with self.assertRaisesRegex(RuntimeError, 'unexpected worker failure'):
                run_batch(range(8))
        after = {t for t in all_threads() if t.name.startswith('batch-demo')}
        self.assertEqual(after - before, set())

    def test_map_failure(self):
        def work(n):
            if n == 2:
                raise ValueError('bad input')
            return n * n
        with ThreadPoolExecutor(max_workers=2) as pool:
            results = pool.map(work, (1, 2, 3))
            self.assertEqual(next(results), 1)
            with self.assertRaisesRegex(ValueError, 'bad input'):
                next(results)

    def test_coordinator_failure_cleanup(self):
        before = {t for t in all_threads() if t.name.startswith("batch-demo")}
        with patch("bounded_batch.wait", side_effect=RuntimeError("injected coordinator failure")):
            with self.assertRaisesRegex(RuntimeError, "injected coordinator failure"):
                run_batch(range(8), delay=0.001)
        after = {t for t in all_threads() if t.name.startswith("batch-demo")}
        self.assertEqual(after - before, set())

    def test_owned_workers_exit(self):
        before = {t for t in all_threads() if t.name.startswith('batch-demo')}
        for failure in (None, 1):
            run_batch(range(4), fail_id=failure, delay=0)
        after = {t for t in all_threads() if t.name.startswith('batch-demo')}
        self.assertEqual(after - before, set())


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### 12.2 What the tests prove and what they do not

| Test | Evidence |
|---|---|
| Join and join-timeout | Return value is not the target result; timeout does not stop a gated worker. |
| Exception retrieval and pool reuse | `ValueError` is retrieved; subsequent work succeeds. |
| Ordering and cancellation | Gated observations, not timing guesses. |
| Shutdown | Pending work cancelled, running work finishes, new submissions rejected. |
| Equivalence and bounds | Nine W/K combinations, exact results and limits. |
| Empty and invalid | Zero jobs plus rejected worker/window/delay/input/failure configurations. |
| Expected job failure | Every ID accounted for; only the chosen ID fails. |
| Unexpected worker failure and map error | Unexpected failure propagates and pool exits; map retrieval raises at failing input position. |
| Coordinator failure | Injected `wait` failure; original exception reaches caller and owned workers exit. |
| Owned thread cleanup | Prefix-based comparison before/after in this isolated test process. |

The reference run passed all 14 test methods, including nine resource-bound subtests and nine invalid-input subtests. Prefix-based enumeration is limited evidence for these owned threads, not proof against all resource leaks; no file or socket leak test is performed. Mocking `wait` tests the coordinator failure policy, not actual scheduler failure behavior. A passing run does not establish correctness under every interleaving. Review the invariant proof and repeat with independent modifications. Do not remove or weaken tests to obtain a pass.

### 12.3 Deadlock awareness: diagnose without executing a permanent hang

A saturated executor can deadlock even without a user lock. Imagine W=1. Job A is already running. A submits job B to the same pool, calls B's `result()` and waits. B cannot acquire a worker until A finishes; A cannot finish until B runs.

```text
A holds sole worker -> A waits for B
       ^                        |
       +---- B needs worker ----+
```

With W=2, A and B can also each wait for the other's future. Increasing W is not a reliable fix because the dependency structure can reproduce saturation. Keep orchestration in the coordinator; workers should return results rather than wait on new jobs in the same saturated pool. If work is dependent, express dependency order before submission or use a suitable explicit architecture. Do not hold a lock while waiting on a future whose worker needs that lock. Do not run these circular examples; use a diagram or a bounded test of a corrected design. File 05 treats lock-ordering and deadlocks in depth.

### 12.4 Systematic debugging workflow

| Symptom | Investigate | Corrective action |
|---|---|---|
| Work happens sequentially | `submit().result()` in a loop, or `target=fn()` | Pass callable; submit within a window before retrieving. |
| Caller sees no error | Future discarded; raw-thread failure logged only | Associate ID and retrieve outcome; define failure policy. |
| Caller timed out but process remains alive | Running worker, waiting shutdown, missing external timeout | Signal stop where supported; bound the actual operation and join. |
| Heap grows with input | Too many submitted futures, large result objects, retained exceptions | Bound pending count and bytes, stream output, release references. |
| Completion order varies | Concurrent scheduling and ready-set ordering | Check result identity; impose order only where required. |
| Pool rejects submissions | Already shut down or initializer failed | Inspect lifecycle and root cause; create a new pool only with an explicit policy. |
| More threads make latency worse | Dependency saturation, contention, CPU quota, repeated startup | Measure queue/service time, reduce concurrency, reconsider execution model. |
| Threads stay alive | Ownership not joined, blocking dependency, circular future wait | Inspect named worker stacks in an authorized disposable process; fix dependency and stop policy. |

For a stalled lab record thread name, job ID, submission/observation timestamp, last progress and the operation budget. `faulthandler` can dump Python stacks in an authorized process; do not inspect unrelated processes or dump sensitive application data. Stack output is diagnostic evidence, not proof of a deadlock. A thread waiting for a healthy dependency may be merely slow. Later lessons cover deeper debugging and profiling.

## 13. Production-oriented engineering decisions

### 13.1 Manual thread or executor?

| Need | Manual thread | Thread pool |
|---|---|---|
| Long-lived listener with explicit start/stop | Natural lifecycle control | Usually avoid occupying a worker forever |
| Many short independent blocking calls | Requires custom reuse, outcome channel and admission | Common fit with bounded submissions |
| Result retrieval and exception propagation | Explicit channel/hook protocol | Futures provide outcome interface |
| Resource ownership | Developer joins every thread | Owner closes executor and observes futures |
| CPU-heavy Python bytecode | GIL constraint in conventional build | Same constraint; pool does not bypass GIL |

A library should generally accept an existing executor or configuration if it participates in a larger worker budget, rather than silently creating another pool per call. Define who shuts it down: borrowed executor → caller owns it; owned executor → component shuts it down. A shared pool can introduce head-of-line delays when unrelated long jobs consume workers. Separate workloads only when isolation benefit outweighs extra resource use.

### 13.2 Industry scenarios

- **Data ingestion:** independent blocking file reads from an authorized source, followed by parsing. Bound file handles and input size, keep output IDs, and distinguish read wait from CPU parsing. Do not assume parallel file reads always help a saturated disk.
- **Backend and SRE:** bridge an existing blocking SDK without rewriting the entire client. Verify its thread safety; some clients or connection objects must be worker-local. Set dependency-level timeouts and a documented retry policy. A pool cannot make a non-thread-safe client safe.
- **ML and MLOps:** fetch features through blocking clients while preserving per-record identity; avoid oversubscribing native BLAS or inference threads when Python pools coexist with native workers. Measure on representative hardware.
- **Generative AI / agents:** a bounded pool can coordinate independent blocking provider/tool calls if the SDK permits it. Respect provider concurrency, request/token budgets and cost; avoid retrying an operation whose side effect or billing may already have happened. For async-native libraries, revisit File 07 onwards.

A production workload additionally needs documented admission and rejection behavior, request budgets, cancellation semantics, resource ownership, redacted structured logs, observability, recovery and load tests. A successful local synthetic batch is not a production certification. Never pass arbitrary URLs, credentials, untrusted commands or customer records into these exercises.

### 13.3 Engineering decision record

Write a short ADR for an imagined blocking log-enrichment SDK: workload and dependencies, alternatives (sequential, threads, processes, async), output contract, resource budget W/K, operation and caller timeouts, failure classification, retry/side-effect caveats, measurements to collect, rejected alternatives, rollback plan. Specify whether the client is thread-safe or unverified. If unverified, choose an isolated client design or sequential baseline until the contract is established. Include trade-offs: simpler loops versus coordination complexity, memory per outstanding job, queue delay, throughput and downstream capacity.

## 14. Independent exercises and assessment

Complete the exercises without copying the guided solutions. All exercises use the same local environment, synthetic records and caps (four workers, eight outstanding, at most 64 tiny jobs, 20-second outer watchdog). Record inputs, outputs, failure scenarios and cleanup. No real network traffic. If you cannot explain a line, rewrite it yourself and retest.

### Exercise 1 — Named thread and error channel (beginner)

Implement a function that starts one non-daemon worker to normalize a short synthetic string, transfers an explicit success/error record to main, and joins. Input: `'  hello  '` → `'HELLO'`; an empty normalized value is an expected error. Use one bounded queue entry, a timeout on the get/join, and finite work. No global hook required. Test success, empty input and normal termination. Hint: the target can catch the expected exception and put an outcome; do not expect `join` to return a string. Deliver a script, trace and proof of termination.

### Exercise 2 — Observe every future (intermediate)

Create a two-worker pool with four named record IDs. Two succeed, one raises a controlled domain error, one completes later through an event gate released by the coordinator. Return a dictionary of success/error records. Ensure no worker depends on another future in the pool. Test all IDs present, expected errors classified, unexpected error not silently swallowed, and shutdown. Hint: `future_to_id` mapping plus `as_completed`; release the gate in `finally`. Do not require arbitrary scheduling order. Submit finite inputs only. Explain why `map` is less suitable for the outcome ledger.

### Exercise 3 — Bounded window with independent implementation (advanced foundations)

Without consulting Lab C code, write a coordinator that accepts an iterator over up to 32 fixed-size synthetic jobs, W=2 and K=3. Track pending high-water mark and active worker count with a short lock. Collect results keyed by ID, including an explicit expected-failure status. Stop reading the iterator when the window is full; replenish after observing completion. Test empty input, window=1, full window, invalid configuration, a controlled worker failure and a coordinator failure. Reject oversized input via explicit admission contract (for a general iterator, document whether overflow is discovered after partial acceptance). Hint: separate admission, execution, observation and shutdown. Use events for any ordering assertions. Deliver code, tests and a complexity/resource budget explanation.

### Exercise 4 — Compare and defend (advanced foundations)

For the successful eight-job synthetic workload, write equivalent sequential and threaded public interfaces. Put clocks outside both complete calls including result conversion, validation and cleanup. Use five alternating repetitions per configuration W=1,2,4, K=4. Validate identical outputs before interpreting timing. Record median, range and throughput from batch time; no strict wall-time gate. Repeat with zero waiting and explain why coordination overhead can dominate. Draw a revised ADR choosing the simplest implementation that meets an explicitly stated workload objective. No real production performance claim.

### Knowledge assessment — attempt before checking

1. What differs between a thread and a future?
2. Why is `Thread(target=work())` normally wrong?
3. Why does `join()` return `None` even after a target returns 42?
4. Does a non-daemon thread stop on `join(timeout=0.1)`?
5. How are raw-thread exceptions different from executor job exceptions?
6. What does `done()` tell you about success?
7. When can `cancel()` succeed? What happens to already-running jobs?
8. Does `result(timeout=...)` bound the underlying network request?
9. Why can an input-ordered map delay observing a fast later result?
10. For W=4 and K=2, what is the upper bound on active jobs in the demonstrated coordinator?
11. Why is `max_workers=2` insufficient to prevent a million futures being created?
12. Draw the one-worker nested-future deadlock and propose a design without the cycle.
13. A pool initializer raises: how does that differ from an ordinary job raising?
14. Why can 3.14 `map(buffersize=...)` not be used in the 3.13 lab?
15. If the median batch time halves with sleeping jobs, does that prove CPU parallelism?

**Self-check rubric (consult after attempting):** 1–3: distinguish execution resource, callable and outcome handle; join is termination wait. 4–8: distinguish caller wait, termination, cancellation and outcome, with an error-observation policy. 9–12: distinguish input order from ready results; prove `active <= min(W,K)` and bounded admission; remove circular dependencies. 13–15: distinguish broken initialization from a recoverable job failure, version-specific API and waiting overlap from CPU throughput. If an explanation relies only on memorized API names, draw a timeline and re-explain.

### Mastery and evidence gate

Do not advance on the basis of reading alone. Independently implement Exercise 3, test it without AI help and explain each changed line. Demonstrate cancellation of a pending future and failed cancellation of a running future using events. Show that a raw worker failure is not propagated by join; show retrieval of a future failure. Explain the deadlock diagram and why increasing the pool is not the primary repair. Re-run the tests after a deliberate independent change; restore or correct any failed invariant rather than deleting the test. Proposed gate: all safety/correctness checks pass, every outcome accounted for, both resource bounds established, and all core explanations defendable. Learner competence is established by evidence, not by generated teaching material.

Use this evidence record:

```text
Date / Python executable / implementation / version / GIL state:
OS / architecture / visible CPUs / known quota / memory limit:
Commands / code revision or hash / dependency versions:
Input contract / W / K / retained output cap / wait limits:
Predicted outcome and timeline:
Actual output / exit status / tests and subtests:
Observed order / active peak / pending peak / failure categories:
All timing samples / clock boundaries / median / range:
Owned resource checks / negative cases / unresolved limitations:
Independent modification without AI / changed tests / results:
Explain trade-offs and chosen design in your own words:
```

If using AI to review, request an explanation of the resource invariant and failure path, then verify it against code and an independent test. Treat suggestions as hypotheses. Do not accept hidden test removal, mocks of the main behavior, fabricated performance measurements, or unnecessary dependencies. Preserve negative test evidence and review the diff.

## 15. Summary and curriculum handoff

A thread executes work; an executor manages workers; a future represents a submitted call's outcome. Joining is not result retrieval, cancellation is not termination, and a worker limit is not an admission limit. Use explicit job identity, a bounded pending window, result observation, cooperative shutdown and tests that control interleavings. Keep measured performance claims tied to their workload and environment.

Next scheduled lesson: `04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md` in this subcategory. It introduces separate address spaces, serialization, process-pool contracts and import-safe execution. File 16 follows with start methods; Files 05–06 deepen synchronization and queues; Files 07–15 cover async and resource lifecycle. Do not advance until the mastery checks for this lesson have been attempted and any prerequisite gaps addressed.
