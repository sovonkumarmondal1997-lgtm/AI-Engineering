# 01 — Concurrency Vocabulary

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC01-Concurrency-Models-and-Runtime-Constraints  
**Level:** Beginner → intermediate → production-oriented foundations  
**Teaching baseline:** CPython 3.13, conventional GIL-enabled build; standard library only  
**Suggested study time:** 3–5 hours, plus remediation if necessary.

## 1. Purpose, outcomes and learning sequence

A program that must read records, call services or perform calculations needs more than correct individual functions. It must decide which operations may overlap, which results must exist first, how much execution capacity is available, and who is responsible for completion. Concurrency is the engineering discipline of organizing overlapping work; it is not a synonym for faster code.

This first lesson establishes the language needed to reason about Module 19's threads, processes, queues and asynchronous tasks, and Module 21's measurements. It also prepares you to design the stage-level concurrent API collector and streaming log toolkit. You will not yet implement a general worker pool or production asynchronous client.

By the end you should be able to:

- Draw and explain sequential, concurrent and parallel execution, including on a single execution resource.
- Distinguish synchronous/asynchronous interfaces from blocking/non-blocking operations.
- Explain programs, processes, threads, coroutines, tasks, futures, scheduling, context switches and memory ownership.
- Classify CPU-bound, I/O-bound and mixed workloads; reason about dependencies, ordering, nondeterminism and capacity.
- Compute latency, throughput and simple elapsed-time ratios; explain why a waiting-time experiment is not proof of CPU parallelism.
- Run, test, independently modify and defend small bounded Python demonstrations.
- Translate a log ingestion or model-serving problem into an execution timeline, with limits and explicit completion ownership.

Work in this order: revise → learn vocabulary → draw timelines → predict the examples → execute them → trace outputs → test failure paths → solve independent problems → review your decisions. Do not advance on the strength of successful execution alone.

## 2. Prerequisites and readiness check

| Prior curriculum | Required knowledge | Remediation if missing |
|---|---|---|
| Computer Fundamentals: CPU organization, OS/process management, memory | CPU cores, OS, process/thread, scheduling, RAM versus virtual address space | Revisit process state and CPU scheduling; draw a process with two threads. |
| C01, Modules 03 and 04 | Function call, argument, return, control flow | Trace two ordinary calls and explain why the second begins after the first returns. |
| C02, Modules 06, 07 and 14 | Exceptions, cleanup, files, elapsed-time measurement | Raise a controlled exception inside a `with` block; revise `time.perf_counter()`. |
| C04, Module 08 | Run a script, import a module, main guard | Run a small `.py` script locally. |
| C05, Module 09 | Assertions and basic tests | Write a test for a function returning a wrong value. |

Answer before coding: (1) Can two waiting operations overlap on one core? (2) Can two processes use the same numerical virtual address without referring to the same physical memory? (3) When an exception leaves a file's `with` block, what happens? (4) What is a function's return value? Expected reasoning: yes, waiting does not occupy a CPU continuously; yes, address spaces are independently mapped; the context manager is exited and normally closes the file; it is the result delivered to the caller. If you cannot explain these in your own words, revise the corresponding prerequisites.

## 3. First principles: work, time and execution

A **job** is a unit of application work, such as parsing a record. A **worker** is an execution unit responsible for doing jobs. A **workload** is the jobs and resource demands over a time interval. **Execution** is the actual performance of instructions; a job can exist for longer than it executes on a CPU.

Imagine one cook preparing two meals. If the cook finishes the first before starting the second, that is sequential organization. If the cook starts heating one meal and prepares another while the first is heating, the jobs overlap. Two cooks chopping at the same instant illustrate parallel activity. The analogy is useful only for understanding progress, not for predicting a particular operating-system schedule.

Use three dimensions rather than a single label:

| Dimension | Question |
|---|---|
| Work organization | Must one job finish before another starts, or can their lifetimes overlap? |
| Physical execution | Are instructions from different jobs actually executing simultaneously on separate execution resources? |
| Interface contract | Does the caller receive a completed result now, or a mechanism to observe completion later? |

### 3.1 Sequential execution

A single flow completes A before beginning B. For example, read a file, parse its contents, then write the result. A required dependency may make this order essential. Sequential organization is often the simplest to test and operate, and may be fastest for tiny jobs.

### 3.2 Concurrent execution

Two or more jobs are in progress during overlapping lifetimes. Their instructions may alternate on one logical CPU, or execute in parallel on more than one. A waiting job remains in progress even when it is not executing instructions. Concurrency lets other useful work progress while an independent operation waits.

### 3.3 Parallel execution

Different work executes at the same instant on distinct execution resources (e.g., logical CPUs or suitable GPU execution units). Parallelism needs available hardware capacity and an execution model capable of using it. A program with many threads or tasks is not necessarily executing them in parallel. We use job-level terminology: a job can also internally exploit parallelism without overlapping another application job.

### 3.4 Execution timelines

The following are **illustrative schedules**, not measurements. Each column is one equal time interval; `R` = running instructions, `W` = waiting, `-` = not started or already complete.

```text
Time slot          1  2  3  4  5  6
Sequential A       R  R  R  -  -  -
Sequential B       -  -  -  R  R  R
CPU allocation     A  A  A  B  B  B
```

```text
Time slot          1  2  3  4  5  6
Concurrent A       R  W  W  R  -  -
Concurrent B       -  R  W  W  R  -
One CPU allocation A  B  -  A  B  -
```

A and B have overlapping lifetimes, but at most one runs at a time. In slot 3 both jobs wait. A timer or I/O operation may progress elsewhere in the system.

```text
Time slot          1  2  3  4
Parallel A         R  R  R  -
Parallel B         R  R  R  -
CPU 0 allocation   A  A  A  -
CPU 1 allocation   B  B  B  -
```

Both jobs run at the same time. In this sense parallel execution of separate jobs is a form of concurrent execution, but concurrency does not imply parallel execution. A concurrent design can run on one core. Merely seeing `A started`, `B started`, `A ended` in a log shows overlapping application activity, not simultaneous CPU instruction execution.

## 4. Synchronous, asynchronous, blocking and non-blocking

These concepts describe different aspects of a system. Always identify whose progress is affected.

**Synchronous interface:** the caller obtains the operation's completed result (or failure) before proceeding past that call. It may return very quickly or wait for slow I/O.

**Asynchronous interface:** submission and completion can be separated; the caller can do other work and later observe the result through a handle, notification or awaitable. The work might complete immediately; asynchronous does not promise parallel execution or even overlapping jobs if the caller waits after every submission.

**Blocking operation:** the execution unit making a call cannot proceed until the call finishes or its wait ends. For a blocking file read the calling thread may be parked by the OS; other threads may still progress. A CPU-heavy call can also monopolize an event-loop thread even though it is computing rather than sleeping.

**Non-blocking operation:** an operation does not wait for unavailable readiness; it may report that the result is not ready or arrange a later notification. Non-blocking is not the same as instantaneous, wait-free or always successful.

| Example | Interface | Progress consequence |
|---|---|---|
| `len([1, 2])` | Synchronous | Immediate small computation in normal use; no external readiness wait. |
| Ordinary blocking file read | Synchronous | Caller may wait for data; caching may make it quick. |
| Submitting work to an executor | Asynchronous completion handle | Caller can proceed after submission; submission itself can incur overhead. |
| Non-blocking socket read | Immediate attempt | May return bytes or raise `BlockingIOError` when not ready. |
| Await a pending asynchronous timer | Asynchronous completion | Current coroutine suspends, allowing loop to run other tasks. |
| Call `time.sleep()` inside a coroutine | Synchronous blocking call | The event-loop thread waits; other tasks on that loop cannot run during that call. |

An asynchronous API can still contain blocking implementation steps. A non-blocking socket interface does not create worker threads or make the CPU execute more instructions at once. Conversely, two ordinary blocking calls made from separate threads can overlap. An `await` can suspend a coroutine; if the awaited object is already ready, it may continue without giving another task a turn. Calling an `async def` coroutine function alone creates a coroutine object; it does not run the body or schedule a task.

```text
Synchronous: caller -> request -> waits -> result -> next instruction
Asynchronous: caller -> submit -> handle -> other work -> observe completion
```

In Python, awaiting one operation immediately and then awaiting another can still be sequential. Async is a way to structure coordination, not an automatic speed enhancement.

## 5. Programs, processes and threads

A **program** is code and associated data/instructions, such as a Python script on disk. A **process** is a running instance with an OS-managed identity (PID), virtual address space and resources. Launching the same script twice normally creates separate processes. A **thread** is a schedulable flow of execution within a process, with its own execution context (registers, instruction position and stack) while sharing the process address space and many resources. Every ordinary Python process begins with a main thread; it may create worker threads.

```text
Process P1 (PID 100, illustrative)
+------------------------------------------------+
| Shared address space: objects, modules, heap   |
| Open process resources                         |
|                                                |
| Thread T1: registers, stack, instruction point |
| Thread T2: registers, stack, instruction point |
+------------------------------------------------+
                       OS-enforced address-space boundary
Process P2 (PID 101, illustrative)
+------------------------------------------------+
| Separate virtual address space and resources   |
| Thread T3: registers, stack, instruction point |
+------------------------------------------------+
```

A stack is per thread as an execution convention, not an access-control barrier inside the same process. Threads can refer to the same Python object. If both change it without an agreed coordination policy, results can depend on ordering. Prefer independent inputs and clearly owned outputs. Processes normally have separate virtual address spaces; explicit interprocess communication (IPC), shared memory or mapped files can exchange or share data. Isolation is not a complete security sandbox. Process boundaries add communication, copying or serialization costs; threads add stack and scheduling costs. Detailed shared-state correctness is Lesson 05; process mechanisms are Lessons 04 and 16.

## 6. CPU resources and scheduling

A physical core contains execution hardware. Simultaneous multithreading can expose more than one logical CPU per physical core; those logical CPUs share hardware resources. OS scheduling assigns runnable threads to logical CPUs. Hardware count is not necessarily the capacity you may use: affinity, container quota, competing processes, power limits, memory bandwidth and native library worker pools all matter.

### 6.1 State model and scheduling

A simplified lifecycle, not an exact Linux or Windows state enumeration:

```text
Created -> Runnable -> Running -> Finished
             ^          |  |
             |          |  +-- wait for I/O/timer --> Waiting
             |          |                               |
             +-- preempt/yield                          |
             +------------------- wakeup ---------------+
```

A runnable thread is eligible for CPU time but might not be executing. A running thread executes on a logical CPU. A waiting thread is not runnable until its wait condition changes. On wakeup it usually becomes eligible, not guaranteed to run immediately.

**Preemptive scheduling:** the OS can interrupt a running thread and schedule another, for example in response to a timer, priority or readiness change. A thread need not voluntarily return control. A specific fixed time-slice length or fairness order is not a portable guarantee.

**Cooperative scheduling:** a unit of work gives the scheduler an opportunity to run another unit, such as by suspending at an incomplete `await`. In the normal asyncio event loop, a long-running coroutine that never suspends can delay every other task on the same loop. The OS may still preempt the entire event-loop thread. These scheduling layers coexist.

**Context switch:** changing the currently executing thread involves preserving its execution context and restoring another's. Changing processes may also change address-space context. Cache and translation-cache effects can introduce additional overhead. A coroutine switch preserves the suspended coroutine's execution state at the runtime level; it need not involve an OS thread switch. Neither switching cost nor frequency is constant across workloads and systems.

### 6.2 Python runtime constraint (preview)

The Python language does not require a Global Interpreter Lock (GIL). In conventional GIL-enabled CPython, threads in the same interpreter generally cannot execute Python bytecode simultaneously. Blocking operations such as `time.sleep()` can release the GIL, and some native extensions release it during native computations. Separate processes can use separate interpreters and can execute Python work simultaneously if hardware permits. CPython 3.13 also has an optional experimental free-threaded build; a version number alone is not proof of the build or actual GIL status. Do not treat GIL-enabled execution as protection for application-level invariants. Lesson 14 owns the full version and extension compatibility analysis.

## 7. Coroutines, tasks, futures and event loops

| Term | What it represents | What it is not |
|---|---|---|
| Coroutine function | An `async def` function without `yield` | A running thread |
| Coroutine object | A resumable computation created by calling a coroutine function | Automatically scheduled work |
| Awaitable | An object accepted by `await` | Necessarily a coroutine object |
| asyncio Task | An event-loop-managed wrapper that drives a coroutine and represents its eventual outcome | A new OS thread per task |
| Future | A handle representing a result, failure or cancellation that may become available later | The operation itself |
| Event loop | Runtime coordination mechanism for ready callbacks, timers and I/O notifications | An additional CPU core |

`asyncio.Future` is awaitable and intended for use with its event loop; attempting its `result()` before completion raises `InvalidStateError`. `concurrent.futures.Future` represents executor work, and its `result(timeout=...)` can block while waiting. It is not directly an asyncio awaitable. Do not interchange these classes. A Task is a specialized future-like object that drives a coroutine; generic futures need not execute coroutines.

```text
async function call -> coroutine object
                           |
                       scheduled as Task
                           |
             ready -> running -> suspended on pending awaitable
                ^                         |
                +---- completion notification
                           |
                      return / raise / cancellation
                           |
                      owner observes outcome
```

A normal event loop runs Python callbacks and tasks on its owning thread, one at a time. When an awaited timer or I/O result is pending, the coroutine can suspend; the loop can dispatch other ready work. OS readiness/completion mechanisms differ across platforms. Not every API called from the loop is non-blocking. Tasks may finish in a different order than they were created. A task needs an owner that observes completion/failure; do not create work and abandon its handle. Cancellation is a request, not a universal immediate kill. Lessons 07–10 develop these mechanisms in depth.

## 8. Workload characteristics and model selection preview

**CPU-bound** work is limited mainly by computation, such as a long pure-Python arithmetic loop. **I/O-bound** work is limited mainly by waiting on external data or resources, such as a slow network or storage request. **Mixed** work alternates meaningful CPU computation and I/O waits. These labels describe the bottleneck under particular conditions, not a permanent property of a function name. A cached read may behave differently from a cold read; native numerical libraries may use their own threads.

| Situation | First candidate | Why / boundary |
|---|---|---|
| Tiny calculation or dependent steps | Sequential | Minimal orchestration, clear ordering. |
| Several independent blocking SDK calls | Bounded threads | Waiting can overlap; library must permit thread use. |
| Many independent network operations with async-compatible client | Bounded asyncio tasks | Cooperative waiting; blocking code harms responsiveness. |
| Coarse independent pure-Python CPU calculations | Processes | Candidate for CPU parallelism; startup, memory and transfer overhead matter. |
| Mixed ingestion | Separate stages with explicit dependencies | Measure the bottleneck before choosing a model per stage. |

Choose the simplest model that meets correctness, latency and resource objectives. Do not use a thread/process per input without a bound. Lesson 02 will compare implementations and measure their trade-offs.

## 9. Dependencies, ordering and nondeterminism

Independence is a property of the operation contract. If A produces the input for B, B must not read that input before A completes successfully. Independent jobs can overlap if they do not compete for an unsafe shared resource.

```text
read A -> parse A --+
                    +--> ordered merge -> write report
read B -> parse B --+
```

Within each branch, read precedes parse. Between branches, either parse can complete first. If a report requires input order, the merge stage must enforce it. Submission order, start order, completion order and output order are distinct. FIFO admission does not guarantee FIFO completion.

**Nondeterminism** means repeated runs can exhibit different valid schedules due to external timing, OS scheduling or resource availability. It does not mean that correctness should be random. Define what must remain invariant across schedules. Example: independent record results must include every accepted ID exactly once for this finite local run, irrespective of their completion order. This is not a distributed exactly-once guarantee.

A shared counter increment conceptually involves reading, computing and writing. If two workers read the same old value and each writes the same incremented value, one update may be lost. This is an illustrative possible interleaving, not a guarantee that a particular Python expression will reproduce it. Do not assume atomicity from source-line boundaries, the GIL or a successful trial. Lesson 05 teaches deterministic race demonstrations and synchronization.

## 10. Latency, throughput, limits and trade-offs

**Latency** = completion time minus arrival time for a specified operation. It may include queue wait, service time and result delivery. **Throughput** = completed work units divided by elapsed time. CPU utilization concerns execution capacity consumed; an operation that waits 100 ms need not consume 100 ms of CPU. **Makespan** is total elapsed time from the chosen batch start to completion of all required work. **Tail latency** is latency near the slow end of a distribution; p95 is a percentile, not the average.

Illustrative example: two independent jobs each wait 20 ms, assume zero overhead. Sequential makespan = 40 ms, ideal overlapping makespan = 20 ms. Throughput changes from `2 / 0.040 = 50 jobs/s` to `2 / 0.020 = 100 jobs/s`. Ideal elapsed-time ratio = `40 / 20 = 2`. The delay of each job remains 20 ms if measured from its own start. If both arrive at time zero and the second waits for the first, its end-to-end sequential latency is 40 ms. If both start immediately, each has an ideal 20 ms latency. These are theoretical calculations, not benchmark results.

Now consider an arrival rate of 120 requests/s with sustainable completion rate 100 requests/s. If all arrivals are accepted indefinitely, a simple steady-rate model accumulates about 20 requests/s of backlog. After five seconds this is roughly 100 queued requests, assuming initially empty backlog and unchanged rates. Increasing concurrency without regard to downstream capacity can worsen latency and memory pressure.

| Limit | Meaning |
|---|---|
| Worker count | Number of execution workers available. |
| In-flight concurrency | Maximum operations admitted and not yet finished, as defined by contract. |
| Queue capacity | Number of waiting items permitted; bytes require a separate bound. |
| Task-creation limit | Number of task objects retained or created at once. |
| Rate limit | Work admitted per time interval, e.g. requests/s. |
| Connection limit | Maximum connections in use or maintained under a client policy. |

These are different controls. A limit of two active requests is not a rate limit of two requests/second. A queue of two records does not bound bytes unless record size is also bounded. Backpressure means slowing or refusing new work when capacity is exhausted. Full implementations follow in Lessons 06 and 11.

Trade-offs: overlapping work can improve responsiveness and throughput but introduces scheduling overhead, more memory, contention, failure coordination and possibly longer tail latency. Processes can increase isolation but require communication. Async may reduce per-wait thread overhead yet require compatible libraries and careful lifecycle management. Do not optimize by intuition alone.

## 11. Safe local lab setup

Use a normal unprivileged terminal in a disposable local directory. Python 3.13 is the baseline; no packages, network, GPU, elevated privileges, credentials or external files are required. Windows PowerShell may use `py -3.13` instead of `python`; Linux/macOS may use `python3` or `python3.13`. Replace the interpreter consistently. Confirm the version before running:

```bash
python --version
```

Record your runtime and visible capacity:

<!-- script: environment.py -->
```python
import os
import platform
import sys
import sysconfig

print("implementation:", sys.implementation.name)
print("version:", platform.python_version())
print("OS:", platform.system(), platform.release())
print("architecture:", platform.machine())
print("logical CPUs:", os.cpu_count())
print("usable CPU count:", os.process_cpu_count())
print("free-threaded build flag:", sysconfig.get_config_var("Py_GIL_DISABLED"))
probe = getattr(sys, "_is_gil_enabled", None)
print("GIL enabled:", probe() if probe is not None else "unknown")
```

`os.process_cpu_count()` is available from Python 3.13 and reflects usable logical CPUs, not necessarily CPU time quota. The GIL probe is CPython-specific and private; the build flag and runtime status are different. Save the block as `environment.py`, run `python environment.py`, and keep the actual values. Do not infer the physical core count from these outputs.

For **all** following exercises: use at most two workers, two scheduled work tasks (plus the async coordinator), six synthetic records, bounded delays of 0–0.1 s per operation and at most five repetitions per mode. No indefinite loops, unbounded queues, external I/O or production data. Run each script inside a disposable child with an external 10-second watchdog:

```bash
python -c "import subprocess,sys; subprocess.run([sys.executable, 'vocabulary_lab.py'], timeout=10, check=True)"
```

Substitute the filename for the other scripts. The parent kills and waits for its direct child when `subprocess.run` expires (initial process creation may not be interruptible). This lab creates no worker processes or external side effects; do not generalize this watchdog to managing arbitrary process trees. On timeout, stop and inspect the code rather than increasing limits or repeatedly relaunching. A timed thread join does not kill its thread. Save code and evidence locally, not confidential machine identifiers. The supervisor adds a parent process only to enforce a boundary; process-pool implementation is not part of this lesson.

## 12. Guided lab A — sequential versus threaded waiting

**Difficulty:** beginner/intermediate. **Goal:** compare equal synthetic workloads; prove output equivalence and observe whether waiting overlaps, not CPU speedup. **Input:** a tuple of exactly two delays between 0 and 0.1 s and an optional simulated failure ID. **Output:** two result tuples in input order and an elapsed duration. **Contract:** each job owns its result slot; parent reads only after all started workers terminate; no concurrent mutation of a shared slot. An ordinary worker exception is surfaced to the caller after joins. Invalid input is rejected before creating workers. The worker count is exactly two in threaded mode, zero additional workers in sequential mode.

Predict: (a) two `sleep(0.02)` calls in sequence should require approximately 0.04 s before overhead; (b) two threads may overlap their waits and approach 0.02 s plus overhead; (c) both modes must produce the same semantic values. If the scheduler delays a worker, overlapping intervals are not guaranteed. Never make a strict speedup assertion.

Save this complete script as `vocabulary_lab.py`.

<!-- script: vocabulary_lab.py -->
```python
from statistics import median
from threading import Thread
from time import perf_counter, sleep


def run_pair(delays=(0.02, 0.02), *, threaded=False, fail=None):
    if type(delays) is not tuple or len(delays) != 2 or any(
        type(d) not in (int, float) or not 0 <= d <= 0.1
        for d in delays
    ):
        raise ValueError("exactly two finite delays in [0, 0.1] required")
    if fail is not None and (type(fail) is not int or fail not in (0, 1)):
        raise ValueError("invalid failure ID")

    # Each worker writes only its own list; the parent reads after joins.
    slots = [[], []]
    start = perf_counter()

    def work(job_id):
        began = perf_counter() - start
        try:
            sleep(delays[job_id])
            if job_id == fail:
                raise ValueError(f"synthetic failure {job_id}")
            value = (job_id + 1) ** 2
            slots[job_id].append((job_id, value, began, perf_counter() - start))
        except Exception as exc:
            slots[job_id].append(exc)

    if threaded:
        workers = [Thread(target=work, args=(i,), name=f"job-{i}")
                   for i in range(2)]
        started = []
        try:
            for worker in workers:
                worker.start()
                started.append(worker)
        finally:
            for worker in started:
                worker.join(timeout=1)
        if any(worker.is_alive() for worker in started):
            raise RuntimeError("worker still alive; stop the disposable lab")
    else:
        for i in range(2):
            work(i)

    elapsed = perf_counter() - start
    if any(len(slot) != 1 for slot in slots):
        raise RuntimeError("missing or duplicate outcome")
    for slot in slots:
        if isinstance(slot[0], Exception):
            raise RuntimeError("job failed") from slot[0]
    return [slot[0] for slot in slots], elapsed


def semantic(rows):
    return [(row[0], row[1]) for row in rows]


def main():
    times = {False: [], True: []}
    for trial in range(5):
        modes = (False, True) if trial % 2 == 0 else (True, False)
        for threaded in modes:
            rows, elapsed = run_pair(threaded=threaded)
            assert semantic(rows) == [(0, 1), (1, 4)]
            assert all(0 <= row[2] <= row[3] <= elapsed for row in rows)
            if not threaded:
                assert rows[0][3] <= rows[1][2]
            times[threaded].append(elapsed)
            overlap = max(0.0, min(r[3] for r in rows)
                          - max(r[2] for r in rows))
            order = [r[0] for r in sorted(rows, key=lambda r: (r[3], r[0]))]
            print(f"trial={trial + 1} threaded={threaded} "
                  f"values={semantic(rows)} order={order} "
                  f"elapsed={elapsed:.6f}s overlap={overlap:.6f}s")
    for threaded in (False, True):
        samples = times[threaded]
        print(f"threaded={threaded} median={median(samples):.6f}s "
              f"range={min(samples):.6f}..{max(samples):.6f}s")
    print(f"median elapsed ratio={median(times[False])/median(times[True]):.3f}")


if __name__ == "__main__":
    main()
```

### Walkthrough and reasoning

1. `perf_counter()` measures elapsed duration including waiting; only differences are meaningful. `sleep(seconds)` suspends the calling thread, and actual suspension can be longer than requested.
2. `Thread(target=work, args=(i,))` constructs a worker. The comma makes a single-element tuple. Passing `work(i)` instead would call it immediately on the caller, rather than supplying a callable.
3. `start()` initiates a new execution flow. Starting both workers before joining permits overlap. `join(timeout=1)` waits up to the specified interval under normal scheduling, returns `None`, and does not return the target result or re-raise its exception. Check `is_alive()` to detect a timeout.
4. Slots are distinct lists. Each has one writer; the parent inspects them after joins. No lock-free compound invariant shared by workers is assumed. Errors are recorded explicitly; the caller receives a chained exception after cleanup. If startup raises, the `finally` joins any successfully started workers. An external watchdog remains the last boundary for a stalled local child.
5. The list of rows is input-ordered by construction. The sorted completion timestamps indicate observed completion ordering, with ID as a deterministic tie-breaker. Equal timestamps do not establish a strict true ordering. Interval intersection measures overlapping observed lifetimes; it does not measure simultaneous instruction execution.
6. Timing includes worker creation and joining. Printing occurs after timing. Five alternating-order trials reveal small-scale variation; there is no warm-up or production-level statistical inference. Module 21 owns stronger benchmarking methods.

Expected **shape**, not measured data:

```text
trial=1 threaded=False values=[(0, 1), (1, 4)] order=[0, 1] elapsed=<measured>s overlap=0.000000s
trial=1 threaded=True values=[(0, 1), (1, 4)] order=<observed> elapsed=<measured>s overlap=<measured>s
...
threaded=False median=<measured>s range=<measured>..<measured>s
threaded=True median=<measured>s range=<measured>..<measured>s
median elapsed ratio=<measured>
```

Compute throughput as `2 / elapsed` for each run, and compare medians. Report any no-overlap run truthfully. The finite workload has two results and two slots, so auxiliary storage is bounded; for a hypothetical general N-job version storing all outcomes would be O(N), and one thread per job would add O(N) worker resources. This lesson does not endorse that architecture.

### Automated verification

Save as `test_vocabulary_lab.py`; execute with the same watchdog replacing the filename. These assertions test behavior, not a fragile wall-clock threshold. Do not run with `-O` because optimized mode removes ordinary assertions in the demonstration. The unittest assertions still execute.

<!-- script: test_vocabulary_lab.py -->
```python
import threading
import unittest

from vocabulary_lab import run_pair, semantic


class VocabularyTests(unittest.TestCase):
    def test_equivalent_results(self):
        for mode in (False, True):
            rows, elapsed = run_pair(threaded=mode)
            self.assertEqual(semantic(rows), [(0, 1), (1, 4)])
            for _, _, begin, end in rows:
                self.assertLessEqual(0, begin)
                self.assertLessEqual(begin, end)
                self.assertLessEqual(end, elapsed)
            if not mode:
                self.assertLessEqual(rows[0][3], rows[1][2])

    def test_zero_delay(self):
        self.assertEqual(semantic(run_pair((0, 0), threaded=True)[0]),
                         [(0, 1), (1, 4)])

    def test_invalid_delay(self):
        for delays in (None, [0, 0], (0,), (-1, 0), (float("nan"), 0),
                       (float("inf"), 0), (0.2, 0), ("x", 0), (10**400, 0)):
            with self.subTest(delays=delays):
                with self.assertRaises(ValueError):
                    run_pair(delays, threaded=True)

    def test_failure_and_owned_thread_cleanup(self):
        before = set(threading.enumerate())
        for mode in (False, True):
            with self.assertRaises(RuntimeError) as caught:
                run_pair(threaded=mode, fail=0)
            self.assertIsInstance(caught.exception.__cause__, ValueError)
            self.assertEqual(str(caught.exception.__cause__), "synthetic failure 0")
        after = set(threading.enumerate())
        self.assertFalse([t for t in after - before if t.name in {"job-0", "job-1"}])


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected: four tests pass under ordinary local conditions. Thread enumeration is a limited check in a disposable script, not proof of global resource-leak freedom. The direct join and alive checks are the primary ownership check. Do not assert that the threaded completion order is fixed or that it must be faster.

**Guided modifications:** Change delays to `(0.08, 0.01)`, rerun, compare order and actual overlap. Then change the value formula from square to cube, update expected semantic values in both files according to the changed contract, and retest. Finally inject `fail=1` in an additional test and assert the chained cause. Preserve the original tests for the original contract before changes; don't remove assertions simply to obtain a pass. Stop after five trials per mode.

**Acceptance:** equivalent values under both modes, non-overlapping sequential intervals, recorded observed overlap/order for threaded mode, invalid delays rejected, failure observable, owned workers joined, all original tests passing, and a written explanation of why this is a waiting experiment rather than a CPU benchmark.

## 13. Guided lab B — coroutine creation versus task scheduling

**Difficulty:** beginner/intermediate. **Goal:** distinguish deferred execution from overlapping execution. **Input:** two fixed jobs, each waiting for 0.02 s. **Output:** same two values in both modes and elapsed time; no guarantee on relative elapsed ratios. **Environment:** same CPython baseline, terminal rather than a notebook with an existing event loop. At most two work tasks plus one coordinator; no external resources. Save as `async_vocabulary.py` and run with the supervisor from Section 11.

<!-- script: async_vocabulary.py -->
```python
import asyncio
from time import perf_counter


async def work(job_id):
    await asyncio.sleep(0.02)
    return (job_id, (job_id + 1) ** 2)


async def main():
    pending = work(0)  # coroutine object, not yet a scheduled task
    start = perf_counter()
    sequential = [await pending, await work(1)]
    print("sequential", sequential, f"{perf_counter() - start:.6f}s")

    start = perf_counter()
    first = asyncio.create_task(work(0))
    second = asyncio.create_task(work(1))
    concurrent = await asyncio.gather(first, second)
    elapsed = perf_counter() - start
    assert sequential == concurrent == [(0, 1), (1, 4)]
    assert first.done() and second.done()
    print("concurrent", concurrent, f"{elapsed:.6f}s")


if __name__ == "__main__":
    asyncio.run(main())
```

Trace: `asyncio.run` manages the event loop for this script. The first call creates a coroutine, and the first `await` drives it to completion before the next begins. In the second phase, both task handles are retained; the event loop can drive each coroutine while the other waits. `gather` collects results in the order of the supplied awaitables, not necessarily completion order. This fixed successful-path demo does not teach general failure-safe fan-out; `gather` and task groups have different failure semantics, covered in Lesson 09. Both phases use the same loop thread. `asyncio.sleep()` suspends the current task; `time.sleep()` would occupy the loop thread. Do not substitute a long blocking operation.

Expected values are `[(0, 1), (1, 4)]` twice. Expected timings are variable; the two waits may overlap in the concurrent phase. Independently explain why the sequential `await` calls do not overlap. As a controlled modification, add a `print` at the beginning of `work` and predict that calling `work(0)` alone does not print. Always await or otherwise properly close a created coroutine. To observe a failure, change `work` to raise `ValueError` for job 0 before its timer; the sequential phase should propagate that failure and exit before creating the later tasks. Revert and retest. Do not add unsupervised background tasks.

## 14. Debugging and misconceptions

| Symptom / misconception | Investigation and correction |
|---|---|
| "I created two `Thread` objects but got no overlap." | Check that `start()` was called for both before `join()`, and that the target was passed as a callable. |
| "Two threads printed interleaved lines; I proved parallelism." | Logs show events and may reveal lifetime overlap, not CPU simultaneity. |
| "My second worker always wins." | Inspect timing, dependencies and scheduling; assert semantic results, not incidental order. |
| "The main thread returned, so worker work succeeded." | Observe each outcome and join owned threads; `join` alone does not surface errors. |
| "A timeout stopped the worker." | Check `is_alive()`; timeout only bounds the caller's wait. Stop the controlled child if needed. |
| "An async function is always concurrent." | Check coroutine creation, scheduling and actual suspension points. |
| "Async means non-blocking everywhere." | Inspect blocking library calls and CPU-heavy sections on the loop thread. |
| "The GIL makes this shared object safe." | Identify invariants and ownership; do not assume compound operations atomic. |
| "More workers always increase throughput." | Identify the bottleneck and downstream limits; examine contention, resource cost and queue growth. |
| "A slower threaded run means concurrency is broken." | Check correctness and overlap, then measure overhead and environmental noise. |

Debugging sequence: reproduce with the smallest fixed workload → record environment → draw the expected dependency graph → record IDs and monotonic event times → check every outcome → examine ordering and ownership → inspect failures → change one variable → rerun original tests. For a stalled local script the watchdog is the boundary; do not replace it with an unbounded join or force-stop a live production process.

## 15. Independent practice — no AI-generated solutions

Complete these after guided labs. Use the same safety limits, baseline and isolated environment. Each problem is intentionally unsolved; use the hints only after your own attempt.

### Exercise 1 — Timeline and classification (beginner)

**Objective:** reason about execution models before coding. Draw sequential and overlapping schedules for jobs A and B, each requiring 1 CPU slot, 2 waiting slots and another CPU slot. Use one logical CPU for concurrency, and optionally two for parallelism. Mark start, waiting, finish and CPU allocation. Classify a slow database request, a long arithmetic loop, and file reading followed by expensive parsing. Explain which are CPU-bound, I/O-bound or mixed and why classification could change. Calculate total slots and throughput for your schedule. **Acceptance:** no one-core slot runs two CPU jobs; waiting is clearly marked; dependencies respected; arithmetic correct. Hint: consider readiness rather than assuming both jobs can resume immediately.

### Exercise 2 — Independent bounded wait comparison (intermediate)

**Problem:** build a new standalone script without copying `run_pair`. Simulate two independent document fetches for IDs `doc-a`, `doc-b` with 0.06 and 0.01 s delays. Return a deterministic length for each ID. Support sequential and threaded modes; collect input-ordered values and separately record observed completion order. Keep at most two workers, fixed inputs and at most five trials. Validate delays before worker creation, include one controlled failure after a delay, propagate failure after cleanup, and use the 10-second watchdog. **Expected successful output:** `[('doc-a', 5), ('doc-b', 5)]`; do not hardcode these results. **Test cases:** normal, zero delay, invalid negative delay, missing job outcome or controlled worker failure. Record actual times; no timing pass threshold. Hints: (1) separate result values from timing, (2) give each worker a private outcome slot, (3) join all started workers before inspecting results. **Acceptance:** expected values, all accepted outcomes checked, no live owned worker on successful or injected-failure return, evidence for ordering, and defensible timing interpretation.

### Exercise 3 — Log ingestion design mini-case (intermediate/advanced reasoning)

**Problem:** a local ingestion system handles up to six synthetic log records. For each record, read → parse → write. Two records may be handled at once, but final output must retain input order. The parse stage can fail for malformed input. Design the workflow on paper; no full concurrent runner is required yet. Define an explicit failure policy (abort with no successful report, or report per-record failure), max active jobs = 2, at most six total records, maximum 128 characters per synthetic record, and a bounded waiting buffer (propose a capacity of two). Record how to enforce order, how to account for all accepted records, where waiting occurs, and who closes resources. Use synthetic strings only; no real files or external requests necessary for this design. Draw the dependency graph. Compare sequential, thread-based and async alternatives; explain when CPU-heavy parsing might motivate processes. **Acceptance:** read-before-parse-before-write per record, independent branches, clear output order and failure accounting, explicit caps, a test plan for empty input, malformed record, oversize record, full buffer and normal input. Hint: distinguish the stage dependency from ordering across records. Later implement using Lessons 05, 06 and 11–15, not now.

### Exercise 4 — Engineering calculation and code review (advanced foundations)

A synthetic batch of four jobs takes 0.20 s sequentially and 0.12 s with two workers in an illustrative comparison. Calculate makespan ratio, percentage elapsed-time reduction and batch throughput for both. Explain why these numbers alone do not establish CPU parallelism or production tail latency. Then inspect the two complete lab scripts without AI: identify the concurrency bound, failure path, result ownership and where timing starts/stops. Write a short review of the hypothetical change "move `join()` inside the start loop; increase worker count to number of inputs; delete the failure assertion because it sometimes fails." Explain which changes violate requirements. **Acceptance:** correct units and math, concrete reasons for rejecting unsafe changes, and one independent test idea that would detect missing or duplicated results.

## 16. Application to real engineering systems

| Domain | Example | Concurrency reasoning |
|---|---|---|
| Software/backend | Request handler fetching independent customer metadata and preferences | Overlap only independent calls; cap downstream load and define failure policy. |
| Data engineering | Read log chunks, parse and write | I/O and CPU stages may need different execution models; maintain record identity and order where required. |
| Distributed systems | Fan-out across services | Local overlap does not solve cross-node failure, durable messaging or consistency. |
| DevOps/SRE | Collect health checks | Bound probes and timeouts, avoid synchronized bursts and track slow endpoints. |
| ML/MLOps | CPU preprocessing followed by batch inference | Separate data preparation, model execution and resource ownership; measure data transfer costs. |
| Generative AI / agents | Retrieve independent documents or call independent tools | Respect service quotas, dependencies, latency budgets and result observation; dependent tool steps remain ordered. |
| AI infrastructure | Concurrent inference requests | In-flight requests, GPU batching and throughput are distinct; actual GPU parallelism requires separate hardware measurement. |

For an AI service, ask what can overlap without changing results, which subsystem is the bottleneck, how many operations can be active, and what happens when one fails. A simple sequential version is a useful correctness baseline. Production concurrency additionally requires observability, admission control, security review, recovery and lifecycle management, which subsequent lessons develop.

## 17. Assessment and mastery verification

Attempt the following without notes or AI before looking back at the lesson.

1. Explain concurrency versus parallelism using an original timeline on one logical CPU.
2. Explain why asynchronous execution does not imply either multiple threads or parallelism.
3. Distinguish blocking from synchronous using two counterexamples to "all synchronous calls wait for external data."
4. Draw a process with two threads and a separate process; explain memory sharing and isolation.
5. Trace runnable → running → waiting → runnable, and explain preemptive versus cooperative scheduling.
6. Explain what a coroutine function returns when called and how Task and Future differ.
7. Explain why awaiting an already-completed future may not suspend a coroutine.
8. Distinguish start order, completion order and output order; give a useful invariant.
9. Explain why GIL-enabled CPython can overlap sleep calls without proving CPU parallelism.
10. Classify three workload examples without naming libraries first, then choose a candidate model and state assumptions.
11. Calculate throughput for six jobs completed in 0.30 s and explain why it does not give per-job latency.
12. Distinguish worker count, queue capacity, in-flight limit and rate limit; explain what happens when offered load exceeds capacity.
13. Explain why a thread join timeout does not stop a thread and why a successful join does not prove worker success.
14. Defend the failure test and propose an independent negative test for a changed contract.

### Evidence record (copy into your private learning notes)

```text
Lesson: 19.01
Date / runtime / build / actual GIL status:
OS / architecture / logical and usable CPUs / known quota:
Script filenames and commands:
Input and worker/task limits:
Prediction for each mode:
Five raw elapsed samples per mode, median, range, units:
Observed per-job result, completion order and overlap:
Measured throughput and elapsed-time ratio:
Normal, boundary and failure test commands and actual outcomes:
Observed cleanup and limitations:
Independent modifications and test results:
Original timelines and workload classifications:
Trade-offs, failure policy and explanation in my own words:
AI assistance used (if any), claims checked and remaining gaps:
```

Keep expected and actual outputs separate. If a test or environment is unavailable, mark it unverified; do not substitute a guessed number. Use the record to distinguish file design from your own demonstrated competence.

### Mastery gate

- Explain all five execution labels, blocking/non-blocking and both scheduling types accurately; draw three correct timelines without help.
- Run both lab scripts and the four tests, show semantic equivalence, explain any variability and record actual evidence.
- Implement the independent comparison, preserve meaningful negative tests, and modify one calculation or delay policy independently. Explain every material change.
- Complete the ingestion design with dependencies, capacity limits, result accounting and failure handling. Correct all errors in the calculation and code review.
- Answer the 14 assessment questions and correct misunderstandings before moving on. No fixed numeric performance threshold is required; correctness and reasoning are mandatory.

If AI suggested a change, inspect the actual diff, reproduce the original baseline, check the contract, add your own negative test, and run the full relevant tests. Reject invented results, hidden test weakening, unbounded work and unobserved failures. Do not mark a competency achieved until you can independently defend it.

## 18. Summary and next topic

Concurrency describes overlapping work; parallelism describes simultaneous execution. Synchronous/asynchronous concerns the completion interface; blocking/non-blocking concerns progress of the calling execution unit. Threads share process resources, while processes normally isolate address spaces. Coroutine tasks cooperate on an event loop; the OS schedules threads. Execution order can vary without compromising correctness if ownership and dependencies are explicit. Measure equivalent work with bounded resources before claiming improvements.

Continue only after the mastery gate: [02 — I/O-bound vs CPU-bound work and choosing a concurrency model](02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md). Lesson 14 then develops the GIL and version-specific behavior. The remaining Module 19 topics implement workers, synchronization, bounded async I/O and shutdown. Module 21 develops rigorous profiling and benchmarking. The target file links to the scheduled filename; its content may not yet have been authored.
