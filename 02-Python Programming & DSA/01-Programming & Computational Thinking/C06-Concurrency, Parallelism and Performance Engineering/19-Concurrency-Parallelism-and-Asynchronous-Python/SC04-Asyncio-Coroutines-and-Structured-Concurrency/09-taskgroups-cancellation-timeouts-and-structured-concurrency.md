# 19.09 — Task Groups, Cancellation, Timeouts and Structured Concurrency

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C06-Concurrency, Parallelism and Performance Engineering  
> **Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
> **Subcategory:** SC04-Asyncio-Coroutines-and-Structured-Concurrency  
> **Scheduled position:** 11/37 category; 11/21 module  
> **Runtime baseline:** CPython 3.13; standard library; Python 3.14 comparisons are explicitly labelled.  
> **Estimated study time:** 5–7 hours, excluding prerequisite repair.

## 1. Purpose and learning outcomes

Imagine an application that must retrieve a customer's account information, preferences and recent transactions before producing a response. It schedules all three operations concurrently. One operation fails because the service is unavailable. The caller has a two-second budget. What happens to the other two operations? Who waits for their cleanup? Can their results be trusted? What if the user closes the browser during retrieval? Does the request timeout mean the remote system stopped working?

This lesson addresses the ownership and lifecycle side of concurrency. Previously you learned how to schedule tasks and prevent blocking the event loop. Scheduling is only the beginning: a reliable application must define which scope is responsible for the tasks, when that scope can finish, and how success, failure, cancellation and deadline expiry are communicated. Structured concurrency makes these relationships explicit.

By the end, independently demonstrate that you can:

- Explain the difference between a coroutine, a task, its owner and the scope that joins it.
- Use `asyncio.TaskGroup` to schedule a finite group and retrieve all successful outcomes after scope exit.
- Trace ordinary child failure, body failure, independent child cancellation and external owner cancellation.
- Implement cancellation-aware cleanup without swallowing `CancelledError` or hiding unexpected faults.
- Compare a task group against `gather()` with its default and exception-collecting policies.
- Use `timeout()`, `timeout_at()` and `wait_for()` correctly; distinguish a cooperative deadline from forced termination.
- Propagate one monotonic absolute deadline across a multi-stage operation; explain nested timeout ownership and remaining-budget arithmetic.
- Choose between fail-fast and explicitly classified per-job outcomes; test correctness and lifecycle, not just completion.
- Produce evidence of cleanup before the test runner closes the loop, and explain the limits of that evidence.

Study sequence: prerequisites → task ownership → cancellation → deadlines → failure policies → controlled laboratories → independent implementation → assessment. Do not advance based on reading alone.

## 2. Prerequisites and readiness

| Prior topic | Needed here | Readiness action |
|---|---|---|
| [19.07 — Event loop, coroutines, tasks and futures](07-asyncio-event-loop-coroutines-tasks-and-futures.md) | Task state, ownership, suspension, result retrieval | Explain why calling an async function does not schedule it. |
| [19.08 — Avoiding blocking](08-async-await-and-avoiding-blocking-the-event-loop.md) | Loop responsiveness, thread offload limitations | Explain why cancelling an offload waiter need not stop a thread. |
| C03 context managers | Enter/exit protocol and `try/finally` | Explain when a finally block executes. |
| C05 timeout/retry and measurement | Error classification, monotonic timing | Calculate remaining budget after two stages. |
| C02 exceptions and C06 19.05 synchronization | Exception hierarchy and events | Distinguish a controlled event from a sleep-based timing assumption. |

Readiness check (answer without AI first): (1) What is the result of calling `task.result()` on an unfinished asyncio task? (2) Why might an `await` not suspend? (3) Why is a synchronous network call inappropriate in a loop thread? (4) What information is lost if an exception is replaced with `None`? (5) What is the difference between cancelling a future and proving that work has stopped? If you cannot answer, review the corresponding predecessor. Expected concepts: InvalidStateError; ready awaitables may complete inline; blocked loop; lost error type/context and ambiguity with a legitimate result; cancellation is a request, termination is an observed state.

## 3. Ownership and structured concurrency from first principles

### 3.1 The lifetime problem

An operating-system process can outlive a function invocation. So can an asyncio task. If a function calls `asyncio.create_task()` and returns immediately, that task may still be running. If nobody retains a strong reference, observes its result, cancels it on shutdown or waits for it, the application no longer has a reliable way to account for the work. A task might also disappear if there is no strong reference to it; the event loop alone is not a reliable ownership container. This is different from concurrency itself being unsafe. It is the absence of an explicit ownership protocol that creates the problem.

Structured concurrency arranges task lifetimes into scopes. A parent operation owns a group of child operations and does not leave that scope before the children have reached terminal states. The scope becomes a natural place to handle failure, cancellation and resource release. Think of a context manager for a file: resources must not outlive the owner unexpectedly. A TaskGroup is an asynchronous context manager for child tasks rather than a generic resource manager.

```text
Request scope (owner)
  enter TaskGroup
  +-- retrieve A -------- return A
  +-- retrieve B -------- return B
  +-- retrieve C -------- return C
  exit TaskGroup (all owned tasks terminal)
  validate and assemble outputs
  return request result
```

The scope owns only the tasks registered with it. An unrelated `asyncio.create_task()` called inside a child is not automatically part of the group. A child that starts another task must use a nested group or an explicit ownership arrangement. An application-level background supervisor may deliberately own work beyond one request, but that must be a separate, documented lifecycle with bounded admission, error reporting and shutdown. Do not implement it as forgotten tasks.

### 3.2 TaskGroup API and execution phases

| Phase | Action | What the owner knows |
|---|---|---|
| Entry | `async with asyncio.TaskGroup() as group:` | Group is active. |
| Admission | `group.create_task(coro, name=...)` | Task registered with group; return value is a Task. |
| Execution | Children run cooperatively | They may finish in any permitted order. |
| Exit | Implicit asynchronous join | All registered tasks have reached terminal state before successful or exceptional exit. |
| Result | `task.result()` after successful exit | Value, or cancellation if that child ended cancelled. |

A group is not a reusable executor and is not an automatic worker limiter. A finite collection of eight tasks means at most eight application child tasks are admitted by that collection; it does not mean the group globally enforces eight tasks across the process. Additional work created by the handler is outside the contract unless separately owned. A group may accept additional tasks while it is still active and waiting for children, but not once completed or aborting. In 3.13 a coroutine passed to an inactive group's `create_task()` is closed and a RuntimeError is raised. Earlier versions need care to avoid unawaited coroutines; don't intentionally submit outside the scope. Do not depend on private task-group fields.

### 3.3 Normal success, ordinary failure and body failure

Normal exit waits for every child. Result order is your interface choice, not completion order: retain task handles in input order and read their values after the group. Do not call `result()` prematurely. If any child fails with an ordinary exception, the group requests cancellation of unfinished siblings, stops new admissions, and waits for them to finish. If the body of the async-with is still executing, the owner is also interrupted internally so it can proceed to exit. Once teardown is complete, the group raises the aggregated non-cancellation exceptions. It does not silently convert them to successful results. If the body itself raises an ordinary exception, it triggers comparable cleanup and that exception is included in the group. A body cancellation instead normally propagates cancellation, subject to concurrent failures.

```text
Owner       child A (waiting)       child B
  |              |                     |
  |              +-- entered ---------->|
  |              |                     +-- raises ValueError
  |<--------- group detects failure ---+
  |              <--- cancel request   |
  |              +-- finally (cleanup)|
  |              +-- cancelled         |
  +-- exit only after all terminal
  +-- ExceptionGroup containing ValueError
```

This is fail-fast in *detection and cancellation initiation*, not necessarily in elapsed return time. Some other children may already have finished, may fail during cleanup, or may never start. Do not assume that every possible failure will appear. If multiple ordinary errors reach the group, an ExceptionGroup can contain them, potentially nested. BaseExceptionGroup can represent broader failures; KeyboardInterrupt and SystemExit have special handling: siblings are cancelled and joined, then the original interruption is re-raised instead of the usual group. File 19.10 owns detailed matching, splitting and `except*` syntax; here the important concept is preserving error information.

### 3.4 A cancelled child is not an ordinary failed child

If a child ends with `CancelledError`, its cancellation alone does not trigger the ordinary failure cascade. Peers can still complete, and the group may exit normally. The cancelled task has no ordinary result: retrieving it raises `CancelledError`. If your interface requires one result per job, verify every task outcome before declaring success. In the batch laboratory a cancelled child makes the batch fail to return a success list. A different application may use a documented `cancelled` domain outcome, but must never accidentally swallow owner cancellation or report a cancelled job as successful.

## 4. Cooperative cancellation and resource cleanup

### 4.1 What `cancel()` actually means

Calling `task.cancel()` asks the event loop to deliver `CancelledError` into the coroutine at an appropriate opportunity. A pending await is often that opportunity; already completed awaits need not suspend. A loop blocked by synchronous work cannot dispatch cancellation promptly. A task may finish before the request is delivered, or a coroutine may catch and suppress the exception. Thus a true return value from `cancel()` is not proof of termination. `task.done()` means a terminal outcome exists; `task.cancelled()` tells you cancellation was the terminal outcome. `task.cancelling()` counts cancellation requests minus withdrawals, not completed cancellations. Application code should not normally manipulate the cancellation count using `uncancel()`.

`asyncio.CancelledError` derives from `BaseException` (since 3.8), not `Exception`. Catch specific domain exceptions for normal error policies; a broad `except Exception` does not catch asyncio cancellation but can still hide programming faults. Avoid a blanket `except BaseException` in ordinary application logic. A narrow catch for cancellation may add diagnostics and then re-raise. Never transform every cancellation into a successful default. TaskGroup and timeout scopes depend on cancellation semantics; suppression can cause unexpected behaviour. `concurrent.futures.CancelledError` from synchronous executor futures has a different hierarchy.

### 4.2 Resource ownership and cleanup order

For an operation that acquires a resource, establish its cleanup immediately after acquisition. A `try/finally` covering the owned resource releases it on ordinary return, exception or delivered cancellation. If a cancellation occurs before a coroutine begins, its body and finally block have not executed; the owner of any pre-acquired resource must release that resource. Do not transfer ownership by creating a task and assuming the body has started. A readiness event can confirm that the ownership handoff has happened. Prefer an async context manager for a resource with an established enter/exit protocol.

A robust resource nesting rule is: acquire parent resources → start child group using those resources → exit group, including child cleanup → close parent resources → propagate outcome. Closing a client before the children finish can cause secondary errors. Releasing a shared connection before a pending operation stops may corrupt the next operation. A group joins the *registered tasks*, not every remote request, thread, process, callback or side effect that they initiated. See 19.08 for offload ownership and 19.15 for broader shutdown testing.

A finally block can itself contain awaitable cleanup. After one cancellation has been delivered, it is commonly possible to await cleanup, but further cancellation can interrupt it. `finally` is an attempt to run the cleanup, not a magic shield from subsequent failures or process termination. Prefer short, idempotent cleanup; arrange an independent owner or escalation policy for resources whose closure cannot safely be interrupted. If cleanup raises, preserve that diagnostic rather than pretending normal success; it can replace the in-flight exception or appear as another group member. The labs deliberately test single cancellation and finite cleanup; repeated cancellation and failing asynchronous cleanup are independent design concerns, not verified general guarantees.

### 4.3 Shielding and external cancellation

`asyncio.shield(aw)` protects the awaited operation from cancellation originating from its awaiting task. The caller can still receive `CancelledError`; the operation may continue and needs a strong reference and a responsible owner. Direct cancellation of that operation still works. Shielding is not a cleanup guarantee and does not make work immune to process shutdown. Use it only with explicit lifetime accounting and a bounded recovery policy. The examples do not use shielding; do not insert it indiscriminately to make tests pass.

External cancellation is a caller's request to stop the owner. When the owner is inside a TaskGroup, the group cancels and awaits its children before propagating cancellation (ordinary simultaneous failures complicate the final exception). In 3.13 handling of simultaneous internal/external requests and cancellation counts was improved. When an external cancellation coexists with a group failure, the group can raise its aggregate and arrange for cancellation to be delivered again on a later await. Do not write business rules that assume a fixed ordering between simultaneous errors and cancellations. The exact dual-failure cases are not exercised in the laboratory.

## 5. Timeout semantics and deadline propagation

### 5.1 Duration versus deadline

A duration is a quantity of time such as 2 seconds. A deadline is an absolute point on a clock: `loop.time() + 2.0`. The event loop clock is monotonic and its origin is unspecified; don't compare it with Unix epoch timestamps or wall-clock calendar times. A timeout is a policy implemented by arranging cancellation, not a guarantee of immediate termination at the requested time. Timers may run late when the loop is busy. Cleanup may take additional time. Blocking synchronous work may delay detection entirely. A remote server may already have accepted the operation, even if its client stopped waiting.

| API | Meaning | Expiry and ownership |
|---|---|---|
| `asyncio.timeout(seconds)` | Relative budget for an async context | Cancels current task; translates its own cancellation to built-in TimeoutError at context exit. |
| `asyncio.timeout_at(when)` | Absolute loop-clock deadline for scope | Same mechanism, suitable for sharing an end-to-end budget. |
| `asyncio.wait_for(aw, seconds)` | Wait on an awaitable for a relative duration | Requests cancellation on expiry and waits for cancellation/cleanup; may exceed nominal timeout. |
| `asyncio.wait(tasks, timeout=...)` | Wait for a set of tasks/futures | Returns done and pending sets; timeout does not automatically cancel pending. |
| `asyncio.shield(aw)` | Decouple cancellation of awaiter from awaited work | Caller can stop waiting while work persists; explicit owner required. |

In 3.13, `wait_for` on a positive timeout uses a timeout scope internally; don't depend on whether a coroutine argument gets a new Task. Supply an explicit task if identity/ownership matters. A nonpositive `wait_for` may cancel an unfinished awaitable before its body starts. With `timeout(0)` or a deadline already in the past, cancellation is scheduled for a later loop iteration, so immediate synchronous code may complete first. `None` disables the respective timeout. The lab forbids unlimited business deadlines even though the API supports them.

### 5.2 Where to catch timeout errors

Correct pattern (pseudocode, not a standalone script):

```text
try:
    async with timeout(budget):
        await operation()
except TimeoutError:
    record_deadline_failure()
```

The expiration is converted at the context manager boundary. Inside that boundary the coroutine normally sees `CancelledError`, not the translated `TimeoutError`. Catching and suppressing cancellation inside defeats the translation and may cause the scope to appear successful. An application can also raise a built-in TimeoutError itself; therefore the type alone does not prove that a particular timeout scope expired. If appropriate, retain the scope object and inspect `expired()` for diagnostic context; do not automatically reclassify an unrelated error. `when()` reports the configured deadline, `reschedule(when)` changes it before expiry, and `expired()` indicates that the timeout triggered. Use rescheduling only when your policy explicitly allows a changed budget. In the lab it is used to deterministically arm expiry after an operation has entered, not to extend an end-to-end service budget.

`wait_for()` can return a value if the awaited operation catches cancellation and returns; it can also propagate a different exception raised during cancellation cleanup. This is another reason to avoid treating timeout as a hard kill. The lab uses a cooperative task with a known cleanup delay and does not suppress cancellation.

### 5.3 One budget across several stages

Suppose a request has 200 ms total. Authentication takes 35 ms, retrieval takes 90 ms, and assembly needs up to 40 ms. At the start, set `D = loop.time() + 0.200`. Before retrieval, remaining budget is approximately 165 ms; before assembly, 75 ms; after assembly, 35 ms. Those figures are illustrative, not measured. The equation is:

```text
remaining_seconds = max(0, deadline - loop.time())
child_deadline = min(parent_deadline, loop.time() + per_stage_cap)
```

A new 200 ms relative timeout for each of three stages could allow about 600 ms of waiting (plus overhead/cleanup), violating the overall budget. Instead pass the same D to each stage and configure its local cap as the earlier of D and the stage-specific deadline. Check remaining budget before admitting more work or retrying. Reserve a cleanup margin if the user-facing response deadline must include teardown: a 200 ms budget with a planned 30 ms cleanup reserve leaves an illustrative 170 ms admission/work window. This reserve is a policy, not proof of an upper bound. A deadline originating in another host must be converted according to a defined clock/protocol; do not transmit a raw `loop.time()` value as if globally meaningful.

### 5.4 Nested timeout ownership

A parent can use a two-second outer scope and a short per-operation inner scope. If the inner scope triggers first, the outer may remain active and the owner can decide whether recovery is allowed. If the outer scope expires while inside the inner scope, the cancellation should propagate out of the inner scope until the outer boundary translates its own expiry. Catch outside the correct boundary. Do not assume a `TimeoutError` always identifies the inner scope; correlate scope identity, configured deadlines and errors. Simultaneous expiry and unrelated external cancellation deserve separate tests. The labs verify inner-only and outer-only expiry and external cancellation before the deadline, not simultaneous races.

### 5.5 Timing reasoning and measurement

If a 10 ms `wait_for` timeout initiates cancellation and the child's cleanup performs another 20 ms of cooperative work, then observed time-to-return may be approximately 30 ms plus scheduling overhead. Measure from immediately before waiting until the exception is received; do not label the entire interval as timer error. Record whether cleanup happened before return. The same model applies to a group: deadline expiry → child cancellation → slowest remaining cleanup on the critical path → scope exit. Cleanup may overlap; don't simply sum all cleanup durations unless sequential execution is established. Use monotonic time, retain raw samples and separate work time from cancellation-to-terminal latency. There is no benchmark target in this lesson; correctness is the first objective.

## 6. TaskGroup versus gather and failure policies

| Case | TaskGroup | `gather()` default | `gather(return_exceptions=True)` |
|---|---|---|---|
| All succeed | Joins children, explicit result handles | Ordered list | Ordered list |
| Ordinary child failure | Cancels unfinished siblings, joins, raises group | Propagates first observed exception; other tasks keep running | Waits for all and returns exceptions as entries |
| Child cancellation | Not ordinary cascade; peer may finish | Treated as child CancelledError; other children not automatically cancelled | Cancellation represented in result list |
| Owner cancels pending scope/aggregate | Cancels children and waits for teardown | Cancellation of pending gather propagates to unfinished awaitables | Same cancellation propagation |
| Failure cleanup | Scope owns its children | Caller must plan ownership and observation | Caller must inspect every returned entry |

When default gather already finished exceptionally, calling `gather.cancel()` afterward does not cancel surviving children. Keep child references and explicitly cancel and retrieve outcomes if your policy needs abort. Do not rely on `asyncio.run()` cleanup at the end of a script as proof that your function cleaned up. It may hide a sibling that was still running when your function returned.

Use TaskGroup for a request whose subtasks share a lifecycle and an unexpected failure should abort the operation. Use gather for an intentionally flat collection with defined ownership and result handling, or collect specific domain failures inside a task group. The latter often combines a predictable lifecycle with controlled partial results. Exception objects returned by gather are not ordinary successful values; classify them and preserve diagnostics. Avoid returning a mixed untyped list of values/errors to a caller that assumes every element is valid.

**Fail-fast versus partial results:** An unavailable optional record might be an expected domain case; encode `missing` explicitly. A programming bug, invalid response schema, or infrastructure fault that violates your batch contract should propagate. A cancelled child is neither a missing record nor success. Side effects completed before cancellation are not rolled back by a group. Any retry of a potentially side-effecting operation must consider idempotency, a bounded attempt count and remaining deadline. The lesson's synthetic lookup is read-like; no external retry or transactional guarantees are implemented.

## 7. Controlled practical environment and safety

All exercises use standard-library asyncio and synthetic data. No external requests, real credentials, paid services or production processes. Use a fresh directory containing the four exact script names below. Use CPython 3.13 conventional build for the baseline; 3.14 is a documented comparison. The APIs principally exist from 3.11; the inactive-group closure assertion specifically requires 3.13+. A normal laptop with a working Python installation suffices for these small workloads. Do not run these examples in an existing event-loop thread using nested `asyncio.run()`; in notebooks use separate script execution or top-level await adapted deliberately. No custom task factory required.

```sh
python --version
python -m py_compile ownership.py deadlines.py batch.py test_lesson.py
python -X dev ownership.py
python -X dev deadlines.py
python -X dev batch.py
python -X dev test_lesson.py
```

On Linux with GNU coreutils, use `timeout -k 2s 20s python -X dev ownership.py` and equivalent commands for the others as an outer laboratory watchdog; it is a process-level safety measure, not the application timeout API. On systems without GNU timeout, use a separate terminal or trusted test runner with an external 20-second limit. Stop only the disposable process you started if it stalls. Do not kill unrelated processes. Ordinary laboratory waits use events with outer two-second limits where applicable; immediate expiry tests use controlled deadlines. The largest supplied batch creates eight direct child tasks, inputs contain at most eight integers and outputs contain at most eight small outcome objects. No indefinite retry, unbounded task creation, network or file payloads. The maximum is a per-call contract, not global control over arbitrary handlers. Use `python -X dev` and inspect warnings. Keep a copy of original scripts and write independent tests separately; do not use `-O` because it disables demonstration assertions.

Environment of the recorded run: CPython 3.13.5, Linux x86-64, conventional GIL enabled, five visible logical CPUs, CPU quota four CPU equivalents and 4 GiB container memory limit. This is context, not a required learner machine specification. Actual memory and CPU consumption were not measured. All scripts are runnable from the same directory. Each lab states its theory, requirements, expected and observed outputs and modification task; leave independent extensions unsolved until you attempt them.

## 8. Guided laboratory A — ownership, fail-fast and gather

**Level:** beginner–intermediate. **Theory:** §§3–4,6. **Prerequisites:** create_task, Event, exceptions, async context managers. **Objective:** distinguish child, group and owner outcomes. **Contract:** success gives `[4, 9]`; failure occurs only after the sibling signals entry; expected error types are verified; no unfinished tasks remain in the standalone loop. Default gather deliberately leaves a peer active until the owner cleans it. Maximum two application children per group; outer two-second safety budgets. No task is shared outside the owner except the retained handles used for observation. Trace events are synchronization evidence, not timing assumptions.

Save as `ownership.py`.

```python
import asyncio


async def parked(entered, cleaned):
    try:
        entered.set()
        await asyncio.Event().wait()
    finally:
        cleaned.set()


async def fail_after(entered):
    await entered.wait()
    raise ValueError('synthetic failure')


async def success_case():
    async def square(x):
        await asyncio.sleep(0)
        return x*x
    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(square(x), name=f'square-{x}')
                 for x in (2, 3)]
    return [task.result() for task in tasks]


async def failure_case():
    entered, cleaned = asyncio.Event(), asyncio.Event()
    async with asyncio.timeout(2):
        try:
            async with asyncio.TaskGroup() as group:
                sibling = group.create_task(parked(entered, cleaned))
                group.create_task(fail_after(entered))
        except ExceptionGroup as exc:
            assert exc.subgroup(ValueError) is not None
            # This lab expects exactly one direct ValueError.
            assert len(exc.exceptions) == 1
            assert type(exc.exceptions[0]) is ValueError
        else:
            raise AssertionError('expected failure group')
    return cleaned.is_set(), sibling.cancelled(), sibling.done()


async def gather_case():
    entered, cleaned = asyncio.Event(), asyncio.Event()
    sibling = asyncio.create_task(parked(entered, cleaned))
    failure = asyncio.create_task(fail_after(entered))
    try:
        async with asyncio.timeout(2):
            try:
                await asyncio.gather(sibling, failure)
            except ValueError:
                still_running = not sibling.done() and not cleaned.is_set()
            else:
                raise AssertionError('expected ValueError')
    finally:
        for task in (sibling, failure):
            if not task.done():
                task.cancel()
        outcomes = await asyncio.gather(sibling, failure, return_exceptions=True)
    # Validate the expected fixture only after normal control flow resumes.
    assert isinstance(outcomes[0], asyncio.CancelledError)
    assert type(outcomes[1]) is ValueError
    return still_running, cleaned.is_set(), sibling.done()


async def external_case():
    entered, cleaned = asyncio.Event(), asyncio.Event()
    children = []

    async def owner():
        async with asyncio.TaskGroup() as group:
            children.append(group.create_task(parked(entered, cleaned)))

    task = asyncio.create_task(owner(), name='scope-owner')
    try:
        async with asyncio.timeout(2):
            await entered.wait()
            task.cancel()
            try:
                await task
            except asyncio.CancelledError:
                if not task.cancelled() or asyncio.current_task().cancelling():
                    raise
            else:
                raise AssertionError('owner did not cancel')
    finally:
        if not task.done():
            task.cancel()
            await asyncio.gather(task, return_exceptions=True)
    return task.cancelled(), cleaned.is_set(), all(t.done() for t in children)


async def child_cancel_case():
    entered, cleaned, release = (asyncio.Event() for _ in range(3))
    async def peer():
        await release.wait()
        return 7
    async with asyncio.timeout(2):
        async with asyncio.TaskGroup() as group:
            child = group.create_task(parked(entered, cleaned))
            other = group.create_task(peer())
            await entered.wait()
            child.cancel()
            release.set()
    return child.cancelled(), cleaned.is_set(), other.result()


async def main():
    print('success:', await success_case())
    print('group failure cleanup/cancel/done:', await failure_case())
    print('gather peer alive/cleanup/done:', await gather_case())
    print('external owner cancel/cleanup/done:', await external_case())
    print('child cancel/cleanup/peer result:', await child_cancel_case())
    assert asyncio.all_tasks() == {asyncio.current_task()}


if __name__ == '__main__':
    asyncio.run(main(), debug=True)
```

**Recorded output:**

```text
success: [4, 9]
group failure cleanup/cancel/done: (True, True, True)
gather peer alive/cleanup/done: (True, True, True)
external owner cancel/cleanup/done: (True, True, True)
child cancel/cleanup/peer result: (True, True, 7)
```

Follow `failure_case()` step by step. A sibling enters its try block, marks `entered` and waits on an unset event. The failing child waits for that marker, then raises the intended ValueError. At group exit, the handler for the aggregate verifies the only direct error is the intended one. The other task's finally block set `cleaned`, and its state confirms it ended cancelled. A failure before `entered` would be a different test, not proof of cleanup after entry. Next compare `gather_case()`: the same error reaches the caller, but the sibling is still parked. The finally block cancels outstanding fixture tasks and retrieves both outcomes. The post-cleanup assertions are specific to this controlled fixture, not a generic gather helper; production code must preserve multiple unexpected diagnostics and avoid masking an external cancellation with fixture assertions. The external case's owner task is separate from its children. The caller observes the requested cancellation while rejecting its own unrelated pending cancellation. In `child_cancel_case()` cancellation of one child does not prevent the peer from returning 7.

**Independent modification:** add an event-controlled ordinary failure in the body of the group, not the child. Predict the resulting group and cleanup flags; implement your own assertions before reading the provided test script. Add a cancel-before-start experiment using the normal non-eager task factory and verify that a body-level finally is not entered when the body never starts. Hint 1: retain the task. Hint 2: cancel immediately without first yielding. Hint 3: await the task and observe its terminal state, not only cancel's return. Expected evidence: trace, exception type, cleanup flag and no unfinished owned tasks. Do not run an intentionally unbounded wait without the outer watchdog.

## 9. Guided laboratory B — timeout scopes and cleanup latency

**Level:** intermediate. **Theory:** §5. **Prerequisites:** Lab A and monotonic timing. **Objective:** distinguish own expiry, external cancellation, nested budgets and time-to-terminal. **Contract:** controlled expiry arms after the operation enters; finally records cleanup. `wait_for` uses an explicitly retained task, a 10 ms limit and a 20 ms synthetic cooperative cleanup. No hard timing assertions. Nested timeouts have an immediate inner expiry and a two-second outer safety limit. The group expiry scenario closes children before returning. All work is synthetic; maximum one worker child in each scenario.

Save as `deadlines.py`.

```python
import asyncio


async def timeout_case():
    cleaned = asyncio.Event()
    scope = asyncio.timeout(None)
    try:
        async with scope:
            try:
                # Arm expiry only after entering the resource-owning body.
                scope.reschedule(asyncio.get_running_loop().time())
                await asyncio.Event().wait()
            finally:
                cleaned.set()
    except TimeoutError:
        return scope.expired(), cleaned.is_set()
    raise AssertionError('expected scope expiry')


async def nested_case():
    async with asyncio.timeout(2) as outer:
        try:
            async with asyncio.timeout(0) as inner:
                await asyncio.Event().wait()
        except TimeoutError:
            result = inner.expired(), outer.expired()
        else:
            raise AssertionError('expected inner expiry')
        await asyncio.sleep(0)
    return result


async def wait_for_case():
    started, cleaned = asyncio.Event(), asyncio.Event()
    async def work():
        try:
            started.set()
            await asyncio.Event().wait()
        finally:
            await asyncio.sleep(0.02)  # finite synthetic cleanup
            cleaned.set()
    task = asyncio.create_task(work())
    try:
        async with asyncio.timeout(2):
            await started.wait()
            loop = asyncio.get_running_loop()
            before = loop.time()
            try:
                await asyncio.wait_for(task, 0.01)
            except TimeoutError:
                elapsed = (loop.time() - before)*1000
            else:
                raise AssertionError('expected wait_for expiry')
    finally:
        if not task.done():
            task.cancel()
            await asyncio.gather(task, return_exceptions=True)
    return cleaned.is_set(), task.cancelled(), elapsed


async def deadline_group_case():
    entered, cleaned = asyncio.Event(), asyncio.Event()
    async def work():
        try:
            entered.set()
            await asyncio.Event().wait()
        finally:
            cleaned.set()
    loop = asyncio.get_running_loop()
    scope = asyncio.timeout_at(loop.time() + 2)
    try:
        async with scope:
            async with asyncio.TaskGroup() as group:
                child = group.create_task(work())
                await entered.wait()
                scope.reschedule(loop.time())
                await asyncio.Event().wait()
    except TimeoutError:
        return scope.expired(), cleaned.is_set(), child.cancelled()
    raise AssertionError('expected expiry')


async def external_timeout_case():
    entered, cleaned = asyncio.Event(), asyncio.Event()
    async def owner():
        async with asyncio.timeout(2):
            try:
                entered.set()
                await asyncio.Event().wait()
            finally:
                cleaned.set()
    task = asyncio.create_task(owner())
    try:
        await asyncio.wait_for(entered.wait(), 1)
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            if not task.cancelled() or asyncio.current_task().cancelling():
                raise
            return cleaned.is_set(), task.cancelled()
        raise AssertionError('external cancellation was not propagated')
    finally:
        if not task.done():
            task.cancel()
            await asyncio.gather(task, return_exceptions=True)


async def main():
    print('timeout expired/cleaned:', await timeout_case())
    print('inner expired/outer expired:', await nested_case())
    clean, cancelled, elapsed = await wait_for_case()
    print(f'wait_for clean={clean} cancelled={cancelled} elapsed={elapsed:.3f} ms')
    print('group deadline expired/cleaned/cancelled:', await deadline_group_case())
    print('external cancel in timeout cleaned/cancelled:', await external_timeout_case())
    assert asyncio.all_tasks() == {asyncio.current_task()}


if __name__ == '__main__':
    asyncio.run(main(), debug=True)
```

**Recorded output:**

```text
timeout expired/cleaned: (True, True)
inner expired/outer expired: (True, False)
wait_for clean=True cancelled=True elapsed=30.752 ms
group deadline expired/cleaned/cancelled: (True, True, True)
external cancel in timeout cleaned/cancelled: (True, True)
```

The rescheduled timeout is deliberately expired after entering the protected body; the next opportunity to suspend delivers cancellation. The timeout context turns its own cancellation into TimeoutError only at exit. `scope.expired()` and the finally marker give different evidence: the timer fired versus the body attempted its cleanup. In `nested_case()` the inner boundary expires and the outer remains active. In `wait_for_case()` the child has already signalled entry, so cancellation exercises the asynchronous finally rather than cancelling before the start. In the recorded run the requested 10 ms timeout returned after 30.752 ms, an excess of 20.752 ms; this includes the synthetic 20 ms cleanup, scheduling and instrumentation. It is one observation, not a statistically reliable latency guarantee. `deadline_group_case()` requests expiry inside the group once the child signals entry; the timeout exits after the child is terminal. `external_timeout_case()` cancels the owner independently while its two-second timeout is active: the caller receives CancelledError, not a misleading TimeoutError. Each example tests a specific controlled case, not every simultaneous cancellation interleaving.

**Independent modification:** test outer-only expiry while an inner scope is still active. Record both expired flags and the actual exception boundary. Then repeat the `wait_for` measurement five times with the same cleanup duration; retain all raw samples and report median and range in ms, separately noting the configured deadline. Do not assert that real scheduling must satisfy an exact duration. Hint 1: use a scope variable. Hint 2: use `loop.time()` just before wait and after exception retrieval. Hint 3: a deliberate cleanup delay is not a production cleanup recommendation. Acceptance: correct flags, cleanup before return, no unfinished owned tasks, units and raw measurements disclosed.

## 10. Guided laboratory C — deadline-aware finite batch coordinator

**Level:** intermediate–advanced foundations. **Theory:** §§3–6. **Prerequisites:** Labs A/B and basic dataclasses. **Objective:** implement a finite task-group interface with fail-fast and explicitly classified domain outcomes. **Input:** list or tuple of at most eight distinct integer job IDs 0–1000; asynchronous handler callable; finite absolute loop-clock deadline; Boolean policy. The handler contract is an awaitable returning an integer 0–1,000,000 or raising MissingRecord for known domain absence. **Output:** immutable outcome records in input order, one per job on normal return. In partial mode only MissingRecord becomes `missing`; other faults abort. A cancelled child cannot masquerade as a success. Invalid inputs fail before admission; expired budget fails before tasks start. Empty valid batch returns an empty list if the budget remains valid. No arbitrary generator consumption or unbounded input. Handler must cooperate and own any resources it acquires; the coordinator cannot enforce arbitrary handler internals. No retries or side effects. Parent owns the group, each child owns one logical job, and the result list is constructed by the parent after join. The input snapshot occurs before suspension. Single event loop; no thread safety claim.

```text
bounded input -> validate + snapshot -> check budget
    -> timeout_at(D) -> TaskGroup -> one task per job
        -> success | expected absence (partial) | unexpected failure
    -> group join -> task.result() in input order -> check D -> return
    -> on failure/expiry: propagate; no false success list
```

Save as `batch.py`.

```python
import asyncio
import math
from dataclasses import dataclass


class MissingRecord(Exception):
    """Expected domain-level absence, not an infrastructure failure."""


@dataclass(frozen=True)
class Outcome:
    job: int
    value: int | None
    status: str


async def run_batch(jobs, handler, *, deadline, partial=False):
    """Own at most eight tasks; return ordered outcomes or propagate failure."""
    if type(jobs) not in (list, tuple) or len(jobs) > 8:
        raise ValueError('jobs must be a list/tuple of at most 8 integers')
    snapshot = tuple(jobs)
    if any(type(x) is not int or not 0 <= x <= 1000 for x in snapshot):
        raise ValueError('job outside permitted integer range')
    if len(set(snapshot)) != len(snapshot):
        raise ValueError('duplicate job IDs')
    if not callable(handler) or type(partial) is not bool:
        raise ValueError('invalid handler or policy')
    if type(deadline) not in (int, float) or not -1e15 <= deadline <= 1e15 or not math.isfinite(deadline):
        raise ValueError('invalid absolute deadline')
    loop = asyncio.get_running_loop()
    if deadline <= loop.time():
        raise TimeoutError('budget expired before admission')

    async def one(job):
        try:
            value = await handler(job)
        except MissingRecord:
            if not partial:
                raise
            return Outcome(job, None, 'missing')
        if type(value) is not int or not 0 <= value <= 1_000_000:
            raise ValueError('invalid handler result')
        return Outcome(job, value, 'ok')

    async with asyncio.timeout_at(deadline):
        async with asyncio.TaskGroup() as group:
            tasks = [group.create_task(one(job), name=f'job-{job}')
                     for job in snapshot]
        # TaskGroup alone permits a child to end cancelled. Our batch
        # contract requires one valid outcome for every accepted job.
        results = [task.result() for task in tasks]
        if loop.time() >= deadline:
            raise TimeoutError('budget expired before returning results')
    return results


async def main():
    loop = asyncio.get_running_loop()
    async def lookup(job):
        await asyncio.sleep(0)
        if job == 2:
            raise MissingRecord('synthetic absence')
        return job*job
    print('partial:', await run_batch([3, 2, 1], lookup,
                                      deadline=loop.time()+2, partial=True))
    try:
        await run_batch([3, 2, 1], lookup, deadline=loop.time()+2)
    except ExceptionGroup as exc:
        assert exc.subgroup(MissingRecord) is not None
        assert len(exc.exceptions) == 1 and type(exc.exceptions[0]) is MissingRecord
        print('fail-fast: MissingRecord group')
    else:
        raise AssertionError('expected fail-fast')
    assert asyncio.all_tasks() == {asyncio.current_task()}


if __name__ == '__main__':
    asyncio.run(main(), debug=True)
```

**Recorded output:**

```text
partial: [Outcome(job=3, value=9, status='ok'), Outcome(job=2, value=None, status='missing'), Outcome(job=1, value=1, status='ok')]
fail-fast: MissingRecord group
```

The domain failure is intentionally narrow. A handler returning `True` is not accepted as an integer value (bool is a subclass of int, so exact type is checked). `deadline` uses a finite numeric range to avoid pathological values or overflow; the chosen range is a lab constraint, not a general asyncio limit. The post-join clock check rejects late normal results even if a cancellation callback has not yet executed. It does not force a running task to stop. The all-or-error response contract is not atomic rollback: some operations might already have completed. `task.result()` explicitly detects cancelled children after a normal group exit. If you require an outcome for a cancelled child, design that policy independently without turning external cancellation into success. TaskGroup imposes lifetime boundaries; future lessons own fixed worker loops, semaphores and streaming admission for larger inputs. Do not raise the finite eight-job cap to emulate a production bulk service.

**Independent modification:** add a synthetic domain error class representing optional unavailable data. Decide whether to return a typed partial outcome or abort; justify the choice and add independent tests including unexpected RuntimeError. Do not catch every exception or skip cleanup. Hint 1: classify expected errors by type. Hint 2: keep the deadline in the same monotonic domain. Hint 3: record all job IDs and distinguish missing from cancelled. Deliver a modified implementation, tests, failure trace and an explanation of what the API promises.

## 11. Automated verification and test integrity

**Level:** intermediate. **Objective:** independently verify state, error types and task lifetime. Save as `test_lesson.py`. The named failure and external-cancellation tests adapt the category specimen's controlled event/cleanup strategy to the finite TaskGroup component, rather than importing its larger queue/HTTP project. No pytest or HTTP dependency required. `IsolatedAsyncioTestCase` gives each test a fresh event loop; its teardown assertion checks all unfinished tasks before the framework's own cleanup, so leaked application tasks cannot be silently hidden. It is appropriate for these isolated loops, not for a shared production loop where unrelated tasks are legitimate. Some tests use direct task handles and cleanup events as stronger evidence. A completed but unobserved task is not listed by `all_tasks()`; retrieve outcomes separately. The suite is bounded by the external watchdog; avoid weakening assertions or deleting tests to obtain a green result.

```python
import asyncio
import inspect
import unittest
from ownership import (success_case, failure_case, gather_case,
                       external_case, child_cancel_case, parked)
from deadlines import (timeout_case, nested_case, wait_for_case,
                       deadline_group_case, external_timeout_case)
from batch import run_batch, MissingRecord, Outcome


class LessonTests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        self.assertEqual(asyncio.all_tasks(), {asyncio.current_task()})

    async def test_success(self):
        self.assertEqual(await success_case(), [4, 9])

    async def test_failure_cancels_sibling(self):
        self.assertEqual(await failure_case(), (True, True, True))

    async def test_gather_failure(self):
        self.assertEqual(await gather_case(), (True, True, True))

    async def test_external_cancellation(self):
        self.assertEqual(await external_case(), (True, True, True))

    async def test_child_cancellation(self):
        self.assertEqual(await child_cancel_case(), (True, True, 7))

    async def test_timeout(self):
        self.assertEqual(await timeout_case(), (True, True))

    async def test_nested_timeout(self):
        self.assertEqual(await nested_case(), (True, False))

    async def test_wait_for(self):
        clean, cancelled, elapsed = await wait_for_case()
        self.assertTrue(clean and cancelled)
        self.assertGreaterEqual(elapsed, 0)  # no fragile timing threshold

    async def test_group_deadline(self):
        self.assertEqual(await deadline_group_case(), (True, True, True))

    async def test_external_in_timeout(self):
        self.assertEqual(await external_timeout_case(), (True, True))

    async def test_body_failure(self):
        entered, cleaned = asyncio.Event(), asyncio.Event()
        async with asyncio.timeout(2):
            with self.assertRaises(ExceptionGroup) as caught:
                async with asyncio.TaskGroup() as group:
                    child = group.create_task(parked(entered, cleaned))
                    await entered.wait()
                    raise LookupError('body failure')
        self.assertIsNotNone(caught.exception.subgroup(LookupError))
        self.assertTrue(cleaned.is_set() and child.cancelled())

    async def test_inactive_group_closes_coroutine(self):
        async def never():
            raise AssertionError('must not run')
        coro = never()
        try:
            with self.assertRaises(RuntimeError):
                asyncio.TaskGroup().create_task(coro)
            self.assertEqual(inspect.getcoroutinestate(coro), inspect.CORO_CLOSED)
        finally:
            coro.close()

    async def test_batch_success_and_empty(self):
        async def square(x):
            await asyncio.sleep(0)
            return x*x
        for jobs in ([], [4], [3, 1, 2], list(range(8))):
            with self.subTest(jobs=jobs):
                self.assertEqual(await run_batch(jobs, square, deadline=self.deadline()),
                                 [Outcome(x, x*x, 'ok') for x in jobs])

    def deadline(self):
        return asyncio.get_running_loop().time()+2

    async def test_partial(self):
        async def handler(x):
            if x == 2:
                raise MissingRecord('absent')
            return x*x
        self.assertEqual(await run_batch([3, 2, 1], handler,
                                         deadline=self.deadline(), partial=True),
                         [Outcome(3, 9, 'ok'), Outcome(2, None, 'missing'), Outcome(1, 1, 'ok')])
        with self.assertRaises(ExceptionGroup) as caught:
            await run_batch([3, 2, 1], handler, deadline=self.deadline())
        self.assertIsNotNone(caught.exception.subgroup(MissingRecord))

    async def test_unexpected_error_not_swallowed(self):
        async def broken(x):
            raise RuntimeError('bug')
        with self.assertRaises(ExceptionGroup) as caught:
            await run_batch([1], broken, deadline=self.deadline(), partial=True)
        self.assertIsNotNone(caught.exception.subgroup(RuntimeError))

    async def test_child_cancel_not_success(self):
        async def handler(x):
            raise asyncio.CancelledError
        with self.assertRaises(asyncio.CancelledError):
            await run_batch([1], handler, deadline=self.deadline(), partial=True)

    async def test_invalid_inputs(self):
        async def never(x):
            self.fail('invalid input admitted')
        for jobs, options in (([True], {}), ([1, 1], {}), (list(range(9)), {}),
                              ([-1], {}), ([1001], {}), ('x', {}),
                              ([1], {'partial': 1}), ([1], {'deadline': float('nan')}),
                              ([1], {'deadline': 10**1000})):
            with self.subTest(jobs=jobs, options=list(options)):
                with self.assertRaises(ValueError):
                    await run_batch(jobs, never, **({'deadline': self.deadline()} | options))
        with self.assertRaises(TimeoutError):
            await run_batch([1], never, deadline=asyncio.get_running_loop().time()-1)

    async def test_invalid_result(self):
        async def bad(x):
            return True
        with self.assertRaises(ExceptionGroup) as caught:
            await run_batch([1], bad, deadline=self.deadline())
        self.assertIsNotNone(caught.exception.subgroup(ValueError))

    async def test_actual_batch_deadline(self):
        entered, cleaned = asyncio.Event(), asyncio.Event()
        async def handler(x):
            await parked(entered, cleaned)
        with self.assertRaises(TimeoutError):
            await run_batch([1], handler,
                            deadline=asyncio.get_running_loop().time()+0.1)
        # A badly delayed loop could expire before the handler begins.
        # Every entered handler must have cleaned up, regardless.
        self.assertEqual(entered.is_set(), cleaned.is_set())

    async def test_gather_collects_failures(self):
        async def work(x):
            if x == 2:
                raise MissingRecord('missing')
            return x*x
        results = await asyncio.gather(work(1), work(2), work(3),
                                       return_exceptions=True)
        self.assertEqual((results[0], results[2]), (1, 9))
        self.assertIsInstance(results[1], MissingRecord)

    async def test_outer_timeout(self):
        outer = asyncio.timeout(0)
        inner = asyncio.timeout(2)
        with self.assertRaises(TimeoutError):
            async with outer:
                async with inner:
                    await asyncio.Event().wait()
        self.assertTrue(outer.expired())
        self.assertFalse(inner.expired())

    async def test_batch_external_cancel(self):
        entered, cleaned = asyncio.Event(), asyncio.Event()
        async def handler(x):
            await parked(entered, cleaned)
        task = asyncio.create_task(run_batch([1], handler, deadline=self.deadline()))
        try:
            await asyncio.wait_for(entered.wait(), 1)
            task.cancel()
            with self.assertRaises(asyncio.CancelledError):
                await task
            self.assertTrue(task.cancelled() and cleaned.is_set())
        finally:
            if not task.done():
                task.cancel()
                await asyncio.gather(task, return_exceptions=True)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

**Recorded test run:** 22 methods passed, including four valid batch configurations and nine invalid-input subtests. Actual expiry was tested on the batch interface with a 100 ms budget. If an unusually delayed loop expires before the child starts, that test does not claim that the body cleaned up; it checks the entry/cleanup relation and absence of unfinished tasks. Lab B separately proves cleanup for an entered child. Other tested cases: body failure, inactive-group coroutine closure, partial and fail-fast policies, returned invalid value, externally cancelled owner, independent child cancellation, nested scopes in both directions, timeout versus external cancellation, gather exception collection and output order. The intentionally reversed batch return in a disposable copy was rejected by three unchanged test assertions; restoring the unmodified implementation yielded 22 passes again. These are bounded synthetic tests, not a formal proof of correctness for arbitrary schedules, repeat cancellation, platform variations or real services.

**Verification workflow:** first predict expected outputs; run with debug mode and save logs; verify assertions and terminal state; introduce one controlled defect in a disposable copy and confirm the original tests fail; restore and rerun. Independently add a snapshot/order test with deliberately reversed completion order using events rather than arbitrary sleeps. Use the `loop.time()` clock for duration evidence. Record the task handles, outcomes, exception types and whether cleanup executed. Do not assert on nondeterministic order of unrelated exceptions. The exercises remain unsolved; the supplied test suite demonstrates contracts but does not establish your independent competence.

## 12. Debugging and failure analysis

| Symptom | Likely cause | Diagnostic and repair |
|---|---|---|
| Function returns but work remains | Detached task or default gather failure | Retain handles; inspect `done()`, names, `all_tasks()` within owned scope; join or cancel/await explicitly. |
| Timeout is much longer than configured | Blocked loop, cancellation cleanup or suppressed cancellation | Separate deadline, cancellation request and terminal timestamps; enable debug mode; examine task stack. |
| Timeout handler never runs | Error caught at wrong boundary, cancellation suppressed, or expiry not delivered | Trace exception type inside/outside scope; inspect expired flag; re-raise cancellation. |
| Group exits without a job result | Child was cancelled independently | Retrieve results from each retained handle and enforce the output contract. |
| Unexpected ExceptionGroup | Multiple failure sites, body failure or cleanup failure | Inspect group traceback and job context; preserve original exception; do not flatten blindly. |
| "Task exception was never retrieved" | Unowned task or missing outcome retrieval | Use a group or explicit owner; test exception retrieval before loop shutdown. |
| "coroutine was never awaited" | Created coroutine but did not schedule/await, or inactive scope on older runtime | Check task creation and version; do not build unused coroutine objects. |
| Cancellation appears to stop async work but side effect occurs later | Worker thread/remote service kept executing | Trace real operation identity and completion, not just waiter state; reconcile side effects. |
| Slow cleanup blocks sibling teardown | Blocking cleanup or unbounded waits | Use compatible async cleanup; define bounded escalation and ownership. |

Runbook: reproduce in a local disposable workload → identify owner and child names → record monotonic timestamps and deadline → observe first failure (not necessarily first log line) → inspect task states/stacks with `Task.get_stack()` or `print_stack()` where authorized → check the group join and cleanup events → repair the ownership/policy → rerun normal and negative cases. Debug mode helps reveal slow callbacks and unobserved errors but is not a substitute for tests. Never log raw prompts, credentials, customer payloads or personal data. Use synthetic job IDs and structured failure categories. Do not inspect or cancel arbitrary tasks in a shared service. If a task won't terminate, escalate through the service's own supervisor; do not indiscriminately issue repeated cancellations or forcibly terminate unrelated processes.

## 13. Production engineering and architecture decisions

Consider a retrieval-augmented AI request with three required document sources and one optional metadata lookup. The orchestrator receives a remaining budget, validates request limits, opens its shared client before starting the task group, and passes the same absolute deadline to child calls. Required source failures abort the request; a precisely defined optional-metadata absence may become a typed partial result. After the group joins, aggregate valid results, close owned client resources in the correct nesting order and communicate the actual status to the caller. For a multi-tool agent, do not automatically retry a cancelled tool that might have written data or incurred a charge. Require idempotency keys where supported, inspect the actual side-effect status, and preserve uncertainty if it cannot be established. Real HTTP clients, connection pools, mock server and retry details are covered in 19.13. The synthetic batch demonstrates orchestration semantics, not an HTTP implementation.

| Architectural choice | When suitable | Trade-off |
|---|---|---|
| Sequential awaits | Dependencies or tiny workload | Simpler ownership, may forgo overlap |
| TaskGroup, all required | Independent required operations under common budget | Fail-fast propagation; teardown latency can dominate |
| TaskGroup with typed domain outcomes | Some optional operations | Need clear partial-result contract and user-visible quality status |
| Gather with explicit cleanup | Flat collections or existing APIs with known ownership | More manual lifecycle discipline |
| Supervised background work | Work deliberately outlives request | Separate bounded supervisor, shutdown and error reporting required |
| Offload to executor | Compatible blocking dependency | Cancellation of await is not worker termination; account for real work |

Reliability decision record: What is the owner? Which children are required? What is the timeout clock and overall deadline? Which failures are domain outcomes? Are remote side effects possible? What happens to pending and running work? Who closes shared resources? What evidence verifies teardown? How are repeated cancellations and cleanup failures escalated? What are per-request and service-wide resource limits? What data can safely be logged? If you cannot answer, the lifecycle contract is incomplete. Prefer a simple scope over a bespoke cancellation framework; introduce additional abstractions only when the workload or ownership model requires them.

**Version and platform considerations**

| Behaviour | Version distinction |
|---|---|
| TaskGroup, timeout/timeout_at, ExceptionGroup | Introduced in Python 3.11 |
| asyncio.CancelledError hierarchy | BaseException since 3.8 |
| Built-in TimeoutError for wait_for | Since 3.11 |
| wait_for implementation and positive-timeout coroutine wrapping | Changed in 3.12; don't rely on implicit Task identity |
| Inactive group closes supplied coroutine | 3.13 |
| Simultaneous internal/external group cancellation and counts | Improved in 3.13 |
| TaskGroup forwards task-creation kwargs to event loop; eager_start option | 3.14 |

The course uses the 3.13 API without custom eager scheduling. Eager task construction changes execution ordering; never assume a child starts only after a specific line without verifying the scheduling mode. Event-loop timer resolution and scheduling vary across OS and runtime. The laboratory was exercised only on the disclosed Linux conventional build. Free-threaded CPython does not remove a single event loop's cooperative scheduling constraints; cross-thread asyncio object access still requires documented thread-safe mechanisms. No Windows, macOS, 3.14 or free-threaded empirical claim is made.

## 14. Independent practical exercises

Use the common environment, bounded synthetic data, outer watchdog and evidence format in §§7 and 15. No external endpoints or production credentials. Write tests before the implementation where possible. Hints are progressive: attempt unaided, then read one hint at a time. Timing goals are illustrative and correctness takes precedence. Do not copy the supplied lab unchanged and claim mastery.

### Exercise 1 — Required dual-source coordinator

**Difficulty:** beginner–intermediate. **Theory:** §§3–4,6. **Problem:** combine two mandatory synthetic lookups returning integers, each with an event-driven readiness/finish protocol. **Contract:** accept two distinct IDs; return their results in input order only if both succeed; propagate an ordinary failure as a group; clean every entered child. One owner, maximum two tasks, shared state only events and trace records. Use an absolute deadline of at most two seconds. Implement success, first child failure after peer entry, body error and cancellation of the owner. Compare a default gather variant with explicit cleanup; don't leave a task running. **Hints:** retain task handles → coordinate failure with an entered event → check terminal states before loop shutdown. **Acceptance:** correct values, intended error type, cleanup flags and no unfinished owned tasks. Deliver code, tests, trace and a paragraph comparing lifecycle semantics. No timing improvement claim needed.

### Exercise 2 — Single-budget request pipeline

**Difficulty:** intermediate. **Theory:** §5. **Problem:** design three sequential stages (validate, lookup, assemble) that share a caller deadline. **Contract:** stage caps of 30, 60 and 20 ms; overall illustrative budget 80 ms, configurable to a maximum 2 seconds. The caps are ceilings, not requested sleeps; use synthetic delays and event-gated expiry tests. Fail before starting a stage if no budget remains. Each stage receives the earlier of the overall and local deadlines. Distinguish inner failure and outer expiration; external cancellation propagates. Maximum one stage task if a separate task is needed; no hidden background work. **Tests:** empty budget, valid small workload, local expiry, global expiry during a local scope, invalid deadline, cancellation after entry and cleanup. **Hints:** use loop.time → min(parent, local) → catch at the owner boundary. **Evidence:** deadline table, raw monotonic offsets for at least five same-input runs if timing comparisons are made, units and conditions; no strict scheduler timing assertions. **Acceptance:** no resetting of overall deadline, no accepted work after confirmed expired budget, cleanup and explicit outcomes.

### Exercise 3 — Partial retrieval policy

**Difficulty:** intermediate–advanced. **Theory:** §§6,10,13. **Problem:** four synthetic records with one optional absence, one optional local timeout policy and required data. **Contract:** at most four direct tasks; an explicit typed outcome per successful/optional-absence record; abort on unexpected errors or required failure. A local timeout may be treated as optional absence only if the specific local scope actually expired and overall budget is still valid. An externally cancelled request must not produce a success response. Define how a cancelled child is treated. Test normal results, optional absence, local timeout, required failure, unexpected fault and owner cancellation. **Hints:** narrow domain classes → retain scope object → distinguish own expiry from external cancellation. **Acceptance:** correct order, no false successes, all entered children cleaned and explicit error information. Deliver a policy matrix, implementation and tests; explain what cannot be inferred about external side effects. No real network.

### Exercise 4 — Cancellation-safe resource ownership review

**Difficulty:** advanced foundations. **Theory:** §§4–5,12–13. **Problem:** simulate an async resource with `opened`/`closed` state and a synthetic in-flight operation, using at most two tasks and finite gates. Design the parent resource lifetime around a nested group; identify ownership transfer if cancellation happens before entry. **Contract:** closure after children finish, idempotent close, diagnostics for a cleanup exception; no resource use after close. Test success, failure, timeout, cancellation before start, and external cancellation after start. Model repeated cancellation and cleanup failure explicitly; if you test repeated cancellation, use a disposable subprocess, finite events and a watchdog; never hang deliberately. **Hints:** draw the owner tree → make cleanup observable → inject one failure at a time. **Acceptance:** explain the cleanup order and limitations; prove tested resource counts return to baseline, without asserting OS-wide leak freedom. Deliver architecture diagram, tests, trace and remaining risks. Compare a flawed implementation in a disposable copy; do not weaken original tests.

## 15. Assessment, evidence and mastery gate

### Knowledge questions (answer independently)

1. Why is scheduling a coroutine not sufficient to establish ownership?
2. Which tasks does a TaskGroup join, and which tasks are outside that guarantee?
3. What happens when all registered children succeed?
4. Trace a child ordinary failure while the owner is still in the group body.
5. Why can an independently cancelled child allow normal group exit?
6. Explain `cancel()`, `cancelling()`, `done()` and `cancelled()` in your own words.
7. Why is CancelledError not normally caught by `except Exception`?
8. When might a coroutine's finally never start? Who owns pre-acquired resources?
9. Explain why finally is not proof against repeated cancellation or failing cleanup.
10. Where is a timeout's cancellation translated into TimeoutError?
11. Why might wait_for take longer than its configured duration?
12. With 250 ms budget and 110 ms elapsed, what is the remaining budget? What if the next local cap is 200 ms?
13. How can inner timeout expiry differ from external owner cancellation?
14. Why is default gather not an equivalent substitute for TaskGroup fail-fast semantics?
15. Which errors should become partial outcomes, and how do you prove an unexpected error is not hidden?

**Evidence template:** record learner/date, exact interpreter version/build, OS, command, script revision/hash, input, expected outcome, actual output, exception type/traceback, configured deadline and monotonic observations (if relevant), cleanup evidence, test status, limitations, corrective change and independent retest. Record all measurements when reporting them; distinguish expected from observed. Use synthetic IDs only. Do not submit secrets or unrelated system logs. Save independent test cases and a short decision record. If AI was used for code suggestions, identify the changed lines, independently explain the ownership protocol, review failure paths, preserve original tests and perform a change without AI assistance. Do not accept an AI claim of execution without logs; do not remove failing tests or redefine success to get a pass.

**Proposed lesson mastery gate:** at least 12 of 15 conceptual answers correct, with all safety-critical questions 2,4,5,7–11,13–15 correctly explained; complete Exercises 1–3 independently and explain Exercise 4's ownership design (implement its required normal/failure/timeout/cancel tests before advancing). Every mandatory correctness assertion must pass; no unexplained unfinished owned tasks, swallowed cancellation, deadline reset or false success. Independently repair a small instructor-seeded failure and defend the revised design without AI. Repeat incorrect items after prerequisite revision. These thresholds are instructional targets; actual mastery requires learner-submitted evidence, not merely the author-run scripts.

## 16. Summary and curriculum handoff

TaskGroup establishes a lexical child-task lifetime. Ordinary child failure cancels unfinished peers and waits for teardown; independent child cancellation is not identical to ordinary failure. Cancellation is cooperative and is usually propagated after cleanup. Timeout boundaries arrange cancellation, and translate their own expiry; a deadline is not a hard execution kill. Use one absolute monotonic deadline for an overall budget, classify only expected domain errors as partial results, and observe every owned task outcome. Test the lifetime before loop shutdown.

**Next scheduled lesson:** [19.10 — Exception groups and except-star](10-exception-groups-and-except-star.md). It covers group structure, selective handling and nested exception diagnostics in depth. Subsequent lessons cover bounded async queues and semaphores, async resource protocols, HTTP lifecycle and shutdown/resource-leak tests. Do not implement those full subsystems here. Advance only after applicable curriculum approval and your prerequisite/mastery evidence are established.
