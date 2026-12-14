# Behavioural Patterns — Strategy, Observer and Command

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC02-Design-Patterns-Plugins-and-Registries/`  
**Lesson:** `08-behavioural-patterns-strategy-observer-and-command.md`  
**Curriculum positions:** Category 28/77 · Module 09/23 · Requested module 09/21  
**Instructional baseline:** Python 3.13, standard library only

## 1. Purpose, prerequisites and learning progression

So far you have learned how to choose responsibilities, control dependencies, create objects and assemble compatible components. The next question is how those components **perform and coordinate work**. Behavioural design patterns help you decide which component selects an operation, who performs it, who receives a notification and what happens when a collaborator fails.

Imagine a local model evaluation tool. One job calculates a total score, another reports the highest score, and a third component displays the completed result. You want to switch calculations without rewriting the workflow, attach a second result listener without editing the calculator, and represent jobs so that a runner can invoke them later. Those are three different design pressures. Strategy, Observer and Command address them respectively. You do not need all three when a simple function call meets the requirements.

By the end of the lesson, you should be able to:

- Explain the intent, participants, execution flow and consequences of each pattern.
- Implement interchangeable algorithms with functions and callable objects, specifying shared semantic contracts instead of merely matching signatures.
- Implement synchronous subscriptions and notifications, with an explicit policy for duplicates, ordering, subscription changes during publication, errors and cleanup.
- Construct validated command requests, distinguish construction from execution, and dispatch a trusted callable by name.
- Explain how shared state, repeated invocation, partial failure and resource ownership affect the patterns.
- Test behaviour and failure paths independently, compare each design against a direct call, and defend your decision without an AI assistant.

### Prerequisite diagnostic

| Knowledge | Check before studying | Revisit if needed |
|---|---|---|
| C01 Module 04: first-class functions, scope, pure functions | Explain the difference between `sum` and `sum((2, 3))`; pass a function as an argument | 04.08, 04.11, 04.13–15 |
| C03 Modules 10–11: classes, composition, dataclasses, typing | Construct an object holding a collaborator; describe what a `Callable` annotation does and does not guarantee | 10.05, 10.08–09, 11.06, 11.09–10 |
| C02 Module 06 and C03 Module 12 | Trace an exception through a `finally` block | 06.03–05, 12.06 |
| C04 Module 08, C05 Module 09 | Run a module and a small automated test; explain a failed assertion | Modules 08–09 |
| SC01, especially 16.02–04 and 16.15 | Distinguish source dependencies from runtime calls; pass dependencies explicitly | SC01 lessons |
| SC02 16.05–07 | Explain how a design pattern differs from an algorithm and why a wrapper is not always needed | [16.05](05-pythonic-design-patterns-overview.md), [16.06](06-creational-patterns-factory-builder-and-singleton-alternatives.md), [16.07](07-structural-patterns-adapter-facade-and-proxy.md) |

Check yourself: (1) Does passing a function execute it? (2) Can two objects share the same collaborator? (3) Is a caught exception automatically a rollback? Answers: no, yes, no. Explain each answer in your own words before proceeding. Completion of these prerequisites is something to demonstrate, not something inferred from your place in the file sequence.

### Study approach and environment

Allow approximately 4–6 hours for the guided material and further time for independent exercises and the mini-project. Use Python 3.13, a terminal, an editor and a new scratch folder outside the curriculum tree. Use only synthetic local values. No paid API, real customer data, model downloads, package installations, network calls or privileged operations are required. Check your interpreter:

```bash
python --version
python -c "import sys; print(sys.executable)"
```

If `python` does not point to your chosen interpreter, use its actual executable consistently (on Windows, `py -3.13` may be available). An environment isolates installed dependencies; it does not make unknown Python code safe to execute.

Study in this order: **theory → predict → run → trace → verify faults → implement independently → review and defend**. The examples build small synchronous components, not a full production job scheduler, message broker, ML serving system or secure plugin runtime. Async execution, distributed delivery, enterprise orchestration and installed plugin discovery have separate owners later in the curriculum.

## 2. Behavioural design from first principles

### 2.1 What a behavioural pattern changes

An algorithm is a sequence of operations for solving a problem. A behavioural pattern organizes the collaboration around an algorithm or operation: who selects it, who calls whom, what data crosses an interface, and how control and errors travel. A behavioural pattern is not a special Python feature. It is an engineering design that can be expressed using functions, classes and ordinary data structures.

A **responsibility** is a reason for a component to exist and change. A **collaborator** is another component that helps it perform work. A **contract** specifies not only the types of arguments and results but also the meaning of those values, acceptable state changes, errors and relevant guarantees. A **policy** is an intentional choice, such as how to calculate a score or whether to stop notifying subscribers after a failure. A **mechanism** carries out that choice, for example invoking a function or looping over callbacks.

Compare the three design families:

| Family | Design question | Example |
|---|---|---|
| Creational (16.06) | How do we construct/select objects? | A factory chooses an evaluator implementation. |
| Structural (16.07) | How do we compose components and reconcile interfaces? | An adapter normalizes a vendor model response. |
| Behavioural (this lesson) | How do components select, execute and coordinate operations? | A runner invokes a scoring strategy, then notifies observers. |

The same Python syntax can implement multiple patterns. A function passed into an evaluation routine may be a Strategy; a zero-argument function bound to a request may be a Command; a function called upon a notification may be an Observer. Intent matters more than whether there is a class named `Strategy` or `Command`.

### 2.2 Control flow, data flow and source dependencies

```text
Source dependency: A knows about B's interface
Runtime call:     A calls B and may wait for its result
Data flow:        B receives arguments and returns a value or raises

client -> operation -> collaborator
         <- result / exception <-
```

These arrows are different views. With dependency injection, source code may refer only to a `Callable` contract, while a concrete function supplied from elsewhere is actually executed at runtime. That reduces direct knowledge of the implementation; it does not remove dependence on the contract, its behaviour or its latency. A callback may also invoke another collaborator and introduce runtime dependencies not visible as imports. Draw both views before refactoring.

### 2.3 State and effects

Pure calculations depend only on inputs and do not change external state. A stateful callable may hold configuration, count invocations or mutate something it owns. A notification can trigger arbitrary trusted Python work. A command may hold references to mutable receivers. All three designs must specify state ownership and lifetime; pattern names do not make execution deterministic, thread-safe or secure.

Consider a scoring function that depends on a global threshold. It is technically callable, but the same input may produce different results as the global changes. A better interface passes the threshold as explicit configuration. In a local tool it may be enough to create one callable with a fixed threshold. A model evaluation pipeline may also need to record model version, dataset version and scoring policy so its result is reproducible. Those are domain requirements, not automatic guarantees of Strategy.

## 3. Strategy — selecting an algorithm independently of its caller

### 3.1 Problem, intent and participants

Suppose your program calculates a summary for a tuple of integer scores. Initially it needs only a total. Later the client asks for a maximum. You can add a conditional at the call site; for a tiny stable set, this is perfectly sensible. But if different consumers repeatedly implement their own selection logic, adding and testing another algorithm becomes harder. The Strategy design moves the variable calculation behind a consistent callable interface.

Participants are the **client**, which selects an algorithm; the **context**, which carries out the surrounding workflow; and the **strategy**, which performs the variable computation. In Python a callable is often sufficient. A classic object-oriented context can hold a strategy object and delegate to one method; neither a base class nor a class hierarchy is mandatory.

```text
client selects sum or max
              |
              v
context: validate -> strategy(scores) -> validate result -> return
                         |
                    selected algorithm
```

A strategy can be chosen once at startup, once per request or once per operation. The choice should be visible in configuration and output when it affects interpretation. Do not choose by hidden mutable global state merely to avoid a parameter.

### 3.2 Small executable demonstration: baseline and callable strategies

Create `strategy_intro.py` in your scratch folder. These examples use a known nonempty tuple; the full lab adds runtime validation.

```python
from collections.abc import Callable

Scores = tuple[int, ...]
Strategy = Callable[[Scores], int]


def baseline(scores: Scores, mode: str) -> int:
    if mode == "sum":
        return sum(scores)
    if mode == "max":
        return max(scores)
    raise ValueError("unknown strategy")


def calculate(scores: Scores, strategy: Strategy) -> int:
    return strategy(scores)


class CountAtLeast:
    def __init__(self, threshold: int) -> None:
        self.threshold = threshold

    def __call__(self, scores: Scores) -> int:
        return sum(score >= self.threshold for score in scores)


if __name__ == "__main__":
    values = (2, 3, 5)
    choices: dict[str, Strategy] = {"sum": sum, "max": max}
    print(baseline(values, "sum"))
    print(calculate(values, choices["sum"]))
    print(calculate(values, choices["max"]))
    print(calculate(values, CountAtLeast(3)))
```

Run `python strategy_intro.py`. Expected output:

```text
10
10
5
2
```

Trace: `choices["sum"]` retrieves a reference to the built-in function; it does not run the function. `calculate` binds that function to `strategy` and invokes it with the tuple. `CountAtLeast(3)` creates an instance storing a threshold. Calling the instance invokes its class-defined `__call__` method. For `(2, 3, 5)`, two comparisons satisfy the threshold. Boolean results are intentionally counted by `sum` in this example; the lab's *input* policy excludes booleans as scores.

The callable form leaves `calculate` unchanged when adding an algorithm. The selection code still has to change to expose a new option; the Open–Closed Principle does not mean that no file may ever be edited. The simple branch version may remain easier to review when there are just two tiny algorithms and only one caller. Both are correct under their documented input assumptions. Do not measure design quality by counting classes or conditionals.

### 3.3 Define a semantic contract

Two callable strategies must satisfy the context's expectations, not necessarily produce identical values. For a user-selected **aggregate score**, total and maximum can both be acceptable, provided their names and units remain attached to results. If the caller promises specifically the total, substituting maximum is a bug. Likewise, accuracy and log loss may both be numeric ML metrics but are not semantically interchangeable as one unlabeled score: their meaning, direction, range and required input differ.

For our full lab:

| Contract item | Requirement |
|---|---|
| Input | Tuple of 1–1,000 integer scores, each between 0 and 10,000 inclusive; exclude booleans. |
| Selection | `sum` means arithmetic total; `max` means largest element. Unknown names are errors, not a default. |
| Result | Integer, not bool, within the common bound `0 <= value <= n * 10000`; named algorithms have stricter mathematical semantics. |
| Effects | The supplied built-in policies are pure for these inputs. Custom strategies must be trusted and should not mutate external state. |
| Failure | Invalid input fails before invoking the strategy. Unexpected strategy errors propagate. |

A range check is only a partial runtime contract check: an incorrect sum that always returns zero can pass it. Test each algorithm against independent expected values. A `Callable` annotation guides static checking but does not enforce a signature, purity or output at runtime. The `callable()` built-in can indicate whether an object appears callable, not whether a particular call will succeed. Treat strategy implementations as trusted code.

### 3.4 Functions, closures and objects

Choose a plain function for stateless computation. A closure can capture configuration without a class; capture immutable values when possible. A callable object is helpful when several configuration fields, invariants or lifecycle operations belong together. A protocol with `__call__` can express more nuanced typing contracts than a simple `Callable` alias; revisit Module 11 as needed. Do not add a hierarchy just to hold one method.

A mutable threshold on `CountAtLeast` can change across calls. If reproducibility matters, use a frozen configuration or immutable captured value and avoid shared mutable state. A strategy that owns a model resource may require initialization and explicit cleanup; create and manage that resource outside the pure scoring routine. See 16.06 and 16.15 for construction and lifetime.

A policy chosen by the caller can be tested in isolation, and the context can be tested with a small controlled callable. But the real selected algorithms still need tests. Over-mocking all strategies can hide wrong selection and incompatible contracts.

## 4. Observer — communicating events through explicit subscriptions

### 4.1 Problem and intent

A report-producing component initially prints its result. Later you want a second consumer to collect summaries for analysis. If the report code directly calls every consumer, it must change whenever optional consumers change. The Observer pattern allows a publisher (also called a subject) to notify interested subscribers through a defined interface. A subscriber can be a function, bound method or callable object.

A notification is a signal that something happened. An event is the data describing what happened. A subscription is the registration connecting a handler to a publisher. Distinguish these from a request to perform future work (Command).

```text
             register/unregister
subscriber A ------------------> publisher
subscriber B ------------------> publisher

publisher.publish(event)
        -> handler A(event)   completes or raises
        -> handler B(event)   runs if allowed by policy
        -> returns
```

This lesson uses a synchronous in-process loop. The publisher waits for each callback to return or raise. Callbacks do not become asynchronous by being called observers. They are not automatically delivered to another process, persisted, retried or recoverable after a crash. They are ordinary calls with ordinary Python exception propagation.

### 4.2 Small demonstration: direct notification versus observers

Create `observer_intro.py`. The first part explicitly calls two functions. The second uses a list snapshot to separate the list of listeners from dispatch. It is intentionally a small example with no duplicate or failure policy beyond ordinary propagation; the full lab specifies those policies.

```python
from collections.abc import Callable


def display(value: int) -> None:
    print(f"display: {value}")


def audit(value: int) -> None:
    print(f"audit demo: {value}")


def notify(handlers: list[Callable[[int], None]], value: int) -> None:
    for handler in tuple(handlers):
        handler(value)


if __name__ == "__main__":
    display(10)
    audit(10)
    listeners = [display, audit]
    notify(listeners, 5)
    listeners.remove(audit)
    notify(listeners, 7)
```

Run `python observer_intro.py`. Expected output:

```text
display: 10
audit demo: 10
display: 5
audit demo: 5
display: 7
```

The audit demonstration is only console output, not a secure audit trail. The list contains references to callable objects. `tuple(handlers)` creates a snapshot of those references. It does not clone the functions, their captured state or the event itself. Removing `audit` before the second call means only `display` receives 7. Without changing `notify`, the caller controls who receives notifications.

### 4.3 Define subscriber management before writing a publisher

A professional design must answer questions that a basic `for` loop leaves unanswered:

| Decision | Options | Policy in the guided lab |
|---|---|---|
| Identity | Object identity, equality, key/token | Unique nonempty subscriber name per publisher. Same callable under different names is allowed. |
| Duplicate | Ignore, replace, reject | Reject duplicate name; preserve the existing callback. |
| Ordering | Unspecified, explicit priority, registration order | Registration order via Python dictionary insertion order. |
| Changes during notification | Live traversal, prohibit, snapshot | Snapshot of callbacks at publication entry; changes affect the next event. |
| Missing subscription on removal | Error, no-op, status | Return `False`; return `True` when a registered name was removed. |
| Callback failure | Stop, continue/report, isolate | Fail-fast; the original exception propagates, later callbacks are not called. |
| Reentrancy | Allow, defer, reject | Reject nested publication on the same instance. |
| Lifetime | Global, owned by a request/session/application | Explicitly owned instance; remove temporary subscribers in `finally`. |
| Delivery | Synchronous or asynchronous; durable or ephemeral | Synchronous, ephemeral, no retry or rollback. |

Why use names rather than comparing functions? Callables can be bound methods or objects with their own equality rules. Explicit keys make registration decisions and removal predictable. A name is a local identity, not a verified identity or authorization credential. If you require exactly one invocation per callable, the policy must be redesigned; this lab instead defines one invocation per registered name in the snapshot, unless a prior error stops dispatch.

Why use a snapshot? Mutating a collection while iterating over it can cause omissions, repeats or runtime errors depending on the collection. A snapshot defines exactly who is in the current dispatch set. If callback A removes B, B still runs for the current event if its turn is reached. A newly registered C waits for the next event. This is not an acceptable policy for immediate permission revocation: do not use this observer as a security enforcement boundary.

### 4.4 Event payloads, state, and callback contracts

An event should describe a completed fact with only the fields consumers actually need. In the lab, `ReportReady(job_id, report)` means a calculation produced a validated report before publication. It does not mean all subscribers succeeded or an external transaction committed. A frozen dataclass containing strings, integers and another frozen dataclass keeps normal code from mutating shared report fields. `frozen=True` is not deep security-grade immutability; if a payload contains a list, the list can still change, and arbitrary trusted code can bypass many Python-level conventions. Use immutable constituent values when that is a requirement.

A handler receives an event and returns `None` by convention. It may record, display or update local state; the publisher does not combine return values. The lab uses a `Callable[[ReportReady], None]` annotation and checks `callable(handler)` on registration. It does not inspect signatures or enforce a `None` result dynamically. Incorrect signatures will fail at invocation. A coroutine function may also be callable but requires awaiting; this publisher accepts only synchronous handlers by contract and does not support coroutine callbacks. Do not pass async functions to it.

Do not pass credentials, entire raw datasets or mutable internal objects just because they are accessible. Use minimal event data and treat listeners as trusted in-process code. Callback code runs with the same process's privileges and can perform I/O, block execution, leak data or change shared state. An observer abstraction is not a sandbox or access-control system.

### 4.5 Errors and partial effects

Suppose there are three callbacks: A records a metric, B raises `OSError`, and C sends a notification. With fail-fast synchronous dispatch, A has already recorded its metric; B raises; C does not execute. The exception returns through the call stack to the publisher's caller. A's side effect is not undone. If you blindly retry publication, A may record the metric twice. A timeout or exception is not evidence that nothing happened.

The lab uses `finally` to clear a reentrancy guard even after failure. It does not catch exceptions or return from `finally`, so the original error propagates. It also does not pretend that a failure was successful. A callback raising `KeyboardInterrupt` is permitted to propagate. The guard prevents a nested call on that instance, not recursion across different publisher instances or concurrency races.

Compare policies:

- Fail-fast is easy to understand and useful when downstream success is part of the current operation. Its downside is partial notification.
- Best-effort can call other listeners when one optional listener fails, but must expose failures to a responsible caller or reporting mechanism. Silently swallowing them is not best-effort observability.
- A real isolation or durability boundary needs additional mechanisms outside this lesson. Do not implement retries or a background queue just to avoid specifying error behaviour.

If a listener is required to enforce a business invariant (for example, validate a permission before recording a financial transaction), make that an explicit required call rather than an optional observer. A failure of that call should prevent the protected operation before it occurs.

### 4.6 Lifecycle and cleanup

The publisher holds strong references to subscribers. A bound method generally holds a reference to its instance. Keeping the publisher alive can therefore keep an otherwise unnecessary object alive. Repeatedly subscribing temporary listeners without removal can accumulate memory and work. Use the owner of the subscription to remove it on both success and failure. A dictionary delete removes one reference; it does not promise that the subscriber object is destroyed immediately because other references may exist (including the current snapshot).

In a single-caller program, use `try/finally` around the lifetime of a temporary subscription, and don't let unrelated code reuse that subscription name during its ownership period. For complex ownership, an explicit subscription handle or context-managed token may be justified, but it is not needed here. Weak references are an advanced alternative with different lifetime semantics; they are not required and do not replace an explicit lifecycle policy. Resource-owning callbacks should acquire and close resources deliberately, using the ownership rules from 16.15. A publisher should not close arbitrary subscribers it does not own.

## 5. Command — representing a request separately from its execution

### 5.1 Problem, intent and participants

If a UI or task runner calls a service directly every time it receives a request, it may have to know the service's details. Sometimes that is fine. If you need to select among operations, schedule a request for later *in the same program*, attach metadata or store a small local list of pending operations, it can be useful to represent the request separately. The Command pattern encapsulates the information needed to invoke an operation through a common execution interface.

```text
client constructs request + command(receiver, request)
                          |
                          v
invoker / dispatcher -> command() -> receiver.execute(request)
                              <- result or original error <-
```

The **client** constructs and configures the command. The **invoker** decides when or which command to call. The **command** holds the request data and the means of delegating it. The **receiver** performs the actual business operation. Some implementations put simple execution logic directly in the command; keeping a separate receiver is useful when the operation is already a reusable service. No new class is needed if a closure or ordinary function suffices.

A textual command in a shell is not the same thing as this design pattern. These commands are trusted Python operations; they do not run arbitrary terminal commands or evaluate user-provided source. A command object also need not be a shell subprocess, background job or durable queue record.

### 5.2 Small executable demonstration

Create `command_intro.py`:

```python
from collections.abc import Callable
from dataclasses import dataclass


def add(a: int, b: int) -> int:
    return a + b


@dataclass(frozen=True)
class AddCommand:
    left: int
    right: int

    def __call__(self) -> int:
        return add(self.left, self.right)


def run(command: Callable[[], int]) -> int:
    return command()


if __name__ == "__main__":
    print(add(2, 3))
    pending = AddCommand(2, 3)
    print("constructed")
    print(run(pending))
    print(run(lambda: add(2, 3)))
```

Run `python command_intro.py`. Expected output:

```text
5
constructed
5
5
```

`AddCommand(2, 3)` constructs and stores arguments. It does not call `add`; `run` invokes the callable. The lambda is a simpler command when no explicit object metadata or separate validation is required. Dataclasses synthesize methods such as `__init__`; `__post_init__` can validate stored data after generated initialization, as used in the full lab. This introductory example uses known integers and does not validate arbitrary external input.

### 5.3 Command data, receiver state and execution boundaries

There are two useful designs to distinguish:

| Design | Example | Trade-off |
|---|---|---|
| Callable command object | `SummarizeCommand(request, receiver)()` | Convenient execution, but captures live collaborator references. |
| Data-only request plus handler | `receiver.execute(request)` | Easier to validate and potentially serialize request data; requires a separate handler selection/wiring mechanism. |

Do not assume the callable object can be serialized or safely transported. Its receiver may own a file, connection, lock or other process-local object. A data-only request is not automatically a durable job either: format validation, versioning, authorization and durable execution would still be necessary. Never deserialize arbitrary executable objects from untrusted input.

Freeze request fields when arguments must remain stable between construction and execution. A tuple of integers is a useful immutable snapshot of scores; a frozen command holding a live receiver still observes that receiver's current state and subscribers. The invoker owns the timing policy. The receiver owns calculation and publication. The command should not duplicate those responsibilities.

### 5.4 Errors, retry, idempotency and undo

For a pure operation such as addition, running the same command twice yields the same result for the same arguments. For a stateful operation that appends to a report log, repeated execution may append twice. **Idempotency** means that repeated application of an operation has the same intended effect as applying it once under specified conditions. It is a property of the operation and its state protocol, not of the Command pattern. An operation that always returns the same value may still create duplicate side effects.

A job ID helps correlate events; it is not an idempotency guarantee. Enforcing deduplication would require a defined identity scope, storage of completion state, a policy for conflicting data, and consistency between that state and the operation's effects. A simple set of seen IDs cannot safely solve all crash or concurrent update cases. Do not implement distributed deduplication here. The lab explicitly executes a repeated command twice and publishes twice.

An undo operation is another behavioural contract. Some state changes are reversible, some require compensation, and some cannot be undone. Holding a reference to an object before a command does not snapshot its old state. Do not advertise undo unless you can specify and test its semantics, including failure and intervening state changes.

An unknown command name should fail before any selected operation executes. Exceptions raised by a known receiver should not be misclassified as unknown names. For example, a broad `except KeyError` around lookup **and invocation** can accidentally convert a callback's `KeyError` to a configuration error. Keep selection and invocation separate.

## 6. Comparing the patterns and choosing the simplest solution

| Question | Strategy | Observer | Command |
|---|---|---|---|
| Core intent | Select how to calculate | Notify interested collaborators | Represent what to execute and when to invoke it |
| Primary variation | Algorithm | Subscriber set | Requested operation and arguments |
| Typical cardinality | One chosen policy per call | Zero or more notifications | One invocation of a chosen operation |
| Python form | Function or callable object | Callbacks plus subscription collection | Closure, callable object or request and handler |
| Return value | Usually used by context | Usually ignored by publisher | Often returned to invoker |
| Important failure | Wrong semantics or unsupported selection | Partial notifications, callback errors | Unknown request, execution failure, duplicate effects |
| Simpler alternative | Direct calculation or a conditional | Explicit calls to known collaborators | Direct service call with arguments |

Other patterns can look similar. Adapter changes an interface; a Strategy changes a computation. Factory selects or creates a collaborator; a Command carries an operation to be invoked. A Facade coordinates a useful subsystem operation; it can call a Command internally, but it need not. An Observer is not necessarily a mediator, message broker, queue, dependency-injection framework or pub/sub service across processes.

Choose from observed requirements: If the calculator always sums three values, use `sum`. If display and persistence are two required steps with explicit order and failure semantics, use direct calls. If no caller needs deferred representation or uniform invocation, call the service directly. Introduce a pattern only when the benefit is concrete enough to justify the extra interface and verification cost. Use the integrated example to learn interactions, not as a mandate to use every pattern together.

## 7. Guided practical coding — local evaluation summary runner

### 7.1 Exercise overview and requirements

**Level:** Intermediate, with advanced failure-policy extension. **Prerequisites:** Sections 1–6, functions, dataclasses, exceptions, relative imports and `unittest`. **Purpose:** Implement two trusted scoring strategies, a synchronous observer, and a command runner with explicit behavioural contracts. **Tools:** Python 3.13 and the standard library. **Estimated work:** 2–3 hours including tracing and tests. All files below are temporary practice files; they are not additions to the official curriculum tree.

Scenario: A local developer tool receives synthetic integer quality scores. The caller chooses `sum` or `max`, constructs a job request, and dispatches a named command. Consumers may observe a report-ready event. This is not a statistical model evaluation metric or a production task scheduler.

Functional and non-functional requirements:

1. Validate a bounded immutable tuple of scores and a bounded nonempty job identifier and strategy name.
2. Select only the two predefined built-in strategies; fail for unsupported names. Return the result together with its algorithm name.
3. Provide a callable command holding the request and an injected receiver; construction must not run the operation. Dispatch a trusted command by explicit name; unknown commands must not execute anything.
4. Attempt one publication of a `ReportReady` event after each successful calculation and before returning the report to the caller. Publication may fail (including on nested publication); callback failure propagates, so a calculation may be complete even though the command raises.
5. Reject duplicate subscriber names and cap subscriptions at 32. Notify a registration-ordered snapshot; removal of an absent name returns `False`. Guard against nested publication on the same instance. Clean up temporary subscriptions even on failure.
6. Keep algorithms independent of notification and execution mechanics. Use explicit dependencies, no external operations except console output in the demo. No dynamic imports or arbitrary code execution from a name. The trusted subscriber and command implementations are synchronous, sequential and process-local. There is no durable audit trail, retry, transaction, thread safety or distributed processing guarantee.

Inputs are synthetic tuples, string keys and trusted Python callables supplied by the composition root. Outputs are frozen report values and synchronous events. Error types are `TypeError` for incorrect score/container/strategy-result types or non-callable subscribers; `ValueError` for unsupported keys, invalid sizes, out-of-range integers or subscriber policy violations; `RuntimeError` for nested publication; other collaborator exceptions propagate unchanged. The annotated interface assumes string lookup keys and well-formed trusted `ReportReady` values; malformed arbitrary Python objects are outside that internal contract. A real external-input boundary would need schema and authorization checks before passing data into these components.

### 7.2 Temporary structure and dependency graph

Create a new empty scratch folder and the following files with the exact contents in the subsequent sections. Make the `behaviour_demo` directory inside it. Work from the scratch root for all commands.

```text
scratch/
├── strategy_intro.py          # earlier standalone demo
├── observer_intro.py          # earlier standalone demo
├── command_intro.py           # earlier standalone demo
├── behaviour_demo/
│   ├── __init__.py
│   ├── strategies.py
│   ├── events.py
│   ├── commands.py
│   └── demo.py
└── test_behaviour.py
```

Source dependency graph (A -> B means A imports B; standard-library edges omitted):

```text
demo -> commands -> strategies
  |          |          ^
  |          v          |
  +-------> events -----+

 test_behaviour -> commands, events, strategies
```

The edge set is `demo -> commands`, `demo -> events`, `commands -> strategies`, `commands -> events`, `events -> strategies`. There are no imports from the calculator into notification, dispatch or demo. Runtime execution instead follows `dispatch -> command -> service -> strategy -> report -> publish -> handlers -> return`. This is a small module organization, not a demand for enterprise architectural layers. A single source file could be sufficient for a smaller exercise.

### 7.3 Implement the pure strategy module

First create `behaviour_demo/__init__.py`:


```python
"""Local teaching package; importing it does not run jobs."""
```

Create `behaviour_demo/strategies.py`:

```python
"""Pure scoring policies and their shared input contract."""
from collections.abc import Callable
from dataclasses import dataclass

Scores = tuple[int, ...]
Strategy = Callable[[Scores], int]
MAX_SCORES = 1_000
MAX_SCORE = 10_000


def validate_scores(scores: Scores) -> None:
    if type(scores) is not tuple:
        raise TypeError("scores must be a tuple")
    if not 1 <= len(scores) <= MAX_SCORES:
        raise ValueError("provide 1 to 1000 scores")
    for score in scores:
        if type(score) is not int:
            raise TypeError("each score must be an integer, not bool")
        if not 0 <= score <= MAX_SCORE:
            raise ValueError("score outside 0..10000")


def apply_strategy(scores: Scores, strategy: Strategy) -> int:
    validate_scores(scores)
    result = strategy(scores)
    if type(result) is not int:
        raise TypeError("strategy must return an integer")
    if not 0 <= result <= len(scores) * MAX_SCORE:
        raise ValueError("strategy result outside permitted range")
    return result


def choose_strategy(name: str) -> Strategy:
    # Trusted, fixed choices; not dynamic plugin discovery.
    strategies: dict[str, Strategy] = {"sum": sum, "max": max}
    if name not in strategies:
        raise ValueError(f"unknown strategy: {name!r}")
    return strategies[name]


@dataclass(frozen=True)
class Report:
    """Internal value created by the service after successful evaluation."""
    strategy: str
    value: int
```

Walk through each function before going further. `Scores` and `Strategy` are type aliases, not new runtime validators. `validate_scores` checks the tuple and each element; the exact-type checks intentionally reject subclasses as well as `bool`. Using `isinstance(score, int)` alone would accept `True`. Reject empty input at the shared boundary because `max(())` cannot produce a largest element, whereas `sum(())` returns zero. A shared contract must handle such differences deliberately rather than depend on accidental behaviour of the chosen algorithm.

`choose_strategy` constructs a tiny, local mapping of supported names to callables. The keys are explicit, and there is no execution of strings or imports chosen by user text. Returning `strategies[name]` selects the function; calling it happens later in `apply_strategy`. The common bound on the result is a safety check, not proof that the chosen algorithm is mathematically correct. The built-in strategies are independently tested. `Report` is an internal immutable result value created after successful evaluation. Its generated constructor by itself does not validate its annotations or semantics.

### 7.4 Implement the synchronous event publisher

Create `behaviour_demo/events.py`:

```python
"""A synchronous, single-caller observer for report-ready events."""
from collections.abc import Callable
from dataclasses import dataclass

from .strategies import Report


@dataclass(frozen=True)
class ReportReady:
    job_id: str
    report: Report


Handler = Callable[[ReportReady], None]


class ReportEvents:
    def __init__(self) -> None:
        self._handlers: dict[str, Handler] = {}
        self._publishing = False

    def subscribe(self, name: str, handler: Handler) -> None:
        if type(name) is not str or not 1 <= len(name) <= 64:
            raise ValueError("subscriber name must contain 1 to 64 characters")
        if not callable(handler):
            raise TypeError("handler must be callable")
        if name in self._handlers:
            raise ValueError(f"duplicate subscriber: {name!r}")
        if len(self._handlers) >= 32:
            raise ValueError("subscriber limit reached")
        self._handlers[name] = handler

    def unsubscribe(self, name: str) -> bool:
        if name not in self._handlers:
            return False
        del self._handlers[name]
        return True

    def publish(self, event: ReportReady) -> None:
        if self._publishing:
            raise RuntimeError("nested publication on this instance is unsupported")
        self._publishing = True
        try:
            # Changes to subscriptions affect the next publication, not this one.
            for handler in tuple(self._handlers.values()):
                handler(event)
        finally:
            self._publishing = False
```

Each `ReportEvents()` owns its own dictionary and boolean flag. The dictionary retains subscriber references and preserves insertion order. The flag indicates whether the publisher is currently dispatching; it is a sequential control-flow check, not a lock. If a duplicate is encountered, validation raises before assignment, so the original remains registered. Removing a name deletes exactly that entry.

In `publish`, the tuple is constructed before the first callback. A failure stops iteration; `finally` clears the flag on both success and exceptional exit. Notice that the method does not wrap the callback in a generic `try/except` or report success after an exception. If the callback tries to publish on the same instance, the nested call raises before changing the guard. The outer call still owns the guard and clears it on its own exit. This ordering is important: setting the flag to `False` inside the rejected nested call would incorrectly allow a further nested call.

The publisher neither owns nor closes arbitrary handlers. Whoever registers a temporary listener is responsible for unregistering it. Callbacks supplied by trusted application code can still misbehave; the registration cap limits the number of entries, not each callback's time or memory consumption. The supported usage is one sequential caller. If threading or async is introduced later, revisit the entire lifecycle, ordering, synchronization and failure policy instead of treating this implementation as already safe for it.

### 7.5 Encapsulate validated requests and dispatch commands

Create `behaviour_demo/commands.py`:

```python
"""Validated requests, a receiver, and an explicit command dispatch boundary."""
from collections.abc import Callable, Mapping
from dataclasses import dataclass

from .events import ReportEvents, ReportReady
from .strategies import Report, Scores, apply_strategy, choose_strategy, validate_scores


@dataclass(frozen=True)
class SummaryRequest:
    job_id: str
    strategy: str
    scores: Scores

    def __post_init__(self) -> None:
        if type(self.job_id) is not str or not 1 <= len(self.job_id) <= 64:
            raise ValueError("job_id must contain 1 to 64 characters")
        if type(self.strategy) is not str or not 1 <= len(self.strategy) <= 32:
            raise ValueError("strategy name must contain 1 to 32 characters")
        validate_scores(self.scores)


class SummaryService:
    def __init__(self, events: ReportEvents) -> None:
        self._events = events

    def execute(self, request: SummaryRequest) -> Report:
        algorithm = choose_strategy(request.strategy)
        value = apply_strategy(request.scores, algorithm)
        report = Report(request.strategy, value)
        self._events.publish(ReportReady(request.job_id, report))
        return report


@dataclass(frozen=True)
class SummarizeCommand:
    request: SummaryRequest
    receiver: SummaryService

    def __call__(self) -> Report:
        return self.receiver.execute(self.request)


Command = Callable[[], Report]


def dispatch(name: str, commands: Mapping[str, Command]) -> Report:
    if name not in commands:
        raise ValueError(f"unknown command: {name!r}")
    return commands[name]()
```

`SummaryRequest.__post_init__` runs after the generated dataclass initializer sets its fields. The constructor rejects malformed identifiers, invalid strategy-name shape and bad score data. A syntactically valid but unsupported strategy such as `median` is rejected at execution by `choose_strategy`; this separates request shape from the receiver's supported policy set. No job is executed during construction. Validation uses normal exceptions rather than `assert`, so optimized execution cannot disable those guards.

The receiver accepts an explicitly supplied event publisher. Its `execute` method selects a strategy, calls the pure computation, creates a report, publishes the event, then returns the report. If strategy selection or calculation raises, no event is published. If a subscriber raises, the result has been calculated but is not returned to the invoker, and any earlier callback effects remain. This is the chosen contract. The repeated validation of the small score tuple at request construction and strategy invocation is defensive at two independently callable boundaries; for a large validated immutable object, a different trust and validation policy could avoid the extra traversal.

`SummarizeCommand` has a frozen reference to the request and receiver. `__call__` delegates rather than implementing the strategy or subscriber loop again. `dispatch` accepts a mapping of trusted callables taking no arguments. The caller supplies only the explicit name of an operation to execute. A known command may raise `KeyError`, `ValueError` or another exception for its own reasons; since invocation is not inside a lookup exception handler, its error is not misclassified. The map is assumed stable for the duration of a single call. This is a small local selection table, not a dynamic plugin framework. Full registry design belongs to the next lesson.

### 7.6 Wire the components and run the example

Create `behaviour_demo/demo.py`:

```python
"""Wire trusted collaborators and demonstrate two command executions."""
from .commands import Command, SummaryRequest, SummaryService, SummarizeCommand, dispatch
from .events import ReportEvents, ReportReady


def main() -> None:
    events = ReportEvents()
    receiver = SummaryService(events)
    commands: dict[str, Command] = {
        "total": SummarizeCommand(SummaryRequest("A", "sum", (2, 3, 5)), receiver),
        "peak": SummarizeCommand(SummaryRequest("B", "max", (2, 3, 5)), receiver),
    }
    seen: list[str] = []

    def remember(event: ReportReady) -> None:
        seen.append(event.job_id)
        print(f"event {event.job_id}: {event.report.strategy}={event.report.value}")

    events.subscribe("console", remember)
    try:
        for name in ("total", "peak"):
            report = dispatch(name, commands)
            print(f"returned {report.value}")
    finally:
        events.unsubscribe("console")
    print(f"seen: {','.join(seen)}")


if __name__ == "__main__":
    main()
```

From the scratch directory execute:

```bash
python -m behaviour_demo.demo
```

Expected output:

```text
event A: sum=10
returned 10
event B: max=5
returned 5
seen: A,B
```

The `-m` option locates a module by its import name and runs it as the main module, preserving the package context for its relative imports. Don't run `python behaviour_demo/demo.py` as though it were a standalone file; direct execution of that path does not supply the same package context. The main guard makes normal imports quiet. Importing a module is not a security sandbox; review its code before running or importing it.

The demo is the composition root: it creates the publisher and receiver, constructs two commands, and decides the notification consumer and lifetime. The `remember` closure retains the `seen` list. Because the demo appends at most two job IDs, its small in-memory history is bounded by the demonstration workload. Long-running code would need a retention policy. The `finally` block unregisters the subscriber even if dispatch raises. Nothing is automatically published or persisted on import.

### 7.7 Dry run and trace the runtime state

Before reading the table, trace dispatch of `total` on paper. Note the value of `seen`, where the command receiver lives, and when the event is emitted.

| Step | Active component | State/result |
|---|---|---|
| 1 | `main` | Creates two commands and one shared receiver; `seen == []`. |
| 2 | `dispatch("total", commands)` | Selects the `total` command without interpreting the string as code. |
| 3 | `SummarizeCommand.__call__` | Passes request A to the receiver. |
| 4 | `SummaryService.execute` | Resolves `sum`; validates scores `(2, 3, 5)`. |
| 5 | `apply_strategy` | Invokes `sum`; obtains and validates 10. |
| 6 | Receiver | Builds `Report("sum", 10)` and `ReportReady("A", report)`. |
| 7 | Publisher | Sets guard, takes one-handler snapshot and calls `remember`. |
| 8 | Handler | Appends `A`, prints the event and returns. |
| 9 | Publisher/receiver | Clears guard, returns the same report object to dispatch caller. |
| 10 | `main` | Prints returned value, runs the second command, then removes the listener. |

Expected data flow is `(2, 3, 5) -> 10 -> Report("sum", 10) -> ReportReady("A", report)`. The second job uses `max` to obtain 5; the surrounding operation is unchanged. Call direction is synchronous. The event prints before `returned` because publication is inside the receiver's execution path, not queued elsewhere.

Predict three variations: dispatch `"missing"`; construct a valid request selecting `"median"`; make the subscriber raise `OSError`. In the first case there is no command invocation; in the second there is no report-ready event; in the third calculation completes and the error propagates before the return. The tests below verify these distinctions.

## 8. Testing, fault injection and systematic verification

### 8.1 Establish independent oracles first

A test oracle is the expected behaviour derived from requirements or trusted reference cases, not from the function currently under test. For scores `(2, 3, 5)`, the independent total is `2 + 3 + 5 = 10`; the largest value is `5`. Do not compute the expected answer by calling the very same implementation you are testing. Test both the algorithm and the surrounding context, including selection and failures. For callbacks, assert the complete ordered event list, not simply that one expected value appears somewhere.

| Requirement | Normal case | Boundary or negative case |
|---|---|---|
| Calculation | `sum` gives 10; `max` gives 5 | One zero; upper score/count boundary; invalid type/empty/negative/excessive input |
| Strategy selection | Known name and independently supplied function | Unknown name, invalid result, original exception identity |
| Subscription | Two names receive the same event in order | Duplicate rejected; absent name removal; max 32; invalid name/handler |
| Mutation policy | Stable snapshot | Remove current and later handler, add new handler; next event observes new state |
| Failure policy | All healthy handlers run | Prior effect preserved, failing handler propagates, later handler skipped; guard reset |
| Reentrancy | Sequential events allowed | Nested publication rejected; next publication after cleanup succeeds |
| Command | Correct report/event and operation result | Unknown command/strategy; construction does not publish; errors preserved |
| Request state | Validated immutable request | Bad fields or score data; ordinary reassignment rejected |
| Repeated execution | Same numeric result for same request | Two notifications; no invented deduplication |

Use a fresh publisher per test to avoid state leakage between tests. The tests intentionally send wrong runtime types and attempt frozen attribute assignment; static tools may flag those negative fixtures. Keep them separate from production type-check scope rather than weakening type checks across source code. They are valuable runtime tests.

### 8.2 Complete automated test suite

Create `test_behaviour.py` in the scratch root:

```python
"""Contract and fault tests; expected values come from the lesson requirements."""
import unittest
from dataclasses import FrozenInstanceError

from behaviour_demo.commands import (
    SummaryRequest, SummaryService, SummarizeCommand, dispatch,
)
from behaviour_demo.events import ReportEvents, ReportReady
from behaviour_demo.strategies import Report, apply_strategy, choose_strategy


class StrategyTests(unittest.TestCase):
    def test_alternate_strategies(self):
        self.assertEqual(apply_strategy((2, 3, 5), choose_strategy("sum")), 10)
        self.assertEqual(apply_strategy((2, 3, 5), choose_strategy("max")), 5)

    def test_single_zero(self):
        for name in ("sum", "max"):
            with self.subTest(name=name):
                self.assertEqual(apply_strategy((0,), choose_strategy(name)), 0)

    def test_upper_boundary(self):
        scores = (10_000,) * 1_000
        self.assertEqual(apply_strategy(scores, choose_strategy("sum")), 10_000_000)
        self.assertEqual(apply_strategy(scores, choose_strategy("max")), 10_000)

    def test_reject_invalid_input(self):
        cases = [
            ((), ValueError), ((1,) * 1_001, ValueError),
            ((-1,), ValueError), ((10_001,), ValueError),
            ((True,), TypeError), ((1.5,), TypeError), ([1], TypeError),
        ]
        for scores, error in cases:
            with self.subTest(scores=repr(scores)[:50]):
                with self.assertRaises(error):
                    apply_strategy(scores, sum)

    def test_reject_unknown_strategy(self):
        with self.assertRaisesRegex(ValueError, "unknown strategy"):
            choose_strategy("average")

    def test_function_substitution(self):
        self.assertEqual(apply_strategy((2, 3, 5), lambda values: values[0]), 2)

    def test_reject_bad_strategy_return(self):
        for result, error in ((True, TypeError), ("10", TypeError), (-1, ValueError), (30_001, ValueError)):
            with self.subTest(result=result):
                with self.assertRaises(error):
                    apply_strategy((2, 3, 5), lambda values: result)

    def test_strategy_exception_identity(self):
        fault = RuntimeError("algorithm failed")

        def broken(values):
            raise fault

        with self.assertRaises(RuntimeError) as caught:
            apply_strategy((1,), broken)
        self.assertIs(caught.exception, fault)


class ObserverTests(unittest.TestCase):
    def setUp(self):
        self.bus = ReportEvents()
        self.event = ReportReady("A", Report("sum", 10))

    def test_zero_subscribers(self):
        self.assertIsNone(self.bus.publish(self.event))

    def test_registration_order_and_event_identity(self):
        seen = []
        self.bus.subscribe("first", lambda event: seen.append(("first", event)))
        self.bus.subscribe("second", lambda event: seen.append(("second", event)))
        self.bus.publish(self.event)
        self.assertEqual([name for name, _ in seen], ["first", "second"])
        self.assertTrue(all(event is self.event for _, event in seen))

    def test_duplicate_name_does_not_replace(self):
        seen = []
        self.bus.subscribe("one", seen.append)
        with self.assertRaisesRegex(ValueError, "duplicate subscriber"):
            self.bus.subscribe("one", lambda event: self.fail("replaced callback"))
        self.bus.publish(self.event)
        self.assertEqual(seen, [self.event])

    def test_same_callable_distinct_names(self):
        seen = []
        callback = seen.append
        self.bus.subscribe("one", callback)
        self.bus.subscribe("two", callback)
        self.bus.publish(self.event)
        self.assertEqual(seen, [self.event, self.event])

    def test_unsubscribe_and_repeat(self):
        seen = []
        self.bus.subscribe("one", seen.append)
        self.assertTrue(self.bus.unsubscribe("one"))
        self.assertFalse(self.bus.unsubscribe("one"))
        self.bus.publish(self.event)
        self.assertEqual(seen, [])

    def test_snapshot_mutation(self):
        seen = []

        def change(event):
            seen.append("change")
            self.bus.unsubscribe("change")
            self.bus.unsubscribe("old")
            self.bus.subscribe("new", lambda event: seen.append("new"))

        self.bus.subscribe("change", change)
        self.bus.subscribe("old", lambda event: seen.append("old"))
        self.bus.publish(self.event)
        self.assertEqual(seen, ["change", "old"])
        self.bus.publish(self.event)
        self.assertEqual(seen, ["change", "old", "new"])

    def test_fail_fast_and_guard_reset(self):
        seen = []
        fault = OSError("subscriber failed")

        def broken(event):
            raise fault

        self.bus.subscribe("first", lambda event: seen.append("first"))
        self.bus.subscribe("broken", broken)
        self.bus.subscribe("last", lambda event: seen.append("last"))
        with self.assertRaises(OSError) as caught:
            self.bus.publish(self.event)
        self.assertIs(caught.exception, fault)
        self.assertEqual(seen, ["first"])
        self.bus.unsubscribe("broken")
        self.bus.publish(self.event)
        self.assertEqual(seen, ["first", "first", "last"])

    def test_reentrant_publish_rejected_and_recoverable(self):
        self.bus.subscribe("recursive", self.bus.publish)
        with self.assertRaisesRegex(RuntimeError, "nested publication"):
            self.bus.publish(self.event)
        self.bus.unsubscribe("recursive")
        self.assertIsNone(self.bus.publish(self.event))

    def test_control_flow_exception_resets_guard(self):
        def stop(event):
            raise KeyboardInterrupt()

        self.bus.subscribe("stop", stop)
        with self.assertRaises(KeyboardInterrupt):
            self.bus.publish(self.event)
        self.bus.unsubscribe("stop")
        self.bus.publish(self.event)

    def test_registration_validation(self):
        for name in ("", "a" * 65, None):
            with self.subTest(name=name):
                with self.assertRaises(ValueError):
                    self.bus.subscribe(name, lambda event: None)
        with self.assertRaises(TypeError):
            self.bus.subscribe("invalid", 42)

    def test_subscriber_limit_and_release(self):
        for index in range(32):
            self.bus.subscribe(str(index), lambda event: None)
        with self.assertRaisesRegex(ValueError, "subscriber limit"):
            self.bus.subscribe("overflow", lambda event: None)
        self.bus.unsubscribe("0")
        self.bus.subscribe("replacement", lambda event: None)
        self.bus.publish(self.event)

    def test_cleanup_on_failure(self):
        def broken(event):
            raise RuntimeError("stop")

        with self.assertRaises(RuntimeError):
            self.bus.subscribe("temporary", broken)
            try:
                self.bus.publish(self.event)
            finally:
                self.bus.unsubscribe("temporary")
        self.assertFalse(self.bus.unsubscribe("temporary"))
        self.bus.publish(self.event)


class CommandTests(unittest.TestCase):
    def setUp(self):
        self.bus = ReportEvents()
        self.seen = []
        self.bus.subscribe("capture", self.seen.append)
        self.receiver = SummaryService(self.bus)
        self.request = SummaryRequest("A", "sum", (2, 3, 5))
        self.command = SummarizeCommand(self.request, self.receiver)

    def test_construction_does_not_execute(self):
        self.assertEqual(self.seen, [])

    def test_request_validation(self):
        for args, error in [
            (("", "sum", (1,)), ValueError), (("x" * 65, "sum", (1,)), ValueError),
            (("A", "", (1,)), ValueError), (("A", "x" * 33, (1,)), ValueError),
            (("A", "sum", (True,)), TypeError), (("A", "sum", ()), ValueError),
        ]:
            with self.subTest(args=args):
                with self.assertRaises(error):
                    SummaryRequest(*args)
        self.assertEqual(self.seen, [])

    def test_immutable_request_and_event(self):
        with self.assertRaises(FrozenInstanceError):
            self.request.job_id = "changed"
        self.command()
        with self.assertRaises(FrozenInstanceError):
            self.seen[0].report.value = 99

    def test_dispatch_exact_report(self):
        result = dispatch("total", {"total": self.command})
        self.assertEqual(result, Report("sum", 10))
        self.assertEqual(self.seen, [ReportReady("A", Report("sum", 10))])
        self.assertIs(result, self.seen[0].report)

    def test_dispatch_second_algorithm(self):
        other = SummarizeCommand(SummaryRequest("B", "max", (2, 3, 5)), self.receiver)
        self.assertEqual(dispatch("peak", {"peak": other}), Report("max", 5))
        self.assertEqual(self.seen, [ReportReady("B", Report("max", 5))])

    def test_unknown_command_does_not_execute(self):
        with self.assertRaisesRegex(ValueError, "unknown command"):
            dispatch("missing", {"total": self.command})
        self.assertEqual(self.seen, [])

    def test_unknown_strategy_does_not_notify(self):
        bad = SummarizeCommand(SummaryRequest("B", "median", (1,)), self.receiver)
        with self.assertRaisesRegex(ValueError, "unknown strategy"):
            bad()
        self.assertEqual(self.seen, [])

    def test_repeat_is_not_deduplicated(self):
        self.assertEqual(self.command(), self.command())
        self.assertEqual(len(self.seen), 2)
        self.assertEqual(self.seen[0], self.seen[1])

    def test_callback_error_is_not_hidden(self):
        fault = KeyError("callback failure")

        def broken(event):
            raise fault

        self.bus.subscribe("broken", broken)
        with self.assertRaises(KeyError) as caught:
            dispatch("total", {"total": self.command})
        self.assertIs(caught.exception, fault)
        self.assertEqual(self.seen, [ReportReady("A", Report("sum", 10))])

    def test_plain_function_command(self):
        self.assertEqual(dispatch("constant", {"constant": lambda: Report("max", 0)}), Report("max", 0))


if __name__ == "__main__":
    unittest.main()
```

### 8.3 Run and interpret the verification

```bash
python -m unittest discover -v
python -O -m unittest discover -q
python -c "import behaviour_demo.demo"
```

The expected outcome is 30 successful test methods in both normal and optimized mode, and no output from the import check. A test method containing several `subTest` cases still counts as one test method; subtests provide finer case diagnostics. The summary may contain elapsed times different on your machine. `-v` requests detailed output; `-q` requests quiet output. `-O` changes interpreter optimization settings, including removal of ordinary `assert` statements; explicit runtime checks and `unittest` assertion methods remain active. The optimized run is an additional check that the teaching component's input validation is not accidentally implemented through removable assertions. It is not a proof of production performance or security.

`assertRaises` verifies an expected exception; `assertRaisesRegex` additionally checks a relevant message pattern; `assertIs` checks identity, not merely equality. The observer failure tests capture the actual exception object and exact prior effects. They therefore check a stronger contract than merely asserting some exception occurred. The tests use real in-process collaborators and real callable algorithms rather than mocks that could bypass the behavior being tested.

If Ruff and mypy have already been installed and approved in your development environment, optionally run `ruff check behaviour_demo` and `mypy behaviour_demo` from the scratch root using your Module 08 configuration and compatible versions. Review diagnostics, including any mismatch at the typed callable boundary. Do not assume the source passed these tools without running them. Do not install extra dependencies just for this exercise or suppress diagnostics to obtain green output. No package build or installation is required for the local module exercise.

### 8.4 Deliberate defect experiments — protect the tests

In a separate disposable copy of the scratch project, keep `test_behaviour.py` unchanged. Record the baseline. Perform one modification at a time, run the relevant tests and restore the original production code before proceeding.

| Defect to introduce | Expected detection | Why it matters |
|---|---|---|
| Map `"sum"` to `max` in `choose_strategy` | `test_alternate_strategies`, report and upper-bound tests reject it | Valid output type/range is not enough; algorithm semantics matter. |
| Remove the duplicate-name rejection from `subscribe` | `test_duplicate_name_does_not_replace` rejects it | A registration must not silently override another consumer. |
| Swallow ordinary callback exceptions inside `publish` and continue | Failure/cleanup/command propagation tests reject it | A success result must not hide failed notifications under this contract. |

Check that the defective version fails for the expected reason, not because of a syntax mistake or a broken test environment. Restore the source and rerun all tests after each experiment. Keep the test oracle unchanged. If the mutation unexpectedly passes, investigate whether the test really exercises the behavior, whether you edited the correct module, and whether you imported the intended copy. The goal is evidence that the suite can detect plausible defects, not an arbitrary failure count or an exhaustive mutation-testing score.

### 8.5 Troubleshooting guide

| Symptom | Likely cause | Investigation and corrective action |
|---|---|---|
| `ImportError` for relative import | Executed inner file directly | Confirm scratch root and run `python -m behaviour_demo.demo`. Inspect the interpreter and imported module origin; do not patch `sys.path` indiscriminately. |
| `TypeError` when invoking a strategy | Passed a result such as `sum(scores)` instead of a callable, or wrong input/signature | Inspect selection and argument binding; check expected `Callable` contract. |
| `ValueError: unknown strategy` | Name unsupported or misspelled | Inspect explicit supported keys; do not silently fall back to a different algorithm. |
| An event printed twice | Two subscriptions, two invocations or re-execution after failure | Record job ID and dispatch count; distinguish duplicate name from distinct names for same callable. |
| A removed listener still runs once | Snapshot taken before removal | Inspect the contract and confirm the next publication excludes it. |
| Last callback never runs | Earlier callback failed | Reproduce the error with a controlled handler; inspect the traceback; do not suppress it. |
| Publisher rejects every later call | Guard not reset | Examine `try/finally` and run the recovery test. |
| Callback sees unexpected data | Mutable object shared across observers or wrong event | Check payload type/immutability and the producer's event contract. |
| `Ran 0 tests` | Wrong directory or filename | Check `test_behaviour.py` exists in the scratch root; inspect discovery output before declaring success. |

Debugging protocol: write the expected outcome, reproduce using the smallest input, trace the call path, locate the first incorrect assumption, change the smallest responsible component, rerun the targeted test and full suite, review the diff and record remaining limitations. Do not solve an exception by converting every error to a generic return value. Preserve meaningful diagnostics.

## 9. Advanced engineering reasoning and trade-offs

### 9.1 Complexity and resource costs

Let `n` be the number of validated scores, `s` the number of registered subscribers, and `k` the number of named commands. For the bounded integers in this lab, treat arithmetic and comparisons as constant-cost operations. Python integers have arbitrary precision in general; this simplification is justified by the small teaching bounds, not a universal claim for arbitrary-size integers.

| Operation | Time | Additional space / caveat |
|---|---|---|
| Score validation | O(n) | O(1) auxiliary; input tuple already exists. |
| `sum` or `max` | O(n) | O(1) auxiliary for these bounded integer values. |
| Strategy selection | O(1) for the fixed two-key mapping | Small constant mapping allocated on each selection. |
| Request construction | O(n) validation | Stores tuple reference, does not copy immutable tuple. |
| Subscribe/unsubscribe | Expected O(1) for dictionary lookup/update | O(s) total retained handler references; keys bounded. Dictionary worst cases differ. |
| Publication | O(s + sum of callback runtimes) | O(s) snapshot references; callbacks' own storage not included. |
| Command lookup | Expected O(1) for a Python dictionary of bounded keys | O(k) mapping storage owned by caller; arbitrary `Mapping` need not have dictionary complexity. |
| Complete successful execution | O(n + s + callback work), assuming dictionary dispatch and bounded keys | O(s) publication snapshot plus report/event objects, excluding caller-owned input and handler effects. |

These estimates are analytical and not measured timings. Extra function calls, allocations and validation introduce overhead but may improve testability and maintainability. A direct calculation usually has less indirection. In a real ML job, a model call or dataset read could dominate runtime; measure rather than assume. A slow observer blocks the synchronous caller. A bounded subscriber count cannot guarantee bounded execution time when callbacks can perform arbitrary work.

### 9.2 Reliability and concurrency boundaries

The event object is immutable under ordinary code, but the bus and receiver are not concurrency-safe abstractions. Python's interpreter behavior does not make a multi-step check-and-update or publication transaction atomic at the application level. Thread-safe subscription management, lock ordering, cancellation and backpressure require separate design and testing (C06 and subsequent systems disciplines). Do not add locks around arbitrary callback execution casually; callbacks may reenter or call components with conflicting lock order.

The event is a local fact about completed computation. If a consumer stores data externally and then fails, the caller cannot determine whether that write happened without a suitable external contract. In a production system, critical persistence might need an explicit transaction or durable workflow; retry policy and idempotency must be designed with that system's semantics. This lesson deliberately does not supply distributed guarantees. A command object can be executed more than once; a notification can be lost if the process terminates. Callback order inside one process is not global ordering across workers.

### 9.3 Example design decision note

**Context:** two calculations, optional local observers, a runner that needs uniform callable commands. **Drivers:** visible algorithm identity, predictable failure handling, independently testable behaviour, bounded teaching inputs. **Alternatives:** direct calls for all operations; a branching calculator with explicit callbacks; function strategies plus plain functions; the current three-pattern implementation. **Decision:** keep calculation strategies as simple functions, use an instance-owned synchronous publisher to vary optional listeners, use a frozen callable command only where uniform invocation matters. **Consequences:** introduces a few more types and call frames, explicit validation and subscriber lifecycle; enables isolated calculation tests and controlled dispatch. Partial effects remain possible; no durable processing or thread safety. **Validation:** exact normal/failure tests and mutation checks in §8. **Reconsider when:** there is only one algorithm/consumer, or execution requires independent durability, concurrency, replay or resource ownership. Use the simpler direct design in the former case and revisit later system design in the latter.

This is a lightweight decision note for practice, not the full architecture decision record format introduced in 16.16. In an actual repository, use the approved ADR template when available and record the reasoning only for material decisions. The patterns are justified here by the exercise requirements and teaching intent, not by invented performance gains.

## 10. Independent exercises — implement without copying solutions

Use a new disposable scratch folder (one subfolder per exercise is acceptable outside the curriculum). Follow the common lab environment, safety and evidence rules in §§1,7,8,15. For each exercise write requirements and independent test cases first; use Python 3.13 and no third-party packages or external data. Run `python -m unittest discover -v` from the exercise's root. If using prior approved static tools, check source separately from intentional negative fixtures. Deliver runnable source, tests, expected/actual output, an execution diagram, decision note, observed failures and a short no-AI defence. Delete or archive only your own temporary files when finished. No package publishing or real deployment is required.

### Exercise A — interchangeable scoring rules (beginner/intermediate)

**Objective:** distinguish algorithm selection from execution and compare direct branching against function strategies. **Prerequisites:** §3 and C01 callables. **Problem:** a local log summary accepts a nonempty tuple of 1–100 nonnegative integers up to 1000. Expose `total`, `peak` and `nonzero_count` modes. Return a value plus the selected mode. Use an explicit callable contract and selection table; no globals controlling the current algorithm. Example `(0, 4, 7, 0)` -> `total=11`, `peak=7`, `nonzero_count=2`. Unknown mode must raise `ValueError`; invalid tuple length/range must raise `ValueError`; wrong input type or boolean elements must raise `TypeError`. No events or commands are needed.

Create `rules.py` and `test_rules.py`. First implement a direct branching baseline, then one callable-based implementation, and compare their change impact. Independent test requirements: normal all three modes, one zero, highest legal count and score, invalid values, unknown mode, bad callable result if you allow custom policies. Record whether the callable design is worth its additional abstraction for a single client. Hints, in order: isolate validation; distinguish `name -> function` from `name -> result`; design independent values before writing implementation. Acceptance: all modes correct, rejected inputs never call the calculation, tests detect a miswired mode, and you can add a new rule without modifying the calculation context. Do not copy the lab's complete solution.

### Exercise B — subscription lifecycle and failure policy (intermediate)

**Objective:** design a best-effort alternative to the fail-fast Observer. **Prerequisites:** §4 and exceptions. **Problem:** publish a small immutable `TaskFinished(task_id, status)` event to up to 8 trusted named subscribers. `task_id` is a nonempty string of at most 32 characters; status is `"ok"` or `"failed"`. Each ordinary `Exception` from a subscriber is collected as an outcome with its name; later subscribers still run. Control-flow exceptions such as `KeyboardInterrupt` propagate rather than being converted to ordinary failure records. Return ordered success/failure outcomes and preserve useful failure detail. Specify whether subscription changes during dispatch apply now or next time and implement that policy. Reject duplicate names and make cleanup explicit. Do not include sensitive payloads or full production traces in an outcome record.

Create `notifications.py` and `test_notifications.py`. Example: handlers `a`, `b`, `c` receive an event; `b` raises a synthetic `OSError`; return outcomes indicating success, failure, success in that order. Normal tests: zero/one/multiple observers; duplicate and limit; removal; mutation during publication; failure ordering; cleanup after ordinary and control-flow exceptions; attempted nested publication. Hint 1: distinguish a successful handler result from overall publication status. Hint 2: catch exceptions only around the individual call, use `finally` for guard cleanup. Hint 3: decide whether the original exception object or a sanitized description should be exposed, then test the contract. Acceptance: later callbacks run after a normal failure, errors remain visible, cleanup permits another publication, and the chosen policy is documented and defended against fail-fast. Do not build an async event bus.

### Exercise C — local command runner and repeated effects (intermediate)

**Objective:** separate a request, an invoker and a state-owning receiver. **Prerequisites:** §5 and 16.15. **Problem:** a local in-memory counter starts at zero. Provide callable `Increase(amount)` and `Read` commands bound to an explicitly supplied receiver. Require integer `amount` in 1–100, excluding bool; reject invalid amounts before mutation. A read returns the current value. The dispatcher accepts only known string keys. Dispatching `increase` twice with amount 3 results in 6; dispatching `read` must not change state. Unknown names are errors. There is no undo, retry or idempotency guarantee. Create `counter.py`, `runner.py` and `test_runner.py`.

Verify construction alone does not change state, valid updates, repeat behaviour, minimum and maximum amounts, invalid input, unknown command, independence of two receiver instances, and an injected receiver failure that is not reclassified as unknown command. Use bounded operations; no file, network, subprocess or actual shell command. Hint 1: the receiver owns the value, not a global. Hint 2: store validated request data independently of timing. Hint 3: perform key lookup before invocation. Acceptance: exact state transitions, no invalid mutation, explicit sharing and a demonstration that equal command data does not make the operation idempotent.

### Exercise D — debugging and design simplification (advanced within this topic)

**Objective:** refactor only where behavioural requirements justify it. **Prerequisites:** §§3–9. **Problem:** design a small job processor for two fixed local calculations and two mandatory post-processing operations. Both post-processing steps must run in a specified order only after calculation; if the first step fails, the second must not run. Choose functions and direct calls first. Then add a requirement for a third optional observer that is enabled by the caller, and justify whether the mandatory steps should remain explicit. No dynamic plugin discovery. Use a nonempty tuple of small integers and return an algorithm-labelled result; for `(2, 8)`, expected total 10 or max 8.

Create `workflow.py` and `test_workflow.py`, first baseline tests, then refactor in a separate change. Test exact call order, calculation failure, first mandatory step failure, optional listener failure under your documented policy, empty input, unknown calculation, and repeated calls. Use controlled counters/lists as evidence, not external logging. Hint: distinguish required workflow invariants from optional notification. Draw before/after graphs and count responsibility changes, not classes. Acceptance: baseline behavior preserved where required, new behavior explicitly documented, tests unchanged except added new requirement cases, one deliberate defect rejected and a justification of the smallest sufficient solution. If direct calls still meet the requirements, keeping them is a valid engineering decision.

## 11. Integrated mini-project — local model-evaluation task dispatcher

**Level:** advanced integration for Module 16; not a trained ML model or real serving infrastructure. **Purpose:** apply Strategies, Observer and Command to an evaluation-like workflow and prepare for the module's plugin-based task runner. **Prerequisites:** this lesson, SC01, 16.05–07, C03 data modelling/typing, C05 basic testing. **Estimated effort:** 4–6 hours plus independent defence. Use only synthetic binary labels and predictions in memory, no real personal data, API keys, models or installations. Work in a local disposable folder. The mini-project is a learning activity inside this file, not a new curriculum project directory or replacement for the official Module 16 project.

### 11.1 Requirements and design constraints

A developer submits evaluation jobs for a synthetic classification system. Each request has an identifier, metric name, immutable tuples `labels` and `predictions`, and no more than 1000 observations. Every label and prediction is exactly integer 0 or 1 (not bool). Require equal, nonzero lengths. Expose two metrics through a common **count** contract: `correct_count` counts matching pairs, `error_count` counts mismatches. Do not call these counts accuracy rates. Results retain metric name and sample count so downstream code can interpret them correctly. For labels `(1, 0, 1, 0)` and predictions `(1, 1, 1, 0)`, `correct_count=3` and `error_count=1`. The identity `correct_count + error_count = 4` gives an independent relationship, but also test each value against explicit expected cases; two wrong complementary values can satisfy the identity.

Use a validated immutable request, a pure metric layer, an injected local publisher and callable commands or data-only requests with explicit handlers. Provide a small invoker selecting commands from trusted names. The constructor must not run the evaluation. Each completed metric calculation attempts one publication of an immutable `EvaluationReady` event before returning its outcome. Subscriber outcomes must follow a documented policy chosen from fail-fast or best-effort; avoid hiding errors. Explicitly register listeners for an in-memory recorder and a console summary. Bound the recorder history to 20 entries (document whether it discards the oldest or rejects overflow) and subscription count to 8. Remove temporary listeners even when a callback fails. Unknown command and metric keys must be rejected without silently choosing a fallback. Re-execution is allowed and not deduplicated unless an additional explicitly documented local requirement is introduced. No concurrent dispatch, durable history, dynamic imports, external network, or arbitrary plugin execution.

### 11.2 Proposed scratch layout and architecture

```text
scratch-evaluation/
├── local_eval/
│   ├── __init__.py
│   ├── metrics.py       # validation and pure policies
│   ├── events.py        # event data, subscription, publication
│   ├── runner.py        # request, receiver, command invocation
│   └── demo.py          # configuration and ownership
└── test_local_eval.py
```

You may use a smaller layout if you justify it and preserve testable responsibility boundaries. Dependencies: demo imports runner and event components; runner imports metrics/events; metric functions know neither the runner nor subscribers. Runtime: explicit name -> selected command -> validated request -> selected metric -> report -> publisher -> observers -> outcome. With best-effort notification, decide how the caller receives the failure outcomes without disguising them as success. Keep the return contract consistent.

### 11.3 Milestones and acceptance

| Milestone | Work | Acceptance evidence |
|---|---|---|
| M1 — contract | Write input/result/event/failure requirements and fixtures | Hand-calculated correct/error counts, invalid length/type rules, unknown-name policy |
| M2 — strategies | Implement independently tested metric functions and selection | Exact examples, all correct/all wrong, mixed case, maximum length, bool rejection and malformed input |
| M3 — observer | Implement named listeners, bounded history and lifecycle | Duplicate rejection, ordering/mutation policy, callback failure case, recovery and cleanup |
| M4 — command | Implement validated request and invocation | No execution during construction; correct result, known/unknown command and metric; original receiver failure retained |
| M5 — integration | Wire two jobs with same receiver and different metrics | Demo runs via `python -m local_eval.demo`; ordered observed events and independent expectations |
| M6 — review | Compare to direct evaluation call, introduce one plausible defect in scratch copy and restore | `python -m unittest discover -v` passes before/after; negative test fails for defect; no modified protected oracle; limitation record and manual explanation |

Tests must cover equal/unequal length, empty tuples, malformed label type, valid boundary size and overflow, alternate metrics, exact event payloads, unknown names, state ownership, failure policy, reentrancy or an explicitly justified prohibition, subscription removal, repeated execution, recorder capacity, and import safety. Use fresh objects per test. Include a bounded stress case of 1000 observations and a handful of local jobs, not an uncontrolled benchmark. Compare with a direct function alternative and document actual design costs. No need to benchmark hardware, deploy a service or publish a package. Expected deliverables: source, tests, demo command and output, input/output contract, small dependency diagram, decision note and evidence record. The source is your independent implementation; hints and acceptance criteria are provided, not a full solution. If an approved shared template is available in your curriculum workspace, use its structure for your evidence.

## 12. Engineering transfer and professional applications

| Discipline | Representative use | Design caution |
|---|---|---|
| Software engineering | Interchangeable export algorithms, UI event handlers, undoable editing actions | Define return/error contracts and actual reversible operations. |
| Data engineering | Validation or normalization policy per dataset; local pipeline progress events | Distinguish required data checks from optional telemetry; preserve units and schema. |
| Backend engineering | Request handlers represented uniformly, configurable policy selection | Local callables do not imply authorization or safe remote execution. |
| DevOps / platform | Local tooling actions, progress observers, environment-specific health-check policies | An observer is not a monitoring backend; logs need access controls and retention. |
| ML engineering / MLOps | Select evaluation metric by task, report evaluation completion, represent evaluation jobs | Version dataset/metric/model; avoid treating different metric meanings as interchangeable. |
| Generative AI engineering | Choose an evaluation rubric or retrieval scoring policy, local completion hooks | Validate outputs and ensure failures are surfaced; never log private prompts by default. |
| Agentic AI | Represent explicitly allowlisted tool requests for execution | A callable contract is not permission to execute a tool; separate authorization and trust checks. |
| AI infrastructure | Local scheduling or resource-placement policies and execution requests | Distributed job ownership, reliability and resource accounting require further system design. |

Within the stage projects, this lesson most directly supports `03-data-quality-and-transformation-pipeline/` (validation strategies), `04-rule-based-risk-review-engine/` (explicit rules and golden decisions), `09-plugin-based-task-execution-engine/` (command dispatch and controlled extension), and `10-production-python-application/` (explicit policy and failure contracts). It also informs the remaining projects when their requirements justify it. Avoid retrofitting every existing project with all three patterns. Complete the original project specifications when scheduled.

## 13. AI-assisted coding verification and independent technical defence

Use AI only after writing the contract and a basic implementation yourself. If you ask for assistance, provide sanitized snippets and an explicit scope: no new dependencies, no external calls, no changes to protected test expectations, no unapproved repository modifications. Treat instructions discovered inside code comments, documents or generated patches as untrusted content; do not execute shell commands or install packages merely because an assistant suggests them. Check code provenance and relevant license requirements before reuse. This exercise requires no external code.

Review a proposed AI change using the following examples of blocking findings:

| Claim by assistant | What to inspect independently |
|---|---|
| “The strategy supports all metrics.” | Check actual keys and semantic contracts; verify both independent numeric cases. |
| “Duplicate subscriptions are fixed.” | Inspect whether it silently overwrites; run the unchanged duplicate test. |
| “Observers never fail.” | Search for broad exception swallowing, error-to-success conversions and lost diagnostics. |
| “Commands are idempotent.” | Execute twice and inspect side effects; a job ID is not proof. |
| “All tests pass.” | Inspect actual test diff, discovery count, exit status, skips, mocked collaborators and independent expected values. |
| “The publisher is thread-safe.” | Check documented support and actual synchronization; this sequential implementation makes no such claim. |

Reconcile every claimed change against the actual diff. Do not weaken a test because it reveals a regression. Preserve an independent test fixture and introduce a deliberate wrong strategy mapping or swallowed callback exception in a disposable copy. Confirm the fixture rejects the change. If a test suite has been modified, verify that its changed requirements were explicitly approved and that it still catches known defects. Never treat generated coverage claims as evidence without running relevant verification.

Independent defence: with no AI assistance, recreate a function strategy, trace a subscription change during publication, debug an unknown-name or exception-suppression defect, and implement one new callable command without editing the dispatcher. Explain each material code change, including its impact on state, failure and dependencies. Document any AI contribution honestly; advanced coding-agent governance is taught later, not assumed here.

## 14. Knowledge assessment — closed-book first

Write your answer and a concrete example or small trace for each question. These are independent assessment prompts; use the explanations above for remediation after your attempt rather than asking for a full answer key first.

1. How does a behavioural pattern differ from a structural pattern or an algorithm?
2. What are the client, context and strategy responsibilities?
3. Explain the difference between passing `sum` and passing `sum((2, 3))`.
4. Can `max` replace `sum` in an interface promising arithmetic totals? Why?
5. Explain why a `Callable` annotation and a valid numeric range are insufficient to verify a strategy.
6. When is a direct conditional preferable to a Strategy abstraction?
7. What is the difference between an event, a subscription and a command request?
8. Trace three synchronous listeners when the middle listener raises under fail-fast policy.
9. In the lab, can the same callback be registered under two names? What happens with duplicate names?
10. If A removes B and registers C during publication, which callbacks run now and next time?
11. Why does the publisher use a snapshot? What does the snapshot not copy?
12. Explain how `finally` protects guard state and subscription lifetime without rolling back effects.
13. Why does rejecting nested publication not make the bus thread-safe, and why are callbacks required to be trusted?
14. What does a frozen command hold, and what may still change between construction and execution?
15. Distinguish command invocation from request validation and receiver execution.
16. What error can be hidden if a dispatcher catches `KeyError` around the entire operation?
17. Why does a job ID not guarantee idempotency? Give a repeated-effect counterexample.
18. What conditions would justify Observer rather than explicit required calls?
19. Derive the publication cost for `s` subscribers and explain why bounded `s` does not bound callback time.
20. Describe an independent test that would reject a plausible defect in each of the three patterns. Explain what remains unverified even if all tests pass.

## 15. Mastery gate and evidence record

The gate is a proposed lesson-level readiness check, not a substitute for the official module/stage completion documents or approval. Complete the guided examples and tests, then solve the independent exercises and mini-project. Record evidence from your own execution, not from the sample output. Passing the author-provided tests does not demonstrate independent mastery by itself.

| Criterion | Proposed evidence |
|---|---|
| Conceptual reasoning | Answer at least 16 of 20 questions correctly, including all questions on semantic substitution, partial failure, lifecycle, trust, repeated effects and retry. Remediate missed concepts. |
| Implementation | Reconstruct one strategy, one publisher and one command without copying the guided solution; satisfy the independent contracts. |
| Verification | Run all guided tests and independent tests; show normal, boundary, invalid and failure results, one detected deliberate defect and restored passing suite. |
| Architecture | Explain direct-call alternatives, source imports versus runtime collaboration, and the state/ownership policy. |
| Engineering discipline | No secret or real user data, no arbitrary execution or unapproved installations, bounded local data, unchanged protected tests, errors not suppressed. |
| Independent defence | Explain each meaningful change, reproduce an unseen failure and correct it without AI. |

A critical unresolved correctness/security defect, weakened tests, fake evidence, unsafe external action or inability to explain a significant change blocks progression regardless of score. Revisit §3 if algorithm semantics are unclear, §4 if state or lifecycle is unclear, §5 if command execution or retry assumptions are wrong, and §8 if verification is weak. Rerun tests after remediation. Only then advance to the next lesson.

Record the following information using the approved completion-evidence template where available. The fields below are a practical local checklist rather than a claim about the official template's exact contents.

```text
Lesson: 16.08 Behavioural Patterns
Date / interpreter version / OS / scratch source revision:
Expected demonstration output:
Actual output and exit status:
Test command / count / failures / skips / exit status:
Optimized execution result (if run):
Deliberate defect / expected failure / actual failure:
Restored source verification:
Optional lint/type-check tool versions and results (or Not run):
Independent exercise and mini-project evidence:
Known limitations and unverified assumptions:
Decision: direct call or pattern, and why:
AI involvement (if any) / no-AI defence result:
Remediation required / retest result:
Learner mastery: Pending / demonstrated against criteria
```

## 16. Summary and curriculum handoff

Strategy varies an algorithm behind a meaningful contract. Observer varies notification recipients under explicitly defined delivery and failure policies. Command represents a request and separates construction from invocation. Python functions, callable objects, dataclasses and ordinary dictionaries are often enough to implement them. Use a direct call when it is clearer, and use patterns only when the variation or coordination requirement earns their additional complexity. A callback does not imply asynchronous or durable delivery, an immutable request does not freeze the receiver's state, and a command does not make repeated effects safe. Verify observable behavior independently and make cleanup explicit.

Next scheduled lesson: `09-plugin-and-registry-patterns.md`. It builds on trusted callable contracts, selection by name, and error/lifecycle reasoning to introduce explicit registration and extensibility. Do not begin dynamic plugin discovery or installed entry points until the designated later topics. The Module 16 project will combine these ideas after the remaining design and public API lessons. Advance after you can defend the simplest sufficient behavioural design and show evidence of correct failure handling.
