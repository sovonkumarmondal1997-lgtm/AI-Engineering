# 04 — Multiprocessing, ProcessPoolExecutor, Pickling and Main Guard

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Subcategory:** `SC02-Threads-Processes-Executors-and-Start-Methods/`  
**Schedule:** 05/37 category; 05/21 module.  
**Baseline:** CPython 3.13, conventional build; explicit `spawn`; standard library only.  
**Estimated study duration:** 4–6 hours, excluding prerequisite revision.

## 1. Purpose and learning outcomes

Imagine an ML preprocessing service that needs to transform several independent records. The CPU is busy calculating features, not primarily waiting for a server. Adding threads to conventional GIL-enabled CPython may not accelerate the Python calculation. Separate processes can each execute Python in their own interpreter, potentially using different CPU cores. But the solution now has a cost: starting interpreters, transferring data, coordinating work, detecting child failures and releasing resources.

This lesson teaches how to design that boundary correctly, not just how to call an API. You will learn to:

- distinguish a program, process, worker, interpreter, job and future;
- start, inspect, join and close an owned child process, and interpret its exit status;
- explain process isolation and communicate a small result explicitly;
- trace serialization of functions, arguments, return values and errors;
- design import-safe modules, diagnose pickling failures and use the main guard;
- submit and collect independent jobs through `ProcessPoolExecutor`;
- distinguish ordinary job failure from unexpected worker death and recover without reusing a broken executor;
- enforce explicit process, input and outstanding-future limits;
- measure sequential, fresh-pool and reused-pool execution with equivalent outputs;
- explain timeout, cancellation, shutdown and portability boundaries.

Study in order: concept → predict → trace → execute → inspect failure → test → modify without AI → explain. The next file owns detailed start-method selection. Files 05, 06 and 15 own deeper synchronization, queues and shutdown. Module 21 owns rigorous performance profiling and regression measurement.

## 2. Prerequisite readiness

| Required knowledge | Explain before proceeding | Revision owner |
|---|---|---|
| Process, thread, concurrency, parallelism | Why can separate processes run on different cores? | Computer Fundamentals; 19.01 |
| CPU-bound vs I/O-bound | Why might an HTTP wait need fewer CPU resources than feature computation? | 19.02 |
| CPython GIL and build | Why is a process pool different from a free-threaded build? | 19.14 |
| Executors and futures | What does `result()` do when a worker raises? | 19.03 |
| Functions and namespaces | Why is `work` different from `work()`? | Module 04 |
| Pickle and security | Why must untrusted pickle bytes never be loaded? | Module 15 |
| Imports and entry points | What is `__name__` during import vs direct execution? | Module 08 |
| Exceptions and cleanup | How does `finally` behave after an exception? | Module 06 |
| Timing and testing | Compare wall time and CPU time; write an independent expected value. | Modules 14 and 09 |

If you cannot answer any of these, revisit its owner. No previous multiprocessing API knowledge is required. Module 20 is a later testing reinforcement, not a prerequisite for this lesson.

## 3. Process-based execution from first principles

### 3.1 Program versus process

A program is a description of computation, such as a Python source file. A process is a running instance with operating-system identity (PID), virtual address space, resource handles, security context and one or more threads. An interpreter is the runtime executing Python code within a process. A worker is a resource that executes application jobs; one worker may execute many jobs over its lifetime.

```text
One program on storage: feature_worker.py
              |
     +--------+---------+
     |                  |
Parent process P      Child process C
PID P                 PID C
Python interpreter    Python interpreter
virtual memory P      virtual memory C
main thread           main thread
```

The OS schedules runnable threads of both processes on available logical CPUs. It can time-slice one CPU or run different threads simultaneously on different CPUs. A core count is not a guarantee of CPU allocation: container quotas, affinity, other programs, simultaneous multithreading, thermal limits and native-library workers influence available capacity.

### 3.2 Address-space isolation

A virtual address is interpreted using the process's memory mappings. Two processes may use identical numerical addresses for unrelated data. Ordinary Python list mutations in one process do not update a list in another process. An OS may map shared read-only code or explicitly shared memory into multiple processes; isolation is not a claim that every physical page is separate. Fork may initially share physical pages using copy-on-write. Spawn creates a fresh interpreter and rebuilds the required state through imports and process startup data. Neither makes ordinary globals a distributed database.

```text
Parent STATE = [10]           Child STATE = [10]
                                append(5)
Parent STATE = [10]           Child STATE = [10, 5]
       ^                               |
       +--- IPC: small result ---------+
```

Each conventional CPython worker process has its own interpreter/GIL. It can execute Python independently from other worker processes, subject to CPU availability. That does not eliminate shared external resource contention, data dependencies or OS scheduling. Threads in a single process share much more state and are usually cheaper to communicate between. Free-threaded CPython changes the thread trade-off; it does not abolish isolation or serialization costs for processes.

Process isolation is useful for fault containment but is not a security sandbox. A child generally executes with the launching account's privileges and may access the same filesystem or network. A compromised worker can still cause harm. Never treat process boundaries as permission boundaries without an actual sandbox/security policy.

### 3.3 Parent and child lifecycle

```text
construct Process -> start -> child runnable/running/waiting -> exits
         parent continues       |                               |
                                +---- explicit IPC result ------+
                                                join -> exitcode -> close
```

`Process(target=fn, args=(x,))` creates a Python handle; it does not start executing `fn`. `start()` starts the child once. A target's return value is discarded by this API; use an explicit channel. `join(timeout)` blocks the parent until exit or a wait limit; it returns `None` in either case. Use `is_alive()` or `exitcode` to distinguish outcomes. `close()` releases resources associated with the handle after the child has stopped. Do not call methods on a closed handle except as documented.

| Exit status | Interpretation |
|---|---|
| `None` | Child has not yet terminated (or not started) |
| `0` | Normal return or successful explicit exit |
| `7` | Example explicit `SystemExit(7)` |
| `1` | Typical uncaught exception in the target |
| Negative signal number on POSIX | Child ended due to that signal; not a portable Windows interpretation |

A zero exit status is not proof of correct results. Validate output independently. A child exception does not automatically re-raise in the parent when joining a raw process. A zombie on POSIX is an exited process whose status has not been collected; it is different from a live orphan. Always own and join your children. Daemonic multiprocessing children have lifecycle restrictions, including not creating children; do not use daemon status as a cleanup strategy.

## 4. Interprocess communication and serialization

IPC is explicit communication across process boundaries. Typical options are pipes, queues, shared memory and external durable systems. In this module, use local trusted channels. A one-way pipe provides a receive endpoint and a send endpoint. A multiprocessing queue can distribute objects among multiple participants, but its transport/lifecycle differs from a thread queue. Shared-memory APIs avoid copying certain byte buffers but require explicit layout, ownership and synchronization. File 06 owns queues; advanced shared-memory engineering is beyond this file.

### 4.1 Serialization mental model

```text
Parent Python object -> serializer -> bytes -> IPC transport
                                               |
Child Python object  <- deserializer <---------+
```

Serialization encodes information into a representation suitable for transmission or storage. Deserialization reconstructs information. Pickle is Python-specific and represents many Python object graphs. The multiprocessing machinery uses a specialized pickler/reduction mechanism for supported objects. It does not transfer an entire live interpreter, call stack, network session or arbitrary pointer. Objects reconstructed in another interpreter are not normally the same in-memory instance.

For ordinary functions, pickle records an importable module and qualified name, rather than copying the source code or closure environment. The receiving interpreter needs a compatible definition at that location. A top-level named function in an importable module is therefore a robust default. Classes and their instances may also be supported when the definition and serialized state are compatible. Some specialized objects have custom reduction rules, including multiprocessing primitives passed during supported startup contexts; do not assume they can be sent through an arbitrary later pool submission.

| Candidate | Ordinary standard-pickle suitability |
|---|---|
| `int`, short `str`, lists/tuples/dicts of supported values | Usually yes |
| Named top-level worker in an importable module | Usually yes |
| Top-level class instance with supported state | Depends on class and contents |
| Nested function or lambda | Generally no |
| Closure capturing live resources | Generally no |
| Open file, database session, thread lock | Do not assume transferability; create local resource in worker |
| Huge model or data array | May be serializable but expensive or incompatible; measure |

A round trip in the same interpreter does not prove a function is resolvable in a spawned worker. A return value must be transferable too. Even exception objects need compatible serialization to propagate faithfully; custom exceptions with unusual constructors or unpicklable state may produce a transport/deserialization error instead. Use simple exception classes and small diagnostics.

**Security:** unpickling can execute code. Never load arbitrary pickle from a customer, webpage, model endpoint or external queue. Use validated safer formats (e.g. JSON) at untrusted boundaries; validate size and schema too. The local laboratory only deserializes objects created by our own code. Do not attempt to exploit pickle or send credentials through IPC.

### 4.2 Communication cost

Consider an illustrative 8 MiB input transferred 16 times: that is 128 MiB of logical input payload, before headers, serialization buffers or result traffic. It is not a measured RSS or exact wire-byte total. Passing 16 small integer offsets instead could reduce traffic, but each worker must safely access a compatible dataset. Prefer a clear ownership contract before optimizing copying. Reuse worker-local read-only resources through an initializer only when compatibility and memory budgets permit; close/replace the pool when such state becomes stale. Never reuse a live connection inherited from a parent without a documented safe contract.

## 5. Import-safe initialization and the main guard

With spawn, a new interpreter bootstraps and reconstructs the launching environment. In ordinary script-based multiprocessing it loads the main script in a special child-import context. If the script creates a pool at top level, a child can try to launch more children during its own startup, often failing with a bootstrapping error. The main guard prevents executing entry-point orchestration during ordinary imports and this child bootstrap.

```text
Parent runs module as entry point
  -> define top-level worker
  -> enter guarded main()
  -> create pool and submit worker
Child loads main module for bootstrap
  -> define worker (import-time definitions only)
  -> skip guarded main()
  -> deserialize job and run worker
```

The guard does not fix nested worker functions, unsupported arguments, huge allocations at module scope or side effects in imported modules. Define worker functions at module scope, keep imports safe, move resource allocation into an explicit application entry point or controlled initializer. In a package, place worker functions in ordinary importable modules; keep CLI entry-point code small. `python -m package` and `python file.py` have different import contexts; use a supported script/package layout. Interactive REPLs and notebooks often lack an importable `__main__` for standard process pools: move the experiment to a `.py` file and launch it from a terminal. Do not run a deliberately unguarded spawn example.

## 6. Controlled laboratory setup

Use an ordinary user account, a disposable local folder (not the curriculum repository), CPython 3.13 and at least modest available RAM. Two logical CPUs are useful for observing possible speedup but not required for correctness. No packages, paid services, network access, real datasets or credentials are needed. Confirm `python --version`; Windows users may substitute `py -3.13` throughout if that launches the intended interpreter. Verify `python -c "import sys, multiprocessing as m; print(sys.version); print(m.get_all_start_methods())"`. Stop if spawn is unavailable. Do not switch global start methods to force a test.

Save the four complete scripts below using exactly their practice filenames in one directory. Avoid filenames such as `multiprocessing.py`, `pickle.py` or `concurrent.py`, which could shadow standard library modules. Run from a terminal, one lab at a time, with ordinary Python (not `-O`, which removes asserts). In each script the workload is finite; two worker processes maximum per pool, except that the benchmark intentionally has an idle reusable pool and a fresh pool simultaneously (up to four workers total), plus the parent and possible runtime helper processes. Limit jobs to 16, compute iterations per job to 400,000, IPC to the small synthetic tuple. The initial raw child has bounded polling and joining; executor result deadlines do not impose hard worker-kill deadlines.

On Linux with GNU coreutils, run each script under a watchdog: `timeout --kill-after=3s 40s python process_demo.py` (substitute each filename). Default GNU timeout process-group handling is useful for this simple local lab but not a universal descendant supervisor. On other platforms use an authorized disposable process-tree-aware runner with a 40-second limit, or observe execution from a terminal and stop if it stalls; do not run the abrupt-exit or negative tests without a controlled environment. After interruption check only your own process tree; do not indiscriminately kill other Python processes. Discard the disposable pool and any incomplete outputs after escalation. Escalation may corrupt channels or skip finally blocks. Production shutdown belongs to File 15.

## 7. Guided Lab A — raw process, IPC and exit status

**Objective:** prove process isolation, return a value through IPC, and distinguish normal completion from a nonzero exit. **Difficulty:** beginner. **Contract:** input integer 0..100; child sends `(child_pid, parent_pid, local_state, square)`; parent retains original state. Invalid types/values are rejected before process creation. One owned child per operation. Receive only a tiny trusted tuple. A missing message or failure is not success.

Save as `process_demo.py`:

```python
import multiprocessing as mp
import os

STATE = [10]


def child(send, number):
    try:
        STATE.append(number)
        send.send((os.getpid(), os.getppid(), STATE.copy(), number**2))
    finally:
        send.close()


def fail_child():
    raise SystemExit(7)


def finish(process):
    """Join, escalating only for this disposable owned child."""
    process.join(5)
    if process.is_alive():
        process.terminate()
        process.join(2)
        if process.is_alive():
            process.kill()
            process.join(2)
        if process.is_alive():
            raise RuntimeError("child still alive; supervisor required")
        process.close()
        raise TimeoutError("child exceeded join budget")
    status = process.exitcode
    process.close()
    return status


def run_child(number):
    if type(number) is not int or not 0 <= number <= 100:
        raise ValueError("number must be an integer from 0 to 100")
    ctx = mp.get_context("spawn")
    receive, send = ctx.Pipe(duplex=False)
    p = ctx.Process(target=child, args=(send, number), name="square-child")
    started = False
    try:
        p.start()
        started = True
        send.close()
        if not receive.poll(5):
            raise TimeoutError("child did not produce a message")
        result = receive.recv()  # tiny trusted message only
    finally:
        send.close()
        receive.close()
        if started:
            status = finish(p)
        else:
            p.close()
    if status != 0:
        raise RuntimeError(f"child exit status: {status}")
    return result


def run_failure():
    p = mp.get_context("spawn").Process(target=fail_child)
    try:
        p.start()
    except BaseException:
        p.close()
        raise
    return finish(p)


def main():
    pid, parent_pid, child_state, result = run_child(5)
    print(f"parent={os.getpid()} child={pid} reported_parent={parent_pid}")
    print(f"parent_state={STATE} child_state={child_state} result={result}")
    print(f"failure_exitcode={run_failure()}")


if __name__ == "__main__":
    main()
```

**Trace it:** `ctx` chooses spawn locally. `Pipe(duplex=False)` returns receive then send endpoint. The child receives a handle at startup and sends the tuple; the parent closes its redundant send endpoint so it does not accidentally keep the writer alive. `poll(5)` waits for readability, not a complete-message hard timeout; `recv()` can still fail or block if a peer dies mid-message. This controlled tiny message is why the outer watchdog is required. Receive before joining: a large message could otherwise fill a pipe and make the child wait while the parent waits for the child. The `finally` closes both endpoints and reaps the child. `finish()` escalates only the owned process if a bounded join fails. This simple lab may replace an original error with a cleanup error; production must preserve both diagnostic contexts. Parent and child exit status and result are separate channels of evidence.

**Expected properties:** parent PID differs from child; reported parent PID equals parent; parent state `[10]`, child state `[10, 5]`, result `25`, failure status `7`. PID values are not predetermined. Run `python process_demo.py`. Change input to `0`, predict the new state and output, then try `101` and confirm no worker is created. Do not add unbounded writes or arbitrary external data.

**Acceptance:** all five properties hold, invalid input raises `ValueError`, child handles close and no new active multiprocessing children remain after normal tests. The exercise does not prove every OS handle is released in all failures. Record command, runtime, actual output, exit code, your drawing and explanation of cleanup.

## 8. Process pools and futures

Starting a new process per tiny record wastes startup work. A pool reuses a limited set of worker processes. A parent-side executor coordinates submission and receives completed outcomes. Worker execution may finish in any order. A future is a parent-side handle to a scheduled computation, not a process handle or a serialized result itself.

```text
Parent coordinator
  submit(worker, small_args) -> Future (parent)
       | dispatch serialized call       ^ result/exception message
       v                                |
    Worker process A              Worker process B
    execute jobs                  execute jobs
```

The conceptual transport has separate dispatch and result paths; implementation details are not public scheduling contracts. The executor may have internal threads and queues. A future marked running means cancellation is no longer accepted; it may have been dispatched but not literally executing Python at that instant. Workers need not start all at once or receive equal work.

| API | Use and important limitation |
|---|---|
| `ProcessPoolExecutor(max_workers=2, mp_context=ctx)` | Creates a pool owner with at most two worker processes; startup may be lazy |
| `submit(fn, *args, **kwargs)` | Returns `Future`; transport can fail later, when future observed |
| `map(fn, iterable, chunksize=2)` | Iterates results in input order; 3.13 eager submission, use only small finite inputs |
| `as_completed(futures, timeout=...)` | Yields completed/cancelled futures; no total order for simultaneous completions; timeout relative to call |
| `wait(futures, return_when=FIRST_COMPLETED)` | Returns done/not-done sets; does not itself raise job errors |
| `future.result(timeout=...)` | Return value, job exception, cancellation or timeout; timeout does not stop work |
| `future.exception(timeout=...)` | Retrieve stored exception or `None`; may raise cancellation/timeout |
| `future.cancel()` | True for a successfully cancelled or already cancelled future; False if running/finished normally |
| `shutdown(wait=True, cancel_futures=False)` | Stop accepting work and release resources after pending/running work completes; pending cancellation opt-in |

Context-managed executor exit uses waiting shutdown. In Python 3.13 no public ProcessPoolExecutor method forcibly terminates all workers. Python 3.14 adds `terminate_workers()` and `kill_workers()`; these are destructive escalation APIs, not cancellation of a single future or transactional rollback. Do not use them in baseline examples. `shutdown(wait=False)` returns earlier but does not guarantee program exit while work remains. Avoid calling executor or future methods from a callable submitted to the same process pool: documented deadlock risk. Never demonstrate an unbounded deadlock.

`multiprocessing.Pool` is an alternative API, with `apply`, `map`, `apply_async`, `close`, `terminate`, and `join`. Its context-manager exit terminates rather than following the executor's drain-on-exit semantics. Do not interchange their cleanup idioms. This lesson uses `ProcessPoolExecutor` to build on the prior futures lesson. For worker-local initialization, use `initializer` and `initargs` with importable functions and appropriate startup data; a failing initializer can break the pool. Optional `max_tasks_per_child` (3.11+) recycles workers, is incompatible with fork, and introduces startup cost and version-specific caveats; not used here.

## 9. Guided Lab B — pickling and worker failure

**Objective:** distinguish dispatch failure, ordinary computation failure, return-value serialization failure and unexpected worker death. **Difficulty:** intermediate. **Contract:** two workers at most, finite inputs; output squares in input order from `map`; identify results as `(input, pid, square)` for submitted jobs. All three deliberate errors must be observed; no production resources or data. The `os._exit(7)` injection exits only the executing disposable child immediately, bypassing normal cleanup. It is not an example of routine cancellation. Never call it in the parent or use it with real shared state. Run under the watchdog.

Save as `pool_demo.py`:

```python
from concurrent.futures import ProcessPoolExecutor, as_completed
from concurrent.futures.process import BrokenProcessPool
import multiprocessing as mp
import os
import pickle


def square(n):
    return n * n


def identify(n):
    return n, os.getpid(), square(n)


def bad_job():
    raise ValueError("synthetic invalid record")


def bad_result():
    return lambda x: x


def crash_worker():
    # Only inside a disposable lab pool; no files or shared locks.
    os._exit(7)


def make_pool():
    return ProcessPoolExecutor(max_workers=2, mp_context=mp.get_context("spawn"))


def main():
    print("trusted pickle round trip:", pickle.loads(pickle.dumps([1, 2])))
    with make_pool() as pool:
        print("map:", list(pool.map(square, range(8), chunksize=2)))
        futures = [pool.submit(identify, n) for n in range(4)]
        for future in as_completed(futures, timeout=10):
            print("completion:", future.result())

        def nested(n):
            return n * n

        for name, future in [
            ("ordinary", pool.submit(bad_job)),
            ("nested", pool.submit(nested, 3)),
            ("result", pool.submit(bad_result)),
        ]:
            try:
                future.result(timeout=10)
            except (ValueError, AttributeError, pickle.PicklingError, TypeError) as exc:
                print(name, type(exc).__name__, str(exc))
            else:
                raise AssertionError(f"{name} unexpectedly succeeded")
        print("pool still works:", pool.submit(square, 9).result(timeout=10))
    with make_pool() as pool:
        try:
            pool.submit(crash_worker).result(timeout=10)
        except BrokenProcessPool:
            print("abrupt worker exit: BrokenProcessPool")
        else:
            raise AssertionError("crash unexpectedly succeeded")
        try:
            pool.submit(square, 1)
        except BrokenProcessPool:
            print("broken pool rejects submission")
        else:
            raise AssertionError("broken pool accepted work")
    with make_pool() as pool:
        print("new pool:", pool.submit(square, 4).result(timeout=10))


if __name__ == "__main__":
    main()
```

**Walkthrough:** `square` and `identify` are defined at module level. The first map returns the eight squares. The four submitted jobs may all run in one worker if small; that does not contradict `max_workers=2`. `as_completed` reports observed completions. The nested worker has no importable qualified name for ordinary standard pickling. `bad_result` is importable, but its return value is not. The ordinary `ValueError` is raised when the caller observes `result()`; the executor remains usable. The last two contexts exercise a fatal worker exit followed by explicit replacement. The first context deliberately catches several possible exception classes for demonstration; production code should classify the specific failure and retain contextual diagnostics rather than blindly suppress broad exceptions.

**Expected:** `[0, 1, 4, 9, 16, 25, 36, 49]`, ordinary `ValueError`, nested and result pickling-related errors (exact message/class may vary), later successful result `81`, `BrokenProcessPool` on abrupt failure and subsequent submission, then `16` from a new pool. On the tested runtime both serialization errors were `AttributeError`. All printed worker PIDs may be the same for the tiny jobs; do not assert completion order or exactly two distinct workers.

**Failure taxonomy and recovery:**

| Failure stage | Signal | Engineering response |
|---|---|---|
| Input validation | Parent `ValueError` | Reject before submission |
| Dispatch serialization | Future error | Repair importability or data contract, not automatic retry |
| Worker computation | e.g. propagated `ValueError` | Classify domain error, preserve job identity |
| Result serialization | Future error | Return supported small data; computation may already have occurred |
| Worker unexpectedly exits | `BrokenProcessPool` | Stop submissions; dispose pool; determine uncertain work outcomes; create replacement only under explicit policy |
| Caller timeout | `TimeoutError` | Decide whether to keep waiting or stop admitting; not proof of worker termination |

A broken pool is not a transient per-job error. Several futures can fail together, even if some jobs were already performing side effects. Never blindly retry writes: the parent may not know whether an external operation committed before worker death. A production coordinator needs idempotency keys, durable progress, reconciliation and an explicit bounded retry policy (Module 18). The lab uses pure operations, so replacement has no external state to reconcile.

## 10. Bounded admission, CPU workloads and performance reasoning

A process count limits simultaneous worker processes, not the number of submissions or the total bytes retained in the parent. Python 3.13 `map` eagerly collects input; 3.14 adds `buffersize`. `chunksize` combines multiple logical inputs into one dispatched task for process pools. Larger chunks can amortize transport overhead but worsen load balance and latency. The buffer in 3.14 is a submitted-task/result buffer, not a universal byte limit, and chunks can contain many records. Keep explicit input limits and a parent-owned submission window in the baseline.

```text
finite input -> parent coordinator -> <= K outstanding futures
                    |                          |
                    |                   <= W workers
                    |                          |
                    +--- observe result <------+
                    replenish only when capacity is available
```

An outstanding future here means submitted but not yet observed by our coordinator. It includes completed futures waiting to be collected. `W` and `K` are independent: W=2 and K=1 underutilizes the pool; W=2 and K=3 allows some queued work. K=3 is not a bound on every internal queue or bytes. Input and result arrays in this small lab are O(J); outstanding future bookkeeping is O(K). A worker calculating sum of squares using a generator requires a bounded number of live items at once (O(1) auxiliary objects, ignoring integer bit-width), O(n) arithmetic iterations. For J jobs total work is O(sum n_i) iterations. Parallel elapsed time depends on scheduling and transfer; it is not automatically divided by W. Real input and result memory may dominate interpreter memory, and RSS includes shared mappings. Do not report Python allocation or a byte count of pickle as total memory. Module 21 teaches actual memory analysis.

### 10.1 Model selection and measurement

A coarse-grained independent pure-Python computation is a candidate for multiprocessing under a conventional GIL. Tiny jobs, shared state, native libraries that release the GIL, strict latency requirements, limited RAM or one CPU equivalent may make another approach better. Profile and remove unnecessary work first. The sum-of-squares example deliberately performs a loop to create a teaching workload; the closed-form formula is the better real algorithm for this exact problem.

Define a timing boundary before comparing implementations. Wall-clock `perf_counter()` includes elapsed waiting and compute, while parent `process_time()` alone excludes CPU consumed in child processes. To measure total worker CPU demand, instrument workers and account for parent and worker scopes separately; do not add overlapping wall times and call the sum elapsed time. Different PIDs prove distinct process identities, not simultaneous core execution.

Worked illustrative calculation: sequential 200 ms, two-worker batch 120 ms. Speedup = 200/120 = 1.67×; time reduction = (200−120)/200 = 40%; efficiency relative to two workers = 1.67/2 ≈ 83.3% (a ratio, not measured utilization). With eight jobs, batch throughput ≈ 8/0.12 = 66.7 jobs/s. Throughput from a batch median is not a measured sustained service rate. If startup costs an additional 100 ms, fresh-pool duration is 220 ms, slower than sequential. These figures are illustrative, not observations.

## 11. Guided Lab C — CPU batch coordinator and fair comparison

**Difficulty:** intermediate to advanced foundations. **Purpose:** construct a parent-owned bounded coordinator; compare correctness against a mathematical oracle; distinguish lifecycle-inclusive and reused-pool timing. **Input:** list or tuple of at most 16 nonnegative integers ≤ 400,000, rejecting bool. **Output:** tuple of sums in input order, observed maximum outstanding futures and set of worker PIDs. **Policy:** fail-fast on unexpected error; no partial success returned; cancel not-yet-dispatched futures best effort and let the owner exit the pool. Do not reuse a supplied pool after an unclassified failure. No external side effects. Explicit workers 1–2 and window 1–4. Absolute observation deadline of 10 seconds per parallel batch, separate from actual shutdown. Overall watchdog remains 40 seconds.

The independent sum formula is `n*(n-1)*(2*n-1)//6` for integers 0 through n−1. For n=3, 0²+1²+2²=5 and 3×2×5/6=5. Preserve input order by index even if results arrive out of order or values repeat. In this lab all outputs fit into memory because J≤16. Do not scale by merely removing validation.

Save as `cpu_batch.py`:

```python
from concurrent.futures import ProcessPoolExecutor, FIRST_COMPLETED, wait
import multiprocessing as mp
import os
from statistics import median
from time import perf_counter

MAX_JOBS = 16
MAX_N = 400_000


def validate(items):
    if not isinstance(items, (list, tuple)) or len(items) > MAX_JOBS:
        raise ValueError("expected a list/tuple of at most 16 jobs")
    if any(type(n) is not int or not 0 <= n <= MAX_N for n in items):
        raise ValueError("each job must be an int in 0..400000")
    return tuple(items)


def compute(n):
    if type(n) is not int or not 0 <= n <= MAX_N:
        raise ValueError("invalid work size")
    return sum(i * i for i in range(n)), os.getpid()


def sequential(items):
    return tuple(compute(n)[0] for n in validate(items))


def execute(pool, items, window):
    items = validate(items)
    if type(window) is not int or not 1 <= window <= 4:
        raise ValueError("window must be 1..4")
    source = iter(enumerate(items))
    pending = {}
    results = [None] * len(items)
    pids = set()
    peak = 0
    deadline = perf_counter() + 10

    def replenish():
        nonlocal peak
        while len(pending) < window:
            item = next(source, None)
            if item is None:
                break
            index, n = item
            pending[pool.submit(compute, n)] = index
            peak = max(peak, len(pending))

    try:
        replenish()
        while pending:
            remaining = deadline - perf_counter()
            if remaining <= 0:
                raise TimeoutError("batch observation deadline expired")
            done, _ = wait(pending, timeout=remaining, return_when=FIRST_COMPLETED)
            if not done:
                raise TimeoutError("batch observation deadline expired")
            for future in done:
                index = pending[future]
                value, pid = future.result()
                results[index] = value
                pids.add(pid)
                del pending[future]
            replenish()
    except BaseException:
        for future in pending:
            future.cancel()
        raise
    return tuple(results), peak, pids


def new_pool(workers):
    if type(workers) is not int or not 1 <= workers <= 2:
        raise ValueError("workers must be 1 or 2")
    return ProcessPoolExecutor(max_workers=workers, mp_context=mp.get_context("spawn"))


def parallel(items, workers=2, window=3):
    items = validate(items)
    if type(window) is not int or not 1 <= window <= 4:
        raise ValueError("window must be 1..4")
    with new_pool(workers) as pool:
        return execute(pool, items, window)


def main():
    items = [400_000, 350_000, 300_000, 250_000] * 2
    expected = tuple(n * (n - 1) * (2 * n - 1) // 6 for n in items)
    samples = {"sequential": [], "cold": [], "warm": []}
    observed_pids = set()
    with new_pool(2) as pool:
        assert execute(pool, items, 3)[0] == expected
        assert sequential(items) == expected
        for round_no in range(3):
            operations = ["sequential", "cold", "warm"]
            operations = operations[round_no:] + operations[:round_no]
            for mode in operations:
                start = perf_counter()
                if mode == "sequential":
                    result = sequential(items)
                else:
                    result, peak, pids = (parallel(items) if mode == "cold"
                                          else execute(pool, items, 3))
                elapsed = perf_counter() - start
                assert result == expected
                if mode != "sequential":
                    assert peak <= 3 and len(pids) <= 2
                    observed_pids.update(pids)
                samples[mode].append(elapsed * 1000)
    for mode, values in samples.items():
        print(f"{mode}: samples_ms={[round(v, 3) for v in values]} "
              f"median_ms={median(values):.3f}")
    print(f"worker_pids_across_pools={sorted(observed_pids)}")
    print("all outputs match closed-form oracle")


if __name__ == "__main__":
    main()
```

**Execution trace:** validate before starting workers, create iterator of indexed jobs, submit up to K, wait for a completed set with remaining deadline, retrieve outcomes, insert at original indexes, remove observed futures and refill. The parent alone mutates `pending` and results; no shared worker state is required. `replenish()` is nested because it executes only in the parent, not as a worker. This is a useful distinction: not all nested functions are prohibited, only those that need unsupported cross-process transfer. The returned PID set reports identities across this batch, not concurrency duration. If a job fails during retrieval the exception exits the loop and the owner scope drains as appropriate. Other already dispatched jobs may finish; their results are discarded by the fail-fast contract. Secondary concurrent exceptions are not individually reported by this simple coordinator; File 15 and the project develop stronger lifecycle/accounting policies.

**Benchmark method:** same eight integer inputs and oracle; three rounds, rotated mode order; warm-up of sequential and reusable pool before measurement; validation and output construction included; fresh pool includes creation/shutdown, reused batch excludes them. Oracle check outside timing. The reusable pool stays open during all modes, so its idle processes may affect memory and system activity. The sequential implementation returns values only, whereas parallel paths track PIDs/window as diagnostics and fresh path validates twice; comparison is of complete respective batch APIs, not isolated arithmetic or perfectly identical overhead. Separate fresh-process runs would be a better production benchmark. Three repetitions are a limited teaching sample, not a statistically established regression threshold. Record every sample and any system noise. Do not set pass/fail based on speedup.

Run `python cpu_batch.py`. Expected properties: all results match oracle; peak ≤3 and per-batch worker PID count ≤2; actual timing and PIDs vary. If process startup is slower than the calculation, fresh execution can be slower. Warm execution can be faster, similar or slower depending on resources and granularity. No CPU speedup is guaranteed. See observed sample below.

**Observed reference run (CPython 3.13.5 conventional, Linux x86-64, 5 visible logical CPUs, CPU quota 4 equivalents, memory limit 4 GiB):**

| Mode | Three samples (ms) | Median (ms) |
|---|---|---:|
| Sequential | 94.839, 93.281, 92.677 | 93.281 |
| Fresh pool | 930.755, 850.614, 866.325 | 866.325 |
| Reused pool | 52.095, 52.352, 50.611 | 52.095 |

All results matched the independent formula. Reused-pool speedup was approximately 1.79× and fresh-pool speedup approximately 0.108×; the fresh pool was slower. This is an observed synthetic batch comparison, not proof of general performance or measured simultaneous execution.

**Independent variation:** run with smaller sizes `[100, 200, 300, 400]*2`, then original sizes. Do not exceed the lab's validated limits. Change one factor at a time (worker count or window), keep all samples and recalculate speedup. Explain why more processes may lose on smaller tasks. Record CPU quota/affinity, version, interpreter build and actual outputs. Compare separate runs if idle-pool interference seems relevant. Do not claim memory improvements without independent measurement.

## 12. Verification, failure analysis and debugging

Save as `test_process_labs.py` in the same directory. **Objective:** verify behaviour independently rather than accepting printed output. The event-gated test establishes that a worker has started before asserting running cancellation/timeout semantics. It uses context-compatible events passed at startup via initializer, not a raw Event submitted later as an arbitrary job argument. `finally` releases the gate even if an assertion fails; worker has an internal finite wait. Tests check active multiprocessing children before/after each method in a disposable process. That is not a universal file-descriptor, resource-tracker or descendant leak test.

```python
import multiprocessing as mp
import os
import pickle
import subprocess
import sys
import unittest
from concurrent.futures import ProcessPoolExecutor
from concurrent.futures.process import BrokenProcessPool
from pathlib import Path

import cpu_batch as batch
import pool_demo as pool_lab
import process_demo as raw


_STARTED = None
_RELEASE = None


def init_gate(started, release):
    global _STARTED, _RELEASE
    _STARTED, _RELEASE = started, release


def gated_job():
    _STARTED.set()
    if not _RELEASE.wait(8):
        raise TimeoutError("gate expired")
    return 42


class ProcessTests(unittest.TestCase):
    def setUp(self):
        self.before = {p.pid for p in mp.active_children()}

    def tearDown(self):
        self.assertEqual({p.pid for p in mp.active_children()}, self.before)

    def test_isolation_and_ipc(self):
        pid, parent, state, result = raw.run_child(5)
        self.assertNotEqual(pid, os.getpid())
        self.assertEqual(parent, os.getpid())
        self.assertEqual((state, result, raw.STATE), ([10, 5], 25, [10]))

    def test_exit_status(self):
        self.assertEqual(raw.run_failure(), 7)

    def test_raw_invalid(self):
        for value in (True, -1, 101, "5"):
            with self.subTest(value=value), self.assertRaises(ValueError):
                raw.run_child(value)

    def test_import_safe(self):
        result = subprocess.run(
            [sys.executable, "-c", "import process_demo, pool_demo, cpu_batch; print('imported')"],
            cwd=Path(__file__).parent, capture_output=True, text=True, timeout=10, check=True,
        )
        self.assertEqual(result.stdout.strip(), "imported")
        self.assertEqual(result.stderr, "")

    def test_map_and_future(self):
        with pool_lab.make_pool() as pool:
            self.assertEqual(list(pool.map(pool_lab.square, range(8), chunksize=2)),
                             [0, 1, 4, 9, 16, 25, 36, 49])
            n, pid, value = pool.submit(pool_lab.identify, 3).result(timeout=10)
            self.assertEqual((n, value), (3, 9))
            self.assertNotEqual(pid, os.getpid())

    def test_ordinary_failure_and_reuse(self):
        with pool_lab.make_pool() as pool:
            with self.assertRaisesRegex(ValueError, "synthetic invalid record"):
                pool.submit(pool_lab.bad_job).result(timeout=10)
            self.assertEqual(pool.submit(pool_lab.square, 9).result(timeout=10), 81)

    def test_pickle_failures_and_reuse(self):
        def nested(n):
            return n
        with pool_lab.make_pool() as pool:
            for future in (pool.submit(nested, 1), pool.submit(pool_lab.bad_result)):
                with self.assertRaises((AttributeError, pickle.PicklingError, TypeError)):
                    future.result(timeout=10)
            self.assertEqual(pool.submit(pool_lab.square, 2).result(timeout=10), 4)

    def test_broken_pool_and_recovery(self):
        with pool_lab.make_pool() as pool:
            with self.assertRaises(BrokenProcessPool):
                pool.submit(pool_lab.crash_worker).result(timeout=10)
            with self.assertRaises(BrokenProcessPool):
                pool.submit(pool_lab.square, 2)
        with pool_lab.make_pool() as replacement:
            self.assertEqual(replacement.submit(pool_lab.square, 2).result(timeout=10), 4)

    def test_batch_bounds_and_oracle(self):
        items = [0, 1, 2, 3, 100, batch.MAX_N, 2]
        expected = tuple(n * (n - 1) * (2 * n - 1) // 6 for n in items)
        self.assertEqual(batch.sequential(items), expected)
        for workers in (1, 2):
            with batch.new_pool(workers) as pool:
                for window in (1, 2, 4):
                    with self.subTest(workers=workers, window=window):
                        result, peak, pids = batch.execute(pool, items, window)
                        self.assertEqual(result, expected)
                        self.assertEqual(peak, window)
                        self.assertTrue(1 <= len(pids) <= workers)
                        self.assertNotIn(os.getpid(), pids)

    def test_empty(self):
        self.assertEqual(batch.parallel([]), ((), 0, set()))

    def test_invalid_batch(self):
        for items in ([True], [-1], [batch.MAX_N + 1], ["3"], [1] * 17, iter([1])):
            with self.subTest(items=items), self.assertRaises(ValueError):
                batch.parallel(items)
        for workers, window in ((0, 1), (3, 1), (True, 1), (2, 0), (2, 5), (2, True)):
            with self.subTest(workers=workers, window=window), self.assertRaises(ValueError):
                batch.parallel([1], workers, window)

    def test_running_timeout_and_cancellation(self):
        ctx = mp.get_context("spawn")
        started, release = ctx.Event(), ctx.Event()
        with ProcessPoolExecutor(max_workers=1, mp_context=ctx,
                                 initializer=init_gate, initargs=(started, release)) as pool:
            future = pool.submit(gated_job)
            try:
                self.assertTrue(started.wait(5))
                self.assertTrue(future.running())
                self.assertFalse(future.cancel())
                with self.assertRaises(TimeoutError):
                    future.result(timeout=0)
            finally:
                release.set()
            self.assertEqual(future.result(timeout=5), 42)

    def test_shutdown_rejects_submit(self):
        with pool_lab.make_pool() as pool:
            self.assertEqual(pool.submit(pool_lab.square, 2).result(timeout=10), 4)
        with self.assertRaises(RuntimeError):
            pool.submit(pool_lab.square, 2)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run `python test_process_labs.py` under the same watchdog. The normal expected result is 13 test methods passing. The six worker/window configurations independently verify order, values, and bounds. The invalid-input tests include bool, negative, oversized, unsupported types and oversized batches. Import safety is checked in a fresh interpreter; the import test does not prove all possible module import paths safe. The gate test avoids relying on a sleep to guess whether a job started. Pending-future cancellation is intentionally not asserted: process pools can mark futures running before target execution, and scheduling is not a stable test precondition.

### 12.1 Troubleshooting runbook

| Symptom | Investigate before modifying code | Corrective direction |
|---|---|---|
| Startup `RuntimeError` mentioning bootstrapping | Did an imported module create workers at top level? | Move launch inside guarded entry point; test safe import |
| `Can't get local object` / `PicklingError` | Callable, args, return value; importable qualified name | Top-level worker; supported data contract |
| Child cannot locate attribute in module | Run mode, shadowed module, mismatch between definitions | Launch real script from correct environment |
| Parent sees no raw result | Exit code, pipe endpoints, receive ordering | Ensure explicit IPC and close redundant handles |
| Future times out | Is work still running, blocked, or already dispatched? | Stop admissions, inspect owned worker, use bounded supervision |
| Broken pool | Worker exit, failed initialization, OS memory limit, native crash | Dispose, capture diagnosis, reconcile unknown outcomes |
| High CPU but lower throughput | Oversubscription, quota, copies, small tasks | Reduce workers, measure warm vs cold, choose larger jobs |
| Parent memory grows | Eager submissions, retained results, payload size | Bound window, record size and sink; inspect memory separately |
| Shutdown hangs | Child blocked on channel, nested executor wait, unbounded task | Avoid circular waits; isolate and supervise |

Do not infer an OOM kill or segmentation fault from `BrokenProcessPool` alone. A process ID may be recycled; correlate timestamps and owned process handles. Avoid inspecting unrelated processes or logging sensitive data. On Linux use read-only local tools such as `ps` for known owned PIDs; on Windows use Task Manager or authorized process-tree tooling. Cleanup escalations are last resorts. No deliberately unbounded hangs are part of this lesson.

## 13. Version and platform compatibility

| Topic | CPython 3.13 baseline | CPython 3.14 comparison |
|---|---|---|
| Explicit spawn | Windows and supporting POSIX systems | Same supported context concept |
| Default start method | Windows/macOS spawn; many other POSIX systems fork | Fork no longer default anywhere; forkserver default on supporting POSIX platforms other than those retaining spawn; 3.14.9+ falls back to spawn if no writable temporary directory is available |
| Process pool default worker count | `os.process_cpu_count()` basis, fallback when unknown; Windows limit applies | Similar basis; explicit worker count still preferred |
| `map` | `chunksize` supported; no `buffersize` | Adds `buffersize` |
| Abrupt pool shutdown | No public terminate/kill workers methods on executor | Adds `terminate_workers`, `kill_workers` |

Start method support depends on OS and environment. Inspect `get_all_start_methods()` and `get_start_method()` rather than assuming defaults. `fork` copies process state and can inherit locks held by vanished threads; avoid forking multithreaded applications. `forkserver` delegates child creation to a server. These are orientation notes only; File 16 treats methods in depth. Frozen binaries have additional platform limitations; ordinary scripts here do not require `freeze_support()`, but frozen Windows applications may. Libraries should accept a caller-owned multiprocessing context where possible instead of changing global state. CPython 3.14, Windows, macOS and free-threaded builds are not empirically verified by the reference run; repeat tests before claiming support. CPython version and build are not equivalent to actual GIL status. No native extension compatibility guarantee is made.

## 14. Production applications and architecture decisions

| Domain | Candidate use | Critical constraints |
|---|---|---|
| Data engineering | Independent parsing or transformation partitions | Record size, partition skew, bounded sink, ordering |
| ML/MLOps | CPU feature extraction and preprocessing | Native library thread count, per-worker model memory, determinism |
| Backend | Isolated CPU calculation service | Request deadline, backpressure, pool ownership, restart policy |
| GenAI / RAG | CPU document cleaning or parsing before embedding calls | Avoid copying huge documents/models; asynchronous network calls use different model |
| AI infrastructure | CPU-side batching around inference | GPU contexts and process creation may be incompatible; accelerator memory is distinct; defer GPU runtime design |
| SRE / DevOps | Local CPU-intensive maintenance jobs | Resource quotas, supervised shutdown, metrics and failure recovery |

Example architecture decision: a service must process 10,000 independent documents. First establish a sequential baseline and correctness oracle. Bound document sizes before admission and avoid retaining 10,000 futures. Choose a small process pool for measured Python parsing hotspots, reuse it under an application lifecycle owner, send compact descriptors, validate results and stream them to a bounded sink. Preserve document IDs to reconcile failures. Network retrieval may instead use asynchronous I/O (later SC04). Measure throughput and request latency including startup, queueing and downstream writes. A process pool is a local compute resource, not a durable job broker or distributed system. If CPU demand is low or native code already parallelizes, reject the extra process complexity. No real infrastructure or GPU experiment is required here.

Document an ADR with context, workload evidence, alternatives (sequential, threads, processes), CPU/memory budgets, payload contract, failure policy, measurement boundaries and rollback. Include why the chosen model could become unsuitable when workload changes.

## 15. Independent practice and mastery

### Exercise 1 — import-safe worker module (beginner)

Create `workers.py` with a top-level function calculating `n*n` and a separate guarded CLI script that maps at most eight inputs with explicit spawn and two workers. Use valid integers 0..100, reject invalid types before creating a pool. Verify import produces no output or child creation; compare results with a simple sequential oracle; record worker PIDs. Hint: pass the function object, not its return value. Acceptance: same eight values in input order, no new active children after the scope, import-safe entry point. Use the same environment and watchdog. Do not deliberately remove the guard and execute recursive startup.

### Exercise 2 — diagnose unsupported transport (intermediate)

Design a small job record using only supported values. Predict whether a local nested callable, a top-level callable and a supported return tuple can be transferred. Use the existing lab's controlled negative cases; do not deserialize external data. Repair the nested worker by relocating it into an importable module. Add a test for invalid input and a valid result after the serialization failure. Acceptance: explain which stage failed, record actual exception type, prove corrected output and clean exit. Do not add cloudpickle/dill merely to mask the design issue.

### Exercise 3 — bounded CPU feature extractor (intermediate)

Use at most 16 synthetic integer records. Create a new feature function (e.g. count values divisible by 3 in a bounded range) with an independent formula or simple verified oracle. Implement a submission window of 1–4 and process count 1–2; preserve duplicate IDs by position; test empty input, max allowed input, invalid input and a deliberate ordinary failure. Use a pure function and fail-fast policy. Compare sequential and fresh/reused pool durations using the same measured boundaries as Lab C; retain all samples. Hint: map futures to indexes; replenish only after observing outcomes. Acceptance: all outputs equivalent, window respected, errors surfaced, no new active children, defensible ADR regardless of speedup. Do not change tests to accommodate a broken implementation.

### Exercise 4 — controlled recovery decision (advanced foundations)

Using only the provided disposable broken-pool scenario, design a failure-state diagram and add a test asserting new submissions to a broken pool fail and a separately constructed pool processes a pure job correctly. Do not add more crash injection or arbitrary process termination. Explain what would be uncertain for a non-idempotent database write; propose a reconciliation contract without connecting to a database. Acceptance: state transition explained, original failure preserved, no automatic replay of uncertain writes, independent cleanup evidence.

### Knowledge check (answer without AI or notes first)

1. Why can two GIL-enabled processes execute Python simultaneously while two conventional Python threads may not?
2. Why does the parent list remain `[10]` in Lab A? Name an exception to ordinary separate memory.
3. What does `join(timeout)` return? How do you detect whether the child actually exited?
4. Why is receiving a large pipe message after joining potentially unsafe?
5. Explain why a top-level worker can be transferable but a nested function is not generally supported.
6. Why can `pickle.dumps()` succeeding locally still be insufficient for spawn?
7. Which failure path occurs when a worker returns an unpicklable result? Could side effects already have occurred?
8. What does the main guard prevent? What does it not prevent?
9. Distinguish an ordinary `ValueError` from `BrokenProcessPool`; explain replacement policy.
10. Can `future.result(timeout=0)` stop a dispatched job? What does `cancel()` mean?
11. For W=2, K=4, what is bounded? What is not bounded?
12. If fresh-pool duration exceeds sequential duration but reused-pool duration is lower, explain both results without claiming universal speedup.
13. How would native-library threads or container quota change your worker selection?
14. Why is a process boundary not a security sandbox?
15. Which default change in 3.14 motivates explicit context selection?

Assess by drawing original memory/IPC and lifecycle diagrams, correctly answering at least 13/15 questions and all safety-critical questions (3, 4, 7–11, 14), executing all tests, completing Exercises 1–3 independently and defending Exercise 4. If any safety-critical answer is wrong, revise before proceeding. This is a proposed lesson-local readiness gate, not a substitute for the module's official completion gate or learner assessment by an instructor.

### Evidence and AI-assisted coding discipline

Create a separate learner evidence note with: date, OS/architecture, exact interpreter/version/build and GIL state, CPU availability/quota, RAM constraint, commands, code revision/hash, inputs and limits, expected and actual outputs, exit statuses, test counts, timing samples, medians and calculation, failure analysis, cleanup checks, untested conditions and ADR. Keep raw observations even when slower. Never paste sensitive paths or credentials. State whether examples were manually written or AI-assisted. Explain every change and re-run a modified test without AI. Add at least one holdout test derived independently (e.g. duplicate IDs and zero-sized jobs); do not replace assertions with prints, mock away all actual process behavior or disable failures. If generated code claims a result that your runtime does not reproduce, investigate and record it rather than altering the evidence. A successful run is not proof of mastery or production readiness.

## 16. Summary and curriculum handoff

Separate processes provide interpreter and address-space isolation, making coarse independent CPU work a candidate for parallel execution. They require explicit communication, import-safe workers, compatible serialized inputs and results, and lifecycle ownership. A pool amortizes startup but requires bounded admission and failure observation. Ordinary worker errors and fatal worker exits require different recovery. Timeouts and cancellation are not synonymous with termination. Measure actual workloads and verify outputs independently.

Next: `16-multiprocessing-start-methods-fork-spawn-and-forkserver.md` in the same subcategory. You should now be able to explain why this file deliberately used explicit spawn; the next lesson compares start methods and their inheritance/compatibility implications. Do not advance until the independent readiness checks are satisfied.
