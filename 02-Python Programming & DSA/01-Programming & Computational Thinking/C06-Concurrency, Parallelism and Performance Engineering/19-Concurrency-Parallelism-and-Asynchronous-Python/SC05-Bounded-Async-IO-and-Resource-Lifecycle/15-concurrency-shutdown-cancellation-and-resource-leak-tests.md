# 19.15 — Concurrency shutdown, cancellation and resource leak tests

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC05-Bounded-Async-IO-and-Resource-Lifecycle  
**Scheduled position:** 16/37 category; 16/21 module  
**Runtime baseline:** CPython 3.13; HTTPX 0.28.1 for one in-process client fixture  
**Level:** beginner in lifecycle engineering → advanced engineering foundations  
**Suggested study time:** 5–7 hours excluding prerequisite revision.

## 1. Purpose, learning outcomes and study sequence

A concurrent application that returns correct results under normal load but hangs on shutdown, loses admitted jobs, or leaves connections open is not operationally reliable. This final topic lesson integrates the preceding concurrency models, synchronization, queues, structured concurrency and resource ownership into a repeatable shutdown protocol. The integrated bounded job runner project follows this lesson; detailed allocation and CPU profiling belong to Module 21. The objective here is correctness at lifecycle boundaries, not an optimization claim.

After studying this lesson you should be able to independently:

- Design an admission, drain, abort and restart state machine with explicit ownership.
- Distinguish a stop request, cancellation delivery, terminal execution state, acknowledged queue entry, successful business outcome and released resource.
- Propagate ordinary failures, external cancellation and deadline expiry without obscuring the original cause.
- Coordinate thread, process, executor, async task, generator and client termination under a documented policy.
- Reproduce full-queue cancellation and producer blockage on worker failure using events rather than timing guesses.
- Verify owned tasks, threads, child processes, file handles, sockets and logical leases before automatic test-runner cleanup.
- Interpret debug warnings, pending stacks and before/after resource observations without claiming a universal absence of leaks.
- Use a disposable test process with a hard outer deadline; document limitations of forced termination and safe recovery.

Study in this order: prerequisite check → draw lifecycle and accounting models → predict outcomes → run Lab A → inspect and run Lab B → run Lab C → independently change and retest an implementation → complete the mastery gate. Keep the original working version and evidence before changing it.

## 2. Prerequisites and readiness assessment

| Prior lesson or area | Required competence |
|---|---|
| 19.01–04 and 19.16 | Understand concurrency vocabulary, GIL limitations, futures, explicit spawn and process ownership. |
| 19.05–06 | Use events, locks, queues, acknowledgement and bounded admission. |
| 19.07–10 | Explain pending tasks, event-loop blocking, TaskGroup, CancelledError, deadlines and exception groups. |
| 19.11–12 | Bound async queues and workers; close async generators and context-managed resources explicitly. |
| [19.13](13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md) | Reuse clients, distinguish request deadlines from transport timeouts, close streamed responses. |
| C05 failure recovery and test design | Write assertions for failure paths, classify retry eligibility, preserve evidence, avoid uncontrolled experiments. |
| Computer systems and Linux foundations | Understand file descriptors, process exit, signals, virtual memory and process supervision at a conceptual level. |

Readiness questions (answer unaided): Why does `Future.cancel()` return false for running work? What happens to a sibling when a TaskGroup child fails? Why does `queue.join()` not establish a database commit? What does an async generator retain when suspended at yield? How can a parent process determine a child's exit status? If you cannot explain these, revise the corresponding lesson and rerun its exercise before proceeding. Do not require all of Module 20 advanced testing as a prerequisite; later testing lessons deepen these foundations.

## 3. Concurrent lifecycle from first principles

### 3.1 Terminology and state transitions

An owner is the component responsible for the entire lifetime of an execution unit or resource. Creation, transfer, termination, outcome observation and release are distinct obligations. A worker is the task, thread or process that performs work. A supervisor coordinates lifecycle policy and escalation. A resource lease is a temporary right to use a connection, file, lock, permit or similar capacity. An outstanding operation may be queued, executing, suspended, completing or awaiting observation.

Graceful shutdown deliberately closes admission and finishes work previously accepted according to the service contract. Abort deliberately stops further work and classifies the incomplete outcomes. A partial failure affects a subset of work while the application may continue, if the error is expected and independent. An unexpected failure can invalidate the batch's invariants; abort siblings, preserve the cause, and recover at an owner boundary. A resource leak is a resource that remains owned or reachable beyond its intended lifetime. Not every retained resource is leaked: a deliberately reusable connection pool, interpreter cache or persistent supervisor is legitimate if its owner and budget remain clear.

```text
STARTING -> ACCEPTING -> DRAINING -> STOPPED
                   |         |
                   +------> ABORTING -> STOPPED / ESCALATED
                                  |
                                  +--> RECONCILE -> NEW INSTANCE
```

Do not transition back to ACCEPTING on a closed queue or broken executor. Construct fresh resources only when prior ownership is resolved or deliberately transferred to a supervisor. Reconcile incomplete durable effects before replay. STOPPED requires an explicit contract: all owned execution units terminal, local resources closed, accepted work accounted for, and unconfirmed remote effects recorded. ESCALATED means local graceful teardown failed; it is not a successful drain.

### 3.2 Ordered shutdown protocol

1. Receive a stop trigger (normal input exhaustion, deployment drain, failure, cancellation or deadline). Make duplicate stop requests safe.
2. Close admission at the same synchronization boundary used to admit work. Stop producers, including timers and retry schedulers. Reject new requests rather than accepting them into a queue nobody owns.
3. Decide drain versus abort. During drain, allow accepted jobs to complete while time remains; during abort, stop dispatch, request cooperative cancellation and account for unfinished work.
4. Wake blocked producers and consumers. If using sentinels, coordinate their placement and acknowledge them. Never wait for a failed consumer to empty a queue.
5. Await or join owned workers, collect exceptions and check terminal states. Keep their dependencies usable until they stop using them.
6. Close generators, streams, clients, files, queues and process handles in dependency order; flush or discard output according to the contract. Record cleanup errors even if a primary error already exists.
7. Verify terminal outcome accounting and local resource release. Transfer unresolved ownership to a supervisor or escalate. Only then declare local shutdown success.

```text
owner closes admission
   producer ----> bounded queue ----> workers ----> sink
      stop          drain/abort       join          flush/discard
                                         |             |
                                         +--> close dependencies
                                                  |
                                      verify ownership + outcomes
```

For an HTTP server, readiness may be withdrawn before admission closes, but routing changes are asynchronous: late arrivals must still be handled by an explicit admission rule. For a batch job, EOF may initiate drain automatically. For an agent, a user cancellation should stop new tool invocations immediately at the admission boundary; it may not revoke an already-issued remote action.

### 3.3 Resource ownership table

| Resource | Owner | Shutdown action | Independent evidence |
|---|---|---|---|
| Task | TaskGroup or explicit task registry | Cancel if needed, await and observe result/error | `task.done()`, `task.cancelled()`, retrieved outcome |
| Thread | Creator or executor | Cooperative event, finite join/check | Owned thread identity no longer alive |
| Process | Parent/supervisor | Stop message, join/check, escalate only if required, close handle | Exit code, liveness, owned-child registry |
| Queue | Coordinator | Close admission, drain or explicitly discard | Accepted IDs, terminal IDs, acknowledgement checks |
| File | Acquiring scope | `with` or explicit close | `file.closed`, supported descriptor observation |
| Async generator | Consumer/owner | `aclose()` or `aclosing()` | Finally event, resource closed before scope exit |
| Stream/client | Application or request owner | Response close, client close, writer close/wait | Logical closed state, peer/transport tests |
| Durable output | Transaction/sink owner | Commit, rollback or record uncertainty | Durable acknowledgement or reconciliation |

Keep a registry of actual handles, not just a counter. A count can stay constant while one connection leaks and another closes. A task registry can retain finished tasks and exception tracebacks itself; release its references when diagnostic retention is no longer necessary.

## 4. Cancellation, bounded waiting and failure semantics

### 4.1 Async task cancellation

`Task.cancel()` requests delivery of `CancelledError` when the coroutine next has a suitable opportunity. The request is not the terminal state. A task may execute `finally`, catch the error, delay cleanup, or incorrectly suppress cancellation. Await the task to observe what actually happened. `CancelledError` is a `BaseException` subclass; a normal `except Exception` does not catch it. If explicit cancellation handling is required, use `try/finally` or catch `CancelledError`, perform bounded cleanup, then re-raise. Do not catch `BaseException` indiscriminately or replace cancellation with a successful result. Shielding an await does not remove ownership of the shielded task; if used, retain and join it or transfer its ownership under a documented contract. This lab does not use shielding or repeated cancellation.

TaskGroup owns registered children: an ordinary child failure initiates sibling cancellation and waits for teardown; grouped failures may include errors from cleanup. Independent child cancellation is not an ordinary TaskGroup failure, so an independently self-cancelling worker can leave a producer without capacity. Define a worker contract and a parent deadline; do not treat arbitrary self-cancelling callbacks as supported by a basic worker pool. A cancellation while a task is suspended before its body starts may not execute that body's `finally`, so resources must be acquired inside the worker's scope or otherwise explicitly owned by the caller until transfer.

A synchronous operation blocks the loop even inside `async def`. A cancellation request cannot preempt an indefinitely blocking native call. Use appropriate async APIs, thread offload for finite synchronous operations, or process isolation for computation requiring hard containment. Remember that cancelling an await of `to_thread()` does not stop a running thread; a released coroutine semaphore can undercount still-running work.

### 4.2 Timeouts and deadlines

A timeout describes a wait or operation limit; a deadline is an absolute end point. Use the event loop's monotonic clock for in-loop deadlines, not wall-clock time. `asyncio.timeout_at(D)` cancels the current task at expiry and translates its own cancellation to `TimeoutError` outside the scope when appropriate. External cancellation should remain cancellation. `wait_for` can take longer than its nominal timeout because it waits for cancellation teardown. A deadline cannot guarantee bounded actual termination of noncooperative code. Similarly, a thread join timeout, future result timeout or process join timeout does not terminate the worker.

Distinguish admission deadline, operation deadline, drain deadline, cleanup budget and external watchdog. Reserve time for cleanup but measure what actually happens. A supervisor may enforce a separate hard deadline by terminating an isolated process; it cannot assume cleanup executed. A `subprocess.run(timeout=...)` timeout kills and waits for the direct subprocess before raising `TimeoutExpired`; process creation itself may take additional time and grandchildren are not automatically contained. In production use an authorized supervisor with process-tree ownership, not a broad PID/name-based kill command.

### 4.3 Outcome classification

Expected business errors may become typed outcomes if the policy permits continuation. Unexpected exceptions propagate to the owner; do not hide them in `return_exceptions=True` lists. During cleanup, collecting exceptions can be appropriate if outcomes are inspected or a primary exception is already being propagated. `except*` handles matching leaves in exception groups; it is not a mechanism to recover every failed task automatically. Preserve causal information for secondary errors. A cancelled or timed-out remote request may have completed its external side effect; record unknown status rather than treating it as safe to retry. Locally abandoned work means no confirmed successful local processing, not proof that nothing happened outside the process.

## 5. Threads, processes, executors and queues

### 5.1 Threads and futures

Threads share process resources; externally interrupting a thread at an arbitrary instruction can leave shared state inconsistent, locks held or a native library in an invalid state. Ordinary Python threads have no general safe external terminate API. Design a `threading.Event` for cooperative stop; workers periodically check it or wait using a bounded operation. A blocking library must itself support bounded calls or another containment strategy. `thread.join(timeout)` returns `None`, so inspect `is_alive()` to determine completion. Non-daemon threads are preferable for owned work that must clean up. Daemon status does not provide a correct shutdown protocol.

An executor has submission and execution lifetimes. `Future.cancel()` succeeds for cancellable pending work, not running calls; `result(timeout=...)` raises when the caller's wait expires. `shutdown(wait=True, cancel_futures=True)` cancels pending futures and waits for running calls; it does not kill them. `wait=False` returns earlier, but does not guarantee interpreter exit while work is still executing. Context-managed executors ordinarily shut down with waiting enabled. Signal workers before leaving a context manager; otherwise the context can hang waiting for an operation that requires a signal from the owner. Do not call blocking shutdown on the event-loop thread while unrelated tasks need progress. Offload or manage it outside the loop; the external owner remains responsible for completion.

### 5.2 Processes and escalation

A process has its own address space and OS identity. Use an explicit `spawn` context, importable top-level worker and main guard. A cooperative stop event is preferable to force. `join(timeout)` waits, `is_alive()` and `exitcode` establish what happened, and `close()` releases the Process object's resources after it stops. `active_children()` describes live direct multiprocessing children and may reap completed children; it is not an inventory of every descendant, helper or OS resource.

```text
stop event -> finite join -> check alive?
                            no -> record exit code -> close handle
                            yes -> authorized terminate -> finite join
                                   still alive -> authorized kill -> join/check
                                   unresolved -> supervisor incident
```

Forced process termination may skip finally blocks and exit handlers, corrupt pipes/queues or leave locks and partially written external output. Do not reuse a potentially corrupted IPC channel or broken pool. Recreate the pool and reconcile output before retrying idempotent work. Children of a terminated process are not automatically terminated. Python 3.14 adds public `ProcessPoolExecutor.terminate_workers()` and `kill_workers()`; they are not available in 3.13, and neither should be interpreted as successful task completion. Do not access private pool internals to kill arbitrary workers. Use raw owned processes or a supervisor when an explicit hard escalation boundary is needed. The lab's escalation branch is a safety fallback, not exercised as a normal result.

### 5.3 Queue shutdown and backpressure

On Python 3.13+, `queue.Queue.shutdown()` and `asyncio.Queue.shutdown()` close admission and wake blocked putters with their respective shutdown exceptions. Normal shutdown permits queued entries to be consumed; after exhaustion, getters receive shutdown exceptions. Each retrieved item must have exactly one acknowledgement (`task_done`). `join()` checks unfinished-item accounting, not business success. Immediate shutdown discards queued items and adjusts accounting; in-flight items still require their own handling. Never equate immediate shutdown with a successful drain. Python 3.12 and earlier require a separate portable stop/sentinel protocol. `multiprocessing.Queue` uses a feeder thread and has its own close/join_thread lifecycle; drain the pipe before joining producing children, and do not assume the thread/async queue shutdown method exists on it.

When a worker fails with a full input queue, a producer can be waiting indefinitely for capacity. A TaskGroup failure cancels the blocked producer in our design; drain residual entries only after all children terminate. A thread-based queue requires a coordinated stop event plus shutdown or finite put/get waits and a supervisor monitoring worker failures. A queue count is an observational metric, not a safe threaded check-then-act precondition. In the one-loop fixture, a synchronous update immediately after `await put()` completes has no intervening suspension point, so admission and recording occur together with respect to other ordinary tasks on that loop. This is not a general OS-level atomicity guarantee.

## 6. Resource verification, mathematics and diagnostics

### 6.1 Exact accounting

For a finite batch of distinct job IDs let A be the set of accepted jobs, C completed, F failed and B abandoned. At quiescence require pairwise disjoint terminal categories and `A = C ∪ F ∪ B`. Validate the actual ID sets, not only counts. For a fully enumerated requested input of N jobs, `N = |A| + not_admitted`; do not call every unattempted input a rejected request. With one worker holding job 0, queue capacity 2 holding jobs 1 and 2, the producer is blocked attempting job 3. Cancel the owner: A=3, C=0, F=0, B=3. If job 0 raises an unexpected error instead: A=3, C=0, F=1, B=2. Job 3 was not admitted in both cases. No durable side effects occur in this synthetic fixture.

Queue capacity Q bounds buffered entries only. W workers can each hold one job, so the queue-plus-worker admitted in-flight bound is Q+W, assuming no prefetch and one job per worker. A producer may additionally hold an unadmitted candidate. Task creation is W+1 for the worker pool plus producer (excluding owner). The ledger stores IDs and task references, so it uses O(N+W) auxiliary storage for this explicitly finite batch. The queue itself uses O(Q). An unbounded ingestion service needs bounded or durable accounting and incremental metrics rather than keeping all IDs in RAM. Draining Q entries takes O(Q) time; checking all terminal IDs is O(N) expected for hash sets. None of these complexity statements bounds actual process RSS.

### 6.2 Deadline budget example

Suppose an owner has 500 ms overall shutdown budget, already spent 120 ms closing admission, and intends to reserve 100 ms for cleanup. Remaining budget = max(0,500−120)=380 ms; planned drain allowance = max(0,380−100)=280 ms. If drain is unfinished at that point, abort according to contract. If cleanup takes 170 ms after drain exhausts its allowance, total becomes 570 ms: the budget was exceeded. Reserving time does not guarantee actual termination. Use monotonic elapsed time, record phases and decide whether a supervisor must escalate. These numbers are illustrative, not measured performance.

### 6.3 Independent leak checks

Use warm baseline, repeated operations and post-cycle observations at the same ownership boundary. Count owned tasks and inspect stacks before loop teardown. Inspect named thread objects before and after executor shutdown; avoid asserting an unrelated runner has exactly one thread. Compare direct child identities, liveness and exit codes, and close process handles. For a supported Linux environment use `/proc/self/fd` observations at consistent points. The listing may include its own transient FD; equal counts do not prove identity equality. A positive control holding two sockets should increase the count by two and closing them should restore it. File closed flags, socket `fileno()==-1`, and logical stream/client closed flags add independent evidence. A descriptor count cannot detect every native handle, GPU allocation, remote connection, memory leak or resource moved to another process. Windows uses handle metrics rather than Linux procfs; macOS has different tooling. Do not assert portability without verification.

Define `delta_i = after_i - before_i`; for five cycles with counts 8→8 each, all deltas are zero. A simple slope across checkpoints can suggest accumulation: e.g. theoretical 8, 10, 12, 14 gives (14−8)/3 = 2 additional descriptors per cycle. This is an investigation signal, not a proof of causality. A steady count can conceal replacements. Use object identity, descriptor targets in authorized local processes, and a controlled positive leak fixture. Process RSS may remain elevated due to allocator caching even when handles close. Detailed memory allocation/retention profiling belongs to Module 21; do not use GC tuning to paper over missing ownership.

### 6.4 Debugging tools

| Observation | Investigation | Limit |
|---|---|---|
| Shutdown hangs | `asyncio.all_tasks()`, task names, `get_stack()` or `print_stack()` | Pending tasks only; a single stack is not proof of a deadlock |
| Event loop unresponsive | Asyncio debug mode, heartbeat, slow callback threshold | Debug instrumentation changes timing; blocked loop cannot run diagnostics scheduled on itself |
| Unretrieved exception | Loop exception handler, traceback and task ownership | Warning timing depends on references/finalization; retrieve outcomes explicitly |
| Thread blocked | `faulthandler` traceback dump in a disposable process, stop-event status | Native frames/lock ownership not fully visible |
| Child does not exit | `join(timeout)`, `is_alive()`, exitcode, IPC drain state | Do not terminate unrelated children or reuse corrupted IPC |
| Unclosed file/transport | `-X dev`, `-W default::ResourceWarning`, explicit closure flags | Warnings may be delayed or suppressed; absence is not proof |
| Increasing descriptors | Repeated same-boundary `/proc/self/fd` counts where available | Not a cross-platform memory/handle profiler |

Debug mode may identify wrong-thread API usage and slow callbacks. A task that finished with an exception may no longer appear in `all_tasks()`; keep its handle and retrieve its exception/result. A warning raised from a finalizer may appear as an unraisable exception even if warnings are configured as errors; inspect captured warning records and stderr, not just exit code. `gc.collect()` is used only in a deliberately defective diagnostic control below, not as a cleanup protocol. It does not make unclosed resources acceptable. Avoid logging sensitive payloads, credentials, URLs with secrets or unrestricted tracebacks in multi-tenant systems.

## 7. Controlled practical environment

Use a local disposable directory, CPython 3.13, conventional build first, and HTTPX 0.28.1 only for Lab B's mock client. The experiments use synthetic integers, a small temporary file, a local socket pair, a single spawn child and an in-process mock HTTP transport. No remote API, credentials, actual HTTP service, paid usage, TLS or DNS requests are needed. Do not adapt the process escalation branch to arbitrary processes. Do not run these scripts in a notebook or inside a production worker; spawn requires importable files and the task-set assertions assume an isolated event loop.

```bash
python --version
python -m venv .venv
# POSIX activation; Windows uses .venv\Scripts\activate in cmd
source .venv/bin/activate
python -m pip install httpx==0.28.1
python -m pip check
python -c "import sys, sysconfig, httpx; print(sys.version, sysconfig.get_config_var('Py_GIL_DISABLED'), sys._is_gil_enabled(), httpx.__version__)"
```

Install only from an authorized package index in a disposable environment. A version pin is not a complete hash-locked supply-chain policy. The reference run used an already-installed dependency; setup commands are instructions for reproduction. Save each complete Python block to its indicated filename. Use normal Python (not `-O`, which disables assertions). Linux with GNU timeout: compile `python -m py_compile async_shutdown.py resource_shutdown.py test_shutdown.py` then run each script with `timeout -k 2s 20s python -X dev SCRIPT.py` (60s for the suite). Else use a suitable authorized local supervisor or the subprocess harness in Lab C. A killed direct process may leave descendants; use an isolated disposable container/process tree if evaluating hard failure, and inspect before reuse. Maximum 32 jobs, 2 application workers, 4 queued entries, one thread worker, one spawn child, small file and socket pair, five resource cycles per run. No uncontrolled deadlock. Stop on unexpected failures; collect stderr and clean owned resources. Do not raise resource bounds to compensate for a hanging test.

## 8. Lab A — Bounded async shutdown and job accounting

**Difficulty:** intermediate. **Purpose:** reproduce graceful drain, owner cancellation with full queue, worker failure with blocked producer and overall deadline expiry. **Input/output:** count of jobs 0–32, coroutine handler, fresh ledger; recorded accepted/completed/failed/abandoned IDs, peak queue size, owned tasks; propagate failures/cancellation to caller. **Contract:** finite cooperative handlers (no independent self-cancellation, no hidden tasks or external side effects), same event loop, test hook synchronous and nonblocking, count IDs unique, parent owns deadline and cleanup. If a callback violates the contract, isolate and diagnose; do not interpret a successful return as proof of arbitrary callback safety. **Baseline:** one worker, queue two, four jobs; expected counts from §6. **Tools:** asyncio, dataclasses, assertions. **Stop conditions:** two-second event wait in coordinated cases, actual 50 ms deadline case, 20-second external watchdog. No throughput objective; correctness, bounded resource use and termination are the objective.

Save as `async_shutdown.py`.

```python
import asyncio
from dataclasses import dataclass, field

class WorkerFault(RuntimeError):
    pass

@dataclass
class Ledger:
    accepted: set[int] = field(default_factory=set)
    completed: set[int] = field(default_factory=set)
    failed: set[int] = field(default_factory=set)
    abandoned: set[int] = field(default_factory=set)
    owned: list[asyncio.Task] = field(default_factory=list)
    peak: int = 0

    def counts(self):
        return tuple(map(len, (self.accepted, self.completed, self.failed, self.abandoned)))

    def verify(self):
        groups = self.completed, self.failed, self.abandoned
        assert sum(map(len, groups)) == len(self.accepted)
        assert set.union(*groups) == self.accepted
        assert all(t.done() for t in self.owned)

async def run_batch(count, handler, ledger, *, deadline=None,
                    capacity=2, workers=1, before_put=None):
    if type(count) is not int or not 0 <= count <= 32:
        raise ValueError('count must be in 0..32')
    if type(capacity) is not int or not 1 <= capacity <= 4:
        raise ValueError('capacity must be in 1..4')
    if type(workers) is not int or not 1 <= workers <= 2:
        raise ValueError('workers must be in 1..2')
    if ledger.owned or any(ledger.counts()):
        raise ValueError('fresh ledger required')
    queue = asyncio.Queue(maxsize=capacity)

    async def produce():
        for job in range(count):
            if before_put is not None:
                before_put(job)  # synchronous nonblocking test hook
            await queue.put(job)
            ledger.accepted.add(job)  # no await between admission and recording
            ledger.peak = max(ledger.peak, queue.qsize())
        queue.shutdown()  # graceful drain

    async def consume():
        while True:
            try:
                job = await queue.get()
            except asyncio.QueueShutDown:
                return
            try:
                await handler(job)
            except asyncio.CancelledError:
                ledger.abandoned.add(job)
                raise
            except Exception:
                ledger.failed.add(job)
                raise
            else:
                ledger.completed.add(job)
            finally:
                queue.task_done()

    try:
        async with asyncio.timeout_at(deadline):
            async with asyncio.TaskGroup() as group:
                for i in range(workers):
                    ledger.owned.append(group.create_task(consume(), name=f'worker-{i}'))
                ledger.owned.append(group.create_task(produce(), name='producer'))
        await queue.join()
    finally:
        # Only after TaskGroup teardown; no await while draining.
        while True:
            try:
                job = queue.get_nowait()
            except (asyncio.QueueEmpty, asyncio.QueueShutDown):
                break
            ledger.abandoned.add(job)
            queue.task_done()
        queue.shutdown()
        ledger.abandoned.update(ledger.accepted - ledger.completed - ledger.failed)

async def scenario(mode):
    ledger = Ledger()
    started, release, full_attempt, cleaned = (asyncio.Event() for _ in range(4))
    def before_put(job):
        if job == 3:
            full_attempt.set()
    async def handler(job):
        if mode == 'normal':
            return
        started.set()
        try:
            await release.wait()
            if mode == 'failure':
                raise WorkerFault('synthetic failure')
        finally:
            cleaned.set()
    if mode == 'normal':
        await run_batch(4, handler, ledger)
    elif mode == 'deadline':
        try:
            await run_batch(4, handler, ledger, deadline=asyncio.get_running_loop().time()+.05)
        except TimeoutError:
            assert started.is_set() and cleaned.is_set()
        else:
            raise AssertionError('expected deadline expiry')
    else:
        owner = asyncio.create_task(run_batch(4, handler, ledger, before_put=before_put))
        try:
            async with asyncio.timeout(2):
                await started.wait()
                await full_attempt.wait()
                assert ledger.accepted == {0, 1, 2} and ledger.peak == 2
                if mode == 'cancel':
                    owner.cancel()
                    try:
                        await owner
                    except asyncio.CancelledError:
                        pass
                    else:
                        raise AssertionError('cancellation swallowed')
                elif mode == 'failure':
                    release.set()
                    try:
                        await owner
                    except* WorkerFault as group:
                        assert len(group.exceptions) == 1
                    else:
                        raise AssertionError('failure swallowed')
                else:
                    raise ValueError('unknown mode')
                assert cleaned.is_set()
        finally:
            release.set()
            if not owner.done():
                owner.cancel()
            await asyncio.gather(owner, return_exceptions=True)
    ledger.verify()
    assert not (asyncio.all_tasks() - {asyncio.current_task()})
    return ledger.counts(), ledger.peak

async def main():
    for mode in ('normal', 'cancel', 'failure', 'deadline'):
        print(mode, await scenario(mode))

if __name__ == '__main__':
    asyncio.run(main(), debug=True)
```

### Execution walkthrough

`Ledger.verify()` checks union and total lengths; taken together these establish disjointness for sets whose union is A. `run_batch` validates finite integer sizes and requires an unused ledger. The producer puts jobs and records acceptance without another await; it shuts down the queue normally after exhausting input. Consumers get one job, classify its handler outcome, acknowledge it in finally, then wait for more. A normal queue shutdown wakes consumers after the last item. The TaskGroup joins all registered tasks. On failure or cancellation, its teardown occurs before the outer finally drains residual queue entries; no competing consumer can race with that drain in the tested contract. In-flight jobs cancelled by the group are classified abandoned. The fallback set difference records unresolved accepted jobs rather than fabricating success. `await queue.join()` on normal exit observes acknowledgement; abort path drains and acknowledges residuals but relies on explicit outcome and ownership checks rather than claiming a successful queue join.

The fixture uses `started` and `full_attempt` events. With a blocked handler holding job 0, only 1 and 2 fit in the queue. The hook sets the event immediately before job 3's put; the put cannot complete while that handler remains gated. Once the test receives both events it can assert the accepted set and then cancel the owner or release a deliberately failing handler. No timing sleep is used to decide that the queue is full. The timer case uses a real timer and checks invariants, not an exact accepted count guarantee. Under severely overloaded scheduling, even reaching the handler before the short deadline may fail; record and investigate rather than claim the expected sequence occurred.

Run `timeout -k 2s 20s python -X dev async_shutdown.py` on Linux. Predict the ledger tuples before running. Reference observations (tuple order accepted, completed, failed, abandoned; second field peak queue):

```text
normal ((4, 4, 0, 0), 2)
cancel ((3, 0, 0, 3), 2)
failure ((3, 0, 1, 2), 2)
deadline ((3, 0, 0, 3), 2)
```

The deadline tuple is observed, not a guaranteed admission count. In the deterministic cancellation and failure cases, job 3 remains unadmitted. `asyncio.all_tasks()` excludes the current task in these isolated scripts; in a shared service compare owned handles rather than all loop tasks. A failed/cancelled scenario can still be a successful test. The application itself did not complete its work successfully.

**Guided change:** run the normal case with two workers and capacity 1, then use Lab C's independent ID oracle. Draw ownership transitions at each await. **Independent change:** add a distinct, documented expected domain-error outcome that permits other jobs to continue; do not weaken propagation of unexpected errors. Add assertions for exact terminal sets, not just counts. **Debugging:** if the producer blocks after consumer failure, inspect TaskGroup ownership and whether the failure was swallowed. If `task_done` raises, match every `get` with a single acknowledgement. If a callback self-cancels, the baseline contract does not support it; use a separate supervised policy with an overall deadline. If a deadline is exceeded during teardown, distinguish event-loop blocking from cooperative cleanup and capture stack evidence. Submit source, command, expected/actual terminal IDs, error cause, task registry state and retest after an unaided change. Acceptance: normal full ID equivalence, exact controlled fault/cancel counts, deadline propagation, queue peak within capacity, no unfinished owned tasks.

## 9. Lab B — Resource ownership and diagnostic controls

**Difficulty:** intermediate–advanced. **Purpose:** prove local resource release independently of successful computation. **Workload:** one running and one pending executor future; one spawn child; bounded temporary file and socket pair; a mock streaming HTTP response; one stalled task and one intentionally unobserved failure; five repeated resource cycles. **Input/output:** synthetic constants and explicit close/terminal flags; FD observations on Linux; diagnostic messages. **Contract:** no real external network; finite waits; direct child owned by this fixture; no live payload IPC during forced fallback. **Baseline:** count FDs immediately before and after equivalent resource cycles, not between unrelated process initialization phases. **Tools:** stdlib, HTTPX pinned as in §7. **Safety:** execute only in disposable local process with watchdog; warning/failure controls are intentional, explicitly isolated, and finalizers are not normal release mechanisms.

Save as `resource_shutdown.py`.

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor, TimeoutError as FutureTimeout
from contextlib import aclosing
import gc
import multiprocessing as mp
import os
from pathlib import Path
import socket
import tempfile
import threading
import warnings

import httpx


def fd_count():
    path = Path('/proc/self/fd')
    return len(os.listdir(path)) if path.is_dir() else None


def thread_probe():
    before = set(threading.enumerate())
    started, stop = threading.Event(), threading.Event()
    def work():
        started.set()
        if not stop.wait(2):
            raise TimeoutError('stop missing')
        return 42
    with ThreadPoolExecutor(max_workers=1, thread_name_prefix='owned15') as pool:
        running = pool.submit(work)
        try:
            assert started.wait(1)
            queued = pool.submit(lambda: 99)
            assert not running.cancel()
            assert queued.cancel()
            try:
                running.result(timeout=.01)
            except FutureTimeout:
                assert not running.done()
            else:
                raise AssertionError('expected caller timeout')
        finally:
            stop.set()
        assert running.result(timeout=1) == 42
        assert queued.cancelled()
    assert not any(t.name.startswith('owned15') for t in set(threading.enumerate())-before)
    return 'running not cancelled; pending cancelled; owned thread joined'


def child(stop, ready):
    ready.set()
    if not stop.wait(3):
        raise TimeoutError('missing stop signal')


def process_probe():
    ctx = mp.get_context('spawn')
    before = set(mp.active_children())
    stop, ready = ctx.Event(), ctx.Event()
    proc = ctx.Process(target=child, args=(stop, ready), name='owned15-child')
    proc.start()
    try:
        assert ready.wait(4)
        stop.set()
        proc.join(4)
        assert not proc.is_alive() and proc.exitcode == 0
    finally:
        if proc.is_alive():
            proc.terminate()
            proc.join(2)
        if proc.is_alive():
            proc.kill()
            proc.join(2)
        if proc.is_alive():
            raise RuntimeError('owned child survived escalation')
        proc.close()
    assert not (set(mp.active_children())-before)
    return 'spawn child joined and process handle closed'


async def resource_probe():
    before = fd_count()
    events = []
    with tempfile.TemporaryDirectory() as tmp:
        path = Path(tmp) / 'record.txt'
        path.write_text('sample', encoding='utf-8')
        async def records():
            with path.open(encoding='utf-8') as file:
                events.append('open')
                try:
                    yield file, file.read()
                finally:
                    events.append('closing')
        async with aclosing(records()) as stream:
            async for handle, value in stream:
                assert value == 'sample'
                break
        assert handle.closed and events == ['open', 'closing']
    left, right = socket.socketpair()
    writer = None
    try:
        reader, writer = await asyncio.open_connection(sock=left)
        try:
            writer.write(b'x')
            await writer.drain()
            right.setblocking(False)
            assert await asyncio.get_running_loop().sock_recv(right, 1) == b'x'
        finally:
            writer.close()
            await writer.wait_closed()
    finally:
        if writer is None:
            left.close()
        right.close()
    assert left.fileno() == right.fileno() == -1
    after = fd_count()
    if before is not None:
        assert after == before, (before, after)
    return before, after


async def client_probe():
    started, closed = asyncio.Event(), asyncio.Event()
    gate = asyncio.Event()
    class Body(httpx.AsyncByteStream):
        async def __aiter__(self):
            started.set()
            await gate.wait()
            yield b'x'
        async def aclose(self):
            closed.set()
    async def reply(request):
        return httpx.Response(200, stream=Body())
    client = httpx.AsyncClient(transport=httpx.MockTransport(reply), trust_env=False)
    async def consume():
        async with client:
            async with client.stream('GET', 'https://fixture.invalid/data') as response:
                async for _ in response.aiter_raw():
                    pass
    task = asyncio.create_task(consume())
    try:
        await asyncio.wait_for(started.wait(), 1)
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            pass
        else:
            raise AssertionError('cancellation swallowed')
        assert closed.is_set() and client.is_closed
    finally:
        gate.set()
        if not task.done():
            task.cancel()
        await asyncio.gather(task, return_exceptions=True)
        await client.aclose()
    return 'cancelled response stream and client closed (mock transport)'


def fd_negative_control():
    before = fd_count()
    if before is None:
        return None
    left, right = socket.socketpair()
    try:
        assert fd_count() == before + 2
    finally:
        left.close()
        right.close()
    assert fd_count() == before
    return before, before + 2, before


def warning_probe():
    with tempfile.TemporaryDirectory() as tmp:
        path = Path(tmp) / 'warning.txt'
        path.write_text('x', encoding='utf-8')
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter('always', ResourceWarning)
            file = path.open()
            del file
            gc.collect()
        assert any(issubclass(w.category, ResourceWarning) for w in seen)
    return 'ResourceWarning detected; finalizer ran in this interpreter'


async def async_probe():
    loop = asyncio.get_running_loop()
    started, gate = asyncio.Event(), asyncio.Event()
    async def stalled():
        started.set()
        await gate.wait()
    task = asyncio.create_task(stalled(), name='owned15-stalled')
    try:
        await asyncio.wait_for(started.wait(), 1)
        assert task in asyncio.all_tasks() and task.get_stack()
        print('pending task:', task.get_name(), 'stack frames:', len(task.get_stack()))
    finally:
        task.cancel()
        await asyncio.gather(task, return_exceptions=True)
    assert task.cancelled()
    diagnostics = []
    prior = loop.get_exception_handler()
    loop.set_exception_handler(lambda _, context: diagnostics.append(context.get('message')))
    try:
        async def fail():
            raise ValueError('synthetic unobserved failure')
        task = asyncio.create_task(fail())
        await asyncio.wait({task})
        del task
        gc.collect()
        assert any('exception was never retrieved' in m for m in diagnostics if m)
    finally:
        loop.set_exception_handler(prior)
    print('unretrieved exception negative control:', diagnostics)
    print(await client_probe())
    print('descriptor negative control:', fd_negative_control())
    for i in range(5):
        async with asyncio.timeout(2):
            print('resource cycle', i+1, await resource_probe())
    assert not (asyncio.all_tasks()-{asyncio.current_task()})

if __name__ == '__main__':
    print(thread_probe())
    print(process_probe())
    print(warning_probe())
    asyncio.run(async_probe(), debug=True)
```

### Execution walkthrough and evidence

The thread fixture waits for the worker's start event, then submits another call while the only worker is occupied. The running future cannot be cancelled; the queued future can. A short result wait expires while the running worker is still waiting for the stop event. In finally the owner signals it; then `result` confirms 42 and the executor context joins its worker. The named-thread difference is scoped to this pool, not an assertion that all process threads disappeared. A noncooperative thread could still hang the context; the external watchdog contains this disposable program, not the thread itself.

The spawn fixture creates matching-context events, waits for readiness, signals stop and joins with finite waits. It checks exit code and liveness before closing the Process handle. The terminate/kill fallback is reserved for failure and would risk abandoning state; it was not needed in the reference run. Helper processes such as a resource tracker may outlive individual workers. Compare direct child ownership separately from whole-process handle counts.

The resource-cycle fixture creates a small local file in a temporary directory. The generator owns the open file via `with`; early break is enclosed by `aclosing` so `finally` and file closure occur before the assertion. File operations here are tiny, synchronous laboratory operations, not a recommendation to perform arbitrary disk I/O on the event loop. A socket pair transfers one byte, with the asyncio writer owning the left socket after successful creation. `close()` initiates closure and `wait_closed()` awaits it; the peer is explicitly closed as well. Verify `fileno()` and compare descriptors only on supported procfs. `reader` has no separate close method here; its transport is owned through the writer. A writer-creation or repeated-cancellation failure is not fully tested.

The mock client has a custom async byte stream that signals when iteration begins and waits for an event. Cancel its owning task while awaiting the stream. Nested context managers close response then client. `closed` and `client.is_closed` are logical indicators; MockTransport never opens a real HTTP socket. File 19.13 already exercised actual loopback HTTP. Do not infer real connection closure from this mock alone.

The intentionally stalled task is identified by name and nonempty stack before cancellation. A separate intentionally unobserved task exception is allowed to reach the loop's diagnostic handler when its last reference is dropped. Restore the original handler afterward. This is a negative control to demonstrate a failure signal, not production error handling. The warning fixture intentionally omits explicit close once, captures ResourceWarning during CPython finalization, and forces collection solely to expose the diagnostic. The positive descriptor control holds two sockets while counting and closes both in finally. These controls demonstrate sensitivity of the probes to certain defects.

Run `timeout -k 2s 20s python -X dev resource_shutdown.py`. Reference observations:

```text
running not cancelled; pending cancelled; owned thread joined
spawn child joined and process handle closed
ResourceWarning detected; finalizer ran in this interpreter
pending task: owned15-stalled stack frames: 1
unretrieved exception negative control: ['Task exception was never retrieved']
cancelled response stream and client closed (mock transport)
descriptor negative control: (8, 10, 8)
resource cycle 1 (8, 8)
resource cycle 2 (8, 8)
resource cycle 3 (8, 8)
resource cycle 4 (8, 8)
resource cycle 5 (8, 8)
```

The absolute descriptor count can differ on your system; compare deltas and direct closure evidence. If procfs is absent, `fd_count()` returns None and the platform-specific assertion is skipped. Do not replace it with a made-up value. If finalization diagnostics differ, inspect reference lifetime, warning filters and interpreter behaviour; don't introduce a finalizer dependency into actual cleanup. **Guided activity:** trace who owns each handle before, during and after cancellation. **Independent activity:** design a second socket/file fixture with a controlled exception inside its ownership scope, verify closure without calling GC, then add a repeated-cycle test. **Acceptance:** owned executor worker joined, owned child stopped and closed, file and sockets closed, mock stream/client closed before task completion, pending task diagnosed and awaited, five same-boundary observations, two controlled diagnostics, no unexpected warnings. Deliver source, commands, actual observations and limitations. Avoid changing production or unrelated resources.

## 10. Lab C — Automated verification and test integrity

**Difficulty:** intermediate–advanced. **Purpose:** turn lifecycle claims into executable invariants and distinguish cooperative timeout from a hard test watchdog. **Inputs:** scenarios from Labs A/B, 16 normal configurations (0,1,8,32 jobs × 1,2 workers × capacity 1,4), seven invalid-size cases, five resource cycles, four separate script invocations and one intentionally slow child without descendants. **Outputs:** unittest assertions, captured stdout/stderr for disposable child runs, exit codes and timeout exception. **Nonfunctional requirements:** fixed small resources, bounded outer runtime, no flaky scheduling-based sleep for coordination. The watchdog fixture deliberately sleeps to exercise an actual process timeout, not to infer the scheduling state of concurrent workers. **Test runner:** `IsolatedAsyncioTestCase`, `unittest.TestCase`, subprocess. **Baseline:** original implementation first; negative control on a copy only.

Save as `test_shutdown.py` in the same directory.

```python
import asyncio
import subprocess
import sys
import unittest
from pathlib import Path
from async_shutdown import Ledger, run_batch, scenario
from resource_shutdown import (resource_probe, thread_probe, warning_probe,
                               client_probe, fd_negative_control)

class AsyncTests(unittest.IsolatedAsyncioTestCase):
    async def test_normal(self):
        self.assertEqual((await scenario('normal'))[0], (4, 4, 0, 0))
    async def test_cancel_full(self):
        self.assertEqual(await scenario('cancel'), ((3, 0, 0, 3), 2))
    async def test_worker_failure_full(self):
        self.assertEqual(await scenario('failure'), ((3, 0, 1, 2), 2))
    async def test_deadline(self):
        counts, peak = await scenario('deadline')
        self.assertEqual(counts[1:3], (0, 0))
        self.assertEqual(counts[0], counts[3])
        self.assertLessEqual(peak, 2)
    async def test_configurations(self):
        for count in (0, 1, 8, 32):
            for workers in (1, 2):
                for capacity in (1, 4):
                    with self.subTest(count=count, workers=workers, capacity=capacity):
                        ledger, results = Ledger(), []
                        async def handle(job):
                            await asyncio.sleep(0)
                            results.append(job)
                        async with asyncio.timeout(2):
                            await run_batch(count, handle, ledger, workers=workers, capacity=capacity)
                        ledger.verify()
                        self.assertEqual(sorted(results), list(range(count)))
                        self.assertEqual(ledger.counts(), (count, count, 0, 0))
                        self.assertLessEqual(ledger.peak, capacity)
    async def test_invalid(self):
        async def handle(job):
            pass
        for count, kwargs in ((-1, {}), (33, {}), (True, {}), (1, {'workers': 0}),
                              (1, {'workers': 3}), (1, {'capacity': 0}), (1, {'capacity': 5})):
            with self.subTest(count=count, kwargs=kwargs):
                with self.assertRaises(ValueError):
                    await run_batch(count, handle, Ledger(), **kwargs)
    async def test_repeated_resources(self):
        for _ in range(5):
            async with asyncio.timeout(2):
                before, after = await resource_probe()
            if before is not None:
                self.assertEqual(before, after)
    async def test_client_cancel(self):
        self.assertIn("client closed", await client_probe())
    async def asyncTearDown(self):
        self.assertFalse(asyncio.all_tasks()-{asyncio.current_task()})

class SyncTests(unittest.TestCase):
    def test_thread(self):
        self.assertIn('joined', thread_probe())
    def test_warning(self):
        self.assertIn('detected', warning_probe())
    def test_disposable_repeat(self):
        here = Path(__file__).resolve().parent
        for script in ('async_shutdown.py', 'resource_shutdown.py'):
            for i in range(2):
                with self.subTest(script=script, repetition=i):
                    result = subprocess.run([sys.executable, '-X', 'dev', str(here/script)],
                                            capture_output=True, text=True, timeout=15)
                    self.assertEqual(result.returncode, 0, result.stderr)
                    self.assertNotIn('ResourceWarning:', result.stderr)
                    self.assertNotIn('Task was destroyed', result.stderr)
    def test_fd_negative(self):
        counts = fd_negative_control()
        if counts is None:
            self.skipTest("Linux procfs unavailable")
        self.assertEqual(counts[0], counts[2])
        self.assertEqual(counts[1]-counts[0], 2)
    def test_watchdog(self):
        # No descendant processes in this synthetic timeout fixture.
        with self.assertRaises(subprocess.TimeoutExpired):
            subprocess.run([sys.executable, '-c', 'import time; time.sleep(5)'],
                           timeout=.1, capture_output=True)

if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### Running and interpreting tests

Run `timeout -k 2s 60s python -X dev test_shutdown.py`. The reference suite ran 13 test methods successfully. Sixteen normal subtest configurations and seven invalid-input subtests passed. The suite reruns both scripts twice in separate processes with a 15-second subprocess timeout per invocation. On the slow direct-child fixture, `subprocess.run` raised the expected timeout and killed/waited for the direct child; no descendants were created by that fixture. This does not prove arbitrary process-tree cleanup. Async test teardown checks unfinished tasks before the test runner automatically cancels them. The subprocess runs also inspect stderr for unexpected ResourceWarning and destroyed-task diagnostics. Capture actual output and exit code; a test-runner's cleanup can otherwise hide defects. The test runner captures output only for bounded scripts; production logs need their own retention budget.

For test-integrity validation, copy all three files to a separate disposable directory. In only the copy of `async_shutdown.py`, change `ledger.completed.add(job)` to `ledger.abandoned.add(job)`. Run the unchanged normal and configuration tests: `python -X dev -m unittest test_shutdown.AsyncTests.test_normal test_shutdown.AsyncTests.test_configurations`. Expect failure despite the union/count invariant still holding. The reference mutation produced 13 failures (one normal test and twelve nonempty subtests); empty configurations correctly still pass. Restore by deleting the disposable copy or replacing it with the original, then rerun the original suite. Do not change assertions to fit incorrect behaviour. This demonstrates the need for an independent oracle for the actual success categories, not simply accounting consistency.

Test matrix to extend independently:

| Scenario | Synchronization / oracle | Current coverage |
|---|---|---|
| Normal drain including empty and maximum input | Exact IDs and status counts | Tested |
| Cancel while producer blocked | Started and full-attempt events | Tested |
| Unexpected worker failure while producer blocked | Release gate triggers typed failure | Tested |
| Deadline while handler waits | Real timer and cleanup event | Tested |
| Client stream cancellation | Stream-start event, close flags | Mock tested |
| Thread and child shutdown | Readiness, stop signal, terminal checks | Tested |
| Actual direct subprocess timeout | TimeoutExpired | Tested |
| Duplicate external cancellation during cleanup | Two controlled cancel requests | Independent extension |
| Unexpected cleanup failure masking primary error | Controlled finally exception and cause | Independent extension |
| Worker self-cancellation with full queue | Deadline, explicit policy and terminal IDs | Independent extension |
| Real HTTP connection and server shutdown | Loopback server, handler/writer registry | Prior lesson; integrate independently |
| Force termination while writing durable data | Design review only; no destructive fixture | Not executed |

The maximum 32-job workload has actually been tested. The suite checks result equivalence and resource bounds, not optimization or throughput. If a test fails, reproduce the minimal scenario, examine task names/stack, determine which owner has not released a resource, correct the implementation, and rerun unchanged tests plus the failure fixture. **Deliverables:** test output, expected/actual outcomes, independent mutation evidence, environment, observed warnings, evidence that no owned tasks were hidden by teardown. **Acceptance:** all applicable tests pass, mutation fails for the intended reason, original retest passes, any platform skip recorded rather than converted to pass. The learner must write and defend an additional test independently.

## 11. Systematic troubleshooting runbook

Start with the shutdown trigger and ownership graph. Record admission state, outstanding count, recent completion timestamps, current deadline and elapsed phases. Distinguish a stuck producer, a slow worker, an unobserved error, a blocked sink and a hung cleanup. Inspect the following before changing code:

| Symptom | Likely hypothesis | Evidence and corrective decision |
|---|---|---|
| Producer blocked after worker exception | Failure not propagated or queue left open | Inspect group/worker outcome; close admission, cancel producer, account accepted jobs |
| `join()` never returns | Missing acknowledgement or still-active work | Track each retrieved ID and finally; never insert extra task_done to force success |
| `join()` returns but outputs missing | Immediate discard or acknowledgement not equivalent to commit | Check terminal categories and sink acknowledgements |
| Await cancelled yet external action continues | Worker/remote operation not owned by task | Track actual worker or provider operation ID; reconcile side effects |
| Pool exit hangs | Running callable ignores stop | Signal before shutdown, use bounded library waits; isolate noncooperative work |
| Child stopped but resources remain | Handle not closed, helper process, corrupted IPC | Inspect owned identities and exit status; close or recreate affected resources |
| Descriptor delta grows | File/transport retained past scope | Trace acquisition-to-close pairs, test positive control, inspect owned descriptors |
| No pending tasks but error lost | Done task exception never retrieved | Retain handles until observation; explicit ownership and diagnostic handler |
| Slow cleanup exceeds deadline | Cancellation delivery delay or noncooperative operation | Measure phases, reserve cleanup budget, escalate at supervisor boundary |
| Retry storms during shutdown | Admission still open or retry owner detached | Cancel retry schedulers; coordinate end-to-end deadlines and retry caps |

In development, run with `PYTHONASYNCIODEBUG=1` or `-X dev`, and enable `faulthandler` when diagnosing owned test processes. A bounded `faulthandler.dump_traceback_later` may capture stacks before a watchdog kills a fixture; cancel that timer after the investigation. It can expose source paths; restrict logs to authorized contexts. In a running loop, inspect named tasks via `get_stack` without mutating unrelated tasks. Cross-thread interactions use the loop's thread-safe scheduling APIs, not direct arbitrary task manipulation. A stack snapshot is one observation; do not claim it proves a cycle, starvation or livelock without additional evidence. Preserve original exceptions and secondary cleanup failures; attach context safely rather than logging secrets.

Recovery procedure: mark instance unavailable, determine last confirmed durable operation, classify unknown effects, release/recreate resources, validate dependency health, re-admit under a fresh owner, and resume from a checkpoint only if replay is safe. For processes terminated during IPC, assume the channel may be unusable; rebuild instead of trusting previous queue state. Record incident evidence and add a regression test. Restart is not synonymous with recovery: an external effect may survive all local processes.

## 12. Production architecture, applications and trade-offs

| Domain | Example shutdown boundary | Operational decision |
|---|---|---|
| Backend/SWE | Request handlers and reusable connection pool | Withdraw readiness, close admission, drain accepted requests, close client after last use |
| Data engineering | Streaming ingestion and batched sink | Stop source, checkpoint only durably committed offsets, reconcile partial writes |
| Distributed systems | Worker lease and message acknowledgement | Revoke or expire lease, retain deduplication keys, distinguish redelivery from duplicate effects |
| DevOps/SRE | Deployment or process supervisor | Set service drain and supervisor grace budgets separately; observe shutdown failures |
| ML Engineering | Batch preprocessing/inference pool | Finish or abandon bounded shards, persist job status and output manifest |
| MLOps | Evaluation jobs and artifact publication | Publish completed verified artifacts atomically where supported; do not mark incomplete runs successful |
| Generative AI | Concurrent retrieval and streaming generation | Close response stream and client, record remote computation/cost uncertainty |
| Agentic AI | External tool invocation and workflow state | Stop new invocations; reconcile already-issued non-idempotent actions before replay |
| AI infrastructure | Model-serving worker, GPU lease and API quota | Confirm allocator/resource owner releases capacity; local Python task counts do not prove GPU release |

Drain improves completion probability but increases deployment latency and may retain scarce resources. Abort reduces waiting for cooperative tasks but risks abandoned work, expensive duplicate retries and unknown external effects. A process boundary can contain noncooperative CPU work but increases startup, serialization and operational complexity. A shared thread pool is cheaper for many finite blocking operations but does not allow safe arbitrary thread termination. An async TaskGroup is appropriate for cooperative I/O and clear ownership; its guarantees do not extend to detached tasks or external systems. Choose based on actual failure modes, correctness, deadline and resource cost rather than assuming one model is universally superior. Bound rate and token budgets independently of active workers, and keep result retention finite.

A proposed observability contract: counts of admitted/completed/failed/abandoned and unknown remote status; current queue depth; active worker count; shutdown phase duration; cleanup error count; unresolved owned handles; watchdog escalations. Give each job a safe correlation ID, distinguish counter resets after restart, and use cardinality limits. Track tail latency and throughput in a separate representative measurement exercise when relevant; the present tests measure resource counts and correctness, not production latency. For memory, profile with appropriate tools in Module 21 rather than infer bytes from queue entries or FD counts.

## 13. Compatibility and misconceptions

| Feature | Python 3.12 | Python 3.13 | Python 3.14 |
|---|---|---|---|
| TaskGroup, timeout_at | Yes | Yes | Yes |
| Thread/async queue shutdown API | No | Yes | Yes |
| Executor shutdown(cancel_futures=True) | Yes | Yes | Yes |
| Raw process terminate/kill | Yes where supported | Yes where supported | Yes where supported |
| ProcessPoolExecutor terminate_workers/kill_workers | No | No | Yes |
| Linux procfs descriptor count | Platform-dependent | Platform-dependent | Platform-dependent |

Use the 3.13 baseline, explicit spawn, and ordinary non-eager task scheduling. Windows, macOS, free-threaded builds and other versions need separate practical verification. `socketpair` and event-loop socket support depend on environment; do not assume the fixture is universally portable. The baseline relies on same-loop cooperative scheduling, not GIL-based shared-state safety. Native thread counts are not identical to `threading.enumerate()`, and direct multiprocessing children do not encompass arbitrary subprocess descendants. Free-threaded builds change CPU execution possibilities but do not remove ownership, cancellation or synchronization requirements.

Misconceptions to reject: cancellation is a kill signal; a timeout is a hard guarantee; a full queue proves overload at all times; `join` proves success; a closed client flag proves remote computation stopped; daemon threads make teardown safe; process termination rolls back all output; `gc.collect` is an acceptable normal release strategy; zero FD delta proves zero leaks; no pending tasks proves all errors were retrieved. For each, identify what the observation actually measures and what additional evidence is needed. The language and platform APIs are not a substitute for an application-level outcome contract.

## 14. Independent practical exercises

Apply the environment, safety envelope, prerequisites, execution commands, evidence format and resource limits in §§7–10 to all exercises. Do not use a production endpoint, external credentials, unbounded input, arbitrary process termination or permanent deadlocks. Implement in a fresh directory, write tests before code where possible, and use fixed small synthetic workloads. The following specifications deliberately omit final implementations.

### Exercise 1 — Graceful threaded ingestion stop (intermediate)

**Goal:** transfer the lifecycle design to a threaded producer–consumer architecture. Build a function accepting at most 16 integer jobs, queue capacity 2 and two non-daemon workers. Return exact terminal IDs and rejected/unadmitted IDs, propagate unexpected worker errors to an owning coordinator. Use a stop event, queue shutdown (3.13) or explicitly coordinated sentinels, finite put/get waits and finite joins. Use independent readiness and full-queue events rather than sleep to reproduce cancellation/stop and worker failure. **Baseline:** sequential expected square results and one normal threaded run. **Guidance:** sketch admission and acknowledgement boundaries; place queue shutdown under the owner's policy; verify every retrieval acknowledged once. **Hints:** signal before joining; differentiate expected error from fatal worker failure; inspect `is_alive` after timed join. **Cases:** zero input, capacity 1, 16 inputs, invalid count, full queue stop, one injected failure. **Acceptance:** exact output and terminal partitions, no owned live threads, no false success after abort, bounded watchdog. **Evidence:** source, diagram, baseline IDs, normal/failure logs and independent retest. Do not claim a speedup; compare resource counts and semantics.

### Exercise 2 — Deadline-aware asynchronous drain/abort (intermediate–advanced)

**Goal:** implement an owner with explicit admission state and a finite drain budget that escalates to cooperative abort. Use at most 16 integer jobs, two workers and capacity 2. Add a domain-specific expected error that is recorded while siblings continue; unexpected error must abort. Use one absolute deadline with a cleanup reserve. **Interface:** `run(jobs, deadline, policy)` returns terminal status on normal/drain or propagates fatal/cancel with a separately owned diagnostic ledger. **Baseline:** exact sequential IDs; Lab A's event patterns. **Hints:** put accounting in same-loop non-suspending update; close admission first; never wait on queue.join after consumers exit without residual accounting. **Cases:** normal drain, deadline with full queue, worker error, producer error, cancellation while sink waits, self-cancelling handler under explicitly defined policy. **Acceptance:** exact ID partition, peak queue <=2, no unfinished owned tasks, cancellation propagated, no later admission after stop boundary. **Evidence:** event trace, deadline phase observations, independent tests and mutation. If a handler is noncooperative, stop the disposable test and report the limitation; do not claim guaranteed immediate termination.

### Exercise 3 — Resource leak regression harness (advanced foundations)

**Goal:** build a repeatable local fixture using temporary files, async generator and socket pair (or authorized local mock client). Run five cycles with identical work and same-boundary snapshots. Compare explicit handle closed flags, named task registry and optional Linux FD delta; capture warnings with a controlled negative control. **Input:** at most eight short records per cycle; no remote connections. **Output:** table of before/after counts, per-handle terminal states and failure evidence. **Guidance:** first build correct ownership scopes; inject exception after acquisition and cancellation after first yield; validate expected output independently. **Hints:** a bare break leaves a generator potentially suspended; don't rely on finalization for normal cleanup; a positive control must actually hold a resource while measuring. **Acceptance:** correct equivalent results, zero unexpected owned live handles at each checkpoint, positive control detected and cleaned, no unexpected warning in normal path, outer timeout. Record unsupported OS metrics as unavailable. **Deliverables:** raw logs and code, explanation of why the test cannot prove absence of all leaks, independent retest after modifying a close boundary.

### Exercise 4 — AI worker shutdown architecture and recovery (advanced foundations)

**Goal:** design a finite mock LLM retrieval and tool-execution batch, reusing File 19.13's local fixture or mock transport. Max eight jobs, two workers, queue two, no real calls or secrets. Explicitly model a remote operation that can remain active after local cancellation and a durable side-effect status of unknown. **Requirements:** stop new tool invocations, propagate a fatal error, close response/client only after users finish or cancel, record admitted/completed/failed/abandoned/unknown effects, design an idempotency-aware restart. **Baseline:** exact planned mock outcomes. **Guidance:** draw ownership graph and deadline allocation; separate local status from external effects; include a slow sink and a full input queue. **Hints:** do not blindly retry unknown non-idempotent actions; capture safe correlation IDs; handle secondary cleanup failures without losing primary error. **Cases:** all succeed, one missing record, unexpected error, timeout, early cancellation, restart from checkpoint. **Acceptance:** bounded inputs and workers, verifiable local closure and outcome accounting, no duplicate committed mock effect, unknown effects explicitly reconciled, deterministic tests. **Evidence:** architecture, code, test output, resource observations, trade-off explanation and unaided change. This is a preparation exercise, not the integrated project acceptance gate.

## 15. Knowledge assessment, evidence and mastery gate

Answer without consulting generated solutions before reviewing the lessons:

1. What distinguishes shutdown initiation from successful resource release?
2. Why is an accepted job not necessarily a completed job?
3. Why is `join()` insufficient as a business-success oracle?
4. Draw the full-queue cancellation interleaving and compute the four ledger categories.
5. How does a TaskGroup handle a worker exception while its producer waits on put?
6. Why might an independently cancelled worker require a different supervisor policy?
7. Why can a caller timeout leave a worker thread alive?
8. What is the difference between a raw process join, terminate, kill and close?
9. Why is forced process termination unsafe during IPC or external writes?
10. Explain `asyncio.timeout_at` versus a hard subprocess watchdog.
11. Why must async generators and streamed responses have explicit owners?
12. Why can a pending-task count miss unretrieved exceptions?
13. What does a zero FD delta prove, and what does it not prove?
14. How would you distinguish an intended reusable pool from a resource leak?
15. How would you safely recover an agent job whose local task was cancelled but remote side effect is unknown?

### Evidence record

| Field | Learner entry |
|---|---|
| Lesson / exercise / version | |
| Python version, implementation, GIL state, OS, dependencies | |
| Source revision/hash and exact commands | |
| Inputs, limits, deadline and assumptions | |
| Expected accepted/terminal ID sets and outcome | |
| Actual outputs, exit code, exception and cleanup order | |
| Task/thread/process/handle baseline and final observations | |
| Raw test and negative-control results, skips and limitations | |
| Independent change, hypothesis, retest and explanation | |
| Remaining unresolved risks and recovery decision | |

AI-assisted workflow: first draw the state machine and implement a minimal working solution without AI. If using assistance afterward, inspect every generated cancellation boundary and test oracle, compare claims with execution evidence, and challenge the code with a negative control. Never allow an assistant to weaken tests, hide a timeout, invent logs or claim a resource was closed without observation. Do not send credentials, private data, unrestricted logs or production process details to an AI service. Independently change a handler or shutdown policy, predict the outcomes, implement and retest without AI. Defend why the resources are owned, why cancellation propagates and what the tests cannot establish.

Proposed mastery threshold: at least 12/15 conceptual answers correct, with no critical misconception about termination, queue success, remote side effects or leak-test limitations. Complete all three guided labs and at least exercises 1–3 independently; exercise 4 prepares for the capstone. All applicable correctness and cleanup assertions must pass; a negative control must fail as predicted and the original must pass again. Explain any platform skip and repeat in a supported isolated environment where necessary. If an essential requirement cannot be verified, mark mastery pending rather than count it as a pass. This lesson-local threshold is an instructional proposal, not the module's formal completion gate. Record actual learner evidence; reading this file alone is not mastery.

## 16. Summary and curriculum handoff

Shutdown is an ownership protocol rather than a single API call. Stop new work, decide drain or abort, signal/await/join workers, observe errors, close dependencies, reconcile outcomes and verify release. Cooperative cancellation and timeouts request progress toward termination; they do not guarantee immediate release. A hard supervisor boundary may protect the surrounding system but cannot guarantee business correctness. Use deterministic event-controlled tests and repeatable resource probes with independent negative controls. Avoid unsupported global claims from local measurements.

Previous lesson: [19.13 — async HTTP client](13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md). Next scheduled file: `Projects/01-bounded-concurrent-job-runner.md` (17/37, 17/21). It integrates the topic lessons into an engineering project, not another isolated API demonstration. Do not proceed until the relevant readiness and governance requirements are satisfied.
