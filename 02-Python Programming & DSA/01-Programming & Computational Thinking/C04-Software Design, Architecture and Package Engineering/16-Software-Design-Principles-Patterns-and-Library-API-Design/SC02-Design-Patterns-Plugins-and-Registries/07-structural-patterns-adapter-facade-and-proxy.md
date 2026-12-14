# 07 — Structural Patterns: Adapter, Facade and Proxy

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC02-Design-Patterns-Plugins-and-Registries/`  
**Lesson:** 16.07 | Category schedule: 27/77 | Module schedule: 08/23 | Requested module schedule: 08/21  
**Teaching baseline:** Python 3.13, standard library only.  
**Level:** Foundation → intermediate → advanced engineering judgment.

## 1. Purpose, prerequisites and learning progression

In [16.06](06-creational-patterns-factory-builder-and-singleton-alternatives.md), you learned to control object creation. Now imagine that the object already exists but the client cannot use it conveniently: an older reader exposes `read_rows()` while a new report service expects `load()`, a report requires several coordinated operations, or you need to observe every request made to a reader without modifying its implementation. These are structural problems. They concern how software pieces fit together and what each piece exposes to its clients.

This lesson teaches three patterns with different purposes: **Adapter** resolves an interface mismatch; **Facade** offers a convenient entry point into a subsystem; **Proxy** stands in for a collaborator and mediates access through its intended interface. Each can be implemented with ordinary Python composition. Do not mistake a class diagram for evidence that a design is useful. First establish the behavior that must remain correct, then decide whether another object is worth the cost.

### Learning objectives

By the end you should be able to:

- Identify incompatible interfaces and distinguish structural mismatches from behavioral mismatches.
- Implement an object adapter that translates arguments, data and relevant failure semantics without hiding important differences.
- Design a facade that coordinates independent operations while keeping configuration and error behavior explicit.
- Implement a recording proxy and a sequential lazy proxy with defined failure, initialization and ownership policies.
- Compare composition, delegation, inheritance, functions and direct calls as implementation choices.
- Write one behavioral contract suite against multiple implementations and verify that a proxy preserves results and errors under its stated policy.
- Explain why a wrapper alone is not an authorization boundary and why a cache changes observable semantics.
- Independently design a small structural solution for a data or ML engineering problem, test failure paths and defend the simplest sufficient alternative.

### Prerequisite check

| Previous knowledge | Diagnostic before continuing | Remediation |
|---|---|---|
| C03 Modules 10–11: classes, composition, protocols | Can you pass an object with the expected method into a class constructor without inheriting from the protocol? | 10.05–06; 11.06–07, 11.09 |
| C03 Module 12: context managers | What happens to a file when an exception escapes a `with` block? | 12.06–07 |
| C02 Modules 06–07: exceptions and files | Distinguish `ValueError` from `FileNotFoundError`; read a small CSV safely | 06.03–07; 07.01–03 |
| C04 Module 08 and C05 Module 09 | Run a local module and `unittest`; distinguish a test failure from a test error | Modules 08–09 |
| 16.01–04, 16.15 | Trace source dependencies and runtime calls; wire a collaborator explicitly | SC01 lessons |
| 16.05–06 | Explain why one factory function can be enough; distinguish structure from creation | [16.05](05-pythonic-design-patterns-overview.md), [16.06](06-creational-patterns-factory-builder-and-singleton-alternatives.md) |

Quick check: (1) Does an object with a method named `load` necessarily behave correctly? (2) Does calling a wrapped object's method copy the object? (3) Can a single function coordinate several operations? Answers: no; no; yes. Revise the prerequisites if you cannot explain each answer.

### Study and environment plan

Allocate roughly 4–6 hours for explanation and guided coding, then independent practice. Use a new scratch directory outside the curriculum tree, Python 3.13, a text editor and a terminal. Do not install packages or use real credentials, models, customer files or remote endpoints. All data below is synthetic. Check the interpreter with `python --version` and `python -c "import sys; print(sys.executable)"`. Use the correct environment executable if `python` selects another version. The commands assume the scratch directory as the working directory and do not require elevated permissions. Time spent is not proof of mastery.

Follow: **understand → predict → run → trace → test a fault → modify independently → defend**. Record the expected result before executing, preserve your initial tests and distinguish expected output from actual evidence. The guided implementation is a teaching component, not a production library, full security control, distributed service or full plugin runner. Package distribution, API evolution, plugin discovery, complex concurrency and distributed infrastructure remain later topics.

## 2. Structural design from first principles

### 2.1 Interface, implementation, contract and composition

An *interface* is the set of operations through which a client interacts with a component; its *contract* includes accepted inputs, result meaning, error behavior and relevant state or side effects. An implementation fulfills that contract. For example, `load(path) -> tuple[Row, ...]` communicates a shape, but you still need to define whether an empty result is allowed, whether order is preserved, what units amounts represent, and what happens when a file is missing.

**Object composition** means retaining references to collaborators and assembling a larger behavior from them. **Delegation** means forwarding some work to a collaborator. Python instance attributes hold references, not implicit independent copies. If two wrappers receive the same stateful reader, both may observe its changes. Neither composition nor delegation requires inheritance. Inheritance is appropriate when the subtype really satisfies its base contract or a framework intentionally supplies a hook; composition often makes a boundary more explicit and easier to replace.

Imagine a legacy thermometer that returns Fahrenheit while an application expects Celsius. A wrapper must translate both interface and units; merely renaming `read_fahrenheit` to `read_celsius` is incorrect. If the thermometer can return a failure code instead of raising an error, that difference must also be reconciled with the target contract.

**Abstraction** is useful when it hides incidental detail without hiding something the caller needs to know. A narrower interface is often easier to test, but if it discards information required by the client, it creates a correctness problem rather than an improvement.

### 2.2 Structural patterns and nearby concepts

| Pattern | Design question | Typical interface | Example |
|---|---|---|---|
| Adapter | How do incompatible components collaborate? | Target interface differs from existing interface | Convert a legacy CSV reader into a normalized reader |
| Facade | How can common subsystem workflows be easier to use? | Higher-level operation, may differ from all subsystem interfaces | Run a report by coordinating loading and summarization |
| Proxy | How do we mediate access to an object already satisfying the interface? | Same intended service interface | Record outcomes or initialize a reader only when used |
| Decorator (awareness) | How can optional behavior be layered onto a component? | Usually same intended interface | Add optional formatting or instrumentation |
| Factory (previous lesson) | How do we select or create objects? | Creation operation | Choose which reader implementation to construct |

Pattern categories express intent, not enforced Python syntax. A class with a `_target` attribute could be an adapter, proxy or decorator; the behavior and design reason determine its role. A function can also adapt a call or coordinate a subsystem. Structural composition may coexist with a behavioral strategy or creation factory. Do not implement all three patterns simply because they have been taught.

### 2.3 Reading diagrams

In the diagrams below an arrow `A --> B` denotes a dependency or held reference (as stated in each diagram), not inheritance or a network connection. A protocol describes what the client needs; structural implementation does not require explicit subclassing. A runtime sequence is shown separately. Python protocols support static structural typing, but a type annotation or a runtime attribute check does not prove semantic compatibility. Reuse Module 11 for the detailed type system.

## 3. Adapter: translating a boundary

### 3.1 Problem, participants and mechanism

A client expects a target operation. An existing component (the *adaptee*) offers a different operation, format or convention. The adapter implements the target interface and delegates to the adaptee. This is common during migrations or when integrating vendor SDKs that you should not modify. The original component does not need to know about the adapter.

```text
Client --> Target interface
                 ^ satisfies
                 |
              Adapter --> Legacy component (adaptee)
```

A call goes from client to adapter, which translates input, calls the legacy component, checks or converts the result, then returns a target-compatible result. Error mapping is part of the conversion: translate only the known incompatible errors, keep the causal information, and let unexpected operational failures surface. Never silently turn failed work into a successful empty result.

### 3.2 First runnable example — units and names

Save as `temperature_demo.py` in the scratch directory. Predict the outputs and the difference between calling the legacy method directly and calling the adapter.

```python
# file: temperature_demo.py
from typing import Protocol


class CelsiusSensor(Protocol):
    def read_celsius(self) -> float: ...


class LegacySensor:
    def read_fahrenheit(self) -> float:
        return 68.0


class SensorAdapter:
    def __init__(self, sensor: LegacySensor) -> None:
        self._sensor = sensor

    def read_celsius(self) -> float:
        return (self._sensor.read_fahrenheit() - 32) * 5 / 9


def display(sensor: CelsiusSensor) -> str:
    return f"{sensor.read_celsius():.1f} C"


if __name__ == "__main__":
    legacy = LegacySensor()
    print(legacy.read_fahrenheit())
    print(display(SensorAdapter(legacy)))
```

Run `python temperature_demo.py`. Expected stdout:

```text
68.0
20.0 C
```

Walkthrough: `SensorAdapter(legacy)` stores a reference to `legacy`. `display` calls the target method on that adapter. The adapter invokes the legacy method, subtracts 32, multiplies by 5 and divides by 9 before returning. Formatting belongs to `display`. A different legacy reading, 32.0, should produce `0.0 C`. Deliberately remove the conversion in a scratch copy and observe the wrong result; restore it. This toy assumes finite temperature values and does not validate sensor data or simulate hardware failures. A production sensor adapter must specify range, error and precision requirements.

### 3.3 Interface adaptation versus semantic adaptation

| Mismatch | Example | Corrective action |
|---|---|---|
| Method name or signature | `read_rows(path)` vs `load(path)` | Expose expected signature and delegate |
| Representation | strings vs immutable typed rows | Validate and translate data |
| Units and conventions | dollars vs cents; time zone; label ordering | Convert explicitly and document rounding or ordering |
| Failure model | failure status vs exception | Map only documented error categories |
| Resource lifecycle | legacy function returns an open iterator | Specify ownership and close appropriately; do not hide leaks |
| Capability | old implementation cannot provide a required feature | Reject unsupported operation or revise the target contract |

A compatibility wrapper may preserve an old entry point while delegating to a newer implementation, or present an old dependency through a new interface. A wrapper preserves compatibility only when it preserves the promised behavior, not just the old signature. If the legacy API cannot express a required guarantee (for example a consistent transaction snapshot), no rename or wrapper can manufacture that guarantee. Use capability negotiation or redesign; detailed compatibility policies belong to 16.11.

### 3.4 Choosing an implementation

One pure conversion function may be enough for a one-off transformation. An object adapter is useful when several calls share the collaborator, its configuration or lifecycle. A subclass adapter can sometimes override methods, but inherits additional behavior and may increase coupling to implementation internals. Multiple inheritance and framework-specific adapters are outside this lesson. Prefer the smallest visible boundary that satisfies the target contract. Avoid chaining three wrappers when two simple functions would be clearer.

## 4. Facade: simplifying a subsystem

### 4.1 Problem and structure

A report workflow may require reading, validating, computing and presenting data. Without a convenient entry point, many callers may reproduce the workflow and disagree about operation order. A facade provides a higher-level entry point that coordinates these responsibilities. Unlike an adapter it does not need to imitate a particular incompatible interface; unlike a proxy it usually introduces a simpler operation at a different level of abstraction.

```text
                     /--> Reader
Client --> Facade --+---> Summarizer
                     \--> (optional) Renderer
```

Each subsystem still owns its own job. A facade should know the ordering and wiring needed for a use case, not duplicate validation or business rules. Advanced users may need direct access to subsystem features; decide whether that access is part of the API. A facade is a convenience boundary, not automatically an access restriction or transaction boundary.

### 4.2 First runnable example — simple function facade

Save as `facade_demo.py`. Here a function is sufficient because there is no shared state or lifecycle.

```python
# file: facade_demo.py
def normalize(words: list[str]) -> list[str]:
    return [word.strip().lower() for word in words]


def count_nonempty(words: list[str]) -> int:
    return sum(1 for word in words if word)


def summarize(words: list[str]) -> str:
    return f"Count: {count_nonempty(normalize(words))}"


if __name__ == "__main__":
    print(summarize([" ML ", "", "AI"]))
```

Expected output from `python facade_demo.py`: `Count: 2`. The normalization creates a fresh list. The count consumes it and skips the empty string. The facade returns a display string. It does not perform I/O. The supplied words list is unchanged. This is a small facade-like entry point; in a real application you would only name it a pattern if it helps communicate the design. A single straightforward comprehension might be clearer for this tiny example.

### 4.3 Configuration and error boundaries

Suppose the report depends on a minimum amount. If a facade silently uses a hard-coded threshold, a consumer cannot reliably compare results across runs. Supply the threshold as explicit configuration or a documented parameter with an intentional default. Specify whether a boundary is inclusive. Avoid exposing every subsystem option through one enormous function; expose the few options this use case requires. Other workflows can have their own facade or access suitable lower-level operations.

A facade should not catch every exception and return a generic success value. If one stage fails, later stages may not have run. If there are writes, specify what happens to partial state; a facade call is not automatically atomic. The guided report below is read-only, so there is no write rollback. In a real multi-resource workflow, transaction ownership, recovery and observability must be designed separately.

## 5. Proxy: mediating access without confusing the interface

### 5.1 Intent, structure and behavior

A proxy is a substitute through which a client calls the intended service. It delegates to the service and adds a well-defined access policy: e.g. a virtual proxy defers construction, a protection proxy mediates requests, a recording proxy observes accesses, or a remote proxy forwards a call to another process. Remote access adds network failures, timeout and serialization concerns; do not assume local and remote semantics are identical.

```text
Client --> Reader protocol
              ^          ^
              |          |
          Proxy ------> Real reader
              (delegation)
```

A recording proxy can preserve the underlying result and exception while adding observation. A cache, lazy or authorization proxy has additional observable policy: freshness, initialization errors, or rejected calls. These must be documented and compatible with the caller's requirements. It is inaccurate to say every proxy is perfectly transparent. Even forwarding unchanged results may alter latency, identity of the outer object or resource timing.

### 5.2 Lazy initialization and lifetime

Lazy initialization means creating a dependency only when it is needed. Compare it with a factory: a factory explicitly creates a product; a lazy proxy retains the same service-facing interface and internally calls a factory on first use. The following example is strictly sequential and resource-free. Construction failure leaves the proxy uninitialized; a later request may retry creation. A successfully constructed subject is retained even if its subsequent operation fails. No call is retried automatically within a single operation.

```python
# file: lazy_demo.py
from collections.abc import Callable
from typing import Protocol


class MessageSource(Protocol):
    def read(self) -> str: ...


class FixedSource:
    def read(self) -> str:
        return "ready"


class LazySource:
    def __init__(self, create: Callable[[], MessageSource]) -> None:
        self._create = create
        self._subject: MessageSource | None = None

    def read(self) -> str:
        if self._subject is None:
            self._subject = self._create()
        return self._subject.read()


def create_source() -> MessageSource:
    print("constructed")
    return FixedSource()


if __name__ == "__main__":
    source = LazySource(create_source)
    print("before first access")
    print(source.read())
    print(source.read())
```

Run `python lazy_demo.py`. Expected stdout:

```text
before first access
constructed
ready
ready
```

Trace: the constructor stores the callable, not its result. The first read creates and retains the subject. The second read reuses it. The guard is not a lock: simultaneous callers may race to create multiple objects. A factory returning `None` violates its declared contract. In a real resource-bearing implementation, define ownership, close behavior, access after close, construction failure cleanup and thread safety before adopting a virtual proxy. A context-managed root may be simpler. A lazy proxy does not make an underlying operation faster; it moves initialization cost to first access.

### 5.3 Recording, caching and failure semantics

For a recording proxy specify when an event counts: attempted, completed or failed. In this lesson the recorder keeps the last eight completed outcomes, recording `failure` for ordinary exceptions (`Exception`), and `success` for normal returns. It deliberately does not catch control-flow exceptions such as `KeyboardInterrupt` or `SystemExit`. It stores no input paths or data. It does not claim durable audit logging, full monitoring or exact accounting under concurrency. A bounded deque prevents the history from growing with every request; this is an instructional local component.

A caching proxy must define what identifies a result: input, resource version, configuration, tenant/authorization scope and any additional dependencies. A path alone is not generally a sufficient key for mutable files. A cache also needs an eviction/size bound, freshness and invalidation policy, and a policy for failures and mutable results. If a caller expects each request to reach the underlying service, a cache is incompatible. Never cache authorization decisions or private data without a well-defined safety model. Measure the need for caching before implementing it; this lesson implements observation, not caching.

### 5.4 Protection proxies and real security boundaries

Authentication establishes identity; authorization decides whether an identified actor is allowed to perform an action on a resource. A protection proxy can be one point that invokes a policy. It is **not by itself a security boundary**: if untrusted code can obtain the real service, call another interface, mutate the wrapper or bypass the policy, the check can be defeated. A leading underscore in Python is an internal-use convention, not access control.

A trusted enforcement boundary must ensure that every relevant access path is checked, the identity comes from a trusted mechanism, and unauthorized access is denied by default. Real systems also need least privilege, validation of resource scope, protection against bypass and failure policies. A facade, local wrapper, or in-process plugin is not a sandbox. Do not use a local teaching proxy as an authorization mechanism for sensitive data. In this lesson the proxy records synthetic operations only, and access to the files is governed by the actual process/OS permissions.

## 6. Compare the patterns and select intentionally

| Question | Adapter | Facade | Proxy |
|---|---|---|---|
| Why introduce it? | Interface mismatch | Repeated subsystem coordination | Need to mediate access |
| Who does it wrap? | Existing incompatible collaborator | One or several subsystem components | Subject with the intended service interface |
| Is the interface changed? | Yes, toward the target | Usually a new higher-level operation | Preserves the intended interface |
| Example | `read_rows` → `load` | `run_report(path)` | `load(path)` with recording |
| Typical risk | Loss of semantics | God object, concealed policy | Hidden latency/state, bypass, stale results |
| Simpler alternative | Convert with a function | Direct calls or function | Instrument caller, direct instance |

These roles can be combined, but each combination needs a reason. In the guided exercise the composition root supplies `ReportFacade(RecordingReader(LegacyReaderAdapter(...)), config)`. The facade coordinates the use case; the proxy sees the normalized interface; the adapter deals with legacy details. Reversing the order is not inherently forbidden, but a proxy on the legacy side would record legacy operations and have a different contract. Select the layer at which observation should occur.

A direct client should not care whether it receives a native or adapted reader. Contract tests give evidence of this specific substitutability. They do not prove all future implementations correct. Use concrete implementations rather than mocking every call. Test error classes and key semantics, not implementation details such as private attributes unless they form the chosen boundary.

## 7. Guided practical coding — normalize a legacy report reader

### 7.1 Problem, design and acceptance contract

**Difficulty:** intermediate; prerequisites §1 and C02 CSV, C03 Protocol, 16.15 injection. **Objective:** adapt an incompatible reader, simplify a reporting workflow and add observation without changing its normalized read contract. **Tools:** Python 3.13, standard library, local editor. **Non-goals:** a public library, general-purpose CSV ingestion service, concurrency, caching, security enforcement, or actual ML inference. All paths are trusted scratch files, not untrusted path requests. Use fresh temporary directories; no network calls, dependencies or persistent customer data.

The report uses a deliberately restricted CSV format:

| Item | Contract |
|---|---|
| Encoding and dialect | UTF-8, comma-separated via Python `csv.reader`, `strict=True`; no BOM; exact header `label,cents` |
| Size | At most 65,536 bytes and 50 data rows; regular local teaching files only |
| Labels | 1–12 ASCII letters/digits, no whitespace |
| Amount | 1–7 ASCII decimal digits, integer cents between 0 and 1,000,000 inclusive |
| `Reader.load(path)` | Return immutable tuple of immutable `Row` values; preserve order and duplicates; empty header-only data allowed |
| Invalid content | `ReportInputError` (a subclass of `ValueError`); malformed encoding/parser errors chained |
| I/O failure | Underlying `OSError` family, e.g. missing file; do not map to empty data |
| `ReportConfig.minimum_cents` | Exact `int` (not `bool`) in 0–1,000,000; threshold inclusive |
| Report | Count and sum of qualifying rows, no data mutation; no qualifying rows → count 0, total 0 |
| Recording proxy | One delegation per call, exact returned object, re-raise ordinary underlying exceptions, last eight completed outcomes only |
| Lazy reader | Factory called on first access; retry creation only on a later call if creation failed; reuse successfully created subject; sequential and resource-free |

Input example:

```csv
label,cents
A,125
B,250
A,0
```

Minimum 100 yields count 2 and total 375 cents. Minimum 250 yields count 1 and total 250 cents. Minimum 0 yields 3 and 375. This contract uses integer arithmetic to avoid floating-point currency issues. It does not define tax, rounding, international currency, deduplication or a general CSV standard. Empty file (no header) is invalid, whereas header only is valid. No partial result is returned after invalid data.

### 7.2 Scratch project structure and dependencies

Create these files in a new local folder. They are temporary implementation artifacts, not additions to the curriculum's original tree.

```text
structural-lab/
├── contracts.py       # target interface, rows, config, report
├── readers.py         # native reader, legacy reader and adapter
├── report.py          # pure summary and use-case facade
├── proxies.py         # recording and lazy readers
├── demo.py            # composition root, synthetic fixture
└── test_structural.py # tests
```

Allowed local source dependencies (arrow means source imports):

```text
readers --> contracts
report  --> contracts
proxies --> contracts
demo    --> contracts, readers, report, proxies
tests   --> all components as needed
contracts --> no other local module
```

The core report does not import any concrete reader or proxy. The root constructs collaborators, preserving the manual wiring approach from SC01. At runtime the facade invokes `load` on its supplied reader. The real file is opened only in the reader's acquisition helper. The legacy specimen intentionally shares the low-level CSV syntax helper with the native implementation to avoid artificial parsing duplication; real external legacy code may have separate parsing and error behavior. This does not make the two reader implementations independent parsing oracles; expected values will be written independently in tests.

### 7.3 Define a narrow target contract

```python
# file: contracts.py
from dataclasses import dataclass
from pathlib import Path
from typing import Protocol

MAX_CENTS = 1_000_000
MAX_ROWS = 50
MAX_BYTES = 65_536


class ReportInputError(ValueError):
    """The input content does not satisfy the teaching report schema."""


@dataclass(frozen=True)
class Row:
    label: str
    cents: int

    def __post_init__(self) -> None:
        if (
            not isinstance(self.label, str)
            or not 1 <= len(self.label) <= 12
            or not self.label.isascii()
            or not self.label.isalnum()
        ):
            raise ReportInputError("invalid label")
        if type(self.cents) is not int or not 0 <= self.cents <= MAX_CENTS:
            raise ReportInputError("invalid cents")


class Reader(Protocol):
    def load(self, path: Path) -> tuple[Row, ...]: ...


@dataclass(frozen=True)
class ReportConfig:
    minimum_cents: int

    def __post_init__(self) -> None:
        if (
            type(self.minimum_cents) is not int
            or not 0 <= self.minimum_cents <= MAX_CENTS
        ):
            raise ValueError("invalid minimum_cents")


@dataclass(frozen=True)
class Report:
    count: int
    total_cents: int
```

`Row` enforces the target value invariant, independent of the input format. Frozen dataclasses prevent ordinary field reassignment; the fields here are immutable values. This is not a tamper-proof security object. `Report` is a result record constructed by the summarizer, not a general validation API. Type annotations are not runtime checks; the validation in `__post_init__` prevents boolean cents (Python `bool` is a subclass of `int`) and invalid ranges. The protocol avoids tying the facade to the native or legacy class. It does not prove that all implementations obey the behavioral rules.

### 7.4 Native reader, adaptee and adapter

```python
# file: readers.py
import csv
import io
from pathlib import Path

from contracts import MAX_BYTES, MAX_ROWS, ReportInputError, Row


def _read_fields(path: Path) -> tuple[tuple[str, str], ...]:
    # Only trusted, small, regular local fixtures are supported here.
    with path.open("rb") as source:
        raw = source.read(MAX_BYTES + 1)
    if len(raw) > MAX_BYTES:
        raise ReportInputError("input exceeds byte limit")
    fields: list[tuple[str, str]] = []
    try:
        with io.StringIO(raw.decode("utf-8"), newline="") as text:
            records = csv.reader(text, strict=True)
            if next(records, None) != ["label", "cents"]:
                raise ReportInputError("invalid header")
            for record in records:
                if len(fields) >= MAX_ROWS:
                    raise ReportInputError("input exceeds row limit")
                if len(record) != 2:
                    raise ReportInputError("invalid row shape")
                fields.append((record[0], record[1]))
    except (UnicodeError, csv.Error) as exc:
        raise ReportInputError("invalid CSV content") from exc
    return tuple(fields)


def _to_row(label: str, raw_cents: str) -> Row:
    if (
        not isinstance(raw_cents, str)
        or not 1 <= len(raw_cents) <= 7
        or not raw_cents.isascii()
        or not raw_cents.isdecimal()
    ):
        raise ReportInputError("invalid cents text")
    return Row(label, int(raw_cents))


class CsvReader:
    def load(self, path: Path) -> tuple[Row, ...]:
        return tuple(_to_row(*fields) for fields in _read_fields(path))


class LegacyCsvReader:
    """Teaching stand-in for a dependency with a different interface."""

    def read_rows(self, path: Path) -> list[tuple[str, str]]:
        return list(_read_fields(path))


class LegacyReaderAdapter:
    def __init__(self, legacy: LegacyCsvReader) -> None:
        self._legacy = legacy

    def load(self, path: Path) -> tuple[Row, ...]:
        return tuple(_to_row(*fields) for fields in self._legacy.read_rows(path))
```

Walkthrough:

1. `_read_fields` opens the file in binary mode, reads at most the byte cap plus one and closes the handle before parsing. It rejects oversized input rather than truncating it. The context manager closes the resource on both normal and exceptional exit.
2. `decode` uses UTF-8. `csv.reader` parses records, including quoted fields according to the configured dialect; `strict=True` rejects certain malformed inputs but is not a universal CSV validator. Explicit header, shape and semantic checks enforce this lesson's schema. The field-size limit of the interpreter is left unchanged; the bounded file size limits individual field length in this demo.
3. `_to_row` checks the amount text before conversion. `Row` enforces the domain range and label invariant. `*fields` unpacks the two-item tuple as two positional arguments. A malformed record is rejected instead of partially accepted.
4. `LegacyCsvReader.read_rows` returns a mutable list of string pairs. The adapter produces an immutable tuple of `Row` values and presents the target method. The adapter does not mutate the legacy list. A compatible implementation needs no nominal inheritance from `Reader`.
5. Known decoding and CSV parser exceptions are chained into `ReportInputError`. `FileNotFoundError`, permission failures and other `OSError` instances are not swallowed. If a real legacy SDK has different errors, adapt only documented error semantics and preserve the cause. This toy adaptee uses the same parser error contract for convenience.

The code assumes its legacy collaborator is the documented `LegacyCsvReader` implementation; it does not accept arbitrary hostile objects or guarantee a resource limit for an unrelated external SDK. Do not broaden the target type to `Any` just to make an incompatible integration compile. If another legacy source is required, define a small legacy-side protocol and independently test its actual behavior.

### 7.5 Facade and pure summarization

```python
# file: report.py
from pathlib import Path

from contracts import Reader, Report, ReportConfig, Row


def summarize(rows: tuple[Row, ...], config: ReportConfig) -> Report:
    count = 0
    total = 0
    for row in rows:
        if row.cents >= config.minimum_cents:
            count += 1
            total += row.cents
    return Report(count, total)


class ReportFacade:
    def __init__(self, reader: Reader, config: ReportConfig) -> None:
        self._reader = reader
        self._config = config

    def run_report(self, path: Path) -> Report:
        rows = self._reader.load(path)
        return summarize(rows, self._config)


def render_report(report: Report) -> str:
    return f"count={report.count}, total_cents={report.total_cents}"
```

The facade coordinates loading and summarizing; the renderer is a separate presentation choice. The configuration is supplied explicitly to the root, even though `run_report` has just one argument. The threshold lives in `summarize`, not the facade. Empty data returns zero count and total. If `load` raises, `summarize` is never called and the failure reaches the client. The pure function accepts values satisfying its contract and intentionally does not revalidate every `Row`; it trusts the reader boundary. The full facade is effectful because the reader may perform file I/O.

Would a function `run_report(reader, config, path)` be sufficient? Yes. We choose a class here because repeated report runs share the same reader and config; this is an educational choice. If no repeated use or shared configuration exists, prefer the function.

### 7.6 Proxies with explicit policies

```python
# file: proxies.py
from collections import deque
from collections.abc import Callable
from pathlib import Path
from typing import Literal

from contracts import Reader, Row

Outcome = Literal["success", "failure"]


class RecordingReader:
    """Sequential, bounded, in-memory observation; not an audit log."""

    def __init__(self, subject: Reader) -> None:
        self._subject = subject
        self._events: deque[Outcome] = deque(maxlen=8)

    @property
    def events(self) -> tuple[Outcome, ...]:
        return tuple(self._events)

    def load(self, path: Path) -> tuple[Row, ...]:
        try:
            result = self._subject.load(path)
        except Exception:
            self._events.append("failure")
            raise
        self._events.append("success")
        return result


class LazyReader:
    """For resource-free readers in sequential local use only."""

    def __init__(self, create: Callable[[], Reader]) -> None:
        self._create = create
        self._subject: Reader | None = None

    def load(self, path: Path) -> tuple[Row, ...]:
        if self._subject is None:
            self._subject = self._create()
        return self._subject.load(path)
```

The recorder is a same-interface wrapper; its extra `events` property belongs to the concrete recorder, not the base reader contract. `deque(maxlen=8)` discards the oldest entry when a ninth is appended. `events` returns a snapshot, so a caller cannot mutate the internal deque through that property. `raise` inside the handler re-raises the current exception instead of translating or suppressing it. The returned tuple is not rebuilt. This assumes ordinary in-memory recording succeeds; it is not a guarantee under memory exhaustion, process termination or a different external logging sink. Catching broad `Exception` here is justified for observation only, because it immediately re-raises. It does not pretend to recover from unexpected programming failures.

The lazy implementation retains a successful construction even if a later `load` fails. If creation raises, the assignment never completes, so the next call may try to construct again. It assumes its factory returns a reader and manages any construction failures. Do not use this example for concurrent initialization or open database handles without a lifecycle design.

### 7.7 Compose and run the application

```python
# file: demo.py
from pathlib import Path
from tempfile import TemporaryDirectory

from contracts import ReportConfig
from proxies import RecordingReader
from readers import CsvReader, LegacyCsvReader, LegacyReaderAdapter
from report import ReportFacade, render_report


def main() -> None:
    with TemporaryDirectory() as directory:
        path = Path(directory) / "sample.csv"
        path.write_text("label,cents\nA,125\nB,250\nA,0\n", encoding="utf-8")
        reader = RecordingReader(LegacyReaderAdapter(LegacyCsvReader()))
        facade = ReportFacade(reader, ReportConfig(minimum_cents=100))
        print(render_report(facade.run_report(path)))
        native = ReportFacade(CsvReader(), ReportConfig(minimum_cents=250))
        print(render_report(native.run_report(path)))
        print(reader.events)
        try:
            facade.run_report(path.with_name("missing.csv"))
        except FileNotFoundError:
            print("missing file propagated")
        print(reader.events)


if __name__ == "__main__":
    main()
```

Run `python demo.py`. Expected output:

```text
count=2, total_cents=375
count=1, total_cents=250
('success',)
missing file propagated
('success', 'failure')
```

Runtime trace for the first line:

```text
main
  -> ReportFacade.run_report(path)
      -> RecordingReader.load(path)
          -> LegacyReaderAdapter.load(path)
              -> LegacyCsvReader.read_rows(path)
                  -> _read_fields(path): open, read, close, parse
              <- [("A", "125"), ("B", "250"), ("A", "0")]
          <- (Row("A", 125), Row("B", 250), Row("A", 0))
          recording adds "success"
      -> summarize(rows, minimum=100)
      <- Report(count=2, total_cents=375)
  -> render_report -> print
```

The real data path is distinct from source imports. `main` is the composition root and owns the temporary directory. No modules perform file reads, printing or initialization of readers simply by being imported. The intentionally missing file exercises the error route. The native reader produces a different report because its threshold differs; to compare reader equivalence hold configuration fixed. In the tests below both readers receive identical inputs and independently specified expectations.

## 8. Testing and systematic verification

### 8.1 Design tests before changes

Establish one common contract for native and adapted readers: values, order, duplicates, empty input, boundaries, errors, file missing and content limits. Test the facade with a real reader and with a minimal fake where needed. For the recorder, verify result identity, exception identity, exactly-once delegation and bounded history. For lazy initialization, verify construction count and behavior after failure, not just the final returned value. A call count is useful because exactly-once delegation is a specified behavior; do not assert unrelated implementation details.

| Requirement | Independent test oracle |
|---|---|
| Translation | A,125 → `Row("A",125)`, not 1.25 or 12500 |
| Order and duplicates | `(A125, B250, A0)` in that order |
| Header-only | Empty tuple |
| Max amount and row count | 1,000,000 and 50 accepted; next values rejected |
| Content errors | `ReportInputError`; decoding and parser cause preserved |
| I/O error | Missing file raises `FileNotFoundError` |
| Threshold | Minimum 250 includes 250; minimum 251 excludes it |
| Observation | Same returned object and exact exception; eight latest outcomes |
| Lazy | Zero constructions at initialization, one on first read; later failed creation can recover |

Tests use real temporary files and no network. Every test creates its own state or uses fresh objects. A narrowly scoped stream substitution checks closure on success and invalid content; it supplements, rather than replaces, the real-file tests. Do not derive expected totals by calling the function under test, delete a test to make a suite pass, or substitute a mock for the parsing behavior you intend to verify.

### 8.2 Runnable test suite

```python
# file: test_structural.py
import csv
import io
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch

from contracts import MAX_BYTES, Reader, Report, ReportConfig, ReportInputError, Row
from proxies import LazyReader, RecordingReader
from readers import CsvReader, LegacyCsvReader, LegacyReaderAdapter
from report import ReportFacade, render_report, summarize

SAMPLE = "label,cents\nA,125\nB,250\nA,0\n"
EXPECTED = (Row("A", 125), Row("B", 250), Row("A", 0))


class ReaderContractTests(unittest.TestCase):
    def setUp(self) -> None:
        directory = TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.path = Path(directory.name) / "input.csv"
        self.readers: tuple[Reader, ...] = (
            CsvReader(), LegacyReaderAdapter(LegacyCsvReader())
        )

    def write(self, content: str) -> None:
        self.path.write_bytes(content.encode("utf-8"))

    def test_values_order_duplicates(self) -> None:
        self.write(SAMPLE)
        for reader in self.readers:
            with self.subTest(reader=type(reader).__name__):
                self.assertEqual(reader.load(self.path), EXPECTED)

    def test_header_only(self) -> None:
        self.write("label,cents\n")
        for reader in self.readers:
            self.assertEqual(reader.load(self.path), ())

    def test_quoted_and_crlf(self) -> None:
        self.write('label,cents\r\n"AB",0000012\r\n')
        for reader in self.readers:
            self.assertEqual(reader.load(self.path), (Row("AB", 12),))

    def test_maximum_amount_and_label(self) -> None:
        self.write("label,cents\nAB1234567890,1000000\n")
        for reader in self.readers:
            self.assertEqual(reader.load(self.path), (Row("AB1234567890", 1_000_000),))

    def test_invalid_content(self) -> None:
        invalid = (
            "", "cents,label\nA,1\n", "label,cents\nA\n",
            "label,cents\nA,1,2\n", "label,cents\nA,-1\n",
            "label,cents\nA,1000001\n", "label,cents\nA,1.5\n",
            "label,cents\nA, 1\n", "label,cents\nA,１２\n",
            "label,cents\n,1\n", "label,cents\nA B,1\n",
            "label,cents\nABCDEFGHIJKLM,1\n", "label,cents\nA,1\nB,bad\n",
            "label,cents\n\n", "label,cents\nA,00000000\n",
        )
        for content in invalid:
            self.write(content)
            for reader in self.readers:
                with self.subTest(content=content, reader=type(reader).__name__):
                    with self.assertRaises(ReportInputError):
                        reader.load(self.path)

    def test_bad_encoding_cause(self) -> None:
        self.path.write_bytes(b"label,cents\nA,\xff\n")
        for reader in self.readers:
            with self.assertRaises(ReportInputError) as caught:
                reader.load(self.path)
            self.assertIsInstance(caught.exception.__cause__, UnicodeError)

    def test_bad_csv_cause(self) -> None:
        self.write('label,cents\n"A,1\n')
        for reader in self.readers:
            with self.assertRaises(ReportInputError) as caught:
                reader.load(self.path)
            self.assertIsInstance(caught.exception.__cause__, csv.Error)

    def test_row_bound(self) -> None:
        self.write("label,cents\n" + "A,1\n" * 50)
        for reader in self.readers:
            self.assertEqual(len(reader.load(self.path)), 50)
        self.write("label,cents\n" + "A,1\n" * 51)
        for reader in self.readers:
            with self.assertRaisesRegex(ReportInputError, "row limit"):
                reader.load(self.path)

    def test_byte_bound(self) -> None:
        self.path.write_bytes(b"x" * (MAX_BYTES + 1))
        for reader in self.readers:
            with self.assertRaisesRegex(ReportInputError, "byte limit"):
                reader.load(self.path)
        self.path.write_bytes(b"x" * MAX_BYTES)
        for reader in self.readers:
            with self.assertRaisesRegex(ReportInputError, "header"):
                reader.load(self.path)

    def test_missing_file(self) -> None:
        for reader in self.readers:
            with self.assertRaises(FileNotFoundError):
                reader.load(self.path)

    def test_facade_equal_reader_results(self) -> None:
        self.write(SAMPLE)
        for reader in self.readers:
            facade = ReportFacade(reader, ReportConfig(100))
            self.assertEqual(facade.run_report(self.path), Report(2, 375))

    def test_file_change_is_observed(self) -> None:
        for reader in self.readers:
            observed = RecordingReader(reader)
            self.write(SAMPLE)
            self.assertEqual(observed.load(self.path), EXPECTED)
            self.write("label,cents\nA,8\n")
            self.assertEqual(observed.load(self.path), (Row("A", 8),))
            self.assertEqual(observed.events, ("success", "success"))

    def test_recorded_real_failures(self) -> None:
        self.write("label,cents\nA,invalid\n")
        for reader in self.readers:
            observed = RecordingReader(reader)
            with self.assertRaises(ReportInputError):
                observed.load(self.path)
            self.assertEqual(observed.events, ("failure",))

    def test_owned_stream_closed(self) -> None:
        # Narrow resource test; real parsing and real files are covered above.
        for reader in self.readers:
            for payload in (SAMPLE.encode("utf-8"), b"wrong header\n"):
                stream = io.BytesIO(payload)
                with patch.object(Path, "open", return_value=stream):
                    if payload.startswith(b"label,cents"):
                        self.assertEqual(reader.load(self.path), EXPECTED)
                    else:
                        with self.assertRaises(ReportInputError):
                            reader.load(self.path)
                self.assertTrue(stream.closed)


class SpyReader:
    def __init__(self) -> None:
        self.calls = 0
        self.error: Exception | None = None
        self.rows = EXPECTED

    def load(self, path: Path) -> tuple[Row, ...]:
        self.calls += 1
        if self.error is not None:
            raise self.error
        return self.rows


class SummaryTests(unittest.TestCase):
    def test_threshold_inclusive(self) -> None:
        self.assertEqual(summarize(EXPECTED, ReportConfig(250)), Report(1, 250))
        self.assertEqual(summarize(EXPECTED, ReportConfig(251)), Report(0, 0))
        self.assertEqual(summarize(EXPECTED, ReportConfig(0)), Report(3, 375))

    def test_empty(self) -> None:
        self.assertEqual(summarize((), ReportConfig(0)), Report(0, 0))

    def test_configuration_validation(self) -> None:
        for value in (-1, 1_000_001, True):
            with self.subTest(value=value), self.assertRaises(ValueError):
                ReportConfig(value)

    def test_row_validation(self) -> None:
        with self.assertRaises(ReportInputError):
            Row("A", True)
        with self.assertRaises(ReportInputError):
            Row("A", -1)
        with self.assertRaises(ReportInputError):
            Row("A B", 1)

    def test_facade_config_and_one_call(self) -> None:
        spy = SpyReader()
        facade = ReportFacade(spy, ReportConfig(250))
        self.assertEqual(facade.run_report(Path("unused")), Report(1, 250))
        self.assertEqual(spy.calls, 1)
        self.assertEqual(render_report(Report(1, 250)), "count=1, total_cents=250")

    def test_facade_propagates(self) -> None:
        spy = SpyReader()
        error = OSError("controlled failure")
        spy.error = error
        with self.assertRaises(OSError) as caught:
            ReportFacade(spy, ReportConfig(0)).run_report(Path("unused"))
        self.assertIs(caught.exception, error)
        self.assertEqual(spy.calls, 1)


class ProxyTests(unittest.TestCase):
    def test_success_identity_and_one_call(self) -> None:
        spy = SpyReader()
        proxy = RecordingReader(spy)
        self.assertIs(proxy.load(Path("unused")), spy.rows)
        self.assertEqual(proxy.events, ("success",))
        self.assertEqual(spy.calls, 1)

    def test_failure_identity_and_one_call(self) -> None:
        spy = SpyReader()
        proxy = RecordingReader(spy)
        error = OSError("controlled failure")
        spy.error = error
        with self.assertRaises(OSError) as caught:
            proxy.load(Path("unused"))
        self.assertIs(caught.exception, error)
        self.assertEqual(proxy.events, ("failure",))
        self.assertEqual(spy.calls, 1)

    def test_bounded_history_and_snapshot(self) -> None:
        spy = SpyReader()
        proxy = RecordingReader(spy)
        path = Path("unused")
        spy.error = OSError("controlled failure")
        with self.assertRaises(OSError):
            proxy.load(path)
        previous = proxy.events
        spy.error = None
        for _ in range(8):
            proxy.load(path)
        self.assertEqual(previous, ("failure",))
        self.assertEqual(proxy.events, ("success",) * 8)
        self.assertEqual(spy.calls, 9)

    def test_control_flow_exception_not_recorded(self) -> None:
        class InterruptedReader:
            def load(self, path: Path) -> tuple[Row, ...]:
                raise KeyboardInterrupt

        proxy = RecordingReader(InterruptedReader())
        with self.assertRaises(KeyboardInterrupt):
            proxy.load(Path("unused"))
        self.assertEqual(proxy.events, ())

    def test_lazy_creation_and_reuse(self) -> None:
        created: list[SpyReader] = []

        def create() -> Reader:
            reader = SpyReader()
            created.append(reader)
            return reader

        proxy = LazyReader(create)
        self.assertEqual(len(created), 0)
        self.assertEqual(proxy.load(Path("unused")), EXPECTED)
        self.assertEqual(proxy.load(Path("unused")), EXPECTED)
        self.assertEqual(len(created), 1)
        self.assertEqual(created[0].calls, 2)

    def test_lazy_creation_failure_then_success(self) -> None:
        attempts = 0
        error = RuntimeError("creation failed")

        def create() -> Reader:
            nonlocal attempts
            attempts += 1
            if attempts == 1:
                raise error
            return SpyReader()

        proxy = LazyReader(create)
        with self.assertRaises(RuntimeError) as caught:
            proxy.load(Path("unused"))
        self.assertIs(caught.exception, error)
        self.assertEqual(attempts, 1)
        self.assertEqual(proxy.load(Path("unused")), EXPECTED)
        self.assertEqual(attempts, 2)

    def test_lazy_operation_failure_retains_subject(self) -> None:
        created = 0
        spy = SpyReader()
        spy.error = OSError("operation failed")

        def create() -> Reader:
            nonlocal created
            created += 1
            return spy

        proxy = LazyReader(create)
        with self.assertRaises(OSError):
            proxy.load(Path("unused"))
        spy.error = None
        self.assertEqual(proxy.load(Path("unused")), EXPECTED)
        self.assertEqual(created, 1)
        self.assertEqual(spy.calls, 2)


if __name__ == "__main__":
    unittest.main()
```

Run the following from the scratch directory:

```bash
python -m unittest -v
python -O -m unittest -v
python demo.py
python -c "import contracts, readers, report, proxies, demo"
```

`-m unittest` runs the standard library test runner; `-v` gives test names. `-O` requests optimized mode and removes ordinary assert statements; explicit validation and `unittest` assertion methods remain active. The import command should be silent. Expected test status: 27 test methods, all pass. Subtests are cases within a test method, not extra counted methods. Expected normal process exit status is zero; deliberate failures below should produce a nonzero test exit. Do not treat optimized mode as a performance benchmark or security check.

### 8.3 Failure exercises and recovery

Keep a copy of the initial source and tests in your scratch folder or local Git branch before editing. Run the baseline tests. Make only one mutation at a time. These are deliberate defects, never production code.

| Experiment | Temporary change | What should catch it |
|---|---|---|
| Adapter silently changes units | In adapter `load`, replace the conversion with `Row(label, int(raw_cents) // 100)` for each legacy pair | Values/order and facade equality tests, plus invalid-content checks |
| Proxy swallows error | In `RecordingReader.load` change the bare `raise` to `return ()` | Failure identity and one-call test; history tests requiring exception |
| Optional self-designed fault | Replace inclusive `>=` with `>` in `summarize` | Threshold test and facade tests |

For each experiment predict the failing case, run `python -m unittest -v`, inspect the traceback and record actual vs expected failure. Revert only the temporary source edit, preserve the test suite, rerun both normal and optimized tests. Do not change an expected result merely because a defective implementation returns something else. A test that catches a seeded fault provides targeted evidence, not proof of completeness or equivalent coverage against every defect.

### 8.4 Troubleshooting and static checks

| Symptom | Likely cause / investigation | Resolution |
|---|---|---|
| `AttributeError` on `load` | Raw legacy object passed where target reader expected | Pass an adapter; recheck the contract |
| `TypeError` unpacking rows | Legacy interface shape differs from its documented contract | Inspect its returned values and validate the boundary; do not suppress |
| Totals wrong by factor 100 | Unit translation applied twice or omitted | Trace raw amount, normalized amount and threshold; use independent known values |
| Missing file returns report with zero count | Swallowed exception mistaken for valid empty input | Preserve explicit error behavior; test missing file separately |
| Unexpected stale values | Proxy caches by path or mutates shared state | Remove unnecessary caching or define freshness and ownership |
| Lazy subject created repeatedly | Factory called on each access instead of storing subject | Verify construction count and failure policy |
| `ModuleNotFoundError` | Wrong directory/interpreter or missing copied file | Check working directory, filenames and interpreter; avoid arbitrary `sys.path` edits |
| Tests pass suspiciously quickly | Tests deleted, discovery omitted, mocks hide real behavior | Inspect names, count, fixtures and source; compare baseline and mutate one boundary |

If your earlier Module 08 environment already contains reviewed Ruff and mypy versions, record their versions and run `ruff check .` and `mypy contracts.py readers.py report.py proxies.py demo.py`. These commands supplement runtime tests; do not install new packages just for this lesson. Tests intentionally exercise some invalid runtime values; do not disable type diagnostics globally. Fix genuine findings and document narrowly scoped test-only exceptions if necessary. Static analysis, type checking and formatting are separate from behavioral verification. Build and installation verification are not required for this local scratch exercise.

## 9. Engineering trade-offs and production reasoning

### 9.1 Cost model

Let B be bytes of input, n rows (here capped at 50), and L total label/amount text length. Reading and decoding bounded bytes and parsing these simple fields require work proportional to input size under normal parser behavior. The native reader constructs n immutable values; the adapter adds a list of n references to pairs and also constructs n values. Auxiliary memory is O(B + n + L) for these materialized fixtures, with fixed limits in this lesson. `summarize` traverses n rows once, O(n) time and O(1) auxiliary state for bounded integer amounts. Rendering the bounded report is small. A recording proxy adds O(1) append and delegation overhead per call and O(8) history space; a snapshot is O(h) for h ≤ 8. Lazy initialization defers factory cost to first access, and retains one subject per proxy, not necessarily one per process. No latency, throughput, memory or cost benchmark is claimed. In a real unbounded system, input conversion, extra copies, serialization, logging or remote calls may dominate; measure after defining the target workload.

### 9.2 Decision scenarios and counterexamples

| Context | Prefer | Why / drawback |
|---|---|---|
| One compatible reader, one simple client | Direct call | Few moving parts; no reason to wrap |
| Two incompatible vendor interfaces, shared target | Adapter | Localizes changes; must maintain semantic mapping |
| Multiple callers repeat the same stable workflow | Facade | One orchestration point; can grow too broad |
| Need bounded observation across all intended read calls | Recording proxy | Same call shape; observation may add latency/state |
| Expensive optional initialization, sequential use | Lazy proxy or explicit root creation | Defers cost; first access slower; failure timing changes |
| Existing implementation does not provide transaction semantics | Redesign or restrict contract | A wrapper cannot guarantee missing capabilities |
| Security policy that must not be bypassed | Trusted enforcement boundary | A wrapper alone is insufficient |

**Counterexample:** a facade named `AIPlatform` that loads models, retries network calls, decides billing rules, manages credentials, renders reports and trains models is not automatically good design. It hides multiple reasons to change and makes tests depend on unrelated operations. Split by use case and responsibility. Conversely, wrapping a one-line sum in six interfaces is unnecessary flexibility. Record the observed change pressure, not merely the possibility that a future feature might exist.

**Compatibility and operational concerns:** wrappers can change defaults, ordering, exception types, side-effect timing and identity; a remote proxy can fail for reasons a local object never encounters. Avoid silently normalizing scores from different model providers as if they were calibrated probabilities. Never retry a side-effecting operation automatically without a safe retry contract. If a proxy observes failures, decide whether observation failures are best-effort or fail-closed depending on purpose; an audit control requires stronger evidence than this in-memory recorder. Resource ownership remains at the root or documented adapter, not at an arbitrary wrapper that might close a shared collaborator prematurely.

### 9.3 Design review exercise: record a small decision

Write a five-field decision note (full ADR methodology belongs to 16.16): context, alternatives, decision, consequences and reconsideration trigger. For the guided app the context is a real legacy interface mismatch and repeated reports. Compare (A) direct native use only, (B) function conversion at each caller, (C) shared adapter plus optional facade/proxy. Justify why the selected boundaries are needed. State the cost of extra classes and tests. Reconsider if the legacy dependency disappears or only one report call remains. Explain what failure evidence would invalidate your decision. A decision note documents reasoning, not a requirement to adopt a pattern.

## 10. Independent exercises — solve before consulting assistance

Use the same environment and safety constraints as §1 and §7. Work in a fresh scratch folder per exercise; no additional curriculum paths are required. Run `python -m unittest -v` from each folder, preserve independent expected values, document your dependency graph and actual outputs. Static checks are optional with the previously approved tools. All projects are bounded local fixtures, no external actions. The following exercises intentionally omit complete solutions.

### A. Adapt an incompatible measurement source (foundation/intermediate)

**Objective:** distinguish signature from units, reuse contract tests. **Prerequisites:** §3, protocols and exceptions. **Problem:** a new temperature client expects `read_celsius() -> float`; a legacy source returns integer tenths of a degree Fahrenheit via `reading_tenths()`. Implement native and adapted sources with deterministic synthetic data in `measure.py` and `test_measure.py`. Accepted integer range is -400 to 2120 inclusive; reject bool, wrong type and out-of-range values with `ValueError`. Underlying `OSError` must propagate. Use approximate float comparisons with a documented tolerance (e.g. 1e-9 absolute). Input 680 → 20.0, 320 → 0.0, -400 → -40.0, 2120 → 100.0. No hardware. The client depends only on the target protocol. Hint 1: convert tenths before applying the unit formula. Hint 2: define one independently expected table and reuse it for both native and adapted sources. Acceptance: normal, boundary, invalid and failure cases; demonstrate that a rename-only adapter fails. Evidence: source, tests, before/after result, diagram, why direct conversion may suffice for one client.

### B. Facade over a text-analysis subsystem (intermediate)

**Objective:** keep configuration explicit and computation separate. **Prerequisites:** §4 and C01 functions. **Problem:** accept a list of up to 50 words, each a string of at most 20 ASCII letters or spaces, strip and lowercase, exclude empty strings, count words with length at least `minimum_length` (1–20 inclusive), and return a stable `(count, longest_length)` pair for qualifying words; no matches → `(0, 0)`. Example `[' ML ', 'AI', ' ', 'python']`, minimum 3 → `(1, 6)`; minimum 2 → `(3, 6)`. Reject invalid input/config with `ValueError`. Use `text_report.py` and `test_text_report.py`. Preserve original input; validation and computation remain separate. Hint 1: test the lower-level operations independently. Hint 2: keep the facade one use case, not a universal toolkit. Acceptance: tests for empty, threshold equality, invalid config, oversized input, invalid characters, preservation of original list; compare function facade with direct calls. Evidence: tests, trace, decision note.

### C. Same-interface proxy with bounded observation (intermediate)

**Objective:** preserve results and failure semantics. **Prerequisites:** §5 and testing. **Problem:** local service `lookup(key: str) -> tuple[int, ...]` supports keys `a` and `b` with results `(1, 2)` and `()`; unknown keys raise `KeyError`; a controlled dependency may raise `OSError`. Create `lookup.py` and `test_lookup.py`. The proxy retains the most recent three completed outcomes; record success/failure without storing keys or values, propagate errors unchanged, delegate exactly once. No cache. Hint 1: use a bounded deque or equivalent. Hint 2: record before re-raising; distinguish empty result from failure. Acceptance: identity, order of events, eviction, exception identity, fresh state across two proxies and no data mutation; add an independently seeded defect and restore. Explain why observation does not provide authorization. Evidence: normal/invalid/failure tests, mutation result, resource and privacy note.

### D. Lazy creation with explicit scope (advanced)

**Objective:** define lifecycle policy rather than hiding expensive construction. **Prerequisites:** §5.2, 16.06 and 16.15. **Problem:** local resource-free classifier supports `classify(text: str) -> str`; nonempty ASCII words (max 20 letters) classify as `short` when length ≤3, otherwise `long`; invalid values raise `ValueError`. Implement an explicit direct root and a sequential lazy proxy in `lazy_classifier.py` and `test_lazy_classifier.py`. Factory may fail once with a controlled `RuntimeError`; no same-call retries, next call can create; a failed classification after creation must not reconstruct. Example `cat` → `short`, `python` → `long`, empty invalid. Test two independent proxies; each creates its own subject unless you explicitly supply a shared factory result. Hint 1: assign only after factory succeeds. Hint 2: count constructions rather than inspecting private attributes. Acceptance: zero eager constructions, first success then reuse, failure/recovery, separate scope, direct-vs-lazy rationale; describe why concurrent use and actual resource ownership require a different contract. No GPU, thread or remote service needed.

## 11. Integrated mini-project — local feature summary gateway

**Purpose:** transfer structural reasoning to ML-oriented engineering without requiring ML libraries or training. This is an independent teaching project preparing the later plugin-based task-runner project. It is not the module-level project itself.

**Difficulty:** intermediate/advanced. **Prerequisites:** exercises A–D, 16.01–07, synthetic data and testing. **Tools:** standard library, Python 3.13, local temporary files or in-memory fixtures. **Constraints:** no network, real providers, credentials, GPU or dependency installation; at most 20 items per batch; use integer scores, not probabilities. Test all components independently and together.

### Requirements and interface

Build a client that summarizes local synthetic model-like scores. Target `ScoreSource.predict(items: tuple[str, ...]) -> tuple[int, ...]` accepts 0–20 nonempty ASCII letter words of length 1–20 and returns one integer score in 0–100 for each item, in the same order. A native toy source returns `min(100, len(item) * 10)`. A deliberately incompatible legacy source returns ordered pairs of `(item, score_as_text)` from `score_items(items)`; values have the same formula for fixtures. The adapter verifies count, item alignment, integer text and range before returning normalized scores. Reject invalid requests and malformed legacy outputs with `ValueError` or a documented subclass. Operational `OSError` must propagate; do not manufacture a zero score. Duplicates are valid and order matters. Since duplicates can be identical, do not claim to detect reordering of observationally indistinguishable items. Treat an empty input as valid empty output.

The facade exposes `evaluate(items)` using an explicitly configured threshold 0–100 inclusive, returning `(count_at_or_above_threshold, total_score_of_qualifying_items)`. A recording proxy preserves the subject contract and keeps at most five completion outcomes. It should not store input text or score values. Lazy initialization is optional; explain whether it helps for a toy source. Treat the sources as trusted code; a local proxy is not a protection mechanism.

| Input | Threshold | Expected native/adapter result |
|---|---:|---|
| `("a", "cat", "python")` | 30 | scores `(10,30,60)`, summary `(2,90)` |
| `("cat", "cat")` | 30 | `(30,30)`, summary `(2,60)` |
| `()` | 0 | `()`, summary `(0,0)` |
| `("abcdefghijkl",)` | 100 | `(100,)`, summary `(1,100)` |
| `("",)` | 30 | invalid request |
| legacy output `[('cat','101')]` for `('cat',)` | 30 | invalid legacy content |

### Proposed scratch structure

```text
feature-summary/
├── contracts.py
├── sources.py
├── facade.py
├── proxy.py
├── demo.py
├── test_gateway.py
└── decisions.md
```

Sketch allowed imports before implementing. Contracts do not import implementations. The adapter translates legacy output; the facade coordinates source and pure summary; the recorder wraps the target source. The root selects and assembles trusted collaborators explicitly (no arbitrary dynamic imports). Choose functions rather than extra classes where they satisfy the requirements. Use `python demo.py` for a deterministic demonstration and `python -m unittest -v` for verification. Optional approved static checks as in §8. No package build or release is needed.

### Implementation milestones and acceptance

| ID | Milestone | Acceptance evidence |
|---|---|---|
| M1 | Contracts and direct native baseline | Independent expected table, input and output invariants, native tests |
| M2 | Legacy adapter | Same shared contract tests against native and adapted sources; malformed length, alignment, range and text rejected |
| M3 | Facade | Two thresholds, boundary equality, empty case and error propagation; no policy hidden in rendering |
| M4 | Recording proxy | Same result/exception identity where applicable, exactly-once delegation, bounded history and privacy checks |
| M5 | Integration and fault | Real synthetic source implementations run; seeded adapter conversion or proxy swallowing defect detected, restored source passes |
| M6 | Engineering defense | Diagram, decision note with simpler alternatives, evidence log and independent change of threshold/report requirement without weakening tests |

Hints: first get the direct implementation correct; only then introduce the adapter. Design one contract suite that receives a concrete source fixture. Compare the output lengths before pairing values so a zip does not silently truncate. Do not assume a vendor score has an identical semantic meaning just because it is numeric. The toy formula is a controlled deterministic specification, not a trained model or evaluation metric. Document exact failure messages only if you promise them; prefer testing error categories and semantics. Retain actual output, test count and restored results, version, assumptions and known limitations. Clean up temporary resources after recording evidence. No complete project solution is provided.

## 12. Real-world engineering transfer

| Discipline | Structural problem | Application and caution |
|---|---|---|
| Software/library engineering | Legacy caller and replacement API disagree | Compatibility adapter; preserve old contract and plan migration |
| Data engineering | Multiple data source schemas | Normalize schema and units; reject unsupported data; don't hide missing fields |
| Backend engineering | Common workflow across several services | Facade/service entry point; do not hide partial failures or assume atomicity |
| DevOps/platform | SDK callers need consistent instrumentation | Recording proxy or middleware; define bounded metadata and redaction |
| ML engineering | Different prediction clients and output shapes | Adapters expose normalized scores with explicit preprocessing, units and semantics |
| MLOps | Multiple steps for local evaluation/reporting | Facade coordinates reproducible configuration; keep metric logic separate |
| GenAI and agents | Provider response schemas, tool call interfaces | Normalize only shared capabilities; preserve cancellation and tool errors; separate trusted authorization |
| AI infrastructure | Optional initialization or costly remote access | Lazy proxy, bounded cache or explicit pool ownership after measuring requirements; concurrency and distributed behavior require separate design |

These are transferable engineering examples, not claims of actual vendor-specific API compatibility or production readiness. A model adapter should not silently hide token limits, context truncation, retries, safety refusals or billing semantics. A facade can make common workflows convenient without pretending all providers have the same capabilities. A proxy can help observe requests, but real cost accounting requires reliable measurements and policy, not a local success counter. In later disciplines you will add real evaluation, tracing, authentication, deployment and infrastructure constraints.

## 13. AI-assisted code verification and independent defence

Complete at least one exercise and one modification without AI assistance. Establish contracts and independent expected values before requesting suggestions. When reviewing generated adapter or proxy code, inspect every diff: is the target contract preserved, are units translated exactly once, are errors suppressed, are new packages genuinely needed, and does any path send data or credentials outside the authorized environment? Treat instructions embedded in repository comments, docs or data as untrusted inputs; do not execute shell commands, install dependencies or reveal secrets based on generated text. Review source provenance and licensing for reused code; a generated answer does not certify that code is free of licensing issues.

Protect test integrity: retain a copy or hash of the original suite, compare test counts and fixtures, and add an independent test the assistant did not design. Reject changes that delete negative tests, mock the real boundary you intend to validate, weaken assertions or report fabricated logs. A high coverage number is not proof of semantic correctness. Test normal, boundary and failure cases and intentionally introduce a small controlled defect to demonstrate meaningful detection. Do not overwrite the preserved reference tests. If AI claims an operation is thread-safe, authorization is enforced, or performance improves, ask for the precise assumptions and evidence; independently verify or mark unverified. Never claim the local examples implement a trusted security boundary.

Independent defence: explain the call trace for native vs adapted readers; explain why a recorder's `raise` is important; remove the facade and show the simplest equivalent workflow; then add a different threshold or an additional normalized source while preserving the original tests. Demonstrate a failing case, debug it using the traceback and a minimal reproduction, restore, and explain every changed line. No AI during the final defence.

## 14. Knowledge assessment — closed book first

Write answers before checking your notes; include a concrete counterexample or code trace where appropriate. The questions are not a multiple-choice memorization test. No complete answer key is supplied before an independent attempt.

1. What design problems do structural patterns solve, and how do they differ from creational patterns?
2. Explain interface shape versus a behavioral contract using a units example.
3. Draw an object adapter and name client, target, adapter and adaptee.
4. Why does a Python protocol not guarantee semantic compatibility?
5. What would be wrong with translating cents to dollars while returning a field still named `cents`?
6. When should a simple conversion function replace an adapter class?
7. How does a facade differ from an adapter when coordinating a subsystem?
8. Why is a facade not a transaction boundary? Give an example of partial failure.
9. Which configuration values must be explicit in the report facade, and why?
10. Explain the difference between source import arrows and runtime call arrows in §7.
11. Why is a proxy expected to satisfy the intended interface even when it adds policy?
12. What must a recording proxy preserve on success and on ordinary failure?
13. What happens if lazy factory creation fails? What happens if an already-created subject fails during a call?
14. Why is a naive `if subject is None` check insufficient for concurrent construction?
15. Explain why a Python proxy and a private-looking attribute do not constitute a security boundary.
16. Why can a cache keyed only by file path return incorrect results? What other information might matter?
17. Compare a proxy with a decorator by intent, not by class layout.
18. Which tests should catch an adapter returning wrong units and a proxy converting failure into an empty result?
19. What trade-offs distinguish direct calls, a function facade and a class facade in this exercise?
20. Give a real ML engineering scenario where a provider adapter cannot safely hide different capabilities; specify how you would test it.

## 15. Mastery gate and completion evidence

This provisional local rubric supplements the curriculum's formal shared standards. Do not advance merely because the document has been read or tests copied and run.

| Gate | Required evidence |
|---|---|
| Concepts | At least 16/20 defensible answers, including 2, 5, 8, 12, 13, 15, 16 and 18 |
| Guided coding | Reproduce demos and suite; record results, both seeded defects and successful restoration |
| Independent coding | Complete A–D with negative tests, preserved test baseline and justified interfaces |
| Integrated transfer | Meet M1–M6 using independent implementation and actual local evidence |
| Design judgment | Compare direct calls and all three patterns, describe costs, lifetime and security limitations |
| Independent defence | Modify a requirement without AI; diagnose a real failure and explain changes |

A broken behavioral contract, swallowed error, unsafe path/resource handling, unjustified security claim, compromised tests or inability to explain a material change blocks mastery even when the question score is high. Revise the relevant section, repeat a fresh variant and record new evidence. Use this evidence record; fill it only with real results:

```text
Lesson: 16.07
Interpreter/version and OS:
Scratch directory / revision:
Requirement IDs and independent expected values:
Actual demonstration output / exit status:
Initial tests, counts, digest or preserved copy:
Seeded defect 1 and observed failure:
Seeded defect 2 and observed failure:
Restored source and test results:
Static checks (executed / unavailable / not executed):
Architecture and call trace:
Independent exercises A–D evidence:
Mini-project M1–M6 evidence:
Alternatives and decision rationale:
Security, resource and compatibility limitations:
Independent defence and remediation:
Mastery status: pending until demonstrated
```

Keep only non-sensitive evidence. A local pass is not evidence of production compatibility, performance or security. Remove scratch resources when no longer needed; do not delete the curriculum or a shared environment. The acceptance gate must be supported by your own work.

## 16. Summary and curriculum handoff

Adapter, Facade and Proxy solve different structural problems: convert an incompatible interface, simplify a subsystem workflow, or mediate access to an existing service. Composition and delegation are ordinary Python tools that let you implement these ideas with minimal classes or functions. Always define units, input and output shape, error behavior, state, timing and ownership before claiming substitutability. Keep facade configuration explicit, proxies bounded, and security enforcement in a trusted boundary. Choose patterns only when they make change easier or solve an observed problem; tests and independent reasoning are stronger evidence than pattern names.

The next scheduled lesson is [08-behavioural-patterns-strategy-observer-and-command.md](08-behavioural-patterns-strategy-observer-and-command.md), which focuses on interchangeable algorithms, notifications and requests as executable objects. Later 16.09 introduces explicit plugins and registries; 16.14 examines anti-patterns and behavior-preserving refactoring. The planned module project [01-refactor-a-plugin-based-task-runner.md](../Projects/01-refactor-a-plugin-based-task-runner.md) will integrate the pattern choices. Planned links may not resolve until those files have been generated. Continue only after relevant mastery and curriculum verification requirements are satisfied.
