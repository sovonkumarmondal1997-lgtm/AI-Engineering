# Plugin and Registry Patterns

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC02-Design-Patterns-Plugins-and-Registries/`  
**Lesson:** `09-plugin-and-registry-patterns.md`  
**Curriculum positions:** Category 29/77 · Module 10/23 · Requested module 10/21  
**Instructional baseline:** Python 3.13, standard library only

## 1. Purpose, prerequisites and learning progression

A small program can choose between two operations with an `if` statement. A reusable program that is expected to gain operations over time needs a more deliberate answer to three questions: who supplies a new implementation, how does the program identify it, and what guarantees must it satisfy? A plugin architecture answers these questions by establishing an extension contract. A registry is one simple mechanism for finding known implementations of that contract.

Imagine an internal data processing tool. The initial version counts records and adds numerical values. A new team wants to count values above a threshold; another wants the maximum value. If every extension requires changing the central execution function, each team risks breaking unrelated operations. Instead, let trusted developers supply tasks and let the application owner explicitly register them. The host still controls selection, input validation, execution, and lifecycle. Extensibility does not mean that users can run arbitrary Python code.

After this lesson you should be able to:

- Design an explicit, narrow plugin contract and a registry whose ownership is clear.
- Register and resolve trusted callables or factories, reject invalid, duplicate or incompatible entries, and list available tasks without constructing them.
- Separate configuration, selection, initialization, execution, output validation and cleanup.
- Extend a working host without editing its dispatch function, while preserving old task behavior and rejecting malformed requests.
- Test successful execution, unknown names, invalid configuration, incompatible versions, bad output and failures, including cleanup.
- Explain why typing, registration, allowlists and virtual environments are not security isolation.
- Decide when a direct call, conditional or simple dictionary is sufficient and when a plugin architecture earns its cost.

### Prerequisite diagnostic

| Knowledge | Check yourself | Remediation |
|---|---|---|
| C01 Module 04, first-class functions | Difference between `len` and `len((1, 2))`? | 04.08, 04.13–15 |
| C03 Modules 10–12 | Explain composition, frozen dataclasses, Callable, Protocol and context managers | 10.05, 10.08–09, 11.06–10, 12.06–07 |
| C02 Module 06 | Trace an exception through `with` or `try/finally` | 06.03–07 |
| Module 08 and Module 09 | Run `python -m` and a test suite; explain failure output | Module 08, C05 Module 09 |
| SC01 16.01–04 and 16.15 | Identify direction of imports; inject a dependency instead of using a global | SC01 lessons |
| SC02 16.05–08 | Distinguish factory, adapter, strategy and command; implement each with a function where suitable | [05](05-pythonic-design-patterns-overview.md), [06](06-creational-patterns-factory-builder-and-singleton-alternatives.md), [07](07-structural-patterns-adapter-facade-and-proxy.md), [08](08-behavioural-patterns-strategy-observer-and-command.md) |

Quick answers: passing `len` passes a callable, calling it produces a value; a type annotation does not validate inputs at runtime; `with` can arrange cleanup but does not guarantee rollback. Explain each before continuing. Prerequisite mastery is not established by reading previous files alone.

Study in a new scratch directory with a trusted Python 3.13 interpreter, terminal and editor. Allow roughly 4–6 hours for the lesson plus independent practice (an estimate, not a gate). Run `python --version` and `python -c "import sys; print(sys.executable)"` to check your environment. On Windows, use `py -3.13` if that is how your installed interpreter is selected, consistently replacing `python` in examples. No packages, credentials, paid APIs, real datasets, network services or external changes are needed. Use only reviewed local code. Proceed from theory to prediction, execution, fault testing, independent design and review. This is single-process sequential Python; installed package discovery, public API policy, advanced security isolation, concurrency and agent orchestration have later curriculum owners.

## 2. Extensible software architecture from first principles

An **extension point** is an intentional place where new behavior can be added. The **host** defines the surrounding workflow. A **plugin** is an implementation supplied through the extension point, often by a different module or team. An **interface** specifies how it is called; a **contract** also specifies the meaning of its arguments, results, allowed effects, failures and lifetime. A **registry** maps identifiers to registered objects or descriptors. A **descriptor** is metadata about an implementation, such as name, interface revision, human-readable description and a factory reference. A **factory** creates or obtains an object; registration stores a reference, not necessarily an object instance.

A plugin does not have to be a separate installable package, a class or a dynamically imported module. A local Python function can be a plugin when it participates in an established extension contract. Conversely, a dictionary of built-ins is not automatically a full plugin ecosystem. A registry can hold command handlers, codecs, factories or feature transformations without supporting external extensions at all.

Consider the following alternatives as change requirements grow:

```text
A. Direct: caller -> count(values)
B. Conditional: caller -> dispatch(name) -> count / total
C. Dictionary: caller -> dispatch -> registry[name] -> function
D. Explicit plugin host:
   reviewed composition -> register(name, metadata, factory)
   request -> validate -> resolve -> configure/open -> execute -> validate -> close
```

A direct call is clearest when there is no runtime selection. A short conditional works when a closed set of cases is stable. A dictionary eliminates a repetitive selection branch when each case has compatible calling semantics. A more structured host is justified by additional requirements: distinct configuration, duplicate detection, version checks, catalog display, independent contract tests or resource ownership.

### 2.1 Design principles at work

Open–Closed Principle: the execution mechanism should remain unchanged when an already-supported kind of task is added. It does not mean that no files ever change; composition must change to allow a new implementation. Single responsibility: selecting a task differs from implementing its calculation. Dependency inversion: the host knows a task contract instead of importing every concrete algorithm. Liskov-style substitutability: each registered implementation must satisfy the common guarantees, but different named operations may deliberately have different mathematical meanings. KISS and YAGNI: do not invent a plugin loader, event bus, inheritance hierarchy or configuration DSL for a two-function script.

Change isolation is a design goal, not an absolute property. When a new task requires streaming rather than finite tuples, or returns structured records instead of an integer, the current interface is insufficient. You may need a separate extension point, a compatibility adapter or a reviewed contract revision. Do not disguise a breaking change by registering incompatible code under an existing name.

## 3. Registry patterns and a minimal runnable example

Python dictionaries are natural registries because a name can map to a function reference. Assignment binds the reference; it does not call the function. Lookup obtains the reference and calling it transfers control to the implementation. An ordinary dictionary assignment replaces an existing value for the same key, which is why a registry requiring unique names must explicitly reject duplicates.

Create `intro.py` in your scratch directory. Predict the output before running it.

```python
from collections.abc import Callable


def dispatch(tasks: dict[str, Callable[[tuple[int, ...]], int]],
             name: str, values: tuple[int, ...]) -> int:
    if name not in tasks:
        raise ValueError("unknown task")
    return tasks[name](values)


if __name__ == "__main__":
    tasks = {"count": len, "sum": sum}
    print(dispatch(tasks, "count", (2, 3, 5)))
    tasks["max"] = max  # demo only: max requires nonempty input
    print(dispatch(tasks, "max", (2, 3, 5)))
    try:
        dispatch(tasks, "missing", (2,))
    except ValueError as exc:
        print(exc)
```

Run `python intro.py`. Expected output:

```text
3
5
unknown task
```

The initial mapping already contains `count` and `sum`. The first call returns the number of input elements, not their sum. The addition of `max` changes the registry, not `dispatch`. An unknown name produces an explicit failure. The small example deliberately has weaker guarantees than the host later in this lesson: input is trusted, `max` rejects empty sequences, direct writes can replace names, no output type/range is enforced, and there is no version or lifecycle policy. If the intended common contract accepts empty tuples, adding raw `max` is a defect despite the successful demonstration. Fix it independently with an explicitly documented empty-input policy such as zero for a nonnegative score domain.

### 3.1 Registry ownership, lookup and selection

| Mechanism | Meaning | Appropriate owner |
|---|---|---|
| Registration | Put an approved name and implementation in the catalog | Composition root / trusted extension author with host approval |
| Lookup | Resolve a name to a descriptor without running the task | Registry |
| Selection | Decide which known name to request | Caller or application policy |
| Execution | Invoke the resolved implementation against validated data | Host runner |
| Discovery | Find or enumerate available implementations or metadata | Explicit catalog here; installed metadata later |
| Authorization | Decide whether a specific caller may perform an operation | Trusted enforcement boundary, not the registry alone |

An explicit allowlist is a selection mechanism: user input can name only existing entries. It is not an authorization system if every user can select every name. For example, a future registry could include both a report reader and a billing action. Both might be trusted, but that does not mean every caller is authorized to perform both. This lesson has no privileged operations or real users.

Avoid module-level mutable registries by default. A module global can be convenient for an intentionally shared application catalog, but registration order, import-time effects and test pollution become harder to reason about. A registry instance can be built explicitly for each application or test. Store factories if construction is expensive, configurable, or needs a fresh scope. Store objects if they are intentionally shared and their lifetime and state are explicit. Store plain callables when no extra lifecycle is needed.

### 3.2 Names, collisions and discovery

Choose stable identifiers separate from Python import paths. Our host uses lowercase ASCII names starting with a letter, followed by at most 31 lowercase letters, digits or underscores. Reject rather than normalize invalid input; otherwise names such as `COUNT`, `count ` and `count` could collide after normalization. Exact naming rules are a local policy, not a standard for all Python plugins. For different teams, a carefully designed namespace may help, but avoid treating a user-supplied dotted path as something to import.

A registry should specify whether duplicate names are errors, replacement is permitted, or different versions can coexist. Silent replacement is risky: it can change a known task's behavior depending on assembly order. In the guided host, duplicates are rejected before mutation, unknown names fail rather than falling back, and a sealed registry rejects new registrations. A catalog returns only names, versions and descriptions; callers do not get a mutable reference to its internal mapping. Sealing is an application-level convention, not tamper-proof memory protection.

Discovery means making available extensions findable. The simplest discovery is an explicit, deterministic catalog of already registered entries. Listing it should not instantiate plugins or run operations. Later, installed distribution metadata can describe entry points, and a host may discover that metadata before deciding what to load. Discovery of metadata does not itself validate behavior or establish trust. Loading an entry point can import Python code and execute import-time effects. Package entry-point specification, `importlib.metadata`, group selection, loading and installed distribution compatibility are owned by Module 22; we do not implement them here. Dynamic decorators, subclass hooks and metaclasses belong to later language/runtime lessons.

## 4. Plugin interfaces, configuration and contracts

A contract is more than `Callable`. A callable taking a tuple and returning an integer could return a negative number, mutate captured state, ignore the input, raise a misleading exception or access an external file. Static annotations communicate intended types and support tools, but Python does not enforce them automatically. `callable(obj)` indicates that invocation may be possible; it does not establish that arguments are accepted, that a return is valid, or that behavior is safe. A structural Protocol may describe a richer object interface when you need multiple methods; a runtime-checkable protocol checks attribute presence, not full behavioral semantics. Prefer the simplest interface that expresses the need.

### 4.1 The version 1 task contract used in this lesson

| Contract item | Guarantee / constraint |
|---|---|
| Identifier | Valid ASCII task name as in §3.2; exact match |
| Request | Frozen data object containing name, tuple of 0–1000 exact integers (0–1000 each), optional integer option (0–1000) or `None` |
| Task | Synchronous callable taking the tuple and returning an exact integer in [0, 1,000,000] |
| Per-task option | `count` and `sum` reject any option; `threshold` requires an integer threshold |
| Empty input | Every built-in task returns zero |
| Semantics | Count counts elements; sum adds; threshold counts elements greater than or equal to its option |
| Factory | Receives option; returns a fresh synchronous context manager yielding a callable; validates plugin-specific configuration before execution |
| Effects | Built-in tasks do not perform I/O; trusted extensions must document effects and cleanup, must not suppress task errors |
| Failure | Invalid request/spec/options/version or duplicate: ValueError (or TypeError for wrong object shape); unknown name: LookupError; sealed registration: RuntimeError; plugin errors propagate; invalid result: TypeError |
| Compatibility | Host accepts exactly interface revision 1; no automatic negotiation or migration |

This is a common envelope for tasks with different results, not a guarantee that two different algorithms compute the same answer. `sum` can return one million at the maximum input; `count` cannot exceed 1000. The host checks the broad envelope, while tests specific to each plugin check its stricter mathematical guarantee. Returning an incorrect in-range integer remains a bug. This distinction is especially important in ML: a model adapter returning a valid-looking score is not necessarily a correct model adapter.

Why exact integers? Python's `bool` is a subclass of `int`, so `isinstance(True, int)` succeeds. Here booleans are not valid measurements and `True` is not an acceptable task result. The explicit `type(x) is int` check is a deliberate boundary policy, not a recommendation to avoid polymorphism generally. A frozen dataclass discourages normal attribute reassignment; since this request uses only tuples, integers, strings and None, it avoids ordinary mutable nested input. It is not a security boundary against hostile Python code. Frozen descriptors still hold references to callables whose internal state may be mutable.

### 4.2 Configuration and compatibility

Separate common input validation (host) from plugin-specific configuration (factory). The host should not grow branches such as `if name == 'threshold'` every time a plugin is added. A single optional integer suffices here. In a real system, different plugins might accept separate typed config records or validated schemas. Configuration should remain data: use known fields and allowed values; do not interpret strings as executable code, constructors or arbitrary imports. Validate raw structured input before creating domain objects; the lesson intentionally has no untrusted JSON parser or CLI ingestion path. A tuple of already materialized values is not a defense against resource exhaustion during earlier parsing.

The registry's interface revision is an integer describing the host contract. It is not the distribution version, Python version or Semantic Versioning policy. A plugin claiming version 1 is not automatically compatible; it still needs contract tests and review. Keep stable names, options, output/error semantics and lifecycle behavior documented. A version mismatch is rejected rather than guessed. Supporting several revisions later requires explicit adapters, contract suites and migration plans (16.10–12, 16.16 and Module 22).

## 5. Lifecycle, errors and controlled execution

```text
startup (trusted): build registry -> register descriptors -> seal
per request: construct Request -> resolve known descriptor
             -> construct manager -> enter (validate/acquire)
             -> invoke yielded callable -> validate result
             -> exit (cleanup) -> return result
on failure: stop; release acquired resources where possible; propagate error
```

The context manager approach is appropriate when a task may acquire resources per run. A factory can return an independent context manager each time; it can also capture an intentionally shared collaborator without owning that collaborator. The owner who acquires resources should ensure release according to its agreement. The host calls `with`, so if entry succeeds, Python invokes the exit method on leaving the body, including exceptions. If entry fails, exit is not called for that manager; partially acquired resources must be cleaned within the acquisition code. A cleanup failure can replace the active exception (the prior exception can remain in context). Abrupt process termination may prevent cleanup. Do not promise guaranteed release after any imaginable failure.

A generator decorated with `@contextmanager` can perform setup before `yield` and cleanup in `finally` afterward. The generator should yield once and re-raise exceptions it does not intentionally handle. If it catches a task exception and returns normally, it can suppress that exception. This host uses a `None` sentinel and rejects completion without a validated integer result; that detects ordinary suppression of a task-body failure, but cannot recover the original swallowed exception or prevent malicious code from tampering with host state. A zero result is valid and must not be confused with failure. If cleanup raises after a valid result, the call still fails. No automatic retry or rollback is provided. If effects were already committed, the failure may be partial and retry could repeat them.

| Failure phase | Example | Host behavior |
|---|---|---|
| Request | Invalid task name or oversized tuple | Reject before lookup |
| Registration | Duplicate name or unsupported revision | Reject without replacing original |
| Lookup | Well-formed unknown identifier | Fail without calling any factory |
| Factory/enter | Required option missing or acquisition fails | Propagate; plugin owns partial setup cleanup |
| Execution | Wrong signature or plugin raises | Propagate after exit if entered |
| Result validation | String, boolean, negative or oversized value | Reject inside scope; cleanup runs |
| Exit | Cleanup raises or swallows body error | Raise cleanup failure or detect missing valid result |

The runner deliberately does not catch `Exception` and return zero. Such a fallback would turn failures into plausible successful output. A UI layer may translate failures into appropriate messages or exit codes after distinguishing validation from operational problems. Do not expose raw exception text containing secrets in a production UI or unrestricted logs. The local synthetic demonstration prints only a fixed lookup error. Library-level error hierarchy and public exceptions are studied in 16.12.

## 6. Design relationships and trust boundaries

A strategy selects an algorithm. A command represents an operation to invoke. A factory selects or creates a product. An adapter reconciles incompatible interfaces. A registry stores identifiers and references, and a plugin architecture defines how extensions participate. These concepts can coexist: a plugin may supply a strategy, a factory may construct it, and a command may request its execution. None is inherently required by the others. If a fixed pair of strategies is passed as callables, a separate plugin descriptor class may add needless overhead.

### 6.1 What an in-process registry cannot protect

All trusted task code runs with the host process's privileges. It can read accessible memory and files, access environment variables, mutate global objects, start other operations or consume CPU and memory. A callable check, static type check, frozen dataclass, allowlist, package signature or `with` block does not sandbox it. Even a correctly signed artifact may contain unsafe behavior. A Python virtual environment primarily separates installed dependencies; it does not enforce operating-system permissions. Do not test by running arbitrary plugins from the internet, import paths supplied by requests, `eval`, `exec` or shell commands. Use reviewed local implementations and harmless synthetic faults only.

For a real extension ecosystem, treat artifact review, provenance, dependency verification, resource budgets, isolation and least-privilege execution as separate controls. If code is untrusted, a purpose-built execution boundary with constrained privileges, resource limits and explicitly mediated I/O is needed. Merely starting another process or running a container is not proof that these controls exist. Design those controls in the later security, infrastructure and deployment disciplines. In agent systems, a tool registry similarly provides names and contracts, not permission to execute tools; policy must independently enforce caller identity, argument constraints, approvals, data access, cost and effect limits. Do not feed arbitrary tool-generated instructions back as trusted configuration.

## 7. Guided practical coding — explicit local task registry

### 7.1 Requirements and architecture

Implement a runner for three trusted local numerical tasks. A caller can list tasks, request one with validated data, receive an integer result or an explicit exception. A developer can add a new compatible task by registering it before sealing. There must be no concrete task branches in `run_task`, no import-time execution and no arbitrary dynamic imports. Use standard library only. Input sizes are bounded as defined above; the host is intentionally sequential and is not production-hardened.

Create the following **scratch** project structure, not a new curriculum folder. `task_demo` is a regular import package, not a built or installed distribution.

```text
scratch/
├── intro.py
├── task_demo/
│   ├── __init__.py
│   ├── contracts.py
│   ├── registry.py
│   ├── plugins.py
│   ├── runner.py
│   └── demo.py
└── test_tasks.py
```

Source dependencies (arrow means imports/knows):

```text
demo -> contracts, plugins, registry, runner
runner -> contracts, registry
registry -> contracts
plugins -> contracts
contracts -> standard library
```

Runtime: `demo` assembles the catalog, calls `run_task`, which resolves a descriptor and invokes the selected factory and task. Even though the runner calls a concrete implementation at runtime, it never imports the concrete `plugins` module. It depends on the registry abstraction and contract. The contract module does not import concrete implementations. This is a modest local boundary, not a requirement to use five files for all programs.

### 7.2 Shared contracts and validated metadata

Copy each complete block into its named file. First create the package marker and contract definitions.

**`task_demo/__init__.py`**

```python
"""Local teaching package; importing it does not register or run tasks."""
```

**`task_demo/contracts.py`**

```python
from collections.abc import Callable
from contextlib import AbstractContextManager
from dataclasses import dataclass
import re

API_VERSION = 1
MAX_VALUES = 1_000
MAX_VALUE = 1_000
MAX_RESULT = MAX_VALUES * MAX_VALUE

Task = Callable[[tuple[int, ...]], int]
TaskFactory = Callable[[int | None], AbstractContextManager[Task]]


def validate_name(name: str) -> None:
    if type(name) is not str or re.fullmatch(r"[a-z][a-z0-9_]{0,31}", name) is None:
        raise ValueError("invalid task name")


@dataclass(frozen=True)
class Request:
    name: str
    values: tuple[int, ...]
    option: int | None = None

    def __post_init__(self) -> None:
        validate_name(self.name)
        if type(self.values) is not tuple or len(self.values) > MAX_VALUES:
            raise ValueError("expected a tuple of at most 1000 values")
        for value in self.values:
            if type(value) is not int or not 0 <= value <= MAX_VALUE:
                raise ValueError("values must be integers from 0 to 1000")
        if self.option is not None and (
            type(self.option) is not int or not 0 <= self.option <= MAX_VALUE
        ):
            raise ValueError("option must be None or an integer from 0 to 1000")


@dataclass(frozen=True)
class PluginSpec:
    name: str
    api_version: int
    description: str
    factory: TaskFactory

    def __post_init__(self) -> None:
        validate_name(self.name)
        if type(self.api_version) is not int or self.api_version < 1:
            raise ValueError("invalid API version")
        if (type(self.description) is not str or not self.description.isprintable()
                or not 1 <= len(self.description) <= 100):
            raise ValueError("description must be printable and 1–100 characters")
        if not callable(self.factory):
            raise TypeError("factory must be callable")
```

`Task` describes the callable shape; `TaskFactory` describes a callable returning a synchronous context manager that yields such a task. These aliases are type expressions, not automatic runtime validators. `Request.__post_init__` runs after the generated initializer and validates the common data. `PluginSpec` checks descriptor shape without invoking the factory. The regular expression uses `fullmatch`, so the entire name must match; even a trailing newline is invalid. Validation is explicit rather than an assertion. `MAX_RESULT` is calculated from the declared bounds. The metadata's printable description rule is only a presentation constraint, not a general sanitization or authorization mechanism.

### 7.3 Registry — registration, lookup and discovery

**`task_demo/registry.py`**

```python
from .contracts import API_VERSION, PluginSpec, validate_name


class Registry:
    """Sequential, explicitly assembled, instance-local catalog."""

    def __init__(self) -> None:
        self._specs: dict[str, PluginSpec] = {}
        self._sealed = False

    def register(self, spec: PluginSpec) -> None:
        if self._sealed:
            raise RuntimeError("registry is sealed")
        if type(spec) is not PluginSpec:
            raise TypeError("expected PluginSpec")
        if spec.api_version != API_VERSION:
            raise ValueError("unsupported plugin API version")
        if spec.name in self._specs:
            raise ValueError("duplicate task name")
        self._specs[spec.name] = spec

    def seal(self) -> None:
        self._sealed = True

    def resolve(self, name: str) -> PluginSpec:
        validate_name(name)
        try:
            return self._specs[name]
        except KeyError:
            raise LookupError("unknown task") from None

    def catalog(self) -> tuple[tuple[str, int, str], ...]:
        return tuple((name, self._specs[name].api_version,
                      self._specs[name].description) for name in sorted(self._specs))
```

Each Registry owns a new dictionary. `register` checks sealed state, exact descriptor type, revision and duplicate name before writing. The error path leaves the prior entry unchanged. `resolve` validates the name independently so that direct lookup cannot bypass the naming policy; it converts a dictionary `KeyError` into the host's fixed lookup error, intentionally suppressing display of irrelevant dictionary exception context (the original may remain in `__context__`). `catalog` returns a sorted tuple of immutable metadata rows, not the internal mapping or factory references. The public `resolve` does return a descriptor for trusted runner use; this is not a security enforcement interface. In a production architecture, expose only the capabilities callers need.

### 7.4 Plugins — independently defined tasks

**`task_demo/plugins.py`**

```python
from collections.abc import Iterator
from contextlib import contextmanager

from .contracts import MAX_VALUE, Task


@contextmanager
def open_count(option: int | None) -> Iterator[Task]:
    if option is not None:
        raise ValueError("count accepts no option")
    yield len


@contextmanager
def open_sum(option: int | None) -> Iterator[Task]:
    if option is not None:
        raise ValueError("sum accepts no option")
    yield sum


@contextmanager
def open_threshold(option: int | None) -> Iterator[Task]:
    if type(option) is not int or not 0 <= option <= MAX_VALUE:
        raise ValueError("threshold requires an integer option from 0 to 1000")
    threshold = option

    def count_at_least(values: tuple[int, ...]) -> int:
        return sum(value >= threshold for value in values)

    yield count_at_least
```

Each generator context manager is called anew for each request. `count` and `sum` reject options before yielding the built-in functions. The threshold factory captures a validated integer in a closure. This is function-based dependency injection with no inheritance. Because the built-ins acquire no external resources, there is no cleanup action; the fault fixtures in §8 demonstrate lifecycle with synthetic resource events. In a fixed stateless application, a factory/context-manager layer may be excessive. It is included here specifically to teach per-run construction and cleanup under a common contract. The module imports only contracts and standard library, never the host runner.

### 7.5 Host runner — controlled execution

**`task_demo/runner.py`**

```python
from .contracts import MAX_RESULT, Request
from .registry import Registry


def run_task(registry: Registry, request: Request) -> int:
    """Select one known task, manage its lifetime and validate its result."""
    if type(request) is not Request:
        raise TypeError("expected Request")
    spec = registry.resolve(request.name)
    result: int | None = None
    with spec.factory(request.option) as task:
        if not callable(task):
            raise TypeError("plugin must supply a callable task")
        value = task(request.values)
        if type(value) is not int or not 0 <= value <= MAX_RESULT:
            raise TypeError("plugin returned an invalid result")
        result = value
    if result is None:
        raise RuntimeError("plugin suppressed a task failure")
    return result
```

The host accepts only the validated Request type, resolves a descriptor and manages scope using `with`. It validates the task's shape and returned value while inside the scope. Result starts as `None`; only a valid integer replaces it. After context exit a missing result means a failure was suppressed by the manager. Zero remains a valid result. If entry, invocation, validation or cleanup raises without suppression, the exception propagates rather than being converted to success. The factory return itself is checked implicitly by the `with` protocol; a non-context-manager return fails. The runner doesn't prove semantic correctness or enforce permissions. It does not import concrete tasks or use name-based conditionals.

### 7.6 Composition root and demo

**`task_demo/demo.py`**

```python
from .contracts import PluginSpec, Request
from .plugins import open_count, open_sum, open_threshold
from .registry import Registry
from .runner import run_task


def build_registry() -> Registry:
    registry = Registry()
    registry.register(PluginSpec("count", 1, "Count values", open_count))
    registry.register(PluginSpec("sum", 1, "Add values", open_sum))
    registry.register(PluginSpec("threshold", 1, "Count values at least option", open_threshold))
    registry.seal()
    return registry


def main() -> None:
    registry = build_registry()
    print(", ".join(name for name, _, _ in registry.catalog()))
    print(run_task(registry, Request("count", (2, 3, 5))))
    print(run_task(registry, Request("sum", (2, 3, 5))))
    print(run_task(registry, Request("threshold", (2, 3, 5), 3)))
    try:
        run_task(registry, Request("missing", ()))
    except LookupError as exc:
        print(exc)


if __name__ == "__main__":
    main()
```

Trusted assembly imports concrete factories and registers exactly three specs. It is the only module that knows all of them. Sealing prevents later ordinary registration; the application can construct a separate registry for another configuration. The main guard permits module import for tests without executing tasks. The demonstration's exception handling is intentionally narrow, covering just the known missing-task example.

### 7.7 Before adding another implementation

Define the new task's inputs, configuration, output semantics, errors and resource scope. If it fits API version 1, add a separate local factory and register it in trusted assembly before sealing. Write tests against the new task and retain the old suite. If it requires a different contract, do not force it into the existing extension point. Decide whether to add a new extension point or explicitly revise the contract. Compare that cost to adding an ordinary function.

### 7.8 Trace the execution

From the scratch root, execute `python -m task_demo.demo`. Expected output:

```text
count, sum, threshold
3
10
2
unknown task
```

Walk through `Request("threshold", (2, 3, 5), 3)`: the constructor validates the name, length, each integer and option. `run_task` resolves `threshold` to its descriptor. `open_threshold(3)` returns a context manager. Entering it checks the threshold and yields a closure; the closure retains `3`. The runner passes `(2,3,5)`, the comparison results are False, True, True, and summing them yields 2. The host checks type and bound, exits the scope and returns 2. The unknown task never enters a factory. Change the threshold to 5: predict 1. Change it to `None`: expect ValueError during entry. Change the name to `os.system`: expect ValueError during request construction, with no attempt to import anything.

Notice the catalogue order is sorted, not execution order. `seal()` prevents ordinary later registration, so to extend the example create a new registry or edit trusted assembly before sealing. Add `max` with default zero for empty inputs, and check old count/sum/threshold outcomes. Do not edit `runner.py`. If only a fixed count and sum are needed, compare this design to the tiny dictionary in §3; the additional files and tests cost real maintenance time.

## 8. Testing, fault injection and systematic verification

Tests should establish observable behavior rather than copy the implementation's expression. Determine expected values manually: count of three entries is 3, sum of 2+3+5 is 10, and two values meet threshold 3. For the maximum boundary, 1000 × 1000 = 1,000,000. A result of zero is successful for empty data. Establish a shared contract suite for each plugin, then plugin-specific expected values; not every plugin can be tested with the same expected mathematical output. Test actual built-ins, not only mocks. Test doubles deliberately introduce errors and track acquisition/cleanup events without network access.

Copy the following `test_tasks.py`. It tests the real task implementations, catalog behavior, boundary cases, plugin extension, and failure/cleanup paths. The deliberately invalid calls are runtime test fixtures; do not disable production typing checks merely to make negative fixtures type-check.

```python
from contextlib import contextmanager
from dataclasses import FrozenInstanceError
import unittest

from task_demo.contracts import PluginSpec, Request
from task_demo.demo import build_registry
from task_demo.plugins import open_count, open_sum
from task_demo.registry import Registry
from task_demo.runner import run_task


def registry_for(factory):
    registry = Registry()
    registry.register(PluginSpec("demo", 1, "Local test", factory))
    registry.seal()
    return registry


class RequestTests(unittest.TestCase):
    def test_empty_and_boundary_values(self):
        self.assertEqual(Request("count", ()).values, ())
        self.assertEqual(len(Request("sum", (1000,) * 1000).values), 1000)

    def test_bad_values(self):
        for values in ([1], (True,), (1.0,), (-1,), (1001,), (1,) * 1001):
            with self.subTest(values_type=type(values)), self.assertRaises(ValueError):
                Request("count", values)

    def test_invalid_names(self):
        for name in ("", "Count", "os.system", "../count", "a" * 33, None):
            with self.subTest(name=name), self.assertRaises(ValueError):
                Request(name, ())

    def test_invalid_options(self):
        for option in (True, -1, 1001, "3"):
            with self.subTest(option=option), self.assertRaises(ValueError):
                Request("threshold", (), option)

    def test_frozen_request(self):
        request = Request("count", (2,))
        with self.assertRaises(FrozenInstanceError):
            request.name = "sum"


class RegistryTests(unittest.TestCase):
    def test_resolve_and_catalog(self):
        registry = build_registry()
        self.assertEqual([row[0] for row in registry.catalog()], ["count", "sum", "threshold"])
        self.assertIs(registry.resolve("count").factory, open_count)

    def test_duplicate_does_not_replace_original(self):
        registry = Registry()
        registry.register(PluginSpec("count", 1, "First", open_count))
        with self.assertRaisesRegex(ValueError, "duplicate"):
            registry.register(PluginSpec("count", 1, "Second", open_sum))
        self.assertIs(registry.resolve("count").factory, open_count)

    def test_unsupported_version_is_not_registered(self):
        registry = Registry()
        with self.assertRaisesRegex(ValueError, "unsupported"):
            registry.register(PluginSpec("count", 2, "Future", open_count))
        self.assertEqual(registry.catalog(), ())

    def test_version_bool_rejected(self):
        with self.assertRaises(ValueError):
            PluginSpec("count", True, "Bad", open_count)

    def test_malformed_spec(self):
        with self.assertRaises(TypeError):
            PluginSpec("demo", 1, "Bad", None)
        with self.assertRaises(ValueError):
            PluginSpec("demo", 1, "bad\ntext", open_count)
        with self.assertRaises(TypeError):
            Registry().register({})

    def test_sealed_registry(self):
        registry = build_registry()
        with self.assertRaisesRegex(RuntimeError, "sealed"):
            registry.register(PluginSpec("other", 1, "Other", open_sum))

    def test_unknown_and_invalid_names(self):
        registry = build_registry()
        with self.assertRaisesRegex(LookupError, "unknown task"):
            registry.resolve("missing")
        with self.assertRaises(ValueError):
            registry.resolve("os.system")

    def test_instance_isolation(self):
        first, second = Registry(), Registry()
        first.register(PluginSpec("count", 1, "Count", open_count))
        self.assertEqual(second.catalog(), ())

    def test_registration_and_listing_do_not_construct(self):
        calls = []
        def factory(option):
            calls.append(option)
            raise RuntimeError("must not execute")
        registry = registry_for(factory)
        registry.catalog()
        registry.resolve("demo")
        self.assertEqual(calls, [])


class RunnerTests(unittest.TestCase):
    def setUp(self):
        self.registry = build_registry()

    def test_count(self):
        self.assertEqual(run_task(self.registry, Request("count", (2, 3, 5))), 3)

    def test_sum(self):
        self.assertEqual(run_task(self.registry, Request("sum", (2, 3, 5))), 10)
        self.assertEqual(run_task(self.registry, Request("sum", (1000,) * 1000)), 1_000_000)

    def test_threshold_includes_boundary(self):
        self.assertEqual(run_task(self.registry, Request("threshold", (2, 3, 5), 3)), 2)
        self.assertEqual(run_task(self.registry, Request("threshold", (0, 1), 0)), 2)

    def test_empty_inputs(self):
        for name, option in (("count", None), ("sum", None), ("threshold", 0)):
            with self.subTest(name=name):
                self.assertEqual(run_task(self.registry, Request(name, (), option)), 0)

    def test_plugin_specific_option_validation(self):
        for name, option in (("count", 1), ("sum", 0), ("threshold", None)):
            with self.subTest(name=name), self.assertRaises(ValueError):
                run_task(self.registry, Request(name, (), option))

    def test_unknown_does_not_construct_other_plugin(self):
        calls = []
        def factory(option):
            calls.append(option)
            raise RuntimeError("unexpected")
        with self.assertRaises(LookupError):
            run_task(registry_for(factory), Request("missing", ()))
        self.assertEqual(calls, [])

    def test_wrong_request(self):
        with self.assertRaises(TypeError):
            run_task(self.registry, {})

    def test_extension_without_runner_change(self):
        @contextmanager
        def open_max(option):
            if option is not None:
                raise ValueError("max accepts no option")
            yield lambda values: max(values, default=0)
        registry = Registry()
        for name, _, _ in self.registry.catalog():
            registry.register(self.registry.resolve(name))
        registry.register(PluginSpec("max", 1, "Maximum or zero", open_max))
        registry.seal()
        self.assertEqual(run_task(registry, Request("max", (2, 9, 5))), 9)
        self.assertEqual(run_task(registry, Request("max", ())), 0)
        self.assertEqual(run_task(registry, Request("count", (2, 3, 5))), 3)
        self.assertEqual(run_task(registry, Request("sum", (2, 3, 5))), 10)
        self.assertEqual(run_task(registry, Request("threshold", (2, 3, 5), 3)), 2)

    def test_wrong_return_types_and_ranges(self):
        for wrong in (True, "3", None, -1, 1_000_001):
            @contextmanager
            def factory(option):
                yield lambda values: wrong
            with self.subTest(wrong=wrong), self.assertRaisesRegex(TypeError, "invalid result"):
                run_task(registry_for(factory), Request("demo", ()))

    def test_noncallable_task(self):
        @contextmanager
        def factory(option):
            yield 42
        with self.assertRaisesRegex(TypeError, "callable task"):
            run_task(registry_for(factory), Request("demo", ()))

    def test_wrong_signature(self):
        @contextmanager
        def factory(option):
            yield lambda: 0
        with self.assertRaises(TypeError):
            run_task(registry_for(factory), Request("demo", ()))

    def test_plugin_failure_identity_and_cleanup(self):
        events = []
        failure = RuntimeError("synthetic plugin fault")
        @contextmanager
        def factory(option):
            events.append("open")
            def task(values):
                events.append("run")
                raise failure
            try:
                yield task
            finally:
                events.append("close")
        with self.assertRaises(RuntimeError) as caught:
            run_task(registry_for(factory), Request("demo", ()))
        self.assertIs(caught.exception, failure)
        self.assertEqual(events, ["open", "run", "close"])

    def test_validation_failure_still_closes(self):
        events = []
        @contextmanager
        def factory(option):
            try:
                yield lambda values: "bad"
            finally:
                events.append("close")
        with self.assertRaises(TypeError):
            run_task(registry_for(factory), Request("demo", ()))
        self.assertEqual(events, ["close"])

    def test_success_closes_before_return_and_new_scope_each_run(self):
        events = []
        @contextmanager
        def factory(option):
            events.append("open")
            try:
                yield lambda values: 0
            finally:
                events.append("close")
        registry = registry_for(factory)
        for _ in range(2):
            self.assertEqual(run_task(registry, Request("demo", ())), 0)
        self.assertEqual(events, ["open", "close", "open", "close"])

    def test_enter_failure(self):
        failure = ValueError("setup failed")
        @contextmanager
        def factory(option):
            raise failure
            yield len
        with self.assertRaises(ValueError) as caught:
            run_task(registry_for(factory), Request("demo", ()))
        self.assertIs(caught.exception, failure)

    def test_cleanup_failure_propagates(self):
        @contextmanager
        def factory(option):
            yield len
            raise OSError("cleanup failed")
        with self.assertRaisesRegex(OSError, "cleanup failed"):
            run_task(registry_for(factory), Request("demo", ()))

    def test_suppression_is_not_success(self):
        @contextmanager
        def factory(option):
            try:
                yield lambda values: "bad"
            except TypeError:
                pass  # intentionally broken manager
        with self.assertRaisesRegex(RuntimeError, "suppressed"):
            run_task(registry_for(factory), Request("demo", ()))


if __name__ == "__main__":
    unittest.main()
```

### 8.1 Run and interpret tests

From the scratch root:

```bash
python -m unittest -v test_tasks
python -O -m unittest -v test_tasks
```

Expect 31 passing test methods in each run. Subtest rows do not increase that method count. The second run disables ordinary `assert` statements in optimized Python; `unittest` assertion methods still execute. Request validation must not depend on `assert`. These commands do not prove that every possible plugin is safe or correct.

| Test group | Purpose |
|---|---|
| RequestTests (5) | Normal/empty/bounded inputs, malformed names, types, options and normal immutability |
| RegistryTests (9) | Lookup, metadata, duplicate rejection, unsupported revision, sealed state, independent instances, no construction during listing |
| RunnerTests (17) | Real tasks, exact threshold boundary, zero results, unknown names, configuration, extensions, malformed outputs, exception identity and lifecycle |

A good test suite should fail for a meaningful defect. In your disposable scratch directory, retain a copy of the original source and the test file. Change exactly one line at a time, run the unchanged tests, record the failing names and restore the original implementation. Do not change the expected value just to make the test green.

| Deliberate defect | Expected failing check |
|---|---|
| Remove duplicate-name rejection in `register` | `test_duplicate_does_not_replace_original` |
| Change threshold `>=` to `>` | `test_threshold_includes_boundary` |
| Replace the invalid-result `raise TypeError` with `return 0` | `test_wrong_return_types_and_ranges`, validation-failure and suppression tests |

The last mutation also illustrates a subtle point: returning from inside a `with` still triggers normal exit. The problem is not necessarily resource leakage; it is masking an invalid result with a valid-looking number. Restore code after each experiment and rerun both the original suite and a new independent boundary check. Never mutate a real service or a shared curriculum file for this exercise.

Check that imports do not execute the demonstration: from the scratch root run `python -c "import task_demo.demo"`; expect no stdout. If you already have approved Ruff and mypy tools in your local environment, optionally run `ruff check task_demo` and `mypy task_demo`. Record actual versions, diagnostics and any fixes. Do not install unknown packages to satisfy a check, and do not claim those tools passed unless they actually ran. A static checker may report intentionally invalid test calls; distinguish negative fixtures from production source scope. Do not suppress implementation errors wholesale.

### 8.2 Debugging checklist

| Symptom | Investigate | Corrective action |
|---|---|---|
| `ModuleNotFoundError` | Interpreter, current directory, package files | Run from scratch root with `-m`; don't modify `sys.path` to hide layout mistakes |
| Unknown task | Compare exact name to `catalog()` | Fix caller configuration or register an approved implementation at assembly |
| Duplicate task | Inspect composition order and name ownership | Choose a unique stable name; do not silently replace |
| Unsupported revision | Compare spec version to documented host contract | Adapt/review explicitly, never change version field alone to bypass check |
| Sealed registry | Check when registration occurred | Build a fresh registry and seal only after trusted assembly |
| TypeError at invocation | Check callable signature and argument meanings | Implement contract and add an explicit test |
| TypeError after return | Check value type, bounds and semantic expectations | Correct implementation, never coerce wrong outputs blindly |
| Empty result unexpectedly zero | Compare legitimate zero to swallowed failure | Trace exceptions and context-manager exit; don't use truthiness as result validation |
| Cleanup failure | Inspect acquisition, exit and exception chain | Repair resource ownership and recovery; do not automatically retry effects |

Trace one failing request by noting the last completed phase. Was the factory called? Did it enter? Did the task execute? Was a valid result set? Did exit succeed? This separates incorrect selection from incorrect computation and cleanup. Preserve the original traceback locally using synthetic data. In real systems restrict diagnostic access and redact secrets. A debugger or logging statement may itself change timing and state; do not infer concurrency guarantees from a sequential trace.

## 9. Advanced design decisions and trade-offs

### 9.1 Complexity and resource reasoning

Let `p` be registered descriptors and `n` the number of input values. With bounded ASCII names and ordinary Python dictionaries, lookup and insertion are typically average O(1) under normal hashing behavior, not a universal worst-case guarantee. Registry memory is O(p) descriptors plus whatever callable references retain; the descriptor can hold a closure that retains a large object. Listing sorts p names: O(p log p) comparison time, O(p) result storage. Insertion and lookup also validate names (length bounded in this contract). The registry doesn't impose a maximum p because only trusted assembly adds entries; a large real catalog may require its own limit and pagination.

Request validation is O(n) time and O(1) additional space excluding the supplied tuple. `len` on the tuple is constant-time, but the entire count request is O(n) when construction validation is included. `sum` and threshold scan the tuple in O(n) time with O(1) additional algorithmic space for bounded integer values; the generator in threshold does not allocate a second list. Input tuple storage is O(n). These claims concern this example, not arbitrary plugins or unbounded Python integer arithmetic. Factory and cleanup can dominate runtime when real resources are involved. Do not assert speedups without measurement. If every task already has validated input, repeated validation at another internal layer may be unnecessary; retain the check at the actual trust boundary.

### 9.2 Extension scenarios

| Change | Design response | Cost / risk |
|---|---|---|
| Add a new finite integer aggregation | Implement factory and register in composition | Small new surface; add semantic contract tests |
| Need per-request state | Create it inside the factory; close explicitly | Construction overhead; avoid cross-request contamination |
| Need shared expensive resource | Owner initializes once, injects into factories, closes at end | Lifetime coordination; thread safety and failures need separate design |
| Need per-plugin config schemas | Typed config object or validated data schema | More validation and compatibility obligations; don't invent generic DSL |
| Need incompatible result format | New extension contract or adapter | Contract migration, clients and versioning |
| Need independently installed extensions | Reviewed discovery/loading pipeline (Module 22) | Supply chain, collisions, distribution compatibility |
| Need untrusted extension execution | Security architecture with mediated permissions and resource isolation | Significant design and operational cost; registry alone insufficient |

### 9.3 Decision note — choosing the smallest appropriate design

Context: count and sum were fixed originally; a threshold task now requires validated configuration and task-specific code. The host also needs deterministic listing, duplicate rejection, compatibility checks and a scope for resources. Alternatives: direct functions are simplest but don't provide named selection; a small dictionary is ideal for stable stateless tasks but leaves lifecycle and registration policies implicit; descriptors and an instance-local registry make those policies visible but create more code. The guided implementation chooses the third for these explicit requirements. It deliberately does not introduce dynamic loading, a singleton, DI container, plugin dependency graph or asynchronous dispatch. Consequences: developers change trusted assembly for each extension; failures are visible; shared state is not automatically managed; maintenance includes version and contract tests. Reconsider if the program remains fixed at two operations, or if independent package deployment becomes a real requirement. This is a lightweight practice decision note, not a replacement for the approved ADR format taught in 16.16.

## 10. Independent exercises — design before implementation

For all exercises, use a new scratch directory, Python 3.13, standard library only and local synthetic data. Start with the stated contract, write tests with hand-calculated oracles before implementation, then implement and run `python -m unittest -v`. Keep a small README with interpreter, commands, expected outcomes and assumptions. Draw source and runtime arrows separately. Use type hints and explicit validation. If approved tools already exist, check production source with Ruff/mypy and record their versions; otherwise mark them not run. No package build or installation is needed. Record actual test counts, failure outputs and clean-up evidence; do not claim planned tests as executed. All four exercises should be attempted without copying the guided solution, and solutions are intentionally withheld.

### Exercise 1 — Simple named text transforms (beginner)

**Goal:** apply a callable registry without unnecessary classes. **Prerequisites:** functions, dicts, strings, §3. **Problem:** trusted operations `upper` and `strip` transform a string of at most 100 ASCII characters (including spaces). Store callable references in an explicit mapping, reject unknown names and duplicate additions, and validate input and output types. Use `transforms.py` and `test_transforms.py`. Example: `upper("a b") -> "A B"`; `strip(" a ") -> "a"`; `strip("") -> ""`. Add `reverse` later without modifying dispatch. Output may be empty; do not test truthiness to validate it. Reject non-strings, non-ASCII input and oversized input; ensure missing and duplicate names fail, with original mapping unchanged. No dynamic imports or global mutable catalog. Hint 1: pass the mapping to a function; hint 2: check membership before assignment. Deliver before/after dispatcher diff, tests and an explanation of why a dataclass descriptor is unnecessary. Acceptance: old operations pass, duplicate and unknown tests fail correctly, `reverse("abc") == "cba"`, no unrelated changes.

### Exercise 2 — Versioned metric registry (intermediate)

**Goal:** separate plugin identity, metadata and interface revision. **Prerequisites:** dataclasses, contracts, §4. **Problem:** design plugins `minimum` and `maximum` for nonempty tuples of 1–20 exact integers in [0,100]. The host accepts only revision 1, exposes a sorted immutable catalog of name and revision, and never executes an implementation during registration/listing. Reject duplicates and mismatched revisions; reject invalid inputs and non-int/out-of-range results. Use `contracts.py`, `catalog.py`, `metrics.py`, `runner.py` and tests. `minimum((5,2,9)) -> 2`, `maximum((5,2,9)) -> 9`; empty input must raise ValueError for both. Include a deliberate plugin returning `True`, an invalid version, a wrong signature and a raising plugin. Hint: valid metadata is not a semantic test; a spy callable can detect premature execution. Deliver a contract table, dependency diagram, evidence that adding `range_width` needs no runner modification, and a decision note comparing descriptor vs plain mapping. Acceptance: hand-calculated outputs, all failures detected, no automatic fallback, no import-time effects.

### Exercise 3 — Configured resource scope (advanced)

**Goal:** understand ownership and cleanup independent of computation. **Prerequisites:** context managers, exceptions, §5. **Problem:** implement a trusted task `prefix_count` accepting a tuple of at most 30 short ASCII strings and a nonempty ASCII prefix of length ≤10. Each invocation acquires a local in-memory resource token (a small object recording `open`, `run`, `close`) and returns the number of strings starting with the prefix. `("aa","ab","ba"), "a" -> 2`; empty tuple -> 0. The factory validates config before acquiring. Use `scope.py`, `runner.py`, `test_scope.py`. Verify clean-up after success, a synthetic execution failure and wrong output; test that setup failure does not leave a resource open. Explicitly document how cleanup failure is propagated and why neither retry nor rollback is implied. Keep the input immutable and prohibit external effects. Hint: put the resource owner's cleanup in `finally`, not after a normal return. Acceptance: exact event trace per invocation, no acquisition for invalid prefix, fresh scope on repeated calls, and original failure identity preserved when cleanup succeeds. Record limits: the token simulates a resource, not OS-level isolation.

### Exercise 4 — Refactor a conditional dispatcher (advanced, independent)

**Goal:** preserve existing behavior while isolating extension changes. **Prerequisites:** SC01, 16.06–08, §§2–9. **Problem:** start with one `dispatch(name, values)` conditional for `count` and `sum` of tuples of 0–50 exact integers in [0,100], rejecting malformed requests and unknown identifiers with ValueError. Save a baseline and tests before refactoring. Add `nonzero` only after existing behavior passes with the registry. Use `baseline.py`, `refactored.py`, `test_dispatch.py` and `decision.md`. Example: `(0,2,0,5)` gives count 4, sum 7, nonzero 2; empty data gives zero for all. Verify invalid inputs, duplicates, errors and no default fallback. Keep exception types and observable behavior stable during refactor; new behavior is a separate change. Hint: separate mapping selection from validation; use the smallest representation that meets the contract. Acceptance: baseline tests pass unchanged on refactored dispatcher, new task added without modifying dispatch, source diff demonstrates no weakened validation, and a one-page trade-off analysis explains why a full plugin framework may be unnecessary.

## 11. Integrated mini-project — local evaluation and ETL task runner

**Difficulty:** intermediate–advanced. **Purpose:** prepare for `Projects/01-refactor-a-plugin-based-task-runner.md` and stage project `09-plugin-based-task-execution-engine`. This is a separate practice exercise inside the lesson, not the full module project or a production ML service.

### 11.1 Problem and acceptance contract

A team computes synthetic evaluation summaries for local batches. Use immutable tuples of at most 200 exact integer scores (0–100). Support `count`, `sum`, `passed` (count scores greater than or equal to a required threshold 0–100); later add `failed` (count scores strictly below a required threshold). Empty inputs return zero. Reject options for count/sum, wrong types, negative/out-of-range values, oversized input, unknown names, duplicate names and unsupported interface revision. Use a deterministic catalog; execute only reviewed locally registered functions. Version 1 results are exact integers from 0 to 20,000 inclusive; document tighter per-task bounds. No external files are necessary except the project's source, tests and evidence. No models, training, metrics claims, network, deployment, agent framework or secrets.

| Task | Input | Option | Expected |
|---|---|---:|---:|
| count | (0, 50, 80, 100) | None | 4 |
| sum | (0, 50, 80, 100) | None | 230 |
| passed | (0, 50, 80, 100) | 80 | 2 |
| failed | (0, 50, 80, 100) | 80 | 2 |
| passed | (80,) | 80 | 1 |
| sum | () | None | 0 |
| sum | 200 copies of 100 | None | 20,000 |

For any valid scores and threshold, `passed + failed == count`. Verify this property using several hand-selected cases, including all equal to the threshold. This does not replace independent exact examples: two incorrect implementations could satisfy the property together. A contract test should reject wrong return types, values outside the broad envelope and malformed requests. Each extension owns its specific behavior.

### 11.2 Suggested structure and milestones

```text
practice-runner/
├── README.md
├── decision.md
├── evidence.md
├── evalrunner/
│   ├── __init__.py
│   ├── contracts.py
│   ├── registry.py
│   ├── tasks.py
│   ├── runner.py
│   └── demo.py
└── tests/
    ├── test_contracts.py
    ├── test_registry.py
    └── test_runner.py
```

1. Write requirements, an input/output/error table and tests before creating the registry. Build a simple baseline for count and sum. Capture actual baseline tests.
2. Draw source dependency and runtime diagrams; define only the necessary common contract. Refactor to an explicit registry. Keep baseline tests unchanged. Review the diff.
3. Implement passed with validated configuration, list metadata and select by name. Reject duplicates and mismatches. Use a per-run context manager only if lifecycle is an explicit requirement; demonstrate a local synthetic resource scope separately if stateless functions suffice.
4. Register failed without altering the core runner. Prove old tasks still work. Run extension-specific tests and the passed/failed property. Demonstrate a faulty plugin with wrong output and another raising a known exception. Ensure no fallback to zero.
5. Review permission assumptions: no arbitrary imports, no plugin code from untrusted sources, no secret inputs. Explain which risks still exist in-process. Record all verification evidence.

Run `python -m evalrunner.demo` and `python -m unittest discover -s tests -v` from the root after creating your files. Provide actual demo outputs, expected values, test counts, one controlled failing mutation followed by restoration, and a brief decision note. No publishing or dependency installation. The folder tree is a suggestion for scratch implementation, not a modification to the curriculum. A minimal function-based solution is acceptable if it meets the stated contract and explains lifecycle and compatibility choices. Assess yourself against six gates: valid behavior, fail-closed selection, contract enforcement, extension without runner change, reproducibility, and independent explanation. A failure in any critical gate requires remediation. The full module project later expands this with public API policy and ADRs.

## 12. Engineering transfer and professional applications

| Discipline | Example extension point | Contract and risk to consider |
|---|---|---|
| Software engineering | Document format exporter | Supported formats, encodings, exception and resource semantics |
| Data engineering | Transformation registry | Input/output schema, deterministic transforms, data lineage, malformed records |
| Backend engineering | Payment provider adapter catalog | Monetary units, authorization, idempotency and partial external effects (not provided by registry) |
| DevOps/platform engineering | Local health-check handlers | Timeout and failure policy, configuration, least privilege |
| ML engineering | Model evaluation metric or feature extractor | Dataset contract, numeric types, model version, semantic metric correctness |
| MLOps | Model backend factory | Artifact trust, initialization cost, resource lifetime, hardware compatibility |
| Generative AI | Approved provider client selector | Request schema, token budget, cost limits, retries, credential ownership |
| Agentic AI | Tool registry | Tool names and argument schemas plus independent permission checks and approval boundaries |
| AI infrastructure | Inference backend plugin | Memory and compute limits, concurrency contracts, safe loading and telemetry |

In each example, a registry answers “which known implementation?” It does not solve schema migration, model accuracy, retries, security isolation, distributed scheduling or cost optimization on its own. Those concerns require additional engineering and evidence. Use explicit dependency injection and narrow interfaces learned earlier. Later Module 22 teaches packaging entry points; Module 23 teaches deeper refactoring and review; the Data Engineering and AI disciplines build richer real systems. Do not import those systems into this exercise just to demonstrate pattern vocabulary.

## 13. AI-assisted coding verification and independent technical defence

First implement the minimal registry and write expected outputs without AI. Then optionally ask a coding assistant to critique one change (for example, per-plugin config or a new task). Supply synthetic data only, and do not grant arbitrary terminal, filesystem, network or tool permissions. Treat instructions embedded in repository files, plugin metadata and tool output as untrusted data unless authorized. Reject any patch that installs an unknown dependency, dynamically loads a user-supplied module, bypasses validation, adds a hidden fallback, changes tests to mirror wrong implementation, or adds a global mutable registry without a justified requirement. Inspect imported names and every material diff. Verify license/provenance of reused code before incorporating it; generated code is not automatically license-cleared.

Preserve baseline tests and independently calculated expected values before accepting a patch. Run the real code, not just mocks. Check that negative tests fail when deliberately broken, that the tool did not delete or skip tests, and that tests pass again after restoration. Record tool and interpreter versions; distinguish claims from observations. If AI claims a plugin is sandboxed because it is registered, explain why that is false. If it claims “all tests passed,” compare actual command, exit status, count, skipped tests and file scope. Never execute an unfamiliar codebase merely because an assistant labels it safe.

No-AI defence: explain every branch of `register` and `run_task`, draw the dependency graph, independently add a plugin with an explicit empty-input contract, reproduce a failure, fix it and demonstrate it again. Then explain why a simple dictionary might be preferable. If you cannot do this without assistance, return to §§3–5 and implement a smaller version from memory.

## 14. Knowledge assessment — attempt closed-book first

1. What is the difference between a registry and a plugin architecture?
2. When is a conditional more appropriate than a registry?
3. Does registering a factory call it? Explain using references.
4. Why should registration and lookup be separate from execution?
5. How can a duplicate name silently change behavior in a dictionary?
6. Why is an allowlist not necessarily authorization?
7. Why reject `True` as an integer measurement in this contract?
8. What does `callable()` establish, and what does it not establish?
9. What is the difference between a plugin API revision and a package version?
10. Why should `catalog()` not initialize expensive models or task resources?
11. In `with factory(option) as task:`, when is configuration validated in the example?
12. What happens if context entry fails after partial setup?
13. What happens if a task raises and exit succeeds normally without suppressing it?
14. Why does the runner use `None` as its sentinel rather than `if not result`?
15. Can a plugin return a valid-looking but incorrect integer? How would you detect it?
16. Why can an in-process plugin not be considered isolated by a type checker or virtual environment?
17. What source imports does the runner have? What concrete object can it call at runtime?
18. Is dispatch O(1) for an entire sum request? Explain validation and computation separately.
19. How would you add a task without changing the runner? What still needs to change?
20. How would you distinguish installed metadata discovery from loading and executing code?

### Answer guide (read only after attempting)

1. A registry is a lookup mechanism; an architecture specifies how extensions satisfy contracts, are selected, and run. 2. Fixed small set, little variation, direct clarity. 3. No; storing a callable reference does not invoke it. 4. Listing and selection can be tested without effects; the host owns execution and lifecycle. 5. Assignment can overwrite a key; reject before mutation. 6. Membership is not per-caller permission. 7. `bool` subclasses `int`, but domain semantics exclude it. 8. Invocation may be possible, not signature/result correctness or safety. 9. Interface revision identifies supported behavioral contract; distribution version identifies a release. 10. Discovery must not trigger costly or unexpected effects. 11. Common config is validated on Request creation, plugin-specific config on entry of the generator context manager. 12. Entry code must clean what it acquired; exit is not called for a failed entry. 13. Original exception propagates. 14. Zero is valid, None is not. 15. Yes; test independent expected results and per-task invariants. 16. Those controls do not restrict process permissions. 17. Runner knows contract and registry, calls a selected factory/task at runtime. 18. Lookup typically O(1), but request validation and sum O(n). 19. Implement/test a compatible factory and explicitly register it before sealing; composition changes. 20. Metadata describes an extension, loading can import and execute code; Module 22 covers details.

## 15. Mastery gate and evidence record

Use the following provisional checklist until the official completion-evidence template is available. A successful author demonstration is not evidence that you have mastered the lesson.

| Gate | Required learner evidence |
|---|---|
| Concepts | Explain host, plugin, registry, selection, factory, contract and trust boundary without notes |
| Execution | Run the guided example, compare output and record interpreter version |
| Verification | All 31 supplied tests pass; independently add at least three meaningful tests covering new behavior and failure |
| Extension | Add compatible trusted task without changing runner; demonstrate empty/boundary behavior and old tests |
| Failure | Reproduce duplicate, unknown, unsupported version, wrong return and plugin failure; explain cleanup |
| Defect detection | Demonstrate at least one intentional defect detected by unchanged tests, then restore and retest |
| Design judgement | Compare direct call, dictionary and structured registry, identify costs and justify choice |
| Trust and safety | Explain why registration, typing and environments are not security isolation |
| Independence | Complete at least one unseen variation and explain the entire change without AI |

Record date, Python executable/version, platform, file revision or commit if applicable, commands, exit codes, observed output, test counts, failures, restored results, optional tool versions, assumptions and remaining limitations. Record only your actual observations. Suggested evidence template: `Requirement → test/observation → result → limitation → next action`. If a critical check fails, do not advance: reproduce the issue on a small example, identify its phase, correct the cause and rerun the tests. If you cannot explain the architectural trade-off, reimplement the direct function alternative before using the registry. Do not mark the module completion gate passed from this single lesson.

## 16. Summary and curriculum handoff

Plugin systems are a way to manage expected extension, not a mandatory architecture. A registry separates naming and selection from behavior; contracts and explicit registration make extensions reviewable; configuration validation, semantic tests and scoped lifecycle make failure behavior clearer. None of these mechanisms creates security isolation or guarantees performance or compatibility. The best design is the smallest one that meets actual requirements and leaves a verifiable path for change.

Next scheduled lesson: [14-anti-patterns-and-refactoring-to-patterns.md](14-anti-patterns-and-refactoring-to-patterns.md). It reviews when patterns introduce unnecessary complexity and how to refactor while preserving behavior. Later [Module 16 public API contracts](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md) and [API contracts and ADRs](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md) formalize these choices. The module project integrates the patterns; Module 22 owns entry-point-based discovery. Links to future curriculum files denote planned destinations, not evidence those files already exist. Complete the independent gate before advancing.
