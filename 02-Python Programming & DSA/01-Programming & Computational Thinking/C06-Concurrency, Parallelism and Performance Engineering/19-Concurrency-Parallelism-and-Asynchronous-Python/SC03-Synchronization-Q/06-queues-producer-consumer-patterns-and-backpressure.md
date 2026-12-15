# Queues, producer–consumer patterns and backpressure

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Subcategory:** `SC03-Synchronization-Queues-and-Backpressure/`  
**Topic:** 19.06 · Scheduled position 08/37 (08/21 within Module 19)  
**Baseline:** CPython 3.13; compatibility notes for 3.14 and earlier versions.  
**Study budget:** 5–7 hours, including independent practice (adjust after readiness check).

## 1. Purpose and learning outcomes

Suppose a document-ingestion service receives 100 documents per second but its parsers can finish only 60. If every new document is accepted into an unlimited in-memory list, the backlog grows by about 40 documents each second during sustained overload. Faster submission does not make the parsers faster. Eventually the application may exhaust memory, accumulate excessive latency or fail to shut down.

This lesson develops the missing control mechanism: a queue connects the component producing work with the components consuming it; backpressure communicates limited downstream capacity to the upstream component. A bounded queue allows the system to absorb short bursts without permitting indefinite backlog growth at that boundary. A reliable design also decides what constitutes admission, how completion is recorded, what happens on error and who owns shutdown.

By the end you should be able to:

- Explain message passing, producer and consumer responsibilities, FIFO ordering and task acknowledgement.
- Select a queue appropriate for threads, processes or (at awareness level) coroutines.
- Trace blocking and nonblocking insertion/removal and handle `Full`, `Empty` and `ShutDown` correctly.
- Explain why capacity is a count of waiting entries, not a limit on total memory, active work or request rate.
- Implement a fixed-size worker group, bounded input queue, finite input and explicit outcome contract.
- Reproduce backpressure with synchronization events rather than scheduler-dependent sleeps.
- Implement sentinel-based termination and reason about graceful versus immediate queue shutdown in Python 3.13+.
- Distinguish accepted, successful, failed, abandoned and rejected jobs; verify cleanup after a consumer failure.
- Quantify illustrative capacity and latency trade-offs and measure actual wall time without claiming CPU speedup.
- Defend a design independently, including when local queues are inappropriate.

This is the final lesson in SC03. It feeds the bounded async design in Files 19.07–11, HTTP clients in 19.13, lifecycle tests in 19.15 and the bounded concurrent job runner project. Work through theory → prediction → code → trace → modification → negative tests → independent design → mastery evidence.

## 2. Prerequisites and readiness check

Review C01 collections, especially FIFO versus stack; C02 Modules 06 and 07 for exception handling, resource ownership and streaming records; C03 mutability and contracts; C05 testing and shutdown. File 19.03 owns thread pools and futures; 19.04 owns pickling and process pools; 19.16 owns start methods; 19.05 owns locks, conditions, events and invariant protection. Computer Fundamentals owns OS scheduling and process isolation. Basic deterministic testing is enough here; do not require the later Module 20 concurrency tests first.

| Question | Readiness answer |
|---|---|
| Why does a normal list of pending tasks require a coordination contract? | Concurrent compound operations can interleave; list access alone does not implement a blocking producer–consumer protocol. |
| Does a lock stop a thread from being scheduled? | No. It coordinates entry to a protected region. |
| What does a worker's future store when the callable raises? | A failure, propagated when its result is observed. |
| Can a parent read a child's ordinary mutated list directly? | No; use an explicit IPC/shared-memory mechanism. |
| Does a timeout kill a running worker? | No; it bounds a specific wait, subject to scheduling and implementation. |
| Why use an event rather than an arbitrary sleep in a test? | An event establishes a causal ordering instead of guessing when a worker will run. |

For each incorrect answer, revisit the owning lesson and write a minimal example before beginning this file. These are self-checks, not evidence that mastery has already been demonstrated.

## 3. Producer–consumer architecture from first principles

### 3.1 Work, message, ownership and admission

A producer discovers or constructs work: a file reader yields a log line, a request handler validates a job, or a coordinator submits an image identifier. A consumer receives work and performs the next stage. A message is the agreed payload transferred between the two. A queue is the intermediate container and coordination boundary. A worker is an execution resource responsible for a job, not a job itself.

A producer and a consumer can make progress at different rates. Without a queue, a caller can invoke a worker function synchronously and wait for the result. With a queue, submission and execution can have separate lifetimes: the producer may continue until it runs out of admission capacity. Acceptance into a local queue does not guarantee successful execution, durability, delivery to another machine or completion by a deadline.

```text
validated input -> producer -- put --> [ bounded input Q ] -- get --> workers W
                     ^                       |                           |
                     |------- space freed ---+                           v
                                                           outcomes / bounded sink
```

For a real pipeline, define the message schema (unique job ID, validated payload or reference, optional deadline), maximum serialized/decoded size, who may mutate each object, and what the result means. Prefer immutable values or ownership transfer: after putting a mutable object on a thread queue, a producer must not modify it unless a separate explicit synchronization contract permits it. A thread queue passes references, not private copies. A process queue normally reconstructs a serialized object in the recipient. Do not confuse shared mutable objects inside threads with process isolation.

### 3.2 FIFO and completion order

First-in, first-out describes the order of retrieval from a FIFO queue, relative to actual successful insertions. It is not necessarily the order producers began calling `put()`, the order worker functions start running after retrieval, the order they finish, or the order results reach a client.

```text
Logical time -> 0      1       2         3        4       5
Producer        put A  put B   put C
Worker 1        get A  [----------- slow A ------------] finish A
Worker 2               get B   finish B  get C   finish C
Retrieval: A, B, C                       Completion: B, C, A
```

The diagram is illustrative, not a measured schedule. If results must be emitted in original input order, attach sequence IDs and reorder at a bounded sink. Reordering can itself create a buffer: if job A is slow and B through Z complete early, preserving order may hold many results in memory. Decide whether ordering really matters. For multiple stages, a dependency such as parse-before-write still holds for each record even when different records overlap.

### 3.3 Why not use a list or one thread per job?

A list can be a useful sequential collection; an uncoordinated pair of `if jobs:` and `jobs.pop(0)` is not a safe waiting protocol. Between the check and the pop another consumer may remove the last element. Busy polling wastes CPU, and `pop(0)` shifts the remaining list elements. A thread per incoming item can create unbounded stacks and scheduling overhead. A queue and fixed worker count address different problems: queued waiting work and executing resources. Neither alone bounds every buffer.

`collections.deque` is efficient for operations at the ends, but a deque by itself is not a replacement for task tracking, capacity waiting and coordinated shutdown. Avoid rebuilding the entire synchronization machinery unless there is a measured requirement and a documented contract.

## 4. Thread-safe queues: API and internal mental model

### 4.1 Choosing a standard-library queue

| Class | Retrieval policy | Capacity / task accounting | Appropriate use |
|---|---|---|---|
| `queue.Queue(maxsize=n)` | FIFO | Positive `n` bounds waiting entries; acknowledgement and join | Default work queue for threads |
| `queue.LifoQueue(maxsize=n)` | Most recent first | Same accounting | Stack-like work; old work can starve |
| `queue.PriorityQueue(maxsize=n)` | Lowest comparable key first | Same accounting | Priority work where starvation policy is explicit |
| `queue.SimpleQueue()` | FIFO | No configured capacity or unfinished-work tracking | Small, independently bounded handoff |

`maxsize <= 0` on the first three means no configured item capacity, not an empty queue and not infinite physical RAM. `SimpleQueue.put()` does not implement bounded admission; its compatibility `block`/`timeout` arguments do not provide such a bound. Queue implementations use synchronization internally, but the general `Queue` family is not a reentrant synchronization abstraction. Do not call back into the same queue while holding its internal mutex, and do not manipulate private implementation attributes.

Priority messages need a stable comparable key. `(priority, sequence, payload)` with unique sequence numbers avoids comparing incomparable payloads on ties and implements an application tie-breaker. With multiple producers, allocate sequence numbers under an explicit owner or lock. A priority queue does not preempt an already running job. A continuous stream of urgent jobs can starve ordinary jobs. LIFO changes the age distribution; use only when recent work really should take precedence. A FIFO queue does not promise fairness among blocked producer or consumer threads.

### 4.2 Public methods and contracts

| API | Successful effect | Failure / limitation |
|---|---|---|
| `put(item)` | Enqueue, waiting for space when bounded and full | May wait indefinitely; `ShutDown` if sealed in 3.13+ |
| `put(item, timeout=seconds)` | Enqueue if space is available before timeout | `queue.Full` on capacity wait expiry; `ShutDown` on shutdown |
| `put_nowait(item)` | Immediate insertion | `Full` if no space; `ShutDown` if sealed |
| `get()` | Remove and return an entry | May wait indefinitely; `ShutDown` under relevant shutdown conditions |
| `get(timeout=seconds)` | Remove within bounded wait | `queue.Empty` on expiry; `ShutDown` when no more entries can be read |
| `get_nowait()` | Immediate removal | `Empty` or `ShutDown` |
| `task_done()` | Account for one retrieved item | Excess acknowledgements raise `ValueError`; no job identity or success validation |
| `join()` | Wait for unfinished-work count to reach zero | No timeout parameter; not a worker join; immediate shutdown can invalidate successful-drain interpretation |
| `qsize()`, `empty()`, `full()` | Observational information | Not a synchronization contract |
| `shutdown(immediate=False)` | Seal admission; allow draining existing entries | Added in Python 3.13; not a thread stop or external side-effect cancellation |

`put(..., block=False)` and `get(block=False)` are the respective nonblocking forms; use the nowait variants for clarity. Timeouts are expressed in seconds and apply to that wait rather than an entire job lifecycle. Validate duration inputs at the application's boundary. Do not retry forever with fresh full timeouts. Use a monotonic deadline and compute remaining budget when several operations share one overall limit.

Do not treat `if not q.full(): q.put(job)` as an atomic admission decision. Another producer could fill the queue in between. Similarly an `empty()` check followed by `get()` can block. Perform the operation directly and handle the specified exception. In a controlled test with all other actors paused, observations can be useful for verifying a known stable state; do not generalize that to live traffic.

### 4.3 What happens internally (conceptual CPython implementation)

The usual synchronized Queue family protects its state with a mutex and coordinates waiting threads through conditions representing not-empty, not-full and unfinished-work completion. Inserting and removing update the container while protected; waiting on a condition temporarily releases the mutex so another thread can change the predicate. After waking, the operation checks the condition again. This is why a producer waiting for space need not spin and a consumer can remove an entry while the producer is waiting. Exact internals and wake order are implementation details; rely on the public API, not undocumented fields or a particular scheduling order.

```text
Producer: acquire -> full? -> wait (release mutex) -> wake/recheck -> put -> notify
Consumer: acquire -> empty? -> wait (release mutex) -> wake/recheck -> get -> notify
```

The queue's internal lock protects its data structure, not arbitrary changes to a retrieved message, a database or an external resource. File 19.05's invariant rules still apply.

## 5. Task accounting and lifecycle

### 5.1 Three different counts

Let Q be maximum queued entries, W the number of workers (each holding at most one item), and U the count of unfinished queue items. Consider `Queue(2)` and one worker:

| Step | Waiting entries | In service | U |
|---|---:|---:|---:|
| Initially | 0 | 0 | 0 |
| Put A, B | 2 | 0 | 2 |
| Worker gets A | 1 | 1 | 2 |
| Put C | 2 | 1 | 3 |
| Worker records A's outcome and calls `task_done()` | 2 | 0 | 2 |

A successful put increases unfinished count; a get frees queue capacity but does not acknowledge completion. Calling `task_done()` once for every successful get decreases the count. Every retrieved sentinel also counts. A worker that never obtained an item must not acknowledge one. Use `try/finally` around processing after successful get so an ordinary error cannot accidentally omit the acknowledgement. Record an outcome before acknowledging whenever the application promises one. If an unexpected failure prevents outcome creation, propagate the error and do not report success just because the accounting reached zero.

`Queue.join()` waits for queue accounting, not for thread death, not for a successful result for every job, and not for durable side effects. A producer may still submit later unless admission has been sealed. A thread or executor join waits for execution ownership to end. For safe finite batches, finish production, arrange terminal signals, observe worker outcomes and join workers, then confirm accounting. In designs where join happens before worker joins, supervise worker health or have an outer bounded test because `join()` itself has no timeout. Never substitute `q.empty()` for either join.

### 5.2 Sentinel protocol (normal termination)

A sentinel is a distinct message meaning there is no more normal work. A finite thread-based FIFO pipeline can enqueue one sentinel per consumer after every producer is finished. Each consumer returns after one sentinel; it does not consume additional sentinels. Start workers before bounded production, or the producer can fill the queue before anyone can make space. Do not send sentinels while other producers may still enqueue work. A private `object()` identity marker is suitable for same-process thread queues; it does not preserve identity after pickling. Use a reserved wire-level value or tagged message for process queues. Avoid accidental collision with valid payloads.

```text
producer ends -> enqueue W terminal messages -> each worker sees one
             -> acknowledge terminal message -> worker returns
             -> observe all worker futures -> confirm queue accounting
```

A sentinel can also block on a full queue. If consumers have failed, attempting unlimited sentinel puts is not a shutdown strategy. Use finite waits, monitor worker health and define an abort path. FIFO ordering matters: the same sentinel protocol cannot simply be copied to a priority or LIFO queue where the marker might overtake ordinary work. With several producers, a coordinator must own the transition to draining.

### 5.3 Python 3.13+ shutdown versus immediate abort

In 3.13 the synchronized `Queue` family gained `shutdown()` and `queue.ShutDown`. The same public behaviour is present in 3.14. Default graceful shutdown rejects further puts, wakes blocked producers with `ShutDown`, preserves already queued work for retrieval, and once drained makes gets fail with `ShutDown`. Consumers still need to acknowledge every item removed. Already running operations are not interrupted. Workers must handle the termination signal and be joined.

`shutdown(immediate=True)` discards queued entries and adjusts unfinished count for those entries. It does not stop operations that already removed an item; such items may still require acknowledgement. Join can return even though queued jobs were never processed. An abort report must not relabel discarded jobs as completed. Do not call `task_done()` for entries removed internally by immediate shutdown. It returns no list of discarded jobs; if the identity of every abandoned job matters, track admission and outcomes outside the queue or use a coordinated drain-and-classify policy.

Python 3.12 and earlier do not provide these shutdown APIs. Use a carefully designed sentinel/stop-event protocol with bounded timed operations, failure supervision and explicit accounting instead. The complete labs below target 3.13+ because their exceptional path uses shutdown. Do not simply delete the abort logic to run on an older interpreter. `asyncio.Queue` has its own similarly named shutdown API and exceptions starting in 3.13; the multiprocessing Queue APIs do not provide this queue shutdown contract.

## 6. Backpressure, capacity planning and measurement

### 6.1 Why sustained overload is a capacity problem

Backpressure means the upstream component is prevented from supplying unlimited work when downstream cannot keep up. Blocking `put` lets a finite producer naturally slow down; timed put gives the caller a finite decision point; nowait admission enables immediate rejection. In a request-serving thread, indefinitely blocking every producer can move the overload into thousands of request threads. Bound upstream request admission too. Backpressure is not identical to dropping work, cancellation, rate limiting or retrying: these are different policies that may work together.

| Policy | Useful when | Risk |
|---|---|---|
| Wait for space | Local batch can slow source safely | Occupies producer resources; may exceed deadline |
| Timed admission | Request has latency budget | Must decide whether rejection is visible and safe to retry |
| Reject immediately | Protect service under overload | Caller needs explicit overload signal; retries may amplify demand |
| Drop/coalesce | Old telemetry or redundant refresh has low value | Data loss; never silently apply to required work |
| Durable handoff | Accepted jobs must survive restart | Separate distributed/storage system and failure contract; outside this lesson |

An overload policy can use a bounded retry with a remaining deadline and safe idempotency contract. Do not create new producer threads to bypass backpressure. In remote services, map rejection to the documented application protocol (for instance an overload response with appropriate retry guidance); do not claim a local queue is a durable broker or provides exactly-once effects.

### 6.2 Worked capacity calculations (illustrative, not measurements)

**Example A — overload.** Assume constant arrival rate λ = 100 jobs/s, aggregate service capacity μ = 60 jobs/s, an initially empty queue and sustained saturation. Ignoring startup and discrete arrivals, backlog increases at λ − μ = 40 jobs/s. A queue of 200 waiting items fills after approximately 200/40 = 5 seconds. At full capacity, the producer must slow, reject or use another explicitly bounded handoff. Over a long steady overload, accepting all 100 jobs/s in memory is impossible without eventual resource exhaustion. Real bursts, variability and idle periods alter the estimate.

**Example B — concurrency and throughput.** Four workers each spend 50 ms per job. Under independent uniform work with no bottleneck elsewhere, a single worker has capacity 1/0.05 = 20 jobs/s and the group approximately 80 jobs/s. If downstream storage permits only 30 writes/s, overall throughput cannot exceed that bottleneck under the assumed one write per job. Increasing W will not resolve it.

**Example C — memory.** With Q=32, W=4, each message retains at most 64 KiB of payload and each worker holds at most one message, the input payload bound under those assumptions is `(32+4) × 64 = 2304 KiB = 2.25 MiB`. Add P producer-held messages, queue object overhead, per-worker allocations, result buffers, serialization copies, native resources, thread stacks and application state. For P=2, payload-only total becomes 2432 KiB = 2.375 MiB. A bound on the input queue alone is not a bound on RSS. Avoid pre-materializing an enormous input list or keeping every output forever. Use bounded records, a streaming source and bounded sink for large pipelines. Lab batches retain at most 64 outcomes intentionally; not a general streaming implementation.

**Example D — latency.** An arriving accepted job may face 20 waiting jobs plus busy workers. At steady idealized service capacity 40 jobs/s, 20 jobs represent about 0.5 s of queued work, in addition to residual in-service time and its own service time. This is not a per-job worst-case bound. Little's Law, `L = λ_eff × T`, relates average number in a stable system to effective arrival/completion rate and average residence time, under a consistent boundary and long-run steady state. If a stable queue has average 10 waiting jobs and 50 admitted jobs/s, mean waiting time is 0.2 s. Do not apply the steady-state formula to an indefinitely growing backlog or confuse queue residence with total latency. A mean hides tail latency.

**Example E — conservation.** After a quiescent finite batch, under a no-duplicate-admission contract, `accepted = succeeded + failed + abandoned` (counts of distinct job IDs). `attempted = accepted + rejected` if every attempted logical job has a terminal admission decision. Count retry attempts separately; a timed-out insertion followed by a successful retry is one admitted job, not both a rejected job and an accepted job. While running, include queued and in-service work plus any other explicitly owned states. Sentinels are protocol messages, excluded from business job counts but included in queue accounting.

### 6.3 What to measure and why

Measure accepted/rejected job counts, completed and failed outcomes, queue wait (from accepted enqueue to start of service), service latency, end-to-end latency, elapsed batch duration, throughput, high-water marks, worker utilization and payload sizes. For an operation put that waits, distinguish submission-attempt time from actual admission; a timestamp taken before a blocking put includes admission delay. Sampling `qsize()` can miss peaks and is not a proof of a bound. For exact controlled observations synchronize actors or instrument a supported admission boundary. Capacity in the public queue API provides a structural invariant; instrumentation measures the workload's actual behavior. Do not assert exact time ordering from print messages.

Wall-clock elapsed duration uses `time.perf_counter()`. Throughput = successful completions / elapsed time when measuring successful work, or terminal outcomes / elapsed time when including failures (name the numerator). Compare equivalent semantics and scope; report repeated samples and median/range. Queue operations in CPython commonly use efficient end operations for FIFO, while a priority heap involves logarithmic insertion/removal in queue size; these are implementation-aware algorithmic intuitions, not latency guarantees. Contention, context switching, serialization and payload processing add costs. Profiling and end-to-end regression methodology are owned by Module 21.

## 7. Select the correct queue boundary

| Property | `queue.Queue` | `multiprocessing.Queue` | `asyncio.Queue` |
|---|---|---|---|
| Actors | Threads in one process | Processes using compatible context | Tasks on one event loop |
| Payload | Python reference | Serialized then reconstructed | Python reference |
| Blocking API | `put`, `get` | `put`, `get` | `await put`, `await get` |
| Timeout | `timeout=` on blocking operations | `timeout=` on blocking operations | External async timeout such as `asyncio.wait_for` |
| Empty / full | `queue.Empty`, `queue.Full` | Same exceptions from `queue` | `asyncio.QueueEmpty`, `asyncio.QueueFull` |
| Work acknowledgement | `task_done`, `join` | Not on ordinary Queue; `JoinableQueue` supports them | `task_done`, `await join` |
| Shutdown | `shutdown`, `ShutDown` in 3.13+ | Close local queue handles; coordinate via protocol | `shutdown`, `QueueShutDown` in 3.13+ |
| Size observations | Approximate under concurrency | Approximate; may be unsupported on some systems | Current size known within loop, but can change across suspension points |

Multiprocessing uses a pipe and synchronization machinery; ordinary Queue starts a feeder thread to transfer buffered messages. A put can return before delivery and an immediately following nonblocking get can still fail. Messages from one sending process preserve their relative order, but multiple sending processes need not produce a global call-order sequence. Send only trusted picklable values, and do not mutate a submitted object while a feeder may still serialize it. Use a small bounded message contract; failures during background serialization are not the same as a successful remote acknowledgement. `close()` releases local queue access and `join_thread()` waits for its feeder after close, not for processing jobs. Avoid joining a producing child before consuming its output: it may be waiting for the pipe to drain. `cancel_join_thread()` can allow exit with lost data, not a normal reliable-delivery optimization. `JoinableQueue` requires one acknowledgement per get, including protocol items; ordinary `multiprocessing.Queue` has no `join()` or `task_done()`. Do not send untrusted pickles. Do not mix context-dependent objects across incompatible process start methods.

An async queue suspends a waiting coroutine rather than blocking the event-loop thread when used properly. Its operations are not thread-safe; do not put from arbitrary external threads directly. An exact size at an instant is not a promise across an `await`; use its actual admission operation. `asyncio.Queue` is not an executor, and limiting its capacity does not limit the total number of tasks created outside it. These concepts are previews; File 19.07 introduces event-loop mechanics and File 19.11 implements bounded async queues and semaphores. Avoid running a blocking `queue.Queue.get()` on the event-loop thread.

## 8. Controlled practice environment and execution instructions

Use your own local disposable directory, no credentials, external network, elevated privileges, production data or paid services. CPython 3.13+ conventional build; no third-party dependencies. Windows/macOS should use an available local Python executable with process spawning support; if spawning is unavailable, run the thread-only labs and record the IPC exercise as pending. Free-threaded compatibility is a separate test matrix, not a claim of successful execution. Use a terminal script (not a notebook cell) for the spawn example.

Save each full Python block in §§9–13 under its indicated name, all in one new workspace. Keep original examples separate from modified versions. On Windows use `py -3.13` if `python` points to another interpreter; on POSIX select the correct executable. Run without `-O` because the teaching assertions are part of the verification. `assert` is not production input validation.

```text
python --version
python -c "import sys, platform; print(sys.executable, platform.platform(), sys.implementation.name); print(sys._is_gil_enabled())"
python -m py_compile queue_basics.py bounded_batch.py pressure_and_abort.py process_queue_demo.py test_queues.py
```

In a local terminal, run each script separately with a disposable-process watchdog. On a system with GNU timeout, for example `timeout -k 2s 35s python queue_basics.py`; change only the script name for each invocation. A portable Python alternative for **thread-only** scripts is `python -c "import subprocess,sys; subprocess.run([sys.executable, 'bounded_batch.py'], check=True, timeout=35)"`. A subprocess timeout may not kill descendants, so use an isolated process-group/container/supervisor for the spawn example and test suite; if unavailable run the spawn example only with its internal finite waits and a controlled environment, and do not launch if you cannot contain a stalled process tree. Do not rely on a global process kill or terminate unrelated Python processes. The test suite creates a bounded child. The watchdog is a last-resort failure boundary, not a demonstration of graceful cleanup.

Limits: 64 small integer jobs per batch, 1–4 worker threads, 1–8 queue slots, at most 0.05 s simulated wait per job, one additional worker child per IPC run, two slots per IPC queue, no repeated automatic retry loops beyond one explicitly shown retry. IPC may create feeder/resource-tracker helpers; the one-child limit refers to application workers. Queue operations have 3–8 s finite waits where relevant. Executor context exit and `Queue.join()`/feeder joins can still block if code breaks its contract; the external watchdog protects the lab. Stop on any unexpected error, retain the trace, release gates if you own them, terminate only the disposable test scope if required, and inspect for owned remaining children before retrying. No intentional indefinite block or overload test on the host.

## 9. Lab A — Queue semantics and shutdown (`queue_basics.py`)

**Difficulty:** beginner. **Purpose:** verify FIFO, LIFO, priority, nowait errors, task accounting, simple queue and both shutdown policies using a single actor before introducing concurrency. **Input:** fixed short strings and integers; capacity 1–3; no external resources. **Output:** three ordered lists and checked exception paths. **Prediction:** what happens on the third put into capacity two? Does immediate shutdown count the two entries as successful processing? Draw the unfinished count before each operation.

```python
from queue import Empty, Full, LifoQueue, PriorityQueue, Queue, ShutDown, SimpleQueue


def raises(kind, action):
    try:
        action()
    except kind:
        return
    raise AssertionError(f'expected {kind.__name__}')


def demo():
    q = Queue(maxsize=2)
    raises(Empty, q.get_nowait)
    q.put_nowait('A')
    q.put_nowait('B')
    raises(Full, lambda: q.put_nowait('C'))
    fifo = [q.get_nowait(), q.get_nowait()]
    for _ in fifo:
        q.task_done()
    q.join()
    raises(ValueError, q.task_done)
    assert fifo == ['A', 'B']

    lifo = LifoQueue(maxsize=2)
    priority = PriorityQueue(maxsize=3)
    for value in ('A', 'B'):
        lifo.put_nowait(value)
    for value in [(2, 0, 'normal'), (1, 1, 'urgent'), (1, 2, 'urgent2')]:
        priority.put_nowait(value)
    lifo_order = [lifo.get_nowait() for _ in range(2)]
    priority_order = [priority.get_nowait()[2] for _ in range(3)]
    for queue, order in ((lifo, lifo_order), (priority, priority_order)):
        for _ in order:
            queue.task_done()
        queue.join()
    assert lifo_order == ['B', 'A']
    assert priority_order == ['urgent', 'urgent2', 'normal']
    simple = SimpleQueue()
    simple.put('message')
    assert simple.get_nowait() == 'message'
    assert not hasattr(simple, 'task_done')

    graceful = Queue(maxsize=1)
    graceful.put_nowait(7)
    graceful.shutdown()
    raises(ShutDown, lambda: graceful.put_nowait(8))
    assert graceful.get_nowait() == 7
    graceful.task_done()
    graceful.join()
    raises(ShutDown, graceful.get_nowait)

    abort = Queue(maxsize=2)
    abort.put_nowait(1)
    abort.put_nowait(2)
    abort.shutdown(immediate=True)
    abort.join()  # No work performed! The queued entries were discarded.
    raises(ShutDown, abort.get_nowait)
    return fifo, lifo_order, priority_order


if __name__ == '__main__':
    print('FIFO, LIFO, priority:', demo())
    print('Graceful drain and immediate discard checked')
```

Walkthrough: `raises` fails if the expected exception is absent; a different exception propagates. The FIFO, LIFO and priority cases retrieve two or three entries, acknowledge precisely that many, then join. The priority tuple includes an ordering tie-breaker. The graceful example seals admission before draining its one entry. In the immediate case no get or actual work occurs, yet join returns; this is the key negative control. SimpleQueue is kept tiny and is not used as an overload buffer.

Expected ordered output (deterministic): `(['A', 'B'], ['B', 'A'], ['urgent', 'urgent2', 'normal'])`. All other checks pass silently; print statements are not the only test. Independently change capacity to one, adapt the accepted inputs, and predict which insertion raises `Full`. Add a negative test for attempting one extra acknowledgement. Do not try missing `task_done()` followed by an unguarded join. Acceptance: every successful put in the normal cases is accounted for once, rejected puts do not increment the application acceptance count, and immediate discard is not reported as processing.

## 10. Lab B — Finite bounded threaded job runner (`bounded_batch.py`)

**Difficulty:** intermediate. **Purpose:** coordinate one producer with fixed consumers and a bounded FIFO queue. Use thread executor futures to observe worker-level failures, not one future per job. **Workload:** independent integer squares with optional simulated waiting. **Contracts:** job IDs `0..n-1`; each accepted normal-run job yields exactly one sorted `(job_id, status, payload)` record. Domain rejection is recorded as `failed`; unexpected worker/coordinator failure raises, and the batch is not represented as a successful return. `operation` is a trusted finite teaching callable, not a plugin accepting arbitrary external code. The normal producer admits every job or aborts, then sends one private sentinel per worker. Per-worker result buffers are finite because the entire batch is capped. **Non-functional constraints:** capacity ≤8, workers ≤4, batch ≤64, no external I/O. The queue capacity is independent of worker count.

```python
from concurrent.futures import ThreadPoolExecutor
from queue import Queue, ShutDown
from time import perf_counter, sleep
from statistics import median

STOP = object()


class RejectedJob(Exception):
    pass


def transform(job, fail_id=None, delay=0.0):
    sleep(delay)  # Synthetic waiting, not real network I/O.
    if job == fail_id:
        raise RejectedJob('synthetic bad record')
    return job * job


def run_batch(n, workers=2, capacity=2, fail_id=None, delay=0.0,
              operation=transform):
    # Fixed, small teaching input domain and finite callable contract.
    if type(n) is not int or not 0 <= n <= 64:
        raise ValueError('n must be an integer in 0..64')
    if type(workers) is not int or not 1 <= workers <= 4:
        raise ValueError('workers must be in 1..4')
    if type(capacity) is not int or not 1 <= capacity <= 8:
        raise ValueError('capacity must be in 1..8')
    if fail_id is not None and (type(fail_id) is not int or not 0 <= fail_id < n):
        raise ValueError('fail_id must identify an existing job')
    if type(delay) not in (int, float) or not 0 <= delay <= 0.05:
        raise ValueError('delay must be in 0..0.05 seconds')
    q = Queue(maxsize=capacity)

    def consumer():
        results = []  # One owner; returned through its future.
        while True:
            try:
                job = q.get(timeout=3)
            except ShutDown:
                return results  # Only used by abort path here.
            try:
                if job is STOP:
                    return results
                try:
                    results.append((job, 'ok', operation(job, fail_id, delay)))
                except RejectedJob as exc:
                    results.append((job, 'failed', str(exc)))
            except BaseException:
                q.shutdown()  # wake producer on fatal failure
                raise
            finally:
                q.task_done()  # includes STOP and unexpected exceptions

    # Queue operations and worker collection are finite under the lab contract.
    # A stuck arbitrary operation is outside that contract; outer watchdog needed.
    with ThreadPoolExecutor(max_workers=workers, thread_name_prefix='queue-lab') as pool:
        futures = []
        try:
            for _ in range(workers):
                futures.append(pool.submit(consumer))
            for job in range(n):
                q.put(job, timeout=3)
            for _ in range(workers):
                q.put(STOP, timeout=3)
            # Observe worker errors before relying on unfinished accounting.
            results = sorted(row for f in futures for row in f.result(timeout=5))
            q.join()  # all workers have returned on normal path
        except BaseException as primary:
            q.shutdown(immediate=True)
            # Observe secondary errors, without hiding the coordinator error.
            for f in futures:
                try:
                    f.result(timeout=5)
                except BaseException as secondary:
                    if secondary is not primary:
                        primary.add_note(f"worker during abort: {secondary!r}")
            # Context exit waits for running workers. No successful report on abort.
            raise
    if [row[0] for row in results] != list(range(n)):
        raise RuntimeError('incomplete or duplicate outcomes')
    return results


def benchmark():
    n, delay = 8, 0.02
    baseline = [(i, 'ok', i*i) for i in range(n)]
    samples = {'sequential': [], 'threaded': []}
    for rep in range(5):
        for mode in (('sequential', 'threaded') if rep % 2 == 0
                     else ('threaded', 'sequential')):
            start = perf_counter()
            if mode == 'sequential':
                result = [(i, 'ok', transform(i, delay=delay)) for i in range(n)]
            else:
                result = run_batch(n, workers=2, capacity=2, delay=delay)
            samples[mode].append((perf_counter() - start) * 1000)
            assert result == baseline
    for mode, values in samples.items():
        print(mode, 'ms:', [round(v, 3) for v in values],
              'median:', round(median(values), 3))


if __name__ == '__main__':
    print('normal:', run_batch(6))
    print('recoverable:', run_batch(6, fail_id=2))
    benchmark()
```

### 10.1 Trace the normal path

For `run_batch(6, workers=2, capacity=2)`:

1. Validation happens before workers start. The coordinator constructs one FIFO queue and a finite pool.
2. Two consumer futures start; their loops wait for work. The coordinator puts only six integer jobs, with a timeout if the queue is full.
3. Each worker removes one entry and processes it independently. Its results list belongs to that worker alone; the shared queue is the transfer boundary.
4. Each retrieved entry is acknowledged in `finally`. A `RejectedJob` is a per-job outcome, not a fatal worker failure. Other exceptions trigger graceful admission closure and propagate to the future; coordinator abort clears remaining queued entries, observes secondary worker failures in exception notes, and does not claim successful drain.
5. On normal production finish, the coordinator enqueues two sentinel messages, one for each worker. Both workers return their local outcomes. The coordinator retrieves futures, sorts by job ID (not completion order), confirms accounting and exits the pool scope.
6. Validate the exact set of returned IDs. A queue alone cannot validate duplicate IDs. For a larger system, use streaming results and a bounded downstream buffer instead of accumulating all rows; a blocked result sink can itself create a pipeline deadlock.

```text
normal FIFO:  job0 job1 ... job5 STOP STOP
worker 1:     gets job(s) -> records outcome -> acknowledges -> gets STOP -> acknowledges -> returns
worker 2:     same contract
coordinator: observes both futures -> verifies ID set and accounting
```

The executor is used for a fixed group of long-lived consumers. Its submission queue is not being used as the work buffer: only W consumer futures are submitted. `task_done` is not a promise of success. In the abort branch, some active jobs may finish before stopping; no complete batch report is returned. The separately controlled experiment in Lab C shows a precise abandonment report. Real applications need a persistent acceptance/outcome contract if loss is unacceptable.

### 10.2 Failure and test design

An expected domain rejection at job 2 produces `(2, 'failed', 'synthetic bad record')`; other five jobs succeed. An unexpected operation exception may race with the producer's next put, so the top-level exception can be `ShutDown` rather than the original worker exception; the original diagnosis is preserved through future retrieval and notes. Treat that run as failed. No general guarantee of immediate cancellation exists. The finite operation and external watchdog are essential assumptions. The consumer's finite empty wait is reasonable for this bounded rapid producer, not a general idle-worker policy. For real sporadic producers, use explicit idle/liveness semantics and a separate stop signal instead of treating idle time as fatal.

### 10.3 Comparative duration experiment

The benchmark compares eight successful squares, each with 20 ms synthetic waiting, sequentially versus two threads with capacity two. Predict about 160 ms sequential and 80 ms ideal threaded duration, excluding overhead. Five paired, alternating-order observations include validation, executor creation, queue operations, collection, shutdown and sorting in the threaded mode; sequential performs the same transform and creates the same output rows but needs no pool, queue, or extra validation. Thus the measurement represents two complete teaching batch workflows with slightly different bookkeeping, not pure queue-operation overhead. No network or CPU speedup claim.

Actual observed specimen (CPython 3.13.5 conventional, Linux x86-64, 5 visible logical CPUs, cgroup CPU quota four equivalents, memory limit 4 GiB; values rounded to ms):

| Mode | Samples (ms) | Median (ms) |
|---|---|---:|
| Sequential | 160.931, 160.962, 160.837, 160.829, 160.970 | 160.931 |
| Bounded threaded | 81.307, 81.309, 81.341, 83.174, 81.412 | 81.341 |

The ratio `160.931 / 81.341 ≈ 1.98×`; throughput estimates using eight jobs / median seconds are about 49.7 and 98.4 jobs/s. The reduction is roughly 49.5%. These observations are specific to this synthetic workload and environment, not a capacity guarantee or evidence that queue bounds themselves cause speedup. Five repetitions do not justify tail-percentile estimates. Record your actual values separately and explain differences. Measure latency and memory separately if needed in the later profiling module.

Independent extension: hold W at two and vary Q=1,2,4 with the same eight jobs and five runs per condition. Predict, verify results first, then compare full batch times and queue/admission wait using an explicit timestamp contract. Do not change both Q and W in one comparison. Report inconclusive differences if variation overlaps. Acceptance: each output ID present exactly once, the chosen capacity is positive, no extra thread per job, unexpected failure visible, all owned worker futures observed. Explain why the smallest adequate capacity may be preferred even if a larger buffer improves burst absorption.

## 11. Lab C — Deterministic backpressure and consumer failure (`pressure_and_abort.py`)

**Difficulty:** intermediate to advanced foundations. **Purpose:** verify backpressure and demonstrate an auditable abort policy when a downstream worker fails. **Input:** four logical integer job IDs; one consumer, one producer, queue capacity two. **Safety:** two executor threads, event gates and finite waits. Do not remove the event deadlines. Expected outcomes are independent of uncontrolled scheduling; timed duration is diagnostic only.

```python
from concurrent.futures import ThreadPoolExecutor
from queue import Empty, Full, Queue, ShutDown
from threading import Event
from time import perf_counter


def wait(event):
    if not event.wait(3):
        raise TimeoutError('event was not signalled')


def backpressure():
    q = Queue(maxsize=2)
    paused, release = Event(), Event()
    timed_out = Event()

    def consumer():
        item = q.get(timeout=3)
        try:
            paused.set()
            wait(release)
        finally:
            q.task_done()
        items = [item]
        for _ in range(3):
            item = q.get(timeout=3)
            try:
                items.append(item)
            finally:
                q.task_done()
        return items

    def producer():
        start = perf_counter()
        try:
            q.put(3, timeout=0.05)
        except Full:
            waited_ms = (perf_counter() - start) * 1000
            timed_out.set()
        else:
            raise AssertionError('queue unexpectedly had space')
        q.put(3, timeout=3)  # retry once; consumer will be released
        return waited_ms

    with ThreadPoolExecutor(max_workers=2) as pool:
        q.put_nowait(0)
        c = pool.submit(consumer)
        try:
            wait(paused)
            q.put_nowait(1)
            q.put_nowait(2)
            # No other actor can remove from the queue until release is set.
            assert q.qsize() == 2
            p = pool.submit(producer)
            wait(timed_out)
            release.set()
            elapsed = p.result(timeout=4)
            items = c.result(timeout=4)
            q.join()
        finally:
            release.set()
            q.shutdown(immediate=True)
    assert items == [0, 1, 2, 3]
    return items, elapsed


def abort_on_consumer_failure():
    q = Queue(maxsize=2)
    started, release_failure, full_seen = Event(), Event(), Event()

    def consumer():
        job = q.get(timeout=3)
        try:
            started.set()
            wait(release_failure)
            raise RuntimeError(f'worker failed on job {job}')
        except BaseException:
            q.shutdown()  # seal admission, preserve queued jobs for accounting
            raise
        finally:
            q.task_done()

    def producer():
        try:
            q.put(3, timeout=0.05)
        except Full:
            full_seen.set()
        else:
            raise AssertionError('queue unexpectedly had space')
        try:
            q.put(3, timeout=3)
        except ShutDown:
            return 3  # explicitly not accepted
        raise AssertionError('post-failure admission succeeded')

    with ThreadPoolExecutor(max_workers=2) as pool:
        q.put_nowait(0)
        c = pool.submit(consumer)
        try:
            wait(started)
            q.put_nowait(1)
            q.put_nowait(2)
            p = pool.submit(producer)
            wait(full_seen)
            release_failure.set()
            try:
                c.result(timeout=4)
            except RuntimeError as exc:
                assert str(exc) == 'worker failed on job 0'
            else:
                raise AssertionError('worker error was lost')
            rejected = p.result(timeout=4)
            abandoned = []
            while True:
                try:
                    job = q.get_nowait()
                except ShutDown:
                    break
                else:
                    abandoned.append(job)
                    q.task_done()
            q.join()
        finally:
            release_failure.set()
            q.shutdown(immediate=True)
    report = {'accepted': [0, 1, 2], 'completed': [], 'failed': [0],
              'abandoned': abandoned, 'rejected': [rejected]}
    assert report['abandoned'] == [1, 2] and rejected == 3
    return report


if __name__ == '__main__':
    print('backpressure (items, timed-out put ms):', backpressure())
    print('abort:', abort_on_consumer_failure())
```

### 11.1 Why this proves backpressure

The consumer first retrieves job 0 and acknowledges readiness, then waits on `release`. Main fills the queue with jobs 1 and 2. While paused, the consumer cannot remove another job, so the first `put(3, timeout=0.05)` must raise `Full`. Only after that exception is observed does main release the consumer. The second insertion is bounded and eventually succeeds if the worker drains as intended. The exact instant the retry starts is not assumed; it may already be waiting or execute after capacity becomes available. We prove the first full-queue wait and later admission, not the exact scheduling of the second put.

```text
consumer holds 0, gate closed | queue [1, 2] | producer tries 3 -> Full
coordinator observes Full -> opens gate -> consumer removes entries
producer retry accepts 3 -> all four processed -> join and stop
```

Observed specimen: `([0, 1, 2, 3], 50.148... ms)`; the elapsed value varies with scheduling. The test does not use a brittle exact-duration threshold. The qsize check is valid here only because the consumer is gated and no other producer has yet started. A real system should not depend on such a check for admission.

### 11.2 Failure, sealing and abandoned-work accounting

In the second experiment the consumer holds job 0, the queue is full with 1 and 2, and the producer has observed a timed-out insertion of 3. The main thread permits the injected `RuntimeError`. The failing consumer seals admission using graceful shutdown, acknowledges the failed item and propagates the failure. Whether the retry is already waiting or starts after sealing, it cannot admit job 3. Main observes both futures, takes exclusive ownership of the remaining two entries, records them as abandoned and acknowledges them. No ordinary processing of 1 and 2 occurs. The graceful queue mechanism is used here for **abort with explicit accounting**, not a business-success drain. Final immediate shutdown in `finally` is a cleanup fallback; success of the accounting contract is checked before reporting.

| State | Actual IDs | Count |
|---|---|---:|
| Accepted | 0, 1, 2 | 3 |
| Completed | none | 0 |
| Failed | 0 | 1 |
| Abandoned | 1, 2 | 2 |
| Rejected before admission | 3 | 1 |

Accepted = 0 + 1 + 2 = 3, attempted = 3 + 1 = 4. `join()` returns after explicit acknowledgement, but no job succeeded. This separates processing results from queue accounting. The demonstration uses one consumer and a fixed coordinator-known job set; in a general multi-producer system implement synchronized acceptance IDs, ownership transitions and an output ledger, accounting for an item completing before the producer records acceptance. Do not infer the abandoned job identities from a qsize snapshot. For a worker crash in a different process, in-memory accounting might be lost; use a stronger design when durability is required.

Independent modification: change to Q=1 with three logical jobs, adapt the setup, expected IDs and gate release protocol; run normal and abort paths. Add a test for a closed empty queue rejecting gets and a test for new puts after shutdown. Maintain exactly one acknowledgement for every retrieved message. Acceptance: show that removing the queue bound breaks the full-queue negative control, then restore it; explain why the test intentionally fails when no backpressure exists. Do not create a memory-exhaustion workload.

## 12. Lab D — Cross-process queue handoff (`process_queue_demo.py`)

**Difficulty:** intermediate. **Purpose:** distinguish serialized IPC from thread message passing. **Input:** integer 7 and reserved sentinel `None`; one child process, two bounded queues of capacity 2, explicit `spawn`, top-level worker and main guard. **Output:** tuple `(7, 49)` from the result queue. **Prerequisite:** Files 19.04 and 19.16. Do not copy this into a notebook cell. Spawn is explicitly selected, so platform-specific default changes are irrelevant to the example.

```python
import multiprocessing as mp
from queue import Empty


def child(inbox, outbox):
    # Trusted, bounded integer payload. None is a wire-level sentinel.
    while True:
        job = inbox.get(timeout=4)
        if job is None:
            return
        outbox.put((job, job * job), timeout=4)


def round_trip():
    ctx = mp.get_context('spawn')
    inbox, outbox = ctx.Queue(2), ctx.Queue(2)
    p = ctx.Process(target=child, args=(inbox, outbox))
    started = False
    normal = False
    try:
        p.start()
        started = True
        inbox.put(7, timeout=4)
        inbox.put(None, timeout=4)
        result = outbox.get(timeout=8)  # drain before joining sender
        p.join(timeout=5)
        if p.is_alive() or p.exitcode != 0:
            raise RuntimeError('child did not exit successfully')
        assert result == (7, 49)
        normal = True
        return result
    finally:
        if started and p.is_alive():
            # Disposable failure path only: abandon queues, do not reuse them.
            p.terminate()
            p.join(timeout=2)
            if p.is_alive():
                p.kill()
                p.join(timeout=2)
        for q in (inbox, outbox):
            if not normal:
                q.cancel_join_thread()  # accept possible message loss on abort
            q.close()
            if normal:
                q.join_thread()
        if not started or not p.is_alive():
            p.close()


if __name__ == '__main__':
    print('process queue result:', round_trip())
```

The parent produces the integer and terminal marker. The child reads the integer, computes a result, transfers it through a separate queue and exits after the marker. The parent drains the output before joining the producing child; it checks exit status, closes its queue handles and waits for locally owned feeders on the normal path. In an exceptional path the lab discards the IPC channel and uses bounded process escalation only for its own child. Forced termination may corrupt a queue or abandon data; do not reuse it or interpret exit as a successful drain. `cancel_join_thread()` on abort allows possible message loss and is not normal delivery verification. If escalation fails or a child/feeder remains, stop the isolated process group rather than touching unrelated processes. This is a local, trusted handoff; no external pickle source, persistence or network transport.

Expected and observed output: `process queue result: (7, 49)`. Independently extend to two small integers (keep queue capacity at two and drain both outputs before join, so result buffers cannot block progress); reserve a wire-level sentinel, keep main guard, test expected results. For a true multi-process producer pipeline, select `JoinableQueue` if acknowledgement tracking is needed, distinguish its join from feeder join and child join, and design error transport explicitly. That additional implementation is learner work, not a verified result of this script.

## 13. Lab E — Verification suite (`test_queues.py`)

**Difficulty:** intermediate. **Purpose:** make expected behaviour executable rather than rely on reading sample output. **Input:** deterministic fixed small fixtures and invalid arguments; **output:** unittest report. **Tools:** same workspace and CPython 3.13+. Run under the isolated watchdog described in §8, since the suite invokes both threads and one spawned child sequentially. The suite should finish well below the watchdog on a compatible environment; slow or restricted platforms may require an explicitly justified larger outer budget rather than removing all bounds.

```python
import threading
import unittest
from queue import Empty, Full, Queue, ShutDown
from queue_basics import demo, raises
from bounded_batch import run_batch
from pressure_and_abort import backpressure, abort_on_consumer_failure
from process_queue_demo import round_trip


class QueueTests(unittest.TestCase):
    def test_basics(self):
        self.assertEqual(demo(), (['A','B'], ['B','A'], ['urgent','urgent2','normal']))

    def test_empty_timeout(self):
        raises(Empty, lambda: Queue(1).get(timeout=0.01))

    def test_full_timeout(self):
        q = Queue(1)
        q.put_nowait(1)
        raises(Full, lambda: q.put(2, timeout=0.01))
        self.assertEqual(q.get_nowait(), 1)
        q.task_done()
        q.join()

    def test_boundaries_and_order(self):
        for n in (0, 1, 8):
            for w in (1, 2, 4):
                for cap in (1, 2):
                    with self.subTest(n=n, workers=w, cap=cap):
                        self.assertEqual(run_batch(n, w, cap),
                                         [(i,'ok',i*i) for i in range(n)])

    def test_recoverable_failure(self):
        rows = run_batch(5, fail_id=1)
        self.assertEqual(rows[1], (1,'failed','synthetic bad record'))
        self.assertEqual(rows[2], (2,'ok',4))
        self.assertEqual(len(rows), 5)

    def test_unexpected_failure(self):
        def unexpected(*args):
            raise LookupError('unexpected')
        # Primary failure can be the worker exception or closed admission.
        for n, cap in ((1, 2), (8, 1)):
            with self.subTest(n=n, cap=cap):
                with self.assertRaises((LookupError, ShutDown)) as caught:
                    run_batch(n, workers=1, capacity=cap, operation=unexpected)
                exc = caught.exception
                diagnostics = str(exc) + repr(getattr(exc, '__notes__', []))
                self.assertIn('unexpected', diagnostics)

    def test_invalid_inputs(self):
        for args in [(-1,), (65,), (True,), (2,0), (2,5), (2,2,0),
                     (2,2,9), (2,2,1,2), (2,2,1,True), (2,2,1,None,float('nan'))]:
            with self.subTest(args=args):
                with self.assertRaises(ValueError):
                    run_batch(*args)

    def test_backpressure(self):
        items, elapsed = backpressure()
        self.assertEqual(items, [0,1,2,3])
        self.assertGreaterEqual(elapsed, 0)  # no scheduler-dependent speed gate

    def test_abort_accounting(self):
        r = abort_on_consumer_failure()
        self.assertEqual(r['accepted'], r['completed'] + r['failed'] + r['abandoned'])
        self.assertEqual(r['rejected'], [3])

    def test_shutdown_with_inflight(self):
        q = Queue(2)
        q.put_nowait(1)
        q.put_nowait(2)
        self.assertEqual(q.get_nowait(), 1)
        q.shutdown(immediate=True)
        raises(ShutDown, q.get_nowait)
        q.task_done()  # acknowledge the item already removed, not discarded item
        q.join()
        raises(ValueError, q.task_done)

    def test_owned_thread_cleanup(self):
        run_batch(8)
        self.assertFalse(any(t.name.startswith('queue-lab') for t in threading.enumerate()))

    def test_process_queue(self):
        self.assertEqual(round_trip(), (7,49))


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

The 12 methods include 18 normal boundary/worker/capacity subcases, ten invalid-input subcases and two unexpected-failure configurations. The negative controls distinguish `Full`, `Empty`, `ShutDown` and over-acknowledgement. Check the normal exact ID order, a recoverable failure, secondary error preservation, backpressure, abort conservation, immediate shutdown with an in-service item, owned thread termination and a process round trip. The in-service test acknowledges an already removed item after immediate discard; it does not establish timing or behaviour of concurrent join waiters. The test checks only named Python worker threads, not every OS thread or descriptor. A passing test does not prove correctness for all schedules, interpreter builds, platforms or arbitrary plugins. The expected outcome is all 12 methods passing; record actual output. Do not delete tests or change expected outcomes merely to obtain a pass.

For mutation testing without AI: in a disposable copy remove the input-capacity bound from Lab C. The Full negative control should fail in the bounded outer scope. Restore the original and rerun. Change priority tuple order and predict the test failure. Remove failure note preservation in Lab B and reason about the schedules in which diagnostics would be lost; add a deterministic test if needed rather than expecting every randomized run to fail. Retain original tests and write independent holdout tests of your own. Do not execute a deliberately indefinite join on your main interpreter.

## 14. Production engineering, debugging and architectural judgment

### 14.1 Ownership and overload design

Define admission at the moment the queue accepts a validated job. A service returning success before durable admission needs to tell its callers what that success means. In the local lesson, accepting is not durability. A real job system may need idempotent effects, retry policy, persistent records, crash recovery and distributed coordination; these are separate concerns taught in production/back-end/data disciplines. A thread queue offers no crash-surviving message store, distributed lease or exactly-once guarantee. Even acknowledgement can happen after an external effect but before its durable record, leading to ambiguity after a crash. Handle that with an explicit persistence/idempotency protocol where required.

Set resource budgets across all stages, not just the input queue. Limit worker count, message bytes, producer-held records, output backlog, per-job allocations, retry count, connection limits and in-flight requests separately. A queue that holds 20 entries with two consumers may permit 22 accepted unfinished jobs at that stage, plus upstream reservations and downstream buffered results. A semaphore limits a region's concurrent entrants, not how many requests or messages are queued. A rate limit controls actions per time interval, not simultaneous operations. Downstream services have their own capacity; forcing more jobs through them may increase errors and tail latency. Enforce end-to-end deadlines across admission and execution where possible; timeout is not a hard stop of an in-flight side effect.

Avoid cycles in bounded pipelines. If producer A is blocked inserting into B's full queue and B is blocked inserting into A's full result queue while A must consume the results, all can stall. Establish an independent result consumer, bounded output, correct resource acquisition order, and a failure policy that wakes blocked actors. Never hold an application lock needed by consumers while waiting on `put()` or a queue join. Separate failure signals from data paths that might be full. Keep status tracking synchronized and message payloads immutable or explicitly owned. Log IDs and categories rather than sensitive document contents, secrets or raw model prompts.

### 14.2 Systematic troubleshooting runbook

| Symptom | Hypothesis and diagnostic | Correction |
|---|---|---|
| Producer appears stuck | Queue full, consumer failed or slow; inspect worker futures, queue wait, deadline, downstream | Fix consumer bottleneck; bound put wait and reject/abort deliberately |
| Consumer idle while input exists | Wrong queue, producer not admitted yet, bad ordering or terminated producer | Trace actual puts/gets and ownership; do not rely on size check alone |
| Queue empty but join never returns | In-flight items or missing acknowledgement | Match every successful get to exactly one acknowledgement; inspect in-flight worker stacks |
| `ValueError` from task_done | Excess acknowledgement | Only acknowledge after successful get, once; include sentinel; don't acknowledge discarded entries |
| Join returns but results missing | Failures acknowledged or immediate shutdown discarded jobs | Validate outcome IDs, abandoned counts and success policy separately |
| Worker threads remain alive | Missing terminal signal, blocked result sink, stuck callable | Stop admission, signal every worker, observe futures, join owned workers, investigate externally contained stall |
| `ShutDown` raised on put | Admission was sealed (may be failure-triggered) | Reject or propagate according to policy; inspect original worker exceptions |
| Long output tails | Slow head-of-line job, priority starvation or unbounded retry | Measure per-job waiting/service, reconsider ordering and fairness policy |
| IPC process won't exit | Feeder blocked writing to undrained pipe | Drain results before child join; avoid large payloads and forced reuse of damaged queue |
| Memory continues growing despite small Q | Input materialization, outputs, payload size or other buffers | Trace ownership and measure memory with Module 21 tools; bound each stage |

Use File 19.05's controlled stack diagnostics for an owned disposable stalled thread. Do not interpret a waiting stack alone as proof of deadlock. A process timeout or queue timeout does not guarantee immediate release of handles or cancellation of external operations. If an isolated test reaches its outer deadline, record failure, inspect authorized owned resources, and avoid increasing limits blindly.

### 14.3 Industry application and boundary map

- Software/backend engineering: validate incoming jobs, admit into a limited executor-facing queue, expose overload outcomes, and decouple request handling from job completion. A request may be accepted asynchronously, but its business result remains a separate contract.
- Data engineering: stream small records from files into parse/transform workers, then to a bounded writer. If write capacity falls, slow ingestion rather than buffering indefinitely. Large-scale partitioning, durable brokers and cross-node recovery are outside the local queue lesson.
- DevOps/SRE: use admission failures, queue residence and age, utilization and throughput as diagnostic signals. Long queue growth may indicate downstream saturation, but verify workload and service capacity. Avoid logging secrets. Production monitoring and load tests belong to later disciplines.
- ML engineering: preprocessing and inference requests can be buffered with controlled batch sizes. A larger batch may improve compute utilization while increasing waiting time and memory. GPU scheduling and model-specific profiling are later ML infrastructure topics.
- Generative AI/agents: concurrent retrieval, document processing and tool calls need bounded pending work as well as bounded active calls. Token/provider request limits and per-job budget are distinct from queue capacity. External requests and real APIs are not required for this lab.

Example decision record: choose a two-worker thread queue with small finite capacity for synthetic blocking ingestion, because the tasks are independent and mostly wait. Accept only validated small IDs; return explicit overload on a timed-out admission; distinguish per-record errors from fatal failures; stop intake and drain or classify abandoned items when ownership is clear. Reject a process pool for this waiting lab because IPC/startup adds complexity without a needed CPU benefit; reject unbounded queue and per-item threads due to resource risk. Reverse the decision if measurements show CPU-bound pure-Python processing and task granularity warrants IPC, or if the caller requires crash-surviving acceptance. Document constraints and counter-evidence rather than choosing an API by popularity.

## 15. Independent exercises and mastery verification

Use the setup, safety limits and evidence rules of §8 for all exercises. No real network, untrusted input or unlimited load. Keep test fixtures small, use independent test oracles, and preserve failed runs. The following are requirements, not solved projects. Write your own design before consulting AI; start with pseudocode and a state diagram. Reuse the standard-library primitives, not the entire lab verbatim.

### Exercise 1 — Bounded log ingestion (intermediate)

**Goal:** implement read → parse → write without preloading unbounded input. **Input:** a generator of at most 20 synthetic short log strings (max 128 characters each); some invalid. **Output:** per-ID status and valid parsed records in a finite local list or disposable file; define exact schema and ordering. Two worker threads, capacity two, finite timed admission, one sentinel per worker after producer ends. The writer must not block forever waiting on a producer that is blocked by a result buffer. Use independent expected outputs for empty, normal, malformed and maximum-length input; reject oversize before admission. Compare accepted/failed/rejected counts. **Hints:** separate parsing from coordination; give results a sequence ID; use a single writer or a protected bounded sink. **Acceptance:** no missing IDs, no unexpected errors swallowed, no live owned workers at completion; show how to move from finite list to bounded incremental sink. Draw dependencies read-before-parse-before-write for each record and explain possible overlap among records.

### Exercise 2 — Admission under overload (intermediate)

**Goal:** design a finite request admission API for a synthetic inference worker. **Input:** 4–12 small job IDs; capacity one or two; hold consumer at an event gate; one producer. **Output:** explicit `accepted`, `rejected` or timeout status; no external requests. Use both nowait reject and finite timeout policies, same fixed workload, no unbounded retries. **Hints:** make the queue full while consumer is paused; release using events; distinguish submission attempt count from admitted IDs. **Acceptance:** prove one rejection when full, verify recovery after space becomes available and exact final outcomes; record latency samples as diagnostics, not a speed promise. Explain how to map overload to an application response without implying a persistent broker.

### Exercise 3 — Failure-aware multi-consumer shutdown (advanced foundations)

**Goal:** extend the single-consumer abort protocol to two workers, eight jobs, capacity two. Use a controlled worker failure while another worker owns an in-flight job. **Output:** an explicit quiescent status report containing disjoint successful, failed, abandoned and rejected job sets. Define whether already-running work finishes or cooperatively stops; no externally forced thread termination. Preserve diagnostics from both producer and consumer. **Hints:** coordinator owns lifecycle, close admission once fatal error occurs, wait for owned workers within the contained lab, classify remaining queue entries; track unique IDs under a separate synchronization policy. **Acceptance:** normal drain, recoverable error, fatal error while full, and cancellation of further admission all have tests; no lost or duplicate IDs; exactly one acknowledgement per get; timeout expiry becomes an explicit failed run. Explain potential races between acceptance recording and consumer completion. Do not deliberately deadlock; contain failures with the watchdog.

### Exercise 4 — Capacity decision and controlled comparison (advanced foundations)

**Goal:** quantify trade-offs for a fixed 12-job synthetic workload. Use sequential baseline, then compare capacity 1,2,4 with two consumers and fixed delay. Change one variable at a time; five alternating repetitions, same results and timing boundaries; record median/range, throughput and any safely instrumented queue wait. **Input/output:** bounded integers with exact squared results. **Hints:** count bytes or estimate payload-only memory explicitly; do not treat queue length as RSS. **Acceptance:** compare equivalent results, explain variability, justify chosen capacity and one scenario reversing the choice. Do not claim an optimization if the data are inconclusive; no tail percentiles from five samples. Advanced memory/profiling analysis is optional later, not required now.

### 15.1 Knowledge assessment (answer before checking)

1. What problem does a producer–consumer queue solve compared with a direct synchronous call?
2. A queue has capacity two and two workers each hold a job. How many waiting and in-service items can there be under that contract?
3. Why is `if not q.full(): q.put(x)` not a reliable nonblocking operation?
4. Why can FIFO retrieval coexist with out-of-order completion?
5. What changes in unfinished accounting at put, get and task_done?
6. What is the difference between `Queue.join()`, `Thread.join()` and `multiprocessing.Queue.join_thread()`?
7. Why must sentinels be acknowledged and inserted only after producers finish?
8. What happens if all workers fail while the producer is waiting for queue space?
9. What is the difference between graceful and immediate queue shutdown in 3.13+?
10. How does a failed job differ from an abandoned or rejected job?
11. Why can a process queue's `put()` return before the receiver can read a message?
12. Why should a parent drain a child's queue output before joining that child?
13. Why is `asyncio.Queue` not the right direct communication primitive between arbitrary OS threads?
14. At 90 arriving jobs/s and 60 completed jobs/s, how long does an initially empty 150-entry queue take to fill in the simple sustained-overload model?
15. Explain why increasing capacity can increase latency without increasing sustainable throughput, and why a queue cannot provide exactly-once external effects by itself.

**Self-check key (after independent attempt):** 1 decouples pacing and execution lifetimes; 2 up to 2 waiting + 2 in service, other buffers excluded; 3 observation race; 4 varying processing and scheduling; 5 increment/no change/decrement; 6 unfinished count/thread lifetime/local feeder termination; 7 every put counts and no jobs should follow terminal signals; 8 producer may wait indefinitely without supervision, use finite admission and explicit stop policy; 9 seal-and-drain versus discard queued entries and relax join invariant; 10 accepted but unsuccessful / accepted but not processed or abandoned by policy / never admitted; 11 background serialization/feeder; 12 pipe backpressure can prevent process exit; 13 loop-local and not thread-safe; 14 150/(90−60)=5 s under assumptions; 15 capacity absorbs backlog, service bottleneck remains, local queue has no durable transactional protocol.

### 15.2 Evidence and proposed lesson mastery gate

Create a personal evidence record (not a new required curriculum file) with interpreter version/build/GIL status, OS and hardware/CPU quota where available, script hashes or exact source version, commands, bounded workload, expected outcomes, actual outputs, exit codes, test log, failure notes, cleanup checks and any skipped configurations. For performance work include all raw samples, units, median/range, scope and limitations. Mark theoretical calculations separately from observed outcomes. Do not copy specimen measurements into your own record as if you ran them.

Suggested readiness threshold (instructional recommendation, not an approved stage gate): explain at least 12 of 15 questions independently, with questions 3, 5–10, 12 and 15 correct regardless of total score; execute all available baseline labs, pass the tests, complete exercises 1 and 3 and at least one of 2 or 4; independently write one additional failure test and defend the queue/resource budget. If process spawning is unavailable, document the blocker and leave practical IPC competency pending rather than marking it passed. Retest after modifying code without AI. Explain every `get`, `task_done`, sentinel, timeout and failure transition; a passing AI-generated solution is not evidence of independent skill. Review AI suggestions for missing acknowledgements, unbounded queues, fake test results, deleted tests, unsafe serialization, arbitrary sleeps as synchronization and hidden output buffers. Keep a before/after diff and a holdout test not supplied to the agent.

If a check fails, revisit the owning concept, write the smallest controlled reproduction, repair it and rerun without relaxing the test. Formal module completion, advanced leak verification and project acceptance remain separate. Do not advance merely because the examples ran.

## 16. Summary and curriculum handoff

A queue coordinates message transfer, not successful business execution. Capacity limits waiting entries, not all resources. Backpressure slows or rejects admission when downstream cannot keep up. Each accepted item needs a terminal outcome contract and each retrieved tracked item exactly one acknowledgement. Sentinel and shutdown protocols must be designed with failure, ownership and ordering in mind; `join` is not synonymous with success. Select the correct queue for the execution model and record evidence rather than assuming behavior across platforms or builds.

The next scheduled lesson is `../SC04-Asyncio-Coroutines-and-Structured-Concurrency/07-asyncio-event-loop-coroutines-tasks-and-futures.md` (09/37; 09/21), where cooperative scheduling, coroutine objects and task ownership are introduced. Carry forward the bounded-admission, outcome-accounting and resource-ownership mental models; detailed asynchronous queues are File 19.11. This lesson does not re-teach distributed messaging, production broker architecture, advanced profiling or CPython internals.
