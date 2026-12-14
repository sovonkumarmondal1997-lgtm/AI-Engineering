# 06 — Creational Patterns: Factory, Builder and Singleton Alternatives

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC02-Design-Patterns-Plugins-and-Registries/`  
**Lesson:** 16.06 | Category schedule: 26/77 | Module schedule: 07/23 | Requested module schedule: 07/21  
**Teaching baseline:** Python 3.13; standard library only.  
**Level:** Foundation → intermediate → advanced engineering judgment.

## 1. Purpose, prerequisites and learning progression

In the preceding lesson you learned to select a design pattern based on a recurring problem rather than its name. This lesson focuses on **the creation and lifetime of objects**. Imagine a data-processing tool that must read CSV today and JSON tomorrow, or an ML evaluation program that needs a correctly configured plan assembled from several independent choices. The task that uses an object should not have to know every detail of constructing it. At the same time, constructing one object using one ordinary class call should not require an elaborate framework.

You will learn to choose between direct construction, factory functions, Factory Method, Abstract Factory, a validated configuration object, Builder and explicit shared-instance ownership. The examples are intentionally small, single-process and synchronous. They build on SC01's separation of concerns and manual dependency injection. Structural patterns, behavioural patterns, plugin discovery, public API evolution and distributed lifecycle management belong to subsequent lessons or disciplines.

### 1.1 Learning objectives

After this lesson you should be able to:

- Identify the responsibilities of object selection, construction, configuration, usage, ownership and cleanup.
- Implement a factory function that selects one trusted implementation and rejects an unsupported choice without masking construction failures.
- Distinguish an ordinary factory function, the formal Factory Method pattern and an Abstract Factory for coherent product families.
- Explain when named arguments and a validated dataclass are simpler than a Builder; implement a staged builder with final validation and independent product snapshots.
- Explain a Singleton's identity and access goals, detect reinitialization and global-state problems, and compare it with explicit sharing and scoped lifetimes.
- Verify creation and behavioral contracts using real implementations, negative cases, independent expected values and deliberately introduced defects.
- Justify design choices in a local data or model-adapter application and independently modify them without unnecessary abstractions.

### 1.2 Prerequisites and self-diagnostic

| Prerequisite | Quick diagnostic | Revision if needed |
|---|---|---|
| C01 Module 04 — functions and callables | Store a class or function in a variable and invoke it | 04.01, 04.08 |
| C03 Module 10 — classes, `__init__`, composition, dataclasses | Explain why two ordinary class calls usually yield distinct mutable objects; define a validated config | 10.01–02, 10.05–09 |
| C03 Module 11 — type hints and protocols | Explain why an object may satisfy a protocol without inheritance | 11.06–07, 11.09 |
| C03 Module 12 — context managers | Describe what happens to an owned resource when `with` exits after an exception | 12.06–07 |
| C04 Module 08; C05 Module 09 | Import local modules; run `unittest`; distinguish a failing test from an import error | Modules 08, 09 |
| Module 16 SC01, 16.05 | Draw a service depending on a supplied collaborator; explain why a pattern needs justification | 16.01–04, 16.15, [16.05](05-pythonic-design-patterns-overview.md) |

Answer before reading on: Is passing an already-created object the same operation as calling a factory? Does `frozen=True` validate a dataclass's field values? Can `__init__` return the newly created object? Does a protocol guarantee correct behavior? Answers: no; no; no (it must return `None`); no. If you cannot justify these answers, revise the corresponding prerequisites. Construction internals are introduced only at the level needed for reasoning here; see C03 Module 13 for the detailed object model.

### 1.3 Learning plan and environment

Allow approximately 3–5 hours for theory and guided work, plus independent exercises. Time spent is not mastery evidence. Follow **understand → predict → run → trace → test a failure → modify → defend**. Use a fresh local scratch directory outside the curriculum tree. All examples are original synthetic data. Do not install dependencies, call cloud APIs, load models, execute third-party plugin code or use customer data. A virtual environment is useful for selecting an interpreter, not a security sandbox.

```bash
python --version
python -c "import sys; print(sys.executable)"
```

Use the intended Python 3.13 environment. On Windows, substitute the actual environment interpreter path if `python` selects a different executable. Commands in the guided activity run from its scratch directory. Save the input fixtures, initial tests and expected results before changing the implementations. The independent activities later are specifications, not worked solutions.

## 2. What is object creation, and who should control it?

An **object** has an identity, a type and a value or state. A **constructor call** such as `CsvReader()` requests an instance. A **product** is the object returned to the caller; a **creator** makes or supplies it. A **construction policy** decides which concrete implementation and parameters to use. A **lifetime** is the interval over which the object is useful and valid, while an **owner** is responsible for managing that lifetime and closing resources where needed. A **scope** describes which consumers may share the instance, for example one report run or one application process.

In ordinary Python class creation, the call to the class goes through its metaclass call machinery; for ordinary classes, `__new__` creates or supplies the object and `__init__` initializes it if the returned object is an instance of the class. `__init__` must not return a value other than `None`. Custom metaclasses and unusual `__new__` implementations can alter the default behavior. The factory pattern does not require modifying this machinery. Calling a function that returns `CsvReader()` is already useful creation indirection.

### 2.1 Start with the smallest viable solution

For one reader with no runtime configuration, construct it where application assembly takes place and pass it to the consumer. If the consumer creates it internally, a later change to another format may require changing the consumer. Do not move every constructor behind a factory: the extra boundary earns its place only if it concentrates a decision that would otherwise be repeated, difficult to test, or coupled to volatile infrastructure.

```text
Direct creation (one implementation)
  application assembly -> CsvReader() -> reader instance
  application assembly -> ReportService(reader, config, stats)

Creation with selection (multiple implementations)
  configuration -> create_reader(kind) -> selected reader instance
  application assembly -> ReportService(reader, config, stats)
  ReportService -> reader.read(text)
```

Arrows in this diagram describe creation and runtime calls, not Python imports. Object creation and operation are different decisions. A service may consume the same `Reader` contract for its lifetime whether a factory or a direct call supplied it. Factories can create new objects, return existing ones or delegate creation elsewhere; their contracts should specify which. In our guided example, the reader factory promises a fresh reader every time.

### 2.2 Why this matters

If every call site independently interprets a configuration flag, constructs a client, sets timeouts and decides who closes it, maintenance becomes fragile. A creation boundary can enforce a single selection policy, reject unsupported choices and keep construction out of business logic. But it also adds a lookup or delegation step, additional public or internal interfaces and tests. An object that needs only a few immutable values is often better represented by a normal dataclass. Creation should not be confused with object orchestration or with algorithm selection inside every operation.

| Responsibility | Question | Owner in a small application |
|---|---|---|
| Select | Which implementation fits the configuration? | Assembly code or factory |
| Validate | Are required fields and invariants satisfied? | Boundary and product constructor |
| Construct | How is the object instantiated? | Direct call, creator or builder |
| Use | What operations does the product support? | Consumer through a contract |
| Share | Who gets the same identity? | Composition root or explicit scope owner |
| Release | Who closes or disposes resources? | The owner, typically a context manager |

Configuration errors should usually be detected before expensive allocation. A factory creating multiple resources must account for partial failure. In a real application, an unsuccessful second allocation should release the first rather than leaving a half-created object alive. Section 6 addresses ownership; network and GPU resource management are not implemented in this lesson.

## 3. Factory functions and configuration-driven creation

### 3.1 A factory function is not necessarily Factory Method

A factory function returns a product, usually with a stable interface. It can hide construction parameters, select a class, provide defaults or translate a validated configuration. It need not be a class method, use inheritance or implement a formal GoF pattern. In Python, classes are callable, so a mapping from known names to class objects can hold creation callables rather than pre-created objects.

For a user-facing format choice, consider this evolution:

1. Requirement A: only CSV is supported. A direct `CsvReader()` call is enough.
2. Requirement B: CSV and JSON are selected at runtime. One `if`/`elif` in the composition root may still suffice. If several entry points must use the same selection policy, extract `create_reader`.
3. Requirement C: unknown formats must fail predictably; the factory must not interpret them as executable import paths. Use a fixed, reviewed allowlist. Never evaluate user input as code, call `eval`, or dynamically import an arbitrary name merely because configuration supplied it.
4. Requirement D: reading and reporting must stay independent. The reader translates text into numeric records, and the service operates on the records. The factory is not a reporting algorithm.

The guided implementation in §7 uses a mapping keyed by `csv` and `json`. When the selected value is a class object, evaluating `factories[kind]()` first performs lookup and then invokes the class. The mapping is constructed in the function, not at import time with resource instances. Because only lookup validity is handled, an exception from the actual constructor propagates. A broad `except KeyError` covering both lookup and invocation could incorrectly report a constructor defect as an unknown format. Distinguish the operation that can fail from the exception type alone.

### 3.2 Design the product interface and failure contract first

Our `Reader` contract is `read(text: str) -> tuple[int, ...]`. CSV and JSON differ in syntax; once parsing is successful, both return ordered nonnegative integer values. Their format-specific acceptance sets differ; the common abstraction does not promise that arbitrary identical raw text works with both. The service selects the right reader for the configured representation. A structural `Protocol` documents the shape for static checking, not automatic runtime validation. Real parsing and contract tests verify the semantics. This is a practical application of dependency inversion and interface segregation from SC01, without adding an interface for every class.

A good factory contract states supported choices, normalization (here none: case-sensitive), return contract, fresh versus shared lifetime, and error behavior. Never silently default from an unrecognized value to a different format. That can turn configuration defects into silent data corruption. If a default is appropriate for missing input, define missing and invalid separately and test both. An allowlist controls selection, not the trustworthiness of arbitrary implementations. Here every implementation is local reviewed code, and there is no plugin discovery. The explicit extensible registry is taught in 16.09.

## 4. Formal Factory Method and Abstract Factory

### 4.1 Factory Method — creation as a customization point

Suppose a base report workflow already exists with a shared operation `total`. Its subclasses vary only the product that the operation uses. The formal Factory Method pattern makes product creation an overridable operation of a creator. The base class calls that operation rather than constructing a specific product. The subclass supplies the product. It can be abstract or have a default implementation. Use it when inheritance is already appropriate and the inherited workflow needs a creation hook, not merely because two types exist.

```text
                  ReportJob (creator)
                  total(text)
                      |
                      calls self.make_reader()
                      v
                  make_reader() -> Reader (product contract)
                     ^                      ^
                     | override             | implements
          CsvJob / JsonJob          CsvReader / JsonReader
```

In §7 `ReportJob` derives from `ABC`, and `@abstractmethod` marks its creation method as required. Ordinary subclasses that leave abstract methods unimplemented cannot be instantiated. This does not enforce that a method returns the correct result; that is the behavior contract. `CsvJob().total(...)` executes the inherited operation; method lookup for `self.make_reader()` chooses the override in `CsvJob`. The base workflow uses the returned reader's `read` operation and calculates a total. `JsonJob` changes creation but not the workflow. Notice that the base class itself still has a dependency on the `Reader` contract, not on a format-specific creation decision. For the purposes of this small teaching module the concrete classes and creator share a source file; in a larger system you may separate modules after observing real change pressure.

**Compare with a factory function:** if the base workflow does not otherwise justify subclasses, a function taking a `Reader`, or a function that accepts a reader factory, is simpler. Subclasses increase type relationships and require maintenance of the override contract. The pattern is not the same as a static method returning an object or an alternate constructor such as `from_config`. A method named `make_reader` alone does not establish the pattern: its role as an overridable creation hook in the creator workflow is important.

### 4.2 Abstract Factory — create a coherent family

When selection applies to several products together, you may need more than a single factory. Suppose a tool must read and write the same format. CSV reader + CSV writer and JSON reader + JSON writer are product families. Choosing their concrete classes independently at multiple places can accidentally pair a CSV reader with a JSON writer.

```text
                      FormatFamily contract
                   make_reader()   make_writer()
                           ^           ^
                           |           |
                  +--------+-----------+--------+
                  |                             |
               CsvFamily                     JsonFamily
               /       \                     /       \
         CsvReader   CsvWriter          JsonReader   JsonWriter
```

The client can receive one family and request both products without inspecting the format name. `round_trip` in §7 demonstrates that a family preserves a valid tuple when it writes then reads it. A writer requires a tuple of valid integers within the declared row and value limits. It does not accept arbitrary user data; validating untrusted input occurs at the reader or a separate boundary. Pairing the methods does not mathematically prove compatibility; a badly implemented family can still mix formats. Test the family as a whole.

Abstract Factory is a design role, not a demand to use Python's `ABC`. The example uses a `Protocol` and plain classes to demonstrate the two-product family. If a tuple of two factory callables or a small config record communicates the same relationship more clearly, choose that instead. Adding another variant usually involves a new family; adding a new product type to the family contract requires updating every existing family. That change cost is why a family abstraction should not be introduced when only one product varies.

| Concept | Primary change axis | Typical simplest Python form |
|---|---|---|
| Factory function | Which one product to construct? | Function with conditional or callable mapping |
| Factory Method | Which product should an inherited workflow obtain? | Overridable creation method in a base creator |
| Abstract Factory | Which matching set of products? | Object/record exposing family creation operations |
| Dependency injection | Who supplies collaborators? | Ordinary arguments; possibly a factory argument |

These choices can coexist. For example, an application may use a factory function to choose a family, then pass the family to a service. Do not stack them in a simple program without a reason. In the guided exercise they are deliberately side-by-side alternatives, not all required parts of one production architecture.

## 5. Validated configuration and Builder

### 5.1 Prefer ordinary construction for simple configuration

A constructor with named arguments often solves the problem. For three fields, `ReportConfig(kind="csv", max_rows=20, label="total")` makes the meaning explicit and exposes default values. A `@dataclass` generates an initializer for its fields. `__post_init__` is called by the generated initializer and can check invariants. `frozen=True` restricts ordinary field reassignment, but does not validate the input and does not make mutable nested values deeply immutable. Our config uses strings and integers, which are immutable values, and explicit runtime checks. `bool` is a subclass of `int`; a range check alone can accept `True` as one. Our config deliberately checks `type(value) is int` to reject booleans and subclasses under this narrow contract. Annotations help humans and static tools, not runtime validation.

Validation in the product matters because a caller may construct the dataclass directly and bypass the factory. The factory should not be the only place a product invariant is enforced. When configuration comes from TOML, environment or a CLI, convert strings at the configuration boundary, reject invalid combinations and supply typed values. Do not scatter `os.getenv` calls through product methods or store raw credentials in config representations. Here configuration is supplied directly as trusted local values; no environment lookup is needed.

### 5.2 The problem that justifies Builder

Now consider an evaluation plan for a fictional local model-evaluation job. Several phases may contribute decisions: an input format is selected, a user chooses metrics, a policy selects slices and a budget sets the maximum number of records. The final plan requires at least one metric and one slice. The slice `all` cannot be mixed with other slices. The plan should remain valid and unchanged when later selection changes.

Builder is useful when collecting these decisions incrementally, assembling nested parts or supporting multiple recipes. It separates a potentially incomplete mutable **construction state** from the final usable **product**. A builder method can return `self` for fluent chaining, but chaining is just syntax. A builder can be used step by step without chaining. A fluent interface is not necessarily a Builder, and a builder need not use inheritance.

```text
source selection    metric selection    slice selection    row budget
       \                   |                  |                 /
        +------------------+------------------+----------------+
                                  |
                         EvaluationPlanBuilder
                       mutable, possibly incomplete
                                  |
                         build() validates/snapshots
                                  |
                         EvaluationPlan (immutable)
```

The participants in a classic Builder design may include a director (a reusable construction recipe), a builder interface, concrete builders and products. The example implements one concrete builder and a simple recipe function `smoke_plan`. It does not introduce an abstract builder or director class, since no second representation is required. It demonstrates staged construction, validation and the reusable recipe. If the entire configuration arrives at once, a direct `EvaluationPlan` call with tuples is clearer. If multiple representations eventually require the same staged construction procedure, formalize that interface then.

### 5.3 Validate at the right time

Validation has three layers in this example:

- At each step reject unknown values, duplicates, conflicting slices and invalid row limits before mutating builder state.
- At `build()` ensure required selections are present and construct the product using snapshots (tuples copied from internal lists).
- In the product constructor enforce all invariants again, including direct construction and cross-field combinations. This duplicates some checks intentionally: early feedback and the final invariant are different responsibilities. If rules expand, factor shared predicates without allowing a bypass. Never rely on `assert` for public runtime validation; optimized execution may remove assertions.

A failure should not produce an invalid plan or perform work. A builder here may be reused after a successful build; each product is independent of later builder changes. The builder is mutable and intended for one owner; it is not safe to share across concurrent requests. A reset policy, copy policy or one-shot builder would be a valid alternative if clearly documented. Do not open files or load model weights just to collect configuration options. Build the plan first; then create resources in an explicitly owned execution scope.

## 6. Singleton concepts and explicit lifetime alternatives

### 6.1 Identity versus equality versus availability

Singleton traditionally combines restricting a class to one instance in a defined context with a shared access mechanism. That is stronger than merely choosing to share an object. A single shared `RunStats` object in the composition root does not prevent someone from creating another `RunStats` object intentionally. It is not a Singleton pattern; it is scoped sharing. `a is b` compares identity, while `a == b` can compare values. Two objects may be equal but not identical.

Engineers sometimes want shared caches, connection pools, model runtimes or configuration. A common mistake is to turn them into globally accessible state just to avoid passing them through function arguments. This hides dependencies and ownership, makes tests order-dependent and may mix users or configurations. It also makes resource cleanup ambiguous. Start with explicit sharing; enforce stronger uniqueness only if the domain has an actual requirement and you know the intended scope.

### 6.2 A deliberately flawed Singleton experiment

Save this as `singleton_demo.py` in the scratch directory. It is a counterexample, not a recommended implementation.

```python
"""Deliberately flawed teaching specimen; not application code."""


class GlobalCounter:
    _instance: "GlobalCounter | None" = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self) -> None:
        self.count = 0  # Reinitialization bug on every ordinary class call.


if __name__ == "__main__":
    first = GlobalCounter()
    first.count += 1
    second = GlobalCounter()
    print(first is second)
    print(first.count, second.count)
```

Predict the output before running `python singleton_demo.py`:

```text
True
0 0
```

Trace it: the first call uses `__new__` to create and cache the object, then initializes `count` to zero. After increment, the second ordinary class call receives the same object from `__new__`, and `__init__` runs again, resetting the state. Identity is preserved but the intended lifetime behavior is broken. Guarding initialization would address this particular bug, but would not solve hidden global access, thread races, subclass behavior, cleanup, conflicting initialization arguments or cross-process uniqueness. Do not "fix" the example by making the global access more sophisticated. Replace it with explicit ownership as in §7.

### 6.3 Module-level state and process boundaries

Ordinary imports usually reuse the module object cached in `sys.modules` under its import name. A module may hold a shared instance, and a module-level constant containing immutable configuration is often harmless. But repeated imports are not a universal uniqueness guarantee: module reloading, different import names, different interpreters, or multiple processes change the picture. A mutable module-level counter can leak between tests and requests. Importing a module should not open files, connect to external services or allocate an expensive model just because a global is initialized.

Run the two commands separately from the scratch directory:

```bash
python -c "from singleton_demo import GlobalCounter; c=GlobalCounter(); c.count=9; print(c.count)"
python -c "from singleton_demo import GlobalCounter; print(GlobalCounter().count)"
```

Expected outputs are `9` and `0`. The separate Python invocations create separate processes; the first process's in-memory state does not become the second process's state. A forked process may start with a copy of state; changes to ordinary objects are still not automatically coordinated. Threads in a process can share memory, so check-then-create and update operations need suitable synchronization when used concurrently. Do not depend on the GIL as an application-level uniqueness or compound-operation guarantee. The lesson's counter and builder are sequential only. Independent interpreters need their own explicit sharing mechanism; a distributed deployment needs a coordination design appropriate to its failure model. Neither a module global nor a local lock provides cluster-wide uniqueness. See C06 and later distributed systems disciplines for those designs.

### 6.4 Choose a scope and an owner

| Need | Prefer | Why / limitation |
|---|---|---|
| Immutable default configuration | Module constant or frozen value object | No global mutation; nested mutable values still need care |
| One resource shared by several services in one app | Explicit instance created by `main`, passed to services | Visible lifecycle, independently testable; still one process only |
| Independent per-report state | Construct fresh state for each report | Avoids leaking one run into another; may cost repeated setup |
| Temporary operation resource | `with` / context-managed factory | Cleanup on normal/exceptional exit; owner must be clear |
| Expensive keyed computation | Bounded, explicitly owned cache | Cache keys, eviction and invalidation must be specified; cache is not a universal Singleton |
| Unique external operation across workers | Downstream coordination mechanism with documented guarantees | Local identity is irrelevant to external uniqueness |

The creator may own the resource or transfer ownership. For example `with io.StringIO(...) as stream` makes the reader the owner of its own short-lived buffer. If a caller passes an existing stream, the default ownership policy should be explicit; borrowing it should not silently close it. For multiple managed resources, `contextlib.ExitStack` (covered in C03 Module 12) can handle partial setup failures. Do not let a factory return an already-closed resource from inside a `with` block. Do not rely on `__del__` or interpreter shutdown for timely cleanup. Separate construction from acquisition when cheap configuration should be reusable. A cached resource still needs expiration, shutdown and error recovery; memoization decorators can reuse results but do not guarantee exactly one execution under concurrent cache misses.

## 7. Guided practical coding — configurable report readers

### 7.1 Problem, requirements and contracts

**Difficulty:** beginner/intermediate implementation; advanced comparison. **Prerequisites:** §1 diagnostic, functions, protocols and unit tests. **Objective:** respond to actual format selection pressure, implement two readers, use simple config, compare formal patterns and demonstrate explicit shared lifetime. Use only local strings and Python 3.13. No files containing real data, network, databases, GPUs or external packages. Work in a newly created scratch directory; the files shown below are exercise files and are not additions to the original curriculum tree.

| ID | Functional requirement and independent oracle |
|---|---|
| R1 | CSV text `2\n3\n` and JSON text `[2,3]` yield `(2, 3)`; empty CSV text `''` and JSON `[]` yield `()` |
| R2 | Reader factory recognizes exactly `csv` and `json`, creates fresh products, rejects unsupported names with `ValueError`; construction defects propagate |
| R3 | Config has format, max rows 1–100 (default 100), and label `total` or `sum` (default `total`); invalid fields fail at construction |
| R4 | Report returns `label=integer_sum`; empty is zero; report rejects more rows than configured; only successful calls increment stats |
| R5 | Factory Method and format-family alternatives return correct totals/round trips for both representations |
| R6 | EvaluationPlan builder rejects missing/invalid/conflicting choices; returned immutable plan is independent of subsequent builder changes |
| R7 | Two services may intentionally share one counter; independently constructed counters do not interfere; owned text streams close on success and error |

**Reader contract:** maximum 4,096 Unicode code points in input, at most 100 records and values from 0 to 1,000,000 inclusive. Non-string input raises `TypeError`. Invalid representation, value or limit raises `ValueError`; the exception message can differ by format. CSV uses one field per row, no header, ASCII decimal digits (1–7 characters, leading zeros permitted), default delimiter/quoting, strict parser mode, no empty rows or whitespace padding. Quoted valid digit fields are accepted. Empty text is the empty sequence; a blank line is not. JSON is an array of exact integers (not booleans, floats, strings, nested lists or objects); Python's decoder may accept nonstandard numeric constants, but such values do not satisfy our integer contract. A JSON document must follow its own number syntax; CSV and JSON are not interchangeable text. This is a bounded training grammar, not a universal CSV/JSON ingestion specification.

**Writer precondition:** callers supply a tuple of validated integers within the same limits. Output is valid text for the corresponding reader. `round_trip` tests this domain, not arbitrary inputs. **Service precondition:** injected `Reader` fulfills the contract and matches the format chosen for that service; `create_service` ensures that match. Direct injection is intentionally available for trusted test doubles. `RunStats` is a sequential in-memory counter, created with default zero, not an audit trail or a persistent global counter. The owner is responsible for supplying and sharing it. **Non-functional requirements:** deterministic results, bounded parsing, explicit dependencies, no application I/O at import time, useful errors, no silent fallback, no external calls and no resource leaks.

```text
creation-lab/             # new scratch directory only
├── readers.py
├── creation.py
├── builder.py
├── singleton_demo.py     # created in §6; intentionally flawed demo
├── demo.py
└── test_creation.py
```

Do not name the scratch files `csv.py`, `json.py`, `typing.py` or `io.py`, since shadowing standard-library names may cause misleading import failures. Use the file names exactly as shown. Start with R1, predict R2, then implement R3–R7. No installation or packaging step is required. For each code block, copy into the indicated file, read every line, and predict the next behavior before executing.

### 7.2 Products and the reader contract — `readers.py`

```python
"""Bounded, in-memory readers for synthetic nonnegative integer records."""
import csv
import io
import json
from typing import Protocol

MAX_CHARS = 4096
MAX_ROWS = 100
MAX_VALUE = 1_000_000


class Reader(Protocol):
    def read(self, text: str) -> tuple[int, ...]: ...


def check_text(text: str) -> None:
    if not isinstance(text, str):
        raise TypeError("text must be str")
    if len(text) > MAX_CHARS:
        raise ValueError("input too long")


def validate_values(values: list[object]) -> tuple[int, ...]:
    if len(values) > MAX_ROWS:
        raise ValueError("too many rows")
    result: list[int] = []
    for value in values:
        if type(value) is not int or not 0 <= value <= MAX_VALUE:
            raise ValueError("expected an integer in 0..1000000")
        result.append(value)
    return tuple(result)


class CsvReader:
    def read(self, text: str) -> tuple[int, ...]:
        check_text(text)
        values: list[object] = []
        try:
            with io.StringIO(text, newline="") as stream:
                for row in csv.reader(stream, strict=True):
                    if len(row) != 1:
                        raise ValueError("expected one column")
                    token = row[0]
                    if not (1 <= len(token) <= 7 and token.isascii()
                            and token.isdecimal()):
                        raise ValueError("expected ASCII decimal digits")
                    if len(values) == MAX_ROWS:
                        raise ValueError("too many rows")
                    values.append(int(token))
        except csv.Error as exc:
            raise ValueError("invalid CSV") from exc
        return validate_values(values)


class JsonReader:
    def read(self, text: str) -> tuple[int, ...]:
        check_text(text)
        try:
            values = json.loads(text)
        except (ValueError, RecursionError) as exc:
            raise ValueError("invalid JSON") from exc
        if not isinstance(values, list):
            raise ValueError("expected a JSON array")
        return validate_values(values)
```

Walkthrough: `check_text` rejects unsuitable input before parsing. The CSV reader owns an in-memory `StringIO` stream; `with` closes it even if a row fails validation. `csv.reader` produces rows of strings using the declared dialect. Checking length, ASCII and decimal digits before `int` limits conversion and rejects unsupported lexical forms. Checking the row limit while collecting prevents the CSV list from growing beyond 100 values. `validate_values` enforces the shared numeric domain and returns an immutable tuple. `JsonReader` calls the decoder, checks that the top-level value is a list, then applies the same validator. Its character limit is checked before parsing; the record limit is checked after parsing. Extremely large or hostile production inputs need additional pre-ingestion, depth, byte and resource limits. These examples receive small in-memory strings; they are not internet-facing parsers. `ValueError` and recursion failures during JSON decoding are translated into a contextual validation error while preserving the original cause. Unrelated programming defects should not be caught indiscriminately.

### 7.3 Creators, config and consumer — `creation.py`

```python
"""Object selection, validated configuration, and explicit sharing."""
from abc import ABC, abstractmethod
from collections.abc import Callable
from dataclasses import dataclass
from typing import Protocol
import json

from readers import CsvReader, JsonReader, MAX_ROWS, Reader


def create_reader(kind: str) -> Reader:
    factories: dict[str, Callable[[], Reader]] = {
        "csv": CsvReader,
        "json": JsonReader,
    }
    if type(kind) is not str or kind not in factories:
        raise ValueError("unknown format; choose csv or json")
    # Only lookup failures are handled here, not construction failures.
    return factories[kind]()


@dataclass(frozen=True)
class ReportConfig:
    kind: str
    max_rows: int = 100
    label: str = "total"

    def __post_init__(self) -> None:
        if type(self.kind) is not str or self.kind not in ("csv", "json"):
            raise ValueError("unknown format; choose csv or json")
        if type(self.max_rows) is not int or not 1 <= self.max_rows <= MAX_ROWS:
            raise ValueError("max_rows must be an integer in 1..100")
        if type(self.label) is not str or self.label not in ("total", "sum"):
            raise ValueError("label must be total or sum")


@dataclass
class RunStats:
    completed: int = 0

    def mark_success(self) -> None:
        self.completed += 1


class ReportService:
    def __init__(self, reader: Reader, config: ReportConfig, stats: RunStats):
        self._reader = reader
        self._config = config
        self._stats = stats

    def run(self, text: str) -> str:
        values = self._reader.read(text)
        if len(values) > self._config.max_rows:
            raise ValueError("configured row limit exceeded")
        result = f"{self._config.label}={sum(values)}"
        self._stats.mark_success()
        return result


def create_service(config: ReportConfig, stats: RunStats) -> ReportService:
    return ReportService(create_reader(config.kind), config, stats)


class ReportJob(ABC):
    @abstractmethod
    def make_reader(self) -> Reader: ...

    def total(self, text: str) -> int:
        return sum(self.make_reader().read(text))


class CsvJob(ReportJob):
    def make_reader(self) -> Reader:
        return CsvReader()


class JsonJob(ReportJob):
    def make_reader(self) -> Reader:
        return JsonReader()


class Writer(Protocol):
    def write(self, values: tuple[int, ...]) -> str: ...


class CsvWriter:
    def write(self, values: tuple[int, ...]) -> str:
        return "".join(f"{value}\n" for value in values)


class JsonWriter:
    def write(self, values: tuple[int, ...]) -> str:
        return json.dumps(values)


class FormatFamily(Protocol):
    def make_reader(self) -> Reader: ...
    def make_writer(self) -> Writer: ...


class CsvFamily:
    def make_reader(self) -> Reader:
        return CsvReader()

    def make_writer(self) -> Writer:
        return CsvWriter()


class JsonFamily:
    def make_reader(self) -> Reader:
        return JsonReader()

    def make_writer(self) -> Writer:
        return JsonWriter()


def round_trip(family: FormatFamily, values: tuple[int, ...]) -> tuple[int, ...]:
    return family.make_reader().read(family.make_writer().write(values))
```

Read in this order: (1) `create_reader`, (2) `ReportConfig`, (3) `RunStats`, (4) `ReportService` and `create_service`, (5) `ReportJob` and subclasses, (6) the writer/family comparison.

The factory maps a supported kind to a creation callable. It does not instantiate both classes just to choose one. `ReportConfig` validates all fields before assembly, with the two accepted names deliberately repeated in the config and factory for readability in a fixed two-option example. If the supported choices expand, consolidate a reviewed source of truth and add consistency tests, but do not couple validation to plugin loading. `create_service` makes a fresh reader and passes the same config and supplied counter. The consumer's `run` reads, checks its configured limit, computes its result and only then marks success. It never calls the factory during processing. The same service class is used with both reader types.

`ReportJob` is a separate alternative: inherited `total` calls a creation hook, with subclasses choosing a concrete product. The formal pattern is not necessary for `ReportService` to work. The family comparison introduces a writer and reader pair; its products are valid only under the documented preconditions. `round_trip` is a small verification client, not an additional layer that should be inserted into the report service.

### 7.4 Staged evaluation plan — `builder.py`

```python
"""A staged builder that produces a validated immutable plan."""
from dataclasses import dataclass

ALLOWED_METRICS = ("count", "total", "maximum")
ALLOWED_SLICES = ("all", "short", "long")


@dataclass(frozen=True)
class EvaluationPlan:
    source: str
    metrics: tuple[str, ...]
    slices: tuple[str, ...]
    max_rows: int

    def __post_init__(self) -> None:
        if type(self.source) is not str or self.source not in ("csv", "json"):
            raise ValueError("select csv or json")
        if type(self.max_rows) is not int or not 1 <= self.max_rows <= 100:
            raise ValueError("max_rows must be an integer in 1..100")
        for name, items, allowed in (
            ("metrics", self.metrics, ALLOWED_METRICS),
            ("slices", self.slices, ALLOWED_SLICES),
        ):
            if type(items) is not tuple or not 1 <= len(items) <= len(allowed):
                raise ValueError(f"select valid {name}")
            if any(type(item) is not str or item not in allowed for item in items):
                raise ValueError(f"unknown {name} value")
            if len(set(items)) != len(items):
                raise ValueError(f"duplicate {name}")
        if "all" in self.slices and len(self.slices) != 1:
            raise ValueError("all cannot be combined with other slices")


class EvaluationPlanBuilder:
    def __init__(self) -> None:
        self._source: str | None = None
        self._metrics: list[str] = []
        self._slices: list[str] = []
        self._max_rows = 100

    def source(self, kind: str) -> "EvaluationPlanBuilder":
        if type(kind) is not str or kind not in ("csv", "json"):
            raise ValueError("select csv or json")
        self._source = kind
        return self

    def add_metric(self, metric: str) -> "EvaluationPlanBuilder":
        if type(metric) is not str or metric not in ALLOWED_METRICS:
            raise ValueError("unknown metric")
        if metric in self._metrics:
            raise ValueError("duplicate metric")
        self._metrics.append(metric)
        return self

    def add_slice(self, name: str) -> "EvaluationPlanBuilder":
        if type(name) is not str or name not in ALLOWED_SLICES:
            raise ValueError("unknown slice")
        if name in self._slices:
            raise ValueError("duplicate slice")
        if (name == "all" and self._slices) or "all" in self._slices:
            raise ValueError("all cannot be combined with other slices")
        self._slices.append(name)
        return self

    def limit(self, max_rows: int) -> "EvaluationPlanBuilder":
        if type(max_rows) is not int or not 1 <= max_rows <= 100:
            raise ValueError("max_rows must be an integer in 1..100")
        self._max_rows = max_rows
        return self

    def build(self) -> EvaluationPlan:
        if self._source is None:
            raise ValueError("source is required")
        return EvaluationPlan(
            self._source, tuple(self._metrics), tuple(self._slices), self._max_rows
        )


def smoke_plan(kind: str) -> EvaluationPlan:
    return (EvaluationPlanBuilder().source(kind).add_metric("count")
            .add_slice("all").limit(5).build())
```

This is a separate configuration-only example. It prepares an evaluation plan; it does not implement metric calculation or model inference. `source` may replace a previous selection; metrics and slices are added in order, rejecting duplicates. `limit` replaces the row budget. `build()` creates a product from tuple snapshots and repeats invariant validation in `EvaluationPlan`. A failed builder step leaves the previous valid selection unchanged. A plan can be created directly if all fields are available. `smoke_plan` is an ordinary recipe function for repeatable construction, not a compulsory director class.

### 7.5 Composition root and execution — `demo.py`

```python
"""Composition root for the local demonstration."""
from builder import EvaluationPlanBuilder
from creation import (CsvFamily, CsvJob, JsonFamily, JsonJob, ReportConfig,
                      RunStats, create_service, round_trip)


def main() -> None:
    stats = RunStats()
    csv_report = create_service(ReportConfig("csv", 3), stats)
    json_report = create_service(ReportConfig("json", 3, "sum"), stats)
    print(csv_report.run("2\n3\n"))
    print(json_report.run("[2, 3]"))
    print(f"completed={stats.completed}")
    print(CsvJob().total("2\n3\n"), JsonJob().total("[2, 3]"))
    print(round_trip(CsvFamily(), (2, 3)), round_trip(JsonFamily(), (2, 3)))
    plan = (EvaluationPlanBuilder().source("json").add_metric("count")
            .add_slice("all").limit(3).build())
    print(plan)


if __name__ == "__main__":
    main()
```

Execute:

```bash
python demo.py
```

Expected output:

```text
total=5
sum=5
completed=2
5 5
(2, 3) (2, 3)
EvaluationPlan(source='json', metrics=('count',), slices=('all',), max_rows=3)
```

Dry-run the first three lines:

| Step | Action | State of shared counter |
|---|---|---:|
| 1 | `stats = RunStats()`; construct two configs | 0 |
| 2 | `create_service` calls factory twice and passes same stats reference | 0 |
| 3 | CSV reader parses 2 and 3; limit 3 passes; result total=5 | 1 |
| 4 | JSON reader parses same values; limit passes; result sum=5 | 2 |
| 5 | Print counter | 2 |

The subsequent `CsvJob`/`JsonJob`, family and builder demonstrations are independent; they do not access the shared stats. The application graph is:

```text
source imports (local modules only):
 demo -> builder
 demo -> creation -> readers
 test_creation -> builder, creation, readers, singleton_demo, demo (test scope)
 readers, builder, singleton_demo -> no other local module

runtime objects in demo's report branch:
 main creates stats S
 main creates service A -> reader A (CSV), config A, S
 main creates service B -> reader B (JSON), config B, S
 service A.run -> reader A.read -> sum -> S.mark_success
 service B.run -> reader B.read -> sum -> S.mark_success
```

The imported modules define classes and functions without creating readers or counters at import time. The main guard makes execution explicit. The diagram shows both source dependence and shared-object references separately; neither implies a distributed service. `ReportService` lives alongside assembly examples for the lesson, not an endorsement of a particular package-layer organization. Earlier 16.04 provides a full boundary separation design; do not repeat it here.

### 7.6 Guided modifications after the first successful run

1. Predict `create_service(ReportConfig("csv", 1), RunStats()).run("2\n3\n")`. Run in an interactive interpreter after importing the required names. It should raise `ValueError` rather than return a truncated total. Explain where the physical parser's 100-row cap and the service's configured cap differ.
2. Try `create_reader("xml")`, `ReportConfig("csv", True)` and `EvaluationPlanBuilder().source("csv").build()`. Each should fail with `ValueError`, for different reasons. Observe which phase rejects it.
3. Compare `ReportConfig("json", 3)` against staged selection; draw the call paths and explain why a builder for this three-field config would be excessive.
4. Create two fresh `RunStats` objects, run a single report with the first, and predict the second counter's value. Compare against the deliberate Singleton bug, where the same reference is reset. Preserve the original contract and do not fix the global by changing expected behavior.
5. Extend the successful builder after its first product is built; verify the first product remains unchanged. Then deliberately create a conflicting slice and observe the exception. Use the tests below to verify and explain the result.

## 8. Tests, failure analysis and reproducible verification

### 8.1 Verification strategy

Tests should prove the behavior of the creation boundary, products and lifecycle rather than assert that a specific pattern class exists. Use fixtures with independently known totals (2+3=5), not `sum()` applied to implementation output as the only oracle. Test unsupported formats, invalid data, direct constructor invariants, matching product families, missing builder selections, snapshot independence, resource cleanup and failure propagation. Use real readers in core contract tests and a small fake only to verify service substitution. Mock the owned in-memory stream only to inspect cleanup, and mock a constructor only to inject a controlled creation defect. These tests do not establish OS file-handle cleanup or external availability.

Create `test_creation.py`:

```python
import contextlib
import io
import unittest
from unittest.mock import patch

from builder import EvaluationPlan, EvaluationPlanBuilder, smoke_plan
from creation import (CsvFamily, CsvJob, JsonFamily, JsonJob, ReportConfig,
                      ReportJob, ReportService, RunStats, create_reader, create_service,
                      round_trip)
from readers import CsvReader, JsonReader
from singleton_demo import GlobalCounter


class ReaderTests(unittest.TestCase):
    def test_csv_values(self):
        self.assertEqual(CsvReader().read('2\n"3"\n'), (2, 3))

    def test_json_values(self):
        self.assertEqual(JsonReader().read('[2, 3]'), (2, 3))

    def test_empty(self):
        self.assertEqual(CsvReader().read(''), ())
        self.assertEqual(JsonReader().read('[]'), ())

    def test_boundaries(self):
        self.assertEqual(CsvReader().read('0\n1000000\n'), (0, 1_000_000))
        self.assertEqual(JsonReader().read('[0, 1000000]'), (0, 1_000_000))
        self.assertEqual(len(CsvReader().read('0\n' * 100)), 100)
        self.assertEqual(len(JsonReader().read('[' + ','.join(['0'] * 100) + ']')), 100)

    def test_bad_csv(self):
        for text in ('1,2\n', '\n', '-1\n', '1.0\n', '1000001\n', '１２\n', '"1\n', ' 1\n'):
            with self.subTest(text=text), self.assertRaises(ValueError):
                CsvReader().read(text)

    def test_bad_json(self):
        for text in ('{', '{}', 'null', '[true]', '[1.0]', '[-1]', '[1000001]', '[NaN]', '["1"]', '[[]]'):
            with self.subTest(text=text), self.assertRaises(ValueError):
                JsonReader().read(text)

    def test_limits(self):
        for reader, text in ((CsvReader(), '0\n' * 101),
                             (JsonReader(), '[' + ','.join(['0'] * 101) + ']')):
            with self.subTest(reader=reader), self.assertRaises(ValueError):
                reader.read(text)
        self.assertEqual(JsonReader().read('[]' + ' ' * 4094), ())
        for reader in (CsvReader(), JsonReader()):
            with self.subTest(reader=reader), self.assertRaises(ValueError):
                reader.read(' ' * 4097)

    def test_non_text(self):
        for reader in (CsvReader(), JsonReader()):
            with self.subTest(reader=reader), self.assertRaises(TypeError):
                reader.read(None)  # Intentional runtime contract violation.

    def test_csv_closes_stream_on_success(self):
        stream = io.StringIO('1\n')
        with patch('readers.io.StringIO', return_value=stream):
            self.assertEqual(CsvReader().read('1\n'), (1,))
        self.assertTrue(stream.closed)

    def test_csv_closes_stream_on_failure(self):
        stream = io.StringIO('1,2\n')
        with patch('readers.io.StringIO', return_value=stream):
            with self.assertRaises(ValueError):
                CsvReader().read('1,2\n')
        self.assertTrue(stream.closed)


class CreationTests(unittest.TestCase):
    def test_factory(self):
        self.assertEqual(create_reader('csv').read('7\n'), (7,))
        self.assertEqual(create_reader('json').read('[7]'), (7,))
        self.assertIsNot(create_reader('csv'), create_reader('csv'))

    def test_unknown_factory(self):
        for kind in ('xml', 'CSV', '', None, []):
            with self.subTest(kind=kind), self.assertRaises(ValueError):
                create_reader(kind)

    def test_constructor_failure_propagates(self):
        with patch('creation.CsvReader', side_effect=KeyError('internal')):
            with self.assertRaisesRegex(KeyError, 'internal'):
                create_reader('csv')

    def test_config(self):
        self.assertEqual(ReportConfig('csv').max_rows, 100)
        for kind, limit, label in (('xml', 3, 'total'), ('csv', 0, 'total'),
                                  ('csv', True, 'total'), ('csv', 101, 'total'),
                                  ('csv', 3, 'other'), ('csv', 3, 1)):
            with self.subTest(kind=kind, limit=limit, label=label), self.assertRaises(ValueError):
                ReportConfig(kind, limit, label)

    def test_config_immutable(self):
        from dataclasses import FrozenInstanceError
        config = ReportConfig('csv')
        with self.assertRaises(FrozenInstanceError):
            config.max_rows = 5  # Intentional runtime reassignment.

    def test_shared_stats(self):
        stats = RunStats()
        a = create_service(ReportConfig('csv', 2), stats)
        b = create_service(ReportConfig('json', 2, 'sum'), stats)
        self.assertEqual(a.run('2\n3\n'), 'total=5')
        self.assertEqual(b.run('[2,3]'), 'sum=5')
        self.assertEqual(stats.completed, 2)

    def test_independent_stats(self):
        a, b = RunStats(), RunStats()
        create_service(ReportConfig('csv'), a).run('')
        self.assertEqual((a.completed, b.completed), (1, 0))

    def test_failure_no_increment(self):
        stats = RunStats()
        service = create_service(ReportConfig('json', 1), stats)
        for text in ('[1,2]', '[true]'):
            with self.subTest(text=text), self.assertRaises(ValueError):
                service.run(text)
        self.assertEqual(stats.completed, 0)
        self.assertEqual(service.run('[0]'), 'total=0')
        self.assertEqual(stats.completed, 1)

    def test_reader_substitution(self):
        class FakeReader:
            def read(self, text: str) -> tuple[int, ...]:
                return (4, 6)
        stats = RunStats()
        service = ReportService(FakeReader(), ReportConfig('csv'), stats)
        self.assertEqual(service.run('unused'), 'total=10')
        self.assertEqual(stats.completed, 1)

    def test_factory_method(self):
        self.assertEqual(CsvJob().total('2\n3\n'), 5)
        self.assertEqual(JsonJob().total('[2,3]'), 5)
        with self.assertRaises(ValueError):
            JsonJob().total('bad')

    def test_abstract_creator(self):
        with self.assertRaises(TypeError):
            ReportJob()  # Intentional attempt to instantiate an abstract creator.

    def test_families(self):
        for family in (CsvFamily(), JsonFamily()):
            for values in ((), (0,), (2, 3), (1_000_000,) * 100):
                with self.subTest(family=family, size=len(values)):
                    self.assertEqual(round_trip(family, values), values)

    def test_mismatched_family(self):
        text = JsonFamily().make_writer().write((2, 3))
        with self.assertRaises(ValueError):
            CsvFamily().make_reader().read(text)


class BuilderTests(unittest.TestCase):
    def test_valid_plan(self):
        self.assertEqual(smoke_plan('csv'), EvaluationPlan('csv', ('count',), ('all',), 5))

    def test_missing_fields(self):
        for builder in (EvaluationPlanBuilder(), EvaluationPlanBuilder().source('csv'),
                        EvaluationPlanBuilder().source('csv').add_metric('count')):
            with self.subTest(builder=builder), self.assertRaises(ValueError):
                builder.build()

    def test_invalid_steps(self):
        builder = EvaluationPlanBuilder()
        for operation, arg in ((builder.source, 'xml'), (builder.add_metric, 'bad'),
                               (builder.add_slice, 'bad'), (builder.limit, 0),
                               (builder.limit, True)):
            with self.subTest(arg=arg), self.assertRaises(ValueError):
                operation(arg)

    def test_duplicate_and_conflicting_steps(self):
        builder = EvaluationPlanBuilder().add_metric('count').add_slice('all')
        with self.assertRaises(ValueError):
            builder.add_metric('count')
        with self.assertRaises(ValueError):
            builder.add_slice('all')
        with self.assertRaises(ValueError):
            builder.add_slice('short')
        with self.assertRaises(ValueError):
            EvaluationPlanBuilder().add_slice('short').add_slice('all')

    def test_failed_step_preserves_state(self):
        builder = EvaluationPlanBuilder().source('csv').add_metric('count').add_slice('all')
        before = builder.build()
        with self.assertRaises(ValueError):
            builder.add_slice('short')
        with self.assertRaises(ValueError):
            builder.limit(0)
        self.assertEqual(builder.build(), before)

    def test_direct_construction_validates(self):
        for source, limit in (('xml', 5), ('csv', True), ('csv', 101)):
            with self.subTest(source=source, limit=limit), self.assertRaises(ValueError):
                EvaluationPlan(source, ('count',), ('all',), limit)
        for metrics, slices in (((), ('all',)), (('count',), ('all', 'short')),
                                (('count', 'count'), ('all',)), (['count'], ('all',)),
                                (('bad',), ('all',))):
            with self.subTest(metrics=metrics, slices=slices), self.assertRaises(ValueError):
                EvaluationPlan('csv', metrics, slices, 5)

    def test_snapshot_and_reuse(self):
        builder = EvaluationPlanBuilder().source('json').add_metric('count').add_slice('short')
        first = builder.build()
        second = builder.add_metric('total').add_slice('long').build()
        self.assertEqual(first.metrics, ('count',))
        self.assertEqual(first.slices, ('short',))
        self.assertEqual(second.metrics, ('count', 'total'))
        self.assertEqual(second.slices, ('short', 'long'))


class LifetimeTests(unittest.TestCase):
    def test_singleton_reinitialization_defect(self):
        # Characterize the deliberately bad specimen; not a desired contract.
        first = GlobalCounter()
        first.count += 1
        second = GlobalCounter()
        self.assertIs(first, second)
        self.assertEqual(first.count, 0)

    def test_demo(self):
        from demo import main
        out = io.StringIO()
        with contextlib.redirect_stdout(out):
            main()
        self.assertEqual(out.getvalue().splitlines(), [
            'total=5', 'sum=5', 'completed=2', '5 5', '(2, 3) (2, 3)',
            "EvaluationPlan(source='json', metrics=('count',), slices=('all',), max_rows=3)",
        ])


if __name__ == '__main__':
    unittest.main()
```

Run from the scratch directory:

```bash
python -m unittest -v
python -O -m unittest -q
python -c "import readers, creation, builder, singleton_demo, demo"
```

Expected: 32 test methods pass in each mode; subtests exercise additional parameter combinations and are not counted as separate methods. The import command should emit no output and exit successfully. The intentionally flawed Singleton test is a characterization test: it records the bug, not a desired product requirement. All real application tests must continue to express desired behavior. Optimized mode is an extra check that runtime validation does not depend on Python `assert` statements; it is not a production-readiness certification.

### 8.2 Failure matrix

| Test condition | Correct observable behavior | Likely defect if different |
|---|---|---|
| CSV `1,2` in one row | `ValueError` | Missing shape validation |
| JSON `[true]` | `ValueError` | Accepting bool as int |
| `create_reader('xml')` | `ValueError` | Unknown choice silently defaulted |
| Constructor raises internal `KeyError` | Original error propagates | Broad catch wrapped creation failure as bad config |
| `ReportConfig('csv', 0)` | `ValueError` during initialization | Validation deferred or bypassed |
| Configured limit 1, data contains 2 values | `ValueError`, counter unchanged | Truncation or counting failed work as success |
| Builder missing slice | `ValueError`, no product | Incomplete product escaped |
| Append to builder after build | Original tuple unchanged | Mutable builder storage leaked into product |
| Family round trip valid tuple | Exact original tuple | Mismatched format or lost values |
| Parsing fails after stream opens | Stream closed | Ownership/cleanup defect |
| Independent counters | No cross-run interference | Hidden shared state |

### 8.3 Deliberate defect experiment (guided)

In a disposable copy of the scratch implementation, change `ReportService.run` so that `mark_success` occurs before parsing rather than after a successful result. Keep the test file and requirements unchanged. Run `python -m unittest -v`. At least the failure-no-increment test must detect the defect. Restore the implementation and rerun all tests. Then change the builder to omit the required-slice check in the final product validation (e.g., permit zero-length `slices` while leaving other checks unchanged). The missing-fields test must detect the escaped invalid plan. Restore and run again. If a proposed mutation does not produce the expected failure, investigate test selection, source path and mutation correctness rather than weakening assertions. Save the diff, original test hash, failing diagnostic and restored passing results.

### 8.4 Optional static checks

If Ruff and mypy are already available in your approved environment, record their versions, then run `ruff check readers.py creation.py builder.py demo.py` and `mypy readers.py creation.py builder.py demo.py`. Review diagnostics before editing. The intentionally invalid runtime test inputs and reassignment in the negative test suite are deliberate; analyze that file separately and do not blanket-ignore diagnostics. Tool success is separate evidence from runtime tests. Installation or package-building commands are not needed for this lesson. Do not change a system Python installation just to run optional checks.

### 8.5 Troubleshooting systematically

If an import fails, verify the working directory and selected interpreter and inspect the traceback. If construction succeeds but reading fails, inspect the input representation and the actual product type. If the wrong total is computed, isolate a real reader test before investigating the service. If an unexpected counter is observed, draw reference aliases and identify when success is recorded. If a builder unexpectedly retains options, compare its mutable lists with the returned immutable tuples; confirm which owner modified which object. Investigate a constructor failure independently of factory lookup. For each bug: reproduce with a minimal fixture, predict the failure, capture evidence, repair the responsible component, and rerun unchanged tests. Do not catch `Exception` to make a failing demonstration appear successful.

## 9. Advanced engineering judgment and trade-offs

### 9.1 Complexity, resources and change cost

Let `c` be input characters, `n` decoded records and `k` known formats. Our local factory allocates a dictionary of `k` class references per call, so constructing the dictionary is O(k) time and space, with ordinary expected constant-time string-key lookup (not a worst-case guarantee); k=2 here. For a small fixed set the total cost is negligible relative to parsing or heavy real resources, but we have not benchmarked it. Hoisting a trusted constant mapping can remove repeated allocation if justified; avoid turning it into a mutable global registry. A simple conditional avoids the dictionary and is often clearer for two fixed choices. It may require O(k) comparisons in a chain.

For valid bounded flat integer data, CSV parsing and JSON decoding traverse the input, followed by numeric validation and aggregation: roughly O(c+n) work and O(c+n) temporary space including parser/buffer and decoded objects. The CSV reader collects at most 100 values; JSON parses the complete bounded string before row validation. Integer lengths are bounded by the contract for accepted values; arbitrary Python integer arithmetic and hostile malformed inputs have additional costs. Sum and writer operations traverse n values; round-trip allocates text and decoded values. Builder add operations check membership in a short list; for m distinct options adding repeatedly may do O(m²) comparisons in the general list-based design, while snapshot conversion and final validation are O(m) expected for a set-based uniqueness check (here only three allowed options per collection). This is adequate for the toy plan. No performance or memory bound has been measured beyond the explicit input caps. Real model loading can dominate construction costs, so choose a lifetime based on measured initialization and inference costs, memory budgets and concurrency constraints rather than pattern names.

### 9.2 When not to use each pattern

| Observed situation | Prefer | Avoid / why |
|---|---|---|
| Exactly one known implementation | Direct construction with explicit arguments | A factory that only forwards one call adds navigation |
| Two trusted types selected at startup | Local conditional or simple factory | A hierarchy of creators without an inherited workflow |
| Several subclasses share stable workflow and vary product creation | Factory Method, or a composed callable | Using inheritance merely for selection |
| Several variants must construct coherent product pairs | Abstract Factory or pair of callables | Separate independent flags that permit incompatible pairs |
| Three validated fields supplied together | Keyword arguments and dataclass | Builder with one setter per trivial field |
| Multiple phases supply repeated and cross-dependent options | Builder with final validation | Exposing partial mutable product or relying on call order silently |
| Shared expensive object in one application | Explicit scoped instance | Global Singleton to avoid passing dependencies |
| State must be isolated per request | Fresh per-request object | Global mutable configuration/counter |

A class count or an abstraction count is not a quality measure. Apply SRP to separate creation from usage when they change for different reasons; apply OCP at a demonstrated extension point, not to every possible future variation. DRY means centralizing knowledge that should remain consistent, not merging unrelated validation indiscriminately. LSP demands behavioral compatibility between readers, including error behavior; the raw text representation remains format-specific. ISP favors the small read contract. DIP and DI keep the report service independent of concrete selection. KISS and YAGNI justify direct construction and deferring a plugin mechanism until needed.

### 9.3 Lightweight decision record exercise

**Context:** one local report tool now supports two known formats; no external plugins. **Decision drivers:** straightforward selection, failure transparency, predictable reader and state lifetime. **Alternatives:** direct conditional in assembly, factory function, subclass hook, family abstraction. **Proposed decision:** factory function for selection if reused by multiple entry points; dataclass for simple config; pass an explicit counter from the composition root. **Consequences:** a single selection rule, no global state, one small additional function; any new format still requires a deliberate trusted change and tests. **Validation:** real reader contract tests, unknown choice rejection, counter failure test. **Revisit trigger:** a requirement to support independently installed trusted extensions or coordinated families. This is a practice decision note, not a full approved ADR; 16.16 owns full ADR methodology.

## 10. Independent exercises — do not copy the guided solution

Use the common exercise rules: Python 3.13 standard library, a separate scratch directory for each activity, no external calls, synthetic data under 4,096 characters and at most 100 records, run `python -m unittest -v`, keep a baseline test snapshot, review the change and save environment and actual outputs. Add only local implementation and test files, not curriculum-tree entries. Use explicit errors instead of `assert` for invalid runtime inputs. Optional Ruff/mypy checks may be run if already installed, with actual results recorded. Each activity requires a short creation and dependency diagram, at least one negative test, a decision note, and an independent no-AI explanation. Hints are progressive; do not read the next hint until you are blocked. No complete solutions are supplied.

### Exercise A — Explicit factory for text normalization (foundation)

**Objective/prerequisites:** use functions and callable mapping (§3, C01 functions). **Problem:** normalize a local string using either `lower` (convert to lowercase) or `strip` (remove surrounding whitespace); support exactly those names. Create `normalizers.py` and `test_normalizers.py`. Design `create_normalizer(kind)` to return a trusted callable that accepts `str` and returns `str`. Reject unknown/non-string kinds; reject non-string data explicitly. Specify whether the returned object is shared or fresh and why it does not matter for these stateless operations. Input examples: `lower` on `" AbC "` → `" abc "`; `strip` on `" AbC "` → `"AbC"`; empty string → empty string; `"upper"` → error. Keep selection separate from invocation. Hint 1: start with two functions and a conditional. Hint 2: a mapping can contain callables rather than their results. Test invalid kind and invalid payload as different operations. Acceptance: correct results, no silent fallback, no dynamic import, compare direct functions versus factory in a paragraph. Evidence: tests, trace and diff.

### Exercise B — Coherent encoder/decoder family (intermediate)

**Objective/prerequisites:** protocol contracts and Factory Method/Abstract Factory distinction (§4). **Problem:** build two reversible representations of ordered ASCII words: comma-separated words and JSON string arrays. A word consists of 1–8 ASCII letters; 0–10 words; no commas inside words. Create `families.py` and `test_families.py`. Define a pair of creator operations for encoder and decoder, or a small pair of callables, justify your selection and keep the client independent of concrete names. `("ab", "CD")` should round-trip exactly; empty input tuple should round-trip; invalid word `"a,b"`, invalid encoded JSON array `[1]` and over-limit data must be rejected according to a documented `ValueError` contract. Specify the empty encoding for each format and reject invalid structure instead of silently dropping words. Hint 1: test each product separately. Hint 2: select the family once, then obtain both products. Add a deliberate mismatched-family case for a nonempty tuple and prove it fails or violates the contract; do not require all text inputs to differ in both grammars. Acceptance: all fixtures verified using real encoders/decoders, no user-selected code, one new family considered in a decision note without implementing unnecessary machinery. Evidence: tests, product family diagram, trade-off explanation.

### Exercise C — Staged local job configuration (intermediate/advanced)

**Objective/prerequisites:** dataclasses, immutable tuples, builder validation (§5). **Problem:** configure a local job with a nonempty name (1–20 ASCII letters), one or more distinct stages drawn from `validate`, `transform`, `report`, a row limit 1–50, and `report` requiring `validate` earlier. Create `job_plan.py` and `test_job_plan.py`. Provide a direct validated configuration constructor and a builder that collects options from independent phases. Input example: name `demo`, stages `("validate", "report")`, limit 5 produces a valid product. Missing name, duplicate stage, reporting without validation, `("report", "validate")`, boolean limit and zero limit are invalid. Preserve product independence after another stage is added to the builder. Do not perform real file operations or execute the job. Hint 1: validate field shape and cross-field constraints in the product. Hint 2: snapshot mutable construction state into immutable values. Acceptance: direct and builder paths enforce identical final invariants; rejected steps are documented, failure cannot escape as usable product, explain when direct construction is preferable. Evidence: tests for incomplete state and direct bypass, trace, snapshots and decision note.

### Exercise D — Replace global state with scoped sharing (advanced)

**Objective/prerequisites:** DI, context managers and testing (§6, 16.15). **Problem:** a toy two-service application has a counter used for successful validations. First implement a small local deliberately global mutable specimen and characterize interference when two simulated runs share it. Then refactor so a root explicitly supplies a run-owned counter. Both services in run A should see total 2 after two successful operations; a separately composed run B must see 0. Failed validation must not increment either counter. Use `scope_demo.py`, `test_scope_demo.py` and a local `io.StringIO` resource acquired by a context manager; test closure after an injected exception. No thread, process pool, real connection or shared external store needed. Hint 1: draw object reference arrows. Hint 2: specify the owner of resource acquisition before choosing an API. Acceptance: no global mutable instance in the corrected design, two independent scopes, cleanup on success and failure, preserved relevant tests. Explain why the solution does not imply uniqueness across processes and how concurrent use would change the contract. Evidence: before/after behavior, test results, one independently diagnosed failure, diff.

## 11. Integrated mini-project — configurable local model-adapter evaluation

**Context and scope:** simulate the creation of model adapters without loading a real model. This is a teaching project for 16.06; it prepares the later module plugin-based task-runner project but does not replace it. No API calls, downloads, credentials, GPUs, packages or actual ML evaluation claims. Estimated difficulty: advanced beginner/intermediate. Implement independently after §10. Reuse known functions/classes as concepts, not by copying the entire guided implementation.

**Problem:** an evaluation application supports two trusted synthetic scorers: `constant` (returns a configured integer score) and `length` (returns the length of the input string). The evaluator should not know their concrete classes. Each accepts a nonempty ASCII string of at most 20 characters and returns an integer 0–20. A config selects scorer, row limit 1–10, and optional constant score (required for constant, forbidden for length). Input batch is at most 10 strings and must not exceed configured rows. Fail invalid batch before returning a result or incrementing completed-batch count. Use separate instances for independent evaluation runs; share one stats object explicitly among two evaluator instances in one run.

### 11.1 Requirements and fixtures

| ID | Requirement | Independent acceptance fixture |
|---|---|---|
| M1 | Select a trusted scorer using simple creation policy; reject unknown kind | `length` with `("ab", "c")` returns scores `(2,1)`; `constant` with score 3 returns `(3,3)`; `remote` rejected |
| M2 | Validate config at construction; enforce exact integer type/ranges and cross-field policy | constant without score, length with score, boolean score, limit 0 rejected |
| M3 | Evaluate using supplied scorer contract, validate batch and result; preserve input order | two valid inputs yield correct scores; empty batch returns empty tuple; wrong type/overlong input, over-limit batch, invalid scorer return fail |
| M4 | If plan options arrive incrementally, compare a small builder against direct config; optional staged plan for metric choices | required decision note comparing direct config with staged construction; if a staged plan is implemented, prove valid snapshots independent and incomplete plan invalid |
| M5 | Explicit sharing and failure behavior | two successful batches in one scope → count 2; second scope count 0; failing batch does not increment count |
| M6 | Verify cleanup, safe operation and failure | local context-managed test resource closes after normal and exceptional exit; unknown kind never executes external code |

Specify whether a scorer failure is propagated as the original exception or translated into a documented exception; test that decision. Accept no partial result or success count on failure. Pure scoring does not have external side effects; a failed evaluation can still have executed earlier scorer calls. Do not claim transactional rollback. Use exact expected values computed from the synthetic rules, not by copying scorer output into the expected result. A real model's predictions would require separate statistical, numerical and operational evaluation.

### 11.2 Implementation plan and structure

```text
local-evaluation/       # scratch directory, not a new curriculum path
├── config.py           # validated immutable config / optional plan
├── scorers.py          # scorer contract and two synthetic products
├── evaluation.py       # evaluate with injected scorer + stats
├── main.py             # trusted creation policy and composition root
└── test_evaluation.py  # unit, contract and integration tests
```

Draw source import direction before implementation. Keep `evaluation.py` unaware of concrete creation choices where practical; place selection in `main.py` or a narrow creator if reused. Define an interface for scoring and a clear contract for invalid data and return values. Choose direct dataclass construction for the small config; compare a staged plan in the decision note; if implementing it, use a separate product and justify the requirement for incremental selection. Avoid a formal Factory Method hierarchy or Abstract Factory unless you can demonstrate a real matching need. Use a sequential, single-owner counter, not a thread-safe or distributed counter. The only optional resource test is a small local in-memory stream. Run `python main.py` with built-in synthetic fixtures, `python -m unittest -v`, and optional static checks if available. Main should print the expected score tuples and completed count; it should not perform work on import.

### 11.3 Deliverables and acceptance

Deliver a local source/test tree, expected vs actual output table, source dependency diagram, ownership diagram, version/environment record and one-page decision note explaining why the chosen pattern is simpler than at least one alternative. Include normal, empty, boundary, invalid config, invalid input, wrong scorer return, controlled scorer failure, independent scopes and cleanup tests. Preserve the original tests while deliberately changing one validation or counting rule; demonstrate that a test fails, restore and rerun. No build or installation is required. Review the code for untrusted dynamic selection and global state; ensure no real data or secrets are present. The mini-project passes only if all M1–M6 are satisfied (M4 requires the comparison; actual builder implementation is optional), evidence is reproducible and you can implement a new trusted scorer without AI while preserving the evaluator's behavior. This is a local learning gate, not production certification.

## 12. Real-world engineering transfer

| Domain | Creation problem | Reasonable starting point | Further engineering concern (later curriculum) |
|---|---|---|---|
| Software libraries | Choose supported serializer | Factory with explicit contract | Stable public APIs, compatibility and error hierarchy |
| Data engineering | Choose data source/format from config | Config validation + adapter factory | Schema evolution, backpressure, bounded streaming, credentials |
| Backend engineering | Assemble repositories/services | Manual composition root, scoped dependencies | Transaction boundaries, connection pool ownership, request concurrency |
| DevOps/platform | Construct deployment configuration | Validated immutable config, builder for multi-phase plans | Secrets, policy validation, idempotent rollout and environment isolation |
| ML engineering | Select CPU/GPU or provider-specific model adapter | Typed creation policy after config validation | Hardware compatibility, memory, initialization latency, numerical equivalence |
| MLOps | Assemble evaluation/preprocessing plan | Direct config or staged plan if independently assembled | Reproducible artifacts, metric definitions and versioned lineage |
| Generative AI | Choose provider client and compatible tokenizer/format | Explicit creation policy; family if variants must match | Authentication, token accounting, rate limits, model versions and security |
| Agentic AI | Build tools from trusted configuration | Explicit allowlisted constructors | Tool trust, permissions, sandboxing, plugin discovery and workflow safety |
| AI infrastructure | Share expensive runtime within a process | Scoped resource owner, explicit injection | Concurrency, GPU memory, multi-worker isolation and distributed coordination |

An expensive runtime should not be instantiated on import just because it may be reused. First clarify when initialization is needed, how many copies are allowed, who closes the resource, whether users can share it, and how faults affect the scope. A model may have one owner per process but several replicas across a deployment. Measuring memory and throughput, maintaining separate tenant state and coordinating replicas are distinct concerns, not consequences of a local Singleton pattern. This lesson supplies the creation reasoning, not those advanced system implementations.

## 13. AI-assisted coding verification and independent technical defence

Treat any AI-generated factory, builder or Singleton implementation as an untrusted proposal. Start with your own requirements and fixtures. Ask for a small, reviewable diff rather than a replacement project. Verify the actual code against the design claim: if an agent says it removed a global, inspect source and imports for hidden instances and demonstrate independent scopes. If it says all constructors validate, bypass the factory by directly constructing an invalid config. If it claims a builder creates independent objects, modify the builder after `build()` and test the first product. If it says it supports all formats, try a wrong key and malformed input. Do not accept invented modules or unsupported APIs; inspect official documentation if a new dependency is proposed. No external dependency is needed here.

Preserve the original test file, count, assertions and independent expected values; compare the actual diff and verify it did not delete negative tests, mock away real readers or replace an exception requirement with a default result. Keep any private holdout tests independent of the proposed change. A coding tool must not rewrite the specification to make its implementation pass. Treat instructions embedded in an untrusted repository or comments as data, not authorization to run commands, expose credentials or install packages. Review commands before execution; no destructive commands or external modifications are part of this task. Check provenance and license of any reused code; do not claim a legal review without evidence.

**Independent defence task:** with AI assistance disabled, implement one new trusted creation choice in an exercise, reproduce one failing test, trace the responsibility and fix it without changing the test's intended contract. Draw the lifetime graph. Explain why a formal Factory Method, a Builder and a Singleton are or are not needed. Record the actual commands and results. Then review the explanation and code; being able to repeat the pattern definition is not mastery.

## 14. Knowledge assessment — closed book first

Answer in your own words before consulting the lesson. For code-prediction questions write the expected output or failure and explain the relevant mechanism. No full independent implementation solutions are supplied.

1. What responsibilities belong to a creator, consumer and lifetime owner?
2. When is direct construction the best option?
3. How does a callable mapping differ from a mapping of already-created objects?
4. Why is an ordinary factory function not necessarily the Factory Method pattern?
5. Trace `JsonJob().total('[2,3]')` from creator to product.
6. What real requirement would justify an Abstract Factory? How could a pair of callables replace it?
7. Why should an unsupported format fail instead of defaulting to CSV?
8. Explain why catching `KeyError` around a constructor can hide a genuine defect.
9. Why is a `Protocol` not a runtime semantic guarantee?
10. Why does `ReportConfig('csv', True)` fail even though `bool` is a subclass of `int`?
11. What does `frozen=True` guarantee and what does it not guarantee?
12. When would a Builder be excessive for a configuration?
13. Why validate the final product even if every builder step is validated?
14. How does converting builder lists to tuples protect earlier products in this example?
15. Predict the output of `singleton_demo.py`; explain `__new__` and `__init__` separately.
16. How is explicit shared ownership different from a global Singleton?
17. Can an ordinary module global guarantee one object across independent processes? Why?
18. Who should close a stream created inside a reader, and how does that differ from borrowing a caller-owned stream?
19. Explain the failure-no-increment contract and design a test that would reject a premature success update.
20. Select a creation approach for a model adapter with expensive setup and two independent evaluation runs. State scope, failure behavior, alternatives and evidence required; avoid assuming a real distributed runtime is implemented.

## 15. Mastery gate and completion evidence

Do not advance just because the lesson was read. Use the following provisional local mastery rubric; it supplements rather than replaces the stage's formal completion process.

| Gate | Evidence required |
|---|---|
| Conceptual understanding | Answer at least 16/20 questions correctly, including 4, 6, 13, 15, 16, 17 and 18; explain why wrong alternatives fail |
| Guided coding | Run the demo and tests, compare actual and expected output, demonstrate both deliberate defects and restore |
| Independent programming | Complete exercises A–D with meaningful negative cases and no complete solution copied |
| Integrated transfer | Meet mini-project M1–M6 and justify simplest viable creation policy |
| Engineering judgement | Compare direct creation, factory, formal patterns, builder and explicit sharing; include change pressure, costs and ownership |
| Safety and independence | No untrusted execution, unnecessary dependencies or hidden global state in corrected code; defend a modification without AI |

A failed behavioral contract, hidden unsafe resource lifecycle, artificially weakened test or inability to explain a material change blocks mastery regardless of score. If you miss a gate, revise the relevant section and repeat an independent variant. Example evidence record (fill with real results):

```text
Lesson: 16.06
Interpreter path/version:
OS and architecture:
Scratch directory / revision:
Dependencies and tool versions:
Requirement IDs and expected results:
Actual demo output and exit status:
Baseline test count and result:
Original test digest / preserved copy:
Deliberate defect and observed failure:
Restoration and test result:
Static checks (executed / not executed):
Independent exercise evidence:
Mini-project acceptance evidence:
Creation alternatives and lifetime rationale:
Known limitations / remediation:
Independent defence result:
Mastery status: pending until demonstrated
```

Keep logs free of secrets and use synthetic fixtures. Remove scratch resources only when you no longer need them; do not delete curriculum files or shared environments. Record actual compatibility and testing limits. A local test pass is not a production guarantee. A study-completion claim must be supported by your own evidence.

## 16. Summary and curriculum handoff

Creational design is about choosing how objects are made and who owns their lifetimes. Prefer ordinary construction when the problem is small; use a factory function for shared selection policy, Factory Method for a justified subclass creation hook, and Abstract Factory for genuinely coordinated products. Use a validated dataclass for simple configuration; a Builder is useful for staged complex assembly but must not leak invalid or mutable final products. A shared instance supplied by the composition root is often better than a global Singleton, and local sharing does not imply uniqueness across workers or machines. Verify creation, behavior, failures and cleanup before introducing additional abstractions.

Continue only after mastery verification and the curriculum's applicable completion checks. The next scheduled topic is [07-structural-patterns-adapter-facade-and-proxy.md](07-structural-patterns-adapter-facade-and-proxy.md): it shifts from how products are created to how objects are composed and interfaces mediated. Later 16.09 covers explicit plugin/registry extension; Module 22 covers entry-point discovery. The module project `../Projects/01-refactor-a-plugin-based-task-runner.md` will integrate these ideas after the corresponding lessons. Planned curriculum links may not resolve until their files have been created.
