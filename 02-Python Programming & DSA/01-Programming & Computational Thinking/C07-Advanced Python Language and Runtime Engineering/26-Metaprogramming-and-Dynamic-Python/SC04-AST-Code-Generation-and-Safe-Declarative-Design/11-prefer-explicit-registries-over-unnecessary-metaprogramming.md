# 11 — Prefer Explicit Registries over Unnecessary Metaprogramming

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC04-AST-Code-Generation-and-Safe-Declarative-Design/`  
**Lesson:** 26.11 — Core  
**Schedule:** Category 22/44; module 11/16  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 4–6 hours, plus independent practice and prerequisite remediation.

## 1. Purpose and learning outcomes

A model-evaluation service needs to calculate different metrics for different evaluation jobs. One job requests accuracy; another requests error rate. The service should support new developer-approved metrics without rewriting the evaluation loop. The question is not whether Python can discover classes automatically, create new types or execute configuration as Python code. The question is how to deliver the required variability with the least hidden behavior and the clearest ownership.

In this lesson, a **registry** is a mapping from a stable identifier to an implementation, such as a function, class or factory. **Explicit registration** means that an identified, trusted owner deliberately inserts each implementation into that mapping. A **composition root** is the startup boundary at which the application assembles its dependencies. Instead of having every plugin mutate a global dictionary when imported, the root assembles a registry, validates it, publishes an independent snapshot and injects that snapshot into the consumer.

Explicit does not mean hard-coding every decision throughout the program. An explicit registry still permits dynamic selection at runtime. What changes is the source of authority: external configuration chooses among previously approved names; developer-controlled startup code chooses which names exist and what code they represent.

After completing this lesson, you should be able to:

- Implement callable and class/factory registries with stable names, explicit registration contracts, duplicate handling, lookup errors and lifecycle ownership.
- Separate dependency composition, registration, discovery, instantiation, operation selection and execution.
- Compare explicit, decorator-based, subclass-hook-based and metaclass-based registration under identical behavioral requirements.
- Explain how imports, class creation, mutable globals, hidden control flow and dynamic interfaces complicate debugging, static typing and testing.
- Publish independent read-only snapshots, explain shallow versus deep immutability and choose a concurrency policy.
- Build a bounded metric runner with trusted functions, input/result validation, authorization, deterministic errors and independent tests.
- Refactor unnecessary dynamic registration into ordinary composition without silently changing the public contract; defend the decision in an architecture decision record (ADR).

**Scope boundary:** This is the final numbered lesson of Module 26. Lessons 26.03–07 own the detailed mechanics of decorators, class factories, subclass hooks, `type` and metaclasses. Lessons 26.08–10 own AST, dynamic-execution security and declarative interfaces. We reuse those mechanisms to make an architecture decision. The upcoming module project retains its original single-job JSON data-transform contract (`op`, `value`, `double`, `square`, input [-100, 100], maximum 256 UTF-8 bytes). The metric runner below is a separate learning exercise, not a replacement project specification. Distributed plugin discovery, package publication, hot reloading, isolated third-party execution and production authorization infrastructure remain outside this lesson.

## 2. Prerequisites and entry diagnostic

Complete the following without AI before proceeding. If an item fails, revisit the indicated owner module. Recognition is not mastery.

| Owner | Diagnostic | Required evidence |
|---|---|---|
| 02, 04, 05 | Store two functions in a dictionary and select one by key. | Missing-key case and explanation of object references. |
| 06, 09 | Define an exception contract and a test double recording calls. | One negative test proving zero business calls. |
| 10, 11, 13 | Distinguish a class, instance, bound method, callable and factory. | Small working example; explain `Callable` and why annotations do not validate input. |
| 08, 16, 22 | Explain import-time execution, dependency direction, strategy and plugin entry points. | Draw one composition root and dependency graph. |
| 17, 18, 20 | Explain allowlists, authorization, release compatibility and test isolation. | A bounded-input test and a duplicate-registration test. |
| 19, 21 | Explain why read-only mapping is not thread safety and how to measure overhead. | Identify a check-then-write race and design a small benchmark. |
| 23 | Review a refactor independently. | Characterization test and short decision record. |
| 26.01, 26.03–07 | Trace signatures, decorators, subclass hooks and metaclass construction. | Predict when a registration side effect occurs in each approach. |
| 26.09–10 | Separate data validation, authorization and execution. | Explain why a registry is not an execution sandbox. |

Quick readiness task: implement `choose(mapping, name)` with explicit missing-name behavior. Store functions, not results of calling them. Demonstrate that constructing the mapping executes no metric bodies. Explain what changes if the mapping's value is a class rather than a function.

## 3. Environment and learning method

Use a clean, local practice directory and a maintained CPython 3.13 interpreter. No external packages, cloud account, GPU, network or credentials are needed. All examples are developer-authored, synthetic and bounded. Use a normal interpreter without `-O` for demonstration assertions; the lab enforces validation through explicit exceptions.

```bash
python --version
python -c "import platform,sys; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"
```

Run each numbered demonstration separately with `python -W error demo.py`. For the guided lab, save the indicated implementation and tests into separate files in the same practice directory. Use `python -W error -m unittest -v test_metric_registry`. On Windows select the installed interpreter (for example `py -3.13`) consistently. Run only the supplied local fixtures, not arbitrary external plugins.

Learning progression: predict the example; type it; run it; trace registration and execution independently; change one requirement; add negative tests; complete exercises without AI; document the resulting architectural choice. Capture actual evidence instead of copying expected output. Useful API references: [Python types](https://docs.python.org/3.13/library/types.html), [inspect](https://docs.python.org/3.13/library/inspect.html), [typing](https://docs.python.org/3.13/library/typing.html), [import system](https://docs.python.org/3.13/reference/import.html), [unittest](https://docs.python.org/3.13/library/unittest.html). The lab's numerical limits are local design choices, not Python language requirements.

## 4. Explicit design from first principles

### 4.1 A stable selection boundary

A direct call is the smallest correct solution when there is no runtime choice. If a report always needs accuracy, call `accuracy(expected, predicted)`. Introducing a registry for this one permanently fixed call adds a name-resolution failure mode without providing a useful extension point. Once the application must accept a metric name at runtime, a registry becomes a reasonable option. The implementation of each metric stays ordinary Python. The registry is just an indirection between a symbolic name and an object.

**D01 — Direct call versus runtime strategy selection.**

```python
def double(value):
    return value * 2


def square(value):
    return value * value


assert double(3) == 6
operations = {"double": double, "square": square}
selected = operations["square"]
assert selected is square
assert selected(3) == 9
assert operations["double"](-3) == -6
try:
    operations["missing"]
except KeyError:
    print("unknown name")
else:
    raise AssertionError("missing name unexpectedly resolved")
```

The dictionary stores references to the function objects. `square` means the object; `square(3)` means invocation and its result. Building the mapping does not invoke those functions. Lookup is distinct from execution, so the application can validate the job and check permission before invoking anything. The ordinary `KeyError` is suitable for an internal mapping, but a public service should translate it into a stable domain error rather than exposing arbitrary implementation details.

### 4.2 Explicit dependency management

```text
Developer-owned startup code (composition root)
    |-- imports reviewed implementation A
    |-- imports reviewed implementation B
    |-- builds and validates registry
    '-- publishes independent snapshot
                  |
                  v
    consumer / executor <--- validated operation identifier + data
                  |
                  v
          selected trusted implementation
```

A dependency is something a component needs to do its job. If the evaluator internally searches installed packages, reads a global registry and constructs arbitrary plugins, its actual dependencies are hard to see. If it receives a registry at construction, the dependency is visible in its interface. This is dependency injection; it does not require a dependency-injection framework. The consumer can receive a production registry or a small test registry through the same contract.

An explicit registry differs from a global service locator. A service locator is often reachable from anywhere and lets code request many unrelated services invisibly. Passing a narrowly typed metric mapping to a metric runner restricts what the runner needs to know. Avoid a universal application-wide registry for all classes, databases and operations. Prefer independent domain-specific registries with distinct contracts.

## 5. Registry contracts, identifiers and lifecycle

Write a contract before implementing registration. A useful design answers the following questions.

| Concern | Example policy | Reason |
|---|---|---|
| Identifier | Lowercase ASCII name, 1–32 characters | Stable and unambiguous external vocabulary |
| Ownership | One startup builder per application | Predictable initialization and tests |
| Value | Trusted synchronous handler conforming to a known interface | No arbitrary callable discovery |
| Duplicate | Reject without replacement, including same object | Avoid silent changes in behavior |
| Missing | Stable `unknown_metric` error | No fallback to arbitrary execution |
| Publication | Copy mapping and expose a read-only proxy | Snapshot membership is stable |
| Mutation | No updates to a published snapshot; build a new one at startup | Avoid check-then-act races |
| Capacity | Small bounded number of entries | Clear resource budget |
| Compatibility | Version semantics of names and handler behavior | Consumers may persist metric names |

Other duplicate policies are possible: idempotent registration of the identical object, explicit replacement during a controlled migration or version-qualified names. Each policy must be intentional and tested. Silent last-writer-wins behavior is a poor default for independent plugin providers because results depend on registration order. Names are part of the public contract; do not treat a renamed metric as merely an internal refactor. Never silently redefine an established metric formula under the same name.

**D02 — Duplicate protection and independent owners.**

```python
from collections.abc import Callable


def register(table: dict[str, Callable], name: str, handler: Callable) -> None:
    if type(name) is not str or not name:
        raise ValueError("invalid name")
    if name in table:
        raise ValueError("duplicate name")
    if not callable(handler):
        raise TypeError("invalid handler")
    table[name] = handler


def plus_one(value):
    return value + 1


first, second = {}, {}
register(first, "increment", plus_one)
register(second, "increment", lambda value: value + 2)
try:
    register(first, "increment", lambda value: 0)
except ValueError:
    pass
else:
    raise AssertionError("duplicate accepted")
assert first["increment"](5) == 6
assert second["increment"](5) == 7
print("owners remain independent")
```

This is a minimal teaching helper; it is not the final registry policy. `callable()` reports whether an object appears callable, not whether it can accept the desired arguments or produce the expected result. The check and insertion are not a synchronized transaction. The contract here assumes startup-only, single-owner construction. A registry that supports simultaneous registration must coordinate capacity, duplicate checks and insertion as one operation; revisit Module 19 if that is a real requirement.

### 5.1 Read-only view versus independent snapshot

`MappingProxyType(mapping)` exposes mapping reads but prevents normal mutation through the proxy. It is a dynamic view of the original mapping. If the original dictionary changes, the view changes. Copy the dictionary before wrapping it when a stable membership snapshot is required. The copy is shallow: values are still references to the original objects. A closure can retain mutable state; a callable instance can change its attributes; a class can be modified by trusted code. A read-only mapping is therefore neither a deep freeze nor a security boundary.

**D03 — Distinguish three forms of state.**

```python
from types import MappingProxyType

state = {"calls": 0}


def count(value):
    state["calls"] += 1
    return value


builder = {"count": count}
live = MappingProxyType(builder)
snapshot = MappingProxyType(dict(builder))
builder["other"] = abs
assert "other" in live and "other" not in snapshot
try:
    snapshot["other"] = abs
except TypeError:
    pass
else:
    raise AssertionError("proxy allowed assignment")
assert snapshot["count"] is live["count"]
snapshot["count"](7)
assert state["calls"] == 1
print("stable membership is not immutable handler state")
```

In a stable publication design, construct the snapshot before workers start. Changing the builder later creates a new snapshot; it does not change the already-injected one. To switch versions in a live service, define an explicit synchronization and request-consistency policy, health checks, ownership transfer and rollback. Do not rely on the GIL or implementation-specific dictionary behavior to make a series of operations atomic. Even if dictionary lookups are internally safe in a particular build, business-level consistency and mutable handler state are separate matters.

## 6. Callable, class and factory registries

A **strategy** is an interchangeable implementation of a common operation. A **factory** creates an object according to an explicit construction contract. A class can be stored in a registry and called to construct an instance, but the construction contract is not the same as the operation contract. A class registry can hold subclasses when a family of implementations shares an interface; it does not need a metaclass to do so.

**D04 — Class registry with explicit instantiation.**

```python
from typing import Protocol


class Scorer(Protocol):
    def score(self, value: int) -> int: ...


class Double:
    def score(self, value: int) -> int:
        return 2 * value


class Square:
    def score(self, value: int) -> int:
        return value * value


classes: dict[str, type[Scorer]] = {"double": Double, "square": Square}
selected_type = classes["square"]
assert selected_type is Square
instance = selected_type()
assert instance.score(4) == 16
print("class lookup, construction, then execution")
```

The example's constructor takes no arguments. In more complex systems, constructor arguments differ (model reference, thresholds, dependency clients). A factory contract can standardize construction rather than forcing every class to support identical constructor signatures. A `Protocol` models the interface structurally for static tools; it does not validate all runtime implementations. An abstract base class may prevent instantiating a class with unresolved abstract methods, but does not prove signature correctness or semantic correctness. Use contract tests regardless of strategy.

**D05 — Inject a dependency using ordinary factories.**

```python
from collections.abc import Callable


class Threshold:
    def __init__(self, limit: int):
        self.limit = limit

    def accepts(self, value: int) -> bool:
        return value >= self.limit


def make_factory(limit: int) -> Callable[[], Threshold]:
    def build() -> Threshold:
        return Threshold(limit)
    return build


factories = {"small": make_factory(3), "large": make_factory(10)}
first = factories["small"]()
second = factories["small"]()
assert first is not second
assert first.accepts(5) and not factories["large"]().accepts(5)
first.limit = 99
assert second.limit == 3
```

Choose deliberately between registering a function (no construction), a preconstructed instance (shared state and lifetime), a class (construct explicitly) or a factory (control construction and dependency injection). Do not mix incompatible value types in one map without a clear normalization layer. For example, wrapping every strategy in a function with the same signature may be simpler than introspecting its type on every request.

## 7. Four registration mechanisms under one contract

The learning objective is not to decide that decorators or metaclasses are always wrong. It is to compare them fairly. Keep business logic, identifier, duplicate policy, lookup behavior and test inputs constant; change only the registration mechanism. In the following bounded experiment each registry stores a trusted function accepting one integer and returning one integer. Two operations must be present; duplicates must fail without replacement; unknown names must not be executed. All four variants reuse the same `add` function and behavioral tests. This comparison isolates mechanism; the guided lab later adds richer validation and publication.

### 7.1 Lifecycle and control flow

```text
Explicit:       define functions -> root calls register -> publish
Decorator:      define function -> apply decorator -> registry mutation
Subclass hook:  execute class body -> create subclass -> parent hook -> mutation
Metaclass:      execute class body -> metaclass constructs class -> mutation

All:            after registration -> lookup -> invoke selected operation
```

The arrows are conceptual, not a replacement for the complete class lifecycle from 26.07. A decorator can be applied inside a startup function, so decorator-based registration need not happen at import time. A subclass hook runs when a subclass is created, not when a subclass instance is constructed. Metaclasses govern class creation and may introduce compatibility constraints with other bases. When definitions execute at module top level, any of the latter three mechanisms can mutate state during import.

**D06 — Compare all four using one executable contract.**

```python
def add(table, name, fn):
    if name in table:
        raise ValueError("duplicate")
    table[name] = fn


def double(x):
    return 2 * x


def square(x):
    return x * x


def explicit():
    table = {}
    add(table, "double", double)
    add(table, "square", square)
    def duplicate():
        add(table, "double", square)
    return table, duplicate


def decorated():
    table = {}
    def register(name):
        def decorate(fn):
            add(table, name, fn)
            return fn
        return decorate
    @register("double")
    def d(x):
        return double(x)
    @register("square")
    def s(x):
        return square(x)
    def duplicate():
        register("double")(square)
    return table, duplicate


def subclass_hook():
    table = {}
    class Base:
        def __init_subclass__(cls, *, key, **kwargs):
            super().__init_subclass__(**kwargs)
            add(table, key, cls.run)
    class Double(Base, key="double"):
        run = staticmethod(double)
    class Square(Base, key="square"):
        run = staticmethod(square)
    def duplicate():
        class Duplicate(Base, key="double"):
            run = staticmethod(square)
    return table, duplicate


def metaclass_hook():
    table = {}
    class Meta(type):
        def __new__(mcls, name, bases, namespace, *, key, **kwargs):
            cls = super().__new__(mcls, name, bases, namespace, **kwargs)
            add(table, key, cls.run)
            return cls
    class Double(metaclass=Meta, key="double"):
        run = staticmethod(double)
    class Square(metaclass=Meta, key="square"):
        run = staticmethod(square)
    def duplicate():
        class Duplicate(metaclass=Meta, key="double"):
            run = staticmethod(square)
    return table, duplicate


for build in (explicit, decorated, subclass_hook, metaclass_hook):
    table, duplicate = build()
    original = table["double"]
    assert set(table) == {"double", "square"}
    assert original(3) == 6 and table["square"](-3) == 9
    try:
        duplicate()
    except ValueError:
        pass
    else:
        raise AssertionError("duplicate accepted")
    assert table["double"] is original
    try:
        table["unknown"]
    except KeyError:
        pass
    else:
        raise AssertionError("unknown accepted")
    other, _ = build()
    assert other is not table
    print(build.__name__, "contract passed")
```

Trace the explicit version: `build` allocates a dictionary, two ordinary calls insert values, then the caller obtains it. Trace the decorator version: `register(name)` returns a decorator; defining `d` or `s` applies it and inserts a reference. Trace the subclass version: defining `Double` invokes the inherited class-creation hook, which calls `super()` before registration. Trace the metaclass version: the custom metaclass constructs each class before the common `add` helper inserts its static method. Classes are used in the final two variants to demonstrate a class-oriented extension point, not because the numeric operations intrinsically need classes.

The duplicate tests show that the common mapping contract is preserved. They do **not** prove that arbitrary class creation is side-effect-free. A duplicate class may already have triggered descriptor initialization or other hooks before the insertion fails. Similarly, a later decorator might fail after an earlier hook has mutated state. Keep the examples local; do not publish partially built registries or catch duplicate errors and continue with an ambiguous startup state.

### 7.2 Selection criteria

| Mechanism | Registration trigger | Useful when | Added obligations |
|---|---|---|---|
| Explicit mapping / registration function | Visible startup call | Small approved catalog, ordinary functions or factories, service composition | Maintain a clear catalog and startup validation |
| Decorator | Decorator application | Trusted declaration-centric framework with consistent annotation and loading policy | Track evaluation timing, identity, wrappers, duplicate policy and discovery |
| Subclass hook | Subclass definition | Established hierarchy in which each subclass really must participate | Cooperative inheritance, import order, abstract/intermediate classes, shared state |
| Metaclass | Class construction | Genuine class-creation invariants or framework integration not expressible using simpler hooks | Conflicts, namespace rules, lifecycle ordering, advanced debugging |

If all four satisfy the actual requirements, select explicit registration for this lab. It has fewer lifecycle assumptions and no inheritance requirement on the metric functions. If your framework already relies on a registration decorator as a public API, a deliberate decorator calling an injected registry can be appropriate. Do not invent an inheritance hierarchy just to register two functions. Do not use a metaclass merely to enforce a policy that ordinary startup validation can enforce at the correct boundary.

## 8. Discovery, import-time side effects and plugin provenance

Discovery answers **which candidates exist**. Loading imports or otherwise obtains their code. Registration decides whether an implementation is accepted. Dispatch decides which already-accepted implementation to invoke for a validated request. Keep these stages separate.

Python ordinarily caches loaded modules in `sys.modules`. Importing a module can execute top-level code, including decorators, class definitions and initialization. A second ordinary import of a cached module does not normally re-execute that code. Import failure does not roll back arbitrary mutations in other modules. Reload has its own semantics and can produce stale references and repeated registration. A registry is not a list of all installed plugins, all subclasses or all entry points. For an installed extension system, package metadata entry points are a useful discovery mechanism (Module 22), but resolving/loading an entry point may import and execute code. Discovery metadata is not proof of trust. Vet distributions and versions, audit implementation and explicitly authorize loading; do not accept a module path from a job.

**D07 — Observe import-time mutation and caching in a disposable subprocess.** Only the three fixed developer-authored source files below are written and imported; no user-provided code or paths are executed.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import subprocess
import sys

with TemporaryDirectory() as directory:
    root = Path(directory)
    (root / "catalog.py").write_text("entries = []\n", encoding="utf-8")
    (root / "plugin.py").write_text(
        "from catalog import entries\nentries.append('accuracy')\n", encoding="utf-8"
    )
    (root / "observe.py").write_text(
        "import catalog\n"
        "assert catalog.entries == []\n"
        "import plugin\n"
        "assert catalog.entries == ['accuracy']\n"
        "import plugin\n"
        "assert catalog.entries == ['accuracy']\n"
        "print('one import-time mutation')\n", encoding="utf-8"
    )
    result = subprocess.run(
        [sys.executable, "-W", "error", str(root / "observe.py")],
        cwd=root, capture_output=True, text=True, check=True, timeout=5
    )
    assert result.stdout.strip() == "one import-time mutation"
    print(result.stdout.strip())
```

The temporary directory isolates these synthetic modules from the learner's project. It is not a security sandbox. An import-driven registry is dependent on which modules were imported, when and whether their initialization completed. A composition root can avoid those particular hidden registry mutations by importing reviewed pure implementations and calling `register` itself. Imports can still have side effects; explicit registration does not make arbitrary imports safe. On failed startup, discard the builder rather than reusing a partially populated mapping. If registration must interact with external resources, define explicit cleanup; a dictionary copy cannot undo network or database effects.

## 9. Interface contracts, typing and registration validation

### 9.1 Static type versus runtime checks

`Callable[[tuple[int, ...], tuple[int, ...]], float]` describes a metric receiving two tuples of integer labels and returning a floating-point score. Static analysis can catch many accidental contract violations before deployment. However, annotations are not enforced by the runtime, a dynamically selected string may not be known to a type checker, and a wrapper can advertise a signature that does not match its behavior. Heterogeneous registries can lose precise return types unless modeled carefully. Prefer a homogeneous contract for a particular domain.

Registration-time checks should enforce the expected call shape using trusted objects, not claim to prove behavior. `inspect.signature(handler, follow_wrapped=False, eval_str=False).bind(arg1, arg2)` checks whether two positional arguments fit the exposed signature. It does not call the function, check annotations, establish purity, or guarantee that the callable will accept every valid domain input. `follow_wrapped=False` avoids following `__wrapped__` by default in this check, but custom signature metadata can still mislead. Do not evaluate annotations or introspect arbitrary untrusted objects for dispatch. The lab chooses a deliberately narrow policy: ordinary synchronous Python functions, not generators, coroutine functions, callable instances or classes. Other trusted shapes can be adapted explicitly into ordinary functions after review.

**D08 — Shape is not behavior.**

```python
import inspect


def wrong(a, b):
    return "not a score"


def valid(a, b):
    return 0.5


def one(a):
    return 0.5


assert inspect.signature(wrong, follow_wrapped=False, eval_str=False).bind((1,), (1,))
assert wrong((1,), (1,)) == "not a score"
try:
    inspect.signature(one).bind((1,), (1,))
except TypeError:
    print("arity rejected")
else:
    raise AssertionError("invalid shape accepted")
assert valid((1,), (1,)) == 0.5
```

For functions that accept `*args`, binding might succeed while forwarding is incorrect. For a built-in or extension callable, a signature may not be available. Choose whether unavailable metadata is a registration failure or whether an explicit trusted adapter and tests are required; never silently drop verification. A signature check is complementary to independent contract tests and result validation, not a replacement for either.

### 9.2 Dependency injection and testability

**D09 — A test registry can be injected without patching globals.**

```python
from collections.abc import Mapping, Callable


def execute(handlers: Mapping[str, Callable[[int], int]], name: str, x: int) -> int:
    return handlers[name](x)


calls = []


def spy(value: int) -> int:
    calls.append(value)
    return 10


assert execute({"chosen": spy}, "chosen", 3) == 10
assert calls == [3]
try:
    execute({"chosen": spy}, "unknown", 4)
except KeyError:
    pass
else:
    raise AssertionError("unknown accepted")
assert calls == [3]
```

This is a deliberately small dependency-injection example, not the production boundary. In the lab, validate the name and payload before selecting the function, authorize the operation, verify the result and provide explicit domain errors. Tests can inject known spies at the composition root rather than replacing the entire executor or mutating `sys.modules`. This reduces test coupling and makes it easier to verify that only the intended handler executes once.

## 10. Refactor dynamic design into explicit design

Start with requirements, not syntax. Imagine an existing global registry populated through subclass creation. It is difficult to test an evaluator without importing every plugin. A refactor should preserve externally observable behavior where intended, not simply replace a metaclass and assume success.

1. **Inventory** the public names, implementation signatures, data and result contracts, exception types, callers, initialization timing, resource ownership, compatibility obligations and allowed providers. Establish whether automatic loading is actually a documented requirement.
2. **Characterize** the existing correct behavior using independent input/output fixtures. Include duplicates, unknown identifiers, initialization order, unavailable plugins and side effects. If legacy behavior silently overwrites duplicates, agree on the desired new policy; do not describe that change as behavior-preserving.
3. **Extract** a pure implementation or small adapter from each registered class. Keep public metric names and documented numerical semantics unchanged. An adapter may preserve a class-based extension interface while using explicit registration internally.
4. **Introduce** a local builder and a composition root. Register the same trusted implementations intentionally, verify shape and reject collisions. Publish a snapshot only after successful construction.
5. **Inject** the snapshot into the evaluator. Compare old and new outputs and error contracts under the same tests; intentionally documented changes require separate migration tests.
6. **Remove** unused global state and lifecycle hooks only after confirming no supported consumer depends on them. Keep temporary compatibility adapters if necessary, with an agreed expiry and tests. Use a small reversible change rather than unrelated cleanup.
7. **Document** the new startup sequence, error policy, design decision, migration and rollback steps. If production rollout is required, start with a validated catalog in a non-production environment.

Example before and after (architecture, not a patch to existing curriculum):

```text
Before: import metric modules -> subclass hooks -> shared registry -> executor
After:  import known implementations -> build_catalog() -> snapshot -> executor

Preserved: metric identifiers, mathematical definitions, supported inputs
Potential intentional changes: duplicate handling, startup error timing,
                               per-instance ownership and publication policy
```

A deliberate design must account for import order, registration order and actual execution order. Explicit registration is transparent because the registration sequence is written in one location. It does not guarantee deterministic handler behavior; a handler could depend on time, mutable global state, randomness, external services or concurrency. A testable metric implementation should specify those dependencies or avoid them when possible.

### 10.1 Architecture decision record (ADR) example

**Title:** Use an explicit, startup-only registry for model-evaluation metrics.

**Status:** Proposed teaching design; not a real production approval.

**Context:** Two approved metrics today, additional developer-reviewed metrics may be added. Jobs select a stable name. No third-party discovery, live updates or class-construction invariants required. Inputs are small, in-memory synthetic integer labels; results are normalized scores.

**Options:** Direct call (insufficient runtime selection across multiple metrics); explicit mapping plus registration validation; decorator (adds implicit definition-time trigger); subclass hook (adds hierarchy); metaclass (adds class-construction and conflict considerations). All can support the example's dispatch behavior, but differ in lifecycle and maintenance cost.

**Decision:** Explicit builder with duplicate rejection, shape validation and independent read-only snapshot. Inject mapping into executor; validate inputs and permission at the execution boundary. Keep handlers ordinary functions. No dynamic imports or execution based on input. A startup failure prevents publication.

**Consequences:** Adding a metric requires an explicit composition-root edit and tests, which is intentional. Registry size is bounded and membership is stable per snapshot. Snapshot does not guarantee handler purity, trusted-code isolation or synchronization of hidden state. If genuinely independent approved plugins become necessary, revisit discovery, provenance, adapter contract and lifecycle. Do not add a metaclass preemptively.

**Evidence required:** Shared behavioral tests for alternatives, registration/dispatch failures, duplicate preservation, independent snapshots, proof of zero calls on rejected input, measured workload if performance is a stated concern. Record unresolved compatibility rows. Use the original shared ADR template when available.

## 11. Guided engineering lab — explicit model-evaluation metric registry

### 11.1 Requirements and acceptance plan

Build a single-process metric runner for synthetic classification labels. It is an internal Python interface; parsing external JSON is deliberately delegated to the earlier lessons. A future transport adapter must bound and validate bytes before constructing the tuple inputs, and must derive permission from trusted policy, not the request. Here we validate the Python values at the runner boundary even if a caller claims to have validated them already.

**Mathematical contract:** For equal-length, nonempty tuples of labels, let `n` be the number of pairs, `c` the number of equal pairs, and `e = n - c`. Accuracy is `c / n`; error rate is `e / n`. Both return Python floats in [0, 1]. This is micro-averaged sample accuracy for a single-label classification problem, not balanced accuracy, a confusion-matrix summary, a calibrated confidence or a measure of fairness. It says nothing about whether the synthetic labels represent a useful dataset. A missing observation is not automatically an incorrect prediction; this interface rejects invalid or missing labels instead of silently guessing. The error rate is mathematically complementary to accuracy, but do not require exact binary floating-point equality to a computed complement in general; test nonexact ratios with `assertAlmostEqual`.

Worked example:

| Sample | Expected | Predicted | Correct? |
|---:|---:|---:|---|
| 1 | 0 | 0 | Yes |
| 2 | 1 | 0 | No |
| 3 | 2 | 2 | Yes |
| 4 | 1 | 1 | Yes |

`n = 4`, `c = 3`, `e = 1`, so accuracy = 0.75 and error rate = 0.25. The two named metrics demonstrate interchangeable implementations even though they are complementary. Do not infer model quality from such a small fixture. Real evaluation needs appropriate data, metric selection, uncertainty, model/version provenance and leakage controls; those belong to ML engineering.

| Boundary | Contract |
|---|---|
| Registry owner | One mutable builder during startup; no concurrent writes; no global registry |
| Names | Exact `str`, 1–32 ASCII lowercase letters/digits/underscores; starts with lowercase letter |
| Capacity | At most 8 approved functions per builder |
| Registration | Trusted synchronous ordinary Python function; can bind two positional arguments; reject duplicate without replacement |
| Publication | Copy dictionary then wrap in read-only proxy; existing snapshots do not observe later additions |
| Inputs | Exact tuples, same length 1–256; each label exact `int` in [0, 9]; reject bool, integer subclasses, lists and arbitrary iterables |
| Authorization | Trusted immutable set of permitted names injected by application; not caller-supplied permissions in a public service |
| Dispatch | Validate name and both vectors; known name and permission required; invoke selected function once; no retry/fallback |
| Output | Exact `float`, finite, [0, 1]; no coercion; this is a range/type contract, not proof of correct metric semantics |
| Error | Stable error codes with no raw payload or plugin exception in the public message; stop on first failure |
| Handler exceptions | Ordinary `Exception` translated at adapter boundary; no automatic retry; `BaseException` subclasses such as `KeyboardInterrupt` not swallowed |

Error precedence in the lab: registration name → duplicate → capacity → shape; execution name → inputs → known name → permission → selected handler → result. This is an internal developer interface, not a public authorization endpoint; distinguishing unknown from denied may reveal catalog membership. For a public boundary, choose a disclosure policy and possibly return the same outward error for both. All registry values and policy objects are trusted developer-controlled objects. Neither a registry nor a frozen policy is a sandbox, and the runner must not be exposed as an API that accepts arbitrary Python callable objects or policy values from a remote client.

```text
STARTUP (single owner)                      REQUEST (no registry mutation)
known functions -> MetricRegistry          name, expected, predicted
                   -> snapshot                     |
                        |                          v
                        +----> MetricRunner -> validate + authorize
                                 |                    |
                                 +------------> trusted selected function
                                                      |
                                              validate result -> score
```

Acceptance criteria before coding:

- A1: known metrics match independently calculated expected values, including one sample, perfect match and complete mismatch.
- A2: invalid registration, duplicates and capacity overflow preserve previous entries; invalid names never resolve.
- A3: registries and snapshots are independent; mapping assignment fails; an existing runner retains its original membership.
- A4: input shape, labels and bounds are enforced; unknown and denied requests invoke no handlers.
- A5: only the selected handler runs exactly once; wrong return type, nonfinite or out-of-range score fails; ordinary exceptions have stable public error messages.
- A6: the consumer receives the published registry snapshot explicitly; no global mutable plugin catalog, dynamic imports, `eval`, `exec` or user-controlled attribute access.
- A7: compare registration mechanisms using the same behavior tests in D06 and defend the ADR.
- A8: independently extend the registry and detect at least one deliberate defect with unchanged tests.

The reference implementation addresses A1–A6; D06 and your ADR address A7. A8 and independent defense are learner work, not satisfied by reading the reference tests.

### 11.2 Implementation — save as `metric_registry.py`

```python
from collections.abc import Callable, Mapping
import inspect
import math
import re
from types import MappingProxyType

Labels = tuple[int, ...]
Metric = Callable[[Labels, Labels], float]
MAX_METRICS = 8
MAX_SAMPLES = 256
_NAME = re.compile(r"[a-z][a-z0-9_]{0,31}")


class RegistryError(ValueError):
    def __init__(self, code: str):
        self.code = code
        super().__init__(code)


class MetricError(ValueError):
    def __init__(self, code: str):
        self.code = code
        super().__init__(code)


def valid_name(name: object) -> bool:
    return (
        type(name) is str
        and 1 <= len(name) <= 32
        and _NAME.fullmatch(name) is not None
    )


class MetricRegistry:
    """Trusted, single-owner startup builder. Not a concurrent registry."""

    def __init__(self) -> None:
        self._handlers: dict[str, Metric] = {}

    def register(self, name: str, handler: Metric) -> None:
        if not valid_name(name):
            raise RegistryError("invalid_name")
        if name in self._handlers:
            raise RegistryError("duplicate_metric")
        if len(self._handlers) >= MAX_METRICS:
            raise RegistryError("registry_full")
        if (
            not inspect.isfunction(handler)
            or inspect.iscoroutinefunction(handler)
            or inspect.isgeneratorfunction(handler)
            or inspect.isasyncgenfunction(handler)
        ):
            raise RegistryError("invalid_handler")
        try:
            inspect.signature(
                handler, follow_wrapped=False, eval_str=False
            ).bind((0,), (0,))
        except (TypeError, ValueError):
            raise RegistryError("invalid_signature") from None
        self._handlers[name] = handler

    def snapshot(self) -> Mapping[str, Metric]:
        return MappingProxyType(dict(self._handlers))


def accuracy(expected: Labels, predicted: Labels) -> float:
    # Preconditions: already validated by the runner.
    correct = sum(a == b for a, b in zip(expected, predicted, strict=True))
    return correct / len(expected)


def error_rate(expected: Labels, predicted: Labels) -> float:
    incorrect = sum(a != b for a, b in zip(expected, predicted, strict=True))
    return incorrect / len(expected)


def validate_labels(expected: object, predicted: object) -> None:
    if type(expected) is not tuple or type(predicted) is not tuple:
        raise MetricError("invalid_labels")
    if not 1 <= len(expected) <= MAX_SAMPLES or len(expected) != len(predicted):
        raise MetricError("invalid_length")
    for vector in (expected, predicted):
        for label in vector:
            if type(label) is not int or not 0 <= label <= 9:
                raise MetricError("invalid_label")


class MetricRunner:
    """Injected trusted snapshot and policy; no discovery on request path."""

    def __init__(
        self, snapshot: Mapping[str, Metric], allowed: frozenset[str]
    ) -> None:
        # Both dependencies must be assembled by trusted application code.
        if type(allowed) is not frozenset or not all(valid_name(n) for n in allowed):
            raise RegistryError("invalid_policy")
        # Precondition: snapshot comes from the reviewed startup builder.
        self._handlers = snapshot
        # Fail at startup if policy names are not installed in this snapshot.
        if not allowed.issubset(self._handlers):
            raise RegistryError("unknown_policy_metric")
        self._allowed = allowed

    def run(self, name: str, expected: Labels, predicted: Labels) -> float:
        if not valid_name(name):
            raise MetricError("invalid_name")
        validate_labels(expected, predicted)
        if name not in self._handlers:
            raise MetricError("unknown_metric")
        if name not in self._allowed:
            raise MetricError("metric_denied")
        handler = self._handlers[name]
        try:
            result = handler(expected, predicted)
        except Exception:
            # Translate only at this domain boundary; don't leak raw messages.
            raise MetricError("handler_failed") from None
        if type(result) is not float or not math.isfinite(result) or not 0.0 <= result <= 1.0:
            raise MetricError("invalid_result")
        return result


def build_default_registry() -> MetricRegistry:
    # Composition root: visible, reviewed dependency assembly.
    registry = MetricRegistry()
    registry.register("accuracy", accuracy)
    registry.register("error_rate", error_rate)
    return registry


if __name__ == "__main__":
    runner = MetricRunner(build_default_registry().snapshot(), frozenset({"accuracy", "error_rate"}))
    expected = (0, 1, 2, 1)
    predicted = (0, 0, 2, 1)
    print("accuracy:", runner.run("accuracy", expected, predicted))
    print("error_rate:", runner.run("error_rate", expected, predicted))
```

### 11.3 Walkthrough and internal behavior

- `MetricRegistry.__init__` allocates one dictionary per instance; there is no class attribute shared among builders. `register` checks the name before hash-based membership, so invalid external-like names cannot invoke user-defined hashing via this path. The handler is trusted code; introspection is not used on request data. The final assignment happens only after all checks pass. Duplicate registration cannot replace an existing function in the single-owner startup model.
- `inspect.signature` constructs an exposed signature representation and binds sample positional arguments without calling the metric body. The input samples check only arity and call shape. They are not an exhaustive verification of the mathematical domain. The signature may be influenced by trusted custom metadata; result checking and tests remain necessary. A function that returns a coroutine or other resource despite being declared synchronous violates the trusted handler contract. This lab does not attempt arbitrary resource cleanup or safe handling of untrusted plugin code.
- `snapshot` copies a dictionary of at most eight entries, then wraps it. `MetricRunner` receives that snapshot explicitly at construction; it has no dependency on the mutable builder. The trusted composition root must pass a published snapshot, not a live or arbitrary mapping. The `Mapping` annotation is not proof of immutability or provenance. We do not copy it again because the root has already copied it. Permission names must be a subset of the installed catalog. An empty allowed set is a valid deny-all policy. A later change to the builder does not grant new permissions or change this runner's catalog. A newly constructed runner can intentionally receive a new snapshot and policy.
- `validate_labels` checks both container types and lengths before traversing; no unbounded iterator is consumed. Each accepted tuple contains only small built-in integers. Input tuples are immutable, but that does not make every possible handler pure. Type annotations describe the expected interface; exact-type checks enforce the local contract at runtime. `zip(..., strict=True)` also prevents accidental truncation if a validated-handler precondition is violated by a direct internal call. Calling handlers directly with malformed values is not supported; the runner is the public domain boundary.
- `run` validates the name and vectors, checks catalog membership and permission, retrieves a trusted function and invokes it once. It does not retry. If a selected handler has side effects before raising, exception translation does not undo them. The public `MetricError` message is a fixed code. `from None` suppresses display of exception chaining by default but does not erase the underlying exception context from a Python exception object. Do not serialize raw exception objects, stack frames or locals to external clients. In a real service, keep privileged diagnostics separate and redact them according to policy.
- `math.isfinite` rejects NaN and infinities; the exact float requirement rejects Boolean, int, string and custom float-like results. The bounded output contract does not prove that the mathematical score was calculated correctly. Independent expected-value tests are still required. A legitimate metric whose natural output is a count or unbounded loss needs a different or explicitly revised contract, not silent normalization.

### 11.4 Automated tests — save as `test_metric_registry.py`

These tests use hand-calculated fixtures and independently specified failure codes. They are not generated from the registry implementation's conditionals. Some intentionally invalid values violate the static type annotations because runtime boundary verification is the purpose of those tests. Do not weaken these tests to make a changed implementation pass.

```python
import unittest
from metric_registry import (
    MetricError, RegistryError, MetricRegistry, MetricRunner,
    build_default_registry, accuracy, error_rate,
)


class MetricRegistryTests(unittest.TestCase):
    def setUp(self):
        self.registry = build_default_registry()
        self.runner = MetricRunner(self.registry.snapshot(), frozenset({"accuracy", "error_rate"}))

    def error(self, error_type, code, function, *args):
        with self.assertRaises(error_type) as caught:
            function(*args)
        self.assertEqual(caught.exception.code, code)
        self.assertEqual(str(caught.exception), code)

    def test_reference_arithmetic(self):
        a, b = (0, 1, 2, 1), (0, 0, 2, 1)
        self.assertEqual(self.runner.run("accuracy", a, b), 0.75)
        self.assertEqual(self.runner.run("error_rate", a, b), 0.25)
        self.assertAlmostEqual(self.runner.run("accuracy", (0, 1, 2), (0, 0, 0)), 1/3)
        self.assertAlmostEqual(self.runner.run("error_rate", (0, 1, 2), (0, 0, 0)), 2/3)

    def test_extremes(self):
        self.assertEqual(self.runner.run("accuracy", (9,), (9,)), 1.0)
        self.assertEqual(self.runner.run("error_rate", (9,), (9,)), 0.0)
        self.assertEqual(self.runner.run("accuracy", (0,), (9,)), 0.0)
        self.assertEqual(self.runner.run("error_rate", (0,), (9,)), 1.0)
        self.assertEqual(self.runner.run("accuracy", (0,)*256, (0,)*256), 1.0)

    def test_duplicate_preserves_original(self):
        for handler in (accuracy, error_rate):
            with self.subTest(handler=handler.__name__):
                self.error(RegistryError, "duplicate_metric", self.registry.register, "accuracy", handler)
                self.assertIs(self.registry.snapshot()["accuracy"], accuracy)

    def test_name_validation(self):
        for name in ("", "A", "1metric", "a-b", "a.b", "é", "a\n", "a"*33, None, True):
            with self.subTest(name=name):
                self.error(RegistryError, "invalid_name", self.registry.register, name, accuracy)
                self.error(MetricError, "invalid_name", self.runner.run, name, (0,), (0,))
        self.registry.register("a"*32, accuracy)
        self.assertIn("a"*32, self.registry.snapshot())

    def test_capacity(self):
        r = MetricRegistry()
        for i in range(8):
            r.register(f"m{i}", accuracy)
        self.error(RegistryError, "registry_full", r.register, "extra", accuracy)
        self.assertEqual(set(r.snapshot()), {f"m{i}" for i in range(8)})

    def test_reject_unsupported_handlers(self):
        async def coro(a, b):
            return 0.5
        def gen(a, b):
            yield 0.5
        async def agen(a, b):
            yield 0.5
        class CallableObject:
            def __call__(self, a, b):
                return 0.5
        for handler in (None, 1, abs, CallableObject, CallableObject(), coro, gen, agen):
            with self.subTest(handler=handler):
                self.error(RegistryError, "invalid_handler", self.registry.register, "bad", handler)
        self.assertNotIn("bad", self.registry.snapshot())

    def test_signature(self):
        def one(a): return 0.5
        def required(a, b, *, c): return 0.5
        def pos(a, b, /): return 0.5
        for handler in (one, required):
            self.error(RegistryError, "invalid_signature", self.registry.register, "bad", handler)
        self.registry.register("pos", pos)
        self.assertNotIn("bad", self.registry.snapshot())
        self.assertEqual(MetricRunner(self.registry.snapshot(), frozenset({"pos"})).run("pos", (0,), (0,)), 0.5)

    def test_registration_does_not_execute(self):
        calls = []
        def spy(a, b):
            calls.append(1)
            return 0.5
        self.registry.register("spy", spy)
        runner = MetricRunner(self.registry.snapshot(), frozenset({"spy"}))
        self.assertEqual(calls, [])
        self.assertEqual(runner.run("spy", (0,), (0,)), 0.5)
        self.assertEqual(calls, [1])

    def test_snapshots_and_independent_owners(self):
        first = self.registry.snapshot()
        second_registry = MetricRegistry()
        second_registry.register("accuracy", error_rate)
        self.registry.register("new", accuracy)
        self.assertNotIn("new", first)
        self.assertIn("new", self.registry.snapshot())
        self.assertIs(first["accuracy"], accuracy)
        self.assertIs(second_registry.snapshot()["accuracy"], error_rate)
        with self.assertRaises(TypeError):
            first["new"] = accuracy
        self.error(MetricError, "unknown_metric", self.runner.run, "new", (0,), (0,))
        new_runner = MetricRunner(self.registry.snapshot(), frozenset({"new"}))
        self.assertEqual(new_runner.run("new", (0,), (0,)), 1.0)

    def test_policy(self):
        self.error(RegistryError, "invalid_policy", MetricRunner, self.registry.snapshot(), {"accuracy"})
        self.error(RegistryError, "invalid_policy", MetricRunner, self.registry.snapshot(), frozenset({1}))
        self.error(RegistryError, "unknown_policy_metric", MetricRunner, self.registry.snapshot(), frozenset({"not_installed"}))
        denied = MetricRunner(self.registry.snapshot(), frozenset())
        self.error(MetricError, "metric_denied", denied.run, "accuracy", (0,), (0,))

    def test_invalid_container_and_length(self):
        for a, b, code in (
            ([0], (0,), "invalid_labels"), ((0,), [0], "invalid_labels"),
            ((), (), "invalid_length"), ((0,), (0, 1), "invalid_length"),
            ((0,)*257, (0,)*257, "invalid_length"),
        ):
            with self.subTest(code=code, length=len(a)):
                self.error(MetricError, code, self.runner.run, "accuracy", a, b)

    def test_label_types_and_bounds(self):
        class IntSubclass(int): pass
        for bad in (True, False, -1, 10, 1.0, "1", None, IntSubclass(1)):
            with self.subTest(bad=bad):
                self.error(MetricError, "invalid_label", self.runner.run, "accuracy", (bad,), (0,))
                self.error(MetricError, "invalid_label", self.runner.run, "accuracy", (0,), (bad,))

    def test_selected_once_and_zero_calls_on_rejection(self):
        calls = []
        def first(a, b):
            calls.append(("first", a, b))
            return 0.25
        def second(a, b):
            calls.append(("second", a, b))
            return 0.75
        registry = MetricRegistry()
        registry.register("first", first)
        registry.register("second", second)
        runner = MetricRunner(registry.snapshot(), frozenset({"first"}))
        for name, a, b, code in (
            ("missing", (0,), (0,), "unknown_metric"),
            ("second", (0,), (0,), "metric_denied"),
            ("first", (True,), (0,), "invalid_label"),
            ("first", (), (), "invalid_length"),
            ("FIRST", (0,), (0,), "invalid_name"),
        ):
            self.error(MetricError, code, runner.run, name, a, b)
            self.assertEqual(calls, [])
        self.assertEqual(runner.run("first", (0,), (1,)), 0.25)
        self.assertEqual(calls, [("first", (0,), (1,))])

    def test_wrong_results(self):
        class FloatSubclass(float): pass
        for bad in (1, True, "0.5", None, -0.1, 1.1, float("nan"), float("inf"), FloatSubclass(0.5)):
            with self.subTest(bad=bad):
                def broken(a, b): return bad
                registry = MetricRegistry()
                registry.register("broken", broken)
                runner = MetricRunner(registry.snapshot(), frozenset({"broken"}))
                self.error(MetricError, "invalid_result", runner.run, "broken", (0,), (0,))

    def test_handler_failure_no_retry(self):
        calls = []
        def broken(a, b):
            calls.append(1)
            raise RuntimeError("synthetic private detail")
        self.registry.register("broken", broken)
        runner = MetricRunner(self.registry.snapshot(), frozenset({"broken"}))
        self.error(MetricError, "handler_failed", runner.run, "broken", (0,), (0,))
        self.assertEqual(calls, [1])

    def test_base_exception_not_swallowed(self):
        def stop(a, b):
            raise KeyboardInterrupt
        self.registry.register("stop", stop)
        runner = MetricRunner(self.registry.snapshot(), frozenset({"stop"}))
        with self.assertRaises(KeyboardInterrupt):
            runner.run("stop", (0,), (0,))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run the example and tests:

```bash
python -W error metric_registry.py
python -W error -m unittest -v test_metric_registry
```

Expected example output is `accuracy: 0.75` and `error_rate: 0.25`. The supplied suite contains 16 test methods, with additional cases inside subtests. All should pass on the teaching baseline. Your actual output, interpreter and test count must be recorded, not inferred from this document. Passing the tests does not establish production deployment compatibility or absence of bugs.

### 11.5 Verify that the tests detect real defects

Keep the test file unchanged. In a disposable copy of the implementation, make one deliberate defect at a time: remove duplicate rejection; replace the copied snapshot with a live proxy; bypass the runtime result guard. Before running the tests, predict which assertions should fail. Run the original tests, record failures, restore the correct implementation and confirm a clean rerun. Do not delete tests, change expected values, mock away the boundary or report a successful mutation test simply because code stopped importing. This is a small targeted mutation experiment, not exhaustive mutation coverage. Do not commit intentionally defective code to the accepted implementation.

### 11.6 Extend and defend the implementation

Add a developer-reviewed `constant_baseline` test strategy returning `0.5` for every valid input, registered only in a separate test catalog. Demonstrate that it does not appear in the default catalog. Then implement a meaningful metric extension in E03. Explain why adding a metric through the root is easier to audit than adding a new metaclass. If a trusted class is needed, write an adapter function whose dependencies are constructed explicitly; do not register arbitrary classes directly under this lab's narrow function contract.

## 12. Independent programming exercises

Complete each without AI first. Requirements and expected behavior are supplied, not complete implementations. Use a new practice directory. Include a test file, evidence log and short design note for each. Respect the trusted-code and bounded-input restrictions throughout.

### E01 — Direct call versus explicit registry (foundation–intermediate)

A report currently calculates one fixed count of correct predictions. Implement a direct function and a version allowing the caller to select either `correct_count` or `incorrect_count` using a local mapping. This exercise has a separate integer result contract: equal, nonempty tuples of 1–32 exact integer labels in [0, 9], result exact integer 0–32. Do not import the lab's float result contract. Reject unknown names and invalid data before any handler call. Compare the code and explain which version is appropriate when only one metric is required.

Hint: keep one validator and pure functions. Store references, not computed results. Acceptance: fixtures `(0,1,2)` versus `(0,0,2)` yield 2 and 1; perfect and complete mismatch; empty input and bool rejected; use two spies to prove only the chosen handler runs. Submit the two variants, unchanged tests and a paragraph explaining why runtime selection is or is not required.

### E02 — Class/factory registry with explicit lifetime (intermediate)

Build a registry of two trusted validator factories, `small` and `large`. Both construct a fresh object satisfying an `accepts(value)` interface. Use a threshold of 3 and 10, inclusive minimum; exact integer input only, range 0–100. Reject unknown names and duplicate keys. Inject the factory mapping into a consumer instead of importing global state. Do not create types dynamically.

Hint: distinguish stored factory, constructed instance and method invocation; validate the public input before the call. Acceptance: 5 is accepted by small, not large; 3 and 10 are inclusive boundaries for the respective policies; True rejected; two factory invocations give different instances; mutating one instance's threshold in a controlled test does not alter the other; unknown key calls no factory. Submit construction trace, tests and explanation of per-request versus shared lifetime.

### E03 — Extend the metric runner without hidden registration (intermediate–advanced)

Implement `within_one` for an explicitly **ordinal** synthetic classification task: number of pairs for which absolute label difference is at most one, divided by sample count. Use the same bounded tuple and float contract as §11. Add it deliberately to a new composition root, not the default registry. This metric is inappropriate when label numbers are arbitrary category identifiers; document that domain assumption. Give the consumer a policy that permits only the new metric, and test an old metric's denial.

Hint: a difference of exactly one must count. Acceptance: `(0,2,4,6)` versus `(1,4,4,9)` gives 0.5; all equal gives 1.0; all differ by more than one gives 0.0; label 9 accepted; invalid lengths and labels fail before execution. Prove old runner snapshots remain unchanged and duplicates fail. Include a no-AI explanation of why a normal function suffices. Do not change the module project's data-transform schema.

### E04 — Equivalent behavior across registration mechanisms (advanced)

Implement a small operation registry for `inc` and `negate` with explicit registration and a subclass-hook variant. Both accept exact integers in [-10, 10] and return exact integers in [-11, 11]. Then implement a decorator variant; optionally a metaclass variant for comparison. Keep each registry local to a builder, use the same shared test contract and prove the hook runs at class definition, not instance construction. Record any difference in duplicate failure timing and cleanup. Do not rely on automatic discovery of all subclasses.

Hint: use one duplicate-check helper and the same ordinary handler implementations. Acceptance: `inc(10)` gives 11, `negate(-10)` gives 10, duplicate insertion preserves original, unknown names never invoke handlers, separate registry instances independent. Trace both successful and failed definitions; a failed definition must not lead to publication. Submit a decision matrix and a one-page ADR explaining what concrete requirement would justify the hook over the explicit variant.

### E05 — Refactor and review an overcomplicated metric architecture (advanced)

Design a migration from an imagined application with a global metaclass-populated registry, silent duplicate overwrites, import-order-sensitive discovery and an executor accepting arbitrary module names. Use only local, harmless fixtures. Do not implement the unsafe dynamic-import path; represent that legacy risk as a rejected configuration in tests. Preserve two documented metric names, formulas and valid inputs while explicitly changing unsafe behavior. Produce a new composition root, independent snapshot, explicit policy and stable failure codes. Define rollback as redeploying a previously reviewed known-good configuration and code, not re-enabling unsafe execution.

Hint: establish characterization fixtures first, separate intentional behavior changes from refactoring, and name the owner of each registry. Acceptance: identical documented outputs for valid data, no arbitrary import path accepted, duplicate fails, unknown/denied/malformed input invokes no handler, failed startup does not publish a partial registry, unchanged test detects a deliberate duplicate or boundary defect. Submit the design diff, evidence log, risk analysis and ADR. Defend the design without AI, including why hot reload and metaclass policies are unnecessary under these requirements.

## 13. Systematic debugging and code review

| Symptom | Likely cause | Controlled investigation | Fix or decision |
|---|---|---|---|
| Known name missing | Registry not assembled, wrong instance or old snapshot | Inspect root call sequence and sorted approved keys in local synthetic run | Build before injection; intentionally publish new version |
| Duplicate error at import | Repeated definition or multiple providers | Reproduce in fresh process; trace registration owner | Explicit catalog, reject conflict; no silent overwrite |
| Correct name selects wrong function | Accidental replacement or wrong adapter | Assert handler identity in isolated test, verify fixture output | Restore mapping and preserve public name semantics |
| Signature check passes but call fails | Misleading wrapper, incompatible function behavior | Inspect trusted callable and reproduce call with valid bounded inputs | Correct adapter and add behavioral tests |
| Proxy changes unexpectedly | Live view instead of copy | Retain snapshot, add builder entry, compare membership | Copy then wrap; verify lifetime |
| Test passes alone, fails in suite | Global mutable registry or retained handler state | Run two independent builders in one process; reverse test order | Inject local dependencies; remove global mutations |
| Unknown metric runs fallback | Implicit default/attribute lookup or broad error handling | Spy test for zero calls | Reject unknown explicitly |
| Valid result type but wrong score | Formula defect or unsuitable metric | Independent hand-calculated fixtures, compare data contract | Correct formula or revise documented metric |
| Permission denied unexpectedly | Policy version/catalog mismatch | Inspect trusted policy and installed names, not request-supplied grants | Rebuild validated policy snapshot |

Do not diagnose missing registration by scanning all installed modules or trying arbitrary imports. Start with the root, ownership, known identifiers and actual snapshot. Do not suppress unexpected exceptions to make startup succeed. Inspect only trusted, synthetic objects in local labs. For production diagnostics, avoid printing registry values, closure contents, model data, credentials or raw exception contexts. Log stable error codes, correlation identifiers and approved version metadata according to the application's data policy. Separate internal traces from user-visible errors.

Code review sequence: first verify the requirements, then the registration path, then the request path. Locate every write to the registry. Check whether a handler can be registered twice, whether a failed registration changes state, whether the snapshot retains a reference to a mutable backing dictionary, and whether a hidden import or subclass hook mutates it. Verify that only the correct trusted function can be called once after validation and permission. Review both the original and any AI-generated tests for assertion quality and missing edge cases. Check that no new package, shell command, dynamic import, `eval` or `exec` entered the implementation merely to save a few lines.

## 14. Performance, memory and engineering trade-offs

### 14.1 Cost model

Let `k` be registry size and `n` the number of labels. With ordinary small string keys and typical hash-table behavior, dictionary membership and lookup have expected constant time with respect to `k`, not a universal worst-case guarantee. Name validation is bounded by 32 characters. Registration additionally inspects the callable signature; cost depends on callable metadata and parameter count, so keep it off the request path. Snapshot construction copies `k` references: O(k) time and additional mapping storage. A live proxy does not copy membership; the underlying mapping still exists. Copies retain references to handler objects and any state those objects keep alive. Do not confuse number of entries with total object-graph size or process memory.

The runner validates at most `2n` labels, then one metric scans `n` pairs. Both are linear in `n` (O(n)); additional per-call algorithmic storage is O(1) for these pure handlers and existing tuples, apart from bounded interpreter/exception overhead. Input tuple storage is O(n). A metric building a confusion matrix has a different cost model. `MAX_SAMPLES` and `MAX_METRICS` are application limits, not Python runtime guarantees. The lab does not bound arbitrary trusted handler CPU time, recursion, memory, native operations or side effects. These require appropriate code review, monitoring and, where needed, process-level resource controls. Do not run adversarial code to test the boundary.

**D10 — Bounded microbenchmark; save as `benchmark_metric_registry.py` beside the lab.** Compare direct metric invocation and validated registry dispatch over the same fixed input, not different algorithms. Also measure snapshot construction separately. No universal speed claim is made.

```python
from statistics import median
from timeit import repeat
from metric_registry import accuracy, build_default_registry, MetricRunner

registry = build_default_registry()
runner = MetricRunner(registry.snapshot(), frozenset({"accuracy"}))
a, b = (0, 1, 2, 1), (0, 0, 2, 1)
assert accuracy(a, b) == runner.run("accuracy", a, b) == 0.75
jobs = {
    "direct": lambda: accuracy(a, b),
    "validated_dispatch": lambda: runner.run("accuracy", a, b),
    "snapshot": registry.snapshot,
}
for name, job in jobs.items():
    samples = repeat(job, repeat=5, number=2000)
    print(name, "seconds for 2000 calls:", samples, "median:", median(samples))
```

The direct call assumes validated inputs, whereas dispatch performs validation and authorization. The difference measures more than dictionary overhead and cannot be attributed to metaprogramming. Snapshot timing measures a separate startup action. `timeit` controls some conditions but timing still depends on runtime, build, hardware, caches, system load and instrumentation; by default it disables garbage collection during timing. Record all samples and workload. Report results as local observations, not production throughput or a cross-version comparison. Measure actual service workloads before optimizing; a metric's data movement or model inference may dominate all registry costs. A few extra microseconds in a control-plane action might be worth a clearer contract, but that judgment requires actual system requirements.

### 14.2 Decision matrix

| Requirement | Smallest candidate | What would justify more complexity? |
|---|---|---|
| One fixed operation | Direct function | Runtime selection requirement |
| Multiple approved names | Explicit dict or builder | Need uniform validation, lifecycle or extension interface |
| Parameter-dependent object construction | Factory plus explicit map | Genuine type-level behavior not expressible as instance configuration |
| Declarative framework metadata | Decorator or ordinary metadata record | Established framework contract and defined discovery |
| Uniform subclass policy | `__init_subclass__` | Policy specifically tied to subclass creation |
| Class namespace or construction policy | Metaclass | Demonstrated requirement not served by simpler hooks |
| External plugin providers | Explicit approved discovery/load/registration pipeline | Verified distribution trust, versioning, isolation and lifecycle requirements |
| Live registry updates | Explicit coordinated publication | Real availability requirement; concurrency, consistency and rollback design |

Avoid both extremes: an unnecessarily elaborate metaclass and an inflexible direct call that forces a large conditional chain duplicated across components. Complexity should pay for a requirement. The explicit registry itself can be overengineered: if a constant two-entry dictionary is sufficient, do not build a generic plugin framework with lifecycle events, decorators, inheritance and an external DSL. In the lab, the builder is justified by duplicate rejection, independent ownership and signature validation. Review this decision whenever requirements change.

## 15. Compatibility, trust boundaries and production readiness

The teaching baseline is CPython 3.13. The design uses public Python semantics rather than private dictionary structures or CPython-specific optimizations. `MappingProxyType` is available from Python 3.3, `__init_subclass__` from 3.6, standard collection generics from 3.9, and `zip(strict=True)` from 3.10. The lab uses `inspect.signature(..., eval_str=False)` (the `eval_str` argument was added in 3.10). These are individual feature availability facts, not a claim of full application support on older releases. Use the version-policy and actual test-matrix approach from Module 24. No optional interpreter build, native extension, external dependency, package release or latest-version claim is required. Test the actual deployment interpreter and OS; a successful local run does not establish other implementations' compatibility. Free-threaded execution does not remove the need for explicit concurrency policies.

Trust-boundary checklist:

- Treat request names and payloads as data. Never use them as import paths, arbitrary attribute names, source text, callable values or registry writes.
- Resolve permissions from trusted authenticated application context; registry membership alone is not authorization. This example's policy is fixed at runner construction. It does not model live revocation; a production design must specify policy freshness and enforcement at the appropriate boundary.
- Review dependency provenance and plugin code before loading. Entry points can aid discovery but cannot certify code. A trusted handler may still contain defects or malicious behavior if the trust assumption is wrong.
- Limit input size before decoding at an external boundary, then validate normalized values again. Exact tuples and bounded labels here avoid consuming arbitrary iterables. This does not bound the cost already spent constructing incoming objects or decoding upstream data.
- Publish only validated registry snapshots. Do not give request code direct access to the mutable builder. Python object encapsulation is a programming discipline, not an isolation barrier against arbitrary code within the same process.
- Validate result contracts, handle failure without unintended retries and record sanitized diagnostics. Never expose full exception objects, environment, registry internals or real model data in a public error response.
- If execution involves untrusted plugins, side effects, expensive models or network calls, obtain a separate security and resource-management design. A Python registry, restricted globals or an AST allowlist is not a sandbox. No such execution is required for this lesson.

Production readiness is more than local correctness: define startup failure policy, auditability, versioned catalog and metric definitions, dependency pinning, test matrix, observability, authorization and incident rollback. These are requirements to evaluate, not claims that this educational lab implements enterprise controls.

## 16. Real-world engineering applications

| Area | Example application | Appropriate explicit boundary |
|---|---|---|
| Software/backend engineering | Route approved commands to handlers | Composition root and stable request schema; permissions separate |
| Data engineering | Select a known transformation or data-quality rule | Versioned identifiers, bounded configuration, explicit pipeline dependencies |
| ML engineering | Select accuracy, loss or validation metric | Domain-appropriate metric interface, independent mathematical fixtures, dataset provenance |
| MLOps | Choose an approved evaluation or monitoring policy | Versioned catalog, compatibility matrix, audit trail and release control |
| Generative AI | Select approved evaluators or structured output validators | Validated structured requests, evaluator contract, sensitive data handling |
| Agentic AI | Choose an authorized tool operation from a trusted catalog | Tool schemas, per-call permissions, output validation, human approval where needed |
| DevOps/platform engineering | Choose diagnostic or deployment adapters | Explicit allowlist, authorization, controlled execution and rollback |
| AI infrastructure | Select an approved inference backend or scheduling strategy | Factory for dependency initialization, resource contract and lifecycle management |

For example, an agent-generated tool name is not authority to load a package or run a shell command. The system must resolve the name through an approved catalog and enforce the caller's permissions, data policy, limits and any side-effect approval requirements. The local runner models only the small operation-selection boundary, not a full agent or permission system. Likewise, an evaluation registry should not treat accuracy as suitable for every model; the metric's mathematical and domain contract must be selected deliberately. These are architectural applications of the lesson, not claims about particular third-party framework implementations.

## 17. Independent knowledge assessment

Answer without notes or AI. Predict code behavior before running it. Score one point for a correct explanation including the stated distinction. Open the answer guide only after attempting all questions.

1. What is a registry? How does explicit registration differ from hard-coding all call sites?
2. What is a composition root, and how does dependency injection improve testing?
3. Why does a registry not automatically make arbitrary callables safe?
4. Compare direct function, class and factory registries. When is each appropriate?
5. Explain the difference between a live mapping proxy and an independent snapshot.
6. Why does copying a dictionary not freeze the state of a callable stored in it?
7. When does a registration decorator execute? Compare that with a subclass hook and metaclass.
8. If a class definition fails after a hook registers its handler, is registry mutation guaranteed to roll back?
9. Does importing a module twice normally re-run its registration statements? Does a subclass registry discover every installed plugin?
10. What does `inspect.signature(fn).bind(a, b)` verify, and what does it not verify?
11. Why reject duplicates rather than silently replace a handler? When might another policy be valid?
12. Why should a user-provided operation identifier never be used directly as an import path?
13. Why check permissions separately from catalog membership? What does the fixed policy in the lab not implement?
14. For expected `(0,1,1,2)` and predicted `(0,0,1,0)`, calculate accuracy and error rate.
15. Why should an invalid result not automatically trigger a retry? Can the exception translation undo side effects?
16. What are the expected lookup, snapshot and metric-processing costs in terms of `k` and `n`? Qualify the assumptions.
17. Why can the benchmark not establish that a metaclass registry is slower in production?
18. Give an ADR decision for a system with two approved metrics and no automatic discovery requirement. What concrete change would justify reconsidering it?

### Answer guide (after attempting the questions)

1. A mapping of identifiers to implementations. Registration is centralized and deliberate, but runtime name selection can remain configurable; no duplicate hard-coded conditional logic across consumers is required.
2. The application assembly boundary. Dependencies are provided to a consumer, allowing a local test registry without mutating global state.
3. It selects known references; their code can still be wrong, stateful, expensive or unsafe. Trust and execution policy are separate.
4. Functions for ordinary stateless operations; classes when type/instance construction is genuinely needed; factories to standardize construction and inject dependencies. The operation interface must remain explicit.
5. A proxy around the original dictionary reflects later mutations. A proxy around a copy preserves membership against later builder changes.
6. Copying is shallow. The references still point to the same function or object, whose internal state or captured dependencies may change.
7. At decorator application, at subclass creation and at metaclass-mediated class construction, respectively. None means ordinary instance execution; top-level definitions can trigger these during imports.
8. No. The hook may have already executed, and arbitrary side effects are not transactional. Discard a failed unpublished builder and control external effects separately.
9. A normal cached import usually does not re-execute. Registration depends on definitions/load policy; installed candidates require separate discovery.
10. Compatibility of the arguments with the advertised signature, not type correctness, runtime behavior, resource usage or safety.
11. A conflict can change meaning according to load order; fail explicitly to preserve prior mapping. Deliberate idempotence or controlled versioned replacement can work if specified and tested.
12. Imports may execute code; external names should select pre-approved references rather than expand the executable surface.
13. Installed code may not be permitted for this caller. The lab uses a trusted policy snapshot, not authentication, per-request policy refresh or live revocation.
14. Two of four correct: both scores are 0.5.
15. The selected handler could already have side effects, and the error may be deterministic. Translation is not rollback; retries require an explicit idempotency and error policy.
16. Typical dictionary lookup expected O(1) under normal hashing and bounded keys; snapshot O(k) time and mapping storage; validation and these metrics O(n) time with O(1) extra algorithmic storage, excluding the existing tuples and retained objects.
17. The benchmark compares different validation boundaries, not registration mechanisms, and uses a local synthetic workload. Actual system measurements are needed.
18. Use explicit registration, independent snapshot, injected executor and negative tests. Reconsider if a genuine framework class-construction invariant, vetted independent discovery or other documented variability emerges; choose the smallest mechanism meeting it.

## 18. Mastery verification, evidence and curriculum handoff

### 18.1 Evidence and AI-assisted coding verification

Record the exact interpreter patch, implementation, OS, architecture, commands, source revision, input fixtures, actual outputs, test totals, failures, corrections, benchmark samples and unresolved compatibility rows. Include an ADR comparing at least the four mechanisms, a test-plan/edge-case record, review notes and your independently implemented extension. Use the approved shared templates when available; do not fabricate approval or completion evidence. Avoid storing real credentials, model data, raw environment dumps or sensitive traces. Record which examples are synthetic and which tests were actually run.

Before using AI, complete the exercises, write independent test oracles and predict negative outcomes. Afterward, use AI as a reviewer if useful. Verify every suggested change, including claims about automatically discovered plugins, atomic dictionary updates, deep immutability and static typing. Reject suggestions to replace the registry with arbitrary imports or unrestricted dynamic execution. Run the original tests and a separately devised holdout case, check that assertions were not removed or weakened, and detect a deliberate defect without altering tests. Verify suggested dependencies and licenses; this lab needs none. Reproduce one failure and repair it without assistance, then explain each changed line and the reason it preserves the contract. AI-generated logs, guessed outputs and claimed test runs are not evidence.

### 18.2 Proposed lesson mastery gate

- [ ] Explain why explicit registration still permits runtime variability and where ownership lives.
- [ ] Independently implement a registry with duplicate rejection, stable lookup, typed interface and independent snapshot.
- [ ] Explain shallow immutability, import-time behavior, cooperative subclass hooks, metaclass costs and class/factory lifetime.
- [ ] Execute D06 and defend a fair comparison with identical behavioral requirements.
- [ ] Reproduce the guided lab, all tests and at least one detected controlled defect, then restore and rerun the correct implementation.
- [ ] Show a negative test proving an invalid or unauthorized request calls no handler; explain why selected-handler trust remains necessary.
- [ ] Complete E01–E05 independently or remediate failures, including a meaningful metric extension and an ADR.
- [ ] Score at least 15/18 on the assessment, correct all mistakes, and independently answer security-critical questions 3, 5–6, 8–13, 15 and 18. A high aggregate score does not override an unresolved safety or correctness requirement.
- [ ] Document actual environment and limitations; do not claim compatibility, mastery or formal freeze from reference execution alone.

These are proposed lesson-specific mastery thresholds; approved shared and module completion standards take precedence. If you cannot explain registration timing or independent snapshot behavior, revisit 26.03–07 and §§5–8. If you cannot explain why an allowlist is not a sandbox, return to 26.09–10 before proceeding.

### 18.3 Handoff to the module project

You have reached the last numbered topic in Module 26. The next scheduled file is `../Projects/01-explicit-registry-and-declarative-api-lab.md` relative to the SC04 directory. The module project integrates the original single-operation contract from the roadmap: bounded UTF-8 JSON, explicit registry, approved `double` and `square` functions, typed job and result validation, independent snapshots, comparative registration alternatives, negative tests and a documented decision against unnecessary metaprogramming. The metric runner and Lesson 26.10's sequence DSL are separate exercises. Carry forward their validation, test and architecture principles, not their different schemas. The module README, practice questions and completion gate remain scheduled supporting documentation; completing this lesson does not complete those files or demonstrate learner mastery. Continue only after the relevant learning and governance requirements are satisfied.
