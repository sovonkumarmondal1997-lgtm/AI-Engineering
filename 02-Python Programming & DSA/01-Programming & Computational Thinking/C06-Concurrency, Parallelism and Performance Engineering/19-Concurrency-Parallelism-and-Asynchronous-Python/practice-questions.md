# Module 19 — Practice Questions: Concurrency, Parallelism and Asynchronous Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**File:** `practice-questions.md` — module root  
**Scheduled position:** 21/37 category; 21/21 module  
**Baseline:** CPython 3.13 (conventional build); record the actual version, GIL state and platform.  
**Assessment status:** Not attempted. No complete answers or implementations are included.

## 1. Purpose, prerequisites and assessment protocol

This bank assesses explanation, implementation, testing/failure reasoning and engineering decisions. It is not a new tutorial or an alternative to the [completion gate](completion-gate.md). Review the [module orientation](README.md) and the [project orientation](Projects/README.md); implement the [Bounded Concurrent Job Runner](Projects/01-bounded-concurrent-job-runner.md) independently. The project owns all T01–T24 and J01–J08 contracts. Before attempting the questions, demonstrate the prerequisite readiness requirements in the orientation and gate. Record gaps rather than assuming that reading or copying code demonstrates mastery.

### 1.1 How to use this bank

- Part A (16 foundational questions): first attempt all sixteen without AI or copied explanations; use your own words, one concrete example and one limitation. Distinguish language guarantees, implementation details, platform rules, assumptions and observations.
- Part B (16 intermediate questions): predict output, states, calculations and required partial orders before executing any fixture. Save predictions. For F01–F09, copy each complete fixture into its named file and run only after recording your answer. For hypothetical scenarios, work by hand and label all assumptions. Do not infer exact scheduling where none is guaranteed.
- Part C (16 debugging questions): identify cause, failure mechanism, affected invariant, evidence needed, minimal repair strategy, regression and remaining limitations. Start with paper analysis; no unsafe reproduction.
- Part D (16 advanced foundation implementation questions): independently plan, implement and test the bounded tasks. Reuse your own verified lesson/project implementations and evidence where the contract matches; do not rewrite sixteen complete projects. Include at least one original implementation, one original execution trace, one independently repaired failed test and one justified model choice, as required by the gate. Preserve every mandatory L/C/J/T requirement, irrespective of the bank's practice scheduling.
- Part E (8 integrated engineering cases): use these for transfer, review and reassessment; complete at least one independent architecture case and revisit any failed competency. The existing project defense still requires 12/15 accurate answers and every critical topic correct. These eight cases do not replace that defense.

Suggested first assessment session uses Parts A–C, then selected changed requirements from D/E alongside existing practical evidence, fitting the completion gate's 6–10-hour planning estimate when the project is already implemented. Completing every additional coding variation may take longer. This selection is study guidance, not a waiver or a new numerical pass threshold. Record the exact attempted question IDs and resolve all mandatory gaps. Use official API documentation for independent coding after planning, but not complete solutions; request explanations only after preserving an independent attempt. No answer key is released with this bank.

### 1.2 Universal practical contract (applies to all coding tasks)

Work in a disposable directory, use synthetic data and fixed finite input, no real credentials or paid services. Use the project environment, pinned `httpx==0.28.1` and `pytest==9.0.2` only when needed, and follow the README installation/provenance instructions. Pinning is not a security audit. No installation is needed for written questions. Network execution is loopback only or in-process MockTransport with no external connection, and authorized fixed routes; do not disable TLS verification for actual HTTPS. Do not deserialize untrusted pickle, fork a multithreaded parent, create deliberate permanent deadlocks, or stress production resources.

Use at most four workers, queue capacity eight, 128 finite jobs, project W+Q outstanding window, permit/connection limits at most W, at most three HTTP attempts, 4096 accumulated response bytes, and 10 s maximum project batch deadline unless a task has a stricter limit. Respect the smaller limits in each task. No unbounded task creation or arbitrary large fixtures. Use events/barriers for preconditions, bounded waits for safety, release gates in finally, observe all outcomes and verify closure before test-runner cleanup. For process tests use real file-backed scripts, explicit spawn, guarded entry and an external supervisor that can contain owned descendants. On an unsupported required environment record Blocked, not Pass. Optional comparisons need documented justification when skipped.

Run one fixture at a time; e.g. on GNU/Linux `timeout -k 2s 30s python -X dev future_states.py`. Use a verified platform-appropriate supervisor elsewhere, and stop if containment is unavailable. For suites follow the project 60-second watchdog. A direct timeout is not proof of complete descendant cleanup. For every execution record command, version, configuration, expected and actual output, exit status, exact test IDs, duration, safe closure checks and limitations. Inspect collected tests/skips/xfails; an empty test suite or unchanged aggregate count is insufficient evidence. Do not remove failing tests or fabricate logs.

### 1.3 Response and evidence contract

For each A answer submit definition, mechanism, example and limitation. For B submit a predicted trace or calculation, units, assumptions, actual observation if executable, and explanation of any divergence. For C submit symptom, reproducible precondition, root cause, invariant, repair plan, independent negative test and retest plan. For D submit source/test files, input/output contract, independent oracle, bounds, normal/boundary/invalid/failure tests appropriate to the task, cancellation/cleanup where applicable, actual logs and a no-AI requirement change. Include a new test for that changed requirement and preserve original tests. For E submit a diagram, a short ADR, budget calculations, failure matrix, test and observability design, explicit limitations and a defense of a rejected alternative. A useful response specifies when not to use the proposed mechanism.

Use the four 0–3 dimensions and minimum per mandatory topic/project threshold of 2 in the completion gate. Do not average away a low score, a missing test, a security problem or a failed correctness invariant. No bank score alone establishes local readiness, formal completion or production readiness.

## 2. Topic map and navigation

The following links assume the files have been placed in the original curriculum tree. Numerical filenames are not the study sequence.

| Lesson | Source lesson | Foundational | Trace | Diagnosis | Implementation |
|---|---|---|---|---|---|
| L01 | [Concurrency vocabulary](SC01-Concurrency-Models-and-Runtime-Constraints/01-concurrency-vocabulary.md) | A01 | B01 | C01 | D01 |
| L02 | [I/O-bound versus CPU-bound work](SC01-Concurrency-Models-and-Runtime-Constraints/02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md) | A02 | B02 | C02 | D02 |
| L14 | [GIL and free-threaded Python](SC01-Concurrency-Models-and-Runtime-Constraints/14-gil-free-threaded-python-and-version-dependent-behaviour.md) | A14 | B14 | C14 | D14 |
| L03 | [Threads, executors and futures](SC02-Threads-Processes-Executors-and-Start-Methods/03-threading-threadpoolexecutor-futures-and-exception-propagation.md) | A03 | B03 | C03 | D03 |
| L04 | [Multiprocessing, pickling and main guard](SC02-Threads-Processes-Executors-and-Start-Methods/04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md) | A04 | B04 | C04 | D04 |
| L16 | [Process start methods](SC02-Threads-Processes-Executors-and-Start-Methods/16-multiprocessing-start-methods-fork-spawn-and-forkserver.md) | A16 | B16 | C16 | D16 |
| L05 | [Race conditions, locks and deadlocks](SC03-Synchronization-Queues-and-Backpressure/05-race-conditions-locks-deadlocks-and-thread-safety.md) | A05 | B05 | C05 | D05 |
| L06 | [Queues, producer–consumer patterns and backpressure](SC03-Synchronization-Queues-and-Backpressure/06-queues-producer-consumer-patterns-and-backpressure.md) | A06 | B06 | C06 | D06 |
| L07 | [Asyncio event loop, coroutines, tasks and futures](SC04-Asyncio-Coroutines-and-Structured-Concurrency/07-asyncio-event-loop-coroutines-tasks-and-futures.md) | A07 | B07 | C07 | D07 |
| L08 | [Avoiding blocking the event loop](SC04-Asyncio-Coroutines-and-Structured-Concurrency/08-async-await-and-avoiding-blocking-the-event-loop.md) | A08 | B08 | C08 | D08 |
| L09 | [TaskGroups, cancellation and timeouts](SC04-Asyncio-Coroutines-and-Structured-Concurrency/09-taskgroups-cancellation-timeouts-and-structured-concurrency.md) | A09 | B09 | C09 | D09 |
| L10 | [Exception groups and except*](SC04-Asyncio-Coroutines-and-Structured-Concurrency/10-exception-groups-and-except-star.md) | A10 | B10 | C10 | D10 |
| L11 | [Async queues, semaphores and bounded concurrency](SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md) | A11 | B11 | C11 | D11 |
| L12 | [Async iterators, generators and context managers](SC05-Bounded-Async-IO-and-Resource-Lifecycle/12-async-iterators-generators-and-context-managers.md) | A12 | B12 | C12 | D12 |
| L13 | [Async HTTP client, timeouts and retries](SC05-Bounded-Async-IO-and-Resource-Lifecycle/13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md) | A13 | B13 | C13 | D13 |
| L15 | [Shutdown, cancellation and resource-leak tests](SC05-Bounded-Async-IO-and-Resource-Lifecycle/15-concurrency-shutdown-cancellation-and-resource-leak-tests.md) | A15 | B15 | C15 | D15 |

Question IDs use a letter for the bank part and the lesson filename number, not the schedule position. C01–C16 in this bank (in scheduled order) are **bank-local diagnosis IDs**; write `PQ-Cxx` in evidence records to distinguish them from completion-gate checks C01–C10. Likewise `PQ-Axx`, `PQ-Bxx`, `PQ-Dxx` and `PQ-E01`–`PQ-E08` distinguish bank IDs from project or gate IDs.

## 3. Part A — Foundational conceptual and terminology questions

### PQ-A01 — Concurrency vocabulary (L01)

Define concurrency, parallelism, synchronous execution, asynchronous execution, blocking and nonblocking. Give a distinct everyday computing example of each and explain which properties can coexist. Distinguish process, thread, task and logical CPU; identify the scheduler involved at each level.

### PQ-A02 — I/O-bound versus CPU-bound work (L02)

Classify a local file read, a pure-Python checksum loop, an asynchronous HTTP request, and a pipeline combining all three. Explain how a native library, OS cache or a four-CPU quota could change the classification or preferred execution model. When is sequential execution the better engineering decision?

### PQ-A14 — GIL and free-threaded Python (L14)

What does the GIL constrain in conventional CPython? Distinguish Python language guarantees, interpreter implementation, build capability, current GIL state, and native extensions that release or re-enable the GIL. Explain why a GIL-enabled program still needs synchronization for a multi-step invariant.

### PQ-A03 — Threads, executors and futures (L03)

Explain the distinction between a Thread, a ThreadPoolExecutor, a Future, a worker slot, a pending submission and a completed result. What does join wait for? How do exceptions reach the caller? Contrast map input ordering with as_completed completion order. What do cancel and result(timeout=...) mean for pending versus running work?

### PQ-A04 — Multiprocessing, pickling and main guard (L04)

Explain process isolation, CPU parallelism, serialization, importable targets, and why a main guard is required for a spawn entry point. Distinguish an ordinary remote job error, a serialization error and a broken worker pool. Why is a process pool not a universal speedup?

### PQ-A16 — Process start methods (L16)

Compare fork, spawn and forkserver in terms of parent state, import behavior, inherited resources and start cost. Distinguish a method being available, the platform default and an explicitly selected context. Explain the risks of forking a multithreaded process.

### PQ-A05 — Race conditions, locks and deadlocks (L05)

Define shared mutable state, a race condition, a critical section, atomicity, mutex, deadlock, starvation and livelock. Explain why protecting an individual read or write can fail to protect a compound invariant. Distinguish thread safety from parallel execution.

### PQ-A06 — Queues, producer–consumer patterns and backpressure (L06)

Distinguish queue capacity, queue size, worker count, unfinished-task accounting, accepted work and successful business processing. Explain how a producer experiences backpressure, when to use sentinels or shutdown, and why a thread-safe queue does not make an entire application thread-safe.

### PQ-A07 — Asyncio event loop, coroutines, tasks and futures (L07)

Explain coroutine function versus coroutine object, task versus future, awaitable versus result, and the event loop’s ready/running/suspended states. Compare asyncio.Future and concurrent.futures.Future. Does every await suspend? Explain why creating a coroutine alone does not execute its body.

### PQ-A08 — Avoiding blocking the event loop (L08)

Explain why async def is not a promise that code inside it is nonblocking. Compare time.sleep, asyncio.sleep, asyncio.to_thread and a process adapter for CPU work. Explain how context propagation, executor ownership and cancellation affect offloaded work.

### PQ-A09 — TaskGroups, cancellation and timeouts (L09)

Compare TaskGroup and default gather on ordinary child failure, independent child cancellation and caller cancellation. Explain cooperative checkpoints, finally cleanup, why CancelledError should normally propagate, and how asyncio.timeout and wait_for differ from hard termination.

### PQ-A10 — Exception groups and except* (L10)

Distinguish ExceptionGroup, BaseExceptionGroup, ordinary except, except*, subgroup, split and derive. Explain why nested structure and repeated leaf occurrences matter, and why a TaskGroup error group is not a list of every planned job failure.

### PQ-A11 — Async queues, semaphores and bounded concurrency (L11)

Distinguish queue capacity, worker count, task creation, semaphore permits, connection capacity, request rate and byte budgets. Compare Semaphore and BoundedSemaphore, graceful and immediate Queue.shutdown on Python 3.13, and explain why an asyncio synchronization primitive is not an arbitrary cross-thread lock.

### PQ-A12 — Async iterators, generators and context managers (L12)

Explain __aiter__, __anext__, StopAsyncIteration, async for, anext, generator suspension and aclose. Distinguish anext, asend and athrow, and explain why overlapping advancement of the same generator is unsafe. Explain async with, asynccontextmanager and AsyncExitStack; compare ownership after normal entry, partial failed entry and early loop exit.

### PQ-A13 — Async HTTP client, timeouts and retries (L13)

Explain client reuse, connection pooling, connect/read/write/pool timeouts, overall deadlines, retry classification, idempotency, Retry-After, backoff and jitter. Distinguish mock transport, actual loopback socket testing and production internet/TLS verification. Why is cancelling the local request not proof remote effects stopped?

### PQ-A15 — Shutdown, cancellation and resource-leak tests (L15)

Explain graceful drain versus abort, cooperative stop, cancellation versus termination, future wait timeout, process exit code, queue acknowledgement and abandoned-work accounting. Identify what task, thread, child, handle and descriptor checks can and cannot establish.

## 4. Part B — Intermediate trace, syntax and quantitative reasoning

### PQ-B01 — Concurrency vocabulary (L01)

Two independent jobs each need 20 ms CPU and then 80 ms waiting. Draw a possible sequential timeline, a concurrent single-core timeline and a two-core timeline. Assume wait begins after CPU work, waits overlap, and overhead is zero. Label CPU-active and waiting intervals, calculate makespan and explain why concurrency is not proof of parallel execution.

### PQ-B02 — I/O-bound versus CPU-bound work (L02)

Assume 12 equal jobs each contain 40 ms of blocking wait and negligible CPU. Compare the ideal makespan and throughput for 1, 2 and 3 workers without startup cost. Then suppose the jobs instead require 40 ms of pure Python CPU and the conventional interpreter has one effective CPU. Re-evaluate the assumptions; do not claim measured speedup.

### PQ-B14 — GIL and free-threaded Python (L14)

On three hypothetical systems, a 3.13 conventional build reports GIL enabled, a 3.13 free-threaded build reports GIL disabled, and a free-threaded build reports enabled after an extension import. Explain which facts are supported and which conclusions about speedup, portability and race safety are not. Compare 3.13 experimental support with 3.14 documentation.

### PQ-B03 — Threads, executors and futures (L03)

Predict the labelled output and state transitions of fixture F01. Identify exactly why the second future is pending, whether the first is running, and what guarantees the owner observes on executor exit. Explain what would change if there were two workers.

### PQ-B04 — Multiprocessing, pickling and main guard (L04)

Predict fixture F02 when run as a file. Describe which address space each modification occurs in, how the return value crosses the process boundary and why importing the file should not start a child. Predict the output again if the input is a tuple, but do not actually run invalid types until you add validation.

### PQ-B16 — Process start methods (L16)

Consider a parent with a lock held by a different thread, a modified module global and an open socket. Predict what a child could inherit under fork, what spawn reconstructs, and which assumptions about forkserver require explicit setup. Draw a process tree and mark which statements are platform-dependent. Do not execute the fork scenario.

### PQ-B05 — Race conditions, locks and deadlocks (L05)

Predict fixture F03. Draw both threads’ read and write events, identify the barrier precondition and explain why two additions may not be represented in the final value. Predict what happens if the barrier is moved inside the same non-reentrant lock; analyze only, do not execute that modification.

### PQ-B06 — Queues, producer–consumer patterns and backpressure (L06)

One worker holds job A; a capacity-two queue contains B and C. Producer attempts D, and the worker has not acknowledged A. Draw the state at each step of this specific sequence: A completes and is acknowledged, the worker retrieves B, then the producer successfully inserts D. Distinguish buffered count, accepted unfinished work, and acknowledgements. Explain which events may allow join to return.

### PQ-B07 — Asyncio event loop, coroutines, tasks and futures (L07)

Predict fixture F04 line by line. Identify when the coroutine first executes, when the completed future returns without suspending, and why the gate gives an observable pending task. Explain which ordering follows from the event protocol and which would not be guaranteed without it.

### PQ-B08 — Avoiding blocking the event loop (L08)

A hypothetical heartbeat runs every 10 ms. At t=5 ms a coroutine invokes a 50 ms blocking function on the event-loop thread. Sketch possible heartbeat timestamps and compare to native async waiting or thread offload. Distinguish operation latency from heartbeat gap; do not label the assumed values as measured data.

### PQ-B09 — TaskGroups, cancellation and timeouts (L09)

Predict fixture F05, including which sibling cleanup event occurs before scope exit. Separately, given an absolute deadline at loop time 12.0 and current time 11.93, calculate the remaining budget and the next local deadline with a 0.1 s cap. Explain why setting a fresh 0.1 s timeout could be wrong.

### PQ-B10 — Exception groups and except* (L10)

Predict fixture F06. Draw the original tree, the matched and unmatched branches and the type of any error leaving the inner try. Explain whether a new exception raised inside a starred handler is matched by a later peer handler. Identify the original cause or context that must be retained.

### PQ-B11 — Async queues, semaphores and bounded concurrency (L11)

A source has 60 jobs; W=3, input Q=4, output R=2, P=2 permits; one producer and one sink. Assume each worker owns at most one logical job position (input or result for the same job), no prefetch or retained result list, one unadmitted producer candidate, and a single sink-held result. Compute maximum application child tasks, guarded active handlers, admitted unfinished input work and an upper bound on distinct retained job/result positions including an unadmitted producer candidate and sink-held item. State the assumptions; identify what cannot be inferred about bytes.

### PQ-B12 — Async iterators, generators and context managers (L12)

Predict fixture F07. Track resource open/close events at generator creation, after the retained-reference bare break, after explicit closure and after the second scope. For a finite source of 35 records with pages of six and a demand of eight records, calculate requests and unused fetched records assuming no prefetch or metadata requests.

### PQ-B13 — Async HTTP client, timeouts and retries (L13)

Predict fixture F08 and count mock calls. Then assume three total attempts, base delay 50 ms, cap 80 ms, full jitter, attempt cost 70 ms and total budget 260 ms. Calculate the maximum modeled backoff and total duration, and determine what must be reconsidered before a later attempt. How do a server-directed delay and an ambiguous side effect change the policy?

### PQ-B15 — Shutdown, cancellation and resource-leak tests (L15)

In a four-job scenario, accepted IDs are {0,1,2}; job 0 raises; jobs 1 and 2 remain queued; job 3 is waiting to be admitted. Construct disjoint terminal sets and explain the order of stopping admission, awaiting workers and reconciling queue entries. Then examine fixture F09: predict which descriptor observations differ and why equal counts are not universal proof of no leaks.

### Executable prediction fixtures (F01–F09)

These are finite observation specimens, not completed exercise solutions. Their stdout and semantic answers are intentionally omitted. F03 contains a deliberately incorrect shared-state update for analysis; F06 deliberately exercises exception propagation; F09 temporarily retains two locally owned descriptors and closes both. Do not remove gates, guards or cleanup. Run F02 from a real file, not an interactive notebook. F08 uses a synthetic in-process transport (no DNS or TCP request).

#### F01 — `future_states.py` (L03)

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Event

started, release = Event(), Event()

def first():
    started.set()
    if not release.wait(2):
        raise TimeoutError("fixture gate")
    return 17

with ThreadPoolExecutor(max_workers=1) as pool:
    a = pool.submit(first)
    try:
        if not started.wait(2):
            raise TimeoutError("start gate")
        b = pool.submit(lambda: 23)
        print("a-running", a.running())
        print("a-cancel", a.cancel())
        print("b-cancel", b.cancel())
    finally:
        release.set()
    print("a-result", a.result(timeout=2))
    print("b-cancelled", b.cancelled())
```

#### F02 — `spawn_isolation.py` (L04)

```python
from concurrent.futures import ProcessPoolExecutor
import multiprocessing as mp

def change(values):
    values.append(9)
    return values

if __name__ == "__main__":
    original = [1, 2]
    with ProcessPoolExecutor(max_workers=1,
                             mp_context=mp.get_context("spawn")) as pool:
        result = pool.submit(change, original).result(timeout=5)
    print("parent", original)
    print("result", result)
```

#### F03 — `lost_update.py` (L05)

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier

state = {"count": 0}
barrier = Barrier(2, timeout=2)

def increment():
    before = state["count"]
    barrier.wait()
    state["count"] = before + 1

with ThreadPoolExecutor(max_workers=2) as pool:
    futures = [pool.submit(increment) for _ in range(2)]
    for future in futures:
        future.result(timeout=3)
print("count", state["count"])
```

#### F04 — `await_states.py` (L07)

```python
import asyncio

async def main():
    entered = asyncio.Event()
    release = asyncio.Event()
    async def job():
        print("job-start")
        entered.set()
        await release.wait()
        print("job-end")
        return 11
    async with asyncio.timeout(2):
        coro = job()
        print("created")
        async with asyncio.TaskGroup() as group:
            task = group.create_task(coro)
            await entered.wait()
            ready = asyncio.get_running_loop().create_future()
            ready.set_result(5)
            print("ready", await ready)
            print("done-before", task.done())
            release.set()
        print("result", task.result())

if __name__ == "__main__":
    asyncio.run(main())
```

#### F05 — `group_failure.py` (L09)

```python
import asyncio

async def main():
    entered = asyncio.Event()
    release = asyncio.Event()
    cleaned = asyncio.Event()
    async def waiting():
        try:
            entered.set()
            await release.wait()
        finally:
            cleaned.set()
            print("cleanup")
    async def fail():
        await entered.wait()
        raise ValueError("fixture")
    async with asyncio.timeout(2):
        try:
            async with asyncio.TaskGroup() as group:
                peer = group.create_task(waiting())
                group.create_task(fail())
        except* ValueError as errors:
            print("matched", len(errors.exceptions))
        print("cleaned", cleaned.is_set())
        print("peer-cancelled", peer.cancelled())

if __name__ == "__main__":
    asyncio.run(main())
```

#### F06 — `group_partition.py` (L10)

```python
try:
    try:
        raise ExceptionGroup("batch", [
            ExceptionGroup("validate", [ValueError("a"), TypeError("b")]),
            ExceptionGroup("store", [ValueError("c"), OSError("d")]),
        ])
    except* ValueError as matched:
        print("match", [branch.message for branch in matched.exceptions])
        raise RuntimeError("report") from matched
    except* OSError:
        print("storage handler")
    except* RuntimeError:
        print("peer report handler")
except ExceptionGroup as remaining:
    print("outer types", sorted(type(e).__name__ for e in remaining.exceptions))
```

#### F07 — `generator_scope.py` (L12)

```python
import asyncio
from contextlib import aclosing

async def records(log):
    log.append("open")
    try:
        yield 4
        yield 5
    finally:
        log.append("close")

async def main():
    log = []
    gen = records(log)
    print("created", log)
    try:
        async for item in gen:
            print("item", item)
            break
        print("after-break", log)
    finally:
        await gen.aclose()
    print("after-close", log)
    async with aclosing(records(log)) as stream:
        async for item in stream:
            break
    print("after-scope", log)

if __name__ == "__main__":
    asyncio.run(main())
```

#### F08 — `mock_requests.py` (L13)

```python
import asyncio
import httpx

async def main():
    calls = []
    async def handler(request):
        calls.append(request.url.path)
        status = 503 if len(calls) == 1 else 200
        return httpx.Response(status, json={"value": 3})
    async with httpx.AsyncClient(
        base_url="http://fixture.invalid", trust_env=False,
        transport=httpx.MockTransport(handler), timeout=0.5,
        follow_redirects=False,
    ) as client:
        async with asyncio.timeout(2):
            first = await client.get("/records")
            print("first", first.status_code)
            second = await client.get("/records")
            print("second", second.status_code, second.json())
    print("calls", len(calls))
    print("closed", client.is_closed)

if __name__ == "__main__":
    asyncio.run(main())
```

#### F09 — `descriptor_control.py` (L15)

```python
from pathlib import Path
import socket

def count():
    path = Path("/proc/self/fd")
    if not path.is_dir():
        return None
    return len(list(path.iterdir()))

before = count()
left, right = socket.socketpair()
try:
    retained = count()
finally:
    left.close()
    right.close()
after = count()
print("counts", before, retained, after)
print("closed", left.fileno(), right.fileno())
```

## 5. Part C — Intermediate to advanced debugging and design diagnosis

### PQ-C01 — Concurrency vocabulary (L01)

A teammate says a 50% shorter batch proves two CPU cores executed Python bytecode simultaneously. List three alternative explanations and identify observations that would discriminate among them. Contrast blocking a worker thread with blocking its entire process or event loop.

### PQ-C02 — I/O-bound versus CPU-bound work (L02)

A benchmark compares sequential parsing of 12 inputs with a process pool that parses six shorter inputs, excludes pool startup only from the parallel case, and reports the best of five runs. Identify each confound. Specify matched workloads, timing boundaries, raw repetitions and an independent result oracle.

### PQ-C14 — GIL and free-threaded Python (L14)

A team moves a shared-cache check-then-insert routine to a free-threaded build and observes duplicate initialization. Identify the invariant, the possible interleaving, the dependency compatibility checks and the test that would expose the same design flaw on conventional CPython. Do not infer atomicity from a single successful run.

### PQ-C03 — Threads, executors and futures (L03)

A coordinator submits all 100,000 jobs to a two-thread executor and catches every result exception without recording it. Explain why the worker limit is insufficient; identify the unobserved failure and late-completion risks. Propose a bounded submission window and an exact terminal-accounting test without running that workload.

### PQ-C04 — Multiprocessing, pickling and main guard (L04)

A learner puts a lambda and a nested function in a ProcessPoolExecutor submission, starts workers at module import and tests by importing the module from a notebook. Diagnose importability and pickling risks, explain how to move execution to a file-backed guarded entry point, and define a safe invalid-serialization test. Never deserialize untrusted input.

### PQ-C16 — Process start methods (L16)

A service upgraded from CPython 3.13 to 3.14 and assumed fork is still the default on every POSIX system. Build a Windows/macOS/supported POSIX comparison matrix for both versions, including restrictions on forkserver availability. Explain how an explicit context and startup tests prevent an accidental semantic change.

### PQ-C05 — Race conditions, locks and deadlocks (L05)

Two workers acquire locks A and B in opposite order. Draw the wait-for graph, identify the conditions for a deadlock and propose a consistent acquisition order. Explain how to obtain bounded diagnostic evidence without leaving a permanently blocked worker. Contrast this with one worker repeatedly losing a fair opportunity to execute.

### PQ-C06 — Queues, producer–consumer patterns and backpressure (L06)

A consumer raises before calling task_done while the producer blocks on a full queue; the coordinator calls join before inspecting worker outcomes. Identify both blocking dependencies and missing accounting. Design drain and abort policies, including how to label queued work, retrieved work and an unadmitted candidate. Explain immediate shutdown limitations.

### PQ-C07 — Asyncio event loop, coroutines, tasks and futures (L07)

A synchronous function calls asyncio.run from inside a coroutine, creates another coroutine without awaiting or closing it, and stores no reference to a scheduled task. Identify the runtime and ownership problems. Propose a corrected interface and meaningful exception-retrieval and cleanup tests without relying on garbage collection.

### PQ-C08 — Avoiding blocking the event loop (L08)

A caller cancels a task awaiting to_thread and immediately closes a shared file used by the thread. Identify the unsafe ownership assumption. Design a cooperative stop/release protocol and test that the worker remains alive after the awaiter is cancelled but reaches a terminal state before closing shared resources.

### PQ-C09 — TaskGroups, cancellation and timeouts (L09)

A retrying coroutine catches BaseException and returns a success placeholder. The owner uses gather, assumes a sibling stops after first failure, and gives every retry a new timeout. Diagnose all three ownership/propagation/deadline defects; design controlled failure, external cancellation and nested timeout tests.

### PQ-C10 — Exception groups and except* (L10)

A concurrent validator flattens error types into a set and retries every OSError, then catches ExceptionGroup as if that handled the individual leaves. Identify lost occurrence/branch information, unsafe retry classification and the correct boundary for selective handling. Explain forbidden mixing of except and except* and version-sensitive multiple-type syntax.

### PQ-C11 — Async queues, semaphores and bounded concurrency (L11)

A program creates one asyncio task per job for a large stream, guards processing with Semaphore(2), and appends every output to a list. Identify unbounded task creation and result retention. Draw the backpressure path when an incremental sink is slow, and specify what must be monitored separately from permits.

### PQ-C12 — Async iterators, generators and context managers (L12)

A paginated generator owns a connection, yields records while the consumer does other work, and the consumer exits early without closing it. A second resource manager can fail midway through __aenter__. Identify both ownership failures and design deterministic rollback, explicit closure and cancellation tests. Explain why lazy production does not guarantee bounded total retention.

### PQ-C13 — Async HTTP client, timeouts and retries (L13)

A client constructs an AsyncClient per job, follows arbitrary redirects, retries every status indefinitely and reads a complete unbounded body. Identify lifetime, security, capacity and retry defects. Specify authorized loopback routes, response-size/encoding/schema boundaries, timeout classification and which tests need actual sockets. Do not send requests to unauthorized endpoints.

### PQ-C15 — Shutdown, cancellation and resource-leak tests (L15)

A test suite passes after asyncio.run cancels forgotten tasks; it compares thread counts only once and ignores unobserved task exceptions. Identify hidden ownership failures, recommend snapshots before runner teardown and exception retrieval, and propose safe negative controls. Explain why a direct-subprocess watchdog does not prove descendant containment.

## 6. Part D — Advanced foundation independent implementation

### PQ-D01 — Concurrency vocabulary (L01)

Construct two deterministic synthetic jobs with a CPU step and an event-controlled waiting step. Implement a sequential reference and one concurrent alternative; record partial-order traces and exact results. Use at most two workers and four jobs, compare equal work, and explain what the trace cannot establish about actual CPU overlap.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D02 — I/O-bound versus CPU-bound work (L02)

Implement matched waiting and pure-Python CPU workloads using the same deterministic result contract within each workload. Compare sequential, appropriate threads, spawn processes, or native async according to the workload. Use no more than four workers, 32 jobs and the project deadline; retain five paired raw trials, medians/ranges, result equality and one rejected design decision.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D14 — GIL and free-threaded Python (L14)

Run the module environment probe and record version, implementation, build flag, active GIL, available CPUs and quota where available. Design a controlled comparison for waiting, pure-Python computation and a documented native operation; measure only supported configurations, use exact output checks and record unsupported builds as untested rather than simulated passes.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D03 — Threads, executors and futures (L03)

Build a finite executor adapter with W=2, Q=2, at most W+Q outstanding futures, deterministic job IDs and ordered final results. Test empty/singleton/mixed completion, ordinary failure, pending cancellation and running cancellation with gates. Record peak outstanding/active counts, observe every future, release gates in finally, and verify owned thread termination.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D04 — Multiprocessing, pickling and main guard (L04)

Write an explicit-spawn adapter for eight small integer jobs, maximum two workers, bounded pending window and a top-level callable. Compare against an independent arithmetic oracle, verify ordinary error retrieval and invalid serialization, explain broken-pool diagnostics using the earlier controlled lesson evidence, import the module without starting work, and verify child exit/owner shutdown. Use a supervised finite subprocess; if spawn is unavailable, record the required case blocked.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D16 — Process start methods (L16)

Record actual available, default and selected methods in a fresh file-backed process. Execute a safe explicit-spawn fixture; optionally compare forkserver only if available and authorized. Record startup-inclusive and steady-state scopes separately, exact result equivalence, teardown and reasons for skipped methods. Do not fork a multithreaded parent or force unsafe execution.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D05 — Race conditions, locks and deadlocks (L05)

Implement an account-transfer ledger with two nonnegative balances and conserved total. Use two workers and at most eight transfers, stable lock order, validation before mutation and independent invariant assertions. Reproduce a controlled lost update in a separate finite fixture; repair it, run repeated trials and detect a deliberately weakened invariant check with unchanged tests.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D06 — Queues, producer–consumer patterns and backpressure (L06)

Implement a bounded thread queue with one producer, two workers, capacity two and eight integer jobs. Gate a worker to observe a full insertion attempt, then release it; verify exact IDs and values. Inject a consumer failure while production is blocked, stop admission, account for all accepted IDs, acknowledge appropriately and join owned threads. Use finite waits and a supervisor.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D07 — Asyncio event loop, coroutines, tasks and futures (L07)

Build a finite async trace harness with two tasks, one ready future, one pending future and event-controlled completion. Assert required partial orders, exact results, retrieved errors and terminal task states before runner shutdown. Close unused coroutines explicitly. Add a new test that rejects assuming completion order equals input order.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D08 — Avoiding blocking the event loop (L08)

Implement a bounded heartbeat comparison for a 30 ms synthetic wait: direct blocking, native async, thread offload. Keep a finite ticker, same requested operation, five rotated trials, record raw gaps and operation durations, and verify equivalent outcome and cleanup. Add a gated cancellation test and justify an execution model for pure-Python CPU work.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D09 — TaskGroups, cancellation and timeouts (L09)

Implement a TaskGroup-based dual-source coordinator with one absolute deadline, two tasks, one required lookup and one optional typed outcome. Test ordinary unexpected failure after sibling start, external cancellation, actual timeout expiry, nested timeout ownership, expired-budget rejection and no pending owned tasks. Compare the same gated ordinary failure with default gather and explicitly cancel/await remaining children before exit. Explain why cleanup can overrun a nominal limit.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D10 — Exception groups and except* (L10)

Implement a nested validation error recorder for four synthetic inputs; preserve duplicate leaf occurrences, branch context and safe notes. Independently test split/subgroup, unmatched errors, bare re-raise, newly raised handler failure and one invalid syntax or match-type case using compile or bounded execution. Add a TaskGroup fixture where cleanup raises after cancellation; distinguish observed from prevented failures.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D11 — Async queues, semaphores and bounded concurrency (L11)

Implement a fixed three-worker pipeline with input/output capacities two and two permits, at most 24 jobs. Compare with eager scheduling on the same small workload; pause the sink using an event, observe the output and input bounds, then release. Test worker and sink failure, cancellation while full and deadline expiry. Verify exact IDs, counters and terminal tasks; distinguish successful processing from discarded items.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D12 — Async iterators, generators and context managers (L12)

Build a resource-owning async iterator/generator over at most 35 synthetic records and page capacity six. Provide an incremental consumer, test full traversal, zero demand, early break, exception and cancellation during retrieval/consumption. Compose two resources using AsyncExitStack; inject partial acquisition failure and assert reverse cleanup order and local rollback. Include exact order/value oracles.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D13 — Async HTTP client, timeouts and retries (L13)

Extend your project client using its exact T12–T16 requirements: reusable client, allowed loopback routes, finite three attempts, 4096-byte accumulation limit, deadline and explicit retry policy. Test mock 429/503/permanent error, Retry-After, actual loopback read timeout and reuse, 4096/4097 boundaries and cancellation during streaming/backoff. Distinguish injected failures from actual expiry; close all resources; no external API.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

### PQ-D15 — Shutdown, cancellation and resource-leak tests (L15)

Implement drain and abort tests around the project runner: normal completion, full-queue owner cancellation, worker failure and actual deadline. Check exact accepted/completed/failed/abandoned/not-admitted sets, owned tasks before runner cleanup, named threads, children and file/socket/client closure; repeat five finite cycles and run a safe retained-resource negative control. Record unsupported OS metrics separately and use supervised finite teardown.

**Submission and acceptance:** Apply §1.3. Provide exact expected and actual values/IDs, a failure or boundary oracle, observed limits and ownership evidence relevant to this task. Explain one changed requirement before coding it, verify the unchanged tests and retest the new case. Do not mark any unexecuted mandatory subcase passed.

## 7. Part E — Integrated engineering case studies

### PQ-E01 — Mixed document processing (L01, L02, L14; J01/J07)

A synthetic document pipeline has blocking disk reads, pure-Python parsing, and an independent native async metadata lookup. A laptop exposes eight logical CPUs but has an effective CPU quota of two. Design the sequential baseline and at least two plausible execution-model combinations; include data transfer, startup, scheduling, native extensions and build compatibility. With 20 jobs and hypothetical equal-output elapsed samples (ms) of sequential [410, 400, 420, 390, 405] versus concurrent [265, 250, 270, 245, 255], calculate each median/range, median-based throughput and speedup/elapsed reduction. Explain why the samples do not establish a production guarantee and what evidence would change your decision. No actual workload is implied by these supplied numbers.

### PQ-E02 — Bounded executor and async admission (L03, L04, L06, L11; J02)

A finite producer submits 128 jobs. It has W=4 workers, Q=8 input slots and an incremental sink of capacity R=4. Guarded operations use P=2 permits. Design thread/process submission windows and an async fixed-worker pipeline separately. Derive bounds for pending work, active operations, child task creation, producer candidate and output retention under explicit assumptions. Sketch the dependency chain when the sink stops and explain how admission slows or rejects. Define an event-controlled pressure test and a mutation that makes the test fail; never execute an unbounded stress test.

### PQ-E03 — Shared state and transactional uncertainty (L05, L06, L09; J03/J04)

A local ingestion ledger marks jobs completed before the downstream write returns. Two workers share a mutable count and use locks in opposite order. A failure occurs after the sink accepts a record but before acknowledgement. Design a consistent invariant, lock order, outcome ledger and cancellation protocol. Distinguish local accounting from durable external effects and state what evidence is required before replay. Give an exact ID-based test and a safe, finite reproduction of the concurrency flaw; no production service or real data.

### PQ-E04 — Structured retrieval and error classification (L07–L10; J03/J04)

A request has a required source, an optional source and a reporting task. The required source raises an unexpected error while an optional lookup waits; the reporter may fail during cleanup. Define the TaskGroup owner, typed outcomes for expected domain failures, exception-group handling boundary and cleanup ordering. The request deadline is 250 ms and 160 ms have elapsed; the next local cap is 120 ms and planned cleanup reserve 30 ms. Compute the admissible next-operation budget under these assumptions and design nested deadline/caller cancellation tests. Explain why a group cannot account for errors that never occurred.

### PQ-E05 — Local HTTP orchestration and retry amplification (L11, L13; J05)

An application sends read-only metadata requests through an SDK and a proxy; each of three independent layers permits three total attempts. Calculate worst-case downstream attempts per original request assuming complete nesting and exhaustion; distinguish attempt count from retries. Design a single retry owner, per-operation timeouts and end-to-end deadline, concurrency/rate/token/connection budgets and bounded response handling. Compare a mock 503 test with a real loopback read timeout and explain why DNS, TLS and provider billing are not established by either. Include Retry-After, idempotency, redirect restrictions and cancellation/remote effects; no external endpoint needed.

### PQ-E06 — Lazy streaming and resource composition (L11, L12; J02/J06)

A finite source has 83 records; page capacity is eight, no prefetch, each record payload at most 512 bytes, and the consumer requests the first 19. Calculate full and partial page counts, fetched-but-unused records and idealized single-page payload storage. Compare that storage with retaining all 83 payloads, explicitly excluding interpreter, transports, other buffers and caller retention. Design an async resource scope with deterministic early close, failure during second acquisition and a bounded sink. Explain the limitations of the model; detailed memory profiling is a Module 21 responsibility.

### PQ-E07 — Shutdown and test integrity (L03, L06, L09, L15; J04/J06/J08)

A job runner accepts IDs 0–5 from a batch 0–7. At shutdown, 0 and 2 succeeded, 1 failed, 3 is held by a cancelled worker, 4 and 5 are queued, 6 is blocked before admission and 7 has not been produced. Classify exact disjoint sets; state what is known and unknown about side effects. Propose graceful drain followed by deadline-aware abort, owner teardown and reconciliation. Specify five repeat cycles, owned-task snapshots before asyncio.run exits, named threads, child exit and handle closure checks, and a safe negative control. Explain how a false-green test could arise from runner teardown or aggregate-only assertions. Demonstrate one independent test repair on your own implementation.

### PQ-E08 — Architecture defense and transfer to performance engineering (all L; J01–J08)

Your job runner has correct results but median batch latency regressed after increasing W, while mean service latency and queue occupancy also changed. Formulate at least three alternative hypotheses, a matched sequential/concurrent experiment, raw data requirements and a regression decision with uncertainty. Draw the complete owner/resource map, identify the most serious correctness/security failure and the next bounded experiment. Choose a small independent no-AI change (e.g., lower queue capacity or change output policy), predict effects, preserve tests, run affected regressions and defend an ADR. Provide the original J01–J08 evidence separately. Transfer correct baselines, environment, raw timings, resource assumptions and hypotheses to Module 21; do not claim to have performed profiling or measured memory allocations.

## 8. Assessment evidence and targeted revision

Copy these blank records into your own evidence directory. Do not fill them with hypothetical values or author-side verification results. For each mandatory lesson use the completion gate's L row and E/I/T/D rubric; the bank's A–D parts supply complementary evidence, not automatic scores. Project J/T records and the ten gate C checks are separate. Use a reviewer to assess independent reasoning, not merely the presence of files.

| Question ID | First prediction / answer artifact | Environment and test ID | Actual evidence artifact | E/I/T/D evidence link | Status | Gap / next change |
|---|---|---|---|---|---|---|
| | | | | | Not attempted | |

| Fixture ID | Predicted output or invariant | Actual stdout / exit | Divergence and mechanism | Cleanup observation | Retest |
|---|---|---|---|---|---|
| | | | | | |

| Calculation ID | Given values/units | Equation and assumptions | Derived value/units | Independent check | Model limitation |
|---|---|---|---|---|---|
| | | | | | |

For each incorrect prediction, preserve the initial answer, revisit the linked lesson, independently explain the mechanism, solve a changed variant, and rerun affected tests. For an unsafe implementation, stop execution and isolate the defect before continuing. For an unexecuted required case, record Blocked and arrange a safe supported environment. Use the completion gate's status vocabulary, mandatory criteria, scoring and reassessment procedure. Missing evidence is not a pass. Store sanitized raw logs and test IDs, exact commands, runtime/build/OS, resource bounds, fixture versions, source/test hashes, reviewer and decision. Retain before/after diffs, no-AI declaration and independent defense. A hash identifies an artifact but does not prove correctness.

### 8.1 Targeted reassessment map

| Observed gap | Return to | New independent variant |
|---|---|---|
| Execution-model or timing misconception | L01/L02/L14, PQ-E01 | Change workload CPU/wait mix and justify a different model or no change |
| Pending work or process lifetime misunderstood | L03/L04/L16, PQ-E02 | Lower outstanding window, repeat spawn import and error tests |
| State, queue or lock invariant violated | L05/L06, PQ-E03 | Change lock acquisition order or capacity under controlled failure |
| Async scheduling or cancellation misunderstood | L07/L08/L09/L10, PQ-E04 | New gate order, nested deadline or unexpected handler failure |
| Unbounded buffers or generator retention | L11/L12, PQ-E06 | Slow sink, smaller pages, cancellation after a yielded item |
| Retry, timeout or HTTP ownership defect | L13, PQ-E05 | Change response status or boundary and verify the policy |
| Shutdown or false-green tests | L15, PQ-E07/E08 | Safe mutation, independent oracle, restored rerun and repeated closure |

## 9. Handoff and module assessment status

This is the final scheduled Module 19 practice file. The bank contains 64 topic-specific questions (16 each in A–D), eight integrated case studies and nine executable prediction fixtures associated with B questions; fixtures are not extra questions. Complete solutions are withheld until the relevant independent attempt has been saved. No learner answers, completed project, performance results or mastery scores are supplied. Follow [completion-gate.md](completion-gate.md) for the noncompensatory readiness decision. All project J01–J08 and required T01–T24 evidence remains mandatory, and an approved formal completion decision is separate from local readiness. Preserve correct concurrency baselines and tested ownership contracts for later Module 20 and Module 21 work. Do not begin the next scheduled curriculum module merely because the document inventory is complete.
