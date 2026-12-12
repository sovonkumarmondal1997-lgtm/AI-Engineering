# Module 12 — Practice Questions: Iterators, Generators, Decorators and Context Managers

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**File:** `practice-questions.md` (module root)  
**Scheduled position:** 48/69 (category), 13/14 (module)  
**Revision:** 1.0  
**Reference baseline:** Python 3.13; synchronous local Python; standard library plus one compatible development-time type checker for static exercises.

> This is a formative practice bank, not an answer key or a claim of mastery. Complete solutions are intentionally withheld until you have attempted the questions. Expected fixture values and acceptance conditions in implementation exercises are specifications, not solutions or observed results.

## 1. How to use this question bank

Build on the [module README](README.md) and the eight lessons. Attempt the questions in three passes: first foundations, then execution tracing, then independent engineering. Within each pass follow the roadmap's learning order **01 → 02 → 03 → 06 → 07 → 08 → 04 → 05**. If you previously studied the files in authoring order, revisit 06/07 before the ownership exercises in 08. Complete the project using its own specification. The bank supports G03 in the [completion gate](completion-gate.md); it does not replace the gate's independent assessments A–E, the project implementation, or any LOG acceptance evidence.

For each conceptual or trace question, first write an answer with no AI, no code execution and no notes or answer key. Include the reason, not just the output. After recording your original answer, run a minimal independent experiment in a fresh local script to verify it, compare observed behavior, and correct your explanation without erasing the first attempt. For implementation questions write the contract and test oracle first, then implement without AI; official Python documentation and personal API notes may be consulted after the initial design. Use an assistant only for review after independent work, document assistance, and independently test any proposed fix. If an expected result is unclear, revisit the owning lesson and ask for a targeted review after making an attempt; do not copy a complete solution.

Use a supported patch release of Python 3.13 and the module environment instructions. Execute every trace block separately (fresh process, ordinary interpreter mode, no `-O`); some intentionally demonstrate defective code or controlled exceptions. These defects are exercises, not recommended patterns. Do not combine examples into a single global namespace. The supplied traces handle deliberate exceptions within finite examples. Budget practice in several sessions rather than a single sitting; the expanded bank may take longer than the category roadmap estimate; no speed requirement applies, and the questions themselves are required for G03. For actual file experiments use `tempfile.TemporaryDirectory`, UTF-8 synthetic data and owned or borrowed scopes as specified. Keep workloads finite, use at most 20,000 records for practice benchmarks, and retain no more than three simultaneously open files in the separate resource group practice; the integrated project retains its own two-file limit. No external files, network calls, credentials, real logs, background jobs or paid resources are required. Test invalid input with explicit runtime validation; `assert` is for testing, not production data validation. Do not execute intentionally negative static fixtures as ordinary runtime tests. Record the actual checker and diagnostic category; an unavailable checker is Blocked, not Pass.

### Question structure and prerequisites

Each lesson has three foundational questions (F), four trace or code-review questions (T), and three independent engineering exercises (A). Eight integrated exercises (I) follow. Identifiers use the original lesson number, e.g. `L08-T01`, not the authoring position. A question can be completed in stages; retain evidence for all subrequirements. The counts are planning aids, not weights or pass scores.

| Lesson and navigation | Competencies | Foundations | Traces | Engineering |
|---|---|---:|---:|---:|
| [12.01 — Iterables, iterators and generators](SC01-Iteration-Generators-and-Lazy-Pipelines/01-iterables-iterators-and-generators.md) | Protocol, cursor state, exhaustion | 3 | 4 | 3 |
| [12.02 — Generator expressions and memory trade-offs](SC01-Iteration-Generators-and-Lazy-Pipelines/02-generator-expressions-and-memory-tradeoffs.md) | Evaluation timing, buffering, measurement | 3 | 4 | 3 |
| [12.03 — Delegation, generator lifecycle and lazy pipelines](SC01-Iteration-Generators-and-Lazy-Pipelines/03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md) | Delegation, state, control flow | 3 | 4 | 3 |
| [12.06 — Context managers](SC03-Context-Managers-and-Resource-Composition/06-context-managers.md) | Ownership, entry/exit, exception policy | 3 | 4 | 3 |
| [12.07 — Context manager implementation and resource composition](SC03-Context-Managers-and-Resource-Composition/07-enter-exit-contextlib-contextmanager-and-exitstack.md) | Class/generator managers, dynamic cleanup | 3 | 4 | 3 |
| [12.08 — Generator cleanup and exception propagation](SC01-Iteration-Generators-and-Lazy-Pipelines/08-generator-cleanup-and-exception-propagation.md) | Closure, failure propagation, finalization | 3 | 4 | 3 |
| [12.04 — Decorators](SC02-Decorators-and-Signature-Preservation/04-decorators.md) | Closures, wrapping, stacking, timing | 3 | 4 | 3 |
| [12.05 — Metadata, signatures and typed decorators](SC02-Decorators-and-Signature-Preservation/05-decorator-functools-wraps-and-preserving-function-signatures.md) | Metadata, introspection, types, actual calls | 3 | 4 | 3 |
| **Total lesson questions** | | **24** | **32** | **24** |

Prerequisites: M03/M04 control flow, functions and closures; M05 complexity; M06 exceptions/validation; M07 files/encoding; M08/M09 environment/testing; M10 classes and state; M11 callable contracts and generics (especially 11.10). Revisit Computer Fundamentals resource and memory concepts if needed. Deeper container protocols, descriptors, MRO, copying and GC internals remain in M13; concurrency, full profiling methodology and production observability remain in their owning modules. The questions only assess advanced object mechanisms relevant to this module (`__iter__`, `__next__`, `__enter__`, `__exit__`).

## 2. Foundation — conceptual understanding (24 questions)

Answer in your own words, using a small diagram or contrasting example when asked. Then design a minimal experiment to check any runtime claim.


### 2.1 — 12.01 Iterables, iterators and generators


**L01-F01.** Define iterable, iterator, generator function and generator object. Draw references for `data = [4, 7]`, `a = iter(data)` and `b = iter(data)`. Which objects hold traversal state? What contract does `iter(a) is a` express?


**L01-F02.** Why does `list(g)` consume `g` when `g` is a generator object? Contrast repeated traversal of a list with repeated traversal of a generator object, including an empty source and a new call to its factory.


**L01-F03.** Explain how a `for` loop uses `iter()`, `next()` and `StopIteration`. Distinguish a normal yielded `None` from exhaustion; describe when `next(iterator, default)` uses its default. What should a custom iterator do after exhaustion? Write an equivalent manual loop. As an awareness check, explain the sequence-index fallback and the two-argument `iter(callable, sentinel)` form from Lesson 01; do not require a custom container here.


### 2.2 — 12.02 Generator expressions and memory trade-offs


**L02-F01.** Compare `[f(x) for x in source]` with `(f(x) for x in source)`. Define eager evaluation, lazy evaluation, materialization and first-result latency. Which object can be indexed without further computation?


**L02-F02.** When is the leftmost iterable evaluated in a generator expression? Separate construction of the iterable, creation of its iterator, evaluation of the predicate and evaluation of the element expression. Include nested `for` clauses.


**L02-F03.** Under a bounded-item model, explain why a lazy scalar aggregate can use fewer live allocations than a materialized list. What assumptions about source storage, per-item size, integer growth and consumer state are needed? Why is neither bounded total memory nor shorter execution time guaranteed?


### 2.3 — 12.03 Delegation, generator lifecycle and lazy pipelines


**L03-F01.** Explain delegation using `yield from` and compare it with `for item in source: yield item`. What is shared for ordinary iteration, and what additional behaviors matter for a subgenerator?


**L03-F02.** Describe `GEN_CREATED`, `GEN_RUNNING`, `GEN_SUSPENDED` and `GEN_CLOSED`. Explain which local state remains accessible to the suspended computation, and what a generator `return` means compared with `yield`.


**L03-F03.** Explain the roles of `next`, `send`, `throw` and `close`. Which values may be sent before the first suspension? What Python 3.13 change applies to `close()`? Why does a synchronous pipeline not execute its stages concurrently?


### 2.4 — 12.06 Context managers


**L06-F01.** Define acquisition, ownership, borrowing, release and deterministic cleanup. Contrast the lifetime of a file handle with the lifetime of the Python object referring to it. When is `try/finally` appropriate?


**L06-F02.** Describe `with manager as value`: evaluate manager, invoke entry, bind the entry result, execute body, invoke exit. Must the entry result be the manager itself? Explain what happens on normal completion, `return`, `break` and `continue`.


**L06-F03.** Explain propagation versus suppression of a body exception. What three exception-related arguments does `__exit__` receive? Contrast closing a file, committing a transaction and rolling back a transaction; why is a cleanup attempt not proof of success?


### 2.5 — 12.07 Context manager implementation and resource composition


**L07-F01.** Why must partial acquisition be handled before `__enter__` returns? Distinguish the failing manager’s responsibilities from the responsibilities of an outer resource scope when multiple entries are attempted.


**L07-F02.** Explain how `@contextmanager` turns a generator function into a factory for managers. What is the role of its single `yield`, and what happens when a body exception is delivered at that point? Why should a logging-only exception handler re-raise?


**L07-F03.** Compare nested `with` statements and `ExitStack`. Describe `enter_context`, `push`, `callback`, `close`, `pop_all` and `nullcontext`. Which callbacks can suppress an exception? Who owns callbacks after a transfer?


### 2.6 — 12.08 Generator cleanup and exception propagation


**L08-F01.** What happens when `break` exits iteration over a retained generator? Distinguish loop termination, generator exhaustion, explicit closure, and eventual finalization. Why is relying on garbage collection for file release unsafe?


**L08-F02.** Explain `GeneratorExit` and the difference between normal `return`, handling `GeneratorExit`, yielding during closure, and allowing an unrelated exception to escape. Why should broad exception handlers not silently swallow shutdown?


**L08-F03.** Explain why an escaping `StopIteration` inside a generator is transformed into `RuntimeError` (PEP 479). Distinguish that error from the normal iterator termination protocol and a generator return value. Compare producer errors, consumer errors and exceptions injected with `throw()`.


### 2.7 — 12.04 Decorators


**L04-F01.** What makes functions first-class objects? Define a higher-order function, a closure, a wrapper and a decorator. Draw the reference from a wrapper to the original function; explain why retaining the wrapper can retain captured objects.


**L04-F02.** Express `@decorate` and `@factory(option)` as ordinary function assignments (using an original function object). Distinguish factory evaluation, decorator application and invocation. How does stacking change the order?


**L04-F03.** Why should timing wrap consumption, not generator creation, when the goal is to measure the work of processing records? Distinguish invocation duration, first-result latency, full consumption and wall-clock time between successive calls. Why use a monotonic duration clock?


### 2.8 — 12.05 Metadata, signatures and typed decorators


**L05-F01.** What does `functools.wraps` preserve and what does it not preserve? Explain `update_wrapper`, `__wrapped__`, function name, docstring, annotations and custom attributes. Distinguish attributes assigned from attributes updated in the default policy, including `__dict__` and Python 3.12+ `__type_params__`. Distinguish selected metadata copying from replacing the function’s code or enforcing types.


**L05-F02.** Identify all five parameter kinds supported by `inspect.Signature`. Contrast default introspection with `follow_wrapped=False`, and `Signature.bind()` with `bind_partial()`. Why is binding not value validation?


**L05-F03.** Explain the four separate callable contracts: metadata, introspected signature, static typing and actual runtime behavior. How do `ParamSpec`, `TypeVar` and `Callable[P, R]` help? Why does a checker pass not guarantee correct forwarding, return identity or exception propagation?


## 3. Intermediate — execution tracing, prediction and code reading (32 questions)

For each snippet, write exact output in order, including any observed exception class or lifecycle transition, and explain why. Trace object identities and live references where relevant. Treat deliberate defects as inspection tasks. Run only after committing your prediction; the checks are not an invitation to run arbitrary generated code. If you repair a snippet, save a separate copy. Do not depend on exact exception messages that vary by version.


### 3.1 — 12.01 Iterables, iterators and generators


#### L01-T01 — Independent cursors

Predict every printed line. Draw the state of each cursor after each `next()`; explain whether changing a cursor changes the underlying list.

```python
xs = [10, 20, 30]
a = iter(xs)
b = iter(xs)
c = a
print(next(a), next(b), next(c))
print(list(a), list(b), xs)
print(iter(c) is c)
```


#### L01-T02 — Exhaustion is not a value

Predict the output, distinguishing an actual `None`, the default, and a normal exhaustion exception. Does the iterator restart?

```python
it = iter([None, 0])
print(next(it, 'end'))
print(next(it, 'end'))
print(next(it, 'end'))
try:
    next(it)
except StopIteration:
    print('exhausted')
print(next(it, 'again'))
```


#### L01-T03 — Calling a generator function

Predict the event list at each observation. Identify where control returns to the caller, and whether the two generator objects share position.

```python
events = []
def readings():
    events.append('start')
    yield 4
    events.append('resume')
    yield 9

a, b = readings(), readings()
print(events)
print(next(a), events)
print(next(b), events)
print(list(a), events)
b.close()
```


#### L01-T04 — Defective custom iterator

This intentionally defective iterator has no sticky exhaustion. Predict the two finite traversals; then identify its violated contract and specify a regression test. Do not replace the finite loops with an unbounded loop.

```python
class Cursor:
    def __init__(self):
        self.i = 0
    def __iter__(self):
        return self
    def __next__(self):
        if self.i == 2:
            self.i = 0  # deliberate defect
            raise StopIteration
        self.i += 1
        return self.i

c = Cursor()
print(list(c))
print(list(c))
```


### 3.2 — 12.02 Generator expressions and memory trade-offs


#### L02-T01 — Construction versus filtering

Predict the events and output at all four observations. Mark which reads are due to the first matching item and which happen only later.

```python
events = []
def source():
    events.append('source call')
    return (2, 3, 4)
def keep(n):
    events.append(f'check {n}')
    return n % 2 == 1
def transform(n):
    events.append(f'map {n}')
    return n * 10

g = (transform(n) for n in source() if keep(n))
print(events)
print(next(g), events)
print(list(g), events)
print(list(g))
```


#### L02-T02 — Closure and leftmost binding

Predict the result. Explain why replacing the list variable is different from changing a name used by the element expression; describe the retained reference.

```python
values = [1, 3]
factor = 2
g = (x * factor for x in values)
values = [9]
factor = 5
print(list(g))
```


#### L02-T03 — Short-circuit consumers

Predict all three observations and list exactly which source values have been examined at each point. Explain why `any` and the later `list` do not each receive fresh input.

```python
seen = []
def source():
    for x in (0, 0, 5, 7):
        seen.append(x)
        yield x
s = source()
print(any(s), seen)
print(next(s), seen)
print(list(s), seen)
```


#### L02-T04 — Nested evaluation

Predict the complete event sequence. Identify which iterable is evaluated during construction, and how often the inner iterable is evaluated.

```python
events = []
def outer():
    events.append('outer')
    return (1, 2)
def inner(x):
    events.append(f'inner {x}')
    return (10, 20)
g = (x+y for x in outer() for y in inner(x))
print(events)
print(next(g), events)
print(list(g), events)
```


### 3.3 — 12.03 Delegation, generator lifecycle and lazy pipelines


#### L03-T01 — Delegated return

Predict each printed value including the termination payload. Explain why the child return value is not itself yielded by `yield from`.

```python
def child():
    yield 3
    return 8

def parent():
    answer = yield from child()
    yield answer + 1
    return 12

g = parent()
print(next(g))
print(next(g))
try:
    next(g)
except StopIteration as exc:
    print(exc.value)
```


#### L03-T02 — All four states

Predict the states printed outside and inside the generator. Why can the generator observe its own running state? This is a controlled local experiment; do not use the global reference as a production pattern.

```python
from inspect import getgeneratorstate

def probe():
    print(getgeneratorstate(g))
    yield 'ready'
g = probe()
print(getgeneratorstate(g))
print(next(g))
print(getgeneratorstate(g))
print(next(g, 'end'))
print(getgeneratorstate(g))
```


#### L03-T03 — Sending through a delegation

Predict the error on the unstarted generator and the subsequent values. Identify which suspended expression receives `6` and how the next value travels to the caller.

```python
def child():
    amount = yield 'ready'
    yield amount * 2

def outer():
    yield from child()
g = outer()
try:
    g.send(6)
except TypeError:
    print('not primed')
print(next(g))
print(g.send(6))
print(next(g, 'done'))
```


#### L03-T04 — Throw into the active child

Predict the recovery yield and both finalization events. Compare the injected exception with an error raised by the consumer outside the generator.

```python
events = []
def child():
    try:
        yield 'ready'
    except ValueError:
        yield 'recovered'
    finally:
        events.append('child')
def parent():
    try:
        yield from child()
    finally:
        events.append('parent')
g = parent()
print(next(g))
print(g.throw(ValueError('synthetic')))
g.close()
print(events)
```


### 3.4 — 12.06 Context managers


#### L06-T01 — Entry result and normal exit

Predict the exact event trace, distinguishing the manager instance and the bound value. What exception information is available on the normal exit path?

```python
class Scope:
    def __enter__(self):
        print('enter')
        return 'borrowed view'
    def __exit__(self, kind, value, tb):
        print('exit', kind is None, value is None, tb is None)
        return False
s = Scope()
with s as view:
    print(view, view is s)
```


#### L06-T02 — Control flow across a scope

Predict the order of all events, including a return value. Does a `return` prevent exit? Explain how `break` or `continue` would differ from an exception in the exit arguments.

```python
class Section:
    def __enter__(self):
        print('open')
        return self
    def __exit__(self, kind, value, tb):
        print('release')
        return False
def run():
    with Section():
        print('body')
        return 7
print(run())
```


#### L06-T03 — Selective suppression

Predict what prints for each error type; explain why a manager returning a truthy value indiscriminately would be a defect.

```python
class IgnoreLookup:
    def __enter__(self):
        return self
    def __exit__(self, kind, value, tb):
        return kind is KeyError
for error in (KeyError('missing'), ValueError('bad')):
    try:
        with IgnoreLookup():
            raise error
        print('continued')
    except ValueError:
        print('propagated')
```


#### L06-T04 — Entry fails versus exit fails

Predict which handlers execute and the exception type visible to the caller. Explain what the exception context indicates and why an entry failure has a separate cleanup obligation. As a separate variation, predict whether exit runs if successful entry is followed by failing `as` target unpacking; verify with a bounded example.

```python
class Scope:
    def __init__(self, fail_entry):
        self.fail_entry = fail_entry
    def __enter__(self):
        print('enter')
        if self.fail_entry:
            raise OSError('entry')
        return self
    def __exit__(self, kind, value, tb):
        print('exit')
        raise RuntimeError('release')
for mode in (True, False):
    try:
        with Scope(mode):
            raise ValueError('body')
    except Exception as err:
        print(type(err).__name__, type(err.__context__).__name__)
```


### 3.5 — 12.07 Context manager implementation and resource composition


#### L07-T01 — Partial entry and reverse cleanup

Predict the acquisition and release trace. Why is `C` not acquired and why is no cleanup registered for failed `B`? Assume B acquired no resource before raising.

```python
from contextlib import ExitStack, contextmanager
@contextmanager
def resource(name):
    print('open', name)
    if name == 'B':
        raise OSError('synthetic')
    try:
        yield name
    finally:
        print('close', name)
try:
    with ExitStack() as stack:
        for name in ('A', 'B', 'C'):
            stack.enter_context(resource(name))
except OSError:
    print('failed')
```


#### L07-T02 — Generator manager swallows a failure

This example intentionally has an inappropriate log-and-continue policy. Predict the trace, identify the suppression mechanism and specify the change required to propagate the same exception.

```python
from contextlib import contextmanager
@contextmanager
def managed():
    try:
        yield 'handle'
    except ValueError:
        print('logged')  # deliberate defect: intended only to observe
    finally:
        print('released')
with managed():
    raise ValueError('synthetic')
print('after')
```


#### L07-T03 — Transfer the callback stack

Predict the events before transfer, after the original scope and after the receiving stack closes twice. Explain why losing the receiving stack is a resource ownership bug.

```python
from contextlib import ExitStack
events = []
with ExitStack() as original:
    original.callback(events.append, 'A')
    original.callback(events.append, 'B')
    transferred = original.pop_all()
    print(events)
print(events)
transferred.close()
print(events)
transferred.close()
print(events)
```


#### L07-T04 — Exception-aware exits versus callbacks

Predict the trace. Why does a truthy return from an ordinary callback not suppress a body error? Which registered exit receives the updated exception state?

```python
from contextlib import ExitStack

def exit_outer(kind, value, tb):
    print('outer', kind is None)
    return False

def exit_inner(kind, value, tb):
    print('inner', kind is ValueError)
    return True

def ordinary():
    print('ordinary')
    return True
with ExitStack() as stack:
    stack.push(exit_outer)
    stack.push(exit_inner)
    stack.callback(ordinary)
    raise ValueError('synthetic')
print('after')
```


### 3.6 — 12.08 Generator cleanup and exception propagation


#### L08-T01 — Break with a retained reference

Predict each event list. Why does the experiment retain `g`? Compare with full iteration and explicitly close the generator even if your implementation finalizes objects promptly.

```python
events = []
def stream():
    try:
        yield 1
        yield 2
    finally:
        events.append('released')
g = stream()
for item in g:
    print(item)
    break
print(events)
g.close()
print(events)
g.close()
print(events)
```


#### L08-T02 — Consumer exception with explicit scope

Predict event order and the exception message at the boundary. Why is the error not automatically thrown into the generator by the `for` loop? Identify what triggers cleanup.

```python
from contextlib import closing

def rows():
    try:
        yield 'row'
    except ValueError:
        print('caught in producer')
    finally:
        print('producer released')
g = rows()
try:
    with closing(g):
        for row in g:
            raise ValueError('consumer failure')
except ValueError as err:
    print(str(err))
```


#### L08-T03 — Escaping StopIteration

Predict the exception class and cause; explain why the default supplied to `next` does not rescue this error. Propose a contract-preserving repair if empty input is a normal case.

```python
def first(source):
    yield next(iter(source))
g = first([])
try:
    print(next(g, 'empty'))
except RuntimeError as err:
    print(type(err).__name__, type(err.__cause__).__name__)
```


#### L08-T04 — Closure protocol and version

Predict `close()` on Python 3.13 for both generators. The second intentionally yields during closure; it is resumed solely to terminate the synthetic experiment. Explain the difference from closing a never-started generator.

```python
def returns_on_close():
    try:
        yield 1
    except GeneratorExit:
        return 42

def bad():
    try:
        yield 1
    except GeneratorExit:
        yield 2  # intentionally violates the closure contract

a = returns_on_close()
next(a)
print(a.close())
b = bad()
next(b)
try:
    b.close()
except RuntimeError:
    print('invalid closure')
finally:
    b.close()
```


### 3.7 — 12.04 Decorators


#### L04-T01 — Evaluation, application, invocation

Predict every line including the decorated call. Rewrite the decoration as ordinary assignments without changing evaluation order. Identify the captured state.

```python
def factory(label):
    print('evaluate', label)
    def decorate(fn):
        print('apply', label)
        def wrapper(*args, **kwargs):
            print('before', label)
            result = fn(*args, **kwargs)
            print('after', label)
            return result
        return wrapper
    return decorate
@factory('A')
@factory('B')
def work(x):
    print('work', x)
    return x + 1
print('defined')
print(work(3))
```


#### L04-T02 — Independent closures

Predict the counters for the two wrappers. Draw the closure bindings and explain how moving `count` to a shared global would alter the contract.

```python
def track(fn):
    count = 0
    def wrapper():
        nonlocal count
        count += 1
        return fn(), count
    return wrapper
@track
def a():
    return 'A'
@track
def b():
    return 'B'
print(a(), a(), b(), a(), b())
```


#### L04-T03 — Lost result and hidden argument defect

Predict the outcome of both calls. Identify both forwarding defects independently; propose tests that fail for each, including a falsy legitimate result.

```python
def broken(fn):
    def wrapper(*args, **kwargs):
        fn(*args)  # deliberately drops kwargs and result
    return wrapper
@broken
def add(x, *, offset=0):
    print('target', x + offset)
    return x + offset
print(add(2, offset=3))
print(add(0))
```


#### L04-T04 — Instrumentation boundary

Predict the trace; which calls are inside the wrapper interval? Explain what a timing decorator attached here measures and which work is excluded.

```python
def observe(fn):
    def wrapper(*args, **kwargs):
        print('begin')
        try:
            return fn(*args, **kwargs)
        finally:
            print('end')
    return wrapper
@observe
def rows():
    print('compute')
    yield 8
g = rows()
print('constructed')
print(list(g))
```


### 3.8 — 12.05 Metadata, signatures and typed decorators


#### L05-T01 — Introspection can look correct

Predict the displayed parameter names and the runtime error. Identify why the decorator is not behaviorally transparent even with correct metadata.

```python
from functools import wraps
from inspect import signature

def broken(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args)  # deliberate defect
    return wrapper
@broken
def convert(value, /, *, scale):
    return value * scale
print(convert.__name__)
print(tuple(signature(convert).parameters))
print(tuple(signature(convert, follow_wrapped=False).parameters))
try:
    convert(3, scale=2)
except TypeError:
    print('binding failed')
```


#### L05-T02 — Binding is not validation

Predict the bound arguments before and after defaults are applied. Why can a string bind to an annotated integer parameter? Contrast the binding check with the actual computation.

```python
from inspect import signature

def calculate(x: int, /, *, increment: int = 2) -> int:
    return x + increment
sig = signature(calculate)
bound = sig.bind('3')
print(bound.arguments)
bound.apply_defaults()
print(bound.arguments)
try:
    calculate(*bound.args, **bound.kwargs)
except TypeError:
    print('computation failed')
```


#### L05-T03 — Wrapper chain

Predict the names and identity checks. Explain why unwrapping a chain is useful for inspection but calling the unwrapped target could bypass required behavior.

```python
from functools import wraps
from inspect import unwrap

def trace(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

def original():
    """Synthetic operation."""
    return 7
first = trace(original)
second = trace(first)
print(second.__name__, second.__doc__)
print(second.__wrapped__ is first)
print(unwrap(second) is original)
print(second())
```


#### L05-T04 — Parameter forwarding and result identity

Predict all outputs. Does the type signature preserve the parameter and result relationships? Explain what the runtime observation proves and what would still need static-checker evidence.

```python
from collections.abc import Callable
from functools import wraps
from typing import ParamSpec, TypeVar
P = ParamSpec('P')
R = TypeVar('R')
def identity_wrap(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return wrapper
@identity_wrap
def choose(value: object, /, *, enabled: bool) -> object:
    return value if enabled else None
item = []
print(choose(item, enabled=True) is item)
print(choose(item, enabled=False))
```


## 4. Advanced within Module 12 — independent programming and engineering review (24 exercises)

Use the requirements and fixture expectations to design your own implementation. Each exercise needs a written interface contract, independent expected outputs, actual runtime evidence, at least one meaningful boundary or failure test, and a concise design explanation. Include types on your public functions; use a checker where the exercise asks for it. Keep implementations separate from the curriculum tree. Use `unittest` or a compatible already configured test tool. Tests must check actual behavior and resource state, not just printed events. Include explicit cleanup for controlled failure fixtures. No complete solution is supplied.


### 4.1 — 12.01 Iterables, iterators and generators


#### L01-A01 — Implement an independent cursor

**Task:** Build a repeatable `Labels` iterable from a tuple of strings, with a separate iterator class holding its own index. Expose `__iter__` and `__next__`; use a tuple snapshot if construction accepts a mutable sequence and document the choice. Do not use a generator for the cursor implementation.

**Acceptance evidence:** For labels ("red", "blue", "red"), two fresh cursors must each begin at "red"; interleave them and confirm duplicates, order and independent position. Exhaust one, call `next(it, marker)` twice, and prove the second can still continue. Empty input yields nothing. Test the contract with the original class before changing it.


#### L01-A02 — Implement and type a one-pass transform

**Task:** Write `nonblank(lines: Iterable[str]) -> Iterator[str]` that yields each input string unchanged if it contains at least one non-whitespace character. Use a generator function. Borrow the input, do not close it or materialize it. Assume valid strings at this interface.

**Acceptance evidence:** On ["", " a ", "  ", "b", "a"], produce [" a ", "b", "a"] in that order; use a counting source to show exact demand for the first result. Verify repeated exhaustion, all blank and empty cases. Explain what accepting `Iterator[str]` instead would exclude.


#### L01-A03 — Review a protocol design

**Task:** A teammate proposes an iterable whose `__iter__` returns its already consumed iterator, and whose `__next__` returns `None` instead of raising on exhaustion. The intended API is repeatable and permits `None` as a valid item. Identify conflicting promises; design a correct contract with separate owners of traversal state.

**Acceptance evidence:** Write at least two independent tests that expose the two defects separately, with a bounded number of next calls (avoid hanging on the sentinel bug). Compare with a plain list and justify when using a custom class is unnecessary.


### 4.2 — 12.02 Generator expressions and memory trade-offs


#### L02-A01 — Equivalent eager and lazy computation

**Task:** Compute the sum of doubled odd values from a fresh `range(N)` in both eager and lazy modes; for N=0, 7 and 10 use independently calculated results. For measured N=1000, 5000, 20000, record peak traced allocations and separate untraced elapsed time; run three peak and five time trials per mode, alternate order and record median.

**Acceptance evidence:** Small fixture results: 0, 18, 50 respectively. For each measured N derive an independent arithmetic oracle; both modes must match. Start and stop tracing safely, record units, interpreter/platform and source construction boundary. No pass condition requires one mode to be faster.


#### L02-A02 — Disprove automatic constant memory

**Task:** Create two bounded counterexamples, one retaining a prebuilt list as the source, another materializing the generator with `list()`. Compare to a fresh range source plus scalar consumer. Use N no greater than 20,000 and a fresh iterator each run.

**Acceptance evidence:** Produce a memory-boundary sketch and actual measurements with consistent tracing start. Demonstrate why allocations made before tracing are excluded. Explain the number of retained items and limitations of traced allocation rather than claiming exact process RSS.


#### L02-A03 — Implement bounded batches

**Task:** Implement a lazy batch iterator over integers with a positive integer batch size (reject bool and noninteger). Validate size before consuming upstream, choose and document when validation occurs. Yield independent tuples, including a nonempty final partial batch. Do not close borrowed inputs.

**Acceptance evidence:** For [3,1,4,1,5] and size 2 expect [(3,1),(4,1),(5,)]. For size 1 and size larger than input, verify correctness; empty input yields no batch. Invalid sizes 0, -1, True and 1.5 raise the documented exception with zero source reads. Verify demand for a full first batch and bounded retained records.


### 4.3 — 12.03 Delegation, generator lifecycle and lazy pipelines


#### L03-A01 — Delegation with termination result

**Task:** Build a child generator that yields two known integers and returns their count; parent delegates and emits the child return count as a final value. Then change child to an empty generator returning zero. Annotate with `Generator` using appropriate yield, send and return types.

**Acceptance evidence:** Use fixtures (5,8) -> [5,8,2] and empty -> [0]. Test a manual `next` sequence as well as full traversal; show that the return count and yielded values are distinct. Demonstrate `close` propagation with an event log.


#### L03-A02 — Lazy transformation pipeline

**Task:** Compose a source of nonnegative integer sample durations, a validating generator, an inclusive threshold filter and a transform converting each selected value to a pair (duration, duration squared). Reject bool and negative values; no eager scan. For a negative threshold, reject before reading any source item when first consumed.

**Acceptance evidence:** For [3,0,4,-1,9] with threshold 4 (keep <=4), first results (3,9),(0,0),(4,16) must be observed before the ValueError on next demand; 9 remains unread. Use a counting source, empty data and an invalid threshold; show zero is not missing. State the policy for borrowed input.


#### L03-A03 — Design an interactive generator experiment

**Task:** Implement a finite generator yielding a running total, accepting two integer increments through `send` after priming. If a synthetic `ValueError` is injected while suspended, record one recovery event and finish with a return value. Ensure finally records one completion; define invalid input behavior.

**Acceptance evidence:** Predict and test the sequence for increments 4 and -1 (choose whether negatives are allowed and document it); also test sending a non-None value before priming, injected error, explicit closure and final exhaustion. Use bounded synthetic events only. Explain why a simple function may be preferable for real state updates.


### 4.4 — 12.06 Context managers


#### L06-A01 — Class-based text scope

**Task:** Implement a single-use context manager owning a `StringIO` provided by an injected factory. Entry returns the handle, records ACTIVE, and prevents repeated entry. Exit attempts close, never suppresses body exceptions, and marks CLOSED on successful close or FAILED on release failure. Define state and errors explicitly.

**Acceptance evidence:** Use actual `.closed` state after normal body, return, and raised ValueError; keep references to the handle. Reject a second entry, and verify factory failure does not imply successful entry. A fake close failure may be used; clean it up separately and check the visible exception/context.


#### L06-A02 — Borrow versus own

**Task:** Write two small functions: one consumes an already-open text stream without closing it; the other opens a trusted temporary file with UTF-8, consumes it inside `with`, then releases it. Give them explicit typed ownership contracts.

**Acceptance evidence:** Create one actual temporary file with two lines and a borrowed StringIO with the same content. Verify equal summaries, borrowed handle still usable, owned handle closed even if an injected consumer raises. Document source/consumer ownership and what happens after leaving a `with` scope.


#### L06-A03 — Debug suppression and resource failure

**Task:** Review a manager whose `__exit__` always returns True and whose release logic runs only when no body error occurred. The intended contract is close on every successful entry and propagate all application errors. Repair it and design independent regression tests.

**Acceptance evidence:** Test a normal body, a specific application exception object, and a simulated release failure. Assert observed resource state and exception identity where release succeeds. For competing failures, document which error propagates and inspect exception chaining; do not claim successful release when it failed.


### 4.5 — 12.07 Context manager implementation and resource composition


#### L07-A01 — One-yield context manager

**Task:** Build a generator-based scope that acquires a temporary text handle (through a trusted factory), yields it once and releases in `finally`. Keep any diagnostic observation free of raw content; if logging an error, re-raise it.

**Acceptance evidence:** Test normal use, body error, never entering a created manager and trying to reuse an already used manager (record actual exception class; do not depend on exact wording). Verify underlying `.closed` and one cleanup on successful entry. In separate bounded examples demonstrate zero-yield and two-yield violations.


#### L07-A02 — Dynamic resources with rollback

**Task:** Implement a function returning a generator-based manager for zero to three local temporary file handles, preserving input order and validating the count before acquisition. Use `ExitStack` and an injected opener with a deterministic failure on the second open.

**Acceptance evidence:** Test empty group, all three acquired, first-open failure, second-open failure and body error. Maintain actual handles and an event log; expected releases for A,B,C are C,B,A; after failed B only A releases and C is not opened. Define how a failed opener must clean its own partial resource.


#### L07-A03 — Ownership transfer and registration review

**Task:** Design an acquisition helper that registers cleanup while validating two local resources, transfers callbacks only after success, and hands the receiving stack to a documented owner. Explain alternatives using `with`, `enter_context`, `push` and `callback`; include a borrowed optional resource using `nullcontext`.

**Acceptance evidence:** Use bounded tracking fakes and one real file; check LIFO release, early validation failure, explicit close of the transferred stack, no second release on repeat close, and borrowed resource remains open. Introduce a mutation that drops the transferred stack; retain handles, demonstrate a failure, then restore and clean up.


### 4.6 — 12.08 Generator cleanup and exception propagation


#### L08-A01 — Prove cleanup on all exit paths

**Task:** Implement a generator that owns an injected text resource, reads finite lines one by one, and rejects a synthetic line equal to "INVALID\n". Acquire inside the body and use an explicit scope for early termination. Borrowed filtering must not close its upstream.

**Acceptance evidence:** Use ["ok\n", "INVALID\n", "later\n"] as a failure fixture, plus empty and valid files. Verify no opens before first demand, normal exhaustion, early break inside `closing`, consumer error, producer error and repeated close. Keep a handle reference and verify `.closed`; track that later is not parsed after failure (physical read-ahead is different).


#### L08-A02 — Separate normal end from failure

**Task:** Review a generator that calls `next(upstream)` directly inside its body and catches every `Exception`, returning silently. Intended contract: upstream exhaustion is normal; malformed data and I/O errors propagate. Write a corrected generator using a narrow boundary around the next operation or ordinary iteration.

**Acceptance evidence:** Test empty, singleton, source that raises ValueError after one item and source that raises OSError before any item. Verify legitimate `None` passes unchanged if permitted by the interface. Check error identity and no partial-success report. Demonstrate a mutation that swallows the ValueError.


#### L08-A03 — Close across a pipeline

**Task:** Construct two stages that explicitly own an upstream generator versus borrow it, using clearly different public APIs. Demonstrate normal and partial use; for an owning delegator use `yield from` where appropriate.

**Acceptance evidence:** With a suspended child, prove cleanup on closing the owner and reverse event ordering. With a borrowing stage, prove closing that stage does not close the child under the documented contract. Exercise a child cleanup error without hiding it. Explain how to avoid double-close responsibility and keep fakes bounded.


### 4.7 — 12.04 Decorators


#### L04-A01 — Decorator factory for invocation counts

**Task:** Implement a configurable `count_calls(label, recorder)` factory capturing a trusted bounded recorder; record one call attempt even when the target raises, preserve the original result and exception, and keep independent state across configurations. Reject an empty label before invoking any target.

**Acceptance evidence:** Test positional-only, keyword-only and default arguments, `0`, `None`, object identity, a target ValueError instance and two differently configured functions. Check that application does not call target. Choose a `wraps`-based metadata policy and explain it; full typing work belongs to L05.


#### L04-A02 — Measure the actual consumer

**Task:** Design a synchronous timing decorator with an injected deterministic clock and bounded in-memory sink. Record one outcome on success and failure. Apply it to a function consuming a finite generator, then compare to wrapping the generator factory.

**Acceptance evidence:** Use a fake clock with known readings (e.g. 1.25 and 2.0 seconds) and a counting generator. Verify elapsed 0.75, target result unchanged, exceptions propagate and no raw arguments are stored. Trace creation-only vs full consumption; use a new generator for each test. State trusted clock/sink assumptions and what if telemetry fails.


#### L04-A03 — Review stacked policies

**Task:** Create a validation decorator (reject non-int and bool for one selected argument) and an observing decorator with a bounded event sink. Decide whether rejected calls should be timed/observed; choose ordering based on that requirement.

**Acceptance evidence:** Predict events for valid 0, valid 3, bool True, string "3", and a deliberately failing target. Implement both stack orders in a disposable example, compare observations, test that invalid calls never execute business logic, and justify one order. Avoid blanket exception suppression.


### 4.8 — 12.05 Metadata, signatures and typed decorators


#### L05-A01 — Typed transparent adapter

**Task:** Implement a synchronous decorator using `ParamSpec`, `TypeVar`, `Callable[P, R]` and `wraps`. Add a bounded invocation event without modifying parameters or results. Test a function `f(value: int, /, *, label: str = "demo") -> tuple[int, str]` and a function returning a mutable object.

**Acceptance evidence:** Positive static fixture calls `f(3, label="x")` and assigns the return to `tuple[int, str]`; negative fixture independently tries `f(value=3)`, `f(3, label=7)`, and assignment to `str`. Run configured checker with separate files, verify intended diagnostics, not missing imports. Runtime tests also verify metadata, both signature views, valid calls, bad binding, result identity and error identity.


#### L05-A02 — Prebinding and validation design

**Task:** Implement a wrapper that explicitly prebinds arguments using `Signature.bind` and applies a runtime domain rule that the quantity argument must be a nonnegative exact int. Preserve the public signature using metadata, then delegate normally. Compare this approach with allowing the target to perform its own argument binding and validation.

**Acceptance evidence:** Choose target with `quantity` positional-only, a keyword-only scale default and a returned scalar. Test zero, positive, missing quantity, quantity as keyword, bool, negative, wrong types and unexpected keywords. Separate binding errors from value errors; document whether rejected calls enter telemetry. Do not claim binding validates annotations.


#### L05-A03 — Audit deceptively correct AI-generated code

**Task:** Given a wrapper that copies metadata, adds `__signature__` to mimic the target, annotates the function as `Callable[..., object]`, drops keyword arguments and returns an empty list for failures, identify every broken contract. Design a minimal repair rather than adding new abstractions.

**Acceptance evidence:** Write independent tests before modifying it, including a keyword-only call, target exception identity and mutable result identity. Show one expected negative static case using a correct typed wrapper. Explain why introspection alone or `cast` cannot repair actual behavior. Keep the failing version separate and restore all checks.


## 5. Integrated engineering problems (8 exercises)

Read [Lazy Log Stream and Timing Decorator](Projects/01-lazy-log-stream-and-timing-decorator.md) and [project orientation](Projects/README.md) before these problems. Use the existing project contracts, not invented replacements: five allowed uppercase levels, first ASCII space separator, nonblank message preserved, payload at most 256 decoded code points excluding terminator, strict UTF-8, fail-fast malformed record policy, up to two file sources, borrowed parsing/filtering, explicit closure for owned generators, bounded timing recorder and a synchronous consuming function. Practice-only variations are explicitly marked; do not substitute them for the project acceptance fixtures. These questions rehearse LOG criteria; completing them does not constitute project acceptance.


### I01 — Pull-based dataflow and exact consumption

**Scenario:** Draw data flow and demand flow for parse → filter → transform → aggregate. In a fresh synthetic fixture ["INFO idle", "WARNING slow", "ERROR first", "ERROR second", "INVALID raw-placeholder"], parse before filtering, keep ERROR. Determine reads for construction, first match, second match and next demand. Compare an early-stop consumer with a complete consumer.

**Required evidence:** Provide exact read counts and output/error predictions, then build a counting-source experiment. Demonstrate malformed input after the stopping point remains unparsed. Do not infer OS-level byte reads from logical pulls.

**Related verification:** LOG-01, LOG-02, LOG-04.


### I02 — Grammar, Unicode and boundaries

**Scenario:** Use the project grammar to classify direct records "ERROR café", "ERROR  x ", "error y", "INFO ", "ERROR\tq", "ERROR x\x00", "ERROR " + "z" * 250, and the same prefix with 251 z characters. Include a blank physical line, an empty file, CRLF and a bare CR in a direct string versus a text file.

**Required evidence:** For valid records, give exact message and Python character count; for invalid ones give exception class and fixed diagnostic category. Use synthetic files to distinguish normalized newlines from raw strings, and do not include raw input in diagnostics. Add invalid UTF-8 fixture, noting possible decoder read-ahead.

**Related verification:** LOG-01, LOG-03, LOG-04, LOG-05.


### I03 — Two-source integration and ownership

**Scenario:** Using the original project two-file contract, create a new local fixture A: INFO a then ERROR first; B: ERROR second then ERROR third. Both opened on first demand. Stop after the first selected record and contrast with full traversal. Next force B acquisition to fail.

**Required evidence:** Predict order, summary for full traversal, and expected handle state for early stop, normal completion and missing B. Preserve both retained handle references when possible; show A closes on failure and no selected records escape. Include independent actual-file and fake-opener tests.

**Related verification:** LOG-01, LOG-05, LOG-06.


### I04 — Timing and callable contracts

**Scenario:** For a new consumer with positional-only input and keyword-only level, plan a deterministic instrumentation test using start/end times 8 and 8.125 seconds. Compare success, malformed source error and a binding failure. Define whether attempted invalid calls are recorded under the chosen wrapper policy.

**Required evidence:** Verify original summary, elapsed seconds, outcome and no raw payload. Verify one sample per measured invocation, unchanged result/exception, introspection and typed callable relationships independently; compare factory creation vs consumer invocation.

**Related verification:** LOG-07.


### I05 — Equal-work memory experiment

**Scenario:** Use the project workload formula (ERROR at indices divisible by four, four-character messages) at N=0, 1, 7 and 11 to derive expected summaries. Extend the approved measurement sizes 1000, 5000, 20000 without changing the project acceptance workload.

**Required evidence:** Compute independent counts and character totals; compare eager and lazy results from fresh sources, three traced and five untraced trials per mode and size for the required project sizes. Explain source/consumer buffers, integer growth, traced allocations versus RSS, and why speed claims require matching work.

**Related verification:** LOG-08.


### I06 — Fault injection and test integrity

**Scenario:** In disposable copies of your implementation separately introduce a filter that drops a valid zero-like/falsy transformed value (use a synthetic integer stage, not the project nonblank-message grammar), a wrapper that loses keyword arguments, and a resource scope that omits closure.

**Required evidence:** Predict failures before edits. Run unchanged tests, show actual failure for each, restore code and rerun full relevant tests. If a mutant survives, improve the oracle rather than hiding the problem. Retain live handles so immediate finalization cannot conceal leaks.

**Related verification:** LOG-05, LOG-07; gate D01–D06.


### I07 — Architecture decision for bounded ingestion

**Scenario:** A hypothetical ML preprocessing job must stream bounded UTF-8 records from local files, stop once enough valid records are seen, and report timing without storing input. A stakeholder also requests sorting all records and replaying them twice. Explain the conflicts and design alternatives.

**Required evidence:** Write a short ADR with ownership boundary, error policy, expected peak live records, trade-offs among materialization, bounded batches and repeatable factories, and evidence plan. Sorting, replay and concurrent/distributed execution require separate design; do not claim this lab solves them.

**Related verification:** LOG-02, LOG-05, LOG-08; gate E01–E05.


### I08 — Independent transfer drill

**Scenario:** Select a question from any lesson, change one input or requirement before writing code (e.g. inclusive threshold to exclusive, or 2 resources to 3 in a separate practice exercise). Implement the variation without AI, explain every relevant state transition and one architectural trade-off.

**Required evidence:** Write the expected output before execution, add one normal, one boundary and one failing case, show a failing test before correction, restore a passing run, record code revision and explain why the original contract was or was not preserved. Use the gate’s independent defense conditions; this practice drill is not a substitute for its fresh B tasks.

**Related verification:** Gate G03, D and E; relevant LOG IDs.


## 6. Answer review and learning-gap remediation

Do not open a solution or request a full generated implementation before making a first attempt. Once you have attempted a question, review the specific lesson, compare the original prediction to actual observations, identify the first incorrect assumption and repair the smallest affected program. For theory, explain the rule and supply a counterexample. For code, show a failing test and a new passing run; for measurements, rerun equal workloads rather than modifying a table to match a prediction. For static typing, preserve the exact checker diagnostics and do not use broad ignores, casts or `Any` to conceal failures. Ask for an unseen variation if an assessor is available; otherwise create one with a written requirement before implementation and label your result self-assessment. The final gate requires actual evidence, not a percentage.

| Observed gap | Revisit and repeat |
|---|---|
| Iterator restarts, shares cursor state or yields a sentinel on exhaustion | L01; redo T01/T04 with different data and A01. |
| Construction or first match reads more than predicted | L02/L03; redo T01/T03, I01 and an exact counting-source test. |
| Unexpected `StopIteration`, swallowed errors or cleanup relies on deletion | L03/L08 and M06; redo L08-T01–T04 and A01/A02 with retained references. |
| Confused entry result, suppression or transaction semantics | L06; repeat T01–T04 with a new resource and independent failure test. |
| Failed second acquisition or lost cleanup ownership | L07; repeat A02/A03 with a new failure position. |
| Wrapper applies in wrong order, loses arguments, returns `None` or hides failure | L04/L05; repeat T01/T03 and typed A01 with new callable. |
| Correct `signature` but wrong runtime behavior; checker fixture missing | L05 and M11.10; redo L05-T01/T02 and static plus runtime A01 evidence. |
| Overstated memory or timing claim | L02 and project measurement protocol; repeat I05 with an independent oracle and disclose buffering. |
| Test suite misses deliberate defect | M09 and I06; add independent test, keep original failed run, verify restored implementation. |
| Unable to explain AI-written code | Reimplement smallest relevant component without AI, repeat I08 and document original assistance. |

## 7. Practice evidence and completion checklist

Store your answers and code in a separate learner-owned workspace. An example record location is `evidence/module12-practice.md` in that workspace (not a new curriculum file). Maintain one record per question ID; record distinct subcases when needed. Preserve dates and original predictions, revision history, exact commands, actual interpreter/platform, dependencies and checker configuration where applicable, expected and observed behavior, error types, test counts, code revision, assistance disclosure and unresolved limitations. Use the approved completion-evidence template when available. Avoid real logs, personal data, full private paths or credentials in evidence.

| Question ID | Original prediction / contract | Actual result or evidence path | Status | Gap / next attempt |
|---|---|---|---|---|
| L01-F01 (blank example row) | Not yet written | Not yet observed | Pending | Complete first attempt |

Use the status vocabulary from `completion-gate.md`: Pending, Pass, Fail, Blocked, N/A (only genuinely optional/out of scope with reason). For a concept question, Pass means correct explanation and a meaningful example/verification when applicable. For a trace, Pass means correct revised reasoning supported by observed behavior and a preserved first prediction. For an implementation, Pass means all stated cases tested, contract explained and independent work demonstrated. A missed tool requirement or unverified static result is Blocked. An intentionally failing negative fixture passes only if the intended failure is observed. Record actual results and avoid counting test methods that were not discovered.

- [ ] All 24 foundation questions have attempted answers and corrected reasoning.
- [ ] All 32 trace questions have independent predictions, observed results and explanations.
- [ ] All 24 engineering exercises have code, requirements, independent tests and defense.
- [ ] All eight integrated questions have evidence and are distinguished from the separate project acceptance runs.
- [ ] At least one independent transfer variation (I08) and deliberate failing case is recorded and corrected.
- [ ] Resolve gaps and update G03 only when the practice bank is completed with evidence; then finish every remaining completion-gate requirement.

**Initial learner status:** Pending. No learner results have been supplied or pre-populated. Complete the [module completion gate](completion-gate.md) independently before progressing to Module 13. The [module roadmap](roadmap-Iterators-Generators-Decorators-and-Context-Managers.md) is the scheduled next supporting file; use it once available.
