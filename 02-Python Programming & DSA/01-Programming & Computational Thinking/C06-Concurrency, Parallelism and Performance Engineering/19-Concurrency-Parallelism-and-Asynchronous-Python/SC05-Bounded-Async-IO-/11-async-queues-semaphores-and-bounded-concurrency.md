# 19.11 — Async Queues, Semaphores and Bounded Concurrency

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C06-Concurrency, Parallelism and Performance Engineering  
> **Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
> **Subcategory:** SC05-Bounded-Async-IO-and-Resource-Lifecycle  
> **Scheduled position:** 13/37 category; 13/21 module  
> **Runtime baseline:** CPython 3.13, standard library only.  
> **Estimated study time:** 5–7 hours, excluding prerequisite repair and optional portability experiments.

## 1. Purpose and learning outcomes

Consider a document ingestion service that must extract metadata from 100,000 records. Each record needs a remote lookup and produces a small output. If you create a task for every record immediately, the interpreter may retain 100,000 tasks, their arguments, coroutine frames, callbacks and results even if only two remote requests can run at once. Putting a semaphore around the request reduces the active requests, not the already-created work. If the output writer is slower than the readers, results can accumulate at a different boundary. More concurrency can therefore reduce reliability rather than improve throughput.

This lesson teaches a different design: create a fixed number of worker tasks; feed them through a bounded input queue; optionally limit a particular downstream operation with a semaphore; deliver outputs through a bounded sink. A producer waits or deliberately rejects work when capacity is unavailable. Every task and resource has an owner. Success, failure, cancellation and abandonment are distinct states.

By the end, you should be able to:

- Trace the asynchronous producer–consumer model and explain how an event loop suspends and resumes waiting producers and consumers.
- Use `asyncio.Queue`, including positive capacity, `put`, `get`, nonblocking variants, task acknowledgement, `join` and Python 3.13 shutdown.
- Use `Semaphore` and `BoundedSemaphore`, explain permit ownership and recover permits when cooperative work is cancelled.
- Distinguish queued entries, held jobs, scheduled tasks, in-flight operations, open connections, requests per second and bytes retained.
- Use the roadmap's finite `run_jobs()` specimen, compare it with an eager task-per-input implementation, and explain its finite-result retention limitation.
- Design a bounded input-to-output pipeline with a slow sink; state its bounds and independently test the bounds at normal and failed termination.
- Handle cancellation during `put`, `get`, permit acquisition, active work and output delivery; distinguish graceful drain from abandonment.
- Choose defensible limits using workload, deadlines, downstream budgets, memory constraints and measured latency/throughput, without claiming unmeasured memory savings.

Study sequence: foundations (§§2–6), controlled environment (§7), guided labs (§§8–10), test and mutation (§11), operational reasoning (§§12–13), independent exercises and mastery (§§14–15). Run each lab and predict its invariants before looking at the observations. Do not move on simply because the supplied tests pass.

## 2. Prerequisites and readiness

| Dependency | Required ability |
|---|---|
| 19.06 — Queues, producer–consumer patterns and backpressure | Explain capacity, acknowledgements, worker ownership, and why a thread queue blocks an OS thread. |
| 19.07 — Asyncio event loop, coroutines, tasks and futures | Explain a suspended task, task ownership and eventual result. |
| 19.08 — Async/await and avoiding blocking | Identify blocking calls; know why offloaded thread work can outlive its awaiter. |
| 19.09 — TaskGroups, cancellation, timeouts | Use structured scopes, propagate cancellation, apply an overall deadline. |
| 19.10 — Exception groups | Inspect nested failures and preserve unexpected errors. |
| C03 — Context-manager and async context patterns | Explain acquisition, body, and exit; read `async with`. Full async-resource protocols are next. |
| Earlier testing and Python foundations | Use functions, loops, exceptions, collections, dataclasses, basic complexity and unittest. |

Readiness check: explain why `await q.put(x)` can suspend without occupying the event-loop thread, why `await` is not necessarily a suspension, and why releasing a semaphore is different from acknowledging a queue item. Write a tiny coroutine using `try/finally`, predict its cleanup when cancelled, and review prerequisite material if uncertain. You do not need an HTTP client, API account, GPU, or an external network connection for this lesson.

## 3. Work scheduling from first principles

### 3.1 One task, many jobs, and the cost of scheduling

A **job** is a unit of application work (a record to validate, an image metadata request, a lookup key). A **task** is a runtime object driving a coroutine. A **worker** is a long-lived task that repeatedly consumes jobs. These units are not interchangeable. A task can process one job or many jobs; a worker may be waiting for a semaphore or holding a completed result while the output queue is full.

For three workers and 12 inputs, you can choose to create 12 individual job tasks or three worker tasks plus a producer. Both approaches can cap active lookups at two. Only the second makes the number of application tasks independent of input count. An eager task list is not necessarily wrong for a small, strictly capped set of operations; it is unsuitable for an unbounded source or an unconstrained tenant request.

```text
Eager fan-out (N jobs, C = 2)
  owner ─┬─ task(job 0) ── permit ── lookup
         ├─ task(job 1) ── permit ── lookup
         ├─ task(job 2) ── waiting for permit
         ├─ task(job 3) ── waiting for permit
         └─ ... N tasks retain job state

Fixed workers (W = 3, Q = 2, C = 2)
  source → producer → [ input queue ] → worker 0 ─┐
                       [ max 2 jobs ] → worker 1 ─┼─ permit region (max 2)
                                     → worker 2 ─┘
                          ↑ full → wait                  ↓
                          └── backpressure         [ bounded output ] → sink
```

The producer owns admission. Workers own retrieved jobs until their local processing and handoff finish. A sink owns output items while writing them. The request coordinator owns all child tasks and closes the scopes. Ownership is an engineering convention, not a feature that magically prevents Python aliases. If a mutable object is put into a same-loop queue, the object is shared by reference; the producer must not mutate it while a consumer relies on its previous contents. Prefer immutable payloads or explicitly transfer ownership. If you add an `await` between checking a shared invariant and changing it, other tasks may interleave. Use a single owner or appropriate synchronization for the complete invariant.

### 3.2 Choosing the execution model

Async queues are for coroutine coordination within one event loop, not inter-thread communication. For synchronous I/O use a bounded thread design when a suitable async API is absent; for substantial pure-Python CPU work consider process execution after measuring its costs. Heavy CPU work inside an async worker blocks the loop regardless of the queue size. File 19.08 explains delegation and its cancellation boundary. Threads use `queue.Queue`; processes use multiprocessing queues or other IPC. If a different OS thread must submit an async operation, schedule it on the loop using the supported thread-safe submission API and design separate admission at that crossing; simply scheduling one callback per message can create another unbounded buffer.

A bounded pipeline is a flow-control mechanism, not parallel CPU execution, a distributed broker, a persistent log, a retry scheduler, or a guarantee of remote exactly-once processing. Cross-process, cross-host and provider-wide limits require coordination beyond these in-process primitives.

## 4. Asyncio queue mechanics and API contracts

### 4.1 Capacity and waiting

`asyncio.Queue(maxsize=2)` creates a FIFO buffer of at most two queued entries. Zero or negative capacity means **unbounded**, not zero buffering. A positive limit counts entries, not their byte size. `get()` removes an entry and immediately makes room for another even if the consumer has not finished processing it. With W workers holding at most one job each, the input stage can contain Q waiting plus W retrieved jobs. A producer waiting to admit the next item can retain an additional item. The input source itself can retain more, e.g. a materialized list; a bounded queue does not reduce that list.

Conceptually, the loop owns a buffer and sets of waiting producers and consumers. If the buffer is full, `put()` waits for capacity. When space becomes available, a waiting producer can be made ready; it rechecks capacity when it resumes. Similarly `get()` waits for data, which can make a consumer ready when it arrives. A ready task may not run immediately; other callbacks and tasks share the loop. The operation can complete without suspending when its condition is already satisfied. Do not rely on implicit scheduling order or semaphore fairness for business priority.

| API | Successful behaviour | If unavailable or closed |
|---|---|---|
| `await q.put(item)` | Admit an item, no result value | Wait if full; `QueueShutDown` when closed to puts |
| `q.put_nowait(item)` | Admit immediately | `QueueFull` or `QueueShutDown` |
| `await q.get()` | Remove and return an item | Wait if empty; `QueueShutDown` when closed and drained |
| `q.get_nowait()` | Remove and return immediately | `QueueEmpty` or `QueueShutDown` |
| `q.qsize()` | Current queue length | Does not count retrieved jobs |
| `q.full()` / `q.empty()` | Current buffer condition | Snapshot only, not a promise after suspension |
| `q.task_done()` | Decrement outstanding-work accounting | `ValueError` if over-acknowledged |
| `await q.join()` | Wait until unfinished count reaches zero | Can wait indefinitely if accounting is wrong or work cannot finish |
| `q.shutdown(immediate=False)` | Close admission, drain accepted items | 3.13+; new puts fail, closed empty gets fail |
| `q.shutdown(immediate=True)` | Close and discard queued entries | 3.13+; not a successful processing guarantee |

`PriorityQueue` retrieves lowest keys first; provide a sequence-number tie-breaker where payloads are not comparable. `LifoQueue` retrieves the latest queued entry first. Both retain the relevant capacity and accounting concepts. FIFO describes dequeue order, not completion order. If the first job takes 50 ms and a later job takes 5 ms, the later job can complete first. Do not assume a queue gives ordered output; either require sequence numbers with an explicitly bounded reorder buffer, or use completion-order output keyed by job ID.

Queue methods do not take a timeout parameter. Place an `await` inside an enclosing timeout scope or use `await asyncio.wait_for(q.put(item), seconds)`; distinguish that operation timeout from an absolute overall deadline. Do not busy-poll a queue or block the loop with `time.sleep()`. When an operation times out, account for whether the job was admitted; use a well-defined owner and unique ID rather than blindly retrying at an ambiguous external side-effect boundary. In the local examples, each synchronous bookkeeping update happens immediately after the successful await, without another suspension.

### 4.2 Task accounting is not business success

Let A be accepted queue entries and K be acknowledgement calls for retrieved entries. With no immediate shutdown and no pending put counted, unfinished work U = A − K. U must never become negative. A get changes queue size, but not U. A task_done decreases U, not queue size. The only item-level connection is the application's discipline of one acknowledgement after each successful get. The queue cannot know whether your worker really processed the correct data.

```text
Operation                  qsize    U
put A                         1     1
put B                         2     2
get A                         1     2   ← A is in-flight
finish A + task_done          1     1
get B                         0     1   ← empty, not joined
finish B + task_done          0     0   ← join can return
```

Put `try/finally` immediately after a successful retrieval. Do not put `task_done()` in a finally surrounding the `get()` itself: cancellation while waiting may mean no item was retrieved. Include sentinel acknowledgements if sentinels are used. On ordinary processing failure, the acknowledgement can mean the worker relinquished responsibility, not that the business operation succeeded. Track success, classified failure, cancellation and discard independently. A join should occur after the producer has finished admitting; joining while no items have yet arrived can return too early. Queue shutdown closes admission but does not join tasks.

### 4.3 Graceful shutdown and abort policy

**Graceful drain** closes admission and lets accepted work finish, subject to a deadline. In Python 3.13+, call `q.shutdown()` when the producer is finished. Workers drain accepted data, then catch `QueueShutDown` on an empty closed queue and exit. Join the queue and the workers before releasing resources. On earlier versions, one unique sentinel per worker is a common alternative after all producers finish. A single sentinel is not sufficient for multiple independent consumers unless an explicit redistribution protocol is used. Do not inject a sentinel into an open queue while other producers can still add data.

**Abort** cancels siblings, stops admission, awaits cooperative cleanup and explicitly accounts for queued abandoned entries. A queue owned by a failed operation must not be reused as though it were a new workload. The immediate shutdown mode drains queued entries and reduces the unfinished count accordingly; it may release join without their processing. It does not terminate already-retrieved work. In a fixture with no in-flight items and two queued items, immediate shutdown can yield U = 0 with zero successful jobs. If retrieved items are still outstanding, their accounting still matters. Avoid using immediate shutdown unless discarded-work semantics and external state reconciliation are explicit.

A fatal child failure inside TaskGroup cancels unfinished siblings. A child that merely ends cancelled does not trigger the same ordinary-failure path. A worker pool cannot tolerate arbitrary independent self-cancellation without a supervision policy; it may lose capacity or strand its producer. These labs assume cooperative callbacks that do not independently cancel themselves; an enclosing deadline protects against stalled cooperative progress. Do not catch and discard `CancelledError` to manufacture success. Repeated cancellation and noncooperative callbacks need a stronger application-level policy. Full shutdown and resource-leak investigation are reserved for 19.15.

## 5. Semaphores and independent resource limits

### 5.1 Permit lifecycle

`asyncio.Semaphore(2)` conceptually has two available permits. Acquisition decreases available capacity. When no permit is available, a task waits. Releasing restores capacity and may wake a waiter. `async with sem:` is the usual ownership idiom; successful entry acquires one permit and exit releases it even when the body raises or is cancelled. `locked()` means another acquire cannot immediately succeed; it is not a count of waiters. Do not access private attributes like `_value` or `_waiters` to implement production monitoring. Track your own active count inside the protected region.

`BoundedSemaphore(2)` additionally rejects a release that would raise the counter above its starting value. A plain semaphore allows such an excess release, so incorrect code can silently increase concurrency. The bounded variant is not a task-count bound, an identity-based ownership check, or protection against every incorrect release; always preserve the acquisition/release protocol. A zero initial count is supported by the API but these labs require positive configuration to avoid permanent admission stalls.

```text
Permits initially: 2
A enters → available 1   | active A
B enters → available 0   | active A, B
C waits  → available 0   | C not active
A exits  → C may become ready
C enters → active B, C
B exits, C exits → permits restored to 2
```

A connection-use budget may be represented as a semaphore around a complete async request/response lifecycle. The following is an illustrative interface, not a standalone network program: define `request` as a cooperative async operation that returns only after the response has been consumed or closed.

```text
sem = asyncio.Semaphore(2)
async def bounded_request(request):
    async with sem:
        return await request()
```

A request returning a streaming response before it is consumed can release a permit too early; include all resource-owning work in the region. A semaphore around thread offloading has a similar caveat: cancelling an awaiter may release the permit while the underlying thread continues. File 19.08 establishes this distinction. The present pipeline's handlers are native cooperative synthetic coroutines, not detached remote or executor work. Do not count released permits as evidence of physical connection closure or remote cancellation.

### 5.2 Five limits are not interchangeable

| Limit | Unit | Enforced at | Does not constrain by itself |
|---|---|---|---|
| Task creation | runtime tasks | fixed worker pool and bounded owner scopes | data size, remote request frequency |
| Queue capacity | queued entries | producer/consumer buffer | retrieved items, bytes, downstream outputs |
| Concurrency permits | operations in a protected region | semaphore | task population, requests per second |
| Connection pool | connections or transport-specific resources | HTTP client/transport | all logical jobs, token quota; HTTP/2 can multiplex |
| Rate limit | starts, tokens or bytes per time interval | rate policy / quota admission | simultaneous long-running operations |

For example, two permits with 20 ms mean occupied time allow an idealized 100 operations/s at saturation; the same two permits with 200 ms occupied time allow only 10 operations/s. If the service permits 30 requests per second, the first case still needs rate control. Conversely, a rate of 30 starts/s and 2 s mean duration could require roughly 60 concurrent operations if all are admitted. A token bucket permits bursts according to its capacity and refill rule; a sliding-window policy defines counts over windows. These are separate algorithms and must match the provider contract. Do not pretend `Semaphore(30)` means 30 requests/s. In an LLM system, request and token limits may both apply and vary across models, tenants or accounts. Reserve a token estimate and reconcile actual usage using a trusted quota policy; retries consume capacity too. Do not invent a provider quota or treat these illustrative numbers as real API limits.

A client connection pool can create its own wait queue: if workers issue requests faster than connections become available, they may spend time waiting for pool acquisition. For HTTPX, `Limits` controls total and keep-alive connection counts; pool timeout is separate from connect/read/write timeouts, and all are distinct from an end-to-end request deadline. Reuse a caller-owned client with a defined lifetime, not one client per job. HTTP/2 streams and connection reuse mean request concurrency need not equal connection count. This is architecture awareness only; actual HTTP implementation and socket tests belong to 19.13.

## 6. Capacity planning, performance and resource reasoning

### 6.1 Throughput, latency and overload

Define W workers, Q input entries, P permits, R output entries, S sink workers. In the example S = 1. Active handler operations cannot exceed min(W,P) if every handler holds exactly one permit, never detaches work and releases correctly. Each worker can hold an item while waiting for a permit, computing, or waiting for output capacity. If the mean occupied time is h seconds, an approximate saturated handler capacity is min(W,P)/h jobs/s. If the sink accepts s jobs/s, the pipeline throughput cannot exceed the slowest stage under stable conditions. Source delays, contention and overhead reduce the ideal bound.

For W = 3, P = 2, h = 0.01 s, idealized handler capacity = 200 jobs/s. If the sink takes 0.004 s per job, its ideal capacity = 250 jobs/s; handler is the slower stage in this hypothetical model. In Lab C, handlers request 1 ms waiting and the sink requests 4 ms; the output stage is intentionally slower in the simplified model. These are requested waiting durations, not observed service measurements. If arrivals are 300/s and sustainable throughput is 200/s, backlog grows by 100/s absent throttling. An initially empty queue of 200 entries would fill in approximately 2 s under that constant-rate idealization. A finite queue absorbs bursts but cannot correct persistent overload. Block, reject, shed low-priority work, or use a bounded durable store with its own capacity policy.

Under stable long-run conditions, Little's Law gives L = λ × T, where L is average number of jobs in the measured system, λ the actual throughput, T mean time spent there. Match the boundaries and time units. For λ = 40 jobs/s and T = 0.25 s, average L = 10 jobs. This is an average, not a peak or a sizing guarantee. A burst can exceed it. For finite batch experiments, report measured wall duration, throughput = completed/duration (seconds), and speedup = baseline duration/comparison duration; measure service-region latency separately from admission wait, queue residence, sink wait and end-to-end completion. Median of five trials does not establish tail latency or statistical significance. Record raw samples, alternate order, control input and correctness, and repeat with representative work before deciding.

### 6.2 Retained data and complexity

For N finite jobs, eager scheduling creates Θ(N) job tasks and may retain Θ(N) results. The roadmap specimen creates W+1 child tasks and a queue of Q entries, but still retains Θ(N) result references in a dictionary and then a list. Its input might also be materialized. It is intentionally a finite ordered batch, not an end-to-end streaming design. A fixed pool with a bounded output buffer and incremental sink has O(W + Q + R) application task/buffer slots (plus constant producer and sink state) independent of N for the specific single-source, single-sink design. Total processing work is O(N) plus callback work. A list/dict-based output or unrestricted reorder buffer would change the space complexity.

Estimate retained payload bytes separately from slots. For Q = 8 input entries capped at 4 KiB each, W = 4 workers each retaining up to one input and one 2 KiB result, R = 4 results and a producer/sink holding one extra input/result each, a rough payload budget is (8+4+1)×4 KiB + (4+4+1)×2 KiB = 70 KiB. This simplified estimate excludes previous local references, metadata, temporary allocations, task frames, underlying transport buffers, allocator fragmentation, interpreter and native allocations. It is not a process memory bound. A callback may allocate an oversized value before validation, and a sink might retain or buffer data invisibly. Bound payload creation and decoding before admission, not merely after it; require callback contracts and measure actual peak allocations and RSS separately in Module 21. The synthetic pipeline uses bounded integers, a lazy `range` source, and a sink that retains only counts and sum, so its structural bounds are inspectable; actual memory bytes are not measured here.

### 6.3 Selecting limits and measuring them

Start with a strict per-request job cap, positive bounded input and output capacities, a small worker count, and an independently chosen downstream permit count. Determine the slowest stage, target queue wait, payload budget, service concurrency, connection/rate quotas, deadline and tenant fairness. Configure per-tenant and aggregate budgets if requests share the same resource; ten independent pools of four workers can create forty active workers. A process-local semaphore is not a global distributed limit. Avoid raising capacity simply to hide queue timeouts. For constant mean service time, larger buffers can increase residence time even when throughput remains constant. Measure queue high-water marks, number of admitted jobs, active operations, tasks created, sink throughput, queue wait, errors, cancellation, and time-to-drain. A high-water mark is an observed maximum for that run, not the configured maximum. Counts of attempts that encounter `full()` are useful indicators of pressure but do not measure wait duration.

Use a monotonic clock for durations. For service-latency timing start inside the permit region; for job latency start at the defined admission boundary and end at sink completion. For large experiments, maintain bounded histograms or aggregate statistics instead of an unbounded list of observations. This lesson uses small finite lists only for timing samples and tests. Report a failed run as failed rather than reporting only its successful prefix as if the batch finished. Reserve profiling, allocation measurement and regression methodology for Module 21.

## 7. Controlled practical environment

Create a new disposable directory `async11-lab`. Save the following four complete Python scripts using the exact filenames. No dependencies, network, credentials or paid API calls are required. Use CPython 3.13.x (baseline execution: 3.13.5 conventional GIL-enabled Linux x86-64; visible CPU count 5, cgroup quota 4 CPU equivalents, memory limit 4 GiB). Python 3.12 lacks queue shutdown; the sentinel specimen works there but the other scripts need 3.13+. Windows/macOS and free-threaded builds need separate verification; the same-loop ownership rule still applies. Use a terminal, not an already-running notebook event loop.

```bash
python --version
python -m py_compile queue_lab.py compare.py streaming.py test_lesson.py
python -X dev queue_lab.py
python -X dev compare.py
python -X dev streaming.py
python -X dev test_lesson.py
```

On systems with GNU `timeout`, run each script under `timeout -k 2s 20s python -X dev SCRIPT.py` as an external watchdog. Else use your terminal/IDE process timeout; only terminate your own disposable process. The code uses 2–3 second cooperative deadlines. Stop if the external watchdog expires, a test fails or memory grows unexpectedly. Do not extend limits until you understand the reason. Use small finite synthetic workloads: comparison up to 32 inputs; streaming up to 1,000 small integer inputs, at most 4 workers, 8 entries per queue, 4 permits. Actual sample runs are smaller. No claim of hard execution deadline: a blocked loop or uncooperative callback can delay cancellation. Do not apply a watchdog to unrelated services. Never run the educational deliberately invalid release against a real resource.

For every lab, record environment, exact command, expected contract, actual output, test results, and one independently explained change. Test scripts use Python assertions (do not run with `-O`) and unittest. A `-X dev` run enables diagnostic checks and changes timings; compare all modes under the same setting. The examples' numbers are illustrative measurements from one environment, not targets your machine must match.

## 8. Guided lab A — Queue lifecycle, cancellation and backpressure

**Objective:** Verify that a full buffer suspends a producer, empty buffer suspends a consumer, and cancellation of these waits does not create phantom work in these controlled cases. Verify graceful and immediate shutdown independently. Difficulty: beginner–intermediate. Prerequisites: §§3–5 and 19.09. Input: literal short strings; output: assertions and two summaries. Use a single event loop, capacity one or two, one waiting task at a time. No timing assumption for producer/consumer coordination; use events to establish that the attempted operation reached a suspension. The timeout case is a separate intentionally empty-buffer wait.

Save as `queue_lab.py`.

```python
import asyncio


async def queue_cases():
    q = asyncio.Queue(maxsize=1)
    q.put_nowait('A')
    try:
        q.put_nowait('B')
    except asyncio.QueueFull:
        pass
    else:
        raise AssertionError('capacity not enforced')

    entered = asyncio.Event()

    async def put_b():
        entered.set()
        await q.put('B')

    async with asyncio.TaskGroup() as group:
        producer = group.create_task(put_b())
        await entered.wait()
        assert not producer.done() and q.qsize() == 1
        producer.cancel()
    assert producer.cancelled() and q.get_nowait() == 'A'
    q.task_done()
    await q.join()
    assert q.empty()

    entered.clear()

    async def get_item():
        entered.set()
        return await q.get()

    async with asyncio.TaskGroup() as group:
        consumer = group.create_task(get_item())
        await entered.wait()
        assert not consumer.done()
        consumer.cancel()
    assert consumer.cancelled()
    await q.put('C')
    assert await q.get() == 'C'
    q.task_done()
    await q.join()
    try:
        q.task_done()
    except ValueError:
        pass
    else:
        raise AssertionError('extra acknowledgement accepted')
    try:
        await asyncio.wait_for(q.get(), 0.01)
    except TimeoutError:
        pass
    else:
        raise AssertionError('expected timeout')
    print('full put and empty get cancelled; queue reused; timeout and extra ack rejected')


async def shutdown_cases():
    q = asyncio.Queue(maxsize=1)
    await q.put('accepted')
    ready = asyncio.Event()

    async def blocked_put():
        ready.set()
        try:
            await q.put('rejected')
        except asyncio.QueueShutDown:
            return 'rejected'
        raise AssertionError('admitted after closure')

    async with asyncio.TaskGroup() as group:
        putter = group.create_task(blocked_put())
        await ready.wait()
        assert not putter.done()
        q.shutdown()
        assert await q.get() == 'accepted'
        q.task_done()
        await q.join()
    assert putter.result() == 'rejected'
    try:
        await q.get()
    except asyncio.QueueShutDown:
        pass
    else:
        raise AssertionError('expected closed queue')
    # Immediate shutdown: this fixture has no retrieved/in-flight item.
    q = asyncio.Queue(maxsize=2)
    await q.put('discard A')
    await q.put('discard B')
    discarded = q.qsize()
    q.shutdown(immediate=True)
    await q.join()
    assert q.empty() and discarded == 2
    print('graceful: accepted=1 processed=1 rejected=1; immediate: discarded=2 processed=0')


async def main():
    async with asyncio.timeout(2):
        await queue_cases()
        await shutdown_cases()


if __name__ == '__main__':
    asyncio.run(main())
```

Walkthrough: fill the queue with A, then try a nonblocking insertion B; it must fail. The blocked-put task signals entry immediately before awaiting `put`. Since the queue stays full until the owner acts, it cannot complete. Cancel it, wait for the group, retrieve only A, acknowledge once and join. Repeat with an empty queue, cancel the getter, then put and retrieve C to show that this queue is usable after the cancelled wait. The explicit timeout on a subsequent empty get raises TimeoutError. An extra acknowledgement is rejected. No job was admitted by the cancelled putter in this fixture; do not generalize this to every race at a remote boundary.

For shutdown, there is one accepted item and one blocked putter. Graceful closure wakes the putter with `QueueShutDown`, lets the accepted item drain, and makes the drained queue reject further gets. Immediate shutdown in the second fixture discards two queued entries; there are no held jobs. The printed successful count is zero even though join returns. Draw separate timelines for the two modes and predict unfinished counts. The plain output labels count the fixture's known items, not an introspection of arbitrary external work.

Observed output:

```text
full put and empty get cancelled; queue reused; timeout and extra ack rejected
graceful: accepted=1 processed=1 rejected=1; immediate: discarded=2 processed=0
```

**Guided activity:** change capacity to two and add a second accepted item before testing the full queue; adapt retrieval and acknowledgements accordingly. Add a `get_nowait()` empty case and assert `QueueEmpty`. Keep event-based gates and timeout guards. **Acceptance:** every admitted item accounted for, no cancelled waiting task left unfinished, no unintentional success label for discarded work, negative tests detect invalid acknowledgement. If join hangs, inspect every get and its acknowledgement path; do not fix it by blindly adding extra task_done calls.

## 9. Guided lab B — Eager tasks versus fixed worker tasks and semaphores

**Objective:** Use the roadmap's `run_jobs()` specimen and compare a sequential baseline, eager task-per-input scheduling, and fixed workers under the same active-operation limit. Verify semaphore cancellation and over-release. Difficulty: intermediate. Input: bounded `range(n)` of integers, 12 jobs by default; output: ordered squares, application task creation count, active peak, input data high-water mark, elapsed batch duration and service latency. The handler requests a 10 ms async wait per job; there are no remote requests. The three modes have the same workload and output contract but different bookkeeping overhead. All measurements include per-batch scheduling and collection; event loop creation/teardown, semaphore creation and sample logging are outside the measured batch interval. Service samples are taken only inside the permit region and therefore exclude time waiting for admission or the permit.

Save as `compare.py`. The `run_jobs` function reproduces the category roadmap's finite specimen; the surrounding comparison adds explicit small-workload validation and measurement. The specimen itself trusts the caller to provide a finite promptly iterated source and reasonable positive worker/capacity configuration; do not expose it directly to untrusted input. This caller supplies W=3 and Q=2 (and at most 32 data items).

```python
import asyncio
import statistics
import time


# Roadmap's finite run_jobs specimen: same scheduling and ordered-result contract.
async def run_jobs(jobs, handle, *, workers=3, capacity=4):
    if type(workers) is not int or type(capacity) is not int or min(workers, capacity) < 1:
        raise ValueError('positive integer worker and queue limits required')
    queue = asyncio.Queue(maxsize=capacity)
    stop = object()
    results = {}
    high_water = 0
    async def produce():
        nonlocal high_water
        for i, job in enumerate(jobs):
            await queue.put((i, job))
            high_water = max(high_water, queue.qsize())
        for _ in range(workers):
            await queue.put(stop)
    async def consume():
        while True:
            item = await queue.get()
            try:
                if item is stop:
                    return
                i, job = item
                results[i] = await handle(job)
            finally:
                queue.task_done()
    async with asyncio.TaskGroup() as group:
        group.create_task(produce(), name='producer')
        for i in range(workers):
            group.create_task(consume(), name=f'worker-{i}')
    await queue.join()
    return [results[i] for i in range(len(results))], high_water


async def compare(mode, n=12):
    if mode not in ('sequential', 'eager', 'pool') or type(n) is not int or not 0 <= n <= 32:
        raise ValueError('invalid lab workload')
    active = peak = 0
    latencies = []
    permit = asyncio.BoundedSemaphore(2)
    async def handle(value):
        nonlocal active, peak
        async with permit:
            began = time.perf_counter()
            active += 1
            peak = max(peak, active)
            try:
                await asyncio.sleep(.01)
                return value * value
            finally:
                active -= 1
                latencies.append((time.perf_counter() - began) * 1000)
    start = time.perf_counter()
    high = None
    if mode == 'sequential':
        results = [await handle(i) for i in range(n)]
        created = 0
    elif mode == 'eager':
        async with asyncio.TaskGroup() as group:
            tasks = [group.create_task(handle(i)) for i in range(n)]
        results = [task.result() for task in tasks]
        created = n
    else:
        results, high = await run_jobs(range(n), handle, workers=3, capacity=2)
        created = 4  # one producer plus three workers
    elapsed = (time.perf_counter() - start) * 1000
    assert active == 0 and peak <= 2
    return results, created, peak, high, elapsed, latencies


async def semaphore_cases():
    sem = asyncio.BoundedSemaphore(1)
    ready = asyncio.Event()
    async def waiter():
        ready.set()
        async with sem:
            raise AssertionError('should not enter')
    async with sem:
        async with asyncio.TaskGroup() as group:
            task = group.create_task(waiter())
            await ready.wait()
            assert sem.locked() and not task.done()
            task.cancel()
        assert task.cancelled() and sem.locked()
    assert not sem.locked()
    entered = asyncio.Event()
    async def holder():
        async with sem:
            entered.set()
            await asyncio.Event().wait()
    async with asyncio.TaskGroup() as group:
        task = group.create_task(holder())
        await entered.wait()
        task.cancel()
    assert task.cancelled() and not sem.locked()
    try:
        sem.release()
    except ValueError:
        pass
    else:
        raise AssertionError('over-release accepted')
    # Plain Semaphore does not enforce its original upper bound.
    plain = asyncio.Semaphore(1)
    plain.release()  # deliberate misuse in an isolated fixture
    async with plain:
        async with plain:
            assert plain.locked()
    print('permit waiter and holder cancellation safe; bounded over-release rejected; plain semaphore allows over-release')


async def main():
    async with asyncio.timeout(3):
        await semaphore_cases()
        samples = {mode: [] for mode in ('sequential', 'eager', 'pool')}
        for i in range(5):
            modes = tuple(samples) if i % 2 == 0 else tuple(reversed(samples))
            for mode in modes:
                results, created, peak, high, elapsed, latencies = await compare(mode)
                assert results == [i*i for i in range(12)]
                samples[mode].append(elapsed)
                print(f'{mode}: tasks={created} active_peak={peak} data_high={high} ms={elapsed:.3f} service_median_ms={statistics.median(latencies):.3f}')
        for mode, values in samples.items():
            print(f'{mode} median_ms={statistics.median(values):.3f}')


if __name__ == '__main__':
    asyncio.run(main())
```

### 9.1 Code trace and invariants

`run_jobs` creates a bounded queue and a unique stop object. The producer enumerates input items, admits each `(index, job)`, and measures the queue length immediately after admission. After data admission, it sends one stop marker per worker. The consumer holds one retrieved item, calls `handle`, inserts the result into the dictionary keyed by original index, and acknowledges in finally even if handling fails. Stop markers also pass through finally. The TaskGroup owns the producer and workers; failure of a child triggers sibling cancellation. On normal exit, all children have finished, then `join` checks accounting and the dictionary is converted into an ordered result list. The high-water mark counts data admission observations, not marker-only peaks. The queue's physical capacity applies to both. If a child independently cancels, the specimen can stall; use the enclosing deadline and do not reuse failed queues. Its exception path discards its locally owned queue when unwound, not a complete per-job abandonment ledger. The streaming implementation in the next lab makes queued abandonment explicit.

In eager mode, a task is created for each job; all may wait on a two-permit semaphore. In the fixed pool mode only one producer and three worker tasks are created. One worker may wait for a permit while the other two are active. `handle` increments and decrements its own active count within the protected region, without suspension during the counter update. Sequential mode awaits one handler at a time without creating child tasks. Counts exclude the caller, runtime tasks and test runner; they are total application child creations, not a census of all tasks in the interpreter. In eager mode the 12 child references are retained until collection even if some finish earlier.

The separate semaphore demonstration cancels a waiter while the only permit is held, then cancels a holder inside its region. After cleanup, reacquisition capacity is restored. A bounded excess release raises ValueError. The isolated plain semaphore fixture deliberately releases without acquiring and demonstrates that two nested acquisitions can occur despite starting with one permit. It is an incorrect usage example, not a recommended pattern.

### 9.2 Actual measurement and interpretation

Observed final run (CPython 3.13.5, `-X dev`):

| Mode | Created child tasks | Peak active operations | Observed data high-water | Median batch (ms) | Jobs/s from median |
|---|---:|---:|---:|---:|---:|
| Sequential | 0 | 1 | n/a | 124.770 | 96.18 |
| Eager with permits | 12 | 2 | n/a | 64.847 | 185.05 |
| Fixed pool with permits | 4 | 2 | 2 | 65.151 | 184.19 |

Raw observed batch and per-trial median service-region timings:

```text
permit waiter and holder cancellation safe; bounded over-release rejected; plain semaphore allows over-release
sequential: tasks=0 active_peak=1 data_high=None ms=126.003 service_median_ms=10.443
eager: tasks=12 active_peak=2 data_high=None ms=65.824 service_median_ms=10.529
pool: tasks=4 active_peak=2 data_high=2 ms=65.812 service_median_ms=10.599
pool: tasks=4 active_peak=2 data_high=2 ms=65.151 service_median_ms=10.516
eager: tasks=12 active_peak=2 data_high=None ms=64.847 service_median_ms=10.452
sequential: tasks=0 active_peak=1 data_high=None ms=126.040 service_median_ms=10.397
sequential: tasks=0 active_peak=1 data_high=None ms=124.770 service_median_ms=10.389
eager: tasks=12 active_peak=2 data_high=None ms=64.968 service_median_ms=10.448
pool: tasks=4 active_peak=2 data_high=2 ms=64.896 service_median_ms=10.494
pool: tasks=4 active_peak=2 data_high=2 ms=66.107 service_median_ms=10.668
eager: tasks=12 active_peak=2 data_high=None ms=64.800 service_median_ms=10.419
sequential: tasks=0 active_peak=1 data_high=None ms=124.512 service_median_ms=10.335
sequential: tasks=0 active_peak=1 data_high=None ms=124.219 service_median_ms=10.332
eager: tasks=12 active_peak=2 data_high=None ms=64.535 service_median_ms=10.407
pool: tasks=4 active_peak=2 data_high=2 ms=64.882 service_median_ms=10.462
sequential median_ms=124.770
eager median_ms=64.847
pool median_ms=65.151
```

Fixed pool vs sequential speedup = 124.770/65.151 ≈ 1.915×; duration reduction ≈ 47.78%. Eager vs fixed pool differ by only 0.304 ms in their medians; variation overlaps. Do not infer one is faster in general. Both concurrent modes overlap independent waiting. Fixed pool uses 4 rather than 12 child task creations, with the same active-region bound of 2. This is strong evidence of the scheduling structure, not evidence of a particular byte saving. Compare theoretical task growth as N changes from 12 to 32 without running unbounded data. Do not extrapolate these timing results to LLM requests, network throughput, or CPU acceleration.

**Guided activity:** run 0, 1, 8 and 12 jobs; predict task count and peak, then verify ordered squares using independent arithmetic. Change the worker count to 2 in a separate copy, retain capacity 2 and semaphore 2; update the expected child count to 3, rerun tests and five alternating measurements. Also try capacity 1, explaining whether the data high-water falls and whether throughput materially changes. Never increase job cap to demonstrate a crash. **Acceptance:** equal results in all modes, peak ≤ permit count, data high-water ≤ queue capacity, fixed task count independent of N, no unfinished child tasks after teardown. Keep original test expectations where the contract has not changed.

## 10. Guided lab C — Bounded input, fixed workers and bounded output sink

**Objective:** Compose the preceding mechanisms into a finite streaming pipeline that retains no result collection. Difficulty: intermediate–advanced. Inputs: integers 0..n−1 from a lazy range, `handle(job)` returns a bounded nonnegative integer, `sink(job, result)` is an async consumer returning only after the local handoff completes. Outputs: completion-order handoffs and bounded scalar counters. Default W=3, Q=2, R=2, P=2, S=1; maximum W=4, Q/R=8, P=4, n=1000. Test callbacks cooperate, do not spawn detached work, self-cancel or retain arbitrary buffers. A caller must impose a finite deadline. A real external sink must have a separate commit/idempotency contract; this sink updates only a count and sum. Input order is deliberately not promised, because requiring ordered output would need a bounded reordering policy.

```text
        fixed producer (lazy source)
                  │ awaits put on full Q
                  ▼
        incoming queue (Q=2)   ───→ shutdown(drain)
                  │ get, then own item
                  ▼
          W=3 worker tasks
          ┌── permit P=2 ──┐
          │ active handle  │
          └──── release ───┘
                  │ awaits put on full R; no permit held
                  ▼
        outgoing queue (R=2)
                  │ get, then own result
                  ▼
          single slow sink
                  │ finally task_done, emit count on success
                  ▼
             count + sum

  outer TaskGroup owns writer and nested group lifetime;
  inner TaskGroup owns producer and workers. After inner
  completion and input join, enqueue one output stop.
  Wait for output join and outer scope exit before return.
```

The pipeline intentionally releases the downstream permit **before** waiting for the output buffer, because the synthetic lookup no longer owns that downstream resource. If the actual response stream remains open, that boundary would be wrong; put the permit around actual resource use. The active counter here counts handle execution, not workers blocked on output. Full output backpressure can propagate all the way back to input admission: sink blocked → outgoing full → workers cannot hand off → incoming full → producer waits. This keeps retention limited at each explicit queue. The sink can be independently limited by its own service and storage contract.

Save as `streaming.py`.

```python
import asyncio
from dataclasses import dataclass


@dataclass
class Stats:
    admitted: int = 0
    emitted: int = 0
    active: int = 0
    peak: int = 0
    input_high: int = 0
    output_high: int = 0
    input_waits: int = 0
    output_waits: int = 0
    discarded_input: int = 0
    discarded_output: int = 0
    tasks_created: int = 0
    # Synthetic counters, not a durable ledger or a memory measurement.


async def stream_jobs(n, handle, sink, *, workers=3, capacity=2,
                      output_capacity=2, permits=2, stats=None):
    """Finite synthetic source; completion-order streaming; fail-fast.

    Callbacks must be cooperative, return bounded integer values (handle),
    and not retain inputs/results (sink). One fresh Stats per invocation.
    """
    for value, low, high in ((n, 0, 1000), (workers, 1, 4),
                             (capacity, 1, 8), (output_capacity, 1, 8),
                             (permits, 1, 4)):
        if type(value) is not int or not low <= value <= high:
            raise ValueError('invalid resource limit')
    if not callable(handle) or not callable(sink):
        raise ValueError('callbacks required')
    if stats is None:
        stats = Stats()
    if type(stats) is not Stats or stats != Stats():
        raise ValueError('fresh Stats required')
    incoming = asyncio.Queue(capacity)
    outgoing = asyncio.Queue(output_capacity)
    sem = asyncio.BoundedSemaphore(permits)
    stop = object()

    async def produce():
        for job in range(n):
            stats.input_waits += int(incoming.full())
            await incoming.put(job)
            stats.admitted += 1
            stats.input_high = max(stats.input_high, incoming.qsize())
        incoming.shutdown()  # 3.13+: drain, no extra sentinel items

    async def consume():
        while True:
            try:
                job = await incoming.get()
            except asyncio.QueueShutDown:
                return
            try:
                async with sem:
                    stats.active += 1
                    stats.peak = max(stats.peak, stats.active)
                    try:
                        result = await handle(job)
                    finally:
                        stats.active -= 1
                if type(result) is not int or not 0 <= result <= 1_000_000:
                    raise ValueError('invalid result payload')
                stats.output_waits += int(outgoing.full())
                await outgoing.put((job, result))
                stats.output_high = max(stats.output_high, outgoing.qsize())
            finally:
                incoming.task_done()

    async def write():
        while True:
            item = await outgoing.get()
            try:
                if item is stop:
                    return
                await sink(*item)
                stats.emitted += 1  # sink returned; no durable guarantee
            finally:
                outgoing.task_done()

    try:
        async with asyncio.TaskGroup() as outer:
            outer.create_task(write(), name='sink')
            stats.tasks_created += 1
            async with asyncio.TaskGroup() as inner:
                inner.create_task(produce(), name='producer')
                stats.tasks_created += 1
                for i in range(workers):
                    inner.create_task(consume(), name=f'worker-{i}')
                    stats.tasks_created += 1
            await incoming.join()
            await outgoing.put(stop)
            await outgoing.join()
    finally:
        # Both groups have exited: no concurrent put/get. Discard queued work
        # explicitly after failure/cancellation; never report it as successful.
        for q, field in ((incoming, 'discarded_input'),
                         (outgoing, 'discarded_output')):
            while True:
                try:
                    item = q.get_nowait()
                except (asyncio.QueueEmpty, asyncio.QueueShutDown):
                    break
                if item is not stop:
                    setattr(stats, field, getattr(stats, field) + 1)
                q.task_done()
            q.shutdown()
    # Only reached on normal exit; a CancelledError from a child alone is
    # not a group failure. Contract excludes self-cancelling callbacks;
    # caller must also provide an overall deadline for stalled progress.
    if stats.admitted != n or stats.emitted != n:
        raise RuntimeError('incomplete batch')
    return stats


async def main():
    total = count = 0
    async def handle(job):
        await asyncio.sleep(.001)
        return job * job
    async def sink(job, result):
        nonlocal total, count
        await asyncio.sleep(.004)  # intentionally slow, no result list
        total += result
        count += 1
    async with asyncio.timeout(3):
        stats = await stream_jobs(24, handle, sink)
    assert count == 24 and total == sum(i*i for i in range(24))
    print(f'count={count} sum={total} {stats}')


if __name__ == '__main__':
    asyncio.run(main())
```

### 10.1 Lifecycle, contracts and failure analysis

The owner validates limits before creating queues or tasks; `Stats` is per invocation and must not be shared with another run. It exposes scalar observations even if the caller sees an exception. `handle` and `sink` must be async callbacks satisfying the documented contract; `callable()` is only initial validation, not proof that callbacks return awaitables. Result payload validation after handling rejects invalid type/range before handoff. This does not cap allocation inside arbitrary callbacks, so trusted bounded callbacks are part of the precondition.

The producer increments admitted only after a successful put. At the end it closes input admission using 3.13's graceful queue shutdown. Workers exit when that queue is drained. Their `try/finally` spans all work after retrieval, including permit acquisition, handling, validation and output put. If cancelled during any of these stages, input acknowledgement still happens exactly once. The `async with` releases a successfully acquired permit. The writer independently acknowledges each retrieved output even when sink fails. Emitted means the sink callback returned normally; it does not imply durability or exactly-once side effects. On success admitted=emitted=n, active=0, no queued discards, both queues accounted for. A successful normal run also has `peak <= min(workers, permits)`, `input_high <= capacity`, `output_high <= output_capacity`, and application child creations = W+2.

The nested groups avoid a shutdown dependency cycle: the sink runs concurrently while workers may block on output; the owner waits for the inner group before sending the output stop. The stop cannot precede remaining worker results. On failure in a worker, the inner group cancels other inner tasks and propagates; the outer group also cancels the sink. On failure in the sink, the outer group cancels the owner body, which exits the inner group and cleans up its children. An external owner cancellation propagates through both groups. Only after group teardown is it safe for the owner to drain the remaining queued input and output entries using nonblocking gets and corresponding acknowledgements. No permanent wait is introduced in that cleanup. The finally block records queued discards and closes the queues; it does not use immediate shutdown to pretend success.

`admitted - emitted` is the number of admitted jobs not confirmed emitted by the synthetic callback. Some are in the drained input buffer, some in the drained output buffer, and some were held by cancelled workers or a failed sink. The discard counters cover only the respective queued items; do not call all residual jobs discarded or infer their external side effects. For a real recoverable batch, keep a durable job ledger keyed by ID and reconcile uncertain effects. This educational pipeline is fail-fast: it raises rather than returning a partial-success list. A child ending independently cancelled is not an ordinary TaskGroup failure. Without a cooperative timeout, a worker or sink that self-cancels could leave other children waiting; such callbacks violate this contract. Supervising arbitrary callbacks and repeated cancellation is beyond the verified implementation.

### 10.2 Actual result and boundedness

```text
count=24 sum=4324 Stats(admitted=24, emitted=24, active=0, peak=2, input_high=2, output_high=2, input_waits=20, output_waits=21, discarded_input=0, discarded_output=0, tasks_created=5)
```

Expected arithmetic for 24 squares (0..23) is 23×24×47/6 = 4,324. Count 24 and total 4,324 match independently calculated values. Both queue high-water marks are 2; peak active handlers 2; total application child creations 5; no queued discards; 20 input and 21 output insertion attempts encountered full queues in the measured run. These counts can change with scheduling and are not thresholds; they are not time spent waiting. The completion-order contract is verified separately with job IDs in a small test list, not by count and sum alone (different data could produce the same aggregate). A real output sink should be incremental with explicit bounded buffering; if writing to disk could block the event loop, design safe offloading and resource ownership according to 19.08, not synchronous file writes in every worker. File 19.12 will teach asynchronous resource iterators and context managers in depth.

**Guided activity:** gate the sink with an event, fill its output queue, and release the gate once a test establishes output pressure; see §11. Next cancel the owner under the same pressure and inspect counters. For each scenario draw which stage holds which item, identify where it can suspend, and predict the terminal state. **Acceptance:** no unbounded task creation, queue or sink retention; exact results in successful runs; fatal errors propagated; no false success on cancellation; measured peaks within configuration; all owned tasks terminated before return within the cooperative fixture.

## 11. Automated verification and test integrity

Save as `test_lesson.py` in the same directory. The test suite verifies queue and semaphore contracts, ordering, counts, invalid limits, blocked input/output, cancellation, failure and deadline paths. Each `IsolatedAsyncioTestCase` owns an event loop; teardown checks all unfinished tasks except the current teardown task before unittest's final loop cancellation. This detects pending task leakage in these fixtures, not sockets, threads, native allocations or all OS leaks. Small test-only result lists provide exact independent oracles. Event-gated waits use finite enclosing timeouts; a zero-delay yield in a bounded predicate loop allows tasks to progress without relying on wall-clock ordering. Tests must not be run with assertions disabled.

```python
import asyncio
import unittest
from compare import compare, run_jobs, semaphore_cases
from queue_lab import queue_cases, shutdown_cases
from streaming import Stats, stream_jobs


async def square(x):
    await asyncio.sleep(0)
    return x*x


class Tests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        current = asyncio.current_task()
        self.assertEqual([t for t in asyncio.all_tasks() if t is not current], [])

    async def test_queue(self):
        async with asyncio.timeout(2):
            await queue_cases()

    async def test_shutdown(self):
        async with asyncio.timeout(2):
            await shutdown_cases()

    async def test_semaphore(self):
        async with asyncio.timeout(2):
            await semaphore_cases()

    async def test_comparison(self):
        async with asyncio.timeout(3):
            for n in (0, 1, 8, 12):
                for mode in ('sequential', 'eager', 'pool'):
                    with self.subTest(n=n, mode=mode):
                        results, created, peak, high, _, latencies = await compare(mode, n)
                        self.assertEqual(len(latencies), n)
                        self.assertEqual(results, [i*i for i in range(n)])
                        self.assertEqual(created, {'sequential': 0, 'eager': n, 'pool': 4}[mode])
                        self.assertLessEqual(peak, 2)
                        if mode == 'pool':
                            self.assertLessEqual(high, 2)

    async def test_roadmap_order(self):
        async def handle(x):
            await asyncio.sleep(.002 if x == 0 else 0)
            return x*x
        async with asyncio.timeout(2):
            result, high = await run_jobs([3, 0, 1, 2], handle, workers=2, capacity=1)
        self.assertEqual(result, [9, 0, 1, 4])
        self.assertLessEqual(high, 1)

    async def test_configs(self):
        async with asyncio.timeout(3):
            for n in (0, 1, 12):
                for workers, cap, output, permits in ((1, 1, 1, 1), (3, 2, 2, 2), (4, 8, 1, 1), (2, 1, 8, 4)):
                    with self.subTest(n=n, workers=workers, cap=cap, output=output, permits=permits):
                        records = []  # bounded test fixture only
                        async def sink(job, result):
                            await asyncio.sleep(0)
                            records.append((job, result))
                        stats = await stream_jobs(n, square, sink, workers=workers, capacity=cap,
                                                  output_capacity=output, permits=permits)
                        self.assertEqual(sorted(records), [(i, i*i) for i in range(n)])
                        self.assertEqual(stats.emitted, n)
                        self.assertEqual(stats.admitted, n)
                        self.assertEqual(stats.tasks_created, workers+2)
                        self.assertLessEqual(stats.peak, min(workers, permits))
                        self.assertLessEqual(stats.input_high, cap)
                        self.assertLessEqual(stats.output_high, output)
                        self.assertEqual((stats.active, stats.discarded_input, stats.discarded_output), (0,0,0))

    async def test_invalid(self):
        for kw in ({'n': True}, {'n': 1001}, {'workers': 0}, {'workers': 5},
                   {'capacity': 0}, {'capacity': 9}, {'output_capacity': False},
                   {'permits': 0}, {'stats': Stats(admitted=1)}, {'handle': None}):
            args = dict(n=2, handle=square, sink=lambda *_: None)
            args.update(kw)
            with self.subTest(kw=kw), self.assertRaises(ValueError):
                await stream_jobs(**args)

    async def test_input_backpressure_and_owner_cancel(self):
        stats = Stats()
        ready = asyncio.Event()
        gate = asyncio.Event()
        async def handle(job):
            ready.set()
            await gate.wait()
            return job
        async def sink(*_):
            self.fail('no output expected')
        async with asyncio.timeout(2), asyncio.TaskGroup() as group:
            owner = group.create_task(stream_jobs(12, handle, sink, workers=1, capacity=2, stats=stats))
            await ready.wait()
            while stats.admitted < 3:
                await asyncio.sleep(0)
            # producer has reached a full queue and cannot admit a fourth job.
            self.assertEqual(stats.admitted, 3)
            self.assertEqual(stats.input_high, 2)
            self.assertGreater(stats.input_waits, 0)
            owner.cancel()
        self.assertTrue(owner.cancelled())
        self.assertEqual((stats.emitted, stats.discarded_input, stats.active), (0, 2, 0))

    async def test_output_backpressure_and_release(self):
        stats = Stats()
        ready = asyncio.Event()
        gate = asyncio.Event()
        seen = []
        async def sink(job, result):
            ready.set()
            await gate.wait()
            seen.append((job,result))
        async with asyncio.timeout(2), asyncio.TaskGroup() as group:
            owner = group.create_task(stream_jobs(12, square, sink, workers=2,
                                                   capacity=1, output_capacity=1, stats=stats))
            await ready.wait()
            while stats.output_waits == 0:
                await asyncio.sleep(0)
            self.assertEqual(stats.output_high, 1)
            self.assertEqual(stats.emitted, 0)
            self.assertFalse(owner.done())
            gate.set()
        self.assertEqual(sorted(seen), [(i,i*i) for i in range(12)])
        self.assertEqual(stats.emitted, 12)

    async def test_output_cancellation(self):
        stats = Stats()
        ready = asyncio.Event()
        async def sink(*_):
            ready.set()
            await asyncio.Event().wait()
        async with asyncio.timeout(2), asyncio.TaskGroup() as group:
            owner = group.create_task(stream_jobs(12, square, sink, workers=2,
                                                   capacity=1, output_capacity=1, stats=stats))
            await ready.wait()
            while not stats.output_waits:
                await asyncio.sleep(0)
            owner.cancel()
        self.assertTrue(owner.cancelled())
        self.assertEqual(stats.discarded_output, 1)
        self.assertEqual((stats.emitted, stats.active), (0,0))

    async def test_worker_failure(self):
        stats = Stats()
        ready = asyncio.Event()
        cleaned = asyncio.Event()
        async def handle(job):
            if job == 0:
                await ready.wait()
                raise ValueError('synthetic worker error')
            ready.set()
            try:
                await asyncio.Event().wait()
            finally:
                cleaned.set()
        async def sink(*_):
            self.fail('no output expected')
        with self.assertRaises(ExceptionGroup) as caught:
            async with asyncio.timeout(2):
                await stream_jobs(12, handle, sink, workers=2, capacity=2, stats=stats)
        self.assertIsNotNone(caught.exception.subgroup(ValueError))
        self.assertTrue(cleaned.is_set())
        self.assertEqual(stats.active, 0)
        self.assertEqual(stats.emitted, 0)
        self.assertEqual(stats.discarded_input, 2)

    async def test_sink_failure(self):
        stats = Stats()
        async def sink(*_):
            raise OSError('synthetic sink error')
        with self.assertRaises(ExceptionGroup) as caught:
            async with asyncio.timeout(2):
                await stream_jobs(24, square, sink, stats=stats)
        self.assertIsNotNone(caught.exception.subgroup(OSError))
        self.assertEqual(stats.active, 0)
        self.assertEqual(stats.emitted, 0)

    async def test_bad_result(self):
        async def bad(_):
            return 'oversized or wrong type'
        async def sink(*_):
            self.fail('invalid data reached sink')
        with self.assertRaises(ExceptionGroup) as caught:
            async with asyncio.timeout(2):
                await stream_jobs(1, bad, sink)
        self.assertIsNotNone(caught.exception.subgroup(ValueError))

    async def test_deadline(self):
        stats = Stats()
        async def blocked(_):
            await asyncio.Event().wait()
        async def sink(*_):
            self.fail('no output expected')
        with self.assertRaises(TimeoutError):
            async with asyncio.timeout(.02):
                await stream_jobs(24, blocked, sink, stats=stats)
        self.assertEqual(stats.active, 0)
        self.assertEqual(stats.emitted, 0)

    async def test_ack_after_processing(self):
        queue = asyncio.Queue(1)
        await queue.put(5)
        gate = asyncio.Event()
        ready = asyncio.Event()
        joined = asyncio.Event()
        async def worker():
            item = await queue.get()
            try:
                self.assertEqual(item, 5)
                ready.set()
                await gate.wait()
            finally:
                queue.task_done()
        async def joiner():
            await queue.join()
            joined.set()
        async with asyncio.timeout(2), asyncio.TaskGroup() as group:
            group.create_task(worker())
            await ready.wait()
            group.create_task(joiner())
            await asyncio.sleep(0)
            self.assertTrue(queue.empty())
            self.assertFalse(joined.is_set())
            gate.set()
        self.assertTrue(joined.is_set())


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

**Observed:** 15 test methods passed; 12 comparison configurations (4 sizes × 3 modes), 12 streaming configurations (3 sizes × 4 resource configurations), 10 invalid-input subtests. Controlled full input cancellation admits three jobs (one held and two queued), emits none, drains two queued inputs and leaves zero active handlers. Controlled output cancellation discards one queued output; the held sink item is not reported emitted. Slow sink release verifies all 12 job IDs and values. Worker failure asserts sibling cleanup and nested group type; sink failure asserts propagation and active count restored. The deadline fixture intentionally blocks the cooperative handler and observes TimeoutError. Queue acknowledgement test demonstrates that empty is not joined: a worker holds one retrieved item, and join waits for acknowledgement. All tests finish before teardown's pending-task check. Some cases, such as independent self-cancellation, repeated cancellation, in-flight immediate shutdown and noncooperative handlers, are not exercised; do not infer coverage from passing these tests.

**Independent negative control:** copy these four scripts into a separate temporary directory. Change only the ordered return expression in `run_jobs()` to iterate `reversed(range(len(results)))`. Run the original unchanged tests there. The test must fail on non-palindromic expected outputs; if not, inspect the oracle rather than weakening the contract. Restore the correct source or return to the original directory, rerun all tests, and record both exit statuses. The authoring run's mutation produced three failures (two comparison subtests and the roadmap-order test), and the unmodified suite passed again. This is one test-integrity check, not exhaustive mutation testing. Never delete, skip, mock away, or weaken a test solely to make a generated solution pass.

## 12. Troubleshooting and operational diagnostics

| Symptom | Investigate | Corrective action and evidence |
|---|---|---|
| Queue grows without bound | Is `maxsize` positive? Is upstream storing a list of tasks? | Validate configuration, cap source, count created tasks and input high-water. |
| Active requests exceed limit | All calls use same intended semaphore? Early release? Offloaded work? | Centralize permit owner, wrap complete resource use, independently count actual work and test cancellation. |
| Queue empty but join hangs | Retrieved item still running or missing `task_done()` | Trace get/ack pairs, capture task stacks, verify failure and sentinel paths. |
| Queue join returns but output missing | Immediate shutdown, acknowledgement before success, or sink still working | Compare admitted/emitted/abandoned counts and sink completion; use explicit business ledger. |
| Producer stuck while workers exited | Worker failure or independent cancellation; bad sentinel count | Inspect task group failures; finite deadline; cancel/await remaining owners and drain explicitly. |
| Output retention grows | Eager result collection, unbounded reorder or sink buffer | Bound output queue, incremental sink, cap reorder window or use completion-order contract. |
| High latency with spare workers | Permit bottleneck, transport pool, quota or slow sink | Measure permit/queue/sink waits separately; tune only bottleneck with evidence. |
| CPU spike or missed heartbeats | Blocking source iteration, CPU-heavy callback or busy polling | Review 19.08; offload appropriate work with its own lifetime limits; measure responsiveness. |
| `QueueFull` / `QueueEmpty` unexpectedly | Nonblocking operation used without policy | Treat as explicit admission or retrieval decision; wait with deadline if required. |
| `QueueShutDown` | Producer attempted after admission closed or consumer drained queue | Verify lifecycle; do not reopen same queue or silently retry after shutdown. |
| `ValueError` on semaphore/ack | Over-release or acknowledgement imbalance | Establish successful-acquire/get ownership before finally; reproduce with negative test. |
| Unexpected cancellation | Client deadline, task-group failure or explicit owner cancel | Preserve cancellation, inspect grouped failure at owner, classify work not confirmed complete. |

Debug in a local reproduction. Use task names, `asyncio.all_tasks()`, `Task.get_stack()` or `Task.print_stack()` for suspended tasks, asyncio debug mode, monotonic timestamps and structured safe counters. Stacks show suspension, not proof of deadlock. Check whether the owner is waiting for `join` while consumers are waiting on an output queue whose sink is not running. Reduce to two workers and one-slot queues; gates expose the causal sequence. Instrument producer admission, handler entry/exit and sink completion with job IDs rather than payloads, secrets or raw provider prompts. Avoid synchronous logging or unlimited event history inside hot paths; use bounded sampling or a bounded nonblocking diagnostic sink. Never inspect or terminate another tenant's tasks or processes. A hung cooperative fixture should be cancelled within the outer deadline; an uncooperative or loop-blocking fixture requires its disposable-process watchdog. Do not claim complete OS resource-leak detection from pending-task checks.

## 13. Engineering decisions, real-world applications and compatibility

| Application | Design and important constraint |
|---|---|
| Backend service fan-out | Small finite task groups for fixed downstream dependencies; use a shared bounded admission pool for large batches, per-request deadlines and tenant budgets. |
| Data ingestion / RAG extraction | Stream bounded record IDs through workers, cap decoded payload sizes, send results to an incremental sink; avoid reordering that retains the whole corpus. |
| LLM API client | Separate request concurrency, client connection budget, request/token-rate limits and output-size limits; include retry attempts in the budget. Use mocks/local synthetic work for labs. |
| Batch inference | Bound CPU preprocessing, GPU admission and output separately. Async I/O alone does not accelerate model computation; GPU batching and memory are separate constraints. |
| ML/MLOps pipeline | Apply queue backpressure to data validation and artifact upload; preserve failed record IDs and a commit protocol. Use durable systems when loss is unacceptable. |
| Agent tool orchestration | Cap total tool calls, concurrent calls, downstream side effects, deadlines and per-agent memory; cancellation is not proof a remote tool stopped. |
| SRE / infrastructure | Observe admission rejection, queue residence, active count, sink latency, deadline expiry and shutdown time; alert on sustained saturation rather than increasing every limit. |
| Distributed worker service | Local asyncio primitives govern only one loop; use explicit global quotas, durable broker acknowledgements, idempotency and authorized resource ownership. |

A bounded worker pool costs more code than a small eager TaskGroup. A single output writer simplifies ownership and ordering of writes but can be a bottleneck; adding writers may require a safe merge or partitioned storage. Completion-order output is simpler and memory-conscious; ordered output is valuable only with an explicit bounded reorder strategy. A large queue may smooth bursts at the cost of higher latency and memory. A small queue applies pressure earlier but may leave workers idle for bursty producers. Select and measure, rather than maximizing worker count. For LLM providers, quotas, token pricing and usage are separate operational concerns; no provider requests or cost estimates are needed for this local lesson.

| Feature | Python 3.12 | Python 3.13 | Python 3.14 |
|---|---|---|---|
| `asyncio.Queue` / `Semaphore` / `BoundedSemaphore` | Yes | Yes | Yes |
| `TaskGroup`, `timeout()` | Yes (introduced 3.11) | Yes | Yes |
| `Queue.shutdown()` / `QueueShutDown` | No | Yes | Yes |
| Sentinel-based drain | Yes | Yes | Yes |
| Native async queue methods accept `timeout=` | No | No | No |
| asyncio primitives safe for arbitrary cross-thread use | No | No | No |

Use supported public APIs and version checks before adopting the new shutdown interface. The lesson's code requires 3.13+; only CPython 3.13.5 was executed for the recorded experiments. Do not infer free-threaded behaviour from this conventional build, or assume all event-loop implementations have identical timing. The standard-library APIs are intended for async tasks on a loop; free-threaded execution does not automatically make them thread synchronization primitives. Test platform-specific dependencies and runtime build in your deployment environment.

## 14. Independent practical exercises

Use CPython 3.13, standard library, disposable local directory, no network or credentials, at most 4 workers, 8 input and output slots, 32 bounded synthetic records per first run, 2–3 s cooperative scope and 20 s external watchdog where available. For every exercise, record an interface contract and diagram, baseline and proposed change (where timing is relevant), independent oracle, positive/boundary/negative/failure tests, commands and actual results, resource limits, ownership and stopping conditions. First solve without AI. Graduated hints are deliberately not full solutions. Use a bounded fixture if collecting test evidence; never deliberately allocate millions of tasks. The solution code in labs is for guided study, not a substitute for these independent deliverables.

### Exercise 1 — Limited document lookup (beginner–intermediate)

**Purpose:** distinguish tasks and active work; associated §§3,5,9. Implement `async lookup_all(ids, *, workers, capacity, permits)` returning ordered `(id, score)` for a finite set of at most 32 unique integers (0..100). Simulate independent waiting and compute `score = id + 7`; one fixture should complete out of order. Compare a sequential baseline, eager tasks with permits and fixed workers, preserving output order and equivalent work. Reject invalid resource limits, duplicate IDs and oversized finite input before scheduling; never create a task for every record in the fixed implementation. Report total child creations, observed high-water, active peak, batch duration, throughput, per-region median latency. Run five alternating repetitions with same input and delay; no speedup threshold. Hints: first model job ID versus sequence index; next place permit around lookup only; finally count application tasks at creation and retain results by index. Include empty input, one item, full queue, injected unexpected error and cleanup tests. Deliver script, tests, trace and comparison. **Acceptance:** exact independent expected results, peak ≤ min(W,P), queue high ≤ Q, task count W+1 independent of N for the selected design, failure propagates without unfinished owned tasks. Explain finite result retention and why not to extend the batch cap arbitrarily.

### Exercise 2 — Slow writer and incremental aggregation (intermediate)

**Purpose:** demonstrate propagated backpressure; associated §§4,6,10. Design a lazy finite producer of up to 32 small immutable records, two workers, input queue of two and output queue of one. The sink computes a count and sum of a specified deterministic transformation and retains no result list. Use a gate to hold the sink, wait for a proven full output queue, then release and verify all results using an independent bounded test fixture (do not rely on the sum alone). Measure peak active handlers, both queue high-water marks and how many put attempts encounter full; compare sink delay 1 ms versus 5 ms in five repetitions, record end-to-end durations and limitations. Test empty input, invalid limits/payload, output cancellation and sink failure. Hints: start sink concurrently, stop it only after producers/workers finish; ensure one acknowledgement per successful get; ensure you cannot wait for an input join while no sink consumes. Deliver diagram, implementation, tests and measurement table. **Acceptance:** input/output bounds, constant application task count, no unbounded retained collection, exact job-ID coverage on success, explicit incomplete accounting on abort, owned tasks terminate. If you require ordering, write the additional buffer contract before coding.

### Exercise 3 — Failure-aware admission and shutdown (intermediate–advanced)

**Purpose:** apply §§4.3,10.1,12 and 19.09–10. Build a fail-fast pipeline with a fixed total deadline. Define typed outcomes for accepted, confirmed, failed, abandoned queued, and uncertain/held work. Use up to 12 integer jobs; store bounded per-job outcomes in this exercise (do not claim streaming memory). Gate one worker and cause another worker to raise a dedicated ordinary domain error. Verify producer cancellation while input is full and sink cancellation with output full. Compare graceful drain after closing admission versus explicit abort; no actual external side effects. Simulate a sink error after recording a local attempt and mark its effect uncertain, not automatically retryable. Hints: separate queue acknowledgement from business outcome; use the owner to reconcile after all child tasks finish; use a fresh queue for new work; use an absolute deadline. Include test for expiry, extra acknowledgement rejection, no accepted work after closure and correct residual accounting. Deliver failure-state diagram, code, tests, bounded diagnostic records and recovery explanation. **Acceptance:** every admitted job assigned exactly one explicit terminal policy state; rejected work separate; unexpected errors/cancellation not suppressed; all owners exit within fixture bounds; no phantom successful write. A persistent ledger and repeated cancellation recovery remain separate advanced work.

### Exercise 4 — Capacity budget and LLM retrieval design (advanced foundations)

**Purpose:** resource-limit selection and engineering reasoning from §§5–6,13. Design an offline simulator for a synthetic document retrieval service with 24 bounded jobs, 3 workers, independent permits, input/output caps, and a simulated provider accepting at most an explicitly defined rate (for example 10 starts per second over a stated window). No real provider calls. Design an admission policy using a monotonic fake clock for deterministic rate tests; count retries as new starts if your policy allows them; do not implement retries without a separate safety contract. Model 1 and 2 permit configurations, then compare expected versus actual simulated peak and admitted starts per interval. Show one case where increasing queue size only increases backlog and one where slowing the sink throttles the source. Hints: rate is a time-based state machine distinct from semaphore; separate fake clock policy test from real timing; keep metric sample size bounded. Deliver design record specifying job, byte, connection, concurrency, rate, token-estimate, deadline and tenant budgets; tests for burst, boundary, timeout, oversize and cancellation; explain how a real transport and durable sink would change assumptions. **Acceptance:** independently verified resource bounds and rate-policy invariant under your stated window rule, no network or cost, explicit uncertainty and reason for rejected optimization. Full HTTP connection and rate-limit service integration is not required here.

## 15. Knowledge assessment, evidence and mastery gate

Answer without AI or running the supplied code first. Then execute your own minimal fixture where relevant and explain discrepancies.

1. Why does `Semaphore(2)` not prevent creation of 100,000 task objects?
2. What is the meaning of `Queue(maxsize=0)`? What does a positive capacity limit and what does it not limit?
3. Explain how `put()` and `get()` suspend and resume. Why does `await put` not always yield?
4. Given two queued items and one retrieved unacknowledged item, what are qsize and unfinished count?
5. Why must task_done follow only a successful retrieval? Include cancellation while waiting for `get()`.
6. Why is `join()` not a business-success report, especially following immediate shutdown?
7. How do graceful shutdown and sentinel-based shutdown differ? How many sentinels for three workers in the specimen?
8. Explain why `BoundedSemaphore` can detect an extra release and why it is not a complete ownership verifier.
9. With W=4, P=2, Q=8 and R=4, how many active handlers can the pipeline have? How many application child tasks? Explain the additional held items outside buffers.
10. Why do connection limits and request-rate limits differ? Give a numerical example of one semaphore with different operation durations.
11. Why can a slow sink stall a producer even if downstream operation permits remain available?
12. How does TaskGroup handle ordinary child failure? Why is independent child cancellation a separate problem?
13. Explain why finite ordered results in `run_jobs()` are not streaming memory boundedness.
14. A batch of 20 completed jobs takes 100 ms. Compute throughput, then explain why this does not establish individual latency or provider capacity.
15. How would you independently prove that queue and task bounds hold, the ordering test detects a defect, and cancellation has not been converted into false success?

**Evidence record** (copy into your own notes): exact source revision; OS/architecture/CPU visibility/quota/memory limit; Python version/build and GIL state where available; dependency list; execution commands; resource configuration and timeout; input size and payload contract; expected invariants and independent oracle; actual stdout/stderr/exit status and test counts; raw measurements and units/boundaries; normal/failure/cancellation trace; task cleanup observations; known unverified paths; one independently implemented modification and unchanged-test negative control; architecture trade-off and rejected alternative. Separate actual observation from theoretical bounds. Keep only synthetic identifiers in evidence. Do not edit output logs to match desired results; record failures and corrective changes.

**Proposed mastery gate** (lesson-level, not the official module completion gate): at least 12/15 correct conceptual answers, with questions 1, 5, 6, 9, 10, 12 and 13 mandatory correct; reproduce labs and all tests; complete Exercises 1–3 independently and document Exercise 4's design and deterministic policy test; demonstrate one meaningful modification without AI and defend it line by line. Mandatory: demonstrate correct job accounting, independently verified resource bounds, cancellation propagation, bounded output and no unfinished owned tasks in the tested fixture. If any mandatory invariant fails, remediate and retest regardless of score. Explain the limitations of local testing. For AI-assisted coding, predict the behaviour before asking for help; inspect the diff, verify package provenance (none needed here), run the unchanged tests, add a boundary test, and reimplement one core loop unaided. Do not accept AI-generated resource-limit claims without evidence. Learner mastery requires your own submitted results, not the fact that the reference code passes.

## 16. Summary and curriculum handoff

A bounded async design requires independent control of task creation, queue entries, active operations, bytes, downstream resources, output retention and time. The producer–consumer pattern provides a natural place to apply backpressure. A semaphore protects a chosen region; it neither controls the total task count nor implements a rate limit. Acknowledgement, successful processing and durable external effects are distinct. Use structured ownership, graceful drain when possible, explicit abandonment on failure, and evidence-based capacity selection. Verify limits by controlled full-buffer and failure tests rather than inferring them from a small timing benchmark.

Next scheduled topic: `12-async-iterators-generators-and-context-managers.md` in the same subcategory. It will develop resource-owning async iterators, generator closure, `async with`, and exit-stack patterns that make the producer and sink more composable. Do not advance until the lesson mastery evidence and applicable curriculum approval requirements are met. Full HTTP client and network policies follow in 19.13; shutdown and resource-leak tests in 19.15; allocation profiling and throughput trade-offs in Module 21.
