# 19.12 — Async Iterators, Generators and Context Managers

> **Discipline:** 02-Python Programming & DSA  
> **Stage:** 01-Programming & Computational Thinking  
> **Category:** C06-Concurrency, Parallelism and Performance Engineering  
> **Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
> **Subcategory:** SC05-Bounded-Async-IO-and-Resource-Lifecycle  
> **Scheduled position:** 14/37 category; 14/21 module  
> **Runtime baseline:** CPython 3.13; standard library only.  
> **Estimated learning duration:** 5–7 hours, excluding prerequisite repair and optional portability experiments.

## 1. Purpose and learning outcomes

Imagine a retrieval service returning 100 pages of records, or a language model returning text fragments as they become available. A function that returns a complete list forces its caller to wait for all the data and may retain every item. An asynchronous stream instead makes a sequence available incrementally. Its consumer can pause while a page is being obtained, process each item as it arrives, and stop before reading the rest. But a stream may own a network response, a database cursor, or a temporary lease. Stopping the consumer does not necessarily close the producer. That ownership question is the focus of this lesson.

The previous lesson introduced bounded queues and fixed workers. Here we learn a complementary pull-oriented design: a consumer asks for the next element; a generator suspends at a yield; a context manager defines when a resource is acquired and released. These mechanisms let you express lifecycle rules in the Python language rather than spreading manual cleanup across unrelated callers.

By the end you should be able to:

- Distinguish an asynchronous iterable, asynchronous iterator, coroutine, asynchronous generator function and asynchronous generator object.
- Implement `__aiter__` and `__anext__`, use `async for`, `aiter()` and `anext()`, and explain exhaustion through `StopAsyncIteration`.
- Trace `await` and `yield` independently; explain why laziness is neither parallelism nor a guarantee of nonblocking behaviour.
- Use `aclose()` and `aclosing()` to own an asynchronous generator explicitly, including early break, consumer errors and cancellation.
- Implement `__aenter__` and `__aexit__`, use `@asynccontextmanager`, and preserve unexpected exceptions.
- Compose dependent resources with `AsyncExitStack`, including a second acquisition failure, reverse-order cleanup and local rollback of partially acquired state.
- Implement a lazy resource-owning paginated stream with explicit payload and page bounds, no detached background tasks and an incremental sink.
- Verify exact output, ownership counters, cancellation propagation, failure diagnostics and resource-release order independently of process shutdown.

Study sequence: review prerequisites; read §§3–6; execute the three guided labs in §§8–10; run tests and negative control in §11; diagnose failure paths in §§12–13; implement independent exercises and complete the evidence gate. Do not equate completing the reading with mastery.

## 2. Prerequisites and readiness

| Dependency | Required knowledge |
|---|---|
| C03 / Module 12 — iterators, generators and context managers | Iterable versus iterator, `iter`, `next`, `StopIteration`, `yield`, `with`, `try/finally`, resource ownership |
| 19.07 — asyncio event loop, coroutines, tasks and futures | Coroutine creation, awaiting, task suspension, lifecycle and single loop-thread execution |
| 19.08 — avoiding blocking the event loop | Synchronous calls can stall a loop; offloaded work can outlive its waiter |
| 19.09 — TaskGroups, cancellation and timeouts | Propagate `CancelledError`, clean up in `finally`, preserve overall deadlines |
| 19.10 — exception groups | Inspect aggregated concurrent failures, distinguish original errors and secondary failures |
| 19.11 — async queues, semaphores and bounded concurrency | Bounded admission, task ownership, backpressure, distinction between task count and resource capacity |
| Earlier Python and testing foundations | Classes, exceptions, functions, `unittest`, basic time and space complexity |

Readiness check (before using the examples): explain the difference between a generator function and a generator object. Explain which code executes when a coroutine is called, when it is awaited and when the current task suspends. Write a synchronous context manager usage example using a file opened in a disposable directory. Explain why a `finally` block after a `yield` might execute later than the consumer's `break`. If you cannot explain these ideas, revise Module 12 and 19.07 before proceeding. No external HTTP library or AI service is necessary.

## 3. Asynchronous iteration from first principles

### 3.1 Vocabulary and mental model

| Term | Meaning | Example responsibility |
|---|---|---|
| Asynchronous iterable | Object that can supply an asynchronous iterator | A reusable record source or query description |
| Asynchronous iterator | Object that exposes asynchronous next-item retrieval and can be iterated asynchronously | A cursor with a current position |
| Awaitable | Value accepted by `await` | One pending retrieval or completed future |
| Asynchronous generator function | Function defined with `async def` and at least one `yield` in its own body | Define a resumable streaming computation |
| Asynchronous generator object | Object produced by calling that function | Own the suspended execution frame and iteration state |
| Exhaustion | No further values in a traversal | End of a finite result set |
| Lazy evaluation | Delay work until demand arrives | Fetch a page only when needed |
| Resource owner | Scope responsible for ending a resource's lifetime | Caller owning a stream via `aclosing` |
| Backpressure | Limit upstream work when downstream cannot receive more | Pull next only after current item is consumed |

An asynchronous iterator is not necessarily an asynchronous generator. You can implement the iterator protocol using a class; an async generator supplies the protocol automatically. Not every async iterable is itself an iterator: it may manufacture a new independent cursor on each iteration. Conversely, a cursor is generally one-shot; repeated traversal of that same object does not rewind it. A reusable iterable and its underlying service may have different lifetimes: an iterable could create fresh remote cursors, each needing explicit release.

### 3.2 Protocol contract

For modern Python, `__aiter__(self)` returns an asynchronous iterator directly. It is commonly a plain `def`. It is not a coroutine to be awaited by `async for`. A custom async iterator typically implements `__aiter__` returning itself, and `__anext__` returning an awaitable. Writing `async def __anext__` supplies such an awaitable. The next-item operation returns one item when awaited or signals exhaustion by raising `StopAsyncIteration`.

| Operation | Input | Output or failure |
|---|---|---|
| `aiter(source)` | Async iterable | Async iterator; invalid protocol raises `TypeError` |
| `anext(iterator)` | Async iterator | Awaitable for next item; on exhaustion awaiting raises `StopAsyncIteration` |
| `anext(iterator, default)` | Iterator and default value | Awaitable; yields default on exhaustion, not on arbitrary failures |
| `async for value in source` | Async iterable | Repeated retrieval and body execution; terminates on normal exhaustion |

Do not use synchronous `next()` on an object that only implements async iteration. Do not use `await aiter(source)` merely because the API name starts with `a`. Await the next-item operation instead. `aiter()` has no two-argument callable/sentinel variant analogous to synchronous `iter(callable, sentinel)`. If `None` is valid data, a default of `None` cannot distinguish an exhausted source from a real `None` item; choose a private sentinel object and test identity if needed.

Conceptual expansion of an async loop (pseudocode, not a separate executable script):

```text
iterator = aiter(source)
repeat:
    try:
        item = await anext(iterator)
    except StopAsyncIteration:
        stop normally
    execute loop body using item
```

The real statement uses special-method lookup and also supports `break`, `continue` and an `else` clause. `else` runs on normal exhaustion (including an empty stream) rather than a `break`. A `StopAsyncIteration` raised by the loop body is not a normal next-item exhaustion signal for that loop. Catching every exception around both retrieval and processing can accidentally confuse end-of-stream with a parser or sink failure. Do not use a broad handler to make a failed stream look complete.

### 3.3 Execution trace: a pull-based cursor

```text
Consumer task                    Cursor                  Event loop / other work
     | aiter(source)                |
     | await anext(cursor) -------->| begin retrieval
     | suspended                    | await dependency ----> dispatch ready tasks
     |                              | <-------------------- dependency ready
     | <----------------------------| return item 0
     | process item 0               | idle between requests
     | await anext(cursor) -------->| retrieve item 1
     | ...                          |
     | <----------------------------| StopAsyncIteration
     | normal loop completion       |
```

The cursor does not require a separate task. Its coroutine runs in the caller's task unless some implementation deliberately creates other tasks. A retrieval might return immediately, or it might suspend while awaiting a timer or socket; `await` alone does not guarantee a scheduling switch. `async for` processes its body sequentially unless you introduce a separate concurrency architecture. If the iterator performs expensive synchronous parsing in `__anext__`, it may monopolize the event-loop thread. Return promptly or delegate bounded blocking work as taught in 19.08. Never assume a third-party async API actually cooperates simply from its signature.

A cursor may contain mutable position state. The `AsyncCursor` lab deliberately assumes a single sequential owner of each cursor. Overlapping next calls can create races around suspension points even on one thread. If multiple consumers need to share work, use an explicit owner and the bounded queue design from 19.11. A single generator cannot be freely advanced concurrently. Its runtime can reject overlapping operations, and its own resource may have stricter affinity rules.

## 4. Asynchronous generators and lifecycle

### 4.1 Creation, await and yield

Calling a native coroutine function produces a coroutine that normally returns a single result when awaited. Calling an async generator function produces a generator object instead. Do not `await` that object itself: await its next-item or control-method awaitables, or use `async for`. Calling the generator function does not execute its body. Calling a generator's `__anext__` constructs an awaitable; awaiting it starts or resumes execution. When the generator reaches a `yield`, it hands an item to the driver and preserves local variables, exception-handling state and its execution position. An `await` inside the generator suspends the driving task if the awaited dependency is not ready. A `yield` transfers one output back to the consumer; these are distinct control-flow boundaries.

```text
created (no body entered)
    | await anext
    v
running ---- await pending dependency ----> waiting (caller task suspended)
    ^                                         |
    | <------------- dependency ready -------+
    |
    +---- next request ---- suspended at yield <---- yield item
    |
    +---- normal end / failure / explicit close ----> terminated
```

A suspended frame retains references. If a page list, client, request context, large tensor or closure is reachable from that frame, those objects may remain alive even though no instructions are running. This is a reason to choose bounded page size and scope resources carefully, not a reason to rely on garbage collection to free them at a particular time. Object lifetime and resident-memory release are distinct; detailed measurement belongs in Module 21.

### 4.2 Generator control methods

| API | Role and constraints |
|---|---|
| `await anext(gen)` | Advance to next yielded item, or raise `StopAsyncIteration` |
| `await gen.asend(value)` | Supply a value to the suspended `yield` expression and advance; initial send must use `None` |
| `await gen.athrow(error)` | Inject an exception at the suspended position; handler may yield or exception may propagate |
| `await gen.aclose()` | Request generator termination, allowing pending cleanup; failure can propagate |

`asend` and `athrow` are specialized control operations, rarely necessary for ordinary pagination. Prefer simple one-way iteration when possible. Use the exception-instance form of `athrow`; the older three-argument signature is deprecated from Python 3.12. Do not inject errors into arbitrary external code just to see what happens. The laboratory uses a synthetic `ValueError`. The generator cannot return a nonempty value with `return`, and `yield from` is not available inside it. Normal termination uses `return` without a value or falling off the body. An explicit `StopAsyncIteration` escaping an async generator body becomes `RuntimeError` rather than acting as normal termination; use ordinary return instead.

### 4.3 Why early break is not resource release

A consumer can stop iterating while its generator remains suspended at the last yield. The consumer may keep a reference to it; no next operation is then requested. Even when the generator is no longer reachable, finalization may occur at a different time or in a different context. Python event loops support asynchronous-generator finalization hooks, and `asyncio.run()` arranges finalization during runner shutdown. These mechanisms are a useful fallback but do not define your request-level ownership policy. A persistent server loop may run for days. Holding a cursor until server shutdown is not an acceptable lifecycle strategy.

The lab deliberately holds a strong reference across the bare `break`. It then closes the generator explicitly in `finally`, so the demonstration itself does not abandon a resource. The `aclosing()` variant owns the generator for a lexical scope and awaits its `aclose()` at scope exit. If you break but remain inside that scope, cleanup occurs at scope exit, not necessarily at the `break` statement. Place the scope around the exact region of ownership.

```text
bare loop:    create -> first item -> break -> still open -> explicit aclose -> closed
owned scope:  enter aclosing -> first item -> break -> leave scope -> aclose -> closed
```

An explicit close of a started async generator introduces `GeneratorExit` into its suspended execution. Its `finally` block may await cleanup, but it must not try to yield another value in response to closing. That misuse raises `RuntimeError`. Closing an already completed generator is normally harmless; closing an unstarted generator does not execute the body just to run its `finally`. A custom iterator may not implement `aclose()` at all, or may implement different repeat-close rules. Never apply `aclosing` indiscriminately: confirm the resource's contract and whether the caller owns it.

### 4.4 Cancellation boundaries

There are two important locations for cancellation. First, the consumer awaits the next value and the generator is itself awaiting I/O; cancellation propagates through that await and can unwind the generator. Second, the generator has yielded a value and the consumer is awaiting something in its own loop body. Cancellation of the consumer's body does not necessarily enter the suspended generator. An enclosing `aclosing` scope is essential in that case. Test both positions separately, rather than asserting that all cancellation automatically closes the stream.

`CancelledError` must normally propagate after cleanup. A single delivered cancellation permits cooperative `finally` work to run in the controlled lab, but repeated cancellation, uncooperative cleanup, event-loop failure or a second exception can interrupt cleanup. Use resource-specific deadlines, ownership and recovery policies. `asyncio.shield()` by itself does not ensure the outer caller waits for cleanup; if a separate cleanup task is necessary it needs a strong reference, owner, bounded duration and observed outcome. This lesson avoids detached cleanup tasks. No claim of hard termination, durable rollback or cancellation immunity is made.

## 5. Asynchronous context managers and resource composition

### 5.1 Entry, body and exit

An async context manager defines an awaited acquisition and an awaited release. Synchronous `with` expects synchronous entry/exit methods and cannot manage an async-only resource by pretending to await its methods. Conversely a normal inexpensive synchronous context manager may be used inside an async function if its operations do not block the loop unacceptably. Some real resources expose both protocols, but use the one documented for the particular client and execution model.

| Hook | Contract |
|---|---|
| `__aenter__(self)` | Return an awaitable; its result is bound to the `as` target after successful entry |
| `__aexit__(self, exc_type, exc, tb)` | Return an awaitable; receives exception details or three `None` values on normal exit |
| Truthy awaited exit result | Suppresses the currently handled body exception intentionally |
| Falsy awaited exit result | Does not suppress the exception |

`async with manager as resource` waits for entry before executing the body. On body exit it invokes and awaits the exit hook even if the body raises or returns. An exception raised by the exit hook itself can replace the body's propagated exception; the original normally remains in exception context. Do not return `True` to make logs quiet or swallow cancellation. The class in the lab returns `False`, keeping ordinary failures visible.

A critical nuance: if entry itself fails or is cancelled before returning successfully, the enclosing `async with` does not call that manager's exit hook. The entry implementation must roll back any state that it already acquired. It can use a local try/except that catches `BaseException` solely to perform rollback and re-raise, or a local exit stack that registers cleanup immediately after each successful sub-acquisition. Catching `BaseException` indiscriminately elsewhere would be unsafe; the narrow cleanup boundary here preserves the original failure. If a third-party acquisition returns an uncertain partial outcome, consult its cancellation and recovery contract; a Boolean `active` flag in a simulation is not proof of actual remote cleanup.

### 5.2 `@asynccontextmanager`

The decorator from `contextlib` turns an async generator function into a context-manager factory. Code before its single yield supplies the entry phase; the yielded value becomes the bound resource; code after yield, usually in a `finally`, supplies exit. Unlike a streaming generator, this generator must yield exactly once during a normal successful entry/body/exit cycle. Never yield a sequence of business records from an `@asynccontextmanager` factory. Instead, yield a stream object or client managed by that scope. If the body raises, the decorator injects the exception at the yield point; catching it without re-raising can suppress it. Only suppress an explicitly recoverable category with an intentional contract. Do not reuse a single decorated manager instance across independent scopes; call the factory again.

The lab's `managed()` wraps a class-based resource rather than implementing acquisition twice. This demonstrates composition: the inner context manager does the actual ownership work and the decorator offers a convenient API. A real HTTP async client generally already implements its own context manager; use `async with` on the client at its intended lifetime and separately scope individual streaming responses. The next file teaches the actual HTTP API. No real client is installed or contacted here.

### 5.3 `AsyncExitStack`: dynamic composition

When the number of resources depends on configuration, nesting a fixed number of `async with` statements is awkward. `AsyncExitStack` registers exit actions in acquisition order and unwinds them in reverse order. For dependent resources this is usually the desired order: close a cursor before its connection, and close the connection before its client. `enter_async_context(cm)` awaits entry and registers the exit only after successful entry. Failed entry remains that manager's responsibility. Stack exit can process registered synchronous and asynchronous callbacks; any synchronous callback used must be inexpensive enough not to block the loop or be adapted safely.

| API | Intended use |
|---|---|
| `await stack.enter_async_context(cm)` | Acquire async manager; register its exit |
| `stack.enter_context(cm)` | Acquire synchronous context manager; register its exit |
| `stack.push_async_exit(exit)` | Register an async exit method / manager without acquiring it; can process exception details |
| `stack.push_async_callback(callback, *args, **kwargs)` | Register awaited cleanup callback, not an exception-suppressing exit method |
| `await stack.aclose()` | Explicitly unwind registered actions as a normal close |
| `stack.pop_all()` | Transfer registered actions to a new stack; new owner must close it |

Prefer the lexical `async with AsyncExitStack()` form. Do not expect dropping the stack object to run its callbacks. Do not confuse `aclose()` with `close()` or assume that all resource managers accept the same methods. If one exit raises, the stack still attempts remaining registered exits under the nested-context semantics; a later exit may suppress or replace the active failure. It does not inherently produce an exception group of every cleanup error. Log and preserve primary/secondary errors deliberately when that distinction matters. Test actual cleanup actions rather than just the final exception type.

```text
Normal:  enter A -> enter B -> body -> exit B -> exit A
Failure: enter A -> begin B -> B acquisition fails
                              -> B rolls back its partial state
                              -> stack exits A with AcquisitionError
                              -> caller sees failure (body never ran)
```

For resource-dependent tasks, the resource scope must outlive the tasks using it. For example, enter the client context, then enter a TaskGroup, schedule work inside, let the group join all registered children, and only then exit the client context. Avoid moving a resource-owning generator across unrelated task lifetimes or contexts without a documented handoff. `aclosing` makes cleanup execute in the scope that iterates it, preserving the relevant context variables and local dependencies in the usual single-owner pattern. Do not close a generator while another task is advancing it; coordinate and await its owner first.

## 6. Streaming, boundedness and engineering mathematics

### 6.1 Pull versus push and materialization

The paginated lab models a pull source with one resource lease and at most one page list held by its producer frame. It fetches a page only when needed; the consumer sums values without retaining them. A slow consumer naturally delays its next request. This is not a statement about transport buffering: a real server might continue sending into socket buffers, a driver might prefetch, and a service might allocate a whole response before yielding items. A generator that builds a million-element list before yielding the first element is still lazy at the interface but not memory-efficient internally. A CPU-heavy transform remains CPU-heavy. If you introduce prefetch, bound both its task count and buffered byte count; review 19.11 and keep a single owner for cursor advancement.

```text
Page source --await fetch--> one bounded page --yield--> consumer
    ^                                                |
    |                                                |
    +----------- next demand only after processing --+
Owner: aclosing(records(source)) encloses the complete consuming scope.
```

The alternative `all_records = [item async for item in stream]` retains all results. It can be appropriate for a small bounded collection needed for sorting, global validation or a second pass. It is not an incremental sink; use it only when input size is known and the contract justifies retention. An async generator expression is lazy, whereas an async list comprehension is eager. Neither automatically introduces concurrency.

### 6.2 Page-count and unused-work estimates

Let N be the total count and B the maximum page size in records. For N >= 0 and B > 0, a source that returns consecutive full pages except its final page needs `ceil(N/B)` successful fetches for a full traversal. For a consumer that stops after K records, set M = min(N,K). Under the exact lab assumptions (known total, no prefetch, no metadata-only request), fetches are `ceil(M/B)`. If K=0, our consumer does not even open the source. Other services may need an initial metadata call, empty end-of-stream page, next-token check or retry; count those separately.

Worked example: N=24, B=4, K=5. Full traversal fetches 6 pages. The limited traversal fetches 2 pages and yields 5 values, leaving 3 already-fetched values unconsumed in the second page. The reduction in fetch count is `(6-2)/6 = 66.67%`. This is a measured operation-count difference for a different output contract (first five versus all twenty-four), not a speedup for equivalent work. The exact expected sums of squares are `0²+...+23²=4324` and `0²+...+4²=30`. The tests use independent iteration over the expected range to check sums and separately inspect exact order; a sum alone cannot detect a permutation.

### 6.3 Resource-retention model

For a single page producer and constant-size records, live page payload is proportional to B rather than N. If a record payload is 2 KiB, a page of 64 records holds approximately 128 KiB of payload. Collecting 100,000 such records retains about 195.31 MiB of payload. This illustration excludes Python object headers, list storage, frame state, allocator, parsed copies and network buffers. It is not an RSS or traced-allocation observation. With variable-size records, enforce both count and decoded-byte limits. If one record alone can exceed the memory budget, bounding count cannot solve the problem.

Time complexity for the lab is O(M) yielded items plus O(ceil(M/B) * B) construction in the worst full-page case, or O(M+B) overall; the final partial consumption may create a whole extra page. Auxiliary page storage is O(B), excluding the source object, fixed scalar statistics and caller retention. The aggregate sum grows in integer bit width as values grow; within the bounded laboratory it has a fixed practical size. The generator deletes its page reference before requesting another page, but a caller that stores the yielded objects can extend their lifetime. Multiple simultaneous streams multiply these resource budgets; use explicit admission and connection limits.

### 6.4 Latency and throughput trade-offs

Assume a page fetch takes 30 ms plus 1 ms per returned record, and processing takes 2 ms per record, serially. For 24 records and pages of 4, model 6 * (30+4) + 24 * 2 = 252 ms. For pages of 8, model 3 * (30+8) + 24 * 2 = 162 ms. The larger page increases the time to the first page from 34 ms to 38 ms and doubles maximum page entries. It may over-fetch more if the consumer stops early. These are theoretical numbers, not executed network measurements. Select page size using measured time to first item, total completion duration, fetch count, error rate, response bytes, and memory under a representative workload. Compare identical output and stop conditions, repeat trials, and report variation rather than one fastest run. No runtime speedup claim is made in this lesson; detailed profiling is owned by Module 21.

## 7. Controlled practical environment

Use a new disposable local directory, Python 3.13 (conventional build recommended for the baseline) and the standard library. The examples use only synthetic integers, event gates and in-memory resource counters; they do not open real connections, files, paid APIs or external services. A normal CPU-only machine with sufficient room for a Python interpreter is adequate. The recorded environment is CPython 3.13.5 on Linux x86-64, conventional GIL enabled, 5 visible logical CPUs, cgroup quota 4 CPU equivalents and 4 GiB container memory limit. These are observation details, not minimum hardware requirements. Windows, macOS and other interpreter versions require independent testing.

Save the complete scripts from §§8–11 under the specified filenames in one directory. Run from a shell, not a notebook that already owns an event loop. No packages need installation. Keep the existing files unmodified and use another directory for independent experiments. Run these commands:

```bash
python --version
python -m py_compile iteration_lab.py resources_lab.py streaming_lab.py test_lesson.py
python -X dev iteration_lab.py
python -X dev resources_lab.py
python -X dev streaming_lab.py
python -X dev test_lesson.py
```

On Linux with GNU coreutils, you may run each script with `timeout -k 2s 20s python -X dev SCRIPT.py` (substitute the filename). On other systems use an IDE or shell supervisor with a comparable external deadline. Do not treat an outer kill as graceful cleanup or apply it to unrelated processes. Stop if a script exceeds the deadline and inspect it before retrying; use only disposable local resources. The streaming main uses a two-second cooperative timeout per case; event tests use two-second start gates, and deadline test uses a 20 ms synthetic budget. Avoid using `python -O` because demonstration assertions are useful. The tests use `unittest` assertions, and warnings/debug output should be inspected. Do not suppress warnings to get a green result.

Bounds: at most 32 cursor items, 128 streaming integer records, page size 1–8, one lease per source, one consumer at a time. Event-controlled tests create at most one child task at a time; no background prefetch. Real sources may require more complex constraints; the examples assume trusted local callbacks, integer values and single-loop ownership. The synthetic active counter is logical evidence, not OS descriptor or memory instrumentation.

## 8. Guided lab A — Iterator protocol and deterministic generator closure

**Purpose:** Implement a reusable iterable and a separate cursor, observe lazy creation, compare bare break with explicit close and lexical closure, and exercise the generator control methods. Difficulty: beginner–intermediate. Prerequisites: §§2–4; environment and commands in §7. Contract: finite sequence `0..count-1`; independent cursors for separate traversals; one sequential consumer per cursor; generator yields `1,2` and records one open/close pair when entered and normally finalized. Invalid counts rejected. No external operations. Before running, predict each trace and write down what `aiter`, `anext` and `aclosing` return.

**`iteration_lab.py` — complete runnable script**

```python
import asyncio
from contextlib import aclosing
from contextvars import ContextVar

request_id = ContextVar('request_id', default='unset')


class AsyncRange:
    """Reusable iterable; each iteration owns an independent cursor."""
    def __init__(self, count):
        if type(count) is not int or not 0 <= count <= 32:
            raise ValueError('count must be an integer in [0, 32]')
        self.count = count

    def __aiter__(self):
        return AsyncCursor(self.count)


class AsyncCursor:
    def __init__(self, count):
        self.count = count
        self.index = 0

    def __aiter__(self):
        return self

    async def __anext__(self):
        if self.index >= self.count:
            raise StopAsyncIteration
        # Simulate a cooperative operation, not real I/O.
        await asyncio.sleep(0)
        value = self.index
        self.index += 1
        return value


async def items(events):
    events.append(('open', request_id.get()))
    try:
        yield 1
        yield 2
    finally:
        await asyncio.sleep(0)
        events.append(('close', request_id.get()))


async def dialog(events):
    try:
        value = yield 'ready'
        try:
            yield value * 2
        except ValueError:
            yield 'recovered'
    finally:
        events.append('closed')


async def main():
    source = AsyncRange(3)
    left, right = aiter(source), aiter(source)
    assert left is not right and aiter(left) is left
    assert await anext(left) == await anext(right) == 0
    print('independent cursors:', [v async for v in left],
          [v async for v in right])
    print('exhaustion default:', await anext(left, 'end'))

    token = request_id.set('request-12')
    try:
        events = []
        stream = items(events)
        assert events == []  # Creation has not entered the body.
        try:
            async for value in stream:
                break
            print('bare break:', value, events)
            assert events == [('open', 'request-12')]
        finally:
            await stream.aclose()
        print('explicit close:', events)

        events = []
        async with aclosing(items(events)) as stream:
            async for value in stream:
                break
        assert events == [('open', 'request-12'), ('close', 'request-12')]
        print('aclosing break:', events)
        events = []
        print('normal exhaustion:', [v async for v in items(events)], events)
    finally:
        request_id.reset(token)

    trace = []
    async with aclosing(dialog(trace)) as stream:
        print('dialog:', await anext(stream), await stream.asend(4),
              await stream.athrow(ValueError('synthetic')))
    assert trace == ['closed']


if __name__ == '__main__':
    asyncio.run(main())
```

### Walkthrough and evidence

1. `AsyncRange` is reusable; `AsyncCursor` retains a position. The cursor's `__aiter__` returns itself. The first manual retrieval from each cursor returns zero, then each traversal independently returns `[1,2]`. An exhausted cursor supplies the requested default via `anext`.
2. `items(events)` has not executed its body when constructed. Retaining `stream` while breaking after its first item leaves the trace at `open`. The outer `finally` explicitly calls `aclose`; after that call the trace includes `close`.
3. `aclosing` encloses the exact consuming scope. The closure observes the same request context as the open event. This is an example of preserving cleanup context rather than a guarantee for arbitrary task handoffs.
4. Exhausting the stream advances it past its final yield and through its `finally`. No special close operation is required for this particular successful full traversal, though the owner should still use the resource's documented scope in code that may fail or stop early.
5. `dialog` receives `4` through `asend` and yields `8`. The synthetic `ValueError` injected with `athrow` is explicitly recovered. The surrounding closing scope still runs the generator's `finally`. Do not copy this recovery policy for unrelated exceptions.

Actual recorded output:

```text
independent cursors: [1, 2] [1, 2]
exhaustion default: end
bare break: 1 [('open', 'request-12')]
explicit close: [('open', 'request-12'), ('close', 'request-12')]
aclosing break: [('open', 'request-12'), ('close', 'request-12')]
normal exhaustion: [1, 2] [('open', 'request-12'), ('close', 'request-12')]
dialog: ready 8 recovered
```

Acceptance: two independent cursor traversals, exact output and default, bare break not prematurely claimed closed, explicit and lexical cleanup exactly once, original request context restored after the lab. Run the tests in §11 to verify invalid count, exhaustion without default, closure of an unstarted generator and concurrent generator advancement rejection. As a guided modification, change the synthetic sequence to three items and update the normal-exhaustion oracle yourself; early break should still close once. Record the diff, commands, output and reason. Restore original script for the supplied suite. Do not introduce real resource acquisition yet.

## 9. Guided lab B — Context manager and partial acquisition failure

**Purpose:** Make resource entry/exit ownership explicit and compose resources safely. Difficulty: intermediate. Prerequisites: §5 plus exception handling. Input is synthetic resource names A and B, optional deterministic failure in B and in the body. Contract: successful entry activates one resource; its exit deactivates it; unsuccessful entry rolls back local partial state and raises the original error. Class is single-use, single owner. Trace contains only small local labels. No actual connection or file. Predict trace order for normal operation and failed B entry before running.

**`resources_lab.py` — complete runnable script**

```python
import asyncio
from contextlib import AsyncExitStack, asynccontextmanager


class AcquisitionError(Exception):
    pass


class Resource:
    """Disposable synthetic resource; one entry and one exit."""
    def __init__(self, name, trace, *, fail=False, started=None, gate=None):
        self.name = name
        self.trace = trace
        self.fail = fail
        self.started, self.gate = started, gate
        self.active = False
        self.used = False

    async def __aenter__(self):
        if self.used:
            raise RuntimeError('single-use resource')
        self.used = True
        self.trace.append(f'begin:{self.name}')
        # Model an acquisition that has partially allocated state.
        self.active = True
        try:
            if self.started is not None:
                self.started.set()
            if self.gate is not None:
                await self.gate.wait()
            await asyncio.sleep(0)
            if self.fail:
                raise AcquisitionError(self.name)
            self.trace.append(f'enter:{self.name}')
            return self
        except BaseException:
            # Entry has not returned; outer async with cannot exit us.
            self.active = False
            self.trace.append(f'rollback:{self.name}')
            raise

    async def __aexit__(self, exc_type, exc, tb):
        await asyncio.sleep(0)
        self.active = False
        self.trace.append(f'exit:{self.name}:{exc_type.__name__ if exc_type else "ok"}')
        return False


@asynccontextmanager
async def managed(name, trace):
    async with Resource(name, trace) as resource:
        yield resource


async def compose(trace, *, fail_second=False):
    first = Resource('A', trace)
    second = Resource('B', trace, fail=fail_second)
    async with AsyncExitStack() as stack:
        a = await stack.enter_async_context(first)
        b = await stack.enter_async_context(second)
        assert a.active and b.active
        trace.append('body')
    assert not first.active and not second.active


async def main():
    trace = []
    await compose(trace)
    print('normal:', trace)
    trace = []
    try:
        await compose(trace, fail_second=True)
    except AcquisitionError as exc:
        print('entry failed:', str(exc), trace)
    else:
        raise AssertionError('failure was not propagated')
    trace = []
    try:
        async with managed('C', trace):
            raise ValueError('body failure')
    except ValueError:
        print('body failed:', trace)
    else:
        raise AssertionError('body failure was suppressed')


if __name__ == '__main__':
    asyncio.run(main())
```

### Walkthrough and evidence

`Resource.__aenter__` marks a synthetic allocation as active before its cooperative step. A failure or cancellation during that step must roll back the active flag locally. `__aexit__` awaits cleanup and returns false; it does not suppress errors. For normal composition, A and B both enter and the stack registers their exits. The last acquired resource B exits first. If B fails during entry, B rolls back itself; only A has a registered exit. A receives the active `AcquisitionError`, and the outer handler observes the same failure. A context-managed body that raises `ValueError` causes `managed` to unwind its inner resource with the same error category.

Actual recorded output:

```text
normal: ['begin:A', 'enter:A', 'begin:B', 'enter:B', 'body', 'exit:B:ok', 'exit:A:ok']
entry failed: B ['begin:A', 'enter:A', 'begin:B', 'rollback:B', 'exit:A:AcquisitionError']
body failed: ['begin:C', 'enter:C', 'exit:C:ValueError']
```

Acceptance: exact LIFO order, no body execution after failed entry, no active logical resource after failure, original exception visible. Test cancellation while B has begun entry but is blocked on an event. Test a cleanup callback failing while the body also raises; inspect its `__context__` and verify that the other registered cleanup callback runs. Do not turn failures into successes with a blanket `except` or a truthy exit result. Extend the trace to three resources and inject failure at each acquisition position independently, with fresh manager instances. The provided class is a teaching model; a real partially allocated handle must have an actual rollback action and handle uncertainty of release. Repeated cancellation of exit is outside this lab's guarantees.

## 10. Guided lab C — Resource-owning paginated stream

**Purpose:** Implement the roadmap's resource-owning iterator mastery specimen as a realistic but local paginated pull pipeline. Difficulty: intermediate–advanced foundations. Prerequisites: previous labs, bounded async work and timeout scopes. Input: `count` in 0–128, `page_size` in 1–8, optional valid failure page index, optional `limit` in 0–128 or `None`. Output: `(number_consumed, sum_of_squares)`. No real I/O; source simulates yielding control, supports deterministic gate fixtures, and returns one bounded list. Workload: finite independent integer values, sequential consumption, no need for parallelism. Assumes single owner, no direct concurrent fetch calls, no external mutation of validated settings or stats during traversal. Keep only one source lease and one producer page; no full output list in the incremental sink. Deadline owner is the caller; test both ordinary cancellation and timeout. The source is single-use even when count is zero after a successful entry.

**`streaming_lab.py` — complete runnable script**

```python
import asyncio
from contextlib import aclosing
from dataclasses import dataclass


@dataclass
class Stats:
    opened: int = 0
    closed: int = 0
    active: int = 0
    peak_active: int = 0
    fetched: int = 0
    yielded: int = 0
    peak_page: int = 0


class PageSource:
    """Local deterministic paginated source with a single owned lease."""
    def __init__(self, count, page_size, *, fail_page=None, gate=None, started=None):
        if type(count) is not int or not 0 <= count <= 128:
            raise ValueError('count must be an integer in [0, 128]')
        if type(page_size) is not int or not 1 <= page_size <= 8:
            raise ValueError('page_size must be an integer in [1, 8]')
        pages = (count + page_size - 1) // page_size
        if fail_page is not None and (type(fail_page) is not int
                                      or not 0 <= fail_page < pages):
            raise ValueError('fail_page must identify an existing page')
        self.count, self.page_size = count, page_size
        self.fail_page, self.gate, self.started = fail_page, gate, started
        self.stats = Stats()
        self.used = False

    async def __aenter__(self):
        if self.used:
            raise RuntimeError('source is single-use')
        self.used = True
        self.stats.opened += 1
        self.stats.active += 1
        self.stats.peak_active = max(self.stats.peak_active, self.stats.active)
        return self

    async def __aexit__(self, exc_type, exc, tb):
        await asyncio.sleep(0)
        self.stats.active -= 1
        self.stats.closed += 1
        return False

    async def fetch(self, start):
        if self.stats.active != 1:
            raise RuntimeError('source must be open')
        if self.started is not None:
            self.started.set()
        if self.gate is not None:
            await self.gate.wait()
        await asyncio.sleep(0)
        if start // self.page_size == self.fail_page:
            raise OSError('synthetic page failure')
        page = list(range(start, min(start + self.page_size, self.count)))
        self.stats.fetched += 1
        self.stats.peak_page = max(self.stats.peak_page, len(page))
        return page


async def records(source):
    """Own the source for exactly one traversal; no background prefetch."""
    async with source:
        for start in range(0, source.count, source.page_size):
            page = await source.fetch(start)
            for value in page:
                source.stats.yielded += 1
                yield value
            # Release this reference before awaiting the next page.
            del page


async def consume(source, *, limit=None):
    """Incremental count and sum; limit=0 performs no acquisition."""
    if limit is not None and (type(limit) is not int or not 0 <= limit <= 128):
        raise ValueError('limit must be None or an integer in [0, 128]')
    count = total = 0
    if limit == 0:
        return count, total
    async with aclosing(records(source)) as stream:
        async for value in stream:
            count += 1
            total += value * value
            if limit is not None and count == limit:
                break
    return count, total


async def main():
    for limit in (None, 5, 0):
        source = PageSource(24, 4)
        async with asyncio.timeout(2):
            result = await consume(source, limit=limit)
        print('limit=', limit, 'result=', result, 'stats=', source.stats)


if __name__ == '__main__':
    asyncio.run(main())
```

### Walkthrough and execution accounting

The source's `__aenter__` acquires a logical lease; it does not actually allocate a socket. `records` owns that source via `async with`. The source produces one bounded page from a range; no initial all-records list is constructed. The generator yields individual values, increments its count before each yield, and deletes its reference to a finished page before asking for another. `consume` owns the generator with `aclosing`, accumulates only count and sum, and exits when it reaches a limit or exhaustion. Limit zero short-circuits even before constructing/entering a stream. With an empty source and nonzero or absent limit, the source is entered and exited once without fetching a page.

If the second page fails, previously yielded items are not magically rolled back. The exception leaves the generator and consumer scope; the resource exit happens before the caller sees the error in this controlled model. The consumer does not return a misleading partial success aggregate. If an actual sink had performed external side effects, explicit durable checkpointing and idempotency policies would be necessary. If cancellation arrives while fetching, the generator unwinds via the pending await. If it arrives in the consumer body after a yield, `aclosing` closes the suspended generator. The tests use events to distinguish these locations.

Actual recorded results (three distinct output contracts):

| Contract | Count | Sum of squares | Pages fetched | Peak page entries | Opened | Closed | Active after exit |
|---|---:|---:|---:|---:|---:|---:|---:|
| All 24 records | 24 | 4,324 | 6 | 4 | 1 | 1 | 0 |
| First 5 records | 5 | 30 | 2 | 4 | 1 | 1 | 0 |
| Zero requested | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

For the full and limited cases the observed peak active lease count was one. The 128-record maximum configured source was also tested independently: 16 pages with page size 8, exact sum, one close. These are deterministic operation and resource-counter observations, not physical memory measurements or network throughput.

Acceptance: for every valid input the count and sum match an independent oracle; exactly the expected number of pages is fetched in the no-prefetch contract; exact order separately verified; page bound never exceeded; no active lease at scope exit; source failures, body failures and cancellation propagate. A deadline that expires while fetch is gated must raise `TimeoutError` at the caller boundary after cooperative teardown. Test invalid types (including booleans) and limits, page failure and zero-length input. Change page size from 4 to 3 without AI assistance, predict the fetch counts for both modes, run and record the evidence. Do not change assertions to accept unexpected observations.

## 11. Automated verification and test integrity

Use an independent oracle for each meaningful contract. A correct sum may hide duplicate/missing/incorrectly ordered results. Exact sequence comparison detects ordering errors; explicit event trace establishes ownership order; logical resource counters prove only the model's release, not external handle closure. Event gates force cancellation after the intended acquisition or suspension point rather than hoping a short sleep happens at the right time. The suite checks for unfinished other tasks in `asyncTearDown` before the test runner tears down the loop. It does not assert that no operating-system resources or async generator references exist anywhere.

**`test_lesson.py` — complete runnable verification suite**

```python
import asyncio
import unittest
from contextlib import AsyncExitStack, aclosing, asynccontextmanager
from iteration_lab import AsyncRange, items, dialog, request_id
from resources_lab import Resource, AcquisitionError, compose, managed
from streaming_lab import PageSource, records, consume


class LessonTests(unittest.IsolatedAsyncioTestCase):
    async def asyncTearDown(self):
        others = asyncio.all_tasks() - {asyncio.current_task()}
        self.assertFalse(others, f'unfinished tasks: {others}')

    async def test_protocol(self):
        source = AsyncRange(3)
        a, b = aiter(source), aiter(source)
        self.assertIsNot(a, b)
        self.assertIs(aiter(a), a)
        self.assertEqual(await anext(a), 0)
        self.assertEqual([v async for v in a], [1, 2])
        self.assertEqual([v async for v in b], [0, 1, 2])
        self.assertEqual(await anext(a, 'end'), 'end')
        with self.assertRaises(StopAsyncIteration):
            await anext(a)

    async def test_exhaustion(self):
        trace = []
        self.assertEqual([v async for v in items(trace)], [1, 2])
        self.assertEqual([event for event, _ in trace], ['open', 'close'])

    async def test_bare_break_and_aclose(self):
        trace = []
        stream = items(trace)
        try:
            async for v in stream:
                break
            self.assertEqual(v, 1)
            self.assertEqual([event for event, _ in trace], ['open'])
        finally:
            await stream.aclose()
        await stream.aclose()
        self.assertEqual([event for event, _ in trace], ['open', 'close'])
        self.assertIsNone(await anext(stream, None))

    async def test_aclosing_context(self):
        trace = []
        token = request_id.set('test-12')
        try:
            async with aclosing(items(trace)) as stream:
                async for _ in stream:
                    break
            self.assertEqual(trace, [('open', 'test-12'), ('close', 'test-12')])
        finally:
            request_id.reset(token)

    async def test_dialog(self):
        trace = []
        async with aclosing(dialog(trace)) as stream:
            self.assertEqual(await anext(stream), 'ready')
            self.assertEqual(await stream.asend(5), 10)
            self.assertEqual(await stream.athrow(ValueError('fixture')), 'recovered')
        self.assertEqual(trace, ['closed'])

    async def test_unstarted_close(self):
        trace = []
        stream = items(trace)
        await stream.aclose()
        self.assertEqual(trace, [])

    async def test_stack_order(self):
        trace = []
        await compose(trace)
        self.assertEqual(trace, ['begin:A', 'enter:A', 'begin:B', 'enter:B',
                                 'body', 'exit:B:ok', 'exit:A:ok'])

    async def test_partial_entry(self):
        trace = []
        a, b = Resource('A', trace), Resource('B', trace, fail=True)
        with self.assertRaises(AcquisitionError):
            async with AsyncExitStack() as stack:
                await stack.enter_async_context(a)
                await stack.enter_async_context(b)
                self.fail('body must not run')
        self.assertEqual(trace, ['begin:A', 'enter:A', 'begin:B', 'rollback:B',
                                 'exit:A:AcquisitionError'])
        self.assertFalse(a.active or b.active)

    async def test_body_failure(self):
        trace = []
        with self.assertRaisesRegex(ValueError, 'body'):
            async with managed('C', trace):
                raise ValueError('body')
        self.assertEqual(trace[-1], 'exit:C:ValueError')

    async def test_suppression(self):
        @asynccontextmanager
        async def selected():
            try:
                yield
            except LookupError:
                pass
        async with selected():
            raise KeyError('intentional suppression')
        with self.assertRaises(ValueError):
            async with selected():
                raise ValueError('not selected')

    async def test_invalid_protocol(self):
        class Bad:
            def __aiter__(self):
                return []
        with self.assertRaises(TypeError):
            aiter(Bad())
        for text in ('async def f():\n yield from [1]',
                     'async def f():\n yield 1\n return 2'):
            with self.subTest(text=text), self.assertRaises(SyntaxError):
                compile(text, '<fixture>', 'exec')

    async def test_full_and_partial_stream(self):
        for n in (0, 1, 24):
            for size in (1, 4, 8):
                for limit in (None, 0, 5):
                    with self.subTest(n=n, size=size, limit=limit):
                        source = PageSource(n, size)
                        m = n if limit is None else min(n, limit)
                        self.assertEqual(await consume(source, limit=limit),
                                         (m, sum(i*i for i in range(m))))
                        stats = source.stats
                        self.assertEqual(stats.yielded, m)
                        self.assertEqual(stats.fetched, (m+size-1)//size)
                        self.assertLessEqual(stats.peak_page, size)
                        self.assertEqual(stats.active, 0)
                        self.assertEqual(stats.opened, int(limit != 0))
                        self.assertEqual(stats.closed, stats.opened)

    async def test_stream_order(self):
        source = PageSource(7, 3)
        async with aclosing(records(source)) as stream:
            self.assertEqual([v async for v in stream], list(range(7)))
        self.assertEqual(source.stats.closed, 1)

    async def test_page_failure(self):
        source = PageSource(12, 4, fail_page=1)
        with self.assertRaisesRegex(OSError, 'synthetic page failure'):
            await consume(source)
        self.assertEqual(source.stats.yielded, 4)
        self.assertEqual(source.stats.active, 0)
        self.assertEqual(source.stats.closed, 1)

    async def test_consumer_body_error(self):
        source = PageSource(12, 4)
        with self.assertRaisesRegex(ValueError, 'consumer'):
            async with aclosing(records(source)) as stream:
                async for _ in stream:
                    raise ValueError('consumer')
        self.assertEqual(source.stats.closed, 1)
        self.assertEqual(source.stats.yielded, 1)

    async def test_cancel_fetch(self):
        started, gate = asyncio.Event(), asyncio.Event()
        source = PageSource(8, 2, gate=gate, started=started)
        task = asyncio.create_task(consume(source))
        try:
            await asyncio.wait_for(started.wait(), 2)
            task.cancel()
            with self.assertRaises(asyncio.CancelledError):
                await task
            self.assertEqual(source.stats.fetched, 0)
            self.assertEqual(source.stats.closed, 1)
        finally:
            gate.set()
            if not task.done():
                task.cancel()
            await asyncio.gather(task, return_exceptions=True)

    async def test_cancel_consumer_body(self):
        entered, gate = asyncio.Event(), asyncio.Event()
        source = PageSource(8, 2)
        async def owner():
            async with aclosing(records(source)) as stream:
                async for _ in stream:
                    entered.set()
                    await gate.wait()
        task = asyncio.create_task(owner())
        try:
            await asyncio.wait_for(entered.wait(), 2)
            task.cancel()
            with self.assertRaises(asyncio.CancelledError):
                await task
            self.assertEqual(source.stats.closed, 1)
            self.assertEqual(source.stats.yielded, 1)
        finally:
            gate.set()
            if not task.done():
                task.cancel()
            await asyncio.gather(task, return_exceptions=True)

    async def test_deadline(self):
        source = PageSource(8, 2, gate=asyncio.Event())
        with self.assertRaises(TimeoutError):
            async with asyncio.timeout(0.02):
                await consume(source)
        self.assertEqual(source.stats.closed, 1)
        self.assertEqual(source.stats.active, 0)

    async def test_cancel_partial_entry(self):
        started, gate = asyncio.Event(), asyncio.Event()
        trace = []
        a = Resource('A', trace)
        b = Resource('B', trace, started=started, gate=gate)
        async def owner():
            async with AsyncExitStack() as stack:
                await stack.enter_async_context(a)
                await stack.enter_async_context(b)
                self.fail('body must not run')
        task = asyncio.create_task(owner())
        try:
            await asyncio.wait_for(started.wait(), 2)
            task.cancel()
            with self.assertRaises(asyncio.CancelledError):
                await task
            self.assertEqual(trace, ['begin:A', 'enter:A', 'begin:B', 'rollback:B',
                                     'exit:A:CancelledError'])
            self.assertFalse(a.active or b.active)
        finally:
            gate.set()
            if not task.done():
                task.cancel()
            await asyncio.gather(task, return_exceptions=True)

    async def test_cleanup_error_and_stack_unwind(self):
        trace = []
        async def last_cleanup():
            trace.append('last')
        async def failing_cleanup():
            trace.append('fail')
            raise OSError('cleanup')
        with self.assertRaises(OSError) as observed:
            async with AsyncExitStack() as stack:
                stack.push_async_callback(last_cleanup)
                stack.push_async_callback(failing_cleanup)
                raise ValueError('body')
        self.assertEqual(trace, ['fail', 'last'])
        self.assertIsInstance(observed.exception.__context__, ValueError)

    async def test_concurrent_generator_advance_rejected(self):
        started, gate = asyncio.Event(), asyncio.Event()
        async def pending():
            started.set()
            await gate.wait()
            yield 1
        async with aclosing(pending()) as stream:
            async def advance():
                return await anext(stream)
            task = asyncio.create_task(advance())
            try:
                await asyncio.wait_for(started.wait(), 2)
                with self.assertRaises(RuntimeError):
                    await anext(stream)
                gate.set()
                self.assertEqual(await task, 1)
            finally:
                gate.set()
                if not task.done():
                    task.cancel()
                await asyncio.gather(task, return_exceptions=True)

    async def test_max_configured_stream(self):
        source = PageSource(128, 8)
        self.assertEqual(await consume(source), (128, sum(i*i for i in range(128))))
        self.assertEqual(source.stats.fetched, 16)
        self.assertEqual(source.stats.peak_page, 8)
        self.assertEqual(source.stats.closed, 1)

    async def test_invalid_inputs(self):
        for n, size, page in ((-1, 1, None), (129, 1, None), (True, 1, None),
                              (1, 0, None), (1, 9, None), (1, 1, 1),
                              (1, 1, True), (1, 1, -1)):
            with self.subTest(n=n, size=size, page=page), self.assertRaises(ValueError):
                PageSource(n, size, fail_page=page)
        for limit in (-1, 129, True):
            with self.subTest(limit=limit), self.assertRaises(ValueError):
                await consume(PageSource(1, 1), limit=limit)
        with self.assertRaises(ValueError):
            AsyncRange(33)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### Recorded test result and interpretation

All 23 test methods passed on CPython 3.13.5. The parameterized streaming test covers 27 combinations of total count, page size and stop limit; a separate test covers the maximum configured 128-record stream. Twelve invalid-input subtests/checks cover source, limit and cursor validation; two deliberately invalid generator syntax fixtures and one invalid iterator protocol are checked separately. The suite covers normal exhaustion, retained bare break, explicit closure, closing context, unstarted close, control methods, partial acquisition failure, cancellation during partial entry, suppression policy, cleanup error propagation, concurrent generator advancement, page failure, consumer error, cancellation in two locations and deadline expiry. The observed cleanup failure retained a body `ValueError` in its exception context, while the remaining exit callback still ran. This is not a general assertion that every possible cleanup error will be preserved automatically.

The test suite is supplied as a guided verification reference, not as the solution for the independent exercises. To learn test integrity, copy the four scripts into a second disposable directory. In the copy only, change the streaming `for value in page:` loop to iterate `reversed(page)`. Do not change tests. Running the test suite must fail because the exact order test and limited-stream oracle detect the defect. The executed negative control produced three failures (two limited-stream configurations and one order test). Re-run the unmodified original to confirm all 23 methods pass. The all-records sum test alone would not detect a page-local reversal. Never use this mutation on the real code or alter the test oracle to hide it.

### Evidence requirements for your run

Record Python version, implementation and build, OS and architecture, available CPU/memory limits, command, exit status, workload parameters, source version/diff, expected and actual results. Record the observed trace order for cancellation, partial acquisition and callback failure; note whether warnings appeared. Record counts and assumptions rather than claiming memory savings. If you introduce a benchmark for your independent implementation, include equal contracts, raw repetitions and minimum/median/maximum; use Module 21 for detailed allocation tracing. No tests demonstrate arbitrary repeated cancellation, remote commit recovery or comprehensive OS resource-leak absence.

## 12. Systematic troubleshooting and operational diagnostics

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `TypeError` about an async iterator | `__aiter__` returned a coroutine or synchronous iterator | Inspect the actual return contract; return an async iterator directly, close any accidentally created coroutine in a controlled fixture |
| `TypeError` when awaiting a generator | Confused generator with coroutine | Iterate using `async for` or await `anext` instead |
| `RuntimeError` about async generator already running | Overlapping next/close operations | Identify the sole owner, wait for its task to finish, then close; use a bounded queue for fan-out |
| Consumer stops but lease remains active | Bare break or exception in loop body | Trace entry, yield, break and exit; scope with `aclosing` or the source's documented context manager |
| Error during `aclose` | Cleanup raised or generator yielded during close | Inspect original and cleanup exception chains; do not silently suppress; repair cleanup contract |
| `asynccontextmanager` didn't yield / didn't stop | No yield on normal entry or multiple yields | Ensure exactly one yielded resource; use a separate generator for record streaming |
| Resource A remains active after B acquisition failure | A was not registered immediately, or B owns unreleased partial state | Register each successful entry in the stack; make B roll back within entry |
| Body failure disappears | Truthy `__aexit__` result or decorator handler swallowed exception | Return false or re-raise unless suppression is explicitly intended |
| Cancellation hangs | Blocking cleanup, unresponsive source, detached tasks | Inspect task stack and operation timeout; bound cleanup and own all tasks; avoid force-closing a running generator |
| High memory despite streaming | Eager source, oversized page, caller retaining results or prefetch | Count page entries/bytes and retained results; establish a comparable baseline; profile in Module 21 |

Use `asyncio` debug mode and Python development mode to surface unawaited operations and slow callbacks. Name real tasks, maintain a trace with monotonic timestamps, request IDs, page IDs, acquisition state and terminal outcome. Avoid logging payloads, secrets, credentials or private records. A traceback can contain data; apply field allowlists and bounded retention. For a stalled stream, determine whether it is waiting inside the generator, waiting inside the consumer body, waiting on the event loop, or stuck in cleanup. Capture relevant task stacks without cancelling unrelated work. If an external side effect may already have committed, treat the result as uncertain and reconcile through the service's documented operation ID or idempotency mechanism; do not blindly retry because a local timeout occurred.

A useful diagnostic state model is `not entered -> acquiring -> open -> closing -> closed`, with failure paths `acquiring -> rollback -> failed` and `closing -> cleanup failed`. Keep success and release separate; a failure may be correctly propagated yet release succeed. A cancellation request is not itself a terminal state. Under a cooperative contract, require explicit cleanup evidence before considering the resource safe for reuse. For actual HTTP clients the next lesson adds operation deadlines and client/response lifetimes. For comprehensive shutdown and resource-leak tests see 19.15.

## 13. Engineering judgment, real-world applications and compatibility

### 13.1 Design decisions

| Need | Suitable starting architecture | Trade-off |
|---|---|---|
| Ordered pull-based record ingestion | Resource-owning async iterator with bounded pages | Simple ownership; serialized fetch and processing |
| Small finite batch needed in memory | Materialize bounded async sequence | Easier sorting and replay; O(N) retention |
| Multiple independent concurrent processors | One source owner and bounded queue / fixed workers | Higher throughput potential; explicit failure/backpressure policy needed |
| Multiple dependent resources | Nested `async with` or `AsyncExitStack` | Deterministic LIFO ownership; handle partial entry locally |
| Legacy blocking reader | Carefully bounded thread offload / synchronous alternative | Thread affinity, cancellation limits and cleanup responsibilities |
| CPU-intensive transformation | Measured process pool or appropriate native execution | Serialization, memory and resource lifetime costs; not solved by async iteration |

Do not overengineer a synchronous single-pass local input with an async wrapper unless it benefits a genuinely asynchronous application. For a stream backed by a service, distinguish the client lifetime (possibly application-wide) from response lifetime (often per request), and define who may close each. An async generator that accepts a caller-owned client should not close that client unless ownership is explicitly transferred; it may own only the response cursor. If a consumer returns an iterator to someone else, document the transfer or yield it under a context manager rather than returning a generator whose underlying resource already closed.

### 13.2 Industry scenarios

**Backend and software engineering:** Paginated API handlers can emit records incrementally, but should stop reading on client disconnect and close the response stream. Rate limits, connection counts and byte budgets are independent controls. An async generator does not imply a web framework will flush chunks immediately.

**Data engineering and distributed systems:** Incremental database cursors or object-storage pagination avoid materializing all rows, provided the driver does not prefetch unboundedly. A bounded sink keeps backpressure end to end. Persist checkpoints only after verified downstream writes; early stop, failure and cancellation must not be mistaken for complete ingestion. An in-process context manager is not a distributed transaction.

**Machine learning and MLOps:** Async ingestion can overlap waiting for remote features or artifacts with other loop activity. CPU-heavy decoding and training still need appropriate execution models. Stream cleanup must release temporary leases and preserve failure context. Do not assume GPU memory is freed when a Python generator closes; check the library's actual device and allocator lifetime.

**Generative AI and Agentic AI:** A streaming model response may yield tokens or events progressively. If a caller stops due to a budget, cancellation or disconnect, close the response scope. Closing a local stream does not establish that the remote generation stopped or that billing ceased; reconcile provider usage. Tool outputs can themselves contain sensitive or untrusted content; treat them as data, never as instructions to bypass resource, authorization or security boundaries.

**AI infrastructure, DevOps and SRE:** Instrument open leases, first-item latency, read errors, cleanup latency, active streams and retained bytes. Define service-level budgets and recovery policies; avoid high-cardinality labels containing raw prompts or identifiers. Investigate increasing active leases and compare with expected load. Treat repeated cleanup failure as a reliability defect rather than merely a logging issue.

### 13.3 Version and implementation boundaries

| Feature | Introduction or change | Baseline implication |
|---|---|---|
| Async iteration and async context-manager protocols | Python 3.5 | Supported on 3.13 |
| Async generators | Python 3.6 | Supported |
| `__aiter__` must directly return async iterator | Python 3.7 | Do not implement old awaitable-return protocol |
| `asynccontextmanager` and `AsyncExitStack` | Python 3.7 | Supported |
| `aiter`, `anext`, `aclosing` | Python 3.10 | Supported; use alternate documented approaches for older versions |
| Decorated async context managers usable as function decorators | Python 3.10 | Manager instances still single-use by default |
| `AsyncExitStack.enter_async_context` invalid-manager error changed to TypeError | Python 3.11 | Do not expect AttributeError on baseline |
| `asyncio.timeout` | Python 3.11 | Used by streaming lab |
| Legacy multi-argument `athrow` signature deprecated | Python 3.12 | Use exception instance |
| Python 3.14 | Relevant public protocols and contextlib utilities remain supported | Documentation reviewed; execution not tested here |

Language semantics should not depend on the GIL or a particular OS loop backend. CPython implementation details of generator frames and finalization are not permission to use private state or rely on garbage collection timing. This lesson uses only standard public APIs. Re-test on the actual deployment interpreter (including free-threaded builds), operating system and dependency versions. Asyncio resources should remain within their documented loop/task ownership; cross-thread access is not automatically safe with or without a GIL. Never infer actual HTTP client compatibility from this synthetic exercise.

## 14. Independent practical exercises

Apply the common environment and safety requirements of §7. Each exercise is unsolved: design your own interfaces and tests, first without AI. Use only authorized, disposable synthetic data. Keep input sizes and execution times bounded; use controlled gates for failure and cancellation, not production endpoints. Submit code, tests, commands, actual results, a trace or diagram, assumptions, and one reasoned trade-off. Do not copy the guided implementation verbatim and call it mastery.

### Exercise 1 — Reusable asynchronous record cursor (beginner–intermediate)

**Objective and prerequisites:** demonstrate protocol knowledge from §3 and earlier synchronous iteration. Design an iterable that supplies independent cursors over at most 32 small integer records. Specify a constructor, `__aiter__`, `__anext__` and exhaustion behaviour. The cursor must yield selected even integers in order, including zero; a zero-length input must immediately exhaust. A synthetic wait may use `asyncio.sleep(0)`. No threads or external services. Reject invalid counts, including booleans. Decide whether repeated traversal of a cursor rewinds (it should not for this contract) and whether distinct cursors share immutable input configuration. Use a private sentinel for `anext(default)` if the design permits `None`.

**Hints:** first write a synchronous reference list; then split source configuration from cursor position; then introduce the asynchronous next operation. Test two interleaved independent cursors without concurrent advancement of the same cursor. Verify exact data, repeated exhaustion and invalid bounds. Diagram the consumer, cursor and next operation. Compare with a class that returns itself and explain why it has a different reuse contract. Acceptance: exact independent sequences, no extra values or hidden failure, finite execution under the common watchdog. Deliver independently written implementation and tests plus a short explanation of why no worker pool is needed.

### Exercise 2 — Bounded resource-owning token stream (intermediate)

**Objective and prerequisites:** apply §§4,6,8 and 10. Model a local stream of at most 64 short token strings, each bounded to 32 UTF-8 bytes. A synthetic lease records acquisition and release. The stream yields one token at a time without constructing the entire output, and the consumer retains only total byte count and a rolling digest. Support full consumption and stopping at a limit, including zero. Document who owns the lease and the generator, and use an explicit closing scope. An injected source error must propagate; consumer errors and cancellation while processing must close the lease. Do not use real credentials or a model endpoint.

**Hints:** sketch resource lifetime around yield, create a separate deterministic expected byte sequence in the test (not the runtime sink), and use an event gate in the consuming body after a token is yielded. Compare counts for full and limited traversal, not speedup between different contracts. Test exact digest using an independent oracle, zero work, boundary payload, oversized token, early stop, source failure, sink failure and single cancellation. Acceptance: source produces no later tokens after the consumer stops, lease closes once if opened, cancellation propagates, no unfinished owned task. Document potential transport buffering as a limitation. Retest after changing the limit or token size unaided.

### Exercise 3 — Multi-resource acquisition manager (intermediate–advanced)

**Objective and prerequisites:** §§5 and 9, exception handling. Implement a manager for one synthetic client, session and cursor with dependency order. At most three active resources. Each acquisition may be configured to fail or wait after partially acquiring state; each has explicit local rollback. Compose with `AsyncExitStack` and verify reverse-order exit after successful entry. Add one independent cleanup failure and preserve the diagnostic chain without discarding the earlier body error. No actual filesystem or remote access. Document what happens if rollback itself fails rather than promising success.

**Hints:** give every resource a unique local label; register exit immediately after successful entry; write expected traces before implementation; use an event to cancel during the second entry. Test failure at each position, normal body, failed body, cancellation, and secondary cleanup failure. Check that registered exits are attempted even when one fails. Acceptance: exact release/rollback order, no logical lease remains active in cooperative successful-cleanup cases, failures remain visible, no blanket suppression. Deliver a trace table comparing observed and expected behaviour, and a design explanation contrasting nested `async with` and a dynamic stack.

### Exercise 4 — Lazy pipeline design and controlled comparison (advanced foundations)

**Objective and prerequisites:** §§6,10,13 and File 19.11. Design two equivalent implementations for at most 128 local records with page sizes 1–8 and bounded per-item bytes: one materializes all results, the other incrementally computes the same count and digest. Include the same validation, transformation and output contract. Measure observed page high-water count and retained result entries. Optionally measure wall time using `perf_counter` with five alternating repetitions per mode; capture all samples, minimum/median/maximum and environment. Do not claim a memory byte improvement from counts alone. If you add a producer/consumer pipeline, use one source owner, positive bounded queue, fixed workers and structured task ownership. Include a failure fixture and no-prefetch or bounded-prefetch contract.

**Hints:** decide whether the sink requires order; write an independent oracle; keep comparable timing boundaries; draw source/queue/sink ownership. Test exact outputs, empty stream, final short page, early break in a separate contract test, malformed payload, source failure, sink failure and cancellation. Acceptance: equivalent complete output, explicit resource bounds and cleanup evidence; no unsupported optimization claim. Explain when materialization is acceptable, when larger pages trade memory for fewer fetches, and why detailed memory profiling is deferred to Module 21. Submit the baseline and modified versions, raw evidence and one rejected optimization hypothesis.

## 15. Assessment, evidence and mastery gate

Answer these without AI or the lesson open, then verify against the examples. Explain the reasoning, not just the API name.

1. What is the difference between an async iterable and an async iterator?
2. Why is `__aiter__` normally a synchronous method on modern Python, and what does `__anext__` return?
3. How do `aiter` and `anext` differ from `iter` and `next`? What does the default in `anext` handle?
4. What happens when calling an async generator function? When does its body actually run?
5. Explain the difference between an internal await and a yield, and why neither implies CPU parallelism.
6. Why can a bare break leave a resource-owning generator suspended? When exactly does `aclosing` close it?
7. What does closing an unstarted generator do? Why is it incorrect to yield from cleanup during close?
8. Contrast cancellation during an awaited next operation with cancellation in the consuming body after yield.
9. What do the arguments to `__aexit__` represent? How can its result suppress a failure?
10. Why does a manager need local rollback when `__aenter__` fails? What is the release order of A, B, C if C fails before entry completes?
11. Why must `@asynccontextmanager` normally yield exactly once? How can accidental error suppression occur?
12. How does `AsyncExitStack` process a cleanup exception, and what must you verify in addition to the final propagated exception?
13. For a 31-record source with pages of 6 and stop after 7, compute full and limited fetch counts under the lab assumptions. State unused entries in the last fetched page of the limited case.
14. Give two examples where a lazy interface is not memory bounded or nonblocking. How would you establish actual limits?
15. Design the ownership and failure policy for a streaming model response that uses a shared client and a per-response cursor. Who closes each, and what can local closure not prove about remote work?

**Mastery gate (proposed instructional threshold, not an approved stage-level assessment):** answer at least 12 of 15 correctly and explain all critical items 6, 8, 9, 10 and 15 correctly; implement Exercise 2 or 3 independently from a blank file, with no AI-generated implementation. Demonstrate normal exhaustion, early break, source/body failure, partial acquisition failure where applicable, and cancellation with deterministic closure. Run meaningful tests, then make one functional change and re-test without AI assistance. Do not advance on a failed critical cleanup invariant. If an exercise does not include partial acquisition, separately implement a minimal two-resource failure fixture. Explain your own design aloud and predict outcomes before execution. Revisit §4–5 for lifecycle errors, §3 for protocol errors, and §6 for resource-bound errors.

Evidence template (plain text; adapt to the approved shared template when available):

```text
File / exercise / implementation revision:
Environment: Python / implementation / build / OS / hardware / limits:
Input and resource bounds:
Expected result and independent oracle:
Commands and exit codes:
Actual result, trace, cleanup state and failures:
Negative test or mutation and observed rejection:
Known limitations and untested conditions:
Unaided change, diff and retest:
What I can explain without AI:
```

AI-assisted coding policy: you may use AI after your unaided attempt to request targeted explanations or review. Verify every API against the appropriate version and inspect all generated changes. Do not permit an assistant to remove cleanup, delete failing tests, change expected output to match a defect, mock away the failure, or run unapproved external commands. Retain the independent oracle and re-run the original tests. Learner mastery requires your own evidence; the supplied implementation's successful execution cannot establish it.

## 16. Summary and curriculum handoff

Async iteration is a protocol for obtaining a sequence of values through awaitable next operations. An async generator expresses this protocol with `async def` and `yield`, preserving its frame across requests. Pull-based processing can reduce unnecessary fetches and retention, but only actual bounded internal buffering and consumer behaviour establish resource bounds. Use `aclose` or an appropriate owning scope for early exits; do not equate breaking an async loop with releasing every resource. Async context managers await acquisition and release; partially failed entry needs local rollback, and `AsyncExitStack` composes successfully entered resources in reverse exit order. Cancellation and failures must remain visible; a local cleanup is not proof of remote completion or rollback.

Previous file: [19.11 — Async queues, semaphores and bounded concurrency](11-async-queues-semaphores-and-bounded-concurrency.md).

Next scheduled file (only after the applicable readiness and review requirements): `13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md`. It applies these lifecycle concepts to actual HTTP client/response ownership, operation timeouts and controlled retry policies using a mock server. Comprehensive shutdown and resource-leak verification follows in File 19.15. Module 21 owns detailed memory and performance profiling. The next file is not part of this deliverable.
