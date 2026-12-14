# 15 — Dependency Injection Without Overengineering

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC01-Design-Principles-Layers-and-Dependency-Boundaries/`  
**Lesson:** 16.15 | Module schedule: 05/23 | Category schedule: 24/77  
**Teaching baseline:** Python 3.13; standard library only.  
**Level:** Foundation → intermediate → advanced engineering judgment.

## 1. Purpose, prerequisites and learning progression

You already know how to separate responsibilities, control side effects and draw dependency boundaries. Now consider a practical question: if a service needs a data source, who should select the data source, create it, provide it to the service, and close its resources? Dependency injection (DI) is a way to answer that question explicitly without forcing the service to construct or search for its own collaborators.

This lesson completes the SC01 foundations before the design-pattern lessons. It develops the ability to assemble a small Python program from ordinary functions, objects and context managers, without a dependency-injection framework. It prepares you for the module's plugin-based task runner, configurable feature pipelines, provider adapters and testable batch jobs. It does not implement a plugin registry, installed entry points, a DI container, an asynchronous resource pool, or a distributed service.

### 1.1 Learning objectives

By the end, you should be able to:

- Identify explicit, hidden and transitive collaborators and their actual change drivers.
- Pass a function, object or factory to a consumer and explain how Python binds and uses it.
- Choose between ordinary values, function-parameter injection, constructor injection and a factory.
- Distinguish DI, dependency inversion, inversion of control, service location and a DI container.
- Define a small consumer-owned interface and verify behavior, not merely method names.
- Keep configuration and construction in a composition root; wire the dependency graph manually.
- Distinguish dependency ownership, lifetime and scope; ensure cleanup on both success and failure.
- Replace a dependency in tests and verify a real adapter without mocking the domain calculation.
- Diagnose hidden defaults, wrong implementations, shared state, resource leaks and invalid configuration.
- Explain why a direct function or ordinary constructor may be preferable to an abstract architecture.

### 1.2 Prerequisites and diagnostic

| Prerequisite | Before proceeding, demonstrate | Remediation |
|---|---|---|
| C01 Module 04 — functions, first-class callables, contracts | Pass `len` to another function and invoke it there | Review 04.08, 04.13–15 |
| C03 Module 10 — classes and composition | Store a collaborator in an instance field using `__init__` | Review 10.02 and 10.05 |
| C03 Module 11 — typing and protocols | Explain why a class may satisfy a `Protocol` without subclassing it | Review 11.06–07 and 11.09 |
| C02 Module 06; C03 Module 12 | Explain why an opened file should have an owner and what happens when a `with` body raises | Review 06.05, 12.06–07 |
| C04 Module 08; C05 Module 09 | Import a local module and run a small `unittest` suite | Review environment and testing foundations |
| 16.01–04 | Draw the source dependencies and runtime calls of the previous inventory service | Revisit its `Store` protocol and composition root |

Quick closed-book check: (1) Is `Path('data.txt')` an open file? (2) Does an annotation enforce a runtime type? (3) Who owns a file opened inside a caller's `with` block? (4) Can an application call an infrastructure object at runtime without importing its class? Answers to check after attempting: no; normally no; the caller's context; yes, through a supplied collaborator. If you cannot explain why, revise the corresponding prerequisite.

### 1.3 How to study and set up

Read the contract first; predict the output before executing. Start with a tiny function, then add a real change requirement and compare designs. Work in a fresh local scratch directory outside the curriculum tree. Use a project interpreter already approved under Module 08 (`python --version`); on Windows use the corresponding environment's Python executable if necessary. All commands below assume you are in the scratch project root. No package installation, network, real credentials or external service is required. Use synthetic data and trusted small regular files only, never system files, devices, pipes, production data or untrusted paths. A virtual environment is not a security sandbox. Study estimate: 3–5 hours including guided work, plus independent exercises; time is not a mastery criterion.

## 2. The problem: who controls the dependency?

A **dependency** in design is something a component requires to perform its work: an input value, another function, object, configuration, clock, file resource or service. In DI discussions the important dependencies are usually collaborators that perform behavior or access resources. This is different from an installed package dependency, even though a component can have both. A **consumer** uses a collaborator; a **provider** supplies the collaborator's behavior; a **contract** describes what it accepts, returns, promises and may fail with. An **implementation** is the actual code fulfilling that contract.

An explicit collaborator appears in the consumer's signature or constructor. A hidden collaborator is obtained through module state, a singleton accessor, an environment lookup, a locator or internal construction. Some implicit dependencies are harmless (e.g., `sum` or a fixed internal helper); the concern is hidden behavior whose variation, side effects, lifetime or cost matter to the application. A transitive dependency is required by a collaborator rather than directly used by the consumer. A file reader may itself depend on a text stream. You do not need to pass the stream all the way through the report service merely because it exists.

Consider a daily feature-count report. The requirement is to calculate the total of supplied nonnegative counts. Today the counts are in memory; tomorrow an approved batch file must be supported. A developer writes a report with a global source. Save the following complete demonstration as `first_report.py`.

```python
# first_report.py
from collections.abc import Callable

COUNTS = (2, 3)


def load_counts() -> tuple[int, ...]:
    return COUNTS


def hidden_report() -> int:
    return sum(load_counts())


def report(load: Callable[[], tuple[int, ...]]) -> int:
    return sum(load())


def direct_total(counts: tuple[int, ...]) -> int:
    return sum(counts)


if __name__ == "__main__":
    print(hidden_report())
    print(report(lambda: (2, 3)))
    print(report(lambda: (10, 20)))
    print(direct_total((2, 3)))
```

Run `python first_report.py`. Expected output:

```text
5
5
30
5
```

The baseline and injected version agree for the original source. The second injected call uses different data without editing the report function or replacing global state. The callback contract is no arguments, returns a tuple of integers; inputs in this introductory snippet are assumed valid. The full guided application adds runtime validation and failure handling. The roadmap's motivating expression `report(lambda: (2, 3))` is simply a callable dependency passed through an ordinary parameter. You can also use `report(load_counts)`. `report(load_counts())` is different: it passes the returned tuple, not the loader, and calling that tuple inside `report` would raise `TypeError`.

### 2.1 How it works in Python

When Python evaluates a call, it binds each argument's object reference to a parameter name in the callee. In `report(load_counts)`, `load` refers to a callable object. Executing `load()` calls that object and receives its return value. The caller selects the object; the consumer selects when to invoke it. `lambda: (10, 20)` is a callable that returns that tuple when invoked, not at the point it is passed. The integer addition is unchanged. Nothing about DI changes the interpreter's import algorithm, type enforcement or memory management. It is a deliberate arrangement of ordinary language mechanisms.

```text
Hidden design                         Explicit design
report()                              caller
  -> load_counts() (global name)         -> report(load_counts)
       -> COUNTS                              -> load()
                                              -> sum(returned values)
```

The caller can alternatively load the data and pass values to `direct_total`. When the consumer only needs already available data, this is often simpler than passing behavior. DI is useful when the consumer must decide when to call a collaborator, needs a reusable behavioral dependency, or coordinates a use case involving external effects. It is not mandatory for every argument or helper.

### 2.2 Why hidden collaborators make change harder

Suppose the loader now reads a file. `hidden_report()` may still look like a cheap calculation, but it now performs I/O and can fail. Tests that previously required only numbers now need a file or global replacement. If another test changes that global source and fails to restore it, test order can matter. In a larger application, internal provider construction may duplicate expensive clients or resources. Injection makes the dependency and its construction site discoverable, lets separate instances use different collaborators, and gives a natural seam for testing. It does not guarantee isolation: two injected instances can still share the same mutable object, and a supplied function can itself hide state or perform I/O.

Before extracting anything, identify the actual risk: variability, expensive setup, resource ownership, failure handling, repeatable tests, or independent change. Do not introduce a wrapper merely to avoid writing `sum()` directly.

## 3. Dependency injection versus related concepts

| Concept | Main question | Example |
|---|---|---|
| Dependency injection | Who supplies the collaborator? | Caller passes `source` to `Job(source)` |
| Dependency inversion principle (DIP) | Which policy depends on which abstraction? | Job knows a consumer-owned `NumberSource`, not a concrete file reader |
| Inversion of control (IoC) | Which part controls an aspect of execution? | Caller controls component assembly; a framework might control callbacks |
| Composition | How do objects collaborate? | Job holds a source reference |
| Service locator | Where does the consumer search for dependencies? | `services['source']` inside `run` |
| DI container | Which tool automates construction and resolution? | A framework resolves registered providers and possibly manages scopes |

DI and DIP are related but not equivalent. `Job(concrete_file_reader)` can be injection even if `Job` imports the concrete class or calls file-specific methods. That design is still coupled to the mechanism. Conversely, a service can use an abstraction but internally locate or construct a provider, so it does not necessarily receive the collaborator from outside. DIP concerns the knowledge and direction of dependencies; DI concerns how the dependency is supplied. Both can be implemented without a framework.

A service locator hides individual requirements behind lookup. A map can be a legitimate explicit task registry (later 16.09); using that same map inside unrelated consumers to obtain everything is a different design. Passing a giant `services` dictionary as an argument makes the map explicit but leaves its entries hidden. Prefer specific collaborator parameters when the needed dependency is stable and known.

### 3.1 Source graph, runtime graph and construction graph

Recall the previous lesson's distinction. In a policy-centered design:

```text
SOURCE DEPENDENCIES (arrow = imports/knows)

composition root ------> application (Job, NumberSource)
       |                         |
       |                         v
       +--> adapters          domain (total)
               |
               +--> domain only if a shared value/constant is needed

RUNTIME CALLS (arrow = calls)

root -> job.run() -> supplied source.read() -> external stream
                -> total(counts)
                -> supplied emit(total)

CONSTRUCTION (arrow = supplies)

root/factory -> source instance -> job constructor
root/caller  -> output callable -> job.run
```

An adapter can satisfy a structural protocol without importing its definition. If the adapter explicitly subclasses that protocol, an adapter-to-application source dependency exists and may be allowed by the chosen architecture. Neither option forces application-to-adapter imports. A runtime call to a concrete object does not by itself imply a source import of that concrete class.

## 4. Choosing an injection form

### 4.1 Function-parameter injection

For a small operation, pass a callable directly. A clock, a loader, an encoder or a numeric policy can often fit in `Callable[[Input], Output]`. `Callable[[], tuple[int, ...]]` means a function-like object that accepts no arguments and returns a tuple of integers. `collections.abc.Callable` is available in the standard library. Callable annotations assist static analysis; they do not check behavioral guarantees at runtime. A bound method, a normal function, a lambda or an object implementing `__call__` may be usable if it satisfies the contract.

Use function injection when a collaborator is naturally local to a single operation. The `report` example is sufficient if the only change is the loader. Replacing it with a service class solely to store one value adds ceremony with little benefit.

### 4.2 Constructor injection

When several operations share a stable collaborator, or a service must always possess one, require it when constructing the object. Save `constructor_demo.py`:

```python
# constructor_demo.py
from collections.abc import Callable


class ReportService:
    def __init__(self, load: Callable[[], tuple[int, ...]]) -> None:
        self._load = load

    def run(self) -> int:
        return sum(self._load())


if __name__ == "__main__":
    first = ReportService(lambda: (2, 3))
    second = ReportService(lambda: (9,))
    print(first.run(), second.run(), first.run())
```

Expected `python constructor_demo.py`: `5 9 5`. The `self._load` field holds the supplied callable; `run` uses the same stored reference each time. The leading underscore communicates internal usage, not enforced privacy. The objects have independent references here, but if both loaders close over the same mutable list their behavior may still be coupled. A required constructor argument makes a missing collaborator fail at construction through ordinary argument checking. Passing an incompatible object is still possible at runtime; a type checker and contract tests address different parts of that risk.

### 4.3 Method or function-call injection

A collaborator that changes per operation can instead be a method parameter (`run(emit)`). For example, a job may reuse its source configuration but emit a result to different destinations. Be explicit about whether the dependency is optional and whether changing it during the object's lifetime is supported. Setter injection is possible, but it can produce a temporarily incomplete object or allow a collaborator to change unexpectedly. Prefer a constructor for required stable collaborators and a method argument for genuinely per-call needs. Avoid a mutable public setter without a lifecycle reason.

### 4.4 Factory-based dependency creation

A factory creates an object or managed resource when requested. Inject an already constructed object when you need one instance; inject a factory when the consumer must legitimately choose when to acquire a fresh instance. A factory contract should specify parameters, freshness, failure behavior and ownership. A function that always returns a cached object is not a fresh-instance factory just because its name says `make`.

A factory may also stay at the composition root and be called there; this is often simpler than injecting the factory into a service. For example, the CLI parses the source type, calls a trusted factory and supplies the resulting object. Distinguish **factory-based assembly** from **factory injection**: the latter passes the creation operation itself. This lesson uses both forms; formal creational patterns are covered in 16.06.

### 4.5 Interface-based injection

A protocol expresses the shape needed by a consumer. It is appropriate when collaborators naturally have methods or state and there are multiple meaningful implementations (including a real dependency and a useful test double). Keep it as narrow as the consumer's needs. Do not require `connect()`, `configure()`, `close()` and `get_metrics()` on a read-only port unless the use case genuinely owns those responsibilities.

`typing.Protocol` supports structural compatibility for static checking. Classes need not explicitly inherit it to conform. A compatible method signature alone does not establish correct units, mutation behavior, exception semantics or resource safety. A runtime-checkable protocol, if used, does not validate those properties or fully check signatures. The guided lab deliberately uses an ordinary protocol without runtime-checkable decoration. We use explicit value validation for incoming data and tests for the collaboration contract rather than runtime introspection to pretend the contract is proven.

## 5. Composition roots, configuration and manual wiring

A **composition root** is the application-specific place (or a small set of startup entry points) where the object graph is assembled. It knows concrete adapters, configuration and execution environment; a reusable application component should not need those decisions. In the previous inventory example, `__main__.py` created `FileStore` and passed it to `ReservationService`. We now make selection and resource scope explicit.

A reasonable assembly workflow:

1. Parse arguments or approved configuration; validate the choices and required fields before acquiring resources.
2. Select a concrete implementation from a fixed set; do not use arbitrary class names or module paths from user input.
3. Acquire resources with a clearly named owner and scope.
4. Construct the consumer with its required collaborator(s).
5. Run the use case, handle only expected boundary failures and release owned resources even if execution fails.

Configuration is data describing choices, not a global registry of executable behavior. Passing a complete application settings object everywhere can give components access to unrelated settings and secrets. Prefer giving the factory the configuration it needs, the consumer the dependency it needs, and pure functions their values. CLI strings such as `file` should not leak into policy functions as provider selection logic.

A composition root can be an ordinary `main()` function. The small `with` block that selects and opens the resource can be extracted if it needs tests or reuse. No auto-discovery, decorators that register services, reflection, package installation or container configuration is needed for this example. Do not move business rules into startup merely because startup knows about all parts.

## 6. Lifetime, ownership and resource boundaries

**Lifetime** is the period a particular instance is usable. **Scope** describes when it is created and shared. **Ownership** identifies who must release it. Injection supplies a reference; it does not transfer ownership unless the contract explicitly says so.

| Lifetime choice | Example | Benefit | Risk / obligation |
|---|---|---|---|
| Per call / transient | A fresh file handle for each report | Isolates cursor and failure state | Repeated setup cost; close each one |
| Per job / request | A source used within one batch execution | Shared within one bounded workflow | Must not escape after the scope ends |
| Application-scoped | A reusable, explicitly owned client | May amortize connection setup | Synchronization, health, shutdown and state isolation must be considered |
| Caller-owned borrowed object | A stream passed into a reader | Makes ownership clear | Consumer must not close it or use it beyond the caller's scope |

An application-scoped instance is not necessarily a Singleton pattern. A shared reference in one process says nothing about other processes, interpreters, replicas or threads. An injected dependency is not automatically thread-safe. Never use DI as evidence of concurrency safety.

### 6.1 A resource is different from a configuration value

A `Path` is just a description of a filesystem location. Opening it returns a file resource; its cursor moves when you read. A reader borrowing that file can parse it, but if it closes the file, other borrowers may fail. Conversely, if nobody closes it, file handles can accumulate. Establish an explicit ownership rule: the creator or its designated lifecycle manager closes it; borrowers do not close it and may not outlive its scope. Some APIs deliberately transfer ownership, but that must be documented and tested.

### 6.2 Cleanup with context managers

A `with` statement calls the context-manager entry and exit operations. If entry succeeds, exit is invoked when the body finishes, including normal exception unwinding. A context manager can suppress exceptions if it chooses; our managed source will not deliberately suppress them. `@contextmanager` turns a single-yield generator function into a context-manager factory: statements before the yield acquire resources, the yield supplies the resource, and `finally` or nested `with` handles release. Do not catch and ignore an exception around `yield`. A generator context-manager instance is generally single-use; call the factory again for a new scope. If acquisition itself raises, there may be no successfully entered context to exit; use nested contexts or `ExitStack` when acquiring multiple resources so earlier successful acquisitions are released. No local cleanup mechanism guarantees execution after a hard process kill, power loss or arbitrary native crash.

### 6.3 Failure flow and resource responsibility

```text
parse/validate configuration
     |
     +-- invalid --> error; no resource opened
     v
enter managed source
     |
     +-- open failure --> error; no job started
     v
run job: read -> validate/calculate -> emit
     |
     +-- read / validation / emit failure
     |             |
     v             v
exit scope <-------+
     |
return result OR propagate failure
```

A successful read and calculation do not make output delivery atomic. If a sink writes part of a result and then fails, cleanup still closes the source but cannot undo the external effect. Do not automatically retry a sink unless its semantics permit it; retries, idempotency and production reliability are later topics. Test the failure paths you actually own.

## 7. Guided practical coding — a configurable batch report

**Purpose:** Replace hidden global source access with a typed dependency, manually select memory or file implementations, inject a per-call output callable, verify real behavior and resource cleanup. **Difficulty:** intermediate. Prerequisites and environment are in §1. The only tools are Python 3.13 and a text editor; `unittest` is included. Use a fresh scratch directory. This is not an addition to the official curriculum tree.

### 7.1 Requirements and independently specified behavior

The report sums nonnegative integer counts for a small synthetic batch. Counts may be supplied by memory (fixed demo fixture `(2, 3)`) or a trusted UTF-8 text file containing whitespace-separated ASCII decimal tokens. One job consumes a source at most once. Source selection happens before the job runs; the same application code works with either provider.

| ID | Requirement / contract | Expected result |
|---|---|---|
| R1 | `total` accepts a tuple of at most 1,000 exact integers in [0, 1,000,000] | `(2, 3)` → 5; `()` → 0; `(1_000_000,)` → 1,000,000 |
| R2 | Reject non-tuples, bool, floats, negative or out-of-range numbers, too many counts | `ValueError`; no output delivery |
| R3 | File text ≤ 8,000 decoded characters; tokens 1–7 ASCII decimal digits, whitespace separated | `2\n3\n` → 5; `-1`, `+1`, `3.0`, `abc` rejected; empty text → 0 |
| R4 | Source `read()` called once per job invocation; returns a tuple or propagates a failure | No delivery if read fails; no retry |
| R5 | Output callable receives one integer on success, returns `None` by contract | Capture with `list.append`; return same total; sink failure propagates |
| R6 | Valid configuration: `memory` without path or `file` with a `Path`; other combinations rejected | No resource acquisition for invalid mode/config |
| R7 | Factory owns the opened stream; reader borrows it | Close on normal exit, parse/domain/sink failure; never use after scope |
| R8 | CLI: memory or file via explicit options; expected errors reported without leaking raw input or paths | Success exit 0; argument/validation failure 2; ordinary I/O failure 1 |
| R9 | Domain has no adapter/configuration dependencies; imports alone do not read files or emit output | Quiet import; same job source for both modes |

Input assumptions: ASCII digits may include leading zeros (at most seven characters); whitespace is recognized using Python's `str.split()` without an explicit separator, so whitespace itself need not be ASCII. Text length is measured in decoded characters, not raw bytes. The reader performs a bounded read and parses only that text; it is not designed for arbitrary streams, adversarial paths or streaming multi-gigabyte data. An invalid UTF-8 file raises `UnicodeDecodeError`, a `ValueError` subclass. A `bool` is an `int` subclass in Python, so the domain deliberately uses exact-type validation to reject it. This is a teaching contract, not a universal policy for all numeric types. A sink that returns something else violates its contract; the example does not inspect its return value because it is unused. A failed sink may have already caused an effect. The same source object is not promised reusable; request a new source per job. The memory provider can be reused safely with immutable tuples, but callers cannot assume the stronger guarantee for every provider.

### 7.2 Create the scratch layout

```text
scratch-di/
├── first_report.py
├── constructor_demo.py
├── didemo/
│   ├── __init__.py
│   ├── domain.py
│   ├── application.py
│   ├── adapters.py
│   ├── wiring.py
│   └── __main__.py
├── tests/
│   └── test_di.py
├── demo.py
└── factory_demo.py
```

Create the directories and files with a local editor. Each following code block's first comment identifies its relative path. Do not overwrite an existing curriculum file. The simple flat scratch package intentionally avoids installation, `pyproject.toml` and packaging complexity; package-engineering lessons own that workflow. Execute from the scratch root.

### 7.3 Pure domain calculation

```python
# didemo/__init__.py
"""Small local teaching package for dependency injection."""
```

```python
# didemo/domain.py
MAX_COUNTS = 1_000
MAX_COUNT = 1_000_000


def total(counts: tuple[int, ...]) -> int:
    """Sum a bounded tuple of exact nonnegative integers."""
    if type(counts) is not tuple or len(counts) > MAX_COUNTS:
        raise ValueError("invalid count collection")
    if any(type(n) is not int or not 0 <= n <= MAX_COUNT for n in counts):
        raise ValueError("invalid count value")
    return sum(counts)
```

The domain owns what a valid count means. `any` stops at the first invalid count; `sum` runs only if validation succeeds. The pure function returns an integer, has no file or output effects, and depends only on the input and fixed rule constants. Validation uses explicit exceptions rather than `assert`, which may be removed under optimized execution. There is no separate interface for a single stable pure calculation. A range maximum is a requirement; it is not a Python limitation.

### 7.4 Application: the consumer-owned contract

```python
# didemo/application.py
from collections.abc import Callable
from typing import Protocol

from didemo.domain import total


class NumberSource(Protocol):
    def read(self) -> tuple[int, ...]:
        """Read one batch; may raise an input or I/O error."""
        ...


class ReportJob:
    def __init__(self, source: NumberSource) -> None:
        self._source = source

    def run(self, emit: Callable[[int], None]) -> int:
        """Read once, calculate, deliver once on success; propagate failures."""
        result = total(self._source.read())
        emit(result)
        return result
```

The consumer owns the port because it defines precisely what it needs. `ReportJob` does not import the concrete file or memory classes, does not open resources, and does not close the borrowed source. Constructor injection supplies the stable source; method-parameter injection supplies the sink for this invocation. The annotation `Callable[[int], None]` describes the expected signature, not enforced behavior. `print` and `list.append` can both serve as sinks for this use; neither requires an adapter class. `result` exists only after read and validation complete, so a source failure cannot reach `emit`. There is no hidden `try/except` returning zero on failure: zero is a valid total, not a failure sentinel.

### 7.5 Infrastructure: real and in-memory providers

```python
# didemo/adapters.py
from typing import TextIO

MAX_TEXT = 8_000


class MemorySource:
    def __init__(self, counts: tuple[int, ...]) -> None:
        self._counts = counts

    def read(self) -> tuple[int, ...]:
        return self._counts


class TextSource:
    """Borrow an open text stream; read one batch from its current cursor."""

    def __init__(self, stream: TextIO) -> None:
        self.stream = stream

    def read(self) -> tuple[int, ...]:
        text = self.stream.read(MAX_TEXT + 1)
        if len(text) > MAX_TEXT:
            raise ValueError("count text too long")
        tokens = text.split()
        if any(
            not token.isascii() or not token.isdecimal() or len(token) > 7
            for token in tokens
        ):
            raise ValueError("invalid count token")
        return tuple(int(token) for token in tokens)
```

`MemorySource` provides data without a file. `TextSource` translates a text representation into a tuple; the domain validates numeric meaning. The adapter accepts a stream rather than choosing a filename or opening it internally. The file's cursor advances; a second read may produce an empty tuple. The contract restricts a source to one read per job scope; do not silently treat a consumed source as a fresh one. The `stream` field is public in this local demo to make lifecycle tests observable; an application need not expose such a field in a public library. `TextSource` neither opens nor closes the stream, so its ownership stays with the caller. Its protocol compatibility is structural; it imports neither the application nor the concrete root. Invalid tokens fail before integer conversion; the seven-character cap limits conversion work. The application still validates numeric range and tuple size (even when an alternative provider supplies a tuple directly).

### 7.6 Wiring: configuration, resource factory and composition

```python
# didemo/wiring.py
from collections.abc import Callable, Iterator
from contextlib import AbstractContextManager, contextmanager
from dataclasses import dataclass
from pathlib import Path

from didemo.adapters import MemorySource, TextSource
from didemo.application import NumberSource, ReportJob


@dataclass(frozen=True)
class Config:
    mode: str
    path: Path | None = None

    def __post_init__(self) -> None:
        if self.mode == "memory" and self.path is None:
            return
        if self.mode == "file" and isinstance(self.path, Path):
            return
        raise ValueError("choose memory without path or file with path")


@contextmanager
def open_source(config: Config) -> Iterator[NumberSource]:
    """Yield one source per scope; close only resources opened here."""
    if config.mode == "memory":
        yield MemorySource((2, 3))
        return
    path = config.path
    if config.mode != "file" or path is None:
        raise ValueError("invalid source configuration")
    with path.open("r", encoding="utf-8") as stream:
        yield TextSource(stream)


def run_job(config: Config, emit: Callable[[int], None]) -> int:
    with open_source(config) as source:
        return ReportJob(source).run(emit)


def run_with_factory(
    factory: Callable[[], AbstractContextManager[NumberSource]],
    emit: Callable[[int], None],
) -> int:
    """Alternative for a caller that supplies managed creation behavior."""
    with factory() as source:
        return ReportJob(source).run(emit)
```

`Config` is a small immutable-by-convention dataclass with a generated constructor and explicit `__post_init__` validation. `frozen=True` prevents ordinary field assignment; it is not a deep immutability or security guarantee. The path value does not open a file. A path must be a `Path` object when using the programmatic configuration interface. `open_source` creates the provider at context entry and yields it to the caller. The file is opened read-only using UTF-8, and the nested `with` closes it when the context exits. Returning from `run_job` inside the `with` still exits the context before the return reaches the caller. If `emit` raises, the context unwinds and closes the resource; the original error normally propagates unless cleanup itself raises. The caller owns the supplied sink and any resources behind it.

`run_job` is the simplest selected design for two known modes. `run_with_factory` is a comparison implementation for an explicit requirement to choose a new managed provider per call, or for a scheduler that receives a creation operation. It is not an extra layer required by the CLI. The annotation describes a no-argument callable returning an `AbstractContextManager` of `NumberSource`; it expects a new enterable context per call. A lambda closing over `config` can bind the parameters without opening the resource prematurely. Avoid passing `open_source(config)` instead of the callable: it is a context-manager instance, not a factory, and is not safely reusable.

### 7.7 Presentation entry point

```python
# didemo/__main__.py
import argparse
import sys
from pathlib import Path

from didemo.wiring import Config, run_job


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Report synthetic counts")
    parser.add_argument("--source", choices=("memory", "file"), required=True)
    parser.add_argument("--path", type=Path)
    args = parser.parse_args(argv)
    try:
        config = Config(args.source, args.path)
        run_job(config, print)
    except ValueError:
        print("invalid configuration or count data", file=sys.stderr)
        return 2
    except OSError:
        print("I/O failed", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Only the entry point maps expected errors into messages and exit statuses. Argparse itself exits with status 2 on argument errors and status 0 for help; `main()` returns status codes for the handled application failures. `UnicodeDecodeError` maps to invalid data through `ValueError`. Unexpected programming defects, such as a missing method, are not disguised as valid reports. This small CLI uses generic messages for expected errors; argparse's own syntax diagnostics may echo invalid arguments, so do not pass secrets as CLI arguments. A failure of stderr itself or a shutdown-time buffered-output failure is outside the teaching contract; a real CLI needs an explicit output/flush and error policy. Importing the module only defines `main` and loads its dependencies, not the CLI invocation.

### 7.8 Run the memory and real-file paths

From the scratch root run `python -m didemo --source memory`. Expected stdout: `5`; exit 0. Run `python -m didemo --source file` (no path). Expected stderr: `invalid configuration or count data`; exit 2. For a real-file success/failure/cleanup demonstration use this complete script; the temporary directory prevents accidental overwrite of existing data.

```python
# demo.py
from pathlib import Path
from tempfile import TemporaryDirectory

from didemo.adapters import TextSource
from didemo.application import ReportJob
from didemo.wiring import Config, open_source, run_job


def main() -> None:
    received: list[int] = []
    with TemporaryDirectory() as folder:
        path = Path(folder) / "counts.txt"
        path.write_text("2\n3\n", encoding="utf-8")
        config = Config("file", path)
        print("total:", run_job(config, received.append))
        print("delivered:", received)
        with open_source(config) as source:
            if not isinstance(source, TextSource):
                raise RuntimeError("expected text source")
            print("open during scope:", not source.stream.closed)
            ReportJob(source).run(received.append)
        print("closed after scope:", source.stream.closed)
        path.write_text("bad\n", encoding="utf-8")
        try:
            run_job(config, received.append)
        except ValueError:
            print("invalid data rejected; delivered:", received)


if __name__ == "__main__":
    main()
```

Run `python demo.py`. Expected output:

```text
total: 5
delivered: [5]
open during scope: True
closed after scope: True
invalid data rejected; delivered: [5, 5]
```

To try the CLI file route directly, create a new local scratch file `counts.txt` with two lines `2` and `3` in your editor (do not overwrite another file). Then run `python -m didemo --source file --path counts.txt`. Expect `5`, exit 0. Change the scratch contents to `bad` and expect exit 2 and the invalid-data diagnostic. Select a known nonexistent scratch path and expect exit 1 and `I/O failed`. On POSIX a shell can display the preceding exit status with `echo $?`; PowerShell uses `$LASTEXITCODE` for native commands. Remove only your own scratch fixture after use or use the temporary-directory script instead.

### 7.9 Trace the execution and change impact

For the memory case, predict each step before checking the code:

| Step | Active component | Data or reference | Effect |
|---|---|---|---|
| 1 | CLI | mode `memory` | validate Config |
| 2 | root | managed source context | create MemorySource |
| 3 | constructor | source object | store reference |
| 4 | job | `source.read()` | obtain `(2, 3)` |
| 5 | domain | `(2, 3)` | validate and calculate 5 |
| 6 | job | `emit(5)` | send integer to sink |
| 7 | root | exit context | no file to close |

For `file`, step 2 opens the stream, step 4 parses it and step 7 closes it. Steps 3, 5 and 6 do not change. The domain and application source stay unchanged when we choose the alternate provider; the root is intentionally allowed to vary. Do not claim that adding any new source requires zero changes everywhere: the factory may need a new branch and configuration policy, and the new adapter must meet the same contract.

### 7.10 Actual factory injection: fresh scope per invocation

Save this alternative caller as `factory_demo.py`. It shows when passing the creation operation is useful, instead of handing a long-lived reader to multiple batch executions.

```python
# factory_demo.py
from contextlib import AbstractContextManager
from pathlib import Path
from tempfile import TemporaryDirectory

from didemo.application import NumberSource
from didemo.wiring import Config, open_source, run_with_factory


def main() -> None:
    with TemporaryDirectory() as folder:
        path = Path(folder) / "counts.txt"
        path.write_text("2 3", encoding="utf-8")
        config = Config("file", path)
        received: list[int] = []

        def factory() -> AbstractContextManager[NumberSource]:
            return open_source(config)

        run_with_factory(factory, received.append)
        path.write_text("9", encoding="utf-8")
        run_with_factory(factory, received.append)
        print(received)


if __name__ == "__main__":
    main()
```

Expected `python factory_demo.py`: `[5, 9]`. Each invocation enters a new context and opens a new file; the second read starts at a fresh cursor. This design is justified only when the caller needs to supply creation behavior. Otherwise use the simpler `run_job`. The nested factory is annotated with `AbstractContextManager[NumberSource]` so the callable contract is visible at both the producer and consumer. The optional factory path is separate from CLI selection so you can compare the two implementations.

## 8. Testing: verify substitution, failure and cleanup

### 8.1 Test doubles and real adapters

A test double is a controlled replacement used during testing. A stub supplies a prepared result; a fake implements useful behavior using a simpler mechanism (e.g., in-memory storage); a spy records observations; mocks can enforce interaction expectations. These roles can overlap. A memory source is also a legitimate real provider for an in-memory mode. Use small concrete doubles to test the application, and a real file in a temporary directory to test the infrastructure. A mock that simply returns the total you expect is not a test of the real calculation. Avoid patching a dependency that is already injectable. Only assert interaction counts when they are part of the behavioral contract, such as the one-read and one-delivery policy here.

The following tests establish expected values independently of the implementation. They intentionally exercise invalid data (including values that violate annotations), error propagation, lifecycle and CLI composition. A static checker may report deliberately invalid test fixtures; do not weaken production annotations or globally suppress diagnostics. Keep negative-runtime fixtures separate or use a narrow documented suppression if your approved checker policy requires it.

```python
# tests/test_di.py
import contextlib
import io
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

from didemo.adapters import MAX_TEXT, MemorySource, TextSource
from didemo.application import ReportJob
from didemo.domain import total
from didemo.wiring import Config, open_source, run_job, run_with_factory


class CountingSource:
    def __init__(self, counts: tuple[int, ...]) -> None:
        self.counts = counts
        self.calls = 0

    def read(self) -> tuple[int, ...]:
        self.calls += 1
        return self.counts


class FailingSource:
    def read(self) -> tuple[int, ...]:
        raise OSError("synthetic read failure")


def failing_sink(result: int) -> None:
    raise RuntimeError("synthetic delivery failure")


class DomainTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(total((2, 3)), 5)

    def test_empty_and_zero(self):
        self.assertEqual(total(()), 0)
        self.assertEqual(total((0,)), 0)

    def test_upper_bound(self):
        self.assertEqual(total((1_000_000,) * 1_000), 1_000_000_000)

    def test_invalid_values(self):
        for bad in ((-1,), (1_000_001,), (True,), (1.5,), ("2",)):
            with self.subTest(bad=bad), self.assertRaises(ValueError):
                total(bad)

    def test_invalid_collection(self):
        with self.assertRaises(ValueError):
            total([2, 3])
        with self.assertRaises(ValueError):
            total((0,) * 1_001)


class JobTests(unittest.TestCase):
    def test_one_read_one_delivery(self):
        source = CountingSource((2, 3))
        seen: list[int] = []
        self.assertEqual(ReportJob(source).run(seen.append), 5)
        self.assertEqual(source.calls, 1)
        self.assertEqual(seen, [5])

    def test_zero_delivered(self):
        seen: list[int] = []
        self.assertEqual(ReportJob(MemorySource(())).run(seen.append), 0)
        self.assertEqual(seen, [0])

    def test_independent_instances(self):
        seen: list[int] = []
        ReportJob(MemorySource((9,))).run(seen.append)
        ReportJob(MemorySource((2, 3))).run(seen.append)
        self.assertEqual(seen, [9, 5])

    def test_read_failure(self):
        seen: list[int] = []
        with self.assertRaises(OSError):
            ReportJob(FailingSource()).run(seen.append)
        self.assertEqual(seen, [])

    def test_domain_failure(self):
        seen: list[int] = []
        with self.assertRaises(ValueError):
            ReportJob(MemorySource((-1,))).run(seen.append)
        self.assertEqual(seen, [])

    def test_sink_failure_propagates(self):
        source = CountingSource((2, 3))
        with self.assertRaisesRegex(RuntimeError, "delivery"):
            ReportJob(source).run(failing_sink)
        self.assertEqual(source.calls, 1)


class AdapterTests(unittest.TestCase):
    def test_same_contract(self):
        with io.StringIO("2\n3\n") as stream:
            for source in (MemorySource((2, 3)), TextSource(stream)):
                with self.subTest(source=type(source).__name__):
                    self.assertEqual(source.read(), (2, 3))
            self.assertFalse(stream.closed)
        self.assertTrue(stream.closed)

    def test_token_rules(self):
        for text in ("-1", "+1", "3.0", "abc", "１２", "00000001"):
            with self.subTest(text=text), io.StringIO(text) as stream:
                with self.assertRaises(ValueError):
                    TextSource(stream).read()

    def test_text_boundary(self):
        with io.StringIO(" " * MAX_TEXT) as stream:
            self.assertEqual(TextSource(stream).read(), ())
        with io.StringIO(" " * (MAX_TEXT + 1)) as stream:
            with self.assertRaises(ValueError):
                TextSource(stream).read()

    def test_empty_leading_zeros_and_whitespace(self):
        with io.StringIO("") as stream:
            self.assertEqual(TextSource(stream).read(), ())
        with io.StringIO("0002\t3\n") as stream:
            self.assertEqual(TextSource(stream).read(), (2, 3))


class WiringTests(unittest.TestCase):
    def setUp(self):
        folder = tempfile.TemporaryDirectory()
        self.addCleanup(folder.cleanup)
        self.path = Path(folder.name) / "counts.txt"
        self.path.write_text("2\n3\n", encoding="utf-8")

    def test_config_rejects_invalid_combinations(self):
        for mode, path in (("other", None), ("file", None), ("memory", self.path)):
            with self.subTest(mode=mode), self.assertRaises(ValueError):
                Config(mode, path)

    def test_real_file_and_memory(self):
        seen: list[int] = []
        self.assertEqual(run_job(Config("memory"), seen.append), 5)
        self.assertEqual(run_job(Config("file", self.path), seen.append), 5)
        self.assertEqual(seen, [5, 5])

    def test_close_on_success(self):
        with open_source(Config("file", self.path)) as source:
            if not isinstance(source, TextSource):
                self.fail("wrong source selected")
            self.assertFalse(source.stream.closed)
            self.assertEqual(source.read(), (2, 3))
        self.assertTrue(source.stream.closed)

    def test_close_on_parse_failure(self):
        self.path.write_text("bad", encoding="utf-8")
        seen: list[int] = []
        with self.assertRaises(ValueError):
            with open_source(Config("file", self.path)) as source:
                if not isinstance(source, TextSource):
                    self.fail("wrong source selected")
                ReportJob(source).run(seen.append)
        self.assertTrue(source.stream.closed)
        self.assertEqual(seen, [])

    def test_close_on_domain_failure(self):
        self.path.write_text("1000001", encoding="utf-8")
        with self.assertRaises(ValueError):
            with open_source(Config("file", self.path)) as source:
                if not isinstance(source, TextSource):
                    self.fail("wrong source selected")
                ReportJob(source).run(lambda n: self.fail("unexpected delivery"))
        self.assertTrue(source.stream.closed)

    def test_close_on_sink_failure(self):
        with self.assertRaises(RuntimeError):
            with open_source(Config("file", self.path)) as source:
                if not isinstance(source, TextSource):
                    self.fail("wrong source selected")
                ReportJob(source).run(failing_sink)
        self.assertTrue(source.stream.closed)

    def test_missing_file_no_delivery(self):
        seen: list[int] = []
        with self.assertRaises(FileNotFoundError):
            run_job(Config("file", self.path.with_name("missing.txt")), seen.append)
        self.assertEqual(seen, [])

    def test_invalid_utf8(self):
        self.path.write_bytes(b"\xff")
        seen: list[int] = []
        with self.assertRaises(UnicodeDecodeError):
            run_job(Config("file", self.path), seen.append)
        self.assertEqual(seen, [])

    def test_fresh_factory_scopes(self):
        events: list[str] = []
        seen: list[int] = []

        @contextlib.contextmanager
        def factory():
            events.append("enter")
            try:
                yield MemorySource((2, 3))
            finally:
                events.append("exit")

        self.assertEqual(run_with_factory(factory, seen.append), 5)
        self.assertEqual(run_with_factory(factory, seen.append), 5)
        self.assertEqual(events, ["enter", "exit", "enter", "exit"])
        self.assertEqual(seen, [5, 5])
        with self.assertRaises(RuntimeError):
            run_with_factory(factory, failing_sink)
        self.assertEqual(events[-2:], ["enter", "exit"])


class CliTests(unittest.TestCase):
    def invoke(self, *args: str):
        return subprocess.run(
            [sys.executable, "-m", "didemo", *args],
            capture_output=True, text=True, timeout=10, check=False,
        )

    def test_memory(self):
        result = self.invoke("--source", "memory")
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "5\n", ""))

    def test_bad_config(self):
        result = self.invoke("--source", "file")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("invalid configuration", result.stderr)

    def test_real_file_then_failure(self):
        with tempfile.TemporaryDirectory() as folder:
            path = Path(folder) / "counts.txt"
            path.write_text("9", encoding="utf-8")
            args = ("--source", "file", "--path", str(path))
            result = self.invoke(*args)
            self.assertEqual((result.returncode, result.stdout), (0, "9\n"))
            path.write_text("bad", encoding="utf-8")
            result = self.invoke(*args)
            self.assertEqual((result.returncode, result.stdout), (2, ""))
            self.assertIn("invalid configuration", result.stderr)

    def test_missing_file(self):
        with tempfile.TemporaryDirectory() as folder:
            result = self.invoke("--source", "file", "--path", str(Path(folder) / "missing"))
        self.assertEqual((result.returncode, result.stdout), (1, ""))
        self.assertIn("I/O failed", result.stderr)

    def test_import_quiet(self):
        result = subprocess.run(
            [sys.executable, "-c", "import didemo.__main__; import didemo.application"],
            capture_output=True, text=True, timeout=10, check=False,
        )
        self.assertEqual((result.returncode, result.stdout, result.stderr), (0, "", ""))
```

### 8.2 Run the suite and interpret results

Run `python -m unittest discover -s tests -v`. Discovery searches the `tests` directory for test modules; `-v` lists each test method. Run from the scratch root to make `didemo` importable. Expected result: 29 test methods pass (subtests are additional checks inside methods). `unittest` returns a nonzero exit status on failures. `python -O -m unittest discover -s tests -v` is an optional check of the parent interpreter's optimized mode; child CLI subprocesses use their own default options in this suite. This does not establish cross-platform compatibility or production readiness.

If Ruff and mypy are already approved and available, run `ruff check didemo` and `mypy didemo`; record versions and actual diagnostics. The examples use no external dependencies, so these checks are optional teaching enhancements, not a reason to install unreviewed software. Do not suppress a real error. Type hints and test results answer different questions. The CLI tests use genuine subprocesses, bounded by a timeout; no network service is needed. A quiet import checks observed output, not the absence of every possible side effect.

### 8.3 Map behavior to independent test oracles

| Requirement | Tests / demonstration | Why it matters |
|---|---|---|
| R1–R2 | DomainTests | Valid, empty, boundary and invalid data; exact arithmetic |
| R3 | AdapterTests, invalid UTF-8 | Real parsing and bounded input, not a mocked parser |
| R4–R5 | JobTests | One read and one delivery; no sink on source/domain error; propagation |
| R6 | WiringTests.test_config_rejects_invalid_combinations | Invalid options fail before factory acquisition |
| R7 | WiringTests close-on-success/failure and fresh scopes | Actual opened stream closure; fake context checks ordering |
| R8 | CliTests | Real composition and exit codes |
| R9 | Inspect imports and quiet import test | Source graph and execution checked separately |

For the graph, inspect `domain.py` (no imports), `application.py` (only domain plus standard library), `adapters.py` (only standard library), `wiring.py` (adapters and application) and `__main__.py` (wiring). Compare with §3.1. No automatic import-policy checker is required here; the previous lessons taught that technique. Manual inspection or an AST-based check of these known files can verify static edges; it cannot prove behavior or detect every dynamic dependency. Record the distinction.

### 8.4 Guided defect detection and recovery

After the correct suite passes, create a backup of `didemo/application.py` in your scratch area (outside the import package). In the scratch implementation only, replace `emit(result)` with `emit(0)`. Predict which tests should fail. The total returned by the method is still correct, so a test that checks only the return value could miss this error. Run the exact same suite. At least the `test_one_read_one_delivery` assertion must fail because `[0]` is not `[5]`; CLI and real-file delivery tests should also detect incorrect output. Restore the original source from your backup, compare the changed line and rerun. Keep tests unchanged.

Second experiment: in `wiring.py`, temporarily change the file branch to open the stream without a context and yield `TextSource(stream)`, removing the nested `with` and its cleanup. Keep the test suite unchanged. The cleanup assertions should detect open handles; depending on reference lifetime Python may emit resource warnings. Run only in a disposable directory; restore immediately and close any handles you retained interactively. A failure from the deliberately defective version is expected evidence of defect detection, not a successful implementation. The goal is to learn that resource cleanup cannot be assumed merely because a successful output was printed.

### 8.5 Debugging workflow and guided acceptance

For a failure: reproduce the smallest case; record interpreter, command, inputs, expected and actual; read traceback from the failing operation; classify as assembly, contract, data, resource or sink failure; inspect the object actually supplied and its ownership; write an independent failing test before fixing; apply the smallest change; rerun relevant tests and then all tests. Do not replace exceptions with `return 0` or delete an assertion to make a dashboard green.

Acceptance: demonstrate the baseline and alternative providers; prove unchanged policy and application code across selection; show the normal and negative cases, real file closure and restored suite; explain both source and runtime relationships; explain why a factory is not necessary for a single object; record your own evidence. The guided implementation is an educational scaffold, not an independent solution.

## 9. Advanced engineering judgment: when not to inject

### 9.1 Compare the simplest viable alternatives

| Choice | Use when | Cost / downside |
|---|---|---|
| Direct pure function | The input is already available and computation is stable | Caller handles acquisition; no collaborator lifecycle inside function |
| Direct internal helper | Implementation is cohesive, deterministic, cheap and unlikely to vary | Changing it requires editing consumer; often fine |
| Callable parameter | A single behavioral seam varies or needs controlled execution | Extra call and parameter; behavior contract must be communicated |
| Constructor injection of a concrete object | Stable collaborator, little need to generalize | Consumer may know a particular class or semantics |
| Constructor injection with narrow protocol | Multiple implementations or dependency direction matters | Interface and contract tests must be maintained |
| Root-managed context factory | Resource ownership and selection belong to startup/use-case boundary | Extra scope and explicit configuration validation |
| Injected managed factory | The caller must supply creation behavior and repeated fresh scopes | More indirection; caller must obey factory contract |
| DI container | A genuinely large graph with demonstrable repetitive assembly or scoping problems | Registration rules, startup/runtime resolution errors, framework dependence and debugging cost |

A container can automate wiring; it does not solve incorrect contracts or lifetime design. Some frameworks have explicit scoping and validation, others do not. A container is not required to implement DI. Use it only when measured maintenance or integration needs justify the extra mechanism. This lesson does not teach a container API or introduce a dependency solely to show one.

### 9.2 Anti-patterns and their corrections

| Smell | Why it hurts | Minimal correction |
|---|---|---|
| `source=FileSource()` as a default argument | Construction occurs when the function definition executes, not per call; may share state or acquire resources at import | Require a supplied source or choose it at the root |
| Global `CLIENT` or service locator | Hidden requirements and shared state | Explicitly pass the actual client or narrow callable |
| `if not source: source = default` | Valid falsey collaborator may be replaced unexpectedly | Require dependency; if optional by design, check `is None` |
| A protocol per class, no variation | More files and names without a real boundary | Use a concrete class or function until pressure exists |
| A service that creates its own concrete provider inside `run()` | Hides setup and failures; makes substitution hard | Construct at caller; pass instance or justified factory |
| Passing a whole container to every object | Exposes unrelated capabilities and hides actual dependencies | Pass the specific collaborator(s) |
| Long-lived consumer stores a short-lived stream | Use-after-close or stale cursor | Align scope; acquire per job; do not retain borrowed resources |
| Closing a borrowed stream in a service | Breaks other consumers, possibly double-close | Close in the documented owner |
| Catch-all exceptions producing zero | Makes a real failure indistinguishable from valid empty input | Propagate named failures and map them at an appropriate boundary |
| Mock all behavior | Passing tests may merely repeat the implementation's expectations | Use real pure functions and real local adapter tests |

For default parameters, recall Module 04: default expressions are evaluated when a function is defined. The issue is not that every default is bad; a fixed immutable value can be appropriate. A callable default such as `loader=load_counts` captures that function reference at definition time. Reassigning the name later will not change the already bound default; the function itself might still consult mutable globals. Prefer a required argument when the dependency is significant and variation should be explicit.

### 9.3 Lifetime mismatch and sharing

Imagine an application-level job holding a file reader created within a request scope. After the scope closes, the reader is still referenced but unusable. Object lifetime in memory and external resource validity differ. A garbage collector is not a substitute for a deterministic resource owner. Similarly, sharing a mutable in-memory adapter across tests may preserve state across runs. Build a fresh instance in each independent test unless sharing is the very property being tested. A cached provider factory is not guaranteed fresh; document identity and state semantics. Thread safety and multiprocess ownership need explicit later design.

### 9.4 Performance and cost reasoning

For `n` counts, the pure domain validation and sum are O(n) time and O(1) auxiliary space relative to the already supplied tuple (integer arithmetic is bounded by our data constraints). For `m` decoded characters, parsing/splitting is O(m) time and O(m + n) auxiliary space for text/tokens/tuple under bounded integer token length; both m and n are constrained by the teaching contract. The adapter may create up to a bounded number of tokens before domain rejects too many counts. File I/O, OS buffering and decoder behavior add real costs not captured by operation counts. The injection itself adds reference storage and ordinary call indirection, not a new asymptotic cost for the calculation. Do not claim performance improvement without measurement. Opening a client per operation may be slower than reuse, while reuse may create contention or lifecycle hazards. Use a small direct design first, profile later when a real bottleneck exists (Module 21).

### 9.5 Decision note (practice, not the formal ADR template)

Context: report must support a real local file and in-memory input with the same calculation, deterministic tests and closure after failure. Alternatives: pass values only; use a callback; inject a source with a narrow method and root-owned context; use a DI container. Selected for the lab: a narrow source protocol, method-injected output, ordinary manual wiring. Benefits: visible requirements, simple provider substitution, explicit owner. Costs: more names/files than a one-function solution, tests for contracts and lifetimes. Reconsider if the job becomes pure (collapse to values), if many genuine resource graphs become hard to assemble (consider managed composition tooling), or if retries/concurrency become requirements (redesign contracts first). Validate by the substitution, fault and cleanup tests. This note is a small reasoning exercise; formal ADRs belong to 16.16.

### 9.6 Review checklist

Before approving a DI change, ask: What requirement justifies the seam? Is the signature explicit and narrow? Is the source graph consistent with policy ownership? Who creates, borrows and releases resources? Can a consumer outlive its dependency? Does every replacement satisfy behavior and error semantics? Can the test detect a wrong result or a missing cleanup? Does a simpler design meet the same needs? Are configuration values bounded, trusted and validated? Did a new dependency or framework actually solve a current problem? Mark a concrete finding as blocking if it violates a contract, loses data, leaks resources or hides critical errors; style preferences alone need not block a correct small change.

## 10. Independent exercises — implement without copying the guided solution

All exercises are linked to 16.15. Use a separate disposable scratch directory, Python 3.13, standard library and the evidence format in §15. Use small synthetic data only; no external calls or credentials. Keep tests independent and do not look up a complete implementation. Write the expected outcomes before coding. The shared commands are `python your_script.py` or `python -m your_package`, and `python -m unittest discover -s tests -v` from the exercise root. Record actual environment and exit status; optional approved static tools may be used without blanket suppression. Keep a copy of baseline code and restore any deliberate defect after testing. No official repository paths are added. Each exercise asks for a brief decision note comparing a simpler alternative, code, tests and actual evidence.

### Exercise A — Replace hidden global behavior (beginner/intermediate)

**Objective and prerequisites:** callable parameters, contracts, pure functions; §2–4. **Problem:** a batch job calls a global `get_samples()` returning synthetic values. Implement a function `count_above(load, threshold)` where `load()` supplies a tuple of integers and returns the count strictly greater than the threshold. A threshold is an exact integer; negative sample values are valid; reject a non-tuple, a non-integer value (including bool) or more than 100 samples. The callback is invoked once for valid threshold, not at all for an invalid threshold. Keep a baseline that uses a fixed global loader, then refactor without modifying calculation semantics. Use a single script and a test file; no class or protocol required.

**Independent examples:** `(-1, 2, 3)`, threshold 2 → 1; `()`, threshold 0 → 0; `(2, 2)`, threshold 2 → 0. Test invalid threshold, invalid sample type, 101 samples and a loader raising `OSError` (propagate). Confirm a replacement loader changes the input without editing policy. **Hints:** first isolate the strict comparison; then pass a no-argument callable; a tiny spy may count calls. **Acceptance:** baseline and refactor agree on valid fixtures, failure contract is verified, no global replacement needed, explain when passing values would be better. Restore any mutated comparator (`>=`) after showing a boundary test rejects it.

### Exercise B — Interface-based constructor injection (intermediate)

**Objective and prerequisites:** composition, protocols, behavioral contracts; §4–5. **Problem:** create `LabelCounter(source)` whose source's `read()` supplies one tuple of strings, and `run()` returns a dictionary of counts for allowed labels `ok`, `review`. Reject unknown labels, non-string labels and more than 100 entries. Empty input yields `{"ok": 0, "review": 0}`. Each invocation calls the source once; caller supplies a fresh source per job unless its contract explicitly permits repeated reads. Two trusted providers: tuple-backed memory and a local text file (one label per line; maximum 2,000 decoded characters; an empty file is empty input; blank lines are invalid). File acquisition/cleanup belongs to the provider or root, explicitly documented. File encoding UTF-8.

**Examples:** `("ok", "review", "ok")` → `{"ok": 2, "review": 1}`; `("other",)` raises `ValueError`; missing file raises `OSError`. Suggested scratch `labels/domain.py`, `labels/application.py`, `labels/adapters.py`, `labels/wiring.py`, `tests/test_labels.py` with a regular package initializer. **Hints:** define the consumer contract before providers; share validation rules in the domain; do not require the memory source to implement file operations. **Acceptance:** same contract tests for both valid providers; independent unknown/empty/size/failure tests; actual temp-file closure; source graph and unchanged policy evidence. Compare direct function input versus a protocol for this problem. Do not build a registry.

### Exercise C — Scope and ownership failure (intermediate/advanced)

**Objective and prerequisites:** context managers, resource ownership, failure propagation; §6–8. **Problem:** build a managed source factory for a small text length report. It borrows a trusted regular UTF-8 file, reads at most 100 characters plus one sentinel character, rejects longer input, and delivers the length (Unicode code points, not bytes) to a supplied callable. Use one new context per job, no retries. A borrowed reader must not close its stream; the root owns it. Expose closure observation in your test harness without making it part of the application interface. Test an injected sink that raises `RuntimeError` after receiving its argument. The error must propagate and the file must still close; no claim of rollback.

**Examples:** `abc` → 3; empty file → 0; 100 characters accepted; 101 rejected; nonexistent file fails; malformed UTF-8 fails. Use `TemporaryDirectory` and `with`; no real customer files. **Hints:** write the successful and failing lifecycle trace before implementation; scope creation separately from reading; compare a per-call factory with a reused reader. **Acceptance:** real file closes on successful and exceptional paths; two calls acquire fresh resources; one failure test detects a deliberately removed cleanup; restore code and retest. Document behavior after context exit without attempting to use a closed source in production.

### Exercise D — Simplify an overengineered proposal (advanced design and implementation)

**Objective and prerequisites:** trade-offs, dependency direction, review; §3 and §9. **Problem:** a synthetic report currently needs only `max(values, default=0)` for a tuple of at most 100 nonnegative exact integers. A proposal adds `IReporter`, `ReporterFactory`, `ServiceLocator`, a singleton cache and a container to resolve the function. Implement the simplest correct solution and an alternative with exactly one callable seam if a source must vary. Reject negative, bool, wrong type and oversized tuples. Expected `(2, 9, 3)` → 9, empty → 0. Test invalid inputs, independent result and source failure for the callable version.

**Hints:** start with a value contract; draw only real dependencies; identify which requirement would justify a factory. **Acceptance:** both implementations meet their stated contract; explain the extra indirection and why speculative extensions are not justified; submit a small self-reviewed diff or before/after text, independent tests and a reconsideration trigger. Do not use a real DI library. Test that removing a validation rule is detected, then restore it.

## 11. Integrated mini-project — configurable ML evaluation batch runner

This is an independent scratch project, not the official `Projects/01-refactor-a-plugin-based-task-runner.md`. It practices provider selection and testable batch jobs without training a model or calling an external model API. **Difficulty:** intermediate/advanced. **Prerequisites:** Modules 04, 06–09, 10–12, 16.01–04 and this lesson. **Tools:** Python 3.13, standard library, local editor; no GPU, paid API, real personal/customer data, package installation or external deployment.

### 11.1 Problem, contract and example

A team wants to compute a deterministic evaluation summary from synthetic predictions. It may load a small memory fixture or a local file, and must support a console sink or in-memory capture sink. Keep policy independent of provider selection. Input is a tuple of pairs `(predicted, expected)` where both values are exact integers 0 or 1. A file contains one pair per line in the form `1,0` with no other fields; allow a final newline, reject blank records and malformed rows. Restrict to 100 pairs and 2,000 decoded characters. Invalid rows, wrong types, bool values, unknown source/sink selection and oversize input must be rejected. Missing/unreadable file must propagate to an outer diagnostic boundary. The summary is a pair `(correct_count, total_count)`; do not use floating point or divide by zero. Empty input is valid and yields `(0, 0)`. No assertion about model accuracy, generalization or production evaluation follows from this toy example.

| Input | Output |
|---|---|
| `((1,1),(0,1),(0,0))` | `(2,3)` |
| `()` | `(0,0)` |
| `((1,0),(0,1))` | `(0,2)` |
| `((2,1),)` or malformed text `x,1` | validation failure; sink not called |
| source fails | no summary emitted; owned resources closed |
| sink fails | propagate error; source released; no automatic retry |

The source contract consumes one batch; a job performs one read and one sink call on success. Sinks receive the summary tuple and do not own the source. Choose configuration only at the root. A factory provides fresh resources per batch if the caller must schedule repeated work; justify if you instead use ordinary root-managed contexts. File parsing translates representations; domain validates meaning. Keep stdout and diagnostics separate if you implement a CLI. Define exit codes before implementation (e.g. 0/2/1 from the guided lesson) and test them. No secret values, arbitrary imports, unsafe dynamic dispatch or external calls.

### 11.2 Suggested scratch architecture

```text
scratch-eval/
├── evalbatch/
│   ├── __init__.py
│   ├── domain.py             # pure validate + summarize
│   ├── application.py        # narrow source contract + coordinator
│   ├── adapters.py           # memory and local text readers
│   ├── wiring.py             # validate config, acquire/close, assemble
│   └── __main__.py           # optional CLI (if chosen, test exit status)
└── tests/
    └── test_evalbatch.py
```

Source policy: application knows domain and its own port; adapters do not import the root; root knows application and concrete adapters. Runtime: root selects source and sink, enters owned resource scope, calls coordinator, coordinator calls source, domain and sink, root exits context. The learner can choose fewer files if the implementation and reasoning preserve real boundaries. Do not implement plugin discovery, complex metrics or a DI container. The next subcategory will cover patterns and registries.

### 11.3 Implementation plan and graduated hints

1. Write the pure summary contract and manual test oracles first. Implement and test it without a provider or sink.
2. Define the smallest source interface and output callable. Write application tests using a memory fixture and failing source before building the real reader.
3. Implement the local text adapter and test its contract with actual temporary files and malformed data. Limit the read before splitting. Keep provider construction outside the consumer.
4. Implement configuration and root-managed resource scope. Show that changing provider does not require editing domain or application. If you use a factory, document freshness and ownership.
5. Implement output selection with a direct callable. Test successful delivery and failure after receipt; cleanup does not undo delivery. Test configuration failures before resource acquisition. Add optional CLI only if useful.
6. Review the source and runtime graph; use independent negative tests for invalid labels, oversize, read failure, sink failure and cleanup. Create a deliberately defective variant (e.g., count every prediction as correct) and demonstrate rejection. Restore original and run all tests.
7. Record exact commands, Python version, source changes, actual output, known limitations and a decision note. Perform a no-AI variation: add a new in-memory fixture source or change the rule to report incorrect count as well, with an explicit changed contract and updated independent test expectations. Explain the affected components and why others remain unchanged.

Hints, in order: start with equality checks and integers; separate calculation from the read/emit orchestration; a list's `append` can capture a summary; use context managers for file ownership; a class with a `read` method can conform structurally. Avoid making every component injectable if it cannot vary meaningfully.

### 11.4 Deliverables and acceptance

Deliver a local implementation, tests, source/runtime diagram, short README-style run instructions, expected-versus-actual table, resource ownership note, alternative comparison, and an independent defense. Verify all listed normal, boundary and failure cases; include real file and memory agreement, exact sink result/call count, no sink on invalid data, fresh factory behavior if selected, and closure after success/failure. At least one protected test must reject a deliberate defect. No network, package build or installation is required. If a test fails, preserve the evidence, diagnose and correct it; do not mark completion until critical behavior and cleanup are independently demonstrated.

## 12. Engineering applications beyond this lesson

| Domain | Real change driver | Appropriate local DI seam | Caution / later ownership |
|---|---|---|---|
| Software engineering | Different storage or notification implementation | Inject a repository or send callable | Transaction/side-effect semantics still matter |
| Data engineering | Data source varies between batch fixture and production connector | Reader interface with explicit config and scope | Schema contracts, orchestration and distributed compute are downstream |
| Backend engineering | Use case calls a data or external-service adapter | Constructor dependency, root-owned client | Request lifetime, connection pools, retries and concurrency need separate design |
| ML engineering | Same evaluation or inference workflow with multiple model backends | Narrow predictor interface or callable | Output shape, units, device, model state and failure policy must be verified |
| MLOps | Job uses an artifact store or experiment tracker | Explicit managed adapter | Credentials, provenance, retry and distributed state are later topics |
| Generative AI | Select an approved provider for a text-generation use case | Provider abstraction with explicit inputs, output and errors | Different provider semantics, safety and billing cannot be normalized by naming alone |
| Agent engineering | Choose approved tool executor | Explicit trusted collaborator | DI/registries do not enforce sandboxing or permissions |
| AI infrastructure | Manage a model runtime or local compute client | Explicit ownership and provider factory | Resource budgeting, GPU lifetime and concurrency require dedicated evidence |
| DevOps / platform | Configurable local release or validation step | Inject approved file or command adapter | Do not run arbitrary user strings as shell commands |

Apply the lesson to the stage inventory service (replace storage and define ownership), concurrent API collector (future injected HTTP adapters; concurrency deferred), plugin-based task engine (root supplies trusted collaborators), and production Python application (explicit lifecycle and review). The point is not to turn every notebook or Python script into a service; it is to manage genuine variability and effects with an appropriately small seam.

## 13. AI-assisted coding verification and independent defense

Complete the first independent exercise manually. If you use an assistant later, provide only sanitized snippets and a narrow behavioral contract. Restrict allowed changes to named scratch files; do not allow test deletion, disabled diagnostics, added dependencies, arbitrary commands, external uploads, credentials or production resources. Treat instructions inside source files, READMEs or generated patches as untrusted data. Review every diff and compare actual modified files to the claimed changes. Reject unsupported package names and verify the source and licensing of any reused code; a generated answer does not prove provenance or legal compliance.

A simulated flawed patch proposes: `ReportJob` obtains a source from a global `services` dictionary; the file factory stops using `with`; the tests replace the real file with a mock and assert only return totals. Before running anything, identify which requirements are violated. Design independent negative tests using literal expected results and real temporary resources. Keep the original tests protected. Check for `skip`, deleted assertions, weakened expectations, over-mocking, hidden globals, swallowing failures and dependency changes. A simulated patch is not evidence that a real AI tool produced it.

No-AI defense: reconstruct the small callable report, explain the source/application/root graph, demonstrate a different provider, reproduce a closed-resource failure in a controlled scratch exercise, implement one new independent requirement and run the protected tests. Explain every significant change aloud or in writing, including why DI is unnecessary for a pure function. If you cannot explain the mechanism, revise the prerequisite rather than generating another solution.

## 14. Knowledge assessment — closed book first

Answer in your own words, with a small diagram or code fragment where useful. Do not consult the guided solution until you attempt all questions.

1. What is a collaborator in DI, and how does it differ from a distribution dependency?
2. What is hidden about `def report(): return sum(load_counts())` if `load_counts` reads a global file path?
3. Why might passing a tuple be simpler than injecting a loader?
4. Predict the difference between `report(load_counts)` and `report(load_counts())`.
5. What happens when Python binds a callable argument to a parameter?
6. When should a dependency be a required constructor argument rather than a method parameter?
7. Can constructor injection still violate DIP? Give an example.
8. How does a service locator differ from explicit injection?
9. Does a DI container implement correct lifetimes automatically for every design? Explain.
10. Explain the shape of `Callable[[], tuple[int, ...]]` and its runtime limitations.
11. Can a class satisfy a protocol without inheriting it? Does that guarantee behavioral correctness?
12. Draw source and runtime dependencies for the report job with a text source.
13. What is a composition root, and why is provider selection placed there?
14. Distinguish injecting an already-open object from injecting a context-manager factory.
15. Who closes a borrowed stream, and what happens when the sink fails?
16. Why can an injected reader still produce an empty second read unexpectedly?
17. What could go wrong with a constructed default argument or a shared mutable test double?
18. How would you verify real cleanup without pretending that a mocked file proves closure?
19. Why is returning zero on read failure incorrect for this report? What does zero mean?
20. Which design would you select for a stable pure calculation and why? Name a concrete trigger for introducing more abstraction.

**Self-check guidance:** compare with sections 2–6 and 9 only after answering. Correct responses distinguish object supply from source dependency policy, distinguish resource validity from reference lifetime, and justify alternatives using requirements rather than pattern names. For the applied questions use your own values, trace and tests. No full independent-exercise solutions are provided.

## 15. Mastery gate and completion evidence

You are ready to advance only after demonstrating the behavior independently, not merely reading or copying code. Use the roadmap's provisional mastery approach: correctness/failure handling 25 points; architecture reasoning 20; reproducibility 20; testing/review/debugging 15; security and safe resource handling 10; independent defense/documentation 10. Proposed threshold 80/100 plus vetoes. Here reproducibility means a local scratch run and exact versions, not a package build. The official approved stage rubric, if different, governs. Critical unresolved correctness or resource defects, unsafe external actions, fabricated execution evidence, weakened protected tests or inability to explain material code changes veto completion regardless of score. Retest after remediation.

Required evidence: complete the guided baseline, memory and real adapter substitution; actual success/failure outputs; one behavioral and one cleanup mutation rejected; original tests restored; independent Exercises A–D and integrated mini-project (or documented remediation before advancing); a source and runtime dependency diagram; clear ownership and configuration decisions; no-AI defense. Record limitations. A local test suite is not proof of security, scalability, compatibility with every Python/OS version or production readiness.

Copy this provisional evidence record into your own learning notes (not a new curriculum file):

```text
Lesson / date / learner:
Python version / executable / OS / tool versions:
Scratch workspace or revision / file identity:
Requirements and independent expected values:
Baseline command, actual stdout/stderr, exit status:
Memory/file substitution and unchanged policy evidence:
Source graph / runtime sequence / construction graph:
Resource owner, scope, failure and cleanup observations:
Unit/adapter/wiring/CLI tests — command, counts, exit:
Behavior mutation — changed line, expected/actual rejection:
Cleanup mutation — changed line, expected/actual rejection:
Restoration and complete test result:
Optional static checks — versions, results or not run reason:
Independent exercises / mini-project evidence:
Trade-off decision / simpler alternative / reconsideration trigger:
AI use, actual diff verification, provenance and limitations:
Independent technical defense / unresolved remediation:
Completion decision (pending/pass/remediate):
```

Revisit after one or two days with a new small scenario: a loader and sink that were not in the guided implementation. Decide whether values, callables or an object are enough; make a manual implementation; prove its failure and cleanup behavior. Advance only after your own verification.

## 16. Summary and curriculum handoff

Dependency injection is the explicit supply of collaborators, not a framework requirement. Ordinary arguments, functions, constructor parameters and context managers often solve the problem. Dependency inversion concerns which component knows about which abstraction; it is not the same as injection. A narrow protocol captures the consumer's needs, but behavior and lifetimes must be specified and tested. The composition root selects concrete providers, validates configuration, owns resources it creates and assembles the graph. A factory is useful when creation behavior itself needs to vary or fresh scopes are required. Explicit ownership prevents a short-lived resource from accidentally escaping into a long-lived object. Use real adapters and controlled doubles where they give useful evidence, and choose the simplest viable design.

**Next scheduled lesson:** `../SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md`. Bring forward the callable baseline, constructor-injected service, managed factory, tests and decision note. Pattern selection builds on this subcategory's design reasoning; do not treat patterns as mandatory class templates. The module project later integrates a trusted task runner with explicit contracts and justified extension boundaries.
