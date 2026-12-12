# 12.03 — `yield from`, Generator Lifecycle and Lazy Pipeline Composition

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC01-Iteration-Generators-and-Lazy-Pipelines/`  
**File:** `03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md`  
**Python baseline:** 3.13 | **Dependencies:** standard library only | **Estimated study:** 4–6 hours  
**Level:** foundational recall → intermediate mechanisms → applied engineering

## 1. Purpose and learning outcomes

In 12.01, you learned how an iterator delivers successive items and how a generator remembers its execution position. In 12.02, you compared eager and lazy computations and learned that small working state does not necessarily mean small total memory or faster execution. This lesson answers the next question: how can several small generators collaborate without first creating all their intermediate results?

Suppose a data-processing application reads records, validates them, discards irrelevant ones, and converts the remainder into a representation that another component accepts. One enormous function could do everything. Alternatively, each responsibility could be a small stage. The stages need a predictable way to pass values, terminate, propagate failures, and define who controls the input stream. Python's generator protocol and `yield from` give us useful tools for that job.

By the end, you should be able to:

- Explain how generator execution moves between creation, running, suspension and termination, with an execution trace rather than a memorized definition.
- Delegate to an iterable or subgenerator, distinguish yielded items from the subgenerator's final result, and explain when a manual `for` loop is sufficient.
- Predict the behavior of `next`, `send`, `throw` and `close`, including priming and delegation to ordinary iterators that lack generator-specific methods.
- Compose a source, parser, filter, transform and consumer into a synchronous pull-based pipeline; verify that requesting a result does not automatically consume the entire input.
- Write typed, independently testable stage interfaces with explicit validation and consumption contracts.
- Analyze time, working memory, retained data and failure behavior; distinguish iterator borrowing from ownership.
- Implement and defend a multi-stage pipeline without AI assistance, test empty and failing inputs, and identify a counterexample to an incorrect assumption.

These skills prepare you for the module's lazy log stream and timing decorator project, and later for the stage-level streaming-log-processing toolkit. They also establish groundwork for data engineering and ML input processing. This lesson is not a distributed data-processing framework or an asynchronous programming tutorial.

## 2. Prerequisites, dependencies and boundaries

Complete the following diagnostics before starting the associated activities. Do not use successful file authoring as evidence that you personally passed an earlier lesson.

| Prerequisite | Quick diagnostic | Remediation if you cannot explain it |
|---|---|---|
| M03 loops, M04 functions and scope | Trace a function call inside a loop; explain why a local variable can have a different value in each call. | Revisit loops, local scope and function arguments. |
| M06 exceptions and resource management | Explain the order of `try`, `except`, `finally` when an operation fails; read a synthetic UTF-8 file inside `with`. | Revisit exception handling and safe file lifetime. |
| M07 incremental file processing | Explain why reading one line differs from reading all lines into a list. | Revisit streaming text and JSONL lessons. |
| M09 basic testing/debugging | Write a test with an expected result determined from the requirement, not the implementation. | Review assertion checks and unit tests. |
| M10 classes and M11 interfaces | Explain why an annotation is not automatic runtime validation; distinguish an object from a name referencing it. | Revisit type contracts and object identity. |
| 12.01 — iterables, iterators and generators | Predict `next(it)`, `list(it)`, then `list(it)` for `it = iter([1, 2, 3])`. | Revisit single-pass iteration and `StopIteration`. |
| 12.02 — generator expressions and memory trade-offs | Explain why `sum(x*x for x in range(5))` and `list(x*x for x in range(5))` have different storage needs. | Revisit lazy computation, materialization and measurement. |

Module 12 admission also requires explaining a closure (from M04); this is more directly used by decorators later. M08 supplies the environment and package workflow, and M11 supplies generic and callable contracts. No advanced M13 data-model or M27 runtime knowledge is required.

**Boundaries:** 12.08 owns full early termination, `GeneratorExit`, deterministic cleanup, PEP 479 failure analysis and consumer exceptions; here we cover the control operations needed to reason about delegation and safe composition. 12.06–07 own implementation and composition of context managers. 12.04–05 own decorators and signature preservation. M14 owns the broader standard-library iteration toolkit. M19 owns concurrency and asynchronous generators; M21 owns profiling and optimization; M27 owns interpreter internals. Do not treat synchronous generator execution as parallelism or asynchronous I/O. The curriculum's authoring order and recommended learning order differ: the cleanup lesson is authored next, while the roadmap recommends studying context-manager lessons 12.06 and 12.07 before 12.08.

## 3. Learning workflow, environment and practical safety

For each demonstration: predict the result, draw the execution path, type the code, run it, compare output with your prediction, and change one condition. For independent activities, derive expected results on paper first. Keep a small evidence record of your mistakes and repairs.

Use a supported Python 3.13 patch release in the existing isolated environment from M08. Confirm the interpreter:

```bash
python --version
python -c "import sys; print(sys.implementation.name); print(sys.executable)"
```

Use `python3` or `py -3.13` if that is the command for your environment. Copy each `python` block into its own temporary `demo.py` and run `python demo.py`, unless the block has explicit filename instructions. The guided implementation and tests in §§11–14 have named temporary scripts so the tests check the exact implementation. They are not new files in the curriculum tree. All other Python blocks are standalone. Use normal execution mode, not `-O`. Assertions in demonstrations are verification checks, not validation of raw inputs.

Safety and accessibility: no network, packages, GPU, API keys, paid services or administrator privileges are needed. Use a disposable directory you own and synthetic data only. All examples are finite; do not substitute an infinite iterator or an untrusted iterable with arbitrary execution behavior. Limit exercise sources to 100 short records and messages to 80 characters unless the limit-rejection test explicitly supplies one additional item or an overlong record. These limits are local instructional constraints, not production security guarantees. In the memory reasoning examples, any collections are small. Use a 10-second execution timeout where supported; interrupt with Ctrl+C if a local example unexpectedly hangs. Close owned resources, never use real logs or credentials as fixtures, and retain only sanitized evidence. Do not run unknown commands suggested by an AI coding tool.

## 4. First principles — delegation and composition

| Term | Meaning |
|---|---|
| Generator function | A function whose body includes a `yield` expression; calling it gives a generator object. |
| Generator object | A stateful, single-pass iterator that can suspend and resume the function's execution. |
| Caller / consumer | Code that requests a result or invokes a control method on a generator. |
| Delegating generator | A generator that lets another iterable produce values through `yield from`. |
| Subiterator | The iterator obtained from that iterable. It need not itself be a generator. |
| Subgenerator | A generator object acting as a subiterator. |
| Suspension | Pausing at a yield point while retaining the state needed for later execution. |
| Resumption | Continuing execution using a generator control method. |
| Termination value | A final value associated with normal iterator termination; distinct from yielded data. |
| Pipeline | Connected processing stages whose output becomes input to the next stage. |
| Pull-based processing | A downstream request initiates the upstream work necessary to supply the requested result. |
| Ownership | Responsibility to manage a resource's lifetime and perform required cleanup. |
| Borrowing | Using a resource or iterator without assuming responsibility for closing it. |

Delegation and composition are related but not identical. Delegation transfers part of the generation work to another iterable; pipeline composition connects processing steps, such as parsing and filtering. You can implement many pipelines with ordinary loops inside generator functions. `yield from` is useful when you want to relay an iterable's values unchanged and, when applicable, its termination value and supported control operations.

Imagine a receiver requesting data from two finite sensors. A generator can yield all the readings from the first source and then the second, without combining both into a new list. That is delegation. If a downstream stage converts readings into a different unit, that is transformation. If it passes only readings above a threshold, that is filtering. The consumer need not know how each step is implemented, but must know its contract.

```text
Consumer --next()--> delegating generator --advance--> subiterator
Consumer <-- value -- delegating generator <-- value -- subiterator

Pipeline (data flow): source --> parse --> filter --> transform --> consumer
Pipeline (demand):    source <-- parse <-- filter <-- transform <-- next()
```

The arrows depict logical control and value flow, not threads, network messages or memory addresses. The generator does not perform work while suspended unless some external caller resumes it. It is not a separate background process.

## 5. `yield from`: syntax, ordinary iterables and subgenerators

### 5.1 Start with a relay loop

In a plain relay, the loop obtains an item and yields it to the caller. If there is no transformation, the loop can often be written more directly with delegation.

```python
from collections.abc import Iterable, Iterator


def relay_loop(values: Iterable[int]) -> Iterator[int]:
    for value in values:
        yield value


def relay_delegate(values: Iterable[int]) -> Iterator[int]:
    yield from values


print(list(relay_loop([10, 20, 30])))
print(list(relay_delegate((10, 20, 30))))
print(list(relay_delegate([])))
```

Expected output:

```text
[10, 20, 30]
[10, 20, 30]
[]
```

Both functions deliver the same sequence for equivalent finite sources under ordinary `next`/`for` consumption. This is not a complete equivalence of generator control behavior. The explicit loop neither captures the upstream termination value nor automatically forwards the full control protocol. You will test those differences later.

When the generator reaches `yield from values`, Python obtains an iterator from `values`. The expression stays active until that iterator finishes or an interruption changes control flow. If the iterable is empty, there is nothing to forward; execution continues after the delegation. If `values` is not iterable, entering the delegation raises `TypeError`. The generator call itself usually succeeds because its body has not yet executed.

### 5.2 Concatenation without materializing intermediate collections

```python
from collections.abc import Iterable, Iterator


def readings() -> Iterator[int]:
    yield 40
    yield 50


def concatenate(first: Iterable[int], second: Iterable[int]) -> Iterator[int]:
    yield from first
    yield from second


stream = concatenate([10, 20, 30], readings())
print(next(stream))
print(list(stream))
print(list(stream))
```

Expected output:

```text
10
[20, 30, 40, 50]
[]
```

The first list already exists. Delegation does not erase its storage. The second generator is created as a call argument before `concatenate` is called, but its body waits until it is reached and advanced. This is an important distinction between creating an object, evaluating an expression and executing a generator body.

### 5.3 `yield` a collection versus `yield from` a collection

```python
def one_item():
    yield [1, 2]


def two_items():
    yield from [1, 2]


print(list(one_item()))
print(list(two_items()))
```

Expected output: `[[1, 2]]` then `[1, 2]`.

`yield` passes one object, even if the object happens to be iterable. `yield from` iterates the object and passes its items. It does not recursively flatten arbitrary nested collections. A nested list can itself be a yielded item. Strings and dictionaries are iterable too: delegation to a string yields characters and delegation to a dictionary ordinarily yields keys. Choose the intended record boundary rather than using `yield from` mechanically. For transformations or filtering, write the loop that expresses the operation.

## 6. Returning a result from a generator

### 6.1 Two different channels: items and termination

Ordinary generator consumption handles values produced at yield points. A generator's `return` ends that object's execution; it does not emit another item. Python represents normal completion to a manual consumer as `StopIteration`. The exception has a `.value` attribute containing the returned result (or `None` for a bare return/fall-through). A `for` loop handles this termination internally and does not expose the final result.

```python
from collections.abc import Generator


def chunk() -> Generator[int, None, int]:
    yield 1
    return 2


manual = chunk()
print(next(manual))
try:
    next(manual)
except StopIteration as stopped:
    print("final:", stopped.value)

print("normal traversal:", list(chunk()))
```

Expected output:

```text
1
final: 2
normal traversal: [1]
```

Catch `StopIteration` only around the operation for which exhaustion is expected. Do not catch arbitrary processing errors as if they were normal termination. Do not try to implement a generator return by explicitly raising `StopIteration` from its body; a modern Python generator transforms such an escaping exception into a runtime error (detailed in 12.08).

### 6.2 Capture a subgenerator's final result

This is the core roadmap example. Predict it before running.

```python
from collections.abc import Generator, Iterator


def chunk() -> Generator[int, None, int]:
    yield 1
    return 2


def outer() -> Iterator[int]:
    result = yield from chunk()
    yield result


assert list(outer()) == [1, 2]
print(list(outer()))
```

Expected output: `[1, 2]`.

| Operation | `outer` | `chunk` | Consumer observes |
|---|---|---|---|
| `g = outer()` | Created | Not created yet | Generator object |
| First `next(g)` | Enters delegation | Reaches `yield 1` | `1` |
| Second `next(g)` | Receives final result `2`, then executes `yield result` | Returns `2`, terminates | `2` |
| Third `next(g)` | Finishes | Already closed | `StopIteration` |

The number `2` becomes an item only because `outer` explicitly yields it. Without that last yield, normal traversal sees `[1]`. The assignment is not performed after the first yield; it completes after the subiterator terminates normally. If the subiterator fails, the assignment need not happen.

### 6.3 Empty delegation, return values, and a manual-loop counterexample

```python
from collections.abc import Generator, Iterator


def empty_chunk() -> Generator[int, None, str]:
    yield from ()
    return "empty"


def delegate() -> Iterator[int | str]:
    status = yield from empty_chunk()
    yield status


def relay() -> Iterator[int]:
    for value in empty_chunk():
        yield value


print(list(delegate()))
print(list(relay()))
```

Expected output: `['empty']` and `[]`. The loop consumed no items and discarded the termination result. A delegating generator may still produce an output when a subiterator produces zero items. A normal list iterator's final result is typically `None`; custom iterators may set a termination value. Generator delegation is not limited to objects created by generator functions.

### 6.4 When should the return channel be used?

A nested traversal might return a count or status to a controlling generator. The outer generator can decide how to use it. But if your public API is consumed through `for`, `list`, or `sum`, do not silently rely on callers receiving that metadata. For an ingestion system, expose a separate summary object or a documented final event if consumers need one. Avoid mixing a numeric record stream with a final status string unless the contract explicitly defines the two variants. In the pipeline later in this lesson, the final consumer calculates an aggregate explicitly, which avoids hiding important data in a control signal.

## 7. Generator lifecycle and state inspection

### 7.1 Four states

`inspect.getgeneratorstate` is a useful standard-library diagnostic for a generator object. It is not a substitute for testing behavior. Conceptually:

```text
CREATED -- first next()/send(None) --> RUNNING -- yield --> SUSPENDED
                                        ^                  |
                                        |  resume          |
                                        +------------------+
RUNNING -- normal return or uncaught failure --> CLOSED
SUSPENDED -- successful close --> CLOSED (via execution/unwinding)
CREATED -- close --> CLOSED (body need not execute)
CLOSED -- next() --> StopIteration; no restart
```

The actual inspection names are `GEN_CREATED`, `GEN_RUNNING`, `GEN_SUSPENDED` and `GEN_CLOSED`. A failed operation such as a non-`None` send before the first suspension can leave a generator unstarted. An unsuccessful close that yields instead of terminating can leave it suspended. The diagram represents normal transitions, not every exceptional case. A running generator cannot be resumed reentrantly.

### 7.2 Trace all four states

```python
from inspect import getgeneratorstate


def two_values(report_state):
    count = 10
    report_state()
    yield count
    count += 5
    yield count


g = two_values(lambda: print("inside:", getgeneratorstate(g)))
print("before:", getgeneratorstate(g))
print("value:", next(g))
print("after first:", getgeneratorstate(g))
print("value:", next(g))
print("after second:", getgeneratorstate(g))
try:
    next(g)
except StopIteration:
    print("exhausted")
print("after end:", getgeneratorstate(g))
```

Expected output:

```text
before: GEN_CREATED
inside: GEN_RUNNING
value: 10
after first: GEN_SUSPENDED
value: 15
after second: GEN_SUSPENDED
exhausted
after end: GEN_CLOSED
```

The callback is a diagnostic only; the closure refers to `g`, which exists by the time the generator is first advanced. The `count` binding survives suspension, so resuming after the first yield increments the previous value rather than initializing it again. The final `yield` is not the same as termination. The generator is still suspended after emitting `15`; a further request or explicit closure ends it. Calling the function a second time creates a new generator, with its own local state.

### 7.3 State and object references in a delegated stream

```python
from inspect import getgeneratorstate


def inner():
    yield "A"
    yield "B"


def outer(child):
    yield from child
    yield "done"


child = inner()
parent = outer(child)
print(getgeneratorstate(parent), getgeneratorstate(child))
print(next(parent))
print(getgeneratorstate(parent), getgeneratorstate(child))
print(next(parent))
print(next(parent))
print(getgeneratorstate(parent), getgeneratorstate(child))
parent.close()
print(getgeneratorstate(parent))
```

Expected output:

```text
GEN_CREATED GEN_CREATED
A
GEN_SUSPENDED GEN_SUSPENDED
B
done
GEN_SUSPENDED GEN_CLOSED
GEN_CLOSED
```

The parent retains the child while delegation is active. Both are suspended when a value has been handed back to the consumer. After the child finishes, the parent may continue with its own work. The final explicit close ends the parent before another value is requested.

The runtime preserves the function's local bindings and execution position, including information needed to continue exception handling. This is an execution-state model, not a claim about exact frame layout, byte counts or allocation strategy across Python interpreters. Avoid inspecting private internals to make ordinary application decisions. More detailed frame and object-lifetime implementation belongs to M27.

## 8. Resuming execution — `next()` and `send()`

A yield expression can also receive a value when the generator resumes. In `received = yield outgoing`, `outgoing` goes to the caller first; the assignment to `received` happens on the next resumption. With `next(g)` or `g.send(None)`, the resumed yield expression evaluates to `None`. With a non-`None` send to a suspended generator, it evaluates to the value passed by the caller. The result of `send` is the next yielded item, not necessarily the value just sent.

### 8.1 A small finite two-way generator

Do this only after you understand normal iteration. The generator requests a multiplier and then emits a computed result. The explicit `None` policy makes `next` after priming a valid operation.

```python
from collections.abc import Generator


def scale_once() -> Generator[int, int | None, str]:
    multiplier = yield 10
    if multiplier is None:
        multiplier = 1
    if type(multiplier) is not int or not 1 <= multiplier <= 10:
        raise ValueError("multiplier must be an integer from 1 to 10")
    yield 10 * multiplier
    return "complete"


g = scale_once()
print("prime:", next(g))
print("computed:", g.send(3))
try:
    next(g)
except StopIteration as stopped:
    print("return:", stopped.value)

h = scale_once()
print("prime:", h.send(None))
print("default:", next(h))
h.close()
```

Expected output:

```text
prime: 10
computed: 30
return: complete
prime: 10
default: 10
```

Trace:

| Caller action | Internal effect | Result |
|---|---|---|
| `scale_once()` | Creates an unstarted object | generator |
| `next(g)` | Executes up to first yield | 10 |
| `g.send(3)` | Assigns `multiplier=3`, validates, runs to second yield | 30 |
| `next(g)` | Continues past second yield, returns a status | `StopIteration.value == 'complete'` |

A non-`None` value cannot be sent to a newly created generator because it has no suspended yield expression to receive it. Priming means advancing to the first such suspension. Try sending before priming in this controlled example:

```python
from inspect import getgeneratorstate


def receiver():
    number = yield "ready"
    yield number


g = receiver()
try:
    g.send(7)
except TypeError:
    print("not primed")
print(getgeneratorstate(g))
print(next(g))
print(g.send(7))
g.close()
```

Expected output: `not primed`, `GEN_CREATED`, `ready`, `7`, each on its own line. The invalid call did not consume the generator. Sending to an already finished generator is not a way to restart it.

### 8.2 Design guidance

Bidirectional generators are useful when a controlled local protocol genuinely needs feedback from its caller, but their state transitions are harder to reason about than ordinary iterators. Prefer a straightforward function taking explicit parameters or a simple class with named operations if that expresses the problem more clearly. Use ordinary `next`-driven generators for data records. Do not treat `send` as a message queue, task scheduler or network API. It is a synchronous call; control returns after another yield, termination or failure.

## 9. `throw()`, `close()` and the delegation protocol

### 9.1 Raising an exception at a suspension point

`g.throw(exception_instance)` resumes the generator by raising that exception inside it, rather than supplying a normal value. A matching handler can recover and yield again; otherwise the exception can escape and the generator terminates. This is different from an ordinary exception raised by the consumer while the generator is suspended. The latter is not automatically injected into the generator. The following is a deliberately narrow recovery protocol, not a recommendation to suppress general errors.

```python
from inspect import getgeneratorstate


def recover_once():
    try:
        yield "ready"
    except ValueError:
        yield "recovered"
    yield "finished"


g = recover_once()
print(next(g))
print(g.throw(ValueError("synthetic failure")))
print(next(g))
try:
    next(g)
except StopIteration:
    print(getgeneratorstate(g))

h = recover_once()
next(h)
try:
    h.throw(RuntimeError("unexpected"))
except RuntimeError as error:
    print(str(error), getgeneratorstate(h))
```

Expected output:

```text
ready
recovered
finished
GEN_CLOSED
unexpected GEN_CLOSED
```

Use the single-exception-argument form of `throw`. The older type/value/traceback calling form is deprecated from Python 3.12. Injecting exceptions into generators is specialized control behavior; normal pipelines should usually handle failures through explicit parsing rules and ordinary exception propagation.

### 9.2 Close as a control operation

For a generator paused at a yield, `close()` requests termination by raising `GeneratorExit` at that suspension point. Normal cleanup can then run. If a generator responds to the close request by yielding another item, the close call raises `RuntimeError`. An unexpected exception from cleanup can propagate. Calling close on an already closed generator is harmless under normal generator behavior. A never-started generator's body does not have to run during closure: avoid acquiring a resource outside the protected execution scope and assuming an unstarted generator will release it later.

```python
from inspect import getgeneratorstate


def tracked(events: list[str]):
    events.append("entered")
    try:
        yield "row"
        yield "another row"
    finally:
        events.append("released")


events: list[str] = []
g = tracked(events)
print(next(g))
print(events)
g.close()
print(events, getgeneratorstate(g))
g.close()
print(events)

never_started = tracked(events)
never_started.close()
print(events, getgeneratorstate(never_started))
```

Expected output:

```text
row
['entered']
['entered', 'released'] GEN_CLOSED
['entered', 'released']
['entered', 'released'] GEN_CLOSED
```

The event list is a tiny synthetic stand-in for a resource. The actual design requirement is deterministic ownership, not logging a cleanup word. A `break` in a consuming loop does not promise generator closure. Hold an explicit reference and close the owned generator when its lifetime ends, or use an appropriate resource scope. The deeper cleanup/failure matrix is the subject of 12.08.

**Version note — Python 3.13:** a generator that catches `GeneratorExit` and returns a value can now return that value from `close()`. Older releases did not expose that value through `close`. Most ordinary cleanup code should simply finish without returning special close metadata. Do not confuse the close result with the ordinary final result of delegation.

```python
def final_on_close():
    try:
        yield "started"
    except GeneratorExit:
        return "closed explicitly"


g = final_on_close()
print(next(g))
print(g.close())
print(g.close())
```

Expected output on Python 3.13: `started`, `closed explicitly`, `None` on separate lines. This is a version demonstration, not the preferred resource-cleanup pattern.

### 9.3 What delegation forwards

During active `yield from` delegation, the parent and child work as one logical stream for the supported generator control operations. The current child can be a plain iterator, so do not assume every method exists.

| Caller action on parent | Normal delegation behavior |
|---|---|
| `next(parent)` or `parent.send(None)` | Requests the next item from the active subiterator. |
| `parent.send(value)` with non-`None` | Calls the subiterator's `send` if supported; an unsupported operation fails. |
| `parent.throw(exc)` (ordinary exception) | Offers the exception to the active subiterator's `throw` when available; otherwise raises it in the delegating generator. |
| `parent.close()` / injected `GeneratorExit` | Attempts the active subiterator's `close` when available, then unwinds the delegating generator, unless another failure changes the outcome. |
| Subiterator ends normally | Continues the parent, with its termination value as the result of `yield from`. |
| Subiterator raises a different exception | Propagates it into the parent, where a matching handler may handle it. |

The table applies to active delegation, not to a parent paused at some unrelated yield before or after that delegation. The close operation does not transform the child's close return value into an ordinary delegation result. The parent may run its own cleanup. When a method exists but fails, do not interpret that as normal exhaustion unless the iteration contract specifies it.

### 9.4 A delegated two-way conversation

```python
from collections.abc import Generator


def sub() -> Generator[str, str | None, str]:
    message = yield "ready"
    try:
        yield "received:" + str(message)
    except ValueError:
        yield "corrected"
    return "child done"


def parent() -> Generator[str, str | None, None]:
    status = yield from sub()
    yield "parent:" + status


g = parent()
print(next(g))
print(g.send("hello"))
print(g.throw(ValueError("retry")))
print(next(g))
print(next(g, "exhausted"))
```

Expected output:

```text
ready
received:hello
corrected
parent:child done
exhausted
```

Trace the suspension after each request. The first message is sent into the child, not to the parent's `status` variable. The injected exception is raised at the child's second yield. The child handles it and produces another output. When it returns, the parent receives the status and explicitly emits a final item. With a plain `for value in sub(): yield value` wrapper, a value sent to the wrapper's yield would be ignored rather than forwarded, unless you implement that logic yourself.

### 9.5 A plain iterator is not a full generator

```python
from inspect import getgeneratorstate


def parent():
    yield from [1, 2]


g = parent()
print(next(g))
print(g.send(None))
g.close()

h = parent()
print(next(h))
try:
    h.send(99)
except AttributeError:
    print("list iterator has no send", getgeneratorstate(h))

k = parent()
next(k)
try:
    k.throw(ValueError("cannot handle"))
except ValueError as error:
    print(str(error), getgeneratorstate(k))
```

Expected output on CPython 3.13:

```text
1
2
1
list iterator has no send GEN_CLOSED
cannot handle GEN_CLOSED
```

An unsupported non-`None` send can raise `AttributeError` or `TypeError`, depending on the underlying iterator. The example catches the specific exception for the built-in list iterator, not a universal exception policy. A plain iterator may lack `close`; that alone does not make delegation invalid. The parent's generator control operations do not magically add capabilities to the child.

### 9.6 Exception propagation through nested delegation

```python
def failing_child():
    yield "first"
    raise ValueError("bad synthetic record")


def parent():
    yield from failing_child()
    yield "not reached"


g = parent()
print(next(g))
try:
    next(g)
except ValueError as error:
    print(str(error))
print(next(g, "closed"))
```

Expected output: `first`, `bad synthetic record`, `closed`. Prior values are not rolled back. The parent can handle a specific exception around `yield from` if a recovery policy requires it, but it cannot restart a closed child automatically. In a real processing system, retry semantics, data consistency and idempotency must be designed separately; do not pretend that generator delegation provides transactions.

## 10. Choosing typed contracts and designing pipeline stages

Use the type that expresses the consumer's actual needs. The generic interfaces are imported from `collections.abc` for new code. These annotations describe a static contract and do not automatically validate incoming values or enforce one-pass behavior at runtime.

| Contract | What it communicates | What it does not promise |
|---|---|---|
| `Iterable[T]` | The caller can obtain an iterator producing `T` items. | Repeatability, length, indexing, resource ownership. |
| `Iterator[T]` | The object can be advanced to obtain `T` items. | Support for `send`, `throw`, `close` or a useful final result. |
| `Generator[Y, S, R]` | Generator-specific protocol; output `Y`, sent values `S`, normal return `R`. | That arbitrary control sequences are valid, that input is validated, or that cleanup ownership is transferred. |

For simple stages, use `Iterable[T]` at input boundaries and `Iterator[U]` for output if you want to expose just iteration. If the caller is explicitly responsible for closing the returned generator or depends on its control methods, `Generator[U, None, None]` is more informative. A generator accepts `next()` as a resumption operation even when the advertised non-priming send type is not `None`; design the body accordingly or document a narrower protocol. Include `None` in the send contract when the implementation deliberately handles it. The send type is contravariant in the typing model from M11: it describes input to the generator, while yield and return types describe outputs. Do not use variance as a runtime validation rule.

Design by responsibility:

| Stage | Input → output | Contract |
|---|---|---|
| Source | local iterable → raw values | Read incrementally, respect source ownership and count bound. |
| Parser | raw object → validated record | Validate record shape and values; fail with explicit error. |
| Filter | validated record → selected record | Preserve ordering and do not silently accept invalid data. |
| Transform | selected record → useful numeric value | Convert units with documented arithmetic. |
| Consumer | numeric values → result | Decide whether to stop early, aggregate, or materialize intentionally. |

The pipeline's public interface needs a contract for source order, invalid records, partial consumption, memory, and resources. Choose those rules before writing code. A common engineering error is starting with a generator chain and deciding only later which stage validates, who closes it, and what a failure means.

## 11. Guided implementation — a lazy latency-record pipeline

**Exercise G01 — Intermediate.** Goal: translate small, explicit requirements into reusable stages. This lesson's synthetic example resembles a log-processing or ML inference telemetry preprocessing task. It is not a production telemetry parser. The only accepted input is a local finite iterable of raw objects representing short comma-delimited records. The source count and line length limits are deliberately small. The optional whitespace policy includes Unicode whitespace handled by `str.strip`; only numeric digits are restricted to ASCII. No credentials, real telemetry or untrusted file are needed.

### 11.1 Requirements and contract

- Each raw record must be a string of at most 80 characters, in the form `LEVEL,ms`, where level is `INFO` or `ERROR` and `ms` is an ASCII decimal integer in 0–60,000. Surrounding whitespace and a trailing newline are permitted; empty fields, additional commas, signed numbers, unsupported levels and non-string values fail. Length is checked before stripping; no more than five digits are accepted (leading zeros allowed within that width).
- Validate every record actually pulled, including `INFO` records that will later be filtered out. A bad input must raise `ValueError` with a safe record number or a non-sensitive count-limit message. Do not include raw record contents in exceptions. Runtime validation is explicit, not an assertion or annotation.
- Accept at most 100 records. On requesting more data, reject the 101st observed item rather than silently truncating. No extra read merely to check completeness when the consumer stops early. If a malformed raw object appears before that boundary, the malformed-record policy applies first.
- Yield only `ERROR` durations, converted from milliseconds to integer microseconds by multiplying by 1,000. Preserve input order and duplicates; an error with duration zero is valid. Each result is independent of later records.
- Do not construct an intermediate list, sort the input or traverse it twice. No hidden work during construction of the pipeline. The pipeline is synchronous, single-pass, and borrows its iterable; the caller owns any external resources and must keep them valid for the whole consumption scope.
- This is a fail-fast pipeline. If a later record is invalid, earlier outputs may already have been consumed. No retry, quarantine, rollback, exactly-once processing or transaction guarantee is provided.

Example fixture:

| Raw record | Validated record | Output |
|---|---|---|
| `INFO,5` | `(INFO, 5)` | none (filtered) |
| `ERROR,0` | `(ERROR, 0)` | 0 |
| `ERROR,12` | `(ERROR, 12)` | 12000 |
| `INFO,8` | `(INFO, 8)` | none |
| `ERROR,3` | `(ERROR, 3)` | 3000 |

Expected full traversal: `[0, 12000, 3000]`. Compute this independently on paper. Expected aggregate for this fixture: `15000` microseconds, three selected records. Empty input gives no outputs and an aggregate of zero. A fixture `['ERROR,4', 'INFO,bad']` emits 4000 first, then fails on the second request. Filtering before parsing would miss the invalid INFO record and violate the contract.

### 11.2 Architecture and implementation steps

```text
caller owns source
  |
  v
raw iterable -> parse_records -> error_durations -> to_microseconds -> consumer
                   |                   |                 |
             validated tuple       integer ms       integer us
```

Use a small immutable tuple for the intermediate record. A class or dataclass would also work but is unnecessary for two values and no behavior. Parse only a single record at a time. Keep the record counter in the parser, not in global state. Separate conversion from filtering to make both easy to test, and use delegation for the final relay. The outer generator does not need to expose a return value; the consumer controls aggregation.

Save the following complete code as **`pipeline.py`** in the disposable exercise directory. Run `python pipeline.py`. The same file is imported by the test suite later; do not copy a second implementation into the tests.

```python
from collections.abc import Generator, Iterable, Iterator

MAX_RECORDS = 100
MAX_CHARS = 80
MAX_MS = 60_000
Record = tuple[str, int]


def parse_records(rows: Iterable[object]) -> Iterator[Record]:
    for number, raw in enumerate(rows, start=1):
        if number > MAX_RECORDS:
            raise ValueError("record count limit exceeded")
        if not isinstance(raw, str) or len(raw) > MAX_CHARS:
            raise ValueError(f"invalid record {number}")
        fields = raw.strip().split(",")
        if len(fields) != 2:
            raise ValueError(f"invalid record {number}")
        level, text = (field.strip() for field in fields)
        if (
            level not in ("INFO", "ERROR")
            or not 1 <= len(text) <= 5
            or not text.isascii()
            or not text.isdecimal()
        ):
            raise ValueError(f"invalid record {number}")
        duration = int(text)
        if duration > MAX_MS:
            raise ValueError(f"invalid record {number}")
        yield level, duration


def error_durations(records: Iterable[Record]) -> Iterator[int]:
    for level, duration in records:
        if level == "ERROR":
            yield duration


def to_microseconds(values: Iterable[int]) -> Iterator[int]:
    for value in values:
        yield value * 1_000


def pipeline(rows: Iterable[object]) -> Generator[int, None, None]:
    yield from to_microseconds(error_durations(parse_records(rows)))


def main() -> None:
    rows = ["INFO,5", "ERROR,0", "ERROR,12", "INFO,8", "ERROR,3"]
    print(list(pipeline(rows)))
    print(sum(pipeline(rows)))


if __name__ == "__main__":
    main()
```

Expected output:

```text
[0, 12000, 3000]
15000
```

The `main` function traverses the small **repeatable list** twice by building two separate pipelines to demonstrate two consumer choices. Each individual pipeline traverses its source once. For a real one-pass iterator, choose one consumer or compute both required metrics in a single pass. Do not copy this illustrative double traversal onto a non-repeatable source. `list` in the demonstration is a deliberate, bounded output inspection; the stages do not materialize their inputs. `Record` describes already-validated internal data. The two downstream stages assume that their inputs satisfy that contract; they are not public untrusted-input parsers. If used separately, their callers must provide correctly formed records. The pipeline borrows the raw source; `close()` on the outer generator is not a contractual guarantee that an arbitrary chain of ordinary loops closes every upstream resource.

### 11.3 Code walkthrough

`enumerate` associates the consumed item with a one-based record number. The counter belongs to each parser generator. The input is treated as `object` because it has not yet been validated. `isinstance` narrows the type to `str` for the subsequent text operations. The guard for length prevents processing a long string inside the parser, but cannot undo any memory already allocated by an upstream reader. `split` creates a tiny bounded collection because the raw string is at most 80 characters. The tuple assignment consumes exactly two stripped fields. `isascii` and `isdecimal` together define the accepted digit set; the width check bounds integer conversion. The `MAX_MS` check implements the numeric domain bound. A tuple is yielded only after all checks pass.

`error_durations` is a pure local filter in the sense that it does not perform external I/O or mutate records, though iterating it still advances upstream state. `to_microseconds` applies a deterministic unit conversion. The final `yield from` relays converted values to the caller. It forwards control to the active immediate subiterator; it does not turn the upstream `for` loops into full bidirectional delegation.

## 12. Execution tracing and incremental consumption

### 12.1 Follow demand, not just the data-flow diagram

When the caller first calls `pipeline(rows)`, it receives an unstarted generator. On the first `next`, the outer generator creates the stage objects and delegates to the converter. The converter's loop asks the filter for a value. The filter asks the parser, which advances the source. The first record `INFO,5` is valid but does not pass the filter. The filter requests another record. `ERROR,0` is valid and selected. The converter returns `0` microseconds to the consumer. At that point there is no need to read the remaining three records.

| Demand | Records newly pulled | Filtered output | Consumer sees |
|---|---|---|---|
| Construct pipeline | none | none | generator object |
| First next | INFO,5; ERROR,0 | 0 ms | 0 us |
| Second next | ERROR,12 | 12 ms | 12000 us |
| Third next | INFO,8; ERROR,3 | 3 ms | 3000 us |
| Fourth next | exhaustion check | none | StopIteration |

The number of input items per request is variable. A filter may examine many rejected items before finding an acceptable item. Lazy execution means processing on demand, not exactly one source read per result. A long sequence of rejected items or a blocking source can delay the first output. It also means an invalid input that is never requested is never validated. Do not use a partially consumed pipeline as proof of full dataset validity.

### 12.2 Observe pull counts with a small synthetic source

Save the following as `trace_pipeline.py` alongside `pipeline.py` and run it. The input list is finite. The `observed` list deliberately retains a bounded history for test evidence, not as a production tracing strategy.

```python
from collections.abc import Generator
from pipeline import pipeline


def tracked(rows: list[str], observed: list[str]) -> Generator[str, None, None]:
    for row in rows:
        observed.append(row)
        yield row


seen: list[str] = []
raw = tracked(["INFO,5", "ERROR,0", "ERROR,12", "INFO,8", "ERROR,3"], seen)
g = pipeline(raw)
try:
    print("creation:", seen)
    print("first:", next(g), seen)
    print("second:", next(g), seen)
    print("rest:", list(g), seen)
    print("again:", list(g))
finally:
    try:
        g.close()
    finally:
        # The caller owns this source independently of the processing stages.
        raw.close()
```

Expected output:

```text
creation: []
first: 0 ['INFO,5', 'ERROR,0']
second: 12000 ['INFO,5', 'ERROR,0', 'ERROR,12']
rest: [3000] ['INFO,5', 'ERROR,0', 'ERROR,12', 'INFO,8', 'ERROR,3']
again: []
```

The source is fully exhausted on the normal path. The explicit `Generator[str, None, None]` return contract exposes its close operation, and the caller closes it independently in `finally` for an interrupted path. The next section implements resource ownership using a context scope instead of relying on generator finalization.

### 12.3 Independent one-pass aggregation reasoning

An incremental aggregate can maintain two integers, `count` and `total`. For each output, increment count and add the value to total. After processing k selected records, the invariant is that count equals k and total equals the sum of those k outputs. Base case: before reading anything, both are zero. Inductive step: adding the next record increases count by one and increases total by its value, so the invariant is preserved. If an exception occurs, the aggregate is partial; do not publish it as a successful full-input summary. You will implement and test this in E02. The existing `sum` example computes only the total; it does not count outputs.

## 13. Resource ownership, early termination and safe composition

### 13.1 Choose an owner before connecting stages

A generator's suspension can retain an open file, database cursor, another iterator or a large object. Suspending is not closing. The following policies differ:

- **Borrowed resource:** caller opens and closes it; stages only read within that scope. This is the policy for `pipeline(rows)`.
- **Owned resource:** generator or a containing scope acquires a resource and explicitly arranges release. The API must document the lifetime and how partial consumption is closed.
- **Transferred iterator ownership:** delegation may forward close to an active child. If the child is shared elsewhere, closing it can affect other consumers. Avoid sharing a live generator unless the shared consumption and cleanup behavior is intentional.

For this lesson, prefer caller-owned I/O. The consumer can stop after one result without reading the rest; the caller is still responsible for closing its input. A `with` block is used here as a previously learned M06 mechanism, not as an implementation of a new context manager. It is also possible to design a generator that owns its input, but that design needs additional cleanup checks in 12.08. Do not rely on garbage collection timing or assume that closing the last stage automatically walks through all arbitrary upstream iterators.

### 13.2 Guided activity G02 — safely consume a borrowed input

**Difficulty:** intermediate; prerequisites M06/M07 and G01. **Purpose:** demonstrate partial consumption, deferred failure, and ownership in an in-memory resource without disk or network access. **Contract:** use the exact pipeline from §11, caller opens the text stream, caller closes it even if processing fails. Close the returned pipeline in `finally` before exiting the resource scope. Do not read the stream outside that scope. Synthetic strings only; all lengths and count limits from G01 apply.

Save as `borrowed_input.py` alongside `pipeline.py`:

```python
from io import StringIO
from pipeline import pipeline

with StringIO("INFO,5\nERROR,0\nERROR,12\n") as handle:
    stream = pipeline(handle)
    try:
        print("first:", next(stream))
        print("inside closed:", handle.closed)
    finally:
        stream.close()
print("outside closed:", handle.closed)

with StringIO("ERROR,4\nINFO,bad\n") as handle:
    stream = pipeline(handle)
    try:
        print("first:", next(stream))
        next(stream)
    except ValueError as exc:
        print("rejected:", str(exc))
    finally:
        stream.close()
print("failure closed:", handle.closed)
```

Expected output:

```text
first: 0
inside closed: False
outside closed: True
first: 4000
rejected: invalid record 2
failure closed: True
```

The first part intentionally consumes only a prefix. The second part demonstrates that a malformed record raises on demand after an earlier valid output. The caller's `with` scope closes the handle even if the generator raises. The example catches the expected validation error for demonstration; a real application must decide how to report an unsuccessful processing attempt. Do not catch broad exceptions simply to make the program appear successful. `StringIO` is an in-memory text stream; this is a lifetime test, not a disk I/O benchmark.

Guided changes: replace the input with an empty string and use `next(stream, None)`; reason about the result. Then move the initial `next` outside the `with` block in a controlled failure demonstration and explain why that violates the ownership contract. Restore the safe scope. Record normal, empty, partial and failing outcomes and the `.closed` flag. For a temporary file variation, create a tiny UTF-8 fixture inside an authorized temporary directory, open with `encoding='utf-8'`, and remove only your own temporary fixture after the handle closes. Do not use external or personal files.

### 13.3 Delegation closes a child, not every possible upstream object

```python
def child(events):
    try:
        yield 1
        yield 2
    finally:
        events.append("child released")


def delegate(inner, events):
    try:
        yield from inner
    finally:
        events.append("parent released")


events = []
owned = child(events)
parent = delegate(owned, events)
print(next(parent))
parent.close()
print(events)
```

Expected output: `1` followed by `['child released', 'parent released']`. Active delegation forwards the close request to this child, which finishes its cleanup before the parent unwinds. This deliberately demonstrates transferred ownership; the caller is not expected to continue reading `owned` afterward. In contrast, an ordinary wrapper loop is not a full delegation of close. If a borrowed child also has other users, using `yield from` exposes a potentially consequential closure behavior. You must decide whether that is acceptable; if not, use a carefully documented borrowed iteration interface with explicit caller cleanup.

## 14. Behavioral testing and type-contract verification

### 14.1 Tests must independently describe the intended behavior

**Guided activity G03 — Intermediate.** Test the exact `pipeline.py` from G01, not a simplified copy. Expected lists and exception messages below are derived from the requirements. Cover normal, empty, duplicate and zero values, invalid types, invalid syntax, domain limits, failure after a prefix, lazy construction, one-shot behavior, bound rejection, and caller-owned resource closure. Also test generator delegation separately through a small local fixture.

Save as `test_pipeline.py` alongside `pipeline.py`, then run `python -m unittest -v test_pipeline`. All test fixtures are bounded. Do not modify the expectations to match defective code. Do not replace the real stage implementations with mocks.

```python
import unittest
from collections.abc import Generator
from inspect import getgeneratorstate
from io import StringIO
from pipeline import pipeline, parse_records


class PipelineTests(unittest.TestCase):
    def test_normal_order_and_conversion(self) -> None:
        rows = ["INFO,5", "ERROR,0", "ERROR,12", "INFO,8", "ERROR,3"]
        self.assertEqual(list(pipeline(rows)), [0, 12000, 3000])

    def test_empty_and_filtered(self) -> None:
        self.assertEqual(list(pipeline([])), [])
        self.assertEqual(list(pipeline(["INFO,1", "INFO,2"])), [])

    def test_duplicates_and_bounds(self) -> None:
        self.assertEqual(
            list(pipeline(["ERROR,0", "ERROR,60000", "ERROR,0"])),
            [0, 60_000_000, 0],
        )

    def test_parser_whitespace_and_leading_zeros(self) -> None:
        self.assertEqual(list(parse_records([" ERROR , 00012 \n"])), [("ERROR", 12)])

    def test_invalid_records(self) -> None:
        invalid: list[object] = [None, 7, "", "WARN,1", "ERROR,1,2", "ERROR,-1",
                                 "ERROR,+1", "ERROR,1.0", "ERROR,60001", "ERROR,１２",
                                 "ERROR,000001", "ERROR,", "ERROR,1" + " " * 80]
        for value in invalid:
            with self.subTest(value_type=type(value).__name__):
                with self.assertRaisesRegex(ValueError, "^invalid record 1$"):
                    list(pipeline([value]))

    def test_validate_before_filter_and_partial_failure(self) -> None:
        g = pipeline(["ERROR,4", "INFO,bad"])
        self.assertEqual(next(g), 4000)
        with self.assertRaisesRegex(ValueError, "^invalid record 2$"):
            next(g)
        self.assertEqual(getgeneratorstate(g), "GEN_CLOSED")
        self.assertEqual(list(g), [])

    def test_lazy_pull(self) -> None:
        seen: list[str] = []

        def source() -> Generator[str, None, None]:
            for row in ["INFO,1", "ERROR,2", "ERROR,3"]:
                seen.append(row)
                yield row

        raw = source()
        g = pipeline(raw)
        try:
            self.assertEqual(seen, [])
            self.assertEqual(next(g), 2000)
            self.assertEqual(seen, ["INFO,1", "ERROR,2"])
        finally:
            try:
                g.close()
            finally:
                raw.close()
        self.assertEqual(seen, ["INFO,1", "ERROR,2"])

    def test_one_shot_source(self) -> None:
        raw = iter(["ERROR,3", "ERROR,1"])
        g = pipeline(raw)
        self.assertEqual(list(g), [3000, 1000])
        self.assertEqual(list(g), [])
        self.assertEqual(list(pipeline(raw)), [])

    def test_count_boundary(self) -> None:
        self.assertEqual(sum(pipeline(["ERROR,1"] * 100)), 100_000)
        g = pipeline(["ERROR,1"] * 101)
        for _ in range(100):
            self.assertEqual(next(g), 1000)
        with self.assertRaisesRegex(ValueError, "^record count limit exceeded$"):
            next(g)

    def test_source_error_is_not_exhaustion(self) -> None:
        def broken() -> Generator[str, None, None]:
            yield "ERROR,2"
            raise OSError("synthetic source error")

        raw = broken()
        g = pipeline(raw)
        try:
            self.assertEqual(next(g), 2000)
            with self.assertRaisesRegex(OSError, "synthetic source error"):
                next(g)
        finally:
            try:
                g.close()
            finally:
                raw.close()

    def test_borrowed_resource_partial(self) -> None:
        with StringIO("ERROR,2\nERROR,3\n") as handle:
            g = pipeline(handle)
            try:
                self.assertEqual(next(g), 2000)
            finally:
                g.close()
            self.assertFalse(handle.closed)
        self.assertTrue(handle.closed)

    def test_borrowed_resource_failure(self) -> None:
        handle = StringIO("ERROR,2\nINFO,bad\n")
        with self.assertRaisesRegex(ValueError, "invalid record 2"):
            with handle:
                g = pipeline(handle)
                try:
                    self.assertEqual(next(g), 2000)
                    next(g)
                finally:
                    g.close()
        self.assertTrue(handle.closed)

    def test_delegation_result_and_control(self) -> None:
        def inner() -> Generator[int, int | None, str]:
            received = yield 1
            yield 0 if received is None else received
            return "done"

        def outer() -> Generator[int | str, int | None, None]:
            result = yield from inner()
            yield result

        g = outer()
        self.assertEqual(next(g), 1)
        self.assertEqual(g.send(7), 7)
        self.assertEqual(next(g), "done")
        with self.assertRaises(StopIteration):
            next(g)
        self.assertEqual(getgeneratorstate(g), "GEN_CLOSED")

    def test_active_delegation_close_order(self) -> None:
        events: list[str] = []

        def inner() -> Generator[int, None, None]:
            try:
                yield 1
            finally:
                events.append("inner")

        def outer() -> Generator[int, None, None]:
            try:
                yield from inner()
            finally:
                events.append("outer")

        g = outer()
        self.assertEqual(next(g), 1)
        g.close()
        self.assertEqual(events, ["inner", "outer"])


if __name__ == "__main__":
    unittest.main()
```

Expected: 14 test methods pass, including the invalid-input subtests. Test runner timing and formatting can vary. A failing test requires diagnosis, not a change to the acceptance criteria. The source test demonstrates an upstream I/O-like failure without external I/O. The resource tests verify both the fact that the borrower does not close the handle and that the owner does close it. The `test_lazy_pull` test uses a source with an observable side effect, which provides evidence of actual consumption rather than merely inspecting the returned type.

### 14.2 Mutation check — make sure a meaningful defect is detected

In a disposable copy of your exercise implementation, change the filter from `level == "ERROR"` to `level == "ERROR" and duration > 0`. This is an intentional defect: zero is a valid latency. Before executing, identify at least two tests whose expected outputs should change. Run the original unchanged test suite, record the failures, restore the original code, and run the entire suite again. The goal is to show that your tests detect an incorrect behavior, not to maximize the number of tests. If no test fails, your acceptance checks are inadequate. Keep your original working implementation safe and do not mutate any approved curriculum file.

### 14.3 Static checking is a separate evidence path

Use the checker already installed and configured in M11, not both checkers unless needed. From the exercise directory, if mypy is available:

```bash
python -m mypy --strict --python-version 3.13 pipeline.py test_pipeline.py
```

Or use your approved Pyright configuration in strict mode targeting Python 3.13. Record the checker name, actual version, configuration, command and output. The code is intended to express its contracts with complete annotations; the runtime tests alone cannot prove static checking success. If the checker is absent, record the limitation and use the M08/M11 approved installation process when appropriate. Do not install unknown packages, suppress diagnostics broadly, add `Any`, or cast values to conceal contract violations.

For a separate negative fixture (do not run it or include it in the normal passing suite), create a small file that imports `Iterator` and `pipeline`, assigns `pipeline(["ERROR,1"])` to a variable annotated `Iterator[str]`, and asks the checker to report the incompatible element type. Predict the diagnostic category first. The exact wording depends on the installed checker. Also try a generator with an annotated `Generator[int, None, str]` return contract but an integer final return; predict the static diagnostic. These negative fixtures are checker exercises, not runtime validation. They should not be accepted just because the interpreter could create the objects. Restore or remove only your temporary checker-negative files after recording results.

## 15. Complexity, memory and performance reasoning

### 15.1 Analyze the entire path, not just the final generator

Let N be the number of source items examined (at most 100 on a successful full traversal), K the number of selected ERROR records, L the maximum input string length (80 in G01), and D the number of active stages. Assume ordinary bounded-length strings and bounded integer arithmetic in this example, no arbitrary source-side costs, and no external I/O delay. These assumptions matter: a general Python object can have expensive behavior and Python integers need more space as their magnitude grows.

| Operation | Time | Additional retained working state |
|---|---|---|
| Parse N records | O(N × L) | O(L) for current bounded record and parsing temporaries |
| Filter valid records | O(N) | O(1) references and scalar state per stage |
| Convert K durations | O(K) under bounded integer sizes | O(1) local numeric state |
| Full pipeline | O(N × L + K) plus source/consumer costs | O(D × L) conservative upper bound for fixed-size per-stage records; no list of all intermediate results |
| Consumer `sum` | O(K) under the arithmetic assumptions | O(1) local accumulator (bounded in this exercise) |
| Consumer `list` | O(K) plus produced data costs | O(K) item references plus retained item storage |

For fixed D and L, the bounded local processing state is independent of the total number of source records, under the stated assumptions. This is a theoretical analysis of the algorithm, not an assertion about exact memory bytes. The original list source, buffered I/O, retained references, result storage and diagnostics must also be counted. If the source provides arbitrarily long lines, memory can be allocated before the parser rejects them. A production reader would need an upstream length/byte budget too. The limit of 100 records does not bound wall-clock waiting time for an arbitrary iterator.

### 15.2 Counterexamples and engineering trade-offs

A pipeline with a lazy output but a stage that calls `sorted(rows)` or `list(rows)` internally can consume everything before delivering the first value. A generator that builds a growing `seen` set retains state proportional to unique items. A consumer that stores every output can erase the memory advantage of streaming. A source that blocks can make the next call slow; a filter can examine all N records before discovering that no output exists. A pipeline with many tiny stages may have more Python-level call and iterator overhead than a straightforward loop. Do not assert a speedup without measuring equivalent workloads as in 12.02.

For this lesson, verify laziness by pull counts, not by timing the creation of a generator. If you compare runtime, use the same fixture, transformation, selected items, consumption scope and termination behavior for both implementations. Count source items examined, check output equality, measure the work through consumption (not just object creation), and record the environment. No fixed latency or throughput target is imposed here. M21 owns deeper profiling and regression budgets.

## 16. Systematic debugging, review and refactoring

| Symptom | Likely reason | Investigation / corrective action |
|---|---|---|
| No results on second pass | Iterator exhausted or aliased | Check where first traversal happened; recreate only a repeatable source or document single-pass use. |
| Unexpected nested list | `yield collection` used where elements were intended | Predict result shape; replace with delegation only if appropriate. |
| Missing subgenerator final value | Manual relay or ordinary `for` discarded termination metadata | Capture `yield from` result if it belongs to the contract. |
| `TypeError` on first send | Non-None value sent before first yield | Prime with `next` or `send(None)`; test invalid state separately. |
| `AttributeError` during send | Active subiterator lacks the control method | Do not advertise full control support for a plain iterable. |
| Failure happens later than expected | Validation lives in a deferred body | Trace demand; if configuration must fail immediately, validate it in a non-generator factory before returning a generator. |
| Invalid INFO row silently disappears | Filtering applied before required validation | Separate parser from filter; test failure after an earlier valid output. |
| Zero duration missing | Truthiness or positive-only filter used | Include zero in the oracle and mutate the predicate. |
| Closing outer generator fails to close a resource | Incorrect ownership assumption or a plain loop between stages | Identify every owner and explicitly scope borrowed resources. |
| Huge memory despite generators | Source/output already materialized, or retained history | Measure the whole workload; inspect each stage's storage. |
| Hidden slow first result | Many rejected records, expensive transform or blocking source | Count pulls; measure first-result latency separately. |

**Review procedure:** reproduce with the smallest finite fixture; write the expected data and control trace; inspect the state using `getgeneratorstate` only for generator objects; isolate the stage that violates its contract; create a failing test; make the smallest change; rerun every test. Avoid inserting diagnostic `list(stream)` in production code to see what's inside: it consumes the stream. Use a fresh synthetic source, or count consumed values in a controlled test.

**Refactoring principle:** an explicit relay loop can be replaced by `yield from` when ordinary value iteration is the only promised behavior. If the public contract includes bidirectional control, termination values or resource ownership, that refactor may change observable behavior. Compare not just the result list but also control calls, exceptions and cleanup. Do not add delegation merely because it is shorter.

## 17. Independent programming exercises — attempt without AI

Use the common safety, environment and evidence rules from §§3, 11 and 14. All exercises use finite synthetic fixtures, standard library, Python 3.13, at most 100 records of at most 80 characters, no network or external resources unless explicitly described. Class implementations are not required; use simple typed functions and existing interfaces. For each exercise, write a short contract, predict normal and failure outputs, implement independently, test the edge cases, debug an intentional defect and record the results. Run a configured checker if available, otherwise record outstanding evidence. Use explicit runtime validation for external/raw inputs. Hints are progressive; stop after the first hint that unblocks you. No complete solutions are provided.

### E01 — Delegate pages and capture a summary (foundation → intermediate)

**Objective:** differentiate yielded values, returned values and nested execution. **Prerequisites:** §§5–7. **Problem:** given at most three finite pages, each containing up to five synthetic integer IDs (already validated, range 0–100), implement a page generator that yields each ID as an event tagged `id` and returns its item count. Implement a parent generator that delegates to each page and emits the total count as a tagged final event, after all IDs. Define a documented union or tuple event contract so that a count is not mistaken for a record ID. The page source is borrowed and in memory; no mutation or external resource acquisition.

Fixture `[[2, 4], [], [9]]` should emit `('id', 2)`, `('id', 4)`, `('id', 9)`, `('total', 3)` in that order. For an empty outer collection, emit only `('total', 0)`. Duplicate IDs are retained. For invalid raw page elements, either reject explicitly at the boundary or document and test a separate validator; do not silently skip them. Keep a finite input bound and do not materialize additional collections just to compute the count.

Guidance: separate the count-returning generator from the parent. Trace the parent's state when the first page yields and when it returns. Hint 1: ordinary iteration hides a final return value. Hint 2: use the assignment form of delegation for the child count; track the running total locally. Hint 3: tag IDs consistently with the parent output contract. Tests: normal fixture, empty page, empty outer collection, duplicates, boundary IDs, invalid page type/value, and no further outputs after exhaustion. Explain the operation costs in terms of total IDs and page count. Deliver the implementation, tests, trace, and a short explanation of why the total is not automatically yielded. Acceptance: exact event sequences and no incorrect extra count event, plus independent explanation of how delegation obtains the child count.

### E02 — Build a one-pass inference-latency summary (intermediate)

**Objective:** compose validation, filter, transformation and aggregation. **Prerequisites:** §§10–12, G01, basic invariants from M03. **Problem:** independently implement a similar but not identical pipeline accepting synthetic `PASS,ms` or `FAIL,ms` records. Apply the same string/digit/count/range constraints as G01, select FAIL durations, convert to microseconds, and produce a summary `(count, total_us)` only on successful full traversal. A single-pass iterator is valid input. Do not retain a collection of every selected duration. Reject malformed records, including PASS records. Use a separate parser, filter and converter, and a typed aggregate interface.

Fixture `['PASS,10', 'FAIL,0', 'FAIL,4', 'FAIL,4']` → `(3, 8000)`. Empty input → `(0, 0)`. `['FAIL,3', 'PASS,bad']` must raise rather than return a successful partial summary. For a source of exactly 100 valid FAIL records of 1 ms, expected `(100, 100000)`; 101 records must fail on full traversal. Input types, duplicate preservation, zero, order and bounded source policy mirror G01. No external I/O. Hint 1: design the parser before the filter. Hint 2: draw a consumer-to-source demand trace. Hint 3: aggregate two scalar values using the invariant in §12.3. Tests must include lazy first output, construction without input consumption, source failure, bounds, and a mutation that drops zero. Deliver typed source code, test results, invariants, trace and an architecture decision about why a generator chain was chosen over a list-based solution. Acceptance: exact summaries, genuine one-pass behavior and correct rejection; explain why partial validation is not full validation.

### E03 — Control-protocol state machine (intermediate → advanced orientation)

**Objective:** demonstrate `send`, `throw`, `close` and delegation without introducing concurrency. **Prerequisites:** §§6–9. **Problem:** create a finite subgenerator that first yields `"ready"`, accepts a scale integer from 1–5 (or `None` meaning 1), then yields the string representation of twice that scale. At that second suspension only, it may handle a synthetic `ValueError` by yielding `"retry acknowledged"` once. It returns `"done"` on completion. A parent delegates and explicitly yields `"status:done"` when the child terminates normally. A synthetic event list records cleanup exactly once for each started child and parent; use `try/finally` and no real resources. Reject invalid scale types and ranges with `ValueError`. Do not swallow other exceptions. Use `Generator[str, int | None, str]` for the subgenerator and a corresponding parent contract.

Expected normal sequence: prime → `ready`, send 3 → `6`, next → `status:done`, next → exhaustion. For recovery: prime, send 2 → `4`, throw ValueError → `retry acknowledged`, next → `status:done`, next → exhaustion. For early close while child is active: no extra output, cleanup log `['child', 'parent']`, both closed. An unstarted close should not be assumed to run the bodies. Non-None send before prime should fail; ordinary unexpected `RuntimeError` injected at a suspension should propagate. Hint 1: map each operation to the yield where execution is suspended. Hint 2: put the narrow recovery handler around the second yield, not all parsing. Hint 3: distinguish returned child status from emitted items. Deliver a state-transition table, typed implementation, independent tests for the described transitions, and explanation of the limits of a plain iterator. Acceptance: exact output and termination values, correct failure propagation and cleanup event sequence. This exercise is orientation to two-way generators; advanced failure/cleanup cases are revisited in 12.08.

### E04 — Ownership-aware early stop and design review (applied engineering)

**Objective:** independently design a local streaming reader with a borrowed source. **Prerequisites:** M06/M07, §§11–16. **Problem:** accept a caller-owned `StringIO` containing bounded synthetic records in G01's format. Implement a consumer that takes at most two selected outputs and returns a list of at most two integers; it must not read a third output merely to check that the stream is finished. It must close its own pipeline object on exit but must not close the borrowed handle. The caller wraps the handle in `with` and verifies closure afterward. Explicitly distinguish a successful prefix from a full validation of the stream. Use `next` or a bounded consumption loop; no unbounded `list` on the source.

Fixture `INFO,1\nERROR,4\nERROR,5\nERROR,bad\n` yields prefix `[4000, 5000]` without examining the malformed tail. Use a finite instrumented source or position comparison to verify no third selected output is requested. Empty input → `[]`; one ERROR record → one output. If a bad record occurs before the second selected output, the consumer raises; the caller's scope still closes the resource. A malformed tail after a prefix is not automatically a valid input. Hint 1: decide where the resource is acquired and where the generator is closed. Hint 2: bound the number of `next` calls on the pipeline, not raw source reads. Hint 3: use a `finally` for your owned pipeline and preserve the caller's handle lifetime. Deliver tests for partial, empty, early failure, ownership, malformed tail and exact output boundary, plus a before/after review of an eager implementation that reads everything. Describe whether the refactor changed observable validation semantics; it may be an intentional contract change, not a behavior-preserving refactor. Acceptance: no third demand, no leaked owned resource, correct errors, and clear documentation of prefix semantics.

## 18. Real-world applications and architectural judgment

| Discipline | How these mechanisms transfer | What still needs later study |
|---|---|---|
| Software/backend engineering | Compose paginated local records and serializers without giant intermediate lists. | HTTP pagination, retry and deadline policy, transactions, interface versioning. |
| Data engineering | Incremental parsing, record filtering and transformation before a batch sink. | Schema evolution, partitioning, checkpoints, distributed execution, data quality policy. |
| DevOps/SRE | Inspect a bounded stream of synthetic log records for selected events. | Live telemetry, backpressure, resource limits and observability systems. |
| ML engineering | Build dataset preprocessing iterators and bounded feature transformation stages. | Dataset sharding, batching, reproducibility, framework workers and training semantics. |
| MLOps / AI infrastructure | Compose inference-telemetry parsing and aggregation; inspect resource usage per stream. | Service-level metrics, isolation, schedulers, profiling, hardware and load testing. |
| Generative AI / agent engineering | Transform already-received text fragments or trace records into events for downstream processing. | Actual streaming transport, asynchronous cancellation, tool execution and privacy/security policies. |

These are engineering analogies, not claims that a particular framework internally uses `yield from`. A synchronous generator gives a pull-based interface; it does not supply transport flow control, distributed reliability, parallel processing, retries or access control. In production, the boundedness and lifetime contracts must extend beyond the local function. For example, retaining every LLM fragment for display can still grow memory, and provider/client cancellation requires explicit API support. Do not store real prompts, secrets or customer logs in practice evidence.

**Decision exercise:** compare a straightforward loop, generator stages and eager list processing for a small repeatable input where you need every transformed item twice. Then change the requirement to a large single-pass input where only an aggregate is needed. Explain which design you choose, why, how to measure it and how resource ownership changes. Prefer the simplest implementation that meets the actual contract. Record what evidence would cause you to revise your choice.

## 19. Knowledge assessment and independent AI-code review

Answer without running code or using AI first. Then verify disputed predictions using a finite experiment. Do not read a complete answer key before attempting the work.

1. What is the difference between a subiterator and a subgenerator?
2. Predict the outputs of `yield [1, 2]` and `yield from [1, 2]` under `list` consumption.
3. What does `yield from` evaluate to when a child normally returns a value?
4. Why does a `for` loop not deliver the return value of a generator as an item?
5. Explain how an empty child can still provide a termination result to its parent.
6. Draw the four generator states and the normal transitions. Why is the last emitted item not necessarily evidence of closure?
7. In `x = yield 10`, when is `x` assigned, and what can it be when resumed by `next`?
8. What happens when a non-None value is sent before priming?
9. How does a thrown exception differ from an exception raised in the consumer?
10. What happens when non-None `send` reaches a plain list iterator during delegation?
11. What does a delegating generator do on an explicit close when its active child has `close`?
12. Why does closing a parent not necessarily close every upstream resource in an arbitrary pipeline?
13. What Python 3.13 change applies to a generator that returns a value during close?
14. Why might the first result require many upstream pulls? Give an input for which there is no selected result.
15. Why is `Iterable[T]` not a promise of repeatable traversal? When would you expose `Generator[Y, S, R]` instead of `Iterator[Y]`?
16. Explain why filtering out INFO before validation can violate the log parser contract.
17. Prove the one-pass count/total invariant for the first k selected records.
18. Give two counterexamples to the statement that generators always use constant memory.
19. Why is successful partial consumption not proof of complete input validity?
20. How would you detect a generator pipeline that materializes all input before its first result?

**AI-assisted coding verification:** after your own solution, ask an AI tool to review a small sanitized implementation against your written contract. Do not accept claims of laziness, memory savings, correct cleanup or passing tests without evidence. Check whether it changed the parser/filter order, silently added a list, converted invalid data to defaults, suppressed exceptions or relaxed the maximum-record bound. Verify source and output types and rerun unchanged tests. Check a holdout input you did not give the reviewer, including a malformed nonselected record and a valid zero. Reject unexplained casts, type ignores, blanket exception handling, new dependencies, secret logging and destructive commands. Do not let an AI remove or weaken failing tests. Repair one defect without AI and explain every changed line, including why the revised implementation satisfies the original contract. Record what the reviewer missed.

## 20. Completion evidence and lesson gate

For this lesson, the following is a proposed local mastery check consistent with the roadmap. It does not replace the actual module or stage completion-gate file. Passing an author's tests or reading this lesson is not equivalent to demonstrating competence yourself.

| ID | Required evidence | Pass condition |
|---|---|---|
| G-01 | Prerequisite diagnostic | Explain single-pass iteration, lazy evaluation, exceptions and scoped file ownership without copying. |
| G-02 | Delegation trace | Correctly predict normal, empty and returned-value examples, including the manual-loop counterexample. |
| G-03 | Lifecycle trace | Observe and explain all four states, including final suspension and termination. |
| G-04 | Control protocol | Independently demonstrate priming, send, throw, close and plain iterator limitations; explain the version note. |
| G-05 | Guided implementation and tests | Run the exact guided implementation and all 14 tests; record a meaningful detected defect and restored results. |
| G-06 | Independent lazy pipeline | Complete all four independent exercises; verify equivalent outputs, lazy pull, edge cases and explicit ownership. |
| G-07 | Type and validation evidence | Document runtime boundary behavior and run the configured checker including negative cases when available; record any unavailable verification. |
| G-08 | Resource and failure evidence | Demonstrate normal, partial and failing consumption; show that caller-owned input closes deterministically. |
| G-09 | Engineering reasoning | State complexity assumptions, explain at least one counterexample, and defend a simpler alternative when appropriate. |
| G-10 | Independent defense | Answer all assessment questions, repair a defect and explain the implementation and test oracles without AI assistance. |

Keep a record with: date, OS, interpreter implementation/version, command, input fixture, expected result, actual result, pass/fail, checker/version/configuration or unavailable status, changes made, mutation result, resource-closure evidence, and remaining limitations. Store sanitized code and evidence in your local learning workspace; use the approved evidence template when available. Do not invent logs or substitute anticipated results for real execution. An unresolved correctness, safety, or mandatory verification issue blocks completion; revisit the smallest failed skill and rerun the affected checks plus the full suite. If a tool is unavailable, record the gap rather than marking the check passed.

**Key takeaways:** `yield from` delegates an iterable's value stream and applicable control behavior, and can capture normal termination metadata. Generators preserve state across suspensions, but are not restartable or concurrent by default. A lazy pipeline only requests the inputs needed for downstream demand, which can be many inputs for a single result. Define validation, memory, failure and ownership contracts explicitly. Test behavior under partial and full consumption, not just final output. The scheduled next file is `08-generator-cleanup-and-exception-propagation.md` in this subcategory; the recommended study sequence first previews/studies the context-manager lessons 12.06 and 12.07 for deeper resource reasoning. Continue only when prerequisite and completion evidence are adequate.
